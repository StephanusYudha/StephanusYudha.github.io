<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dashboard Lengkap Semua Sheet | stephanusyudha.github.io</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
  <style>
    :root {
      --navy: #071e3d;
      --blue: #124e96;
      --gold: #f59e0b;
      --bg: #eef2f6;
      --line: #d5dde7;
    }

    body {
      background-color: var(--bg);
      color: #0f172a;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      font-size: 0.88rem;
    }

    .tabular { font-variant-numeric: tabular-nums; }

    .top-header {
      background: linear-gradient(95deg, var(--navy) 0%, var(--blue) 75%, #1a68c4 100%);
      color: #fff;
      padding: 0.65rem 1.2rem;
      border-bottom: 3px solid var(--gold);
    }

    .card-box {
      background: #fff;
      border: 1px solid var(--line);
      border-radius: 10px;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04);
    }

    .card-box-head {
      background: #f8fafc;
      border-bottom: 1px solid var(--line);
      padding: 0.65rem 1rem;
      border-radius: 10px 10px 0 0;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .sheet-tabs-bar {
      display: flex;
      gap: 0.35rem;
      overflow-x: auto;
      padding: 0.55rem 0.75rem;
      background: #f8fafc;
      border-bottom: 1px solid var(--line);
    }

    .sheet-pill {
      border: 1px solid var(--line);
      background: #fff;
      color: #334155;
      font-size: 0.78rem;
      font-weight: 600;
      padding: 0.32rem 0.7rem;
      border-radius: 999px;
      white-space: nowrap;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .sheet-pill:hover {
      border-color: var(--blue);
      color: var(--blue);
    }

    .sheet-pill.active {
      background: var(--blue);
      border-color: var(--blue);
      color: #fff;
    }

    .grid-wrap {
      max-height: 540px;
      overflow: auto;
    }

    .table thead th {
      position: sticky;
      top: 0;
      background: var(--blue);
      color: #fff;
      font-size: 0.73rem;
      text-transform: uppercase;
      white-space: nowrap;
      z-index: 2;
    }

    .table tbody td {
      font-size: 0.81rem;
      white-space: nowrap;
      vertical-align: middle;
    }

    .sheet-section-title {
      background: #e2e8f0;
      color: var(--navy);
      font-weight: 700;
      font-size: 0.84rem;
      padding: 0.5rem 0.9rem;
      border-top: 1px solid #cbd5e1;
      border-bottom: 1px solid #cbd5e1;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    #loadingOverlay {
      position: fixed;
      inset: 0;
      background: rgba(7, 30, 61, 0.28);
      backdrop-filter: blur(1.5px);
      z-index: 2500;
      display: none;
      align-items: center;
      justify-content: center;
    }
  </style>
</head>
<body>

<div id="loadingOverlay">
  <div class="bg-white border rounded-3 px-4 py-3 shadow d-flex align-items-center gap-2">
    <div class="spinner-border spinner-border-sm text-primary"></div>
    <span id="loadingMsg" class="fw-semibold small">Memuat semua sheet...</span>
  </div>
</div>

<div class="toast-container position-fixed top-0 end-0 p-3" style="z-index: 2600;">
  <div id="toastBox" class="toast align-items-center text-bg-dark border-0" role="alert">
    <div class="d-flex">
      <div class="toast-body small" id="toastText">Siap</div>
      <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast"></button>
    </div>
  </div>
</div>

<header class="top-header d-flex flex-wrap justify-content-between align-items-center gap-2">
  <div class="d-flex align-items-center gap-2">
    <span class="badge bg-warning text-dark fw-bold px-2 py-2"><i class="bi bi-grid-3x3-gap-fill"></i> ALL SHEETS</span>
    <div>
      <div class="fw-bold" style="font-size: 0.96rem;">DASHBOARD SEMUA SHEET (1 FILE HTML)</div>
      <div class="small text-light opacity-75">stephanusyudha.github.io • Google Sheets & Workbook Excel</div>
    </div>
  </div>
  <div class="small text-light opacity-75" id="statusMeta">Belum dimuat</div>
</header>

<main class="container-fluid py-3 px-3">

  <!-- KONTROL SUMBER DATA -->
  <div class="card-box p-3 mb-3">
    <div class="row g-2 align-items-end">
      <div class="col-lg-5">
        <label class="form-label small fw-bold mb-1">URL Web App Google Apps Script (/exec)</label>
        <input type="url" id="gasUrlInput" class="form-control form-control-sm" placeholder="https://script.google.com/macros/s/.../exec">
      </div>
      <div class="col-lg-4">
        <label class="form-label small fw-bold mb-1">Atau Impor File Excel (.xlsx / .xls / .csv)</label>
        <input type="file" id="excelInput" class="form-control form-control-sm" accept=".xlsx,.xls,.csv" onchange="onImportWorkbook(event)">
      </div>
      <div class="col-lg-3 d-flex gap-1 flex-wrap">
        <button class="btn btn-sm btn-primary fw-semibold flex-fill" onclick="loadAllSheetsFromGas()">
          <i class="bi bi-cloud-download"></i> Muat Semua Sheet
        </button>
        <button class="btn btn-sm btn-success fw-semibold" onclick="exportAllSheetsWorkbook()" title="Unduh semua sheet ke 1 file Excel">
          <i class="bi bi-file-earmark-excel"></i> Export All
        </button>
      </div>
    </div>
  </div>

  <!-- RINGKASAN JUMLAH SHEET & MODE -->
  <div class="row g-2 mb-3">
    <div class="col-6 col-md-3">
      <div class="card-box p-2 px-3">
        <div class="text-muted small fw-bold">TOTAL SHEET</div>
        <div class="fs-5 fw-bold tabular" id="totalSheetsCount">0</div>
      </div>
    </div>
    <div class="col-6 col-md-3">
      <div class="card-box p-2 px-3">
        <div class="text-muted small fw-bold">TOTAL BARIS TERMUAT</div>
        <div class="fs-5 fw-bold tabular" id="totalRowsCount">0</div>
      </div>
    </div>
    <div class="col-6 col-md-3">
      <div class="card-box p-2 px-3">
        <div class="text-muted small fw-bold">SHEET AKTIF</div>
        <div class="fs-6 fw-bold text-primary text-truncate" id="activeSheetName">-</div>
      </div>
    </div>
    <div class="col-6 col-md-3">
      <div class="card-box p-2 px-3">
        <div class="text-muted small fw-bold">MODE TAMPILAN</div>
        <div class="btn-group btn-group-sm w-100 mt-1">
          <button type="button" class="btn btn-primary active" id="btnModeSingle" onclick="setViewMode('single')">Per Sheet</button>
          <button type="button" class="btn btn-outline-primary" id="btnModeAll" onclick="setViewMode('all')">Semua Sekaligus</button>
        </div>
      </div>
    </div>
  </div>

  <!-- PANEL UTAMA SEMUA SHEET -->
  <div class="card-box mb-3">
    <div class="card-box-head">
      <div class="d-flex align-items-center gap-2 flex-wrap">
        <span class="fw-bold small text-uppercase">Daftar Sheet</span>
        <select id="sheetDropdown" class="form-select form-select-sm fw-semibold" style="width: 220px;" onchange="selectSheet(this.value)">
          <option value="">-- Belum ada sheet --</option>
        </select>
      </div>
      <div class="d-flex align-items-center gap-2 flex-wrap">
        <input type="text" id="searchBox" class="form-control form-control-sm" style="width: 240px;" placeholder="Cari kata kunci di data..." oninput="renderCurrentView()">
        <button class="btn btn-sm btn-outline-success fw-semibold" onclick="exportActiveSheet()">
          <i class="bi bi-download"></i> Export Sheet Ini
        </button>
      </div>
    </div>

    <div class="sheet-tabs-bar" id="sheetTabsBar">
      <span class="text-muted small">Klik <strong>Muat Semua Sheet</strong> atau pilih file Excel untuk menampilkan seluruh tab sheet.</span>
    </div>

    <div id="dashboardSheetsBody" class="grid-wrap tabular">
      <div class="p-5 text-center text-muted">
        Masukkan URL Web App Google Apps Script lalu klik <strong>Muat Semua Sheet</strong>, atau pilih file <strong>Excel</strong>.
      </div>
    </div>
  </div>

  <!-- FORM INPUT / TAMBAH DATA KE GOOGLE SHEETS -->
  <div class="card-box" style="max-width: 720px;">
    <div class="card-box-head">
      <span class="fw-bold small text-uppercase"><i class="bi bi-plus-circle"></i> Input / Tambah Baris ke Google Sheets</span>
    </div>
    <form class="p-3" onsubmit="submitAppendRow(event)">
      <div class="row g-2">
        <div class="col-md-6">
          <label class="form-label small fw-bold">Nama Sheet Tujuan</label>
          <input type="text" id="appendSheetName" class="form-control form-control-sm" value="Pipeline Kredit" required>
        </div>
        <div class="col-md-6">
          <label class="form-label small fw-bold">Unit / Cabang</label>
          <input type="text" id="appendBranch" class="form-control form-control-sm" placeholder="Contoh: KC. Kota Pekalongan" required>
        </div>
        <div class="col-12">
          <label class="form-label small fw-bold">Uraian / Nama Debitur</label>
          <input type="text" id="appendDesc" class="form-control form-control-sm" placeholder="Nama debitur atau keterangan progres" required>
        </div>
        <div class="col-md-6">
          <label class="form-label small fw-bold">Nominal (Rp)</label>
          <input type="number" id="appendNominal" class="form-control form-control-sm tabular" step="any" min="0" placeholder="0" required>
        </div>
        <div class="col-md-6">
          <label class="form-label small fw-bold">Status</label>
          <input type="text" id="appendStatus" class="form-control form-control-sm" placeholder="Lancar / DPK / Proses / Lunas">
        </div>
      </div>
      <div class="mt-3 d-flex gap-2">
        <button type="submit" class="btn btn-sm btn-primary fw-semibold px-3">
          <i class="bi bi-cloud-upload"></i> Kirim ke Spreadsheet
        </button>
        <button type="reset" class="btn btn-sm btn-outline-secondary">Reset</button>
      </div>
    </form>
  </div>

</main>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<script>
  const STORAGE_KEY = "https://script.google.com/macros/s/AKfycbwcuZnQPmFLd5UkQHPqKkPX9bkVy4Tit2Ia7NpdZgjg8aXylteLFw-MTVDcKvmyf3P7/exec";
  const DEFAULT_GAS_URL = ""; // Opsional: isi URL /exec Web App Apps Script Anda

  let sheetOrder = [];
  let sheetDataMap = {};
  let activeSheet = "";
  let viewMode = "single";

  function setLoading(show, msg = "Memproses...") {
    document.getElementById("loadingMsg").textContent = msg;
    document.getElementById("loadingOverlay").style.display = show ? "flex" : "none";
  }

  function showToast(msg, type = "dark") {
    const el = document.getElementById("toastBox");
    el.className = `toast align-items-center text-bg-${type} border-0`;
    document.getElementById("toastText").textContent = msg;
    new bootstrap.Toast(el, { delay: 3200 }).show();
  }

  function getGasUrl() {
    return localStorage.getItem(STORAGE_KEY) || DEFAULT_GAS_URL || "";
  }

  async function loadAllSheetsFromGas() {
    const url = document.getElementById("gasUrlInput").value.trim() || getGasUrl();
    if (!url) return showToast("Masukkan URL Web App Google Apps Script terlebih dahulu", "warning");
    localStorage.setItem(STORAGE_KEY, url);

    setLoading(true, "Mengambil daftar & isi semua sheet...");
    try {
      const resAll = await fetch(`${url}?action=getAllSheetsData&limit=250`);
      const jsonAll = await resAll.json();

      if (jsonAll.status === "success" && jsonAll.data && Array.isArray(jsonAll.data.sheetNames)) {
        sheetOrder = jsonAll.data.sheetNames;
        sheetDataMap = jsonAll.data.sheetsData || {};
      } else {
        const resInit = await fetch(`${url}?action=getInitData&force=true`);
        const jsonInit = await resInit.json();
        if (jsonInit.status !== "success") throw new Error(jsonInit.message || "Gagal mengambil daftar sheet");

        sheetOrder = (jsonInit.data && jsonInit.data.sheets) ? jsonInit.data.sheets : [];
        sheetDataMap = {};

        for (let i = 0; i < sheetOrder.length; i++) {
          const sName = sheetOrder[i];
          setLoading(true, `Memuat sheet (${i + 1}/${sheetOrder.length}): ${sName}...`);
          const r = await fetch(`${url}?action=getSheetData&sheet=${encodeURIComponent(sName)}&limit=250`);
          const j = await r.json();
          sheetDataMap[sName] = (j.status === "success" && Array.isArray(j.data)) ? j.data : [];
        }
      }

      activeSheet = sheetOrder[0] || "";
      updateMetaAndTabs();
      renderCurrentView();
      document.getElementById("statusMeta").textContent = "Sumber: Google Sheets • " + new Date().toLocaleTimeString("id-ID");
      showToast(`Berhasil memuat ${sheetOrder.length} sheet`, "success");
    } catch (err) {
      showToast("Gagal memuat sheet: " + err.message, "danger");
    } finally {
      setLoading(false);
    }
  }

  function onImportWorkbook(e) {
    const file = e.target.files[0];
    if (!file) return;
    setLoading(true, "Membaca seluruh sheet dari workbook...");
    const reader = new FileReader();
    reader.onload = function(evt) {
      try {
        const wb = XLSX.read(new Uint8Array(evt.target.result), { type: "array" });
        sheetOrder = wb.SheetNames || [];
        sheetDataMap = {};

        sheetOrder.forEach(name => {
          const rows = XLSX.utils.sheet_to_json(wb.Sheets[name], { header: 1, defval: "" })
            .filter(r => r.some(c => String(c || "").trim() !== ""));
          sheetDataMap[name] = rows;
        });

        activeSheet = sheetOrder[0] || "";
        updateMetaAndTabs();
        renderCurrentView();
        document.getElementById("statusMeta").textContent = `File: ${file.name} (${sheetOrder.length} sheet)`;
        showToast(`Memuat ${sheetOrder.length} sheet dari ${file.name}`, "success");
      } catch (err) {
        showToast("Gagal membaca file Excel: " + err.message, "danger");
      } finally {
        setLoading(false);
      }
    };
    reader.readAsArrayBuffer(file);
  }

  function updateMetaAndTabs() {
    document.getElementById("totalSheetsCount").textContent = sheetOrder.length;
    const totalRows = sheetOrder.reduce((sum, name) => {
      const arr = sheetDataMap[name] || [];
      return sum + Math.max(0, arr.length - 1);
    }, 0);
    document.getElementById("totalRowsCount").textContent = totalRows.toLocaleString("id-ID");
    document.getElementById("activeSheetName").textContent = viewMode === "all" ? `Semua (${sheetOrder.length})` : (activeSheet || "-");

    const dd = document.getElementById("sheetDropdown");
    dd.innerHTML = sheetOrder.length
      ? sheetOrder.map(s => `<option value="${escapeHtml(s)}" ${s === activeSheet ? "selected" : ""}>${escapeHtml(s)}</option>`).join("")
      : `<option value="">-- Tidak ada sheet --</option>`;

    const bar = document.getElementById("sheetTabsBar");
    if (!sheetOrder.length) {
      bar.innerHTML = `<span class="text-muted small">Tidak ada sheet ditemukan.</span>`;
      return;
    }

    bar.innerHTML = sheetOrder.map(s => {
      const cnt = Math.max(0, (sheetDataMap[s] || []).length - 1);
      const isAct = viewMode === "single" && s === activeSheet ? "active" : "";
      return `<button type="button" class="sheet-pill ${isAct}" onclick="selectSheet(${JSON.stringify(s)})">${escapeHtml(s)} <span class="opacity-75">(${cnt})</span></button>`;
    }).join("");
  }

  function selectSheet(name) {
    if (!name) return;
    activeSheet = name;
    if (viewMode !== "single") {
      setViewMode("single", false);
    }
    document.getElementById("sheetDropdown").value = name;
    updateMetaAndTabs();
    renderCurrentView();
  }

  function setViewMode(mode, shouldRender = true) {
    viewMode = mode;
    document.getElementById("btnModeSingle").className = mode === "single" ? "btn btn-primary active" : "btn btn-outline-primary";
    document.getElementById("btnModeAll").className = mode === "all" ? "btn btn-primary active" : "btn btn-outline-primary";
    updateMetaAndTabs();
    if (shouldRender) renderCurrentView();
  }

  function renderCurrentView() {
    const container = document.getElementById("dashboardSheetsBody");
    if (!sheetOrder.length) return;

    const kw = document.getElementById("searchBox").value.toLowerCase().trim();
    const targets = viewMode === "all" ? sheetOrder : [activeSheet].filter(Boolean);

    if (!targets.length) {
      container.innerHTML = `<div class="p-4 text-center text-muted">Pilih sheet terlebih dahulu.</div>`;
      return;
    }

    let html = "";
    targets.forEach(sName => {
      const rows = sheetDataMap[sName] || [];
      if (!rows.length) {
        html += `
          <div class="sheet-section-title">
            <span><i class="bi bi-table"></i> ${escapeHtml(sName)}</span>
            <span class="badge bg-secondary">0 baris</span>
          </div>
          <div class="p-3 text-muted small">Sheet kosong.</div>`;
        return;
      }

      const headers = rows[0];
      const bodyRows = rows.slice(1).filter(r => !kw || r.join(" ").toLowerCase().includes(kw));

      html += `
        <div class="sheet-section-title">
          <span><i class="bi bi-table"></i> ${escapeHtml(sName)}</span>
          <span class="badge bg-primary">${bodyRows.length} baris</span>
        </div>
        <table class="table table-sm table-bordered table-striped table-hover mb-0">
          <thead>
            <tr>${headers.map(h => `<th>${escapeHtml(h || "-")}</th>`).join("")}</tr>
          </thead>
          <tbody>
            ${bodyRows.length
              ? bodyRows.map(r => `<tr>${r.map(c => `<td>${escapeHtml(c)}</td>`).join("")}</tr>`).join("")
              : `<tr><td colspan="${Math.max(1, headers.length)}" class="text-center text-muted py-3">Tidak ada baris yang cocok dengan pencarian.</td></tr>`
            }
          </tbody>
        </table>`;
    });

    container.innerHTML = html;
  }

  async function submitAppendRow(e) {
    e.preventDefault();
    const url = document.getElementById("gasUrlInput").value.trim() || getGasUrl();
    if (!url) return showToast("Masukkan URL Web App terlebih dahulu", "warning");

    const payload = {
      type: "APPEND_ROW",
      sheetName: document.getElementById("appendSheetName").value.trim(),
      rowData: [
        new Date().toLocaleDateString("id-ID"),
        document.getElementById("appendBranch").value.trim(),
        document.getElementById("appendDesc").value.trim(),
        Number(document.getElementById("appendNominal").value),
        document.getElementById("appendStatus").value.trim()
      ]
    };

    setLoading(true, "Menyimpan data ke Google Sheets...");
    try {
      const res = await fetch(url, { method: "POST", body: JSON.stringify(payload) });
      const json = await res.json();
      if (json.status !== "success") throw new Error(json.message || "Gagal menyimpan");
      showToast(json.data && json.data.message ? json.data.message : "Data tersimpan", "success");
      e.target.reset();
    } catch (err) {
      showToast("Gagal menyimpan: " + err.message, "danger");
    } finally {
      setLoading(false);
    }
  }

  function exportActiveSheet() {
    if (!activeSheet || !sheetDataMap[activeSheet]) return showToast("Tidak ada sheet aktif", "warning");
    const wb = XLSX.utils.book_new();
    const ws = XLSX.utils.aoa_to_sheet(sheetDataMap[activeSheet]);
    XLSX.utils.book_append_sheet(wb, ws, activeSheet.replace(/[\\/?*[\]:]/g, "_").slice(0, 31));
    XLSX.writeFile(wb, `${activeSheet.replace(/[^a-zA-Z0-9_-]/g, "_")}_${new Date().toISOString().slice(0, 10)}.xlsx`);
    showToast(`Sheet "${activeSheet}" berhasil diekspor`, "success");
  }

  function exportAllSheetsWorkbook() {
    if (!sheetOrder.length) return showToast("Belum ada data sheet untuk diekspor", "warning");
    const wb = XLSX.utils.book_new();
    sheetOrder.forEach((sName, idx) => {
      const data = sheetDataMap[sName] || [];
      const ws = XLSX.utils.aoa_to_sheet(data.length ? data : [["Kosong"]]);
      const safeName = (sName || `Sheet_${idx + 1}`).replace(/[\\/?*[\]:]/g, "_").slice(0, 31);
      XLSX.utils.book_append_sheet(wb, ws, safeName);
    });
    XLSX.writeFile(wb, `Semua_Sheet_${new Date().toISOString().slice(0, 10)}.xlsx`);
    showToast(`Berhasil mengekspor ${sheetOrder.length} sheet ke 1 file Excel`, "success");
  }

  function escapeHtml(str) {
    return String(str ?? "")
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;");
  }

  window.addEventListener("DOMContentLoaded", () => {
    const saved = getGasUrl();
    document.getElementById("gasUrlInput").value = saved;
    if (saved) loadAllSheetsFromGas();
  });
</script>
</body>
</html>
