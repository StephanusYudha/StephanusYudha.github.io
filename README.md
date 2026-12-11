<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portal Monitoring & Data | stephanusyudha.github.io</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
  <style>
    :root {
      --navy: #081d38;
      --blue: #14539e;
      --accent: #0ea5e9;
      --surface: #f1f5f9;
      --border: #dbe3ec;
    }

    body {
      background-color: var(--surface);
      color: #0f172a;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      font-size: 0.88rem;
    }

    .num {
      font-variant-numeric: tabular-nums;
    }

    .app-header {
      background: linear-gradient(95deg, var(--navy) 0%, var(--blue) 70%, #1d6fd8 100%);
      color: #fff;
      padding: 0.65rem 1.2rem;
      border-bottom: 3px solid #f59e0b;
    }

    .sub-bar {
      background: #fff;
      border-bottom: 1px solid var(--border);
      padding: 0.4rem 1.2rem;
    }

    .sub-bar .nav-link {
      color: #334155;
      font-weight: 600;
      font-size: 0.82rem;
      border-radius: 6px;
      padding: 0.42rem 0.8rem;
    }

    .sub-bar .nav-link.active {
      background: var(--blue);
      color: #fff;
    }

    .panel {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 10px;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04);
    }

    .panel-head {
      padding: 0.65rem 1rem;
      border-bottom: 1px solid var(--border);
      background: #f8fafc;
      border-radius: 10px 10px 0 0;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .kpi-card {
      background: #fff;
      border: 1px solid var(--border);
      border-top: 3px solid var(--k-color, var(--blue));
      border-radius: 10px;
      padding: 0.85rem 1rem;
      height: 100%;
    }

    .kpi-lbl {
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
      color: #64748b;
      letter-spacing: 0.4px;
    }

    .kpi-val {
      font-size: 1.2rem;
      font-weight: 700;
      margin: 0.2rem 0;
    }

    .table-box {
      max-height: 500px;
      overflow: auto;
    }

    .table thead th {
      position: sticky;
      top: 0;
      background: var(--blue);
      color: #fff;
      font-size: 0.74rem;
      text-transform: uppercase;
      white-space: nowrap;
      z-index: 2;
    }

    .table tbody td {
      font-size: 0.82rem;
      white-space: nowrap;
      vertical-align: middle;
    }

    .neg { color: #dc2626; font-weight: 600; }
    .pos { color: #15803d; font-weight: 600; }

    #loadingBar {
      position: fixed;
      inset: 0;
      background: rgba(8, 29, 56, 0.25);
      backdrop-filter: blur(1.5px);
      z-index: 2000;
      display: none;
      align-items: center;
      justify-content: center;
    }
  </style>
</head>
<body>

<!-- LOADING -->
<div id="loadingBar">
  <div class="bg-white border rounded-3 px-4 py-3 shadow d-flex align-items-center gap-2">
    <div class="spinner-border spinner-border-sm text-primary"></div>
    <span id="loadingMsg" class="fw-semibold small">Memuat data...</span>
  </div>
</div>

<!-- TOAST -->
<div class="toast-container position-fixed top-0 end-0 p-3" style="z-index: 2200;">
  <div id="toastBox" class="toast align-items-center text-bg-dark border-0" role="alert">
    <div class="d-flex">
      <div class="toast-body small" id="toastMsg">Siap</div>
      <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast"></button>
    </div>
  </div>
</div>

<!-- HEADER -->
<header class="app-header d-flex flex-wrap justify-content-between align-items-center gap-2">
  <div class="d-flex align-items-center gap-2">
    <span class="badge bg-warning text-dark fw-bold px-2 py-2"><i class="bi bi-layers-half"></i> PORTAL</span>
    <div>
      <div class="fw-bold" style="font-size: 0.96rem;">SISTEM MONITORING & DATA TERPADU</div>
      <div class="small text-light opacity-75">stephanusyudha.github.io • Google Sheets & Apps Script</div>
    </div>
  </div>
  <div class="d-flex align-items-center gap-2">
    <span class="badge rounded-pill bg-success bg-opacity-25 border border-success-subtle text-white px-3 py-2" id="statusBadge">
      <i class="bi bi-check-circle-fill text-success"></i> Online Ready
    </span>
    <span class="small text-light opacity-75 d-none d-md-inline" id="lastSync">-</span>
  </div>
</header>

<!-- NAV -->
<nav class="sub-bar">
  <ul class="nav nav-pills gap-1 flex-nowrap overflow-auto" role="tablist">
    <li class="nav-item">
      <button class="nav-link active" data-bs-toggle="pill" data-bs-target="#viewRingkasan">
        <i class="bi bi-speedometer2"></i> Ringkasan
      </button>
    </li>
    <li class="nav-item">
      <button class="nav-link" data-bs-toggle="pill" data-bs-target="#viewData">
        <i class="bi bi-table"></i> Data & Pencarian
      </button>
    </li>
    <li class="nav-item">
      <button class="nav-link" data-bs-toggle="pill" data-bs-target="#viewInput">
        <i class="bi bi-plus-square"></i> Input / Update
      </button>
    </li>
    <li class="nav-item">
      <button class="nav-link" data-bs-toggle="pill" data-bs-target="#viewPengaturan">
        <i class="bi bi-sliders"></i> Koneksi & Impor Excel
      </button>
    </li>
  </ul>
</nav>

<!-- CONTENT -->
<main class="container-fluid py-3 px-3">
  <div class="tab-content">

    <!-- TAB 1: RINGKASAN -->
    <div class="tab-pane fade show active" id="viewRingkasan">
      <div class="panel p-2 mb-3 d-flex flex-wrap justify-content-between align-items-center gap-2">
        <div class="d-flex align-items-center gap-2 flex-wrap">
          <span class="small fw-bold text-secondary px-1">FILTER / UNIT:</span>
          <select id="unitFilter" class="form-select form-select-sm fw-semibold" style="width: 220px;" onchange="applyUnitFilter()">
            <option value="ALL">Semua Unit / Konsolidasi</option>
          </select>
        </div>
        <div class="d-flex gap-2">
          <button class="btn btn-sm btn-outline-primary fw-semibold" onclick="syncFromApi()">
            <i class="bi bi-arrow-clockwise"></i> Refresh Data
          </button>
          <button class="btn btn-sm btn-success fw-semibold" onclick="exportTable('summaryGrid', 'Ringkasan_Data')">
            <i class="bi bi-file-earmark-excel"></i> Export Excel
          </button>
        </div>
      </div>

      <div class="row g-2 g-md-3 mb-3" id="kpiGrid"></div>

      <div class="row g-3 mb-3">
        <div class="col-lg-8">
          <div class="panel h-100">
            <div class="panel-head">
              <span class="fw-bold small text-uppercase">Grafik Perbandingan Utama</span>
              <span class="small text-muted" id="chartUnitLabel">-</span>
            </div>
            <div class="p-3" style="height: 260px;">
              <canvas id="mainBarChart"></canvas>
            </div>
          </div>
        </div>
        <div class="col-lg-4">
          <div class="panel h-100">
            <div class="panel-head">
              <span class="fw-bold small text-uppercase">Distribusi Komposisi</span>
            </div>
            <div class="p-3" style="height: 260px;">
              <canvas id="subDoughnutChart"></canvas>
            </div>
          </div>
        </div>
      </div>

      <div class="panel">
        <div class="panel-head">
          <span class="fw-bold small text-uppercase">Tabel Ringkasan</span>
          <span class="small text-muted" id="summaryRowCount">0 baris</span>
        </div>
        <div class="table-box num">
          <table class="table table-bordered table-hover mb-0" id="summaryGrid">
            <thead><tr id="summaryHead"></tr></thead>
            <tbody id="summaryBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- TAB 2: DATA & PENCARIAN -->
    <div class="tab-pane fade" id="viewData">
      <div class="panel">
        <div class="panel-head">
          <span class="fw-bold small text-uppercase">Eksplorasi Data & Pencarian Cepat</span>
          <div class="d-flex gap-2 flex-wrap">
            <input type="text" id="quickSearch" class="form-control form-control-sm" style="width: 240px;" placeholder="Cari nama, kode, status..." oninput="debouncedFilter()">
            <button class="btn btn-sm btn-success fw-semibold" onclick="exportTable('masterGrid', 'Data_Tersaring')">
              <i class="bi bi-download"></i> Excel
            </button>
          </div>
        </div>
        <div class="table-box num">
          <table class="table table-bordered table-striped table-hover mb-0" id="masterGrid">
            <thead><tr id="masterHead"></tr></thead>
            <tbody id="masterBody"></tbody>
          </table>
        </div>
        <div class="p-2 border-top d-flex justify-content-between align-items-center flex-wrap gap-2 bg-light rounded-bottom">
          <small class="text-muted" id="pageInfo">Halaman 1</small>
          <div class="btn-group btn-group-sm">
            <button class="btn btn-outline-secondary" onclick="prevPage()"><i class="bi bi-chevron-left"></i> Prev</button>
            <button class="btn btn-outline-secondary" onclick="nextPage()">Next <i class="bi bi-chevron-right"></i></button>
          </div>
        </div>
      </div>
    </div>

    <!-- TAB 3: INPUT / UPDATE -->
    <div class="tab-pane fade" id="viewInput">
      <div class="panel" style="max-width: 660px;">
        <div class="panel-head">
          <span class="fw-bold small text-uppercase">Tambah / Kirim Data ke Google Sheets</span>
        </div>
        <form class="p-3" onsubmit="submitForm(event)">
          <div class="row g-3">
            <div class="col-md-6">
              <label class="form-label small fw-bold">Target Sheet / Kategori</label>
              <input type="text" id="fTarget" class="form-control form-control-sm" value="Pipeline Kredit" required>
            </div>
            <div class="col-md-6">
              <label class="form-label small fw-bold">Unit / Cabang</label>
              <input type="text" id="fUnit" class="form-control form-control-sm" placeholder="Contoh: KC. Kota Pekalongan" required>
            </div>
            <div class="col-12">
              <label class="form-label small fw-bold">Nama / Keterangan</label>
              <input type="text" id="fDesc" class="form-control form-control-sm" placeholder="Nama nasabah/debitur atau catatan progres" required>
            </div>
            <div class="col-md-6">
              <label class="form-label small fw-bold">Nominal / Nilai</label>
              <input type="number" id="fNominal" class="form-control form-control-sm num" step="any" placeholder="0" required>
            </div>
            <div class="col-md-6">
              <label class="form-label small fw-bold">Status</label>
              <input type="text" id="fStatus" class="form-control form-control-sm" placeholder="Aktif / Proses / Lunas">
            </div>
          </div>
          <div class="mt-3 d-flex gap-2">
            <button type="submit" class="btn btn-sm btn-primary fw-semibold px-3">
              <i class="bi bi-send"></i> Kirim Data
            </button>
            <button type="reset" class="btn btn-sm btn-outline-secondary">Reset</button>
          </div>
        </form>
      </div>
    </div>

    <!-- TAB 4: KONEKSI & IMPOR EXCEL -->
    <div class="tab-pane fade" id="viewPengaturan">
      <div class="row g-3">
        <div class="col-lg-6">
          <div class="panel h-100">
            <div class="panel-head">
              <span class="fw-bold small text-uppercase">Konfigurasi URL Google Apps Script</span>
            </div>
            <div class="p-3">
              <label class="form-label small fw-bold">Endpoint Web App (/exec)</label>
              <input type="url" id="cfgGasUrl" class="form-control form-control-sm mb-2" placeholder="https://script.google.com/macros/s/.../exec">
              <button class="btn btn-sm btn-primary fw-semibold" onclick="saveGasConfig()">
                <i class="bi bi-check2"></i> Simpan & Hubungkan
              </button>
              <div class="form-text">Tersimpan otomatis di browser (<code>localStorage</code>).</div>
            </div>
          </div>
        </div>
        <div class="col-lg-6">
          <div class="panel h-100">
            <div class="panel-head">
              <span class="fw-bold small text-uppercase">Impor File Excel / CSV Lokal</span>
            </div>
            <div class="p-3">
              <label class="form-label small fw-bold">Pilih File (.xlsx, .xls, .csv)</label>
              <input type="file" id="excelFileInput" class="form-control form-control-sm" accept=".xlsx,.xls,.csv" onchange="handleExcelImport(event)">
              <div class="form-text">Memproses data langsung di browser tanpa mengunggah file ke server.</div>
            </div>
          </div>
        </div>
      </div>
    </div>

  </div>
</main>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<script>
  const APP_CONFIG = {
    storageKeyUrl: "https://script.google.com/macros/s/AKfycbwcuZnQPmFLd5UkQHPqKkPX9bkVy4Tit2Ia7NpdZgjg8aXylteLFw-MTVDcKvmyf3P7/exec",
    defaultGasUrl: "", // Isi URL Web App Apps Script Anda di sini jika ingin permanen
    pageSize: 30
  };

  let rawHeaders = [];
  let rawRows = [];
  let filteredRows = [];
  let currentPage = 1;
  let barChart = null;
  let doughnutChart = null;
  let filterTimer = null;

  function showLoading(show, msg = "Memproses...") {
    document.getElementById("loadingMsg").textContent = msg;
    document.getElementById("loadingBar").style.display = show ? "flex" : "none";
  }

  function toast(msg, type = "dark") {
    const el = document.getElementById("toastBox");
    el.className = `toast align-items-center text-bg-${type} border-0`;
    document.getElementById("toastMsg").textContent = msg;
    new bootstrap.Toast(el, { delay: 3000 }).show();
  }

  function getGasUrl() {
    return localStorage.getItem(APP_CONFIG.storageKeyUrl) || APP_CONFIG.defaultGasUrl || "";
  }

  function saveGasConfig() {
    const url = document.getElementById("cfgGasUrl").value.trim();
    if (!url) return toast("Masukkan URL Web App terlebih dahulu", "warning");
    localStorage.setItem(APP_CONFIG.storageKeyUrl, url);
    toast("URL tersimpan. Mencoba sinkronisasi...", "success");
    syncFromApi();
  }

  async function syncFromApi() {
    const url = getGasUrl();
    if (!url) {
      toast("URL Apps Script belum diatur. Gunakan menu Koneksi & Impor Excel.", "info");
      return;
    }
    showLoading(true, "Mengambil data dari Google Sheets...");
    try {
      const res = await fetch(`${url}?action=getInitData`);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const json = await res.json();
      if (json.status !== "success") throw new Error(json.message || "Gagal memuat data");

      // Normalisasi data (mendukung struktur dashboard maupun tabel umum)
      if (json.data && json.data.dashboard && Array.isArray(json.data.dashboard.summaryRows)) {
        const sRows = json.data.dashboard.summaryRows;
        rawHeaders = ["Komponen", "Aktual", "Proyeksi Dec-26", "Carry Over", "Target Dec-26", "Target vs Proyeksi", "Target RBB", "Target Monev", "Aktual vs Monev"];
        rawRows = sRows.map(r => [
          r.komponen, r.aktual, r.proyeksiDec, r.carryOver,
          r.targetDec, r.targetVsProyeksi, r.targetRbb, r.targetMonev, r.aktualVsMonev
        ]);
      } else if (Array.isArray(json.data) && json.data.length > 0) {
        rawHeaders = json.data[0];
        rawRows = json.data.slice(1);
      }

      document.getElementById("lastSync").textContent = "Update: " + new Date().toLocaleTimeString("id-ID");
      filteredRows = [...rawRows];
      currentPage = 1;
      renderAllViews();
      toast("Data berhasil disinkronkan", "success");
    } catch (err) {
      toast("Sinkronisasi gagal: " + err.message, "danger");
    } finally {
      showLoading(false);
    }
  }

  function handleExcelImport(e) {
    const file = e.target.files[0];
    if (!file) return;
    showLoading(true, "Membaca file Excel...");
    const reader = new FileReader();
    reader.onload = function(evt) {
      try {
        const data = new Uint8Array(evt.target.result);
        const wb = XLSX.read(data, { type: "array" });
        const sheetName = wb.SheetNames[0];
        const rows = XLSX.utils.sheet_to_json(wb.Sheets[sheetName], { header: 1, defval: "" });
        if (!rows.length) throw new Error("Sheet kosong");

        rawHeaders = rows[0];
        rawRows = rows.slice(1).filter(r => r.some(c => String(c).trim() !== ""));
        filteredRows = [...rawRows];
        currentPage = 1;
        document.getElementById("lastSync").textContent = `File: ${file.name} (${sheetName})`;
        renderAllViews();
        toast(`Berhasil memuat ${rawRows.length} baris dari ${file.name}`, "success");
      } catch (err) {
        toast("Gagal membaca Excel: " + err.message, "danger");
      } finally {
        showLoading(false);
      }
    };
    reader.readAsArrayBuffer(file);
  }

  function parseNum(v) {
    if (typeof v === "number") return isNaN(v) ? 0 : v;
    const n = parseFloat(String(v || "").replace(/\./g, "").replace(/,/g, ".").replace(/[^0-9.-]/g, ""));
    return isNaN(n) ? 0 : n;
  }

  function renderAllViews() {
    renderSummaryTable();
    renderMasterTablePage();
    renderKpiAndCharts();
  }

  function renderKpiAndCharts() {
    const totalRow = rawRows.find(r => String(r[0]).toLowerCase().includes("total kredit")) || rawRows[0] || [];
    const nplRow = rawRows.find(r => String(r[0]).trim().toUpperCase() === "NPL") || [];

    const val1 = totalRow[1] ?? rawRows.length;
    const val2 = totalRow[2] ?? "-";
    const val3 = nplRow[1] ?? "-";
    const val4 = nplRow[2] ?? "-";

    document.getElementById("kpiGrid").innerHTML = `
      <div class="col-6 col-xl-3"><div class="kpi-card" style="--k-color:#14539e"><div class="kpi-lbl">Metrik Utama / Baris</div><div class="kpi-val num">${val1}</div><div class="small text-muted">Total baris aktif: ${rawRows.length}</div></div></div>
      <div class="col-6 col-xl-3"><div class="kpi-card" style="--k-color:#0284c7"><div class="kpi-lbl">Proyeksi / Kolom 3</div><div class="kpi-val num">${val2}</div><div class="small text-muted">Pemantauan periode berjalan</div></div></div>
      <div class="col-6 col-xl-3"><div class="kpi-card" style="--k-color:#dc2626"><div class="kpi-lbl">NPL / Nilai Kritis</div><div class="kpi-val num text-danger">${val3}</div><div class="small text-muted">Evaluasi kualitas portofolio</div></div></div>
      <div class="col-6 col-xl-3"><div class="kpi-card" style="--k-color:#15803d"><div class="kpi-lbl">Proyeksi NPL / Kolom 3</div><div class="kpi-val num text-success">${val4}</div><div class="small text-muted">Target perbaikan berkelanjutan</div></div></div>
    `;

    const chartSource = rawRows.slice(0, 7);
    const labels = chartSource.map(r => String(r[0] || "-").slice(0, 14));
    const s1 = chartSource.map(r => parseNum(r[1]) / 1e9 || parseNum(r[1]));
    const s2 = chartSource.map(r => parseNum(r[2]) / 1e9 || parseNum(r[2]));

    if (barChart) barChart.destroy();
    barChart = new Chart(document.getElementById("mainBarChart"), {
      type: "bar",
      data: {
        labels,
        datasets: [
          { label: rawHeaders[1] || "Seri 1", data: s1, backgroundColor: "#14539e" },
          { label: rawHeaders[2] || "Seri 2", data: s2, backgroundColor: "#0ea5e9" }
        ]
      },
      options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: "bottom" } } }
    });

    if (doughnutChart) doughnutChart.destroy();
    doughnutChart = new Chart(document.getElementById("subDoughnutChart"), {
      type: "doughnut",
      data: {
        labels,
        datasets: [{ data: s1, backgroundColor: ["#14539e", "#0ea5e9", "#15803d", "#f59e0b", "#ef4444", "#64748b", "#7c3aed"] }]
      },
      options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: "bottom" } } }
    });
  }

  function renderSummaryTable() {
    document.getElementById("summaryHead").innerHTML = rawHeaders.map(h => `<th>${h || "-"}</th>`).join("");
    document.getElementById("summaryBody").innerHTML = rawRows.slice(0, 50).map(r =>
      `<tr>${r.map(c => `<td>${c}</td>`).join("")}</tr>`
    ).join("");
    document.getElementById("summaryRowCount").textContent = `${Math.min(rawRows.length, 50)} dari ${rawRows.length} baris`;
  }

  function renderMasterTablePage() {
    document.getElementById("masterHead").innerHTML = rawHeaders.map(h => `<th>${h || "-"}</th>`).join("");
    const totalPages = Math.max(1, Math.ceil(filteredRows.length / APP_CONFIG.pageSize));
    if (currentPage > totalPages) currentPage = totalPages;

    const start = (currentPage - 1) * APP_CONFIG.pageSize;
    const slice = filteredRows.slice(start, start + APP_CONFIG.pageSize);

    document.getElementById("masterBody").innerHTML = slice.map(r =>
      `<tr>${r.map(c => `<td>${c}</td>`).join("")}</tr>`
    ).join("");
    document.getElementById("pageInfo").textContent = `Halaman ${currentPage} dari ${totalPages} (${filteredRows.length} baris)`;
  }

  function debouncedFilter() {
    clearTimeout(filterTimer);
    filterTimer = setTimeout(() => {
      const q = document.getElementById("quickSearch").value.toLowerCase().trim();
      filteredRows = !q ? [...rawRows] : rawRows.filter(r => r.join(" ").toLowerCase().includes(q));
      currentPage = 1;
      renderMasterTablePage();
    }, 200);
  }

  function prevPage() {
    if (currentPage > 1) {
      currentPage--;
      renderMasterTablePage();
    }
  }

  function nextPage() {
    const totalPages = Math.max(1, Math.ceil(filteredRows.length / APP_CONFIG.pageSize));
    if (currentPage < totalPages) {
      currentPage++;
      renderMasterTablePage();
    }
  }

  async function submitForm(e) {
    e.preventDefault();
    const url = getGasUrl();
    if (!url) return toast("Atur URL Apps Script terlebih dahulu di tab Koneksi & Impor Excel", "warning");

    const payload = {
      type: "APPEND_ROW",
      sheetName: document.getElementById("fTarget").value.trim(),
      rowData: [
        new Date().toLocaleDateString("id-ID"),
        document.getElementById("fUnit").value.trim(),
        document.getElementById("fDesc").value.trim(),
        Number(document.getElementById("fNominal").value),
        document.getElementById("fStatus").value.trim()
      ]
    };

    showLoading(true, "Mengirim data...");
    try {
      const res = await fetch(url, { method: "POST", body: JSON.stringify(payload) });
      const json = await res.json();
      if (json.status !== "success") throw new Error(json.message);
      toast("Data berhasil dikirim ke Google Sheets", "success");
      e.target.reset();
    } catch (err) {
      toast("Gagal mengirim: " + err.message, "danger");
    } finally {
      showLoading(false);
    }
  }

  function exportTable(tableId, prefix) {
    const tbl = document.getElementById(tableId);
    if (!tbl || !tbl.rows.length) return toast("Tidak ada data untuk diekspor", "warning");
    const wb = XLSX.utils.table_to_book(tbl, { sheet: "Export" });
    XLSX.writeFile(wb, `${prefix}_${new Date().toISOString().slice(0, 10)}.xlsx`);
    toast("File Excel berhasil diunduh", "success");
  }

  window.addEventListener("DOMContentLoaded", () => {
    document.getElementById("cfgGasUrl").value = getGasUrl();
    if (getGasUrl()) syncFromApi();
  });
</script>
</body>
</html>
