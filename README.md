<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aplicativo do Motorista</title>
  <style>
    :root {
      --bg: #f1f5f9;
      --surface: #ffffff;
      --surface-alt: #f8fafc;
      --text: #0f172a;
      --muted: #64748b;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --success: #16a34a;
      --success-hover: #15803d;
      --danger: #dc2626;
      --danger-hover: #b91c1c;
      --warning: #d97706;
      --border: #e2e8f0;
      --radius: 14px;
      --shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.5;
      min-height: 100vh;
      padding-bottom: 40px;
    }

    header {
      background: linear-gradient(135deg, #1e293b, #0f172a);
      color: #fff;
      padding: 20px 16px 0;
      text-align: center;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.12);
    }

    header h1 {
      font-size: 1.35rem;
      font-weight: 700;
      margin-bottom: 4px;
    }

    header p {
      font-size: 0.85rem;
      color: #cbd5e1;
      margin-bottom: 16px;
    }

    .tabs {
      display: flex;
      max-width: 680px;
      margin: 0 auto;
      gap: 6px;
    }

    .tab-btn {
      flex: 1;
      border: none;
      background: rgba(255, 255, 255, 0.08);
      color: #cbd5e1;
      padding: 12px 8px;
      font-size: 0.9rem;
      font-weight: 600;
      border-radius: 10px 10px 0 0;
      cursor: pointer;
      transition: background 0.2s, color 0.2s;
    }

    .tab-btn.active {
      background: var(--bg);
      color: var(--primary);
    }

    main {
      max-width: 680px;
      margin: 16px auto 0;
      padding: 0 12px;
    }

    .tab-panel {
      display: none;
    }

    .tab-panel.active {
      display: block;
    }

    .card {
      background: var(--surface);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow);
      border: 1px solid var(--border);
      margin-bottom: 16px;
    }

    .card h2 {
      font-size: 1.15rem;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .form-group {
      margin-bottom: 14px;
    }

    label {
      display: block;
      font-size: 0.88rem;
      font-weight: 600;
      margin-bottom: 6px;
      color: var(--text);
    }

    input[type="text"],
    input[type="number"],
    select {
      width: 100%;
      padding: 11px 12px;
      font-size: 0.95rem;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: var(--surface-alt);
      color: var(--text);
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    input:focus,
    select:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.14);
      background: #fff;
    }

    .quick-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 8px;
    }

    .pill-btn {
      border: 1px solid var(--border);
      background: var(--surface-alt);
      color: var(--text);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s;
    }

    .pill-btn:hover,
    .pill-btn:active {
      background: #e0e7ff;
      border-color: var(--primary);
      color: var(--primary);
    }

    .timer-box {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      text-align: center;
      margin: 16px 0;
    }

    .timer-label {
      font-size: 0.85rem;
      color: var(--muted);
      font-weight: 600;
    }

    .timer-display {
      font-size: 2rem;
      font-weight: 700;
      font-variant-numeric: tabular-nums;
      letter-spacing: 1px;
      margin: 6px 0 12px;
      color: var(--text);
    }

    .btn-row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .btn {
      flex: 1;
      min-width: 90px;
      border: none;
      border-radius: 10px;
      padding: 11px 14px;
      font-size: 0.92rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s, transform 0.05s;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--primary-hover);
    }

    .btn-success {
      background: var(--success);
      color: #fff;
    }

    .btn-success:hover {
      background: var(--success-hover);
    }

    .btn-danger {
      background: var(--danger);
      color: #fff;
    }

    .btn-danger:hover {
      background: var(--danger-hover);
    }

    .btn-secondary {
      background: #e2e8f0;
      color: var(--text);
    }

    .btn-secondary:hover {
      background: #cbd5e1;
    }

    .btn-warning {
      background: var(--warning);
      color: #fff;
    }

    .hint {
      font-size: 0.8rem;
      color: var(--muted);
      margin-top: 8px;
    }

    .fare-box {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      border-radius: 12px;
      padding: 14px 16px;
      margin: 14px 0 18px;
    }

    .fare-box span {
      font-size: 0.92rem;
      font-weight: 600;
      color: #1e40af;
    }

    .fare-box strong {
      font-size: 1.4rem;
      color: #1e3a8a;
    }

    .active-ride-banner {
      display: none;
      background: #fefce8;
      border: 1px solid #fde047;
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 14px;
      font-size: 0.88rem;
      color: #713f12;
    }

    .active-ride-banner.show {
      display: block;
    }

    .report-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 14px;
    }

    .total-badge {
      background: #dcfce7;
      color: #166534;
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 0.95rem;
      font-weight: 700;
    }

    .report-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .table-wrap {
      overflow-x: auto;
      border: 1px solid var(--border);
      border-radius: 10px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.86rem;
      min-width: 520px;
    }

    thead {
      background: var(--surface-alt);
    }

    th,
    td {
      padding: 10px 12px;
      text-align: left;
      border-bottom: 1px solid var(--border);
    }

    th {
      font-weight: 700;
      color: var(--muted);
      white-space: nowrap;
    }

    tbody tr:last-child td {
      border-bottom: none;
    }

    tbody tr:nth-child(even) {
      background: #fafafa;
    }

    .empty-state {
      text-align: center;
      color: var(--muted);
      padding: 20px;
      font-size: 0.9rem;
    }

    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%) translateY(80px);
      background: #0f172a;
      color: #fff;
      padding: 10px 18px;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 600;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      z-index: 1000;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.2);
    }

    .toast.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.5);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 900;
    }

    .modal-backdrop.show {
      display: flex;
    }

    .modal {
      background: #fff;
      border-radius: 14px;
      padding: 20px;
      max-width: 380px;
      width: 100%;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
    }

    .modal h3 {
      margin-bottom: 8px;
      font-size: 1.05rem;
    }

    .modal p {
      font-size: 0.9rem;
      color: var(--muted);
      margin-bottom: 16px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Aplicativo do Motorista</h1>
    <p>Solicitação de corridas, cronômetro e relatórios com salvamento automático</p>
    <nav class="tabs" aria-label="Navegação principal">
      <button class="tab-btn active" data-tab="tab-solicitar">Solicitar</button>
      <button class="tab-btn" data-tab="tab-corridas">Rel. Corrida</button>
      <button class="tab-btn" data-tab="tab-navegacao">Rel. Navegação</button>
    </nav>
  </header>

  <main>
    <!-- ABA SOLICITAR -->
    <section id="tab-solicitar" class="tab-panel active">
      <div class="card">
        <h2>Solicitar Corrida</h2>

        <div id="activeRideBanner" class="active-ride-banner"></div>

        <div class="form-group">
          <label for="nomeCliente">👤 Seu Nome:</label>
          <input type="text" id="nomeCliente" placeholder="Ex.: Maria Silva" />
        </div>

        <div class="form-group">
          <label for="localizacao">📍 Sua Localização (Endereço):</label>
          <input type="text" id="localizacao" placeholder="Ex.: Centro, Vargem Alegre" />
          <div class="quick-pills">
            <button type="button" class="pill-btn" data-quick-loc="Vargem Alegre">Vargem</button>
            <button type="button" class="pill-btn" data-quick-loc="Dorandia">Dorandia</button>
            <button type="button" class="pill-btn" data-quick-loc="Pinheiral">Pinheiral</button>
            <button type="button" class="pill-btn" data-quick-loc="Barra do Piraí">Barra</button>
          </div>
        </div>

        <div class="form-group">
          <label for="destino">🏁 Destino:</label>
          <select id="destino">
            <option value="" data-km="">Selecione um destino...</option>
            <option value="Vargem Alegre" data-km="10">Vargem Alegre (base 10 km)</option>
            <option value="Dorandia" data-km="20">Dorandia (base 20 km)</option>
            <option value="Pinheiral" data-km="40">Pinheiral (base 40 km)</option>
            <option value="Barra do Piraí" data-km="50">Barra do Piraí (base 50 km)</option>
          </select>
        </div>

        <div class="form-group">
          <label for="distancia">📏 Distância (km) — R$ 1,00 por km:</label>
          <input type="number" id="distancia" min="0" step="0.1" placeholder="0" />
          <p class="hint">Dica: ajuste a distância em km acima (ou use GPS/hodômetro) para calcular o valor exato.</p>
        </div>

        <div class="timer-box">
          <div class="timer-label">⏱️ Cronômetro de corrida</div>
          <div id="timerDisplay" class="timer-display">00:00:00</div>
          <div class="btn-row">
            <button type="button" class="btn btn-primary" id="btnIniciar">Iniciar</button>
            <button type="button" class="btn btn-warning" id="btnPausar">Pausar</button>
            <button type="button" class="btn btn-secondary" id="btnZerar">Zerar</button>
          </div>
        </div>

        <div class="fare-box">
          <span>Valor calculado (R$ 1,00/km):</span>
          <strong id="valorCalculado">R$ 0,00</strong>
        </div>

        <div class="btn-row">
          <button type="button" class="btn btn-success" id="btnConfirmar">Confirmar e Enviar</button>
          <button type="button" class="btn btn-danger" id="btnTerminar">Terminar Corrida</button>
        </div>
      </div>
    </section>

    <!-- ABA RELATÓRIO DE CORRIDA -->
    <section id="tab-corridas" class="tab-panel">
      <div class="card">
        <h2>Relatório de Corrida</h2>
        <div class="report-header">
          <div class="total-badge" id="totalFinalizado">Total finalizado: R$ 0,00</div>
          <div class="report-actions">
            <button type="button" class="btn btn-primary" id="btnExportCorridasCsv">Exportar CSV</button>
            <button type="button" class="btn btn-danger" id="btnLimparCorridas">Limpar histórico</button>
          </div>
        </div>

        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Cliente</th>
                <th>Destino</th>
                <th>Distância</th>
                <th>Valor</th>
                <th>H. Solicitação</th>
                <th>H. Término</th>
              </tr>
            </thead>
            <tbody id="tabelaCorridas"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ABA RELATÓRIO DE NAVEGAÇÃO -->
    <section id="tab-navegacao" class="tab-panel">
      <div class="card">
        <h2>Relatório de Navegação</h2>
        <div class="report-header">
          <div class="hint" id="navCount" style="margin:0;">0 registros</div>
          <div class="report-actions">
            <button type="button" class="btn btn-primary" id="btnExportNavCsv">Exportar CSV</button>
            <button type="button" class="btn btn-danger" id="btnLimparNav">Limpar histórico</button>
          </div>
        </div>

        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Hora</th>
                <th>Destino</th>
              </tr>
            </thead>
            <tbody id="tabelaNavegacao"></tbody>
          </table>
        </div>
      </div>
    </section>
  </main>

  <div id="toast" class="toast" role="status" aria-live="polite"></div>

  <div id="confirmModal" class="modal-backdrop" role="dialog" aria-modal="true">
    <div class="modal">
      <h3 id="modalTitle">Confirmar ação</h3>
      <p id="modalMessage">Deseja realmente continuar?</p>
      <div class="btn-row">
        <button type="button" class="btn btn-secondary" id="modalCancel">Cancelar</button>
        <button type="button" class="btn btn-danger" id="modalConfirm">Confirmar</button>
      </div>
    </div>
  </div>

  <script>
    const RATE_PER_KM = 1.0;
    const STORAGE_KEYS = {
      corridas: "motorista_corridas_v1",
      navegacao: "motorista_navegacao_v1",
      corridaAtiva: "motorista_corrida_ativa_v1",
      timer: "motorista_timer_v1",
    };

    const brl = new Intl.NumberFormat("pt-BR", {
      style: "currency",
      currency: "BRL",
    });

    function loadJSON(key, fallback) {
      try {
        const raw = localStorage.getItem(key);
        return raw ? JSON.parse(raw) : fallback;
      } catch {
        return fallback;
      }
    }

    function saveJSON(key, value) {
      localStorage.setItem(key, JSON.stringify(value));
    }

    let corridas = loadJSON(STORAGE_KEYS.corridas, []);
    let navegacaoLogs = loadJSON(STORAGE_KEYS.navegacao, []);
    let corridaAtiva = loadJSON(STORAGE_KEYS.corridaAtiva, null);
    let timerState = loadJSON(STORAGE_KEYS.timer, {
      running: false,
      elapsedMs: 0,
      startedAt: null,
    });
    let timerInterval = null;
    let pendingConfirmAction = null;

    // Elements
    const tabBtns = document.querySelectorAll(".tab-btn");
    const tabPanels = document.querySelectorAll(".tab-panel");
    const nomeInput = document.getElementById("nomeCliente");
    const localizacaoInput = document.getElementById("localizacao");
    const destinoSelect = document.getElementById("destino");
    const distanciaInput = document.getElementById("distancia");
    const valorCalculadoEl = document.getElementById("valorCalculado");
    const timerDisplayEl = document.getElementById("timerDisplay");
    const activeRideBanner = document.getElementById("activeRideBanner");
    const totalFinalizadoEl = document.getElementById("totalFinalizado");
    const tabelaCorridasEl = document.getElementById("tabelaCorridas");
    const tabelaNavegacaoEl = document.getElementById("tabelaNavegacao");
    const navCountEl = document.getElementById("navCount");
    const toastEl = document.getElementById("toast");
    const confirmModal = document.getElementById("confirmModal");
    const modalTitle = document.getElementById("modalTitle");
    const modalMessage = document.getElementById("modalMessage");

    let toastTimeout = null;
    function showToast(msg) {
      toastEl.textContent = msg;
      toastEl.classList.add("show");
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => toastEl.classList.remove("show"), 2600);
    }

    function openConfirm(title, message, onConfirm) {
      modalTitle.textContent = title;
      modalMessage.textContent = message;
      pendingConfirmAction = onConfirm;
      confirmModal.classList.add("show");
    }

    document.getElementById("modalCancel").addEventListener("click", () => {
      confirmModal.classList.remove("show");
      pendingConfirmAction = null;
    });

    document.getElementById("modalConfirm").addEventListener("click", () => {
      confirmModal.classList.remove("show");
      if (typeof pendingConfirmAction === "function") {
        pendingConfirmAction();
      }
      pendingConfirmAction = null;
    });

    // Tabs
    tabBtns.forEach((btn) => {
      btn.addEventListener("click", () => {
        tabBtns.forEach((b) => b.classList.remove("active"));
        tabPanels.forEach((p) => p.classList.remove("active"));
        btn.classList.add("active");
        document.getElementById(btn.dataset.tab).classList.add("active");
      });
    });

    // Quick location pills
    document.querySelectorAll("[data-quick-loc]").forEach((btn) => {
      btn.addEventListener("click", () => {
        localizacaoInput.value = btn.dataset.quickLoc;
        showToast("Localização preenchida: " + btn.dataset.quickLoc);
      });
    });

    // Destination sync
    destinoSelect.addEventListener("change", () => {
      const selected = destinoSelect.options[destinoSelect.selectedIndex];
      const km = selected.dataset.km;
      if (km) {
        distanciaInput.value = km;
        updateFare();
        const hora = new Date().toLocaleTimeString("pt-BR");
        navegacaoLogs.unshift({ hora, destino: selected.value });
        saveJSON(STORAGE_KEYS.navegacao, navegacaoLogs);
        renderNavegacao();
      }
    });

    distanciaInput.addEventListener("input", updateFare);

    function getParsedDistance() {
      const val = parseFloat(distanciaInput.value);
      return Number.isFinite(val) && val > 0 ? val : 0;
    }

    function updateFare() {
      const dist = getParsedDistance();
      const total = dist * RATE_PER_KM;
      valorCalculadoEl.textContent = brl.format(total);
    }

    // Timer
    function getElapsedMs() {
      if (timerState.running && timerState.startedAt) {
        return timerState.elapsedMs + (Date.now() - timerState.startedAt);
      }
      return timerState.elapsedMs;
    }

    function formatTime(ms) {
      const totalSeconds = Math.floor(ms / 1000);
      const hrs = String(Math.floor(totalSeconds / 3600)).padStart(2, "0");
      const mins = String(Math.floor((totalSeconds % 3600) / 60)).padStart(2, "0");
      const secs = String(totalSeconds % 60).padStart(2, "0");
      return `${hrs}:${mins}:${secs}`;
    }

    function renderTimer() {
      timerDisplayEl.textContent = formatTime(getElapsedMs());
    }

    function startTimerInterval() {
      if (timerInterval) clearInterval(timerInterval);
      timerInterval = setInterval(renderTimer, 500);
    }

    function iniciarTimer() {
      if (timerState.running) return;
      timerState.running = true;
      timerState.startedAt = Date.now();
      saveJSON(STORAGE_KEYS.timer, timerState);
      startTimerInterval();
      renderTimer();
    }

    function pausarTimer() {
      if (!timerState.running) return;
      timerState.elapsedMs = getElapsedMs();
      timerState.running = false;
      timerState.startedAt = null;
      saveJSON(STORAGE
