<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Bet&amp;win — win340app</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    :root {
      --bg: #0b0f17;
      --card: #131a26;
      --card-2: #1a2436;
      --text: #f3f6fb;
      --muted: #94a3b8;
      --accent: #22c55e;
      --accent-2: #3b82f6;
      --danger: #ef4444;
      --border: rgba(255, 255, 255, 0.08);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      padding: 14px;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
    }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 14px;
      margin-bottom: 14px;
    }

    .brand {
      font-weight: 800;
      font-size: 18px;
      letter-spacing: 0.3px;
    }

    .brand span {
      color: var(--accent);
    }

    .balance-box {
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 6px 12px;
      font-size: 13px;
      font-weight: 700;
    }

    .section-title {
      font-size: 14px;
      color: var(--muted);
      margin: 12px 0 8px;
      font-weight: 700;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
    }

    .teams {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-weight: 700;
      font-size: 15px;
      margin-bottom: 10px;
    }

    .vs {
      font-size: 12px;
      color: var(--muted);
      background: var(--card-2);
      padding: 3px 8px;
      border-radius: 999px;
    }

    .odds-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .odd-btn {
      background: var(--card-2);
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 10px;
      padding: 10px 6px;
      cursor: pointer;
      font-weight: 700;
      font-size: 13px;
      transition: 0.15s ease;
    }

    .odd-btn.active {
      background: var(--accent-2);
      border-color: var(--accent-2);
      color: #fff;
    }

    .crash-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 10px;
    }

    .crash-mult {
      font-size: 22px;
      font-weight: 800;
      color: var(--accent);
    }

    .stakes-row {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      margin: 10px 0;
    }

    .stake-btn {
      background: var(--card-2);
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 10px;
      padding: 8px;
      font-weight: 700;
      cursor: pointer;
    }

    .stake-btn.active {
      border-color: var(--accent);
      color: var(--accent);
    }

    input[type="number"] {
      width: 100%;
      background: var(--card-2);
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 15px;
      font-weight: 700;
      margin-bottom: 10px;
    }

    .summary {
      display: flex;
      justify-content: space-between;
      font-size: 13px;
      color: var(--muted);
      margin-bottom: 12px;
    }

    .summary strong {
      color: var(--text);
    }

    .submit-btn {
      width: 100%;
      background: var(--accent);
      color: #07130b;
      border: none;
      border-radius: 12px;
      padding: 13px;
      font-size: 15px;
      font-weight: 800;
      cursor: pointer;
    }

    .status-msg {
      margin-top: 10px;
      font-size: 13px;
      text-align: center;
      color: var(--muted);
      min-height: 18px;
    }
  </style>
</head>
<body>
  <div class="topbar">
    <div class="brand">Bet<span>&amp;win</span></div>
    <div class="balance-box">الرصيد: <span id="balanceVal">1000.00</span></div>
  </div>

  <div class="section-title">المباريات المفتوحة</div>
  <div id="matchesList"></div>

  <div class="section-title">لعبة سريعة (Crash)</div>
  <div class="card">
    <div class="crash-bar">
      <span>مضاعف الجولة الحالية</span>
      <span class="crash-mult" id="crashMult">1.85x</span>
    </div>
    <button class="odd-btn" id="crashPickBtn" style="width: 100%;" onclick="selectCrash()">
      اختيار Crash (1.85x)
    </button>
  </div>

  <div class="section-title">قسيمة الرهان</div>
  <div class="card">
    <div class="stakes-row">
      <button class="stake-btn" onclick="setStake(50, this)">50</button>
      <button class="stake-btn active" onclick="setStake(100, this)">100</button>
      <button class="stake-btn" onclick="setStake(250, this)">250</button>
      <button class="stake-btn" onclick="setStake(500, this)">500</button>
    </div>

    <input id="amountInput" type="number" min="1" step="1" value="100" oninput="syncAmountFromInput()" />

    <div class="summary">
      <span>الاختيار: <strong id="selectedLabel">لم يُحدد</strong></span>
      <span>الربح المتوقع: <strong id="payoutVal">0.00</strong></span>
    </div>

    <button class="submit-btn" onclick="submitBet()">تأكيد وإرسال الرهان</button>
    <div class="status-msg" id="statusMsg"></div>
  </div>

  <script>
    const tg = window.Telegram && window.Telegram.WebApp ? window.Telegram.WebApp : null;
    if (tg) {
      tg.ready();
      tg.expand();
    }

    const params = new URLSearchParams(window.location.search);
    const initialBalance = parseFloat(params.get("balance"));
    let balance = !isNaN(initialBalance) && initialBalance >= 0 ? initialBalance : 1000.0;
    let stake = 100.0;
    let selectedBet = null;

    const matches = [
      { id: "m1", teamA: "Real Madrid", teamB: "Barcelona", odds: { "1": 2.10, "X": 3.40, "2": 3.10 } },
      { id: "m2", teamA: "Arsenal", teamB: "Liverpool", odds: { "1": 2.45, "X": 3.30, "2": 2.75 } }
    ];

    function updateHeaderAndSummary() {
      document.getElementById("balanceVal").textContent = balance.toFixed(2);
      const labelEl = document.getElementById("selectedLabel");
      const payoutEl = document.getElementById("payoutVal");

      if (!selectedBet) {
        labelEl.textContent = "لم يُحدد";
        payoutEl.textContent = "0.00";
        return;
      }

      labelEl.textContent = `${selectedBet.title} (${selectedBet.choice}) @ ${selectedBet.odd.toFixed(2)}`;
      const validStake = isNaN(stake) || stake <= 0 ? 0 : stake;
      payoutEl.textContent = (validStake * selectedBet.odd).toFixed(2);
    }

    function renderMatches() {
      const container = document.getElementById("matchesList");
      container.innerHTML = "";

      matches.forEach((m) => {
        const card = document.createElement("div");
        card.className = "card";
        card.innerHTML = `
          <div class="teams">
            <span>${m.teamA}</span>
            <span class="vs">VS</span>
            <span>${m.teamB}</span>
          </div>
          <div class="odds-grid">
            <button class="odd-btn" data-key="${m.id}_1" onclick="selectMatch('${m.id}', '${m.teamA} vs ${m.teamB}', '1', ${m.odds["1"]}, this)">1 (${m.odds["1"].toFixed(2)})</button>
            <button class="odd-btn" data-key="${m.id}_X" onclick="selectMatch('${m.id}', '${m.teamA} vs ${m.teamB}', 'X', ${m.odds["X"]}, this)">X (${m.odds["X"].toFixed(2)})</button>
            <button class="odd-btn" data-key="${m.id}_2" onclick="selectMatch('${m.id}', '${m.teamA} vs ${m.teamB}', '2', ${m.odds["2"]}, this)">2 (${m.odds["2"].toFixed(2)})</button>
          </div>
        `;
        container.appendChild(card);
      });
    }

    function clearActiveSelections() {
      document.querySelectorAll(".odd-btn").forEach((btn) => btn.classList.remove("active"));
    }

    function selectMatch(matchId, title, choice, odd, btnEl) {
      clearActiveSelections();
      btnEl.classList.add("active");
      selectedBet = { match_id: matchId, title, choice, odd };
      updateHeaderAndSummary();
    }

    function selectCrash() {
      clearActiveSelections();
      const btn = document.getElementById("crashPickBtn");
      btn.classList.add("active");
      selectedBet = { match_id: "crash", title: "Crash Round", choice: "CASH_OUT", odd: 1.85 };
      updateHeaderAndSummary();
    }

    function setStake(val, btnEl) {
      stake = val;
      document.getElementById("amountInput").value = val;
      document.querySelectorAll(".stake-btn").forEach((b) => b.classList.remove("active"));
      if (btnEl) btnEl.classList.add("active");
      updateHeaderAndSummary();
    }

    function syncAmountFromInput() {
      const val = parseFloat(document.getElementById("amountInput").value);
      stake = !isNaN(val) && val > 0 ? val : 0;
      updateHeaderAndSummary();
    }

    function submitBet() {
      const statusEl = document.getElementById("statusMsg");
      if (!selectedBet) {
        statusEl.textContent = "اختر مباراة أو Crash أولاً.";
        return;
      }
      if (!stake || stake <= 0) {
        statusEl.textContent = "أدخل مبلغاً صحيحاً أكبر من 0.";
        return;
      }
      if (stake > balance) {
        statusEl.textContent = "الرصيد غير كافٍ.";
        return;
      }

      const payload = JSON.stringify({
        match_id: selectedBet.match_id,
        choice: selectedBet.choice,
        amount: stake,
        odd: selectedBet.odd
      });

      if (tg && typeof tg.sendData === "function") {
        tg.sendData(payload);
        statusEl.textContent = "تم إرسال الرهان إلى البوت...";
      } else {
        statusEl.textContent = "تم تجهيز الرهان (افتح من تيليغرام للإرسال): " + payload;
      }
    }

    renderMatches();
    updateHeaderAndSummary();
  </script>
</body>
</html>
