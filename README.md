<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday Princess!</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Montserrat:wght@300;400;600;800&family=Playfair+Display:ital,wght@0,600;0,800;1,400&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Montserrat', sans-serif; background-color: #080311; overflow: hidden; user-select: none; -webkit-user-select: none; }
    .font-cursive { font-family: 'Dancing Script', cursive; }
    .font-serif-elegant { font-family: 'Playfair Display', serif; }
    .bg-gradient-magical { background: radial-gradient(circle at center, #26072c 0%, #080311 100%); }
    @keyframes spin-slow { 0% { transform: translate(-50%, -50%) rotate(0deg); } 100% { transform: translate(-50%, -50%) rotate(360deg); } }
    .spin-ring-1 { animation: spin-slow 20s linear infinite; }
    .spin-ring-2 { animation: spin-slow 35s linear infinite reverse; }
    @keyframes float-gentle { 0%, 100% { transform: translateY(0px) rotate(0deg); } 50% { transform: translateY(-18px) rotate(3deg); } }
    .animate-float { animation: float-gentle 6s ease-in-out infinite; }
    @keyframes shimmer { 100% { left: 125%; } }
    .btn-shimmer::after { content: ''; position: absolute; top: 0; left: -75%; width: 50%; height: 100%; background: linear-gradient(to right, rgba(255,255,255,0) 0%, rgba(255,255,255,0.4) 100%); transform: skewX(-30deg); transition: 0.8s; }
    .btn-shimmer:hover::after { animation: shimmer 1.5s forwards; }
    .sparkle-dot { position: absolute; pointer-events: none; background: radial-gradient(circle, rgba(255,192,203,1) 0%, rgba(255,255,255,0) 70%); border-radius: 50%; animation: sparkle-glow-anim 2.5s ease-out infinite; }
    @keyframes sparkle-glow-anim { 0% { transform: scale(0) rotate(0deg); opacity: 0; } 50% { opacity: 0.9; } 100% { transform: scale(1.2) rotate(180deg); opacity: 0; } }
    @keyframes flame-flicker { 0%, 100% { transform: scale(1) rotate(-2deg); filter: drop-shadow(0 0 6px #f59e0b); } 50% { transform: scale(1.15) rotate(3deg); filter: drop-shadow(0 0 12px #f59e0b); } }
    .candle-flame { animation: flame-flicker 0.6s ease-in-out infinite; transform-origin: bottom center; }
    @keyframes fall { 0% { transform: translateY(-5vh) rotate(0deg); opacity: 1; } 100% { transform: translateY(105vh) rotate(360deg); opacity: 0; } }
    .confetti { position: absolute; pointer-events: none; animation: fall 5.5s linear forwards; }
    @keyframes dance-bounce { 0%, 100% { transform: translateY(0) scale(1) rotate(0deg); } 50% { transform: translateY(-20px) scale(0.95, 1.05) rotate(5deg); } }
    .char-dance-1 { animation: dance-bounce 1.2s ease-in-out infinite; }
    .char-dance-2 { animation: dance-bounce 1.5s ease-in-out infinite; animation-delay: 0.3s; }
    @keyframes jesus-breath { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.02); } }
    .jesus-avatar { animation: jesus-breath 4s ease-in-out infinite; }
    @keyframes mouth-speak { 0%, 100% { transform: scaleY(0.1); } 50% { transform: scaleY(1.3); } }
    .mouth-speaking { animation: mouth-speak 0.18s ease-in-out infinite; }
    @keyframes crt-off { 0% { transform: scaleY(1) scaleX(1); filter: brightness(1); } 40% { transform: scaleY(0.01) scaleX(1); filter: brightness(3); } 70% { transform: scaleY(0.01) scaleX(0.01); filter: brightness(10); background: #fff; } 100% { transform: scaleY(0) scaleX(0); filter: brightness(0); background: #000; } }
    .shutdown-active { animation: crt-off 1.2s cubic-bezier(0.19, 1, 0.22, 1) forwards; }
  </style>
</head>
<body class="bg-gradient-magical h-screen w-screen flex flex-col items-center justify-center relative overflow-hidden text-white">
  <div class="absolute top-1/2 left-1/2 w-[600px] h-[600px] border border-pink-500/10 rounded-full spin-ring-1 pointer-events-none -z-10"></div>
  <div class="absolute top-1/2 left-1/2 w-[450px] h-[450px] border border-dashed border-purple-500/10 rounded-full spin-ring-2 pointer-events-none -z-10"></div>
  <div class="absolute top-1/2 left-1/2 w-[300px] h-[300px] border border-yellow-500/5 rounded-full spin-ring-1 pointer-events-none -z-10"></div>
  <button id="musicControlBtn" class="absolute top-5 right-5 z-50 bg-white/5 hover:bg-white/15 backdrop-blur-md border border-white/10 p-3.5 rounded-full transition-all duration-300 shadow-[0_4px_20px_rgba(236,72,153,0.15)] flex items-center justify-center">
    <svg id="musicSvg" class="w-6 h-6 text-pink-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
    </svg>
  </button>
  <div id="ambientSparkles" class="absolute inset-0 pointer-events-none z-10"></div>

  <div id="phase1" class="absolute inset-0 flex flex-col items-center justify-center px-6 text-center transition-all duration-1000 ease-in-out z-20">
    <div class="absolute w-[350px] h-[350px] bg-pink-500/15 rounded-full blur-[110px] -z-10"></div>
    <div class="space-y-6 relative">
      <div class="absolute -left-28 -top-12 w-20 h-20 char-dance-1 hidden md:block">
        <svg viewBox="0 0 100 100" class="w-full h-full filter drop-shadow-md">
          <circle cx="50" cy="60" r="30" fill="#f472b6" />
          <polygon points="50,10 35,40 65,40" fill="#fbbf24" />
          <circle cx="50" cy="10" r="5" fill="#f43f5e" />
          <circle cx="42" cy="55" r="5" fill="#fff" /><circle cx="42" cy="55" r="2" fill="#000" />
          <circle cx="58" cy="55" r="5" fill="#fff" /><circle cx="58" cy="55" r="2" fill="#000" />
          <path d="M43,72 Q50,78 57,72" fill="none" stroke="#fff" stroke-width="3" stroke-linecap="round" />
        </svg>
      </div>
      <div class="absolute -right-28 -top-12 w-20 h-20 char-dance-2 hidden md:block">
        <svg viewBox="0 0 100 100" class="w-full h-full filter drop-shadow-md">
          <ellipse cx="50" cy="65" rx="35" ry="25" fill="#c084fc" />
          <polygon points="50,15 40,45 60,45" fill="#60a5fa" />
          <circle cx="50" cy="15" r="4" fill="#a855f7" />
          <circle cx="40" cy="60" r="6" fill="#fff" /><circle cx="40" cy="60" r="3" fill="#000" />
          <circle cx="60" cy="60" r="6" fill="#fff" /><circle cx="60" cy="60" r="3" fill="#000" />
          <path d="M45,75 Q50,68 55,75" fill="none" stroke="#fff" stroke-width="3" stroke-linecap="round" />
        </svg>
      </div>
      <p class="text-pink-300 tracking-[0.35em] text-xs font-bold uppercase animate-pulse">A Special Day For Someone Beautiful</p>
      <h1 class="text-6xl md:text-8xl font-cursive text-transparent bg-clip-text bg-gradient-to-r from-pink-300 via-rose-300 to-amber-200 drop-shadow-[0_4px_15px_rgba(244,63,94,0.3)]">Welcome Birthday Girl</h1>
      <p class="text-slate-400 font-light text-sm md:text-base max-w-sm mx-auto tracking-wider">Let the magic unfold around you.</p>
    </div>
    <div id="p1ButtonWrapper" class="mt-16 opacity-0 translate-y-12 transition-all duration-[1200ms] ease-out">
      <button id="nextBtn" class="btn-shimmer relative overflow-hidden px-10 py-4 bg-gradient-to-r from-rose-400 via-pink-500 to-purple-600 rounded-full font-semibold text-lg tracking-wide shadow-[0_0_25px_rgba(244,63,94,0.4)] border border-white/20 transition-transform duration-300 hover:scale-105 active:scale-95 flex items-center space-x-3 font-cursive text-2xl">
        <span>Please press next to continue</span>
        <svg class="w-6 h-6 animate-pulse" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/></svg>
      </button>
    </div>
  </div>

  <div id="phase2" class="absolute inset-0 hidden flex-col items-center justify-center z-20 pointer-events-none">
    <canvas id="fireworksCanvas" class="absolute inset-0 w-full h-full"></canvas>
    <div id="p2Text" class="z-30 text-center px-4 transform transition-all duration-1000 ease-out scale-90 opacity-0">
      <h2 class="text-5xl md:text-7xl font-serif-elegant font-extrabold text-transparent bg-clip-text bg-gradient-to-b from-yellow-100 via-yellow-200 to-amber-400 tracking-widest uppercase mb-4 drop-shadow-[0_4px_20px_rgba(245,158,11,0.5)]">Happy Birthday</h2>
      <p class="text-5xl md:text-7xl font-cursive text-pink-300 drop-shadow-[0_2px_10px_rgba(0,0,0,0.6)]">to you</p>
    </div>
    <div id="tapScreenPrompt" class="absolute bottom-16 z-30 opacity-0 transition-opacity duration-1000 text-center pointer-events-auto cursor-pointer">
      <div class="px-8 py-3.5 rounded-full bg-white/5 border border-white/10 backdrop-blur-md shadow-[0_4px_25px_rgba(0,0,0,0.4)] animate-bounce">
        <span class="text-rose-200 tracking-[0.25em] text-xs font-semibold uppercase">Tap Screen to Continue</span>
      </div>
    </div>
  </div>

  <div id="phase3" class="absolute inset-0 hidden flex-col items-center justify-center px-6 text-center z-20">
    <div class="absolute w-[450px] h-[450px] bg-pink-500/10 rounded-full blur-[140px] -z-10"></div>
    <div class="max-w-md w-full flex flex-col items-center relative">
      <div class="absolute -left-12 -top-12 text-6xl animate-float" style="animation-delay: 0.4s;">🎈</div>
      <div class="absolute -right-14 -top-6 text-6xl animate-float" style="animation-delay: 1s;">🎈</div>
      <div class="absolute -left-8 bottom-12 text-5xl animate-float" style="animation-delay: 1.8s;">🥳</div>
      <div class="absolute -right-8 bottom-16 text-5xl animate-float" style="animation-delay: 0.6s;">🎁</div>
      <div class="w-20 h-20 mb-3 animate-bounce relative z-10">
        <svg viewBox="0 0 100 100" class="w-full h-full drop-shadow-xl">
          <polygon points="50,10 15,85 85,85" fill="#f472b6" />
          <path d="M15,85 Q50,95 85,85" fill="#db2777" />
          <circle cx="50" cy="10" r="10" fill="#fbbf24" class="animate-pulse" />
          <circle cx="35" cy="55" r="4.5" fill="#38bdf8" />
          <circle cx="50" cy="65" r="5" fill="#34d399" />
          <circle cx="65" cy="55" r="4.5" fill="#a78bfa" />
        </svg>
      </div>
      <h3 class="text-3xl md:text-4xl font-serif-elegant mb-1 text-rose-100">Make a Wish!</h3>
      <p id="cakePrompt" class="text-xs text-pink-300 tracking-widest uppercase font-semibold mb-12">Tap candles to blow them out</p>
      <div class="relative w-72 h-64 flex flex-col justify-end items-center">
        <div class="flex justify-around w-48 px-2 absolute bottom-[130px] z-30">
          <div class="candle-item cursor-pointer flex flex-col items-center group" onclick="extinguishCandle(this)">
            <div class="candle-flame w-3.5 h-6 bg-gradient-to-t from-amber-500 via-orange-400 to-yellow-100 rounded-full"></div>
            <div class="w-3 h-14 bg-sky-300 rounded-t shadow-sm transition-transform duration-300" style="background: repeating-linear-gradient(45deg, #7dd3fc, #7dd3fc 4px, #0284c7 4px, #0284c7 8px)"></div>
          </div>
          <div class="candle-item cursor-pointer flex flex-col items-center group" onclick="extinguishCandle(this)">
            <div class="candle-flame w-3.5 h-6 bg-gradient-to-t from-amber-500 via-orange-400 to-yellow-100 rounded-full"></div>
            <div class="w-3 h-14 bg-pink-300 rounded-t shadow-sm transition-transform duration-300" style="background: repeating-linear-gradient(45deg, #fbcfe8, #fbcfe8 4px, #db2777 4px, #db2777 8px)"></div>
          </div>
          <div class="candle-item cursor-pointer flex flex-col items-center group" onclick="extinguishCandle(this)">
            <div class="candle-flame w-3.5 h-6 bg-gradient-to-t from-amber-500 via-orange-400 to-yellow-100 rounded-full"></div>
            <div class="w-3 h-14 bg-yellow-200 rounded-t shadow-sm transition-transform duration-300" style="background: repeating-linear-gradient(45deg, #fef08a, #fef08a 4px, #d97706 4px, #d97706 8px)"></div>
          </div>
        </div>
        <div class="w-52 h-16 bg-pink-200 rounded-t-[35px] rounded-b-[15px] relative z-20 shadow-md">
          <div class="absolute -bottom-2 left-0 right-0 flex justify-between px-1.5">
            <div class="w-5 h-5 bg-pink-200 rounded-full"></div><div class="w-6 h-7 bg-pink-200 rounded-full -mt-1.5"></div><div class="w-5 h-6 bg-pink-200 rounded-full"></div><div class="w-7 h-8 bg-pink-200 rounded-full -mt-2"></div><div class="w-6 h-5 bg-pink-200 rounded-full"></div><div class="w-5 h-7 bg-pink-200 rounded-full"></div><div class="w-5 h-5 bg-pink-200 rounded-full"></div>
          </div>
          <div class="absolute top-2 left-6 right-6 flex justify-around">
            <span class="text-xs animate-bounce" style="animation-delay: 0.1s;">🍓</span><span class="text-xs animate-bounce" style="animation-delay: 0.4s;">🍓</span><span class="text-xs animate-bounce" style="animation-delay: 0.2s;">🍓</span>
          </div>
        </div>
        <div class="w-60 h-20 bg-rose-400 rounded-t-[25px] rounded-b-[12px] relative z-10 shadow-xl -mt-3.5 border-t-4 border-pink-300">
          <div class="absolute bottom-0 left-0 right-0 h-4 bg-purple-500/20 rounded-b-[12px]"></div>
          <div class="absolute top-4 left-8 right-8 flex justify-between">
            <div class="w-3.5 h-3.5 bg-white/70 rounded-full animate-pulse"></div><div class="w-3.5 h-3.5 bg-white/70 rounded-full animate-pulse"></div><div class="w-3.5 h-3.5 bg-white/70 rounded-full animate-pulse"></div><div class="w-3.5 h-3.5 bg-white/70 rounded-full animate-pulse"></div>
          </div>
        </div>
        <div class="w-72 h-5.5 bg-slate-50 rounded-full shadow-2xl relative z-0 -mt-1 border-b border-slate-300"></div>
      </div>
    </div>
    <div id="p3ButtonWrapper" class="mt-14 opacity-0 translate-y-12 transition-all duration-[1200ms] ease-out">
      <button id="tapForMoreBtn" class="btn-shimmer relative overflow-hidden px-10 py-4 bg-gradient-to-r from-purple-500 via-purple-600 to-indigo-600 rounded-full font-semibold text-lg tracking-widest shadow-[0_6px_25px_rgba(124,58,237,0.35)] border border-white/10 transition-all duration-300 hover:scale-105 active:scale-95 uppercase text-xs">Tap for more</button>
    </div>
  </div>

  <div id="phase4" class="absolute inset-0 hidden flex-col items-center justify-between py-12 px-6 text-center z-20">
    <div id="countdownStatus" class="text-xs text-rose-300 font-bold uppercase tracking-[0.2em] opacity-0 transition-opacity duration-500">System shutting down automatically in <span id="timerSec" class="text-amber-400 font-black">15</span>s...</div>
    <div class="max-w-md w-full flex flex-col items-center space-y-6">
      <div class="w-40 h-40 relative jesus-avatar">
        <div class="absolute -top-3 left-1/2 -translate-x-1/2 w-28 h-5 bg-gradient-to-r from-amber-200 to-yellow-400 rounded-full opacity-60 blur-[4px] animate-pulse"></div>
        <div class="absolute -top-4 left-1/2 -translate-x-1/2 w-24 h-4 border-2 border-amber-300/40 rounded-full"></div>
        <svg viewBox="0 0 100 100" class="w-full h-full filter drop-shadow-xl">
          <path d="M25,50 C20,70 15,90 28,95 C35,92 38,70 38,70" fill="#5c4033" />
          <path d="M75,50 C80,70 85,90 72,95 C65,92 62,70 62,70" fill="#5c4033" />
          <circle cx="50" cy="50" r="22" fill="#fedcba" />
          <ellipse cx="44" cy="46" rx="2.5" ry="3.5" fill="#000" id="jesusEyeL" />
          <ellipse cx="56" cy="46" rx="2.5" ry="3.5" fill="#000" id="jesusEyeR" />
          <circle cx="39" cy="54" r="3" fill="#f43f5e" opacity="0.4" />
          <circle cx="61" cy="54" r="3" fill="#f43f5e" opacity="0.4" />
          <path d="M38,55 C38,75 62,75 62,55 C62,75 38,75 38,55 Z" fill="#4a3329" opacity="0.9"/>
          <path d="M42,53 Q50,58 58,53" fill="none" stroke="#4a3329" stroke-width="4.5" stroke-linecap="round" />
          <ellipse cx="50" cy="61" rx="4" ry="2" fill="#701a08" id="jesusMouth" />
          <path d="M28,45 C35,28 50,30 50,38 C50,30 65,28 72,45 C75,55 70,75 70,75 L30,75 C30,75 25,55 28,45 Z" fill="#5c4033" />
          <path d="M50,38 Q50,48 40,48" fill="none" stroke="#4a3329" stroke-width="2" /><path d="M50,38 Q50,48 60,48" fill="none" stroke="#4a3329" stroke-width="2" />
          <path d="M36,72 L64,72 L60,95 L40,95 Z" fill="#fff" />
          <path d="M40,72 L50,85 L60,72" fill="none" stroke="#f43f5e" stroke-width="3.5" />
        </svg>
      </div>
      <div id="blessingCard" class="p-8 rounded-[30px] bg-white/[0.04] border border-amber-300/20 backdrop-blur-xl relative shadow-[0_15px_45px_rgba(0,0,0,0.4)] space-y-5 transform scale-90 opacity-0 transition-all duration-[1200ms] ease-out">
        <div class="absolute top-4 left-4 w-6 h-6 border-t-2 border-l-2 border-amber-300/40"></div><div class="absolute top-4 right-4 w-6 h-6 border-t-2 border-r-2 border-amber-300/40"></div><div class="absolute bottom-4 left-4 w-6 h-6 border-b-2 border-l-2 border-amber-300/40"></div><div class="absolute bottom-4 right-4 w-6 h-6 border-b-2 border-r-2 border-amber-300/40"></div>
        <div class="text-amber-300 text-3xl font-cursive tracking-wide">A Blessing from Jesus</div>
        <p class="text-lg md:text-xl font-light italic text-slate-100 leading-relaxed font-serif-elegant">"May He give you the desire of your heart and make all your plans succeed."</p>
        <div class="text-[10px] tracking-[0.3em] text-amber-300/80 uppercase font-bold">Psalm 20:4</div>
      </div>
    </div>
    <div class="w-full flex flex-col items-center space-y-4">
      <h4 class="text-3xl font-cursive text-transparent bg-clip-text bg-gradient-to-r from-pink-300 to-rose-200">Thanks for celebrating with us!</h4>
      <p class="text-[9px] tracking-[0.4em] uppercase text-slate-500 font-bold">sponsored by fearless</p>
    </div>
  </div>

  <div id="shutdownCRT" class="absolute inset-0 pointer-events-none z-50 bg-transparent flex items-center justify-center">
    <div id="shutdownCenterBeam" class="w-full h-0 bg-white opacity-0 transition-all duration-300"></div>
  </div>
  <div id="powerOffScreen" class="absolute inset-0 bg-black z-50 pointer-events-none opacity-0 transition-opacity duration-500 flex flex-col items-center justify-center">
    <span class="text-xs text-neutral-800 tracking-widest font-mono uppercase">System Offline</span>
  </div>

  <script>
    let activePhase = 1, runSparkles = true, audioCtx = null, musicOn = false, melodyTimerId = null;
    const p1ButtonWrapper = document.getElementById('p1ButtonWrapper'), nextBtn = document.getElementById('nextBtn');
    const phase1 = document.getElementById('phase1'), phase2 = document.getElementById('phase2'), phase3 = document.getElementById('phase3'), phase4 = document.getElementById('phase4');
    const fireworksCanvas = document.getElementById('fireworksCanvas'), p2Text = document.getElementById('p2Text'), tapScreenPrompt = document.getElementById('tapScreenPrompt');
    const p3ButtonWrapper = document.getElementById('p3ButtonWrapper'), tapForMoreBtn = document.getElementById('tapForMoreBtn'), blessingCard = document.getElementById('blessingCard');
    const musicControlBtn = document.getElementById('musicControlBtn'), musicSvg = document.getElementById('musicSvg');
    const jesusMouth = document.getElementById('jesusMouth'), jesusEyeL = document.getElementById('jesusEyeL'), jesusEyeR = document.getElementById('jesusEyeR');

    const birthdayMelody = [
      { key: "G4", dur: 0.5 }, { key: "G4", dur: 0.5 }, { key: "A4", dur: 1 }, { key: "G4", dur: 1 }, { key: "C5", dur: 1 }, { key: "B4", dur: 2 },
      { key: "G4", dur: 0.5 }, { key: "G4", dur: 0.5 }, { key: "A4", dur: 1 }, { key: "G4", dur: 1 }, { key: "D5", dur: 1 }, { key: "C5", dur: 2 },
      { key: "G4", dur: 0.5 }, { key: "G4", dur: 0.5 }, { key: "G5", dur: 1 }, { key: "E5", dur: 1 }, { key: "C5", dur: 1 }, { key: "B4", dur: 1 }, { key: "A4", dur: 2 },
      { key: "F5", dur: 0.5 }, { key: "F5", dur: 0.5 }, { key: "E5", dur: 1 }, { key: "C5", dur: 1 }, { key: "D5", dur: 1 }, { key: "C5", dur: 3 }
    ];
    const noteFrequencyMap = { "G4": 392.00, "A4": 440.00, "B4": 493.88, "C5": 523.25, "D5": 587.33, "E5": 659.25, "F5": 698.46, "G5": 783.99 };

    function startAudioEngine() { if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)(); }
    function playBellTone(freq, scheduleTime, dur) {
      if (!audioCtx) return;
      const oscPrimary = audioCtx.createOscillator(), oscOverTone = audioCtx.createOscillator(), ampPrimary = audioCtx.createGain(), ampOverTone = audioCtx.createGain();
      oscPrimary.type = 'sine'; oscPrimary.frequency.setValueAtTime(freq, scheduleTime);
      oscOverTone.type = 'triangle'; oscOverTone.frequency.setValueAtTime(freq * 2, scheduleTime);
      const baseGain = 0.015;
      ampPrimary.gain.setValueAtTime(0, scheduleTime); ampPrimary.gain.linearRampToValueAtTime(baseGain, scheduleTime + 0.05); ampPrimary.gain.exponentialRampToValueAtTime(0.0001, scheduleTime + dur - 0.05);
      ampOverTone.gain.setValueAtTime(0, scheduleTime); ampOverTone.gain.linearRampToValueAtTime(baseGain * 0.3, scheduleTime + 0.05); ampOverTone.gain.exponentialRampToValueAtTime(0.0001, scheduleTime + dur - 0.05);
      oscPrimary.connect(ampPrimary); oscOverTone.connect(ampOverTone); ampPrimary.connect(audioCtx.destination); ampOverTone.connect(audioCtx.destination);
      oscPrimary.start(scheduleTime); oscOverTone.start(scheduleTime); oscPrimary.stop(scheduleTime + dur); oscOverTone.stop(scheduleTime + dur);
    }
    function runBirthdayLoop() {
      if (!musicOn) return;
      let schedCursor = audioCtx.currentTime; const speedCoeff = 0.62; let accumDur = 0;
      birthdayMelody.forEach((element) => {
        const pitchFreq = noteFrequencyMap[element.key]; const stepDur = element.dur * speedCoeff;
        playBellTone(pitchFreq, schedCursor, stepDur); schedCursor += stepDur + 0.05; accumDur += stepDur + 0.05;
      });
      melodyTimerId = setTimeout(() => { if (musicOn) runBirthdayLoop(); }, (accumDur * 1000) + 1000);
    }
    function initMusicPlayback() {
      startAudioEngine(); if (audioCtx.state === 'suspended') audioCtx.resume();
      if (!musicOn) {
        musicOn = true;
        musicSvg.innerHTML = `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" /><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14a2.5 2.5 0 000-5M22 17a5.5 5.5 0 000-11" />`;
        runBirthdayLoop();
      }
    }
    function pauseMusicPlayback() {
      musicOn = false;
      musicSvg.innerHTML = `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" /><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2" />`;
      if (melodyTimerId) clearTimeout(melodyTimerId);
    }
    musicControlBtn.addEventListener('click', (e) => { e.stopPropagation(); startAudioEngine(); if (musicOn) pauseMusicPlayback(); else initMusicPlayback(); });

    function generateAmbientSparkle() {
      if (!runSparkles) return;
      const particle = document.createElement('div'); particle.className = 'sparkle-dot';
      const widthHeight = Math.random() * 8 + 4; particle.style.width = `${widthHeight}px`; particle.style.height = `${widthHeight}px`;
      particle.style.left = `${Math.random() * 100}vw`; particle.style.top = `${Math.random() * 100}vh`;
      document.getElementById('ambientSparkles').appendChild(particle);
      setTimeout(() => particle.remove(), 2500);
    }
    setInterval(generateAmbientSparkle, 220);

    setTimeout(() => { if (activePhase === 1) { p1ButtonWrapper.classList.remove('opacity-0', 'translate-y-12'); p1ButtonWrapper.classList.add('opacity-100', 'translate-y-0'); } }, 7000);
    nextBtn.addEventListener('click', () => { initMusicPlayback(); transitionToPhase2(); });

    let canvasLoopId; const canvasContext = fireworksCanvas.getContext('2d'); let explosiveRockets = [], explosiveSparks = [];
    const sparkPalette = ['#f43f5e', '#fbbf24', '#d946ef', '#38bdf8', '#10b981', '#ff79c6'];
    class FireworkRocket {
      constructor(startX, startY, peakY, color) { this.x = startX; this.y = startY; this.peakY = peakY; this.color = color; this.riseSpeed = Math.random() * 3 + 4.5; this.angleOffset = (Math.random() * 0.08 - 0.04); this.velX = Math.sin(this.angleOffset) * this.riseSpeed; this.velY = -Math.cos(this.angleOffset) * this.riseSpeed; this.trace = []; }
      update() { this.x += this.velX; this.y += this.velY; this.trace.push({ x: this.x, y: this.y }); if (this.trace.length > 8) this.trace.shift(); }
      draw() { canvasContext.beginPath(); canvasContext.strokeStyle = this.color; canvasContext.lineWidth = 2.5; for (let i = 0; i < this.trace.length - 1; i++) { canvasContext.moveTo(this.trace[i].x, this.trace[i].y); canvasContext.lineTo(this.trace[i+1].x, this.trace[i+1].y); } canvasContext.stroke(); }
    }
    class FireworkSpark {
      constructor(originX, originY, color) { this.x = originX; this.y = originY; this.color = color; const velocityAngle = Math.random() * Math.PI * 2; const velocityPower = Math.random() * 5 + 1; this.velX = Math.cos(velocityAngle) * velocityPower; this.velY = Math.sin(velocityAngle) * velocityPower; this.alpha = 1.0; this.drop = Math.random() * 0.016 + 0.012; this.gravityPull = 0.04; }
      update() { this.velX *= 0.975; this.velY *= 0.975; this.velY += this.gravityPull; this.x += this.velX; this.y += this.velY; this.alpha -= this.drop; }
      draw() { canvasContext.save(); canvasContext.globalAlpha = this.alpha; canvasContext.beginPath(); canvasContext.arc(this.x, this.y, 2.5, 0, Math.PI * 2); canvasContext.fillStyle = this.color; canvasContext.shadowBlur = 8; canvasContext.shadowColor = this.color; canvasContext.fill(); canvasContext.restore(); }
    }
    function resizeFireworksCanvas() { fireworksCanvas.width = window.innerWidth; fireworksCanvas.height = window.innerHeight; }
    function createExplosionBurst(x, y, color) { const sparkQuantity = Math.floor(Math.random() * 45) + 45; for (let i = 0; i < sparkQuantity; i++) explosiveSparks.push(new FireworkSpark(x, y, color)); }
    function launchNewRocket() { const startX = Math.random() * fireworksCanvas.width; const startY = fireworksCanvas.height; const peakY = Math.random() * (fireworksCanvas.height * 0.45) + (fireworksCanvas.height * 0.12); const chosenColor = sparkPalette[Math.floor(Math.random() * sparkPalette.length)]; explosiveRockets.push(new FireworkRocket(startX, startY, peakY, chosenColor)); }
    function runFireworksLoop() {
      canvasContext.fillStyle = 'rgba(8, 3, 17, 0.22)'; canvasContext.fillRect(0, 0, fireworksCanvas.width, fireworksCanvas.height);
      if (Math.random() < 0.06) launchNewRocket();
      for (let i = explosiveRockets.length - 1; i >= 0; i--) { const rkt = explosiveRockets[i]; rkt.update(); rkt.draw(); if (rkt.velY >= 0 || rkt.y <= rkt.peakY) { createExplosionBurst(rkt.x, rkt.y, rkt.color); explosiveRockets.splice(i, 1); } }
      for (let i = explosiveSparks.length - 1; i >= 0; i--) { const spk = explosiveSparks[i]; spk.update(); spk.draw(); if (spk.alpha <= 0) explosiveSparks.splice(i, 1); }
      canvasLoopId = requestAnimationFrame(runFireworksLoop);
    }
    function transitionToPhase2() {
      activePhase = 2; phase1.classList.add('hidden'); phase2.classList.remove('hidden'); resizeFireworksCanvas(); window.addEventListener('resize', resizeFireworksCanvas); runFireworksLoop();
      setTimeout(() => { p2Text.classList.remove('scale-90', 'opacity-0'); p2Text.classList.add('scale-100', 'opacity-100'); }, 500);
      setTimeout(() => { tapScreenPrompt.classList.remove('opacity-0'); tapScreenPrompt.classList.add('opacity-100'); phase2.classList.remove('pointer-events-none'); phase2.addEventListener('click', transitionToPhase3, { once: true }); }, 5000);
    }

    let blownOutCount = 0; const targetCandleGoal = 3;
    function transitionToPhase3() {
      activePhase = 3; cancelAnimationFrame(canvasLoopId); window.removeEventListener('resize', resizeFireworksCanvas); phase2.classList.add('hidden'); phase3.classList.remove('hidden');
      for (let i = 0; i < 25; i++) setTimeout(generateAmbientSparkle, i * 45);
      setInterval(spawnConfetti, 400);
      setTimeout(() => { p3ButtonWrapper.classList.remove('opacity-0', 'translate-y-12'); p3ButtonWrapper.classList.add('opacity-100', 'translate-y-0'); }, 5000);
    }
    function spawnConfetti() {
      if (activePhase !== 3) return;
      const conf = document.createElement('div'); conf.className = 'confetti'; const size = Math.random() * 10 + 6; conf.style.width = `${size}px`; conf.style.height = `${size}px`; conf.style.left = `${Math.random() * 100}vw`; conf.style.top = `-5vh`;
      const colors = ['#f472b6', '#38bdf8', '#fbbf24', '#a78bfa', '#34d399', '#fb7185']; conf.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)]; conf.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';
      document.body.appendChild(conf); setTimeout(() => conf.remove(), 5000);
    }
    function extinguishCandle(element) {
      const flameElement = element.querySelector('.candle-flame');
      if (flameElement && flameElement.style.display !== 'none') {
        flameElement.style.display = 'none'; blownOutCount++; triggerSmokePuff(element);
        if (musicOn && audioCtx) {
          const oscNode = audioCtx.createOscillator(), gainNode = audioCtx.createGain();
          oscNode.type = 'sine'; oscNode.frequency.setValueAtTime(987.77, audioCtx.currentTime); gainNode.gain.setValueAtTime(0.02, audioCtx.currentTime); gainNode.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 0.35);
          oscNode.connect(gainNode); gainNode.connect(audioCtx.destination); oscNode.start(); oscNode.stop(audioCtx.currentTime + 0.35);
        }
        if (blownOutCount === targetCandleGoal) { const txt = document.getElementById('cakePrompt'); txt.textContent = "✨ Warm wishes made! Ready to continue ✨"; txt.classList.replace('text-pink-300', 'text-amber-300'); }
      }
    }
    function triggerSmokePuff(element) {
      const coordinates = element.getBoundingClientRect(); const count = 10;
      for (let i = 0; i < count; i++) {
        const puff = document.createElement('div'); puff.className = 'absolute bg-slate-300/40 rounded-full blur-[1px] pointer-events-none z-50'; const diameter = Math.random() * 8 + 6; puff.style.width = `${diameter}px`; puff.style.height = `${diameter}px`; puff.style.left = `${coordinates.left + coordinates.width / 2 - diameter / 2}px`; puff.style.top = `${coordinates.top}px`;
        document.body.appendChild(puff); const targetX = (Math.random() - 0.5) * 60, targetY = -Math.random() * 80 - 40;
        puff.animate([ { transform: 'translate(0, 0) scale(1)', opacity: 0.75 }, { transform: `translate(${targetX}px, ${targetY}px) scale(2.0)`, opacity: 0 } ], { duration: 800 + Math.random() * 400, easing: 'ease-out', fill: 'forwards' });
        setTimeout(() => puff.remove(), 1200);
      }
    }
    tapForMoreBtn.addEventListener('click', transitionToPhase4);

    let ttsActive = false;
    function playJesusVoice() {
      if (ttsActive || !audioCtx) return; ttsActive = true;
      const words = [
        { word: "May", freq: 145, dur: 0.35 }, { word: "He", freq: 155, dur: 0.3 }, { word: "give", freq: 140, dur: 0.35 }, { word: "you", freq: 135, dur: 0.32 }, { word: "the", freq: 130, dur: 0.22 }, { word: "desire", freq: 150, dur: 0.55 }, { word: "of", freq: 138, dur: 0.25 }, { word: "your", freq: 132, dur: 0.3 }, { word: "heart", freq: 145, dur: 0.55 }, { word: "and", freq: 130, dur: 0.28 }, { word: "make", freq: 142, dur: 0.32 }, { word: "all", freq: 148, dur: 0.4 }, { word: "your", freq: 135, dur: 0.28 }, { word: "plans", freq: 155, dur: 0.5 }, { word: "succeed.", freq: 125, dur: 0.8 }
      ];
      let startTime = audioCtx.currentTime, accumTime = 0;
      jesusMouth.classList.add('mouth-speaking');
      words.forEach((w) => {
        const wordTime = startTime + accumTime; const osc = audioCtx.createOscillator(), filter = audioCtx.createBiquadFilter(), gainNode = audioCtx.createGain();
        osc.type = 'sawtooth'; osc.frequency.setValueAtTime(w.freq, wordTime); osc.frequency.setValueAtTime(w.freq - 3, wordTime + 0.1); osc.frequency.setValueAtTime(w.freq + 2, wordTime + 0.2);
        filter.type = 'bandpass'; filter.frequency.setValueAtTime(450, wordTime); filter.Q.setValueAtTime(1.5, wordTime);
        gainNode.gain.setValueAtTime(0, wordTime); gainNode.gain.linearRampToValueAtTime(0.04, wordTime + 0.05); gainNode.gain.exponentialRampToValueAtTime(0.0001, wordTime + w.dur - 0.04);
        osc.connect(filter); filter.connect(gainNode); gainNode.connect(audioCtx.destination);
        osc.start(wordTime); osc.stop(wordTime + w.dur); accumTime += w.dur + 0.06;
      });
      setTimeout(() => { jesusMouth.classList.remove('mouth-speaking'); ttsActive = false; }, accumTime * 1000);
    }
    setInterval(() => { if (activePhase === 4) { jesusEyeL.style.transform = 'scaleY(0.1)'; jesusEyeR.style.transform = 'scaleY(0.1)'; setTimeout(() => { jesusEyeL.style.transform = 'scaleY(1)'; jesusEyeR.style.transform = 'scaleY(1)'; }, 150); } }, 3500);

    function transitionToPhase4() {
      activePhase = 4; phase3.classList.add('hidden'); phase4.classList.remove('hidden');
      setTimeout(() => { blessingCard.classList.remove('scale-90', 'opacity-0'); blessingCard.classList.add('scale-100', 'opacity-100'); playJesusVoice(); }, 300);
      for (let i = 0; i < 45; i++) {
        setTimeout(() => {
          const splash = document.createElement('div'); splash.className = 'sparkle-dot';
          splash.style.background = Math.random() > 0.45 ? 'radial-gradient(circle, rgba(251,191,36,1) 0%, rgba(255,255,255,0) 70%)' : 'radial-gradient(circle, rgba(244,63,94,1) 0%, rgba(255,255,255,0) 70%)';
          const radius = Math.random() * 10 + 5; splash.style.width = `${radius}px`; splash.style.height = `${radius}px`; splash.style.left = `${Math.random() * 100}vw`; splash.style.top = `${Math.random() * 100}vh`;
          document.getElementById('ambientSparkles').appendChild(splash); setTimeout(() => splash.remove(), 2500);
        }, i * 60);
      }
      startShutdownSequence();
    }
    function startShutdownSequence() {
      const statusEl = document.getElementById('countdownStatus'), secEl = document.getElementById('timerSec');
      statusEl.classList.remove('opacity-0'); statusEl.classList.add('opacity-100');
      let secondsLeft = 15;
      const intervalId = setInterval(() => { secondsLeft--; secEl.textContent = secondsLeft; if (secondsLeft === 0) { clearInterval(intervalId); triggerCRTCollapse(); } }, 1000);
    }
    function triggerCRTCollapse() {
      pauseMusicPlayback(); runSparkles = false;
      const beam = document.getElementById('shutdownCenterBeam'), powerOff = document.getElementById('powerOffScreen');
      beam.classList.remove('opacity-0'); beam.classList.add('opacity-100'); beam.style.height = '2px';
      document.body.classList.add('shutdown-active');
      setTimeout(() => { powerOff.classList.remove('opacity-0'); powerOff.classList.add('opacity-100'); }, 900);
    }
  </script>
</body>
</html>
