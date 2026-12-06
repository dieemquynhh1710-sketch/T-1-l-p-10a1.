```html
<!DOCTYPE html>
<html lang="vi" class="dark scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tổ 1 - Lớp 10A1 | Bảng Tuần Hoàn 20 Nguyên Tố Hóa Học Đầu Tiên</title>

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Three.js r128 for Interactive 3D Atom Model -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js" defer></script>

  <!-- QRCode.js for Real Scannable QR Generation -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js" defer></script>

  <!-- JSZip for Bundling 20 QR PNGs into a ZIP Archive -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js" defer></script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif'],
          },
          colors: {
            navy: {
              950: '#060b19',
              900: '#0b1426',
              850: '#101d36',
              800: '#162747',
              700: '#1e3561',
            },
            cyanGlow: {
              300: '#67e8f9',
              400: '#00f0ff',
              500: '#06b6d4',
            },
            violetSoft: {
              300: '#d8b4fe',
              400: '#a855f7',
              500: '#8b5cf6',
            }
          },
          boxShadow: {
            'neon-cyan': '0 0 24px rgba(0, 240, 255, 0.28), 0 0 8px rgba(6, 182, 212, 0.18)',
            'neon-violet': '0 0 24px rgba(168, 85, 247, 0.25), 0 0 8px rgba(139, 92, 246, 0.14)',
          },
          animation: {
            'spin-slow': 'spin 18s linear infinite',
            'spin-reverse-slower': 'spin 26s linear infinite reverse',
            'float-slow': 'floatSlow 6s ease-in-out infinite',
          },
          keyframes: {
            floatSlow: {
              '0%, 100%': { transform: 'translateY(0px)' },
              '50%': { transform: 'translateY(-10px)' },
            }
          }
        }
      }
    };
  </script>

  <style>
    :root {
      --bg-canvas-dark: #060b19;
      --bg-canvas-light: #f4f8ff;
    }

    body {
      font-family: 'Inter', system-ui, sans-serif;
      overflow-x: hidden;
    }

    .dark body {
      background-color: var(--bg-canvas-dark);
      color: #f8fafc;
    }

    html:not(.dark) body {
      background-color: var(--bg-canvas-light);
      color: #0f172a;
    }

    /* Futuristic Glassmorphism Cards */
    .sci-card {
      border-radius: 1.25rem;
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1),
                  box-shadow 0.25s cubic-bezier(0.22, 1, 0.36, 1),
                  border-color 0.25s ease,
                  background-color 0.25s ease;
    }

    .dark .sci-card {
      background: linear-gradient(145deg, rgba(16, 29, 54, 0.8), rgba(6, 11, 25, 0.9));
      border: 1px solid rgba(0, 240, 255, 0.2);
      box-shadow: 0 14px 36px -12px rgba(2, 6, 23, 0.8);
    }

    html:not(.dark) .sci-card {
      background: linear-gradient(145deg, rgba(255, 255, 255, 0.94), rgba(241, 246, 255, 0.97));
      border: 1px solid rgba(6, 182, 212, 0.25);
      box-shadow: 0 12px 28px -10px rgba(15, 23, 42, 0.1);
    }

    .sci-card:hover {
      transform: translateY(-3px);
    }

    .dark .sci-card:hover {
      border-color: rgba(0, 240, 255, 0.48);
      box-shadow: 0 18px 40px -10px rgba(0, 240, 255, 0.2);
    }

    html:not(.dark) .sci-card:hover {
      border-color: rgba(139, 92, 246, 0.4);
      box-shadow: 0 16px 32px -10px rgba(59, 130, 246, 0.16);
    }

    /* Element Tile Glow Effects */
    .element-tile {
      border-radius: 0.95rem;
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1),
                  box-shadow 0.2s ease,
                  border-color 0.2s ease;
      position: relative;
      overflow: hidden;
    }

    .element-tile::before {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at top right, rgba(255, 255, 255, 0.28), transparent 65%);
      opacity: 0;
      transition: opacity 0.2s ease;
      pointer-events: none;
    }

    .element-tile:hover::before,
    .element-tile:active::before {
      opacity: 1;
    }

    .element-tile:hover {
      transform: translateY(-4px) scale(1.03);
      z-index: 10;
    }

    .element-tile.active-glow {
      transform: scale(1.05);
      box-shadow: 0 0 0 2px #00f0ff, 0 0 28px rgba(0, 240, 255, 0.65) !important;
      z-index: 20;
    }

    /* Hero Atom Orbitals */
    .hero-orbit {
      position: absolute;
      border-radius: 9999px;
      border: 1.5px dashed rgba(0, 240, 255, 0.48);
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      pointer-events: none;
    }

    html:not(.dark) .hero-orbit {
      border-color: rgba(6, 182, 212, 0.42);
    }

    .electron-dot {
      position: absolute;
      width: 12px;
      height: 12px;
      border-radius: 9999px;
      background: #00f0ff;
      box-shadow: 0 0 12px #00f0ff, 0 0 24px #a855f7;
      top: -6px;
      left: 50%;
      margin-left: -6px;
    }

    @keyframes orbitRotateA {
      0% { transform: translate(-50%, -50%) rotateX(62deg) rotateY(22deg) rotateZ(0deg); }
      100% { transform: translate(-50%, -50%) rotateX(62deg) rotateY(22deg) rotateZ(360deg); }
    }

    @keyframes orbitRotateB {
      0% { transform: translate(-50%, -50%) rotateX(-58deg) rotateY(34deg) rotateZ(90deg); }
      100% { transform: translate(-50%, -50%) rotateX(-58deg) rotateY(34deg) rotateZ(450deg); }
    }

    @keyframes orbitRotateC {
      0% { transform: translate(-50%, -50%) rotateX(24deg) rotateY(-64deg) rotateZ(180deg); }
      100% { transform: translate(-50%, -50%) rotateX(24deg) rotateY(-64deg) rotateZ(540deg); }
    }

    .orbit-ring-1 {
      width: 236px;
      height: 236px;
      animation: orbitRotateA 8.5s linear infinite;
    }

    .orbit-ring-2 {
      width: 292px;
      height: 292px;
      border-color: rgba(168, 85, 247, 0.52) !important;
      animation: orbitRotateB 12s linear infinite;
    }

    .orbit-ring-3 {
      width: 344px;
      height: 344px;
      animation: orbitRotateC 15.5s linear infinite;
    }

    /* 8-Column Main Group Periodic Table Grid (IA to VIIIA) */
    .periodic-scroll-wrap {
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
      padding-bottom: 0.75rem;
    }

    .periodic-grid-8 {
      display: grid;
      grid-template-columns: repeat(8, minmax(112px, 1fr));
      gap: 0.65rem;
      min-width: 940px;
    }

    @media (min-width: 1120px) {
      .periodic-grid-8 {
        min-width: 100%;
        gap: 0.75rem;
      }
    }

    /* Three.js Canvas Sizing */
    #atom3dCanvasHost canvas {
      display: block;
      width: 100% !important;
      height: 100% !important;
      border-radius: 1rem;
      cursor: grab;
      touch-action: none;
    }

    #atom3dCanvasHost canvas:active {
      cursor: grabbing;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(6, 182, 212, 0.35);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(0, 240, 255, 0.6);
    }

    /* Dedicated A4 Print Styling for 20 QR Codes */
    @media print {
      body * {
        visibility: hidden;
      }
      #qrPrintSheetArea,
      #qrPrintSheetArea * {
        visibility: visible;
      }
      #qrPrintSheetArea {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
        background: #ffffff !important;
        color: #000000 !important;
        padding: 8mm !important;
      }
      .no-print {
        display: none !important;
      }
      .qr-print-grid {
        display: grid !important;
        grid-template-columns: repeat(4, 1fr) !important;
        gap: 6mm !important;
      }
      .qr-print-card {
        border: 1.5px dashed #334155 !important;
        background: #ffffff !important;
        color: #000000 !important;
        padding: 3mm !important;
        page-break-inside: avoid;
        break-inside: avoid;
        box-shadow: none !important;
      }
    }
  </style>
</head>

<body class="antialiased selection:bg-cyan-400/30 selection:text-cyan-200">
  <!-- Fast Lightweight Preloader -->
  <div id="preloader" class="no-print fixed inset-0 z-[100] flex flex-col items-center justify-center bg-navy-950 text-white transition-opacity duration-500">
    <div class="relative w-20 h-20 flex items-center justify-center mb-4">
      <div class="absolute inset-0 rounded-full border-2 border-cyanGlow-400/30 border-t-cyanGlow-400 animate-spin"></div>
      <div class="absolute inset-2 rounded-full border-2 border-violetSoft-400/30 border-b-violetSoft-400 animate-spin-reverse-slower"></div>
      <span class="text-xs font-extrabold tracking-wider text-cyanGlow-300">10A1</span>
    </div>
    <p class="text-sm font-semibold tracking-wide text-cyanGlow-300">Đang khởi tạo phòng thí nghiệm Hóa học số...</p>
    <p class="text-xs text-slate-400 mt-1">Tổ 1 – Lớp 10A1</p>
  </div>

  <!-- Animated Background Molecule & Atom Canvas -->
  <canvas id="bgParticleCanvas" class="no-print fixed inset-0 w-full h-full pointer-events-none z-0 opacity-80"></canvas>

  <!-- Notification Toast Banner -->
  <div id="toastBanner" class="no-print fixed bottom-5 left-1/2 -translate-x-1/2 z-[95] hidden max-w-md w-[92%] px-4 py-3 rounded-2xl border border-cyanGlow-400/45 bg-navy-900/95 text-white shadow-neon-cyan backdrop-blur-md transition-all duration-300">
    <div class="flex items-center justify-between gap-3">
      <div class="flex items-center gap-2.5 text-sm font-medium">
        <span class="w-2.5 h-2.5 rounded-full bg-cyanGlow-400 animate-pulse shrink-0"></span>
        <span id="toastMessage">Thông báo</span>
      </div>
      <button id="toastCloseBtn" type="button" aria-label="Đóng thông báo" class="text-xs text-slate-400 hover:text-white px-2 py-1 rounded-lg">✕</button>
    </div>
  </div>

  <!-- Fixed Top Navigation Bar -->
  <header id="mainNavbar" class="no-print fixed top-0 left-0 right-0 z-50 transition-all duration-300 border-b border-cyan-400/20 bg-navy-950/85 backdrop-blur-xl">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-2">
      <!-- Brand Logo & Team Identity -->
      <a href="#trang-chu" class="flex items-center gap-2.5 group shrink-0">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyanGlow-400/25 via-navy-800 to-violetSoft-500/30 border border-cyanGlow-400/45 flex items-center justify-center shadow-neon-cyan group-hover:scale-105 transition-transform">
          <svg class="w-6 h-6 text-cyanGlow-300" viewBox="0 0 36 36" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <polygon points="18,3 31,10.5 31,25.5 18,33 5,25.5 5,10.5" stroke="currentColor" stroke-width="2" fill="rgba(0,240,255,0.08)"/>
            <circle cx="18" cy="18" r="4.2" fill="#00f0ff"/>
            <ellipse cx="18" cy="18" rx="11" ry="4.5" transform="rotate(-28 18 18)" stroke="#d8b4fe" stroke-width="1.4"/>
            <ellipse cx="18" cy="18" rx="11" ry="4.5" transform="rotate(28 18 18)" stroke="#67e8f9" stroke-width="1.4"/>
          </svg>
        </div>
        <div class="leading-tight">
          <div class="text-xs sm:text-sm font-extrabold tracking-wide text-white flex items-center gap-1.5">
            <span>TỔ 1 – LỚP 10A1</span>
            <span class="hidden xl:inline-block text-[10px] px-1.5 py-0.5 rounded-md bg-cyanGlow-400/15 text-cyanGlow-300 border border-cyanGlow-400/35">HÓA HỌC 10</span>
          </div>
          <div class="text-[11px] text-cyan-200/80 hidden sm:block">Bảng tuần hoàn 20 nguyên tố</div>
        </div>
      </a>

      <!-- Desktop Navigation Links -->
      <nav aria-label="Điều hướng chính" class="hidden lg:flex items-center gap-1">
        <a href="#trang-chu" class="px-2.5 py-2 rounded-xl text-xs font-semibold text-slate-200 hover:text-cyanGlow-300 hover:bg-white/5 transition">Trang chủ</a>
        <a href="#bang-tuan-hoan" class="px-2.5 py-2 rounded-xl text-xs font-semibold text-slate-200 hover:text-cyanGlow-300 hover:bg-white/5 transition">Bảng tuần hoàn</a>
        <a href="#thu-vien-qr" class="px-2.5 py-2 rounded-xl text-xs font-semibold text-slate-200 hover:text-cyanGlow-300 hover:bg-white/5 transition">Thư viện QR</a>
        <a href="#nguyen-tu-3d" class="px-2.5 py-2 rounded-xl text-xs font-semibold text-slate-200 hover:text-cyanGlow-300 hover:bg-white/5 transition">Nguyên tử 3D</a>
        <a href="#mo-hinh-san-pham" class="px-2.5 py-2 rounded-xl text-xs font-semibold text-slate-200 hover:text-cyanGlow-300 hover:bg-white/5 transition">Mô hình nhóm</a>
        <a href="#thanh-vien" class="px-2.5 py-2 rounded-xl text-xs font-semibold text-slate-200 hover:text-cyanGlow-300 hover:bg-white/5 transition">Thành viên</a>
        <a href="#loi-cam-on" class="px-2.5 py-2 rounded-xl text-xs font-semibold text-slate-200 hover:text-cyanGlow-300 hover:bg-white/5 transition">Lời cảm ơn</a>
      </nav>

      <!-- Right Controls: Light/Dark Theme Switcher & Mobile Menu Button -->
      <div class="flex items-center gap-2">
        <button id="themeToggleBtn" type="button" aria-label="Chuyển đổi chế độ sáng và tối" class="p-2.5 rounded-xl border border-cyanGlow-400/40 bg-navy-850/95 hover:bg-navy-800 text-cyanGlow-300 transition shadow-sm flex items-center gap-1.5 text-xs font-semibold">
          <svg class="w-4 h-4 hidden dark:block" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="5"/><line x1="12" y1="1" x2="12" y2="3"/><line x1="12" y1="21" x2="12" y2="23"/><line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/><line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/><line x1="1" y1="12" x2="3" y2="12"/><line x1="21" y1="12" x2="23" y2="12"/><line x1="4.22" y1="19.78" x2="5.64" y2="18.36"/><line x1="18.36" y1="5.64" x2="19.78" y2="4.22"/>
          </svg>
          <svg class="w-4 h-4 block dark:hidden text-amber-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>
          </svg>
          <span id="themeModeText" class="hidden sm:inline text-white">Chế độ Sáng</span>
        </button>

        <button id="mobileMenuBtn" type="button" aria-label="Mở menu điều hướng" class="lg:hidden p-2.5 rounded-xl border border-cyanGlow-400/35 bg-navy-850/90 text-cyanGlow-300 hover:bg-navy-800 transition">
          <svg id="menuOpenIcon" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/>
          </svg>
          <svg id="menuCloseIcon" class="w-5 h-5 hidden" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Drawer Menu -->
    <div id="mobileNavDrawer" class="hidden lg:hidden border-t border-cyan-400/20 bg-navy-950/95 backdrop-blur-xl px-4 py-3 space-y-1">
      <a href="#trang-chu" class="mobile-nav-link flex items-center gap-2.5 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-200 hover:bg-cyan-400/10 hover:text-cyanGlow-300">
        <span>⚛️</span><span>Trang chủ</span>
      </a>
      <a href="#bang-tuan-hoan" class="mobile-nav-link flex items-center gap-2.5 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-200 hover:bg-cyan-400/10 hover:text-cyanGlow-300">
        <span>🧪</span><span>Bảng tuần hoàn 20 nguyên tố</span>
      </a>
      <a href="#thu-vien-qr" class="mobile-nav-link flex items-center gap-2.5 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-200 hover:bg-cyan-400/10 hover:text-cyanGlow-300">
        <span>📱</span><span>Thư viện 20 mã QR nguyên tố</span>
      </a>
      <a href="#nguyen-tu-3d" class="mobile-nav-link flex items-center gap-2.5 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-200 hover:bg-cyan-400/10 hover:text-cyanGlow-300">
        <span>🌐</span><span>Khám phá cấu tạo nguyên tử 3D</span>
      </a>
      <a href="#mo-hinh-san-pham" class="mobile-nav-link flex items-center gap-2.5 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-200 hover:bg-cyan-400/10 hover:text-cyanGlow-300">
        <span>🛠️</span><span>Mô hình bảng tuần hoàn của nhóm</span>
      </a>
      <a href="#thanh-vien" class="mobile-nav-link flex items-center gap-2.5 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-200 hover:bg-cyan-400/10 hover:text-cyanGlow-300">
        <span>👥</span><span>Thành viên thực hiện dự án</span>
      </a>
      <a href="#loi-cam-on" class="mobile-nav-link flex items-center gap-2.5 px-3 py-2.5 rounded-xl text-sm font-medium text-slate-200 hover:bg-cyan-400/10 hover:text-cyanGlow-300">
        <span>💙</span><span>Lời cảm ơn</span>
      </a>
    </div>
  </header>

  <main class="relative z-10 pt-16">
    <!-- ==================== PHẦN 2: TRANG CHỦ ==================== -->
    <section id="trang-chu" class="no-print relative overflow-hidden py-14 sm:py-20 lg:py-24 px-4 sm:px-6 lg:px-8">
      <div class="absolute -top-24 -left-24 w-80 h-80 rounded-full bg-cyan-500/15 blur-3xl pointer-events-none"></div>
      <div class="absolute top-1/3 -right-24 w-96 h-96 rounded-full bg-violetSoft-500/15 blur-3xl pointer-events-none"></div>

      <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-8 items-center">
        <!-- Hero Left Content -->
        <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
          <!-- Prominent Team Badge -->
          <div class="inline-flex flex-wrap items-center justify-center lg:justify-start gap-2.5 px-4 py-2 rounded-full border border-cyanGlow-400/45 bg-cyanGlow-400/10 text-cyan-800 dark:text-cyanGlow-300 shadow-neon-cyan">
            <svg class="w-4 h-4 text-cyan-600 dark:text-cyanGlow-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <circle cx="12" cy="12" r="2.5"/><ellipse cx="12" cy="12" rx="9" ry="3.8" transform="rotate(-25 12 12)"/><ellipse cx="12" cy="12" rx="9" ry="3.8" transform="rotate(25 12 12)"/>
            </svg>
            <span class="text-xs sm:text-sm font-extrabold tracking-wider uppercase">TỔ 1 – LỚP 10A1</span>
            <span class="w-1.5 h-1.5 rounded-full bg-violetSoft-400"></span>
            <span class="text-xs font-semibold text-violet-700 dark:text-violetSoft-300">DỰ ÁN HÓA HỌC LỚP 10</span>
          </div>

          <!-- Large Project Title -->
          <h1 class="text-3xl sm:text-5xl xl:text-[3.3rem] font-black tracking-tight leading-[1.15]">
            <span class="bg-gradient-to-r from-cyan-500 via-sky-400 to-violetSoft-400 dark:from-cyanGlow-400 dark:via-sky-300 dark:to-violetSoft-400 bg-clip-text text-transparent">
              BẢNG TUẦN HOÀN 20 NGUYÊN TỐ HÓA HỌC ĐẦU TIÊN
            </span>
          </h1>

          <!-- Required Tagline -->
          <p class="text-base sm:text-xl font-bold text-slate-800 dark:text-slate-100 leading-snug">
            "Khám phá cấu tạo, tính chất và ứng dụng của những nguyên tố đầu tiên trong bảng t# T-1-l-p-10a1.