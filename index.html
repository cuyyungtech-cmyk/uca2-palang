<!DOCTYPE html>
<html lang="ms">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SISTEM PONDOK PENGAWAL - UNIVERSITI CONDO APARTMENT 2</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    :root {
      --bg: #070d18;
      --surface: #0d172a;
      --surface-2: #13213b;
      --border: rgba(148, 163, 184, 0.16);
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #10b981;
      --accent-dark: #059669;
      --danger: #ef4444;
      --warn: #f59e0b;
      --blue: #38bdf8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background: linear-gradient(180deg, #060b14 0%, #0b1424 100%);
      color: var(--text);
      min-height: 100vh;
      line-height: 1.45;
    }

    .hidden {
      display: none !important;
    }

    /* LOGIN SCREEN */
    .login-wrap {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .login-card {
      width: 100%;
      max-width: 430px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 24px 20px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55);
    }

    .badge-top {
      display: inline-block;
      background: rgba(16, 185, 129, 0.14);
      color: #34d399;
      border: 1px solid rgba(16, 185, 129, 0.35);
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.08em;
      padding: 5px 12px;
      border-radius: 999px;
      margin-bottom: 12px;
    }

    .login-title {
      text-align: center;
      font-size: 21px;
      font-weight: 800;
      letter-spacing: 0.02em;
      margin-bottom: 6px;
    }

    .login-sub {
      text-align: center;
      color: var(--muted);
      font-size: 13px;
      margin-bottom: 18px;
    }

    label {
      display: block;
      font-size: 12px;
      font-weight: 700;
      color: #cbd5e1;
      letter-spacing: 0.04em;
      margin-bottom: 6px;
      text-transform: uppercase;
    }

    input, select, textarea {
      width: 100%;
      background: var(--bg);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 14px;
      font-size: 15px;
      outline: none;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    input:focus, select:focus, textarea:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.18);
    }

    .field {
      margin-bottom: 14px;
    }

    .btn {
      width: 100%;
      border: none;
      border-radius: 12px;
      padding: 13px 16px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: transform 0.08s ease, opacity 0.15s ease, background 0.15s ease;
    }

    .btn:active {
      transform: scale(0.99);
    }

    .btn-primary {
      background: var(--accent);
      color: #04130d;
    }

    .btn-primary:hover {
      background: var(--accent-dark);
      color: #ffffff;
    }

    .btn-secondary {
      background: var(--surface-2);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-warn {
      background: rgba(245, 158, 11, 0.16);
      color: #fbbf24;
      border: 1px solid rgba(245, 158, 11, 0.35);
    }

    .btn-danger {
      background: rgba(239, 68, 68, 0.16);
      color: #f87171;
      border: 1px solid rgba(239, 68, 68, 0.35);
    }

    .btn-blue {
      background: rgba(56, 189, 248, 0.16);
      color: #7dd3fc;
      border: 1px solid rgba(56, 189, 248, 0.35);
    }

    .err-box {
      background: rgba(239, 68, 68, 0.14);
      border: 1px solid rgba(239, 68, 68, 0.4);
      color: #fca5a5;
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 13px;
      margin-bottom: 12px;
    }

    .guard-list-box {
      margin-top: 18px;
      padding-top: 16px;
      border-top: 1px solid var(--border);
    }

    .guard-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      margin-top: 10px;
    }

    .guard-chip {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 9px 10px;
      text-align: left;
      color: var(--text);
      font-size: 12px;
      cursor: pointer;
      transition: border-color 0.15s ease, background 0.15s ease;
    }

    .guard-chip:hover {
      border-color: var(--accent);
      background: var(--surface-2);
    }

    .guard-chip strong {
      color: #34d399;
      display: block;
      font-size: 12px;
    }

    /* MAIN APP */
    .app-wrap {
      max-width: 980px;
      margin: 0 auto;
      padding: 14px 14px 48px;
    }

    .topbar {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }

    .topbar h1 {
      font-size: 16px;
      font-weight: 800;
    }

    .sync-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 12px;
      font-weight: 600;
      padding: 5px 10px;
      border-radius: 999px;
      background: rgba(16, 185, 129, 0.14);
      color: #34d399;
      border: 1px solid rgba(16, 185, 129, 0.3);
    }

    .sync-pill.warn {
      background: rgba(245, 158, 11, 0.14);
      color: #fbbf24;
      border-color: rgba(245, 158, 11, 0.35);
    }

    .action-bar {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      margin-bottom: 14px;
    }

    @media (min-width: 640px) {
      .action-bar {
        grid-template-columns: repeat(5, 1fr);
      }
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      margin-bottom: 14px;
    }

    .card-title {
      font-size: 14px;
      font-weight: 800;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .search-row {
      display: flex;
      gap: 8px;
    }

    .plate-input {
      text-transform: uppercase;
      font-weight: 700;
      letter-spacing: 0.06em;
    }

    .result-box {
      margin-top: 12px;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
    }

    .result-item {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
    }

    .result-item:last-child {
      border-bottom: none;
      padding-bottom: 0;
    }

    .btn-sm {
      width: auto;
      padding: 8px 12px;
      font-size: 12px;
      border-radius: 10px;
    }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 12px;
    }

    @media (min-width: 640px) {
      .form-grid.two-col {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .log-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .log-card {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 10px;
    }

    .tag {
      display: inline-block;
      font-size: 11px;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.14);
      color: #7dd3fc;
      margin-right: 6px;
    }

    .tag.in {
      background: rgba(16, 185, 129, 0.15);
      color: #34d399;
    }

    .tag.out {
      background: rgba(245, 158, 11, 0.16);
      color: #fbbf24;
    }

    .thumb {
      width: 68px;
      height: 68px;
      object-fit: cover;
      border-radius: 10px;
      border: 1px solid var(--border);
    }

    .toast {
      position: fixed;
      bottom: 18px;
      left: 50%;
      transform: translateX(-50%);
      background: #0f172a;
      color: #f8fafc;
      border: 1px solid rgba(16, 185, 129, 0.5);
      padding: 10px 16px;
      border-radius: 12px;
      font-size: 13px;
      font-weight: 600;
      z-index: 9999;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.5);
    }

    /* MODAL / PRINT AREA */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 14, 0.82);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 14px;
      z-index: 500;
      overflow-y: auto;
    }

    .modal-panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      width: 100%;
      max-width: 820px;
      max-height: 90vh;
      overflow-y: auto;
      padding: 18px;
    }

    .report-table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 12px;
      font-size: 12px;
    }

    .report-table th, .report-table td {
      border: 1px solid var(--border);
      padding: 8px;
      text-align: left;
      vertical-align: top;
    }

    @media print {
      body {
        background: #ffffff !important;
        color: #000000 !important;
      }
      .no-print {
        display: none !important;
      }
      .modal-backdrop {
        position: static;
        background: #ffffff;
        padding: 0;
        overflow: visible;
      }
      .modal-panel {
        background: #ffffff;
        color: #000000;
        border: none;
        max-height: none;
        overflow: visible;
        padding: 0;
      }
      .report-table th, .report-table td {
        border: 1px solid #444;
        color: #000;
      }
    }
  </style>
</head>
<body>
  <!-- LOGIN VIEW -->
  <div id="loginScreen" class="login-wrap">
    <div class="login-card">
      <div style="text-align:center;">
        <div class="badge-top">SISTEM PONDOK PENGAWAL</div>
      </div>
      <div class="login-title">UNIVERSITI CONDO APARTMENT 2</div>
      <div class="login-sub">Sila log masuk menggunakan ID Pengawal bertugas</div>

      <div id="loginError" class="err-box hidden"></div>

      <form id="loginForm" autocomplete="off">
        <div class="field">
          <label for="guardIdInput">ID PENGAWAL (CONTOH: 0001)</label>
          <input
            id="guardIdInput"
            type="text"
            inputmode="numeric"
            maxlength="4"
            placeholder="Masukkan 4 digit ID"
            required
          />
        </div>

        <div class="field">
          <label for="guardPinInput">KATA LALUAN (PIN)</label>
          <input
            id="guardPinInput"
            type="password"
            inputmode="numeric"
            maxlength="6"
            placeholder="••••"
            required
          />
        </div>

        <button id="loginSubmitBtn" type="submit" class="btn btn-primary">
          LOG MASUK BERTUGAS
        </button>
      </form>

      <div class="guard-list-box">
        <label>SENARAI ID PENGAWAL BERDAFTAR (PIN: 0000)</label>
        <div class="guard-grid" id="guardQuickList"></div>
      </div>
    </div>
  </div>

  <!-- MAIN GATEHOUSE DASHBOARD -->
  <div id="mainApp" class="app-wrap hidden">
    <div class="topbar">
      <div>
        <h1>UNIVERSITI CONDO APARTMENT 2</h1>
        <div id="activeGuardLabel" style="font-size:12px; color:#94a3b8; margin-top:2px;">
          Pengawal: -
        </div>
      </div>
      <div style="display:flex; align-items:center; gap:8px; flex-wrap:wrap;">
        <span id="syncStatusBadge" class="sync-pill">● Menyambung Supabase...</span>
        <button id="logoutBtn" type="button" class="btn btn-secondary btn-sm">Log Keluar</button>
      </div>
    </div>

    <div class="action-bar">
      <button id="btnModeSearch" type="button" class="btn btn-primary btn-sm">Carian Plat / Unit</button>
      <button id="btnModeVisitor" type="button" class="btn btn-warn btn-sm">Kenderaan Luar</button>
      <button id="btnModeResident" type="button" class="btn btn-blue btn-sm">Daftar Penghuni</button>
      <button id="btnModeDelivery" type="button" class="btn btn-secondary btn-sm">Food Delivery (Motor)</button>
      <button id="btnOpenReport" type="button" class="btn btn-secondary btn-sm">PDF Laporan</button>
    </div>

    <!-- MODE 1: SEARCH RESIDENT / LOG -->
    <div id="panelSearch" class="card">
      <div class="card-title">
        <span>Carian Pantas Penghuni &amp; Rekod Kenderaan</span>
        <button id="btnRefreshData" type="button" class="btn btn-secondary btn-sm">Muat Semula</button>
      </div>
      <div class="search-row">
        <input
          id="searchPlateInput"
          type="text"
          class="plate-input"
          placeholder="Cari No. Plat / No. Unit / Nama..."
        />
        <button id="btnClearSearch" type="button" class="btn btn-secondary btn-sm">Kosongkan</button>
      </div>
      <div id="searchResults" class="result-box"></div>
    </div>

    <!-- MODE 2: NON-RESIDENT / VISITOR -->
    <div id="panelVisitor" class="card hidden">
      <div class="card-title">Rekod Kenderaan Luar / Pelawat</div>
      <form id="visitorForm" class="form-grid two-col">
        <div>
          <label for="visPlate">No. Plat Kenderaan</label>
          <input id="visPlate" type="text" class="plate-input" placeholder="Contoh: SAB1234A" required />
        </div>
        <div>
          <label for="visUnit">No. Unit / Blok</label>
          <input id="visUnit" type="text" placeholder="Contoh: B-12-05" required />
        </div>
        <div>
          <label for="visDriver">Nama Pemandu / Pelawat</label>
          <input id="visDriver" type="text" placeholder="Nama penuh" />
        </div>
        <div>
          <label for="visPurpose">Tujuan / Catatan</label>
          <input id="visPurpose" type="text" placeholder="Melawat keluarga / Kontraktor / Servis" />
        </div>
        <div>
          <label for="visPhoto">Foto Kenderaan / Bukti (Pilihan)</label>
          <input id="visPhoto" type="file" accept="image/*" capture="environment" />
        </div>
        <div style="display:flex; align-items:flex-end;">
          <button type="submit" class="btn btn-primary">Simpan &amp; Rekod MASUK</button>
        </div>
      </form>
    </div>

    <!-- MODE 3: REGISTER RESIDENT -->
    <div id="panelResident" class="card hidden">
      <div class="card-title">Daftar Kenderaan Penghuni Baharu</div>
      <form id="residentForm" class="form-grid two-col">
        <div>
          <label for="resPlate">No. Plat Penghuni</label>
          <input id="resPlate" type="text" class="plate-input" placeholder="Contoh: SYC4567B" required />
        </div>
        <div>
          <label for="resUnit">No. Unit</label>
          <input id="resUnit" type="text" placeholder="Contoh: A-08-10" required />
        </div>
        <div>
          <label for="resName">Nama Penghuni</label>
          <input id="resName" type="text" placeholder="Nama penghuni" required />
        </div>
        <div>
          <label for="resVehicle">Jenis / Model Kenderaan</label>
          <input id="resVehicle" type="text" placeholder="Contoh: Y16ZR / Proton S70 / Perodua" />
        </div>
        <div style="grid-column: 1 / -1;">
          <button type="submit" class="btn btn-primary">Simpan Penghuni &amp; Rekod MASUK</button>
        </div>
      </form>
    </div>

    <!-- MODE 4: FOOD DELIVERY (MOTOR) -->
    <div id="panelDelivery" class="card hidden">
      <div class="card-title">Rekod Food Delivery (Motor) + Foto</div>
      <form id="deliveryForm" class="form-grid two-col">
        <div>
          <label for="delPlate">No. Plat Motosikal</label>
          <input id="delPlate" type="text" class="plate-input" placeholder="Contoh: SAA8899C" required />
        </div>
        <div>
          <label for="delUnit">No. Unit Pelanggan</label>
          <input id="delUnit" type="text" placeholder="Contoh: C-05-02" required />
        </div>
        <div>
          <label for="delRider">Platform / Nama Rider</label>
          <input id="delRider" type="text" placeholder="ShopeeFood / GrabFood / Panda / Rider" />
        </div>
        <div>
          <label for="delPhoto">Ambil / Pilih Foto Bukti</label>
          <input id="delPhoto" type="file" accept="image/*" capture="environment" />
        </div>
        <div style="grid-column: 1 / -1;">
          <button type="submit" class="btn btn-primary">Hantar Rekod Food Delivery</button>
        </div>
      </form>
    </div>

    <!-- RECENT LOGS & WHATSAPP -->
    <div class="card">
      <div class="card-title">
        <span>Log Keluar Masuk Terkini (<span id="logCountLabel">0</span>)</span>
        <button id="btnShareWa" type="button" class="btn btn-primary btn-sm">Kongsi Ringkasan WhatsApp</button>
      </div>
      <div id="recentLogsList" class="log-list"></div>
    </div>
  </div>

  <!-- REPORT MODAL -->
  <div id="reportModal" class="modal-backdrop hidden">
    <div class="modal-panel">
      <div class="card-title no-print">
        <span>Laporan PDF Mengikut Syif / Tarikh / Masa</span>
        <button id="btnCloseReport" type="button" class="btn btn-secondary btn-sm">Tutup</button>
      </div>

      <div class="form-grid two-col no-print" style="margin-bottom:12px;">
        <div>
          <label for="reportShiftPreset">Pratetap Syif</label>
          <select id="reportShiftPreset">
            <option value="all">Semua Rekod (Ikut Tarikh/Masa)</option>
            <option value="day">Syif Siang (07:00 - 19:00)</option>
            <option value="night">Syif Malam (19:00 - 07:00)</option>
          </select>
        </div>
        <div>
          <label for="reportDirection">Status Pergerakan</label>
          <select id="reportDirection">
            <option value="ALL">Semua (MASUK &amp; KELUAR)</option>
            <option value="IN">MASUK (IN) Sahaja</option>
            <option value="OUT">KELUAR (OUT) Sahaja</option>
          </select>
        </div>
        <div>
          <label for="reportStart">Dari Tarikh &amp; Masa</label>
          <input id="reportStart" type="datetime-local" />
        </div>
        <div>
          <label for="reportEnd">Hingga Tarikh &amp; Masa</label>
          <input id="reportEnd" type="datetime-local" />
        </div>
      </div>

      <div class="no-print" style="display:flex; gap:8px; flex-wrap:wrap; margin-bottom:14px;">
        <button id="btnApplyReportFilter" type="button" class="btn btn-primary btn-sm">Tapis Laporan</button>
        <button id="btnPrintReport" type="button" class="btn btn-blue btn-sm">Cetak / Simpan PDF</button>
      </div>

      <div id="printableReportContent">
        <h2 style="font-size:17px;">LAPORAN LOG KELUAR MASUK - UNIVERSITI CONDO APARTMENT 2</h2>
        <div id="reportMeta" style="font-size:12px; color:#94a3b8; margin-top:4px;"></div>
        <table class="report-table">
          <thead>
            <tr>
              <th>Masa</th>
              <th>Plat</th>
              <th>Status</th>
              <th>Kategori / Unit</th>
              <th>Butiran &amp; Pengawal</th>
              <th>Foto</th>
            </tr>
          </thead>
          <tbody id="reportTableBody"></tbody>
        </table>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // KONFIGURASI SUPABASE (Uca2-palang)
    // =========================================================================
    const SUPABASE_URL = "https://mdyfcaebholljtzjveyq.supabase.co";
    const RAW_PUBLISHABLE_KEY = "Sb_publishable_KiOU64917C1Rtcr-txyiFw_WVx1PVNo";

    function normalizePublishableKey(key) {
      if (!key) return "";
      const trimmed = key.trim();
      if (trimmed.startsWith("Sb_publishable_")) {
        return "sb_publishable_" + trimmed.slice("Sb_publishable_".length);
      }
      return trimmed;
    }

    const SUPABASE_KEY = normalizePublishableKey(RAW_PUBLISHABLE_KEY);

    // =========================================================================
    // SENARAI PENGAWAL BERDAFTAR (ID 0001-0006, PIN 0000)
    // =========================================================================
    const GUARDS = [
      { id: "0001", name: "MOHD ANIFA", pin: "0000" },
      { id: "0002", name: "BOBOY", pin: "0000" },
      { id: "0003", name: "RUZZEY", pin: "0000" },
      { id: "0004", name: "HAINJASLI", pin: "0000" },
      { id: "0005", name: "NICOBOHNIE", pin: "0000" },
      { id: "0006", name: "MOHAMMAD", pin: "0000" }
    ];

    // =========================================================================
    // STORAN SELAMAT (FALLBACK JIKA LOCALSTORAGE DISEKAT PADA CONTENT:// / FILE://)
    // =========================================================================
    const memoryStorage = new Map();
    function safeGetItem(key) {
      try {
        return window.localStorage.getItem(key);
      } catch (e) {
        return memoryStorage.has(key) ? memoryStorage.get(key) : null;
      }
    }
    function safeSetItem(key, val) {
      try {
        window.localStorage.setItem(key, val);
      } catch (e) {
        memoryStorage.set(key, String(val));
      }
    }
    function safeRemoveItem(key) {
      try {
        window.localStorage.removeItem(key);
      } catch (e) {
        memoryStorage.delete(key);
      }
    }

    // =========================================================================
    // INISIALISASI KLIEN SUPABASE
    // =========================================================================
    let supabaseClient = null;
    try {
      if (window.supabase && typeof window.supabase.createClient === "function") {
        supabaseClient = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY, {
          auth: { persistSession: false, autoRefreshToken: false }
        });
      }
    } catch (err) {
      console.error("Ralat inisialisasi Supabase:", err);
    }

    // =========================================================================
    // KEADAAN APLIKASI
    // =========================================================================
    let currentGuard = null;
    let residentsCache = [];
    let logsCache = [];
    let realtimeChannel = null;

    function showToast(msg) {
      const existing = document.querySelector(".toast");
      if (existing) existing.remove();
      const el = document.createElement("div");
      el.className = "toast";
      el.textContent = msg;
      document.body.appendChild(el);
      setTimeout(() => el.remove(), 2800);
    }

    function cleanPlate(val) {
      return String(val || "").toUpperCase().replace(/\s+/g, "").trim();
    }

    function formatDateTime(isoStr) {
      if (!isoStr) return "-";
      const d = new Date(isoStr);
      if (Number.isNaN(d.getTime())) return String(isoStr);
      return d.toLocaleString("ms-MY", {
        day: "2-digit",
        month: "2-digit",
        year: "numeric",
        hour: "2-digit",
        minute: "2-digit",
        second: "2-digit"
      });
    }

    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    // =========================================================================
    // LOG MASUK PENGAWAL
    // =========================================================================
    function renderGuardChips() {
      const grid = document.getElementById("guardQuickList");
      grid.innerHTML = "";
      GUARDS.forEach((g) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "guard-chip";
        btn.innerHTML = `<strong>${escapeHtml(g.id)}</strong><span>${escapeHtml(g.name)}</span>`;
        btn.addEventListener("click", () => {
          document.getElementById("guardIdInput").value = g.id;
          document.getElementById("guardPinInput").value = g.pin;
          attemptLogin(g.id, g.pin);
        });
        grid.appendChild(btn);
      });
    }

    function setLoginError(msg) {
      const box = document.getElementById("loginError");
      if (!msg) {
        box.textContent = "";
        box.classList.add("hidden");
      } else {
        box.textContent = msg;
        box.classList.remove("hidden");
      }
    }

    function attemptLogin(rawId, rawPin) {
      const id = String(rawId || "").trim().padStart(4, "0");
      const pin = String(rawPin || "").trim();

      if (!id || !pin) {
        setLoginError("Sila masukkan ID Pengawal (4 digit) dan PIN.");
        return;
      }

      const found = GUARDS.find((g) => g.id === id && g.pin === pin);
      if (!found) {
        setLoginError("ID Pengawal atau PIN tidak sah. Semak ID (0001-0006) dan PIN (0000).");
        return;
      }

      setLoginError("");
      currentGuard = found;
      safeSetItem("uca2_active_guard", JSON.stringify(found));
      enterMainDashboard();
    }

    function enterMainDashboard() {
      document.getElementById("loginScreen").classList.add("hidden");
      document.getElementById("mainApp").classList.remove("hidden");
      document.getElementById("activeGuardLabel").textContent =
        `Pengawal Bertugas: ${currentGuard.id} - ${currentGuard.name}`;
      loadLocalCache();
      renderSearchResults();
      renderLogsList();
      syncAllFromSupabase();
      subscribeRealtime();
    }

    function logoutGuard() {
      currentGuard = null;
      safeRemoveItem("uca2_active_guard");
      document.getElementById("mainApp").classList.add("hidden");
      document.getElementById("loginScreen").classList.remove("hidden");
      document.getElementById("guardPinInput").value = "";
      setLoginError("");
    }

    // =========================================================================
    // CACHE & PENYELARASAN SUPABASE
    // =========================================================================
    function saveLocalCache() {
      safeSetItem("uca2_residents_cache", JSON.stringify(residentsCache));
      safeSetItem("uca2_logs_cache", JSON.stringify(logsCache));
    }

    function loadLocalCache() {
      try {
        const r = JSON.parse(safeGetItem("uca2_residents_cache") || "[]");
        const l = JSON.parse(safeGetItem("uca2_logs_cache") || "[]");
        if (Array.isArray(r)) residentsCache = r;
        if (Array.isArray(l)) logsCache = l;
      } catch (e) {
        residentsCache = [];
        logsCache = [];
      }
    }

    function setSyncBadge(online, text) {
      const badge = document.getElementById("syncStatusBadge");
      badge.textContent = text;
      if (online) {
        badge.classList.remove("warn");
      } else {
        badge.classList.add("warn");
      }
    }

    async function syncAllFromSupabase() {
      if (!supabaseClient) {
        setSyncBadge(false, "● Mod Tempatan (Cache)");
        return;
      }
      setSyncBadge(true, "● Menyegerak...");
      try {
        const [resQuery, logQuery] = await Promise.all([
          supabaseClient.from("residents").select("*").order("created_at", { ascending: false }),
          supabaseClient.from("gate_logs").select("*").order("created_at", { ascending: false }).limit(200)
        ]);

        if (resQuery.error) throw resQuery.error;
        if (logQuery.error) throw logQuery.error;

        residentsCache = resQuery.data || [];
        logsCache = logQuery.data || [];
        saveLocalCache();
        setSyncBadge(true, "● Live Supabase Aktif");
        renderSearchResults();
        renderLogsList();
      } catch (err) {
        console.warn("Ralat sync Supabase:", err);
        setSyncBadge(false, "● Cache / Semak RLS");
      }
    }

    function subscribeRealtime() {
      if (!supabaseClient || realtimeChannel) return;
      try {
        realtimeChannel = supabaseClient
          .channel("uca2-palang-realtime")
          .on("postgres_changes", { event: "*", schema: "public", table: "residents" }, () => {
            syncAllFromSupabase();
          })
          .on("postgres_changes", { event: "*", schema: "public", table: "gate_logs" }, () => {
            syncAllFromSupabase();
          })
          .subscribe((status) => {
            if (status === "SUBSCRIBED") {
              setSyncBadge(true, "● Live Realtime Aktif");
            }
          });
      } catch (e) {
        console.warn("Realtime tidak dapat dimulakan:", e);
      }
    }

    // =========================================================================
    // MUAT NAIK FOTO KE BUCKET 'gate-photos'
    // =========================================================================
    async function compressImageFile(file, maxWidth = 900, quality = 0.72) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = (ev) => {
          const img = new Image();
          img.onload = () => {
            const scale = Math.min(1, maxWidth / img.width);
            const canvas = document.createElement("canvas");
            canvas.width = Math.round(img.width * scale);
            canvas.height = Math.round(img.height * scale);
            const ctx = canvas.getContext("2d");
            ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
            canvas.toBlob(
              (blob) => {
                if (blob) resolve(blob);
                else reject(new Error("Gagal memampatkan gambar."));
              },
              "image/jpeg",
              quality
            );
          };
          img.onerror = reject;
          img.src = ev.target.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    async function uploadGatePhoto(file, prefix = "gate") {
      if (!file) return "";
      if (!supabaseClient) {
        showToast("Tiada sambungan Supabase untuk muat naik foto.");
        return "";
      }
      try {
        const compressed = await compressImageFile(file);
        const fileName = `${prefix}_${Date.now()}_${Math.random().toString(36).slice(2, 7)}.jpg`;
        const { error: upErr } = await supabaseClient.storage
          .from("gate-photos")
          .upload(fileName, compressed, { contentType: "image/jpeg", upsert: false });

        if (upErr) throw upErr;

        const { data: pubData } = supabaseClient.storage
          .from("gate-photos")
          .getPublicUrl(fileName);

        return pubData?.publicUrl || "";
      } catch (err) {
        console.error("Ralat upload foto:", err);
        showToast("Foto gagal dimuat naik (semak polisi bucket gate-photos).");
        return "";
      }
    }

    // =========================================================================
    // REKOD KELUAR / MASUK (IN / OUT)
    // =========================================================================
    async function recordGateMovement({
      plate_no,
      direction,
      category = "Penghuni",
      driver_name = "",
      unit_no = "",
      purpose = "",
      photo_url = ""
    }) {
      const plateClean = cleanPlate(plate_no);
      const guardLabel = currentGuard ? `${currentGuard.id} - ${currentGuard.name}` : "PENGAWAL";
      const payload = {
        plate_no: plateClean,
        direction: direction === "OUT" ? "OUT" : "IN",
        category,
        driver_name: driver_name || "",
        unit_no: unit_no || "",
        purpose: purpose || "",
        photo_url: photo_url || "",
        guard_name: guardLabel,
        created_at: new Date().toISOString()
      };

      logsCache.unshift({ ...payload, id: "local_" + Date.now() });
      saveLocalCache();
      renderLogsList();
      renderSearchResults();

      if (supabaseClient) {
        try {
          const insertObj = {
            plate_no: payload.plate_no,
            direction: payload.direction,
            category: payload.category,
            driver_name: payload.driver_name,
            unit_no: payload.unit_no,
            purpose: payload.purpose,
            photo_url: payload.photo_url,
            guard_name: payload.guard_name
          };
          const { error } = await supabaseClient.from("gate_logs").insert([insertObj]);
          if (error) throw error;
          await syncAllFromSupabase();
        } catch (err) {
          console.error("Ralat simpan gate_logs:", err);
          showToast("Disimpan secara tempatan. Semak sambungan/RLS Supabase.");
        }
      }
      showToast(`Rekod ${payload.direction} untuk ${payload.plate_no} disimpan.`);
    }

    // =========================================================================
    // PAPARAN CARIAN & LOG TERKINI
    // =========================================================================
    function renderSearchResults() {
      const q = cleanPlate(document.getElementById("searchPlateInput").value);
      const container = document.getElementById("searchResults");

      const matched = residentsCache.filter((r) => {
        if (!q) return true;
        const hay = `${r.plate_no || ""} ${r.unit_no || ""} ${r.owner_name || ""} ${r.vehicle_model || ""}`
          .toUpperCase()
          .replace(/\s+/g, "");
        return hay.includes(q);
      });

      if (!matched.length) {
        container.innerHTML = `<div style="color:#94a3b8; font-size:13px;">Tiada rekod penghuni sepadan. Anda boleh rekod terus melalui tab <strong>Kenderaan Luar</strong> atau <strong>Daftar Penghuni</strong>.</div>`;
        return;
      }

      container.innerHTML = matched.slice(0, 12).map((r) => {
        const plate = escapeHtml(r.plate_no || "");
        const unit = escapeHtml(r.unit_no || "-");
        const owner = escapeHtml(r.owner_name || "-");
        const model = escapeHtml(r.vehicle_model || "");
        return `
          <div class="result-item">
            <div>
              <div style="font-weight:800; font-size:15px; color:#34d399;">${plate} <span style="color:#cbd5e1; font-size:12px;">(${unit})</span></div>
              <div style="font-size:12px; color:#94a3b8;">${owner}${model ? " • " + model : ""}</div>
            </div>
            <div style="display:flex; gap:6px;">
              <button type="button" class="btn btn-primary btn-sm" onclick="quickLog('${plate}', 'IN', '${unit}', '${owner}')">MASUK (IN)</button>
              <button type="button" class="btn btn-warn btn-sm" onclick="quickLog('${plate}', 'OUT', '${unit}', '${owner}')">KELUAR (OUT)</button>
            </div>
          </div>
        `;
      }).join("");
    }

    window.quickLog = function (plate, direction, unit, owner) {
      recordGateMovement({
        plate_no: plate,
        direction,
        category: "Penghuni",
        driver_name: owner,
        unit_no: unit,
        purpose: "Laluan Penghuni"
      });
    };

    function renderLogsList() {
      const listEl = document.getElementById("recentLogsList");
      const countEl = document.getElementById("logCountLabel");
      countEl.textContent = String(logsCache.length);

      if (!logsCache.length) {
        listEl.innerHTML = `<div style="color:#94a3b8; font-size:13px;">Belum ada rekod keluar masuk.</div>`;
        return;
      }

      listEl.innerHTML = logsCache.slice(0, 25).map((item) => {
        const dirClass = item.direction === "OUT" ? "out" : "in";
        const photoHtml = item.photo_url
          ? `<a href="${escapeHtml(item.photo_url)}" target="_blank" rel="noopener"><img src="${escapeHtml(item.photo_url)}" alt="Foto" class="thumb" /></a>`
          : "";

        return `
          <div class="log-card">
            <div>
              <div>
                <span class="tag ${dirClass}">${escapeHtml(item.direction || "IN")}</span>
                <span class="tag">${escapeHtml(item.category || "Umum")}</span>
                <strong style="font-size:15px;">${escapeHtml(item.plate_no || "-")}</strong>
                ${item.unit_no ? `<span style="color:#cbd5e1; font-size:12px;"> • Unit ${escapeHtml(item.unit_no)}</span>` : ""}
              </div>
              <div style="font-size:12px; color:#94a3b8; margin-top:4px;">
                ${item.driver_name ? escapeHtml(item.driver_name) + " • " : ""}${item.purpose ? escapeHtml(item.purpose) + " • " : ""}${escapeHtml(item.guard_name || "")}
              </div>
              <div style="font-size:11px; color:#64748b; margin-top:2px;">
                ${escapeHtml(formatDateTime(item.created_at))}
              </div>
            </div>
            ${photoHtml}
          </div>
        `;
      }).join("");
    }

    // =========================================================================
    // RINGKASAN WHATSAPP
    // =========================================================================
    function shareWhatsAppSummary() {
      const guardText = currentGuard ? `${currentGuard.id} - ${currentGuard.name}` : "Pengawal Bertugas";
      const topLogs = logsCache.slice(0, 10);
      const lines = [
        `*LAPORAN PONDOK PENGAWAL - UCA2*`,
        `Pengawal: ${guardText}`,
        `Masa: ${formatDateTime(new Date().toISOString())}`,
        `Jumlah Rekod Dipaparkan: ${topLogs.length}`,
        `-----------------------------------`
      ];

      topLogs.forEach((l, idx) => {
        lines.push(
          `${idx + 1}. *${l.plate_no || "-"}* (${l.direction || "IN"}) - ${l.category || ""}${l.unit_no ? " | Unit " + l.unit_no : ""}${l.driver_name ? " | " + l.driver_name : ""}`
        );
      });

      const url = "https://wa.me/?text=" + encodeURIComponent(lines.join("\n"));
      window.open(url, "_blank", "noopener");
    }

    // =========================================================================
    // LAPORAN PDF IKUT SYIF / TARIKH / MASA
    // =========================================================================
    function openReportModal() {
      const now = new Date();
      const startDefault = new Date(now.getTime() - 12 * 3600 * 1000);
      const toLocalInput = (d) => {
        const pad = (n) => String(n).padStart(2, "0");
        return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}T${pad(d.getHours())}:${pad(d.getMinutes())}`;
      };
      document.getElementById("reportStart").value = toLocalInput(startDefault);
      document.getElementById("reportEnd").value = toLocalInput(now);
      document.getElementById("reportModal").classList.remove("hidden");
      applyReportFilter();
    }

    function applyReportFilter() {
      const preset = document.getElementById("reportShiftPreset").value;
      const dirFilter = document.getElementById("reportDirection").value;
      const startVal = document.getElementById("reportStart").value;
      const endVal = document.getElementById("reportEnd").value;

      const startMs = startVal ? new Date(startVal).getTime() : -Infinity;
      const endMs = endVal ? new Date(endVal).getTime() : Infinity;

      const filtered = logsCache.filter((item) => {
        if (dirFilter !== "ALL" && item.direction !== dirFilter) return false;
        const t = new Date(item.created_at).getTime();
        if (!Number.isNaN(t)) {
          if (t < startMs || t > endMs) return false;
          if (preset === "day") {
            const hr = new Date(t).getHours();
            if (hr < 7 || hr >= 19) return false;
          } else if (preset === "night") {
            const hr = new Date(t).getHours();
            if (hr >= 7 && hr < 19) return false;
          }
        }
        return true;
      });

      document.getElementById("reportMeta").textContent =
        `Dijana oleh: ${currentGuard ? currentGuard.id + " - " + currentGuard.name : "-"} | Jumlah rekod: ${filtered.length}`;

      const tbody = document.getElementById("reportTableBody");
      if (!filtered.length) {
        tbody.innerHTML = `<tr><td colspan="6" style="text-align:center;">Tiada rekod dalam julat yang dipilih.</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered.map((r) => `
        <tr>
          <td>${escapeHtml(formatDateTime(r.created_at))}</td>
          <td><strong>${escapeHtml(r.plate_no || "-")}</strong></td>
          <td>${escapeHtml(r.direction || "-")}</td>
          <td>${escapeHtml(r.category || "-")}<br/>Unit: ${escapeHtml(r.unit_no || "-")}</td>
          <td>${escapeHtml(r.driver_name || "-")} ${r.purpose ? "(" + escapeHtml(r.purpose) + ")" : ""}<br/><small>Pengawal: ${escapeHtml(r.guard_name || "-")}</small></td>
          <td>${r.photo_url ? `<img src="${escapeHtml(r.photo_url)}" style="width:52px; height:52px; object-fit:cover;" />` : "-"}</td>
        </tr>
      `).join("");
    }

    // =========================================================================
    // NAVIGASI TAB & BORANG
    // =========================================================================
    function switchMode(mode) {
      document.getElementById("panelSearch").classList.toggle("hidden", mode !== "search");
      document.getElementById("panelVisitor").classList.toggle("hidden", mode !== "visitor");
      document.getElementById("panelResident").classList.toggle("hidden", mode !== "resident");
      document.getElementById("panelDelivery").classList.toggle("hidden", mode !== "delivery");
    }

    function bindEvents() {
      renderGuardChips();

      document.getElementById("loginForm").addEventListener("submit", (e) => {
        e.preventDefault();
        attemptLogin(
          document.getElementById("guardIdInput").value,
          document.getElementById("guardPinInput").value
        );
      });

      document.getElementById("logoutBtn").addEventListener("click", logoutGuard);
      document.getElementById("btnModeSearch").addEventListener("click", () => switchMode("search"));
      document.getElementById("btnModeVisitor").addEventListener("click", () => switchMode("visitor"));
      document.getElementById("btnModeResident").addEventListener("click", () => switchMode("resident"));
      document.getElementById("btnModeDelivery").addEventListener("click", () => switchMode("delivery"));

      document.getElementById("searchPlateInput").addEventListener("input", renderSearchResults);
      document.getElementById("btnClearSearch").addEventListener("click", () => {
        document.getElementById("searchPlateInput").value = "";
        renderSearchResults();
      });
      document.getElementById("btnRefreshData").addEventListener("click", syncAllFromSupabase);

      // Visitor form
      document.getElementById("visitorForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        const plate = cleanPlate(document.getElementById("visPlate").value);
        const unit = document.getElementById("visUnit").value.trim();
        const driver = document.getElementById("visDriver").value.trim();
        const purpose = document.getElementById("visPurpose").value.trim() || "Pelawat / Kenderaan Luar";
        const file = document.getElementById("visPhoto").files[0];

        if (!plate || !unit) return;
        const photoUrl = file ? await uploadGatePhoto(file, "visitor") : "";
        await recordGateMovement({
          plate_no: plate,
          direction: "IN",
          category: "Kenderaan Luar",
          driver_name: driver,
          unit_no: unit,
          purpose,
          photo_url: photoUrl
        });
        e.target.reset();
        switchMode("search");
      });

      // Resident registration form
      document.getElementById("residentForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        const plate = cleanPlate(document.getElementById("resPlate").value);
        const unit = document.getElementById("resUnit").value.trim();
        const name = document.getElementById("resName").value.trim();
        const model = document.getElementById("resVehicle").value.trim();
        const guardLabel = currentGuard ? `${currentGuard.id} - ${currentGuard.name}` : "PENGAWAL";

        if (!plate || !unit || !name) return;

        const newRes = {
          plate_no: plate,
          unit_no: unit,
          owner_name: name,
          vehicle_model: model,
          guard_name: guardLabel
        };

        residentsCache.unshift({ ...newRes, id: "local_" + Date.now() });
        saveLocalCache();

        if (supabaseClient) {
          try {
            const { error } = await supabaseClient.from("residents").insert([newRes]);
            if (error) throw error;
          } catch (err) {
            console.warn("Ralat simpan residents:", err);
          }
        }

        await recordGateMovement({
          plate_no: plate,
          direction: "IN",
          category: "Penghuni",
          driver_name: name,
          unit_no: unit,
          purpose: model || "Pendaftaran Penghuni"
        });

        e.target.reset();
        switchMode("search");
      });

      // Food delivery form
      document.getElementById("deliveryForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        const plate = cleanPlate(document.getElementById("delPlate").value);
        const unit = document.getElementById("delUnit").value.trim();
        const rider = document.getElementById("delRider").value.trim() || "Food Delivery";
        const file = document.getElementById("delPhoto").files[0];

        if (!plate || !unit) return;
        const photoUrl = file ? await uploadGatePhoto(file, "delivery") : "";
        await recordGateMovement({
          plate_no: plate,
          direction: "IN",
          category: "Food Delivery (Motor)",
          driver_name: rider,
          unit_no: unit,
          purpose: "Penghantaran Makanan",
          photo_url: photoUrl
        });
        e.target.reset();
        switchMode("search");
      });

      document.getElementById("btnShareWa").addEventListener("click", shareWhatsAppSummary);
      document.getElementById("btnOpenReport").addEventListener("click", openReportModal);
      document.getElementById("btnCloseReport").addEventListener("click", () => {
        document.getElementById("reportModal").classList.add("hidden");
      });
      document.getElementById("btnApplyReportFilter").addEventListener("click", applyReportFilter);
      document.getElementById("btnPrintReport").addEventListener("click", () => window.print());

      // Auto-restore session if saved
      const savedGuardRaw = safeGetItem("uca2_active_guard");
      if (savedGuardRaw) {
        try {
          const parsed = JSON.parse(savedGuardRaw);
          if (parsed && parsed.id && parsed.pin) {
            attemptLogin(parsed.id, parsed.pin);
          }
        } catch (e) {
          safeRemoveItem("uca2_active_guard");
        }
      }
    }

    document.addEventListener("DOMContentLoaded", bindEvents);
  </script>
</body>
</html>
