# Uang Saku v2.1 — Struktur File Terpisah (`www/`)

Semua file di bawah ini sudah dipecah mengikuti struktur asli proyek Cordova/APK-mu (**100% offline**, tanpa CDN, tanpa library eksternal, tanpa `alert()`/`confirm()`). Karena menggunakan *namespace* klasik `window.UangSaku` (bukan ES Module), semua skrip aman dijalankan lewat protokol `file://` di WebView Android Cordova maupun browser biasa.

## Peta Folder `www/`
```text
www/
├── index.html
├── manifest.json
├── sw.js
├── css/
│   └── style.css
├── icons/                (pakai ikon yang sudah ada)
│   ├── icon.svg
│   ├── icon-192.png
│   └── icon-512.png
└── js/
    ├── i18n.js           (kamus bahasa ID/EN)
    ├── utils.js          (format Rp, XSS escape, toast, notifService Cordova)
    ├── storage.js        (LocalStorage, migrasi v1.2/v2.0 → v2.1, backup JSON)
    ├── stats.js          (statistik bulanan, Donut & Smooth Area SVG, share WA)
    └── app.js            (controller utama UI, numpad, target, Back Android)
```

> **Urutan `<script>` di `index.html` penting** (sudah diatur otomatis di bawah):
> `cordova.js` → `js/i18n.js` → `js/utils.js` → `js/storage.js` → `js/stats.js` → `js/app.js`.

---

## 1. `www/index.html`

```html
<!DOCTYPE html>
<html lang="id" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <meta name="theme-color" content="#0b2e52" id="metaThemeColor">
  <meta http-equiv="Content-Security-Policy" content="default-src 'self' data: blob:; style-src 'self' 'unsafe-inline'; script-src 'self' 'unsafe-inline'; img-src 'self' data: blob:;">
  <title>Uang Saku v2.1</title>
  <link rel="manifest" href="manifest.json">
  <link rel="icon" type="image/png" href="icons/icon-192.png">
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <!-- Decorative Ocean Glow Orbs -->
  <div class="ocean-orb ocean-orb-1" aria-hidden="true"></div>
  <div class="ocean-orb ocean-orb-2" aria-hidden="true"></div>

  <!-- Main Responsive App Shell -->
  <main class="app-shell">

    <!-- ======================== TAB: HOME ======================== -->
    <section id="tab-home" class="tab-view">
      <header class="page-header">
        <div class="brand-row">
          <div class="wallet-badge" aria-hidden="true">
            <svg width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 7a2 2 0 012-2h13a2 2 0 012 2v1h-4a3 3 0 000 6h4v3a2 2 0 01-2 2H5a2 2 0 01-2-2V7z"/>
              <path stroke-linecap="round" stroke-linejoin="round" d="M20 10h-4a1 1 0 000 4h4v-4z"/>
            </svg>
          </div>
          <div class="min-w-0">
            <h1 class="page-title" data-i18n="appName">Uang Saku</h1>
            <p class="page-subtitle truncate" id="homeDateSubtitle"></p>
          </div>
        </div>
        <button id="homeCategoriesBtn" type="button" class="icon-btn" aria-label="Kelola Kategori" data-i18n-title="categoriesTitle">
          <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <rect x="4" y="4" width="6.5" height="6.5" rx="1.6"/>
            <rect x="13.5" y="4" width="6.5" height="6.5" rx="1.6"/>
            <rect x="4" y="13.5" width="6.5" height="6.5" rx="1.6"/>
            <rect x="13.5" y="13.5" width="6.5" height="6.5" rx="1.6"/>
          </svg>
        </button>
      </header>

      <div class="split-layout">
        <!-- Left Column: Hero Balance + Search & Quick Filters -->
        <div class="sticky-col space-y-3">
          <div class="hero-balance-card">
            <div class="hero-balance-top">
              <div class="min-w-0">
                <p class="balance-label" data-i18n="currentBalance">Sisa Saldo Saat Ini</p>
                <p id="summaryBalance" class="balance-value tabular-nums">Rp0</p>
              </div>
              <button id="togglePrivacyBtn" type="button" class="hero-eye-btn" aria-label="Sembunyikan/Tampilkan nominal">
                <svg id="eyeIconOpen" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/>
                  <circle cx="12" cy="12" r="3"/>
                </svg>
                <svg id="eyeIconClosed" class="hidden" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.88 9.88l-3.29-3.29m7.532 7.532l3.29 3.29M3 3l18 18"/>
                </svg>
              </button>
            </div>

            <div class="hero-split-box">
              <div class="hero-split-item">
                <div class="hero-arrow-box out" aria-hidden="true">
                  <svg width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 5v14m0 0l-5-5m5 5l5-5"/>
                  </svg>
                </div>
                <div class="min-w-0">
                  <p class="hero-mini-label truncate" data-i18n="todayExpense">Keluar Hari Ini</p>
                  <p id="summaryTodayOut" class="hero-mini-val tabular-nums truncate">Rp0</p>
                </div>
              </div>

              <div class="hero-split-item">
                <div class="hero-arrow-box in" aria-hidden="true">
                  <svg width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 19V5m0 0l-5 5m5-5l5 5"/>
                  </svg>
                </div>
                <div class="min-w-0">
                  <p class="hero-mini-label truncate" data-i18n="todayIncome">Masuk Hari Ini</p>
                  <p id="summaryTodayIn" class="hero-mini-val tabular-nums truncate">Rp0</p>
                </div>
              </div>
            </div>

            <!-- Daily Budget Progress Bar (hidden if dailyBudget === 0) -->
            <div id="heroBudgetWrap" class="hero-budget-wrap hidden">
              <div class="hero-budget-meta">
                <span data-i18n="dailyBudgetLabel">Batas Harian</span>
                <span id="heroBudgetText" class="tabular-nums">0%</span>
              </div>
              <div class="hero-budget-track">
                <div id="heroBudgetFill" class="progress-fill" style="width: 0%;"></div>
              </div>
            </div>
          </div>

          <!-- Search Bar -->
          <div class="search-wrap">
            <span class="search-icon" aria-hidden="true">
              <svg width="17" height="17" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <circle cx="11" cy="11" r="7"/>
                <path stroke-linecap="round" d="M20 20l-3.5-3.5"/>
              </svg>
            </span>
            <input id="searchInput" type="text" class="glass-input search-input" data-i18n-placeholder="searchPlaceholder" placeholder="Cari catatan atau kategori...">
            <button id="searchClearBtn" type="button" class="search-clear hidden" aria-label="Hapus pencarian">✕</button>
          </div>

          <!-- Filter Chips Row -->
          <div class="filter-row" id="filterBar">
            <button type="button" class="btn-chip active" data-filter="all" data-i18n="filterAll">Semua</button>
            <button type="button" class="btn-chip" data-filter="today" data-i18n="filterToday">Hari Ini</button>
            <button type="button" class="btn-chip" data-filter="expense" data-i18n="typeExpense">Keluar</button>
            <button type="button" class="btn-chip" data-filter="income" data-i18n="typeIncome">Masuk</button>
            <select id="filterCategorySelect" class="btn-chip" aria-label="Filter kategori">
              <option value="">Kategori</option>
            </select>
          </div>
          <div id="activeCatChipWrap" class="hidden">
            <button id="clearActiveCatBtn" type="button" class="btn-chip active"></button>
          </div>
        </div>

        <!-- Right Column: History Transactions List -->
        <div class="split-right-gap space-y-3">
          <div class="section-head">
            <h2 class="section-title" data-i18n="historyTitle">Riwayat Transaksi</h2>
            <span id="historyCount" class="section-count tabular-nums">0 catatan</span>
          </div>
          <div id="transactionList" class="space-y-4"></div>
        </div>
      </div>
    </section>

    <!-- ======================== TAB: STATS ======================== -->
    <section id="tab-stats" class="tab-view hidden">
      <header class="page-header">
        <div>
          <h1 class="page-title" data-i18n="navStats">Statistik</h1>
          <p class="page-subtitle" data-i18n="statsSubtitle">Ringkasan bulanan & grafik interaktif</p>
        </div>
        <input type="month" id="statsMonthPicker" class="glass-input month-picker">
      </header>

      <div class="split-layout">
        <!-- Left Column: Totals, Smooth Area Chart & WhatsApp Share -->
        <div class="space-y-3">
          <div class="glass-card card-pad space-y-3">
            <div class="grid grid-2 gap-2">
              <div class="mini-stat">
                <p class="mini-stat-label"><span class="stat-dot stat-dot-in"></span><span data-i18n="totalIncome">Total Masuk</span></p>
                <p id="statsTotalIn" class="tabular-nums text-income stat-amount">Rp0</p>
              </div>
              <div class="mini-stat">
                <p class="mini-stat-label"><span class="stat-dot stat-dot-out"></span><span data-i18n="totalExpense">Total Keluar</span></p>
                <p id="statsTotalOut" class="tabular-nums text-expense stat-amount">Rp0</p>
              </div>
            </div>

            <div class="flex items-center justify-between stat-net-row">
              <span class="text-muted stat-net-label" data-i18n="netDiff">Selisih Bersih</span>
              <span id="statsNet" class="tabular-nums stat-net-val">Rp0</span>
            </div>

            <!-- 100% Offline Share Report to WhatsApp -->
            <button id="shareWhatsappBtn" type="button" class="btn-primary w-full">
              <svg width="17" height="17" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.25-1.38c1.45.79 3.08 1.21 4.74 1.21 5.46 0 9.91-4.45 9.91-9.91S17.5 2 12.04 2zm5.79 14.02c-.24.68-1.42 1.31-1.95 1.39-.5.08-1.13.11-1.82-.11-.42-.13-.96-.31-1.65-.61-2.9-1.25-4.79-4.18-4.93-4.37-.14-.2-1.18-1.57-1.18-2.99 0-1.42.74-2.12 1.01-2.41.26-.29.58-.36.77-.36h.55c.18 0 .42-.07.65.49.24.58.82 2 .89 2.15.07.14.12.31.02.5-.1.19-.14.31-.29.48-.14.17-.3.38-.43.51-.14.14-.29.29-.12.58.17.29.74 1.22 1.59 1.98 1.09.97 2.01 1.27 2.3 1.42.29.14.46.12.63-.07.17-.19.72-.84.91-1.13.19-.29.38-.24.65-.14.26.1 1.68.79 1.97.94.29.14.48.22.55.34.07.12.07.69-.17 1.37z"/>
              </svg>
              <span data-i18n="shareWhatsApp">Bagikan ke WhatsApp</span>
            </button>
          </div>

          <!-- Smooth Area / Spline Line Chart (Pure SVG) -->
          <div class="glass-card card-pad space-y-2">
            <div class="flex items-center justify-between gap-2">
              <h2 class="section-title card-sub-title" data-i18n="trendTitle">Tren Pengeluaran Harian</h2>
              <span class="text-muted hint-sm" data-i18n="tapToInspect">Sentuh titik</span>
            </div>
            <div class="area-chart-wrap" id="areaChartWrap">
              <div id="areaTooltip" class="chart-tooltip"></div>
              <div id="areaChartContainer"></div>
            </div>
          </div>
        </div>

        <!-- Right Column: Interactive Donut Chart & Category Breakdown -->
        <div class="split-right-gap glass-card card-pad space-y-3">
          <div class="flex items-center justify-between gap-2">
            <h2 class="section-title card-sub-title" data-i18n="expenseByCategory">Pengeluaran per Kategori</h2>
            <span class="text-muted hint-sm" data-i18n="tapDonutHint">Ketuk segmen</span>
          </div>
          <div class="donut-wrap">
            <div class="donut-svg-box">
              <div id="donutChartContainer"></div>
              <div class="donut-center">
                <span id="donutCenterLabel" class="donut-center-label truncate">Total</span>
                <span id="donutCenterVal" class="donut-center-val tabular-nums">Rp0</span>
                <span id="donutCenterPct" class="donut-center-pct"></span>
              </div>
            </div>
            <div id="statsCategoryList" class="w-full space-y-2"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================== TAB: GOALS ======================== -->
    <section id="tab-goals" class="tab-view hidden">
      <header class="page-header">
        <div>
          <h1 class="page-title" data-i18n="navGoals">Target Tabungan</h1>
          <p class="page-subtitle" data-i18n="goalsSubtitle">Celengan impian harianmu</p>
        </div>
        <button id="openAddGoalBtn" type="button" class="btn-primary btn-compact">
          <span>+</span>
          <span data-i18n="addGoal">Target Baru</span>
        </button>
      </header>
      <div id="goalsList" class="goals-grid space-y-3"></div>
    </section>

    <!-- ======================== TAB: SETTINGS ======================== -->
    <section id="tab-settings" class="tab-view hidden">
      <header class="page-header">
        <div>
          <h1 class="page-title" data-i18n="navSettings">Pengaturan</h1>
          <p class="page-subtitle" data-i18n="settingsSubtitle">Tema, bahasa, notifikasi & cadangan offline</p>
        </div>
      </header>

      <div class="settings-grid space-y-3">
        <!-- Appearance: ONLY Light & Dark (both permanent Liquid Glass Ocean Blue) -->
        <div class="glass-card card-pad-sm space-y-3">
          <div class="flex items-center justify-between gap-2">
            <div>
              <p class="setting-title" data-i18n="themeTitle">Mode Tampilan</p>
              <p class="text-muted setting-desc" data-i18n="themeSubtitle">Liquid Glass • Biru Laut</p>
            </div>
            <div class="pill-switch-box">
              <button type="button" id="themeLightBtn" class="btn-chip pill-switch-btn" data-i18n="themeLight">☀️ Light</button>
              <button type="button" id="themeDarkBtn" class="btn-chip pill-switch-btn" data-i18n="themeDark">🌙 Dark</button>
            </div>
          </div>

          <div class="setting-divider flex items-center justify-between gap-2">
            <div>
              <p class="setting-title" data-i18n="langTitle">Bahasa</p>
              <p class="text-muted setting-desc">Indonesia / English</p>
            </div>
            <div class="pill-switch-box">
              <button type="button" id="langIdBtn" class="btn-chip pill-switch-btn">ID</button>
              <button type="button" id="langEnBtn" class="btn-chip pill-switch-btn">EN</button>
            </div>
          </div>
        </div>

        <!-- Daily Budget & Custom Quick Amount -->
        <div class="glass-card card-pad-sm space-y-3">
          <div class="space-y-2">
            <p class="setting-title" data-i18n="dailyBudgetSettingTitle">Batas Pengeluaran Harian</p>
            <p class="text-muted setting-desc" data-i18n="dailyBudgetSettingDesc">Isi 0 untuk menonaktifkan indikator & peringatan batas.</p>
            <div class="flex gap-2">
              <input id="settingsDailyBudgetInput" type="number" min="0" inputmode="numeric" class="glass-input tabular-nums flex-1" placeholder="50000">
              <button id="saveDailyBudgetBtn" type="button" class="btn-primary shrink-0" data-i18n="save">Simpan</button>
            </div>
          </div>

          <div class="setting-divider space-y-2">
            <p class="setting-title" data-i18n="customQuickTitle">Slot Nominal Cepat Kustom</p>
            <p class="text-muted setting-desc" data-i18n="customQuickDesc">Tampil di numpad bersama +5rb s/d +50rb.</p>
            <div class="flex gap-2">
              <input id="settingsCustomAmountInput" type="number" min="0" inputmode="numeric" class="glass-input tabular-nums flex-1" placeholder="15000">
              <button id="saveCustomAmountBtn" type="button" class="btn-primary shrink-0" data-i18n="save">Simpan</button>
            </div>
          </div>
        </div>

        <!-- Custom Local Notifications System (PRD 3.5) -->
        <div class="glass-card card-pad-sm space-y-2 grid-span-full">
          <div class="flex items-center justify-between gap-2 notif-master-head">
            <div>
              <p class="setting-title setting-title-bold" data-i18n="notifMasterTitle">Notifikasi Lokal Kustom</p>
              <p id="notifEnvBadge" class="text-muted notif-env-text"></p>
            </div>
            <label class="switch" aria-label="Master Notifikasi">
              <input type="checkbox" id="notifMasterToggle">
              <span class="slider"></span>
            </label>
          </div>

          <div id="notifDetailsWrap">
            <!-- 1. Daily Reminder -->
            <div class="notif-row">
              <div class="flex items-center justify-between gap-2">
                <div>
                  <p class="notif-item-title" data-i18n="notifDailyTitle">Reminder Belum Mencatat Harian</p>
                  <p class="text-muted notif-item-desc" data-i18n="notifDailyDesc">Otomatis skip jika hari ini sudah ada catatan.</p>
                </div>
                <label class="switch"><input type="checkbox" id="notifDailyToggle"><span class="slider"></span></label>
              </div>
              <div class="notif-controls">
                <span class="text-muted notif-ctl-label" data-i18n="timeWord">Jam:</span>
                <input type="time" id="notifDailyTime" class="glass-input">
              </div>
            </div>

            <!-- 2. Recurring Income -->
            <div class="notif-row">
              <div class="flex items-center justify-between gap-2">
                <div>
                  <p class="notif-item-title" data-i18n="notifIncomeTitle">Pengingat Uang Saku Rutin</p>
                  <p class="text-muted notif-item-desc" data-i18n="notifIncomeDesc">Jadwal pemasukan harian, mingguan, atau bulanan.</p>
                </div>
                <label class="switch"><input type="checkbox" id="notifIncomeToggle"><span class="slider"></span></label>
              </div>
              <div class="notif-controls">
                <select id="notifIncomeCycle" class="glass-input">
                  <option value="daily" data-i18n="cycleDaily">Harian</option>
                  <option value="weekly" data-i18n="cycleWeekly">Mingguan</option>
                  <option value="monthly" data-i18n="cycleMonthly">Bulanan</option>
                </select>
                <input type="time" id="notifIncomeTime" class="glass-input">
              </div>
            </div>

            <!-- 3. Budget Alert -->
            <div class="notif-row">
              <div class="flex items-center justify-between gap-2">
                <div>
                  <p class="notif-item-title" data-i18n="notifBudgetTitle">Peringatan Batas Pengeluaran</p>
                  <p class="text-muted notif-item-desc" data-i18n="notifBudgetDesc">Notif saat menyentuh ambang peringatan & batas.</p>
                </div>
                <label class="switch"><input type="checkbox" id="notifBudgetToggle"><span class="slider"></span></label>
              </div>
              <div class="notif-controls">
                <span class="text-muted notif-ctl-label" data-i18n="warnAtLabel">Peringatan %:</span>
                <input type="number" min="10" max="100" id="notifWarnAt" class="glass-input tabular-nums pct-input">
                <span class="text-muted notif-ctl-label" data-i18n="limitAtLabel">Batas %:</span>
                <input type="number" min="20" max="200" id="notifLimitAt" class="glass-input tabular-nums pct-input">
              </div>
            </div>

            <!-- 4. Goal Milestone -->
            <div class="notif-row">
              <div class="flex items-center justify-between gap-2">
                <div>
                  <p class="notif-item-title" data-i18n="notifGoalTitle">Progres Target Tabungan</p>
                  <p class="text-muted notif-item-desc" data-i18n="notifGoalDesc">Kabar saat mencapai 25%, 50%, 75%, dan 100%.</p>
                </div>
                <label class="switch"><input type="checkbox" id="notifGoalToggle"><span class="slider"></span></label>
              </div>
            </div>

            <!-- 5. Backup Reminder -->
            <div class="notif-row">
              <div class="flex items-center justify-between gap-2">
                <div>
                  <p class="notif-item-title" data-i18n="notifBackupTitle">Pengingat Backup JSON Mingguan</p>
                  <p class="text-muted notif-item-desc" data-i18n="notifBackupDesc">Ingatkan cadangkan data setiap minggu.</p>
                </div>
                <label class="switch"><input type="checkbox" id="notifBackupToggle"><span class="slider"></span></label>
              </div>
              <div class="notif-controls">
                <select id="notifBackupDay" class="glass-input">
                  <option value="sunday" data-i18n="daySun">Minggu</option>
                  <option value="monday" data-i18n="dayMon">Senin</option>
                  <option value="tuesday" data-i18n="dayTue">Selasa</option>
                  <option value="wednesday" data-i18n="dayWed">Rabu</option>
                  <option value="thursday" data-i18n="dayThu">Kamis</option>
                  <option value="friday" data-i18n="dayFri">Jumat</option>
                  <option value="saturday" data-i18n="daySat">Sabtu</option>
                </select>
                <input type="time" id="notifBackupTime" class="glass-input">
              </div>
            </div>

            <div class="flex justify-between items-center gap-2 notif-actions">
              <button id="saveNotifBtn" type="button" class="btn-primary flex-1" data-i18n="saveNotifBtn">Terapkan Jadwal Notifikasi</button>
              <button id="testNotifBtn" type="button" class="btn-ghost shrink-0" data-i18n="testNotif">Tes</button>
            </div>
          </div>
        </div>

        <!-- Custom Categories Manager -->
        <div class="glass-card card-pad-sm space-y-3">
          <div class="flex items-center justify-between gap-2">
            <p class="setting-title" data-i18n="categoriesTitle">Kelola Kategori</p>
            <button id="openAddCategoryBtn" type="button" class="btn-chip text-accent">+ <span data-i18n="add">Tambah</span></button>
          </div>
          <div id="settingsCategoryList" class="flex flex-wrap gap-2"></div>
        </div>

        <!-- Offline Backup & Restore JSON (no CSV/PDF) -->
        <div class="glass-card card-pad-sm space-y-3">
          <div>
            <p class="setting-title" data-i18n="backupTitle">Data & Cadangan Offline</p>
            <p class="text-muted setting-desc" data-i18n="backupDesc">Export & Import .json (kompatibel v1.2, v2.0 & v2.1).</p>
          </div>
          <div class="grid grid-2 gap-2">
            <button id="exportJsonBtn" type="button" class="btn-primary" data-i18n="exportJson">Export JSON</button>
            <button id="importJsonBtn" type="button" class="btn-ghost" data-i18n="importJson">Import JSON</button>
          </div>
          <input id="importJsonFileInput" type="file" accept="application/json,.json" class="hidden">
        </div>
      </div>

      <!-- Creator Credit ONLY inside Settings -->
      <footer class="settings-footer text-center">
        <p id="settingsCreditText" class="text-muted credit-main">Uang Saku v2.1 • Dibuat oleh Dhnix</p>
        <p class="text-muted credit-sub">100% Offline • © Dhnix</p>
      </footer>
    </section>
  </main>

  <!-- ======================== FLOATING CAPSULE BOTTOM NAV ======================== -->
  <nav class="bottom-nav glass-nav" aria-label="Navigasi utama">
    <button type="button" class="nav-tab active" data-tab="home">
      <svg width="21" height="21" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 10.5L12 3l9 7.5V20a1 1 0 01-1 1h-5.5v-6.5h-5V21H4a1 1 0 01-1-1v-9.5z"/>
      </svg>
      <span data-i18n="navHome">Beranda</span>
    </button>

    <button type="button" class="nav-tab" data-tab="stats">
      <svg width="21" height="21" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M4 20h16M7 16v-5m5 5V6m5 10v-3"/>
      </svg>
      <span data-i18n="navStats">Statistik</span>
    </button>

    <!-- Mathematically Centered Floating + Button -->
    <div class="fab-wrap">
      <button id="openAddTxBtn" type="button" class="btn-primary fab-btn" aria-label="Tambah transaksi">
        <svg width="26" height="26" fill="none" stroke="currentColor" stroke-width="2.6" viewBox="0 0 24 24">
          <path stroke-linecap="round" d="M12 5v14M5 12h14"/>
        </svg>
      </button>
    </div>

    <button type="button" class="nav-tab" data-tab="goals">
      <svg width="21" height="21" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <circle cx="12" cy="12" r="8"/>
        <circle cx="12" cy="12" r="3"/>
      </svg>
      <span data-i18n="navGoals">Target</span>
    </button>

    <button type="button" class="nav-tab" data-tab="settings">
      <svg width="21" height="21" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M12 15.5a3.5 3.5 0 100-7 3.5 3.5 0 000 7z"/>
        <path stroke-linecap="round" stroke-linejoin="round" d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 11-2.83 2.83l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 11-4 0v-.09a1.65 1.65 0 00-1-1.51 1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 11-2.83-2.83l.06-.06a1.65 1.65 0 00.33-1.82 1.65 1.65 0 00-1.51-1H3a2 2 0 110-4h.09a1.65 1.65 0 001.51-1 1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 112.83-2.83l.06.06a1.65 1.65 0 001.82.33h.08a1.65 1.65 0 001-1.51V3a2 2 0 114 0v.09a1.65 1.65 0 001 1.51 1.65 1.65 0 001.82-.33l.06-.06a2 2 0 112.83 2.83l-.06.06a1.65 1.65 0 00-.33 1.82v.08a1.65 1.65 0 001.51 1H21a2 2 0 110 4h-.09a1.65 1.65 0 00-1.51 1z"/>
      </svg>
      <span data-i18n="navSettings">Pengaturan</span>
    </button>
  </nav>

  <!-- ======================== BOTTOM SHEET: ADD/EDIT TRANSACTION + CUSTOM NUMPAD ======================== -->
  <div id="txSheet" class="sheet-overlay" role="dialog" aria-modal="true" aria-labelledby="txSheetTitle">
    <div class="sheet-panel glass-sheet tx-sheet-panel">
      <div class="sheet-handle"></div>
      <div class="sheet-header">
        <h2 id="txSheetTitle" class="sheet-title" data-i18n="addTransaction">Catat Transaksi</h2>
        <button type="button" class="icon-btn icon-btn-sm close-sheet" data-close="txSheet" aria-label="Tutup">✕</button>
      </div>

      <div class="tx-split-form">
        <!-- Left: Type, Amount Display, Category, Note, Time, Save/Delete -->
        <div class="space-y-3">
          <div class="seg-toggle">
            <button type="button" id="txTypeExpenseBtn" class="seg-btn active-expense" data-i18n="typeExpense">Keluar</button>
            <button type="button" id="txTypeIncomeBtn" class="seg-btn" data-i18n="typeIncome">Masuk</button>
          </div>

          <div class="space-y-1">
            <label class="form-label" data-i18n="amountLabel">Nominal (Rp)</label>
            <div id="txAmountDisplayBtn" class="numpad-display" role="button" tabindex="0" aria-label="Nominal">
              <span class="numpad-prefix">Rp</span>
              <span id="txAmountFormatted" class="tabular-nums">0</span>
            </div>
            <!-- Readonly input preventing Android system keyboard -->
            <input id="txAmountRaw" type="text" readonly inputmode="none" class="hidden" value="0">
          </div>

          <div class="space-y-2">
            <div class="flex items-center justify-between">
              <label class="form-label" data-i18n="categoryLabel">Kategori</label>
              <button id="txQuickAddCatBtn" type="button" class="btn-chip chip-mini text-accent">+ <span data-i18n="add">Tambah</span></button>
            </div>
            <div id="txCategoryPicker" class="flex flex-wrap gap-2"></div>
          </div>

          <div class="space-y-1">
            <label class="form-label" for="txNoteInput" data-i18n="noteLabel">Catatan (Opsional)</label>
            <input id="txNoteInput" type="text" class="glass-input" data-i18n-placeholder="notePlaceholder" placeholder="Misal: Es teh manis kantin">
          </div>

          <div class="space-y-1">
            <label class="form-label" for="txDateTimeInput" data-i18n="timeLabel">Waktu Transaksi</label>
            <input id="txDateTimeInput" type="datetime-local" class="glass-input">
          </div>

          <!-- Inline Delete Confirmation (no confirm()) -->
          <div id="txDeleteConfirmBox" class="confirm-strip hidden">
            <span data-i18n="confirmDeleteTx">Hapus catatan ini?</span>
            <div class="flex gap-2">
              <button id="txCancelDeleteBtn" type="button" class="btn-chip chip-xs" data-i18n="cancel">Batal</button>
              <button id="txConfirmDeleteBtn" type="button" class="btn-chip chip-xs chip-danger" data-i18n="delete">Hapus</button>
            </div>
          </div>

          <div class="flex gap-2">
            <button id="txDeleteBtn" type="button" class="btn-danger-soft hidden" data-i18n="delete">Hapus</button>
            <button id="txSaveBtn" type="button" class="btn-primary flex-1" data-i18n="save">Simpan</button>
          </div>
        </div>

        <!-- Right: Presets + Custom Numpad (Never triggers Android system keyboard!) -->
        <div class="split-right-gap space-y-2">
          <div id="txQuickPresetsBar" class="filter-row"></div>
          <div class="numpad-grid" id="txNumpad">
            <button type="button" class="numpad-key" data-key="1">1</button>
            <button type="button" class="numpad-key" data-key="2">2</button>
            <button type="button" class="numpad-key" data-key="3">3</button>
            <button type="button" class="numpad-key" data-key="4">4</button>
            <button type="button" class="numpad-key" data-key="5">5</button>
            <button type="button" class="numpad-key" data-key="6">6</button>
            <button type="button" class="numpad-key" data-key="7">7</button>
            <button type="button" class="numpad-key" data-key="8">8</button>
            <button type="button" class="numpad-key" data-key="9">9</button>
            <button type="button" class="numpad-key fn" data-key="000">000</button>
            <button type="button" class="numpad-key" data-key="0">0</button>
            <button type="button" class="numpad-key fn" data-key="back" aria-label="Hapus satu digit">⌫</button>
            <button type="button" class="numpad-key clear" data-key="clear">C</button>
            <button type="button" class="numpad-key ok" data-key="ok">OK</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ======================== BOTTOM SHEET: ADD/EDIT GOAL ======================== -->
  <div id="goalSheet" class="sheet-overlay" role="dialog" aria-modal="true" aria-labelledby="goalSheetTitle">
    <div class="sheet-panel glass-sheet space-y-3">
      <div class="sheet-handle"></div>
      <div class="sheet-header">
        <h2 class="sheet-title" id="goalSheetTitle" data-i18n="addGoal">Target Baru</h2>
        <button type="button" class="icon-btn icon-btn-sm close-sheet" data-close="goalSheet" aria-label="Tutup">✕</button>
      </div>
      <div class="emoji-name-grid">
        <input id="goalEmojiInput" type="text" maxlength="4" class="glass-input emoji-input" value="🎯">
        <input id="goalTitleInput" type="text" class="glass-input" data-i18n-placeholder="goalNamePlaceholder" placeholder="Nama target (misal: Headset)">
      </div>
      <div class="flex gap-2">
        <input id="goalTargetInput" type="number" min="0" inputmode="numeric" class="glass-input flex-1 tabular-nums input-bold" data-i18n-placeholder="goalTargetPlaceholder" placeholder="Target nominal (Rp)">
        <button id="goalTargetTripleZeroBtn" type="button" class="btn-ghost shrink-0 text-accent">000</button>
      </div>
      <input id="goalNoteInput" type="text" class="glass-input" data-i18n-placeholder="goalNotePlaceholder" placeholder="Catatan / tenggat opsional">
      <button id="goalSaveBtn" type="button" class="btn-primary w-full" data-i18n="save">Simpan</button>
    </div>
  </div>

  <!-- ======================== BOTTOM SHEET: ADJUST GOAL (+ NABUNG / TARIK) ======================== -->
  <div id="goalAdjustSheet" class="sheet-overlay" role="dialog" aria-modal="true" aria-labelledby="goalAdjustTitle">
    <div class="sheet-panel glass-sheet space-y-3">
      <div class="sheet-handle"></div>
      <div class="sheet-header">
        <h2 class="sheet-title" id="goalAdjustTitle">Target</h2>
        <button type="button" class="icon-btn icon-btn-sm close-sheet" data-close="goalAdjustSheet" aria-label="Tutup">✕</button>
      </div>
      <div class="seg-toggle">
        <button type="button" id="goalAdjDepositBtn" class="seg-btn active-income" data-i18n="deposit">+ Nabung</button>
        <button type="button" id="goalAdjWithdrawBtn" class="seg-btn" data-i18n="withdraw">Tarik</button>
      </div>
      <div class="numpad-display" role="button" tabindex="0">
        <span class="numpad-prefix">Rp</span>
        <span id="goalAdjFormatted" class="tabular-nums">0</span>
      </div>
      <div class="numpad-grid" id="goalNumpad">
        <button type="button" class="numpad-key" data-key="1">1</button>
        <button type="button" class="numpad-key" data-key="2">2</button>
        <button type="button" class="numpad-key" data-key="3">3</button>
        <button type="button" class="numpad-key" data-key="4">4</button>
        <button type="button" class="numpad-key" data-key="5">5</button>
        <button type="button" class="numpad-key" data-key="6">6</button>
        <button type="button" class="numpad-key" data-key="7">7</button>
        <button type="button" class="numpad-key" data-key="8">8</button>
        <button type="button" class="numpad-key" data-key="9">9</button>
        <button type="button" class="numpad-key fn" data-key="000">000</button>
        <button type="button" class="numpad-key" data-key="0">0</button>
        <button type="button" class="numpad-key fn" data-key="back" aria-label="Hapus satu digit">⌫</button>
        <button type="button" class="numpad-key clear" data-key="clear">C</button>
        <button type="button" class="numpad-key ok" data-key="ok" data-i18n="save">Simpan</button>
      </div>
    </div>
  </div>

  <!-- ======================== BOTTOM SHEET: ADD CATEGORY ======================== -->
  <div id="categorySheet" class="sheet-overlay" role="dialog" aria-modal="true" aria-labelledby="catSheetTitle">
    <div class="sheet-panel glass-sheet space-y-3">
      <div class="sheet-handle"></div>
      <div class="sheet-header">
        <h2 class="sheet-title" id="catSheetTitle" data-i18n="addCategory">Tambah Kategori</h2>
        <button type="button" class="icon-btn icon-btn-sm close-sheet" data-close="categorySheet" aria-label="Tutup">✕</button>
      </div>
      <div class="emoji-name-grid">
        <input id="catEmojiInput" type="text" maxlength="4" class="glass-input emoji-input" value="🛍️">
        <input id="catNameInput" type="text" class="glass-input" data-i18n-placeholder="catNamePlaceholder" placeholder="Nama kategori">
      </div>
      <button id="catSaveBtn" type="button" class="btn-primary w-full" data-i18n="save">Simpan</button>
    </div>
  </div>

  <!-- Toast Message -->
  <div id="toast" class="toast" role="status" aria-live="polite"></div>

  <!-- Cordova bridge (automatically injected when built as APK) -->
  <script src="cordova.js"></script>
  <!-- Modular Offline Scripts (Load Order Matters) -->
  <script src="js/i18n.js"></script>
  <script src="js/utils.js"></script>
  <script src="js/storage.js"></script>
  <script src="js/stats.js"></script>
  <script src="js/app.js"></script>
</body>
</html>
```

---

## 2. `www/css/style.css`

```css
/* =====================================================================
   UANG SAKU v2.1 — 100% OFFLINE LIQUID GLASS (OCEAN BLUE)
   Pure CSS3, Zero CDN, Zero External Fonts.
   Settings ONLY has Light & Dark. Both use permanent Liquid Glass.
   ===================================================================== */
:root,
[data-theme="dark"] {
  --bg-gradient: radial-gradient(circle at 14% 8%, #1e6fb8 0%, #0d3b66 42%, #071e36 84%, #041222 100%);
  --orb-1: rgba(56, 189, 248, 0.28);
  --orb-2: rgba(14, 165, 233, 0.22);
  --glass-bg: rgba(12, 48, 86, 0.56);
  --glass-bg-elevated: rgba(14, 58, 102, 0.90);
  --item-bg: rgba(9, 36, 66, 0.64);
  --item-bg-hover: rgba(16, 56, 98, 0.78);
  --glass-border: rgba(186, 230, 253, 0.24);
  --glass-highlight: inset 0 1px 0 rgba(255, 255, 255, 0.26);
  --glass-shadow: 0 12px 32px rgba(2, 12, 27, 0.36);
  --text-main: #f0f9ff;
  --text-muted: rgba(208, 235, 255, 0.74);
  --accent: #38bdf8;
  --accent-strong: #0ea5e9;
  --accent-soft: rgba(56, 189, 248, 0.20);
  --income: #34d399;
  --income-bg: rgba(52, 211, 153, 0.16);
  --expense: #fb7185;
  --expense-bg: rgba(251, 113, 133, 0.16);
  --warn: #fbbf24;
  --neutral-bg: rgba(148, 163, 184, 0.18);
  --nav-bg: rgba(8, 34, 62, 0.80);
  --input-bg: rgba(4, 24, 46, 0.52);
  --sheet-bg: rgba(9, 35, 64, 0.94);
  --bar-track: rgba(255, 255, 255, 0.14);
  --chart-grid: rgba(186, 230, 253, 0.12);
}

[data-theme="light"] {
  --bg-gradient: radial-gradient(circle at 18% 10%, #e0f2fe 0%, #bae6fd 38%, #7dd3fc 76%, #38bdf8 100%);
  --orb-1: rgba(255, 255, 255, 0.68);
  --orb-2: rgba(14, 165, 233, 0.20);
  --glass-bg: rgba(255, 255, 255, 0.62);
  --glass-bg-elevated: rgba(255, 255, 255, 0.90);
  --item-bg: rgba(255, 255, 255, 0.62);
  --item-bg-hover: rgba(255, 255, 255, 0.82);
  --glass-border: rgba(255, 255, 255, 0.80);
  --glass-highlight: inset 0 1.5px 0 rgba(255, 255, 255, 0.92);
  --glass-shadow: 0 10px 28px rgba(3, 105, 161, 0.14);
  --text-main: #082f49;
  --text-muted: rgba(12, 74, 110, 0.76);
  --accent: #0284c7;
  --accent-strong: #0369a1;
  --accent-soft: rgba(2, 132, 199, 0.14);
  --income: #059669;
  --income-bg: rgba(16, 185, 129, 0.14);
  --expense: #e11d48;
  --expense-bg: rgba(244, 63, 94, 0.13);
  --warn: #d97706;
  --neutral-bg: rgba(12, 74, 110, 0.10);
  --nav-bg: rgba(240, 249, 255, 0.84);
  --input-bg: rgba(255, 255, 255, 0.74);
  --sheet-bg: rgba(240, 249, 255, 0.95);
  --bar-track: rgba(2, 132, 199, 0.14);
  --chart-grid: rgba(2, 132, 199, 0.14);
}

* {
  box-sizing: border-box;
  -webkit-tap-highlight-color: transparent;
}

html, body {
  margin: 0;
  padding: 0;
  min-height: 100%;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, sans-serif;
  background: var(--bg-gradient);
  background-attachment: fixed;
  color: var(--text-main);
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

button, input, select {
  font-family: inherit;
  touch-action: manipulation;
}

button { cursor: pointer; }

/* Decorative ocean orbs */
.ocean-orb {
  position: fixed;
  border-radius: 9999px;
  filter: blur(56px);
  pointer-events: none;
  z-index: 0;
}
.ocean-orb-1 { width: 260px; height: 260px; top: -60px; left: -60px; background: var(--orb-1); }
.ocean-orb-2 { width: 280px; height: 280px; bottom: 50px; right: -80px; background: var(--orb-2); }

/* Performance-safe Liquid Glass: blur ONLY on major surfaces */
.glass-card {
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  box-shadow: var(--glass-highlight), var(--glass-shadow);
  backdrop-filter: blur(18px) saturate(150%);
  -webkit-backdrop-filter: blur(18px) saturate(150%);
  border-radius: 24px;
}

.glass-nav {
  background: var(--nav-bg);
  border: 1px solid var(--glass-border);
  box-shadow: var(--glass-highlight), 0 14px 36px rgba(2, 12, 27, 0.42);
  backdrop-filter: blur(20px) saturate(160%);
  -webkit-backdrop-filter: blur(20px) saturate(160%);
}

.glass-sheet {
  background: var(--sheet-bg);
  border-top: 1px solid var(--glass-border);
  box-shadow: var(--glass-highlight), 0 -14px 36px rgba(2, 12, 27, 0.34);
  backdrop-filter: blur(22px) saturate(165%);
  -webkit-backdrop-filter: blur(22px) saturate(165%);
}

/* Long list items use lightweight semi-transparent solid (NO blur = 60fps scroll) */
.glass-item {
  background: var(--item-bg);
  border: 1px solid var(--glass-border);
  border-radius: 18px;
}

@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .glass-card, .glass-nav, .glass-sheet {
    background: var(--glass-bg-elevated);
  }
}

/* Layout Shell */
.app-shell {
  position: relative;
  z-index: 10;
  width: 100%;
  max-width: 520px;
  margin: 0 auto;
  min-height: 100vh;
  padding: 16px 16px calc(132px + env(safe-area-inset-bottom, 0px));
}

.tab-view {
  display: block;
  animation: fadeIn 200ms cubic-bezier(0.22, 1, 0.36, 1);
}
.tab-view.hidden { display: none !important; }

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(6px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Utility Classes */
.flex { display: flex; }
.flex-col { flex-direction: column; }
.flex-wrap { flex-wrap: wrap; }
.flex-1 { flex: 1 1 0%; }
.shrink-0 { flex-shrink: 0; }
.items-center { align-items: center; }
.items-start { align-items: flex-start; }
.justify-between { justify-content: space-between; }
.justify-center { justify-content: center; }
.grid { display: grid; }
.grid-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.grid-span-full { grid-column: 1 / -1; }
.gap-1 { gap: 4px; }
.gap-2 { gap: 8px; }
.gap-3 { gap: 12px; }
.space-y-1 > * + * { margin-top: 4px; }
.space-y-2 > * + * { margin-top: 8px; }
.space-y-3 > * + * { margin-top: 12px; }
.space-y-4 > * + * { margin-top: 16px; }
.min-w-0 { min-width: 0; }
.w-full { width: 100%; }
.hidden { display: none !important; }
.truncate { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.tabular-nums { font-variant-numeric: tabular-nums; }
.text-center { text-align: center; }
.text-left { text-align: left; }
.text-right { text-align: right; }

.text-main { color: var(--text-main); }
.text-muted { color: var(--text-muted); }
.text-income { color: var(--income); }
.text-expense { color: var(--expense); }
.text-accent { color: var(--accent); }
.bg-income-soft { background: var(--income-bg); }
.bg-expense-soft { background: var(--expense-bg); }
.bg-accent-soft { background: var(--accent-soft); }

/* Header */
.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 0 2px;
  margin-bottom: 14px;
}
.brand-row {
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 0;
}
.page-title {
  margin: 0;
  font-size: 20px;
  font-weight: 800;
  letter-spacing: -0.02em;
  line-height: 1.15;
}
.page-subtitle {
  margin: 2px 0 0;
  font-size: 12px;
  color: var(--text-muted);
}

/* Card Paddings & Typography Helpers */
.card-pad { padding: 18px; }
.card-pad-sm { padding: 14px; }
.card-sub-title { font-size: 14px; }
.hint-sm { font-size: 11px; }
.form-label { font-size: 11.5px; font-weight: 700; color: var(--text-muted); display: block; }
.input-bold { font-weight: 800; }
.emoji-name-grid { display: grid; grid-template-columns: 74px minmax(0, 1fr); gap: 8px; }
.emoji-input { text-align: center; font-size: 20px; }
.month-picker { width: auto; min-height: 40px; padding: 6px 12px; font-size: 13px; font-weight: 700; }

/* Solid Ocean Blue Hero Balance Card */
.hero-balance-card {
  background: linear-gradient(135deg, #0d6ea8 0%, #094f80 58%, #07385e 100%);
  border: 1px solid rgba(186, 230, 253, 0.28);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.28), 0 14px 32px rgba(2, 12, 27, 0.34);
  border-radius: 26px;
  padding: 20px;
  position: relative;
  color: #f0f9ff;
}
[data-theme="light"] .hero-balance-card {
  background: linear-gradient(135deg, #0284c7 0%, #0369a1 60%, #075985 100%);
  border-color: rgba(255, 255, 255, 0.45);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.42), 0 14px 28px rgba(3, 105, 161, 0.26);
}
.hero-balance-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
}
.hero-eye-btn {
  width: 40px;
  height: 40px;
  border-radius: 13px;
  border: 1px solid rgba(255, 255, 255, 0.24);
  background: rgba(255, 255, 255, 0.14);
  color: #ffffff;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: transform 160ms cubic-bezier(0.22, 1, 0.36, 1), background 160ms;
}
.hero-eye-btn:active { transform: scale(0.92); background: rgba(255, 255, 255, 0.24); }
.balance-label {
  margin: 0;
  font-size: 12.5px;
  font-weight: 600;
  color: rgba(224, 242, 254, 0.88);
}
.balance-value {
  margin: 6px 0 0;
  font-size: 34px;
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1.12;
  color: #ffffff;
}
.hero-split-box {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-top: 18px;
  padding: 13px 14px;
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.18);
}
.hero-split-item {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
}
.hero-split-item + .hero-split-item {
  padding-left: 12px;
  border-left: 1px solid rgba(255, 255, 255, 0.18);
}
.hero-arrow-box {
  width: 34px;
  height: 34px;
  border-radius: 11px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  background: rgba(255, 255, 255, 0.16);
}
.hero-arrow-box.out { color: #fda4af; }
.hero-arrow-box.in { color: #6ee7b7; }
.hero-mini-label {
  margin: 0;
  font-size: 11px;
  font-weight: 600;
  color: rgba(224, 242, 254, 0.84);
}
.hero-mini-val {
  margin: 2px 0 0;
  font-size: 15px;
  font-weight: 800;
  color: #ffffff;
}
.hero-budget-wrap {
  margin-top: 14px;
  padding-top: 12px;
  border-top: 1px solid rgba(255, 255, 255, 0.16);
}
.hero-budget-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  font-size: 11.5px;
  font-weight: 600;
  color: rgba(224, 242, 254, 0.90);
  margin-bottom: 6px;
}
.hero-budget-track {
  width: 100%;
  height: 8px;
  border-radius: 9999px;
  background: rgba(255, 255, 255, 0.18);
  overflow: hidden;
}

.wallet-badge {
  width: 42px;
  height: 42px;
  border-radius: 14px;
  background: linear-gradient(135deg, #38bdf8 0%, #0284c7 100%);
  border: 1px solid rgba(255, 255, 255, 0.35);
  color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  box-shadow: 0 6px 16px rgba(2, 132, 199, 0.35);
}

.section-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 4px 2px 0;
}
.section-title {
  margin: 0;
  font-size: 15px;
  font-weight: 800;
  color: var(--text-main);
}
.section-count {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-muted);
}

.mini-stat {
  padding: 12px;
  border-radius: 16px;
  background: var(--item-bg);
  border: 1px solid var(--glass-border);
}
.mini-stat-label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
  color: var(--text-muted);
  margin: 0 0 4px;
}
.stat-dot { width: 8px; height: 8px; border-radius: 50%; display: inline-block; }
.stat-dot-in { background: var(--income); }
.stat-dot-out { background: var(--expense); }
.stat-amount { margin: 0; font-size: 17px; font-weight: 800; }
.stat-net-row { padding: 2px 4px; }
.stat-net-label { font-size: 12.5px; font-weight: 600; }
.stat-net-val { font-size: 16px; font-weight: 800; }

/* Buttons */
.icon-btn {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  border: 1px solid var(--glass-border);
  background: var(--item-bg);
  color: var(--text-main);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: transform 150ms cubic-bezier(0.22, 1, 0.36, 1), background 150ms;
}
.icon-btn-sm { width: 38px; height: 38px; }
.icon-btn:active { transform: scale(0.94); background: var(--item-bg-hover); }

.btn-primary {
  min-height: 44px;
  padding: 10px 18px;
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.34);
  background: linear-gradient(135deg, #38bdf8 0%, #0284c7 100%);
  color: #ffffff;
  font-size: 13px;
  font-weight: 700;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.4), 0 8px 20px rgba(2, 132, 199, 0.32);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  transition: transform 160ms cubic-bezier(0.22, 1, 0.36, 1), opacity 180ms;
}
.btn-compact { min-height: 40px; padding: 8px 14px; font-size: 12.5px; }
.btn-primary:active { transform: scale(0.97); }

.btn-ghost {
  min-height: 44px;
  padding: 10px 14px;
  border-radius: 16px;
  border: 1px solid var(--glass-border);
  background: var(--item-bg);
  color: var(--text-main);
  font-size: 13px;
  font-weight: 700;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  transition: transform 160ms cubic-bezier(0.22, 1, 0.36, 1);
}
.btn-ghost:active { transform: scale(0.97); }

.btn-danger-soft {
  min-height: 44px;
  padding: 10px 14px;
  border-radius: 16px;
  border: 1px solid rgba(251, 113, 133, 0.32);
  background: var(--expense-bg);
  color: var(--expense);
  font-size: 13px;
  font-weight: 700;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
}

.btn-chip {
  min-height: 38px;
  padding: 6px 14px;
  border-radius: 9999px;
  border: 1px solid var(--glass-border);
  background: var(--item-bg);
  color: var(--text-main);
  font-size: 12px;
  font-weight: 700;
  white-space: nowrap;
  transition: transform 150ms cubic-bezier(0.22, 1, 0.36, 1), background 150ms;
}
.chip-mini { min-height: 28px; padding: 2px 10px; font-size: 11px; }
.chip-xs { min-height: 30px; padding: 4px 10px; font-size: 11.5px; }
.chip-danger { background: #e11d48; color: #ffffff; border: none; }
.btn-chip.active {
  background: linear-gradient(135deg, #38bdf8 0%, #0284c7 100%);
  color: #ffffff;
  border-color: rgba(255, 255, 255, 0.42);
  box-shadow: 0 4px 12px rgba(2, 132, 199, 0.28);
}
.btn-chip:active { transform: scale(0.95); }

/* Floating Capsule Bottom Navigation Bar (5-column symmetric CSS Grid) */
.bottom-nav {
  position: fixed;
  left: 0;
  right: 0;
  bottom: calc(14px + env(safe-area-inset-bottom, 0px));
  z-index: 30;
  width: calc(100% - 28px);
  max-width: 488px;
  margin: 0 auto;
  padding: 6px 8px;
  border-radius: 28px;
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr) 68px minmax(0, 1fr) minmax(0, 1fr);
  align-items: center;
  justify-items: center;
  gap: 0;
}
[data-theme="light"] .bottom-nav {
  box-shadow: var(--glass-highlight), 0 12px 30px rgba(3, 105, 161, 0.24);
}
.nav-tab {
  width: 100%;
  min-width: 0;
  min-height: 48px;
  padding: 4px 2px;
  margin: 0;
  border: none;
  background: transparent;
  color: var(--text-muted);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 3px;
  font-size: 10.5px;
  font-weight: 700;
  line-height: 1.15;
  text-align: center;
  white-space: nowrap;
  border-radius: 14px;
  transition: color 180ms, transform 150ms;
}
.nav-tab svg { display: block; flex-shrink: 0; }
.nav-tab span {
  max-width: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
}
.nav-tab.active { color: var(--accent); }
.nav-tab:active { transform: scale(0.94); }

.fab-wrap {
  position: relative;
  width: 100%;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.fab-btn {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, calc(-50% - 14px));
  width: 56px;
  height: 56px;
  min-height: 56px;
  border-radius: 18px;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.48), 0 10px 26px rgba(2, 132, 199, 0.46);
}
.fab-btn svg { display: block; flex-shrink: 0; }
.fab-btn:active {
  transform: translate(-50%, calc(-50% - 14px)) scale(0.94);
}

/* Inputs */
.glass-input {
  width: 100%;
  min-height: 44px;
  padding: 10px 14px;
  border-radius: 15px;
  border: 1px solid var(--glass-border);
  background: var(--input-bg);
  color: var(--text-main);
  font-size: 14px;
  outline: none;
  transition: border-color 180ms, box-shadow 180ms;
}
.glass-input:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-soft);
}
.glass-input::placeholder { color: var(--text-muted); opacity: 0.72; }

select.btn-chip {
  appearance: none;
  -webkit-appearance: none;
  padding-right: 26px;
  background-image: linear-gradient(45deg, transparent 50%, currentColor 50%), linear-gradient(135deg, currentColor 50%, transparent 50%);
  background-position: calc(100% - 14px) 52%, calc(100% - 9px) 52%;
  background-size: 5px 5px, 5px 5px;
  background-repeat: no-repeat;
}
select option {
  background: #0c355f;
  color: #f0f9ff;
}

.search-wrap { position: relative; }
.search-icon {
  position: absolute;
  left: 13px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
  pointer-events: none;
  display: flex;
}
.search-input { padding-left: 40px; padding-right: 38px; }
.search-clear {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: none;
  background: var(--neutral-bg);
  color: var(--text-main);
  font-size: 13px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.filter-row {
  display: flex;
  align-items: center;
  gap: 8px;
  overflow-x: auto;
  padding-bottom: 2px;
  scrollbar-width: none;
}
.filter-row::-webkit-scrollbar { display: none; }

/* History Date Group Header with Daily Net */
.group-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 6px;
  padding: 4px 2px;
}
.group-date {
  font-size: 12px;
  font-weight: 800;
  color: var(--text-muted);
}
.group-summary {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
  font-size: 11px;
  font-weight: 700;
}
.net-pill {
  padding: 2px 8px;
  border-radius: 9999px;
  font-size: 10.5px;
  font-weight: 800;
}
.net-pill.pos { background: var(--income-bg); color: var(--income); }
.net-pill.neg { background: var(--expense-bg); color: var(--expense); }
.net-pill.zero { background: var(--neutral-bg); color: var(--text-muted); }
.net-pill.accent { background: var(--accent-soft); color: var(--accent); }

.tx-row {
  width: 100%;
  min-height: 62px;
  padding: 11px 13px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  text-align: left;
  color: var(--text-main);
  transition: transform 150ms cubic-bezier(0.22, 1, 0.36, 1), background 150ms;
}
.tx-row:active { transform: scale(0.985); background: var(--item-bg-hover); }
.tx-emoji-box {
  width: 42px;
  height: 42px;
  border-radius: 14px;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 19px;
  flex-shrink: 0;
  transition: transform 140ms;
}
.tx-emoji-box:active { transform: scale(0.9); }
.tx-cat-name { margin: 0; font-size: 13.5px; font-weight: 700; }
.tx-meta { margin: 2px 0 0; font-size: 11.5px; color: var(--text-muted); }
.tx-amt { font-size: 13.5px; font-weight: 800; flex-shrink: 0; }

/* Empty State */
.empty-state {
  padding: 28px 18px;
  text-align: center;
  color: var(--text-muted);
  font-size: 13px;
}
.empty-state-icon { font-size: 32px; margin-bottom: 6px; display: block; }

/* Progress Bars */
.progress-track {
  width: 100%;
  height: 9px;
  border-radius: 9999px;
  background: var(--bar-track);
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  border-radius: 9999px;
  background: linear-gradient(90deg, #34d399, #38bdf8);
  transition: width 260ms cubic-bezier(0.22, 1, 0.36, 1);
}
.progress-fill.warn { background: linear-gradient(90deg, #f59e0b, #fb923c); }
.progress-fill.limit { background: linear-gradient(90deg, #f43f5e, #fb7185); }

/* Charts */
.donut-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;
}
.donut-svg-box {
  position: relative;
  width: 196px;
  height: 196px;
}
.donut-segment {
  cursor: pointer;
  transition: stroke-width 180ms cubic-bezier(0.22, 1, 0.36, 1), opacity 180ms;
}
.donut-center {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  pointer-events: none;
  padding: 24px;
}
.donut-center-label { font-size: 11px; color: var(--text-muted); font-weight: 600; max-width: 100%; }
.donut-center-val { font-size: 15px; font-weight: 800; margin-top: 2px; }
.donut-center-pct { font-size: 11px; font-weight: 700; color: var(--accent); margin-top: 1px; }

.area-chart-wrap { position: relative; width: 100%; }
.chart-tooltip {
  position: absolute;
  top: 4px;
  left: 50%;
  transform: translateX(-50%);
  padding: 5px 11px;
  border-radius: 10px;
  background: var(--glass-bg-elevated);
  border: 1px solid var(--glass-border);
  font-size: 11px;
  font-weight: 700;
  white-space: nowrap;
  pointer-events: none;
  opacity: 0;
  transition: opacity 160ms;
  z-index: 4;
}
.chart-tooltip.show { opacity: 1; }

.legend-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 9px 11px;
  border-radius: 14px;
  border: 1px solid transparent;
  background: var(--item-bg);
  color: var(--text-main);
  width: 100%;
  text-align: left;
  transition: border-color 150ms, transform 140ms;
}
.legend-item.selected { border-color: var(--accent); }
.legend-item:active { transform: scale(0.985); }
.legend-swatch { width: 10px; height: 10px; border-radius: 9999px; flex-shrink: 0; }

/* Goals helpers */
.goal-emoji-box { width: 42px; height: 42px; font-size: 20px; border-radius: 14px; }
.goal-title { margin: 0; font-size: 14px; font-weight: 800; }
.goal-amt { margin: 2px 0 0; font-size: 11.5px; }
.goal-note { margin: 2px 0 0; font-size: 11px; }
.goal-btn-sm { min-height: 40px; padding: 6px 12px; font-size: 12.5px; }

/* Custom Numpad */
.numpad-display {
  width: 100%;
  min-height: 54px;
  padding: 10px 16px;
  border-radius: 18px;
  border: 1.5px solid var(--accent);
  background: var(--input-bg);
  color: var(--text-main);
  font-size: 26px;
  font-weight: 800;
  text-align: right;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}
.numpad-prefix { font-size: 14px; font-weight: 700; color: var(--text-muted); }
.numpad-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 8px;
}
.numpad-key {
  min-height: 48px;
  border-radius: 15px;
  border: 1px solid var(--glass-border);
  background: var(--item-bg);
  color: var(--text-main);
  font-size: 18px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 110ms ease, background 110ms;
}
.numpad-key:active { transform: scale(0.94); background: var(--item-bg-hover); }
.numpad-key.fn { font-size: 15px; color: var(--accent); font-weight: 800; }
.numpad-key.clear { font-size: 15px; color: var(--expense); font-weight: 800; }
.numpad-key.ok {
  background: linear-gradient(135deg, #38bdf8 0%, #0284c7 100%);
  color: #ffffff;
  border-color: rgba(255, 255, 255, 0.35);
  font-size: 15px;
  font-weight: 800;
  grid-column: span 2;
}

/* Settings Helpers & Toggle Switch */
.setting-title { margin: 0; font-size: 14px; font-weight: 700; }
.setting-title-bold { font-weight: 800; }
.setting-desc { margin: 2px 0 0; font-size: 11.5px; }
.setting-divider { border-top: 1px solid var(--glass-border); padding-top: 12px; }
.pill-switch-box {
  display: flex;
  gap: 4px;
  padding: 4px;
  border-radius: 16px;
  background: var(--item-bg);
  border: 1px solid var(--glass-border);
}
.pill-switch-btn { border: none; min-height: 34px; padding: 4px 12px; }
.settings-footer { margin-top: 20px; padding-bottom: 6px; }
.credit-main { margin: 0; font-size: 12px; font-weight: 700; }
.credit-sub { margin: 3px 0 0; font-size: 11px; opacity: 0.75; }

.switch {
  position: relative;
  display: inline-block;
  width: 46px;
  height: 26px;
  flex-shrink: 0;
}
.switch input { opacity: 0; width: 0; height: 0; }
.slider {
  position: absolute;
  inset: 0;
  border-radius: 9999px;
  background: var(--neutral-bg);
  border: 1px solid var(--glass-border);
  transition: background 200ms;
  cursor: pointer;
}
.slider::before {
  content: "";
  position: absolute;
  width: 20px;
  height: 20px;
  left: 2px;
  top: 2px;
  border-radius: 50%;
  background: #ffffff;
  transition: transform 200ms cubic-bezier(0.22, 1, 0.36, 1);
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
}
.switch input:checked + .slider { background: var(--accent-strong); }
.switch input:checked + .slider::before { transform: translateX(20px); }

/* Bottom Sheets / Modals */
.sheet-overlay {
  position: fixed;
  inset: 0;
  z-index: 50;
  background: rgba(2, 12, 27, 0.48);
  display: flex;
  align-items: flex-end;
  justify-content: center;
  opacity: 0;
  pointer-events: none;
  transition: opacity 210ms cubic-bezier(0.22, 1, 0.36, 1);
}
.sheet-overlay.open { opacity: 1; pointer-events: auto; }
.sheet-panel {
  width: 100%;
  max-width: 520px;
  max-height: 92vh;
  overflow-y: auto;
  border-radius: 28px 28px 0 0;
  padding: 14px 18px calc(22px + env(safe-area-inset-bottom, 0px));
  transform: translateY(104%);
  transition: transform 240ms cubic-bezier(0.22, 1, 0.36, 1);
}
.sheet-overlay.open .sheet-panel { transform: translateY(0); }
.sheet-handle {
  width: 40px;
  height: 4px;
  border-radius: 9999px;
  background: rgba(148, 163, 184, 0.42);
  margin: 0 auto 12px;
}
.sheet-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 12px;
}
.sheet-title { margin: 0; font-size: 17px; font-weight: 800; }

/* Segmented Toggle */
.seg-toggle {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
  padding: 4px;
  border-radius: 16px;
  background: var(--item-bg);
  border: 1px solid var(--glass-border);
}
.seg-btn {
  min-height: 40px;
  border: none;
  border-radius: 12px;
  background: transparent;
  color: var(--text-muted);
  font-size: 13px;
  font-weight: 800;
  transition: background 180ms, color 180ms;
}
.seg-btn.active-expense { background: var(--expense-bg); color: var(--expense); }
.seg-btn.active-income { background: var(--income-bg); color: var(--income); }

/* Toast */
.toast {
  position: fixed;
  top: calc(16px + env(safe-area-inset-top, 0px));
  left: 50%;
  transform: translateX(-50%) translateY(-10px);
  z-index: 120;
  padding: 10px 16px;
  border-radius: 16px;
  background: var(--glass-bg-elevated);
  border: 1px solid var(--glass-border);
  box-shadow: var(--glass-shadow);
  font-size: 12.5px;
  font-weight: 700;
  white-space: nowrap;
  opacity: 0;
  pointer-events: none;
  transition: opacity 200ms, transform 200ms cubic-bezier(0.22, 1, 0.36, 1);
}
.toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

/* Notification Settings Rows */
.notif-master-head { padding-bottom: 6px; }
.notif-env-text { margin: 2px 0 0; font-size: 11px; }
.notif-row {
  padding: 12px 0;
  border-top: 1px solid var(--glass-border);
}
.notif-row:first-of-type { border-top: none; padding-top: 2px; }
.notif-item-title { margin: 0; font-size: 13px; font-weight: 700; }
.notif-item-desc { margin: 2px 0 0; font-size: 11px; }
.notif-ctl-label { font-size: 11.5px; }
.pct-input { width: 72px; }
.notif-actions { padding-top: 10px; }
.notif-controls {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 8px;
  align-items: center;
}
.notif-controls .glass-input {
  min-height: 38px;
  padding: 6px 10px;
  font-size: 12.5px;
  width: auto;
}
.notif-controls .pct-input { width: 72px; }

.milestone-row { display: flex; gap: 6px; flex-wrap: wrap; }
.milestone-pill {
  padding: 2px 8px;
  border-radius: 9999px;
  font-size: 10px;
  font-weight: 800;
  background: var(--neutral-bg);
  color: var(--text-muted);
}
.milestone-pill.done { background: var(--income-bg); color: var(--income); }

/* Inline confirm strip */
.confirm-strip {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 10px 12px;
  border-radius: 14px;
  background: var(--expense-bg);
  border: 1px solid rgba(251, 113, 133, 0.35);
  font-size: 12px;
  font-weight: 700;
  color: var(--expense);
}

/* Category pills in settings */
.cat-tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 7px 11px;
  border-radius: 9999px;
  background: var(--item-bg);
  border: 1px solid var(--glass-border);
  font-size: 12.5px;
  font-weight: 600;
}
.cat-del-btn {
  border: none;
  background: var(--expense-bg);
  color: var(--expense);
  width: 20px;
  height: 20px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: 800;
  line-height: 1;
}

/* Portrait spacing between split containers */
.split-right-gap { margin-top: 14px; }

/* =====================================================================
   RESPONSIVE LANDSCAPE & TABLET SPLIT VIEW
   ===================================================================== */
@media (orientation: landscape) and (min-width: 640px), (min-width: 820px) {
  .app-shell {
    max-width: 980px;
    padding: 18px 24px calc(116px + env(safe-area-inset-bottom, 0px));
  }
  .split-layout {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1.15fr);
    gap: 18px;
    align-items: start;
  }
  .split-right-gap { margin-top: 0; }
  .sticky-col {
    position: sticky;
    top: 18px;
  }
  .goals-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 14px;
  }
  .goals-grid > * + * { margin-top: 0; }
  .settings-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 14px;
    align-items: start;
  }
  .settings-grid > * + * { margin-top: 0; }
  .tx-sheet-panel { max-width: 780px; }
  .tx-split-form {
    display: grid;
    grid-template-columns: minmax(0, 1.05fr) minmax(0, 0.95fr);
    gap: 18px;
    align-items: start;
  }
  .tx-split-form .split-right-gap { margin-top: 0; }
}
```

---

## 3. `www/js/i18n.js`

```javascript
/* =====================================================================
   Uang Saku v2.1 — Translation Dictionary (ID / EN)
   Attached to window.UangSaku so it works safely on file:// WebView.
   ===================================================================== */
(function (global) {
  'use strict';

  const UangSaku = (global.UangSaku = global.UangSaku || {});

  const I18N = {
    id: {
      appName: 'Uang Saku',
      currentBalance: 'Sisa Saldo Saat Ini',
      todayIncome: 'Masuk Hari Ini',
      todayExpense: 'Keluar Hari Ini',
      dailyBudgetLabel: 'Batas Harian',
      searchPlaceholder: 'Cari catatan atau kategori...',
      filterAll: 'Semua',
      filterToday: 'Hari Ini',
      typeExpense: 'Keluar',
      typeIncome: 'Masuk',
      categoryLabel: 'Kategori',
      allCategories: 'Kategori',
      historyTitle: 'Riwayat Transaksi',
      entriesCount: 'catatan',
      navHome: 'Beranda',
      navStats: 'Statistik',
      navGoals: 'Target',
      navSettings: 'Pengaturan',
      statsSubtitle: 'Ringkasan bulanan & grafik interaktif',
      totalIncome: 'Total Masuk',
      totalExpense: 'Total Keluar',
      netDiff: 'Selisih Bersih',
      shareWhatsApp: 'Bagikan ke WhatsApp',
      trendTitle: 'Tren Pengeluaran Harian',
      tapToInspect: 'Sentuh titik',
      expenseByCategory: 'Pengeluaran per Kategori',
      tapDonutHint: 'Ketuk segmen',
      noDataMonth: 'Belum ada transaksi di bulan ini.',
      noTx: 'Belum ada catatan transaksi yang cocok.',
      today: 'Hari Ini',
      yesterday: 'Kemarin',
      goalsSubtitle: 'Celengan impian harianmu',
      addGoal: 'Target Baru',
      editGoal: 'Edit Target',
      noGoals: 'Belum ada target tabungan. Yuk buat satu!',
      deposit: '+ Nabung',
      withdraw: 'Tarik',
      reached: 'Tercapai!',
      goalNamePlaceholder: 'Nama target (misal: Headset)',
      goalTargetPlaceholder: 'Target nominal (Rp)',
      goalNotePlaceholder: 'Catatan / tenggat opsional',
      confirmDeleteGoal: 'Hapus target ini?',
      settingsSubtitle: 'Tema, bahasa, notifikasi & cadangan offline',
      themeTitle: 'Mode Tampilan',
      themeSubtitle: 'Liquid Glass • Biru Laut',
      themeLight: '☀️ Light',
      themeDark: '🌙 Dark',
      langTitle: 'Bahasa',
      dailyBudgetSettingTitle: 'Batas Pengeluaran Harian',
      dailyBudgetSettingDesc: 'Isi 0 untuk menonaktifkan indikator & peringatan batas.',
      customQuickTitle: 'Slot Nominal Cepat Kustom',
      customQuickDesc: 'Tampil di numpad bersama +5rb s/d +50rb.',
      notifMasterTitle: 'Notifikasi Lokal Kustom',
      notifEnvCordova: 'Mode Android Cordova • Plugin notifikasi lokal siap',
      notifEnvBrowser: 'Mode Browser • Simulasi & fallback toast aman aktif',
      notifDailyTitle: 'Reminder Belum Mencatat Harian',
      notifDailyDesc: 'Otomatis skip jika hari ini sudah ada catatan.',
      notifIncomeTitle: 'Pengingat Uang Saku Rutin',
      notifIncomeDesc: 'Jadwal pemasukan harian, mingguan, atau bulanan.',
      notifBudgetTitle: 'Peringatan Batas Pengeluaran',
      notifBudgetDesc: 'Notif saat menyentuh ambang peringatan & batas.',
      notifGoalTitle: 'Progres Target Tabungan',
      notifGoalDesc: 'Kabar saat mencapai 25%, 50%, 75%, dan 100%.',
      notifBackupTitle: 'Pengingat Backup JSON Mingguan',
      notifBackupDesc: 'Ingatkan cadangkan data setiap minggu.',
      timeWord: 'Jam:',
      cycleDaily: 'Harian',
      cycleWeekly: 'Mingguan',
      cycleMonthly: 'Bulanan',
      warnAtLabel: 'Peringatan %:',
      limitAtLabel: 'Batas %:',
      daySun: 'Minggu',
      dayMon: 'Senin',
      dayTue: 'Selasa',
      dayWed: 'Rabu',
      dayThu: 'Kamis',
      dayFri: 'Jumat',
      daySat: 'Sabtu',
      saveNotifBtn: 'Terapkan Jadwal Notifikasi',
      testNotif: 'Tes',
      categoriesTitle: 'Kelola Kategori',
      add: 'Tambah',
      addCategory: 'Tambah Kategori',
      catNamePlaceholder: 'Nama kategori',
      backupTitle: 'Data & Cadangan Offline',
      backupDesc: 'Export & Import .json (kompatibel v1.2, v2.0 & v2.1).',
      exportJson: 'Export JSON',
      importJson: 'Import JSON',
      credit: 'Uang Saku v2.1 • Dibuat oleh Dhnix',
      addTransaction: 'Catat Transaksi',
      editTransaction: 'Edit Transaksi',
      amountLabel: 'Nominal (Rp)',
      noteLabel: 'Catatan (Opsional)',
      notePlaceholder: 'Misal: Es teh manis kantin',
      timeLabel: 'Waktu Transaksi',
      confirmDeleteTx: 'Hapus catatan ini?',
      cancel: 'Batal',
      delete: 'Hapus',
      save: 'Simpan',
      toastSaved: 'Tersimpan!',
      toastDeleted: 'Dihapus!',
      toastZeroWarn: 'Isi angka dulu sebelum tekan 000',
      toastNeedAmount: 'Masukkan nominal lebih dari 0',
      toastExported: 'Cadangan JSON berhasil diunduh',
      toastImported: 'Data berhasil dipulihkan!',
      toastInvalidFile: 'Format file JSON tidak valid',
      toastCopiedWA: 'Laporan disalin! Tempel di WhatsApp',
      toastNotifSaved: 'Jadwal notifikasi lokal diterapkan!',
      toastNotifTest: 'Notifikasi Uang Saku aktif!',
      toastBudgetWarn: 'Pengeluaran hari ini sudah',
      toastMilestone: 'Milestone tercapai'
    },
    en: {
      appName: 'Uang Saku',
      currentBalance: 'Current Balance',
      todayIncome: 'Today Income',
      todayExpense: 'Today Expense',
      dailyBudgetLabel: 'Daily Budget',
      searchPlaceholder: 'Search notes or category...',
      filterAll: 'All',
      filterToday: 'Today',
      typeExpense: 'Expense',
      typeIncome: 'Income',
      categoryLabel: 'Category',
      allCategories: 'Category',
      historyTitle: 'Transaction History',
      entriesCount: 'entries',
      navHome: 'Home',
      navStats: 'Stats',
      navGoals: 'Goals',
      navSettings: 'Settings',
      statsSubtitle: 'Monthly summary & interactive charts',
      totalIncome: 'Total Income',
      totalExpense: 'Total Expense',
      netDiff: 'Net Difference',
      shareWhatsApp: 'Share to WhatsApp',
      trendTitle: 'Daily Expense Trend',
      tapToInspect: 'Tap point',
      expenseByCategory: 'Expenses by Category',
      tapDonutHint: 'Tap slice',
      noDataMonth: 'No transactions for this month yet.',
      noTx: 'No matching transactions found.',
      today: 'Today',
      yesterday: 'Yesterday',
      goalsSubtitle: 'Your daily savings goals',
      addGoal: 'New Goal',
      editGoal: 'Edit Goal',
      noGoals: 'No savings goals yet. Create one!',
      deposit: '+ Save',
      withdraw: 'Withdraw',
      reached: 'Reached!',
      goalNamePlaceholder: 'Goal name (e.g. Headset)',
      goalTargetPlaceholder: 'Target amount (Rp)',
      goalNotePlaceholder: 'Optional note / target date',
      confirmDeleteGoal: 'Delete this goal?',
      settingsSubtitle: 'Theme, language, alerts & offline backup',
      themeTitle: 'Appearance',
      themeSubtitle: 'Liquid Glass • Ocean Blue',
      themeLight: '☀️ Light',
      themeDark: '🌙 Dark',
      langTitle: 'Language',
      dailyBudgetSettingTitle: 'Daily Spending Limit',
      dailyBudgetSettingDesc: 'Set to 0 to disable budget bar & alerts.',
      customQuickTitle: 'Custom Quick Amount Slot',
      customQuickDesc: 'Appears beside +5k to +50k in numpad.',
      notifMasterTitle: 'Custom Local Notifications',
      notifEnvCordova: 'Android Cordova mode • Local notification plugin ready',
      notifEnvBrowser: 'Browser preview mode • Safe toast fallback active',
      notifDailyTitle: 'Daily Logging Reminder',
      notifDailyDesc: 'Auto-skips if you already logged today.',
      notifIncomeTitle: 'Recurring Allowance Reminder',
      notifIncomeDesc: 'Daily, weekly, or monthly schedule.',
      notifBudgetTitle: 'Spending Limit Alerts',
      notifBudgetDesc: 'Alerts at warning and limit thresholds.',
      notifGoalTitle: 'Savings Goal Milestones',
      notifGoalDesc: 'Alerts at 25%, 50%, 75%, and 100%.',
      notifBackupTitle: 'Weekly JSON Backup Reminder',
      notifBackupDesc: 'Reminds you to back up data each week.',
      timeWord: 'Time:',
      cycleDaily: 'Daily',
      cycleWeekly: 'Weekly',
      cycleMonthly: 'Monthly',
      warnAtLabel: 'Warn %:',
      limitAtLabel: 'Limit %:',
      daySun: 'Sunday',
      dayMon: 'Monday',
      dayTue: 'Tuesday',
      dayWed: 'Wednesday',
      dayThu: 'Thursday',
      dayFri: 'Friday',
      daySat: 'Saturday',
      saveNotifBtn: 'Apply Notification Schedule',
      testNotif: 'Test',
      categoriesTitle: 'Manage Categories',
      add: 'Add',
      addCategory: 'Add Category',
      catNamePlaceholder: 'Category name',
      backupTitle: 'Offline Data & Backup',
      backupDesc: 'Export & Import .json (v1.2, v2.0 & v2.1 compatible).',
      exportJson: 'Export JSON',
      importJson: 'Import JSON',
      credit: 'Uang Saku v2.1 • Made by Dhnix',
      addTransaction: 'Add Transaction',
      editTransaction: 'Edit Transaction',
      amountLabel: 'Amount (Rp)',
      noteLabel: 'Note (Optional)',
      notePlaceholder: 'e.g. Iced tea at canteen',
      timeLabel: 'Transaction Time',
      confirmDeleteTx: 'Delete this entry?',
      cancel: 'Cancel',
      delete: 'Delete',
      save: 'Save',
      toastSaved: 'Saved!',
      toastDeleted: 'Deleted!',
      toastZeroWarn: 'Enter a number first before tapping 000',
      toastNeedAmount: 'Please enter an amount greater than 0',
      toastExported: 'JSON backup downloaded',
      toastImported: 'Data restored successfully!',
      toastInvalidFile: 'Invalid JSON backup file',
      toastCopiedWA: 'Report copied! Paste in WhatsApp',
      toastNotifSaved: 'Local notification schedule applied!',
      toastNotifTest: 'Uang Saku notifications active!',
      toastBudgetWarn: 'Today spending reached',
      toastMilestone: 'Milestone reached'
    }
  };

  /**
   * Look up a localized string with safe fallback to Indonesian and key name.
   */
  UangSaku.I18N = I18N;
  UangSaku.t = function (lang, key) {
    return (I18N[lang] && I18N[lang][key]) || I18N.id[key] || key;
  };
})(window);
```

---

## 4. `www/js/utils.js`

```javascript
/* =====================================================================
   Uang Saku v2.1 — Shared Utilities & Cordova Notification Adapter
   ===================================================================== */
(function (global) {
  'use strict';

  const UangSaku = (global.UangSaku = global.UangSaku || {});

  function escapeHtml(str) {
    return String(str == null ? '' : str)
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#39;');
  }

  function formatThousands(num) {
    const val = Math.round(Math.abs(Number(num) || 0));
    return val.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.');
  }

  function formatRpRaw(num) {
    const val = Math.round(Number(num) || 0);
    return (val < 0 ? '-Rp' : 'Rp') + formatThousands(val);
  }

  function formatRp(num, hideBalance) {
    if (hideBalance) return 'Rp ••••••';
    return formatRpRaw(num);
  }

  function formatShortAmount(num) {
    if (num >= 1000 && num % 1000 === 0) return num / 1000 + 'rb';
    return formatRpRaw(num);
  }

  function safeDate(iso) {
    const d = iso ? new Date(iso) : new Date();
    return Number.isNaN(d.getTime()) ? new Date() : d;
  }

  function toLocalDateTimeInput(iso) {
    const d = safeDate(iso);
    const pad = function (n) { return String(n).padStart(2, '0'); };
    return (
      d.getFullYear() + '-' +
      pad(d.getMonth() + 1) + '-' +
      pad(d.getDate()) + 'T' +
      pad(d.getHours()) + ':' +
      pad(d.getMinutes())
    );
  }

  function isSameDay(a, b) {
    return (
      a.getFullYear() === b.getFullYear() &&
      a.getMonth() === b.getMonth() &&
      a.getDate() === b.getDate()
    );
  }

  function showToast(msg) {
    const el = document.getElementById('toast');
    if (!el) return;
    el.textContent = msg;
    el.classList.add('show');
    clearTimeout(el._timer);
    el._timer = setTimeout(function () {
      el.classList.remove('show');
    }, 2400);
  }

  function copyToClipboardFallback(text) {
    const ta = document.createElement('textarea');
    ta.value = text;
    ta.style.position = 'fixed';
    ta.style.opacity = '0';
    document.body.appendChild(ta);
    ta.select();
    let ok = false;
    try {
      ok = document.execCommand('copy');
    } catch (_) {
      ok = false;
    }
    document.body.removeChild(ta);
    return ok;
  }

  /* Safe Cordova Local Notification Adapter (zero errors in browser) */
  const notifService = {
    getPlugin: function () {
      try {
        return global.cordova &&
          global.cordova.plugins &&
          global.cordova.plugins.notification &&
          global.cordova.plugins.notification.local
          ? global.cordova.plugins.notification.local
          : null;
      } catch (_) {
        return null;
      }
    },

    isAvailable: function () {
      return Boolean(this.getPlugin());
    },

    hasTransactionToday: function (transactions) {
      const today = new Date();
      return (transactions || []).some(function (tx) {
        return isSameDay(safeDate(tx.date), today);
      });
    },

    parseTime: function (str, fallbackH, fallbackM) {
      const parts = String(str || '').split(':').map(Number);
      return {
        hour: Number.isFinite(parts[0]) ? parts[0] : fallbackH,
        minute: Number.isFinite(parts[1]) ? parts[1] : fallbackM
      };
    },

    /**
     * Schedule all active local notifications via cordova-plugin-local-notification.
     * Safely skips when running in a standard desktop/mobile browser.
     */
    scheduleAll: function (state) {
      const plugin = this.getPlugin();
      if (!plugin || !state) return false;
      try {
        const self = this;
        plugin.cancelAll(function () {
          const ns = state.notifSettings;
          if (!ns || !ns.enabled) return;
          const isEn = state.settings && state.settings.lang === 'en';
          const items = [];

          // 1. Daily Logging Reminder (skip today if already logged, start tomorrow)
          if (ns.dailyReminder && ns.dailyReminder.enabled) {
            const tm = self.parseTime(ns.dailyReminder.time, 20, 30);
            const trigger = { every: { hour: tm.hour, minute: tm.minute } };
            if (self.hasTransactionToday(state.transactions)) {
              const tomorrow = new Date();
              tomorrow.setDate(tomorrow.getDate() + 1);
              tomorrow.setHours(tm.hour, tm.minute, 0, 0);
              trigger.firstAt = tomorrow;
            }
            items.push({
              id: 101,
              title: 'Uang Saku',
              text: isEn ? 'Do not forget to log today expenses!' : 'Jangan lupa catat pengeluaran hari ini!',
              trigger: trigger
            });
          }

          // 2. Recurring Income / Allowance Reminder
          if (ns.recurringIncome && ns.recurringIncome.enabled) {
            const tm = self.parseTime(ns.recurringIncome.time, 8, 0);
            const cycle = ns.recurringIncome.cycle || 'monthly';
            const incomeEvery = { hour: tm.hour, minute: tm.minute };
            if (cycle === 'weekly') incomeEvery.weekday = 1; // Monday
            if (cycle === 'monthly') incomeEvery.day = 1;    // 1st of month
            items.push({
              id: 102,
              title: 'Uang Saku',
              text: isEn ? 'Time to record your recurring allowance!' : 'Waktunya mencatat uang saku rutin!',
              trigger: { every: incomeEvery }
            });
          }

          // 5. Weekly JSON Backup Reminder
          if (ns.backupReminder && ns.backupReminder.enabled) {
            const dayMap = {
              sunday: 0, monday: 1, tuesday: 2, wednesday: 3,
              thursday: 4, friday: 5, saturday: 6
            };
            const tm = self.parseTime(ns.backupReminder.time, 19, 0);
            const weekday = dayMap[ns.backupReminder.day] !== undefined ? dayMap[ns.backupReminder.day] : 0;
            items.push({
              id: 105,
              title: 'Uang Saku',
              text: isEn ? 'Weekly reminder: Export your JSON backup!' : 'Pengingat mingguan: Export cadangan JSON!',
              trigger: { every: { weekday: weekday, hour: tm.hour, minute: tm.minute } }
            });
          }

          if (items.length) plugin.schedule(items);
        });
        return true;
      } catch (err) {
        console.warn('Cordova notif fallback:', err);
        return false;
      }
    },

    notifyNow: function (id, text, state) {
      const plugin = this.getPlugin();
      if (plugin && state && state.notifSettings && state.notifSettings.enabled) {
        try {
          plugin.schedule({ id: id, title: 'Uang Saku', text: text, trigger: { in: 1, unit: 'second' } });
          return;
        } catch (_) {
          // Fall through to in-app toast
        }
      }
      showToast(text);
    }
  };

  UangSaku.utils = {
    escapeHtml: escapeHtml,
    formatThousands: formatThousands,
    formatRpRaw: formatRpRaw,
    formatRp: formatRp,
    formatShortAmount: formatShortAmount,
    safeDate: safeDate,
    toLocalDateTimeInput: toLocalDateTimeInput,
    isSameDay: isSameDay,
    showToast: showToast,
    copyToClipboardFallback: copyToClipboardFallback
  };
  UangSaku.notifService = notifService;
})(window);
```

---

## 5. `www/js/storage.js`

```javascript
/* =====================================================================
   Uang Saku v2.1 — LocalStorage, Safe Migration (v1.2/v2.0 → v2.1) & JSON Backup
   ===================================================================== */
(function (global) {
  'use strict';

  const UangSaku = (global.UangSaku = global.UangSaku || {});

  const STORAGE_KEY = 'uang_saku_v2_data';

  const DEFAULT_CATEGORIES = [
    { id: 'cat_food', name: 'Makanan', emoji: '🍜' },
    { id: 'cat_drink', name: 'Minuman', emoji: '🧋' },
    { id: 'cat_transport', name: 'Transport', emoji: '🛵' },
    { id: 'cat_allowance', name: 'Uang Saku', emoji: '💵' },
    { id: 'cat_other', name: 'Lainnya', emoji: '📦' }
  ];

  function defaultNotifSettings() {
    return {
      enabled: true,
      dailyReminder: { enabled: true, time: '20:30' },
      recurringIncome: { enabled: false, time: '08:00', cycle: 'monthly' },
      budgetAlert: { enabled: true, warnAt: 80, limitAt: 100 },
      goalMilestone: { enabled: true, steps: [25, 50, 75, 100] },
      backupReminder: { enabled: false, day: 'sunday', time: '19:00' }
    };
  }

  function createDefaultState() {
    const now = new Date();
    const yesterday = new Date(now.getTime() - 86400000);
    const twoDaysAgo = new Date(now.getTime() - 2 * 86400000);
    return {
      version: 2.1,
      schemaVersion: 2,
      dailyBudget: 50000,
      settings: {
        lang: 'id',
        theme: 'dark', // Strictly ONLY 'light' or 'dark'
        customQuickAmount: 15000,
        hideBalance: false
      },
      notifSettings: defaultNotifSettings(),
      categories: DEFAULT_CATEGORIES.map(function (c) { return Object.assign({}, c); }),
      transactions: [
        {
          id: 'tx_sample_1',
          type: 'income',
          amount: 100000,
          categoryId: 'cat_allowance',
          note: 'Uang saku mingguan',
          date: twoDaysAgo.toISOString()
        },
        {
          id: 'tx_sample_2',
          type: 'expense',
          amount: 18000,
          categoryId: 'cat_food',
          note: 'Nasi goreng kantin',
          date: twoDaysAgo.toISOString()
        },
        {
          id: 'tx_sample_3',
          type: 'expense',
          amount: 10000,
          categoryId: 'cat_transport',
          note: 'Bensin',
          date: yesterday.toISOString()
        },
        {
          id: 'tx_sample_4',
          type: 'expense',
          amount: 12000,
          categoryId: 'cat_drink',
          note: 'Es teh manis kantin',
          date: now.toISOString()
        }
      ],
      goals: [
        {
          id: 'goal_sample_1',
          title: 'Headset Baru',
          emoji: '🎧',
          targetAmount: 250000,
          savedAmount: 75000,
          note: '',
          createdAt: now.toISOString()
        }
      ]
    };
  }

  /**
   * Merge fallback ensuring v1.2, v2.0, and v2.1 backups never lose data or crash.
   */
  function normalizeState(raw) {
    if (!raw || typeof raw !== 'object') return createDefaultState();
    const defNotif = defaultNotifSettings();
    const rawNotif = raw.notifSettings && typeof raw.notifSettings === 'object' ? raw.notifSettings : {};
    const rawSettings = raw.settings && typeof raw.settings === 'object' ? raw.settings : {};

    const theme = rawSettings.theme === 'light' || raw.theme === 'light' ? 'light' : 'dark';
    const lang = rawSettings.lang === 'en' || raw.lang === 'en' ? 'en' : 'id';
    const customQuickAmount = Number(
      rawSettings.customQuickAmount !== undefined
        ? rawSettings.customQuickAmount
        : raw.customQuickAmount !== undefined
          ? raw.customQuickAmount
          : 15000
    );
    const dailyBudget = Number(
      raw.dailyBudget !== undefined
        ? raw.dailyBudget
        : rawSettings.dailyBudget !== undefined
          ? rawSettings.dailyBudget
          : 50000
    );

    return {
      version: 2.1,
      schemaVersion: 2,
      dailyBudget: Number.isFinite(dailyBudget) && dailyBudget >= 0 ? Math.round(dailyBudget) : 0,
      settings: {
        lang: lang,
        theme: theme,
        customQuickAmount: Number.isFinite(customQuickAmount) && customQuickAmount >= 0 ? Math.round(customQuickAmount) : 15000,
        hideBalance: Boolean(rawSettings.hideBalance)
      },
      notifSettings: {
        enabled: typeof rawNotif.enabled === 'boolean' ? rawNotif.enabled : defNotif.enabled,
        dailyReminder: Object.assign({}, defNotif.dailyReminder, rawNotif.dailyReminder || {}),
        recurringIncome: Object.assign({}, defNotif.recurringIncome, rawNotif.recurringIncome || {}),
        budgetAlert: Object.assign({}, defNotif.budgetAlert, rawNotif.budgetAlert || {}),
        goalMilestone: Object.assign({}, defNotif.goalMilestone, rawNotif.goalMilestone || {}),
        backupReminder: Object.assign({}, defNotif.backupReminder, rawNotif.backupReminder || {})
      },
      categories: Array.isArray(raw.categories) && raw.categories.length
        ? raw.categories
        : DEFAULT_CATEGORIES.map(function (c) { return Object.assign({}, c); }),
      transactions: Array.isArray(raw.transactions) ? raw.transactions : [],
      goals: Array.isArray(raw.goals) ? raw.goals : []
    };
  }

  function loadState() {
    try {
      const saved = global.localStorage.getItem(STORAGE_KEY);
      if (saved) return normalizeState(JSON.parse(saved));

      // Legacy v1.2 automatic migration fallback
      const legacyTx = global.localStorage.getItem('transactions');
      if (legacyTx) {
        return normalizeState({
          transactions: JSON.parse(legacyTx),
          categories: JSON.parse(global.localStorage.getItem('categories') || 'null'),
          lang: global.localStorage.getItem('lang') || 'id',
          theme: global.localStorage.getItem('theme') || 'dark',
          customQuickAmount: Number(global.localStorage.getItem('customQuickAmount') || 15000)
        });
      }
    } catch (err) {
      console.warn('Storage load fallback:', err);
    }
    return createDefaultState();
  }

  function saveState(state) {
    try {
      global.localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      return true;
    } catch (err) {
      console.warn('Storage save error:', err);
      return false;
    }
  }

  function getCategory(state, id) {
    const list = (state && state.categories) || [];
    return list.find(function (c) { return c.id === id; }) || { id: 'cat_other', name: 'Lainnya', emoji: '📦' };
  }

  function exportBackupJson(state) {
    const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    const dateStr = new Date().toISOString().slice(0, 10);
    a.href = url;
    a.download = 'uang-saku-backup-' + dateStr + '.json';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    // Delayed revoke ensures older Android WebViews finish reading the download blob
    setTimeout(function () {
      try { URL.revokeObjectURL(url); } catch (_) {}
    }, 1000);
  }

  function parseBackupText(rawText) {
    const parsed = JSON.parse(String(rawText));
    if (!parsed || typeof parsed !== 'object' || !Array.isArray(parsed.transactions)) {
      throw new Error('Invalid backup schema');
    }
    return normalizeState(parsed);
  }

  UangSaku.storage = {
    STORAGE_KEY: STORAGE_KEY,
    DEFAULT_CATEGORIES: DEFAULT_CATEGORIES,
    defaultNotifSettings: defaultNotifSettings,
    createDefaultState: createDefaultState,
    normalizeState: normalizeState,
    loadState: loadState,
    saveState: saveState,
    getCategory: getCategory,
    exportBackupJson: exportBackupJson,
    parseBackupText: parseBackupText
  };
})(window);
```

---

## 6. `www/js/stats.js`

```javascript
/* =====================================================================
   Uang Saku v2.1 — Monthly Stats, Pure SVG Charts & Offline WhatsApp Share
   ===================================================================== */
(function (global) {
  'use strict';

  const UangSaku = (global.UangSaku = global.UangSaku || {});
  const CHART_PALETTE = [
    '#38bdf8', '#34d399', '#fb7185', '#fbbf24',
    '#a78bfa', '#2dd4bf', '#fb923c', '#f472b6'
  ];

  let selectedDonutCatId = null;

  function computeMonthStats(transactions, monthStr) {
    const parts = monthStr.split('-').map(Number);
    const y = parts[0];
    const m = parts[1];
    const daysInMonth = new Date(y, m, 0).getDate();
    let totalIn = 0;
    let totalOut = 0;
    const catTotals = {};
    const dailyOut = new Array(daysInMonth).fill(0);

    (transactions || []).forEach(function (tx) {
      const d = UangSaku.utils.safeDate(tx.date);
      if (d.getFullYear() === y && d.getMonth() + 1 === m) {
        const amt = Number(tx.amount) || 0;
        if (tx.type === 'income') {
          totalIn += amt;
        } else {
          totalOut += amt;
          catTotals[tx.categoryId] = (catTotals[tx.categoryId] || 0) + amt;
          const idx = d.getDate() - 1;
          if (idx >= 0 && idx < daysInMonth) dailyOut[idx] += amt;
        }
      }
    });

    return {
      year: y,
      month: m,
      daysInMonth: daysInMonth,
      totalIn: totalIn,
      totalOut: totalOut,
      net: totalIn - totalOut,
      catTotals: catTotals,
      dailyOut: dailyOut
    };
  }

  /**
   * Smooth Catmull-Rom spline -> Cubic Bezier SVG Area Chart with interactive tap points.
   */
  function renderAreaChart(stats, lang) {
    const utils = UangSaku.utils;
    const container = document.getElementById('areaChartContainer');
    const tooltip = document.getElementById('areaTooltip');
    if (!container || !tooltip) return;
    tooltip.classList.remove('show');

    const W = 320, H = 152;
    const padL = 10, padR = 10, padT = 22, padB = 26;
    const innerW = W - padL - padR;
    const innerH = H - padT - padB;
    const vals = stats.dailyOut;
    const maxVal = Math.max.apply(null, vals.concat([1]));

    if (stats.totalOut === 0) {
      container.innerHTML = '<div class="empty-state" style="padding:20px 10px;">' +
        utils.escapeHtml(UangSaku.t(lang, 'noDataMonth')) + '</div>';
      return;
    }

    const stepX = vals.length > 1 ? innerW / (vals.length - 1) : innerW;
    const pts = vals.map(function (v, i) {
      return {
        day: i + 1,
        val: v,
        x: padL + i * stepX,
        y: padT + innerH - (v / maxVal) * innerH
      };
    });

    let lineD = 'M ' + pts[0].x.toFixed(2) + ' ' + pts[0].y.toFixed(2);
    for (let i = 0; i < pts.length - 1; i++) {
      const p0 = pts[Math.max(0, i - 1)];
      const p1 = pts[i];
      const p2 = pts[i + 1];
      const p3 = pts[Math.min(pts.length - 1, i + 2)];
      const cp1x = p1.x + (p2.x - p0.x) / 6;
      const cp1y = Math.max(padT - 2, Math.min(padT + innerH, p1.y + (p2.y - p0.y) / 6));
      const cp2x = p2.x - (p3.x - p1.x) / 6;
      const cp2y = Math.max(padT - 2, Math.min(padT + innerH, p2.y - (p3.y - p1.y) / 6));
      lineD += ' C ' + cp1x.toFixed(2) + ' ' + cp1y.toFixed(2) + ', ' +
        cp2x.toFixed(2) + ' ' + cp2y.toFixed(2) + ', ' +
        p2.x.toFixed(2) + ' ' + p2.y.toFixed(2);
    }

    const last = pts[pts.length - 1];
    const areaD = lineD + ' L ' + last.x.toFixed(2) + ' ' + (padT + innerH).toFixed(2) +
      ' L ' + pts[0].x.toFixed(2) + ' ' + (padT + innerH).toFixed(2) + ' Z';

    const gridLines = [0, 0.5, 1].map(function (ratio) {
      const gy = (padT + innerH * ratio).toFixed(1);
      return '<line x1="' + padL + '" y1="' + gy + '" x2="' + (W - padR) + '" y2="' + gy +
        '" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 4"/>';
    }).join('');

    const activeDots = pts.filter(function (p) { return p.val > 0; }).map(function (p) {
      return '<circle class="area-dot" cx="' + p.x.toFixed(2) + '" cy="' + p.y.toFixed(2) +
        '" r="4.5" fill="#38bdf8" stroke="#f0f9ff" stroke-width="1.8" data-day="' + p.day +
        '" data-val="' + p.val + '" style="cursor:pointer;"/>';
    }).join('');

    const hitTargets = pts.filter(function (p) { return p.val > 0; }).map(function (p) {
      return '<circle class="area-hit" cx="' + p.x.toFixed(2) + '" cy="' + p.y.toFixed(2) +
        '" r="13" fill="transparent" data-day="' + p.day + '" data-val="' + p.val +
        '" style="cursor:pointer;"/>';
    }).join('');

    const xLabels = [1, Math.ceil(vals.length / 2), vals.length].map(function (day) {
      const x = padL + (day - 1) * stepX;
      const anchor = day === 1 ? 'start' : day === vals.length ? 'end' : 'middle';
      return '<text x="' + x.toFixed(1) + '" y="' + (H - 6) + '" text-anchor="' + anchor +
        '" fill="var(--text-muted)" font-size="10" font-weight="600">' + day + '</text>';
    }).join('');

    container.innerHTML =
      '<svg viewBox="0 0 ' + W + ' ' + H + '" width="100%" style="display:block;overflow:visible;">' +
        '<defs>' +
          '<linearGradient id="oceanAreaGrad" x1="0" y1="0" x2="0" y2="1">' +
            '<stop offset="0%" stop-color="#38bdf8" stop-opacity="0.48"/>' +
            '<stop offset="100%" stop-color="#38bdf8" stop-opacity="0.02"/>' +
          '</linearGradient>' +
        '</defs>' +
        gridLines +
        '<path d="' + areaD + '" fill="url(#oceanAreaGrad)"/>' +
        '<path d="' + lineD + '" fill="none" stroke="#38bdf8" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/>' +
        activeDots +
        hitTargets +
        xLabels +
      '</svg>';

    container.querySelectorAll('.area-hit, .area-dot').forEach(function (el) {
      const show = function () {
        const day = el.getAttribute('data-day');
        const val = Number(el.getAttribute('data-val'));
        tooltip.textContent = (lang === 'en' ? 'Day ' : 'Tgl ') + day + ': ' + utils.formatRpRaw(val);
        tooltip.classList.add('show');
      };
      el.addEventListener('click', show);
      el.addEventListener('mouseenter', show);
    });
  }

  /**
   * Interactive Pure SVG Donut / Ring Chart with rounded arc caps (tap-to-inspect).
   */
  function renderDonutChart(state, entries, totalOut) {
    const utils = UangSaku.utils;
    const lang = state.settings.lang;
    const donutEl = document.getElementById('donutChartContainer');
    const listEl = document.getElementById('statsCategoryList');
    const cLabel = document.getElementById('donutCenterLabel');
    const cVal = document.getElementById('donutCenterVal');
    const cPct = document.getElementById('donutCenterPct');
    if (!donutEl || !listEl) return;

    const size = 196, cx = 98, cy = 98, r = 74, strokeW = 19;
    const circumference = 2 * Math.PI * r;

    if (!entries.length || totalOut <= 0) {
      donutEl.innerHTML =
        '<svg viewBox="0 0 ' + size + ' ' + size + '" width="196" height="196">' +
          '<circle cx="' + cx + '" cy="' + cy + '" r="' + r + '" fill="none" stroke="var(--bar-track)" stroke-width="' + strokeW + '"/>' +
        '</svg>';
      cLabel.textContent = 'Total';
      cVal.textContent = 'Rp0';
      cPct.textContent = '';
      listEl.innerHTML = '<p class="text-muted text-center" style="font-size:12.5px;padding:8px 0;">' +
        utils.escapeHtml(UangSaku.t(lang, 'noDataMonth')) + '</p>';
      return;
    }

    if (selectedDonutCatId && !entries.some(function (e) { return e[0] === selectedDonutCatId; })) {
      selectedDonutCatId = null;
    }

    let offset = 0;
    const gap = entries.length > 1 ? 4 : 0;
    const segmentsHtml = entries.map(function (pair, i) {
      const catId = pair[0];
      const amt = pair[1];
      const color = CHART_PALETTE[i % CHART_PALETTE.length];
      const fraction = amt / totalOut;
      const dash = Math.max(2, fraction * circumference - gap);
      const isSelected = selectedDonutCatId === catId;
      const dimmed = selectedDonutCatId && !isSelected;
      const seg = '<circle class="donut-segment" cx="' + cx + '" cy="' + cy + '" r="' + r + '" fill="none" ' +
        'stroke="' + color + '" stroke-width="' + (isSelected ? strokeW + 4 : strokeW) + '" ' +
        'stroke-linecap="round" stroke-dasharray="' + dash.toFixed(2) + ' ' + circumference.toFixed(2) + '" ' +
        'stroke-dashoffset="' + (-offset).toFixed(2) + '" transform="rotate(-90 ' + cx + ' ' + cy + ')" ' +
        'opacity="' + (dimmed ? '0.35' : '1') + '" data-cat="' + utils.escapeHtml(catId) + '"/>';
      offset += fraction * circumference;
      return seg;
    }).join('');

    donutEl.innerHTML =
      '<svg viewBox="0 0 ' + size + ' ' + size + '" width="196" height="196" style="display:block;">' +
        '<circle cx="' + cx + '" cy="' + cy + '" r="' + r + '" fill="none" stroke="var(--bar-track)" stroke-width="' + strokeW + '"/>' +
        segmentsHtml +
      '</svg>';

    if (selectedDonutCatId) {
      const found = entries.find(function (e) { return e[0] === selectedDonutCatId; });
      if (found) {
        const cat = UangSaku.storage.getCategory(state, found[0]);
        const pct = Math.round((found[1] / totalOut) * 100);
        cLabel.textContent = cat.emoji + ' ' + cat.name;
        cVal.textContent = utils.formatRpRaw(found[1]);
        cPct.textContent = pct + '%';
      }
    } else {
      cLabel.textContent = UangSaku.t(lang, 'totalExpense');
      cVal.textContent = utils.formatRpRaw(totalOut);
      cPct.textContent = entries.length + ' ' + UangSaku.t(lang, 'categoryLabel').toLowerCase();
    }

    listEl.innerHTML = entries.map(function (pair, i) {
      const catId = pair[0];
      const amt = pair[1];
      const cat = UangSaku.storage.getCategory(state, catId);
      const pct = Math.round((amt / totalOut) * 100);
      const color = CHART_PALETTE[i % CHART_PALETTE.length];
      const isSelected = selectedDonutCatId === catId;
      return (
        '<button type="button" class="legend-item ' + (isSelected ? 'selected' : '') + '" data-cat="' + utils.escapeHtml(catId) + '">' +
          '<div class="flex items-center gap-2 min-w-0">' +
            '<span class="legend-swatch" style="background:' + color + ';"></span>' +
            '<span class="truncate" style="font-size:13px;font-weight:700;">' + utils.escapeHtml(cat.emoji) + ' ' + utils.escapeHtml(cat.name) + '</span>' +
          '</div>' +
          '<span class="tabular-nums text-muted shrink-0" style="font-size:12px;font-weight:700;">' +
            utils.escapeHtml(utils.formatRpRaw(amt)) + ' (' + pct + '%)' +
          '</span>' +
        '</button>'
      );
    }).join('');

    const toggleSelect = function (catId) {
      selectedDonutCatId = selectedDonutCatId === catId ? null : catId;
      renderDonutChart(state, entries, totalOut);
    };

    donutEl.querySelectorAll('.donut-segment').forEach(function (el) {
      el.addEventListener('click', function () { toggleSelect(el.getAttribute('data-cat')); });
    });
    listEl.querySelectorAll('.legend-item').forEach(function (el) {
      el.addEventListener('click', function () { toggleSelect(el.getAttribute('data-cat')); });
    });
  }

  function buildWhatsAppReport(state, monthStr) {
    const utils = UangSaku.utils;
    const stats = computeMonthStats(state.transactions, monthStr);
    const topCats = Object.entries(stats.catTotals)
      .sort(function (a, b) { return b[1] - a[1]; })
      .slice(0, 5)
      .map(function (pair) {
        const c = UangSaku.storage.getCategory(state, pair[0]);
        const pct = stats.totalOut > 0 ? Math.round((pair[1] / stats.totalOut) * 100) : 0;
        return '• ' + c.emoji + ' ' + c.name + ': ' + utils.formatRpRaw(pair[1]) + ' (' + pct + '%)';
      })
      .join('\n');

    const netStr = (stats.net > 0 ? '+' : '') + utils.formatRpRaw(stats.net);
    if (state.settings.lang === 'en') {
      return (
        '💧 *Uang Saku Report (' + monthStr + ')*\n' +
        'Income: ' + utils.formatRpRaw(stats.totalIn) + '\n' +
        'Expense: ' + utils.formatRpRaw(stats.totalOut) + '\n' +
        'Net: ' + netStr +
        (topCats ? '\n\n*Top Expenses:*\n' + topCats : '')
      );
    }
    return (
      '💧 *Laporan Uang Saku (' + monthStr + ')*\n' +
      'Masuk: ' + utils.formatRpRaw(stats.totalIn) + '\n' +
      'Keluar: ' + utils.formatRpRaw(stats.totalOut) + '\n' +
      'Selisih: ' + netStr +
      (topCats ? '\n\n*Pengeluaran Terbesar:*\n' + topCats : '')
    );
  }

  async function shareReportToWhatsApp(state, monthStr) {
    const text = buildWhatsAppReport(state, monthStr);
    if (navigator.share) {
      try {
        await navigator.share({ title: 'Uang Saku', text: text });
        return;
      } catch (_) {
        // Fallback to offline clipboard copy
      }
    }
    UangSaku.utils.copyToClipboardFallback(text);
    UangSaku.utils.showToast(UangSaku.t(state.settings.lang, 'toastCopiedWA'));
  }

  UangSaku.stats = {
    CHART_PALETTE: CHART_PALETTE,
    computeMonthStats: computeMonthStats,
    renderAreaChart: renderAreaChart,
    renderDonutChart: renderDonutChart,
    buildWhatsAppReport: buildWhatsAppReport,
    shareReportToWhatsApp: shareReportToWhatsApp
  };
})(window);
```

---

## 7. `www/js/app.js`

```javascript
/* =====================================================================
   Uang Saku v2.1 — Main App Controller
   Handles UI rendering, Custom Numpad, Search/Filters, Goals, Settings,
   Backup/Restore JSON, Android Back Button, and optional PWA SW.
   ===================================================================== */
(function (global) {
  'use strict';

  const UangSaku = global.UangSaku;
  const utils = UangSaku.utils;
  const storage = UangSaku.storage;
  const statsMod = UangSaku.stats;
  const notifService = UangSaku.notifService;

  let state = storage.loadState();
  let activeTab = 'home';
  let activeFilter = 'all';
  let activeCategoryBadgeFilter = '';
  let editingTxId = null;
  let editingGoalId = null;
  let txType = 'expense';
  let txAmountDigits = '0';
  let selectedCategoryId = (state.categories[0] && state.categories[0].id) || 'cat_food';
  let activeGoalAdjustId = null;
  let goalAdjustMode = 'deposit';
  let goalAdjDigits = '0';
  let pendingDeleteGoalId = null;
  let lastTripleZeroAt = 0;

  function t(key) {
    return UangSaku.t(state.settings.lang, key);
  }

  function persist() {
    storage.saveState(state);
  }

  function getCategory(id) {
    return storage.getCategory(state, id);
  }

  /* =====================================================================
     THEME, LANGUAGE & NAVIGATION
     ===================================================================== */
  function applyThemeAndLang() {
    const isLight = state.settings.theme === 'light';
    document.documentElement.setAttribute('data-theme', isLight ? 'light' : 'dark');
    const meta = document.getElementById('metaThemeColor');
    if (meta) meta.setAttribute('content', isLight ? '#bae6fd' : '#0b2e52');

    document.getElementById('themeLightBtn').classList.toggle('active', isLight);
    document.getElementById('themeDarkBtn').classList.toggle('active', !isLight);
    document.getElementById('langIdBtn').classList.toggle('active', state.settings.lang === 'id');
    document.getElementById('langEnBtn').classList.toggle('active', state.settings.lang === 'en');

    document.querySelectorAll('[data-i18n]').forEach(function (el) {
      el.textContent = t(el.getAttribute('data-i18n'));
    });
    document.querySelectorAll('[data-i18n-placeholder]').forEach(function (el) {
      el.placeholder = t(el.getAttribute('data-i18n-placeholder'));
    });
    document.querySelectorAll('[data-i18n-title]').forEach(function (el) {
      el.title = t(el.getAttribute('data-i18n-title'));
    });

    document.getElementById('settingsCreditText').textContent = t('credit');
    document.getElementById('settingsCustomAmountInput').value = state.settings.customQuickAmount || 0;
    document.getElementById('settingsDailyBudgetInput').value = state.dailyBudget || 0;

    const locale = state.settings.lang === 'en' ? 'en-US' : 'id-ID';
    document.getElementById('homeDateSubtitle').textContent = new Date().toLocaleDateString(locale, {
      weekday: 'long', day: 'numeric', month: 'long', year: 'numeric'
    });

    const hidden = state.settings.hideBalance;
    document.getElementById('eyeIconOpen').classList.toggle('hidden', hidden);
    document.getElementById('eyeIconClosed').classList.toggle('hidden', !hidden);

    loadNotifForm();
  }

  function switchTab(tabName) {
    activeTab = tabName;
    document.querySelectorAll('.tab-view').forEach(function (sec) {
      sec.classList.add('hidden');
    });
    document.getElementById('tab-' + tabName).classList.remove('hidden');

    document.querySelectorAll('.nav-tab').forEach(function (btn) {
      btn.classList.toggle('active', btn.getAttribute('data-tab') === tabName);
    });

    if (tabName === 'stats') renderStats();
    if (tabName === 'goals') renderGoals();
    if (tabName === 'settings') renderSettingsCategories();
    global.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function openSheet(id) {
    const el = document.getElementById(id);
    if (el) el.classList.add('open');
  }

  function closeSheet(id) {
    const el = document.getElementById(id);
    if (el) el.classList.remove('open');
  }

  function getTopOpenSheetId() {
    const sheets = Array.from(document.querySelectorAll('.sheet-overlay.open'));
    return sheets.length ? sheets[sheets.length - 1].id : null;
  }

  /* =====================================================================
     HOME: BALANCE, BUDGET BAR, SEARCH, FILTERS & DAILY NET
     ===================================================================== */
  function renderCategoryFilterOptions() {
    const sel = document.getElementById('filterCategorySelect');
    if (activeCategoryBadgeFilter && !state.categories.some(function (c) { return c.id === activeCategoryBadgeFilter; })) {
      activeCategoryBadgeFilter = '';
    }
    const current = activeCategoryBadgeFilter || sel.value;
    sel.innerHTML = '<option value="">' + utils.escapeHtml(t('allCategories')) + '</option>' +
      state.categories.map(function (c) {
        return '<option value="' + utils.escapeHtml(c.id) + '">' + utils.escapeHtml(c.emoji) + ' ' + utils.escapeHtml(c.name) + '</option>';
      }).join('');
    sel.value = state.categories.some(function (c) { return c.id === current; }) ? current : '';
  }

  function renderHome() {
    const hide = state.settings.hideBalance;
    let totalIn = 0, totalOut = 0, todayIn = 0, todayOut = 0;
    const today = new Date();

    state.transactions.forEach(function (tx) {
      const amt = Number(tx.amount) || 0;
      const d = utils.safeDate(tx.date);
      if (tx.type === 'income') {
        totalIn += amt;
        if (utils.isSameDay(d, today)) todayIn += amt;
      } else {
        totalOut += amt;
        if (utils.isSameDay(d, today)) todayOut += amt;
      }
    });

    document.getElementById('summaryBalance').textContent = utils.formatRp(totalIn - totalOut, hide);
    document.getElementById('summaryTodayIn').textContent = utils.formatRp(todayIn, hide);
    document.getElementById('summaryTodayOut').textContent = utils.formatRp(todayOut, hide);

    // Daily Budget Progress Bar
    const budgetWrap = document.getElementById('heroBudgetWrap');
    if (state.dailyBudget > 0) {
      budgetWrap.classList.remove('hidden');
      const pct = Math.round((todayOut / state.dailyBudget) * 100);
      const warnAt = state.notifSettings.budgetAlert.warnAt || 80;
      const limitAt = state.notifSettings.budgetAlert.limitAt || 100;
      const fill = document.getElementById('heroBudgetFill');
      fill.style.width = Math.min(100, pct) + '%';
      fill.className = 'progress-fill' + (pct >= limitAt ? ' limit' : pct >= warnAt ? ' warn' : '');
      document.getElementById('heroBudgetText').textContent = hide
        ? pct + '%'
        : pct + '% • ' + utils.formatRpRaw(todayOut) + ' / ' + utils.formatRpRaw(state.dailyBudget);
    } else {
      budgetWrap.classList.add('hidden');
    }

    renderCategoryFilterOptions();

    const chipWrap = document.getElementById('activeCatChipWrap');
    const chipBtn = document.getElementById('clearActiveCatBtn');
    if (activeCategoryBadgeFilter) {
      const c = getCategory(activeCategoryBadgeFilter);
      chipWrap.classList.remove('hidden');
      chipBtn.textContent = c.emoji + ' ' + c.name + ' ✕';
    } else {
      chipWrap.classList.add('hidden');
    }

    const searchEl = document.getElementById('searchInput');
    const query = (searchEl.value || '').trim().toLowerCase();
    document.getElementById('searchClearBtn').classList.toggle('hidden', !query);
    const catFilter = activeCategoryBadgeFilter || document.getElementById('filterCategorySelect').value;

    const filtered = state.transactions
      .filter(function (tx) {
        if (activeFilter === 'today' && !utils.isSameDay(utils.safeDate(tx.date), today)) return false;
        if (activeFilter === 'expense' && tx.type !== 'expense') return false;
        if (activeFilter === 'income' && tx.type !== 'income') return false;
        if (catFilter && tx.categoryId !== catFilter) return false;
        if (query) {
          const cat = getCategory(tx.categoryId);
          const hay = ((tx.note || '') + ' ' + cat.name).toLowerCase();
          if (hay.indexOf(query) === -1) return false;
        }
        return true;
      })
      .sort(function (a, b) {
        return utils.safeDate(b.date).getTime() - utils.safeDate(a.date).getTime();
      });

    document.getElementById('historyCount').textContent = filtered.length + ' ' + t('entriesCount');

    const listEl = document.getElementById('transactionList');
    if (!filtered.length) {
      listEl.innerHTML = '<div class="glass-item empty-state"><span class="empty-state-icon">🌊</span>' +
        utils.escapeHtml(t('noTx')) + '</div>';
      return;
    }

    const locale = state.settings.lang === 'en' ? 'en-US' : 'id-ID';
    const yesterday = new Date(today);
    yesterday.setDate(today.getDate() - 1);

    const groups = {};
    filtered.forEach(function (tx) {
      const d = utils.safeDate(tx.date);
      const dayKey = d.getFullYear() + '-' +
        String(d.getMonth() + 1).padStart(2, '0') + '-' +
        String(d.getDate()).padStart(2, '0');
      if (!groups[dayKey]) {
        let label = d.toLocaleDateString(locale, { weekday: 'short', day: 'numeric', month: 'short', year: 'numeric' });
        if (utils.isSameDay(d, today)) {
          label = t('today') + ' • ' + d.toLocaleDateString(locale, { weekday: 'short', day: 'numeric', month: 'short' });
        } else if (utils.isSameDay(d, yesterday)) {
          label = t('yesterday') + ' • ' + d.toLocaleDateString(locale, { weekday: 'short', day: 'numeric', month: 'short' });
        }
        groups[dayKey] = { label: label, items: [], dayIn: 0, dayOut: 0 };
      }
      const amt = Number(tx.amount) || 0;
      if (tx.type === 'income') groups[dayKey].dayIn += amt;
      else groups[dayKey].dayOut += amt;
      groups[dayKey].items.push(tx);
    });

    listEl.innerHTML = Object.values(groups).map(function (g) {
      const net = g.dayIn - g.dayOut;
      const netClass = net > 0 ? 'pos' : net < 0 ? 'neg' : 'zero';
      const netSign = net > 0 ? '+' : '';
      const rows = g.items.map(function (tx) {
        const cat = getCategory(tx.categoryId);
        const d = utils.safeDate(tx.date);
        const dateTimeStr = d.toLocaleDateString(locale, { weekday: 'short', day: 'numeric', month: 'short' }) +
          ' • ' + d.toLocaleTimeString(locale, { hour: '2-digit', minute: '2-digit' });
        const isIn = tx.type === 'income';
        return (
          '<div class="glass-item tx-row" data-id="' + utils.escapeHtml(tx.id) + '" role="button" tabindex="0">' +
            '<div class="flex items-center gap-3 min-w-0">' +
              '<button type="button" class="tx-emoji-box ' + (isIn ? 'bg-income-soft' : 'bg-expense-soft') + '" ' +
                'data-cat-filter="' + utils.escapeHtml(cat.id) + '" title="' + utils.escapeHtml(cat.name) + '">' +
                utils.escapeHtml(cat.emoji) +
              '</button>' +
              '<div class="min-w-0">' +
                '<p class="tx-cat-name truncate">' + utils.escapeHtml(cat.name) + '</p>' +
                '<p class="tx-meta truncate">' + (tx.note ? utils.escapeHtml(tx.note) + ' • ' : '') + utils.escapeHtml(dateTimeStr) + '</p>' +
              '</div>' +
            '</div>' +
            '<span class="tx-amt tabular-nums ' + (isIn ? 'text-income' : 'text-expense') + '">' +
              (isIn ? '+' : '-') + utils.escapeHtml(utils.formatRp(tx.amount, hide)) +
            '</span>' +
          '</div>'
        );
      }).join('');

      return (
        '<div class="space-y-2">' +
          '<div class="group-header">' +
            '<span class="group-date">' + utils.escapeHtml(g.label) + '</span>' +
            '<div class="group-summary tabular-nums">' +
              (g.dayIn > 0 ? '<span class="text-income">+' + utils.escapeHtml(utils.formatRp(g.dayIn, hide)) + '</span>' : '') +
              (g.dayOut > 0 ? '<span class="text-expense">-' + utils.escapeHtml(utils.formatRp(g.dayOut, hide)) + '</span>' : '') +
              '<span class="net-pill ' + netClass + '">Net: ' + netSign + utils.escapeHtml(utils.formatRp(net, hide)) + '</span>' +
            '</div>' +
          '</div>' +
          '<div class="space-y-2">' + rows + '</div>' +
        '</div>'
      );
    }).join('');

    listEl.querySelectorAll('.tx-row').forEach(function (row) {
      row.addEventListener('click', function (e) {
        const catBtn = e.target.closest('[data-cat-filter]');
        if (catBtn) {
          e.stopPropagation();
          activeCategoryBadgeFilter = catBtn.getAttribute('data-cat-filter');
          document.getElementById('filterCategorySelect').value = activeCategoryBadgeFilter;
          renderHome();
          return;
        }
        openEditTx(row.getAttribute('data-id'));
      });
    });
  }

  /* =====================================================================
     STATS & WHATSAPP SHARE
     ===================================================================== */
  function getMonthPickerValue() {
    const picker = document.getElementById('statsMonthPicker');
    if (!picker.value) {
      const d = new Date();
      picker.value = d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0');
    }
    return picker.value;
  }

  function renderStats() {
    const monthStr = getMonthPickerValue();
    const s = statsMod.computeMonthStats(state.transactions, monthStr);

    document.getElementById('statsTotalIn').textContent = utils.formatRpRaw(s.totalIn);
    document.getElementById('statsTotalOut').textContent = utils.formatRpRaw(s.totalOut);
    const netEl = document.getElementById('statsNet');
    netEl.textContent = (s.net > 0 ? '+' : '') + utils.formatRpRaw(s.net);
    netEl.className = 'tabular-nums stat-net-val ' + (s.net >= 0 ? 'text-income' : 'text-expense');

    statsMod.renderAreaChart(s, state.settings.lang);
    const entries = Object.entries(s.catTotals).sort(function (a, b) { return b[1] - a[1]; });
    statsMod.renderDonutChart(state, entries, s.totalOut);
  }

  /* =====================================================================
     GOALS (TARGET TABUNGAN) WITH MILESTONES
     ===================================================================== */
  function renderGoals() {
    const el = document.getElementById('goalsList');
    if (!state.goals.length) {
      el.innerHTML = '<div class="glass-card empty-state grid-span-full"><span class="empty-state-icon">🎯</span>' +
        utils.escapeHtml(t('noGoals')) + '</div>';
      return;
    }

    const steps = [25, 50, 75, 100];
    el.innerHTML = state.goals.map(function (g) {
      const pct = Math.min(100, g.targetAmount > 0 ? Math.round((g.savedAmount / g.targetAmount) * 100) : 0);
      const isDelConfirm = pendingDeleteGoalId === g.id;
      return (
        '<div class="glass-card card-pad-sm space-y-3">' +
          '<div class="flex items-start justify-between gap-2">' +
            '<div class="flex items-center gap-2 min-w-0">' +
              '<span class="glass-item goal-emoji-box flex items-center justify-center shrink-0">' + utils.escapeHtml(g.emoji || '🎯') + '</span>' +
              '<div class="min-w-0">' +
                '<p class="goal-title truncate">' + utils.escapeHtml(g.title) + '</p>' +
                '<p class="text-muted goal-amt tabular-nums">' + utils.escapeHtml(utils.formatRpRaw(g.savedAmount)) + ' / ' + utils.escapeHtml(utils.formatRpRaw(g.targetAmount)) + '</p>' +
                (g.note ? '<p class="text-muted goal-note truncate">' + utils.escapeHtml(g.note) + '</p>' : '') +
              '</div>' +
            '</div>' +
            '<span class="net-pill ' + (pct >= 100 ? 'pos' : 'accent') + '">' +
              (pct >= 100 ? utils.escapeHtml(t('reached')) : pct + '%') +
            '</span>' +
          '</div>' +
          '<div class="progress-track"><div class="progress-fill" style="width:' + pct + '%;"></div></div>' +
          '<div class="milestone-row">' +
            steps.map(function (s) {
              return '<span class="milestone-pill ' + (pct >= s ? 'done' : '') + '">' + s + '%</span>';
            }).join('') +
          '</div>' +
          (isDelConfirm
            ? '<div class="confirm-strip">' +
                '<span>' + utils.escapeHtml(t('confirmDeleteGoal')) + '</span>' +
                '<div class="flex gap-2">' +
                  '<button type="button" class="goal-cancel-del-btn btn-chip chip-xs">' + utils.escapeHtml(t('cancel')) + '</button>' +
                  '<button type="button" class="goal-confirm-del-btn btn-chip chip-xs chip-danger" data-id="' + utils.escapeHtml(g.id) + '">' + utils.escapeHtml(t('delete')) + '</button>' +
                '</div>' +
              '</div>'
            : '<div class="flex gap-2">' +
                '<button type="button" class="goal-adj-btn btn-primary goal-btn-sm flex-1" data-id="' + utils.escapeHtml(g.id) + '">' + utils.escapeHtml(t('deposit')) + ' / ' + utils.escapeHtml(t('withdraw')) + '</button>' +
                '<button type="button" class="goal-edit-btn btn-ghost goal-btn-sm shrink-0" data-id="' + utils.escapeHtml(g.id) + '" aria-label="Edit">✏️</button>' +
                '<button type="button" class="goal-del-btn btn-danger-soft goal-btn-sm shrink-0" data-id="' + utils.escapeHtml(g.id) + '" aria-label="Hapus">🗑️</button>' +
              '</div>') +
        '</div>'
      );
    }).join('');

    el.querySelectorAll('.goal-adj-btn').forEach(function (btn) {
      btn.addEventListener('click', function () {
        const g = state.goals.find(function (x) { return x.id === btn.getAttribute('data-id'); });
        if (!g) return;
        activeGoalAdjustId = g.id;
        goalAdjustMode = 'deposit';
        goalAdjDigits = '0';
        document.getElementById('goalAdjustTitle').textContent = g.emoji + ' ' + g.title;
        document.getElementById('goalAdjFormatted').textContent = '0';
        updateGoalAdjButtons();
        openSheet('goalAdjustSheet');
      });
    });

    el.querySelectorAll('.goal-edit-btn').forEach(function (btn) {
      btn.addEventListener('click', function () {
        const g = state.goals.find(function (x) { return x.id === btn.getAttribute('data-id'); });
        if (!g) return;
        editingGoalId = g.id;
        document.getElementById('goalSheetTitle').textContent = t('editGoal');
        document.getElementById('goalEmojiInput').value = g.emoji || '🎯';
        document.getElementById('goalTitleInput').value = g.title;
        document.getElementById('goalTargetInput').value = String(g.targetAmount);
        document.getElementById('goalNoteInput').value = g.note || '';
        openSheet('goalSheet');
      });
    });

    el.querySelectorAll('.goal-del-btn').forEach(function (btn) {
      btn.addEventListener('click', function () {
        pendingDeleteGoalId = btn.getAttribute('data-id');
        renderGoals();
      });
    });
    el.querySelectorAll('.goal-cancel-del-btn').forEach(function (btn) {
      btn.addEventListener('click', function () {
        pendingDeleteGoalId = null;
        renderGoals();
      });
    });
    el.querySelectorAll('.goal-confirm-del-btn').forEach(function (btn) {
      btn.addEventListener('click', function () {
        const id = btn.getAttribute('data-id');
        state.goals = state.goals.filter(function (g) { return g.id !== id; });
        pendingDeleteGoalId = null;
        persist();
        renderGoals();
        utils.showToast(t('toastDeleted'));
      });
    });
  }

  function updateGoalAdjButtons() {
    document.getElementById('goalAdjDepositBtn').className = 'seg-btn ' + (goalAdjustMode === 'deposit' ? 'active-income' : '');
    document.getElementById('goalAdjWithdrawBtn').className = 'seg-btn ' + (goalAdjustMode === 'withdraw' ? 'active-expense' : '');
  }

  /* =====================================================================
     TRANSACTION SHEET & CUSTOM NUMPAD
     ===================================================================== */
  function setTxAmountDigits(str) {
    const clean = String(str || '').replace(/\D/g, '').replace(/^0+/, '');
    txAmountDigits = clean ? clean.slice(0, 10) : '0';
    const num = Number(txAmountDigits);
    document.getElementById('txAmountFormatted').textContent = utils.formatThousands(num);
    document.getElementById('txAmountRaw').value = String(num);
  }

  function setGoalAdjDigits(str) {
    const clean = String(str || '').replace(/\D/g, '').replace(/^0+/, '');
    goalAdjDigits = clean ? clean.slice(0, 10) : '0';
    document.getElementById('goalAdjFormatted').textContent = utils.formatThousands(Number(goalAdjDigits));
  }

  function handleNumpadPress(key, currentDigits, setter, onOk) {
    if (key === 'clear') { setter('0'); return; }
    if (key === 'back') { setter(currentDigits.length > 1 ? currentDigits.slice(0, -1) : '0'); return; }
    if (key === 'ok') { if (onOk) onOk(); return; }
    if (key === '000') {
      const now = Date.now();
      if (now - lastTripleZeroAt < 220) return;
      lastTripleZeroAt = now;
      const val = Number(currentDigits);
      if (!val || val <= 0) { utils.showToast(t('toastZeroWarn')); return; }
      const next = val * 1000;
      if (next <= 9999999999) setter(String(next));
      return;
    }
    if (/^\d$/.test(key)) {
      setter(currentDigits === '0' ? key : currentDigits + key);
    }
  }

  function renderQuickPresets() {
    const presets = [5000, 10000, 20000, 50000];
    if (state.settings.customQuickAmount > 0 && presets.indexOf(state.settings.customQuickAmount) === -1) {
      presets.push(state.settings.customQuickAmount);
    }
    const bar = document.getElementById('txQuickPresetsBar');
    bar.innerHTML = presets.map(function (v) {
      return '<button type="button" class="btn-chip quick-amt-btn tabular-nums" data-val="' + v + '">+' +
        utils.escapeHtml(utils.formatShortAmount(v)) + '</button>';
    }).join('');
    bar.querySelectorAll('.quick-amt-btn').forEach(function (btn) {
      btn.addEventListener('click', function () {
        const add = Number(btn.getAttribute('data-val')) || 0;
        const cur = Number(txAmountDigits) || 0;
        setTxAmountDigits(String(Math.min(9999999999, cur + add)));
      });
    });
  }

  function renderTxCategoryPicker() {
    const el = document.getElementById('txCategoryPicker');
    el.innerHTML = state.categories.map(function (c) {
      return '<button type="button" class="btn-chip tx-cat-btn ' + (c.id === selectedCategoryId ? 'active' : '') +
        '" data-id="' + utils.escapeHtml(c.id) + '">' + utils.escapeHtml(c.emoji) + ' ' + utils.escapeHtml(c.name) + '</button>';
    }).join('');
    el.querySelectorAll('.tx-cat-btn').forEach(function (btn) {
      btn.addEventListener('click', function () {
        selectedCategoryId = btn.getAttribute('data-id');
        renderTxCategoryPicker();
      });
    });
  }

  function updateTxTypeButtons() {
    document.getElementById('txTypeExpenseBtn').className = 'seg-btn ' + (txType === 'expense' ? 'active-expense' : '');
    document.getElementById('txTypeIncomeBtn').className = 'seg-btn ' + (txType === 'income' ? 'active-income' : '');
  }

  function openAddTx() {
    editingTxId = null;
    txType = 'expense';
    selectedCategoryId = (state.categories[0] && state.categories[0].id) || 'cat_food';
    setTxAmountDigits('0');
    document.getElementById('txSheetTitle').textContent = t('addTransaction');
    document.getElementById('txNoteInput').value = '';
    document.getElementById('txDateTimeInput').value = utils.toLocalDateTimeInput();
    document.getElementById('txDeleteBtn').classList.add('hidden');
    document.getElementById('txDeleteConfirmBox').classList.add('hidden');
    updateTxTypeButtons();
    renderQuickPresets();
    renderTxCategoryPicker();
    openSheet('txSheet');
  }

  function openEditTx(id) {
    const tx = state.transactions.find(function (x) { return x.id === id; });
    if (!tx) return;
    editingTxId = id;
    txType = tx.type;
    selectedCategoryId = tx.categoryId;
    setTxAmountDigits(String(Math.round(Number(tx.amount) || 0)));
    document.getElementById('txSheetTitle').textContent = t('editTransaction');
    document.getElementById('txNoteInput').value = tx.note || '';
    document.getElementById('txDateTimeInput').value = utils.toLocalDateTimeInput(tx.date);
    document.getElementById('txDeleteBtn').classList.remove('hidden');
    document.getElementById('txDeleteConfirmBox').classList.add('hidden');
    updateTxTypeButtons();
    renderQuickPresets();
    renderTxCategoryPicker();
    openSheet('txSheet');
  }

  function saveTransaction() {
    const amount = Number(txAmountDigits);
    if (!amount || amount <= 0) {
      utils.showToast(t('toastNeedAmount'));
      return;
    }
    const note = document.getElementById('txNoteInput').value.trim();
    const dtVal = document.getElementById('txDateTimeInput').value;
    const iso = dtVal ? utils.safeDate(dtVal).toISOString() : new Date().toISOString();

    if (editingTxId) {
      const idx = state.transactions.findIndex(function (x) { return x.id === editingTxId; });
      if (idx > -1) {
        state.transactions[idx] = Object.assign({}, state.transactions[idx], {
          type: txType, amount: amount, categoryId: selectedCategoryId, note: note, date: iso
        });
      }
    } else {
      state.transactions.push({
        id: 'tx_' + Date.now(),
        type: txType,
        amount: amount,
        categoryId: selectedCategoryId,
        note: note,
        date: iso
      });
    }

    persist();
    closeSheet('txSheet');
    renderHome();
    if (activeTab === 'stats') renderStats();
    notifService.scheduleAll(state);

    // Check Daily Budget Alert
    if (txType === 'expense' && state.dailyBudget > 0 && state.notifSettings.enabled && state.notifSettings.budgetAlert.enabled) {
      const today = new Date();
      const todayOut = state.transactions
        .filter(function (tx) { return tx.type === 'expense' && utils.isSameDay(utils.safeDate(tx.date), today); })
        .reduce(function (sum, tx) { return sum + (Number(tx.amount) || 0); }, 0);
      const pct = Math.round((todayOut / state.dailyBudget) * 100);
      if (pct >= (state.notifSettings.budgetAlert.limitAt || 100)) {
        notifService.notifyNow(202, '⚠️ ' + t('toastBudgetWarn') + ' ' + pct + '%!', state);
        return;
      }
      if (pct >= (state.notifSettings.budgetAlert.warnAt || 80)) {
        notifService.notifyNow(201, '🔔 ' + t('toastBudgetWarn') + ' ' + pct + '%', state);
        return;
      }
    }
    utils.showToast(t('toastSaved'));
  }

  /* =====================================================================
     SETTINGS: CATEGORIES & NOTIFICATIONS
     ===================================================================== */
  function renderSettingsCategories() {
    const el = document.getElementById('settingsCategoryList');
    el.innerHTML = state.categories.map(function (c) {
      return (
        '<span class="cat-tag">' +
          '<span>' + utils.escapeHtml(c.emoji) + ' ' + utils.escapeHtml(c.name) + '</span>' +
          (state.categories.length > 1
            ? '<button type="button" class="cat-del-btn" data-id="' + utils.escapeHtml(c.id) + '" aria-label="Hapus kategori">×</button>'
            : '') +
        '</span>'
      );
    }).join('');
    el.querySelectorAll('.cat-del-btn').forEach(function (btn) {
      btn.addEventListener('click', function () {
        const id = btn.getAttribute('data-id');
        state.categories = state.categories.filter(function (c) { return c.id !== id; });
        if (activeCategoryBadgeFilter === id) activeCategoryBadgeFilter = '';
        persist();
        renderSettingsCategories();
        renderHome();
      });
    });
  }

  function loadNotifForm() {
    const ns = state.notifSettings;
    document.getElementById('notifEnvBadge').textContent = notifService.isAvailable()
      ? t('notifEnvCordova')
      : t('notifEnvBrowser');
    document.getElementById('notifMasterToggle').checked = Boolean(ns.enabled);
    document.getElementById('notifDetailsWrap').style.opacity = ns.enabled ? '1' : '0.55';

    document.getElementById('notifDailyToggle').checked = Boolean(ns.dailyReminder.enabled);
    document.getElementById('notifDailyTime').value = ns.dailyReminder.time || '20:30';

    document.getElementById('notifIncomeToggle').checked = Boolean(ns.recurringIncome.enabled);
    document.getElementById('notifIncomeCycle').value = ns.recurringIncome.cycle || 'monthly';
    document.getElementById('notifIncomeTime').value = ns.recurringIncome.time || '08:00';

    document.getElementById('notifBudgetToggle').checked = Boolean(ns.budgetAlert.enabled);
    document.getElementById('notifWarnAt').value = ns.budgetAlert.warnAt !== undefined ? ns.budgetAlert.warnAt : 80;
    document.getElementById('notifLimitAt').value = ns.budgetAlert.limitAt !== undefined ? ns.budgetAlert.limitAt : 100;

    document.getElementById('notifGoalToggle').checked = Boolean(ns.goalMilestone.enabled);

    document.getElementById('notifBackupToggle').checked = Boolean(ns.backupReminder.enabled);
    document.getElementById('notifBackupDay').value = ns.backupReminder.day || 'sunday';
    document.getElementById('notifBackupTime').value = ns.backupReminder.time || '19:00';
  }

  /* =====================================================================
     EVENT BINDINGS & ANDROID BACK BUTTON
     ===================================================================== */
  function bindEvents() {
    document.querySelectorAll('.nav-tab').forEach(function (btn) {
      btn.addEventListener('click', function () {
        switchTab(btn.getAttribute('data-tab'));
      });
    });
    document.getElementById('openAddTxBtn').addEventListener('click', openAddTx);

    document.getElementById('homeCategoriesBtn').addEventListener('click', function () {
      document.getElementById('catEmojiInput').value = '🛍️';
      document.getElementById('catNameInput').value = '';
      openSheet('categorySheet');
    });

    document.querySelectorAll('.close-sheet').forEach(function (btn) {
      btn.addEventListener('click', function () {
        closeSheet(btn.getAttribute('data-close'));
      });
    });
    document.querySelectorAll('.sheet-overlay').forEach(function (ov) {
      ov.addEventListener('click', function (e) {
        if (e.target === ov) ov.classList.remove('open');
      });
    });

    document.getElementById('togglePrivacyBtn').addEventListener('click', function () {
      state.settings.hideBalance = !state.settings.hideBalance;
      persist();
      applyThemeAndLang();
      renderHome();
    });

    document.getElementById('searchInput').addEventListener('input', renderHome);
    document.getElementById('searchClearBtn').addEventListener('click', function () {
      document.getElementById('searchInput').value = '';
      renderHome();
    });
    document.getElementById('filterCategorySelect').addEventListener('change', function (e) {
      activeCategoryBadgeFilter = e.target.value;
      renderHome();
    });
    document.getElementById('clearActiveCatBtn').addEventListener('click', function () {
      activeCategoryBadgeFilter = '';
      document.getElementById('filterCategorySelect').value = '';
      renderHome();
    });
    document.querySelectorAll('#filterBar [data-filter]').forEach(function (btn) {
      btn.addEventListener('click', function () {
        activeFilter = btn.getAttribute('data-filter');
        document.querySelectorAll('#filterBar [data-filter]').forEach(function (b) {
          b.classList.remove('active');
        });
        btn.classList.add('active');
        renderHome();
      });
    });

    // Transaction Sheet + Numpad
    document.getElementById('txTypeExpenseBtn').addEventListener('click', function () { txType = 'expense'; updateTxTypeButtons(); });
    document.getElementById('txTypeIncomeBtn').addEventListener('click', function () { txType = 'income'; updateTxTypeButtons(); });
    document.getElementById('txQuickAddCatBtn').addEventListener('click', function () {
      document.getElementById('catEmojiInput').value = '🛍️';
      document.getElementById('catNameInput').value = '';
      openSheet('categorySheet');
    });
    document.getElementById('txNumpad').addEventListener('click', function (e) {
      const btn = e.target.closest('[data-key]');
      if (!btn) return;
      handleNumpadPress(btn.getAttribute('data-key'), txAmountDigits, setTxAmountDigits, saveTransaction);
    });
    document.getElementById('txSaveBtn').addEventListener('click', saveTransaction);
    document.getElementById('txDeleteBtn').addEventListener('click', function () {
      document.getElementById('txDeleteConfirmBox').classList.remove('hidden');
    });
    document.getElementById('txCancelDeleteBtn').addEventListener('click', function () {
      document.getElementById('txDeleteConfirmBox').classList.add('hidden');
    });
    document.getElementById('txConfirmDeleteBtn').addEventListener('click', function () {
      state.transactions = state.transactions.filter(function (x) { return x.id !== editingTxId; });
      persist();
      closeSheet('txSheet');
      renderHome();
      if (activeTab === 'stats') renderStats();
      utils.showToast(t('toastDeleted'));
    });

    // Stats & WhatsApp
    document.getElementById('statsMonthPicker').addEventListener('change', renderStats);
    document.getElementById('shareWhatsappBtn').addEventListener('click', function () {
      statsMod.shareReportToWhatsApp(state, getMonthPickerValue());
    });

    // Goals
    document.getElementById('openAddGoalBtn').addEventListener('click', function () {
      editingGoalId = null;
      document.getElementById('goalSheetTitle').textContent = t('addGoal');
      document.getElementById('goalEmojiInput').value = '🎯';
      document.getElementById('goalTitleInput').value = '';
      document.getElementById('goalTargetInput').value = '';
      document.getElementById('goalNoteInput').value = '';
      openSheet('goalSheet');
    });
    document.getElementById('goalTargetTripleZeroBtn').addEventListener('click', function () {
      const now = Date.now();
      if (now - lastTripleZeroAt < 220) return;
      lastTripleZeroAt = now;
      const inp = document.getElementById('goalTargetInput');
      const val = Number(inp.value);
      if (!val || val <= 0) { utils.showToast(t('toastZeroWarn')); return; }
      if (val * 1000 <= 9999999999) inp.value = String(val * 1000);
    });
    document.getElementById('goalSaveBtn').addEventListener('click', function () {
      const title = document.getElementById('goalTitleInput').value.trim();
      const emoji = document.getElementById('goalEmojiInput').value.trim() || '🎯';
      const targetAmount = Number(document.getElementById('goalTargetInput').value);
      const note = document.getElementById('goalNoteInput').value.trim();
      if (!title || !targetAmount || targetAmount <= 0) { utils.showToast(t('toastNeedAmount')); return; }
      if (editingGoalId) {
        const g = state.goals.find(function (x) { return x.id === editingGoalId; });
        if (g) { g.title = title; g.emoji = emoji; g.targetAmount = targetAmount; g.note = note; }
      } else {
        state.goals.push({
          id: 'goal_' + Date.now(),
          title: title,
          emoji: emoji,
          targetAmount: targetAmount,
          savedAmount: 0,
          note: note,
          createdAt: new Date().toISOString()
        });
      }
      persist();
      closeSheet('goalSheet');
      renderGoals();
      utils.showToast(t('toastSaved'));
    });

    document.getElementById('goalAdjDepositBtn').addEventListener('click', function () { goalAdjustMode = 'deposit'; updateGoalAdjButtons(); });
    document.getElementById('goalAdjWithdrawBtn').addEventListener('click', function () { goalAdjustMode = 'withdraw'; updateGoalAdjButtons(); });

    const commitGoalAdjust = function () {
      const amt = Number(goalAdjDigits);
      const g = state.goals.find(function (x) { return x.id === activeGoalAdjustId; });
      if (!g || !amt || amt <= 0) { utils.showToast(t('toastNeedAmount')); return; }
      const prevPct = g.targetAmount > 0 ? Math.floor((g.savedAmount / g.targetAmount) * 100) : 0;
      g.savedAmount = goalAdjustMode === 'deposit' ? g.savedAmount + amt : Math.max(0, g.savedAmount - amt);
      const newPct = g.targetAmount > 0 ? Math.floor((g.savedAmount / g.targetAmount) * 100) : 0;

      persist();
      closeSheet('goalAdjustSheet');
      renderGoals();

      if (goalAdjustMode === 'deposit' && state.notifSettings.enabled && state.notifSettings.goalMilestone.enabled) {
        const steps = (state.notifSettings.goalMilestone.steps || [25, 50, 75, 100]).slice().reverse();
        const hit = steps.find(function (s) { return prevPct < s && newPct >= s; });
        if (hit) {
          notifService.notifyNow(300 + hit, '🎉 ' + g.emoji + ' ' + g.title + ': ' + t('toastMilestone') + ' ' + hit + '%!', state);
          return;
        }
      }
      utils.showToast(t('toastSaved'));
    };

    document.getElementById('goalNumpad').addEventListener('click', function (e) {
      const btn = e.target.closest('[data-key]');
      if (!btn) return;
      handleNumpadPress(btn.getAttribute('data-key'), goalAdjDigits, setGoalAdjDigits, commitGoalAdjust);
    });

    // Settings: Theme (Strictly Light & Dark)
    document.getElementById('themeLightBtn').addEventListener('click', function () {
      state.settings.theme = 'light';
      persist();
      applyThemeAndLang();
    });
    document.getElementById('themeDarkBtn').addEventListener('click', function () {
      state.settings.theme = 'dark';
      persist();
      applyThemeAndLang();
    });

    // Settings: Language
    document.getElementById('langIdBtn').addEventListener('click', function () {
      state.settings.lang = 'id';
      persist();
      applyThemeAndLang();
      renderHome();
      if (activeTab === 'stats') renderStats();
      if (activeTab === 'goals') renderGoals();
    });
    document.getElementById('langEnBtn').addEventListener('click', function () {
      state.settings.lang = 'en';
      persist();
      applyThemeAndLang();
      renderHome();
      if (activeTab === 'stats') renderStats();
      if (activeTab === 'goals') renderGoals();
    });

    // Settings: Daily Budget & Custom Quick Slot
    document.getElementById('saveDailyBudgetBtn').addEventListener('click', function () {
      const val = Number(document.getElementById('settingsDailyBudgetInput').value);
      state.dailyBudget = Number.isFinite(val) && val >= 0 ? Math.round(val) : 0;
      persist();
      renderHome();
      utils.showToast(t('toastSaved'));
    });
    document.getElementById('saveCustomAmountBtn').addEventListener('click', function () {
      const val = Number(document.getElementById('settingsCustomAmountInput').value);
      state.settings.customQuickAmount = Number.isFinite(val) && val >= 0 ? Math.round(val) : 0;
      persist();
      utils.showToast(t('toastSaved'));
    });

    // Settings: Notifications
    document.getElementById('notifMasterToggle').addEventListener('change', function (e) {
      document.getElementById('notifDetailsWrap').style.opacity = e.target.checked ? '1' : '0.55';
    });
    document.getElementById('saveNotifBtn').addEventListener('click', function () {
      state.notifSettings = {
        enabled: document.getElementById('notifMasterToggle').checked,
        dailyReminder: {
          enabled: document.getElementById('notifDailyToggle').checked,
          time: document.getElementById('notifDailyTime').value || '20:30'
        },
        recurringIncome: {
          enabled: document.getElementById('notifIncomeToggle').checked,
          cycle: document.getElementById('notifIncomeCycle').value || 'monthly',
          time: document.getElementById('notifIncomeTime').value || '08:00'
        },
        budgetAlert: {
          enabled: document.getElementById('notifBudgetToggle').checked,
          warnAt: Math.max(10, Math.min(100, Number(document.getElementById('notifWarnAt').value) || 80)),
          limitAt: Math.max(20, Math.min(200, Number(document.getElementById('notifLimitAt').value) || 100))
        },
        goalMilestone: {
          enabled: document.getElementById('notifGoalToggle').checked,
          steps: [25, 50, 75, 100]
        },
        backupReminder: {
          enabled: document.getElementById('notifBackupToggle').checked,
          day: document.getElementById('notifBackupDay').value || 'sunday',
          time: document.getElementById('notifBackupTime').value || '19:00'
        }
      };
      persist();
      notifService.scheduleAll(state);
      utils.showToast(t('toastNotifSaved'));
    });
    document.getElementById('testNotifBtn').addEventListener('click', function () {
      notifService.notifyNow(999, '💧 ' + t('toastNotifTest'), state);
    });

    // Settings: Categories
    document.getElementById('openAddCategoryBtn').addEventListener('click', function () {
      document.getElementById('catEmojiInput').value = '🛍️';
      document.getElementById('catNameInput').value = '';
      openSheet('categorySheet');
    });
    document.getElementById('catSaveBtn').addEventListener('click', function () {
      const name = document.getElementById('catNameInput').value.trim();
      const emoji = document.getElementById('catEmojiInput').value.trim() || '📦';
      if (!name) return;
      const newCat = { id: 'cat_' + Date.now(), name: name, emoji: emoji };
      state.categories.push(newCat);
      selectedCategoryId = newCat.id;
      persist();
      closeSheet('categorySheet');
      renderSettingsCategories();
      renderTxCategoryPicker();
      renderHome();
      utils.showToast(t('toastSaved'));
    });

    // Settings: Export / Import JSON (v1.2, v2.0 & v2.1 compatible)
    document.getElementById('exportJsonBtn').addEventListener('click', function () {
      try {
        storage.exportBackupJson(state);
        utils.showToast(t('toastExported'));
      } catch (_) {
        utils.showToast(t('toastInvalidFile'));
      }
    });
    document.getElementById('importJsonBtn').addEventListener('click', function () {
      document.getElementById('importJsonFileInput').click();
    });
    document.getElementById('importJsonFileInput').addEventListener('change', function (e) {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function () {
        try {
          state = storage.parseBackupText(reader.result);
          persist();
          applyThemeAndLang();
          renderHome();
          renderSettingsCategories();
          if (activeTab === 'stats') renderStats();
          if (activeTab === 'goals') renderGoals();
          notifService.scheduleAll(state);
          utils.showToast(t('toastImported'));
        } catch (_) {
          utils.showToast(t('toastInvalidFile'));
        }
        e.target.value = '';
      };
      reader.readAsText(file);
    });

    // Desktop Escape key & Cordova Android Back Button
    document.addEventListener('keydown', function (e) {
      if (e.key === 'Escape') {
        const topId = getTopOpenSheetId();
        if (topId) closeSheet(topId);
      }
    });
    document.addEventListener('deviceready', function () {
      loadNotifForm();
      notifService.scheduleAll(state);
      document.addEventListener('backbutton', function (e) {
        const topId = getTopOpenSheetId();
        if (topId) {
          e.preventDefault();
          closeSheet(topId);
          return;
        }
        if (activeTab !== 'home') {
          e.preventDefault();
          switchTab('home');
          return;
        }
        if (navigator.app && navigator.app.exitApp) navigator.app.exitApp();
      }, false);
    }, false);
  }

  /* Optional PWA Service Worker (only on https/localhost, ignored on Cordova file://) */
  function registerOptionalSW() {
    try {
      if (
        'serviceWorker' in navigator &&
        (global.location.protocol === 'https:' || global.location.hostname === 'localhost')
      ) {
        navigator.serviceWorker.register('sw.js').catch(function () {});
      }
    } catch (_) {}
  }

  /* Initial Boot */
  applyThemeAndLang();
  renderHome();
  bindEvents();
  registerOptionalSW();
})(window);
```

---

## 8. `www/manifest.json` (Opsional PWA)

```json
{
  "name": "Uang Saku",
  "short_name": "Uang Saku",
  "description": "Pencatat keuangan pribadi 100% offline dengan desain Liquid Glass.",
  "start_url": "./index.html",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#071e36",
  "theme_color": "#0b2e52",
  "icons": [
    {
      "src": "icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

---

## 9. `www/sw.js` (Opsional Offline Cache PWA)

```javascript
/* Uang Saku v2.1 — Offline Service Worker (PWA mode) */
const CACHE_NAME = 'uang-saku-v2.1';
const ASSETS = [
  './',
  './index.html',
  './css/style.css',
  './js/i18n.js',
  './js/utils.js',
  './js/storage.js',
  './js/stats.js',
  './js/app.js',
  './manifest.json'
];

self.addEventListener('install', function (event) {
  event.waitUntil(
    caches.open(CACHE_NAME).then(function (cache) {
      return cache.addAll(ASSETS);
    })
  );
  self.skipWaiting();
});

self.addEventListener('activate', function (event) {
  event.waitUntil(
    caches.keys().then(function (keys) {
      return Promise.all(
        keys.filter(function (k) { return k !== CACHE_NAME; }).map(function (k) { return caches.delete(k); })
      );
    })
  );
  self.clients.claim();
});

self.addEventListener('fetch', function (event) {
  if (event.request.method !== 'GET') return;
  event.respondWith(
    caches.match(event.request).then(function (cached) {
      return cached || fetch(event.request);
    })
  );
});
```

---

## Catatan Penting Saat Memasang ke Folder Cordova
1. Pastikan file ikon (`icons/icon.svg`, `icons/icon-192.png`, `icons/icon-512.png`) dari proyek lamamu tetap ada di `www/icons/`.
2. Saat diuji di browser desktop/HP, baris `<script src="cordova.js"></script>` boleh menampilkan peringatan 404 ringan di console karena file itu otomatis dibuat saat proses *build* APK Cordova—tidak akan mengganggu jalannya aplikasi.
3. Di proyek Cordova, semua penjadwalan notifikasi lokal (**Daily Reminder** otomatis *skip* hari ini dengan `firstAt` besok jika sudah ada catatan, **Uang Saku Rutin** harian/mingguan/bulanan, dan **Backup Mingguan**) sudah terhubung lewat `notifService` di `js/utils.js`.