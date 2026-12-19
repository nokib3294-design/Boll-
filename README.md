<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Apple Play | মহিপাল প্লাজা, ফেনী — প্রিমিয়াম মোবাইল শপ</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Hind+Siliguri:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', 'Hind Siliguri', sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    .product-card:hover .product-img { transform: scale(1.04); }
  </style>
</head>
<body class="antialiased selection:bg-slate-900 selection:text-white flex flex-col min-h-screen">

  <div class="bg-slate-950 text-slate-200 text-xs py-2 px-4 border-b border-slate-800">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2">
        <span class="inline-flex items-center justify-center w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
        <span>শো-রুম: <strong class="text-white">মহিপাল প্লাজা (২য় তলা, পশ্চিম গলি, দক্ষিণ কর্নার), ফেনী</strong></span>
        <span class="hidden sm:inline text-slate-500">|</span>
        <a href="tel:01351512487" class="hidden sm:inline-flex items-center gap-1 hover:text-white transition">
          <i data-lucide="phone" class="w-3 h-3 text-emerald-400"></i> 01351512487
        </a>
        <span class="hidden md:inline text-slate-500">|</span>
        <a href="https://www.tiktok.com/@appleplay0.1" target="_blank" rel="noopener noreferrer" class="hidden md:inline hover:text-white transition underline underline-offset-2">@appleplay0.1</a>
      </div>
      <div class="flex items-center gap-4 text-[11px]">
        <span class="inline-flex items-center gap-1 text-amber-300 font-semibold"><i data-lucide="percent" class="w-3.5 h-3.5"></i> ৬ মাসের কিস্তি (৩০% ডাউন পেমেন্ট)</span>
        <span class="hidden md:inline-flex items-center gap-1"><i data-lucide="shield-check" class="w-3.5 h-3.5 text-sky-400"></i> ১ বছরের ফ্রি সার্ভিস ওয়ারেন্টি</span>
      </div>
    </div>
  </div>

  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
      <a href="#" class="flex items-center gap-3 shrink-0">
        <div class="w-10 h-10 rounded-xl bg-slate-900 text-white flex items-center justify-center shadow-sm">
          <i data-lucide="smartphone" class="w-5 h-5"></i>
        </div>
        <div>
          <h1 class="text-lg font-extrabold leading-none text-slate-900 tracking-tight">Apple Play</h1>
          <p class="text-[11px] font-medium text-slate-500 mt-0.5 flex items-center gap-1">
            <i data-lucide="map-pin" class="w-3 h-3"></i> মহিপাল প্লাজা, ফেনী
          </p>
        </div>
      </a>

      <div class="hidden md:flex flex-1 max-w-md mx-4 relative">
        <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-2.5"></i>
        <input id="search-input-desktop" type="text" placeholder="মডেল, স্টোরেজ বা কালার খুঁজুন (যেমন: 14 Pro Max)..."
               class="w-full pl-10 pr-4 py-2 text-xs bg-slate-100 border border-transparent focus:bg-white focus:border-slate-900 rounded-full outline-none transition" />
      </div>

      <div class="flex items-center gap-2 sm:gap-2.5 shrink-0">
        <button onclick="openAddModal()" class="inline-flex items-center gap-1.5 px-3 sm:px-3.5 py-2 rounded-full bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition cursor-pointer shadow-xs">
          <i data-lucide="plus-circle" class="w-4 h-4"></i>
          <span class="hidden sm:inline">ফোন যোগ করুন</span>
        </button>

        <a href="https://wa.me/8801351512487" target="_blank" rel="noopener noreferrer"
           class="hidden sm:inline-flex items-center gap-1.5 px-3.5 py-2 rounded-full bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-200 text-xs font-semibold transition">
          <i data-lucide="message-circle" class="w-4 h-4"></i>
          <span>WhatsApp</span>
        </a>

        <button onclick="toggleCart(true)" class="relative inline-flex items-center gap-2 px-3.5 sm:px-4 py-2 rounded-full bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold transition cursor-pointer shadow-xs">
          <i data-lucide="shopping-bag" class="w-4 h-4"></i>
          <span class="hidden sm:inline">কার্ট</span>
          <span id="cart-badge" class="bg-white text-slate-900 text-[11px] font-bold min-w-[18px] h-[18px] px-1 rounded-full flex items-center justify-center">0</span>
        </button>
      </div>
    </div>
  </header>

  <section class="bg-gradient-to-br from-slate-950 via-slate-900 to-slate-800 text-white relative overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-10 sm:py-14 relative z-10 flex flex-col lg:flex-row lg:items-center justify-between gap-8">
      <div class="max-w-2xl">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 border border-white/15 text-xs font-medium text-emerald-300 mb-4">
          <i data-lucide="badge-check" class="w-4 h-4"></i>
          <span>iPhone 12 থেকে 18 সিরিজ পর্যন্ত • @appleplay0.1</span>
        </div>
        <h2 class="text-2xl sm:text-4xl font-extrabold tracking-tight leading-tight">
          সেরা দামে ১০০% অরিজিনাল<br class="hidden sm:block" /> ব্র্যান্ড নিউ ও প্রি-ওনড iPhone
        </h2>
        <p class="text-sm text-slate-300 mt-3 leading-relaxed max-w-xl">
          এখন মাত্র <strong class="text-amber-300">৩০% ডাউন পেমেন্টে ৬ মাসের কিস্তিতে</strong> আপনার পছন্দের iPhone নিন! প্রতিটি ফোনেই থাকছে ব্যাটারি হেলথের গ্যারান্টি ও ১ বছরের ফ্রি সার্ভিস ওয়ারেন্টি।
        </p>
        <div class="mt-6 flex flex-wrap items-center gap-3">
          <a href="#catalog" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white text-slate-900 text-xs font-bold hover:bg-slate-100 transition">
            <i data-lucide="layout-grid" class="w-4 h-4"></i>
            <span>অফার কালেকশন দেখুন</span>
          </a>
          <a href="#emi" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 text-xs font-bold transition">
            <i data-lucide="credit-card" class="w-4 h-4"></i>
            <span>কিস্তির নিয়মাবলি</span>
          </a>
          <a href="https://wa.me/8801351512487" target="_blank" rel="noopener noreferrer"
             class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition">
            <i data-lucide="message-circle" class="w-4 h-4"></i>
            <span>WhatsApp এ অর্ডার</span>
          </a>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-3 sm:w-96 shrink-0">
        <div class="p-4 rounded-2xl bg-white/5 border border-white/10 backdrop-blur-xs">
          <i data-lucide="shield-check" class="w-5 h-5 text-emerald-400 mb-2"></i>
          <div class="text-sm font-bold text-white">১ বছর সার্ভিস ওয়ারেন্টি</div>
          <div class="text-[11px] text-slate-400 mt-0.5">প্রতিটি ফোনেই ফ্রি সার্ভিস ও ব্যাটারি হেলথ গ্যারান্টি</div>
        </div>
        <div class="p-4 rounded-2xl bg-white/5 border border-white/10 backdrop-blur-xs">
          <i data-lucide="calendar-clock" class="w-5 h-5 text-amber-400 mb-2"></i>
          <div class="text-sm font-bold text-white">৬ মাসের কিস্তি (EMI)</div>
          <div class="text-[11px] text-slate-400 mt-0.5">মাত্র ৩০% ডাউন পেমেন্টে</div>
        </div>
        <div class="p-4 rounded-2xl bg-white/5 border border-white/10 backdrop-blur-xs">
          <i data-lucide="file-check-2" class="w-5 h-5 text-sky-400 mb-2"></i>
          <div class="text-sm font-bold text-white">সহজ ডকুমেন্টস</div>
          <div class="text-[11px] text-slate-400 mt-0.5">NID + ৬ মাসের ব্যাংক/bKash স্টেটমেন্ট</div>
        </div>
        <div class="p-4 rounded-2xl bg-white/5 border border-white/10 backdrop-blur-xs">
          <i data-lucide="wallet" class="w-5 h-5 text-pink-400 mb-2"></i>
          <div class="text-sm font-bold text-white">bKash Merchant</div>
          <div class="text-[11px] text-slate-400 mt-0.5">01351512487 (পেমেন্ট)</div>
        </div>
      </div>
    </div>
  </section>

  <main id="catalog" class="max-w-7xl mx-auto px-4 sm:px-6 py-8 w-full flex-1">
    <div class="md:hidden relative mb-4">
      <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-3"></i>
      <input id="search-input-mobile" type="text" placeholder="মডেল বা স্টোরেজ খুঁজুন..."
             class="w-full pl-10 pr-4 py-2.5 text-xs bg-white border border-slate-200 rounded-xl focus:outline-none focus:border-slate-900" />
    </div>

    <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
      <div id="category-tabs" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
        <button data-cat="all" class="cat-btn active px-4 py-2 rounded-full text-xs font-semibold bg-slate-900 text-white whitespace-nowrap cursor-pointer transition inline-flex items-center gap-1.5">
          <i data-lucide="layers" class="w-3.5 h-3.5"></i> সব ফোন
        </button>
        <button data-cat="offer" class="cat-btn px-4 py-2 rounded-full text-xs font-semibold bg-amber-50 border border-amber-300 text-amber-800 hover:bg-amber-100 whitespace-nowrap cursor-pointer transition">🔥 হট অফার</button>
        <button data-cat="16" class="cat-btn px-4 py-2 rounded-full text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 whitespace-nowrap cursor-pointer transition">iPhone 16–18</button>
        <button data-cat="15" class="cat-btn px-4 py-2 rounded-full text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 whitespace-nowrap cursor-pointer transition">iPhone 15</button>
        <button data-cat="14-13" class="cat-btn px-4 py-2 rounded-full text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 whitespace-nowrap cursor-pointer transition">iPhone 14, 13 ও 12</button>
        <button data-cat="used" class="cat-btn px-4 py-2 rounded-full text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 whitespace-nowrap cursor-pointer transition">Pre-owned / Used</button>
      </div>

      <div class="flex items-center justify-between md:justify-end gap-3">
        <span id="product-count" class="text-xs text-slate-500 font-medium"></span>
        <select id="sort-select" class="px-3.5 py-2 text-xs bg-white border border-slate-200 rounded-xl focus:outline-none focus:border-slate-900 cursor-pointer font-medium">
          <option value="default">সাজান: অফার আগে</option>
          <option value="low-high">দাম: কম থেকে বেশি</option>
          <option value="high-low">দাম: বেশি থেকে কম</option>
        </select>
      </div>
    </div>

    <div id="product-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5"></div>

    <div id="empty-state" class="hidden text-center py-16 bg-white rounded-2xl border border-slate-200">
      <i data-lucide="smartphone-off" class="w-10 h-10 text-slate-300 mx-auto mb-3"></i>
      <p class="text-slate-600 font-semibold text-sm">দুঃখিত, এই নামে কোনো ফোন পাওয়া যায়নি。</p>
      <button onclick="resetFilters()" class="mt-4 px-4 py-2 text-xs font-semibold bg-slate-900 text-white rounded-xl cursor-pointer hover:bg-slate-800 transition">সব ফোন দেখুন</button>
    </div>
  </main>

  <section id="emi" class="bg-gradient-to-r from-amber-50 to-orange-50 border-t border-b border-amber-200 mt-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-10">
      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
        <div class="max-w-2xl">
          <span class="inline-flex items-center gap-1.5 text-xs font-bold px-3 py-1 rounded-full bg-amber-200/70 text-amber-900">
            <i data-lucide="credit-card" class="w-3.5 h-3.5"></i> সহজ কিস্তির সুবিধা (EMI)
          </span>
          <h3 class="text-2xl font-extrabold text-slate-900 mt-2">মাত্র ৩০% ডাউন পেমেন্টে ৬ মাসের কিস্তিতে iPhone!</h3>
          <p class="text-sm text-slate-700 mt-1.5">iPhone 12 থেকে শুরু করে iPhone 18 Pro Max পর্যন্ত যেকোনো মডেল এখন খুব সহজে কিস্তিতে নিতে পারবেন Apple Play থেকে।</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 shrink-0 lg:w-[440px]">
          <div class="bg-white p-4 rounded-2xl border border-amber-200 shadow-xs">
            <div class="flex items-center gap-2 text-amber-700 font-bold text-xs mb-1">
              <i data-lucide="id-card" class="w-4 h-4"></i> ১. এনআইডি কার্ড (NID)
            </div>
            <p class="text-[11px] text-slate-600">ক্রেতার মূল জাতীয় পরিচয়পত্রের কপি প্রয়োজন হবে।</p>
          </div>
          <div class="bg-white p-4 rounded-2xl border border-amber-200 shadow-xs">
            <div class="flex items-center gap-2 text-amber-700 font-bold text-xs mb-1">
              <i data-lucide="landmark" class="w-4 h-4"></i> ২. ৬ মাসের স্টেটমেন্ট
            </div>
            <p class="text-[11px] text-slate-600">ব্যাংক স্টেটমেন্ট অথবা বিকাশ (bKash) স্টেটমেন্ট।</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="location" class="bg-white border-t border-slate-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-12">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-emerald-600">আমাদের শো-রুম ও যোগাযোগ</span>
          <h3 class="text-2xl font-extrabold text-slate-900 mt-1">মহিপাল প্লাজা, ফেনী</h3>
          <p class="text-sm text-slate-600 mt-1">মেইন গেট দিয়ে ঢুকে হাতের ডান পাশে আসলে অ্যাপেল-এর চিহ্ন (লোগো) দেখতে পাবেন।</p>
        </div>
        <div class="flex flex-wrap items-center gap-2.5 shrink-0">
          <a href="tel:01351512487" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-semibold hover:bg-emerald-700 transition">
            <i data-lucide="phone-call" class="w-4 h-4"></i>
            <span>কল করুন: 01351512487</span>
          </a>
          <a href="https://maps.google.com/?q=Mohipal+Plaza+Feni+Bangladesh" target="_blank" rel="noopener noreferrer"
             class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 text-white text-xs font-semibold hover:bg-slate-800 transition">
            <i data-lucide="navigation" class="w-4 h-4"></i>
            <span>Google Maps এ দেখুন</span>
          </a>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
        <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200">
          <div class="w-10 h-10 rounded-xl bg-slate-900 text-white flex items-center justify-center mb-3">
            <i data-lucide="map-pin" class="w-5 h-5"></i>
          </div>
          <h4 class="font-bold text-sm text-slate-900">দোকানের ঠিকানা</h4>
          <p class="text-xs text-slate-600 mt-1.5 leading-relaxed">
            <strong>Apple Play</strong><br />
            মহিপাল প্লাজা, <strong>দ্বিতীয় তলা</strong>,<br />
            পশ্চিম গলি, একদম দক্ষিণ কর্নার,<br />
            ফেনী, বাংলাদেশ
          </p>
        </div>

        <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200">
          <div class="w-10 h-10 rounded-xl bg-emerald-600 text-white flex items-center justify-center mb-3">
            <i data-lucide="clock" class="w-5 h-5"></i>
          </div>
          <h4 class="font-bold text-sm text-slate-900">খোলা ও বন্ধের সময়</h4>
          <p class="text-xs text-slate-600 mt-1.5 leading-relaxed">
            প্রতিদিন: <strong class="text-slate-900">সকাল ১০:০০ – রাত ৯:০০</strong><br />
            সাপ্তাহিক বন্ধ: <span class="text-rose-600 font-bold">শুক্রবার (Friday)</span>
          </p>
        </div>

        <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200">
          <div class="w-10 h-10 rounded-xl bg-sky-600 text-white flex items-center justify-center mb-3">
            <i data-lucide="phone-call" class="w-5 h-5"></i>
          </div>
          <h4 class="font-bold text-sm text-slate-900">হটলাইন ও পেমেন্ট</h4>
          <div class="text-xs text-slate-600 mt-1.5 space-y-1">
            <div>Hotline: <a href="tel:01351512487" class="font-bold text-slate-900 hover:underline">01351512487</a></div>
            <div>WhatsApp: <a href="https://wa.me/8801351512487" target="_blank" class="font-bold text-emerald-700 hover:underline">01351512487</a></div>
            <div>bKash (Merchant): <span class="font-bold text-pink-600">01351512487</span></div>
            <div>ইমেইল: <a href="mailto:appleplay2487@gmail.com" class="font-semibold text-slate-900 hover:underline break-all">appleplay2487@gmail.com</a></div>
          </div>
        </div>

        <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200">
          <div class="w-10 h-10 rounded-xl bg-indigo-600 text-white flex items-center justify-center mb-3">
            <i data-lucide="share-2" class="w-5 h-5"></i>
          </div>
          <h4 class="font-bold text-sm text-slate-900">সোশ্যাল মিডিয়া</h4>
          <div class="mt-2.5 space-y-2">
            <a href="https://www.facebook.com/share/1FW2oghpZr/?mibextid=wwXIfr" target="_blank" rel="noopener noreferrer"
               class="flex items-center gap-2 px-3 py-2 rounded-xl bg-white border border-slate-200 hover:border-blue-500 text-xs font-semibold text-slate-800 transition">
              <i data-lucide="facebook" class="w-4 h-4 text-blue-600"></i>
              <span>Facebook Page</span>
            </a>
            <a href="https://www.tiktok.com/@appleplay0.1" target="_blank" rel="noopener noreferrer"
               class="flex items-center gap-2 px-3 py-2 rounded-xl bg-white border border-slate-200 hover:border-slate-900 text-xs font-semibold text-slate-800 transition">
              <i data-lucide="video" class="w-4 h-4 text-slate-900"></i>
              <span>TikTok (@appleplay0.1)</span>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <footer class="bg-slate-950 text-slate-400 text-xs py-6 px-4 border-t border-slate-800">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4">
      <div class="flex items-center gap-2">
        <i data-lucide="smartphone" class="w-4 h-4 text-white"></i>
        <span class="font-bold text-white">Apple Play</span> — মহিপাল প্লাজা (২য় তলা), ফেনী
      </div>
      <div class="flex flex-wrap items-center justify-center gap-4">
        <a href="tel:01351512487" class="hover:text-white transition">01351512487</a>
        <a href="mailto:appleplay2487@gmail.com" class="hover:text-white transition">appleplay2487@gmail.com</a>
        <a href="https://www.facebook.com/share/1FW2oghpZr/?mibextid=wwXIfr" target="_blank" rel="noopener noreferrer" class="hover:text-white transition">Facebook</a>
        <a href="https://www.tiktok.com/@appleplay0.1" target="_blank" rel="noopener noreferrer" class="hover:text-white transition">TikTok</a>
      </div>
      <div>
        © ২০২৬ Apple Play। সর্বস্বত্ব সংরক্ষিত।
      </div>
    </div>
  </footer>

  <div id="add-modal" class="fixed inset-0 z-50 hidden bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200">
      <div class="sticky top-0 bg-white px-5 py-4 border-b border-slate-100 flex items-center justify-between z-10">
        <div class="flex items-center gap-2">
          <div class="w-8 h-8 rounded-lg bg-emerald-100 text-emerald-700 flex items-center justify-center">
            <i data-lucide="plus-circle" class="w-4 h-4"></i>
          </div>
          <h3 class="font-bold text-base text-slate-900">নতুন ফোন অ্যাড করুন</h3>
        </div>
        <button onclick="closeAddModal()" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-700 cursor-pointer">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <form id="add-phone-form" class="p-5 space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1.5">ফোনের আসল ছবি আপলোড করুন *</label>
          <label for="phone-image-input" class="flex flex-col items-center justify-center w-full h-40 border-2 border-dashed border-slate-300 rounded-xl bg-slate-50 hover:bg-slate-100 cursor-pointer transition overflow-hidden relative">
            <img id="image-preview" class="hidden w-full h-full object-contain p-2" alt="Preview" />
            <div id="upload-placeholder" class="text-center p-4">
              <i data-lucide="image-plus" class="w-7 h-7 text-slate-400 mx-auto mb-1.5"></i>
              <span class="text-xs font-semibold text-slate-700 block">গ্যালারি থেকে অরিজিনাল ছবি সিলেক্ট করুন</span>
              <span class="text-[11px] text-slate-400">JPG, PNG বা WEBP (স্বয়ংক্রিয়ভাবে অপটিমাইজ হবে)</span>
            </div>
            <input id="phone-image-input" type="file" accept="image/*" class="hidden" />
          </label>
          <div class="mt-2">
            <input id="inp-image-url" type="url" placeholder="অথবা ছবির সরাসরি লিংক (URL) দিন (ঐচ্ছিক)"
                   class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">মডেলের নাম *</label>
            <input id="inp-name" type="text" required placeholder="যেমন: iPhone 15 Pro Max"
                   class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">দাম (টাকা) *</label>
            <input id="inp-price" type="number" required placeholder="যেমন: 125000"
                   class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none" />
          </div>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">সিরিজ *</label>
            <select id="inp-cat" class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none">
              <option value="16">iPhone 16–18</option>
              <option value="15">iPhone 15</option>
              <option value="14-13">iPhone 14/13/12</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">স্টোরেজ *</label>
            <input id="inp-storage" type="text" required placeholder="যেমন: 256GB"
                   class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none" />
          </div>
          <div class="col-span-2 sm:col-span-1">
            <label class="block text-xs font-bold text-slate-700 mb-1">কন্ডিশন *</label>
            <select id="inp-type" class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none">
              <option value="new">Brand New</option>
              <option value="used">Pre-owned / Used</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">ব্যাটারি হেলথ</label>
            <input id="inp-battery" type="text" placeholder="যেমন: 82%"
                   class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">ভ্যারিয়েন্ট</label>
            <input id="inp-region" type="text" placeholder="Seperti: Global"
                   class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">কালার</label>
            <input id="inp-color" type="text" placeholder="যেমন: Deep Purple"
                   class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">যোগাযোগের নম্বর (WhatsApp / Call)</label>
          <input id="inp-phone" type="text" value="01351512487"
                 class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none" />
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">ফোনের বিস্তারিত ও কন্ডিশন নোট</label>
          <textarea id="inp-desc" rows="2" placeholder="যেমন: ১ বছরের ফ্রি সার্ভিস ওয়ারেন্টি, ফুল বক্স..."
                    class="w-full px-3 py-2 text-xs bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:border-slate-900 outline-none"></textarea>
        </div>

        <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition cursor-pointer flex items-center justify-center gap-2">
          <i data-lucide="check-circle-2" class="w-4 h-4"></i>
          <span>ওয়েবসাইটে পাবলিশ করুন</span>
        </button>
      </form>
    </div>
  </div>

  <div id="detail-modal" class="fixed inset-0 z-50 hidden bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full overflow-hidden shadow-2xl border border-slate-200">
      <div class="p-4 border-b border-slate-100 flex items-center justify-between">
        <span id="modal-badge" class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-slate-100 text-slate-700"></span>
        <button onclick="closeModal()" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-700 cursor-pointer">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="p-5">
        <div id="modal-visual" class="h-56 rounded-xl bg-white border border-slate-100 flex items-center justify-center mb-4 overflow-hidden"></div>
        <h3 id="modal-title" class="text-lg font-extrabold text-slate-900"></h3>
        <p id="modal-price" class="text-xl font-extrabold text-emerald-700 mt-0.5"></p>

        <div class="mt-4 space-y-2 text-xs text-slate-600 bg-slate-50 p-3.5 rounded-xl border border-slate-100">
          <div class="flex justify-between"><span>স্টোরেজ:</span><span id="modal-storage" class="font-semibold text-slate-900"></span></div>
          <div class="flex justify-between"><span>কন্ডিশন:</span><span id="modal-condition" class="font-semibold text-slate-900"></span></div>
          <div class="flex justify-between"><span>ব্যাটারি হেলথ:</span><span id="modal-battery" class="font-semibold text-slate-900"></span></div>
          <div class="flex justify-between"><span>ভ্যারিয়েন্ট:</span><span id="modal-region" class="font-semibold text-slate-900"></span></div>
          <div class="flex justify-between"><span>কালার:</span><span id="modal-color" class="font-semibold text-slate-900"></span></div>
          <div class="flex justify-between"><span>কিস্তি (EMI):</span><span class="font-bold text-amber-700">৩০% ডাউন পেমেন্ট • ৬ মাস</span></div>
          <div id="modal-phone-row" class="flex justify-between"><span>হটলাইন/WhatsApp:</span><span id="modal-phone" class="font-bold text-emerald-700">01351512487</span></div>
        </div>

        <p id="modal-desc" class="text-xs text-slate-600 mt-3 leading-relaxed"></p>

        <div class="mt-5 flex gap-2.5">
          <button id="modal-add-btn" class="flex-1 py-2.5 px-4 rounded-xl bg-slate-900 text-white text-xs font-bold hover:bg-slate-800 transition cursor-pointer inline-flex items-center justify-center gap-1.5">
            <i data-lucide="shopping-bag" class="w-4 h-4"></i> কার্টে যোগ করুন
          </button>
          <a id="modal-whatsapp-btn" href="https://wa.me/8801351512487" target="_blank" rel="noopener noreferrer"
             class="py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition inline-flex items-center gap-1.5">
            <i data-lucide="message-circle" class="w-4 h-4"></i> WhatsApp
          </a>
        </div>
      </div>
    </div>
  </div>

  <div id="cart-drawer" class="fixed inset-0 z-50 hidden bg-slate-950/60 backdrop-blur-xs flex justify-end">
    <div class="bg-white w-full max-w-sm h-full flex flex-col justify-between shadow-2xl">
      <div>
        <div class="p-5 border-b border-slate-200 flex items-center justify-between">
          <h3 class="font-bold text-base text-slate-900 flex items-center gap-2">
            <i data-lucide="shopping-bag" class="w-4 h-4"></i> আপনার অর্ডার তালিকা
          </h3>
          <button onclick="toggleCart(false)" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-700 cursor-pointer">
            <i data-lucide="x" class="w-5 h-5"></i>
          </button>
        </div>

        <div id="cart-items" class="p-5 space-y-3 overflow-y-auto max-h-[55vh]"></div>
      </div>

      <div class="p-5 border-t border-slate-200 bg-slate-50 space-y-2">
        <div class="flex items-center justify-between text-sm font-extrabold text-slate-900">
          <span>সর্বমোট মূল্য:</span>
          <span id="cart-total">৳ ০</span>
        </div>
        <div class="text-[11px] text-slate-600 bg-pink-50 border border-pink-100 rounded-lg px-3 py-1.5 flex items-center justify-between">
          <span>bKash Merchant পেমেন্ট:</span>
          <strong class="text-pink-700">01351512487</strong>
        </div>

        <button onclick="orderViaWhatsApp()" class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition cursor-pointer flex items-center justify-center gap-1.5">
          <i data-lucide="message-circle" class="w-4 h-4"></i>
          <span>WhatsApp এ অর্ডার পাঠান</span>
        </button>

        <button onclick="copyOrderText()" id="copy-btn" class="w-full py-2.5 px-4 rounded-xl bg-slate-900 text-white text-xs font-bold hover:bg-slate-800 transition cursor-pointer flex items-center justify-center gap-1.5">
          <i data-lucide="copy" class="w-4 h-4"></i>
          <span>অর্ডার মেসেজ কপি করুন</span>
        </button>
      </div>
    </div>
  </div>

  <script>
    const defaultPhones = [
      {
        id: 1,
        name: "iPhone 14 Pro Max (অফার)",
        category: "14-13",
        isOffer: true,
        isUsed: true,
        price: 60500,
        storage: "128GB",
        condition: "Pre-owned • Offer Price",
        battery: "81%",
        region: "Global",
        color: "Space Black",
        phone: "01351512487",
        image: "https://images.unsplash.com/photo-1663499482523-1c0c1bae4ce1?auto=format&fit=crop&w=800&q=85",
        desc: "ভিডিও অফার প্রাইস! ১২৮ জিবি আইফোন ১৪ প্রো ম্যাক্স, ব্যাটারি হেলথ ৮১%। ১ বছরের ফ্রি সার্ভিস ওয়ারেন্টি সহ।"
      },
      {
        id: 2,
        name: "iPhone 14 Pro Max (256GB)",
        category: "14-13",
        isOffer: true,
        isUsed: true,
        price: 73000,
        storage: "256GB",
        condition: "Pre-owned • Offer Price",
        battery: "82%",
        region: "Global",
        color: "Space Black",
        phone: "01351512487",
        image: "https://images.unsplash.com/photo-1664478546384-d57ffe74a78c?auto=format&fit=crop&w=800&q=85",
        desc: "২৫৬ জিবি আইফোন ১৪ প্রো ম্যাক্স, ব্যাটারি হেলথ ৮২%। মাত্র ৩০% ডাউন পেমেন্টে ৬ মাসের কিস্তিতেও নিতে পারবেন।"
      },
      {
        id: 3,
        name: "iPhone 14 Pro Max (Purple)",
        category: "14-13",
        isOffer: true,
        isUsed: true,
        price: 59500,
        storage: "128GB",
        condition: "Pre-owned • Battery Changed",
        battery: "ব্যাটারি চেঞ্জ করা",
        region: "Global",
        color: "Deep Purple",
        phone: "01351512487",
        image: "https://images.unsplash.com/photo-1678685888221-cda773a3dcdb?auto=format&fit=crop&w=800&q=85",
        desc: "স্পেশাল অফার প্রাইস! পার্পেল কালার আইফোন ১৪ প্রো ম্যাক্স (ব্যাটারি চেঞ্জ করা)। সরাসরি দোকানে এসে চেক করে নিতে পারবেন।"
      },
      {
        id: 4,
        name: "iPhone 13 (অফার প্রাইস)",
        category: "14-13",
        isOffer: true,
        isUsed: true,
        price: 27000,
        storage: "128GB",
        condition: "Pre-owned • Display Changed",
        battery: "চেক করে নিন",
        region: "Global",
        color: "Starlight",
        phone: "01351512487",
        image: "https://images.unsplash.com/photo-1632661674596-df8be070a5c5?auto=format&fit=crop&w=800&q=85",
        desc: "ধামাকা অফার প্রাইস! ১২৮ জিবি আইফোন ১৩ (ডিসপ্লে চেঞ্জ করা)। মাত্র ২৭,০০০ টাকায় পাচ্ছেন।"
      },
      {
        id: 5,
        name: "iPhone 16 Pro",
        category: "16",
        isOffer: false,
        isUsed: true,
        price: 118000,
        storage: "128GB / 256GB",
        condition: "Available • In Stock",
        battery: "95%+",
        region: "Global",
        color: "Natural Titanium",
        phone: "01351512487",
        image: "https://images.unsplash.com/photo-1726828537956-61ae115d7b1e?auto=format&fit=crop&w=800&q=85",
        desc: "১২৮ জিবি ও ২৫৬ জিবি উভয় ভ্যারিয়েন্টই আমাদের কাছে এভেইলেবল আছে। ১ বছরের ফ্রি সার্ভিস ওয়ারেন্টি।"
      },
      {
        id: 6,
        name: "iPhone 16e",
        category: "16",
        isOffer: false,
        isUsed: true,
        price: 75000,
        storage: "128GB",
        condition: "Available • In Stock",
        battery: "গ্যারান্টিড হেলথ",
        region: "Global",
        color: "Black / White",
        phone: "01351512487",
        image: "https://images.unsplash.com/photo-1695048133142-1a20484d2569?auto=format&fit=crop&w=800&q=85",
        desc: "আমাদের স্টকে iPhone 16e এভেইলেবল রয়েছে। কিস্তিতে নেওয়ার সুযোগ আছে (৩০% ডাউন পেমেন্ট)।"
      },
      {
        id: 7,
        name: "iPhone 15 Pro",
        category: "15",
        isOffer: false,
        isUsed: true,
        price: 104500,
        storage: "128GB / 256GB",
        condition: "Pre-owned • In Stock",
        battery: "91%+",
        region: "Global",
        color: "Blue Titanium",
        phone: "01351512487",
        image: "https://images.unsplash.com/photo-1695048132832-b41495f12eb4?auto=format&fit=crop&w=800&q=85",
        desc: "১২৮ জিবি ও ২৫৬ জিবি দুটি স্টোরেজেই আমাদের কাছে এভেইলেবল আছে। ব্যাটারি হেলথের গ্যারান্টি ও ১ বছরের ফ্রি সার্ভিস ওয়ারেন্টি।"
      },
      {
        id: 8,
        name: "iPhone 13 Pro / Pro Max",
        category: "14-13",
        isOffer: false,
        isUsed: true,
        price: 68000,
        storage: "128GB / 256GB",
        condition: "Pre-owned • In Stock",
        battery: "88%+",
        region: "Global",
        color: "Sierra Blue",
        phone: "01351512487",
        image: "https://images.unsplash.com/photo-1632633173522-47456de71b76?auto=format&fit=crop&w=800&q=85",
        desc: "১৩ প্রো এবং ১৩ প্রো ম্যাক্স (১২৮/২৫৬ জিবি) আমাদের শপে এভেইলেবল আছে। দাম জানতে কল করুন বা WhatsApp করুন।"
      },
      {
        id: 9,
        name: "iPhone 12 Mini",
        category: "14-13",
        isOffer: false,
        isUsed: true,
        price: 29500,
        storage: "128GB",
        condition: "Pre-owned • In Stock",
        battery: "গ্যারান্টিড হেলথ",
        region: "Global",
        color: "Black / White",
        phone: "01351512487",
        image: "https://images.unsplash.com/photo-1605236453806-6ff36851218e?auto=format&fit=crop&w=800&q=85",
        desc: "কমপ্যাক্ট সাইজের দারুণ ফোন। Apple Play-তে iPhone 12 থেকে 18 সিরিজ পর্যন্ত সব মডেল পাওয়া যাচ্ছে।"
      }
    ];

    const fallbackImg = "https://images.unsplash.com/photo-1510557880182-3d4d3cba35a5?auto=format&fit=crop&w=800&q=85";

    let phones = [];
    try {
      const saved = localStorage.getItem("appleplay_phones_v3");
      phones = saved ? JSON.parse(saved) : [...defaultPhones];
    } catch (e) {
      phones = [...defaultPhones];
    }

    let currentCategory = "all";
    let searchQuery = "";
    let sortOrder = "default";
    let cart = [];
    let uploadedImageData = "";

    function savePhones() {
      try {
        localStorage.setItem("appleplay_phones_v3", JSON.stringify(phones));
      } catch (e) {
        alert("ছবির সাইজ বড় হওয়ায় ব্রাউজারে সেভ করা যায়নি। দয়া করে ছোট ছবি ব্যবহার করুন।");
      }
    }

    function formatBDT(num) {
      return "৳ " + Number(num).toLocaleString("en-IN");
    }

    function phoneVisual(phone) {
      const src = phone.image && phone.image.trim() ? phone.image : fallbackImg;
      return `<img src="${src}" alt="${phone.name}" loading="lazy" onerror="this.onerror=null;this.src='${fallbackImg}';" class="product-img w-full h-full object-cover transition-transform duration-300" />`;
    }

    function renderProducts() {
      const grid = document.getElementById("product-grid");
      const empty = document.getElementById("empty-state");
      const countEl = document.getElementById("product-count");

      let filtered = phones.filter(p => {
        const matchCat =
          currentCategory === "all" ||
          (currentCategory === "offer" ? p.isOffer :
          (currentCategory === "used" ? p.isUsed : p.category === currentCategory));
        const q = searchQuery.toLowerCase();
        const matchSearch =
          (p.name || "").toLowerCase().includes(q) ||
          (p.storage || "").toLowerCase().includes(q) ||
          (p.color || "").toLowerCase().includes(q);
        return matchCat && matchSearch;
      });

      if (sortOrder === "low-high") {
        filtered.sort((a, b) => a.price - b.price);
      } else if (sortOrder === "high-low") {
        filtered.sort((a, b) => b.price - a.price);
      }

      countEl.textContent = `${filtered.length} টি ফোন`;

      if (filtered.length === 0) {
        grid.innerHTML = "";
        empty.classList.remove("hidden");
        lucide.createIcons();
        return;
      }

      empty.classList.add("hidden");
      grid.innerHTML = filtered.map(phone => `
        <div class="product-card bg-white rounded-2xl border ${phone.isOffer ? 'border-amber-300 ring-1 ring-amber-100' : 'border-slate-200'} overflow-hidden hover:shadow-lg transition-all duration-300 flex flex-col justify-between">
          <div>
            <div onclick="openModal(${phone.id})" class="relative h-56 bg-slate-100 border-b border-slate-100 flex items-center justify-center cursor-pointer overflow-hidden">
              <span class="absolute top-3 left-3 z-10 text-[10px] font-bold px-2.5 py-0.5 rounded-full shadow-xs ${phone.isOffer ? 'bg-amber-500 text-slate-950' : (phone.isUsed ? 'bg-amber-100/95 text-amber-900 border border-amber-200' : 'bg-emerald-100/95 text-emerald-900 border border-emerald-200')}">
                ${phone.isOffer ? '🔥 অফার প্রাইস' : (phone.isUsed ? 'Pre-owned' : 'Brand New')}
              </span>
              <span class="absolute top-3 right-3 z-10 text-[10px] font-bold px-2 py-0.5 rounded-md bg-white/95 border border-slate-200 text-slate-800 shadow-xs">
                ${phone.storage}
              </span>
              ${phoneVisual(phone)}
            </div>

            <div class="p-4">
              <div class="flex items-start justify-between gap-2">
                <h3 onclick="openModal(${phone.id})" class="font-bold text-sm text-slate-900 hover:underline cursor-pointer line-clamp-1">${phone.name}</h3>
                <span class="text-[11px] font-semibold text-emerald-700 bg-emerald-50 px-1.5 py-0.5 rounded shrink-0">${phone.battery ? phone.battery : 'N/A'}</span>
              </div>
              <p class="text-[11px] text-slate-500 mt-1 line-clamp-1">${phone.color || 'Standard'} • ${phone.condition || 'Available'}</p>
            </div>
          </div>

          <div class="px-4 pb-4 pt-2.5 flex items-center justify-between border-t border-slate-100">
            <div>
              <span class="text-[10px] text-slate-400 block font-medium">মূল্য (কিস্তি সুবিধা আছে)</span>
              <span class="text-base font-extrabold text-slate-900">${formatBDT(phone.price)}</span>
            </div>
            <div class="flex items-center gap-1.5">
              <button onclick="addToCart(${phone.id})" class="inline-flex items-center gap-1 px-3 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold transition cursor-pointer">
                <i data-lucide="shopping-cart" class="w-3.5 h-3.5"></i>
                <span>যোগ</span>
              </button>
              <button onclick="openModal(${phone.id})" class="p-2 rounded-xl border border-slate-200 text-slate-600 hover:bg-slate-50 transition cursor-pointer" title="বিস্তারিত">
                <i data-lucide="eye" class="w-3.5 h-3.5"></i>
              </button>
              ${phone.id > 100 ? `<button onclick="deletePhone(${phone.id})" class="p-2 rounded-xl border border-rose-200 text-rose-600 hover:bg-rose-50 transition cursor-pointer" title="মুছুন"><i data-lucide="trash-2" class="w-3.5 h-3.5"></i></button>` : ''}
            </div>
          </div>
        </div>
      `).join("");

      lucide.createIcons();
    }

    function openAddModal() {
      document.getElementById("add-modal").classList.remove("hidden");
      lucide.createIcons();
    }

    function closeAddModal() {
      document.getElementById("add-modal").classList.add("hidden");
    }

    document.getElementById("phone-image-input").addEventListener("change", function(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(event) {
        const img = new Image();
        img.onload = function() {
          const maxDim = 800;
          let w = img.width;
          let h = img.height;
          if (w > maxDim || h > maxDim) {
            if (w > h) {
              h = Math.round(h * (maxDim / w));
              w = maxDim;
            } else {
              w = Math.round(w * (maxDim / h));
              h = maxDim;
            }
          }
          const canvas = document.createElement("canvas");
          canvas.width = w;
          canvas.height = h;
          const ctx = canvas.getContext("2d");
          ctx.drawImage(img, 0, 0, w, h);
          uploadedImageData = canvas.toDataURL("image/jpeg", 0.8);

          const preview = document.getElementById("image-preview");
          const placeholder = document.getElementById("upload-placeholder");
          preview.src = uploadedImageData;
          preview.classList.remove("hidden");
          placeholder.classList.add("hidden");
        };
        img.src = event.target.result;
      };
      reader.readAsDataURL(file);
    });

    document.getElementById("add-phone-form").addEventListener("submit", function(e) {
      e.preventDefault();
      const isUsed = document.getElementById("inp-type").value === "used";
      const urlVal = document.getElementById("inp-image-url").value.trim();
      const finalImg = uploadedImageData || urlVal || fallbackImg;

      const newPhone = {
        id: Date.now(),
        name: document.getElementById("inp-name").value.trim(),
        price: Number(document.getElementById("inp-price").value),
        category: document.getElementById("inp-cat").value,
        storage: document.getElementById("inp-storage").value.trim(),
        isOffer: false,
        isUsed: isUsed,
        condition: isUsed ? "Pre-owned • Fresh" : "Brand New • Intact",
        battery: document.getElementById("inp-battery").value.trim() || "100%",
        region: document.getElementById("inp-region").value.trim() || "Global",
        color: document.getElementById("inp-color").value.trim() || "Standard",
        phone: document.getElementById("inp-phone").value.trim() || "01351512487",
        desc: document.getElementById("inp-desc").value.trim() || "১০০% অথেনটিক ডিভাইস। ১ বছরের ফ্রি সার্ভিস ওয়ারেন্টি সহ।",
        image: finalImg
      };

      phones.unshift(newPhone);
      savePhones();
      renderProducts();

      this.reset();
      document.getElementById("inp-phone").value = "01351512487";
      uploadedImageData = "";
      document.getElementById("image-preview").classList.add("hidden");
      document.getElementById("upload-placeholder").classList.remove("hidden");
      closeAddModal();
    });

    function deletePhone(id) {
      if (!confirm("আপনি কি নিশ্চিত যে এই ফোনটি তালিকা থেকে মুছতে চান?")) return;
      phones = phones.filter(p => p.id !== id);
      savePhones();
      renderProducts();
    }

    function openModal(id) {
      const phone = phones.find(p => p.id === id);
      if (!phone) return;

      document.getElementById("modal-badge").textContent = phone.condition;
      document.getElementById("modal-visual").innerHTML = phoneVisual(phone);
      document.getElementById("modal-title").textContent = phone.name;
      document.getElementById("modal-price").textContent = formatBDT(phone.price);
      document.getElementById("modal-storage").textContent = phone.storage;
      document.getElementById("modal-condition").textContent = phone.condition;
      document.getElementById("modal-battery").textContent = phone.battery;
      document.getElementById("modal-region").textContent = phone.region;
      document.getElementById("modal-color").textContent = phone.color;
      document.getElementById("modal-desc").textContent = phone.desc;
      document.getElementById("modal-phone").textContent = phone.phone || "01351512487";

      const waMsg = encodeURIComponent(`আসসালামু আলাইকুম Apple Play, আমি ${phone.name} (${phone.storage}, মূল্য: ${formatBDT(phone.price)}) সম্পর্কে জানতে চাই।`);
      document.getElementById("modal-whatsapp-btn").href = `https://wa.me/8801351512487?text=${waMsg}`;

      document.getElementById("modal-add-btn").onclick = () => {
        addToCart(phone.id);
        closeModal();
        toggleCart(true);
      };

      document.getElementById("detail-modal").classList.remove("hidden");
      lucide.createIcons();
    }

    function closeModal() {
      document.getElementById("detail-modal").classList.add("hidden");
    }

    function addToCart(id) {
      const existing = cart.find(item => item.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        const phone = phones.find(p => p.id === id);
        if (phone) cart.push({ ...phone, qty: 1 });
      }
      updateCartUI();
    }

    function removeFromCart(id) {
      cart = cart.filter(item => item.id !== id);
      updateCartUI();
    }

    function updateCartUI() {
      const count = cart.reduce((sum, item) => sum + item.qty, 0);
      document.getElementById("cart-badge").textContent = count;

      const container = document.getElementById("cart-items");
      const totalEl = document.getElementById("cart-total");

      if (cart.length === 0) {
        container.innerHTML = `<p class="text-xs text-slate-500 text-center py-10">আপনার কার্ট এখন খালি। পছন্দের ফোন যোগ করুন।</p>`;
        totalEl.textContent = "৳ ০";
        return;
      }

      let total = 0;
      container.innerHTML = cart.map(item => {
        total += item.price * item.qty;
        return `
          <div class="flex items-center justify-between gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200">
            <div>
              <h4 class="text-xs font-bold text-slate-900">${item.name} (${item.storage})</h4>
              <p class="text-[11px] text-slate-500">${formatBDT(item.price)} × ${item.qty}</p>
            </div>
            <button onclick="removeFromCart(${item.id})" class="text-xs text-rose-600 hover:underline font-medium cursor-pointer">বাদ দিন</button>
          </div>
        `;
      }).join("");

      totalEl.textContent = formatBDT(total);
    }

    function toggleCart(open) {
      document.getElementById("cart-drawer").classList.toggle("hidden", !open);
    }

    function buildOrderMessage() {
      let total = 0;
      const lines = cart.map((item, idx) => {
        total += item.price * item.qty;
        return `${idx + 1}. ${item.name} (${item.storage}, ${item.color}) - ${formatBDT(item.price)} x ${item.qty}`;
      });
      return `আসসালামু আলাইকুম Apple Play (মহিপাল প্লাজা, ফেনী),\nআমি নিচের ফোনটি অর্ডার করতে চাই:\n\n${lines.join("\n")}\n\nসর্বমোট: ${formatBDT(total)}`;
    }

    function orderViaWhatsApp() {
      if (cart.length === 0) return;
      const msg = encodeURIComponent(buildOrderMessage());
      window.open(`https://wa.me/8801351512487?text=${msg}`, "_blank");
    }

    function copyOrderText() {
      if (cart.length === 0) return;
      navigator.clipboard.writeText(buildOrderMessage()).then(() => {
        const btn = document.getElementById("copy-btn");
        btn.innerHTML = `<span>কপি হয়েছে! এখন মেসেজে পেস্ট করুন</span>`;
        setTimeout(() => {
          btn.innerHTML = `<i data-lucide="copy" class="w-4 h-4"></i><span>অর্ডার মেসেজ কপি করুন</span>`;
          lucide.createIcons();
        }, 2500);
      });
    }

    document.querySelectorAll(".cat-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".cat-btn").forEach(b => {
          b.classList.remove("bg-slate-900", "text-white");
          b.classList.add("bg-white", "text-slate-700", "border", "border-slate-200");
        });
        btn.classList.add("bg-slate-900", "text-white");
        btn.classList.remove("bg-white", "text-slate-700", "border", "border-slate-200");
        currentCategory = btn.dataset.cat;
        renderProducts();
      });
    });

    function handleSearch(val) {
      searchQuery = val;
      renderProducts();
    }

    document.getElementById("search-input-desktop").addEventListener("input", e => handleSearch(e.target.value));
    document.getElementById("search-input-mobile").addEventListener("input", e => handleSearch(e.target.value));

    document.getElementById("sort-select").addEventListener("change", e => {
      sortOrder = e.target.value;
      renderProducts();
    });

    function resetFilters() {
      currentCategory = "all";
      searchQuery = "";
      sortOrder = "default";
      document.getElementById("search-input-desktop").value = "";
      document.getElementById("search-input-mobile").value = "";
      document.getElementById("sort-select").value = "default";
      document.querySelector('.cat-btn[data-cat="all"]').click();
    }

    renderProducts();
    updateCartUI();
    lucide.createIcons();
  </script>
</body>
</html>
