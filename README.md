<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>For Akkuu • 13 December ✨</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-dark: #09060a;
      --rose-glow: rgba(225, 29, 72, 0.22);
      --amber-glow: rgba(245, 158, 11, 0.16);
    }
    body {
      background-color: var(--bg-dark);
      color: #ffe4e6;
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-image:
        radial-gradient(circle at 20% 15%, var(--rose-glow), transparent 45%),
        radial-gradient(circle at 80% 80%, var(--amber-glow), transparent 45%);
      min-height: 100vh;
      overflow-x: hidden;
    }
    .font-serif-romantic {
      font-family: 'Playfair Display', serif;
    }
    .text-rosegold {
      background: linear-gradient(135deg, #fda4af 0%, #fde68a 55%, #fb7185 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .glass-card {
      background: rgba(24, 14, 22, 0.72);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(251, 113, 133, 0.22);
      border-radius: 1.5rem;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
    }
    .glow-btn {
      background: linear-gradient(135deg, #e11d48 0%, #be123c 50%, #d97706 100%);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    .glow-btn:hover {
      transform: translateY(-1px);
      box-shadow: 0 10px 28px rgba(225, 29, 72, 0.35);
    }
    #particleCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
    }
    .candle-wrapper {
      position: relative;
      width: 120px;
      height: 150px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-end;
    }
    .flame-container {
      position: relative;
      width: 26px;
      height: 44px;
      margin-bottom: -4px;
      transition: opacity 0.5s ease, transform 0.5s ease;
    }
    .flame {
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 20px;
      height: 36px;
      background: radial-gradient(ellipse at bottom, #fffbeb 0%, #fde047 40%, #f97316 80%, transparent 100%);
      border-radius: 50% 50% 35% 35% / 65% 65% 35% 35%;
      box-shadow: 0 0 24px #fbbf24, 0 0 40px rgba(249, 115, 22, 0.65);
      animation: flicker 1.6s infinite alternate ease-in-out;
    }
    @keyframes flicker {
      0% { transform: translateX(-50%) scale(1) rotate(-1.5deg); opacity: 0.95; }
      50% { transform: translateX(-50%) scale(1.06, 0.96) rotate(1.5deg); opacity: 1; }
      100% { transform: translateX(-50%) scale(0.97, 1.04) rotate(-1deg); opacity: 0.92; }
    }
    .flame-out {
      opacity: 0 !important;
      transform: scale(0.2) translateY(-10px) !important;
      pointer-events: none;
    }
    .smoke {
      position: absolute;
      bottom: 12px;
      left: 50%;
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: rgba(248, 250, 252, 0.45);
      filter: blur(4px);
      opacity: 0;
      pointer-events: none;
    }
    @keyframes riseSmoke {
      0% { opacity: 0.7; transform: translate(-50%, 0) scale(1); }
      100% { opacity: 0; transform: translate(-35%, -55px) scale(3.2); }
    }
    .smoke.active {
      animation: riseSmoke 1.8s ease-out forwards;
    }
    .wick {
      width: 3px;
      height: 10px;
      background: #4b3632;
      border-radius: 2px;
    }
    .candle-body {
      width: 34px;
      height: 76px;
      background: linear-gradient(90deg, #f9d5e0 0%, #fff1f5 45%, #e5a9bc 100%);
      border-radius: 8px 8px 4px 4px;
      box-shadow: inset 0 -6px 14px rgba(157, 23, 77, 0.22);
      position: relative;
      overflow: hidden;
    }
    .candle-stripe {
      position: absolute;
      width: 140%;
      height: 8px;
      background: rgba(225, 29, 72, 0.18);
      transform: rotate(-18deg);
      left: -20%;
    }
    .candle-plate {
      width: 96px;
      height: 12px;
      background: linear-gradient(90deg, rgba(243, 198, 143, 0.2), rgba(243, 198, 143, 0.75), rgba(243, 198, 143, 0.2));
      border-radius: 999px;
      margin-top: 2px;
      box-shadow: 0 8px 18px rgba(0, 0, 0, 0.6);
    }
    .letter-content {
      max-height: 0;
      overflow: hidden;
      opacity: 0;
      transition: max-height 1.1s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.8s ease, margin-top 0.6s ease;
    }
    .letter-content.open {
      max-height: 1200px;
      opacity: 1;
      margin-top: 1.25rem;
    }
    .reason-card {
      transition: transform 0.3s ease, border-color 0.3s ease, background 0.3s ease;
      cursor: pointer;
    }
    .reason-card:active {
      transform: scale(0.98);
    }
    .reason-card.revealed {
      border-color: rgba(243, 198, 143, 0.5);
      background: linear-gradient(145deg, rgba(225, 29, 72, 0.14) 0%, rgba(243, 198, 143, 0.08) 100%);
    }
    .floating-heart {
      position: fixed;
      bottom: 20px;
      font-size: 1.5rem;
      pointer-events: none;
      z-index: 50;
      animation: floatHeartUp 3s ease-out forwards;
    }
    @keyframes floatHeartUp {
      0% { opacity: 1; transform: translateY(0) scale(0.7) rotate(0deg); }
      100% { opacity: 0; transform: translateY(-82vh) scale(1.4) rotate(20deg); }
    }
    .modal-backdrop {
      background: rgba(8, 4, 10, 0.82);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      transition: opacity 0.35s ease;
    }
  </style>
</head>
<body class="antialiased selection:bg-rose-500/30 selection:text-rose-200">
  <canvas id="particleCanvas"></canvas>

  <section id="lockScreen" class="relative z-10 min-h-screen flex flex-col items-center justify-center px-5 py-10 transition-opacity duration-700">
    <div id="lockCard" class="glass-card w-full max-w-md p-7 sm:p-9 text-center relative overflow-hidden">
      <div class="w-16 h-16 mx-auto mb-5 rounded-full bg-rose-500/10 border border-rose-300/30 flex items-center justify-center shadow-inner">
        <svg class="w-7 h-7 text-rose-300" fill="none" stroke="currentColor" stroke-width="1.6" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 10-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 002.25-2.25v-6.75a2.25 2.25 0 00-2.25-2.25H6.75a2.25 2.25 0 00-2.25 2.25v6.75a2.25 2.25 0 002.25 2.25z" />
        </svg>
      </div>

      <span class="inline-block text-[11px] uppercase tracking-[0.25em] text-amber-200/80 mb-2">
        13 December • Private Access
      </span>

      <h1 class="font-serif-romantic text-2xl sm:text-3xl font-bold text-rosegold mb-2">
        For Akkuu's Eyes Only ✨
      </h1>

      <p class="text-xs sm:text-sm text-rose-100/75 leading-relaxed mb-6">
        Ye koi aam link nahi hai... iske andar sirf mere dil ki baatein hain, khaas tere liye.
      </p>

      <div class="bg-white/[0.04] border border-rose-300/15 rounded-xl px-4 py-2.5 mb-5">
        <p class="text-xs text-amber-200/90 font-medium">
          Hint: Main tumhe pyaar se kya bulata hoon? <span class="text-rose-300/70">(2 words)</span>
        </p>
      </div>

      <form id="unlockForm" class="space-y-4" onsubmit="handleUnlock(event)">
        <div>
          <input
            type="text"
            id="secretInput"
            autocomplete="off"
            placeholder="Secret password likho..."
            class="w-full px-4 py-3.5 rounded-xl bg-black/40 border border-rose-300/25 text-center text-rose-100 placeholder-rose-200/35 text-sm focus:outline-none focus:border-rose-400 transition"
          />
        </div>

        <p id="errorMsg" class="text-xs text-rose-300 min-h-[18px] transition-opacity duration-300 opacity-0"></p>

        <button
          type="submit"
          class="glow-btn w-full py-3.5 rounded-xl font-medium text-sm text-white tracking-wide shadow-lg cursor-pointer"
        >
          Unlock My Surprise ❤️
        </button>
      </form>
    </div>
  </section>

  <main id="mainExperience" class="hidden relative z-10 max-w-lg mx-auto px-4 sm:px-6 pt-10 pb-20 space-y-10">
    <header class="text-center pt-2">
      <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-rose-500/10 border border-rose-300/25 text-amber-200 text-xs tracking-[0.2em] uppercase mb-5">
        <span>🎂 13 DECEMBER • SPECIAL DAY ✨</span>
      </div>

      <h1 class="font-serif-romantic text-4xl sm:text-5xl font-bold text-rosegold leading-tight mb-4">
        Happy Birthday,<br />Akkuu ❤️
      </h1>

      <p class="font-serif-romantic italic text-lg sm:text-xl text-rose-100/90 max-w-sm mx-auto leading-relaxed">
        "Mere paas bas tu hai, aur tere paas bas main..."
      </p>
    </header>

    <section class="glass-card p-6 sm:p-8 text-center">
      <p class="text-xs uppercase tracking-[0.22em] text-amber-200/80 mb-2">
        Midnight Ritual
      </p>
      <h2 class="font-serif-romantic text-2xl text-rose-100 mb-2">
        Aankhein Band Karo &amp; Wish Maango
      </h2>
      <p class="text-xs sm:text-sm text-rose-100/70 mb-5">
        Apni sabse pyaari wish dil mein socho, phir neeche button daba kar candle bujhao ✨
      </p>

      <div class="candle-wrapper my-4">
        <div id="flameBox" class="flame-container">
          <div class="flame"></div>
        </div>
        <div id="smokePuff" class="smoke"></div>
        <div class="wick"></div>
        <div class="candle-body">
          <div class="candle-stripe" style="top: 16px;"></div>
          <div class="candle-stripe" style="top: 38px;"></div>
          <div class="candle-stripe" style="top: 60px;"></div>
        </div>
        <div class="candle-plate"></div>
      </div>

      <button
        id="blowCandleBtn"
        onclick="blowCandle()"
        class="mt-4 px-6 py-3 rounded-xl bg-gradient-to-r from-rose-600/80 to-amber-600/80 hover:from-rose-600 hover:to-amber-600 border border-rose-200/25 text-white text-xs sm:text-sm font-medium tracking-wide transition shadow-md cursor-pointer"
      >
        Blow the Candle &amp; Make a Wish ✨
      </button>

      <div id="wishResult" class="hidden mt-5 p-4 rounded-xl bg-rose-950/50 border border-amber-300/25">
        <p class="font-serif-romantic italic text-base text-amber-200 mb-1">
          "Teri har ek dua qubool ho, Akkuu..."
        </p>
        <p class="text-xs text-rose-100/80 leading-relaxed">
          13 December ka ye din teri zindagi mein itni khushiyan laaye ki teri muskurahat kabhi kam na ho. Happy Birthday meri jyan! ❤️
        </p>
      </div>
    </section>

    <section class="glass-card p-6 sm:p-8">
      <div class="flex items-center justify-between gap-3">
        <div>
          <span class="text-[11px] uppercase tracking-[0.22em] text-rose-300/80 block mb-1">
            13 December • Personal Letter
          </span>
          <h2 class="font-serif-romantic text-2xl text-rosegold font-semibold">
            Dil Se Sirf Tere Liye... 💌
          </h2>
        </div>

        <button
          id="toggleLetterBtn"
          onclick="toggleLetter()"
          class="px-4 py-2 rounded-full bg-rose-500/20 border border-rose-300/30 text-xs text-rose-100 font-medium hover:bg-rose-500/30 transition cursor-pointer shrink-0"
        >
          Tap to Open
        </button>
      </div>

      <p id="letterHint" class="text-xs text-rose-100/60 mt-2">
        Is khat ko kholne ke liye "Tap to Open" par click karo...
      </p>

      <div id="letterBody" class="letter-content text-sm text-rose-100/90 leading-relaxed space-y-4 border-t border-rose-300/15 pt-4">
        <p>
          Meri pyaari <strong class="text-amber-200 font-medium">Akkuu</strong>,
        </p>
        <p>
          Aaj <strong class="text-rose-300">13 December</strong> hai — mere liye saal ka sabse khaas din, kyunki aaj ke din tu is duniya mein aayi thi. Shayad aaj haalat aise hain ki main tere paas koi bada gift ya parcel nahi bhej paaya, aur is baat ka mujhe thoda bura bhi lagta hai...
        </p>
        <p>
          Par sach kahoon Akkuu, koi bhi gift teri ahmiyat ke barabar ho hi nahi sakta.
        </p>
        <div class="p-4 rounded-xl bg-white/[0.04] border-l-2 border-amber-300/70 italic font-serif-romantic text-base text-amber-100">
          "Duniya mein kisi ke paas kuch bhi ho, mere paas bas tu hai aur tere paas bas main — aur mere liye yahi sabse badi daulat hai."
        </div>
        <p>
          Chahe waqt kaisa bhi ho, chahe dooriyan hon ya koi bhi dikkat, mera dil aur mera saath hamesha sirf tere paas hai. Tu bas hamesha khush rehna, muskurate rehna, aur kabhi khud ko akela mat samajhna.
        </p>
        <p class="font-serif-romantic italic text-base text-rose-300 pt-1">
          Happy Birthday, meri jyan (13 Dec). Hamesha tera ❤️
        </p>
      </div>
    </section>

    <section class="space-y-4">
      <div class="text-center mb-2">
        <span class="text-[11px] uppercase tracking-[0.22em] text-amber-200/80">
          Tap Each Card
        </span>
        <h2 class="font-serif-romantic text-2xl sm:text-3xl text-rosegold">
          Kyun Tu Sabse Khaas Hai ✨
        </h2>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
        <div onclick="revealCard(this)" class="reason-card glass-card p-5">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs uppercase tracking-wider text-amber-200/80">01 • Teri Muskurahat</span>
            <span class="card-status text-xs text-rose-300">Tap</span>
          </div>
          <p class="card-secret hidden text-xs sm:text-sm text-rose-100/90 leading-relaxed">
            Jab tu hasti hai na, saari thakaan aur tension ek pal mein gayab ho jaati hai.
          </p>
        </div>

        <div onclick="revealCard(this)" class="reason-card glass-card p-5">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs uppercase tracking-wider text-amber-200/80">02 • Tera Dil</span>
            <span class="card-status text-xs text-rose-300">Tap</span>
          </div>
          <p class="card-secret hidden text-xs sm:text-sm text-rose-100/90 leading-relaxed">
            Itna saaf aur pyaara dil kam hi milta hai, aur mujhe khushi hai ki wo mere liye dhadakta hai.
          </p>
        </div>

        <div onclick="revealCard(this)" class="reason-card glass-card p-5">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs uppercase tracking-wider text-amber-200/80">03 • Humari Baatein</span>
            <span class="card-status text-xs text-rose-300">Tap</span>
          </div>
          <p class="card-secret hidden text-xs sm:text-sm text-rose-100/90 leading-relaxed">
            Chhoti-chhoti baaton se lekar lambe khwabon tak, tere saath har waqt apna lagta hai.
          </p>
        </div>

        <div onclick="revealCard(this)" class="reason-card glass-card p-5">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs uppercase tracking-wider text-amber-200/80">04 • Mera Sukoon</span>
            <span class="card-status text-xs text-rose-300">Tap</span>
          </div>
          <p class="card-secret hidden text-xs sm:text-sm text-rose-100/90 leading-relaxed">
            Shorsharabe bhari duniya mein tu meri sabse shant aur mehfooz jagah hai.
          </p>
        </div>
      </div>
    </section>

    <section class="glass-card p-6 sm:p-8 text-center">
      <span class="inline-block text-[11px] uppercase tracking-[0.22em] text-amber-200/80 mb-2">
        13 December • Final Surprise
      </span>
      <h3 class="font-serif-romantic text-2xl text-rose-100 mb-2">
        Ek Pyaari Si Jhappi &amp; Ek Vaada
      </h3>
      <p class="text-xs sm:text-sm text-rose-100/70 mb-5">
        Agar abhi paas hota toh sabse pehle tujhe gale lagata...
      </p>

      <div class="flex flex-col sm:flex-row items-center justify-center gap-3">
        <button
          onclick="sendVirtualHug()"
          class="glow-btn w-full sm:w-auto px-6 py-3.5 rounded-full text-white text-sm font-medium tracking-wide shadow-xl cursor-pointer"
        >
          Tap to Feel My Hug 🤗❤️
        </button>

        <button
          onclick="openPromiseModal()"
          class="w-full sm:w-auto px-6 py-3.5 rounded-full bg-white/[0.06] hover:bg-white/[0.12] border border-amber-300/35 text-amber-200 text-sm font-medium tracking-wide transition cursor-pointer"
        >
          13 Dec Final Promise 💍✨
        </button>
      </div>

      <div id="hugMessage" class="hidden mt-5 pt-4 border-t border-rose-300/15">
        <p class="font-serif-romantic italic text-lg text-amber-200">
          "Always yours, no matter what. Happy Birthday once again, meri jyan." ❤️
        </p>
      </div>
    </section>

    <footer class="text-center text-[11px] text-rose-200/40 tracking-widest uppercase pt-2">
      Crafted With Love • 13 December • Akkuu
    </footer>
  </main>

  <div id="promiseModal" class="modal-backdrop hidden fixed inset-0 z-50 flex items-center justify-center px-5">
    <div class="glass-card w-full max-w-md p-7 sm:p-8 text-center relative border border-amber-300/35">
      <div class="w-14 h-14 mx-auto mb-4 rounded-full bg-amber-400/10 border border-amber-300/30 flex items-center justify-center">
        <span class="text-2xl">💍</span>
      </div>

      <span class="inline-block text-[11px] uppercase tracking-[0.24em] text-amber-200/85 mb-2">
        13 December • Forever Promise
      </span>

      <h3 class="font-serif-romantic text-2xl sm:text-3xl font-bold text-rosegold mb-3">
        Mera Vaada Tujhse, Akkuu
      </h3>

      <p class="text-xs sm:text-sm text-rose-100/85 leading-relaxed mb-4">
        Aaj <strong class="text-amber-200">13 December</strong> ko main tujhse ek dil se vaada karta hoon — chahe zindagi mein kitne bhi utaar-chadhav aayein, mera haath aur mera saath kabhi tere liye kam nahi hoga.
      </p>

      <div class="p-3.5 rounded-xl bg-white/[0.04] border border-rose-300/20 italic font-serif-romantic text-sm sm:text-base text-rose-200 mb-6">
        "Mere paas bas tu hai, aur tere paas bas main — aaj bhi, kal bhi, aur hamesha." ❤️
      </div>

      <button
        onclick="closePromiseModal()"
        class="glow-btn w-full py-3 rounded-xl text-white text-sm font-medium tracking-wide cursor-pointer"
      >
        Hamesha Tere Saath ❤️
      </button>
    </div>
  </div>

  <script>
    const SECRET_PASSWORD = "meri jyan";

    function handleUnlock(event) {
      event.preventDefault();
      const inputEl = document.getElementById("secretInput");
      const errorEl = document.getElementById("errorMsg");
      const lockScreen = document.getElementById("lockScreen");
      const mainExperience = document.getElementById("mainExperience");

      const typed = inputEl.value.trim().toLowerCase().replace(/\s+/g, " ");

      if (typed === SECRET_PASSWORD) {
        errorEl.textContent = "";
        errorEl.classList.add("opacity-0");
        lockScreen.classList.add("opacity-0");

        setTimeout(() => {
          lockScreen.classList.add("hidden");
          mainExperience.classList.remove("hidden");
          window.scrollTo({ top: 0, behavior: "smooth" });
        }, 500);
      } else {
        errorEl.textContent = "Hmm... hint dekho aur dobara try karo ❤️";
        errorEl.classList.remove("opacity-0");
      }
    }

    function blowCandle() {
      const flameBox = document.getElementById("flameBox");
      const smokePuff = document.getElementById("smokePuff");
      const wishResult = document.getElementById("wishResult");
      const blowBtn = document.getElementById("blowCandleBtn");

      flameBox.classList.add("flame-out");
      smokePuff.classList.remove("active");
      void smokePuff.offsetWidth;
      smokePuff.classList.add("active");

      setTimeout(() => {
        wishResult.classList.remove("hidden");
        blowBtn.textContent = "Wish Sent to the Stars ✨";
      }, 450);
    }

    function toggleLetter() {
      const letterBody = document.getElementById("letterBody");
      const toggleBtn = document.getElementById("toggleLetterBtn");
      const letterHint = document.getElementById("letterHint");

      const isOpen = letterBody.classList.toggle("open");
      toggleBtn.textContent = isOpen ? "Close Letter" : "Tap to Open";
      if (isOpen && letterHint) {
        letterHint.classList.add("hidden");
      }
    }

    function revealCard(cardEl) {
      const secretText = cardEl.querySelector(".card-secret");
      const statusEl = cardEl.querySelector(".card-status");

      if (secretText && secretText.classList.contains("hidden")) {
        secretText.classList.remove("hidden");
        cardEl.classList.add("revealed");
        if (statusEl) statusEl.textContent = "✨";
      }
    }

    function sendVirtualHug() {
      const hugMsg = document.getElementById("hugMessage");
      hugMsg.classList.remove("hidden");

      const emojis = ["❤️", "🤗", "✨", "💖", "🌹"];
      for (let i = 0; i < 14; i++) {
        setTimeout(() => {
          const heart = document.createElement("span");
          heart.className = "floating-heart";
          heart.textContent = emojis[i % emojis.length];
          heart.style.left = Math.random() * 88 + 6 + "%";
          document.body.appendChild(heart);
          setTimeout(() => heart.remove(), 3000);
        }, i * 110);
      }
    }

    function openPromiseModal() {
      document.getElementById("promiseModal").classList.remove("hidden");
    }

    function closePromiseModal() {
      document.getElementById("promiseModal").classList.add("hidden");
    }

    (function initParticles() {
      const canvas = document.getElementById("particleCanvas");
      if (!canvas) return;
      const ctx = canvas.getContext("2d");
      let width = (canvas.width = window.innerWidth);
      let height = (canvas.height = window.innerHeight);

      window.addEventListener("resize", () => {
        width = canvas.width = window.innerWidth;
        height = canvas.height = window.innerHeight;
      });

      const particles = Array.from({ length: 36 }, () => ({
        x: Math.random() * width,
        y: Math.random() * height,
        r: Math.random() * 2.2 + 0.6,
        dx: (Math.random() - 0.5) * 0.35,
        dy: -Math.random() * 0.45 - 0.15,
        alpha: Math.random() * 0.55 + 0.15,
      }));

      function draw() {
        ctx.clearRect(0, 0, width, height);
        for (const p of particles) {
          p.x += p.dx;
          p.y += p.dy;
          if (p.y < -10) p.y = height + 10;
          if (p.x < -10) p.x = width + 10;
          if (p.x > width + 10) p.x = -10;

          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(253, 186, 116, ${p.alpha})`;
          ctx.fill();
        }
        requestAnimationFrame(draw);
      }
      draw();
    })();
  </script>
</body>
</html>
