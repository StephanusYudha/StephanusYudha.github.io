<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MONBIS MONEV DES 2026 | Portal Monitoring Bisnis & Kredit</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
  <style>
    :root {
      --portal-dark: #071e3d;
      --portal-mid: #0e3a73;
      --portal-accent: #1d6fd8;
      --portal-gold: #f59e0b;
      --portal-bg: #eef2f6;
      --portal-border: #d6dde6;
    }

    body {
      background-color: var(--portal-bg);
      color: #0f172a;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      font-size: 0.88rem;
      margin: 0;
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    /* Top Header Portal */
    .portal-header {
      background: linear-gradient(90deg, var(--portal-dark) 0%, var(--portal-mid) 65%, var(--portal-accent) 100%);
      color: #ffffff;
      padding: 0.6rem 1.25rem;
      border-bottom: 3px solid var(--portal-gold);
      box-shadow: 0 2px 8px rgba(7, 30, 61, 0.2);
    }

    .portal-logo {
      display: flex;
      align-items: center;
      gap: 0.65rem;
    }

    .portal-logo-badge {
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.28);
      border-radius: 8px;
      padding: 0.35rem 0.55rem;
      font-weight: 700;
      letter-spacing: 0.5px;
      font-size: 0.85rem;
    }

    .portal-sub {
      font-size: 0.72rem;
      color: #cbd5e1;
      display: block;
      line-height: 1.1;
    }

    /* Sub-Navigation Bar */
    .portal-nav {
      background: #ffffff;
      border-bottom: 1px solid var(--portal-border);
      padding: 0.35rem 1.25rem;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
    }

    .portal-nav .nav-link {
      color: #334155;
      font-weight: 600;
      font-size: 0.83rem;
      padding: 0.45rem 0.85rem;
      border-radius: 6px;
      display: flex;
      align-items: center;
      gap: 0.4rem;
    }

    .portal-nav .nav-link:hover {
      background: #f1f5f9;
      color: var(--portal-dark);
    }

    .portal-nav .nav-link.active {
      background: var(--portal-mid);
      color: #ffffff;
    }

    /* Filter Control Bar */
    .filter-strip {
      background: #ffffff;
      border: 1px solid var(--portal-border);
      border-radius: 8px;
      padding: 0.65rem 0.9rem;
      margin-bottom: 1rem;
    }

    /* Summary Metric Strip */
    .metric-card {
      background: #ffffff;
      border: 1px solid var(--portal-border);
      border-radius: 8px;
      padding: 0.85rem 1rem;
      border-top: 3px solid var(--m-color, var(--portal-mid));
      height: 100%;
    }

    .metric-label {
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
      color: #64748b;
      letter-spacing: 0.4px;
    }

    .metric-value {
      font-size: 1.18rem;
      font-weight: 700;
      color: #0f172a;
      margin: 0.2rem 0;
    }

    .metric-foot {
      font-size: 0.75rem;
      color: #475569;
    }

    /* Panel & Table */
    .portal-card {
      background: #ffffff;
      border: 1px solid var(--portal-border);
      border-radius: 8px;
      overflow: hidden;
    }

    .portal-card-header {
      background: #f8fafc;
      border-bottom: 1px solid var(--portal-border);
      padding: 0.65rem 1rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .portal-card-title {
      font-weight: 700;
      font-size: 0.86rem;
      color: var(--portal-dark);
      margin: 0;
      text-transform: uppercase;
      letter-spacing: 0.3px;
    }

    .table-container {
      max-height: 520px;
      overflow: auto;
    }

    .table thead th {
      position: sticky;
      top: 0;
      background: #0e3a73;
      color: #ffffff;
      font-size: 0.74rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.3px;
      border-color: #1d569e;
      z-index: 2;
      white-space: nowrap;
      padding: 0.5rem 0.65rem;
    }

    .table tbody td {
      padding: 0.45rem 0.65rem;
      font-size: 0.82rem;
      white-space: nowrap;
      border-color: #e2e8f0;
    }

    .row-highlight {
      background-color: #eff6ff !important;
      font-weight: 700;
    }

    .neg-val { color: #dc2626; font-weight: 600; }
    .pos-val { color: #15803d; font-weight: 600; }

    /* Loading Overlay */
    .spinner-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(7, 30, 61, 0.28);
      backdrop-filter: blur(1.5px);
      z-index: 3000;
      display: none;
      align-items: center;
      justify-content: center;
    }

    .spinner-box {
      background: #ffffff;
      border: 1px solid var(--portal-border);
      border-radius: 10px;
      padding: 1rem 1.5rem;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.16);
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }
  </style>
</head>
<body>

<!-- LOADING -->
<div id="loadingOverlay" class="spinner-backdrop">
  <div class="spinner-box">
    <div class="spinner-border spinner-border-sm text-primary"></div>
    <span id="loadingText" class="fw-semibold text-dark">Memuat data monitoring...</span>
  </div>
</div>

<!-- TOAST -->
<div class="toast-container position-fixed top-0 end-0 p-3" style="z-index: 3100;">
  <div id="toastEl" class="toast align-items-center text-bg-dark border-0" role="alert">
    <div class="d-flex">
      <div class="toast-body" id="toastText">Notifikasi</div>
      <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast"></button>
    </div>
  </div>
</div>

<!-- TOP HEADER -->
<header class="portal-header d-flex flex-wrap justify-content-between align-items-center gap-2">
  <div class="portal-logo">
    <div class="portal-logo-badge"><i class="bi bi-bank2"></i> MONBIS</div>
    <div>
      <span class="fw-bold" style="font-size: 0.98rem;">MONITORING & EVALUASI KREDIT — DESEMBER 2026</span>
      <span class="portal-sub">Sinkronisasi Langsung Spreadsheet Monev_Des 2026 • Proyeksi RBB & Target Monev</span>
    </div>
  </div>

  <div class="d-flex align-items-center gap-2 flex-wrap">
    <span class="badge bg-warning text-dark fw-bold px-2 py-1" id="branchPill">MEMUAT...</span>
    <span class="small text-light opacity-75 d-none d-md-inline" id="syncTime">-</span>
  </div>
</header>

<!-- SUB NAV -->
<nav class="portal-nav">
  <ul class="nav nav-pills gap-1 flex-nowrap overflow-auto" id="portalTabs" role="tablist">
    <li class="nav-item">
      <button class="nav-link active" data-bs-toggle="pill" data-bs-target="#tabSummary" onclick="setExportTarget('matrixTable')">
        <i class="bi bi-grid-1x2-fill"></i> Ringkasan & Dashboard
      </button>
    </li>
    <li class="nav-item">
      <button class="nav-link" data-bs-toggle="pill" data-bs-target="#tabBranchDetail" onclick="ensureLoaded('branch')">
        <i class="bi bi-building"></i> Rekap Per Cabang
      </button>
    </li>
    <li class="nav-item">
      <button class="nav-link" data-bs-toggle="pill" data-bs-target="#tabDebitur" onclick="setExportTarget('debiturResultTable')">
        <i class="bi bi-person-lines-fill"></i> Data Debitur
      </button>
    </li>
    <li class="nav-item">
      <button class="nav-link" data-bs-toggle="pill" data-bs-target="#tabCommitment" onclick="ensureLoaded('commitment')">
        <i class="bi bi-bar-chart-steps"></i> Komitmen & Pipeline
      </button>
    </li>
    <li class="nav-item">
      <button class="nav-link" data-bs-toggle="pill" data-bs-target="#tabEntry" onclick="setExportTarget(null)">
        <i class="bi bi-pencil-square"></i> Input Progres
      </button>
    </li>
  </ul>
</nav>

<div class="container-fluid py-3 px-3">
  <!-- GLOBAL FILTER BAR -->
  <div class="filter-strip d-flex flex-wrap justify-content-between align-items-center gap-2">
    <div class="d-flex flex-wrap align-items-center gap-2">
      <label for="branchSelect" class="fw-bold small text-secondary mb-0">
        <i class="bi bi-geo-alt-fill text-primary"></i> UNIT / KANTOR CABANG:
      </label>
      <select id="branchSelect" class="form-select form-select-sm fw-semibold" style="width: 220px;" onchange="onBranchChange()">
        <option value="CURRENT">Memuat...</option>
      </select>
    </div>

    <div class="d-flex align-items-center gap-2">
      <button class="btn btn-sm btn-outline-primary fw-semibold" onclick="forceRefresh()">
        <i class="bi bi-arrow-repeat"></i> Sinkronkan Data
      </button>
      <button class="btn btn-sm btn-success fw-semibold" onclick="exportToExcel()">
        <i class="bi bi-download"></i> Unduh Excel
      </button>
    </div>
  </div>

  <!-- TAB CONTENTS -->
  <div class="tab-content">

    <!-- 1. RINGKASAN & DASHBOARD -->
    <div class="tab-pane fade show active" id="tabSummary">
      <!-- KPI CARDS -->
      <div class="row g-2 g-md-3 mb-3" id="kpiCards"></div>

      <!-- CHARTS -->
      <div class="row g-3 mb-3">
        <div class="col-lg-8">
          <div class="portal-card h-100">
            <div class="portal-card-header">
              <h6 class="portal-card-title"><i class="bi bi-bar-chart-fill"></i> Perbandingan Kolektibilitas (Miliar Rp)</h6>
              <span class="small text-muted">Aktual vs Proyeksi Dec-26 vs Target RBB</span>
            </div>
            <div class="p-3" style="height: 265px;">
              <canvas id="barChart"></canvas>
            </div>
          </div>
        </div>
        <div class="col-lg-4">
          <div class="portal-card h-100">
            <div class="portal-card-header">
              <h6 class="portal-card-title"><i class="bi bi-pie-chart-fill"></i> Komposisi Kredit Aktual</h6>
              <span class="small text-muted">L / DP / KL / D / M</span>
            </div>
            <div class="p-3" style="height: 265px;">
              <canvas id="pieChart"></canvas>
            </div>
          </div>
        </div>
      </div>

      <!-- MATRIX TABLE -->
      <div class="portal-card">
        <div class="portal-card-header">
          <h6 class="portal-card-title"><i class="bi bi-table"></i> Tabel Monitoring Proyeksi RBB 2026 & Target Monev</h6>
          <span class="small text-muted">Sumber: Sheet Dashboard_Master</span>
        </div>
        <div class="table-container tabular-nums">
          <table class="table table-bordered table-hover align-middle mb-0" id="matrixTable">
            <thead>
              <tr>
                <th>Komponen</th>
                <th class="text-end">AKTUAL</th>
                <th class="text-end">Proyeksi Dec-26</th>
                <th class="text-end">Carry Over</th>
                <th class="text-end">Target Dec-26 (Monev)</th>
                <th class="text-end">Target vs Proyeksi</th>
                <th class="text-end">Target RBB 2026</th>
                <th class="text-end">TARGET MONEV</th>
                <th class="text-end">AKTUAL vs MONEV</th>
              </tr>
            </thead>
            <tbody id="matrixTbody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- 2. REKAP PER CABANG -->
    <div class="tab-pane fade" id="tabBranchDetail">
      <div class="portal-card">
        <div class="portal-card-header">
          <h6 class="portal-card-title"><i class="bi bi-building"></i> Data Lembar Kerja Cabang (1_KCU s.d. 28_BTG)</h6>
          <div class="d-flex flex-wrap gap-2">
            <select id="branchSheetDropdown" class="form-select form-select-sm" style="width: 190px;" onchange="loadSheetInto('branch', this.value)"></select>
            <input type="text" class="form-control form-control-sm" style="width: 220px;" placeholder="Cari baris..." oninput="filterRows('branchTableWrap', this.value)">
          </div>
        </div>
        <div id="branchTableWrap" class="table-container tabular-nums"></div>
      </div>
    </div>

    <!-- 3. DATA DEBITUR -->
    <div class="tab-pane fade" id="tabDebitur">
      <div class="portal-card">
        <div class="portal-card-header">
          <h6 class="portal-card-title"><i class="bi bi-search"></i> Pencarian Nominatif Debitur</h6>
          <span class="small text-muted" id="debiturCountLabel">Siap mencari</span>
        </div>
        <div class="p-3">
          <form class="row g-2 mb-3" onsubmit="searchDebiturSubmit(event)">
            <div class="col-md-5">
              <input type="text" id="qDebitur" class="form-control form-control-sm" placeholder="Nama debitur, no. rekening, atau kolektibilitas...">
            </div>
            <div class="col-md-4">
              <input type="text" id="qBranch" class="form-control form-control-sm" placeholder="Filter cabang (opsional)">
            </div>
            <div class="col-md-3 d-flex gap-1">
              <button type="submit" class="btn btn-sm btn-primary w-100 fw-semibold"><i class="bi bi-search"></i> Cari</button>
              <button type="button" class="btn btn-sm btn-outline-secondary" onclick="clearDebitur()"><i class="bi bi-x"></i></button>
            </div>
          </form>
          <div id="debiturTableWrap" class="table-container tabular-nums">
            <div class="p-4 text-center text-muted small">Masukkan kata kunci lalu tekan <strong>Cari</strong>.</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 4. KOMITMEN & PIPELINE -->
    <div class="tab-pane fade" id="tabCommitment">
      <div class="portal-card">
        <div class="portal-card-header">
          <div class="d-flex flex-wrap gap-1" id="commitSheetBtns">
            <button class="btn btn-sm btn-primary" data-sheet="KOMITMEN DES" onclick="switchCommitSheet(this)">KOMITMEN DES</button>
            <button class="btn btn-sm btn-outline-primary" data-sheet="Proyeksi Desember" onclick="switchCommitSheet(this)">Proyeksi Desember</button>
            <button class="btn btn-sm btn-outline-primary" data-sheet="Pipeline Kredit" onclick="switchCommitSheet(this)">Pipeline Kredit</button>
            <button class="btn btn-sm btn-outline-primary" data-sheet="Pelunasan" onclick="switchCommitSheet(this)">Pelunasan</button>
            <button class="btn btn-sm btn-outline-primary" data-sheet="04_Skenario" onclick="switchCommitSheet(this)">04_Skenario</button>
          </div>
          <input type="text" class="form-control form-control-sm" style="width: 220px;" placeholder="Filter data..." oninput="filterRows('commitTableWrap', this.value)">
        </div>
        <div id="commitTableWrap" class="table-container tabular-nums"></div>
      </div>
    </div>

    <!-- 5. INPUT PROGRES -->
    <div class="tab-pane fade" id="tabEntry">
      <div class="portal-card" style="max-width: 660px;">
        <div class="portal-card-header">
          <h6 class="portal-card-title"><i class="bi bi-cloud-upload"></i> Input Progres Komitmen / Pipeline</h6>
        </div>
        <form class="p-3" onsubmit="submitEntryForm(event)">
          <div class="row g-3">
            <div class="col-md-6">
              <label class="form-label small fw-bold">Sheet Tujuan</label>
              <select id="entrySheet" class="form-select form-select-sm" required>
                <option value="Pipeline Kredit">Pipeline Kredit</option>
                <option value="Pelunasan">Pelunasan</option>
                <option value="KOMITMEN DES">KOMITMEN DES</option>
              </select>
            </div>
            <div class="col-md-6">
              <label class="form-label small fw-bold">Kantor Cabang</label>
              <input type="text" id="entryBranch" class="form-control form-control-sm" placeholder="Contoh: KC. Kota Pekalongan" required>
            </div>
            <div class="col-12">
              <label class="form-label small fw-bold">Nama Debitur / Keterangan</label>
              <input type="text" id="entryDesc" class="form-control form-control-sm" placeholder="Nama debitur atau uraian komitmen" required>
            </div>
            <div class="col-md-6">
              <label class="form-label small fw-bold">Nominal (Rp)</label>
              <input type="number" id="entryNominal" class="form-control form-control-sm tabular-nums" min="0" step="any" placeholder="0" required>
            </div>
            <div class="col-md-6">
              <label class="form-label small fw-bold">Status / Kolektibilitas</label>
              <select id="entryStatus" class="form-select form-select-sm">
                <option value="Lancar (L)">Lancar (L)</option>
                <option value="DPK (DP)">DPK (DP)</option>
                <option value="Kurang Lancar (KL)">Kurang Lancar (KL)</option>
                <option value="Diragukan (D)">Diragukan (D)</option>
                <option value="Macet (M)">Macet (M)</option>
                <option value="Lunas / Recovery">Lunas / Recovery</option>
              </select>
            </div>
          </div>
          <div class="mt-3 d-flex gap-2">
            <button type="submit" class="btn btn-sm btn-primary fw-semibold px-3"><i class="bi bi-save"></i> Simpan ke Spreadsheet</button>
            <button type="reset" class="btn btn-sm btn-outline-secondary">Reset</button>
          </div>
        </form>
      </div>
    </div>

  </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<script>
  // Isi jika di-host di luar Google Apps Script (misalnya GitHub Pages)
  const GAS_API_URL = "";

  const ALL_BRANCHES = [
    "KONSOLIDASI", "KC. Utama", "KC. Rembang", "KC. Pati", "KC. Demak", "KC. Kendal",
    "KC. Salatiga", "KC. Semarang", "KC. Wonogiri", "KC. Kota Surakarta", "KC. Karanganyar",
    "KC. Sukoharjo", "KC. Sragen", "KC. Boyolali", "KC. Magelang", "KC. Wonosobo",
    "KC. Purworejo", "KC. Kebumen", "KC. Banjarnegara", "KC. Purbalingga", "KC. Banyumas",
    "KC. Cilacap", "KC. Kab. Tegal", "KC. Brebes", "KC. Kota Tegal", "KC. Pemalang",
    "KC. Kota Pekalongan", "KC. Kab. Pekalongan", "KC. Batang"
  ];

  let barChartObj = null;
  let pieChartObj = null;
  let exportTableId = "matrixTable";
  const tabCacheState = { branch: false, commitment: false };

  function notify(msg, type = "dark") {
    const el = document.getElementById("toastEl");
    el.className = `toast align-items-center text-bg-${type} border-0`;
    document.getElementById("toastText").textContent = msg;
    new bootstrap.Toast(el, { delay: 3000 }).show();
  }

  function toggleLoading(show, msg = "Memproses...") {
    document.getElementById("loadingText").textContent = msg;
    document.getElementById("loadingOverlay").style.display = show ? "flex" : "none";
  }

  function setExportTarget(id) {
    exportTableId = id;
  }

  function callServer(fn, params = {}) {
    return new Promise((resolve, reject) => {
      if (typeof google !== "undefined" && google.script && google.script.run) {
        const exec = google.script.run.withSuccessHandler(resolve).withFailureHandler(reject);
        if (fn === "getInitData") exec.getInitData(Boolean(params.force));
        else if (fn === "getDashboardByBranch") exec.getDashboardByBranch(params.branch);
        else if (fn === "getGenericSheetData") exec.getGenericSheetData(params.sheet, params.limit || 350);
        else if (fn === "searchDebitur") exec.searchDebitur(params.q, params.branch);
        else if (fn === "processWriteAction") exec.processWriteAction(params);
      } else if (GAS_API_URL) {
        if (fn === "processWriteAction") {
          fetch(GAS_API_URL, { method: "POST", body: JSON.stringify(params) })
            .then(r => r.json()).then(res => res.status === "success" ? resolve(res.data) : reject(res.message)).catch(reject);
        } else {
          const u = new URL(GAS_API_URL);
          u.searchParams.set("action", fn === "getGenericSheetData" ? "getSheetData" : fn);
          Object.entries(params).forEach(([k, v]) => u.searchParams.set(k, v));
          fetch(u).then(r => r.json()).then(res => res.status === "success" ? resolve(res.data) : reject(res.message)).catch(reject);
        }
      } else {
        reject("URL Web App belum dikonfigurasi.");
      }
    });
  }

  function toNum(v) {
    if (!v) return 0;
    const n = parseFloat(String(v).replace(/\./g, "").replace(/,/g, ".").replace(/[^0-9.-]/g, ""));
    return isNaN(n) ? 0 : n;
  }

  function diffClass(v) {
    const n = toNum(v);
    return n < 0 ? "neg-val" : (n > 0 ? "pos-val" : "");
  }

  async function initPortal(force = false) {
    toggleLoading(true, "Menghubungkan ke Monev_Des 2026...");
    try {
      const init = await callServer("getInitData", { force });
      document.getElementById("syncTime").textContent = "Sinkron: " + init.lastUpdated;

      document.getElementById("branchSheetDropdown").innerHTML =
        (init.branchSheets || []).map(s => `<option value="${s}">${s}</option>`).join("");

      const sel = document.getElementById("branchSelect");
      sel.innerHTML = ALL_BRANCHES.map(b => `<option value="${b}">${b}</option>`).join("");
      if (init.dashboard && init.dashboard.selectedBranch) {
        sel.value = init.dashboard.selectedBranch;
      }

      renderSummary(init.dashboard);
    } catch (err) {
      notify("Gagal memuat: " + err, "danger");
    } finally {
      toggleLoading(false);
    }
  }

  async function forceRefresh() {
    tabCacheState.branch = false;
    tabCacheState.commitment = false;
    await initPortal(true);
    notify("Data berhasil diperbarui dari Spreadsheet", "success");
  }

  async function onBranchChange() {
    const branch = document.getElementById("branchSelect").value;
    toggleLoading(true, `Memuat data ${branch}...`);
    try {
      const dash = await callServer("getDashboardByBranch", { branch });
      renderSummary(dash);
      notify(`Unit aktif: ${branch}`, "primary");
    } catch (err) {
      notify("Gagal ganti cabang: " + err, "danger");
    } finally {
      toggleLoading(false);
    }
  }

  function renderSummary(dash) {
    if (!dash || dash.error) return;
    document.getElementById("branchPill").textContent = (dash.selectedBranch || "KONSOLIDASI").toUpperCase();

    const rows = dash.summaryRows || [];
    document.getElementById("matrixTbody").innerHTML = rows.map(r => {
      const hi = r.komponen.includes("Total") || r.komponen === "NPL" ? "row-highlight" : "";
      return `
        <tr class="${hi}">
          <td>${r.komponen}</td>
          <td class="text-end">${r.aktual}</td>
          <td class="text-end">${r.proyeksiDec}</td>
          <td class="text-end ${diffClass(r.carryOver)}">${r.carryOver}</td>
          <td class="text-end">${r.targetDec}</td>
          <td class="text-end ${diffClass(r.targetVsProyeksi)}">${r.targetVsProyeksi}</td>
          <td class="text-end">${r.targetRbb}</td>
          <td class="text-end">${r.targetMonev}</td>
          <td class="text-end ${diffClass(r.aktualVsMonev)}">${r.aktualVsMonev}</td>
        </tr>`;
    }).join("");

    const map = Object.fromEntries(rows.map(r => [r.komponen, r]));
    const tot = map["Total Kredit / Saldo Bank"] || {};
    const l = map["L"] || {};
    const dp = map["DP"] || {};
    const npl = map["NPL"] || {};

    const nplPct = toNum(tot.aktual) > 0 ? ((toNum(npl.aktual) / toNum(tot.aktual)) * 100).toFixed(2) + "%" : "-";

    document.getElementById("kpiCards").innerHTML = `
      <div class="col-6 col-md-4 col-xl">
        <div class="metric-card" style="--m-color:#0e3a73;">
          <div class="metric-label">Total Kredit Aktual</div>
          <div class="metric-value tabular-nums">Rp ${tot.aktual || "-"}</div>
          <div class="metric-foot">RBB: ${tot.targetRbb || "-"}</div>
        </div>
      </div>
      <div class="col-6 col-md-4 col-xl">
        <div class="metric-card" style="--m-color:#15803d;">
          <div class="metric-label">Kredit Lancar (L)</div>
          <div class="metric-value text-success tabular-nums">Rp ${l.aktual || "-"}</div>
          <div class="metric-foot">Proyeksi Dec: ${l.proyeksiDec || "-"}</div>
        </div>
      </div>
      <div class="col-6 col-md-4 col-xl">
        <div class="metric-card" style="--m-color:#ca8a04;">
          <div class="metric-label">DPK (DP)</div>
          <div class="metric-value tabular-nums">Rp ${dp.aktual || "-"}</div>
          <div class="metric-foot">Target Monev: ${dp.targetMonev || "-"}</div>
        </div>
      </div>
      <div class="col-6 col-md-6 col-xl">
        <div class="metric-card" style="--m-color:#dc2626;">
          <div class="metric-label">Total NPL Aktual</div>
          <div class="metric-value text-danger tabular-nums">Rp ${npl.aktual || "-"}</div>
          <div class="metric-foot">Target Monev: ${npl.targetMonev || "-"}</div>
        </div>
      </div>
      <div class="col-6 col-md-6 col-xl">
        <div class="metric-card" style="--m-color:#f59e0b;">
          <div class="metric-label">Rasio NPL Aktual</div>
          <div class="metric-value tabular-nums">${nplPct}</div>
          <div class="metric-foot">Proyeksi NPL: ${npl.proyeksiDec || "-"}</div>
        </div>
      </div>
    `;

    drawCharts(rows);
  }

  function drawCharts(rows) {
    const kRows = rows.filter(r => ["L", "DP", "KL", "D", "M"].includes(r.komponen));
    const labels = kRows.map(r => r.komponen);
    const akt = kRows.map(r => toNum(r.aktual) / 1e9);
    const pro = kRows.map(r => toNum(r.proyeksiDec) / 1e9);
    const rbb = kRows.map(r => toNum(r.targetRbb) / 1e9);

    if (barChartObj) barChartObj.destroy();
    barChartObj = new Chart(document.getElementById("barChart"), {
      type: "bar",
      data: {
        labels,
        datasets: [
          { label: "Aktual", data: akt, backgroundColor: "#0e3a73" },
          { label: "Proyeksi Dec-26", data: pro, backgroundColor: "#0284c7" },
          { label: "Target RBB", data: rbb, backgroundColor: "#cbd5e1" }
        ]
      },
      options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: "bottom" } } }
    });

    if (pieChartObj) pieChartObj.destroy();
    pieChartObj = new Chart(document.getElementById("pieChart"), {
      type: "doughnut",
      data: {
        labels,
        datasets: [{ data: akt, backgroundColor: ["#15803d", "#eab308", "#f97316", "#ef4444", "#7f1d1d"] }]
      },
      options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: "bottom" } } }
    });
  }

  function ensureLoaded(key) {
    if (key === "branch") {
      setExportTarget("branchGridTable");
      if (!tabCacheState.branch) {
        loadSheetInto("branch", document.getElementById("branchSheetDropdown").value || "1_KCU");
        tabCacheState.branch = true;
      }
    } else if (key === "commitment") {
      setExportTarget("commitGridTable");
      if (!tabCacheState.commitment) {
        loadSheetInto("commitment", "KOMITMEN DES");
        tabCacheState.commitment = true;
      }
    }
  }

  function switchCommitSheet(btn) {
    document.querySelectorAll("#commitSheetBtns button").forEach(b => b.className = "btn btn-sm btn-outline-primary");
    btn.className = "btn btn-sm btn-primary";
    loadSheetInto("commitment", btn.dataset.sheet);
  }

  async function loadSheetInto(mode, sheetName) {
    const wrapId = mode === "branch" ? "branchTableWrap" : "commitTableWrap";
    const tblId = mode === "branch" ? "branchGridTable" : "commitGridTable";
    exportTableId = tblId;

    toggleLoading(true, `Membaca ${sheetName}...`);
    try {
      const rows = await callServer("getGenericSheetData", { sheet: sheetName, limit: 350 });
      renderGrid(rows, wrapId, tblId);
    } catch (err) {
      document.getElementById(wrapId).innerHTML = `<div class="alert alert-danger m-2">${err}</div>`;
    } finally {
      toggleLoading(false);
    }
  }

  function renderGrid(rows, wrapId, tblId) {
    const wrap = document.getElementById(wrapId);
    if (!rows || rows.length === 0) {
      wrap.innerHTML = `<div class="p-4 text-center text-muted small">Tidak ada data.</div>`;
      return;
    }
    const th = rows[0].map(h => `<th>${h || "-"}</th>`).join("");
    const tb = rows.slice(1).map(r => `<tr>${r.map(c => `<td>${c}</td>`).join("")}</tr>`).join("");
    wrap.innerHTML = `<table class="table table-bordered table-striped table-hover mb-0" id="${tblId}"><thead><tr>${th}</tr></thead><tbody>${tb}</tbody></table>`;
  }

  function filterRows(wrapId, kw) {
    const q = kw.toLowerCase().trim();
    document.querySelectorAll(`#${wrapId} tbody tr`).forEach(tr => {
      tr.style.display = tr.textContent.toLowerCase().includes(q) ? "" : "none";
    });
  }

  async function searchDebiturSubmit(e) {
    e.preventDefault();
    const q = document.getElementById("qDebitur").value.trim();
    const branch = document.getElementById("qBranch").value.trim();
    toggleLoading(true, "Mencari debitur...");
    try {
      const res = await callServer("searchDebitur", { q, branch });
      const rows = res.headers && res.headers.length ? [res.headers, ...(res.rows || [])] : [];
      document.getElementById("debiturCountLabel").textContent = `${res.rows ? res.rows.length : 0} data ditemukan`;
      renderGrid(rows, "debiturTableWrap", "debiturResultTable");
      exportTableId = "debiturResultTable";
    } catch (err) {
      notify("Gagal mencari: " + err, "danger");
    } finally {
      toggleLoading(false);
    }
  }

  function clearDebitur() {
    document.getElementById("qDebitur").value = "";
    document.getElementById("qBranch").value = "";
    document.getElementById("debiturCountLabel").textContent = "Siap mencari";
    document.getElementById("debiturTableWrap").innerHTML = `<div class="p-4 text-center text-muted small">Masukkan kata kunci lalu tekan <strong>Cari</strong>.</div>`;
  }

  async function submitEntryForm(e) {
    e.preventDefault();
    const payload = {
      type: "APPEND_ROW",
      sheetName: document.getElementById("entrySheet").value,
      rowData: [
        new Date().toLocaleDateString("id-ID"),
        document.getElementById("entryBranch").value.trim(),
        document.getElementById("entryDesc").value.trim(),
        Number(document.getElementById("entryNominal").value),
        document.getElementById("entryStatus").value
      ]
    };
    toggleLoading(true, "Menyimpan data...");
    try {
      const res = await callServer("processWriteAction", payload);
      notify(res.message, "success");
      e.target.reset();
      tabCacheState.commitment = false;
    } catch (err) {
      notify("Gagal menyimpan: " + err, "danger");
    } finally {
      toggleLoading(false);
    }
  }

  function exportToExcel() {
    const el = exportTableId ? document.getElementById(exportTableId) : null;
    if (!el) return notify("Tidak ada tabel aktif untuk diunduh.", "warning");
    const wb = XLSX.utils.table_to_book(el, { sheet: "MONBIS_MONEV" });
    const br = document.getElementById("branchPill").textContent.replace(/[^a-zA-Z0-9_-]/g, "_");
    XLSX.writeFile(wb, `MONBIS_${br}_${new Date().toISOString().slice(0, 10)}.xlsx`);
    notify("File Excel berhasil diunduh", "success");
  }

  window.addEventListener("DOMContentLoaded", () => initPortal(false));
</script>
</body>
</html>
