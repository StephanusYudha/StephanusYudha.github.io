<html lang="id"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Monitoring Nasabah | BKK Jateng</title><style>
:root{--navy:#0b2554;--blue:#1766d2;--ink:#1d304d;--muted:#70819a;--line:#dde7f2;--bg:#f4f7fc}*{box-sizing:border-box}body{margin:0;background:var(--bg);font:14px/1.5 Inter,Arial,sans-serif;color:var(--ink)}button,input,select,textarea{font:inherit}button{cursor:pointer}.layout{display:flex;min-height:100vh}.sidebar{width:248px;flex-shrink:0;background:linear-gradient(165deg,#0a2551,#123c82);color:white;padding:24px 17px;position:sticky;top:0;height:100vh}.logo{font-weight:800;font-size:21px;line-height:1.22;padding:10px 12px 30px}.logo small{font-size:11px;font-weight:500;color:#b9d5fb;display:block;margin-top:8px}.nav{display:block;border:0;text-align:left;width:100%;padding:13px;border-radius:11px;background:transparent;color:#cfdef5;margin:5px 0;font-weight:650}.nav:hover,.nav.on{color:white;background:#ffffff23}.main{min-width:0;flex:1;padding:29px clamp(15px,3vw,40px);max-width:1700px}.top{display:flex;align-items:flex-start;justify-content:space-between;gap:14px;margin-bottom:22px}.eyebrow{font-size:11px;color:var(--blue);font-weight:800;letter-spacing:1px;text-transform:uppercase}h1{font-size:27px;line-height:1.2;color:var(--navy);margin:7px 0}p{margin:5px 0;color:var(--muted)}.actions{display:flex;gap:8px;flex-wrap:wrap}button.primary{background:var(--blue);color:white;border:1px solid var(--blue)}button.secondary{background:white;border:1px solid #d4e2f0;color:var(--navy)}button.primary,button.secondary{padding:10px 14px;border-radius:9px;font-weight:700}.kpis{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:15px;margin:22px 0}.kpi,.panel{background:white;border:1px solid var(--line);border-radius:15px;box-shadow:0 3px 18px #16345d07}.kpi{padding:19px 20px}.kpi b{display:block;font-size:25px;color:var(--navy);margin:7px 0 4px}.kpi small{color:var(--muted)}.kpi .accent{width:30px;height:4px;border-radius:10px;background:#3f9cff;margin-bottom:12px}.panel{padding:20px;margin-bottom:18px}.panel h2{font-size:16px;margin:0 0 15px;color:var(--navy)}.toolbar{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:15px}.toolbar input,.toolbar select,input,select,textarea{border:1px solid #d9e4ef;background:white;border-radius:8px;padding:10px;color:var(--ink)}.toolbar input{flex:2;min-width:200px}.toolbar select{flex:1;min-width:130px}.scroll{overflow:auto;max-width:100%}table{width:100%;border-collapse:collapse;white-space:nowrap}th{text-align:left;font-weight:750;background:#f3f7fc;color:#55708d;font-size:11px}td,th{padding:13px 12px;border-bottom:1px solid #edf1f6}td.money{text-align:right;font-variant-numeric:tabular-nums}td .sub{display:block;font-size:11px;color:#8b9db4}a.link{color:#155fc6;font-weight:750;text-decoration:none;cursor:pointer}.pill{display:inline-flex;align-items:center;background:#eaf2ff;color:#1352a3;border-radius:99px;padding:4px 9px;font-size:11px;font-weight:750}.pill.bad{background:#fee7e9;color:#c5344b}.pill.ok{background:#e4f6eb;color:#13784e}.pill.warn{background:#fff0d9;color:#b26a06}.hidden{display:none!important}.roleBox{margin:10px 0;padding:12px;border:1px solid #ffffff44;border-radius:10px;background:#ffffff13;font-size:12px}.roleBox strong{display:block;margin:2px 0 8px}.roleBox button{width:100%;border:1px solid #c8dcfa;border-radius:8px;padding:8px;background:#f0f6ff;color:#123c82;font-weight:700;margin-top:6px}.masterNote{background:#eff6ff;border:1px solid #cfe2fa;padding:13px 16px;border-radius:11px;color:#375b85;margin-bottom:17px}.masterTools{display:flex;gap:9px;flex-wrap:wrap;margin:13px 0 19px}.formgrid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:13px}.formgrid label{font-size:12px;font-weight:750;color:#536881;display:flex;flex-direction:column;gap:6px}.formgrid .wide{grid-column:span 3}.toast{position:fixed;bottom:24px;right:24px;background:#103c7e;color:white;padding:12px 19px;border-radius:10px;display:none;z-index:20}.syncBadge{display:inline-block;font-size:11px;padding:3px 8px;border-radius:99px;background:#e4f6eb;color:#13784e;font-weight:700;margin-left:8px}
</style></head><body>
<div class="layout">
  <aside class="sidebar">
    <div class="logo">BKK <span style="color:#7cbdff">JATENG</span><small>Monitoring &amp; Cloud Sync</small></div>
    <button class="nav on" data-page="dashboard">Dashboard</button>
    <button class="nav adminOnly hidden" data-page="master">Master Nasabah</button>
    <button class="nav" data-page="nasabah">Data Nasabah</button>
    <div class="roleBox">
      <span>Peran Aktif</span>
      <strong id="activeRole">Marketing / AO</strong>
      <button id="toggleRoleBtn" type="button">Masuk Mode Admin</button>
      <button id="syncNowBtn" type="button">Sinkronkan Sekarang</button>
    </div>
  </aside>
  <main class="main">
    <div class="top">
      <div>
        <div class="eyebrow" id="viewRole">PORTAL MARKETING / AO <span class="syncBadge" id="syncStatus">Lokal</span></div>
        <h1 id="pageTitle">Dashboard Monitoring Nasabah</h1>
        <p id="pageSub">Data otomatis tersinkron ke Google Sheets bila URL Web App dikonfigurasi</p>
      </div>
      <div class="actions">
        <button class="secondary adminOnly hidden" id="backupJsonBtn">Backup JSON</button>
        <button class="secondary adminOnly hidden" id="restoreJsonBtn">Impor JSON</button>
        <input id="restoreJsonInput" type="file" accept=".json" hidden>
      </div>
    </div>
    <div id="app"></div>
  </main>
</div>
<div class="toast" id="toast"></div>
<script>
// Isi dengan URL Web App Google Apps Script (/exec) agar semua pengguna otomatis mendapat data terbaru
const GAS_WEB_APP_URL = 'https://script.google.com/macros/s/AKfycbxPmarl3_IHCeeajGuDGfwosrK0moS_5jDB8JksCJh8mc-1zk5pSsqXXay7Aevmj2Ic/exec';
const ADMIN_PASSWORD = 'bkkjtg123';
const DB_NAME = 'BKK_CloudSync_DB';

const ORIGINAL_DATA = [
  {"NO REKENING":"008123000006","CIF":"001224433","NAMA NASABAH":"PT SURYA BAYU SEJAHTERA","NAMA AO":"DEVA RISMA PRATAMA, SE","NAMA KANTOR":"Kc. Wonogiri","KOLEKTIBILITAS":"M","BAKI DEBET":5845184118,"SALDO BANK":5845184118}
];

let DATA = ORIGINAL_DATA.map(d => ({...d}));
let visits = [];
let role = 'marketing';
let page = 'dashboard';
let selectedRek = null;
let db = null;

const $ = s => document.querySelector(s);
const fmt = n => new Intl.NumberFormat('id-ID').format(Number(n) || 0);
const rup = n => 'Rp ' + fmt(n);
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const id = d => String(d['NO REKENING'] ?? '').trim();
const vFor = d => visits.filter(v => String(v.rek).trim() === id(d));
const isAdmin = () => role === 'admin';

function toast(msg) {
  const t = $('#toast'); t.textContent = msg; t.style.display = 'block';
  clearTimeout(window._tt); window._tt = setTimeout(() => t.style.display = 'none', 2800);
}
function setSyncBadge(text, ok = true) {
  const el = $('#syncStatus');
  el.textContent = text;
  el.style.background = ok ? '#e4f6eb' : '#fff0d9';
  el.style.color = ok ? '#13784e' : '#b26a06';
}

function openIDB() {
  return new Promise((resolve, reject) => {
    const req = indexedDB.open(DB_NAME, 1);
    req.onupgradeneeded = () => {
      if (!req.result.objectStoreNames.contains('store')) req.result.createObjectStore('store');
    };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
}
function idbGet(k) {
  return new Promise(resolve => {
    if (!db) return resolve(null);
    const tx = db.transaction('store', 'readonly');
    const req = tx.objectStore('store').get(k);
    req.onsuccess = () => resolve(req.result ?? null);
    req.onerror = () => resolve(null);
  });
}
function idbPut(k, v) {
  return new Promise(resolve => {
    if (!db) return resolve();
    const tx = db.transaction('store', 'readwrite');
    tx.objectStore('store').put(v, k);
    tx.oncomplete = () => resolve();
    tx.onerror = () => resolve();
  });
}

async function apiGetAll() {
  if (!GAS_WEB_APP_URL) return null;
  const res = await fetch(`${GAS_WEB_APP_URL}?action=getAll&_=${Date.now()}`, { cache: 'no-store' });
  const json = await res.json();
  if (!json.ok) throw new Error(json.error || 'Gagal memuat dari Google Sheets');
  return json;
}

async function apiPost(payload) {
  if (!GAS_WEB_APP_URL) return { offlineOnly: true };
  // Menggunakan text/plain menghindari preflight CORS rumit pada Google Apps Script Web App
  const res = await fetch(GAS_WEB_APP_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'text/plain;charset=utf-8' },
    body: JSON.stringify(payload)
  });
  const json = await res.json();
  if (!json.ok) throw new Error(json.error || 'Gagal menyimpan ke Google Sheets');
  return json;
}

async function syncFromCloud(showToast = false) {
  if (!GAS_WEB_APP_URL) {
    setSyncBadge('Offline / Lokal', false);
    if (showToast) toast('URL Google Apps Script belum diisi (mode lokal)');
    return;
  }
  try {
    setSyncBadge('Menyinkronkan...', true);
    const remote = await apiGetAll();
    if (Array.isArray(remote.master) && remote.master.length > 0) {
      DATA = remote.master;
      await idbPut('master', DATA);
    }
    if (Array.isArray(remote.visits)) {
      visits = remote.visits;
      await idbPut('visits', visits);
    }
    setSyncBadge('Tersinkron Cloud', true);
    render();
    if (showToast) toast(`Sinkron sukses (${DATA.length} rekening)`);
  } catch (err) {
    console.error(err);
    setSyncBadge('Gagal Sync (Pakai Cache)', false);
    if (showToast) toast('Gagal sinkron: ' + err.message);
  }
}

async function persistMaster() {
  await idbPut('master', DATA);
  if (GAS_WEB_APP_URL) {
    try {
      await apiPost({ action: 'saveMaster', master: DATA });
      setSyncBadge('Tersinkron Cloud', true);
      toast(`Master tersimpan & disinkronkan (${DATA.length} rekening)`);
    } catch (err) {
      setSyncBadge('Pending Sync', false);
      toast('Tersimpan lokal, gagal kirim ke cloud: ' + err.message);
    }
  } else {
    toast(`Master tersimpan lokal (${DATA.length} rekening)`);
  }
}

async function persistVisit(visitObj) {
  await idbPut('visits', visits);
  if (GAS_WEB_APP_URL) {
    try {
      await apiPost({ action: 'upsertVisit', visit: visitObj });
      setSyncBadge('Tersinkron Cloud', true);
      toast('Kunjungan tersimpan & disinkronkan');
    } catch (err) {
      setSyncBadge('Pending Sync', false);
      toast('Kunjungan tersimpan lokal, gagal kirim ke cloud: ' + err.message);
    }
  } else {
    toast('Kunjungan tersimpan lokal');
  }
}

function refreshRoleUI() {
  document.querySelectorAll('.adminOnly').forEach(el => el.classList.toggle('hidden', !isAdmin()));
  $('#activeRole').textContent = isAdmin() ? 'Administrator' : 'Marketing / AO';
  $('#toggleRoleBtn').textContent = isAdmin() ? 'Kembali ke Marketing' : 'Masuk Mode Admin';
  $('#viewRole').firstChild.textContent = isAdmin() ? 'PORTAL ADMINISTRATOR ' : 'PORTAL MARKETING / AO ';
}

$('#toggleRoleBtn').onclick = () => {
  if (isAdmin()) {
    role = 'marketing';
    if (page === 'master') page = 'dashboard';
    refreshRoleUI(); render();
    return;
  }
  const pass = prompt('Masukkan password Admin:');
  if (pass === null) return;
  if (pass.trim() !== ADMIN_PASSWORD) {
    alert('Password Admin salah.');
    return;
  }
  role = 'admin';
  page = 'master';
  refreshRoleUI(); render();
};
$('#syncNowBtn').onclick = () => syncFromCloud(true);

document.querySelectorAll('.nav').forEach(btn => {
  btn.onclick = () => {
    if (btn.dataset.page === 'master' && !isAdmin()) return;
    page = btn.dataset.page;
    selectedRek = null;
    document.querySelectorAll('.nav').forEach(b => b.classList.toggle('on', b.dataset.page === page));
    render();
  };
});

function parseCsvLine(line, delim) {
  const out = []; let cur = ''; let q = false;
  for (let i = 0; i < line.length; i++) {
    const ch = line[i];
    if (ch === '"') { if (q && line[i+1] === '"') { cur += '"'; i++; } else q = !q; }
    else if (ch === delim && !q) { out.push(cur.trim()); cur = ''; }
    else cur += ch;
  }
  out.push(cur.trim());
  return out;
}

function handleCsvImport(file) {
  const reader = new FileReader();
  reader.onload = async () => {
    const txt = String(reader.result || '').replace(/^\ufeff/, '').trim();
    const lines = txt.split(/\r?\n/).filter(Boolean);
    if (lines.length < 2) return alert('File CSV kosong atau tidak valid.');
    const delim = (lines[0].match(/;/g) || []).length >= (lines[0].match(/,/g) || []).length ? ';' : ',';
    const headers = parseCsvLine(lines[0], delim).map(h => h.toUpperCase());
    const rekIdx = headers.findIndex(h => ['NO REKENING','NO. REKENING','NOREK'].includes(h));
    const namaIdx = headers.findIndex(h => ['NAMA NASABAH','NAMA PEMINJAM','NAMA'].includes(h));
    if (rekIdx < 0 || namaIdx < 0) return alert('Header harus memiliki NO REKENING dan NAMA NASABAH.');

    const map = new Map(DATA.map(d => [id(d), {...d}]));
    let importedCount = 0;
    for (let i = 1; i < lines.length; i++) {
      const cols = parseCsvLine(lines[i], delim);
      const rek = String(cols[rekIdx] || '').trim();
      const nama = String(cols[namaIdx] || '').trim();
      if (!rek || !nama) continue;
      const rowObj = map.get(rek) || {};
      headers.forEach((h, idx) => {
        if (!h) return;
        let val = cols[idx] ?? '';
        if (['BAKI DEBET','SALDO BANK','PLAFOND'].includes(h)) {
          val = Number(String(val).replace(/[^0-9.-]/g, '')) || 0;
        }
        rowObj[h] = val;
      });
      rowObj['NO REKENING'] = rek;
      rowObj['NAMA NASABAH'] = nama;
      map.set(rek, rowObj);
      importedCount++;
    }
    DATA = Array.from(map.values());
    await persistMaster();
    render();
    toast(`Berhasil memproses ${importedCount} baris dari CSV`);
  };
  reader.readAsText(file);
}

function renderDashboard() {
  $('#pageTitle').textContent = 'Dashboard Monitoring Nasabah';
  $('#pageSub').textContent = `Total ${DATA.length} rekening aktif · Total Baki Debet ${rup(DATA.reduce((s,d)=>s+(+d['BAKI DEBET']||0),0))}`;
  $('#app').innerHTML = `
    <div class="kpis">
      <div class="kpi"><div class="accent"></div><small>Jumlah Rekening</small><b>${DATA.length}</b><small>Master aktif</small></div>
      <div class="kpi"><div class="accent"></div><small>Total Baki Debet</small><b>${rup(DATA.reduce((s,d)=>s+(+d['BAKI DEBET']||0),0))}</b><small>Portofolio terpantau</small></div>
      <div class="kpi"><div class="accent"></div><small>Rekening Dikunjungi</small><b>${DATA.filter(d=>vFor(d).length>0).length}</b><small>Memiliki catatan</small></div>
      <div class="kpi"><div class="accent"></div><small>Total Kunjungan</small><b>${visits.length}</b><small>Seluruh petugas</small></div>
    </div>
    <section class="panel">
      <h2>Daftar Rekening Nasabah (${DATA.length})</h2>
      <div class="scroll">
        <table>
          <thead><tr><th>#</th><th>Nasabah / Rekening</th><th>Cabang</th><th>AO</th><th style="text-align:right">Baki Debet</th><th>Kol.</th><th>Kunjungan</th></tr></thead>
          <tbody>
            ${DATA.map((d,i)=>`<tr>
              <td>${i+1}</td>
              <td><a class="link" data-rek="${esc(id(d))}">${esc(d['NAMA NASABAH'])}</a><span class="sub">${esc(id(d))}</span></td>
              <td>${esc(d['NAMA KANTOR']||'-')}</td>
              <td>${esc(d['NAMA AO']||'-')}</td>
              <td class="money">${rup(d['BAKI DEBET'])}</td>
              <td><span class="pill ${d['KOLEKTIBILITAS']==='M'?'bad':d['KOLEKTIBILITAS']==='L'?'ok':'warn'}">${esc(d['KOLEKTIBILITAS']||'-')}</span></td>
              <td>${vFor(d).length}</td>
            </tr>`).join('')}
          </tbody>
        </table>
      </div>
    </section>
  `;
  document.querySelectorAll('[data-rek]').forEach(el => {
    el.onclick = () => { selectedRek = el.dataset.rek; render(); };
  });
}

function renderNasabah() {
  $('#pageTitle').textContent = 'Pencarian & Filter Data Nasabah';
  $('#pageSub').textContent = 'Cari berdasarkan nama nasabah, nomor rekening, cabang, atau AO';
  $('#app').innerHTML = `
    <section class="panel">
      <div class="toolbar">
        <input id="qNasabah" placeholder="Cari nama atau nomor rekening...">
        <select id="fCabang"><option value="">Semua Cabang</option>${[...new Set(DATA.map(d=>d['NAMA KANTOR']).filter(Boolean))].map(c=>`<option>${esc(c)}</option>`).join('')}</select>
      </div>
      <div id="nasabahTable"></div>
    </section>
  `;
  const draw = () => {
    const q = ($('#qNasabah').value || '').toLowerCase();
    const cab = $('#fCabang').value;
    const rows = DATA.filter(d => (!cab || d['NAMA KANTOR'] === cab) && (!q || String(d['NAMA NASABAH']||'').toLowerCase().includes(q) || id(d).toLowerCase().includes(q)));
    $('#nasabahTable').innerHTML = `<div class="scroll"><table><thead><tr><th>No. Rekening</th><th>Nama Nasabah</th><th>Cabang</th><th>AO</th><th style="text-align:right">Baki Debet</th></tr></thead><tbody>${rows.map(d=>`<tr><td>${esc(id(d))}</td><td><a class="link" data-rek="${esc(id(d))}">${esc(d['NAMA NASABAH'])}</a></td><td>${esc(d['NAMA KANTOR']||'-')}</td><td>${esc(d['NAMA AO']||'-')}</td><td class="money">${rup(d['BAKI DEBET'])}</td></tr>`).join('')}</tbody></table></div>`;
    document.querySelectorAll('[data-rek]').forEach(el => el.onclick = () => { selectedRek = el.dataset.rek; render(); });
  };
  $('#qNasabah').oninput = draw; $('#fCabang').onchange = draw; draw();
}

function renderMaster() {
  if (!isAdmin()) { page = 'dashboard'; renderDashboard(); return; }
  $('#pageTitle').textContent = 'Master Nasabah (Portal Admin)';
  $('#pageSub').textContent = 'Tambah, edit, atau impor CSV master nasabah — otomatis tersinkron ke cloud bila URL Web App aktif';
  $('#app').innerHTML = `
    <div class="masterNote"><strong>Mode Admin:</strong> Setiap perubahan atau impor CSV di sini memperbarui <code>DATA</code> dan mengirim sinkronisasi ke Google Sheets agar semua pengguna melihat data yang sama.</div>
    <section class="panel">
      <div class="masterTools">
        <button class="primary" id="btnAddRow">+ Tambah Nasabah</button>
        <button class="secondary" id="btnImportCsv">Impor Master CSV</button>
        <input type="file" id="csvFileInput" accept=".csv,text/csv" hidden>
      </div>
      <form id="addMasterForm" class="formgrid hidden" style="margin-bottom:18px">
        <label>No. Rekening *<input name="rek" required></label>
        <label>Nama Nasabah *<input name="nama" required></label>
        <label>Cabang<input name="cabang" value="Kc. Utama"></label>
        <label>Nama AO<input name="ao"></label>
        <label>Baki Debet (Rp)<input name="baki" type="number" value="0"></label>
        <label>Kolektibilitas<select name="kol"><option>L</option><option>DP</option><option>KL</option><option>D</option><option selected>M</option></select></label>
        <div class="wide"><button class="primary" type="submit">Simpan ke Master</button></div>
      </form>
      <div class="scroll">
        <table>
          <thead><tr><th>No. Rekening</th><th>Nama Nasabah</th><th>Cabang</th><th>AO</th><th style="text-align:right">Baki Debet</th><th>Kol.</th></tr></thead>
          <tbody>${DATA.map(d=>`<tr><td>${esc(id(d))}</td><td>${esc(d['NAMA NASABAH'])}</td><td>${esc(d['NAMA KANTOR']||'-')}</td><td>${esc(d['NAMA AO']||'-')}</td><td class="money">${rup(d['BAKI DEBET'])}</td><td>${esc(d['KOLEKTIBILITAS']||'-')}</td></tr>`).join('')}</tbody>
        </table>
      </div>
    </section>
  `;
  $('#btnAddRow').onclick = () => $('#addMasterForm').classList.toggle('hidden');
  $('#btnImportCsv').onclick = () => $('#csvFileInput').click();
  $('#csvFileInput').onchange = e => {
    const f = e.target.files?.[0]; e.target.value = '';
    if (f) handleCsvImport(f);
  };
  $('#addMasterForm').onsubmit = async e => {
    e.preventDefault();
    const fd = new FormData(e.target);
    const rek = String(fd.get('rek') || '').trim();
    const nama = String(fd.get('nama') || '').trim();
    if (!rek || !nama) return;
    const item = {
      'NO REKENING': rek,
      'NAMA NASABAH': nama,
      'NAMA KANTOR': String(fd.get('cabang') || '').trim(),
      'NAMA AO': String(fd.get('ao') || '').trim(),
      'BAKI DEBET': Number(fd.get('baki') || 0),
      'KOLEKTIBILITAS': String(fd.get('kol') || 'M')
    };
    const idx = DATA.findIndex(d => id(d) === rek);
    if (idx >= 0) DATA[idx] = { ...DATA[idx], ...item };
    else DATA.push(item);
    await persistMaster();
    renderMaster();
  };
}

function renderDetail() {
  const d = DATA.find(x => id(x) === selectedRek);
  if (!d) { selectedRek = null; render(); return; }
  $('#pageTitle').textContent = d['NAMA NASABAH'];
  $('#pageSub').textContent = `No. Rekening: ${id(d)} · Baki Debet: ${rup(d['BAKI DEBET'])}`;
  const list = vFor(d);
  $('#app').innerHTML = `
    <button class="secondary" id="backBtn" style="margin-bottom:14px">← Kembali</button>
    <section class="panel">
      <h2>Input Hasil Kunjungan</h2>
      <form id="visitForm" class="formgrid">
        <label>Tanggal *<input type="date" name="tanggal" value="${new Date().toISOString().slice(0,10)}" required></label>
        <label>Petugas *<input name="petugas" value="${esc(d['NAMA AO']||'')}" required></label>
        <label>Status *<select name="status"><option>Komitmen Bayar</option><option>Sudah Bayar</option><option>Tidak Ditemui</option><option>Tidak Kooperatif</option></select></label>
        <label class="wide">Hasil Kunjungan *<textarea name="hasil" required></textarea></label>
        <div class="wide"><button class="primary" type="submit">Simpan Kunjungan</button></div>
      </form>
    </section>
    <section class="panel">
      <h2>Riwayat Kunjungan (${list.length})</h2>
      ${list.map(v => `<div style="padding:10px 0;border-bottom:1px solid #edf1f6"><strong>${esc(v.tanggal)} · ${esc(v.petugas)} (${esc(v.status)})</strong><p>${esc(v.hasil)}</p></div>`).join('') || '<p>Belum ada kunjungan.</p>'}
    </section>
  `;
  $('#backBtn').onclick = () => { selectedRek = null; render(); };
  $('#visitForm').onsubmit = async e => {
    e.preventDefault();
    const fd = new FormData(e.target);
    const v = {
      uid: String(Date.now()) + '_' + Math.random().toString(36).slice(2, 7),
      rek: id(d),
      nama: d['NAMA NASABAH'],
      cabang: d['NAMA KANTOR'] || '',
      ao: d['NAMA AO'] || '',
      tanggal: String(fd.get('tanggal')),
      petugas: String(fd.get('petugas')),
      status: String(fd.get('status')),
      hasil: String(fd.get('hasil')),
      created: new Date().toISOString()
    };
    visits.unshift(v);
    await persistVisit(v);
    renderDetail();
  };
}

$('#backupJsonBtn').onclick = () => {
  const blob = new Blob([JSON.stringify({ master: DATA, visits }, null, 2)], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'backup_master_kunjungan.json';
  a.click();
};
$('#restoreJsonBtn').onclick = () => $('#restoreJsonInput').click();
$('#restoreJsonInput').onchange = async e => {
  const f = e.target.files?.[0]; e.target.value = '';
  if (!f) return;
  const parsed = JSON.parse(await f.text());
  if (Array.isArray(parsed.master)) { DATA = parsed.master; await persistMaster(); }
  if (Array.isArray(parsed.visits)) { visits = parsed.visits; await idbPut('visits', visits); }
  render(); toast('Backup JSON berhasil dipulihkan');
};

function render() {
  if (selectedRek) return renderDetail();
  if (page === 'master') return renderMaster();
  if (page === 'nasabah') return renderNasabah();
  return renderDashboard();
}

(async function boot() {
  db = await openIDB();
  const cachedMaster = await idbGet('master');
  const cachedVisits = await idbGet('visits');
  if (Array.isArray(cachedMaster) && cachedMaster.length) DATA = cachedMaster;
  if (Array.isArray(cachedVisits)) visits = cachedVisits;
  refreshRoleUI();
  render();
  await syncFromCloud(false);
})();
</script></body></html>
