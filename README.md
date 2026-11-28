<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bet&amp;Win Pro — منصة الرهان والألعاب</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    :root {
      --bg-canvas: #060911;
      --bg-surface: #0d1322;
      --bg-card: #121a2e;
      --bg-input: #090e1a;
      --line: rgba(148, 163, 184, 0.14);
      --line-strong: rgba(56, 189, 248, 0.34);
      --ink: #f8fafc;
      --ink-muted: #94a3b8;
      --sky: #38bdf8;
      --blue: #2563eb;
      --emerald: #10b981;
      --emerald-hi: #34d399;
      --amber: #f59e0b;
      --crimson: #ef4444;
      --crimson-hi: #f87171;
    }

    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background:
        radial-gradient(circle at 12% 8%, rgba(37, 99, 235, 0.14), transparent 36%),
        radial-gradient(circle at 88% 16%, rgba(16, 185, 129, 0.09), transparent 36%),
        var(--bg-canvas);
      color: var(--ink);
      padding: 16px 14px 36px;
    }

    .app-shell {
      max-width: 500px;
      margin: 0 auto;
    }

    .panel {
      background: var(--bg-card);
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 16px;
      margin-bottom: 16px;
      box-shadow: 0 18px 38px rgba(0, 0, 0, 0.48);
    }

    .top-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 10px;
    }

    .brand-group {
      display: flex;
      align-items: center;
      gap: 9px;
    }

    .brand-mark {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: linear-gradient(135deg, #1d4ed8, #0ea5e9);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      color: #ffffff;
      flex-shrink: 0;
    }

    .brand-name {
      margin: 0;
      font-size: 20px;
      font-weight: 800;
      letter-spacing: -0.2px;
    }

    .badge-pro {
      font-size: 10.5px;
      font-weight: 800;
      letter-spacing: 0.6px;
      padding: 3px 8px;
      border-radius: 6px;
      background: rgba(56, 189, 248, 0.14);
      color: var(--sky);
      border: 1px solid rgba(56, 189, 248, 0.3);
    }

    .wallet-box {
      background: var(--bg-input);
      border: 1px solid var(--line-strong);
      color: var(--sky);
      padding: 7px 12px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    .subtitle {
      margin: 0 0 14px;
      font-size: 13.5px;
      color: var(--ink-muted);
      line-height: 1.6;
    }

    .toolbar-grid {
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 10px;
    }

    .btn-launch {
      padding: 12px 14px;
      border: none;
      border-radius: 11px;
      background: linear-gradient(135deg, #2563eb, #0284c7);
      color: #ffffff;
      font-size: 14px;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: filter 0.15s ease, transform 0.1s ease;
    }

    .btn-launch:hover {
      filter: brightness(1.08);
    }

    .btn-launch:active {
      transform: scale(0.99);
    }

    .btn-audio {
      padding: 12px 13px;
      border-radius: 11px;
      border: 1px solid var(--line);
      background: var(--bg-input);
      color: var(--ink);
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 7px;
    }

    .btn-audio.is-muted {
      color: var(--crimson-hi);
      border-color: rgba(248, 113, 113, 0.35);
    }

    /* قسم لعبة الطائرة (مخفي افتراضياً حتى الضغط على زر الفتح) */
    #crash-panel {
      display: none;
      border-color: var(--line-strong);
      background: linear-gradient(180deg, #152038 0%, #0d1424 100%);
    }

    #crash-panel.is-open {
      display: block;
      animation: revealPanel 0.2s ease;
    }

    @keyframes revealPanel {
      from { opacity: 0; transform: translateY(-6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .panel-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 12px;
    }

    .panel-title {
      margin: 0;
      font-size: 16px;
      font-weight: 800;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .btn-hide {
      padding: 6px 11px;
      border-radius: 8px;
      border: 1px solid var(--line);
      background: var(--bg-input);
      color: var(--ink-muted);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }

    .flight-deck {
      height: 185px;
      border-radius: 13px;
      border: 1px solid rgba(56, 189, 248, 0.2);
      background:
        linear-gradient(rgba(56, 189, 248, 0.045) 1px, transparent 1px),
        linear-gradient(90deg, rgba(56, 189, 248, 0.045) 1px, transparent 1px),
        radial-gradient(circle at 18% 85%, rgba(37, 99, 235, 0.22), #060a14 74%);
      background-size: 24px 24px, 24px 24px, 100% 100%;
      position: relative;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      margin-bottom: 12px;
    }

    .mult-display {
      font-size: 40px;
      font-weight: 900;
      color: var(--emerald-hi);
      font-variant-numeric: tabular-nums;
      z-index: 2;
    }

    .mult-display.state-crash {
      color: var(--crimson-hi);
    }

    .mult-display.state-cash {
      color: var(--amber);
    }

    .flight-caption {
      margin-top: 6px;
      font-size: 13px;
      color: #cbd5e1;
      z-index: 2;
    }

    .craft-marker {
      position: absolute;
      left: 18px;
      bottom: 18px;
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background: rgba(56, 189, 248, 0.14);
      border: 1px solid rgba(56, 189, 248, 0.45);
      color: var(--sky);
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.09s linear;
    }

    .input-field {
      width: 100%;
      padding: 11px 12px;
      border-radius: 10px;
      border: 1px solid var(--line);
      background: var(--bg-input);
      color: var(--ink);
      font-size: 15px;
      font-weight: 700;
      margin-bottom: 10px;
    }

    .input-field:focus {
      outline: none;
      border-color: var(--sky);
    }

    .crash-btn-pair {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .btn-takeoff {
      padding: 12px;
      border: none;
      border-radius: 10px;
      background: linear-gradient(135deg, #10b981, #059669);
      color: #032218;
      font-weight: 800;
      font-size: 14px;
      cursor: pointer;
    }

    .btn-cashout {
      padding: 12px;
      border: none;
      border-radius: 10px;
      background: linear-gradient(135deg, #fbbf24, #d97706);
      color: #241300;
      font-weight: 800;
      font-size: 14px;
      cursor: pointer;
    }

    button:disabled {
      opacity: 0.42;
      cursor: not-allowed;
    }

    .feedback-line {
      margin-top: 10px;
      font-size: 13px;
      color: var(--ink-muted);
      text-align: center;
      min-height: 18px;
    }

    /* قسم رهان المباريات */
    .fixture-card {
      background: var(--bg-surface);
      border: 1px solid var(--line);
      border-radius: 13px;
      padding: 12px;
      margin-bottom: 10px;
    }

    .fixture-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 11.5px;
      font-weight: 700;
      color: var(--sky);
      margin-bottom: 5px;
    }

    .fixture-teams {
      font-size: 15px;
      font-weight: 800;
      color: var(--ink);
      margin-bottom: 10px;
    }

    .odds-3col {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .odd-tile {
      background: var(--bg-card);
      border: 1px solid var(--line);
      border-radius: 10px;
      padding: 9px 6px;
      color: var(--ink);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      transition: background 0.14s ease, border-color 0.14s ease;
    }

    .odd-tile:hover {
      background: rgba(37, 99, 235, 0.2);
      border-color: var(--sky);
    }

    .odd-code {
      font-size: 11.5px;
      font-weight: 700;
      color: var(--ink-muted);
    }

    .odd-num {
      font-size: 14.5px;
      font-weight: 900;
      color: var(--emerald-hi);
      font-variant-numeric: tabular-nums;
    }

    .slip-list {
      margin-top: 12px;
      border-top: 1px solid var(--line);
      padding-top: 10px;
      display: grid;
      gap: 6px;
    }

    .slip-row {
      font-size: 12.5px;
      background: rgba(16, 185, 129, 0.09);
      border: 1px solid rgba(16, 185, 129, 0.24);
      color: #d1fae5;
      padding: 8px 10px;
      border-radius: 9px;
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- الهيدر الرئيسي وزر فتح لعبة الطائرة -->
    <header class="panel">
      <div class="top-header">
        <div class="brand-group">
          <span class="brand-mark" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <circle cx="12" cy="12" r="9"></circle>
              <path d="M12 7l4.5 3.3-1.7 5.2H9.2l-1.7-5.2L12 7z"></path>
            </svg>
          </span>
          <h1 class="brand-name">Bet&amp;Win</h1>
          <span class="badge-pro">PRO</span>
        </div>
        <div class="wallet-box">الرصيد: <span id="balHeader">1000.00</span></div>
      </div>

      <p class="subtitle">
        اختر نتيجتك في المباريات مباشرة، أو افتح لعبة الطائرة بالصوت عند الحاجة.
      </p>

      <div class="toolbar-grid">
        <button type="button" class="btn-launch" id="openCrashBtn" onclick="toggleCrashPanel()">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" aria-hidden="true">
            <path d="M22 2L11 13"></path>
            <path d="M22 2l-7 20-4-9-9-4 20-7z"></path>
          </svg>
          <span id="openCrashLabel">لعبة الطائرة</span>
        </button>

        <button type="button" class="btn-audio" id="audioToggleBtn" onclick="toggleAudio()">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" aria-hidden="true">
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
            <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
            <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
          </svg>
          <span id="audioLabel">الصوت: مفعل</span>
        </button>
      </div>
    </header>

    <!-- قسم لعبة الطائرة (مخفي افتراضياً) -->
    <section id="crash-panel" class="panel" aria-label="لعبة الطائرة">
      <div class="panel-head">
        <h2 class="panel-title">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" aria-hidden="true">
            <path d="M22 2L11 13"></path>
            <path d="M22 2l-7 20-4-9-9-4 20-7z"></path>
          </svg>
          <span>كراش الطائرة</span>
        </h2>
        <button type="button" class="btn-hide" onclick="toggleCrashPanel(false)">إخفاء</button>
      </div>

      <div class="flight-deck">
        <div class="craft-marker" id="craftMarker" aria-hidden="true">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
            <path d="M22 2L11 13"></path>
            <path d="M22 2l-7 20-4-9-9-4 20-7z"></path>
          </svg>
        </div>
        <div class="mult-display" id="multDisplay">1.00x</div>
        <div class="flight-caption" id="flightCaption">أدخل المبلغ ثم اضغط إقلاع</div>
      </div>

      <input type="number" id="crashStake" class="input-field" value="50" min="1" step="1" placeholder="مبلغ رهان الطائرة" />

      <div class="crash-btn-pair">
        <button type="button" class="btn-takeoff" id="takeoffBtn" onclick="startCrashRound()">إقلاع</button>
        <button type="button" class="btn-cashout" id="cashoutBtn" onclick="cashOutRound()" disabled>سحب</button>
      </div>

      <div class="feedback-line" id="crashFeedback"></div>
    </section>

    <!-- قسم رهان المباريات -->
    <section class="panel" aria-label="رهان المباريات">
      <div class="panel-head">
        <h2 class="panel-title">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" aria-hidden="true">
            <rect x="3" y="5" width="18" height="14" rx="2"></rect>
            <line x1="12" y1="5" x2="12" y2="19"></line>
            <circle cx="12" cy="12" r="2.5"></circle>
          </svg>
          <span>رهان المباريات</span>
        </h2>
        <span class="wallet-box">الرصيد: <span id="balMatches">1000.00</span></span>
      </div>

      <input type="number" id="matchStake" class="input-field" value="50" min="1" step="1" placeholder="مبلغ الرهان على المباراة" />

      <div id="fixturesList"></div>
      <div class="feedback-line" id="matchFeedback"></div>
      <div class="slip-list" id="slipHistory"></div>
    </section>
  </div>

  <script>
    (() => {
      const tg = window.Telegram?.WebApp;
      if (tg) tg.expand();

      const FIXTURES = [
        { id: 1, league: "دوري الأبطال", teams: "ريال مدريد × برشلونة", odds: { "1": 2.15, "X": 3.40, "2": 3.10 } },
        { id: 2, league: "الدوري الإنجليزي", teams: "مانشستر سيتي × أرسنال", odds: { "1": 1.95, "X": 3.55, "2": 3.70 } },
        { id: 3, league: "الدوري الإيطالي", teams: "إنتر ميلان × ميلان", odds: { "1": 2.30, "X": 3.25, "2": 3.05 } }
      ];

      let balance = Number(localStorage.getItem("betwin_pro_balance") || 1000);
      let soundOn = localStorage.getItem("betwin_sound") !== "off";
      let audioCtx = null;

      let inFlight = false;
      let mult = 1.00;
      let crashAt = 1.00;
      let activeStake = 0;
      let tickInterval = null;

      const crashPanel = document.getElementById("crash-panel");
      const openCrashLabel = document.getElementById("openCrashLabel");
      const audioToggleBtn = document.getElementById("audioToggleBtn");
      const audioLabel = document.getElementById("audioLabel");
      const balHeaderEl = document.getElementById("balHeader");
      const balMatchesEl = document.getElementById("balMatches");
      const multDisplayEl = document.getElementById("multDisplay");
      const flightCaptionEl = document.getElementById("flightCaption");
      const craftMarkerEl = document.getElementById("craftMarker");
      const crashStakeEl = document.getElementById("crashStake");
      const takeoffBtn = document.getElementById("takeoffBtn");
      const cashoutBtn = document.getElementById("cashoutBtn");
      const crashFeedbackEl = document.getElementById("crashFeedback");
      const fixturesListEl = document.getElementById("fixturesList");
      const matchStakeEl = document.getElementById("matchStake");
      const matchFeedbackEl = document.getElementById("matchFeedback");
      const slipHistoryEl = document.getElementById("slipHistory");

      function getAudioCtx() {
        if (!soundOn) return null;
        if (!audioCtx) {
          const AudioContextClass = window.AudioContext || window.webkitAudioContext;
          if (AudioContextClass) audioCtx = new AudioContextClass();
        }
        if (audioCtx && audioCtx.state === "suspended") {
          audioCtx.resume().catch(() => {});
        }
        return audioCtx;
      }

      function tone(freq, duration, wave = "sine", vol = 0.08, delay = 0) {
        const ctx = getAudioCtx();
        if (!ctx) return;
        const t0 = ctx.currentTime + delay;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = wave;
        osc.frequency.setValueAtTime(freq, t0);
        gain.gain.setValueAtTime(vol, t0);
        gain.gain.exponentialRampToValueAtTime(0.0001, t0 + duration);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(t0);
        osc.stop(t0 + duration);
      }

      function soundTakeoff() {
        tone(310, 0.12, "triangle", 0.09, 0);
        tone(465, 0.14, "triangle", 0.09, 0.09);
        tone(620, 0.18, "sine", 0.08, 0.18);
      }

      function soundPulse(currentMult) {
        const hz = Math.min(400 + (currentMult - 1) * 140, 1080);
        tone(hz, 0.045, "sine", 0.035, 0);
      }

      function soundCashout() {
        tone(587.33, 0.11, "triangle", 0.1, 0);
        tone(783.99, 0.12, "triangle", 0.1, 0.09);
        tone(1046.5, 0.22, "sine", 0.11, 0.18);
      }

      function soundCrash() {
        tone(185, 0.18, "sawtooth", 0.12, 0);
        tone(110, 0.28, "sawtooth", 0.13, 0.12);
        tone(65, 0.35, "square", 0.09, 0.24);
      }

      function soundPlaceBet() {
        tone(520, 0.08, "triangle", 0.07, 0);
        tone(680, 0.11, "sine", 0.07, 0.07);
      }

      function renderAudioState() {
        audioLabel.textContent = soundOn ? "الصوت: مفعل" : "الصوت: مكتوم";
        audioToggleBtn.classList.toggle("is-muted", !soundOn);
        localStorage.setItem("betwin_sound", soundOn ? "on" : "off");
      }

      window.toggleAudio = function () {
        soundOn = !soundOn;
        renderAudioState();
        if (soundOn) soundPlaceBet();
      };

      function refreshBalances() {
        balance = Math.max(0, Number(balance.toFixed(2)));
        balHeaderEl.textContent = balance.toFixed(2);
        balMatchesEl.textContent = balance.toFixed(2);
        localStorage.setItem("betwin_pro_balance", String(balance));
      }

      function pushBotPayload(payload) {
        if (tg && tg.initDataUnsafe?.user) {
          tg.sendData(JSON.stringify(payload));
        }
      }

      window.toggleCrashPanel = function (forceOpen) {
        const shouldOpen = typeof forceOpen === "boolean"
          ? forceOpen
          : !crashPanel.classList.contains("is-open");
        crashPanel.classList.toggle("is-open", shouldOpen);
        openCrashLabel.textContent = shouldOpen ? "إغلاق لعبة الطائرة" : "لعبة الطائرة";
        if (shouldOpen) getAudioCtx();
      };

      function appendSlip(text) {
        const row = document.createElement("div");
        row.className = "slip-row";
        row.textContent = text;
        slipHistoryEl.prepend(row);
        while (slipHistoryEl.children.length > 4) {
          slipHistoryEl.removeChild(slipHistoryEl.lastChild);
        }
      }

      window.placeFixtureBet = function (fixtureId, pick, odd) {
        const fixture = FIXTURES.find(f => f.id === fixtureId);
        if (!fixture) return;

        const stake = Number(matchStakeEl.value);
        if (!stake || stake <= 0 || stake > balance) {
          matchFeedbackEl.style.color = "#f87171";
          matchFeedbackEl.textContent = "مبلغ الرهان غير صالح أو يتجاوز رصيدك.";
          return;
        }

        balance -= stake;
        refreshBalances();
        soundPlaceBet();

        const potentialWin = Number((stake * odd).toFixed(2));
        matchFeedbackEl.style.color = "#34d399";
        matchFeedbackEl.textContent = `تم تسجيل رهان ${stake.toFixed(2)} على [${pick}] في ${fixture.teams} (أودز ${odd}) — الربح المحتمل: ${potentialWin.toFixed(2)}`;
        appendSlip(`${fixture.teams} | اختيار ${pick} (${odd.toFixed(2)}x) | رهان ${stake.toFixed(2)}`);

        pushBotPayload({
          type: "match_bet",
          match: fixture.teams,
          pick,
          odd,
          stake,
          potentialWin,
          balance
        });
      };

      function renderFixtures() {
        fixturesListEl.innerHTML = FIXTURES.map(f => `
          <div class="fixture-card">
            <div class="fixture-top">
              <span>${f.league}</span>
              <span>1 × 2</span>
            </div>
            <div class="fixture-teams">${f.teams}</div>
            <div class="odds-3col">
              <button type="button" class="odd-tile" onclick="placeFixtureBet(${f.id}, '1', ${f.odds["1"]})">
                <span class="odd-code">الأول (1)</span>
                <span class="odd-num">${f.odds["1"].toFixed(2)}</span>
              </button>
              <button type="button" class="odd-tile" onclick="placeFixtureBet(${f.id}, 'X', ${f.odds["X"]})">
                <span class="odd-code">تعادل (X)</span>
                <span class="odd-num">${f.odds["X"].toFixed(2)}</span>
              </button>
              <button type="button" class="odd-tile" onclick="placeFixtureBet(${f.id}, '2', ${f.odds["2"]})">
                <span class="odd-code">الثاني (2)</span>
                <span class="odd-num">${f.odds["2"].toFixed(2)}</span>
              </button>
            </div>
          </div>
        `).join("");
      }

      function rollCrashPoint() {
        const r = Math.random();
        if (r < 0.10) return Number((1.00 + Math.random() * 0.20).toFixed(2));
        if (r < 0.65) return Number((1.21 + Math.random() * 1.40).toFixed(2));
        if (r < 0.90) return Number((2.61 + Math.random() * 3.00).toFixed(2));
        return Number((5.61 + Math.random() * 6.50).toFixed(2));
      }

      window.startCrashRound = function () {
        if (inFlight) return;
        activeStake = Number(crashStakeEl.value);
        if (!activeStake || activeStake <= 0 || activeStake > balance) {
          crashFeedbackEl.style.color = "#f87171";
          crashFeedbackEl.textContent = "مبلغ الرهان غير صالح أو يتجاوز رصيدك.";
          return;
        }

        balance -= activeStake;
        refreshBalances();
        soundTakeoff();

        inFlight = true;
        mult = 1.00;
        crashAt = rollCrashPoint();

        takeoffBtn.disabled = true;
        cashoutBtn.disabled = false;
        crashStakeEl.disabled = true;

        multDisplayEl.className = "mult-display";
        multDisplayEl.textContent = "1.00x";
        craftMarkerEl.style.transform = "translate(0px, 0px) rotate(0deg)";
        flightCaptionEl.textContent = "الطائرة في الجو... اضغط سحب قبل التحطم";
        crashFeedbackEl.textContent = "";

        tickInterval = setInterval(() => {
          const step = mult < 2 ? 0.03 : mult < 4 ? 0.06 : 0.11;
          mult = Number((mult + step).toFixed(2));
          multDisplayEl.textContent = mult.toFixed(2) + "x";
          soundPulse(mult);

          const shift = Math.min((mult - 1) * 34, 130);
          craftMarkerEl.style.transform = `translate(${shift}px, -${shift * 0.62}px) rotate(-18deg)`;

          if (mult >= crashAt) {
            clearInterval(tickInterval);
            inFlight = false;
            cashoutBtn.disabled = true;
            takeoffBtn.disabled = false;
            crashStakeEl.disabled = false;

            soundCrash();
            multDisplayEl.textContent = crashAt.toFixed(2) + "x";
            multDisplayEl.classList.add("state-crash");
            flightCaptionEl.textContent = `تحطمت الطائرة عند ${crashAt.toFixed(2)}x`;
            crashFeedbackEl.style.color = "#f87171";
            crashFeedbackEl.textContent = `خسرت ${activeStake.toFixed(2)} — رصيدك: ${balance.toFixed(2)}`;

            pushBotPayload({
              type: "crash_loss",
              stake: activeStake,
              crashAt: crashAt,
              balance
            });
          }
        }, 100);
      };

      window.cashOutRound = function () {
        if (!inFlight) return;
        clearInterval(tickInterval);
        inFlight = false;

        soundCashout();
        const win = Number((activeStake * mult).toFixed(2));
        balance += win;
        refreshBalances();

        cashoutBtn.disabled = true;
        takeoffBtn.disabled = false;
        crashStakeEl.disabled = false;

        multDisplayEl.classList.add("state-cash");
        flightCaptionEl.textContent = `تم السحب على ${mult.toFixed(2)}x`;
        crashFeedbackEl.style.color = "#34d399";
        crashFeedbackEl.textContent = `ربحت ${win.toFixed(2)} — رصيدك: ${balance.toFixed(2)}`;

        pushBotPayload({
          type: "crash_win",
          stake: activeStake,
          multiplier: mult,
          winAmount: win,
          balance
        });
      };

      renderAudioState();
      renderFixtures();
      refreshBalances();
    })();
  </script>
</body>
</html>
