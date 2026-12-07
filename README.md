<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Form Lembar Kunjungan Nasabah &amp; Monitoring Marketing — PT. BPR BKK JATENG (Perseroda)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            bkk: {
              navy: '#0B2C5D',
              navyDark: '#071D3E',
              blue: '#144B96',
              emerald: '#0F766E',
              emeraldLight: '#14B8A6',
              gold: '#D97706',
              goldLight: '#F59E0B',
              cream: '#FFFBEB',
            },
          },
        },
      },
    };
  </script>
  <style>
    /* Efek coret salah satu pada Kondisi Agunan */
    .strike-active {
      text-decoration: line-through;
      text-decoration-thickness: 2.5px;
      text-decoration-color: #DC2626;
      color: #9CA3AF;
      opacity: 0.75;
    }

    /* Custom scrollbar halus */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #F1F5F9;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }

    /* Format cetak A4 yang rapi & bersih */
    @media print {
      @page {
        size: A4 portrait;
        margin: 10mm 12mm;
      }
      body {
        background: #FFFFFF !important;
        color: #000000 !important;
        font-size: 10pt !important;
        line-height: 1.35 !important;
      }
      .no-print {
        display: none !important;
      }
      .print-container {
        width: 100% !important;
        max-width: 100% !important;
        margin: 0 !important;
        padding: 0 !important;
        box-shadow: none !important;
        border: none !important;
      }
      .print-break-inside-avoid {
        break-inside: avoid;
        page-break-inside: avoid;
      }
      input, textarea, select {
        border: none !important;
        background: transparent !important;
        box-shadow: none !important;
        padding-left: 0 !important;
        padding-right: 0 !important;
      }
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-800 font-sans antialiased min-h-screen flex flex-col">

  <!-- Toast Notifikasi -->
  <div id="toastContainer" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 no-print" aria-live="polite"></div>

  <!-- Input File Tersembunyi untuk Import Excel (.xlsx, .xls, .csv) -->
  <input id="importExcelInput" type="file" accept=".xlsx,.xls,.csv,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet,application/vnd.ms-excel,text/csv" class="hidden" />

  <!-- Modal Pratinjau & Konfirmasi Import Excel -->
  <div id="excelPreviewModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/65 backdrop-blur-xs p-4 no-print">
    <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 max-w-5xl w-full max-h-[92vh] flex flex-col overflow-hidden">
      <div class="px-6 py-4 bg-gradient-to-r from-bkk-navy via-bkk-blue to-bkk-emerald text-white flex items-center justify-between gap-3">
        <div>
          <span class="text-[11px] uppercase tracking-wider font-bold text-amber-300">SheetJS • Pratinjau Import Excel / CSV</span>
          <h3 id="excelModalTitle" class="text-lg font-bold">Pratinjau Data Nasabah &amp; Pinjaman</h3>
          <p id="excelModalSubtitle" class="text-xs text-blue-100 mt-0.5">Periksa pencocokan data (Baru vs Update Eksisting) sebelum diterapkan.</p>
        </div>
        <button id="closeExcelModalBtn" type="button" class="p-2 rounded-xl bg-white/10 hover:bg-white/20 text-white transition cursor-pointer" aria-label="Tutup modal pratinjau Excel">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Ringkasan Statistik Baris Excel -->
      <div class="px-6 py-3 bg-slate-50 border-b border-slate-200 flex flex-wrap items-center justify-between gap-3 text-xs">
        <div class="flex flex-wrap items-center gap-2">
          <span id="excelSummaryTotal" class="px-3 py-1 rounded-full font-bold bg-slate-200 text-slate-800">0 Baris Terbaca</span>
          <span id="excelSummaryNew" class="px-3 py-1 rounded-full font-bold bg-emerald-100 text-emerald-800">0 Nasabah Baru</span>
          <span id="excelSummaryUpdate" class="px-3 py-1 rounded-full font-bold bg-amber-100 text-amber-900">0 Update Eksisting</span>
        </div>
        <div class="flex items-center gap-2">
          <label for="excelApplyModeSelect" class="font-bold text-slate-700">Mode Penerapan:</label>
          <select id="excelApplyModeSelect" class="rounded-xl border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-800 focus:border-bkk-emerald outline-none">
            <option value="UPSERT_ALL">Update &amp; Tambah Semua ke Riwayat/Master</option>
            <option value="UPSERT_AND_LOAD_FIRST">Update &amp; Tambah + Tampilkan Baris Pertama ke Form</option>
            <option value="LOAD_SELECTED_ONLY">Hanya Tampilkan / Muat Baris Terpilih ke Form</option>
          </select>
        </div>
      </div>

      <!-- Tabel Pratinjau Baris Excel -->
      <div class="p-4 sm:p-6 overflow-y-auto flex-1">
        <div class="overflow-x-auto rounded-xl border border-slate-200">
          <table class="w-full text-left border-collapse text-xs">
            <thead>
              <tr class="bg-slate-100 text-slate-700 uppercase text-[11px] tracking-wider border-b border-slate-200">
                <th class="px-3 py-2.5 font-bold">Aksi</th>
                <th class="px-3 py-2.5 font-bold">Status Data</th>
                <th class="px-3 py-2.5 font-bold">Nama Nasabah</th>
                <th class="px-3 py-2.5 font-bold">No. Rekening / HP</th>
                <th class="px-3 py-2.5 font-bold">Produk &amp; Realisasi</th>
                <th class="px-3 py-2.5 font-bold text-right">Plafond / Baki Debet</th>
                <th class="px-3 py-2.5 font-bold text-right">Tunggakan (P/B)</th>
                <th class="px-3 py-2.5 font-bold">Petugas / Lokasi</th>
              </tr>
            </thead>
            <tbody id="excelPreviewTableBody" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>

      <!-- Footer Modal Pratinjau Excel -->
      <div class="px-6 py-3.5 bg-slate-50 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2">
        <p class="text-[11px] text-slate-500">
          Pencocokan otomatis berdasarkan <strong>No. Rekening</strong> atau <strong>Nama Nasabah</strong>. Klik <em>Muat ke Form</em> untuk langsung mengisi form.
        </p>
        <div class="flex items-center gap-2">
          <button id="cancelExcelImportBtn" type="button" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-200 hover:bg-slate-300 text-slate-800 transition cursor-pointer">
            Batal
          </button>
          <button id="applyExcelImportBtn" type="button" class="px-5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-bkk-emerald hover:bg-teal-800 text-white shadow-sm transition cursor-pointer">
            Terapkan Data Excel
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Modal Konfirmasi -->
  <div id="confirmModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4 no-print">
    <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 max-w-md w-full p-6">
      <div class="flex items-start gap-3.5">
        <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m9-.75a9 9 0 11-18 0 9 9 0 0118 0zm-9 3.75h.008v.008H12v-.008z" />
          </svg>
        </div>
        <div class="flex-1">
          <h3 id="confirmTitle" class="text-base font-bold text-slate-900">Konfirmasi Tindakan</h3>
          <p id="confirmMessage" class="mt-1 text-sm text-slate-600">Apakah Anda yakin ingin melanjutkan tindakan ini?</p>
        </div>
      </div>
      <div class="mt-6 flex items-center justify-end gap-2.5">
        <button id="confirmCancelBtn" type="button" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition cursor-pointer">
          Batal
        </button>
        <button id="confirmOkBtn" type="button" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-bkk-navy hover:bg-bkk-navyDark transition cursor-pointer shadow-sm">
          Ya, Lanjutkan
        </button>
      </div>
    </div>
  </div>

  <!-- Modal Detail Riwayat Kunjungan -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4 no-print">
    <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 max-w-3xl w-full max-h-[90vh] flex flex-col overflow-hidden">
      <div class="px-6 py-4 bg-gradient-to-r from-bkk-navy via-bkk-blue to-bkk-emerald text-white flex items-center justify-between">
        <div>
          <span class="text-[11px] uppercase tracking-wider font-semibold text-amber-300">Detail Arsip Kunjungan</span>
          <h3 id="detailModalTitle" class="text-lg font-bold">Lembar Kunjungan Nasabah</h3>
        </div>
        <button id="closeDetailModalBtn" type="button" class="p-2 rounded-xl bg-white/10 hover:bg-white/20 text-white transition cursor-pointer" aria-label="Tutup modal">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div id="detailModalBody" class="p-6 overflow-y-auto space-y-5 text-sm"></div>
      <div class="px-6 py-3.5 bg-slate-50 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2">
        <div class="flex flex-wrap items-center gap-2">
          <button id="detailWaBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-emerald-600 hover:bg-emerald-700 text-white transition cursor-pointer">
            Kirim WA
          </button>
          <button id="detailCopyWaBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-200 hover:bg-slate-300 text-slate-800 transition cursor-pointer">
            Salin Teks
          </button>
        </div>
        <div class="flex items-center gap-2">
          <button id="detailLoadFormBtn" type="button" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-bkk-navy hover:bg-bkk-navyDark text-white transition cursor-pointer">
            Muat / Edit
          </button>
          <button id="detailPrintBtn" type="button" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-amber-600 hover:bg-amber-700 text-white transition cursor-pointer">
            Cetak Lembar
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Top Navigation Bar -->
  <header class="bg-gradient-to-r from-bkk-navy via-bkk-blue to-bkk-emerald text-white shadow-lg border-b-4 border-bkk-goldLight no-print sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
        <div class="flex items-center gap-3.5">
          <div class="w-11 h-11 rounded-2xl bg-white/15 border border-amber-300/50 flex items-center justify-center shadow-inner shrink-0">
            <svg class="w-6 h-6 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 21h18M4 10h16M6 10v11M10 10v11M14 10v11M18 10v11M12 3L3 8h18l-9-5z" />
            </svg>
          </div>
          <div>
            <div class="flex flex-wrap items-center gap-2">
              <span class="text-xs sm:text-sm font-extrabold tracking-wide text-amber-300 uppercase">PT. BPR BKK JATENG (Perseroda)</span>
              <span class="text-[11px] px-2 py-0.5 rounded-full bg-white/15 text-emerald-100 font-medium">Kunjungan &amp; Marketing</span>
            </div>
            <h1 class="text-base sm:text-xl font-bold tracking-tight text-white">
              Form Lembar Kunjungan Nasabah &amp; Monitoring Marketing
            </h1>
          </div>
        </div>

        <nav class="flex flex-wrap items-center gap-2" aria-label="Navigasi Utama">
          <button id="tabFormBtn" type="button" class="nav-tab inline-flex items-center gap-2 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-amber-400 text-slate-950 shadow-sm transition cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
            </svg>
            Form Kunjungan
          </button>
          <button id="tabHistoryBtn" type="button" class="nav-tab inline-flex items-center gap-2 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-white/10 hover:bg-white/20 text-white transition cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
            </svg>
            Riwayat &amp; Rekap
            <span id="historyCountBadge" class="ml-0.5 px-2 py-0.5 text-[11px] font-bold rounded-full bg-bkk-navy text-amber-300">0</span>
          </button>
          <button id="quickPrintBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-emerald-600 hover:bg-emerald-500 text-white shadow-sm transition cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
            </svg>
            Cetak Form
          </button>
        </nav>
      </div>
    </div>
  </header>

  <!-- Ringkasan Statistik Cepat (KPI Bar) -->
  <section class="max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 pt-5 no-print">
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
      <div class="bg-white rounded-2xl p-4 border border-slate-200/80 shadow-xs flex items-center justify-between">
        <div>
          <p class="text-[11px] font-semibold uppercase tracking-wider text-slate-500">Total Kunjungan</p>
          <p id="kpiTotalVisits" class="text-xl sm:text-2xl font-extrabold text-bkk-navy mt-0.5">0</p>
          <p class="text-xs text-slate-500 mt-0.5">Tersimpan di perangkat</p>
        </div>
        <div class="w-10 h-10 rounded-xl bg-blue-50 text-bkk-blue flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
        </div>
      </div>

      <div class="bg-white rounded-2xl p-4 border border-slate-200/80 shadow-xs flex items-center justify-between">
        <div>
          <p class="text-[11px] font-semibold uppercase tracking-wider text-slate-500">Kunjungan Marketing</p>
          <p id="kpiMarketingVisits" class="text-xl sm:text-2xl font-extrabold text-bkk-emerald mt-0.5">0</p>
          <p class="text-xs text-slate-500 mt-0.5">Akuisisi / Promo / Cross-Sell</p>
        </div>
        <div class="w-10 h-10 rounded-xl bg-teal-50 text-bkk-emerald flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
          </svg>
        </div>
      </div>

      <div class="bg-white rounded-2xl p-4 border border-slate-200/80 shadow-xs flex items-center justify-between">
        <div>
          <p class="text-[11px] font-semibold uppercase tracking-wider text-slate-500">Potensi / Penawaran</p>
          <p id="kpiPotentialNominal" class="text-base sm:text-xl font-extrabold text-amber-700 mt-0.5">Rp 0</p>
          <p class="text-xs text-slate-500 mt-0.5">Akumulasi prospek &amp; produk</p>
        </div>
        <div class="w-10 h-10 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </div>
      </div>

      <div class="bg-white rounded-2xl p-4 border border-slate-200/80 shadow-xs flex items-center justify-between">
        <div>
          <p class="text-[11px] font-semibold uppercase tracking-wider text-slate-500">Follow Up / Closing</p>
          <p id="kpiFollowUpClosing" class="text-xl sm:text-2xl font-extrabold text-slate-800 mt-0.5">0 / 0</p>
          <p class="text-xs text-slate-500 mt-0.5">Prospek aktif &amp; terealisasi</p>
        </div>
        <div class="w-10 h-10 rounded-xl bg-emerald-50 text-emerald-700 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </div>
      </div>
    </div>
  </section>

  <!-- Konten Utama -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

    <!-- =====================================================================
         VIEW 1: FORM LEMBAR KUNJUNGAN NASABAH & MONITORING MARKETING
    ====================================================================== -->
    <div id="formView" class="space-y-6">

      <!-- Bar Aksi Form (Atas) -->
      <div class="bg-white rounded-2xl p-4 border border-slate-200/90 shadow-xs flex flex-wrap items-center justify-between gap-3 no-print">
        <div class="flex flex-wrap items-center gap-2">
          <span id="formModeBadge" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold bg-blue-100 text-bkk-navy">
            <span class="w-2 h-2 rounded-full bg-bkk-blue"></span>
            Input Kunjungan Baru
          </span>
          <button id="importExcelFormBtn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold bg-emerald-600 hover:bg-emerald-700 text-white shadow-2xs transition cursor-pointer">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
            </svg>
            Import Excel
          </button>
          <button id="downloadTemplateExcelBtn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-semibold bg-teal-50 hover:bg-teal-100 text-bkk-emerald border border-teal-200 transition cursor-pointer">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
            </svg>
            Unduh Template Excel
          </button>
          <button id="fillSampleBtn" type="button" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 transition cursor-pointer">
            Isi Contoh Data
          </button>
          <button id="resetFormBtn" type="button" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 transition cursor-pointer">
            Reset Form
          </button>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button id="copyWaBtn" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-100 hover:bg-slate-200 text-slate-800 transition cursor-pointer">
            Salin Teks WA
          </button>
          <button id="sendWaBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-emerald-600 hover:bg-emerald-700 text-white shadow-xs transition cursor-pointer">
            Kirim WA
          </button>
          <button id="saveVisitBtn" type="button" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-bkk-navy hover:bg-bkk-navyDark text-white shadow-sm transition cursor-pointer">
            <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
            </svg>
            Simpan Kunjungan
          </button>
        </div>
      </div>

      <!-- Lembar Dokumen Resmi -->
      <form id="visitForm" class="print-container bg-white rounded-2xl shadow-md border border-slate-200/90 overflow-hidden" novalidate>

        <!-- Kop / Header Dokumen -->
        <div class="bg-gradient-to-r from-bkk-navy via-bkk-blue to-bkk-navyDark text-white px-6 py-5 border-b-4 border-bkk-goldLight print:bg-none print:text-black print:border-b-2 print:border-black print:px-0 print:py-3">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
            <div class="flex items-center gap-4">
              <div class="w-14 h-14 rounded-2xl bg-white text-bkk-navy flex flex-col items-center justify-center font-extrabold shadow-sm shrink-0 border-2 border-amber-400 print:border-black">
                <span class="text-[10px] leading-none text-bkk-emerald">BPR</span>
                <span class="text-base leading-tight tracking-tight">BKK</span>
                <span class="text-[9px] leading-none text-amber-700">JATENG</span>
              </div>
              <div>
                <p class="text-xs sm:text-sm font-extrabold uppercase tracking-wider text-amber-300 print:text-black">
                  PT. BPR BKK JATENG (Perseroda)
                </p>
                <h2 class="text-xl sm:text-2xl font-extrabold tracking-tight text-white print:text-black mt-0.5">
                  Form Lembar Kunjungan Nasabah
                </h2>
                <p class="text-xs text-blue-100 print:text-slate-700 mt-0.5">
                  Catatan Hasil Kunjungan Lapangan, Pemeriksaan Agunan &amp; Monitoring Pemasaran
                </p>
              </div>
            </div>
            <div class="text-left sm:text-right text-xs bg-white/10 print:bg-transparent rounded-xl px-3.5 py-2 border border-white/15 print:border-0">
              <p class="font-semibold text-amber-200 print:text-black">No. Dokumen: <span id="docNumberDisplay" class="font-mono text-white print:text-black">LKN-BKK/2026/001</span></p>
              <p class="text-blue-100 print:text-slate-700 mt-0.5">Status: <span id="docStatusDisplay" class="font-semibold">Draft / Siap Simpan</span></p>
            </div>
          </div>
        </div>

        <div class="p-5 sm:p-7 space-y-7 print:p-0 print:space-y-4">

          <!-- BAGIAN 1: DATA KUNJUNGAN & IDENTITAS NASABAH -->
          <section class="space-y-4 print-break-inside-avoid">
            <div class="flex items-center gap-2 pb-2 border-b-2 border-bkk-navy/15 print:border-black">
              <span class="w-6 h-6 rounded-lg bg-bkk-navy text-amber-300 text-xs font-bold flex items-center justify-center print:bg-black print:text-white">1</span>
              <h3 class="text-sm sm:text-base font-bold text-bkk-navy uppercase tracking-wide print:text-black">
                Data Kunjungan &amp; Identitas Nasabah / Fasilitas
              </h3>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 bg-slate-50/90 print:bg-transparent p-4 print:p-2 rounded-xl border border-slate-200/80 print:border-black">
              <div>
                <label for="tanggalVisit" class="block text-xs font-bold text-slate-700 mb-1">
                  Tanggal Visit <span class="text-red-600 no-print">*</span>
                </label>
                <input id="tanggalVisit" name="tanggalVisit" type="date" required class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-medium focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
              </div>

              <div>
                <label for="waktuVisit" class="block text-xs font-bold text-slate-700 mb-1">
                  Waktu <span class="text-red-600 no-print">*</span>
                </label>
                <input id="waktuVisit" name="waktuVisit" type="time" required class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-medium focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
              </div>

              <div>
                <label for="lokasiVisit" class="block text-xs font-bold text-slate-700 mb-1">
                  Lokasi <span class="text-red-600 no-print">*</span>
                </label>
                <input id="lokasiVisit" name="lokasiVisit" type="text" placeholder="Contoh: Jl. Pemuda No. 45, Semarang" required class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
              </div>

              <div>
                <label for="petugasVisit" class="block text-xs font-bold text-slate-700 mb-1">
                  Petugas Visit <span class="text-red-600 no-print">*</span>
                </label>
                <input id="petugasVisit" name="petugasVisit" type="text" placeholder="Nama Account Officer / AO / Marketing" required class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
              </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
              <!-- Identitas Nasabah -->
              <div class="space-y-3 bg-white p-4 print:p-2 rounded-xl border border-slate-200 print:border-black">
                <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
                  <p class="text-xs font-bold uppercase tracking-wider text-bkk-emerald print:text-black">Identitas Nasabah</p>
                  <!-- Pencarian & Pilih Cepat Data Nasabah Terimport / Tersimpan -->
                  <div class="no-print flex items-center gap-1.5 w-full sm:w-auto">
                    <input id="quickLookupSearchInput" type="text" placeholder="Cari cepat nasabah / no. rek..." class="w-full sm:w-40 rounded-lg border border-slate-300 bg-slate-50 px-2.5 py-1 text-[11px] focus:border-bkk-emerald focus:bg-white outline-none" />
                    <select id="quickLookupNasabahSelect" aria-label="Pilih data nasabah tersimpan atau terimport" class="max-w-[180px] sm:max-w-[210px] rounded-lg border border-teal-300 bg-teal-50/70 px-2 py-1 text-[11px] font-semibold text-bkk-navy focus:border-bkk-emerald outline-none cursor-pointer">
                      <option value="">-- Pilih Nasabah --</option>
                    </select>
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center">
                  <label for="noRekening" class="sm:col-span-4 text-xs font-semibold text-slate-700">No. Rekening</label>
                  <div class="sm:col-span-8 flex items-center gap-1.5">
                    <span class="text-slate-400 font-bold text-xs hidden sm:inline">:</span>
                    <input id="noRekening" name="noRekening" type="text" placeholder="Contoh: 012-004567-89" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm font-mono focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center">
                  <label for="noTelpHp" class="sm:col-span-4 text-xs font-semibold text-slate-700">No. Telp/ HP</label>
                  <div class="sm:col-span-8 flex items-center gap-1.5">
                    <span class="text-slate-400 font-bold text-xs hidden sm:inline">:</span>
                    <input id="noTelpHp" name="noTelpHp" type="tel" placeholder="Contoh: 081234567890" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-start">
                  <label for="alamatKtp" class="sm:col-span-4 text-xs font-semibold text-slate-700 pt-1">Alamat KTP</label>
                  <div class="sm:col-span-8 flex items-start gap-1.5">
                    <span class="text-slate-400 font-bold text-xs pt-1 hidden sm:inline">:</span>
                    <textarea id="alamatKtp" name="alamatKtp" rows="2" placeholder="Alamat domisili sesuai KTP" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none"></textarea>
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-start">
                  <label for="alamatUsaha" class="sm:col-span-4 text-xs font-semibold text-slate-700 pt-1">Alamat Usaha</label>
                  <div class="sm:col-span-8 flex items-start gap-1.5">
                    <span class="text-slate-400 font-bold text-xs pt-1 hidden sm:inline">:</span>
                    <textarea id="alamatUsaha" name="alamatUsaha" rows="2" placeholder="Alamat lokasi usaha / tempat kerja" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none"></textarea>
                  </div>
                </div>
              </div>

              <!-- Informasi Produk & Pinjaman -->
              <div class="space-y-3 bg-white p-4 print:p-2 rounded-xl border border-slate-200 print:border-black">
                <p class="text-xs font-bold uppercase tracking-wider text-bkk-navy print:text-black">Informasi Produk &amp; Pinjaman</p>

                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center">
                  <label for="produk" class="sm:col-span-5 text-xs font-semibold text-slate-700">Produk</label>
                  <div class="sm:col-span-7 flex items-center gap-1.5">
                    <span class="text-slate-400 font-bold text-xs hidden sm:inline">:</span>
                    <input id="produk" name="produk" list="bkkProductsList" type="text" placeholder="Pilih / ketik produk BKK" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm font-medium focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
                    <datalist id="bkkProductsList">
                      <option value="BKK Migunani"></option>
                      <option value="BKK Joglo"></option>
                      <option value="BKK Mikro"></option>
                      <option value="BKK Makaryo"></option>
                      <option value="BKK Agrari"></option>
                      <option value="Tabungan Tawa"></option>
                      <option value="Tamades"></option>
                      <option value="Tabungan BKK Priority"></option>
                      <option value="Deposito Berjangka BKK"></option>
                    </datalist>
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center">
                  <label for="tglRealisasi" class="sm:col-span-5 text-xs font-semibold text-slate-700">Tgl Realisasi</label>
                  <div class="sm:col-span-7 flex items-center gap-1.5">
                    <span class="text-slate-400 font-bold text-xs hidden sm:inline">:</span>
                    <input id="tglRealisasi" name="tglRealisasi" type="date" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center">
                  <label for="plafond" class="sm:col-span-5 text-xs font-semibold text-slate-700">Plafond</label>
                  <div class="sm:col-span-7 flex items-center gap-1.5">
                    <span class="text-slate-400 font-bold text-xs hidden sm:inline">:</span>
                    <div class="relative w-full">
                      <span class="absolute left-3 top-1/2 -translate-y-1/2 text-xs font-bold text-slate-500 no-print">Rp</span>
                      <input id="plafond" name="plafond" type="text" inputmode="numeric" placeholder="0" class="rupiah-input w-full rounded-lg border border-slate-300 pl-8 pr-3 py-1.5 text-sm font-semibold text-right focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
                    </div>
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center">
                  <label for="jangkaWaktu" class="sm:col-span-5 text-xs font-semibold text-slate-700">Jangka Waktu</label>
                  <div class="sm:col-span-7 flex items-center gap-1.5">
                    <span class="text-slate-400 font-bold text-xs hidden sm:inline">:</span>
                    <input id="jangkaWaktu" name="jangkaWaktu" type="text" placeholder="Contoh: 24 Bulan" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center">
                  <label for="angsuranBulan" class="sm:col-span-5 text-xs font-semibold text-slate-700">Angsuran/bulan</label>
                  <div class="sm:col-span-7 flex items-center gap-1.5">
                    <span class="text-slate-400 font-bold text-xs hidden sm:inline">:</span>
                    <div class="relative w-full">
                      <span class="absolute left-3 top-1/2 -translate-y-1/2 text-xs font-bold text-slate-500 no-print">Rp</span>
                      <input id="angsuranBulan" name="angsuranBulan" type="text" inputmode="numeric" placeholder="0" class="rupiah-input w-full rounded-lg border border-slate-300 pl-8 pr-3 py-1.5 text-sm font-semibold text-right focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
                    </div>
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center">
                  <label for="bakiDebet" class="sm:col-span-5 text-xs font-semibold text-slate-700">Baki Debet</label>
                  <div class="sm:col-span-7 flex items-center gap-1.5">
                    <span class="text-slate-400 font-bold text-xs hidden sm:inline">:</span>
                    <div class="relative w-full">
                      <span class="absolute left-3 top-1/2 -translate-y-1/2 text-xs font-bold text-slate-500 no-print">Rp</span>
                      <input id="bakiDebet" name="bakiDebet" type="text" inputmode="numeric" placeholder="0" class="rupiah-input w-full rounded-lg border border-slate-300 pl-8 pr-3 py-1.5 text-sm font-semibold text-right focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
                    </div>
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                  <div>
                    <label for="tunggakanPokok" class="block text-xs font-semibold text-red-700 print:text-black mb-1">Tunggakan Pokok</label>
                    <div class="relative">
                      <span class="absolute left-3 top-1/2 -translate-y-1/2 text-xs font-bold text-red-500 no-print">Rp</span>
                      <input id="tunggakanPokok" name="tunggakanPokok" type="text" inputmode="numeric" placeholder="0" class="rupiah-input w-full rounded-lg border border-red-200 bg-red-50/30 print:bg-transparent print:border-slate-300 pl-8 pr-3 py-1.5 text-sm font-semibold text-right text-red-800 print:text-black focus:border-red-500 focus:ring-2 focus:ring-red-500/20 outline-none" />
                    </div>
                  </div>
                  <div>
                    <label for="tunggakanBunga" class="block text-xs font-semibold text-red-700 print:text-black mb-1">Tunggakan Bunga</label>
                    <div class="relative">
                      <span class="absolute left-3 top-1/2 -translate-y-1/2 text-xs font-bold text-red-500 no-print">Rp</span>
                      <input id="tunggakanBunga" name="tunggakanBunga" type="text" inputmode="numeric" placeholder="0" class="rupiah-input w-full rounded-lg border border-red-200 bg-red-50/30 print:bg-transparent print:border-slate-300 pl-8 pr-3 py-1.5 text-sm font-semibold text-right text-red-800 print:text-black focus:border-red-500 focus:ring-2 focus:ring-red-500/20 outline-none" />
                    </div>
                  </div>
                </div>

                <!-- Kalkulasi Otomatis Total Tunggakan & Posisi Baki Debet -->
                <div class="pt-2 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs">
                  <span class="text-slate-600 font-semibold">Total Tunggakan: <strong id="calcTotalTunggakan" class="text-red-700 print:text-black">Rp 0</strong></span>
                  <span class="text-slate-500 no-print">Posisi Baki/Plafond: <strong id="calcBakiRatio" class="text-bkk-navy">0%</strong></span>
                </div>
              </div>
            </div>
          </section>

          <!-- BAGIAN 2: KONDISI AGUNAN, DEBITUR & TUJUAN -->
          <section class="space-y-3 print-break-inside-avoid">
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-1 pb-2 border-b-2 border-bkk-navy/15 print:border-black">
              <div class="flex items-center gap-2">
                <span class="w-6 h-6 rounded-lg bg-bkk-navy text-amber-300 text-xs font-bold flex items-center justify-center print:bg-black print:text-white">2</span>
                <h3 class="text-sm sm:text-base font-bold text-bkk-navy uppercase tracking-wide print:text-black">
                  Tandai (v) pada tabel dibawah sesuai hasil kunjungan
                </h3>
              </div>
              <span class="text-[11px] text-slate-500 no-print">Klik opsi "coret salah satu" untuk mencoret bagian yang tidak sesuai</span>
            </div>

            <div class="overflow-x-auto rounded-xl border border-slate-300 print:border-black">
              <table class="w-full text-xs sm:text-sm border-collapse">
                <thead>
                  <tr class="bg-bkk-navy text-white print:bg-slate-200 print:text-black">
                    <th class="border border-slate-300 print:border-black px-3.5 py-2.5 text-left font-bold w-1/3">Aspek Pemeriksaan</th>
                    <th class="border border-slate-300 print:border-black px-3.5 py-2.5 text-left font-bold">Pilihan / Keterangan Hasil Kunjungan</th>
                  </tr>
                </thead>
                <tbody>
                  <tr class="align-top">
                    <td class="border border-slate-300 print:border-black px-3.5 py-3 font-bold text-slate-800 bg-slate-50/70 print:bg-transparent">
                      Kondisi Agunan <span class="font-normal text-xs italic text-bkk-blue print:text-black block mt-0.5">(coret salah satu)</span>
                    </td>
                    <td class="border border-slate-300 print:border-black px-3.5 py-3 space-y-2.5">
                      <div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-slate-100 print:border-slate-300">
                        <div class="flex flex-wrap items-center gap-1.5 font-semibold">
                          <button type="button" data-strike-group="agunan_dihuni" data-strike-val="Dihuni" class="strike-btn px-2 py-0.5 rounded hover:bg-red-50 transition cursor-pointer">Dihuni</button>
                          <span class="text-slate-400">/</span>
                          <button type="button" data-strike-group="agunan_dihuni" data-strike-val="Tidak Dihuni" class="strike-btn px-2 py-0.5 rounded hover:bg-red-50 transition cursor-pointer">Tidak Dihuni</button>
                        </div>
                        <span id="agunan_dihuni_status" class="text-[11px] font-semibold px-2 py-0.5 rounded bg-slate-100 text-slate-600 no-print">Belum dicoret</span>
                      </div>

                      <div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-slate-100 print:border-slate-300">
                        <div class="flex flex-wrap items-center gap-1.5 font-semibold">
                          <button type="button" data-strike-group="agunan_terawat" data-strike-val="Terawat" class="strike-btn px-2 py-0.5 rounded hover:bg-red-50 transition cursor-pointer">Terawat</button>
                          <span class="text-slate-400">/</span>
                          <button type="button" data-strike-group="agunan_terawat" data-strike-val="Tidak Terawat" class="strike-btn px-2 py-0.5 rounded hover:bg-red-50 transition cursor-pointer">Tidak Terawat</button>
                        </div>
                        <span id="agunan_terawat_status" class="text-[11px] font-semibold px-2 py-0.5 rounded bg-slate-100 text-slate-600 no-print">Belum dicoret</span>
                      </div>

                      <div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-slate-100 print:border-slate-300">
                        <div class="flex flex-wrap items-center gap-1.5 font-semibold">
                          <button type="button" data-strike-group="agunan_dikuasai" data-strike-val="Fisik Agunan dikuasai sendiri" class="strike-btn px-2 py-0.5 rounded hover:bg-red-50 transition text-left cursor-pointer">Fisik Agunan dikuasai sendiri</button>
                          <span class="text-slate-400">/</span>
                          <button type="button" data-strike-group="agunan_dikuasai" data-strike-val="pihak ketiga" class="strike-btn px-2 py-0.5 rounded hover:bg-red-50 transition text-left cursor-pointer">pihak ketiga</button>
                        </div>
                        <span id="agunan_dikuasai_status" class="text-[11px] font-semibold px-2 py-0.5 rounded bg-slate-100 text-slate-600 no-print">Belum dicoret</span>
                      </div>

                      <div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-slate-100 print:border-slate-300">
                        <div class="flex flex-wrap items-center gap-1.5 font-semibold">
                          <button type="button" data-strike-group="agunan_milik" data-strike-val="Agunan milik sendiri" class="strike-btn px-2 py-0.5 rounded hover:bg-red-50 transition text-left cursor-pointer">Agunan milik sendiri</button>
                          <span class="text-slate-400">/</span>
                          <button type="button" data-strike-group="agunan_milik" data-strike-val="pihak ketiga" class="strike-btn px-2 py-0.5 rounded hover:bg-red-50 transition text-left cursor-pointer">pihak ketiga</button>
                        </div>
                        <span id="agunan_milik_status" class="text-[11px] font-semibold px-2 py-0.5 rounded bg-slate-100 text-slate-600 no-print">Belum dicoret</span>
                      </div>

                      <div class="flex flex-wrap items-center justify-between gap-2">
                        <div class="flex flex-wrap items-center gap-1.5 font-semibold">
                          <button type="button" data-strike-group="agunan_alih_fungsi" data-strike-val="Beralih Fungsi" class="strike-btn px-2 py-0.5 rounded hover:bg-red-50 transition cursor-pointer">Beralih Fungsi</button>
                          <span class="text-slate-400">/</span>
                          <button type="button" data-strike-group="agunan_alih_fungsi" data-strike-val="Tidak" class="strike-btn px-2 py-0.5 rounded hover:bg-red-50 transition cursor-pointer">Tidak</button>
                        </div>
                        <span id="agunan_alih_fungsi_status" class="text-[11px] font-semibold px-2 py-0.5 rounded bg-slate-100 text-slate-600 no-print">Belum dicoret</span>
                      </div>
                    </td>
                  </tr>

                  <tr>
                    <td class="border border-slate-300 print:border-black px-3.5 py-3 font-bold text-slate-800 bg-slate-50/70 print:bg-transparent">
                      Kondisi Debitur
                    </td>
                    <td class="border border-slate-300 print:border-black px-3.5 py-3">
                      <div class="flex flex-wrap items-center gap-6">
                        <label class="inline-flex items-center gap-2.5 cursor-pointer select-none font-semibold">
                          <input type="checkbox" id="debiturSehat" name="debiturSehat" class="w-4 h-4 rounded border-slate-400 text-bkk-emerald focus:ring-bkk-emerald cursor-pointer" />
                          <span>Sehat</span>
                        </label>
                        <label class="inline-flex items-center gap-2.5 cursor-pointer select-none font-semibold">
                          <input type="checkbox" id="debiturSakit" name="debiturSakit" class="w-4 h-4 rounded border-slate-400 text-red-600 focus:ring-red-600 cursor-pointer" />
                          <span>Sakit</span>
                        </label>
                      </div>
                    </td>
                  </tr>

                  <tr>
                    <td class="border border-slate-300 print:border-black px-3.5 py-3 font-bold text-slate-800 bg-slate-50/70 print:bg-transparent">
                      Tujuan
                    </td>
                    <td class="border border-slate-300 print:border-black px-3.5 py-3">
                      <div class="flex flex-wrap items-center gap-6">
                        <label class="inline-flex items-center gap-2.5 cursor-pointer select-none font-semibold">
                          <input type="checkbox" id="tujuanSesuai" name="tujuanSesuai" class="w-4 h-4 rounded border-slate-400 text-bkk-emerald focus:ring-bkk-emerald cursor-pointer" />
                          <span>Sesuai</span>
                        </label>
                        <label class="inline-flex items-center gap-2.5 cursor-pointer select-none font-semibold">
                          <input type="checkbox" id="tujuanTidakSesuai" name="tujuanTidakSesuai" class="w-4 h-4 rounded border-slate-400 text-amber-600 focus:ring-amber-600 cursor-pointer" />
                          <span>Tidak sesuai</span>
                        </label>
                      </div>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </section>

          <!-- BAGIAN 3: HASIL KUNJUNGAN -->
          <section class="space-y-4">
            <div class="flex items-center gap-2 pb-2 border-b-2 border-bkk-navy/15 print:border-black print-break-inside-avoid">
              <span class="w-6 h-6 rounded-lg bg-bkk-navy text-amber-300 text-xs font-bold flex items-center justify-center print:bg-black print:text-white">3</span>
              <h3 class="text-sm sm:text-base font-bold text-bkk-navy uppercase tracking-wide print:text-black">
                Hasil Kunjungan
              </h3>
            </div>

            <div class="bg-white p-4 print:p-2 rounded-xl border border-slate-200 print:border-black print-break-inside-avoid">
              <label for="hasilKondisiNasabah" class="block text-xs sm:text-sm font-bold text-slate-800 mb-2">
                1. Uraikan kondisi nasabah saat ini
              </label>
              <textarea id="hasilKondisiNasabah" name="hasilKondisiNasabah" rows="3" placeholder="Tuliskan uraian kondisi terkini nasabah, keluarga, serta situasi di lapangan..." class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none"></textarea>
            </div>

            <div class="bg-white p-4 print:p-2 rounded-xl border border-slate-200 print:border-black print-break-inside-avoid space-y-3.5">
              <label for="hasilPenyebabPenurunan" class="block text-xs sm:text-sm font-bold text-slate-800">
                2. Uraikan penyebab penurunan kemampuan pembayaran angsuran
              </label>
              <textarea id="hasilPenyebabPenurunan" name="hasilPenyebabPenurunan" rows="3" placeholder="Jelaskan faktor penyebab penurunan omzet, pendapatan, atau kendala pembayaran angsuran..." class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none"></textarea>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-4 pt-1">
                <div class="rounded-xl bg-slate-50 print:bg-transparent p-3.5 print:p-2 border border-slate-200/90 print:border-black space-y-2">
                  <p class="text-xs font-bold uppercase tracking-wider text-bkk-navy print:text-black">Faktor Kondisi / Karakter</p>
                  <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                    <input type="checkbox" name="penyebabCheck" value="Meninggal" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-blue focus:ring-bkk-blue cursor-pointer" />
                    <span>Meninggal</span>
                  </label>
                  <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                    <input type="checkbox" name="penyebabCheck" value="Kabur" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-blue focus:ring-bkk-blue cursor-pointer" />
                    <span>Kabur</span>
                  </label>
                  <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                    <input type="checkbox" name="penyebabCheck" value="Masalah keluarga" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-blue focus:ring-bkk-blue cursor-pointer" />
                    <span>Masalah keluarga</span>
                  </label>
                  <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                    <input type="checkbox" name="penyebabCheck" value="Bad Character" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-blue focus:ring-bkk-blue cursor-pointer" />
                    <span>Bad Character</span>
                  </label>
                </div>

                <div class="rounded-xl bg-slate-50 print:bg-transparent p-3.5 print:p-2 border border-slate-200/90 print:border-black space-y-2">
                  <p class="text-xs font-bold uppercase tracking-wider text-bkk-emerald print:text-black">Kondisi Usaha &amp; Pekerjaan Debitur</p>
                  <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                    <input type="checkbox" name="penyebabCheck" value="Usaha masih ada" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-emerald focus:ring-bkk-emerald cursor-pointer" />
                    <span>Usaha masih ada</span>
                  </label>
                  <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                    <input type="checkbox" name="penyebabCheck" value="Usaha tutup/ gulung tikar" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-emerald focus:ring-bkk-emerald cursor-pointer" />
                    <span>Usaha tutup/ gulung tikar</span>
                  </label>
                  <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                    <input type="checkbox" name="penyebabCheck" value="Usaha menurun" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-emerald focus:ring-bkk-emerald cursor-pointer" />
                    <span>Usaha menurun</span>
                  </label>
                  <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                    <input type="checkbox" name="penyebabCheck" value="Usaha sudah berganti" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-emerald focus:ring-bkk-emerald cursor-pointer" />
                    <span>Usaha sudah berganti</span>
                  </label>

                  <div class="pt-1.5 mt-1.5 border-t border-slate-200 print:border-slate-300 space-y-1.5">
                    <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                      <input type="checkbox" name="penyebabCheck" value="Debitur pegawai tetap" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-navy focus:ring-bkk-navy cursor-pointer" />
                      <span>Debitur pegawai tetap</span>
                    </label>
                    <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                      <input type="checkbox" name="penyebabCheck" value="Debitur pegawai kontrak" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-navy focus:ring-bkk-navy cursor-pointer" />
                      <span>Debitur pegawai kontrak</span>
                    </label>
                    <label class="flex items-center gap-2.5 text-xs sm:text-sm font-medium text-slate-700 cursor-pointer">
                      <input type="checkbox" name="penyebabCheck" value="Debitur tidak bekerja" class="penyebab-check w-4 h-4 rounded border-slate-400 text-bkk-navy focus:ring-bkk-navy cursor-pointer" />
                      <span>Debitur tidak bekerja</span>
                    </label>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-4 print:p-2 rounded-xl border border-slate-200 print:border-black print-break-inside-avoid">
              <label for="hasilPermasalahanSolusi" class="block text-xs sm:text-sm font-bold text-slate-800 mb-2">
                3. Permasalahan tunggakan dan solusi
              </label>
              <textarea id="hasilPermasalahanSolusi" name="hasilPermasalahanSolusi" rows="3" placeholder="Uraikan pokok permasalahan tunggakan serta solusi/skema penyelesaian yang diusulkan..." class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none"></textarea>
            </div>

            <div class="bg-white p-4 print:p-2 rounded-xl border border-slate-200 print:border-black print-break-inside-avoid">
              <label for="hasilKomitmenNasabah" class="block text-xs sm:text-sm font-bold text-slate-800 mb-2">
                4. Komitmen Nasabah
              </label>
              <textarea id="hasilKomitmenNasabah" name="hasilKomitmenNasabah" rows="3" placeholder="Catat janji bayar, nominal, tanggal pembayaran, atau komitmen lain dari nasabah..." class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none"></textarea>
            </div>

            <div class="bg-white p-4 print:p-2 rounded-xl border border-slate-200 print:border-black print-break-inside-avoid">
              <label for="hasilLainLain" class="block text-xs sm:text-sm font-bold text-slate-800 mb-2">
                5. Lain-lain
              </label>
              <textarea id="hasilLainLain" name="hasilLainLain" rows="2" placeholder="Catatan tambahan penting lainnya..." class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none"></textarea>
            </div>
          </section>

          <!-- BAGIAN 4: MONITORING MARKETING & BUKTI LAPANGAN -->
          <section class="space-y-4 print-break-inside-avoid">
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 pb-2 border-b-2 border-bkk-emerald/30 print:border-black">
              <div class="flex items-center gap-2">
                <span class="w-6 h-6 rounded-lg bg-bkk-emerald text-white text-xs font-bold flex items-center justify-center print:bg-black print:text-white">4</span>
                <h3 class="text-sm sm:text-base font-bold text-bkk-emerald uppercase tracking-wide print:text-black">
                  Monitoring Marketing &amp; Bukti Lapangan
                </h3>
              </div>
              <span class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-teal-50 text-bkk-emerald border border-teal-200 no-print">
                Akuisisi, Promosi, Cross-Selling &amp; Follow Up
              </span>
            </div>

            <div class="bg-gradient-to-br from-teal-50/50 via-white to-amber-50/40 print:bg-none p-4 sm:p-5 print:p-2 rounded-2xl border border-teal-200/80 print:border-black space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                <div>
                  <label for="tipeKunjungan" class="block text-xs font-bold text-slate-700 mb-1">Tipe Kunjungan</label>
                  <select id="tipeKunjungan" name="tipeKunjungan" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-medium focus:border-bkk-emerald focus:ring-2 focus:ring-bkk-emerald/20 outline-none">
                    <option value="Penagihan/Remedial">Penagihan/Remedial</option>
                    <option value="Akuisisi/Promosi/Cross-Selling Marketing">Akuisisi/Promosi/Cross-Selling Marketing</option>
                    <option value="Gabungan (Penagihan & Marketing)">Gabungan (Penagihan &amp; Marketing)</option>
                  </select>
                </div>

                <div>
                  <label for="kategoriTarget" class="block text-xs font-bold text-slate-700 mb-1">Kategori Target / Prospek</label>
                  <select id="kategoriTarget" name="kategoriTarget" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-medium focus:border-bkk-emerald focus:ring-2 focus:ring-bkk-emerald/20 outline-none">
                    <option value="Debitur Eksisting">Debitur Eksisting</option>
                    <option value="Nasabah Tabungan/Deposito">Nasabah Tabungan/Deposito</option>
                    <option value="Calon Nasabah Baru (N2B)">Calon Nasabah Baru (N2B)</option>
                    <option value="Pelaku UMKM / Pedagang Pasar">Pelaku UMKM / Pedagang Pasar</option>
                    <option value="Instansi / Pegawai / Komunitas">Instansi / Pegawai / Komunitas</option>
                  </select>
                </div>

                <div>
                  <label for="statusProspek" class="block text-xs font-bold text-slate-700 mb-1">Status Prospek / Penawaran</label>
                  <select id="statusProspek" name="statusProspek" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-medium focus:border-bkk-emerald focus:ring-2 focus:ring-bkk-emerald/20 outline-none">
                    <option value="Minat Tinggi">Minat Tinggi</option>
                    <option value="Follow Up">Follow Up</option>
                    <option value="Closing/Realisasi">Closing/Realisasi</option>
                    <option value="Tertunda/Ditolak">Tertunda/Ditolak</option>
                  </select>
                </div>

                <div>
                  <label for="produkPenawaran" class="block text-xs font-bold text-slate-700 mb-1">Produk Ditawarkan / Potensi</label>
                  <select id="produkPenawaran" name="produkPenawaran" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-medium focus:border-bkk-emerald focus:ring-2 focus:ring-bkk-emerald/20 outline-none">
                    <option value="">-- Pilih Produk BKK --</option>
                    <option value="BKK Migunani">BKK Migunani</option>
                    <option value="BKK Joglo">BKK Joglo</option>
                    <option value="BKK Mikro">BKK Mikro</option>
                    <option value="BKK Makaryo">BKK Makaryo</option>
                    <option value="BKK Agrari">BKK Agrari</option>
                    <option value="Tabungan Tawa">Tabungan Tawa</option>
                    <option value="Tamades">Tamades</option>
                    <option value="Tabungan BKK Priority">Tabungan BKK Priority</option>
                    <option value="Produk Lainnya">Produk Lainnya</option>
                  </select>
                </div>

                <div>
                  <label for="potensiNominal" class="block text-xs font-bold text-slate-700 mb-1">Potensi Nominal / Penawaran</label>
                  <div class="relative">
                    <span class="absolute left-3 top-1/2 -translate-y-1/2 text-xs font-bold text-bkk-emerald no-print">Rp</span>
                    <input id="potensiNominal" name="potensiNominal" type="text" inputmode="numeric" placeholder="0" class="rupiah-input w-full rounded-xl border border-slate-300 bg-white pl-8 pr-3 py-2 text-sm font-bold text-right text-bkk-emerald print:text-black focus:border-bkk-emerald focus:ring-2 focus:ring-bkk-emerald/20 outline-none" />
                  </div>
                </div>

                <div>
                  <label for="tanggalFollowUp" class="block text-xs font-bold text-slate-700 mb-1">Tanggal Follow-Up</label>
                  <input id="tanggalFollowUp" name="tanggalFollowUp" type="date" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-medium focus:border-bkk-emerald focus:ring-2 focus:ring-bkk-emerald/20 outline-none" />
                </div>
              </div>

              <div>
                <label for="rencanaTindakLanjut" class="block text-xs font-bold text-slate-700 mb-1">
                  Rencana Tindak Lanjut Marketing
                </label>
                <textarea id="rencanaTindakLanjut" name="rencanaTindakLanjut" rows="2" placeholder="Contoh: Kirim brosur BKK Migunani & simulasi angsuran, kunjungan ulang ke toko hari Kamis..." class="w-full rounded-xl border border-slate-300 bg-white px-3.5 py-2 text-sm focus:border-bkk-emerald focus:ring-2 focus:ring-bkk-emerald/20 outline-none"></textarea>
              </div>

              <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 pt-1">
                <div class="bg-white/90 print:bg-transparent p-3.5 print:p-2 rounded-xl border border-slate-200 print:border-black space-y-2">
                  <div class="flex items-center justify-between gap-2">
                    <label for="koordinatGps" class="text-xs font-bold text-slate-700">Koordinat GPS (Opsional)</label>
                    <button id="getGpsBtn" type="button" class="no-print inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-bkk-navy hover:bg-bkk-navyDark text-white transition cursor-pointer">
                      Ambil Lokasi GPS
                    </button>
                  </div>
                  <input id="koordinatGps" name="koordinatGps" type="text" placeholder="Contoh: -6.966667, 110.416664 (Lat, Lng)" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-xs font-mono focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
                  <p id="gpsStatusText" class="text-[11px] text-slate-500 no-print">Dapat diisi manual atau diambil otomatis lewat GPS perangkat.</p>
                </div>

                <div class="bg-white/90 print:bg-transparent p-3.5 print:p-2 rounded-xl border border-slate-200 print:border-black space-y-2">
                  <div class="flex items-center justify-between gap-2">
                    <label for="fotoInput" class="text-xs font-bold text-slate-700">Lampiran / Catatan Foto Kunjungan</label>
                    <button id="clearPhotoBtn" type="button" class="no-print text-[11px] font-semibold text-red-600 hover:underline hidden cursor-pointer">Hapus Foto</button>
                  </div>
                  <input id="fotoInput" type="file" accept="image/*" class="no-print block w-full text-xs text-slate-600 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-teal-50 file:text-bkk-emerald hover:file:bg-teal-100 cursor-pointer" />
                  <input id="catatanFoto" name="catatanFoto" type="text" placeholder="Keterangan bukti foto (misal: Foto depan kios & agunan)" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-xs focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
                  <div id="photoPreviewWrap" class="hidden pt-1">
                    <img id="photoPreviewImg" src="https://placehold.co/600x320/0B2C5D/FDE68A?text=Bukti+Kunjungan+BKK" alt="Pratinjau bukti kunjungan" onerror="this.onerror=null;this.src='https://placehold.co/600x320/0B2C5D/FDE68A?text=Bukti+Kunjungan+BKK';" class="w-full max-h-40 object-cover rounded-lg border border-slate-200" />
                  </div>
                </div>
              </div>
            </div>
          </section>

          <!-- BAGIAN 5: PENGESAHAN & TANDA TANGAN -->
          <section class="space-y-3 pt-2 print-break-inside-avoid">
            <div class="flex items-center gap-2 pb-1.5 border-b border-slate-200 print:border-black">
              <span class="w-6 h-6 rounded-lg bg-bkk-navy text-amber-300 text-xs font-bold flex items-center justify-center print:bg-black print:text-white">5</span>
              <h3 class="text-xs sm:text-sm font-bold text-bkk-navy uppercase tracking-wide print:text-black">
                Pengesahan &amp; Tanda Tangan
              </h3>
            </div>

            <div class="overflow-x-auto rounded-xl border border-slate-300 print:border-black">
              <table class="w-full text-xs sm:text-sm border-collapse text-center">
                <thead>
                  <tr class="bg-slate-100 print:bg-slate-200 text-slate-900">
                    <th class="border border-slate-300 print:border-black px-3 py-2.5 font-bold w-1/3">Pemeriksa</th>
                    <th class="border border-slate-300 print:border-black px-3 py-2.5 font-bold w-1/3">Petugas Visit</th>
                    <th class="border border-slate-300 print:border-black px-3 py-2.5 font-bold w-1/3">Debitur/bertemu dengan</th>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td class="border border-slate-300 print:border-black px-3 py-3 align-top">
                      <div class="h-20 flex flex-col justify-end items-center border-b border-dashed border-slate-300 print:border-black pb-1.5 mb-2">
                        <input id="ttdPemeriksa" name="ttdPemeriksa" type="text" placeholder="Nama Pemeriksa / Pimpinan" class="w-full text-center text-xs sm:text-sm font-semibold bg-transparent focus:outline-none" />
                      </div>
                      <div class="flex items-center justify-center gap-1 text-xs">
                        <span class="font-semibold text-slate-700 shrink-0">Jabatan:</span>
                        <input id="jabatanPemeriksa" name="jabatanPemeriksa" type="text" placeholder="Isi jabatan" class="w-full border-b border-slate-300 print:border-black bg-transparent px-1 py-0.5 text-xs focus:border-bkk-blue focus:outline-none" />
                      </div>
                    </td>

                    <td class="border border-slate-300 print:border-black px-3 py-3 align-top">
                      <div class="h-20 flex flex-col justify-end items-center border-b border-dashed border-slate-300 print:border-black pb-1.5 mb-2">
                        <input id="ttdPetugasVisit" name="ttdPetugasVisit" type="text" placeholder="( Nama Petugas Visit )" class="w-full text-center text-xs sm:text-sm font-semibold bg-transparent focus:outline-none" />
                      </div>
                      <div class="flex items-center justify-center gap-1 text-xs">
                        <span class="font-semibold text-slate-700 shrink-0">Jabatan:</span>
                        <input id="jabatanPetugasVisit" name="jabatanPetugasVisit" type="text" placeholder="Isi jabatan" class="w-full border-b border-slate-300 print:border-black bg-transparent px-1 py-0.5 text-xs focus:border-bkk-blue focus:outline-none" />
                      </div>
                    </td>

                    <td class="border border-slate-300 print:border-black px-3 py-3 align-top">
                      <div class="h-20 flex flex-col justify-end items-center border-b border-dashed border-slate-300 print:border-black pb-1.5 mb-2">
                        <input id="ttdDebitur" name="ttdDebitur" type="text" placeholder="Nama Debitur / Pihak Ditemui" class="w-full text-center text-xs sm:text-sm font-semibold bg-transparent focus:outline-none" />
                      </div>
                      <div class="flex items-center justify-center gap-1 text-xs">
                        <span class="font-semibold text-slate-700 shrink-0">Jabatan:</span>
                        <input id="jabatanDebitur" name="jabatanDebitur" type="text" placeholder="Isi jabatan / hubungan" class="w-full border-b border-slate-300 print:border-black bg-transparent px-1 py-0.5 text-xs focus:border-bkk-blue focus:outline-none" />
                      </div>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </section>

        </div>
      </form>

      <!-- Bar Aksi Form (Bawah) -->
      <div class="bg-white rounded-2xl p-4 border border-slate-200/90 shadow-xs flex flex-wrap items-center justify-between gap-3 no-print">
        <p class="text-xs text-slate-500">
          Data tersimpan otomatis di penyimpanan lokal browser (<code class="font-mono text-slate-700">localStorage</code>) dan dapat diekspor ke CSV / JSON.
        </p>
        <div class="flex flex-wrap items-center gap-2.5">
          <button id="saveAndNewBtn" type="button" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold bg-bkk-emerald hover:bg-teal-800 text-white shadow-xs transition cursor-pointer">
            Simpan &amp; Buat Baru
          </button>
          <button id="saveVisitBottomBtn" type="button" class="px-5 py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-bkk-navy hover:bg-bkk-navyDark text-white shadow-sm transition cursor-pointer">
            Simpan Lembar Kunjungan
          </button>
        </div>
      </div>
    </div>

    <!-- =====================================================================
         VIEW 2: RIWAYAT & REKAP KUNJUNGAN + MONITORING MARKETING
    ====================================================================== -->
    <div id="historyView" class="hidden space-y-6 no-print">

      <div class="bg-white rounded-2xl p-5 border border-slate-200/90 shadow-xs space-y-4">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
          <div>
            <h2 class="text-lg font-bold text-bkk-navy">Riwayat &amp; Rekap Kunjungan Nasabah / Marketing</h2>
            <p class="text-xs text-slate-500">Cari, filter tanggal/prospek, impor Excel/JSON, ekspor CSV/JSON, atau kirim ke webhook Google Apps Script.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button id="importExcelHistoryBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold bg-emerald-600 hover:bg-emerald-700 text-white transition cursor-pointer">
              Import Excel
            </button>
            <button id="downloadTemplateHistoryBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-semibold bg-teal-50 hover:bg-teal-100 text-bkk-emerald border border-teal-200 transition cursor-pointer">
              Template Excel
            </button>
            <label class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-800 transition cursor-pointer">
              Impor JSON
              <input id="importJsonInput" type="file" accept=".json,application/json" class="hidden" />
            </label>
            <button id="exportCsvBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-semibold bg-blue-600 hover:bg-blue-700 text-white transition cursor-pointer">
              Ekspor CSV
            </button>
            <button id="exportJsonBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-semibold bg-bkk-navy hover:bg-bkk-navyDark text-white transition cursor-pointer">
              Ekspor JSON
            </button>
            <button id="clearAllHistoryBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-semibold bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 transition cursor-pointer">
              Hapus Semua
            </button>
          </div>
        </div>

        <!-- Baris Pencarian & Filter -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3 pt-2 border-t border-slate-100">
          <div>
            <label for="searchKeyword" class="block text-[11px] font-bold uppercase tracking-wider text-slate-500 mb-1">Cari Nasabah / AO / Lokasi</label>
            <input id="searchKeyword" type="text" placeholder="Ketik nama, rekening, AO, lokasi..." class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
          </div>

          <div>
            <label for="filterTipeKunjungan" class="block text-[11px] font-bold uppercase tracking-wider text-slate-500 mb-1">Jenis Kunjungan</label>
            <select id="filterTipeKunjungan" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none">
              <option value="ALL">Semua Tipe</option>
              <option value="Penagihan/Remedial">Penagihan/Remedial</option>
              <option value="Akuisisi/Promosi/Cross-Selling Marketing">Akuisisi/Promosi/Cross-Selling Marketing</option>
              <option value="Gabungan (Penagihan & Marketing)">Gabungan (Penagihan &amp; Marketing)</option>
            </select>
          </div>

          <div>
            <label for="filterStatusProspek" class="block text-[11px] font-bold uppercase tracking-wider text-slate-500 mb-1">Status Prospek</label>
            <select id="filterStatusProspek" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none">
              <option value="ALL">Semua Status</option>
              <option value="Minat Tinggi">Minat Tinggi</option>
              <option value="Follow Up">Follow Up</option>
              <option value="Closing/Realisasi">Closing/Realisasi</option>
              <option value="Tertunda/Ditolak">Tertunda/Ditolak</option>
            </select>
          </div>

          <div>
            <label for="filterTanggalVisit" class="block text-[11px] font-bold uppercase tracking-wider text-slate-500 mb-1">Tanggal Visit</label>
            <input id="filterTanggalVisit" type="date" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm focus:border-bkk-blue focus:ring-2 focus:ring-bkk-blue/20 outline-none" />
          </div>

          <div class="flex items-end">
            <button id="resetFilterBtn" type="button" class="w-full px-3.5 py-2 rounded-xl text-sm font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 transition cursor-pointer">
              Reset Filter
            </button>
          </div>
        </div>

        <!-- Pengaturan Webhook Google Apps Script (Opsional) -->
        <div class="pt-3 border-t border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5 text-xs">
          <div class="flex-1 flex flex-col sm:flex-row sm:items-center gap-2">
            <label for="webhookUrlInput" class="font-bold text-slate-700 shrink-0">Webhook URL (Opsional):</label>
            <input id="webhookUrlInput" type="url" placeholder="https://script.google.com/macros/s/.../exec" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-xs font-mono focus:border-bkk-emerald outline-none" />
          </div>
          <button id="pushWebhookBtn" type="button" class="px-3.5 py-1.5 rounded-lg font-semibold bg-teal-50 hover:bg-teal-100 text-bkk-emerald border border-teal-200 transition cursor-pointer shrink-0">
            Kirim Data Terfilter ke Webhook
          </button>
        </div>
      </div>

      <!-- Tabel Daftar Riwayat -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-xs overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-slate-600 uppercase text-[11px] tracking-wider">
                <th class="px-4 py-3.5 font-bold">Tanggal &amp; Waktu</th>
                <th class="px-4 py-3.5 font-bold">Nasabah &amp; Produk</th>
                <th class="px-4 py-3.5 font-bold">Petugas &amp; Lokasi</th>
                <th class="px-4 py-3.5 font-bold">Tipe &amp; Status Marketing</th>
                <th class="px-4 py-3.5 font-bold text-right">Potensi / Baki Debet</th>
                <th class="px-4 py-3.5 font-bold text-center">Aksi</th>
              </tr>
            </thead>
            <tbody id="historyTableBody" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>

        <div id="historyEmptyState" class="hidden py-14 px-6 text-center">
          <div class="w-12 h-12 rounded-2xl bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-3">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
            </svg>
          </div>
          <h3 class="text-sm font-bold text-slate-800">Belum ada data kunjungan yang sesuai</h3>
          <p class="text-xs text-slate-500 mt-1">Silakan isi Form Kunjungan baru atau ubah kata kunci/filter pencarian Anda.</p>
        </div>
      </div>
    </div>

  </main>

  <footer class="bg-white border-t border-slate-200 py-4 px-4 sm:px-6 lg:px-8 text-xs text-slate-500 no-print">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2">
      <p class="font-semibold text-bkk-navy">PT. BPR BKK JATENG (Perseroda) — Form Lembar Kunjungan Nasabah &amp; Monitoring Marketing</p>
      <p>Penyimpanan lokal otomatis • Cetak format A4 • Impor/Ekspor CSV &amp; JSON</p>
    </div>
  </footer>

  <script>
    (function () {
      'use strict';

      const STORAGE_KEY_V2 = 'bkk_lembar_kunjungan_v2';
      const STORAGE_KEY_V1 = 'bkk_lembar_kunjungan_v1';
      const WEBHOOK_STORAGE_KEY = 'bkk_kunjungan_webhook_url';

      const STRIKE_GROUPS = {
        agunan_dihuni: ['Dihuni', 'Tidak Dihuni'],
        agunan_terawat: ['Terawat', 'Tidak Terawat'],
        agunan_dikuasai: ['Fisik Agunan dikuasai sendiri', 'pihak ketiga'],
        agunan_milik: ['Agunan milik sendiri', 'pihak ketiga'],
        agunan_alih_fungsi: ['Beralih Fungsi', 'Tidak'],
      };

      const EXCEL_TEMPLATE_HEADERS = [
        'Nama Nasabah',
        'No. Rekening',
        'No. Telp/HP',
        'Alamat KTP',
        'Alamat Usaha',
        'Produk',
        'Tgl Realisasi',
        'Plafond',
        'Jangka Waktu',
        'Angsuran/Bulan',
        'Baki Debet',
        'Tunggakan Pokok',
        'Tunggakan Bunga',
        'Lokasi Visit',
        'Petugas Visit',
        'Tipe Kunjungan',
        'Kategori Target',
        'Status Prospek',
        'Produk Ditawarkan',
        'Potensi Nominal',
        'Tanggal Follow-Up',
        'Rencana Tindak Lanjut',
      ];

      let visits = [];
      let editingId = null;
      let currentPhotoDataUrl = '';
      let activeDetailVisitId = null;
      let pendingExcelRows = [];

      const els = {
        form: document.getElementById('visitForm'),
        tabFormBtn: document.getElementById('tabFormBtn'),
        tabHistoryBtn: document.getElementById('tabHistoryBtn'),
        formView: document.getElementById('formView'),
        historyView: document.getElementById('historyView'),
        historyCountBadge: document.getElementById('historyCountBadge'),
        quickPrintBtn: document.getElementById('quickPrintBtn'),
        saveVisitBtn: document.getElementById('saveVisitBtn'),
        saveVisitBottomBtn: document.getElementById('saveVisitBottomBtn'),
        saveAndNewBtn: document.getElementById('saveAndNewBtn'),
        resetFormBtn: document.getElementById('resetFormBtn'),
        fillSampleBtn: document.getElementById('fillSampleBtn'),
        importExcelFormBtn: document.getElementById('importExcelFormBtn'),
        importExcelHistoryBtn: document.getElementById('importExcelHistoryBtn'),
        downloadTemplateExcelBtn: document.getElementById('downloadTemplateExcelBtn'),
        downloadTemplateHistoryBtn: document.getElementById('downloadTemplateHistoryBtn'),
        importExcelInput: document.getElementById('importExcelInput'),
        excelPreviewModal: document.getElementById('excelPreviewModal'),
        closeExcelModalBtn: document.getElementById('closeExcelModalBtn'),
        cancelExcelImportBtn: document.getElementById('cancelExcelImportBtn'),
        applyExcelImportBtn: document.getElementById('applyExcelImportBtn'),
        excelModalTitle: document.getElementById('excelModalTitle'),
        excelModalSubtitle: document.getElementById('excelModalSubtitle'),
        excelSummaryTotal: document.getElementById('excelSummaryTotal'),
        excelSummaryNew: document.getElementById('excelSummaryNew'),
        excelSummaryUpdate: document.getElementById('excelSummaryUpdate'),
        excelApplyModeSelect: document.getElementById('excelApplyModeSelect'),
        excelPreviewTableBody: document.getElementById('excelPreviewTableBody'),
        quickLookupSearchInput: document.getElementById('quickLookupSearchInput'),
        quickLookupNasabahSelect: document.getElementById('quickLookupNasabahSelect'),
        copyWaBtn: document.getElementById('copyWaBtn'),
        sendWaBtn: document.getElementById('sendWaBtn'),
        formModeBadge: document.getElementById('formModeBadge'),
        docNumberDisplay: document.getElementById('docNumberDisplay'),
        docStatusDisplay: document.getElementById('docStatusDisplay'),
        calcTotalTunggakan: document.getElementById('calcTotalTunggakan'),
        calcBakiRatio: document.getElementById('calcBakiRatio'),
        kpiTotalVisits: document.getElementById('kpiTotalVisits'),
        kpiMarketingVisits: document.getElementById('kpiMarketingVisits'),
        kpiPotentialNominal: document.getElementById('kpiPotentialNominal'),
        kpiFollowUpClosing: document.getElementById('kpiFollowUpClosing'),
        getGpsBtn: document.getElementById('getGpsBtn'),
        koordinatGps: document.getElementById('koordinatGps'),
        gpsStatusText: document.getElementById('gpsStatusText'),
        fotoInput: document.getElementById('fotoInput'),
        clearPhotoBtn: document.getElementById('clearPhotoBtn'),
        photoPreviewWrap: document.getElementById('photoPreviewWrap'),
        photoPreviewImg: document.getElementById('photoPreviewImg'),
        catatanFoto: document.getElementById('catatanFoto'),
        searchKeyword: document.getElementById('searchKeyword'),
        filterTipeKunjungan: document.getElementById('filterTipeKunjungan'),
        filterStatusProspek: document.getElementById('filterStatusProspek'),
        filterTanggalVisit: document.getElementById('filterTanggalVisit'),
        resetFilterBtn: document.getElementById('resetFilterBtn'),
        historyTableBody: document.getElementById('historyTableBody'),
        historyEmptyState: document.getElementById('historyEmptyState'),
        importJsonInput: document.getElementById('importJsonInput'),
        exportCsvBtn: document.getElementById('exportCsvBtn'),
        exportJsonBtn: document.getElementById('exportJsonBtn'),
        clearAllHistoryBtn: document.getElementById('clearAllHistoryBtn'),
        webhookUrlInput: document.getElementById('webhookUrlInput'),
        pushWebhookBtn: document.getElementById('pushWebhookBtn'),
        detailModal: document.getElementById('detailModal'),
        detailModalTitle: document.getElementById('detailModalTitle'),
        detailModalBody: document.getElementById('detailModalBody'),
        closeDetailModalBtn: document.getElementById('closeDetailModalBtn'),
        detailWaBtn: document.getElementById('detailWaBtn'),
        detailCopyWaBtn: document.getElementById('detailCopyWaBtn'),
        detailLoadFormBtn: document.getElementById('detailLoadFormBtn'),
        detailPrintBtn: document.getElementById('detailPrintBtn'),
        confirmModal: document.getElementById('confirmModal'),
        confirmTitle: document.getElementById('confirmTitle'),
        confirmMessage: document.getElementById('confirmMessage'),
        confirmCancelBtn: document.getElementById('confirmCancelBtn'),
        confirmOkBtn: document.getElementById('confirmOkBtn'),
        toastContainer: document.getElementById('toastContainer'),
      };

      /* Menampilkan toast notifikasi non-intrusif */
      function showToast(message, type = 'success') {
        const colors = {
          success: 'bg-emerald-700 text-white border-emerald-500',
          warning: 'bg-amber-600 text-white border-amber-400',
          error: 'bg-red-700 text-white border-red-500',
          info: 'bg-bkk-navy text-white border-bkk-goldLight',
        };
        const toast = document.createElement('div');
        toast.className = `px-4 py-3 rounded-xl shadow-lg border-l-4 text-xs sm:text-sm font-semibold flex items-center justify-between gap-3 transition-all ${colors[type] || colors.info}`;
        toast.innerHTML = `<span>${escapeHtml(message)}</span>`;
        els.toastContainer.appendChild(toast);

        setTimeout(() => {
          toast.style.opacity = '0';
          toast.style.transform = 'translateY(-6px)';
          setTimeout(() => toast.remove(), 250);
        }, 3200);
      }

      /* Dialog konfirmasi kustom tanpa alert()/confirm() bawaan browser */
      function openConfirm(title, message, onConfirm) {
        els.confirmTitle.textContent = title;
        els.confirmMessage.textContent = message;
        els.confirmModal.classList.remove('hidden');
        els.confirmModal.classList.add('flex');

        const cleanup = () => {
          els.confirmModal.classList.add('hidden');
          els.confirmModal.classList.remove('flex');
          els.confirmOkBtn.removeEventListener('click', handleOk);
          els.confirmCancelBtn.removeEventListener('click', handleCancel);
        };

        const handleOk = () => {
          cleanup();
          if (typeof onConfirm === 'function') onConfirm();
        };

        const handleCancel = () => cleanup();

        els.confirmOkBtn.addEventListener('click', handleOk);
        els.confirmCancelBtn.addEventListener('click', handleCancel);
      }

      function escapeHtml(str) {
        if (str === null || str === undefined) return '';
        return String(str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#039;');
      }

      function parseDigits(val) {
        if (!val) return 0;
        const cleaned = String(val).replace(/[^\d-]/g, '');
        const num = parseInt(cleaned, 10);
        return Number.isNaN(num) ? 0 : num;
      }

      function formatRupiah(num) {
        const n = Number(num) || 0;
        return new Intl.NumberFormat('id-ID').format(n);
      }

      function formatCurrency(num) {
        return 'Rp ' + formatRupiah(num);
      }

      /* Kalkulasi otomatis Total Tunggakan & rasio Baki Debet / Plafond */
      function updateCalculatedLoanMetrics() {
        const pokok = parseDigits(document.getElementById('tunggakanPokok').value);
        const bunga = parseDigits(document.getElementById('tunggakanBunga').value);
        const totalTunggakan = pokok + bunga;
        els.calcTotalTunggakan.textContent = formatCurrency(totalTunggakan);

        const plafond = parseDigits(document.getElementById('plafond').value);
        const baki = parseDigits(document.getElementById('bakiDebet').value);
        if (plafond > 0 && baki > 0) {
          const pct = Math.min(999, Math.round((baki / plafond) * 100));
          els.calcBakiRatio.textContent = `${pct}%`;
        } else {
          els.calcBakiRatio.textContent = '0%';
        }
      }

      function attachRupiahFormatting() {
        document.querySelectorAll('.rupiah-input').forEach((input) => {
          input.addEventListener('input', (e) => {
            const raw = parseDigits(e.target.value);
            e.target.value = raw > 0 ? formatRupiah(raw) : '';
            updateCalculatedLoanMetrics();
          });
          input.addEventListener('blur', (e) => {
            const raw = parseDigits(e.target.value);
            e.target.value = raw > 0 ? formatRupiah(raw) : '';
            updateCalculatedLoanMetrics();
          });
        });
      }

      function getTodayDateString() {
        const now = new Date();
        const year = now.getFullYear();
        const month = String(now.getMonth() + 1).padStart(2, '0');
        const day = String(now.getDate()).padStart(2, '0');
        return `${year}-${month}-${day}`;
      }

      function getCurrentTimeString() {
        const now = new Date();
        const hours = String(now.getHours()).padStart(2, '0');
        const minutes = String(now.getMinutes()).padStart(2, '0');
        return `${hours}:${minutes}`;
      }

      function generateDocNumber(index = 1) {
        const year = new Date().getFullYear();
        const seq = String(index).padStart(3, '0');
        return `LKN-BKK/${year}/${seq}`;
      }

      /* Logika tombol 'coret salah satu' pada tabel Kondisi Agunan */
      function initStrikeButtons() {
        document.querySelectorAll('.strike-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            const group = btn.getAttribute('data-strike-group');
            const val = btn.getAttribute('data-strike-val');
            const currentStruck = getStruckValueForGroup(group);
            const nextStruck = currentStruck === val ? '' : val;
            applyStrikeGroup(group, nextStruck);
          });
        });
      }

      function applyStrikeGroup(group, struckVal) {
        const buttons = document.querySelectorAll(`.strike-btn[data-strike-group="${group}"]`);
        buttons.forEach((b) => {
          const bVal = b.getAttribute('data-strike-val');
          if (struckVal && bVal === struckVal) {
            b.classList.add('strike-active');
          } else {
            b.classList.remove('strike-active');
          }
        });

        const statusBadge = document.getElementById(`${group}_status`);
        if (statusBadge) {
          if (!struckVal) {
            statusBadge.textContent = 'Belum dicoret';
            statusBadge.className = 'text-[11px] font-semibold px-2 py-0.5 rounded bg-slate-100 text-slate-600 no-print';
          } else {
            const opts = STRIKE_GROUPS[group] || [];
            const remaining = opts.find((o) => o !== struckVal) || '';
            statusBadge.textContent = `Dicoret: "${struckVal}" → Berlaku: "${remaining}"`;
            statusBadge.className = 'text-[11px] font-semibold px-2 py-0.5 rounded bg-amber-100 text-amber-900 no-print';
          }
        }
      }

      function getStruckValueForGroup(group) {
        const activeBtn = document.querySelector(`.strike-btn[data-strike-group="${group}"].strike-active`);
        return activeBtn ? activeBtn.getAttribute('data-strike-val') : '';
      }

      function getAllStrikeState() {
        const state = {};
        Object.keys(STRIKE_GROUPS).forEach((group) => {
          const struck = getStruckValueForGroup(group);
          const opts = STRIKE_GROUPS[group];
          const remaining = struck ? opts.find((o) => o !== struck) || '' : '';
          state[group] = { struck, selected: remaining };
        });
        return state;
      }

      /* Penyimpanan lokal & migrasi otomatis */
      function loadVisitsFromStorage() {
        try {
          let raw = localStorage.getItem(STORAGE_KEY_V2);
          if (!raw) {
            const legacy = localStorage.getItem(STORAGE_KEY_V1);
            if (legacy) {
              raw = legacy;
              localStorage.setItem(STORAGE_KEY_V2, legacy);
            }
          }
          if (!raw) {
            visits = [];
            return;
          }
          const parsed = JSON.parse(raw);
          visits = Array.isArray(parsed) ? parsed : [];
        } catch (err) {
          console.error('Gagal membaca localStorage:', err);
          visits = [];
          showToast('Terjadi kendala saat membaca data tersimpan.', 'error');
        }
      }

      function saveVisitsToStorage() {
        try {
          localStorage.setItem(STORAGE_KEY_V2, JSON.stringify(visits));
          updateKpiAndBadges();
        } catch (err) {
          console.error('Gagal menyimpan ke localStorage:', err);
          showToast('Penyimpanan penuh atau tidak didukung browser.', 'error');
        }
      }

      function updateKpiAndBadges() {
        const total = visits.length;
        els.historyCountBadge.textContent = String(total);
        els.kpiTotalVisits.textContent = String(total);

        const marketingCount = visits.filter((v) =>
          String(v.tipeKunjungan || '').toLowerCase().includes('marketing')
        ).length;
        els.kpiMarketingVisits.textContent = String(marketingCount);

        const totalPotensi = visits.reduce((sum, v) => sum + (Number(v.potensiNominal) || 0), 0);
        els.kpiPotentialNominal.textContent = formatCurrency(totalPotensi);

        const followUpCount = visits.filter((v) => v.statusProspek === 'Follow Up').length;
        const closingCount = visits.filter((v) => v.statusProspek === 'Closing/Realisasi').length;
        els.kpiFollowUpClosing.textContent = `${followUpCount} / ${closingCount}`;

        refreshQuickLookupNasabah();
      }

      /* Memperbarui daftar dropdown pencarian cepat nasabah tersimpan / terimport */
      function refreshQuickLookupNasabah() {
        if (!els.quickLookupNasabahSelect) return;
        const kw = (els.quickLookupSearchInput ? els.quickLookupSearchInput.value : '').trim().toLowerCase();
        const prevVal = els.quickLookupNasabahSelect.value;

        const matches = visits.filter((v) => {
          if (!v.namaNasabah) return false;
          if (!kw) return true;
          return [v.namaNasabah, v.noRekening, v.produk, v.noTelpHp, v.alamatUsaha]
            .join(' ')
            .toLowerCase()
            .includes(kw);
        });

        els.quickLookupNasabahSelect.innerHTML = `<option value="">-- Pilih Nasabah (${matches.length}) --</option>`;
        matches.forEach((v) => {
          const opt = document.createElement('option');
          opt.value = v.id;
          const rekPart = v.noRekening ? ` [${v.noRekening}]` : '';
          const prodPart = v.produk ? ` - ${v.produk}` : '';
          opt.textContent = `${v.namaNasabah}${rekPart}${prodPart}`;
          els.quickLookupNasabahSelect.appendChild(opt);
        });

        if (prevVal && matches.some((m) => m.id === prevVal)) {
          els.quickLookupNasabahSelect.value = prevVal;
        }
      }

      /* Normalisasi key kolom Excel dari berbagai variasi penulisan */
      function normalizeHeaderKey(key) {
        return String(key || '')
          .toLowerCase()
          .replace(/[^a-z0-9]/g, '');
      }

      function pickExcelField(rowMap, aliases) {
        for (const alias of aliases) {
          const normAlias = normalizeHeaderKey(alias);
          if (Object.prototype.hasOwnProperty.call(rowMap, normAlias)) {
            const val = rowMap[normAlias];
            if (val !== undefined && val !== null && String(val).trim() !== '') {
              return String(val).trim();
            }
          }
        }
        return '';
      }

      /* Mendukung format tanggal Excel serial number maupun string YYYY-MM-DD / DD/MM/YYYY */
      function normalizeExcelDate(rawVal) {
        if (rawVal === undefined || rawVal === null || rawVal === '') return '';
        if (typeof rawVal === 'number' && window.XLSX && window.XLSX.SSF) {
          const dt = window.XLSX.SSF.parse_date_code(rawVal);
          if (dt && dt.y && dt.m && dt.d) {
            return `${String(dt.y).padStart(4, '0')}-${String(dt.m).padStart(2, '0')}-${String(dt.d).padStart(2, '0')}`;
          }
        }
        const s = String(rawVal).trim();
        if (/^\d{4}-\d{2}-\d{2}$/.test(s)) return s;
        const dmy = s.match(/^(\d{1,2})[/-](\d{1,2})[/-](\d{4})$/);
        if (dmy) {
          return `${dmy[3]}-${dmy[2].padStart(2, '0')}-${dmy[1].padStart(2, '0')}`;
        }
        return '';
      }

      /* Mencari record eksisting berdasarkan No. Rekening atau Nama Nasabah */
      function findMatchingExistingVisit(namaNasabah, noRekening) {
        const normRek = String(noRekening || '').replace(/[^a-zA-Z0-9]/g, '').toLowerCase();
        const normNama = String(namaNasabah || '').trim().toLowerCase();

        if (normRek) {
          const byRek = visits.find(
            (v) => String(v.noRekening || '').replace(/[^a-zA-Z0-9]/g, '').toLowerCase() === normRek
          );
          if (byRek) return byRek;
        }
        if (normNama) {
          return visits.find((v) => String(v.namaNasabah || '').trim().toLowerCase() === normNama) || null;
        }
        return null;
      }

      /* Mengonversi baris mentah Excel menjadi objek terstruktur & mencocokkan status Baru / Update */
      function mapExcelRowToRecord(rawRow, idx) {
        const rowMap = {};
        Object.keys(rawRow || {}).forEach((k) => {
          rowMap[normalizeHeaderKey(k)] = rawRow[k];
        });

        const namaNasabah = pickExcelField(rowMap, [
          'namanasabah', 'namadebitur', 'nama', 'debitur', 'customername', 'nasabah'
        ]);
        const noRekening = pickExcelField(rowMap, [
          'norekening', 'norek', 'noakun', 'rekening', 'accountno', 'nokontrak'
        ]);
        const noTelpHp = pickExcelField(rowMap, [
          'notelphp', 'notelp', 'nohp', 'hp', 'telepon', 'whatsapp', 'wa', 'phone'
        ]);
        const alamatKtp = pickExcelField(rowMap, [
          'alamatktp', 'alamatdomisili', 'alamat', 'alamatrumah'
        ]);
        const alamatUsaha = pickExcelField(rowMap, [
          'alamatusaha', 'lokasiusaha', 'tempatusaha', 'alamatbisnis', 'toko'
        ]);
        const produk = pickExcelField(rowMap, [
          'produk', 'jeniskredit', 'namaproduk', 'fasilitas', 'skema'
        ]);
        const tglRealisasi = normalizeExcelDate(
          rowMap.tglrealisasi || rowMap.tanggalrealisasi || rowMap.realisasi || ''
        );
        const plafond = parseDigits(
          pickExcelField(rowMap, ['plafond', 'plafon', 'nilaikredit', 'limitkredit'])
        );
        const jangkaWaktu = pickExcelField(rowMap, [
          'jangkawaktu', 'jw', 'tenor', 'jangkawaktu', 'bulan'
        ]);
        const angsuranBulan = parseDigits(
          pickExcelField(rowMap, ['angsuranbulan', 'angsuran', 'angsuranperbulan', 'kewajiban'])
        );
        const bakiDebet = parseDigits(
          pickExcelField(rowMap, ['bakidebet', 'baki', 'sisapokok', 'outstanding', 'os'])
        );
        const tunggakanPokok = parseDigits(
          pickExcelField(rowMap, ['tunggakanpokok', 'tungpokok', 'arpokok', 'tunggakanp'])
        );
        const tunggakanBunga = parseDigits(
          pickExcelField(rowMap, ['tunggakanbunga', 'tungbunga', 'arbunga', 'tunggakanb'])
        );
        const tanggalVisit =
          normalizeExcelDate(rowMap.tanggalvisit || rowMap.tglvisit || rowMap.tanggal || '') ||
          getTodayDateString();
        const waktuVisit =
          pickExcelField(rowMap, ['waktuvisit', 'waktu', 'jam']) || getCurrentTimeString();
        const lokasiVisit = pickExcelField(rowMap, [
          'lokasivisit', 'lokasi', 'alamatvisit', 'tempatkunjungan'
        ]);
        const petugasVisit = pickExcelField(rowMap, [
          'petugasvisit', 'petugas', 'ao', 'accountofficer', 'marketing', 'namaao'
        ]);
        const tipeKunjungan =
          pickExcelField(rowMap, ['tipekunjungan', 'jeniskunjungan', 'tipe']) ||
          'Gabungan (Penagihan & Marketing)';
        const kategoriTarget =
          pickExcelField(rowMap, ['kategoritarget', 'kategori', 'segmen']) ||
          'Pelaku UMKM / Pedagang Pasar';
        const statusProspek =
          pickExcelField(rowMap, ['statusprospek', 'status', 'statusfollowup']) || 'Follow Up';
        const produkPenawaran = pickExcelField(rowMap, [
          'produkdikawarkan', 'produkwaran', 'produkditawarkan', 'produkpensiun', 'produktawaran', 'produkprospek'
        ]);
        const potensiNominal = parseDigits(
          pickExcelField(rowMap, ['potensinominal', 'potensi', 'nominalpenawaran', 'targetnominal'])
        );
        const tanggalFollowUp = normalizeExcelDate(
          rowMap.tanggalfollowup || rowMap.tglfollowup || rowMap.followup || ''
        );
        const rencanaTindakLanjut = pickExcelField(rowMap, [
          'rencanatindaklanjut', 'tindaklanjut', 'rtl', 'catatanmarketing', 'catatan'
        ]);

        const matchedExisting = findMatchingExistingVisit(namaNasabah, noRekening);
        const isUpdate = Boolean(matchedExisting);

        return {
          tempIndex: idx,
          isUpdate,
          matchedId: matchedExisting ? matchedExisting.id : null,
          matchedDocNumber: matchedExisting ? matchedExisting.docNumber : null,
          record: {
            ...(matchedExisting || {}),
            id: matchedExisting ? matchedExisting.id : `visit_xl_${Date.now()}_${idx}_${Math.random().toString(36).slice(2, 6)}`,
            docNumber: matchedExisting ? matchedExisting.docNumber : generateDocNumber(visits.length + idx + 1),
            updatedAt: new Date().toISOString(),
            tanggalVisit,
            waktuVisit,
            lokasiVisit: lokasiVisit || (matchedExisting ? matchedExisting.lokasiVisit : '') || alamatUsaha || alamatKtp,
            petugasVisit: petugasVisit || (matchedExisting ? matchedExisting.petugasVisit : ''),
            namaNasabah,
            noRekening,
            noTelpHp,
            alamatKtp,
            alamatUsaha,
            produk,
            tglRealisasi,
            plafond,
            jangkaWaktu,
            angsuranBulan,
            bakiDebet,
            tunggakanPokok,
            tunggakanBunga,
            agunanStrike: matchedExisting && matchedExisting.agunanStrike ? matchedExisting.agunanStrike : getAllStrikeState(),
            debiturSehat: matchedExisting ? Boolean(matchedExisting.debiturSehat) : false,
            debiturSakit: matchedExisting ? Boolean(matchedExisting.debiturSakit) : false,
            tujuanSesuai: matchedExisting ? Boolean(matchedExisting.tujuanSesuai) : false,
            tujuanTidakSesuai: matchedExisting ? Boolean(matchedExisting.tujuanTidakSesuai) : false,
            hasilKondisiNasabah: matchedExisting ? matchedExisting.hasilKondisiNasabah || '' : '',
            hasilPenyebabPenurunan: matchedExisting ? matchedExisting.hasilPenyebabPenurunan || '' : '',
            penyebabCheck: matchedExisting && Array.isArray(matchedExisting.penyebabCheck) ? matchedExisting.penyebabCheck : [],
            hasilPermasalahanSolusi: matchedExisting ? matchedExisting.hasilPermasalahanSolusi || '' : '',
            hasilKomitmenNasabah: matchedExisting ? matchedExisting.hasilKomitmenNasabah || '' : '',
            hasilLainLain: matchedExisting ? matchedExisting.hasilLainLain || '' : '',
            tipeKunjungan,
            kategoriTarget,
            statusProspek,
            produkPenawaran,
            potensiNominal,
            tanggalFollowUp,
            rencanaTindakLanjut,
            koordinatGps: matchedExisting ? matchedExisting.koordinatGps || '' : '',
            catatanFoto: matchedExisting ? matchedExisting.catatanFoto || '' : '',
            fotoDataUrl: matchedExisting ? matchedExisting.fotoDataUrl || '' : '',
            ttdPemeriksa: matchedExisting ? matchedExisting.ttdPemeriksa || '' : '',
            jabatanPemeriksa: matchedExisting ? matchedExisting.jabatanPemeriksa || '' : '',
            ttdPetugasVisit: petugasVisit || (matchedExisting ? matchedExisting.ttdPetugasVisit : ''),
            jabatanPetugasVisit: matchedExisting ? matchedExisting.jabatanPetugasVisit || '' : '',
            ttdDebitur: namaNasabah || (matchedExisting ? matchedExisting.ttdDebitur : ''),
            jabatanDebitur: matchedExisting ? matchedExisting.jabatanDebitur || '' : '',
          },
        };
      }

      /* Mengunduh file template Excel (.xlsx) berisi kolom standar & contoh baris */
      function downloadExcelTemplate() {
        if (!window.XLSX) {
          showToast('Library SheetJS (XLSX) belum termuat. Periksa koneksi internet.', 'error');
          return;
        }
        try {
          const sampleRows = [
            {
              'Nama Nasabah': 'Budi Santoso',
              'No. Rekening': '001-098765-12',
              'No. Telp/HP': '081228001122',
              'Alamat KTP': 'Jl. Kartini No. 14, Semarang',
              'Alamat Usaha': 'Jl. Kartini No. 14, Semarang',
              'Produk': 'BKK Migunani',
              'Tgl Realisasi': '2025-03-10',
              'Plafond': 75000000,
              'Jangka Waktu': '36 Bulan',
              'Angsuran/Bulan': 2650000,
              'Baki Debet': 54200000,
              'Tunggakan Pokok': 0,
              'Tunggakan Bunga': 0,
              'Lokasi Visit': 'Jl. Kartini No. 14, Semarang',
              'Petugas Visit': 'Dewi Lestari, S.E.',
              'Tipe Kunjungan': 'Akuisisi/Promosi/Cross-Selling Marketing',
              'Kategori Target': 'Debitur Eksisting',
              'Status Prospek': 'Minat Tinggi',
              'Produk Ditawarkan': 'Tabungan BKK Priority',
              'Potensi Nominal': 25000000,
              'Tanggal Follow-Up': getTodayDateString(),
              'Rencana Tindak Lanjut': 'Konfirmasi pembukaan rekening tabungan dan penawaran top-up kredit.',
            },
          ];

          const ws = window.XLSX.utils.json_to_sheet(sampleRows, { header: EXCEL_TEMPLATE_HEADERS });
          ws['!cols'] = EXCEL_TEMPLATE_HEADERS.map((h) => ({ wch: Math.max(h.length + 4, 18) }));
          const wb = window.XLSX.utils.book_new();
          window.XLSX.utils.book_append_sheet(wb, ws, 'Data_Nasabah_BKK');
          window.XLSX.writeFile(wb, `template-data-nasabah-bkk-${getTodayDateString()}.xlsx`);
          showToast('Template Excel (.xlsx) berhasil diunduh.', 'success');
        } catch (err) {
          console.error('Gagal membuat template Excel:', err);
          showToast('Terjadi kesalahan saat membuat template Excel.', 'error');
        }
      }

      /* Membaca file .xlsx, .xls, atau .csv menggunakan SheetJS dan membuka modal pratinjau */
      function handleExcelFileSelect(e) {
        const file = e.target.files && e.target.files[0];
        if (!file) return;

        if (!window.XLSX) {
          showToast('Library SheetJS (XLSX) belum tersedia. Silakan muat ulang halaman.', 'error');
          e.target.value = '';
          return;
        }

        const reader = new FileReader();
        reader.onload = (ev) => {
          try {
            const data = new Uint8Array(ev.target.result);
            const workbook = window.XLSX.read(data, { type: 'array', cellDates: false });
            const firstSheetName = workbook.SheetNames[0];
            if (!firstSheetName) {
              showToast('Sheet di dalam file Excel tidak ditemukan.', 'warning');
              return;
            }
            const sheet = workbook.Sheets[firstSheetName];
            const rawRows = window.XLSX.utils.sheet_to_json(sheet, { defval: '' });

            const mapped = rawRows
              .map((r, idx) => mapExcelRowToRecord(r, idx))
              .filter((item) => item.record.namaNasabah || item.record.noRekening);

            if (!mapped.length) {
              showToast('Tidak ditemukan baris data nasabah yang valid pada file tersebut.', 'warning');
              return;
            }

            pendingExcelRows = mapped;
            openExcelPreviewModal(file.name, mapped);
          } catch (err) {
            console.error('Gagal memproses file Excel:', err);
            showToast('Gagal membaca file Excel/CSV. Pastikan format file valid.', 'error');
          } finally {
            e.target.value = '';
          }
        };
        reader.onerror = () => {
          showToast('Gagal membaca file dari perangkat.', 'error');
          e.target.value = '';
        };
        reader.readAsArrayBuffer(file);
      }

      function openExcelPreviewModal(fileName, rows) {
        const newCount = rows.filter((r) => !r.isUpdate).length;
        const updateCount = rows.filter((r) => r.isUpdate).length;

        els.excelModalTitle.textContent = `Pratinjau Import Excel — ${fileName}`;
        els.excelModalSubtitle.textContent = `Sheet aktif: ${rows.length} baris nasabah siap diproses.`;
        els.excelSummaryTotal.textContent = `${rows.length} Baris Terbaca`;
        els.excelSummaryNew.textContent = `${newCount} Nasabah Baru`;
        els.excelSummaryUpdate.textContent = `${updateCount} Update Eksisting`;

        els.excelPreviewTableBody.innerHTML = '';
        rows.forEach((item, idx) => {
          const r = item.record;
          const totalTunggakan = (Number(r.tunggakanPokok) || 0) + (Number(r.tunggakanBunga) || 0);
          const tr = document.createElement('tr');
          tr.className = 'hover:bg-slate-50 transition';
          tr.innerHTML = `
            <td class="px-3 py-2.5 align-top whitespace-nowrap">
              <button type="button" data-excel-load-idx="${idx}" class="px-2.5 py-1 rounded-lg text-[11px] font-bold bg-bkk-navy hover:bg-bkk-navyDark text-white transition cursor-pointer">
                Muat ke Form
              </button>
            </td>
            <td class="px-3 py-2.5 align-top whitespace-nowrap">
              ${
                item.isUpdate
                  ? `<span class="inline-block px-2 py-0.5 rounded-full text-[11px] font-bold bg-amber-100 text-amber-900 border border-amber-200">Update Eksisting</span>`
                  : `<span class="inline-block px-2 py-0.5 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-800 border border-emerald-200">Nasabah Baru</span>`
              }
            </td>
            <td class="px-3 py-2.5 align-top">
              <div class="font-bold text-slate-900">${escapeHtml(r.namaNasabah || '-')}</div>
              <div class="text-[11px] text-slate-500">${escapeHtml(r.alamatUsaha || r.alamatKtp || '-')}</div>
            </td>
            <td class="px-3 py-2.5 align-top whitespace-nowrap">
              <div class="font-mono text-xs font-semibold text-bkk-navy">${escapeHtml(r.noRekening || '-')}</div>
              <div class="text-[11px] text-slate-500">${escapeHtml(r.noTelpHp || '-')}</div>
            </td>
            <td class="px-3 py-2.5 align-top">
              <div class="font-semibold text-slate-800">${escapeHtml(r.produk || '-')}</div>
              <div class="text-[11px] text-slate-500">${escapeHtml(r.tglRealisasi || '-')} ${r.jangkaWaktu ? `• ${escapeHtml(r.jangkaWaktu)}` : ''}</div>
            </td>
            <td class="px-3 py-2.5 align-top text-right whitespace-nowrap">
              <div class="font-semibold text-slate-800">Plf: ${formatCurrency(r.plafond)}</div>
              <div class="text-[11px] font-bold text-bkk-emerald">Baki: ${formatCurrency(r.bakiDebet)}</div>
            </td>
            <td class="px-3 py-2.5 align-top text-right whitespace-nowrap">
              <div class="font-bold ${totalTunggakan > 0 ? 'text-red-700' : 'text-slate-600'}">${formatCurrency(totalTunggakan)}</div>
              <div class="text-[11px] text-slate-500">P: ${formatRupiah(r.tunggakanPokok)} / B: ${formatRupiah(r.tunggakanBunga)}</div>
            </td>
            <td class="px-3 py-2.5 align-top">
              <div class="font-semibold text-slate-800">${escapeHtml(r.petugasVisit || '-')}</div>
              <div class="text-[11px] text-slate-500">${escapeHtml(r.statusProspek || '-')} ${r.lokasiVisit ? `• ${escapeHtml(r.lokasiVisit)}` : ''}</div>
            </td>
          `;
          els.excelPreviewTableBody.appendChild(tr);
        });

        els.excelPreviewModal.classList.remove('hidden');
        els.excelPreviewModal.classList.add('flex');
      }

      function closeExcelPreviewModal() {
        els.excelPreviewModal.classList.add('hidden');
        els.excelPreviewModal.classList.remove('flex');
        pendingExcelRows = [];
      }

      function loadSingleExcelRowToForm(idx) {
        const item = pendingExcelRows[idx];
        if (!item || !item.record) return;

        const rec = { ...item.record };
        if (!item.isUpdate) {
          rec.id = null;
        }
        populateForm(rec);
        closeExcelPreviewModal();
        switchTab('form');
        window.scrollTo({ top: 0, behavior: 'smooth' });
        showToast(
          `Data nasabah "${rec.namaNasabah}" (${item.isUpdate ? 'Update Eksisting' : 'Baru'}) dimuat ke Form.`,
          'info'
        );
      }

      function applyPendingExcelImport() {
        if (!pendingExcelRows.length) {
          closeExcelPreviewModal();
          return;
        }

        const mode = els.excelApplyModeSelect.value;

        if (mode === 'LOAD_SELECTED_ONLY') {
          loadSingleExcelRowToForm(0);
          return;
        }

        let updatedCount = 0;
        let insertedCount = 0;
        let firstAppliedRecord = null;

        pendingExcelRows.forEach((item) => {
          const rec = { ...item.record };
          const existingIdx = visits.findIndex((v) => v.id === rec.id);

          if (existingIdx >= 0) {
            visits[existingIdx] = rec;
            updatedCount += 1;
          } else {
            const matchByData = findMatchingExistingVisit(rec.namaNasabah, rec.noRekening);
            if (matchByData) {
              const idxMatch = visits.findIndex((v) => v.id === matchByData.id);
              visits[idxMatch] = { ...matchByData, ...rec, id: matchByData.id, docNumber: matchByData.docNumber };
              updatedCount += 1;
            } else {
              visits.unshift(rec);
              insertedCount += 1;
            }
          }

          if (!firstAppliedRecord) {
            firstAppliedRecord = rec;
          }
        });

        saveVisitsToStorage();
        renderHistoryTable();

        if (mode === 'UPSERT_AND_LOAD_FIRST' && firstAppliedRecord) {
          populateForm(firstAppliedRecord);
          switchTab('form');
          window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        closeExcelPreviewModal();
        showToast(
          `Import selesai: ${insertedCount} nasabah baru ditambahkan, ${updatedCount} data eksisting diperbarui.`,
          'success'
        );
      }

      function setPhotoPreview(dataUrl) {
        currentPhotoDataUrl = dataUrl || '';
        if (currentPhotoDataUrl) {
          els.photoPreviewImg.src = currentPhotoDataUrl;
          els.photoPreviewWrap.classList.remove('hidden');
          els.clearPhotoBtn.classList.remove('hidden');
        } else {
          els.photoPreviewImg.src = 'https://placehold.co/600x320/0B2C5D/FDE68A?text=Bukti+Kunjungan+BKK';
          els.photoPreviewWrap.classList.add('hidden');
          els.clearPhotoBtn.classList.add('hidden');
        }
      }

      function handlePhotoFileChange(e) {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        if (file.size > 2.5 * 1024 * 1024) {
          showToast('Ukuran foto sebaiknya di bawah 2,5 MB agar penyimpanan tetap ringan.', 'warning');
        }
        const reader = new FileReader();
        reader.onload = (ev) => {
          setPhotoPreview(ev.target.result);
          if (!els.catatanFoto.value.trim()) {
            els.catatanFoto.value = `Lampiran: ${file.name}`;
          }
          showToast('Foto kunjungan berhasil dilampirkan.', 'success');
        };
        reader.onerror = () => showToast('Gagal membaca file gambar.', 'error');
        reader.readAsDataURL(file);
      }

      /* Format ringkasan laporan untuk WhatsApp */
      function buildWhatsappSummary(d) {
        const totalTunggakan = (Number(d.tunggakanPokok) || 0) + (Number(d.tunggakanBunga) || 0);
        const lines = [
          `*LAPORAN KUNJUNGAN & MARKETING*`,
          `*PT. BPR BKK JATENG (Perseroda)*`,
          `No. Dok: ${d.docNumber || '-'}`,
          `Tanggal/Waktu: ${d.tanggalVisit || '-'} ${d.waktuVisit || ''}`,
          `Lokasi: ${d.lokasiVisit || '-'}`,
          `Petugas Visit: ${d.petugasVisit || '-'}`,
          `------------------------------`,
          `Nama Nasabah: *${d.namaNasabah || '-'}*`,
          `No. Rek / HP: ${d.noRekening || '-'} / ${d.noTelpHp || '-'}`,
          `Produk: ${d.produk || '-'} | Plafond: ${formatCurrency(d.plafond)}`,
          `Baki Debet: ${formatCurrency(d.bakiDebet)}`,
          `Tunggakan: Pokok ${formatCurrency(d.tunggakanPokok)} | Bunga ${formatCurrency(d.tunggakanBunga)} (Total: ${formatCurrency(totalTunggakan)})`,
          `------------------------------`,
          `*MONITORING MARKETING*`,
          `Tipe: ${d.tipeKunjungan || '-'}`,
          `Kategori: ${d.kategoriTarget || '-'}`,
          `Status Prospek: *${d.statusProspek || '-'}*`,
          `Produk Tawaran: ${d.produkPenawaran || '-'} (${formatCurrency(d.potensiNominal)})`,
          `Tgl Follow-Up: ${d.tanggalFollowUp || '-'}`,
          `Rencana TL: ${d.rencanaTindakLanjut || '-'}`,
          `------------------------------`,
          `Komitmen Nasabah: ${d.hasilKomitmenNasabah || '-'}`,
          `Solusi/Catatan: ${d.hasilPermasalahanSolusi || d.hasilKondisiNasabah || '-'}`,
        ];
        if (d.koordinatGps) {
          lines.push(`GPS: ${d.koordinatGps}`);
        }
        return lines.join('\n');
      }

      function sendWhatsappMessage(data) {
        const text = buildWhatsappSummary(data);
        const url = `https://wa.me/?text=${encodeURIComponent(text)}`;
        window.open(url, '_blank', 'noopener,noreferrer');
      }

      /* Menyalin teks dengan document.execCommand('copy') agar aman di dalam iframe */
      function copyWhatsappText(data) {
        const text = buildWhatsappSummary(data);
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        try {
          document.execCommand('copy');
          showToast('Ringkasan WA berhasil disalin ke clipboard.', 'success');
        } catch {
          showToast('Gagal menyalin teks.', 'error');
        }
        document.body.removeChild(ta);
      }

      function getStatusBadgeClass(status) {
        switch (status) {
          case 'Minat Tinggi':
            return 'bg-amber-100 text-amber-800 border-amber-200';
          case 'Follow Up':
            return 'bg-blue-100 text-blue-800 border-blue-200';
          case 'Closing/Realisasi':
            return 'bg-emerald-100 text-emerald-800 border-emerald-200';
          case 'Tertunda/Ditolak':
            return 'bg-red-100 text-red-800 border-red-200';
          default:
            return 'bg-slate-100 text-slate-700 border-slate-200';
        }
      }

      function getFilteredVisits() {
        const kw = (els.searchKeyword.value || '').trim().toLowerCase();
        const tipe = els.filterTipeKunjungan.value;
        const status = els.filterStatusProspek.value;
        const tgl = els.filterTanggalVisit.value;

        return visits.filter((v) => {
          if (tipe !== 'ALL' && v.tipeKunjungan !== tipe) return false;
          if (status !== 'ALL' && v.statusProspek !== status) return false;
          if (tgl && v.tanggalVisit !== tgl) return false;
          if (kw) {
            const hay = [
              v.namaNasabah,
              v.noRekening,
              v.petugasVisit,
              v.lokasiVisit,
              v.produk,
              v.produkPenawaran,
              v.docNumber,
            ]
              .join(' ')
              .toLowerCase();
            if (!hay.includes(kw)) return false;
          }
          return true;
        });
      }

      function renderHistoryTable() {
        const filtered = getFilteredVisits();
        els.historyTableBody.innerHTML = '';

        if (filtered.length === 0) {
          els.historyEmptyState.classList.remove('hidden');
          return;
        }
        els.historyEmptyState.classList.add('hidden');

        filtered.forEach((v) => {
          const tr = document.createElement('tr');
          tr.className = 'hover:bg-slate-50/90 transition';
          tr.innerHTML = `
            <td class="px-4 py-3.5 align-top whitespace-nowrap">
              <div class="font-bold text-slate-800">${escapeHtml(v.tanggalVisit || '-')}</div>
              <div class="text-xs text-slate-500">${escapeHtml(v.waktuVisit || '')} • <span class="font-mono">${escapeHtml(v.docNumber || '')}</span></div>
            </td>
            <td class="px-4 py-3.5 align-top">
              <div class="font-bold text-bkk-navy">${escapeHtml(v.namaNasabah || '-')}</div>
              <div class="text-xs text-slate-600">${escapeHtml(v.produk || 'Tanpa Produk')} ${v.noRekening ? `• <span class="font-mono">${escapeHtml(v.noRekening)}</span>` : ''}</div>
            </td>
            <td class="px-4 py-3.5 align-top">
              <div class="font-semibold text-slate-800">${escapeHtml(v.petugasVisit || '-')}</div>
              <div class="text-xs text-slate-500 line-clamp-1">${escapeHtml(v.lokasiVisit || '-')}</div>
            </td>
            <td class="px-4 py-3.5 align-top space-y-1">
              <div class="text-xs font-semibold text-bkk-emerald">${escapeHtml(v.tipeKunjungan || '-')}</div>
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-bold border ${getStatusBadgeClass(v.statusProspek)}">
                ${escapeHtml(v.statusProspek || '-')}
              </span>
            </td>
            <td class="px-4 py-3.5 align-top text-right whitespace-nowrap">
              <div class="font-bold text-bkk-emerald">${formatCurrency(v.potensiNominal)}</div>
              <div class="text-[11px] text-slate-500">Baki: ${formatCurrency(v.bakiDebet)}</div>
            </td>
            <td class="px-4 py-3.5 align-top text-center whitespace-nowrap">
              <div class="inline-flex items-center gap-1">
                <button type="button" data-action="detail" data-id="${escapeHtml(v.id)}" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-blue-50 hover:bg-blue-100 text-bkk-navy transition cursor-pointer">Detail</button>
                <button type="button" data-action="edit" data-id="${escapeHtml(v.id)}" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-amber-50 hover:bg-amber-100 text-amber-800 transition cursor-pointer">Edit</button>
                <button type="button" data-action="delete" data-id="${escapeHtml(v.id)}" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-red-50 hover:bg-red-100 text-red-700 transition cursor-pointer">Hapus</button>
              </div>
            </td>
          `;
          els.historyTableBody.appendChild(tr);
        });
      }

      function openDetailModal(id) {
        const v = visits.find((item) => item.id === id);
        if (!v) return;
        activeDetailVisitId = v.id;

        els.detailModalTitle.textContent = `${v.namaNasabah || 'Nasabah'} — ${v.docNumber || ''}`;

        const agunanLines = Object.keys(STRIKE_GROUPS).map((g) => {
          const st = v.agunanStrike && v.agunanStrike[g] ? v.agunanStrike[g] : { struck: '', selected: '' };
          const labelMap = {
            agunan_dihuni: 'Penghunian',
            agunan_terawat: 'Perawatan',
            agunan_dikuasai: 'Penguasaan Fisik',
            agunan_milik: 'Kepemilikan',
            agunan_alih_fungsi: 'Alih Fungsi',
          };
          return `<li class="flex justify-between gap-2 text-xs py-1 border-b border-slate-100">
            <span class="font-semibold text-slate-600">${labelMap[g] || g}:</span>
            <span class="font-bold text-slate-800">${escapeHtml(st.selected || 'Belum dicoret')} ${st.struck ? `<span class="text-red-600 font-normal">(coret: ${escapeHtml(st.struck)})</span>` : ''}</span>
          </li>`;
        }).join('');

        const penyebabHtml = Array.isArray(v.penyebabCheck) && v.penyebabCheck.length
          ? v.penyebabCheck.map((p) => `<span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-slate-100 text-slate-800">${escapeHtml(p)}</span>`).join(' ')
          : '<span class="text-xs text-slate-400">Tidak ada checklist dipilih</span>';

        els.detailModalBody.innerHTML = `
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 bg-slate-50 p-4 rounded-xl border border-slate-200">
            <div><span class="text-xs text-slate-500 block">Tanggal &amp; Waktu</span><strong class="text-slate-900">${escapeHtml(v.tanggalVisit)} ${escapeHtml(v.waktuVisit)}</strong></div>
            <div><span class="text-xs text-slate-500 block">Petugas Visit</span><strong class="text-slate-900">${escapeHtml(v.petugasVisit)}</strong></div>
            <div><span class="text-xs text-slate-500 block">Lokasi</span><strong class="text-slate-900">${escapeHtml(v.lokasiVisit)}</strong></div>
            <div><span class="text-xs text-slate-500 block">No. Rekening / HP</span><strong class="text-slate-900">${escapeHtml(v.noRekening || '-')} / ${escapeHtml(v.noTelpHp || '-')}</strong></div>
            <div><span class="text-xs text-slate-500 block">Produk &amp; Plafond</span><strong class="text-slate-900">${escapeHtml(v.produk || '-')} (${formatCurrency(v.plafond)})</strong></div>
            <div><span class="text-xs text-slate-500 block">Baki Debet &amp; Tunggakan</span><strong class="text-slate-900">${formatCurrency(v.bakiDebet)} • Tunggakan: ${formatCurrency((v.tunggakanPokok || 0) + (v.tunggakanBunga || 0))}</strong></div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl border border-slate-200">
              <h4 class="text-xs font-bold uppercase tracking-wider text-bkk-navy mb-2">Kondisi Agunan &amp; Debitur</h4>
              <ul class="space-y-0.5">${agunanLines}</ul>
              <div class="mt-2.5 text-xs space-y-1">
                <div><strong>Kondisi Debitur:</strong> ${[v.debiturSehat ? 'Sehat' : '', v.debiturSakit ? 'Sakit' : ''].filter(Boolean).join(', ') || '-'}</div>
                <div><strong>Tujuan:</strong> ${[v.tujuanSesuai ? 'Sesuai' : '', v.tujuanTidakSesuai ? 'Tidak sesuai' : ''].filter(Boolean).join(', ') || '-'}</div>
              </div>
            </div>

            <div class="p-4 rounded-xl border border-teal-200 bg-teal-50/40 space-y-2">
              <h4 class="text-xs font-bold uppercase tracking-wider text-bkk-emerald">Monitoring Marketing</h4>
              <div class="text-xs"><strong>Tipe:</strong> ${escapeHtml(v.tipeKunjungan)}</div>
              <div class="text-xs"><strong>Kategori:</strong> ${escapeHtml(v.kategoriTarget)}</div>
              <div class="text-xs"><strong>Status:</strong> <span class="px-2 py-0.5 rounded-full font-bold border ${getStatusBadgeClass(v.statusProspek)}">${escapeHtml(v.statusProspek)}</span></div>
              <div class="text-xs"><strong>Produk Tawaran:</strong> ${escapeHtml(v.produkPenawaran || '-')} (${formatCurrency(v.potensiNominal)})</div>
              <div class="text-xs"><strong>Tanggal Follow-Up:</strong> ${escapeHtml(v.tanggalFollowUp || '-')}</div>
              <div class="text-xs"><strong>Rencana TL:</strong> ${escapeHtml(v.rencanaTindakLanjut || '-')}</div>
              ${v.koordinatGps ? `<div class="text-xs font-mono"><strong>GPS:</strong> ${escapeHtml(v.koordinatGps)}</div>` : ''}
            </div>
          </div>

          <div class="p-4 rounded-xl border border-slate-200 space-y-2.5 text-xs">
            <h4 class="font-bold uppercase tracking-wider text-bkk-navy">Hasil Kunjungan</h4>
            <div><strong class="block text-slate-700">1. Kondisi Nasabah Saat Ini:</strong><p class="mt-0.5 text-slate-800">${escapeHtml(v.hasilKondisiNasabah || '-')}</p></div>
            <div><strong class="block text-slate-700">2. Penyebab Penurunan Kemampuan Bayar:</strong><p class="mt-0.5 text-slate-800">${escapeHtml(v.hasilPenyebabPenurunan || '-')}</p><div class="flex flex-wrap gap-1.5 mt-1.5">${penyebabHtml}</div></div>
            <div><strong class="block text-slate-700">3. Permasalahan Tunggakan &amp; Solusi:</strong><p class="mt-0.5 text-slate-800">${escapeHtml(v.hasilPermasalahanSolusi || '-')}</p></div>
            <div><strong class="block text-slate-700">4. Komitmen Nasabah:</strong><p class="mt-0.5 text-slate-800">${escapeHtml(v.hasilKomitmenNasabah || '-')}</p></div>
            <div><strong class="block text-slate-700">5. Lain-lain:</strong><p class="mt-0.5 text-slate-800">${escapeHtml(v.hasilLainLain || '-')}</p></div>
          </div>

          ${v.fotoDataUrl ? `<div class="p-3 rounded-xl border border-slate-200"><p class="text-xs font-bold text-slate-700 mb-2">Bukti Foto: ${escapeHtml(v.catatanFoto || '')}</p><img src="${v.fotoDataUrl}" alt="Bukti kunjungan" onerror="this.onerror=null;this.src='https://placehold.co/600x320/0B2C5D/FDE68A?text=Bukti+Kunjungan+BKK';" class="w-full max-h-60 object-cover rounded-lg" /></div>` : ''}
        `;

        els.detailModal.classList.remove('hidden');
        els.detailModal.classList.add('flex');
      }

      function closeDetailModal() {
        els.detailModal.classList.add('hidden');
        els.detailModal.classList.remove('flex');
        activeDetailVisitId = null;
      }

      function exportToCsv() {
        if (!visits.length) {
          showToast('Tidak ada data kunjungan untuk diekspor.', 'warning');
          return;
        }
        const headers = [
          'No Dokumen', 'Tanggal Visit', 'Waktu', 'Lokasi', 'Petugas Visit',
          'Nama Nasabah', 'No Rekening', 'No Telp/HP', 'Alamat KTP', 'Alamat Usaha',
          'Produk', 'Tgl Realisasi', 'Plafond', 'Jangka Waktu', 'Angsuran/Bulan',
          'Baki Debet', 'Tunggakan Pokok', 'Tunggakan Bunga',
          'Tipe Kunjungan', 'Kategori Target', 'Status Prospek', 'Produk Ditawarkan',
          'Potensi Nominal', 'Tanggal Follow-Up', 'Rencana Tindak Lanjut',
          'Komitmen Nasabah', 'Permasalahan & Solusi', 'Koordinat GPS'
        ];

        const csvCell = (val) => {
          const s = String(val === null || val === undefined ? '' : val).replace(/"/g, '""');
          return `"${s}"`;
        };

        const rows = visits.map((v) => [
          v.docNumber, v.tanggalVisit, v.waktuVisit, v.lokasiVisit, v.petugasVisit,
          v.namaNasabah, v.noRekening, v.noTelpHp, v.alamatKtp, v.alamatUsaha,
          v.produk, v.tglRealisasi, v.plafond, v.jangkaWaktu, v.angsuranBulan,
          v.bakiDebet, v.tunggakanPokok, v.tunggakanBunga,
          v.tipeKunjungan, v.kategoriTarget, v.statusProspek, v.produkPenawaran,
          v.potensiNominal, v.tanggalFollowUp, v.rencanaTindakLanjut,
          v.hasilKomitmenNasabah, v.hasilPermasalahanSolusi, v.koordinatGps
        ].map(csvCell).join(','));

        const csvContent = '\uFEFF' + [headers.map(csvCell).join(','), ...rows].join('\n');
        const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `rekap-kunjungan-bkk-${getTodayDateString()}.csv`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        showToast('File CSV berhasil diunduh.', 'success');
      }

      function exportToJson() {
        if (!visits.length) {
          showToast('Tidak ada data kunjungan untuk diekspor.', 'warning');
          return;
        }
        const blob = new Blob([JSON.stringify(visits, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `rekap-kunjungan-bkk-${getTodayDateString()}.json`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        showToast('File JSON berhasil diunduh.', 'success');
      }

      function handleImportJson(e) {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          try {
            const imported = JSON.parse(ev.target.result);
            if (!Array.isArray(imported)) {
              showToast('Format JSON harus berupa array data kunjungan.', 'error');
              return;
            }
            const existingIds = new Set(visits.map((v) => v.id));
            let added = 0;
            imported.forEach((item) => {
              if (item && typeof item === 'object') {
                const copy = { ...item };
                if (!copy.id || existingIds.has(copy.id)) {
                  copy.id = `visit_imp_${Date.now()}_${Math.random().toString(36).slice(2, 7)}`;
                }
                visits.unshift(copy);
                added += 1;
              }
            });
            saveVisitsToStorage();
            renderHistoryTable();
            showToast(`${added} data kunjungan berhasil diimpor.`, 'success');
          } catch {
            showToast('File JSON tidak valid.', 'error');
          }
          e.target.value = '';
        };
        reader.readAsText(file);
      }

      async function handlePushWebhook() {
        const url = (els.webhookUrlInput.value || '').trim();
        localStorage.setItem(WEBHOOK_STORAGE_KEY, url);
        if (!url) {
          showToast('Masukkan Webhook URL terlebih dahulu.', 'warning');
          return;
        }
        const payloadData = getFilteredVisits();
        if (!payloadData.length) {
          showToast('Tidak ada data terfilter untuk dikirim.', 'warning');
          return;
        }
        try {
          await fetch(url, {
            method: 'POST',
            mode: 'no-cors',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              source: 'PT. BPR BKK JATENG (Perseroda)',
              exportedAt: new Date().toISOString(),
              total: payloadData.length,
              records: payloadData,
            }),
          });
          showToast(`Data (${payloadData.length} record) telah dikirim ke Webhook.`, 'success');
        } catch (err) {
          console.error('Webhook error:', err);
          showToast('Gagal mengirim data ke Webhook.', 'error');
        }
      }

      function switchTab(tabName) {
        if (tabName === 'form') {
          els.formView.classList.remove('hidden');
          els.historyView.classList.add('hidden');
          els.tabFormBtn.className = 'nav-tab inline-flex items-center gap-2 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-amber-400 text-slate-950 shadow-sm transition cursor-pointer';
          els.tabHistoryBtn.className = 'nav-tab inline-flex items-center gap-2 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-white/10 hover:bg-white/20 text-white transition cursor-pointer';
        } else {
          els.formView.classList.add('hidden');
          els.historyView.classList.remove('hidden');
          els.tabHistoryBtn.className = 'nav-tab inline-flex items-center gap-2 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-amber-400 text-slate-950 shadow-sm transition cursor-pointer';
          els.tabFormBtn.className = 'nav-tab inline-flex items-center gap-2 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-white/10 hover:bg-white/20 text-white transition cursor-pointer';
          renderHistoryTable();
        }
      }

      function bindEvents() {
        els.tabFormBtn.addEventListener('click', () => switchTab('form'));
        els.tabHistoryBtn.addEventListener('click', () => switchTab('history'));

        els.quickPrintBtn.addEventListener('click', () => {
          switchTab('form');
          setTimeout(() => window.print(), 120);
        });

        els.saveVisitBtn.addEventListener('click', () => handleSaveVisit(false));
        els.saveVisitBottomBtn.addEventListener('click', () => handleSaveVisit(false));
        els.saveAndNewBtn.addEventListener('click', () => handleSaveVisit(true));

        els.resetFormBtn.addEventListener('click', () => {
          openConfirm(
            'Reset Form Kunjungan',
            'Apakah Anda yakin ingin mengosongkan seluruh isian form saat ini?',
            () => {
              resetFormToDefault();
              showToast('Form telah direset.', 'info');
            }
          );
        });

        els.importExcelFormBtn.addEventListener('click', () => els.importExcelInput.click());
        els.importExcelHistoryBtn.addEventListener('click', () => els.importExcelInput.click());
        els.downloadTemplateExcelBtn.addEventListener('click', downloadExcelTemplate);
        els.downloadTemplateHistoryBtn.addEventListener('click', downloadExcelTemplate);
        els.importExcelInput.addEventListener('change', handleExcelFileSelect);

        els.closeExcelModalBtn.addEventListener('click', closeExcelPreviewModal);
        els.cancelExcelImportBtn.addEventListener('click', closeExcelPreviewModal);
        els.excelPreviewModal.addEventListener('click', (e) => {
          if (e.target === els.excelPreviewModal) closeExcelPreviewModal();
        });
        els.applyExcelImportBtn.addEventListener('click', applyPendingExcelImport);

        els.excelPreviewTableBody.addEventListener('click', (e) => {
          const btn = e.target.closest('button[data-excel-load-idx]');
          if (!btn) return;
          const idx = parseInt(btn.getAttribute('data-excel-load-idx'), 10);
          if (!Number.isNaN(idx)) {
            loadSingleExcelRowToForm(idx);
          }
        });

        if (els.quickLookupSearchInput) {
          els.quickLookupSearchInput.addEventListener('input', refreshQuickLookupNasabah);
        }
        if (els.quickLookupNasabahSelect) {
          els.quickLookupNasabahSelect.addEventListener('change', (e) => {
            const selectedId = e.target.value;
            if (!selectedId) return;
            const found = visits.find((v) => v.id === selectedId);
            if (found) {
              populateForm(found);
              showToast(`Data nasabah "${found.namaNasabah}" ditampilkan pada form.`, 'info');
            }
          });
        }

        els.fillSampleBtn.addEventListener('click', fillSampleData);

        els.copyWaBtn.addEventListener('click', () => {
          const data = collectFormData();
          if (!data.namaNasabah) {
            showToast('Isi Nama Nasabah terlebih dahulu untuk menyalin ringkasan WA.', 'warning');
            return;
          }
          copyWhatsappText(data);
        });

        els.sendWaBtn.addEventListener('click', () => {
          const data = collectFormData();
          if (!data.namaNasabah) {
            showToast('Isi Nama Nasabah terlebih dahulu untuk membuat ringkasan WA.', 'warning');
            return;
          }
          sendWhatsappMessage(data);
        });

        els.getGpsBtn.addEventListener('click', handleGetGps);
        els.fotoInput.addEventListener('change', handlePhotoFileChange);
        els.clearPhotoBtn.addEventListener('click', () => {
          els.fotoInput.value = '';
          setPhotoPreview('');
        });

        els.searchKeyword.addEventListener('input', renderHistoryTable);
        els.filterTipeKunjungan.addEventListener('change', renderHistoryTable);
        els.filterStatusProspek.addEventListener('change', renderHistoryTable);
        els.filterTanggalVisit.addEventListener('change', renderHistoryTable);
        els.resetFilterBtn.addEventListener('click', () => {
          els.searchKeyword.value = '';
          els.filterTipeKunjungan.value = 'ALL';
          els.filterStatusProspek.value = 'ALL';
          els.filterTanggalVisit.value = '';
          renderHistoryTable();
        });

        els.importJsonInput.addEventListener('change', handleImportJson);
        els.webhookUrlInput.addEventListener('change', () => {
          localStorage.setItem(WEBHOOK_STORAGE_KEY, els.webhookUrlInput.value.trim());
        });
        els.pushWebhookBtn.addEventListener('click', handlePushWebhook);

        els.historyTableBody.addEventListener('click', (e) => {
          const btn = e.target.closest('button[data-action]');
          if (!btn) return;
          const action = btn.getAttribute('data-action');
          const id = btn.getAttribute('data-id');
          const target = visits.find((item) => item.id === id);
          if (!target) return;

          if (action === 'detail') {
            openDetailModal(id);
          } else if (action === 'edit') {
            populateForm(target);
            switchTab('form');
            window.scrollTo({ top: 0, behavior: 'smooth' });
            showToast(`Data "${target.namaNasabah}" dimuat ke form untuk diedit.`, 'info');
          } else if (action === 'delete') {
            openConfirm(
              'Hapus Data Kunjungan',
              `Hapus kunjungan atas nama "${target.namaNasabah || 'Nasabah'}" (${target.docNumber || ''})?`,
              () => {
                visits = visits.filter((item) => item.id !== id);
                saveVisitsToStorage();
                renderHistoryTable();
                showToast('Data kunjungan berhasil dihapus.', 'success');
              }
            );
          }
        });

        els.closeDetailModalBtn.addEventListener('click', closeDetailModal);
        els.detailModal.addEventListener('click', (e) => {
          if (e.target === els.detailModal) closeDetailModal();
        });

        els.detailWaBtn.addEventListener('click', () => {
          const v = visits.find((item) => item.id === activeDetailVisitId);
          if (v) sendWhatsappMessage(v);
        });

        els.detailCopyWaBtn.addEventListener('click', () => {
          const v = visits.find((item) => item.id === activeDetailVisitId);
          if (v) copyWhatsappText(v);
        });

        els.detailLoadFormBtn.addEventListener('click', () => {
          const v = visits.find((item) => item.id === activeDetailVisitId);
          if (v) {
            populateForm(v);
            closeDetailModal();
            switchTab('form');
            window.scrollTo({ top: 0, behavior: 'smooth' });
            showToast(`Data "${v.namaNasabah}" dimuat ke form.`, 'info');
          }
        });

        els.detailPrintBtn.addEventListener('click', () => {
          const v = visits.find((item) => item.id === activeDetailVisitId);
          if (v) {
            populateForm(v);
            closeDetailModal();
            switchTab('form');
            setTimeout(() => window.print(), 150);
          }
        });

        els.exportCsvBtn.addEventListener('click', exportToCsv);
        els.exportJsonBtn.addEventListener('click', exportToJson);
        els.clearAllHistoryBtn.addEventListener('click', () => {
          if (!visits.length) {
            showToast('Riwayat kunjungan sudah kosong.', 'info');
            return;
          }
          openConfirm(
            'Hapus Semua Riwayat',
            'Tindakan ini akan menghapus seluruh data kunjungan tersimpan di perangkat ini. Lanjutkan?',
            () => {
              visits = [];
              saveVisitsToStorage();
              renderHistoryTable();
              showToast('Seluruh riwayat kunjungan telah dihapus.', 'success');
            }
          );
        });
      }

      window.addEventListener('DOMContentLoaded', () => {
        attachRupiahFormatting();
        initStrikeButtons();
        bindEvents();
        loadVisitsFromStorage();
        const savedWebhook = localStorage.getItem(WEBHOOK_STORAGE_KEY);
        if (savedWebhook) els.webhookUrlInput.value = savedWebhook;
        updateKpiAndBadges();
        resetFormToDefault();
        renderHistoryTable();
      });
    })();
  </script>
</body>
</html>
