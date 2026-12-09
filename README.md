<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Caroots Chips — Real Carrots. Unbeatable Crunch.</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['Fredoka', 'cursive', 'sans-serif'],
            sans: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            cream: '#FFFBF4',
            parchment: '#F8EFE2',
            cocoa: '#2B1103',
            choco: '#4A1D06',
            carrot: {
              400: '#FF9F1C',
              500: '#F97316',
              600: '#EA580C',
              700: '#C2410C',
            },
            leaf: {
              500: '#2D6A4F',
              600: '#1B4332',
            }
          },
          boxShadow: {
            warm: '0 20px 40px -15px rgba(74, 29, 6, 0.16)',
            'warm-lg': '0 28px 60px -15px rgba(74, 29, 6, 0.25)',
          }
        }
      }
    }
  </script>
  <style>
    /* Realistic Metallic Silver Stand-Up Pouch Styling */
    .foil-pouch {
      background:
        linear-gradient(125deg,
          rgba(255,255,255,0.85) 0%,
          rgba(203,213,225,0.65) 18%,
          rgba(248,250,252,0.92) 34%,
          rgba(148,163,184,0.55) 52%,
          rgba(241,245,249,0.9) 70%,
          rgba(100,116,139,0.5) 88%,
          rgba(226,232,240,0.85) 100%
        );
      box-shadow:
        inset 0 2px 6px rgba(255,255,255,0.95),
        inset 0 -8px 18px rgba(51,65,85,0.35),
        0 25px 50px -12px rgba(43, 17, 3, 0.35);
      border: 1.5px solid rgba(255, 255, 255, 0.8);
    }

    .foil-window {
      background: radial-gradient(circle at 50% 45%, #5C280A 0%, #361404 75%, #230C02 100%);
      box-shadow:
        inset 0 6px 16px rgba(0,0,0,0.65),
        0 1px 0 rgba(255,255,255,0.85);
    }

    .zipper-rib {
      background: repeating-linear-gradient(
        0deg,
        rgba(255,255,255,0.75) 0px,
        rgba(255,255,255,0.75) 2px,
        rgba(100,116,139,0.35) 2px,
        rgba(100,116,139,0.35) 4px
      );
    }

    /* Gentle Floating Animation for Hero Pouch */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px) rotate(-1deg); }
      50% { transform: translateY(-10px) rotate(1deg); }
    }
    .animate-pouch {
      animation: floatSlow 5.5s ease-in-out infinite;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #FFFBF4;
    }
    ::-webkit-scrollbar-thumb {
      background: #D6BFA8;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #EA580C;
    }

    /* Fixed Realistic Carrot Chips Scroll-Scatter Canvas Background */
    #chips-bg-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
    }
  </style>
</head>
<body class="bg-cream text-cocoa font-sans antialiased selection:bg-carrot-500 selection:text-white overflow-x-hidden">

  <!-- Realistic Carrot Chips Scroll-Separating Background Canvas -->
  <canvas id="chips-bg-canvas" aria-hidden="true"></canvas>

  <!-- Shared SVG Definitions for Caroots Chips Brand Logo & Mascot -->
  <svg width="0" height="0" class="hidden" aria-hidden="true">
    <defs>
      <linearGradient id="carrotBodyGrad" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#FFB703" />
        <stop offset="50%" stop-color="#FB8500" />
        <stop offset="100%" stop-color="#D94E00" />
      </linearGradient>
      <linearGradient id="chipsTextGrad" x1="0%" y1="0%" x2="0%" y2="100%">
        <stop offset="0%" stop-color="#FFD166" />
        <stop offset="48%" stop-color="#FF8500" />
        <stop offset="100%" stop-color="#DC2F02" />
      </linearGradient>
      <linearGradient id="leafGreenGrad" x1="0%" y1="0%" x2="0%" y2="100%">
        <stop offset="0%" stop-color="#70E000" />
        <stop offset="100%" stop-color="#2B9348" />
      </linearGradient>
      <linearGradient id="woodBowlGrad" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#B06C31" />
        <stop offset="100%" stop-color="#6F3B12" />
      </linearGradient>
      <filter id="stickerShadow" x="-15%" y="-15%" width="130%" height="130%">
        <feDropShadow dx="0" dy="3" stdDeviation="2.5" flood-color="#2B1103" flood-opacity="0.45" />
      </filter>
    </defs>
  </svg>

  <!-- Sticky Glassmorphic Navigation -->
  <header class="sticky top-0 z-40 bg-cream/90 backdrop-blur-md border-b border-choco/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
      <!-- Brand Wordmark -->
      <a href="#" class="flex items-center gap-3 group focus:outline-none">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-carrot-400 to-carrot-700 p-1.5 shadow-md group-hover:scale-105 transition-transform flex items-center justify-center">
          <!-- Mini Carrot Mascot Icon -->
          <svg viewBox="0 0 120 120" class="w-full h-full">
            <path d="M60 34 C52 14, 36 12, 42 28 C30 22, 24 34, 42 38 Z" fill="url(#leafGreenGrad)" stroke="#1B4332" stroke-width="3"/>
            <path d="M60 34 C60 10, 72 8, 68 28 C78 16, 88 26, 72 38 Z" fill="url(#leafGreenGrad)" stroke="#1B4332" stroke-width="3"/>
            <path d="M36 44 C36 32, 84 32, 84 44 C84 74, 72 104, 60 106 C48 104, 36 74, 36 44 Z" fill="url(#carrotBodyGrad)" stroke="#5C2C06" stroke-width="4"/>
            <circle cx="50" cy="64" r="5" fill="#2B1103"/>
            <circle cx="48.5" cy="62.5" r="1.8" fill="#FFFFFF"/>
            <circle cx="70" cy="64" r="5" fill="#2B1103"/>
            <circle cx="68.5" cy="62.5" r="1.8" fill="#FFFFFF"/>
            <path d="M54 72 Q60 79 66 72" stroke="#2B1103" stroke-width="3.5" stroke-linecap="round" fill="none"/>
          </svg>
        </div>
        <div class="leading-none">
          <span class="font-display font-bold text-2xl tracking-tight text-cocoa block">Caroots <span class="text-carrot-600">Chips</span></span>
          <span class="text-[11px] font-bold uppercase tracking-widest text-leaf-600">Farm-Crisp • ₱50/Pack</span>
        </div>
      </a>

      <!-- Center Nav Links -->
      <nav class="hidden md:flex items-center gap-8 text-sm font-bold text-cocoa/80">
        <a href="#flavors" class="hover:text-carrot-600 transition-colors">4 Flavors</a>
        <a href="#bundle" class="hover:text-carrot-600 transition-colors">Mix &amp; Match Box</a>
        <a href="#craft" class="hover:text-carrot-600 transition-colors">Why Caroots</a>
      </nav>

      <!-- Action Buttons -->
      <div class="flex items-center gap-2.5">
        <button id="header-buy-btn" type="button" class="inline-flex items-center gap-1.5 bg-gradient-to-r from-carrot-600 to-carrot-500 hover:from-carrot-700 hover:to-carrot-600 text-white px-4 py-2.5 rounded-full font-extrabold text-sm shadow-warm transition-all active:scale-95 cursor-pointer">
          <span>Buy Now</span>
        </button>

        <button id="open-cart-btn" type="button" class="relative inline-flex items-center gap-2 bg-cocoa hover:bg-choco text-cream px-4 py-2.5 rounded-full font-bold text-sm shadow-warm transition-all active:scale-95 cursor-pointer">
          <svg class="w-4 h-4 text-carrot-400" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
          </svg>
          <span class="hidden sm:inline">Bag</span>
          <span id="cart-badge" class="inline-flex items-center justify-center min-w-[22px] h-[22px] px-1.5 rounded-full bg-carrot-500 text-white text-xs font-extrabold">0</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Hero Section with Interactive Silver Stand-Up Pouch -->
  <section class="relative z-10 pt-10 pb-20 lg:pt-16 lg:pb-28 overflow-hidden">
    <!-- Subtle Warm Background Blobs -->
    <div class="absolute -top-24 -right-24 w-96 h-96 rounded-full bg-carrot-400/15 blur-3xl pointer-events-none"></div>
    <div class="absolute top-1/2 -left-24 w-80 h-80 rounded-full bg-leaf-500/10 blur-3xl pointer-events-none"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
      <!-- Left Editorial Copy -->
      <div class="lg:col-span-6 space-y-7 text-center lg:text-left">
        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-parchment border border-choco/10 text-xs font-extrabold uppercase tracking-wider text-carrot-700 shadow-xs">
          <span class="w-2 h-2 rounded-full bg-leaf-500 animate-ping"></span>
          <span>100% Real Sliced Carrots • Only ₱50 per Pouch</span>
        </div>

        <h1 class="font-display font-bold text-5xl sm:text-6xl lg:text-[64px] leading-[1.03] tracking-tight text-cocoa">
          Real Carrots.<br />
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-carrot-600 via-carrot-500 to-amber-500">Unbeatable</span> Crunch.
        </h1>

        <p class="text-base sm:text-lg text-cocoa/80 max-w-xl mx-auto lg:mx-0 leading-relaxed font-medium">
          Meet your new favorite guilt-free obsession. Thinly sliced farm-fresh carrots kettle-crisped to golden perfection and sealed in resealable silver foil pouches across four bold flavors—all at an everyday price of <strong class="text-carrot-700">₱50</strong>.
        </p>

        <!-- Interactive Flavor Preview Pills -->
        <div class="space-y-2.5">
          <p class="text-xs font-extrabold uppercase tracking-widest text-cocoa/60">Tap to Preview Pouch Flavor:</p>
          <div id="hero-flavor-pills" class="flex flex-wrap justify-center lg:justify-start gap-2.5">
            <button data-flavor="plain" class="hero-pill active px-4 py-2 rounded-full text-sm font-extrabold transition-all border-2 border-carrot-600 bg-carrot-600 text-white shadow-md cursor-pointer">
              🧂 Plain
            </button>
            <button data-flavor="barbecue" class="hero-pill px-4 py-2 rounded-full text-sm font-extrabold transition-all border-2 border-choco/15 bg-white text-cocoa hover:border-carrot-500 cursor-pointer">
              🔥 Barbecue
            </button>
            <button data-flavor="cheese" class="hero-pill px-4 py-2 rounded-full text-sm font-extrabold transition-all border-2 border-choco/15 bg-white text-cocoa hover:border-carrot-500 cursor-pointer">
              🧀 Cheese
            </button>
            <button data-flavor="spicy" class="hero-pill px-4 py-2 rounded-full text-sm font-extrabold transition-all border-2 border-choco/15 bg-white text-cocoa hover:border-carrot-500 cursor-pointer">
              🌶️ Spicy
            </button>
          </div>
        </div>

        <!-- Primary & Secondary CTAs -->
        <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-3.5 pt-2">
          <button id="hero-main-buy-btn" type="button" class="w-full sm:w-auto px-8 py-4 rounded-2xl bg-gradient-to-r from-carrot-600 to-carrot-500 hover:from-carrot-700 hover:to-carrot-600 text-white font-extrabold text-base shadow-warm-lg transition-all hover:-translate-y-0.5 text-center cursor-pointer">
            Buy Caroots Chips — ₱50
          </button>
          <a href="#flavors" class="w-full sm:w-auto px-7 py-4 rounded-2xl bg-white hover:bg-parchment text-cocoa border-2 border-choco/15 font-extrabold text-base transition-all text-center">
            Explore All 4 Flavors
          </a>
        </div>

        <!-- Trust Badges -->
        <div class="grid grid-cols-3 gap-4 pt-4 border-t border-choco/10 max-w-md mx-auto lg:mx-0">
          <div>
            <p class="font-display font-bold text-xl text-cocoa">₱50</p>
            <p class="text-xs font-semibold text-cocoa/65">Every Flavor Pack</p>
          </div>
          <div>
            <p class="font-display font-bold text-xl text-leaf-600">Vitamin A</p>
            <p class="text-xs font-semibold text-cocoa/65">Rich Beta-Carotene</p>
          </div>
          <div>
            <p class="font-display font-bold text-xl text-carrot-600">Foil-Sealed</p>
            <p class="text-xs font-semibold text-cocoa/65">Zip-Lock Freshness</p>
          </div>
        </div>
      </div>

      <!-- Right Interactive Silver Stand-Up Pouch Showcase -->
      <div class="lg:col-span-6 flex flex-col items-center justify-center relative">
        <!-- Decorative Radial Halo -->
        <div id="pouch-glow" class="absolute w-80 h-80 sm:w-[420px] sm:h-[420px] rounded-full bg-gradient-to-tr from-amber-300/35 via-carrot-400/25 to-leaf-400/20 blur-2xl transition-colors duration-500"></div>

        <!-- Realistic Silver Foil Stand-Up Pouch -->
        <div class="relative animate-pouch w-[290px] sm:w-[335px] rounded-t-[22px] rounded-b-[36px] foil-pouch p-3.5 sm:p-4 select-none">
          <!-- Top Heat-Seal Notch & Tear Slits -->
          <div class="h-4 border-b border-slate-400/40 flex items-center justify-between px-1 mb-1.5">
            <span class="w-2.5 h-1 bg-slate-500/50 rounded-full"></span>
            <span class="text-[9px] font-extrabold uppercase tracking-[0.22em] text-slate-600/80">Tear Here • Resealable</span>
            <span class="w-2.5 h-1 bg-slate-500/50 rounded-full"></span>
          </div>

          <!-- Resealable Zipper Track -->
          <div class="h-2.5 w-full zipper-rib rounded-xs mb-2.5 opacity-80"></div>

          <!-- Transparent Window Showing Crispy Carrot Chips -->
          <div class="relative rounded-2xl foil-window overflow-hidden pt-3 pb-5 px-3 flex flex-col items-center">
            <div id="pouch-flavor-tint" class="absolute inset-0 opacity-20 mix-blend-overlay pointer-events-none transition-colors duration-300"></div>
            <span id="pouch-flavor-ribbon" class="z-20 mb-1 px-3.5 py-1 rounded-full text-[11px] font-extrabold uppercase tracking-wider shadow-md border bg-amber-100 text-cocoa border-amber-300">
              🧂 Classic Plain Sea Salt
            </span>
            <!-- Real Photographed Caroots Chips Logo & Mascot Extracted from Your Photo -->
            <canvas id="real-logo-canvas" width="320" height="340" class="w-full h-auto z-10 rounded-xl"></canvas>

            <!-- Metallic Glare Overlay across Pouch Window -->
            <div class="absolute inset-0 bg-gradient-to-tr from-transparent via-white/15 to-transparent pointer-events-none"></div>
          </div>

          <!-- Pouch Bottom Gusset & Net Weight -->
          <div class="mt-2.5 pt-2 border-t border-slate-400/40 flex items-center justify-between px-2 text-[10px] font-extrabold text-slate-700">
            <span>NET WT. 120g</span>
            <span class="px-2 py-0.5 rounded-full bg-carrot-600 text-white">ONLY ₱50</span>
          </div>
        </div>

        <!-- Quick Action Pill below Pouch -->
        <div class="mt-6 flex flex-wrap items-center justify-center gap-2.5 bg-white/95 backdrop-blur-md px-5 py-2.5 rounded-full border border-choco/15 shadow-warm">
          <span id="hero-selected-label" class="text-sm font-bold text-cocoa">Plain Sea Salt — ₱50</span>
          <button id="hero-quick-add" type="button" class="px-3.5 py-1.5 rounded-full bg-parchment hover:bg-carrot-500/15 text-cocoa border border-choco/15 text-xs font-extrabold uppercase tracking-wide transition cursor-pointer">
            + Add to Bag
          </button>
          <button id="hero-quick-buy" type="button" class="px-4 py-1.5 rounded-full bg-carrot-600 hover:bg-carrot-700 text-white text-xs font-extrabold uppercase tracking-wide shadow-xs transition cursor-pointer">
            Buy Now
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- 4 Signature Flavors Grid -->
  <section id="flavors" class="relative z-10 py-20 bg-parchment/60 backdrop-blur-[2px] border-y border-choco/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center max-w-2xl mx-auto mb-14 space-y-3">
        <span class="inline-block px-3.5 py-1 rounded-full bg-carrot-500/15 text-carrot-700 text-xs font-extrabold uppercase tracking-widest">
          Four Crave-Worthy Profiles • ₱50 Each
        </span>
        <h2 class="font-display font-bold text-4xl sm:text-5xl text-cocoa tracking-tight">
          Pick Your Crunch
        </h2>
        <p class="text-cocoa/75 font-medium text-base sm:text-lg">
          Every pouch starts with sweet, golden-orange carrots sliced crisp and seasoned in small batches—all priced at <strong class="text-carrot-700">₱50</strong>.
        </p>
      </div>

      <!-- Cards Container (Populated by JS) -->
      <div id="flavors-grid" class="grid sm:grid-cols-2 lg:grid-cols-4 gap-7"></div>
    </div>
  </section>

  <!-- Interactive Mix & Match 4-Pouch Tasting Box Builder -->
  <section id="bundle" class="relative z-10 py-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="bg-cocoa text-cream rounded-[36px] p-7 sm:p-12 lg:p-14 shadow-warm-lg relative overflow-hidden">
        <!-- Subtle Decorative Gradient -->
        <div class="absolute -right-20 -bottom-20 w-96 h-96 rounded-full bg-carrot-600/25 blur-3xl pointer-events-none"></div>

        <div class="grid lg:grid-cols-12 gap-10 items-center relative z-10">
          <!-- Left Explanation & Visual Slots -->
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-carrot-500/20 border border-carrot-400/30 text-carrot-400 text-xs font-extrabold uppercase tracking-wider">
              <span>🎁 4-Pouch Tasting Box • ₱50 per Pouch</span>
            </div>

            <h2 class="font-display font-bold text-3xl sm:text-5xl leading-tight">
              Build Your Custom <span class="text-carrot-400">4-Pouch</span> Stash
            </h2>

            <p class="text-cream/80 text-base leading-relaxed">
              Can’t decide between smoky Barbecue, rich Cheese, fiery Spicy, or classic Plain? Mix and match any 4 full-size silver foil pouches at ₱50 each (₱200 total).
            </p>

            <!-- 4 Visual Box Slots -->
            <div class="bg-white/5 border border-white/10 rounded-3xl p-5 space-y-4">
              <div class="flex items-center justify-between text-xs font-extrabold uppercase tracking-wider text-cream/70">
                <span>Your Tasting Box</span>
                <span id="bundle-count-pill" class="text-carrot-400">0 / 4 Pouches Selected</span>
              </div>
              <div id="bundle-slots" class="grid grid-cols-4 gap-3">
                <!-- 4 visual slots rendered via JS -->
              </div>
            </div>
          </div>

          <!-- Right Interactive Flavor Stepper Controls -->
          <div class="lg:col-span-6 bg-white/10 backdrop-blur-md border border-white/15 rounded-3xl p-6 sm:p-8 space-y-5">
            <div class="flex items-center justify-between border-b border-white/10 pb-4">
              <div>
                <p class="font-display font-bold text-xl">Choose Your 4 Flavors</p>
                <p class="text-xs text-cream/70">Tap + or – to fill your tasting box (₱50/pouch)</p>
              </div>
              <div class="text-right">
                <p class="font-display font-bold text-2xl text-carrot-400">₱200</p>
                <p class="text-[11px] font-bold text-cream/65">4 × ₱50 Pouches</p>
              </div>
            </div>

            <!-- Fl
