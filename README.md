<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bet&amp;Win — صفحة الواب</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, sans-serif;
    }

    body {
      margin: 0;
      background: #0b1020;
      color: #f1f5f9;
      padding: 16px;
    }

    .page-wrap {
      max-width: 480px;
      margin: 0 auto;
    }

    .main-card {
      background: #131c31;
      border: 1px solid #243454;
      border-radius: 16px;
      padding: 18px;
      margin-bottom: 16px;
    }

    .main-title {
      margin: 0 0 8px;
      font-size: 20px;
    }

    .main-desc {
      margin: 0 0 14px;
      font-size: 14px;
      color: #94a3b8;
      line-height: 1.6;
    }

    .toggle-btn {
      width: 100%;
      padding: 12px 14px;
      border: none;
      border-radius: 12px;
      background: #2563eb;
      color: #fff;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
    }

    .toggle-btn:hover {
      background: #1d4ed8;
    }

    #crash-section {
      display: none;
      max-width: 480px;
      margin: 0 auto;
      background: #16213e;
      color: #f0f4f8;
      border: 1px solid #28385e;
      border-radius: 16px;
      padding: 16px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
    }

    #crash-section.is-open {
      display: block;
    }

    .crash-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }

    .crash-top {
      flex: 1;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #0f172a;
      padding: 10px 12px;
      border-radius: 10px;
      font-weight: 700;
      margin-left: 8px;
    }

    .crash-bal {
      color: #38bdf8;
    }

    .close-crash-btn {
      padding: 10px 12px;
      border: none;
      border-radius: 10px;
      background: #334155;
      color: #f8fafc;
      font-weight: 700;
      cursor: pointer;
    }

    .crash-screen {
      height: 175px;
      background: radial-gradient(circle at bottom left, #1d3557, #0b1020);
      border-radius: 12px;
      position: relative;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      margin-bottom: 12px;
      border: 1px solid #2b3a67;
    }

    .crash-mult {
      font-size: 38px;
      font-weight: 800;
      color: #4ade80;
      z-index: 2;
    }

    .crash-mult.is-crashed {
      color: #f87171;
    }

    .crash-status {
      font-size: 13px;
      color: #cbd5e1;
      margin-top: 4px;
      z-index: 2;
    }

    .crash-plane {
      position: absolute;
      left: 16px;
      bottom: 16px;
      font-size: 26px;
      transition: transform 0.1s linear;
    }

    .crash-controls {
      display: grid;
      gap: 10px;
    }

    #crash-section input {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid #334155;
      background: #0f172a;
      color: #fff;
      font-size: 15px;
    }

    .crash-btns {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    #crashStartBtn {
      padding: 11px;
      border: none;
      border-radius: 10px;
      font-weight: 700;
      cursor: pointer;
      background: #22c55e;
      color: #052e16;
    }

    #crashCashBtn {
      padding: 11px;
      border: none;
      border-radius: 10px;
      font-weight: 700;
      cursor: pointer;
      background: #f59e0b;
      color: #271600;
    }

    #crash-section button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    #crashLog {
      margin-top: 10px;
      font-size: 13px;
      color: #94a3b8;
      text-align: center;
      min-height: 18px;
    }
  </style>
</head>
<body>
  <div class="page-wrap">
    <!-- محتوى الصفحة الرئيسي -->
    <div class="main-card">
      <h1 class="main-title">⚽ Bet&amp;Win</h1>
      <p class="main-desc">
        مرحباً بك في صفحة الواب. اضغط على زر لعبة الطائرة أدناه لفتحها وقت الحاجة دون أن تشغل مساحة دائمة أعلى الصفحة.
      </p>
      <button type="button" class="toggle-btn" id="toggleCrashBtn" onclick="toggleCrashGame()">
        ✈️ لعبة الطائرة
      </button>
    </div>

    <!-- قسم لعبة الطائرة المخفي افتراضياً -->
    <section id="crash-section" aria-label="لعبة الطائرة">
      <div class="crash-header">
        <div class="crash-top">
          <span>✈️ لعبة الطائرة</span>
          <span class="crash-bal">الرصيد: <span id="crashBalance">1000.00</span></span>
        </div>
        <button type="button" class="close-crash-btn" onclick="toggleCrashGame(false)">إخفاء</button>
      </div>

      <div class="crash-screen">
        <div class="crash-plane" id="crashPlane">✈️</div>
        <div class="crash-mult" id="crashMult">1.00x</div>
        <div class="crash-status" id="crashStatus">أدخل المبلغ ثم اضغط إقلاع</div>
      </div>

      <div class="crash-controls">
        <input type="number" id="crashStake" value="50" min="1" step="1" placeholder="مبلغ الرهان" />
        <div class="crash-btns">
          <button type="button" id="crashStartBtn" onclick="crashStartRound()">🚀 إقلاع</button>
          <button type="button" id="crashCashBtn" onclick="crashCashOut()" disabled>💸 سحب</button>
        </div>
      </div>

      <div id="crashLog"></div>
    </section>
  </div>

  <script>
    (() => {
      const tgApp = window.Telegram?.WebApp;
      if (tgApp) tgApp.expand();

      let bal = Number(localStorage.getItem("betwin_crash_bal") || 1000);
      let active = false;
      let mult = 1.00;
      let crashAt = 1.00;
      let bet = 0;
      let loopId = null;

      const sectionEl = document.getElementById("crash-section");
      const toggleBtn = document.getElementById("toggleCrashBtn");
      const balEl = document.getElementById("crashBalance");
      const multEl = document.getElementById("crashMult");
      const statusEl = document.getElementById("crashStatus");
      const planeEl = document.getElementById("crashPlane");
      const stakeEl = document.getElementById("crashStake");
      const startBtn = document.getElementById("crashStartBtn");
      const cashBtn = document.getElementById("crashCashBtn");
      const logEl = document.getElementById("crashLog");

      window.toggleCrashGame = function (forceState) {
        const shouldOpen = typeof forceState === "boolean"
          ? forceState
          : !sectionEl.classList.contains("is-open");

        sectionEl.classList.toggle("is-open", shouldOpen);
        toggleBtn.textContent = shouldOpen ? "🔽 إغلاق لعبة الطائرة" : "✈️ لعبة الطائرة";
      };

      function syncBal() {
        bal = Math.max(0, Number(bal.toFixed(2)));
        balEl.textContent = bal.toFixed(2);
        localStorage.setItem("betwin_crash_bal", String(bal));
      }

      function pickCrashPoint() {
        const r = Math.random();
        if (r < 0.10) return Number((1.00 + Math.random() * 0.20).toFixed(2));
        if (r < 0.65) return Number((1.21 + Math.random() * 1.40).toFixed(2));
        if (r < 0.90) return Number((2.61 + Math.random() * 3.00).toFixed(2));
        return Number((5.61 + Math.random() * 6.50).toFixed(2));
      }

      function sendToBot(payload) {
        if (tgApp && tgApp.initDataUnsafe?.user) {
          tgApp.sendData(JSON.stringify(payload));
        }
      }

      window.crashStartRound = function () {
        if (active) return;
        bet = Number(stakeEl.value);
        if (!bet || bet <= 0 || bet > bal) {
          logEl.textContent = "❌ مبلغ غير صالح أو يتجاوز الرصيد.";
          return;
        }

        bal -= bet;
        syncBal();
        active = true;
        mult = 1.00;
        crashAt = pickCrashPoint();

        startBtn.disabled = true;
        cashBtn.disabled = false;
        stakeEl.disabled = true;
        multEl.classList.remove("is-crashed");
        multEl.textContent = "1.00x";
        planeEl.style.transform = "translate(0px, 0px) rotate(0deg)";
        statusEl.textContent = "الطائرة في الجو... اسحب قبل السقوط!";
        logEl.textContent = "";

        loopId = setInterval(() => {
          const step = mult < 2 ? 0.03 : mult < 4 ? 0.06 : 0.11;
          mult = Number((mult + step).toFixed(2));
          multEl.textContent = mult.toFixed(2) + "x";

          const move = Math.min((mult - 1) * 32, 120);
          planeEl.style.transform = `translate(${move}px, -${move * 0.6}px) rotate(-18deg)`;

          if (mult >= crashAt) {
            clearInterval(loopId);
            active = false;
            cashBtn.disabled = true;
            startBtn.disabled = false;
            stakeEl.disabled = false;
            multEl.textContent = crashAt.toFixed(2) + "x";
            multEl.classList.add("is-crashed");
            statusEl.textContent = `💥 سقطت الطائرة عند ${crashAt.toFixed(2)}x`;
            logEl.textContent = `خسرت ${bet.toFixed(2)} — الرصيد: ${bal.toFixed(2)}`;

            sendToBot({
              type: "crash_loss",
              stake: bet,
              crashAt: crashAt,
              balance: bal
            });
          }
        }, 100);
      };

      window.crashCashOut = function () {
        if (!active) return;
        clearInterval(loopId);
        active = false;

        const win = Number((bet * mult).toFixed(2));
        bal += win;
        syncBal();

        cashBtn.disabled = true;
        startBtn.disabled = false;
        stakeEl.disabled = false;
        statusEl.textContent = `✅ سحبت على ${mult.toFixed(2)}x`;
        logEl.textContent = `ربحت ${win.toFixed(2)} — الرصيد: ${bal.toFixed(2)}`;

        sendToBot({
          type: "crash_win",
          stake: bet,
          multiplier: mult,
          winAmount: win,
          balance: bal
        });
      };

      syncBal();
    })();
  </script>
</body>
</html>
