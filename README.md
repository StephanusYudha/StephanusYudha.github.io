<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Monitoring Nasabah Terbesar | BKK Jateng</title>
  <style>
    :root{--navy:#0b2554;--blue:#1766d2;--sky:#edf5ff;--ink:#1d304d;--muted:#70819a;--line:#dde7f2;--bg:#f4f7fc}
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);font:14px/1.5 Inter,Arial,sans-serif;color:var(--ink)}
    button,input,select,textarea{font:inherit}
    button{cursor:pointer}
    .layout{display:flex;min-height:100vh}
    .sidebar{width:248px;flex-shrink:0;background:linear-gradient(165deg,#0a2551,#123c82);color:white;padding:24px 17px;position:sticky;top:0;height:100vh}
    .logo{font-weight:800;font-size:21px;line-height:1.22;padding:10px 12px 30px}
    .logo small{font-size:11px;font-weight:500;color:#b9d5fb;display:block;margin-top:8px}
    .nav{display:block;border:0;text-align:left;width:100%;padding:13px;border-radius:11px;background:transparent;color:#cfdef5;margin:5px 0;font-weight:650}
    .nav:hover,.nav.on{color:white;background:#ffffff23}
    .note{position:absolute;bottom:20px;left:22px;right:22px;font-size:11px;color:#bdd2ee}
    .main{min-width:0;flex:1;padding:29px clamp(15px,3vw,40px);max-width:1700px}
    .top{display:flex;align-items:flex-start;justify-content:space-between;gap:14px;margin-bottom:22px}
    .eyebrow{font-size:11px;color:var(--blue);font-weight:800;letter-spacing:1px;text-transform:uppercase}
    h1{font-size:27px;line-height:1.2;color:var(--navy);margin:7px 0}
    p{margin:5px 0;color:var(--muted)}
    .actions{display:flex;gap:8px;flex-wrap:wrap}
    button.primary{background:var(--blue);color:white;border:1px solid var(--blue)}
    button.secondary{background:white;border:1px solid #d4e2f0;color:var(--navy)}
    button.primary,button.secondary{padding:10px 14px;border-radius:9px;font-weight:700}
    .kpis{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:15px;margin:22px 0}
    .kpi,.panel{background:white;border:1px solid var(--line);border-radius:15px;box-shadow:0 3px 18px #16345d07}
    .kpi{padding:19px 20px}
    .kpi b{display:block;font-size:25px;color:var(--navy);margin:7px 0 4px}
    .kpi small{color:var(--muted)}
    .kpi .accent{width:30px;height:4px;border-radius:10px;background:#3f9cff;margin-bottom:12px}
    .panel{padding:20px;margin-bottom:18px}
    .panel h2{font-size:16px;margin:0 0 15px;color:var(--navy)}
    .grid2{display:grid;grid-template-columns:1fr 1fr;gap:17px}
    .toolbar{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:15px}
    .toolbar input,.toolbar select,input,select,textarea{border:1px solid #d9e4ef;background:white;border-radius:8px;padding:10px;color:var(--ink)}
    .toolbar input{flex:2;min-width:200px}
    .toolbar select{flex:1;min-width:130px}
    .scroll{overflow:auto;max-width:100%}
    table{width:100%;border-collapse:collapse;white-space:nowrap}
    th{text-align:left;font-weight:750;background:#f3f7fc;color:#55708d;font-size:11px;letter-spacing:.3px}
    td,th{padding:13px 12px;border-bottom:1px solid #edf1f6}
    tr:hover td{background:#f7faff}
    td.money{text-align:right;font-variant-numeric:tabular-nums}
    td .sub{display:block;font-size:11px;color:#8b9db4}
    a.link{color:#155fc6;font-weight:750;text-decoration:none;cursor:pointer}
    a.link:hover{text-decoration:underline}
    .pill{display:inline-flex;align-items:center;background:#eaf2ff;color:#1352a3;border-radius:99px;padding:4px 9px;font-size:11px;font-weight:750}
    .pill.warn{background:#fff0d9;color:#b26a06}
    .pill.bad{background:#fee7e9;color:#c5344b}
    .pill.ok{background:#e4f6eb;color:#13784e}
    .barrow{display:grid;grid-template-columns:140px 1fr 90px;gap:12px;align-items:center;margin:14px 0;font-size:12px}
    .track{height:10px;border-radius:99px;background:#e8f0fb;overflow:hidden}
    .track span{display:block;background:linear-gradient(90deg,#2684ed,#75b4fa);height:100%;border-radius:99px}
    .muted{font-size:12px;color:#8493a7}
    .hidden{display:none!important}
    .back{background:none;border:0;padding:0;color:#1766d2;font-weight:700;margin:0 0 14px}
    .detailgrid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:13px}
    .field{padding:12px;background:#f7faff;border-radius:10px;overflow-wrap:anywhere}
    .field span{font-size:11px;display:block;color:#7b8da7}
    .field strong{font-size:13px;display:block;margin-top:4px}
    .formgrid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:13px}
    .formgrid label{font-size:12px;font-weight:750;color:#536881;display:flex;flex-direction:column;gap:6px}
    .formgrid .wide{grid-column:span 3}
    .formgrid .half{grid-column:span 2}
    .formgrid textarea{min-height:83px;resize:vertical}
    .formgrid .primary{justify-self:start}
    .visit{border-left:3px solid #1d74d7;border-radius:4px;background:#f6faff;padding:13px 17px;margin-bottom:12px;overflow-wrap:anywhere}
    .visit header{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap}
    .visit p{color:#4b5c75}
    .visit .meta{font-size:12px;color:#6d86a7}
    .empty{padding:28px;text-align:center;color:#8494a9;background:#f7faff;border-radius:12px}
    .toast{position:fixed;bottom:24px;right:24px;background:#103c7e;color:white;padding:12px 19px;border-radius:10px;display:none;z-index:20}
    footer{font-size:11px;color:#8b9db1;padding:15px 0 0}
    @media(max-width:1000px){.sidebar{width:190px}.kpis{grid-template-columns:repeat(2,1fr)}.grid2{grid-template-columns:1fr}.formgrid{grid-template-columns:repeat(2,1fr)}.formgrid .wide{grid-column:span 2}}
    @media(max-width:650px){.layout{display:block}.sidebar{width:100%;height:auto;position:static;padding:10px 14px;display:flex;gap:7px;align-items:center;overflow:auto}.logo{font-size:13px;padding:6px;white-space:nowrap}.logo small,.note{display:none}.nav{font-size:11px;min-width:max-content;margin:0;padding:9px}.main{padding:18px 12px}.top{display:block}.actions{margin-top:14px}.kpis{gap:8px}.kpi{padding:12px}.kpi b{font-size:19px}h1{font-size:23px}.detailgrid,.formgrid{grid-template-columns:1fr}.formgrid .wide,.formgrid .half{grid-column:span 1}.barrow{grid-template-columns:95px 1fr 72px}}

    .roleBox{margin:10px 0;padding:12px;border:1px solid #ffffff44;border-radius:10px;background:#ffffff13;font-size:12px}
    .roleBox strong{display:block;margin:2px 0 8px}
    .roleBox button{width:100%;border:1px solid #c8dcfa;border-radius:8px;padding:8px;background:#f0f6ff;color:#123c82;font-weight:700}
    .roleBox .signout{background:transparent;color:#fff}
    .masterNote{background:#eff6ff;border:1px solid #cfe2fa;padding:13px 16px;border-radius:11px;color:#375b85;margin-bottom:17px}
    .masterTools{display:flex;gap:9px;flex-wrap:wrap;margin:13px 0 19px}
    .masterTools button{padding:10px 12px}
    .masterField{font-size:12px;font-weight:700;color:#536881;display:flex;flex-direction:column;gap:6px}
    .masterField input,.masterField select,.masterField textarea{width:100%}
    .danger{background:#fff2f2!important;border-color:#f2b8b8!important;color:#b22c2c!important}
    .mini{font-size:12px!important;padding:6px 9px!important}
    .formActions{display:flex;gap:8px;flex-wrap:wrap;grid-column:1/-1}
    .masterCount{margin:6px 0 15px;color:#587492;font-size:12px}

    body.locked .layout{display:none}
    .loginGate{display:none;min-height:100vh;align-items:center;justify-content:center;background:radial-gradient(circle at 90% 12%,#2876d8 0%,transparent 32%),linear-gradient(135deg,#09224c,#12478b);padding:32px 16px}
    body.locked .loginGate{display:flex}
    .loginHero{width:min(930px,100%);background:#fff;border-radius:24px;padding:clamp(22px,4.5vw,52px);box-shadow:0 25px 70px #051d3e66}
    .loginMark{font-weight:900;font-size:23px;color:#0b2554}.loginMark span{color:#2377e0}
    .loginEyebrow{font-size:11px;letter-spacing:1.5px;color:#48729f;font-weight:750;margin-top:25px}
    .loginHero h1{font-size:clamp(25px,4vw,39px);margin:10px 0}.loginHero>p{max-width:680px;line-height:1.6}
    .roleCards{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px;margin:30px 0 18px}
    .roleCard{border:1px solid #d9e5f4;border-radius:16px;padding:24px;background:#f7faff;display:flex;align-items:flex-start;flex-direction:column;text-align:left;gap:12px;color:#113463;transition:.18s;min-height:215px}
    .roleCard:hover{border-color:#1766d2;background:#eaf3ff;transform:translateY(-2px);box-shadow:0 10px 24px #144f9230}
    .roleCard strong{font-size:19px}.roleCard small{color:#657c99;font-size:13px;line-height:1.6}.roleEmoji{font-size:27px;color:#2173da}.roleEnter{margin-top:auto;color:#1766d2;font-weight:800}
    .passwordPanel{border:1px solid #dce7f5;background:#f7faff;padding:20px;border-radius:13px}.passwordPanel label{font-weight:800;display:block;margin-bottom:10px}.passwordRow{display:flex;gap:10px;align-items:center}.passwordRow input{flex:1;min-width:80px}.passwordRow button{border-radius:8px;padding:10px 16px}
    .errorText{color:#c03434;font-weight:700;margin-top:9px}.loginNote{font-size:12px;color:#78899d;margin-top:18px}
    @media(max-width:650px){.roleCards{grid-template-columns:1fr}.passwordRow{flex-wrap:wrap}.passwordRow input{flex-basis:100%}.roleCard{min-height:165px}}

    .photoUploader{grid-column:1/-1;border:1px dashed #91b9eb;border-radius:13px;background:#f5faff;padding:16px}
    .photoUploader label{display:block;font-weight:750;color:#365b86;margin-bottom:7px}
    .photoUploader input{display:block;width:100%;max-width:520px}
    .photoUploader small{display:block;color:#70819a;margin-top:7px}
    .photoPreview,.visitPhotos{display:flex;gap:12px;flex-wrap:wrap;margin-top:12px}
    .photoThumb{position:relative;border:1px solid #d8e6f5;background:#fff;border-radius:10px;padding:5px;width:145px}
    .photoThumb img{width:100%;height:105px;object-fit:cover;border-radius:6px;cursor:pointer;display:block}
    .photoThumb .photoName{font-size:11px;color:#647c99;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;display:block}
    .photoThumb button{position:absolute;top:7px;right:7px;background:#fff;color:#a22;border:1px solid #e1b4b4;border-radius:6px;font-size:11px;padding:1px 6px}
    .photoLightbox{position:fixed;z-index:200;inset:0;background:#07172eea;display:flex;align-items:center;justify-content:center;padding:25px;cursor:zoom-out}
    .photoLightbox img{max-width:95vw;max-height:86vh;object-fit:contain;border-radius:8px}
    .photoLightbox button{position:absolute;top:15px;right:20px;background:white;color:#102d56;border:0;border-radius:8px;padding:8px 13px}
    .editNotice{padding:12px 15px;border-radius:10px;background:#fff7df;color:#855d0a;border:1px solid #f0d69b;margin:0 0 14px}
    .visitBtns{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}
  </style>
</head>
<body class="locked">
  <div id="loginGate" class="loginGate">
    <div class="loginHero">
      <div class="loginMark">BKK <span>JATENG</span></div>
      <div class="loginEyebrow">PT BPR BKK JATENG (PERSERODA)</div>
      <h1>Monitoring Nasabah Terbesar</h1>
      <p>Portal pemantauan rekening prioritas, hasil kunjungan, komitmen pembayaran, dan tindak lanjut penagihan.</p>
      <div class="roleCards">
        <button type="button" id="chooseMarketing" class="roleCard">
          <span class="roleEmoji">▤</span>
          <strong>Portal Marketing / AO</strong>
          <small>Lihat nasabah, input hasil kunjungan, dan pantau tindak lanjut.</small>
          <span class="roleEnter">Masuk sebagai Marketing →</span>
        </button>
        <button type="button" id="chooseAdmin" class="roleCard">
          <span class="roleEmoji">▦</span>
          <strong>Portal Administrator</strong>
          <small>Kelola master nasabah, impor/ekspor data, dan pantau seluruh kunjungan.</small>
          <span class="roleEnter">Masuk sebagai Admin →</span>
        </button>
      </div>
      <form id="adminEntryForm" class="passwordPanel hidden">
        <label for="loginPassword">Password administrator</label>
        <p style="margin:0 0 12px;color:#536c8d">Masukkan password, lalu klik tombol <b>Masuk ke Dashboard Admin</b>.</p>
        <div class="passwordRow">
          <input id="loginPassword" type="password" required autocomplete="off" placeholder="Masukkan password admin" aria-label="Password administrator">
          <button class="primary" type="button" id="submitAdminLogin">Masuk ke Dashboard Admin</button>
          <button class="secondary" type="button" id="cancelAdmin">Batal</button>
        </div>
        <div id="loginError" class="errorText" role="alert"></div>
      </form>
      <div class="loginNote">Versi offline • Data tersimpan di browser perangkat • Untuk akses aman antarpengguna perlu server dan database terpusat.</div>
    </div>
  </div>

  <div class="layout">
    <aside class="sidebar">
      <div class="logo">BKK <span style="color:#7cbdff">JATENG</span><small>Monitoring Recovery &amp; Kunjungan</small></div>
      <button class="nav on" data-page="dashboard">◫ &nbsp; Dashboard</button>
      <button class="nav adminOnly hidden" data-page="master">▦ &nbsp; Master Nasabah</button>
      <button class="nav" data-page="nasabah">▤ &nbsp; Data Nasabah</button>
      <button class="nav" data-page="kunjungan">▣ &nbsp; Hasil Kunjungan</button>
      <button class="nav" data-page="marketing">♙ &nbsp; Monitoring AO</button>
      <div class="roleBox" id="roleBox">
        <span>Hak Akses Aktif</span>
        <strong id="activeRole">Marketing / AO</strong>
        <button id="adminLoginBtn" type="button">Masuk sebagai Admin</button>
        <button id="adminLogoutBtn" class="signout hidden" type="button">Keluar / Ganti Peran</button>
      </div>
      <div class="note">Mode offline · Master khusus Admin. Pergantian peran melalui tombol keluar. Data tersimpan lokal.</div>
    </aside>

    <main class="main">
      <div class="top">
        <div>
          <div class="eyebrow" id="viewRole">PORTAL MARKETING / AO</div>
          <h1 id="pageTitle">Dashboard Monitoring Nasabah</h1>
          <p id="pageSub">Pemantauan portofolio kredit dan progres kunjungan AO/marketing</p>
        </div>
        <div class="actions">
          <button class="secondary" id="exportCsv">↓ Ekspor Kunjungan Excel + Foto</button>
          <button class="secondary adminOnly hidden" id="backupBtn">↓ Backup JSON</button>
          <button class="secondary adminOnly hidden" id="restoreBtn">↑ Impor Backup</button>
          <input id="restoreFile" type="file" accept=".json" hidden>
        </div>
      </div>
      <div id="app"></div>
      <footer>Sumber portofolio: progres webset.xlsx · Data kunjungan diinput pengguna. Aplikasi lokal. Password Admin hanya membatasi tampilan, bukan melindungi kode/browser atau file. Untuk kontrol akses sebenarnya diperlukan login dan database server.</footer>
    </main>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const ORIGINAL_DATA=[{"KODE KANTOR":"008","NAMA KANTOR":"Kc. Wonogiri","NAMA KANKAS":"Cab. Wonogiri","NAMA AO":"DEVA RISMA PRATAMA, SE","CIF":"001224433","NO REKENING":"008123000006","NAMA NASABAH":"PT SURYA BAYU SEJAHTERA","ALAMAT":"JL NYI AGENG SERANG II NO 16-17 MOJO PASR KLIWON SURAKARTA","TGL REALISASI":"2024-10-22","JK WAKTU":3,"TGL JT":"2025-01-22","PLAFOND":7000000000,"BAKI DEBET":5845184118,"SALDO BANK":5845184118,"BAKI DEBET NETTO":5845184118,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":5845184118,"HARI MENUNGGAK POKOK":647,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":647,"HARI MENUNGGAK":647,"TGL MULAI MACET":"2025-03-23","KODE PRODUK":"123","NAMA PRODUK":"Kredit BKK Korporasi","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"020","NAMA KANTOR":"Kc. Banyumas","NAMA KANKAS":"Kas Sumbang","NAMA AO":"DODY PRIYAMBODO, SE","CIF":"001174610","NO REKENING":"020121000060","NAMA NASABAH":"SUBEKTI SUHARDIMAN","ALAMAT":"KARANGMANGU RT 001 RW 002 KEC BATURRADEN KAB BANYUMAS","TGL REALISASI":"2022-01-14","JK WAKTU":180,"TGL JT":"2037-01-14","PLAFOND":4400000000,"BAKI DEBET":4082222228,"SALDO BANK":4082222228,"BAKI DEBET NETTO":4051878901,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":1075555536,"HARI MENUNGGAK POKOK":1327,"TUNGGAKAN BUNGA":1774377753,"HARI MEUNGGAK BUNGA":1327,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":1327,"TGL MULAI MACET":"2024-03-08","KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"008","NAMA KANTOR":"Kc. Wonogiri","NAMA KANKAS":"Cab. Wonogiri","NAMA AO":"CHRISNA WIDHI A, SPD","CIF":"001204221","NO REKENING":"008121000076","NAMA NASABAH":"ANDRIS WIHARSO","ALAMAT":"JL SIMPRUK GOLF XV NO 1 RT 001 RW 008 GROGOL SELATAN KEBAYORAN LAMA JAKARTA SELATAN","TGL REALISASI":"2022-08-31","JK WAKTU":48,"TGL JT":"2026-08-31","PLAFOND":4500000000,"BAKI DEBET":4009985000,"SALDO BANK":4049092155,"BAKI DEBET NETTO":4009985000,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":4009985000,"HARI MENUNGGAK POKOK":1341,"TUNGGAKAN BUNGA":1732500000,"HARI MEUNGGAK BUNGA":1310,"HARI MENUNGGAK JT":61,"HARI MENUNGGAK":1341,"TGL MULAI MACET":"2024-02-23","KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"021","NAMA KANTOR":"Kc. Cilacap","NAMA KANKAS":"Cab. Cilacap","NAMA AO":"HERU MARDIYONO","CIF":"001176969","NO REKENING":"021128000980","NAMA NASABAH":"PT MASA DEPAN PERSADA","ALAMAT":"JL LABAN NO 13 RT 01 RW 07 KEBONMANIS CILACAP UTARA CILACAP","TGL REALISASI":"2021-08-19","JK WAKTU":6,"TGL JT":"2022-02-19","PLAFOND":3500000000,"BAKI DEBET":3200000000,"SALDO BANK":3200000000,"BAKI DEBET NETTO":3200000000,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":3200000000,"HARI MENUNGGAK POKOK":1715,"TUNGGAKAN BUNGA":2500000,"HARI MEUNGGAK BUNGA":1715,"HARI MENUNGGAK JT":1715,"HARI MENUNGGAK":1715,"TGL MULAI MACET":"2022-04-20","KODE PRODUK":"128","NAMA PRODUK":"Kredit UMKM BKK (KUB)","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanpa Agunan","PENGIKATAN AGUNAN":null},{"KODE KANTOR":"020","NAMA KANTOR":"Kc. Banyumas","NAMA KANKAS":"Cab. Banyumas","NAMA AO":"PANJI PRAMONO, A. MD.","CIF":"001240552","NO REKENING":"020123000001","NAMA NASABAH":"PT BINA AGUNG DAMAR BUANA","ALAMAT":"JL YOS SUDARSO NO 94 RT 003 RW 001 KARANGLEWAS LOR KEC PURWOKERTO BARAT KAB BANYUMAS","TGL REALISASI":"2023-12-29","JK WAKTU":60,"TGL JT":"2028-12-29","PLAFOND":3000000000,"BAKI DEBET":2670000000,"SALDO BANK":2811515321,"BAKI DEBET NETTO":2655770635,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":1370000000,"HARI MENUNGGAK POKOK":824,"TUNGGAKAN BUNGA":720000000,"HARI MEUNGGAK BUNGA":793,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":824,"TGL MULAI MACET":"2025-07-24","KODE PRODUK":"123","NAMA PRODUK":"Kredit BKK Korporasi","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"025","NAMA KANTOR":"Kc. Pemalang","NAMA KANKAS":"Cab. Pemalang","NAMA AO":"ANGGUN DWI PRASETIO, S.Pd","CIF":"001237178","NO REKENING":"025133000001","NAMA NASABAH":"PT ELANG EKA PERKASA","ALAMAT":"JL. PALA 27 RESIDENCE BLOK C8-C10 KRAMAT, TEGAL","TGL REALISASI":"2023-10-31","JK WAKTU":12,"TGL JT":"2025-10-28","PLAFOND":3000000000,"BAKI DEBET":2670000000,"SALDO BANK":2670000000,"BAKI DEBET NETTO":2670000000,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":2340000000,"HARI MENUNGGAK POKOK":368,"TUNGGAKAN BUNGA":307425000,"HARI MEUNGGAK BUNGA":641,"HARI MENUNGGAK JT":368,"HARI MENUNGGAK":641,"TGL MULAI MACET":"2025-12-27","KODE PRODUK":"133","NAMA PRODUK":"Kredit BKK Joglo Mitra","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"002","NAMA KANTOR":"Kc. Rembang","NAMA KANKAS":"Cab. Rembang","NAMA AO":"RUDI ATMIKO","CIF":"001213835","NO REKENING":"002133000002","NAMA NASABAH":"PT KARYA ADITYA PRATAMA PROPERTI","ALAMAT":"DESA SEREN RT 005 RW 004 KEC SULANG KAB REMBANG","TGL REALISASI":"2022-12-27","JK WAKTU":9,"TGL JT":"2024-10-10","PLAFOND":3000000000,"BAKI DEBET":2626490016,"SALDO BANK":2626490016,"BAKI DEBET NETTO":2626490016,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":2626490016,"HARI MENUNGGAK POKOK":751,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":751,"HARI MENUNGGAK":751,"TGL MULAI MACET":"2024-12-09","KODE PRODUK":"133","NAMA PRODUK":"Kredit BKK Joglo Mitra","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"003","NAMA KANTOR":"Kc. Pati","NAMA KANKAS":"Cab. Pati","NAMA AO":"AYU DEWI KARTIKA","CIF":"001155703","NO REKENING":"003132000023","NAMA NASABAH":"PT MEKAR JAYA BAHARI","ALAMAT":"DS NGEMPLAK KIDUL RT 001 RW 004 MARGOYOSO PATI","TGL REALISASI":"2024-12-31","JK WAKTU":48,"TGL JT":"2028-12-31","PLAFOND":4000000000,"BAKI DEBET":2166666674,"SALDO BANK":2506907652,"BAKI DEBET NETTO":2146051949,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"132","NAMA PRODUK":"Kredit Bahari","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"002","NAMA KANTOR":"Kc. Rembang","NAMA KANKAS":"Cab. Rembang","NAMA AO":"RUDI ATMIKO","CIF":"001221425","NO REKENING":"002128001520","NAMA NASABAH":"ARIO BAGUS ADITYO","ALAMAT":"DESA PANJUNAN RT 003 RW 001 KEC PATI KAB PATI","TGL REALISASI":"2023-04-14","JK WAKTU":60,"TGL JT":"2028-11-13","PLAFOND":2500000000,"BAKI DEBET":2281634333,"SALDO BANK":2418534750,"BAKI DEBET NETTO":2278362097,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":1202930625,"HARI MENUNGGAK POKOK":840,"TUNGGAKAN BUNGA":595800000,"HARI MEUNGGAK BUNGA":778,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":840,"TGL MULAI MACET":"2025-07-08","KODE PRODUK":"128","NAMA PRODUK":"Kredit UMKM BKK (KUB)","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"004","NAMA KANTOR":"Kc. Demak","NAMA KANKAS":"Kas Dempet","NAMA AO":"BUDI WAHYONO","CIF":"000035762","NO REKENING":"004121000202","NAMA NASABAH":"SUGIHARTONO","ALAMAT":"WONOPOLO RT 01 RW 01 BOTOSENGON KEC DEMPET KAB DEMAK PROV JATENG","TGL REALISASI":"2023-04-04","JK WAKTU":180,"TGL JT":"2038-04-04","PLAFOND":2400000000,"BAKI DEBET":1840000014,"SALDO BANK":2049560132,"BAKI DEBET NETTO":1821319724,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"024","NAMA KANTOR":"Kc. Kota Tegal","NAMA KANKAS":"Kas Tegal Selatan","NAMA AO":"TRI SEMBODO, A.Md","CIF":"001149074","NO REKENING":"024120000604","NAMA NASABAH":"EVI YOHANI","ALAMAT":"PERUM BUKIT WAHID REGENCY BLOK ORCID B.2 NO. 17 RT 001/011 SEMARANG BARAT KOTA SEMARANG","TGL REALISASI":"2026-05-29","JK WAKTU":60,"TGL JT":"2031-05-29","PLAFOND":2000000000,"BAKI DEBET":1833333335,"SALDO BANK":1899229485,"BAKI DEBET NETTO":1807421706,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"120","NAMA PRODUK":"Kredit Mikro Bkk","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"014","NAMA KANTOR":"Kc. Magelang","NAMA KANKAS":"Cab. Magelang","NAMA AO":"RIZKI RAHAYU SETYOWATI","CIF":"001288208","NO REKENING":"014135000055","NAMA NASABAH":"CV CHAMPION MAGELANG SEJAHTERA","ALAMAT":"KRAGON RT 001 RW 003 SUMBEREJO, NGABLAK KAB MAGELANG","TGL REALISASI":"2026-09-26","JK WAKTU":4,"TGL JT":"2027-01-26","PLAFOND":1845000000,"BAKI DEBET":1845000000,"SALDO BANK":1845000000,"BAKI DEBET NETTO":1817325000,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"135","NAMA PRODUK":"BKK Mikro","TYPE KREDIT":"320","JENIS KREDIT":"Frekuensi Pokok Bunga","JENIS AGUNAN":"Tanpa Agunan","PENGIKATAN AGUNAN":"Tanpa Ikatan"},{"KODE KANTOR":"028","NAMA KANTOR":"Kc. Batang","NAMA KANKAS":"Kas Blado","NAMA AO":"RIYATNO","CIF":"001213717","NO REKENING":"028121000310","NAMA NASABAH":"YAYASAN NUSA LIMPUNG","ALAMAT":"JL KYAI WAHID HASYIM NO  0I  RT 001 RW 004 LIMPUNG BATANG JATENG","TGL REALISASI":"2025-11-07","JK WAKTU":60,"TGL JT":"2030-11-07","PLAFOND":1850000000,"BAKI DEBET":1510833337,"SALDO BANK":1622125019,"BAKI DEBET NETTO":1490869793,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - SHM"},{"KODE KANTOR":"003","NAMA KANTOR":"Kc. Pati","NAMA KANKAS":"Cab. Pati","NAMA AO":"AYU DEWI KARTIKA","CIF":"001240535","NO REKENING":"003128000384","NAMA NASABAH":"KOKO DWI PRAMOKO","ALAMAT":"JL GAJAH NO 17 RT 004 RW 001 KUDUKERAS JUWANA PATI","TGL REALISASI":"2023-12-29","JK WAKTU":12,"TGL JT":"2024-12-29","PLAFOND":2000000000,"BAKI DEBET":1556550000,"SALDO BANK":1556550000,"BAKI DEBET NETTO":1556550000,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":1556550000,"HARI MENUNGGAK POKOK":671,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":671,"HARI MENUNGGAK":671,"TGL MULAI MACET":"2025-02-27","KODE PRODUK":"128","NAMA PRODUK":"Kredit UMKM BKK (KUB)","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"006","NAMA KANTOR":"Kc. Salatiga","NAMA KANKAS":"Cab. Salatiga","NAMA AO":"RISMA YULIA AMIRANTI","CIF":"001226122","NO REKENING":"006135000031","NAMA NASABAH":"PT JATENG AGRO BERDIKARI PERSERODA","ALAMAT":"JL PAHLAWAN NO 8 LT 7 PLEBURAN SEMARANG SELATAN KOTA SEMARANG","TGL REALISASI":"2026-08-31","JK WAKTU":12,"TGL JT":"2027-08-31","PLAFOND":1900000000,"BAKI DEBET":1545314011,"SALDO BANK":1545314011,"BAKI DEBET NETTO":1533702900,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":-1950000000,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"135","NAMA PRODUK":"BKK Mikro","TYPE KREDIT":"500","JENIS KREDIT":"Rekening Koran ->[Non Angsuran, Bunga]","JENIS AGUNAN":"Tab & Dep pd BPR ybs","PENGIKATAN AGUNAN":"SBI/Tab/Dep/LgmMulia"},{"KODE KANTOR":"008","NAMA KANTOR":"Kc. Wonogiri","NAMA KANKAS":"Cab. Wonogiri","NAMA AO":"DEVA RISMA PRATAMA, SE","CIF":"001242489","NO REKENING":"008132000006","NAMA NASABAH":"ANANG WASKITO","ALAMAT":"SIDOREJO 002/003 MANGKUBUMEN BANJARSARI SURAKARTA","TGL REALISASI":"2024-01-30","JK WAKTU":6,"TGL JT":"2024-07-30","PLAFOND":2000000000,"BAKI DEBET":1519849999,"SALDO BANK":1519849999,"BAKI DEBET NETTO":1519849999,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":1519849999,"HARI MENUNGGAK POKOK":823,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":823,"HARI MENUNGGAK":823,"TGL MULAI MACET":"2024-09-28","KODE PRODUK":"132","NAMA PRODUK":"Kredit Bahari","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"007","NAMA KANTOR":"Kc. Kab. Semarang","NAMA KANKAS":"Cab. Semarang","NAMA AO":"ARSHAL PRATHAMA","CIF":"001190583","NO REKENING":"007121000157","NAMA NASABAH":"MEISAL PRARIADENA","ALAMAT":"KETINGGEN RT 002 RW 004 PULUTAN SIDOREJO KOTA SALATIGA","TGL REALISASI":"2025-12-31","JK WAKTU":120,"TGL JT":"2035-12-31","PLAFOND":1500000000,"BAKI DEBET":1375000000,"SALDO BANK":1449177547,"BAKI DEBET NETTO":1354676983,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"020","NAMA KANTOR":"Kc. Banyumas","NAMA KANKAS":"Kas Sumbang","NAMA AO":"HENDI PRASETYO, SE","CIF":"000538074","NO REKENING":"020102003058","NAMA NASABAH":"BUDHY SATRIO","ALAMAT":"BANCARKEMBAR RT 008 RW 011 KEC PURWOKERTO UTARA KAB BANYUMAS","TGL REALISASI":"2019-06-27","JK WAKTU":2,"TGL JT":"2019-08-27","PLAFOND":1800000000,"BAKI DEBET":1440000434,"SALDO BANK":1440000434,"BAKI DEBET NETTO":1440000434,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":1440000434,"HARI MENUNGGAK POKOK":2622,"TUNGGAKAN BUNGA":22500000,"HARI MEUNGGAK BUNGA":2622,"HARI MENUNGGAK JT":2622,"HARI MENUNGGAK":2622,"TGL MULAI MACET":"2019-10-26","KODE PRODUK":"128","NAMA PRODUK":"Kredit UMKM BKK (KUB)","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"026","NAMA KANTOR":"Kc. Kota Pekalongan","NAMA KANKAS":"Cab. Kota Pekalongan","NAMA AO":"CANDRA KUSUMA, SE","CIF":"001190567","NO REKENING":"026128000572","NAMA NASABAH":"MUHAMMAD QONI","ALAMAT":"PISANG SARI GG BAWAL NO 31 RT 005 RW 012 PANJANG WETAN","TGL REALISASI":"2022-02-25","JK WAKTU":72,"TGL JT":"2028-02-25","PLAFOND":1500000000,"BAKI DEBET":1294833335,"SALDO BANK":1349931378,"BAKI DEBET NETTO":1292208129,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":961499983,"HARI MENUNGGAK POKOK":1406,"TUNGGAKAN BUNGA":753566665,"HARI MEUNGGAK BUNGA":1528,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":1528,"TGL MULAI MACET":"2023-08-20","KODE PRODUK":"128","NAMA PRODUK":"Kredit UMKM BKK (KUB)","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"025","NAMA KANTOR":"Kc. Pemalang","NAMA KANKAS":"Cab. Pemalang","NAMA AO":"SUGIHARYANTO, S.Pd","CIF":"001234993","NO REKENING":"025121000069","NAMA NASABAH":"SUNARSO AL SANA","ALAMAT":"DS. LANGGAR RT 002/013 KEJOBONG PURBALINGGA","TGL REALISASI":"2023-09-29","JK WAKTU":108,"TGL JT":"2035-09-30","PLAFOND":2000000000,"BAKI DEBET":1341648818,"SALDO BANK":1348948963,"BAKI DEBET NETTO":1341648818,"KOLEKTIBILITAS":"KL","TUNGGAKAN POKOK":-46966,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"004","NAMA KANTOR":"Kc. Demak","NAMA KANKAS":"Kas Dempet","NAMA AO":"BUHANUDIN HABIB","CIF":"001166954","NO REKENING":"004128004999","NAMA NASABAH":"YULAIKAH","ALAMAT":"DEMPET RT 06 RW 01 KEC DEMPET KAB DEMAK","TGL REALISASI":"2023-12-29","JK WAKTU":180,"TGL JT":"2038-12-29","PLAFOND":1500000000,"BAKI DEBET":1225000011,"SALDO BANK":1346600223,"BAKI DEBET NETTO":1206732159,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":8333333,"HARI MENUNGGAK POKOK":2,"TUNGGAKAN BUNGA":4530994,"HARI MEUNGGAK BUNGA":2,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":2,"TGL MULAI MACET":null,"KODE PRODUK":"128","NAMA PRODUK":"Kredit UMKM BKK (KUB)","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"001","NAMA KANTOR":"Kc. Utama","NAMA KANKAS":"KCU","NAMA AO":"YUYUN TRIYANA","CIF":"000723831","NO REKENING":"001105000003","NAMA NASABAH":"PT ANGRANGUN BERLIAN NUSANTARA","ALAMAT":"JL BUKIT SARI RAYA NO. 2 C RT 04 RW 04 SUMURBOTO BANYUMANIK SEMARANG","TGL REALISASI":"2019-10-23","JK WAKTU":12,"TGL JT":"2021-03-23","PLAFOND":1400000000,"BAKI DEBET":1320458717,"SALDO BANK":1320458717,"BAKI DEBET NETTO":1320458717,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":1320458717,"HARI MENUNGGAK POKOK":2048,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":2048,"HARI MENUNGGAK":2048,"TGL MULAI MACET":"2021-05-22","KODE PRODUK":"123","NAMA PRODUK":"Kredit BKK Korporasi","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanpa Agunan","PENGIKATAN AGUNAN":"Tanpa Ikatan"},{"KODE KANTOR":"015","NAMA KANTOR":"Kc. Wonosobo","NAMA KANKAS":"Cab. Wonosobo","NAMA AO":"SUHARTONO","CIF":"001186802","NO REKENING":"015121000019","NAMA NASABAH":"YUDHI IMAWAN","ALAMAT":"JLN VETERAN NO 40 003/004 WONOSOBO TIMUR WONOSOBO","TGL REALISASI":"2021-12-31","JK WAKTU":180,"TGL JT":"2036-12-31","PLAFOND":1340000000,"BAKI DEBET":1258018892,"SALDO BANK":1258018892,"BAKI DEBET NETTO":1248816748,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":349796644,"HARI MENUNGGAK POKOK":1400,"TUNGGAKAN BUNGA":654195394,"HARI MEUNGGAK BUNGA":1522,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":1522,"TGL MULAI MACET":"2023-08-26","KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"004","NAMA KANTOR":"Kc. Demak","NAMA KANKAS":"Kas Dempet","NAMA AO":"BUDI WAHYONO","CIF":"000039000","NO REKENING":"004121000258","NAMA NASABAH":"ALI MUTOIN","ALAMAT":"DUKUH TEMPEL RT 3 RW 1 BALEREJO DEMPET DEMAK","TGL REALISASI":"2023-08-25","JK WAKTU":36,"TGL JT":"2029-08-24","PLAFOND":2500000000,"BAKI DEBET":1157388822,"SALDO BANK":1173830859,"BAKI DEBET NETTO":1157388822,"KOLEKTIBILITAS":"KL","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"004","NAMA KANTOR":"Kc. Demak","NAMA KANKAS":"Cab. Demak","NAMA AO":"AHMAD JABAR","CIF":"000025637","NO REKENING":"004120003093","NAMA NASABAH":"MASLAKHAH","ALAMAT":"KRAPYAK RT 01 RW 12 KRAPYAK BINTORO DEMAK","TGL REALISASI":"2025-08-30","JK WAKTU":48,"TGL JT":"2029-08-30","PLAFOND":1500000000,"BAKI DEBET":1062500000,"SALDO BANK":1155955815,"BAKI DEBET NETTO":1047560886,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"120","NAMA PRODUK":"Kredit Mikro Bkk","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Kendaraan Motor","PENGIKATAN AGUNAN":"Kend dg Fiducia"},{"KODE KANTOR":"001","NAMA KANTOR":"Kc. Utama","NAMA KANKAS":"KCU","NAMA AO":"YUYUN TRIYANA","CIF":"001213412","NO REKENING":"001128000463","NAMA NASABAH":"DONY FEBRIANTO","ALAMAT":"JL BOROBUDUR TIMUR X/2 RT 006/009 KEMBANGARUM SEMARANG BARAT","TGL REALISASI":"2023-11-09","JK WAKTU":84,"TGL JT":"2030-11-09","PLAFOND":1250000000,"BAKI DEBET":994636320,"SALDO BANK":1091210043,"BAKI DEBET NETTO":985064220,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":265469640,"HARI MENUNGGAK POKOK":540,"TUNGGAKAN BUNGA":300000000,"HARI MEUNGGAK BUNGA":721,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":721,"TGL MULAI MACET":"2025-11-04","KODE PRODUK":"128","NAMA PRODUK":"Kredit UMKM BKK (KUB)","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"013","NAMA KANTOR":"Kc. Boyolali","NAMA KANKAS":"Cab. Boyolali","NAMA AO":"PUJONO","CIF":"001211828","NO REKENING":"013121000024","NAMA NASABAH":"PT BIO DUA RIBU","ALAMAT":"PERUM GEBANG RT 008 RW 011 BANJARSARI BANJARSARI SURAKARTA","TGL REALISASI":"2022-12-05","JK WAKTU":60,"TGL JT":"2027-12-05","PLAFOND":1480000000,"BAKI DEBET":1085325357,"SALDO BANK":1085325357,"BAKI DEBET NETTO":1083103858,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":739992039,"HARI MENUNGGAK POKOK":909,"TUNGGAKAN BUNGA":407000010,"HARI MEUNGGAK BUNGA":909,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":909,"TGL MULAI MACET":"2025-04-30","KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"004","NAMA KANTOR":"Kc. Demak","NAMA KANKAS":"Cab. Demak","NAMA AO":"AHMAD JABAR","CIF":"001214116","NO REKENING":"004123000013","NAMA NASABAH":"PT DEMAK SARANA SEHAT PERSERODA","ALAMAT":"JL. PATTIMURA NO. 15 PETENGAN SELATAN KEL. BINTORO KEC. DEMAK","TGL REALISASI":"2026-05-29","JK WAKTU":18,"TGL JT":"2027-11-29","PLAFOND":1425000000,"BAKI DEBET":1029166665,"SALDO BANK":1058047704,"BAKI DEBET NETTO":1018935935,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"123","NAMA PRODUK":"Kredit BKK Korporasi","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tab & Dep pd BPR ybs","PENGIKATAN AGUNAN":"SBI/Tab/Dep/LgmMulia"},{"KODE KANTOR":"001","NAMA KANTOR":"Kc. Utama","NAMA KANKAS":"KCU","NAMA AO":"HASWINAR CAHYANING MIGUNANI S. Psi","CIF":"001240568","NO REKENING":"001133000011","NAMA NASABAH":"PT FATEH PROPERTY LAND","ALAMAT":"KIAI PALEMBANG NO 138 BINTORO KAB DEMAK","TGL REALISASI":"2026-02-27","JK WAKTU":12,"TGL JT":"2027-02-27","PLAFOND":1000000000,"BAKI DEBET":1000000000,"SALDO BANK":1000000000,"BAKI DEBET NETTO":996014528,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"133","NAMA PRODUK":"Kredit BKK Joglo Mitra","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"018","NAMA KANTOR":"Kc. Banjarnegara","NAMA KANKAS":"Kas Batur","NAMA AO":"MUHAMAD IRFAN","CIF":"000662428","NO REKENING":"018135000081","NAMA NASABAH":"UNTUNG ABDILLAH","ALAMAT":"SARWODADI RT 004 RW 002 PEJAWARAN BANJARNEGARA","TGL REALISASI":"2026-10-26","JK WAKTU":60,"TGL JT":"2031-10-26","PLAFOND":1000000000,"BAKI DEBET":1000000000,"SALDO BANK":1000000000,"BAKI DEBET NETTO":985350738,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"135","NAMA PRODUK":"BKK Mikro","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"019","NAMA KANTOR":"Kc. Purbalingga","NAMA KANKAS":"Cab. Purbalingga","NAMA AO":"JAVANDO ANDINIO W","CIF":"001317250","NO REKENING":"019135000075","NAMA NASABAH":"CV BINTANG SURYA CEMERLANG","ALAMAT":"JL. BUNGA RAMPAI RAYA NO.1 KEL. KARANGMANYAR RT 006 RW 003 KEC. KALIMANAH, KAB. PURBALINGGA","TGL REALISASI":"2026-10-26","JK WAKTU":12,"TGL JT":"2027-10-26","PLAFOND":1000000000,"BAKI DEBET":1000000000,"SALDO BANK":1000000000,"BAKI DEBET NETTO":986157517,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"135","NAMA PRODUK":"BKK Mikro","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"022","NAMA KANTOR":"Kc. Kab. Tegal","NAMA KANKAS":"Kas Pangkah","NAMA AO":"HANA DWI SEPTIANTI, A.MD","CIF":"001295600","NO REKENING":"022123000010","NAMA NASABAH":"PT ANDI SLAMET SEJAHTERA ABADI","ALAMAT":"DK POSONG, DESA / KELURAHAN PANGKAH, KEC PANGKAH, KAB TEGAL, PROVINSI JAWA TENGAH","TGL REALISASI":"2025-12-30","JK WAKTU":12,"TGL JT":"2026-12-30","PLAFOND":1000000000,"BAKI DEBET":1000000000,"SALDO BANK":1000000000,"BAKI DEBET NETTO":998653174,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"123","NAMA PRODUK":"Kredit BKK Korporasi","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"022","NAMA KANTOR":"Kc. Kab. Tegal","NAMA KANKAS":"Kas Warureja","NAMA AO":"M. IWAN MULYANI, S.KOM","CIF":"000359509","NO REKENING":"022136000056","NAMA NASABAH":"MUHAMAD ZAENUDIN","ALAMAT":"KEDUNGJATI RT 001 RW 03 KEC WARUREJA KAB TEGAL","TGL REALISASI":"2026-08-24","JK WAKTU":5,"TGL JT":"2027-01-24","PLAFOND":1000000000,"BAKI DEBET":1000000000,"SALDO BANK":1000000000,"BAKI DEBET NETTO":995942838,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"136","NAMA PRODUK":"BKK Agrari","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"028","NAMA KANTOR":"Kc. Batang","NAMA KANKAS":"Kas Subah","NAMA AO":"ANNISA DYELELA. S.IP","CIF":"001175704","NO REKENING":"028121000163","NAMA NASABAH":"SIGIT AMUNGKASI","ALAMAT":"PERUMAHAN GRAND BALE AGUNG BLOK B08 RT006 RW005 GAMER PEKALONGAN TIMUR","TGL REALISASI":"2024-06-21","JK WAKTU":84,"TGL JT":"2031-06-21","PLAFOND":1000000000,"BAKI DEBET":940101400,"SALDO BANK":999885991,"BAKI DEBET NETTO":931392884,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":273434736,"HARI MENUNGGAK POKOK":679,"TUNGGAKAN BUNGA":201245000,"HARI MEUNGGAK BUNGA":679,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":679,"TGL MULAI MACET":"2025-12-16","KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"028","NAMA KANTOR":"Kc. Batang","NAMA KANKAS":"Kas Tersono","NAMA AO":"ANNISA DYELELA. S.IP","CIF":"001244353","NO REKENING":"028135000145","NAMA NASABAH":"AGUSNIA","ALAMAT":"PASUSUKAN RT 003 RW 002 BAWANG BATANG JATENG","TGL REALISASI":"2026-09-23","JK WAKTU":60,"TGL JT":"2031-09-23","PLAFOND":1000000000,"BAKI DEBET":983333333,"SALDO BANK":989837440,"BAKI DEBET NETTO":969034470,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"135","NAMA PRODUK":"BKK Mikro","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"001","NAMA KANTOR":"Kc. Utama","NAMA KANKAS":"KCU","NAMA AO":"FERADHILA ANJARSARI PUTRI","CIF":"001291444","NO REKENING":"001121000186","NAMA NASABAH":"SITI MAEMONAH","ALAMAT":"KARANGANYAR RT 08 RW 01 KARANGANYAR TUGU KOTA SEMARANG","TGL REALISASI":"2025-11-05","JK WAKTU":180,"TGL JT":"2040-11-05","PLAFOND":1000000000,"BAKI DEBET":938888884,"SALDO BANK":985873642,"BAKI DEBET NETTO":924610045,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"024","NAMA KANTOR":"Kc. Kota Tegal","NAMA KANKAS":"Kas Tegal Timur","NAMA AO":"BEKTI LEKSONO, SE","CIF":"001244420","NO REKENING":"024121000015","NAMA NASABAH":"TURMIYATI","ALAMAT":"GANG NANGKA I RT001/002 CABAWAN KEC MARGADANA KOTA TEGAL","TGL REALISASI":"2024-02-28","JK WAKTU":180,"TGL JT":"2039-02-28","PLAFOND":1000000000,"BAKI DEBET":929006108,"SALDO BANK":979518664,"BAKI DEBET NETTO":916310397,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":106783900,"HARI MENUNGGAK POKOK":582,"TUNGGAKAN BUNGA":237960224,"HARI MEUNGGAK BUNGA":702,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":702,"TGL MULAI MACET":"2025-11-23","KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"027","NAMA KANTOR":"Kc. Kab. Pekalongan","NAMA KANKAS":"Cab. Pekalongan","NAMA AO":"HENGKI RISKIANDIRA","CIF":"001243503","NO REKENING":"027131000253","NAMA NASABAH":"EWAN NURHADI","ALAMAT":"BULAK PELEM DK GOMBONG RT 002/007 KEC SRAGI KAB PEKALONGAN","TGL REALISASI":"2024-02-20","JK WAKTU":90,"TGL JT":"2034-01-31","PLAFOND":1900000000,"BAKI DEBET":964638000,"SALDO BANK":979016647,"BAKI DEBET NETTO":964638000,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":7638000,"HARI MENUNGGAK POKOK":1,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":1,"TGL MULAI MACET":null,"KODE PRODUK":"131","NAMA PRODUK":"Kredit Agro","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"001","NAMA KANTOR":"Kc. Utama","NAMA KANKAS":"KCU","NAMA AO":"YUYUN TRIYANA","CIF":"001257709","NO REKENING":"001120000393","NAMA NASABAH":"BAMBANG HERMAWAN","ALAMAT":"JL TANGGUL MAS BARAT IV C-57 RT 004/010 PANGGUNG LOR SEMARANG UTARA","TGL REALISASI":"2026-04-16","JK WAKTU":60,"TGL JT":"2031-04-16","PLAFOND":1000000000,"BAKI DEBET":949999999,"SALDO BANK":970277572,"BAKI DEBET NETTO":941592538,"KOLEKTIBILITAS":"DP","TUNGGAKAN POKOK":50000001,"HARI MENUNGGAK POKOK":76,"TUNGGAKAN BUNGA":30000000,"HARI MEUNGGAK BUNGA":76,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":76,"TGL MULAI MACET":null,"KODE PRODUK":"120","NAMA PRODUK":"Kredit Mikro Bkk","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"002","NAMA KANTOR":"Kc. Rembang","NAMA KANKAS":"Cab. Rembang","NAMA AO":"KARTIKA APRILIA DEWI","CIF":"001246093","NO REKENING":"002128001669","NAMA NASABAH":"MEUTYA RACHMADANTI","ALAMAT":"JL RBS DALAM RT 006 RW  016 BALUN  CEPU BLORA","TGL REALISASI":"2024-04-01","JK WAKTU":12,"TGL JT":"2025-04-01","PLAFOND":1000000000,"BAKI DEBET":958000000,"SALDO BANK":958000000,"BAKI DEBET NETTO":958000000,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":958000000,"HARI MENUNGGAK POKOK":578,"TUNGGAKAN BUNGA":50000000,"HARI MEUNGGAK BUNGA":668,"HARI MENUNGGAK JT":578,"HARI MENUNGGAK":668,"TGL MULAI MACET":"2025-05-31","KODE PRODUK":"128","NAMA PRODUK":"Kredit UMKM BKK (KUB)","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"004","NAMA KANTOR":"Kc. Demak","NAMA KANKAS":"Cab. Demak","NAMA AO":"AHMAD JABAR","CIF":"000025637","NO REKENING":"004135000079","NAMA NASABAH":"MASLAKHAH","ALAMAT":"KRAPYAK RT 01 RW 12 KRAPYAK BINTORO DEMAK","TGL REALISASI":"2026-07-21","JK WAKTU":48,"TGL JT":"2030-07-21","PLAFOND":1000000000,"BAKI DEBET":937500001,"SALDO BANK":955860184,"BAKI DEBET NETTO":924391772,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"135","NAMA PRODUK":"BKK Mikro","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Kendaraan Motor","PENGIKATAN AGUNAN":"Kend dg Fiducia"},{"KODE KANTOR":"008","NAMA KANTOR":"Kc. Wonogiri","NAMA KANKAS":"Cab. Wonogiri","NAMA AO":"CHRISNA WIDHI A, SPD","CIF":"001250912","NO REKENING":"008123000004","NAMA NASABAH":"CV KARYA UTAMA","ALAMAT":"SAWUR 003/003 GENENGSARI POLOKARTO SUKOHARJO","TGL REALISASI":"2024-06-14","JK WAKTU":4,"TGL JT":"2024-10-14","PLAFOND":2000000000,"BAKI DEBET":954113332,"SALDO BANK":954113332,"BAKI DEBET NETTO":954113332,"KOLEKTIBILITAS":"M","TUNGGAKAN POKOK":954113332,"HARI MENUNGGAK POKOK":747,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":747,"HARI MENUNGGAK":747,"TGL MULAI MACET":"2024-12-13","KODE PRODUK":"123","NAMA PRODUK":"Kredit BKK Korporasi","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"003","NAMA KANTOR":"Kc. Pati","NAMA KANKAS":"Cab. Pati","NAMA AO":"SELVIA SYAFA'ATIN","CIF":"001230860","NO REKENING":"003121000015","NAMA NASABAH":"NUR KHAMIM","ALAMAT":"DS GAJIHAN RT 005 RW 001 GUNUNGWUNGKAL PATI","TGL REALISASI":"2024-09-27","JK WAKTU":180,"TGL JT":"2039-09-27","PLAFOND":1000000000,"BAKI DEBET":861111100,"SALDO BANK":952588278,"BAKI DEBET NETTO":846925776,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"015","NAMA KANTOR":"Kc. Wonosobo","NAMA KANKAS":"Cab. Wonosobo","NAMA AO":"SUHARTONO","CIF":"000710317","NO REKENING":"015121000059","NAMA NASABAH":"YENNY IKA PUTRI HARDIYANIWATI","ALAMAT":"TAMAN MUTIARA PERSADA CC I/5 RT002 RW005 ROJOIMO WONOSOBO","TGL REALISASI":"2025-11-05","JK WAKTU":60,"TGL JT":"2030-11-05","PLAFOND":1000000000,"BAKI DEBET":866495665,"SALDO BANK":937170457,"BAKI DEBET NETTO":855704562,"KOLEKTIBILITAS":"DP","TUNGGAKAN POKOK":49829002,"HARI MENUNGGAK POKOK":87,"TUNGGAKAN BUNGA":17386000,"HARI MEUNGGAK BUNGA":56,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":87,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - SHM"},{"KODE KANTOR":"001","NAMA KANTOR":"Kc. Utama","NAMA KANKAS":"KCU","NAMA AO":"FERADHILA ANJARSARI PUTRI","CIF":"001266650","NO REKENING":"001121000157","NAMA NASABAH":"TRI WAHYU EDI KURNIAWAN","ALAMAT":"PERUM GRAHA WAHID CLUSTER JADE A-4 NO 7 RT 006/010 SAMBIROTO TEMBALANG","TGL REALISASI":"2024-11-30","JK WAKTU":120,"TGL JT":"2034-11-30","PLAFOND":1000000000,"BAKI DEBET":808333341,"SALDO BANK":920733961,"BAKI DEBET NETTO":795523348,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"027","NAMA KANTOR":"Kc. Kab. Pekalongan","NAMA KANKAS":"Cab. Pekalongan","NAMA AO":"HENGKI RISKIANDIRA","CIF":"001251704","NO REKENING":"027121000221","NAMA NASABAH":"ARGA NUR PRAMANA","ALAMAT":"KEDUNGWUNI TIMUR PISMA BLOK G/21 KEC KEDUNGWUNI KAB PEKALONGAN","TGL REALISASI":"2025-09-30","JK WAKTU":72,"TGL JT":"2031-09-30","PLAFOND":930000000,"BAKI DEBET":865333332,"SALDO BANK":906035903,"BAKI DEBET NETTO":854972744,"KOLEKTIBILITAS":"D","TUNGGAKAN POKOK":103250003,"HARI MENUNGGAK POKOK":215,"TUNGGAKAN BUNGA":67115951,"HARI MEUNGGAK BUNGA":215,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":215,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"025","NAMA KANTOR":"Kc. Pemalang","NAMA KANKAS":"Kas Randudongkal","NAMA AO":"ANGGUN DWI PRASETIO, S.Pd","CIF":"001270162","NO REKENING":"025121000149","NAMA NASABAH":"ALI MUHAMMADIN","ALAMAT":"JL KRAJAN RT 004/004 SIKASUR BELIK","TGL REALISASI":"2025-08-28","JK WAKTU":120,"TGL JT":"2035-08-28","PLAFOND":950000000,"BAKI DEBET":839166662,"SALDO BANK":903599663,"BAKI DEBET NETTO":826817601,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"004","NAMA KANTOR":"Kc. Demak","NAMA KANKAS":"Cab. Demak","NAMA AO":"BUHANUDIN HABIB","CIF":"000035178","NO REKENING":"004131003188","NAMA NASABAH":"TEGUH WIDODO","ALAMAT":"DEMPET RT 01 RW 05  DEMPET DEMAK","TGL REALISASI":"2025-12-02","JK WAKTU":12,"TGL JT":"2026-12-02","PLAFOND":900000000,"BAKI DEBET":900000000,"SALDO BANK":900000000,"BAKI DEBET NETTO":898803900,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"131","NAMA PRODUK":"Kredit Agro","TYPE KREDIT":"300","JENIS KREDIT":"Flat -> [Non Angsuran, Bunga Flat]","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - SHM"},{"KODE KANTOR":"020","NAMA KANTOR":"Kc. Banyumas","NAMA KANKAS":"Cab. Banyumas","NAMA AO":"PANJI PRAMONO, A. MD.","CIF":"001178730","NO REKENING":"020121000221","NAMA NASABAH":"ENENG IMA","ALAMAT":"KARANGPUCUNG RT 003 RW 007 KEC PURWOKERTO SELATAN KAB BANYUMAS","TGL REALISASI":"2026-05-18","JK WAKTU":60,"TGL JT":"2031-05-18","PLAFOND":950000000,"BAKI DEBET":870833335,"SALDO BANK":899184614,"BAKI DEBET NETTO":858601568,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - APHT"},{"KODE KANTOR":"006","NAMA KANTOR":"Kc. Salatiga","NAMA KANKAS":"Cab. Salatiga","NAMA AO":"RISMA YULIA AMIRANTI","CIF":"001213488","NO REKENING":"006121000145","NAMA NASABAH":"SUSI ANDAYANI","ALAMAT":"SIDOMULYO RT 49 RW 14 SRAGEN WETAN SRAGEN","TGL REALISASI":"2026-05-26","JK WAKTU":36,"TGL JT":"2029-05-26","PLAFOND":1000000000,"BAKI DEBET":861111110,"SALDO BANK":892152569,"BAKI DEBET NETTO":849980947,"KOLEKTIBILITAS":"L","TUNGGAKAN POKOK":0,"HARI MENUNGGAK POKOK":0,"TUNGGAKAN BUNGA":0,"HARI MEUNGGAK BUNGA":0,"HARI MENUNGGAK JT":0,"HARI MENUNGGAK":0,"TGL MULAI MACET":null,"KODE PRODUK":"121","NAMA PRODUK":"Kredit BKK Joglo","TYPE KREDIT":"100","JENIS KREDIT":"Flat","JENIS AGUNAN":"Tanah dan Bangunan","PENGIKATAN AGUNAN":"Tanah - SHM"}];
    const MASTER_KEY='bkkjateng_master_nasabah_v2';
    const KEY='bkkjateng_visits_v1';
    const OFFLINE_DB_NAME='BKKJateng_Offline_2026';
    const MAX_VISIT_PHOTOS=3;

    let DATA=ORIGINAL_DATA.map(d=>({...d}));
    let visits=[];
    let page='dashboard',selected=null;
    let offlineDB=null;

    function idbOpen(){return new Promise((resolve,reject)=>{if(!('indexedDB' in window))return reject(Error('Browser ini tidak mendukung IndexedDB. Gunakan Chrome/Edge terbaru.'));const req=indexedDB.open(OFFLINE_DB_NAME,1);req.onupgradeneeded=()=>{if(!req.result.objectStoreNames.contains('data'))req.result.createObjectStore('data')};req.onsuccess=()=>resolve(req.result);req.onerror=()=>reject(req.error||Error('IndexedDB tidak tersedia'))})}
    function idbGet(db,key){return new Promise((resolve,reject)=>{const tx=db.transaction('data','readonly');const req=tx.objectStore('data').get(key);req.onsuccess=()=>resolve(req.result);req.onerror=()=>reject(req.error)})}
    function idbPutMany(data){return new Promise((resolve,reject)=>{if(!offlineDB)return reject(Error('Database offline belum siap'));const tx=offlineDB.transaction('data','readwrite');for(const [key,value] of Object.entries(data))tx.objectStore('data').put(value,key);tx.oncomplete=()=>resolve(true);tx.onerror=()=>reject(tx.error||Error('Penyimpanan IndexedDB gagal'));tx.onabort=()=>reject(tx.error||Error('Transaksi penyimpanan dibatalkan'))})}
    async function saveMaster(){if(!requireAdmin())return false;try{await idbPutMany({master:DATA});return true}catch(e){alert('Master gagal disimpan. Periksa kapasitas penyimpanan komputer/browser: '+e.message);return false}}
    async function save(){try{await idbPutMany({visits});return true}catch(e){alert('Kunjungan/foto gagal disimpan: '+e.message);return false}}

    async function initOfflineDB(){
      try{
        offlineDB=await idbOpen();
        let master=await idbGet(offlineDB,'master');let oldMaster=null;
        try{oldMaster=JSON.parse(localStorage.getItem(MASTER_KEY)||'null')}catch(e){}
        if(Array.isArray(master))DATA=master;
        else if(Array.isArray(oldMaster)){DATA=oldMaster;await idbPutMany({master:DATA})}
        let savedVisits=await idbGet(offlineDB,'visits');let oldVisits=null;
        try{oldVisits=JSON.parse(localStorage.getItem(KEY)||'null')}catch(e){}
        if(Array.isArray(savedVisits))visits=savedVisits;
        else if(Array.isArray(oldVisits)){visits=oldVisits;await idbPutMany({visits})}
        if(navigator.storage&&navigator.storage.persist)navigator.storage.persist().catch(()=>{});
        document.querySelector('footer').textContent='Mode offline satu komputer • Master dan foto tersimpan di IndexedDB browser ini • Gunakan Backup JSON secara berkala. Login Admin pada HTML offline bukan pengamanan server.';
      }catch(e){
        alert('Penyimpanan offline IndexedDB tidak bisa dibuka: '+e.message+'\nJangan memasukkan data baru sebelum kendala diselesaikan.');
        document.body.classList.add('locked');
        return;
      }
      refreshRole();render();
    }

    const MASTER_FIELDS=['NO REKENING','CIF','NAMA NASABAH','NAMA AO','KODE KANTOR','NAMA KANTOR','NAMA KANKAS','ALAMAT','TGL REALISASI','TGL JT','PLAFOND','BAKI DEBET','SALDO BANK','BAKI DEBET NETTO','KOLEKTIBILITAS','NAMA PRODUK','JENIS AGUNAN','PENGIKATAN AGUNAN','TUNGGAKAN POKOK','TUNGGAKAN BUNGA','HARI MENUNGGAK','TGL MULAI MACET'];
    const NUMERIC_MASTER=['PLAFOND','BAKI DEBET','SALDO BANK','BAKI DEBET NETTO','TUNGGAKAN POKOK','TUNGGAKAN BUNGA','HARI MENUNGGAK','JK WAKTU'];
    const DATE_MASTER=['TGL REALISASI','TGL JT','TGL MULAI MACET'];
    function cleanMaster(o){let d={...o};for(let k of NUMERIC_MASTER){if(d[k]!==undefined&&String(d[k]).trim()!==''){const n=Number(String(d[k]).replace(/\s/g,'').replace(/,/g,''));if(!Number.isFinite(n))throw Error(k+' harus berupa angka');d[k]=n}}for(let k of ['NO REKENING','CIF','KODE KANTOR','KODE PRODUK'])if(d[k]!=null)d[k]=String(d[k]).trim();for(let k of DATE_MASTER){if(d[k] instanceof Date&&!isNaN(d[k]))d[k]=d[k].toISOString().slice(0,10);}return d}
    function validMaster(list){let seen=new Set();for(let d of list){if(!d['NO REKENING']||!String(d['NO REKENING']).trim())throw Error('Nomor rekening wajib diisi');if(!d['NAMA NASABAH']||!String(d['NAMA NASABAH']).trim())throw Error('Nama nasabah wajib diisi');let k=String(d['NO REKENING']);if(seen.has(k))throw Error('Nomor rekening duplikat: '+k);seen.add(k)}}

    const ADMIN_PASSWORD='bkkjtg123';
    let role='guest';
    const isAdmin=()=>role==='admin';
    function requireAdmin(){if(!isAdmin()){alert('Akses ditolak. Master Nasabah hanya tersedia untuk Admin.');return false}return true}
    function refreshRole(){
      document.querySelectorAll('.adminOnly').forEach(el=>el.classList.toggle('hidden',!isAdmin()));
      document.getElementById('activeRole').textContent=isAdmin()?'Administrator':'Marketing / AO';
      document.getElementById('adminLoginBtn').classList.toggle('hidden',true);
      document.getElementById('adminLogoutBtn').classList.remove('hidden');
      document.getElementById('adminLogoutBtn').textContent='Keluar / Ganti Peran';
      document.getElementById('viewRole').textContent=isAdmin()?'PORTAL ADMINISTRATOR':'PORTAL MARKETING / AO';
    }
    function enterRole(which){
      role=which;document.body.classList.remove('locked');document.getElementById('loginPassword').value='';
      document.getElementById('loginError').textContent='';
      document.getElementById('adminEntryForm').classList.add('hidden');
      page=isAdmin()?'master':'dashboard';selected=null;
      refreshRole();
      document.querySelectorAll('.nav').forEach(b=>b.classList.toggle('on',b.dataset.page===page));
      render();
    }
    function logout(){
      role='guest';page='dashboard';selected=null;
      document.body.classList.add('locked');
      document.getElementById('adminEntryForm').classList.add('hidden');
      document.getElementById('loginError').textContent='';
      document.getElementById('loginPassword').value='';
    }
    document.getElementById('chooseMarketing').onclick=()=>enterRole('marketing');
    document.getElementById('chooseAdmin').onclick=()=>{
      document.getElementById('adminEntryForm').classList.remove('hidden');
      document.getElementById('loginPassword').focus();
    };
    document.getElementById('cancelAdmin').onclick=()=>{
      document.getElementById('adminEntryForm').classList.add('hidden');
      document.getElementById('loginError').textContent='';
    };
    function loginAdmin(){
      const passwordInput=document.getElementById('loginPassword');
      const errorBox=document.getElementById('loginError');
      const loginBtn=document.getElementById('submitAdminLogin');
      const password=passwordInput.value.trim();
      if(password!==ADMIN_PASSWORD){
        errorBox.textContent=password?'Password Admin salah. Silakan coba kembali.':'Masukkan password Admin terlebih dahulu.';
        passwordInput.focus();
        return;
      }
      try{
        loginBtn.disabled=true;
        errorBox.textContent='';
        enterRole('admin');
        if(document.body.classList.contains('locked')||role!=='admin')throw new Error('Portal Admin belum terbuka');
      }catch(err){
        role='guest';document.body.classList.add('locked');
        errorBox.textContent='Gagal membuka portal Admin: '+(err?.message||String(err));
      }finally{loginBtn.disabled=false}
    }
    document.getElementById('submitAdminLogin').addEventListener('click',loginAdmin);
    document.getElementById('adminEntryForm').addEventListener('submit',e=>{e.preventDefault();loginAdmin()});
    document.getElementById('loginPassword').addEventListener('keydown',e=>{
      if(e.key==='Enter'){e.preventDefault();loginAdmin()}
    });
    document.getElementById('adminLogoutBtn').onclick=logout;
    document.getElementById('adminLoginBtn').onclick=logout;

    const $=s=>document.querySelector(s);
    const fmt=n=>new Intl.NumberFormat('id-ID').format(Number(n)||0);
    const rup=n=>'Rp '+fmt(n);
    const compact=n=>{n=Number(n)||0;return n>=1e9?'Rp '+(n/1e9).toLocaleString('id-ID',{maximumFractionDigits:2})+' M':n>=1e6?'Rp '+(n/1e6).toLocaleString('id-ID',{maximumFractionDigits:1})+' jt':rup(n)};
    const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
    const get=(d,k)=>d[k]??'';
    const id=d=>String(d['NO REKENING']);
    const vFor=d=>visits.filter(v=>v.rek===id(d)).sort((a,b)=>b.tanggal.localeCompare(a.tanggal));
    const last=d=>vFor(d)[0];
    const nSum=(ds,k)=>ds.reduce((a,d)=>a+(+get(d,k)||0),0);

    function makeVisitPhoto(file){
      return new Promise((resolve,reject)=>{
        if(!file.type.startsWith('image/'))return reject(Error('File harus berupa foto/gambar.'));
        if(file.size>15*1024*1024)return reject(Error('Ukuran foto maksimal 15 MB sebelum dikompresi.'));
        const reader=new FileReader();
        reader.onerror=()=>reject(Error('Gagal membaca foto.'));
        reader.onload=()=>{
          const image=new Image();
          image.onerror=()=>reject(Error('Format gambar tidak dapat dibuka.'));
          image.onload=()=>{
            try{
              const scale=Math.min(1,1000/Math.max(image.width,image.height));
              const canvas=document.createElement('canvas');
              canvas.width=Math.max(1,Math.round(image.width*scale));
              canvas.height=Math.max(1,Math.round(image.height*scale));
              canvas.getContext('2d').drawImage(image,0,0,canvas.width,canvas.height);
              resolve({name:file.name.slice(0,100),data:canvas.toDataURL('image/jpeg',.68)});
            }catch(e){reject(e)}
          };
          image.src=reader.result;
        };
        reader.readAsDataURL(file);
      });
    }
    function photoMarkup(photo,removeIndex){
      if(!photo||typeof photo.data!=='string'||!photo.data.startsWith('data:image/'))return '';
      return `<div class="photoThumb"><img data-photo-view src="${photo.data}" alt="Foto kunjungan ${esc(photo.name||'')}" title="Klik untuk memperbesar"><span class="photoName" title="${esc(photo.name||'')}">${esc(photo.name||'Foto kunjungan')}</span>${removeIndex===undefined?'':`<button type="button" data-remove-photo="${removeIndex}" title="Hapus foto">×</button>`}</div>`;
    }
    function openVisitPhoto(src){
      let el=document.createElement('div');
      el.className='photoLightbox';
      el.innerHTML='<button type="button" aria-label="Tutup foto">✕ Tutup</button><img alt="Foto dokumentasi kunjungan">';
      el.querySelector('img').src=src;
      el.onclick=()=>el.remove();
      document.body.appendChild(el);
    }
    document.addEventListener('click',e=>{const img=e.target.closest('[data-photo-view]');if(img)openVisitPhoto(img.src)});
    function toast(s){const t=$('#toast');t.textContent=s;t.style.display='block';setTimeout(()=>t.style.display='none',2500)}
    function fileDownload(name,body,type){let a=document.createElement('a');a.href=URL.createObjectURL(new Blob([body],{type}));a.download=name;a.click();setTimeout(()=>URL.revokeObjectURL(a.href),1000)}
    function badge(k){return '<span class="pill '+(k==='M'?'bad':k==='L'?'ok':'warn')+'">'+esc(k||'—')+'</span>'}
    function statusBadge(s){return '<span class="pill '+(s==='Sudah Bayar'?'ok':s==='Tidak Kooperatif'?'bad':s==='Komitmen Bayar'?'warn':'')+'">'+esc(s||'Belum dikunjungi')+'</span>'}
    function nav(p){if(role==='guest')return;if(p==='master'&&!requireAdmin())return;page=p;selected=null;document.querySelectorAll('.nav').forEach(b=>b.classList.toggle('on',b.dataset.page===p));render()}
    document.querySelectorAll('.nav').forEach(b=>b.onclick=()=>nav(b.dataset.page));
    function title(a,b){$('#pageTitle').textContent=a;$('#pageSub').textContent=b}
    function cards(ds=DATA){let done=ds.filter(d=>vFor(d).length).length;return `<div class="kpis"><div class="kpi"><div class="accent"></div><small>Jumlah Rekening</small><b>${ds.length}</b><small>Nasabah dalam pemantauan</small></div><div class="kpi"><div class="accent"></div><small>Total Baki Debet</small><b>${compact(nSum(ds,'BAKI DEBET'))}</b><small>Saldo bank: ${compact(nSum(ds,'SALDO BANK'))}</small></div><div class="kpi"><div class="accent"></div><small>Telah Ada Kunjungan</small><b>${done} <span style="font-size:14px;color:#8494a9">/ ${ds.length}</span></b><small>${ds.length?fmt(done/ds.length*100):0}% rekening memiliki catatan</small></div><div class="kpi"><div class="accent"></div><small>Total Catatan Kunjungan</small><b>${ds.reduce((n,d)=>n+vFor(d).length,0)}</b><small>Seluruh AO/marketing</small></div></div>`}
    function tr(d,i){const l=last(d);return `<tr><td>${i+1}</td><td><a class="link" data-detail="${esc(id(d))}">${esc(get(d,'NAMA NASABAH'))}</a><span class="sub">${esc(id(d))}</span></td><td>${esc(get(d,'NAMA KANTOR'))}</td><td>${esc(get(d,'NAMA AO'))}</td><td class="money">${rup(get(d,'BAKI DEBET'))}</td><td>${badge(get(d,'KOLEKTIBILITAS'))}</td><td>${l?statusBadge(l.status):'<span class="muted">Belum ada</span>'}</td><td>${l?esc(l.tanggal):'—'}</td><td><button class="secondary" style="padding:6px 9px" data-detail="${esc(id(d))}">Detail</button></td></tr>`}
    function table(ds){return `<div class="scroll"><table><thead><tr><th>#</th><th>Nasabah / Rekening</th><th>Cabang</th><th>AO / Marketing</th><th style="text-align:right">Baki Debet</th><th>Kol.</th><th>Status Kunjungan</th><th>Kunjungan Terakhir</th><th>Aksi</th></tr></thead><tbody>${ds.map(tr).join('')}</tbody></table></div>`}
    function wireDetails(){document.querySelectorAll('[data-detail]').forEach(b=>b.onclick=()=>{selected=DATA.find(d=>id(d)===b.dataset.detail);renderDetail()})}

    function dashboard(){
      title('Dashboard Monitoring Nasabah','Ringkasan outstanding kredit serta tindak lanjut kunjungan lapangan');
      let top=DATA.slice().sort((a,b)=>b['BAKI DEBET']-a['BAKI DEBET']).slice(0,10);
      let banks={};DATA.forEach(d=>banks[get(d,'NAMA KANTOR')]=(banks[get(d,'NAMA KANTOR')]||0)+Number(get(d,'BAKI DEBET')));
      let b=Object.entries(banks).sort((a,b)=>b[1]-a[1]).slice(0,7);let max=b[0]?.[1]||1;
      $('#app').innerHTML=cards()+`<div class="grid2"><section class="panel"><h2>Eksposur Baki Debet per Cabang (7 Terbesar)</h2>${b.map(([n,v])=>`<div class="barrow"><span title="${esc(n)}">${esc(n)}</span><div class="track"><span style="width:${v/max*100}%"></span></div><strong style="text-align:right">${compact(v)}</strong></div>`).join('')}</section><section class="panel"><h2>Kondisi Kolektibilitas</h2>${Object.entries(DATA.reduce((m,d)=>(m[d.KOLEKTIBILITAS||'Lainnya']=(m[d.KOLEKTIBILITAS||'Lainnya']||0)+1,m),{})).map(([k,n])=>`<div class="barrow"><span>Kol. ${esc(k)}</span><div class="track"><span style="width:${DATA.length?n/DATA.length*100:0}%"></span></div><strong style="text-align:right">${n} rekening</strong></div>`).join('')}<div class="empty" style="margin-top:22px">Klik nama nasabah pada tabel untuk mengisi dan meninjau kunjungan.</div></section></div><section class="panel"><h2>10 Rekening dengan Baki Debet Terbesar</h2>${table(top)}</section>`;
      wireDetails();
    }

    function nasabah(){
      title('Data Nasabah Terbesar','Cari nasabah, pilih cabang atau AO, kemudian buka detail rekening');
      $('#app').innerHTML=cards()+`<section class="panel"><div class="toolbar"><input id="q" placeholder="Cari nama, rekening, CIF, alamat..."><select id="branch"><option value="">Semua Cabang</option>${[...new Set(DATA.map(d=>d['NAMA KANTOR']))].sort().map(x=>`<option>${esc(x)}</option>`).join('')}</select><select id="ao"><option value="">Semua AO</option>${[...new Set(DATA.map(d=>d['NAMA AO']))].sort().map(x=>`<option>${esc(x)}</option>`).join('')}</select><select id="kol"><option value="">Semua Kolektibilitas</option>${[...new Set(DATA.map(d=>d.KOLEKTIBILITAS))].sort().map(x=>`<option>${esc(x)}</option>`).join('')}</select><select id="vis"><option value="">Semua Kunjungan</option><option value="yes">Sudah ada catatan</option><option value="no">Belum ada catatan</option></select></div><div id="list"></div></section>`;
      function update(){let q=$('#q').value.toLowerCase();let ds=DATA.filter(d=>(!q||['NAMA NASABAH','NO REKENING','CIF','ALAMAT','NAMA AO'].some(k=>String(d[k]||'').toLowerCase().includes(q)))&&(!$('#branch').value||d['NAMA KANTOR']===$('#branch').value)&&(!$('#ao').value||d['NAMA AO']===$('#ao').value)&&(!$('#kol').value||d.KOLEKTIBILITAS===$('#kol').value)&&(!$('#vis').value||($('#vis').value==='yes'?vFor(d).length>0:vFor(d).length===0)));$('#list').innerHTML=`<p class="muted">Menampilkan ${ds.length} dari ${DATA.length} rekening · Baki debet terfilter ${rup(nSum(ds,'BAKI DEBET'))}</p>`+table(ds);wireDetails()}
      document.querySelectorAll('.toolbar input,.toolbar select').forEach(x=>x.addEventListener('input',update));
      update();
    }

    function renderDetail(){
      if(!selected)return;selected=DATA.find(d=>id(d)===id(selected))||selected;let d=selected;
      title('Profil & Kunjungan Nasabah',get(d,'NAMA NASABAH'));
      let fields=['NAMA NASABAH','CIF','NO REKENING','NAMA KANTOR','NAMA KANKAS','NAMA AO','ALAMAT','TGL REALISASI','TGL JT','PLAFOND','BAKI DEBET','SALDO BANK','BAKI DEBET NETTO','KOLEKTIBILITAS','TUNGGAKAN POKOK','TUNGGAKAN BUNGA','HARI MENUNGGAK','TGL MULAI MACET','NAMA PRODUK','JENIS AGUNAN','PENGIKATAN AGUNAN'];
      $('#app').innerHTML=`<button class="back" id="goBack">← Kembali ke ${page==='dashboard'?'Dashboard':'Daftar'}</button><section class="panel"><h2>Informasi Rekening ${isAdmin()?'<button class="secondary mini" id="editFromDetail" style="float:right">Edit Master</button>':''}</h2><div class="detailgrid">${fields.map(k=>`<div class="field"><span>${esc(k)}</span><strong>${['PLAFOND','BAKI DEBET','SALDO BANK','BAKI DEBET NETTO','TUNGGAKAN POKOK','TUNGGAKAN BUNGA'].includes(k)?rup(d[k]):esc(d[k]??'—')}</strong></div>`).join('')}</div></section><section class="panel"><h2>Tambah Hasil Kunjungan</h2><form id="visitForm" class="formgrid"><label>Tanggal kunjungan *<input name="tanggal" type="date" required></label><label>Nama marketing / petugas *<input name="petugas" value="${esc(d['NAMA AO'])}" required></label><label>Metode kegiatan<select name="metode"><option>Kunjungan Lapangan</option><option>Telepon</option><option>WhatsApp</option><option>Pertemuan di Kantor</option><option>Lainnya</option></select></label><label>Status hasil kunjungan *<select name="status" required><option>Berhasil Ditemui</option><option>Komitmen Bayar</option><option>Sudah Bayar</option><option>Tidak Ditemui</option><option>Tidak Kooperatif</option><option>Proses Negosiasi</option><option>Proses Hukum</option><option>Lainnya</option></select></label><label>Nominal komitmen (Rp)<input name="nominal" type="number" min="0" step="1" placeholder="0"></label><label>Tanggal janji pembayaran<input name="janji" type="date"></label><label class="wide">Hasil kunjungan / komunikasi *<textarea name="hasil" required placeholder="Uraikan fakta hasil kunjungan, pihak yang ditemui dan pembahasan..."></textarea></label><label class="half">Kondisi usaha / aset / kemampuan bayar<textarea name="kondisi" placeholder="Kondisi terkini menurut hasil verifikasi..."></textarea></label><label>Kendala penanganan<textarea name="kendala" placeholder="Hambatan yang dihadapi..."></textarea></label><label class="wide">Rencana tindak lanjut<textarea name="tindak" placeholder="Langkah berikutnya, PIC dan target..."></textarea></label><label>Tanggal tindak lanjut<input name="follow" type="date"></label><label class="half">Catatan tambahan<input name="catatan" placeholder="Informasi pendukung..."></label><div class="photoUploader"><label for="fotoKunjungan">📷 Foto dokumentasi kunjungan (opsional)</label><input id="fotoKunjungan" type="file" accept="image/*" multiple><small>Maksimal 3 foto per kunjungan. Foto dikompresi otomatis dan disimpan di browser perangkat ini bersama catatan kunjungan. Foto juga masuk dalam Backup JSON.</small><div id="photoPreview" class="photoPreview"></div></div><button type="submit" class="primary" style="grid-column:1/-1;justify-self:start">＋ Simpan Hasil Kunjungan</button></form></section><section class="panel"><h2>Riwayat Kunjungan (${vFor(d).length})</h2><div id="history"></div></section>`;
      $('#goBack').onclick=()=>{selected=null;render()};
      if(isAdmin())$('#editFromDetail').onclick=()=>{let k=id(d);nav('master');openMasterForm(k)};
      $('#visitForm').tanggal.value=new Date().toLocaleDateString('en-CA');
      let pendingPhotos=[],editingUid=null;const photosInput=$('#fotoKunjungan');
      function refreshPhotos(){const el=$('#photoPreview');if(el){el.innerHTML=pendingPhotos.map((p,i)=>photoMarkup(p,i)).join('');el.querySelectorAll('[data-remove-photo]').forEach(b=>b.onclick=()=>{pendingPhotos.splice(Number(b.dataset.removePhoto),1);refreshPhotos()})}}
      photosInput.onchange=async e=>{const files=Array.from(e.target.files||[]);e.target.value='';if(files.length+pendingPhotos.length>MAX_VISIT_PHOTOS){alert('Maksimal '+MAX_VISIT_PHOTOS+' foto untuk satu kunjungan.');return}photosInput.disabled=true;try{for(const file of files)pendingPhotos.push(await makeVisitPhoto(file));refreshPhotos()}catch(err){alert('Gagal memproses foto: '+err.message)}finally{photosInput.disabled=false}};
      $('#visitForm').onsubmit=async e=>{e.preventDefault();if(photosInput.disabled){alert('Foto masih diproses.');return}let o=Object.fromEntries(new FormData(e.target).entries());o.photos=pendingPhotos.slice();o.rek=id(d);o.nama=d['NAMA NASABAH'];o.cabang=d['NAMA KANTOR'];o.ao=d['NAMA AO'];o.uid=(typeof crypto!=='undefined'&&typeof crypto.randomUUID==='function'?crypto.randomUUID():String(Date.now())+Math.random());o.created=new Date().toISOString();const previous=visits.slice();if(editingUid){const idx=visits.findIndex(v=>v.uid===editingUid&&v.rek===id(d));if(idx<0){alert('Catatan yang diedit tidak ditemukan.');return}o.uid=editingUid;o.created=visits[idx].created||o.created;visits[idx]={...visits[idx],...o,updated:new Date().toISOString()}}else{visits.push(o)}if(!await save()){visits=previous;return}renderDetail();toast(editingUid?'Perubahan hasil kunjungan berhasil disimpan':'Hasil kunjungan dan foto tersimpan di browser ini')};
      const editVisit=uid=>{const v=visits.find(v=>v.uid===uid&&v.rek===id(d));if(!v)return;editingUid=uid;const form=$('#visitForm');for(const [key,value] of Object.entries(v)){const field=form.elements.namedItem(key);if(field&&typeof value!=='object')field.value=String(value??'')}pendingPhotos=Array.isArray(v.photos)?v.photos.slice():[];refreshPhotos();if(!$('#editNotice')){const box=document.createElement('div');box.className='editNotice';box.id='editNotice';box.textContent='Mode edit aktif: perubahan akan memperbarui catatan yang dipilih tanpa menggandakan riwayat.';form.parentElement.insertBefore(box,form)}const saveButton=form.querySelector('[type=submit]');saveButton.textContent='✓ Simpan Perubahan Kunjungan';if(!form.querySelector('[data-cancel-edit]')){const cancel=document.createElement('button');cancel.type='button';cancel.className='secondary';cancel.dataset.cancelEdit='1';cancel.textContent='Batal Edit';cancel.style.gridColumn='1/-1';cancel.onclick=()=>renderDetail();form.appendChild(cancel)}form.scrollIntoView({behavior:'smooth',block:'start'})};
      showHistory();
      document.querySelectorAll('[data-edit-visit]').forEach(b=>b.onclick=()=>editVisit(b.dataset.editVisit));
    }

    function showHistory(){
      let d=selected;if(!d)return;
      $('#history').innerHTML=vFor(d).length?vFor(d).map(v=>`<article class="visit"><header><div><strong>${esc(v.tanggal)} · ${esc(v.petugas)}</strong><div class="meta">${esc(v.metode)} · ${esc(v.cabang||d['NAMA KANTOR'])}</div></div>${statusBadge(v.status)}</header><p><strong>Hasil:</strong> ${esc(v.hasil)}</p>${v.kondisi?`<p><strong>Kondisi:</strong> ${esc(v.kondisi)}</p>`:''}${v.kendala?`<p><strong>Kendala:</strong> ${esc(v.kendala)}</p>`:''}${v.tindak?`<p><strong>Tindak lanjut:</strong> ${esc(v.tindak)} ${v.follow?'('+esc(v.follow)+')':''}</p>`:''}${v.nominal?`<p><strong>Komitmen:</strong> ${rup(v.nominal)} ${v.janji?'· Janji: '+esc(v.janji):''}</p>`:''}${v.catatan?`<p><strong>Catatan:</strong> ${esc(v.catatan)}</p>`:''}${Array.isArray(v.photos)&&v.photos.length?`<div><strong>Foto dokumentasi (${v.photos.length})</strong><div class="visitPhotos">${v.photos.map(p=>photoMarkup(p)).join('')}</div></div>`:''}<div class="visitBtns"><button class="secondary mini" data-edit-visit="${esc(v.uid)}">✎ Edit Kunjungan</button><button class="secondary mini danger" data-delete="${esc(v.uid)}">Hapus Catatan</button></div></article>`).join(''):'<div class="empty">Belum ada hasil kunjungan. Isi formulir di atas untuk mencatat aktivitas pertama.</div>';
      document.querySelectorAll('[data-delete]').forEach(b=>b.onclick=async()=>{if(confirm('Hapus hasil kunjungan ini?')){const oldVisits=visits;visits=visits.filter(v=>v.uid!==b.dataset.delete);if(!await save()){visits=oldVisits;return}renderDetail()}});
    }

    function visitPage(){
      title('Hasil Kunjungan Seluruh Nasabah','Rekap kronologis aktivitas penagihan dan tindak lanjut marketing');
      let records=visits.slice().sort((a,b)=>b.tanggal.localeCompare(a.tanggal));
      $('#app').innerHTML=`<section class="panel"><div class="toolbar"><input id="visitQ" placeholder="Cari nama nasabah, petugas, hasil kunjungan..."><select id="statusF"><option value="">Semua status</option>${[...new Set(records.map(v=>v.status))].sort().map(x=>`<option>${esc(x)}</option>`).join('')}</select></div><div id="visitList"></div></section>`;
      function update(){let q=$('#visitQ').value.toLowerCase(),st=$('#statusF').value;let filtered=records.filter(v=>(!st||v.status===st)&&(!q||[v.nama,v.petugas,v.hasil,v.cabang].some(x=>String(x||'').toLowerCase().includes(q))));$('#visitList').innerHTML=filtered.length?`<p class="muted">${filtered.length} catatan ditemukan</p><div class="scroll"><table><thead><tr><th>Tanggal</th><th>Nasabah</th><th>Marketing</th><th>Status</th><th>Komitmen</th><th>Hasil / Tindak Lanjut</th><th>Detail</th></tr></thead><tbody>${filtered.map(v=>`<tr><td>${esc(v.tanggal)}</td><td>${esc(v.nama)}<span class="sub">${esc(v.rek)}</span></td><td>${esc(v.petugas)}</td><td>${statusBadge(v.status)}</td><td>${rup(v.nominal)}</td><td style="max-width:320px;white-space:normal">${esc(v.hasil)}<span class="sub">${esc(v.tindak||'')}</span>${Array.isArray(v.photos)&&v.photos.length?`<span class="pill ok" style="margin-top:6px">📷 ${v.photos.length} foto</span>`:''}</td><td><button class="secondary" data-detail="${esc(v.rek)}">Buka</button></td></tr>`).join('')}</tbody></table></div>`:'<div class="empty">Belum ada catatan kunjungan sesuai filter.</div>';wireDetails()}
      $('#visitQ').oninput=update;$('#statusF').onchange=update;update();
    }

    function marketing(){
      title('Monitoring Kinerja AO / Marketing','Rekap portofolio, jumlah rekening dikunjungi, dan produktivitas pencatatan');
      let aos=[...new Set(DATA.map(d=>d['NAMA AO']))].sort();
      $('#app').innerHTML=`<section class="panel"><div class="toolbar"><input id="aoQ" placeholder="Cari nama marketing / AO..."></div><div id="aoList"></div></section>`;
      function update(){let q=$('#aoQ').value.toLowerCase();let list=aos.filter(a=>a.toLowerCase().includes(q));$('#aoList').innerHTML=`<p class="muted">${list.length} AO pada daftar rekening</p><div class="scroll"><table><thead><tr><th>Marketing / AO</th><th>Cabang</th><th>Rekening</th><th>Baki Debet</th><th>Rekening Dikunjungi</th><th>Catatan Kunjungan</th><th>Progress</th><th>Aksi</th></tr></thead><tbody>${list.map(a=>{let ds=DATA.filter(d=>d['NAMA AO']===a),n=ds.filter(d=>vFor(d).length).length,ns=ds.reduce((s,d)=>s+vFor(d).length,0),pct=Math.round(n/ds.length*100);return `<tr><td><strong>${esc(a)}</strong></td><td>${esc([...new Set(ds.map(d=>d['NAMA KANTOR']))].join(', '))}</td><td>${ds.length}</td><td>${rup(nSum(ds,'BAKI DEBET'))}</td><td>${n}/${ds.length}</td><td>${ns}</td><td style="min-width:125px"><div class="track"><span style="width:${pct}%"></span></div><small>${pct}%</small></td><td><button class="secondary" data-ao="${esc(a)}">Lihat Nasabah</button></td></tr>`}).join('')}</tbody></table></div>`;document.querySelectorAll('[data-ao]').forEach(b=>b.onclick=()=>{nav('nasabah');$('#ao').value=b.dataset.ao;$('#ao').dispatchEvent(new Event('input'))})}
      $('#aoQ').oninput=update;update();
    }

    function masterPage(){
      if(!requireAdmin()){nav('dashboard');return}
      title('Master Data Nasabah','Tambah, ubah, hapus dan perbarui data kredit tanpa menghapus riwayat kunjungan');
      $('#app').innerHTML=`<div class="masterNote"><strong>Mode penyimpanan besar (IndexedDB) aktif.</strong> Data disimpan offline pada browser komputer ini, bukan di server. Pastikan rutin membuat Backup JSON. Impor Excel/WPS (.xlsx) dapat menambah atau memperbarui rekening berdasarkan <b>NO REKENING</b>. Gunakan tombol Backup JSON secara berkala, terutama setelah menambah foto; data tidak disinkronkan antarperangkat. Jangan membersihkan data browser sebelum membuat backup.</div><section class="panel"><div class="masterTools"><button class="primary" id="addMaster">＋ Tambah Nasabah</button><button class="secondary" id="importMaster">↑ Impor Excel / WPS</button><button class="secondary" id="templateMaster">↓ Template Excel / WPS</button><button class="secondary" id="exportMaster">↓ Ekspor Master Excel / WPS</button><button class="secondary" id="resetMaster">Kembalikan Data Awal</button><input type="file" id="masterFile" accept=".xlsx,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" hidden></div><div id="masterForm" class="hidden"></div><div class="toolbar"><input id="masterSearch" placeholder="Cari nomor rekening, nama, CIF, AO, cabang..."><select id="masterBranch"><option value="">Seluruh cabang</option>${[...new Set(DATA.map(d=>d['NAMA KANTOR']||'').filter(Boolean))].sort().map(x=>`<option value="${esc(x)}">${esc(x)}</option>`).join('')}</select></div><div id="masterList"></div></section>`;
      $('#addMaster').onclick=()=>openMasterForm();
      $('#importMaster').onclick=()=>$('#masterFile').click();
      $('#masterFile').onchange=async e=>{let f=e.target.files[0];if(f)try{await importMasterXlsx(f)}catch(err){alert('Gagal impor: '+err.message)}e.target.value=''};
      $('#templateMaster').onclick=()=>downloadMasterXlsx([],true);
      $('#exportMaster').onclick=()=>downloadMasterXlsx(DATA,false);
      $('#resetMaster').onclick=async()=>{if(!confirm('Kembalikan seluruh master ke data Excel awal? Perubahan master yang tersimpan akan ditimpa. Riwayat kunjungan tidak dihapus. Buat backup terlebih dahulu.'))return;const previous=DATA;DATA=ORIGINAL_DATA.map(d=>({...d}));if(!await saveMaster()){DATA=previous;return}masterPage();toast('Master dikembalikan ke data awal')};
      $('#masterSearch').oninput=drawMasterList;$('#masterBranch').onchange=drawMasterList;drawMasterList();
    }

    function drawMasterList(){
      if(!requireAdmin())return;let root=$('#masterList');if(!root)return;
      let q=($('#masterSearch')?.value||'').toLowerCase(),b=$('#masterBranch')?.value||'';
      let ds=DATA.filter(d=>(!b||d['NAMA KANTOR']===b)&&(!q||['NO REKENING','NAMA NASABAH','CIF','NAMA AO','NAMA KANTOR'].some(k=>String(d[k]||'').toLowerCase().includes(q)))).slice().sort((a,b)=>(+b['BAKI DEBET']||0)-(+a['BAKI DEBET']||0));
      root.innerHTML=`<div class="masterCount">${ds.length} dari ${DATA.length} rekening · Baki debet ${rup(nSum(ds,'BAKI DEBET'))}</div><div class="scroll"><table><thead><tr><th>Nasabah / Rekening</th><th>Cabang</th><th>AO / Marketing</th><th>Baki Debet</th><th>Kolektibilitas</th><th>Kunjungan</th><th>Aksi</th></tr></thead><tbody>${ds.map(d=>`<tr><td><strong>${esc(d['NAMA NASABAH'])}</strong><span class="sub">${esc(d['NO REKENING'])}</span></td><td>${esc(d['NAMA KANTOR'])}</td><td>${esc(d['NAMA AO'])}</td><td class="money">${rup(d['BAKI DEBET'])}</td><td>${badge(d['KOLEKTIBILITAS'])}</td><td>${vFor(d).length}</td><td><button class="secondary mini" data-medit="${esc(id(d))}">Edit</button> <button class="secondary mini danger" data-mdelete="${esc(id(d))}">Hapus</button></td></tr>`).join('')}</tbody></table></div>`;
      root.querySelectorAll('[data-medit]').forEach(b=>b.onclick=()=>openMasterForm(b.dataset.medit));
      root.querySelectorAll('[data-mdelete]').forEach(b=>b.onclick=()=>deleteMaster(b.dataset.mdelete));
    }

    function openMasterForm(rek){
      if(!requireAdmin())return;let old=rek?DATA.find(d=>id(d)===rek):null;if(rek&&!old)return;let root=$('#masterForm');if(!root)return;
      root.classList.remove('hidden');
      root.innerHTML=`<h2>${old?'Edit Data Master':'Tambah Nasabah Baru'}</h2><p class="muted">Kolom nomor rekening digunakan sebagai ID permanen. Untuk rekening yang sudah tercatat, nomor rekening tidak dapat diubah agar riwayat tetap terkait.</p><form id="masterEdit" class="formgrid">${MASTER_FIELDS.map(k=>{let v=old?.[k]??'',type=NUMERIC_MASTER.includes(k)?'number':DATE_MASTER.includes(k)?'date':'text';let req=['NO REKENING','NAMA NASABAH'].includes(k)?' required':'';let readonly=old&&k==='NO REKENING'?' readonly':'';return `<label class="masterField">${esc(k)}${req?' *':''}<input name="${esc(k)}" type="${type}" ${type==='number'?'step="any" min="0"':''} value="${esc(v)}"${req}${readonly}></label>`}).join('')}<div class="formActions"><button class="primary" type="submit">Simpan Data Master</button><button type="button" class="secondary" id="cancelMaster">Batal</button></div></form>`;
      root.scrollIntoView({behavior:'smooth',block:'start'});
      $('#cancelMaster').onclick=()=>root.classList.add('hidden');
      $('#masterEdit').onsubmit=async e=>{e.preventDefault();try{let form=Object.fromEntries(new FormData(e.target).entries());let cleaned=cleanMaster({...old,...form});let next=DATA.filter(d=>!old||id(d)!==id(old)).concat(cleaned);validMaster(next);const previous=DATA;DATA=next;if(await saveMaster()){masterPage();toast('Data master berhasil disimpan')}else DATA=previous}catch(err){alert('Gagal menyimpan: '+err.message)}};
    }

    async function deleteMaster(rek){
      if(!requireAdmin())return;let old=DATA.find(d=>id(d)===rek);if(!old)return;let n=vFor(old).length;
      let message='Hapus rekening '+rek+' ('+old['NAMA NASABAH']+') dari master?'+(n?' Ada '+n+' catatan kunjungan yang tetap disimpan namun tidak tampil di profil sampai rekening ditambahkan kembali.':'');
      if(!confirm(message))return;const previous=DATA;DATA=DATA.filter(d=>id(d)!==rek);if(await saveMaster()){masterPage();toast('Rekening dihapus dari master')}else DATA=previous;
    }

    function masterXlsxExport(rows,template){
      const X='http://schemas.openxmlformats.org/spreadsheetml/2006/main';
      const P='http://schemas.openxmlformats.org/package/2006/relationships';
      const R='http://schemas.openxmlformats.org/officeDocument/2006/relationships';
      const C='http://schemas.openxmlformats.org/package/2006/content-types';
      const cols=template?MASTER_FIELDS:[...new Set([...MASTER_FIELDS,...DATA.flatMap(d=>Object.keys(d))])];
      const head='<row r="1" ht="35" customHeight="1">'+cols.map((k,i)=>`<c r="${xlsxCol(i)}1" t="inlineStr" s="1"><is><t>${xlsxXml(k)}</t></is></c>`).join('')+'</row>';
      const body=rows.map((d,ix)=>{
        const row=ix+2;return `<row r="${row}" ht="26" customHeight="1">`+cols.map((k,i)=>{
          const v=d[k];if(v===null||v===undefined||v==='')return '';
          if(NUMERIC_MASTER.includes(k)&&Number.isFinite(Number(v)))return `<c r="${xlsxCol(i)}${row}" s="3"><v>${Number(v)}</v></c>`;
          return `<c r="${xlsxCol(i)}${row}" t="inlineStr" s="2"><is><t xml:space="preserve">${xlsxXml(v)}</t></is></c>`;
        }).join('')+'</row>';
      }).join('');
      const end=xlsxCol(cols.length-1),lastRow=Math.max(1,rows.length+1);
      const widths='<cols>'+cols.map((k,i)=>`<col min="${i+1}" max="${i+1}" width="${k==='ALAMAT'?55:k==='NAMA NASABAH'||k==='NAMA AO'?34:k==='NO REKENING'?23:22}" customWidth="1"/>`).join('')+'</cols>';
      const sheet=`<?xml version="1.0" encoding="UTF-8"?><worksheet xmlns="${X}"><dimension ref="A1:${end}${lastRow}"/><sheetViews><sheetView showGridLines="0" workbookViewId="0"><pane ySplit="1" topLeftCell="A2" activePane="bottomLeft" state="frozen"/></sheetView></sheetViews>${widths}<sheetData>${head}${body}</sheetData><autoFilter ref="A1:${end}${lastRow}"/></worksheet>`;
      const styles=`<?xml version="1.0" encoding="UTF-8"?><styleSheet xmlns="${X}"><fonts count="3"><font><sz val="11"/><name val="Calibri"/></font><font><b/><color rgb="FFFFFFFF"/><sz val="11"/><name val="Calibri"/></font><font><color rgb="FF00804B"/><sz val="11"/><name val="Calibri"/></font></fonts><fills count="3"><fill><patternFill patternType="none"/></fill><fill><patternFill patternType="gray125"/></fill><fill><patternFill patternType="solid"><fgColor rgb="FF123C82"/></patternFill></fill></fills><borders count="1"><border><left/><right/><top/><bottom/><diagonal/></border></borders><cellStyleXfs count="1"><xf numFmtId="0" fontId="0" fillId="0" borderId="0"/></cellStyleXfs><cellXfs count="4"><xf numFmtId="0" fontId="0" fillId="0" borderId="0"/><xf numFmtId="0" fontId="1" fillId="2" borderId="0" applyAlignment="1"><alignment wrapText="1" vertical="center"/></xf><xf numFmtId="0" fontId="2" fillId="0" borderId="0" applyAlignment="1"><alignment wrapText="1" vertical="center"/></xf><xf numFmtId="3" fontId="2" fillId="0" borderId="0"/></cellXfs><cellStyles count="1"><cellStyle name="Normal" xfId="0" builtinId="0"/></cellStyles></styleSheet>`;
      const files=[
        ['[Content_Types].xml',`<?xml version="1.0"?><Types xmlns="${C}"><Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml"/><Default Extension="xml" ContentType="application/xml"/><Override PartName="/xl/workbook.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet.main+xml"/><Override PartName="/xl/styles.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.styles+xml"/><Override PartName="/xl/worksheets/sheet1.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.worksheet+xml"/></Types>`],
        ['_rels/.rels',`<?xml version="1.0"?><Relationships xmlns="${P}"><Relationship Id="rId1" Type="${R}/officeDocument" Target="xl/workbook.xml"/></Relationships>`],
        ['xl/workbook.xml',`<?xml version="1.0"?><workbook xmlns="${X}" xmlns:r="${R}"><sheets><sheet name="Master Nasabah" sheetId="1" r:id="rId1"/></sheets></workbook>`],
        ['xl/_rels/workbook.xml.rels',`<?xml version="1.0"?><Relationships xmlns="${P}"><Relationship Id="rId1" Type="${R}/worksheet" Target="worksheets/sheet1.xml"/><Relationship Id="rId2" Type="${R}/styles" Target="styles.xml"/></Relationships>`],
        ['xl/styles.xml',styles],['xl/worksheets/sheet1.xml',sheet]
      ];
      return xlsxZip(files);
    }
    function downloadMasterXlsx(rows,template){if(!requireAdmin())return;try{fileDownload(template?'template_master_nasabah.xlsx':'master_nasabah.xlsx',masterXlsxExport(rows,template),'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');toast(template?'Template Excel/WPS terunduh':'Master Excel/WPS terunduh')}catch(e){alert('Gagal ekspor Excel: '+e.message)}}

    async function masterReadZip(buf){
      const bytes=new Uint8Array(buf),v=new DataView(buf);let eocd=-1;
      for(let i=bytes.length-22;i>=Math.max(0,bytes.length-65557);i--)if(v.getUint32(i,true)===0x06054b50){eocd=i;break}
      if(eocd<0)throw Error('Bukan arsip XLSX valid');
      const n=v.getUint16(eocd+10,true),offset=v.getUint32(eocd+16,true),text=new TextDecoder(),index=new Map();let p=offset;
      if(n>30000)throw Error('Jumlah komponen XLSX tidak wajar.');
      for(let i=0;i<n;i++){
        if(v.getUint32(p,true)!==0x02014b50)throw Error('Direktori XLSX rusak');
        const method=v.getUint16(p+10,true),compressed=v.getUint32(p+20,true),uncompressed=v.getUint32(p+24,true),len=v.getUint16(p+28,true),extra=v.getUint16(p+30,true),comment=v.getUint16(p+32,true),local=v.getUint32(p+42,true);
        const name=text.decode(bytes.subarray(p+46,p+46+len));p+=46+len+extra+comment;
        if(/^(xl\/(worksheets\/[^/]+\.xml|sharedStrings\.xml|workbook\.xml|_rels\/workbook\.xml\.rels))$/.test(name))index.set(name,{method,compressed,uncompressed,local});
      }
      return {has:name=>index.has(name),async get(name){
        const ent=index.get(name);if(!ent)return null;
        if(ent.uncompressed>350*1024*1024)throw Error('Sheet yang dipilih melebihi 350 MB setelah dibuka; gunakan file lebih sederhana.');
        const pos=ent.local;if(v.getUint32(pos,true)!==0x04034b50)throw Error('Entry ZIP rusak');
        const begin=pos+30+v.getUint16(pos+26,true)+v.getUint16(pos+28,true);
        let b=bytes.subarray(begin,begin+ent.compressed);
        if(ent.method===8){if(typeof DecompressionStream==='undefined')throw Error('Gunakan Chrome/Edge versi terbaru untuk membuka XLSX.');const stream=new Blob([b]).stream().pipeThrough(new DecompressionStream('deflate-raw'));b=new Uint8Array(await new Response(stream).arrayBuffer())}
        else if(ent.method!==0)throw Error('Kompresi XLSX tidak didukung');
        if(b.length!==ent.uncompressed)throw Error('Isi XLSX tidak lengkap');
        return text.decode(b);
      }};
    }
    function masterParseXml(raw){const doc=new DOMParser().parseFromString(raw,'application/xml');if(doc.querySelector('parsererror'))throw Error('Struktur XML di XLSX tidak valid');return doc}
    function masterColIndex(ref){let c=0;for(let i=0;i<ref.length&&/[A-Z]/.test(ref[i]);i++)c=c*26+ref.charCodeAt(i)-64;return c-1}
    function masterXlsxRows(xml,strings){
      const doc=masterParseXml(xml),rows=[];
      for(const row of Array.from(doc.getElementsByTagNameNS('*','row'))){let values=[];
        for(const c of Array.from(row.getElementsByTagNameNS('*','c'))){let index=masterColIndex(c.getAttribute('r')||'');if(index<0||index>500)continue;
          let type=c.getAttribute('t'),node=c.getElementsByTagNameNS('*','v')[0];let val='';
          if(type==='inlineStr'){let t=Array.from(c.getElementsByTagNameNS('*','t'));val=t.map(x=>x.textContent).join('');}
          else if(node){val=node.textContent||'';if(type==='s')val=strings[Number(val)]??'';
          else if(type==='b')val=val==='1'?'TRUE':'FALSE';}
          if(c.getElementsByTagNameNS('*','f').length&&!node)throw Error('Formula Excel belum dihitung. Simpan ulang file di Excel/WPS terlebih dahulu.');
          values[index]=val;
        }
        if(values.some(x=>x!==undefined&&String(x).trim()!==''))rows.push(values);
      }
      return rows;
    }
    async function importMasterXlsx(file){
      if(!requireAdmin())return;
      if(!/\.xlsx$/i.test(file.name))throw Error('Gunakan file .xlsx dari Microsoft Excel atau WPS. Format .xls belum didukung; simpan sebagai Excel Workbook (.xlsx).');
      const zip=await masterReadZip(await file.arrayBuffer());
      const shared=await zip.get('xl/sharedStrings.xml');let strings=[];
      if(shared){const doc=masterParseXml(shared);strings=Array.from(doc.getElementsByTagNameNS('*','si')).map(si=>Array.from(si.getElementsByTagNameNS('*','t')).map(t=>t.textContent).join(''));}
      let sheetPath='xl/worksheets/sheet1.xml';
      const workbook=await zip.get('xl/workbook.xml');const relXml=await zip.get('xl/_rels/workbook.xml.rels');
      if(workbook&&relXml){const wb=masterParseXml(workbook),rels=masterParseXml(relXml),first=Array.from(wb.getElementsByTagNameNS('*','sheet')).find(x=>/master.?nasabah/i.test(x.getAttribute('name')||''))||wb.getElementsByTagNameNS('*','sheet')[0];
        const rid=first?.getAttribute('r:id')||first?.getAttributeNS('http://schemas.openxmlformats.org/officeDocument/2006/relationships','id');
        const relation=Array.from(rels.getElementsByTagNameNS('*','Relationship')).find(x=>x.getAttribute('Id')===rid);
        if(relation){let target=relation.getAttribute('Target')||'';sheetPath=target.startsWith('/')?target.slice(1):'xl/'+target.replace(/^\.\//,'');sheetPath=sheetPath.replace(/\\/g,'/').replace(/\/\.\//g,'/');}
      }
      const sheet=await zip.get(sheetPath)||await zip.get('xl/worksheets/sheet1.xml');if(!sheet)throw Error('Worksheet pertama tidak ditemukan.');
      let rows=masterXlsxRows(sheet,strings);
      if(rows.length<2)throw Error('File Excel tidak memiliki baris data.');
      let header=rows.shift().map(x=>String(x??'').trim().toUpperCase());
      if(!header.includes('NO REKENING')||!header.includes('NAMA NASABAH'))throw Error('Baris pertama harus memuat kolom NO REKENING dan NAMA NASABAH. Gunakan Template Excel/WPS.');
      let incoming=[];
      for(const r of rows){let o={};header.forEach((k,i)=>{if(k&&r[i]!==undefined)o[k]=r[i]});if(!String(o['NO REKENING']||'').trim())continue;incoming.push(cleanMaster(o))}
      if(!incoming.length)throw Error('Tidak ada nomor rekening yang dapat diimpor.');validMaster(incoming);
      let m=new Map(DATA.map(d=>[id(d),d])),updated=0,added=0;
      for(const o of incoming){let key=id(o),old=m.get(key);if(old){updated++;let patch={...old};for(const [k,v] of Object.entries(o))if(v!==''&&v!==null)patch[k]=v;m.set(key,patch)}else{added++;m.set(key,o)}}
      let next=[...m.values()];validMaster(next);
      if(!confirm(`Ditemukan ${rows.length} baris data; ${incoming.length} memiliki nomor rekening.\nBaris tanpa nomor rekening dilewati (bukan karena batas kapasitas).\n\nImpor ${incoming.length} rekening dari Excel/WPS:\n${updated} diperbarui, ${added} ditambahkan.\nRekening lain tidak dihapus dan riwayat kunjungan tetap tersimpan.\n\nLanjutkan?`))return;
      let previous=DATA;DATA=next;if(!await saveMaster()){DATA=previous;return}masterPage();toast(`${updated} diperbarui, ${added} ditambahkan melalui Excel/WPS`);
    }

    function render(){if(page==='master')selected=null;if(selected){renderDetail();return}({dashboard,nasabah,kunjungan:visitPage,marketing,master:masterPage})[page]()}

    function xlsxXml(v){return String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])).replace(/[\x00-\x08\x0b\x0c\x0e-\x1f]/g,' ')}
    function xlsxCol(n){let s='';for(n++;n;n=Math.floor((n-1)/26))s=String.fromCharCode(65+(n-1)%26)+s;return s}
    const XLSX_HEADERS=[['tanggal','Tanggal Kunjungan'],['nama','Nama Nasabah'],['rek','No. Rekening'],['cabang','Cabang'],['ao','AO Rekening'],['petugas','Petugas Kunjungan'],['metode','Metode'],['status','Status Kunjungan'],['nominal','Komitmen (Rp)'],['janji','Tanggal Janji'],['hasil','Hasil Kunjungan'],['kondisi','Kondisi Usaha / Aset'],['kendala','Kendala'],['tindak','Tindak Lanjut'],['follow','Tanggal Tindak Lanjut'],['catatan','Catatan Tambahan'],['created','Waktu Input'],['photos','Jumlah Foto']];
    function xlsxBytesBase64(uri){const m=/^data:image\/(jpeg|jpg|png|webp);base64,([A-Za-z0-9+/=]+)$/i.exec(uri||'');if(!m)return null;const str=atob(m[2]);const out=new Uint8Array(str.length);for(let i=0;i<str.length;i++)out[i]=str.charCodeAt(i);return {bytes:out,ext:m[1].toLowerCase()==='jpg'?'jpeg':m[1].toLowerCase()}}
    function xlsxZip(entries){const encoder=new TextEncoder(),parts=[],central=[];let pos=0;const table=(()=>{let t=[];for(let n=0;n<256;n++){let c=n;for(let j=0;j<8;j++)c=c&1?0xedb88320^(c>>>1):c>>>1;t[n]=c>>>0}return t})();function crc32(bytes){let c=0xffffffff;for(let i=0;i<bytes.length;i++)c=table[(c^bytes[i])&255]^(c>>>8);return(c^0xffffffff)>>>0}function put16(view,off,v){view.setUint16(off,v,true)}function put32(view,off,v){view.setUint32(off,v>>>0,true)}for(const [name,content] of entries){let nm=encoder.encode(name),data=typeof content==='string'?encoder.encode(content):content,crc=crc32(data);let local=new Uint8Array(30+nm.length),v=new DataView(local.buffer);put32(v,0,0x04034b50);put16(v,4,20);put16(v,6,0x0800);put16(v,8,0);put32(v,14,crc);put32(v,18,data.length);put32(v,22,data.length);put16(v,26,nm.length);local.set(nm,30);parts.push(local,data);let cd=new Uint8Array(46+nm.length),cv=new DataView(cd.buffer);put32(cv,0,0x02014b50);put16(cv,4,20);put16(cv,6,20);put16(cv,8,0x0800);put32(cv,16,crc);put32(cv,20,data.length);put32(cv,24,data.length);put16(cv,28,nm.length);put32(cv,42,pos);cd.set(nm,46);central.push(cd);pos+=local.length+data.length}let cdSize=central.reduce((a,b)=>a+b.length,0),end=new Uint8Array(22),ev=new DataView(end.buffer);put32(ev,0,0x06054b50);put16(ev,8,central.length);put16(ev,10,central.length);put32(ev,12,cdSize);put32(ev,16,pos);let all=[...parts,...central,end],total=pos+cdSize+end.length,out=new Uint8Array(total),offset=0;for(const item of all){out.set(item,offset);offset+=item.length}return out}
    function buildVisitXlsx(records){
      const X='http://schemas.openxmlformats.org/spreadsheetml/2006/main';
      const P='http://schemas.openxmlformats.org/package/2006/relationships';
      const R='http://schemas.openxmlformats.org/officeDocument/2006/relationships';
      const C='http://schemas.openxmlformats.org/package/2006/content-types';
      let files=[],anchors=[],media=[],rids=[],imageId=0,imagesMissing=0;
      let headers=[...XLSX_HEADERS.map(x=>x[1]),'Foto Kunjungan 1','Foto Kunjungan 2','Foto Kunjungan 3'];
      let hdr='<row r="1" ht="33" customHeight="1">'+headers.map((v,i)=>`<c r="${xlsxCol(i)}1" t="inlineStr" s="1"><is><t>${xlsxXml(v)}</t></is></c>`).join('')+'</row>';
      let dataRows=records.map((v,ix)=>{let row=ix+2,photos=Array.isArray(v.photos)?v.photos.slice(0,3):[],hasPhoto=photos.some(p=>p&&p.data);let content=XLSX_HEADERS.map(([key],i)=>{let val=key==='photos'?photos.filter(p=>p&&p.data).length:v[key];if(key==='nominal'&&val!==''&&val!=null&&Number.isFinite(Number(val)))return `<c r="${xlsxCol(i)}${row}" s="3"><v>${Number(val)}</v></c>`;return `<c r="${xlsxCol(i)}${row}" t="inlineStr" s="2"><is><t xml:space="preserve">${xlsxXml(val)}</t></is></c>`}).join('');
      photos.forEach((photo,j)=>{let parsed=xlsxBytesBase64(photo?.data);if(!parsed){if(photo?.data)imagesMissing++;return}imageId++;let ext=parsed.ext;if(ext==='webp'){imagesMissing++;imageId--;return}let name=`image${imageId}.${ext==='jpeg'?'jpg':'png'}`;media.push([`xl/media/${name}`,parsed.bytes]);rids.push(`<Relationship Id="rId${imageId}" Type="${R}/image" Target="../media/${name}"/>`);let col=XLSX_HEADERS.length+j;let anchor=`<xdr:oneCellAnchor><xdr:from><xdr:col>${col}</xdr:col><xdr:colOff>38100</xdr:colOff><xdr:row>${row-1}</xdr:row><xdr:rowOff>38100</xdr:rowOff></xdr:from><xdr:ext cx="1181100" cy="952500"/><xdr:pic><xdr:nvPicPr><xdr:cNvPr id="${imageId}" name="Foto Kunjungan ${imageId}"/><xdr:cNvPicPr><a:picLocks noChangeAspect="1"/></xdr:cNvPicPr></xdr:nvPicPr><xdr:blipFill><a:blip r:embed="rId${imageId}"/><a:stretch><a:fillRect/></a:stretch></xdr:blipFill><xdr:spPr><a:xfrm><a:off x="0" y="0"/><a:ext cx="1181100" cy="952500"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></xdr:spPr></xdr:pic><xdr:clientData/></xdr:oneCellAnchor>`;anchors.push(anchor)});
      return `<row r="${row}" ht="${hasPhoto?'83':'54'}" customHeight="1">${content}</row>`});
      const maxRow=records.length+1,cols='<cols>'+headers.map((_,i)=>`<col min="${i+1}" max="${i+1}" width="${i===1?29:i===10||i===13?42:i>=18?21:i===2?20:i===8?22:19}" customWidth="1"/>`).join('')+'</cols>';
      const sheet=`<?xml version="1.0" encoding="UTF-8" standalone="yes"?><worksheet xmlns="${X}" xmlns:r="${R}"><dimension ref="A1:U${maxRow}"/><sheetViews><sheetView showGridLines="0" workbookViewId="0"><pane ySplit="1" topLeftCell="A2" activePane="bottomLeft" state="frozen"/></sheetView></sheetViews><sheetFormatPr defaultRowHeight="15"/>${cols}<sheetData>${hdr}${dataRows.join('')}</sheetData><autoFilter ref="A1:U${maxRow}"/><pageMargins left="0.3" right="0.3" top="0.5" bottom="0.5" header="0.2" footer="0.2"/>${imageId?'<drawing r:id="rId1"/>':''}</worksheet>`;
      const styles=`<?xml version="1.0" encoding="UTF-8" standalone="yes"?><styleSheet xmlns="${X}"><fonts count="3"><font><sz val="11"/><name val="Calibri"/></font><font><b/><color rgb="FFFFFFFF"/><sz val="11"/><name val="Calibri"/></font><font><color rgb="FF176B4A"/><sz val="11"/><name val="Calibri"/></font></fonts><fills count="3"><fill><patternFill patternType="none"/></fill><fill><patternFill patternType="gray125"/></fill><fill><patternFill patternType="solid"><fgColor rgb="FF123C82"/><bgColor indexed="64"/></patternFill></fill></fills><borders count="1"><border><left/><right/><top/><bottom/><diagonal/></border></borders><cellStyleXfs count="1"><xf numFmtId="0" fontId="0" fillId="0" borderId="0"/></cellStyleXfs><cellXfs count="4"><xf numFmtId="0" fontId="0" fillId="0" borderId="0" xfId="0"/><xf numFmtId="0" fontId="1" fillId="2" borderId="0" xfId="0" applyAlignment="1"><alignment wrapText="1" vertical="center"/></xf><xf numFmtId="0" fontId="2" fillId="0" borderId="0" xfId="0" applyAlignment="1"><alignment wrapText="1" vertical="center"/></xf><xf numFmtId="3" fontId="2" fillId="0" borderId="0" xfId="0"/></cellXfs><cellStyles count="1"><cellStyle name="Normal" xfId="0" builtinId="0"/></cellStyles></styleSheet>`;
      let types=`<?xml version="1.0" encoding="UTF-8" standalone="yes"?><Types xmlns="${C}"><Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml"/><Default Extension="xml" ContentType="application/xml"/><Default Extension="jpg" ContentType="image/jpeg"/><Default Extension="png" ContentType="image/png"/><Override PartName="/xl/workbook.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet.main+xml"/><Override PartName="/xl/styles.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.styles+xml"/><Override PartName="/xl/worksheets/sheet1.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.worksheet+xml"/>${imageId?'<Override PartName="/xl/drawings/drawing1.xml" ContentType="application/vnd.openxmlformats-officedocument.drawing+xml"/>':''}</Types>`;
      files.push(['[Content_Types].xml',types],['_rels/.rels',`<?xml version="1.0" encoding="UTF-8"?><Relationships xmlns="${P}"><Relationship Id="rId1" Type="${R}/officeDocument" Target="xl/workbook.xml"/></Relationships>`],['xl/workbook.xml',`<?xml version="1.0" encoding="UTF-8"?><workbook xmlns="${X}" xmlns:r="${R}"><sheets><sheet name="Laporan Kunjungan" sheetId="1" r:id="rId1"/></sheets></workbook>`],['xl/_rels/workbook.xml.rels',`<?xml version="1.0" encoding="UTF-8"?><Relationships xmlns="${P}"><Relationship Id="rId1" Type="${R}/worksheet" Target="worksheets/sheet1.xml"/><Relationship Id="rId2" Type="${R}/styles" Target="styles.xml"/></Relationships>`],['xl/styles.xml',styles],['xl/worksheets/sheet1.xml',sheet]);
      if(imageId){files.push(['xl/worksheets/_rels/sheet1.xml.rels',`<?xml version="1.0" encoding="UTF-8"?><Relationships xmlns="${P}"><Relationship Id="rId1" Type="${R}/drawing" Target="../drawings/drawing1.xml"/></Relationships>`],['xl/drawings/drawing1.xml',`<?xml version="1.0"?><xdr:wsDr xmlns:xdr="http://schemas.openxmlformats.org/drawingml/2006/spreadsheetDrawing" xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main" xmlns:r="${R}">${anchors.join('')}</xdr:wsDr>`],['xl/drawings/_rels/drawing1.xml.rels',`<?xml version="1.0" encoding="UTF-8"?><Relationships xmlns="${P}">${rids.join('')}</Relationships>`]);files.push(...media)}
      return {bytes:xlsxZip(files),photos:imageId,missing:imagesMissing};
    }
    function exportVisitsWithPhotos(){try{let records=visits.slice().sort((a,b)=>String(b.tanggal||'').localeCompare(String(a.tanggal||'')));let output=buildVisitXlsx(records);fileDownload('laporan_kunjungan_dengan_foto.xlsx',output.bytes,'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');toast(`${records.length} kunjungan dan ${output.photos} foto diekspor dalam 1 Excel`);if(output.missing)alert(output.missing+' foto dengan format tidak didukung tidak berhasil diekspor. Gunakan JPG atau PNG.')}catch(e){console.error(e);alert('Ekspor Excel gagal: '+e.message)}}

    $('#exportCsv').onclick=exportVisitsWithPhotos;
    $('#backupBtn').onclick=()=>{if(!requireAdmin())return;fileDownload('backup_kunjungan_nasabah.json',JSON.stringify({version:2,exported:new Date().toISOString(),master:DATA,visits},null,2),'application/json')};
    $('#restoreBtn').onclick=()=>{if(!requireAdmin())return;$('#restoreFile').click()};
    $('#restoreFile').onchange=async e=>{if(!requireAdmin()){e.target.value='';return}let f=e.target.files[0];if(!f)return;try{let data=JSON.parse(await f.text());if(!Array.isArray(data.visits)||!data.visits.every(v=>v&&typeof v.rek==='string'&&typeof v.tanggal==='string'&&typeof v.hasil==='string'))throw Error('Format catatan tidak valid');if(!confirm('Impor '+data.visits.length+' catatan'+(Array.isArray(data.master)?' dan mengganti master nasabah':'')+'? Data dengan ID sama akan diperbarui.'))return;let m=new Map(visits.map(v=>[v.uid,v]));data.visits.forEach(v=>m.set(v.uid||v.rek+'|'+v.tanggal+'|'+v.petugas,v));const nextVisits=[...m.values()];let nextMaster=null;if(Array.isArray(data.master)){nextMaster=data.master.map(cleanMaster);validMaster(nextMaster)}const priorVisits=visits,priorMaster=DATA;visits=nextVisits;if(nextMaster)DATA=nextMaster;try{await idbPutMany(nextMaster?{master:DATA,visits}:{visits})}catch(err){visits=priorVisits;DATA=priorMaster;throw err}selected=null;render();toast('Backup berhasil diimpor')}catch(err){alert('Gagal mengimpor: '+err.message)}e.target.value=''};

    initOfflineDB();
  </script>
</body>
</html>
```[cite: 1]
