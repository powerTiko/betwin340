<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bet&amp;Win Pro — منصة الرهان والألعاب (SXF)</title>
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
      padding: 16px 14px 40px;
    }

    .app-shell {
      max-width: 520px;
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
      flex-wrap: wrap;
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
      font-size: 19px;
      font-weight: 800;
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
      padding: 7px 11px;
      border-radius: 10px;
      font-size: 12.5px;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    .subtitle {
      margin: 0 0 14px;
      font-size: 13px;
      color: var(--ink-muted);
      line-height: 1.6;
    }

    .toolbar-3col {
      display: grid;
      grid-template-columns: 1fr 1fr auto;
      gap: 8px;
    }

    .btn-launch {
      padding: 11px 10px;
      border: none;
      border-radius: 11px;
      background: linear-gradient(135deg, #2563eb, #0284c7);
      color: #ffffff;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .btn-penalty-open {
      padding: 11px 10px;
      border: 1px solid rgba(16, 185, 129, 0.35);
      border-radius: 11px;
      background: rgba(16, 185, 129, 0.14);
      color: var(--emerald-hi);
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .btn-audio {
      padding: 11px 11px;
      border-radius: 11px;
      border: 1px solid var(--line);
      background: var(--bg-input);
      color: var(--ink);
      font-size: 12.5px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .btn-audio.is-muted {
      color: var(--crimson-hi);
      border-color: rgba(248, 113, 113, 0.35);
    }

    /* الأقسام القابلة للفتح والإغلاق */
    .collapsible-panel {
      display: none;
      border-color: var(--line-strong);
      background: linear-gradient(180deg, #152038 0%, #0d1424 100%);
    }

    .collapsible-panel.is-open {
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
      font-size: 15.5px;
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

    /* شريط الجولات الأخيرة في لعبة الكراش */
    .history-strip {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 6px;
      margin-bottom: 10px;
    }

    .history-tag {
      font-size: 11.5px;
      font-weight: 800;
      padding: 4px 8px;
      border-radius: 8px;
      background: var(--bg-input);
      border: 1px solid var(--line);
      color: var(--ink-muted);
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    .history-tag.high {
      color: var(--emerald-hi);
      border-color: rgba(52, 211, 153, 0.35);
    }

    .history-tag.low {
      color: var(--crimson-hi);
      border-color: rgba(248, 113, 113, 0.35);
    }

    .flight-deck {
      height: 180px;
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
      font-size: 38px;
      font-weight: 900;
      color: var(--emerald-hi);
      font-variant-numeric: tabular-nums;
      z-index: 2;
    }

    .mult-display.state-crash { color: var(--crimson-hi); }
    .mult-display.state-cash { color: var(--amber); }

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

    .grid-2inputs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 10px;
    }

    .field-wrap label {
      display: block;
      font-size: 11.5px;
      color: var(--ink-muted);
      margin-bottom: 4px;
      font-weight: 700;
    }

    .input-field {
      width: 100%;
      padding: 10px 11px;
      border-radius: 10px;
      border: 1px solid var(--line);
      background: var(--bg-input);
      color: var(--ink);
      font-size: 14.5px;
      font-weight: 700;
      font-variant-numeric: tabular-nums;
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

    /* لعبة ركلات الترجيح */
    .goal-box {
      background: linear-gradient(180deg, rgba(16, 185, 129, 0.14), rgba(6, 10, 20, 0.94));
      border: 1px solid rgba(52, 211, 153, 0.28);
      border-radius: 13px;
      padding: 14px;
      margin-bottom: 12px;
      text-align: center;
    }

    .goal-posts {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-top: 10px;
    }

    .zone-btn {
      padding: 12px 6px;
      border-radius: 10px;
      border: 1px solid rgba(56, 189, 248, 0.35);
      background: var(--bg-input);
      color: var(--ink);
      font-weight: 800;
      font-size: 13px;
      cursor: pointer;
      transition: background 0.14s ease, transform 0.1s ease;
    }

    .zone-btn:hover {
      background: rgba(37, 99, 235, 0.26);
      border-color: var(--sky);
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

    .bets-section-head {
      margin-top: 14px;
      border-top: 1px solid var(--line);
      padding-top: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 8px;
    }

    .bets-section-title {
      font-size: 13.5px;
      font-weight: 800;
      color: var(--ink);
    }

    .settle-mini-btns {
      display: flex;
      gap: 5px;
    }

    .btn-sim-win {
      padding: 5px 8px;
      border-radius: 7px;
      border: 1px solid rgba(52, 211, 153, 0.35);
      background: rgba(16, 185, 129, 0.14);
      color: var(--emerald-hi);
      font-size: 11px;
      font-weight: 800;
      cursor: pointer;
    }

    .btn-sim-lose {
      padding: 5px 8px;
      border-radius: 7px;
      border: 1px solid rgba(248, 113, 113, 0.35);
      background: rgba(239, 68, 68, 0.14);
      color: var(--crimson-hi);
      font-size: 11px;
      font-weight: 800;
      cursor: pointer;
    }

    .slip-list {
      display: grid;
      gap: 7px;
    }

    .slip-row {
      font-size: 12.5px;
      background: var(--bg-input);
      border: 1px solid var(--line);
      color: var(--ink);
      padding: 9px 11px;
      border-radius: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    .tag-status {
      font-size: 11px;
      font-weight: 800;
      padding: 3px 7px;
      border-radius: 6px;
      white-space: nowrap;
    }

    .tag-pending {
      background: rgba(245, 158, 11, 0.16);
      color: var(--amber);
    }

    .tag-won {
      background: rgba(16, 185, 129, 0.18);
      color: var(--emerald-hi);
    }

    .tag-lost {
      background: rgba(239, 68, 68, 0.18);
      color: var(--crimson-hi);
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- الهيدر الرئيسي -->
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
          <span class="badge-pro">SXF</span>
        </div>
        <div class="wallet-box"><span id="balHeader">1000.00</span> SXF</div>
      </div>

      <p class="subtitle">
        العملة: <strong>Saxo Frenc (SXF)</strong> — راهن على المباريات أو افتح لعبة الطائرة وركلات الترجيح عند الحاجة.
      </p>

      <div class="toolbar-3col">
        <button type="button" class="btn-launch" id="openCrashBtn" onclick="togglePanel('crash-panel', 'openCrashLabel', 'لعبة الطائرة')">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" aria-hidden="true">
            <path d="M22 2L11 13"></path>
            <path d="M22 2l-7 20-4-9-9-4 20-7z"></path>
          </svg>
          <span id="openCrashLabel">لعبة الطائرة</span>
        </button>

        <button type="button" class="btn-penalty-open" id="openPenaltyBtn" onclick="togglePanel('penalty-panel', 'openPenaltyLabel', 'ركلات الترجيح')">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" aria-hidden="true">
            <circle cx="12" cy="12" r="9"></circle>
            <polyline points="12 7 12 12 15 15"></polyline>
          </svg>
          <span id="openPenaltyLabel">ركلات الترجيح</span>
        </button>

        <button type="button" class="btn-audio" id="audioToggleBtn" onclick="toggleAudio()">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" aria-hidden="true">
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
            <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
          </svg>
          <span id="audioLabel">صوت: مفعل</span>
        </button>
      </div>
    </header>

    <!-- قسم لعبة الطائرة (مخفي افتراضياً) -->
    <section id="crash-panel" class="panel collapsible-panel" aria-label="لعبة الطائرة">
      <div class="panel-head">
        <h2 class="panel-title">كراش الطائرة</h2>
        <button type="button" class="btn-hide" onclick="togglePanel('crash-panel', 'openCrashLabel', 'لعبة الطائرة', false)">إخفاء</button>
      </div>

      <div class="history-strip" id="crashHistoryStrip" aria-label="نتائج الجولات السابقة"></div>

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

      <div class="grid-2inputs">
        <div class="field-wrap">
          <label for="crashStake">مبلغ الرهان (SXF)</label>
          <input type="number" id="crashStake" class="input-field" value="50" min="1" step="1" />
        </div>
        <div class="field-wrap">
          <label for="autoCashoutInput">سحب تلقائي (اختياري)</label>
          <input type="number" id="autoCashoutInput" class="input-field" placeholder="مثال: 1.80" min="1.05" step="0.05" />
        </div>
      </div>

      <div class="crash-btn-pair">
        <button type="button" class="btn-takeoff" id="takeoffBtn" onclick="startCrashRound()">إقلاع</button>
        <button type="button" class="btn-cashout" id="cashoutBtn" onclick="cashOutRound()" disabled>سحب</button>
      </div>

      <div class="feedback-line" id="crashFeedback"></div>
    </section>

    <!-- لعبة إضافية: ركلات الترجيح (مخفية افتراضياً) -->
    <section id="penalty-panel" class="panel collapsible-panel" aria-label="ركلات الترجيح">
      <div class="panel-head">
        <h2 class="panel-title">ركلات الترجيح (مضاعف 1.90x)</h2>
        <button type="button" class="btn-hide" onclick="togglePanel('penalty-panel', 'openPenaltyLabel', 'ركلات الترجيح', false)">إخفاء</button>
      </div>

      <div class="goal-box">
        <div style="font-size: 13px; color: #cbd5e1;">اختر زاوية التسديد لتجاوز الحارس</div>
        <div class="goal-posts">
          <button type="button" class="zone-btn" onclick="shootPenalty('left')">الزاوية اليسرى</button>
          <button type="button" class="zone-btn" onclick="shootPenalty('center')">الوسط</button>
          <button type="button" class="zone-btn" onclick="shootPenalty('right')">الزاوية اليمنى</button>
        </div>
      </div>

      <div class="field-wrap" style="margin-bottom: 8px;">
        <label for="penaltyStake">مبلغ الركلة (SXF)</label>
        <input type="number" id="penaltyStake" class="input-field" value="30" min="1" step="1" />
      </div>

      <div class="feedback-line" id="penaltyFeedback"></div>
    </section>

    <!-- قسم رهان المباريات -->
    <section class="panel" aria-label="رهان المباريات">
      <div class="panel-head">
        <h2 class="panel-title">رهان المباريات</h2>
        <span class="wallet-box"><span id="balMatches">1000.00</span> SXF</span>
      </div>

      <div class="field-wrap" style="margin-bottom: 10px;">
        <label for="matchStake">مبلغ الرهان على المباراة (SXF)</label>
        <input type="number" id="matchStake" class="input-field" value="50" min="1" step="1" />
      </div>

      <div id="fixturesList"></div>
      <div class="feedback-line" id="matchFeedback"></div>

      <div class="bets-section-head">
        <span class="bets-section-title">رهاناتي وحالة التذاكر</span>
        <div class="settle-mini-btns">
          <button type="button" class="btn-sim-win" onclick="settleLastPending('won')">حسم: رابح</button>
          <button type="button" class="btn-sim-lose" onclick="settleLastPending('lost')">حسم: خاسر</button>
        </div>
      </div>
      <div class="slip-list" id="slipHistory"></div>
    </section>
  </div>

  <script>
    (() => {
      const CURRENCY = "SXF";
      const tg = window.Telegram?.WebApp;
      if (tg) tg.expand();

      const FALLBACK_FIXTURES = [
        { id: 1, league: "دوري الأبطال", teams: "ريال مدريد × برشلونة", odds: { "1": 2.15, "X": 3.40, "2": 3.10 } },
        { id: 2, league: "الدوري الإنجليزي", teams: "مانشستر سيتي × أرسنال", odds: { "1": 1.95, "X": 3.55, "2": 3.70 } },
        { id: 3, league: "الدوري الإيطالي", teams: "إنتر ميلان × ميلان", odds: { "1": 2.30, "X": 3.25, "2": 3.05 } }
      ];

      let fixtures = [...FALLBACK_FIXTURES];
      let balance = Number(localStorage.getItem("betwin_sxf_balance") || 1000);
      let betsList = JSON.parse(localStorage.getItem("betwin_sxf_bets") || "[]");
      let crashHistory = JSON.parse(localStorage.getItem("betwin_sxf_crash_hist") || "[1.85, 3.40, 1.12, 2.65, 4.90]");
      let soundOn = localStorage.getItem("betwin_sxf_sound") !== "off";
      let audioCtx = null;

      let inFlight = false;
      let mult = 1.00;
      let crashAt = 1.00;
      let activeStake = 0;
      let tickInterval = null;

      const audioToggleBtn = document.getElementById("audioToggleBtn");
      const audioLabel = document.getElementById("audioLabel");
      const balHeaderEl = document.getElementById("balHeader");
      const balMatchesEl = document.getElementById("balMatches");
      const crashHistoryStripEl = document.getElementById("crashHistoryStrip");
      const multDisplayEl = document.getElementById("multDisplay");
      const flightCaptionEl = document.getElementById("flightCaption");
      const craftMarkerEl = document.getElementById("craftMarker");
      const crashStakeEl = document.getElementById("crashStake");
      const autoCashoutEl = document.getElementById("autoCashoutInput");
      const takeoffBtn = document.getElementById("takeoffBtn");
      const cashoutBtn = document.getElementById("cashoutBtn");
      const crashFeedbackEl = document.getElementById("crashFeedback");
      const penaltyStakeEl = document.getElementById("penaltyStake");
      const penaltyFeedbackEl = document.getElementById("penaltyFeedback");
      const fixturesListEl = document.getElementById("fixturesList");
      const matchStakeEl = document.getElementById("matchStake");
      const matchFeedbackEl = document.getElementById("matchFeedback");
      const slipHistoryEl = document.getElementById("slipHistory");

      function fmt(val) {
        return `${Number(val).toFixed(2)} ${CURRENCY}`;
      }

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
        audioLabel.textContent = soundOn ? "صوت: مفعل" : "صوت: مكتوم";
        audioToggleBtn.classList.toggle("is-muted", !soundOn);
        localStorage.setItem("betwin_sxf_sound", soundOn ? "on" : "off");
      }

      window.toggleAudio = function () {
        soundOn = !soundOn;
        renderAudioState();
        if (soundOn) soundPlaceBet();
      };

      function persistState() {
        balance = Math.max(0, Number(balance.toFixed(2)));
        balHeaderEl.textContent = balance.toFixed(2);
        balMatchesEl.textContent = balance.toFixed(2);
        localStorage.setItem("betwin_sxf_balance", String(balance));
        localStorage.setItem("betwin_sxf_bets", JSON.stringify(betsList.slice(-20)));
        localStorage.setItem("betwin_sxf_crash_hist", JSON.stringify(crashHistory.slice(-10)));
      }

      function pushBotPayload(payload) {
        if (tg && tg.initDataUnsafe?.user) {
          tg.sendData(JSON.stringify(payload));
        }
      }

      window.togglePanel = function (panelId, labelId, defaultText, forceOpen) {
        const panel = document.getElementById(panelId);
        const label = document.getElementById(labelId);
        if (!panel || !label) return;
        const shouldOpen = typeof forceOpen === "boolean" ? forceOpen : !panel.classList.contains("is-open");
        panel.classList.toggle("is-open", shouldOpen);
        label.textContent = shouldOpen ? `إغلاق ${defaultText}` : defaultText;
        if (shouldOpen) getAudioCtx();
      };

      function renderCrashHistory() {
        crashHistoryStripEl.innerHTML = crashHistory.slice(-8).reverse().map(val => {
          const num = Number(val).toFixed(2);
          const cls = val >= 2.0 ? "high" : val < 1.3 ? "low" : "";
          return `<span class="history-tag ${cls}">${num}x</span>`;
        }).join("");
      }

      function renderBetsSlip() {
        if (!betsList.length) {
          slipHistoryEl.innerHTML = `<div class="slip-row"><span style="color: var(--ink-muted);">لا توجد تذاكر رهان بعد.</span></div>`;
          return;
        }
        const statusLabels = {
          pending: ["قيد الانتظار", "tag-pending"],
          won: ["رابح", "tag-won"],
          lost: ["خاسر", "tag-lost"]
        };
        slipHistoryEl.innerHTML = betsList.slice().reverse().slice(0, 6).map(b => {
          const [txt, cls] = statusLabels[b.status] || ["قيد الانتظار", "tag-pending"];
          return `
            <div class="slip-row">
              <div>
                <strong>${b.match}</strong> — اختيار <strong>${b.pick}</strong> (${Number(b.odd).toFixed(2)}x)<br/>
                <span style="color: var(--ink-muted);">الرهان: ${fmt(b.stake)} | المحتمل: ${fmt(b.potentialWin)}</span>
              </div>
              <span class="tag-status ${cls}">${txt}</span>
            </div>
          `;
        }).join("");
      }

      window.settleLastPending = function (outcome) {
        const idx = [...betsList].reverse().findIndex(b => b.status === "pending");
        if (idx === -1) {
          matchFeedbackEl.style.color = "#94a3b8";
          matchFeedbackEl.textContent = "لا توجد تذاكر قيد الانتظار لحسمها.";
          return;
        }
        const realIdx = betsList.length - 1 - idx;
        const target = betsList[realIdx];
        target.status = outcome;

        if (outcome === "won") {
          const payout = Number((target.stake * target.odd).toFixed(2));
          balance += payout;
          soundCashout();
          matchFeedbackEl.style.color = "#34d399";
          matchFeedbackEl.textContent = `تذكرة رابحة في (${target.match}) — تمت إضافة ${fmt(payout)} إلى رصيدك.`;
        } else {
          soundCrash();
          matchFeedbackEl.style.color = "#f87171";
          matchFeedbackEl.textContent = `تذكرة خاسرة في (${target.match}) — لم يُضف ربح.`;
        }
        persistState();
        renderBetsSlip();
      };

      window.placeFixtureBet = function (fixtureId, pick, odd) {
        const fixture = fixtures.find(f => f.id === fixtureId);
        if (!fixture) return;

        const stake = Number(matchStakeEl.value);
        if (!stake || stake <= 0 || stake > balance) {
          matchFeedbackEl.style.color = "#f87171";
          matchFeedbackEl.textContent = "مبلغ الرهان غير صالح أو يتجاوز رصيدك.";
          return;
        }

        balance -= stake;
        const potentialWin = Number((stake * odd).toFixed(2));
        betsList.push({
          match: fixture.teams,
          pick,
          odd,
          stake,
          potentialWin,
          status: "pending"
        });
        persistState();
        renderBetsSlip();
        soundPlaceBet();

        matchFeedbackEl.style.color = "#34d399";
        matchFeedbackEl.textContent = `تم تسجيل رهان ${fmt(stake)} على [${pick}] في ${fixture.teams} — الربح المحتمل: ${fmt(potentialWin)}`;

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
        fixturesListEl.innerHTML = fixtures.map(f => `
          <div class="fixture-card">
            <div class="fixture-top">
              <span>${f.league || "مباراة"}</span>
              <span>1 × 2</span>
            </div>
            <div class="fixture-teams">${f.teams}</div>
            <div class="odds-3col">
              <button type="button" class="odd-tile" onclick="placeFixtureBet(${f.id}, '1', ${Number(f.odds["1"])})">
                <span class="odd-code">الأول (1)</span>
                <span class="odd-num">${Number(f.odds["1"]).toFixed(2)}</span>
              </button>
              <button type="button" class="odd-tile" onclick="placeFixtureBet(${f.id}, 'X', ${Number(f.odds["X"])})">
                <span class="odd-code">تعادل (X)</span>
                <span class="odd-num">${Number(f.odds["X"]).toFixed(2)}</span>
              </button>
              <button type="button" class="odd-tile" onclick="placeFixtureBet(${f.id}, '2', ${Number(f.odds["2"])})">
                <span class="odd-code">الثاني (2)</span>
                <span class="odd-num">${Number(f.odds["2"]).toFixed(2)}</span>
              </button>
            </div>
          </div>
        `).join("");
      }

      async function loadMatchesJsonIfAvailable() {
        try {
          const res = await fetch("./matches.json", { cache: "no-store" });
          if (!res.ok) return;
          const data = await res.json();
          if (Array.isArray(data) && data.length > 0) {
            fixtures = data;
            renderFixtures();
          }
        } catch (_) {
          // الإبقاء على القائمة الافتراضية عند الفتح المحلي أو غياب الملف
        }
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

        const autoTarget = Number(autoCashoutEl.value);

        balance -= activeStake;
        persistState();
        soundTakeoff();

        inFlight = true;
        mult = 1.00;
        crashAt = rollCrashPoint();

        takeoffBtn.disabled = true;
        cashoutBtn.disabled = false;
        crashStakeEl.disabled = true;
        autoCashoutEl.disabled = true;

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

          if (autoTarget >= 1.05 && mult >= autoTarget && mult < crashAt) {
            window.cashOutRound();
            return;
          }

          if (mult >= crashAt) {
            clearInterval(tickInterval);
            inFlight = false;
            cashoutBtn.disabled = true;
            takeoffBtn.disabled = false;
            crashStakeEl.disabled = false;
            autoCashoutEl.disabled = false;

            soundCrash();
            crashHistory.push(crashAt);
            persistState();
            renderCrashHistory();

            multDisplayEl.textContent = crashAt.toFixed(2) + "x";
            multDisplayEl.classList.add("state-crash");
            flightCaptionEl.textContent = `تحطمت الطائرة عند ${crashAt.toFixed(2)}x`;
            crashFeedbackEl.style.color = "#f87171";
            crashFeedbackEl.textContent = `خسرت ${fmt(activeStake)} — رصيدك: ${fmt(balance)}`;

            pushBotPayload({
              type: "crash_loss",
              stake: activeStake,
              crashAt,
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
        crashHistory.push(mult);
        persistState();
        renderCrashHistory();

        cashoutBtn.disabled = true;
        takeoffBtn.disabled = false;
        crashStakeEl.disabled = false;
        autoCashoutEl.disabled = false;

        multDisplayEl.classList.add("state-cash");
        flightCaptionEl.textContent = `تم السحب على ${mult.toFixed(2)}x`;
        crashFeedbackEl.style.color = "#34d399";
        crashFeedbackEl.textContent = `ربحت ${fmt(win)} — رصيدك: ${fmt(balance)}`;

        pushBotPayload({
          type: "crash_win",
          stake: activeStake,
          multiplier: mult,
          winAmount: win,
          balance
        });
      };

      window.shootPenalty = function (chosenZone) {
        const stake = Number(penaltyStakeEl.value);
        if (!stake || stake <= 0 || stake > balance) {
          penaltyFeedbackEl.style.color = "#f87171";
          penaltyFeedbackEl.textContent = "مبلغ الركلة غير صالح أو يتجاوز رصيدك.";
          return;
        }

        const zones = ["left", "center", "right"];
        const keeperZone = zones[Math.floor(Math.random() * zones.length)];
        const scored = chosenZone !== keeperZone;

        balance -= stake;
        if (scored) {
          const payout = Number((stake * 1.90).toFixed(2));
          balance += payout;
          persistState();
          soundCashout();
          penaltyFeedbackEl.style.color = "#34d399";
          penaltyFeedbackEl.textContent = `هدف! تجاوزت الحارس وربحت ${fmt(payout)} — الرصيد: ${fmt(balance)}`;
          pushBotPayload({
            type: "crash_win",
            stake,
            multiplier: 1.90,
            winAmount: payout,
            balance
          });
        } else {
          persistState();
          soundCrash();
          penaltyFeedbackEl.style.color = "#f87171";
          penaltyFeedbackEl.textContent = `تصدى الحارس للكرة! خسرت ${fmt(stake)} — الرصيد: ${fmt(balance)}`;
          pushBotPayload({
            type: "crash_loss",
            stake,
            crashAt: 1.00,
            balance
          });
        }
      };

      renderAudioState();
      renderCrashHistory();
      renderFixtures();
      renderBetsSlip();
      persistState();
      loadMatchesJsonIfAvailable();
    })();
  </script>
</body>
</html>
