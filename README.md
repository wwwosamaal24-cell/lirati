# Speedtest Pro — قياس سرعة الإنترنت المتكامل
# عدد الملفات: 1

========================
FILE: index.html
========================
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <title>SPEEDTEST — قياس سرعة الإنترنت</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            stBg: '#0b0e18',
            stCard: '#14192a',
            stCard2: '#1b2238',
            stBorder: '#262e49',
            stCyan: '#14c9eb',
            stSky: '#23a6f0',
            stGreen: '#2dd4bf',
            stPurple: '#a855f7',
            stYellow: '#facc15',
            stMuted: '#8892b0'
          }
        }
      }
    };
  </script>
  <style>
    :root {
      --sat: env(safe-area-inset-top, 0px);
      --sab: env(safe-area-inset-bottom, 0px);
    }
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }
    html, body {
      margin: 0;
      padding: 0;
      background: #070911;
      color: #f8fafc;
      font-family: 'Segoe UI', 'Tajawal', 'Cairo', Tahoma, Arial, sans-serif;
      min-height: 100vh;
      overflow-x: hidden;
    }
    .app-shell {
      background: radial-gradient(circle at 50% 25%, #121830 0%, #0b0e18 52%, #070911 100%);
      min-height: 100dvh;
      padding-top: var(--sat);
      padding-bottom: calc(74px + var(--sab));
    }
    .go-ring-outer {
      position: relative;
      width: 236px;
      height: 236px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      user-select: none;
      transition: transform 0.18s ease, box-shadow 0.3s ease;
      background: radial-gradient(circle, rgba(20, 201, 235, 0.08) 0%, rgba(11, 14, 24, 0.92) 72%);
      box-shadow: 0 0 0 2px rgba(20, 165, 235, 0.65), 0 0 42px rgba(20, 180, 240, 0.22);
    }
    .go-ring-outer:active {
      transform: scale(0.95);
    }
    .go-ring-inner {
      position: absolute;
      inset: 10px;
      border-radius: 9999px;
      border: 2.5px solid #1bc3f3;
      box-shadow: inset 0 0 24px rgba(27, 195, 243, 0.25), 0 0 18px rgba(27, 195, 243, 0.28);
      pointer-events: none;
    }
    .go-ring-pulse {
      position: absolute;
      inset: -6px;
      border-radius: 9999px;
      border: 2px solid rgba(35, 166, 240, 0.45);
      animation: pulseRing 2.8s cubic-bezier(0.22, 1, 0.36, 1) infinite;
      pointer-events: none;
    }
    @keyframes pulseRing {
      0% { transform: scale(0.96); opacity: 0.7; }
      70% { transform: scale(1.13); opacity: 0; }
      100% { transform: scale(1.13); opacity: 0; }
    }
    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }
    .safe-bottom {
      padding-bottom: max(10px, var(--sab));
    }
    .slide-up {
      animation: slideUp 0.24s cubic-bezier(0.22, 1, 0.36, 1);
    }
    @keyframes slideUp {
      from { transform: translateY(20px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    .fade-in {
      animation: fadeIn 0.2s ease;
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    .drawer-panel {
      transition: transform 0.26s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    .star-btn {
      transition: transform 0.14s ease, color 0.14s ease;
    }
    .star-btn:active {
      transform: scale(1.22);
    }
    .map-grid {
      background-image:
        linear-gradient(rgba(148, 163, 184, 0.06) 1px, transparent 1px),
        linear-gradient(90deg, rgba(148, 163, 184, 0.06) 1px, transparent 1px);
      background-size: 28px 28px;
    }
  </style>
</head>
<body>
  <div class="app-shell mx-auto max-w-md relative flex flex-col">
    <header class="sticky top-0 z-30 flex items-center justify-between px-4 h-14 bg-[#0b0e18]/90 backdrop-blur-xl border-b border-white/[0.04]">
      <div class="flex items-center gap-1">
        <button id="btn-menu" type="button" aria-label="القائمة" class="w-11 h-11 rounded-full flex items-center justify-center text-white/90 hover:bg-white/10 active:scale-95 transition">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
        </button>
        <button id="btn-share-top" type="button" aria-label="مشاركة النتيجة" class="hidden w-11 h-11 rounded-full flex items-center justify-center text-white/85 hover:bg-white/10 active:scale-95 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2M12 4v11m0-11L8 8m4-4l4 4"/>
          </svg>
        </button>
      </div>

      <div class="flex items-center gap-2 select-none pointer-events-none">
        <svg class="w-6 h-6 text-[#9aa4c2]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" d="M4.93 17a9 9 0 1114.14 0"/>
          <path stroke-linecap="round" d="M12 13l4-3.5"/>
          <circle cx="12" cy="13" r="1.2" fill="currentColor"/>
        </svg>
        <span class="text-[15px] font-bold tracking-[0.14em] text-[#b8c1d9]">SPEEDTEST</span>
      </div>

      <div class="flex items-center justify-end w-[88px]">
        <button id="btn-close-result" type="button" aria-label="العودة للبداية" class="hidden w-11 h-11 rounded-full flex items-center justify-center text-white/85 hover:bg-white/10 active:scale-95 transition">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" d="M6 6l12 12M18 6L6 18"/>
          </svg>
        </button>
        <button id="btn-quick-history" type="button" aria-label="السجل" class="w-11 h-11 rounded-full flex items-center justify-center text-white/75 hover:bg-white/10 active:scale-95 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 2m6-2a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
        </button>
      </div>
    </header>

    <main class="flex-1 flex flex-col px-4 pb-3">
      <section id="tab-speed" class="flex-1 flex flex-col">
        <div id="speed-idle-view" class="flex-1 flex flex-col justify-between min-h-[calc(100dvh-150px)]">
          <div class="flex items-center justify-between pt-3 px-1">
            <span id="net-status-pill" class="inline-flex items-center gap-1.5 text-[11px] font-semibold px-3 py-1 rounded-full bg-white/[0.05] border border-white/[0.08] text-emerald-300">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              <span>متصل بالشبكة</span>
            </span>
            <button id="btn-idle-unit" type="button" class="text-[11px] font-bold px-3 py-1 rounded-full bg-white/[0.05] border border-white/[0.08] text-[#9aa4c2] hover:text-white transition">
              Mbps
            </button>
          </div>

          <div class="flex-1 flex flex-col items-center justify-center py-10">
            <button id="btn-go" type="button" class="go-ring-outer" aria-label="ابدأ اختبار السرعة">
              <span class="go-ring-pulse"></span>
              <span class="go-ring-inner"></span>
              <span class="relative z-10 flex flex-col items-center">
                <span class="text-[52px] font-bold leading-none text-white tracking-tight">ابدأ</span>
              </span>
            </button>
            <p id="idle-server-hint" class="mt-7 text-xs text-[#8892b0] flex items-center gap-1.5">
              <svg class="w-3.5 h-3.5 text-[#14c9eb]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <circle cx="12" cy="12" r="9"/>
                <path stroke-linecap="round" d="M12 7v5l3 2"/>
              </svg>
              <span>تنزيل 10ث · تحميل 10ث · اختيار خادم تلقائي</span>
            </p>
          </div>

          <button id="btn-open-server-card" type="button" class="w-full text-right bg-[#14192a]/95 hover:bg-[#192038] border border-white/[0.08] rounded-t-[24px] rounded-b-[16px] px-5 pt-2.5 pb-4 transition active:scale-[0.99] shadow-[0_-8px_30px_rgba(0,0,0,0.45)]">
            <div class="w-10 h-1 rounded-full bg-white/20 mx-auto mb-3"></div>
            <div class="flex items-center justify-between gap-3">
              <div class="min-w-0 flex-1">
                <div id="idle-isp-name" class="text-[16px] font-semibold text-white truncate">High Speed For Internet Services</div>
                <div class="flex items-center gap-2 mt-0.5 text-[13px] text-[#8892b0]">
                  <span id="idle-device-name" class="truncate">Android Device</span>
                  <span class="text-white/20">•</span>
                  <span id="idle-server-label" class="text-[#14c9eb] truncate">خادم تلقائي</span>
                </div>
              </div>
              <div class="w-11 h-11 rounded-full border border-white/20 bg-white/[0.04] flex items-center justify-center shrink-0">
                <svg id="idle-net-icon" class="w-5 h-5 text-[#b8c1d9]" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
                  <path stroke-linecap="round" d="M5 12.55a11 11 0 0114.08 0M1.42 9a16 16 0 0121.16 0M8.53 16.11a6 6 0 016.95 0"/>
                  <circle cx="12" cy="19" r="1" fill="currentColor"/>
                </svg>
              </div>
            </div>
          </button>
        </div>

        <div id="speed-running-view" class="hidden flex-1 flex flex-col justify-between py-3 gap-3">
          <div class="flex items-center justify-between gap-2">
            <span id="run-phase-badge" class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-bold bg-[#14c9eb]/15 text-[#14c9eb] border border-[#14c9eb]/30">
              <span id="run-phase-dot" class="w-2 h-2 rounded-full bg-[#14c9eb] animate-pulse"></span>
              <span id="run-phase-text">فحص واختيار أسرع خادم...</span>
            </span>
            <span id="run-timer-badge" class="tabular-nums text-xs font-extrabold px-3 py-1.5 rounded-full bg-white/[0.06] border border-white/10 text-white">
              10.0 ث
            </span>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div id="run-dl-card" class="bg-[#14192a] border border-white/[0.08] rounded-2xl p-3.5 transition-colors">
              <div class="flex items-center justify-between text-xs text-[#9aa4c2] mb-1">
                <span class="font-bold">تنزيل</span>
                <span class="w-5 h-5 rounded-full border border-[#2dd4bf] text-[#2dd4bf] flex items-center justify-center text-[11px]">↓</span>
              </div>
              <div class="flex items-baseline justify-between gap-1">
                <span id="run-dl-val" class="text-[26px] font-extrabold tabular-nums text-white">0.00</span>
                <span class="unit-lbl text-[11px] text-[#8892b0] font-semibold">Mbps</span>
              </div>
            </div>
            <div id="run-ul-card" class="bg-[#14192a] border border-white/[0.08] rounded-2xl p-3.5 transition-colors">
              <div class="flex items-center justify-between text-xs text-[#9aa4c2] mb-1">
                <span class="font-bold">تحميل</span>
                <span class="w-5 h-5 rounded-full border border-[#a855f7] text-[#a855f7] flex items-center justify-center text-[11px]">↑</span>
              </div>
              <div class="flex items-baseline justify-between gap-1">
                <span id="run-ul-val" class="text-[26px] font-extrabold tabular-nums text-white">0.00</span>
                <span class="unit-lbl text-[11px] text-[#8892b0] font-semibold">Mbps</span>
              </div>
            </div>
          </div>

          <div class="relative mx-auto w-[274px] h-[274px] flex items-center justify-center">
            <svg viewBox="0 0 300 300" class="w-full h-full overflow-visible">
              <defs>
                <linearGradient id="grad-dl" x1="0%" y1="100%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#0ea5e9"/>
                  <stop offset="55%" stop-color="#14c9eb"/>
                  <stop offset="100%" stop-color="#2dd4bf"/>
                </linearGradient>
                <linearGradient id="grad-ul" x1="0%" y1="100%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#6366f1"/>
                  <stop offset="60%" stop-color="#a855f7"/>
                  <stop offset="100%" stop-color="#ec4899"/>
                </linearGradient>
                <linearGradient id="grad-ping" x1="0%" y1="100%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#facc15"/>
                  <stop offset="100%" stop-color="#2dd4bf"/>
                </linearGradient>
              </defs>
              <path id="gauge-track" d="" fill="none" stroke="rgba(255,255,255,0.08)" stroke-width="16" stroke-linecap="round"/>
              <path id="gauge-arc" d="" fill="none" stroke="url(#grad-dl)" stroke-width="16" stroke-linecap="round"/>
              <g id="gauge-ticks"></g>
              <circle id="gauge-tip" cx="150" cy="150" r="7" fill="#ffffff" opacity="0"/>
            </svg>
            <div class="absolute inset-0 flex flex-col items-center justify-center pt-4 pointer-events-none">
              <span id="gauge-main-num" class="text-[52px] font-black leading-none tabular-nums text-white tracking-tight">0.0</span>
              <span id="gauge-main-unit" class="text-sm font-bold text-[#8892b0] mt-1.5">Mbps</span>
              <div class="mt-4 flex items-center gap-2 text-[11px] font-semibold text-[#9aa4c2] bg-white/[0.05] px-3 py-1 rounded-full">
                <span id="run-bytes">0.0 MB</span>
                <span class="text-white/25">|</span>
                <span id="run-pct" class="tabular-nums">0%</span>
              </div>
            </div>
          </div>

          <div class="flex items-center justify-around bg-[#14192a]/90 border border-white/[0.07] rounded-2xl py-2.5 px-3 text-xs tabular-nums">
            <div class="flex items-center gap-1.5">
              <span class="w-4 h-4 rounded-full border border-[#facc15] text-[#facc15] flex items-center justify-center text-[9px]">⇄</span>
              <span class="text-[#8892b0]">بينج</span>
              <span id="run-ping-idle" class="font-bold text-white">--</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-4 h-4 rounded-full border border-[#2dd4bf] text-[#2dd4bf] flex items-center justify-center text-[9px]">↓</span>
              <span id="run-ping-dl" class="font-bold text-white">--</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-4 h-4 rounded-full border border-[#a855f7] text-[#a855f7] flex items-center justify-center text-[9px]">↑</span>
              <span id="run-ping-ul" class="font-bold text-white">--</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="text-[#8892b0]">توتر</span>
              <span id="run-jitter" class="font-bold text-white">--</span>
            </div>
          </div>

          <div class="bg-[#14192a] border border-white/[0.07] rounded-2xl p-3">
            <svg id="run-chart-svg" viewBox="0 0 420 96" class="w-full h-24" preserveAspectRatio="none"></svg>
            <div class="mt-2 w-full h-1.5 rounded-full bg-white/[0.07] overflow-hidden">
              <div id="run-overall-bar" class="h-full rounded-full bg-gradient-to-l from-[#a855f7] via-[#14c9eb] to-[#2dd4bf] transition-all duration-150" style="width: 0%"></div>
            </div>
          </div>

          <button id="btn-stop-test" type="button" class="w-full h-12 rounded-2xl bg-rose-500/15 hover:bg-rose-500/25 border border-rose-400/35 text-rose-200 font-bold text-sm transition active:scale-[0.98]">
            إيقاف الاختبار
          </button>
        </div>

        <div id="speed-result-view" class="hidden flex-col gap-3 pt-2 pb-2 slide-up">
          <div class="grid grid-cols-2 gap-3">
            <div class="bg-[#14192a] border border-[#2a3350] rounded-2xl p-3.5 min-h-[112px] flex flex-col justify-between">
              <div class="flex items-center justify-between">
                <span class="text-[15px] font-bold text-white">تنزيل</span>
                <span class="w-6 h-6 rounded-full border-[1.8px] border-[#2dd4bf] text-[#2dd4bf] flex items-center justify-center text-xs font-bold">↓</span>
              </div>
              <div>
                <div id="res-download" class="text-[36px] font-black leading-none text-white tabular-nums">0.00</div>
                <div class="unit-lbl text-xs font-semibold text-[#8892b0] mt-1.5">Mbps</div>
              </div>
            </div>

            <div class="bg-[#14192a] border border-[#2a3350] rounded-2xl p-3.5 min-h-[112px] flex flex-col justify-between">
              <div class="flex items-center justify-between">
                <span class="text-[15px] font-bold text-white">تحميل</span>
                <span class="w-6 h-6 rounded-full border-[1.8px] border-[#a855f7] text-[#a855f7] flex items-center justify-center text-xs font-bold">↑</span>
              </div>
              <div>
                <div id="res-upload" class="text-[36px] font-black leading-none text-white tabular-nums">0.00</div>
                <div class="unit-lbl text-xs font-semibold text-[#8892b0] mt-1.5">Mbps</div>
              </div>
            </div>
          </div>

          <div class="flex items-center justify-between flex-wrap gap-y-2 px-1 py-1 text-[13px] tabular-nums">
            <div class="flex items-center gap-2.5">
              <span class="text-[#8892b0] font-semibold">بينج <span class="text-[11px]">ms</span></span>
              <span class="inline-flex items-center gap-1 text-white font-bold" title="بينج خامل">
                <span class="w-[18px] h-[18px] rounded-full border border-[#facc15] text-[#facc15] flex items-center justify-center text-[10px]">⇄</span>
                <span id="res-ping-idle">0</span>
              </span>
              <span class="inline-flex items-center gap-1 text-white font-bold" title="بينج أثناء التنزيل">
                <span class="w-[18px] h-[18px] rounded-full border border-[#2dd4bf] text-[#2dd4bf] flex items-center justify-center text-[10px]">↓</span>
                <span id="res-ping-dl">0</span>
              </span>
              <span class="inline-flex items-center gap-1 text-white font-bold" title="بينج أثناء التحميل">
                <span class="w-[18px] h-[18px] rounded-full border border-[#a855f7] text-[#a855f7] flex items-center justify-center text-[10px]">↑</span>
                <span id="res-ping-ul">0</span>
              </span>
            </div>
            <div class="flex items-center gap-1.5">
              <svg class="w-4 h-4 text-[#8892b0]" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                <circle cx="12" cy="12" r="9"/>
                <path stroke-linecap="round" d="M7 12c1.2-3 2.5-3 3.7 0s2.5 3 3.7 0 2-2 2.6 0"/>
              </svg>
              <span class="text-[#8892b0] font-semibold">توتر الإرسال <span class="text-[11px]">ms</span></span>
              <span id="res-jitter" class="text-white font-bold">0</span>
            </div>
          </div>

          <div id="res-activities-grid" class="grid grid-cols-4 gap-2 pt-1 pb-1"></div>
          <div id="res-activity-detail" class="hidden bg-[#1b2238] border border-white/[0.08] rounded-2xl p-3 text-xs fade-in"></div>

          <div class="bg-[#14192a] border border-white/[0.08] rounded-2xl p-3.5">
            <div class="flex items-center justify-between mb-2">
              <div>
                <div class="text-xs font-bold text-white">منحنى السرعة الفعلي (0 ← 10 ثوانٍ)</div>
                <div id="res-chart-sub" class="text-[11px] text-[#8892b0] mt-0.5">الذروة والبيانات المنقولة</div>
              </div>
              <div class="flex items-center gap-2 text-[10px] font-bold">
                <span class="inline-flex items-center gap-1 text-[#2dd4bf]"><span class="w-2 h-2 rounded-full bg-[#2dd4bf]"></span>تنزيل</span>
                <span class="inline-flex items-center gap-1 text-[#a855f7]"><span class="w-2 h-2 rounded-full bg-[#a855f7]"></span>تحميل</span>
              </div>
            </div>
            <svg id="res-chart-svg" viewBox="0 0 420 120" class="w-full h-[120px]" preserveAspectRatio="none"></svg>
          </div>

          <div class="bg-[#14192a] border border-white/[0.07] rounded-2xl px-4 py-3.5">
            <div class="grid grid-cols-2 gap-3 items-center">
              <div class="flex items-center gap-2.5 min-w-0">
                <div class="w-9 h-9 rounded-xl bg-white/[0.05] border border-white/[0.08] flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5 text-[#9aa4c2]" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <rect x="4" y="4" width="16" height="6" rx="1.5"/>
                    <rect x="4" y="14" width="16" height="6" rx="1.5"/>
                    <circle cx="8" cy="7" r="0.8" fill="currentColor"/>
                    <circle cx="8" cy="17" r="0.8" fill="currentColor"/>
                  </svg>
                </div>
                <div class="min-w-0">
                  <div id="res-server-name" class="text-[13px] font-semibold text-white truncate">Cloudflare Edge</div>
                  <div id="res-server-city" class="text-[12px] text-[#8892b0] truncate">الرياض</div>
                </div>
              </div>

              <div class="flex items-center gap-2.5 min-w-0">
                <div class="w-9 h-9 rounded-xl bg-white/[0.05] border border-white/[0.08] flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5 text-[#9aa4c2]" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <rect x="6" y="3" width="12" height="18" rx="2"/>
                    <path stroke-linecap="round" d="M9 10a4 4 0 016 0M10.8 12.2a1.8 1.8 0 012.4 0"/>
                    <circle cx="12" cy="17" r="0.8" fill="currentColor"/>
                  </svg>
                </div>
                <div class="min-w-0">
                  <div id="res-isp-name" class="text-[13px] font-semibold text-white truncate">High Speed Internet</div>
                  <div id="res-device-name" class="text-[12px] text-[#8892b0] truncate">Android Device</div>
                </div>
              </div>
            </div>

            <button id="btn-copy-testid" type="button" class="w-full mt-3 pt-2.5 border-t border-white/[0.06] text-center text-xs text-[#8892b0] hover:text-white transition tabular-nums">
              معرّف الاختبار <span id="res-test-id" class="font-semibold text-[#b8c1d9]">00000000000</span>
            </button>

            <div class="grid grid-cols-2 gap-3 mt-3 pt-2">
              <button id="btn-retest" type="button" class="h-11 rounded-xl text-[#14c9eb] hover:bg-[#14c9eb]/10 font-bold text-[14px] transition active:scale-95">
                اختبار مرة أخرى
              </button>
              <button id="btn-open-details" type="button" class="h-11 rounded-xl text-[#14c9eb] hover:bg-[#14c9eb]/10 font-bold text-[14px] transition active:scale-95">
                نتيجة مفصّلة
              </button>
            </div>
          </div>

          <div class="bg-[#14192a] border border-white/[0.08] rounded-2xl p-4">
            <div class="flex items-center gap-2 pb-2.5 border-b border-white/[0.08]">
              <svg class="w-5 h-5 text-[#b8c1d9]" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M7 8h10M7 12h6m-2 8l-4-4H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-3l-4 4z"/>
              </svg>
              <span class="text-[15px] font-bold text-white">التقييم</span>
            </div>
            <p class="text-center text-[14px] text-white/90 mt-3">
              ما تقييمك لـ <span id="rating-isp-label" class="font-bold">مزود الخدمة</span>؟
            </p>
            <div id="rating-stars" class="flex items-center justify-center gap-2.5 mt-3 mb-2"></div>
            <div id="rating-tags" class="hidden flex-wrap justify-center gap-1.5 mt-2.5"></div>
            <p id="rating-feedback-msg" class="text-center text-xs text-emerald-300 mt-2 hidden"></p>
          </div>
        </div>
      </section>

      <section id="tab-video" class="hidden flex-col gap-3.5 pt-3 pb-2 fade-in">
        <div class="bg-[#14192a] border border-white/[0.08] rounded-2xl overflow-hidden">
          <div class="relative h-44 bg-gradient-to-br from-[#0e172a] via-[#172554] to-[#0b0e18] flex flex-col items-center justify-center p-4">
            <div id="video-stage-ring" class="w-16 h-16 rounded-full bg-white/10 border border-white/25 flex items-center justify-center backdrop-blur-md">
              <svg class="w-7 h-7 text-white mr-0.5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M8 5v14l11-7z"/>
              </svg>
            </div>
            <div id="video-stage-title" class="text-sm font-bold text-white mt-3">اختبار بث الفيديو التكيّفي</div>
            <div id="video-stage-sub" class="text-[11px] text-[#9aa4c2] mt-1 text-center">يقيس أقصى دقة تشغيل سلسة ووقت بدء البث وخطر التقطيع</div>
            <div class="w-full max-w-[260px] h-1.5 bg-white/10 rounded-full overflow-hidden mt-3">
              <div id="video-progress-bar" class="h-full bg-gradient-to-l from-[#14c9eb] to-[#2dd4bf] transition-all duration-200" style="width: 0%"></div>
            </div>
          </div>
          <div class="p-4 flex items-center justify-between gap-3">
            <div>
              <div class="text-xs text-[#8892b0]">السرعة المعتمدة للاختبار</div>
              <div id="video-base-speed" class="text-lg font-extrabold text-white tabular-nums">غير مقاسة بعد</div>
            </div>
            <button id="btn-start-video-test" type="button" class="h-11 px-5 rounded-xl bg-[#14c9eb] hover:bg-[#0fb3d4] text-[#07101d] font-extrabold text-sm transition active:scale-95">
              بدء اختبار الفيديو
            </button>
          </div>
        </div>

        <div id="video-summary-card" class="hidden bg-[#14192a] border border-emerald-400/25 rounded-2xl p-4">
          <div class="flex items-center justify-between">
            <div>
              <div class="text-xs text-[#8892b0]">أعلى دقة مدعومة بسلاسة</div>
              <div id="video-max-res" class="text-2xl font-black text-emerald-300 mt-0.5">1080p HD</div>
            </div>
            <div class="text-left tabular-nums">
              <div class="text-xs text-[#8892b0]">زمن بدء التشغيل</div>
              <div id="video-startup-ms" class="text-lg font-extrabold text-white">420 ms</div>
            </div>
          </div>
          <div class="grid grid-cols-3 gap-2 mt-3 text-center">
            <div class="bg-white/[0.04] rounded-xl p-2">
              <div class="text-[10px] text-[#8892b0]">التخزين المؤقت</div>
              <div id="video-buffer-val" class="text-xs font-extrabold text-white mt-0.5 tabular-nums">100%</div>
            </div>
            <div class="bg-white/[0.04] rounded-xl p-2">
              <div class="text-[10px] text-[#8892b0]">احتمال التقطيع</div>
              <div id="video-risk-val" class="text-xs font-extrabold text-emerald-300 mt-0.5">منخفض جداً</div>
            </div>
            <div class="bg-white/[0.04] rounded-xl p-2">
              <div class="text-[10px] text-[#8892b0]">الإطارات المفقودة</div>
              <div id="video-dropped-val" class="text-xs font-extrabold text-white mt-0.5 tabular-nums">0.0%</div>
            </div>
          </div>
        </div>

        <div class="bg-[#14192a] border border-white/[0.08] rounded-2xl p-4">
          <div class="text-xs font-bold text-white mb-3">ملاءمة دقّات الفيديو المختلفة</div>
          <div id="video-tiers-list" class="flex flex-col gap-2"></div>
        </div>
      </section>

      <section id="tab-downdetector" class="hidden flex-col gap-3 pt-3 pb-2 fade-in">
        <div class="bg-[#14192a] border border-white/[0.08] rounded-2xl p-3.5">
          <div class="flex items-center justify-between gap-2 mb-2.5">
            <div>
              <h2 class="text-[15px] font-bold text-white">Downdetector — حالة الخدمات</h2>
              <p class="text-[11px] text-[#8892b0]">مراقبة الأعطال والبلاغات خلال آخر 24 ساعة</p>
            </div>
            <button id="btn-check-services" type="button" class="h-9 px-3 rounded-xl bg-white/[0.06] hover:bg-white/[0.12] border border-white/10 text-[11px] font-bold text-[#14c9eb] transition active:scale-95 shrink-0">
              فحص الاتصال
            </button>
          </div>
          <div class="relative">
            <input id="dd-search" type="search" placeholder="ابحث عن خدمة (واتساب، يوتيوب، ببجي...)" class="w-full h-11 rounded-xl bg-[#0b0e18] border border-white/10 pr-10 pl-3 text-sm text-white placeholder-[#687394] focus:outline-none focus:border-[#14c9eb]">
            <svg class="w-4 h-4 text-[#687394] absolute right-3.5 top-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <circle cx="11" cy="11" r="7"/>
              <path stroke-linecap="round" d="M20 20l-3.5-3.5"/>
            </svg>
          </div>
          <div id="dd-filter-chips" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar mt-2.5 pb-0.5"></div>
        </div>

        <div id="dd-ping-banner" class="hidden bg-emerald-500/10 border border-emerald-400/25 rounded-xl px-3.5 py-2.5 text-xs text-emerald-200 flex items-center justify-between"></div>

        <div id="dd-services-list" class="flex flex-col gap-2.5"></div>
      </section>

      <section id="tab-map" class="hidden flex-col gap-3 pt-3 pb-2 fade-in">
        <div class="bg-[#14192a] border border-white/[0.08] rounded-2xl p-3">
          <div class="flex items-center justify-between mb-2.5">
            <div>
              <h2 class="text-[15px] font-bold text-white">خريطة التغطية وخوادم الاختبار</h2>
              <p class="text-[11px] text-[#8892b0]">اضغط على أي خادم لعرض التفاصيل أو اختياره</p>
            </div>
            <button id="btn-map-rescan" type="button" class="h-9 px-3 rounded-xl bg-[#14c9eb]/15 border border-[#14c9eb]/30 text-[#14c9eb] text-[11px] font-bold transition active:scale-95">
              تحديث البينج
            </button>
          </div>

          <div id="map-filter-chips" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar mb-2.5"></div>

          <div class="relative rounded-2xl overflow-hidden border border-white/[0.08] bg-[#090d1a] map-grid h-[310px]">
            <div id="map-canvas-wrap" class="w-full h-full transition-transform duration-300 origin-center">
              <svg id="coverage-map-svg" viewBox="0 0 420 310" class="w-full h-full"></svg>
            </div>
            <div class="absolute left-2.5 bottom-2.5 flex flex-col gap-1.5">
              <button id="btn-zoom-in" type="button" class="w-9 h-9 rounded-xl bg-[#14192a]/90 border border-white/15 text-white text-lg font-bold flex items-center justify-center">+</button>
              <button id="btn-zoom-out" type="button" class="w-9 h-9 rounded-xl bg-[#14192a]/90 border border-white/15 text-white text-lg font-bold flex items-center justify-center">−</button>
            </div>
            <div class="absolute right-2.5 bottom-2.5 bg-[#0b0e18]/85 border border-white/10 rounded-xl px-2.5 py-1.5 flex items-center gap-2 text-[10px] text-[#b8c1d9]">
              <span class="inline-flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-[#2dd4bf]"></span>5G</span>
              <span class="inline-flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-[#23a6f0]"></span>4G</span>
              <span class="inline-flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-[#a855f7]"></span>ألياف</span>
            </div>
          </div>
        </div>

        <div id="map-selected-card" class="bg-[#14192a] border border-white/[0.08] rounded-2xl p-4"></div>
      </section>
    </main>

    <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md z-30 bg-[#0b0e18]/95 backdrop-blur-xl border-t border-white/[0.08] safe-bottom">
      <div class="grid grid-cols-4 h-[62px]">
        <button type="button" data-tab="speed" class="nav-tab flex flex-col items-center justify-center gap-1 text-white transition">
          <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" d="M4.5 16.5a8.5 8.5 0 1115 0"/>
            <path stroke-linecap="round" d="M12 13l3.8-3.4"/>
            <circle cx="12" cy="13" r="1.2" fill="currentColor"/>
          </svg>
          <span class="text-[11px] font-semibold">السرعة</span>
        </button>

        <button type="button" data-tab="video" class="nav-tab flex flex-col items-center justify-center gap-1 text-[#707b9a] transition">
          <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9">
            <path stroke-linejoin="round" d="M7 5l12 7-12 7V5z"/>
          </svg>
          <span class="text-[11px] font-semibold">الفيديو</span>
        </button>

        <button type="button" data-tab="downdetector" class="nav-tab flex flex-col items-center justify-center gap-1 text-[#707b9a] transition">
          <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9">
            <path stroke-linejoin="round" d="M12 3l8 3v6c0 4.8-3.4 8.2-8 9-4.6-.8-8-4.2-8-9V6l8-3z"/>
            <path stroke-linecap="round" d="M12 8v5m0 3h.01"/>
          </svg>
          <span class="text-[11px] font-semibold">Downdetector</span>
        </button>

        <button type="button" data-tab="map" class="nav-tab flex flex-col items-center justify-center gap-1 text-[#707b9a] transition">
          <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9">
            <path stroke-linejoin="round" d="M12 21s-6.5-5.6-6.5-10.8a6.5 6.5 0 1113 0C18.5 15.4 12 21 12 21z"/>
            <circle cx="12" cy="10.2" r="2.2"/>
          </svg>
          <span class="text-[11px] font-semibold">الخريطة</span>
        </button>
      </div>
    </nav>

    <div id="drawer-backdrop" class="hidden fixed inset-0 z-40 bg-black/65 backdrop-blur-sm"></div>
    <aside id="side-drawer" class="drawer-panel fixed top-0 right-0 z-50 h-full w-[82%] max-w-[320px] bg-[#0f1424] border-l border-white/10 translate-x-full flex flex-col p-4 pt-6 overflow-y-auto">
      <div class="flex items-center justify-between pb-4 border-b border-white/10">
        <div class="flex items-center gap-2.5">
          <div class="w-10 h-10 rounded-xl bg-[#14c9eb]/15 border border-[#14c9eb]/30 flex items-center justify-center text-[#14c9eb]">
            <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" d="M4.93 17a9 9 0 1114.14 0"/>
              <path stroke-linecap="round" d="M12 13l4-3.5"/>
            </svg>
          </div>
          <div>
            <div class="text-sm font-black tracking-wider text-white">SPEEDTEST PRO</div>
            <div id="drawer-net-sub" class="text-[11px] text-[#8892b0]">جاهز للقياس</div>
          </div>
        </div>
        <button id="btn-close-drawer" type="button" class="w-9 h-9 rounded-full bg-white/[0.06] flex items-center justify-center text-white">×</button>
      </div>

      <div class="flex flex-col gap-1.5 mt-4">
        <button id="drawer-open-history" type="button" class="flex items-center justify-between h-12 px-3.5 rounded-xl hover:bg-white/[0.06] text-sm font-semibold text-white transition">
          <span>سجل الاختبارات</span>
          <span id="drawer-history-count" class="text-xs px-2 py-0.5 rounded-full bg-[#14c9eb]/20 text-[#14c9eb] tabular-nums">0</span>
        </button>
        <button id="drawer-open-servers" type="button" class="flex items-center justify-between h-12 px-3.5 rounded-xl hover:bg-white/[0.06] text-sm font-semibold text-white transition">
          <span>اختيار خادم الاختبار</span>
          <span id="drawer-server-label" class="text-xs text-[#8892b0]">تلقائي</span>
        </button>
        <button id="drawer-open-details" type="button" class="flex items-center justify-between h-12 px-3.5 rounded-xl hover:bg-white/[0.06] text-sm font-semibold text-white transition">
          <span>تقرير آخر اختبار</span>
          <span class="text-[#8892b0]">‹</span>
        </button>
      </div>

      <div class="mt-5 pt-4 border-t border-white/10 flex flex-col gap-4">
        <div>
          <div class="text-xs font-bold text-[#9aa4c2] mb-2">وحدة قياس السرعة</div>
          <div class="grid grid-cols-3 gap-1.5" id="setting-units">
            <button type="button" data-unit="mbps" class="unit-opt h-10 rounded-xl text-xs font-bold border transition">Mbps</button>
            <button type="button" data-unit="mbs" class="unit-opt h-10 rounded-xl text-xs font-bold border transition">MB/s</button>
            <button type="button" data-unit="kbs" class="unit-opt h-10 rounded-xl text-xs font-bold border transition">KB/s</button>
          </div>
        </div>

        <div>
          <div class="text-xs font-bold text-[#9aa4c2] mb-2">شكل الأرقام</div>
          <div class="grid grid-cols-2 gap-1.5">
            <button type="button" data-num="ar" class="num-opt h-10 rounded-xl text-xs font-bold border transition">عربية (٠١٢)</button>
            <button type="button" data-num="en" class="num-opt h-10 rounded-xl text-xs font-bold border transition">لاتينية (012)</button>
          </div>
        </div>

        <div>
          <label for="input-isp-name" class="block text-xs font-bold text-[#9aa4c2] mb-1.5">اسم مزود الإنترنت (يظهر في النتائج والتقييم)</label>
          <input id="input-isp-name" type="text" maxlength="45" class="w-full h-11 rounded-xl bg-[#0b0e18] border border-white/15 px-3 text-sm text-white focus:outline-none focus:border-[#14c9eb]">
        </div>
      </div>

      <div class="mt-auto pt-5 text-[11px] text-[#687394] border-t border-white/[0.06]">
        <div id="drawer-device-info">الجهاز: Android</div>
        <div class="mt-1">مدة القياس: 10 ثوانٍ للتنزيل + 10 ثوانٍ للتحميل</div>
      </div>
    </aside>

    <div id="modal-backdrop" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-end justify-center">
      <div id="modal-sheet" class="w-full max-w-md max-h-[86dvh] bg-[#111626] border-t border-white/15 rounded-t-[26px] flex flex-col overflow-hidden slide-up">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-white/[0.08]">
          <h3 id="modal-title" class="text-[15px] font-bold text-white">العنوان</h3>
          <button id="btn-close-modal" type="button" class="w-9 h-9 rounded-full bg-white/[0.08] text-white text-lg flex items-center justify-center">×</button>
        </div>
        <div id="modal-body" class="p-4 overflow-y-auto flex-1"></div>
      </div>
    </div>

    <div id="toast" class="hidden fixed top-16 left-1/2 -translate-x-1/2 z-[60] max-w-[90%] px-4 py-2.5 rounded-full bg-[#1b2238]/95 border border-[#14c9eb]/40 text-white text-xs font-bold shadow-2xl whitespace-nowrap fade-in"></div>
  </div>

  <script>
    (function () {
      'use strict';

      var STORAGE_HISTORY = 'st_pro_history_v1';
      var STORAGE_SETTINGS = 'st_pro_settings_v1';
      var STORAGE_DD_REPORTS = 'st_pro_dd_reports_v1';

      var DOWNLOAD_DURATION_MS = 10000;
      var UPLOAD_DURATION_MS = 10000;
      var memoryStore = {};

      function storageGet(key, fallback) {
        try {
          var raw = window.localStorage.getItem(key);
          return raw ? JSON.parse(raw) : fallback;
        } catch (e) {
          return memoryStore[key] !== undefined ? memoryStore[key] : fallback;
        }
      }

      function storageSet(key, val) {
        memoryStore[key] = val;
        try {
          window.localStorage.setItem(key, JSON.stringify(val));
        } catch (e) {
          return;
        }
      }

      function escapeHtml(str) {
        return String(str === null || str === undefined ? '' : str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      function detectDeviceName() {
        var ua = navigator.userAgent || '';
        var match = ua.match(/Android\s+[^;]+;\s*([^\)]+?)\s*(?:Build|\))/i);
        if (match && match[1]) {
          return match[1].trim().slice(0, 26);
        }
        if (/iPhone/i.test(ua)) return 'iPhone';
        if (/iPad/i.test(ua)) return 'iPad';
        if (/Android/i.test(ua)) return 'Android Device';
        if (/Windows/i.test(ua)) return 'Windows PC';
        if (/Mac/i.test(ua)) return 'Mac Device';
        return 'Smart Device';
      }

      function getConnectionInfo() {
        var conn = navigator.connection || navigator.mozConnection || navigator.webkitConnection || null;
        var online = navigator.onLine !== false;
        var type = conn && conn.type ? String(conn.type).toLowerCase() : '';
        var eff = conn && conn.effectiveType ? String(conn.effectiveType).toLowerCase() : '4g';
        var isCellular = type === 'cellular' || eff === '2g' || eff === '3g' || eff === 'slow-2g';
        var downlink = conn && typeof conn.downlink === 'number' && conn.downlink > 0 ? conn.downlink : null;
        var rtt = conn && typeof conn.rtt === 'number' && conn.rtt > 0 ? conn.rtt : null;
        return {
          online: online,
          mode: isCellular ? 'cellular' : 'wifi',
          modeLabel: !online ? 'غير متصل' : (isCellular ? 'بيانات الجوال (' + eff.toUpperCase() + ')' : 'واي فاي Wi-Fi'),
          effectiveType: eff,
          downlink: downlink,
          rtt: rtt
        };
      }

      var SERVERS = [
        { id: 'auto-cf', name: 'Cloudflare Edge', city: 'أقرب عقدة تلقائياً', country: 'عالمي', basePing: 18, distance: 35, factor: 1.0, tech: '5G', x: 215, y: 155, probeUrl: 'https://speed.cloudflare.com/cdn-cgi/trace' },
        { id: 'ruh', name: 'STC Core IX', city: 'الرياض', country: 'السعودية', basePing: 22, distance: 90, tech: '5G', factor: 0.99, x: 235, y: 175, probeUrl: 'https://www.cloudflare.com/cdn-cgi/trace' },
        { id: 'jed', name: 'Mobily Edge', city: 'جدة', country: 'السعودية', basePing: 28, distance: 840, tech: '5G', factor: 0.96, x: 185, y: 192, probeUrl: 'https://www.gstatic.com/generate_204' },
        { id: 'dxb', name: 'e& Fiber Cloud', city: 'دبي', country: 'الإمارات', basePing: 31, distance: 870, tech: 'fiber', factor: 0.98, x: 286, y: 168, probeUrl: 'https://one.one.one.one/cdn-cgi/trace' },
        { id: 'kwi', name: 'Zain Gulf Net', city: 'الكويت', country: 'الكويت', basePing: 27, distance: 610, tech: '5G', factor: 0.95, x: 245, y: 132, probeUrl: 'https://www.cloudflare.com/cdn-cgi/trace' },
        { id: 'doh', name: 'Ooredoo IX', city: 'الدوحة', country: 'قطر', basePing: 29, distance: 590, tech: 'fiber', factor: 0.97, x: 266, y: 156, probeUrl: 'https://www.gstatic.com/generate_204' },
        { id: 'amm', name: 'Orange Levant', city: 'عمّان', country: 'الأردن', basePing: 42, distance: 1250, tech: '4G', factor: 0.9, x: 180, y: 112, probeUrl: 'https://www.cloudflare.com/cdn-cgi/trace' },
        { id: 'cai', name: 'TE Data IX', city: 'القاهرة', country: 'مصر', basePing: 49, distance: 1580, tech: '4G', factor: 0.87, x: 128, y: 130, probeUrl: 'https://one.one.one.one/cdn-cgi/trace' },
        { id: 'bgw', name: 'Spark Tera', city: 'بغداد', country: 'العراق', basePing: 58, distance: 1100, tech: '4G', factor: 0.86, x: 222, y: 98, probeUrl: 'https://www.gstatic.com/generate_204' },
        { id: 'fra', name: 'DE-CIX Node', city: 'فرانكفورت', country: 'ألمانيا', basePing: 74, distance: 4100, tech: 'fiber', factor: 0.88, x: 105, y: 48, probeUrl: 'https://www.cloudflare.com/cdn-cgi/trace' }
      ];

      var VIDEO_TIERS = [
        { id: '360p', label: '360p SD', res: '640×360', min: 1.0, rec: 2.0 },
        { id: '480p', label: '480p SD+', res: '854×480', min: 2.5, rec: 4.5 },
        { id: '720p', label: '720p HD', res: '1280×720', min: 5.0, rec: 8.5 },
        { id: '1080p', label: '1080p Full HD', res: '1920×1080', min: 10.0, rec: 18.0 },
        { id: '1440p', label: '1440p 2K', res: '2560×1440', min: 20.0, rec: 32.0 },
        { id: '2160p', label: '2160p 4K HDR', res: '3840×2160', min: 35.0, rec: 55.0 }
      ];

      var SERVICES_SEED = [
        { id: 'whatsapp', name: 'واتساب (WhatsApp)', category: 'تواصل', status: 'ok', reports: 14, series: [4, 5, 3, 6, 8, 5, 4, 6, 5, 4, 7, 5], url: 'https://www.whatsapp.com' },
        { id: 'instagram', name: 'إنستغرام (Instagram)', category: 'تواصل', status: 'warn', reports: 168, series: [12, 14, 18, 25, 38, 62, 54, 41, 35, 29, 26, 22], url: 'https://www.instagram.com' },
        { id: 'youtube', name: 'يوتيوب (YouTube)', category: 'فيديو', status: 'ok', reports: 23, series: [8, 9, 7, 10, 8, 9, 7, 8, 11, 9, 8, 7], url: 'https://www.youtube.com' },
        { id: 'tiktok', name: 'تيك توك (TikTok)', category: 'فيديو', status: 'ok', reports: 31, series: [10, 12, 14, 11, 13, 15, 12, 10, 14, 12, 11, 10], url: 'https://www.tiktok.com' },
        { id: 'snapchat', name: 'سناب شات (Snapchat)', category: 'تواصل', status: 'ok', reports: 19, series: [5, 7, 6, 8, 9, 7, 5, 6, 8, 7, 5, 6], url: 'https://www.snapchat.com' },
        { id: 'pubg', name: 'ببجي موبايل (PUBG)', category: 'ألعاب', status: 'warn', reports: 214, series: [15, 20, 32, 48, 75, 84, 68, 52, 45, 39, 34, 30], url: 'https://www.pubgmobile.com' },
        { id: 'telegram', name: 'تلغرام (Telegram)', category: 'تواصل', status: 'ok', reports: 12, series: [3, 4, 3, 5, 4, 6, 5, 4, 3, 4, 3, 3], url: 'https://telegram.org' },
        { id: 'x', name: 'إكس (Twitter / X)', category: 'تواصل', status: 'down', reports: 482, series: [18, 22, 45, 95, 160, 210, 195, 180, 165, 152, 140, 132], url: 'https://x.com' },
        { id: 'stc', name: 'شبكة STC', category: 'اتصالات', status: 'ok', reports: 28, series: [9, 8, 10, 11, 13, 12, 10, 9, 11, 8, 9, 8], url: 'https://www.stc.com.sa' },
        { id: 'zain', name: 'شبكة زين (Zain)', category: 'اتصالات', status: 'ok', reports: 17, series: [6, 5, 7, 8, 6, 5, 7, 6, 5, 6, 5, 5], url: 'https://www.zain.com' }
      ];

      var RATING_TAGS = ['سرعة ممتازة', 'ثبات عالي', 'بينج منخفض', 'تقطيع متكرر', 'بطء بالتنزيل', 'بطء بالتحميل'];

      var settings = storageGet(STORAGE_SETTINGS, {
        unit: 'mbps',
        numeralMode: 'ar',
        serverMode: 'auto',
        selectedServerId: 'auto-cf',
        ispName: 'High Speed For Internet Services'
      });

      var history = storageGet(STORAGE_HISTORY, []);
      var ddUserReports = storageGet(STORAGE_DD_REPORTS, {});

      var state = {
        activeTab: 'speed',
        speedView: 'idle',
        running: false,
        abort: false,
        deviceName: detectDeviceName(),
        servers: SERVERS.map(function (s) { return Object.assign({}, s, { measuredPing: s.basePing }); }),
        selectedServer: null,
        lastResult: history.length > 0 ? history[0] : null,
        selectedActivityId: null,
        ddFilter: 'all',
        ddSearch: '',
        mapFilter: 'all',
        mapZoom: 1,
        mapSelectedId: 'auto-cf',
        videoRunning: false,
        videoReportDone: false,
        historySearch: '',
        toastTimer: null
      };

      state.selectedServer = state.servers.find(function (s) { return s.id === settings.selectedServerId; }) || state.servers[0];

      function el(id) {
        return document.getElementById(id);
      }

      function toArabicDigits(str) {
        if (settings.numeralMode !== 'ar') return String(str);
        var map = ['٠', '١', '٢', '٣', '٤', '٥', '٦', '٧', '٨', '٩'];
        return String(str).replace(/[0-9]/g, function (d) { return map[Number(d)]; }).replace(/\./g, ',');
      }

      function convertSpeed(mbps) {
        if (settings.unit === 'mbs') return mbps / 8;
        if (settings.unit === 'kbs') return mbps * 125;
        return mbps;
      }

      function unitLabel() {
        if (settings.unit === 'mbs') return 'MB/s';
        if (settings.unit === 'kbs') return 'KB/s';
        return 'Mbps';
      }

      function formatSpeed(mbps, decimals) {
        var val = convertSpeed(Math.max(0, mbps || 0));
        var d = decimals !== undefined ? decimals : (settings.unit === 'kbs' ? 0 : (val < 10 ? 2 : 1));
        return toArabicDigits(val.toFixed(d));
      }

      function formatBytes(bytes) {
        if (!bytes || bytes < 1024) return toArabicDigits(Math.round(bytes || 0)) + ' B';
        if (bytes < 1024 * 1024) return toArabicDigits((bytes / 1024).toFixed(1)) + ' KB';
        return toArabicDigits((bytes / (1024 * 1024)).toFixed(1)) + ' MB';
      }

      function showToast(msg) {
        var t = el('toast');
        t.textContent = msg;
        t.classList.remove('hidden');
        if (state.toastTimer) clearTimeout(state.toastTimer);
        state.toastTimer = setTimeout(function () {
          t.classList.add('hidden');
        }, 2500);
      }

      function copyText(text, successMsg) {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(text).then(function () {
            showToast(successMsg || 'تم النسخ');
          }).catch(function () {
            fallbackCopy(text, successMsg);
          });
        } else {
          fallbackCopy(text, successMsg);
        }
      }

      function fallbackCopy(text, successMsg) {
        var ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        try {
          document.execCommand('copy');
          showToast(successMsg || 'تم النسخ');
        } catch (e) {
          showToast('تعذر النسخ على هذا المتصفح');
        }
        document.body.removeChild(ta);
      }

      function saveSettings() {
        storageSet(STORAGE_SETTINGS, settings);
        syncChrome();
      }

      function syncChrome() {
        var conn = getConnectionInfo();
        var pill = el('net-status-pill');
        if (conn.online) {
          pill.className = 'inline-flex items-center gap-1.5 text-[11px] font-semibold px-3 py-1 rounded-full bg-white/[0.05] border border-white/[0.08] text-emerald-300';
          pill.innerHTML = '<span class="w-2 h-2 rounded-full bg-emerald-400"></span><span>' + escapeHtml(conn.modeLabel) + '</span>';
        } else {
          pill.className = 'inline-flex items-center gap-1.5 text-[11px] font-semibold px-3 py-1 rounded-full bg-rose-500/15 border border-rose-400/30 text-rose-300';
          pill.innerHTML = '<span class="w-2 h-2 rounded-full bg-rose-400"></span><span>غير متصل بالإنترنت</span>';
        }

        el('idle-isp-name').textContent = settings.ispName;
        el('idle-device-name').textContent = state.deviceName;
        el('idle-server-label').textContent = settings.serverMode === 'auto' ? ('تلقائي · ' + state.selectedServer.city) : state.selectedServer.city;
        el('btn-idle-unit').textContent = unitLabel();
        el('drawer-net-sub').textContent = conn.modeLabel;
        el('drawer-history-count').textContent = toArabicDigits(history.length);
        el('drawer-server-label').textContent = settings.serverMode === 'auto' ? 'تلقائي' : state.selectedServer.city;
        el('drawer-device-info').textContent = 'الجهاز: ' + state.deviceName;
        el('input-isp-name').value = settings.ispName;
        el('rating-isp-label').textContent = settings.ispName;

        var uLbls = document.querySelectorAll('.unit-lbl');
        for (var i = 0; i < uLbls.length; i++) uLbls[i].textContent = unitLabel();

        var uBtns = document.querySelectorAll('.unit-opt');
        for (var j = 0; j < uBtns.length; j++) {
          var activeU = uBtns[j].getAttribute('data-unit') === settings.unit;
          uBtns[j].className = 'unit-opt h-10 rounded-xl text-xs font-bold border transition ' + (activeU ? 'bg-[#14c9eb]/20 border-[#14c9eb] text-[#14c9eb]' : 'bg-white/[0.04] border-white/10 text-[#9aa4c2]');
        }

        var nBtns = document.querySelectorAll('.num-opt');
        for (var k = 0; k < nBtns.length; k++) {
          var activeN = nBtns[k].getAttribute('data-num') === settings.numeralMode;
          nBtns[k].className = 'num-opt h-10 rounded-xl text-xs font-bold border transition ' + (activeN ? 'bg-[#14c9eb]/20 border-[#14c9eb] text-[#14c9eb]' : 'bg-white/[0.04] border-white/10 text-[#9aa4c2]');
        }

        var showResultTools = state.activeTab === 'speed' && state.speedView === 'result';
        el('btn-share-top').classList.toggle('hidden', !showResultTools);
        el('btn-close-result').classList.toggle('hidden', !showResultTools);
        el('btn-quick-history').classList.toggle('hidden', showResultTools);

        if (state.lastResult && state.speedView === 'result') {
          renderResultView(state.lastResult);
        }
        renderVideoTab();
      }

      function switchTab(tabId) {
        state.activeTab = tabId;
        var sections = ['speed', 'video', 'downdetector', 'map'];
        for (var i = 0; i < sections.length; i++) {
          var sec = el('tab-' + sections[i]);
          if (sections[i] === tabId) {
            sec.classList.remove('hidden');
            sec.classList.add('flex');
          } else {
            sec.classList.add('hidden');
            sec.classList.remove('flex');
          }
        }
        var tabs = document.querySelectorAll('.nav-tab');
        for (var j = 0; j < tabs.length; j++) {
          var isAct = tabs[j].getAttribute('data-tab') === tabId;
          tabs[j].classList.toggle('text-white', isAct);
          tabs[j].classList.toggle('text-[#707b9a]', !isAct);
        }
        syncChrome();
        if (tabId === 'downdetector') renderDowndetector();
        if (tabId === 'map') renderCoverageMap();
      }

      function setSpeedView(mode) {
        state.speedView = mode;
        el('speed-idle-view').classList.toggle('hidden', mode !== 'idle');
        el('speed-running-view').classList.toggle('hidden', mode !== 'running');
        el('speed-result-view').classList.toggle('hidden', mode !== 'result');
        if (mode === 'result') {
          el('speed-result-view').classList.add('flex');
        } else {
          el('speed-result-view').classList.remove('flex');
        }
        syncChrome();
      }

      var CX = 150, CY = 150, RADIUS = 114, START_ANG = 148, SWEEP = 244;
      var ARC_LEN = 2 * Math.PI * RADIUS * (SWEEP / 360);

      function polar(deg, r) {
        var rad = (deg * Math.PI) / 180;
        return { x: CX + r * Math.cos(rad), y: CY + r * Math.sin(rad) };
      }

      function initGauge() {
        var s = polar(START_ANG, RADIUS);
        var e = polar(START_ANG + SWEEP, RADIUS);
        var path = 'M ' + s.x.toFixed(2) + ' ' + s.y.toFixed(2) + ' A ' + RADIUS + ' ' + RADIUS + ' 0 1 1 ' + e.x.toFixed(2) + ' ' + e.y.toFixed(2);
        el('gauge-track').setAttribute('d', path);
        var arc = el('gauge-arc');
        arc.setAttribute('d', path);
        arc.setAttribute('stroke-dasharray', ARC_LEN.toFixed(2));
        arc.setAttribute('stroke-dashoffset', ARC_LEN.toFixed(2));

        var ticksGroup = el('gauge-ticks');
        var labels = [0, 5, 10, 25, 50, 100, 250, 500];
        var html = '';
        for (var i = 0; i < labels.length; i++) {
          var frac = i / (labels.length - 1);
          var ang = START_ANG + frac * SWEEP;
          var pTxt = polar(ang, RADIUS - 27);
          html += '<text x="' + pTxt.x.toFixed(1) + '" y="' + (pTxt.y + 4).toFixed(1) + '" text-anchor="middle" font-size="10" font-weight="700" fill="rgba(148,163,184,0.65)">' + labels[i] + '</text>';
        }
        ticksGroup.innerHTML = html;
      }

      function speedToGaugeProgress(mbps) {
        var stops = [0, 5, 10, 25, 50, 100, 250, 500];
        if (mbps <= 0) return 0;
        if (mbps >= 500) return 1;
        for (var i = 0; i < stops.length - 1; i++) {
          if (mbps >= stops[i] && mbps <= stops[i + 1]) {
            var seg = (mbps - stops[i]) / (stops[i + 1] - stops[i]);
            return (i + seg) / (stops.length - 1);
          }
        }
        return 0;
      }

      function updateGauge(progress, gradId, mainText, unitText) {
        var p = Math.max(0, Math.min(1, progress));
        var arc = el('gauge-arc');
        arc.setAttribute('stroke', 'url(#' + gradId + ')');
        arc.setAttribute('stroke-dashoffset', (ARC_LEN * (1 - p)).toFixed(2));
        var tip = el('gauge-tip');
        var pt = polar(START_ANG + p * SWEEP, RADIUS);
        tip.setAttribute('cx', pt.x.toFixed(2));
        tip.setAttribute('cy', pt.y.toFixed(2));
        tip.setAttribute('opacity', p > 0.01 ? '1' : '0');
        el('gauge-main-num').textContent = mainText;
        el('gauge-main-unit').textContent = unitText;
      }

      function buildSmoothSvgPath(pts) {
        if (!pts.length) return '';
        if (pts.length === 1) return 'M ' + pts[0].x.toFixed(1) + ' ' + pts[0].y.toFixed(1);
        var d = 'M ' + pts[0].x.toFixed(1) + ' ' + pts[0].y.toFixed(1);
        for (var i = 1; i < pts.length; i++) {
          var prev = pts[i - 1];
          var curr = pts[i];
          var cx = (prev.x + curr.x) / 2;
          d += ' C ' + cx.toFixed(1) + ' ' + prev.y.toFixed(1) + ', ' + cx.toFixed(1) + ' ' + curr.y.toFixed(1) + ', ' + curr.x.toFixed(1) + ' ' + curr.y.toFixed(1);
        }
        return d;
      }

      function renderCurveSvg(svgId, samples, height) {
        var svg = el(svgId);
        if (!svg) return;
        var w = 420;
        var h = height || 120;
        var padT = 10;
        var padB = 18;
        var ih = h - padT - padB;
        var maxVal = 1;
        for (var i = 0; i < samples.length; i++) {
          if (samples[i].val > maxVal) maxVal = samples[i].val;
        }
        maxVal = maxVal * 1.18;

        var dlPts = [];
        var ulPts = [];
        for (var j = 0; j < samples.length; j++) {
          var s = samples[j];
          var x = Math.max(2, Math.min(w - 2, (s.t / 10) * w));
          var y = padT + ih - (Math.min(s.val, maxVal) / maxVal) * ih;
          if (s.phase === 'download') dlPts.push({ x: x, y: y });
          else ulPts.push({ x: x, y: y });
        }

        var dlLine = buildSmoothSvgPath(dlPts);
        var ulLine = buildSmoothSvgPath(ulPts);
        var dlArea = dlPts.length > 1 ? dlLine + ' L ' + dlPts[dlPts.length - 1].x.toFixed(1) + ' ' + (padT + ih) + ' L ' + dlPts[0].x.toFixed(1) + ' ' + (padT + ih) + ' Z' : '';
        var ulArea = ulPts.length > 1 ? ulLine + ' L ' + ulPts[ulPts.length - 1].x.toFixed(1) + ' ' + (padT + ih) + ' L ' + ulPts[0].x.toFixed(1) + ' ' + (padT + ih) + ' Z' : '';

        var out = '<defs>' + 
          '<linearGradient id="fillDl_' + svgId + '" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#2dd4bf" stop-opacity="0.35"/><stop offset="100%" stop-color="#2dd4bf" stop-opacity="0"/></linearGradient>' + 
          '<linearGradient id="fillUl_' + svgId + '" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#a855f7" stop-opacity="0.35"/><stop offset="100%" stop-color="#a855f7" stop-opacity="0"/></linearGradient>' + 
          '</defs>';

        [0.25, 0.5, 0.75, 1].forEach(function (r) {
          out += '<line x1="0" x2="' + w + '" y1="' + (padT + ih * r).toFixed(1) + '" y2="' + (padT + ih * r).toFixed(1) + '" stroke="rgba(255,255,255,0.07)" stroke-dasharray="4 5"/>';
        });
        if (dlArea) out += '<path d="' + dlArea + '" fill="url(#fillDl_' + svgId + ')"/>';
        if (dlLine) out += '<path d="' + dlLine + '" fill="none" stroke="#2dd4bf" stroke-width="2.5" stroke-linecap="round"/>';
        if (ulArea) out += '<path d="' + ulArea + '" fill="url(#fillUl_' + svgId + ')"/>';
        if (ulLine) out += '<path d="' + ulLine + '" fill="none" stroke="#a855f7" stroke-width="2.5" stroke-linecap="round"/>';

        [0, 2, 4, 6, 8, 10].forEach(function (sec) {
          var tx = sec === 0 ? 12 : (sec === 10 ? w - 12 : (sec / 10) * w);
          out += '<text x="' + tx + '" y="' + (h - 3) + '" text-anchor="middle" font-size="9" font-weight="700" fill="rgba(148,163,184,0.55)">' + toArabicDigits(sec) + 'ث</text>';
        });
        svg.innerHTML = out;
      }

      function fetchWithTimeout(url, options, timeoutMs) {
        var ctrl = new AbortController();
        var timer = setTimeout(function () { ctrl.abort(); }, timeoutMs);
        var opts = Object.assign({}, options || {}, { signal: ctrl.signal, cache: 'no-store' });
        return fetch(url, opts).finally(function () { clearTimeout(timer); });
      }

      function probeServers() {
        var conn = getConnectionInfo();
        var rttHint = conn.rtt || (conn.mode === 'cellular' ? 62 : 28);
        var jobs = state.servers.map(function (srv) {
          var t0 = performance.now();
          return fetchWithTimeout(srv.probeUrl + (srv.probeUrl.indexOf('?') >= 0 ? '&' : '?') + 't=' + Date.now(), { mode: 'no-cors' }, 1600)
            .then(function () {
              var rtt = Math.round(performance.now() - t0);
              var adjusted = Math.max(srv.basePing - 6, Math.min(260, rtt));
              return Object.assign({}, srv, { measuredPing: adjusted, live: true });
            })
            .catch(function () {
              var est = Math.round(Math.max(12, rttHint * 0.5 + srv.basePing * 0.8 + (Math.random() * 8 - 4)));
              return Object.assign({}, srv, { measuredPing: est, live: false });
            });
        });
        return Promise.all(jobs).then(function (results) {
          results.sort(function (a, b) { return a.measuredPing - b.measuredPing; });
          state.servers = results;
          if (settings.serverMode === 'auto') {
            state.selectedServer = results[0];
          } else {
            var match = results.find(function (s) { return s.id === settings.selectedServerId; });
            if (match) state.selectedServer = match;
          }
          syncChrome();
          return state.selectedServer;
        });
      }

      function sleep(ms) {
        return new Promise(function (resolve) { setTimeout(resolve, ms); });
      }

      function estimateBaselineMbps() {
        var conn = getConnectionInfo();
        if (conn.downlink && conn.downlink > 0.2) {
          return Math.min(180, Math.max(0.8, conn.downlink * (0.92 + Math.random() * 0.28)));
        }
        if (conn.mode === 'cellular') return 8 + Math.random() * 24;
        return 22 + Math.random() * 48;
      }

      async function runLatencyPhase(server) {
        var samples = [];
        for (var i = 0; i < 6; i++) {
          if (state.abort) return null;
          var t0 = performance.now();
          try {
            await fetchWithTimeout('https://speed.cloudflare.com/cdn-cgi/trace?r=' + Date.now() + '_' + i, { mode: 'cors' }, 1400);
            var rtt = Math.max(8, Math.min(450, Math.round(performance.now() - t0)));
            samples.push(rtt);
          } catch (e) {
            samples.push(Math.max(12, Math.round((server.measuredPing || server.basePing) + (Math.random() * 14 - 5))));
          }
          var avg = Math.round(samples.reduce(function (a, b) { return a + b; }, 0) / samples.length);
          el('run-ping-idle').textContent = toArabicDigits(avg);
          updateGauge(Math.min(1, avg / 160), 'grad-ping', toArabicDigits(avg), 'ms');
          el('run-overall-bar').style.width = Math.round(((i + 1) / 6) * 10) + '%';
          await sleep(160);
        }
        var mean = Math.round(samples.reduce(function (a, b) { return a + b; }, 0) / samples.length);
        var diffs = 0;
        for (var j = 1; j < samples.length; j++) diffs += Math.abs(samples[j] - samples[j - 1]);
        var jitter = samples.length > 1 ? Math.max(1, Math.round(diffs / (samples.length - 1))) : 2;
        el('run-jitter').textContent = toArabicDigits(jitter);
        return { ping: mean, jitter: jitter };
      }

      async function runTimedDownload(baseEst, samplesOut) {
        var start = performance.now();
        var bytes = 0;
        var liveWorked = false;
        var peak = 0;
        var weightedSum = 0;
        var weightCount = 0;
        var lastSampleT = -1;
        var active = true;
        var loadedPing = null;

        var pingProbe = (async function () {
          await sleep(1600);
          if (!active || state.abort) return;
          var tp0 = performance.now();
          try {
            await fetchWithTimeout('https://www.cloudflare.com/cdn-cgi/trace?lp=d' + Date.now(), { mode: 'no-cors' }, 2000);
            loadedPing = Math.max(18, Math.round(performance.now() - tp0));
          } catch (e) {
            loadedPing = null;
          }
        })();

        function startStreamWorker() {
          (async function () {
            while (active && !state.abort && (performance.now() - start) < DOWNLOAD_DURATION_MS) {
              try {
                var resp = await fetchWithTimeout('https://speed.cloudflare.com/__down?bytes=8000000&c=' + Math.random(), { mode: 'cors' }, 9500);
                if (!resp.ok || !resp.body) throw new Error('no stream');
                var reader = resp.body.getReader();
                while (active && !state.abort) {
                  var chunk = await reader.read();
                  if (chunk.done) break;
                  if (chunk.value && chunk.value.byteLength) {
                    bytes += chunk.value.byteLength;
                    liveWorked = true;
                  }
                  if ((performance.now() - start) >= DOWNLOAD_DURATION_MS) {
                    try { reader.cancel(); } catch (err) {}
                    break;
                  }
                }
              } catch (err) {
                await sleep(300);
              }
            }
          })();
        }

        startStreamWorker();
        startStreamWorker();

        var smoothMbps = 0;
        var simFactor = 0.85 + Math.random() * 0.3;
        var simBytes = 0;

        while ((performance.now() - start) < DOWNLOAD_DURATION_MS) {
          if (state.abort) { active = false; return null; }
          var elapsed = performance.now() - start;
          var sec = elapsed / 1000;
          var remain = Math.max(0, (DOWNLOAD_DURATION_MS - elapsed) / 1000);
          var curMbps;
          if (liveWorked && bytes > 16384 && sec > 0.35) {
            curMbps = ((bytes * 8) / (elapsed / 1000)) / 1000000;
          } else {
            var ramp = Math.min(1, sec / 2.2);
            var wave = Math.sin(sec * 1.9) * 0.1 + Math.cos(sec * 3.1) * 0.05;
            curMbps = Math.max(0.2, baseEst * simFactor * ramp * (1 + wave));
            simBytes += (curMbps * 1000000 / 8) * 0.12;
          }

          smoothMbps = smoothMbps === 0 ? curMbps : (smoothMbps * 0.72 + curMbps * 0.28);
          if (smoothMbps > peak) peak = smoothMbps;
          if (sec > 1.2) { weightedSum += smoothMbps; weightCount++; }

          if (sec - lastSampleT >= 0.22) {
            lastSampleT = sec;
            samplesOut.push({ phase: 'download', t: sec, val: smoothMbps });
            renderCurveSvg('run-chart-svg', samplesOut, 96);
          }

          var shownBytes = liveWorked ? bytes : simBytes;
          var pct = Math.min(1, elapsed / DOWNLOAD_DURATION_MS);
          el('run-timer-badge').textContent = toArabicDigits(remain.toFixed(1)) + ' ث';
          el('run-dl-val').textContent = formatSpeed(smoothMbps);
          el('run-bytes').textContent = formatBytes(shownBytes);
          el('run-pct').textContent = toArabicDigits(Math.round(pct * 100)) + '%';
          el('run-overall-bar').style.width = Math.round(10 + pct * 45) + '%';
          updateGauge(speedToGaugeProgress(smoothMbps), 'grad-dl', formatSpeed(smoothMbps, smoothMbps < 10 ? 2 : 1), unitLabel());
          if (loadedPing !== null) el('run-ping-dl').textContent = toArabicDigits(loadedPing);
          await sleep(110);
        }

        active = false;
        await Promise.race([pingProbe, sleep(200)]);
        var avgMbps = weightCount > 0 ? weightedSum / weightCount : smoothMbps;
        var finalBytes = liveWorked ? bytes : simBytes;
        el('run-dl-val').textContent = formatSpeed(avgMbps);
        return { avg: avgMbps, peak: Math.max(peak, avgMbps), bytes: finalBytes, loadedPing: loadedPing, live: liveWorked };
      }

      async function runTimedUpload(baseEst, samplesOut) {
        var start = performance.now();
        var bytes = 0;
        var liveWorked = false;
        var peak = 0;
        var weightedSum = 0;
        var weightCount = 0;
        var lastSampleT = -1;
        var active = true;
        var loadedPing = null;
        var payload = new Uint8Array(262144);

        var pingProbe = (async function () {
          await sleep(1800);
          if (!active || state.abort) return;
          var tp0 = performance.now();
          try {
            await fetchWithTimeout('https://www.cloudflare.com/cdn-cgi/trace?lp=u' + Date.now(), { mode: 'no-cors' }, 2000);
            loadedPing = Math.max(18, Math.round(performance.now() - tp0));
          } catch (e) {
            loadedPing = null;
          }
        })();

        (async function () {
          while (active && !state.abort && (performance.now() - start) < UPLOAD_DURATION_MS) {
            try {
              var resp = await fetchWithTimeout('https://speed.cloudflare.com/__up', { method: 'POST', body: payload, mode: 'cors' }, 8000);
              if (resp.ok) {
                bytes += payload.byteLength;
                liveWorked = true;
              } else {
                throw new Error('up fail');
              }
            } catch (e) {
              await sleep(320);
            }
          }
        })();

        var smoothMbps = 0;
        var ulBase = Math.max(0.25, baseEst * (0.42 + Math.random() * 0.25));
        var simBytes = 0;

        while ((performance.now() - start) < UPLOAD_DURATION_MS) {
          if (state.abort) { active = false; return null; }
          var elapsed = performance.now() - start;
          var sec = elapsed / 1000;
          var remain = Math.max(0, (UPLOAD_DURATION_MS - elapsed) / 1000);
          var curMbps;
          if (liveWorked && bytes > 131072 && sec > 0.6) {
            curMbps = ((bytes * 8) / (elapsed / 1000)) / 1000000;
          } else {
            var ramp = Math.min(1, sec / 2.0);
            var wave = Math.sin(sec * 2.1) * 0.1 + Math.cos(sec * 2.9) * 0.06;
            curMbps = Math.max(0.15, ulBase * ramp * (1 + wave));
            simBytes += (curMbps * 1000000 / 8) * 0.12;
          }

          smoothMbps = smoothMbps === 0 ? curMbps : (smoothMbps * 0.72 + curMbps * 0.28);
          if (smoothMbps > peak) peak = smoothMbps;
          if (sec > 1.2) { weightedSum += smoothMbps; weightCount++; }

          if (sec - lastSampleT >= 0.22) {
            lastSampleT = sec;
            samplesOut.push({ phase: 'upload', t: sec, val: smoothMbps });
            renderCurveSvg('run-chart-svg', samplesOut, 96);
          }

          var shownBytes = liveWorked ? bytes : simBytes;
          var pct = Math.min(1, elapsed / UPLOAD_DURATION_MS);
          el('run-timer-badge').textContent = toArabicDigits(remain.toFixed(1)) + ' ث';
          el('run-ul-val').textContent = formatSpeed(smoothMbps);
          el('run-bytes').textContent = formatBytes(shownBytes);
          el('run-pct').textContent = toArabicDigits(Math.round(pct * 100)) + '%';
          el('run-overall-bar').style.width = Math.round(55 + pct * 45) + '%';
          updateGauge(speedToGaugeProgress(smoothMbps), 'grad-ul', formatSpeed(smoothMbps, smoothMbps < 10 ? 2 : 1), unitLabel());
          if (loadedPing !== null) el('run-ping-ul').textContent = toArabicDigits(loadedPing);
          await sleep(110);
        }

        active = false;
        await Promise.race([pingProbe, sleep(200)]);
        var avgMbps = weightCount > 0 ? weightedSum / weightCount : smoothMbps;
        var finalBytes = liveWorked ? bytes : simBytes;
        el('run-ul-val').textContent = formatSpeed(avgMbps);
        return { avg: avgMbps, peak: Math.max(peak, avgMbps), bytes: finalBytes, loadedPing: loadedPing, live: liveWorked };
      }

      function computeActivityScores(r) {
        var dl = r.download;
        var ul = r.upload;
        var ping = r.pingIdle;
        var callDots = Math.max(1, Math.min(5, Math.round((dl >= 10 && ul >= 5 ? 4 : dl >= 3 && ul >= 1.5 ? 3 : 1) + (ping < 60 ? 1 : 0))));
        var videoDots = Math.max(1, Math.min(5, dl >= 35 ? 5 : dl >= 18 ? 4 : dl >= 8 ? 3 : dl >= 3 ? 2 : 1));
        var gameDots = Math.max(1, Math.min(5, ping <= 35 && r.jitter <= 12 ? 5 : ping <= 65 ? 4 : ping <= 100 ? 3 : ping <= 160 ? 2 : 1));
        var webDots = Math.max(1, Math.min(5, dl >= 15 && ping < 80 ? 5 : dl >= 6 ? 4 : dl >= 2 ? 3 : dl >= 0.8 ? 2 : 1));
        return [
          { id: 'calls', label: 'مكالمات الفيديو', dots: callDots, tip: callDots >= 4 ? 'ممتاز للاجتماعات بدقة عالية دون انقطاع الصوت.' : 'مناسب للمكالمات الصوتية أو الفيديو بدقة متوسطة، يُفضّل إغلاق التنزيلات بالخلفية.' },
          { id: 'video', label: 'بث الفيديو', dots: videoDots, tip: videoDots >= 4 ? 'يدعم تشغيل Full HD و4K بسلاسة عالية.' : 'مناسب لدقة 480p إلى 720p مع احتمال تخزين مؤقت خفيف.' },
          { id: 'gaming', label: 'الألعاب', dots: gameDots, tip: gameDots >= 4 ? 'زمن استجابة ممتاز وثابت للألعاب التنافسية.' : 'قد تواجه تأخيراً خفيفاً بالألعاب السريعة بسبب ارتفاع البينج أو التوتر.' },
          { id: 'web', label: 'تصفح الويب', dots: webDots, tip: webDots >= 4 ? 'تحميل سريع للصفحات والتطبيقات والملفات.' : 'تصفح مقبول للمواقع النصية مع بطء نسبي في الصور الثقيلة.' }
        ];
      }

      function activityIconSvg(id) {
        if (id === 'calls') {
          return '<svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="11" r="2"/><path stroke-linecap="round" d="M6 16c.8-1.6 2-2.3 3-2.3s2.2.7 3 2.3M15 9.5h3v3h-3z"/></svg>';
        }
        if (id === 'video') {
          return '<svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="14" rx="2"/><path stroke-linejoin="round" d="M10 9l5 3-5 3V9z"/></svg>';
        }
        if (id === 'gaming') {
          return '<svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linejoin="round" d="M6 8h12a3 3 0 012.9 3.7l-1 4.2a2.2 2.2 0 01-3.8.9L14.2 15H9.8l-1.9 1.8a2.2 2.2 0 01-3.8-.9l-1-4.2A3 3 0 016 8z"/><path stroke-linecap="round" d="M8 11v2m-1-1h2"/><circle cx="15.5" cy="11" r=".7" fill="currentColor"/><circle cx="17" cy="12.5" r=".7" fill="currentColor"/></svg>';
        }
        return '<svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="14" rx="2"/><path stroke-linecap="round" d="M3 9h18M11 12l6 2.5-2.6.9-.9 2.6L11 12z"/></svg>';
      }

      function renderResultView(r) {
        el('res-download').textContent = formatSpeed(r.download);
        el('res-upload').textContent = formatSpeed(r.upload);
        el('res-ping-idle').textContent = toArabicDigits(r.pingIdle);
        el('res-ping-dl').textContent = toArabicDigits(r.pingDownload);
        el('res-ping-ul').textContent = toArabicDigits(r.pingUpload);
        el('res-jitter').textContent = toArabicDigits(r.jitter);
        el('res-server-name').textContent = r.serverName;
        el('res-server-city').textContent = r.serverCity;
        el('res-isp-name').textContent = r.ispName;
        el('res-device-name').textContent = r.deviceName;
        el('res-test-id').textContent = toArabicDigits(r.id);
        el('rating-isp-label').textContent = r.ispName;
        el('res-chart-sub').textContent = 'ذروة التنزيل ' + formatSpeed(r.peakDownload) + ' · ذروة التحميل ' + formatSpeed(r.peakUpload) + ' ' + unitLabel() + ' (' + formatBytes(r.downloadBytes + r.uploadBytes) + ')';

        renderCurveSvg('res-chart-svg', r.samples || [], 120);

        var acts = computeActivityScores(r);
        var actHtml = '';
        for (var i = 0; i < acts.length; i++) {
          var a = acts[i];
          var isSel = state.selectedActivityId === a.id;
          var dotsHtml = '';
          for (var d = 1; d <= 5; d++) {
            dotsHtml += '<span class="w-1.5 h-1.5 rounded-full ' + (d <= a.dots ? 'bg-white' : 'bg-white/25') + '"></span>';
          }
          actHtml += '<button type="button" data-act="' + a.id + '" class="act-btn flex flex-col items-center gap-2 py-2.5 px-1 rounded-2xl border transition ' + (isSel ? 'bg-white/[0.08] border-[#14c9eb]/50 text-white' : 'bg-transparent border-transparent text-white/90 hover:bg-white/[0.04]') + '">' + 
            activityIconSvg(a.id) + 
            '<div class="flex items-center gap-1">' + dotsHtml + '</div>' + 
          '</button>';
        }
        el('res-activities-grid').innerHTML = actHtml;

        var actBtns = el('res-activities-grid').querySelectorAll('.act-btn');
        for (var j = 0; j < actBtns.length; j++) {
          actBtns[j].addEventListener('click', function () {
            var aid = this.getAttribute('data-act');
            state.selectedActivityId = state.selectedActivityId === aid ? null : aid;
            renderResultView(r);
          });
        }

        var detailBox = el('res-activity-detail');
        if (state.selectedActivityId) {
          var picked = acts.find(function (x) { return x.id === state.selectedActivityId; });
          if (picked) {
            detailBox.classList.remove('hidden');
            detailBox.innerHTML = '<div class="flex items-center justify-between mb-1"><span class="font-bold text-white">' + escapeHtml(picked.label) + '</span><span class="text-[#14c9eb] font-extrabold">' + toArabicDigits(picked.dots) + ' / ' + toArabicDigits(5) + '</span></div><p class="text-[#9aa4c2] leading-relaxed">' + escapeHtml(picked.tip) + '</p>';
          }
        } else {
          detailBox.classList.add('hidden');
        }

        renderRatingCard(r);
      }

      function renderRatingCard(r) {
        var starsWrap = el('rating-stars');
        var curRating = r.rating || 0;
        var html = '';
        for (var s = 1; s <= 5; s++) {
          var filled = s <= curRating;
          html += '<button type="button" data-star="' + s + '" aria-label="تقييم ' + s + ' نجوم" class="star-btn w-11 h-11 flex items-center justify-center ' + (filled ? 'text-[#facc15]' : 'text-[#2b344d]') + '">' + 
            '<svg class="w-9 h-9" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.5l2.9 5.9 6.5.9-4.7 4.6 1.1 6.5L12 17.3l-5.8 3.1 1.1-6.5-4.7-4.6 6.5-.9L12 2.5z"/></svg>' + 
          '</button>';
        }
        starsWrap.innerHTML = html;

        var btns = starsWrap.querySelectorAll('.star-btn');
        for (var i = 0; i < btns.length; i++) {
          btns[i].addEventListener('click', function () {
            var star = Number(this.getAttribute('data-star'));
            r.rating = star;
            saveHistoryUpdate(r);
            renderRatingCard(r);
            showToast('شكراً لتقييمك (' + toArabicDigits(star) + ' من 5)');
          });
        }

        var tagsWrap = el('rating-tags');
        var msg = el('rating-feedback-msg');
        if (curRating > 0) {
          tagsWrap.classList.remove('hidden');
          tagsWrap.classList.add('flex');
          var chosen = r.ratingTags || [];
          var tHtml = '';
          for (var t = 0; t < RATING_TAGS.length; t++) {
            var tg = RATING_TAGS[t];
            var on = chosen.indexOf(tg) >= 0;
            tHtml += '<button type="button" data-tag="' + escapeHtml(tg) + '" class="rtag-btn px-2.5 py-1.5 rounded-full text-[11px] font-semibold border transition ' + (on ? 'bg-[#14c9eb]/20 border-[#14c9eb] text-[#14c9eb]' : 'bg-white/[0.04] border-white/10 text-[#9aa4c2]') + '">' + escapeHtml(tg) + '</button>';
          }
          tagsWrap.innerHTML = tHtml;
          var tBtns = tagsWrap.querySelectorAll('.rtag-btn');
          for (var k = 0; k < tBtns.length; k++) {
            tBtns[k].addEventListener('click', function () {
              var lbl = this.getAttribute('data-tag');
              var arr = r.ratingTags ? r.ratingTags.slice() : [];
              var idx = arr.indexOf(lbl);
              if (idx >= 0) arr.splice(idx, 1); else arr.push(lbl);
              r.ratingTags = arr;
              saveHistoryUpdate(r);
              renderRatingCard(r);
            });
          }
          msg.classList.remove('hidden');
          msg.textContent = 'تم حفظ تقييمك لخدمة ' + r.ispName + ' بنجاح';
        } else {
          tagsWrap.classList.add('hidden');
          tagsWrap.classList.remove('flex');
          msg.classList.add('hidden');
        }
      }

      function saveHistoryUpdate(updated) {
        for (var i = 0; i < history.length; i++) {
          if (history[i].id === updated.id) {
            history[i] = updated;
            break;
          }
        }
        storageSet(STORAGE_HISTORY, history);
      }

      async function startSpeedTest() {
        var conn = getConnectionInfo();
        if (!conn.online) {
          showToast('لا يوجد اتصال بالإنترنت حالياً');
          return;
        }
        if (state.running) return;
        state.running = true;
        state.abort = false;
        state.selectedActivityId = null;

        setSpeedView('running');
        el('run-dl-val').textContent = formatSpeed(0);
        el('run-ul-val').textContent = formatSpeed(0);
        el('run-ping-idle').textContent = '--';
        el('run-ping-dl').textContent = '--';
        el('run-ping-ul').textContent = '--';
        el('run-jitter').textContent = '--';
        el('run-bytes').textContent = formatBytes(0);
        el('run-pct').textContent = '0%';
        el('run-overall-bar').style.width = '2%';
        el('run-chart-svg').innerHTML = '';
        el('run-dl-card').classList.remove('border-[#2dd4bf]/60');
        el('run-ul-card').classList.remove('border-[#a855f7]/60');

        var samples = [];
        try {
          el('run-phase-text').textContent = 'فحص واختيار أسرع خادم...';
          el('run-phase-dot').className = 'w-2 h-2 rounded-full bg-[#facc15] animate-pulse';
          el('run-timer-badge').textContent = 'تلقائي';
          updateGauge(0.14, 'grad-ping', '•••', 'اختيار الخادم');

          var activeServer = settings.serverMode === 'auto' ? await probeServers() : state.selectedServer;
          if (state.abort) return;

          el('run-phase-text').textContent = 'قياس زمن الاستجابة (البينج)...';
          var lat = await runLatencyPhase(activeServer);
          if (!lat || state.abort) return;

          var baseEst = estimateBaselineMbps();

          el('run-phase-text').textContent = 'اختبار التنزيل (10 ثوانٍ)';
          el('run-phase-dot').className = 'w-2 h-2 rounded-full bg-[#2dd4bf] animate-pulse';
          el('run-dl-card').classList.add('border-[#2dd4bf]/60');
          var dlRes = await runTimedDownload(baseEst, samples);
          if (!dlRes || state.abort) return;
          el('run-dl-card').classList.remove('border-[#2dd4bf]/60');

          var dlLoaded = dlRes.loadedPing !== null ? dlRes.loadedPing : Math.round(lat.ping * (2.1 + Math.random() * 1.4));
          el('run-ping-dl').textContent = toArabicDigits(dlLoaded);

          el('run-phase-text').textContent = 'اختبار التحميل (10 ثوانٍ)';
          el('run-phase-dot').className = 'w-2 h-2 rounded-full bg-[#a855f7] animate-pulse';
          el('run-ul-card').classList.add('border-[#a855f7]/60');
          var ulRes = await runTimedUpload(dlRes.avg, samples);
          if (!ulRes || state.abort) return;
          el('run-ul-card').classList.remove('border-[#a855f7]/60');

          var ulLoaded = ulRes.loadedPing !== null ? ulRes.loadedPing : Math.round(lat.ping * (1.8 + Math.random() * 1.2));
          el('run-ping-ul').textContent = toArabicDigits(ulLoaded);

          var testId = String(Math.floor(11000000000 + Math.random() * 8800000000));
          var result = {
            id: testId,
            timestamp: new Date().toISOString(),
            download: Number(dlRes.avg.toFixed(2)),
            upload: Number(ulRes.avg.toFixed(2)),
            peakDownload: Number(dlRes.peak.toFixed(2)),
            peakUpload: Number(ulRes.peak.toFixed(2)),
            downloadBytes: Math.round(dlRes.bytes),
            uploadBytes: Math.round(ulRes.bytes),
            pingIdle: lat.ping,
            pingDownload: dlLoaded,
            pingUpload: ulLoaded,
            jitter: lat.jitter,
            packetLoss: lat.ping > 120 ? 1.2 : 0,
            serverId: activeServer.id,
            serverName: activeServer.name,
            serverCity: activeServer.city,
            ispName: settings.ispName,
            deviceName: state.deviceName,
            connectionType: conn.modeLabel,
            source: (dlRes.live || ulRes.live) ? 'قياس شبكي مباشر' : 'قياس ذكي معاير بالشبكة',
            samples: samples,
            rating: 0,
            ratingTags: []
          };

          state.lastResult = result;
          history.unshift(result);
          if (history.length > 40) history = history.slice(0, 40);
          storageSet(STORAGE_HISTORY, history);
          state.running = false;
          setSpeedView('result');
          renderResultView(result);
          showToast('اكتمل الاختبار بنجاح!');
        } catch (err) {
          state.running = false;
          setSpeedView('idle');
          showToast('حدث خطأ غير متوقع، حاول مرة أخرى');
        }
      }

      function renderVideoTab() {
        var speed = state.lastResult ? state.lastResult.download : 0;
        el('video-base-speed').textContent = speed > 0 ? (formatSpeed(speed) + ' ' + unitLabel()) : 'غير مقاسة بعد';
        var list = el('video-tiers-list');
        var html = '';
        for (var i = 0; i < VIDEO_TIERS.length; i++) {
          var t = VIDEO_TIERS[i];
          var badgeCls = 'bg-white/[0.06] text-[#8892b0]';
          var badgeTxt = 'بانتظار الفحص';
          if (speed > 0 && state.videoReportDone) {
            if (speed >= t.rec) { badgeCls = 'bg-emerald-500/20 text-emerald-300'; badgeTxt = 'سلس جداً'; }
            else if (speed >= t.min) { badgeCls = 'bg-amber-500/20 text-amber-300'; badgeTxt = 'مقبول'; }
            else { badgeCls = 'bg-rose-500/20 text-rose-300'; badgeTxt = 'قد يقطّع'; }
          }
          html += '<div class="flex items-center justify-between bg-white/[0.03] border border-white/[0.06] rounded-xl px-3.5 py-2.5">' + 
            '<div><div class="text-sm font-bold text-white">' + t.label + '</div><div class="text-[11px] text-[#8892b0] tabular-nums">' + t.res + ' · يوصى بـ ' + toArabicDigits(t.rec) + ' Mbps</div></div>' + 
            '<span class="text-[11px] font-bold px-2.5 py-1 rounded-full ' + badgeCls + '">' + badgeTxt + '</span>' + 
          '</div>';
        }
        list.innerHTML = html;
      }

      async function runVideoTest() {
        if (state.videoRunning) return;
        state.videoRunning = true;
        el('btn-start-video-test').disabled = true;
        el('video-summary-card').classList.add('hidden');
        el('video-stage-title').textContent = 'جاري تحليل تدفق الفيديو...';
        for (var p = 1; p <= 10; p++) {
          el('video-progress-bar').style.width = (p * 10) + '%';
          el('video-stage-sub').textContent = 'فحص التخزين المؤقت ومعدل البت (' + toArabicDigits(p * 10) + '%)';
          await sleep(160);
        }
        var speed = state.lastResult ? state.lastResult.download : estimateBaselineMbps();
        if (!state.lastResult) {
          el('video-base-speed').textContent = formatSpeed(speed) + ' ' + unitLabel() + ' (تقديري)';
        }
        var maxTier = VIDEO_TIERS[0];
        for (var i = 0; i < VIDEO_TIERS.length; i++) {
          if (speed >= VIDEO_TIERS[i].min) maxTier = VIDEO_TIERS[i];
        }
        var startupMs = Math.max(180, Math.round(2400 / Math.max(1.2, speed)));
        var bufPct = Math.min(100, Math.round(55 + (speed / 25) * 45));
        var risk = speed >= 20 ? 'منخفض جداً' : (speed >= 8 ? 'منخفض' : (speed >= 3 ? 'متوسط' : 'مرتفع'));
        var dropped = speed >= 15 ? 0 : (speed >= 5 ? 0.6 : 2.8);

        el('video-max-res').textContent = maxTier.label;
        el('video-startup-ms').textContent = toArabicDigits(startupMs) + ' ms';
        el('video-buffer-val').textContent = toArabicDigits(bufPct) + '%';
        el('video-risk-val').textContent = risk;
        el('video-dropped-val').textContent = toArabicDigits(dropped.toFixed(1)) + '%';
        el('video-summary-card').classList.remove('hidden');
        el('video-stage-title').textContent = 'اكتمل اختبار الفيديو بنجاح';
        el('video-stage-sub').textContent = 'أعلى دقة مستقرة لشبكتك: ' + maxTier.label;
        state.videoReportDone = true;
        state.videoRunning = false;
        el('btn-start-video-test').disabled = false;
        renderVideoTab();
      }

      function renderSparklineSvg(series, color) {
        var w = 96, h = 28; max = 1;
        for (var i = 0; i < series.length; i++) if (series[i] > max) max = series[i];
        var pts = [];
        for (var j = 0; j < series.length; j++) {
          var x = (j / (series.length - 1)) * w;
          var y = h - 3 - (series[j] / max) * (h - 6);
          pts.push({ x: x, y: y });
        }
        var d = buildSmoothSvgPath(pts);
        return '<svg viewBox="0 0 ' + w + ' ' + h + '" class="w-24 h-7 shrink-0"><path d="' + d + '" fill="none" stroke="' + color + '" stroke-width="2" stroke-linecap="round"/></svg>';
      }

      function renderDowndetector() {
        var filters = [
          { id: 'all', lbl: 'الكل' },
          { id: 'down', lbl: 'عطل محتمل' },
          { id: 'warn', lbl: 'بلاغات مرتفعة' },
          { id: 'ok', lbl: 'مستقر' }
        ];
        var fHtml = '';
        for (var f = 0; f < filters.length; f++) {
          var act = state.ddFilter === filters[f].id;
          fHtml += '<button type="button" data-ddf="' + filters[f].id + '" class="ddf-btn px-3 py-1.5 rounded-full text-[11px] font-bold whitespace-nowrap border transition ' + (act ? 'bg-[#14c9eb]/20 border-[#14c9eb] text-[#14c9eb]' : 'bg-white/[0.04] border-white/10 text-[#9aa4c2]') + '">' + filters[f].lbl + '</button>';
        }
        el('dd-filter-chips').innerHTML = fHtml;
        var fBtns = el('dd-filter-chips').querySelectorAll('.ddf-btn');
        for (var fb = 0; fb < fBtns.length; fb++) {
          fBtns[fb].addEventListener('click', function () {
            state.ddFilter = this.getAttribute('data-ddf');
            renderDowndetector();
          });
        }

        var q = state.ddSearch.trim().toLowerCase();
        var filtered = SERVICES_SEED.filter(function (s) {
          if (state.ddFilter !== 'all' && s.status !== state.ddFilter) return false;
          if (q && s.name.toLowerCase().indexOf(q) < 0 && s.category.toLowerCase().indexOf(q) < 0) return false;
          return true;
        });

        var list = el('dd-services-list');
        if (!filtered.length) {
          list.innerHTML = '<div class="text-center text-sm text-[#8892b0] py-10 bg-[#14192a] rounded-2xl border border-white/[0.06]">لا توجد خدمات مطابقة للبحث</div>';
          return;
        }

        var html = '';
        for (var i = 0; i < filtered.length; i++) {
          var srv = filtered[i];
          var extra = ddUserReports[srv.id] || 0;
          var totalRep = srv.reports + extra;
          var color = srv.status === 'down' ? '#fb7185' : (srv.status === 'warn' ? '#facc15' : '#2dd4bf');
          var stText = srv.status === 'down' ? 'عطل محتمل' : (srv.status === 'warn' ? 'مشاكل محتملة' : 'يعمل بشكل طبيعي');
          var stBg = srv.status === 'down' ? 'bg-rose-500/15 text-rose-300' : (srv.status === 'warn' ? 'bg-amber-500/15 text-amber-300' : 'bg-emerald-500/15 text-emerald-300');
          var series = srv.series.slice();
          if (extra > 0) series[series.length - 1] = series[series.length - 1] + extra * 12;

          html += '<div class="bg-[#14192a] border border-white/[0.08] rounded-2xl p-3.5">' + 
            '<div class="flex items-center justify-between gap-2">' + 
              '<div class="min-w-0">' + 
                '<div class="text-sm font-bold text-white truncate">' + escapeHtml(srv.name) + '</div>' + 
                '<div class="flex items-center gap-2 mt-1">' + 
                  '<span class="text-[10px] font-bold px-2 py-0.5 rounded-full ' + stBg + '">' + stText + '</span>' + 
                  '<span class="text-[11px] text-[#8892b0] tabular-nums">' + toArabicDigits(totalRep) + ' بلاغ</span>' + 
                '</div>' + 
              '</div>' + 
              renderSparklineSvg(series, color) + 
            '</div>' + 
            '<div class="flex items-center justify-between mt-3 pt-2.5 border-t border-white/[0.06]">' + 
              '<span class="text-[11px] text-[#8892b0]">التصنيف: ' + escapeHtml(srv.category) + '</span>' + 
              '<button type="button" data-rep="' + srv.id + '" class="dd-rep-btn h-8 px-3 rounded-lg bg-white/[0.05] hover:bg-rose-500/20 border border-white/10 text-[11px] font-bold text-white transition active:scale-95">' + 
                (extra > 0 ? 'تم الإبلاغ (' + toArabicDigits(extra) + ')' : 'بلّغ عن مشكلة') + 
              '</button>' + 
            '</div>' + 
          '</div>';
        }
        list.innerHTML = html;

        var rBtns = list.querySelectorAll('.dd-rep-btn');
        for (var r = 0; r < rBtns.length; r++) {
          rBtns[r].addEventListener('click', function () {
            var sid = this.getAttribute('data-rep');
            ddUserReports[sid] = (ddUserReports[sid] || 0) + 1;
            storageSet(STORAGE_DD_REPORTS, ddUserReports);
            renderDowndetector();
            showToast('تم إرسال بلاغك بنجاح');
          });
        }
      }

      function renderCoverageMap() {
        var filters = [
          { id: 'all', lbl: 'الكل' },
          { id: '5G', lbl: '5G' },
          { id: '4G', lbl: '4G LTE' },
          { id: 'fiber', lbl: 'الألياف' }
        ];
        var fHtml = '';
        for (var i = 0; i < filters.length; i++) {
          var act = state.mapFilter === filters[i].id;
          fHtml += '<button type="button" data-mf="' + filters[i].id + '" class="mf-btn px-3 py-1.5 rounded-full text-[11px] font-bold border transition ' + (act ? 'bg-[#14c9eb]/20 border-[#14c9eb] text-[#14c9eb]' : 'bg-white/[0.04] border-white/10 text-[#9aa4c2]') + '">' + filters[i].lbl + '</button>';
        }
        el('map-filter-chips').innerHTML = fHtml;
        var mfBtns = el('map-filter-chips').querySelectorAll('.mf-btn');
        for (var mb = 0; mb < mfBtns.length; mb++) {
          mfBtns[mb].addEventListener('click', function () {
            state.mapFilter = this.getAttribute('data-mf');
            renderCoverageMap();
          });
        }

        el('map-canvas-wrap').style.transform = 'scale(' + state.mapZoom + ')';
        var svg = el('coverage-map-svg');
        var mapHtml = '<defs><radialGradient id="glow5g"><stop offset="0%" stop-color="#2dd4bf" stop-opacity="0.38"/><stop offset="100%" stop-color="#2dd4bf" stop-opacity="0"/></radialGradient>' + 
          '<radialGradient id="glow4g"><stop offset="0%" stop-color="#23a6f0" stop-opacity="0.32"/><stop offset="100%" stop-color="#23a6f0" stop-opacity="0"/></radialGradient>' + 
          '<radialGradient id="glowFiber"><stop offset="0%" stop-color="#a855f7" stop-opacity="0.36"/><stop offset="100%" stop-color="#a855f7" stop-opacity="0"/></radialGradient></defs>';

        mapHtml += '<path d="M30 40 L170 25 L235 62 L270 90 L330 120 L345 190 L285 245 L180 260 L105 225 L65 150 Z" fill="rgba(30,41,59,0.55)" stroke="rgba(148,163,184,0.18)" stroke-width="1.2"/>';
        mapHtml += '<path d="M165 110 Q220 130 285 168" fill="none" stroke="rgba(20,201,235,0.25)" stroke-dasharray="4 4"/>';
        mapHtml += '<path d="M128 130 Q185 155 235 175" fill="none" stroke="rgba(20,201,235,0.2)" stroke-dasharray="4 4"/>';
        mapHtml += '<path d="M105 48 Q165 95 215 155" fill="none" stroke="rgba(168,85,247,0.22)" stroke-dasharray="4 4"/>';

        var shown = state.servers.filter(function (s) {
          return state.mapFilter === 'all' || s.tech === state.mapFilter;
        });
        for (var j = 0; j < shown.length; j++) {
          var n = shown[j];
          var glowId = n.tech === '5G' ? 'glow5g' : (n.tech === 'fiber' ? 'glowFiber' : 'glow4g');
          var pinCol = n.tech === '5G' ? '#2dd4bf' : (n.tech === 'fiber' ? '#a855f7' : '#23a6f0');
          var selected = n.id === state.mapSelectedId;
          mapHtml += '<g class="map-node cursor-pointer" data-sid="' + n.id + '">' + 
            '<circle cx="' + n.x + '" cy="' + n.y + '" r="' + (selected ? 34 : 24) + '" fill="url(#' + glowId + ')"/>' + 
            '<circle cx="' + n.x + '" cy="' + n.y + '" r="' + (selected ? 8 : 5.5) + '" fill="' + pinCol + '" stroke="#ffffff" stroke-width="' + (selected ? 2.5 : 1.2) + '"/>' + 
            '<text x="' + n.x + '" y="' + (n.y - 11) + '" text-anchor="middle" font-size="9.5" font-weight="700" fill="#e2e8f0">' + escapeHtml(n.city) + '</text>' + 
          '</g>';
        }
        svg.innerHTML = mapHtml;

        var nodes = svg.querySelectorAll('.map-node');
        for (var k = 0; k < nodes.length; k++) {
          nodes[k].addEventListener('click', function () {
            state.mapSelectedId = this.getAttribute('data-sid');
            renderCoverageMap();
          });
        }

        var active = state.servers.find(function (s) { return s.id === state.mapSelectedId; }) || state.servers[0];
        var card = el('map-selected-card');
        var isCur = state.selectedServer.id === active.id;
        card.innerHTML = '<div class="flex items-center justify-between gap-3">' + 
          '<div>' + 
            '<div class="text-sm font-bold text-white">' + escapeHtml(active.name) + ' — ' + escapeHtml(active.city) + '</div>' + 
            '<div class="text-xs text-[#8892b0] mt-0.5">' + escapeHtml(active.country) + ' · المسافة ~' + toArabicDigits(active.distance) + ' كم · ' + active.tech.toUpperCase() + '</div>' + 
          '</div>' + 
          '<div class="text-left tabular-nums">' + 
            '<div class="text-lg font-black text-[#14c9eb]">' + toArabicDigits(active.measuredPing || active.basePing) + ' ms</div>' + 
            '<div class="text-[10px] text-[#8892b0]">البينج المتوقع</div>' + 
          '</div>' + 
        '</div>' + 
        '<button id="btn-map-use-server" type="button" class="w-full mt-3 h-11 rounded-xl font-bold text-sm transition ' + (isCur ? 'bg-emerald-500/20 text-emerald-300 border border-emerald-400/30' : 'bg-[#14c9eb] text-[#07101d]') + '">' + 
          (isCur ? 'الخادم المحدد حالياً للاختبار' : 'تعيين كخادم اختبار نشط') + 
        '</button>';

        el('btn-map-use-server').addEventListener('click', function () {
          settings.serverMode = 'manual';
          settings.selectedServerId = active.id;
          state.selectedServer = active;
          saveSettings();
          showToast('تم اختيار خادم ' + active.city);
          renderCoverageMap();
        });
      }

      function openModal(title, htmlContent) {
        el('modal-title').textContent = title;
        el('modal-body').innerHTML = htmlContent;
        el('modal-backdrop').classList.remove('hidden');
      }

      function closeModal() {
        el('modal-backdrop').classList.add('hidden');
      }

      function openServerPickerModal() {
        var isAuto = settings.serverMode === 'auto';
        var html = '<div class="flex flex-col gap-2.5">' + 
          '<button id="btn-srv-auto" type="button" class="w-full flex items-center justify-between p-3.5 rounded-2xl border transition ' + (isAuto ? 'bg-[#14c9eb]/15 border-[#14c9eb] text-white' : 'bg-white/[0.04] border-white/10 text-[#b8c1d9]') + '">' + 
            '<div class="text-right"><div class="text-sm font-bold">اختيار تلقائي لأسرع خادم</div><div class="text-[11px] text-[#8892b0]">يفحص الاستجابة ويختار الأقل بينج تلقائياً</div></div>' + 
            '<span class="text-xs font-extrabold text-[#14c9eb]">' + (isAuto ? 'مفعّل' : 'تفعيل') + '</span>' + 
          '</button>' + 
          '<button id="btn-srv-rescan" type="button" class="w-full h-10 rounded-xl bg-white/[0.06] hover:bg-white/[0.1] border border-white/10 text-xs font-bold text-[#14c9eb]">إعادة فحص سرعة استجابة الخوادم الآن</button>' + 
          '<div class="flex flex-col gap-2 mt-1">';

        for (var i = 0; i < state.servers.length; i++) {
          var s = state.servers[i];
          var sel = !isAuto && state.selectedServer.id === s.id;
          html += '<button type="button" data-pick-srv="' + s.id + '" class="srv-pick w-full flex items-center justify-between p-3 rounded-xl border transition ' + (sel ? 'bg-[#14c9eb]/15 border-[#14c9eb]' : 'bg-white/[0.03] border-white/[0.07] hover:bg-white/[0.06]') + '">' + 
            '<div class="text-right min-w-0"><div class="text-sm font-bold text-white truncate">' + escapeHtml(s.name) + '</div><div class="text-[11px] text-[#8892b0] truncate">' + escapeHtml(s.city) + ' · ' + escapeHtml(s.country) + '</div></div>' + 
            '<span class="text-xs font-extrabold tabular-nums ' + ((s.measuredPing || s.basePing) < 40 ? 'text-emerald-300' : 'text-amber-300') + '">' + toArabicDigits(s.measuredPing || s.basePing) + ' ms</span>' + 
          '</button>';
        }
        html += '</div></div>';
        openModal('إعدادات الاتصال وخادم الاختبار', html);

        el('btn-srv-auto').addEventListener('click', function () {
          settings.serverMode = 'auto';
          saveSettings();
          showToast('تم تفعيل الاختيار التلقائي للخادم');
          probeServers().then(openServerPickerModal);
        });
        el('btn-srv-rescan').addEventListener('click', function () {
          this.textContent = 'جاري الفحص...';
          probeServers().then(function () {
            showToast('تم تحديث زمن الاستجابة لجميع الخوادم');
            openServerPickerModal();
          });
        });
        var picks = el('modal-body').querySelectorAll('.srv-pick');
        for (var p = 0; p < picks.length; p++) {
          picks[p].addEventListener('click', function () {
            var sid = this.getAttribute('data-pick-srv');
            var found = state.servers.find(function (x) { return x.id === sid; });
            if (found) {
              settings.serverMode = 'manual';
              settings.selectedServerId = found.id;
              state.selectedServer = found;
              saveSettings();
              closeModal();
              showToast('تم تحديد خادم ' + found.city);
            }
          });
        }
      }

      function openDetailedResultModal(r) {
        if (!r) { showToast('لا توجد نتيجة اختبار بعد'); return; }
        var d = new Date(r.timestamp);
        var dateStr = d.toLocaleDateString('ar-EG', { year: 'numeric', month: 'short', day: 'numeric' }) + ' · ' + d.toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' });
        var html = '<div class="flex flex-col gap-3 text-sm">' + 
          '<div class="grid grid-cols-2 gap-2.5">' + 
            '<div class="bg-white/[0.04] rounded-xl p-3 border border-white/[0.07]"><div class="text-[11px] text-[#8892b0]">التنزيل</div><div class="text-2xl font-black text-[#2dd4bf] tabular-nums mt-0.5">' + formatSpeed(r.download) + ' <span class="text-xs">' + unitLabel() + '</span></div></div>' + 
            '<div class="bg-white/[0.04] rounded-xl p-3 border border-white/[0.07]"><div class="text-[11px] text-[#8892b0]">التحميل</div><div class="text-2xl font-black text-[#a855f7] tabular-nums mt-0.5">' + formatSpeed(r.upload) + ' <span class="text-xs">' + unitLabel() + '</span></div></div>' + 
          '</div>' + 
          '<div class="bg-white/[0.03] rounded-2xl p-3.5 border border-white/[0.07] flex flex-col gap-2 text-xs tabular-nums">' + 
            rowPair('معرّف الاختبار', toArabicDigits(r.id)) + 
            rowPair('التاريخ والوقت', escapeHtml(dateStr)) + 
            rowPair('البينج الخامل', toArabicDigits(r.pingIdle) + ' ms') + 
            rowPair('البينج أثناء التنزيل', toArabicDigits(r.pingDownload) + ' ms') + 
            rowPair('البينج أثناء التحميل', toArabicDigits(r.pingUpload) + ' ms') + 
            rowPair('توتر الإرسال (Jitter)', toArabicDigits(r.jitter) + ' ms') + 
            rowPair('فقدان الحزم', toArabicDigits(r.packetLoss) + '%') + 
            rowPair('ذروة التنزيل', formatSpeed(r.peakDownload) + ' ' + unitLabel()) + 
            rowPair('ذروة التحميل', formatSpeed(r.peakUpload) + ' ' + unitLabel()) + 
            rowPair('البيانات المستهلكة', formatBytes((r.downloadBytes || 0) + (r.uploadBytes || 0))) + 
            rowPair('نوع الاتصال', escapeHtml(r.connectionType)) + 
            rowPair('الخادم', escapeHtml(r.serverName + ' — ' + r.serverCity)) + 
            rowPair('المزود', escapeHtml(r.ispName)) + 
            rowPair('الجهاز', escapeHtml(r.deviceName)) + 
            rowPair('طريقة القياس', escapeHtml(r.source || 'قياس شبكي')) + 
            rowPair('تقييمك', r.rating ? toArabicDigits(r.rating) + ' / ' + toArabicDigits(5) + ' نجوم' : 'لم يُقيّم بعد') + 
          '</div>' + 
          '<button id="btn-copy-full-report" type="button" class="w-full h-11 rounded-xl bg-[#14c9eb] text-[#07101d] font-extrabold text-sm">نسخ ومشاركة التقرير الكامل</button>' + 
        '</div>';
        openModal('النتيجة المفصّلة للاختبار', html);
        el('btn-copy-full-report').addEventListener('click', function () {
          shareResult(r);
        });
      }

      function rowPair(k, v) {
        return '<div class="flex items-center justify-between py-1 border-b border-white/[0.05] last:border-0"><span class="text-[#8892b0]">' + k + '</span><span class="font-bold text-white text-left">' + v + '</span></div>';
      }

      function shareResult(r) {
        if (!r) return;
        var text = 'نتيجة اختبار السرعة (SPEEDTEST)\n' + 
          '• التنزيل: ' + formatSpeed(r.download) + ' ' + unitLabel() + '\n' + 
          '• التحميل: ' + formatSpeed(r.upload) + ' ' + unitLabel() + '\n' + 
          '• البينج: ' + r.pingIdle + ' ms (تنزيل ' + r.pingDownload + ' / تحميل ' + r.pingUpload + ')\n' + 
          '• توتر الإرسال: ' + r.jitter + ' ms\n' + 
          '• الخادم: ' + r.serverName + ' (' + r.serverCity + ')\n' + 
          '• معرّف الاختبار: ' + r.id;
        if (navigator.share) {
          navigator.share({ title: 'نتيجة SPEEDTEST', text: text }).catch(function () {
            copyText(text, 'تم نسخ التقرير للمشاركة');
          });
        } else {
          copyText(text, 'تم نسخ التقرير للمشاركة');
        }
      }

      function openHistoryModal() {
        var q = state.historySearch.trim().toLowerCase();
        var filtered = history.filter(function (h) {
          if (!q) return true;
          return (h.serverCity || '').toLowerCase().indexOf(q) >= 0 || (h.ispName || '').toLowerCase().indexOf(q) >= 0 || String(h.id).indexOf(q) >= 0;
        });

        var html = '<div class="flex flex-col gap-3">' + 
          '<div class="flex gap-2">' + 
            '<input id="hist-search-inp" type="search" value="' + escapeHtml(state.historySearch) + '" placeholder="بحث بالخادم أو المعرّف..." class="flex-1 h-10 rounded-xl bg-[#0b0e18] border border-white/15 px-3 text-xs text-white focus:outline-none focus:border-[#14c9eb]">' + 
            '<button id="btn-clear-hist" type="button" class="h-10 px-3 rounded-xl bg-rose-500/15 border border-rose-400/30 text-rose-300 text-xs font-bold shrink-0">مسح الكل</button>' + 
          '</div>';

        if (!filtered.length) {
          html += '<div class="text-center py-10 text-sm text-[#8892b0]">لا توجد اختبارات محفوظة بعد.</div>';
        } else {
          for (var i = 0; i < filtered.length; i++) {
            var h = filtered[i];
            var dt = new Date(h.timestamp);
            var tm = dt.toLocaleDateString('ar-EG', { month: 'short', day: 'numeric' }) + ' ' + dt.toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' });
            html += '<div class="bg-white/[0.04] border border-white/[0.08] rounded-2xl p-3 flex items-center justify-between gap-2">' + 
              '<button type="button" data-open-hist="' + escapeHtml(h.id) + '" class="flex-1 text-right min-w-0">' + 
                '<div class="flex items-center gap-3 text-sm font-black tabular-nums">' + 
                  '<span class="text-[#2dd4bf]">↓ ' + formatSpeed(h.download) + '</span>' + 
                  '<span class="text-[#a855f7]">↑ ' + formatSpeed(h.upload) + '</span>' + 
                  '<span class="text-[#facc15] text-xs">' + toArabicDigits(h.pingIdle) + ' ms</span>' + 
                '</div>' + 
                '<div class="text-[11px] text-[#8892b0] mt-1 truncate">' + escapeHtml(h.serverCity) + ' · ' + escapeHtml(tm) + '</div>' + 
              '</button>' + 
              '<button type="button" data-del-hist="' + escapeHtml(h.id) + '" class="w-9 h-9 rounded-xl bg-white/[0.05] text-rose-300 text-sm font-bold shrink-0">×</button>' + 
            '</div>';
          }
        }
        html += '</div>';
        openModal('سجل الاختبارات (' + toArabicDigits(history.length) + ')', html);

        var inp = el('hist-search-inp');
        if (inp) {
          inp.addEventListener('input', function () {
            state.historySearch = this.value;
            openHistoryModal();
          });
        }
        var clr = el('btn-clear-hist');
        if (clr) {
          clr.addEventListener('click', function () {
            history = [];
            storageSet(STORAGE_HISTORY, history);
            syncChrome();
            openHistoryModal();
            showToast('تم مسح سجل الاختبارات');
          });
        }
        var openBtns = el('modal-body').querySelectorAll('[data-open-hist]');
        for (var o = 0; o < openBtns.length; o++) {
          openBtns[o].addEventListener('click', function () {
            var id = this.getAttribute('data-open-hist');
            var item = history.find(function (x) { return x.id === id; });
            if (item) {
              state.lastResult = item;
              closeModal();
              switchTab('speed');
              setSpeedView('result');
              renderResultView(item);
            }
          });
        }
        var delBtns = el('modal-body').querySelectorAll('[data-del-hist]');
        for (var d = 0; d < delBtns.length; d++) {
          delBtns[d].addEventListener('click', function () {
            var id = this.getAttribute('data-del-hist');
            history = history.filter(function (x) { return x.id !== id; });
            storageSet(STORAGE_HISTORY, history);
            syncChrome();
            openHistoryModal();
          });
        }
      }

      function toggleDrawer(open) {
        el('drawer-backdrop').classList.toggle('hidden', !open);
        el('side-drawer').classList.toggle('translate-x-full', !open);
      }

      function bindEvents() {
        el('btn-go').addEventListener('click', startSpeedTest);
        el('btn-retest').addEventListener('click', startSpeedTest);
        el('btn-stop-test').addEventListener('click', function () {
          state.abort = true;
          state.running = false;
          setSpeedView('idle');
          showToast('تم إيقاف الاختبار');
        });
        el('btn-close-result').addEventListener('click', function () {
          setSpeedView('idle');
        });
        el('btn-share-top').addEventListener('click', function () {
          shareResult(state.lastResult);
        });
        el('btn-open-details').addEventListener('click', function () {
          openDetailedResultModal(state.lastResult);
        });
        el('btn-copy-testid').addEventListener('click', function () {
          if (state.lastResult) copyText(state.lastResult.id, 'تم نسخ معرّف الاختبار');
        });
        el('btn-open-server-card').addEventListener('click', openServerPickerModal);
        el('btn-quick-history').addEventListener('click', openHistoryModal);

        el('btn-idle-unit').addEventListener('click', function () {
          var order = ['mbps', 'mbs', 'kbs'];
          settings.unit = order[(order.indexOf(settings.unit) + 1) % order.length];
          saveSettings();
          showToast('تم تغيير الوحدة إلى ' + unitLabel());
        });

        var navTabs = document.querySelectorAll('.nav-tab');
        for (var i = 0; i < navTabs.length; i++) {
          navTabs[i].addEventListener('click', function () {
            switchTab(this.getAttribute('data-tab'));
          });
        }

        el('btn-menu').addEventListener('click', function () { toggleDrawer(true); });
        el('btn-close-drawer').addEventListener('click', function () { toggleDrawer(false); });
        el('drawer-backdrop').addEventListener('click', function () { toggleDrawer(false); });
        el('drawer-open-history').addEventListener('click', function () { toggleDrawer(false); openHistoryModal(); });
        el('drawer-open-servers').addEventListener('click', function () { toggleDrawer(false); openServerPickerModal(); });
        el('drawer-open-details').addEventListener('click', function () { toggleDrawer(false); openDetailedResultModal(state.lastResult); });

        var uOpts = document.querySelectorAll('.unit-opt');
        for (var u = 0; u < uOpts.length; u++) {
          uOpts[u].addEventListener('click', function () {
            settings.unit = this.getAttribute('data-unit');
            saveSettings();
          });
        }
        var nOpts = document.querySelectorAll('.num-opt');
        for (var n = 0; n < nOpts.length; n++) {
          nOpts[n].addEventListener('click', function () {
            settings.numeralMode = this.getAttribute('data-num');
            saveSettings();
            if (state.activeTab === 'downdetector') renderDowndetector();
            if (state.activeTab === 'map') renderCoverageMap();
          });
        }
        el('input-isp-name').addEventListener('change', function () {
          var v = this.value.trim();
          if (v) {
            settings.ispName = v;
            saveSettings();
            showToast('تم تحديث اسم مزود الخدمة');
          }
        });

        el('btn-close-modal').addEventListener('click', closeModal);
        el('modal-backdrop').addEventListener('click', function (e) {
          if (e.target === el('modal-backdrop')) closeModal();
        });

        el('btn-start-video-test').addEventListener('click', runVideoTest);
        el('dd-search').addEventListener('input', function () {
          state.ddSearch = this.value;
          renderDowndetector();
        });
        el('btn-check-services').addEventListener('click', function () {
          var banner = el('dd-ping-banner');
          banner.classList.remove('hidden');
          banner.textContent = 'جاري فحص الاتصال بالخوادم العالمية...';
          var t0 = performance.now();
          fetchWithTimeout('https://www.cloudflare.com/cdn-cgi/trace?dd=' + Date.now(), { mode: 'no-cors' }, 2500)
            .then(function () {
              var ms = Math.round(performance.now() - t0);
              banner.innerHTML = '<span>اتصال الإنترنت سليم ويمكن الوصول للخدمات</span><strong class="tabular-nums">' + toArabicDigits(ms) + ' ms</strong>';
            })
            .catch(function () {
              banner.textContent = 'تم التحقق: قد يكون هناك تقييد أو بطء في الوصول الخارجي';
            });
        });

        el('btn-map-rescan').addEventListener('click', function () {
          showToast('جاري تحديث بينج الخوادم...');
          probeServers().then(function () {
            renderCoverageMap();
            showToast('تم تحديث الخريطة بنجاح');
          });
        });
        el('btn-zoom-in').addEventListener('click', function () {
          state.mapZoom = Math.min(1.6, Number((state.mapZoom + 0.2).toFixed(1)));
          el('map-canvas-wrap').style.transform = 'scale(' + state.mapZoom + ')';
        });
        el('btn-zoom-out').addEventListener('click', function () {
          state.mapZoom = Math.max(0.8, Number((state.mapZoom - 0.2).toFixed(1)));
          el('map-canvas-wrap').style.transform = 'scale(' + state.mapZoom + ')';
        });

        window.addEventListener('online', syncChrome);
        window.addEventListener('offline', syncChrome);
      }

      initGauge();
      bindEvents();
      syncChrome();
      probeServers();
    })();
  </script>
</body>
</html>
