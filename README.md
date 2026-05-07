/**
 * Cookie Clicker Bot — Speed Run Edition
 *
 * Features:
 *  - Saves game state to a GitHub Gist after every session (never lose progress)
 *  - Loads save on startup so runs chain together
 *  - Clicks via injected requestAnimationFrame loop (much faster than Puppeteer)
 *  - Smart upgrade/building purchasing with Payback-Time algorithm
 *  - Auto-clicks golden cookies & wrinklers
 *  - Activates Grimoire "Hand of Fate" spell when magic is full
 *  - Automatically Ascends at the optimal Heavenly Chips threshold
 */

const puppeteer = require("puppeteer");
const https = require("https");

// ─── CONFIG ──────────────────────────────────────────────────────────────────
const DECISION_INTERVAL_MS = 5_000;
const SAVE_INTERVAL_MS = 60_000;
const SESSION_DURATION_MS = 5.5 * 60 * 60 * 1000; // 5.5h (under GH Actions 6h limit)
const GIST_ID = process.env.GIST_ID || "";
const GITHUB_TOKEN = process.env.GITHUB_TOKEN || "";
const GIST_FILENAME = "cookie-clicker-save.txt";
const MIN_HC_TO_ASCEND = 100; // Ascend when you'd gain at least this many Heavenly Chips
// ─────────────────────────────────────────────────────────────────────────────

function sleep(ms) {
  return new Promise((r) => setTimeout(r, ms));
}

// ─── GIST SAVE / LOAD ────────────────────────────────────────────────────────
function gistRequest(method, path, body = null) {
  return new Promise((resolve, reject) => {
    if (!GITHUB_TOKEN || !GIST_ID) { resolve(null); return; }
    const data = body ? JSON.stringify(body) : null;
    const req = https.request({
      hostname: "api.github.com",
      path,
      method,
      headers: {
        "User-Agent": "cookie-clicker-bot",
        Authorization: `token ${GITHUB_TOKEN}`,
        "Content-Type": "application/json",
        ...(data ? { "Content-Length": Buffer.byteLength(data) } : {}),
      },
    }, (res) => {
      let raw = "";
      res.on("data", (c) => (raw += c));
      res.on("end", () => { try { resolve(JSON.parse(raw)); } catch { resolve(null); } });
    });
    req.on("error", reject);
    if (data) req.write(data);
    req.end();
  });
}

async function loadSaveFromGist() {
  if (!GIST_ID || !GITHUB_TOKEN) {
    console.log("⚠️  No GIST_ID/GITHUB_TOKEN — starting fresh. See README to enable saves.");
    return null;
  }
  try {
    const data = await gistRequest("GET", `/gists/${GIST_ID}`);
    const content = data?.files?.[GIST_FILENAME]?.content;
    if (content && content.length > 10) {
      console.log(`📂 Loaded save from Gist (${content.length} chars)`);
      return content.trim();
    }
    console.log("📂 Gist found but empty — starting fresh game");
  } catch (e) {
    console.error("⚠️  Could not load save:", e.message);
  }
  return null;
}

async function saveSaveToGist(saveString) {
  if (!GIST_ID || !GITHUB_TOKEN || !saveString) return;
  try {
    await gistRequest("PATCH", `/gists/${GIST_ID}`, {
      files: { [GIST_FILENAME]: { content: saveString } },
    });
    console.log(`💾 Saved to Gist (${saveString.length} chars)`);
  } catch (e) {
    console.error("⚠️  Could not save:", e.message);
  }
}

// ─── BROWSER ─────────────────────────────────────────────────────────────────
async function launchBrowser() {
  return puppeteer.launch({
    headless: "new",
    args: [
      "--no-sandbox", "--disable-setuid-sandbox",
      "--disable-dev-shm-usage", "--disable-gpu",
      "--window-size=1280,900",
    ],
  });
}

// ─── GAME HELPERS ────────────────────────────────────────────────────────────

/** Inject a requestAnimationFrame loop that calls Game.ClickCookie() every frame.
 *  This is ~60x/sec and uses the game's own function — no DOM overhead. */
async function injectFastClicker(page) {
  await page.evaluate(() => {
    if (window.__botClicker) return;
    window.__botClicker = true;
    (function loop() {
      if (typeof Game !== "undefined" && Game.ClickCookie) Game.ClickCookie();
      requestAnimationFrame(loop);
    })();
  });
  console.log("⚡ Fast clicker active (rAF loop ~60 clicks/sec)");
}

async function loadSaveIntoGame(page, saveString) {
  await page.evaluate((s) => {
    if (typeof Game !== "undefined") Game.LoadSave(s);
  }, saveString);
  await sleep(2000);
  console.log("✅ Save loaded");
}

async function exportSave(page) {
  return await page.evaluate(() => {
    if (typeof Game !== "undefined") return Game.WriteSave(1);
    return null;
  });
}

async function getStats(page) {
  return await page.evaluate(() => {
    if (typeof Game === "undefined") return { cookies: 0, cps: 0, hc: 0, totalBaked: 0 };
    return {
      cookies: Game.cookies,
      cps: Game.cookiesPs,
      hc: Game.HowMuchPrestige(Game.cookiesReset + Game.cookiesEarned) - Game.prestige,
      totalBaked: Game.cookiesEarned + Game.cookiesReset,
    };
  });
}

// ─── DECISION ENGINE ─────────────────────────────────────────────────────────
async function makeBestDecision(page) {
  const result = await page.evaluate((minHC) => {
    if (typeof Game === "undefined") return { action: "none" };

    const cookies = Game.cookies;

    // 1. Check ascension threshold
    const potentialHC = Game.HowMuchPrestige(Game.cookiesReset + Game.cookiesEarned) - Game.prestige;
    if (potentialHC >= minHC) {
      return { action: "ascend", potentialHC };
    }

    // 2. Buy all affordable upgrades (sorted cheapest first for quick snowball)
    const upgrades = Game.UpgradesInStore
      .filter((u) => u.canBuy && u.getPrice() <= cookies)
      .sort((a, b) => a.getPrice() - b.getPrice());

    if (upgrades.length > 0) {
      const bought = [];
      for (const u of upgrades) {
        if (u.getPrice() <= Game.cookies) { u.buy(); bought.push(u.name); }
      }
      if (bought.length > 0) return { action: "upgrades", bought };
    }

    // 3. Best building by payback time: price / cps_per_unit
    let best = null;
    let bestPayback = Infinity;
    for (const obj of Game.ObjectsById) {
      if (obj.price > cookies) continue;
      const count = obj.amount;
      const cpsPerUnit = count > 0
        ? (obj.storedTotalCps / count)
        : (obj.storedCps || 0);
      if (cpsPerUnit <= 0) continue;
      const payback = obj.price / cpsPerUnit;
      if (payback < bestPayback) { bestPayback = payback; best = obj; }
    }

    if (best) {
      best.buy(1);
      return { action: "building", name: best.name, payback: Math.round(bestPayback) };
    }

    return { action: "saving" };
  }, MIN_HC_TO_ASCEND);

  if (result.action === "ascend") {
    console.log(`\n🌟 ASCENDING! +${result.potentialHC} Heavenly Chips`);
    await page.evaluate(() => {
      Game.Ascend(1);
      setTimeout(() => Game.Reincarnate(1), 3000);
    });
    await sleep(6000);
    await injectFastClicker(page); // Re-inject after ascend
    return;
  }

  if (result.action === "upgrades") {
    console.log(`   🚀 Upgrades: ${result.bought.join(", ")}`);
  } else if (result.action === "building") {
    console.log(`   🏗️  ${result.name} (payback ${result.payback}s)`);
  } else if (result.action === "saving") {
    console.log(`   ⏳ Saving up...`);
  }
}

// ─── SPECIAL INTERACTIONS ────────────────────────────────────────────────────
async function handleSpecials(page) {
  await page.evaluate(() => {
    if (typeof Game === "undefined") return;

    // Click golden / wrath cookies
    Game.shimmers.forEach((s) => { if (s.type === "golden" || s.type === "wrath") s.pop(); });

    // Pop fat wrinklers to collect their stored cookies
    if (Game.wrinklers) {
      Game.wrinklers.forEach((w) => { if (w.phase === 2) w.hp = 0; });
    }

    // Cast Grimoire "Hand of Fate" when magic is near full
    const wt = Game.Objects["Wizard tower"];
    if (wt && wt.minigame) {
      const m = wt.minigame;
      const spell = m.spells["hand of fate"];
      if (spell && m.magic >= m.magicM * 0.9 && m.magic >= spell.costMin) {
        m.castSpell(spell);
      }
    }

    // Click Krumblor (Dragon) if available
    const dragon = document.getElementById("dragon");
    if (dragon) dragon.click();
  });
}

// ─── MAIN ────────────────────────────────────────────────────────────────────
async function runBot() {
  console.log("🤖 Cookie Clicker Speed-Run Bot\n");

  const savedGame = await loadSaveFromGist();

  const browser = await launchBrowser();
  const page = await browser.newPage();
  await page.setViewport({ width: 1280, height: 900 });

  // Block images/fonts to speed up loading
  await page.setRequestInterception(true);
  page.on("request", (req) => {
    ["image", "font", "media"].includes(req.resourceType())
      ? req.abort()
      : req.continue();
  });

  console.log("📡 Loading Cookie Clicker...");
  await page.goto("https://orteil.dashnet.org/cookieclicker/", {
    waitUntil: "networkidle2",
    timeout: 60_000,
  });

  try {
    await page.waitForSelector("#langSelect-EN", { timeout: 8000 });
    await page.click("#langSelect-EN");
    await sleep(1500);
  } catch {}

  try {
    await page.waitForSelector("#cookieConsentBar", { timeout: 5000 });
    await page.evaluate(() => {
      const b = document.getElementById("cookieConsentBar");
      if (b) b.style.display = "none";
    });
  } catch {}

  await page.waitForSelector("#bigCookie", { timeout: 30_000 });
  await sleep(3000);

  if (savedGame) {
    await loadSaveIntoGame(page, savedGame);
  } else {
    console.log("🆕 Starting new game");
  }

  await injectFastClicker(page);

  const startTime = Date.now();
  let lastDecision = 0;
  let lastSave = 0;
  let tick = 0;

  console.log("🚀 Running! Ctrl+C to stop.\n");

  while (Date.now() - startTime < SESSION_DURATION_MS) {
    tick++;
    const now = Date.now();

    if (tick % 10 === 0) await handleSpecials(page);

    if (now - lastDecision >= DECISION_INTERVAL_MS) {
      lastDecision = now;
      const stats = await getStats(page);
      const elapsed = Math.round((now - startTime) / 1000);
      console.log(
        `\n⏱ ${elapsed}s | 🍪 ${Math.round(stats.cookies).toLocaleString()} | ` +
        `CPS: ${Math.round(stats.cps).toLocaleString()} | HC ready: ${stats.hc}`
      );
      await makeBestDecision(page);
    }

    if (now - lastSave >= SAVE_INTERVAL_MS) {
      lastSave = now;
      const s = await exportSave(page);
      if (s) await saveSaveToGist(s);
    }

    await sleep(50);
  }

  console.log("\n🏁 Session ending — final save...");
  const finalSave = await exportSave(page);
  if (finalSave) await saveSaveToGist(finalSave);

  const stats = await getStats(page);
  console.log(`📊 Cookies: ${Math.round(stats.cookies).toLocaleString()} | CPS: ${Math.round(stats.cps).toLocaleString()} | Total baked: ${Math.round(stats.totalBaked).toLocaleString()}`);

  await browser.close();
  console.log("👋 Done.");
}

runBot().catch((err) => {
  console.error("💥 Fatal error:", err);
  process.exit(1);
});
