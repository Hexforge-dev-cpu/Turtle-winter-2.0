<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Hexforge Games — Toon Winter Sandbox</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <style>
        :root {
            --font-display: 'Fredoka', system-ui, sans-serif;
            --font-sans: 'Inter', system-ui, sans-serif;
        }
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: #071324;
            font-family: var(--font-sans);
            color: #f8fafc;
        }
        .font-display {
            font-family: var(--font-display);
        }
        #game-canvas {
            position: fixed;
            inset: 0;
            width: 100vw;
            height: 100vh;
            display: block;
            touch-action: none;
        }

        /* Intro Animation */
        @keyframes hexSpinSlow {
            0% { transform: rotate(0deg) scale(0.92); opacity: 0; }
            25% { opacity: 1; }
            100% { transform: rotate(360deg) scale(1); opacity: 1; }
        }
        @keyframes titleRise {
            0% { transform: translateY(18px); opacity: 0; }
            100% { transform: translateY(0); opacity: 1; }
        }
        @keyframes loadFill {
            0% { width: 0%; }
            100% { width: 100%; }
        }
        .intro-hex {
            animation: hexSpinSlow 1.4s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }
        .intro-title {
            animation: titleRise 0.9s ease-out 0.35s both;
        }
        .intro-bar-fill {
            animation: loadFill 2.2s ease-in-out forwards;
        }

        /* Custom Scrollbar for Wardrobe */
        .wardrobe-scroll::-webkit-scrollbar {
            width: 6px;
        }
        .wardrobe-scroll::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.4);
            border-radius: 999px;
        }
        .wardrobe-scroll::-webkit-scrollbar-thumb {
            background: rgba(56, 189, 248, 0.45);
            border-radius: 999px;
        }
    </style>
</head>
<body>
    <!-- 3D Sandbox Canvas -->
    <canvas id="game-canvas"></canvas>

    <!-- Hexforge Games Animated Intro Screen -->
    <div id="intro-overlay" class="fixed inset-0 z-50 flex flex-col items-center justify-center bg-gradient-to-b from-slate-950 via-[#081b33] to-sky-950 px-6 text-center transition-opacity duration-500">
        <div class="relative mb-6 flex h-32 w-32 items-center justify-center">
            <div class="absolute inset-0 rounded-full bg-cyan-400/20 blur-2xl"></div>
            <svg class="intro-hex h-28 w-28 text-cyan-400 drop-shadow-[0_0_22px_rgba(34,211,238,0.65)]" viewBox="0 0 120 120" fill="none">
                <polygon points="60,8 106,34 106,86 60,112 14,86 14,34" stroke="currentColor" stroke-width="6" fill="rgba(14, 116, 144, 0.22)" />
                <polygon points="60,22 94,41 94,79 60,98 26,79 26,41" stroke="#fbbf24" stroke-width="3" stroke-dasharray="8 6" />
                <path d="M44 68 L60 36 L76 68 L60 58 Z" fill="#f8fafc" />
            </svg>
        </div>

        <div class="intro-title">
            <p class="text-xs font-semibold uppercase tracking-[0.38em] text-cyan-300">Presents</p>
            <h1 class="font-display mt-1 bg-gradient-to-r from-white via-cyan-200 to-amber-200 bg-clip-text text-4xl font-bold tracking-wide text-transparent sm:text-6xl">
                HEXFORGE GAMES
            </h1>
            <p class="mt-2 text-sm text-sky-200/80">Toon Winter Sandbox • FPV &amp; Third-Person</p>
        </div>

        <div class="mt-8 w-64 overflow-hidden rounded-full border border-white/15 bg-slate-900/80 p-1">
            <div class="intro-bar-fill h-2 rounded-full bg-gradient-to-r from-cyan-400 via-emerald-400 to-amber-300"></div>
        </div>

        <button id="skip-intro-btn" type="button" class="mt-6 rounded-full border border-white/15 bg-white/10 px-4 py-1.5 text-xs font-medium text-sky-100 backdrop-blur hover:bg-white/20 transition">
            Skip Intro →
        </button>
    </div>

    <!-- Main Menu Overlay -->
    <div id="main-menu" class="pointer-events-none fixed inset-0 z-30 hidden flex-col justify-between p-4 sm:p-8">
        <!-- Top Header -->
        <div class="pointer-events-auto flex flex-wrap items-center justify-between gap-3 rounded-3xl border border-white/15 bg-slate-950/65 px-5 py-3.5 backdrop-blur-xl shadow-2xl">
            <div class="flex items-center gap-3">
                <div class="flex h-10 w-10 items-center justify-center rounded-2xl bg-gradient-to-br from-cyan-400 to-emerald-500 text-slate-950 font-display font-bold text-lg shadow-lg">
                    HF
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <span class="font-display text-lg font-bold tracking-wide text-white">HEXFORGE GAMES</span>
                        <span class="rounded-full bg-rose-500/20 border border-rose-400/40 px-2 py-0.5 text-[11px] font-semibold text-rose-200">❄️ XMAS EDITION</span>
                    </div>
                    <p class="text-xs text-sky-200/75">5000×5000 Snowy World • Edge Toilets Respawn!</p>
                </div>
            </div>

            <div class="flex items-center gap-2">
                <span id="menu-cloud-status" class="rounded-full border border-amber-300/30 bg-amber-400/10 px-3 py-1 text-xs font-medium text-amber-200">
                    Standalone Mode
                </span>
            </div>
        </div>

        <!-- Center / Side Cards -->
        <div class="my-auto grid w-full max-w-6xl mx-auto grid-cols-1 gap-4 lg:grid-cols-12 items-end">
            <!-- Play & Room Code Panel -->
            <div class="pointer-events-auto rounded-3xl border border-white/15 bg-slate-950/72 p-5 sm:p-6 backdrop-blur-xl shadow-2xl lg:col-span-5">
                <h2 class="font-display text-2xl font-bold text-white">Winter Playground</h2>
                <p class="mt-1 text-xs sm:text-sm text-sky-200/80">
                    Drag empty sky to orbit your character. Toggle shell, swap species, or join a multiplayer room code!
                </p>

                <button id="play-solo-btn" type="button" class="font-display mt-5 flex w-full items-center justify-center gap-2 rounded-2xl bg-gradient-to-r from-emerald-400 via-cyan-400 to-sky-400 px-6 py-3.5 text-lg font-bold text-slate-950 shadow-lg shadow-cyan-500/25 hover:brightness-105 active:scale-[0.99] transition">
                    <span>▶ PLAY SANDBOX</span>
                </button>

                <!-- Room Code Multiplayer -->
                <div class="mt-5 rounded-2xl border border-white/10 bg-slate-900/75 p-4">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold uppercase tracking-wider text-cyan-300">Room Code Multiplayer</span>
                        <span class="text-[11px] text-slate-400">6-char code</span>
                    </div>

                    <div class="mt-2.5 flex gap-2">
                        <input id="menu-room-input" type="text" maxlength="6" placeholder="ROOM CODE" class="w-full rounded-xl border border-white/15 bg-slate-950/90 px-3.5 py-2.5 font-display text-base font-bold uppercase tracking-[0.22em] text-white placeholder-slate-500 focus:border-cyan-400 focus:outline-none" />
                        <button id="menu-host-btn" type="button" class="shrink-0 rounded-xl border border-amber-300/40 bg-amber-400/20 px-3.5 py-2.5 text-xs font-bold text-amber-200 hover:bg-amber-400/30 transition">
                            HOST
                        </button>
                    </div>

                    <button id="menu-join-btn" type="button" class="mt-2.5 w-full rounded-xl bg-sky-500/25 border border-sky-400/40 px-4 py-2.5 text-sm font-semibold text-sky-100 hover:bg-sky-500/35 transition">
                        Join Room &amp; Play
                    </button>
                </div>
            </div>

            <!-- Quick Character & Cosmetics Customizer -->
            <div class="pointer-events-auto rounded-3xl border border-white/15 bg-slate-950/72 p-5 sm:p-6 backdrop-blur-xl shadow-2xl lg:col-span-7">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <h3 class="font-display text-xl font-bold text-white">Toon Character &amp; Xmas Cosmetics</h3>
                    <button id="menu-shell-toggle" type="button" class="rounded-full border border-emerald-400/40 bg-emerald-500/20 px-3.5 py-1.5 text-xs font-semibold text-emerald-200 hover:bg-emerald-500/30 transition">
                        Shell: ON
                    </button>
                </div>

                <!-- Species Selector -->
                <div class="mt-4">
                    <label class="text-xs font-semibold uppercase tracking-wider text-sky-300">Character Species</label>
                    <div id="species-buttons" class="mt-2 grid grid-cols-2 sm:grid-cols-4 gap-2">
                        <button data-species="turtle" type="button" class="species-btn rounded-xl border border-cyan-400 bg-cyan-400/25 px-3 py-2 text-xs font-bold text-white transition">🐢 Turtle</button>
                        <button data-species="penguin" type="button" class="species-btn rounded-xl border border-white/15 bg-slate-900/70 px-3 py-2 text-xs font-semibold text-slate-200 hover:bg-slate-800 transition">🐧 Penguin</button>
                        <button data-species="dog" type="button" class="species-btn rounded-xl border border-white/15 bg-slate-900/70 px-3 py-2 text-xs font-semibold text-slate-200 hover:bg-slate-800 transition">🐶 Dog</button>
                        <button data-species="cat" type="button" class="species-btn rounded-xl border border-white/15 bg-slate-900/70 px-3 py-2 text-xs font-semibold text-slate-200 hover:bg-slate-800 transition">🐱 Cat</button>
                    </div>
                </div>

                <!-- Hats & Scarves -->
                <div class="mt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="text-xs font-semibold uppercase tracking-wider text-rose-300">Christmas Hat</label>
                        <div id="hat-buttons" class="mt-2 flex flex-wrap gap-1.5">
                            <button data-hat="santa" type="button" class="hat-btn rounded-xl border border-rose-400 bg-rose-500/25 px-3 py-1.5 text-xs font-semibold text-white">🎅 Santa</button>
                            <button data-hat="antlers" type="button" class="hat-btn rounded-xl border border-white/15 bg-slate-900/70 px-3 py-1.5 text-xs font-semibold text-slate-200">🦌 Antlers</button>
                            <button data-hat="elf" type="button" class="hat-btn rounded-xl border border-white/15 bg-slate-900/70 px-3 py-1.5 text-xs font-semibold text-slate-200">🧝 Elf</button>
                            <button data-hat="none" type="button" class="hat-btn rounded-xl border border-white/15 bg-slate-900/70 px-3 py-1.5 text-xs font-semibold text-slate-200">None</button>
                        </div>
                    </div>

                    <div>
                        <label class="text-xs font-semibold uppercase tracking-wider text-amber-300">Festive Scarf &amp; Back</label>
                        <div class="mt-2 flex flex-wrap gap-1.5">
                            <button id="cycle-scarf-btn" type="button" class="rounded-xl border border-amber-400/40 bg-amber-500/20 px-3 py-1.5 text-xs font-semibold text-amber-100 hover:bg-amber-500/30">
                                Scarf: <span id="scarf-label">Candy Red</span>
                            </button>
                            <button id="cycle-back-btn" type="button" class="rounded-xl border border-emerald-400/40 bg-emerald-500/20 px-3 py-1.5 text-xs font-semibold text-emerald-100 hover:bg-emerald-500/30">
                                Back: <span id="back-label">Gift Box</span>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Bottom Hint -->
        <div class="text-center text-xs text-sky-200/70">
            WASD Move • Space Jump • V Camera (FPV / 3rd Person) • T or Mic Voice Lip-Sync
        </div>
    </div>

    <!-- In-Game HUD -->
    <div id="game-hud" class="pointer-events-none fixed inset-0 z-20 hidden flex-col justify-between p-3 sm:p-5">
        <!-- Top Bar -->
        <div class="flex flex-wrap items-start justify-between gap-2">
            <div class="pointer-events-auto flex flex-wrap items-center gap-2 rounded-2xl border border-white/15 bg-slate-950/70 px-3.5 py-2 backdrop-blur-md">
                <button id="hud-menu-btn" type="button" class="rounded-xl bg-white/10 px-3 py-1.5 text-xs font-bold text-white hover:bg-white/20 transition">
                    ☰ Menu
                </button>
                <span id="hud-cam-badge" class="rounded-xl bg-cyan-500/20 border border-cyan-400/35 px-2.5 py-1 text-xs font-semibold text-cyan-200">
                    3rd Person
                </span>
                <span id="hud-pos-badge" class="hidden sm:inline-block rounded-xl bg-slate-900/80 px-2.5 py-1 text-xs font-mono text-slate-300">
                    0, 0
                </span>
            </div>

            <!-- Room & Player Count -->
            <div class="pointer-events-auto flex items-center gap-2 rounded-2xl border border-white/15 bg-slate-950/70 px-3.5 py-2 backdrop-blur-md">
                <div id="hud-room-badge" class="hidden items-center gap-1.5 rounded-xl bg-amber-400/15 border border-amber-300/35 px-2.5 py-1 text-xs font-bold text-amber-200">
                    <span>Room: <span id="hud-room-code">------</span></span>
                    <button id="hud-copy-code-btn" type="button" class="rounded bg-amber-300/20 px-1.5 py-0.5 text-[10px] hover:bg-amber-300/35">Copy</button>
                    <button id="hud-leave-room-btn" type="button" class="rounded bg-rose-500/30 px-1.5 py-0.5 text-[10px] text-rose-100 hover:bg-rose-500/45">Leave</button>
                </div>
                <span id="hud-players-count" class="rounded-xl bg-emerald-500/20 border border-emerald-400/35 px-2.5 py-1 text-xs font-semibold text-emerald-200">
                    1 Online
                </span>
            </div>
        </div>

        <!-- Toast Banner -->
        <div id="toast-banner" class="mx-auto hidden rounded-2xl border border-cyan-300/40 bg-slate-950/85 px-4 py-2 text-xs sm:text-sm font-semibold text-cyan-100 shadow-xl backdrop-blur-md">
            Notification
        </div>

        <!-- Bottom Controls Bar -->
        <div class="flex flex-wrap items-end justify-between gap-3">
            <!-- Mobile Virtual D-Pad -->
            <div class="pointer-events-auto grid grid-cols-3 gap-1.5 rounded-2xl border border-white/15 bg-slate-950/65 p-2 backdrop-blur-md md:hidden">
                <div></div>
                <button data-key="KeyW" type="button" class="touch-key flex h-11 w-11 items-center justify-center rounded-xl bg-white/15 text-base font-bold active:bg-cyan-400 active:text-slate-950">▲</button>
                <div></div>
                <button data-key="KeyA" type="button" class="touch-key flex h-11 w-11 items-center justify-center rounded-xl bg-white/15 text-base font-bold active:bg-cyan-400 active:text-slate-950">◀</button>
                <button data-key="KeyS" type="button" class="touch-key flex h-11 w-11 items-center justify-center rounded-xl bg-white/15 text-base font-bold active:bg-cyan-400 active:text-slate-950">▼</button>
                <button data-key="KeyD" type="button" class="touch-key flex h-11 w-11 items-center justify-center rounded-xl bg-white/15 text-base font-bold active:bg-cyan-400 active:text-slate-950">▶</button>
            </div>

            <!-- Action Buttons -->
            <div class="pointer-events-auto mx-auto flex flex-wrap items-center justify-center gap-2 rounded-2xl border border-white/15 bg-slate-950/75 px-3.5 py-2.5 backdrop-blur-xl shadow-2xl">
                <button id="hud-cam-btn" type="button" class="rounded-xl border border-cyan-400/40 bg-cyan-500/20 px-3.5 py-2 text-xs font-bold text-cyan-100 hover:bg-cyan-500/30 transition">
                    📷 Cam (V)
                </button>
                <button id="hud-shell-btn" type="button" class="rounded-xl border border-emerald-400/40 bg-emerald-500/20 px-3.5 py-2 text-xs font-bold text-emerald-100 hover:bg-emerald-500/30 transition">
                    🐢 Shell: ON
                </button>
                <button id="hud-species-btn" type="button" class="rounded-xl border border-white/20 bg-white/10 px-3.5 py-2 text-xs font-bold text-white hover:bg-white/20 transition">
                    Species: Turtle
                </button>
                <button id="hud-mic-btn" type="button" class="rounded-xl border border-sky-400/40 bg-sky-500/20 px-3.5 py-2 text-xs font-bold text-sky-100 hover:bg-sky-500/30 transition">
                    🎤 Mic: OFF
                </button>
                <button id="hud-talk-btn" type="button" class="rounded-xl border border-amber-400/50 bg-amber-500/25 px-3.5 py-2 text-xs font-bold text-amber-100 active:bg-amber-400 active:text-slate-950 transition">
                    👄 Hold Talk (T)
                </button>
                <button data-key="Space" type="button" class="touch-key rounded-xl border border-rose-400/40 bg-rose-500/20 px-3.5 py-2 text-xs font-bold text-rose-100 active:bg-rose-400 active:text-slate-950 md:hidden">
                    ⬆ Jump
                </button>
            </div>
        </div>
    </div>

    <script>
        // =========================================================================
        // GLOBALS & STATE
        // =========================================================================
        const MAP_HALF_SIZE = 2500; // 5000 x 5000 world (-2500 to +2500)
        const TOILET_TRIGGER_RADIUS = 130;

        let scene, camera, renderer;
        let playerGroup, headGroup, jawMesh, leftArm, rightArm, leftLeg, rightLeg, shellMesh, hatGroup, scarfMesh, backProp;
        let snowPoints;
        let toilets = [];

        let introDismissed = false;
        let inGame = false;
        let cameraMode = 'third'; // 'third' | 'first'
        let activeRoomCode = null;
        let unsubscribeRoom = null;
        let syncInterval = null;

        let currentUserId = 'player_' + Math.random().toString(36).slice(2, 8);
        window.currentUserId = currentUserId;

        const remotePlayers = new Map();

        const speciesList = ['turtle', 'penguin', 'dog', 'cat'];
        const scarfPresets = [
            { name: 'Candy Red', color: 0xef4444 },
            { name: 'Mint Gold', color: 0x10b981 },
            { name: 'Ice Blue', color: 0x38bdf8 },
            { name: 'Festive Berry', color: 0xec4899 }
        ];
        const backPresets = [
            { name: 'Gift Box', type: 'gift' },
            { name: 'Candy Cane', type: 'cane' },
            { name: 'None', type: 'none' }
        ];

        const cosmetics = {
            species: 'turtle',
            shellOn: true,
            hat: 'santa',
            scarfIdx: 0,
            backIdx: 0
        };

        const playerState = {
            x: 0,
            y: 0,
            z: 0,
            vx: 0,
            vy: 0,
            vz: 0,
            yaw: 0,
            pitch: 0,
            onGround: true,
            moving: false,
            jumping: false,
            flushing: false,
            flushTimer: 0
        };

        // Orbit & Camera controls
        let orbitYaw = 0;
        let orbitPitch = 0.28;
        let orbitDistance = 8.5;
        let isDraggingLook = false;
        let lastPointerX = 0;
        let lastPointerY = 0;
        let dragMoved = false;

        // Input state
        const keysPressed = new Set();

        // Voice / Lip-Sync state
        let audioCtx = null;
        let analyser = null;
        let micStream = null;
        let micEnabled = false;
        let holdTalking = false;
        let isTalking = false;
        let mouthOpenAmount = 0;

        // Multiplayer fallback API (upgraded by Firebase module when configured)
        window.multiplayerAPI = window.multiplayerAPI || {
            ready: true,
            hasCloud: false,
            async joinRoom(code) {
                activeRoomCode = code;
                updateOnlineCountUI();
            },
            leaveRoom() {
                if (unsubscribeRoom) {
                    try { unsubscribeRoom(); } catch (e) {}
                    unsubscribeRoom = null;
                }
                if (syncInterval) {
                    clearInterval(syncInterval);
                    syncInterval = null;
                }
                remotePlayers.forEach((p) => {
                    if (p.group && scene) scene.remove(p.group);
                });
                remotePlayers.clear();
                updateOnlineCountUI();
            }
        };
        let multiplayerAPI = window.multiplayerAPI;

        // =========================================================================
        // UI HELPERS
        // =========================================================================
        let toastTimeout = null;
        function showToast(message) {
            const el = document.getElementById('toast-banner');
            if (!el) return;
            el.textContent = message;
            el.classList.remove('hidden');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                el.classList.add('hidden');
            }, 2800);
        }

        function updateOnlineCountUI() {
            const countEl = document.getElementById('hud-players-count');
            const total = 1 + remotePlayers.size;
            if (countEl) {
                countEl.textContent = activeRoomCode ? `${total} in Room` : `${total} Solo`;
            }
        }

        function syncCosmeticsUI() {
            document.querySelectorAll('.species-btn').forEach((btn) => {
                const active = btn.dataset.species === cosmetics.species;
                btn.className = active
                    ? 'species-btn rounded-xl border border-cyan-400 bg-cyan-400/25 px-3 py-2 text-xs font-bold text-white transition'
                    : 'species-btn rounded-xl border border-white/15 bg-slate-900/70 px-3 py-2 text-xs font-semibold text-slate-200 hover:bg-slate-800 transition';
            });

            document.querySelectorAll('.hat-btn').forEach((btn) => {
                const active = btn.dataset.hat === cosmetics.hat;
                btn.className = active
                    ? 'hat-btn rounded-xl border border-rose-400 bg-rose-500/25 px-3 py-1.5 text-xs font-semibold text-white'
                    : 'hat-btn rounded-xl border border-white/15 bg-slate-900/70 px-3 py-1.5 text-xs font-semibold text-slate-200';
            });

            const shellText = cosmetics.shellOn ? 'Shell: ON' : 'Shell: OFF';
            const menuShellBtn = document.getElementById('menu-shell-toggle');
            const hudShellBtn = document.getElementById('hud-shell-btn');
            if (menuShellBtn) menuShellBtn.textContent = shellText;
            if (hudShellBtn) hudShellBtn.textContent = `🐢 ${shellText}`;

            const hudSpeciesBtn = document.getElementById('hud-species-btn');
            if (hudSpeciesBtn) {
                const label = cosmetics.species.charAt(0).toUpperCase() + cosmetics.species.slice(1);
                hudSpeciesBtn.textContent = `Species: ${label}`;
            }

            const scarfLabel = document.getElementById('scarf-label');
            if (scarfLabel) scarfLabel.textContent = scarfPresets[cosmetics.scarfIdx].name;

            const backLabel = document.getElementById('back-label');
            if (backLabel) backLabel.textContent = backPresets[cosmetics.backIdx].name;
        }

        function dismissIntro() {
            if (introDismissed) return;
            introDismissed = true;
            const intro = document.getElementById('intro-overlay');
            const menu = document.getElementById('main-menu');
            if (intro) {
                intro.style.opacity = '0';
                setTimeout(() => {
                    intro.classList.add('hidden');
                }, 450);
            }
            if (menu && !inGame) {
                menu.classList.remove('hidden');
                menu.classList.add('flex');
            }
        }

        function openMainMenu() {
            inGame = false;
            document.getElementById('game-hud').classList.add('hidden');
            document.getElementById('game-hud').classList.remove('flex');
            const menu = document.getElementById('main-menu');
            menu.classList.remove('hidden');
            menu.classList.add('flex');
            orbitDistance = 7.2;
            orbitPitch = 0.22;
        }

        function startGame() {
            inGame = true;
            const menu = document.getElementById('main-menu');
            menu.classList.add('hidden');
            menu.classList.remove('flex');
            const hud = document.getElementById('game-hud');
            hud.classList.remove('hidden');
            hud.classList.add('flex');
            applyCameraMode();
            updateOnlineCountUI();
        }

        function applyCameraMode() {
            const badge = document.getElementById('hud-cam-badge');
            if (cameraMode === 'first') {
                if (badge) badge.textContent = 'First-Person (FPV)';
                if (playerGroup) playerGroup.visible = false;
            } else {
                if (badge) badge.textContent = '3rd Person';
                if (playerGroup) playerGroup.visible = true;
                orbitDistance = 8.5;
            }
        }

        // =========================================================================
        // TOON MATERIAL & CHARACTER BUILDER
        // =========================================================================
        function createToonGradient() {
            const colors = new Uint8Array([95, 165, 255]);
            const tex = new THREE.DataTexture(colors, colors.length, 1, THREE.LuminanceFormat);
            tex.minFilter = THREE.NearestFilter;
            tex.magFilter = THREE.NearestFilter;
            tex.needsUpdate = true;
            return tex;
        }
        const sharedToonGradient = createToonGradient();

        function toonMat(colorHex) {
            return new THREE.MeshToonMaterial({
                color: colorHex,
                gradientMap: sharedToonGradient
            });
        }

        function addOutline(mesh, scale = 1.06, colorHex = 0x09111e) {
            if (!mesh || !mesh.geometry) return;
            const outMat = new THREE.MeshBasicMaterial({ color: colorHex, side: THREE.BackSide });
            const outline = new THREE.Mesh(mesh.geometry, outMat);
            outline.scale.setScalar(scale);
            mesh.add(outline);
        }

        function getSpeciesPalette(species) {
            switch (species) {
                case 'penguin':
                    return { body: 0x1e293b, belly: 0xf8fafc, limb: 0x1e293b, beakOrSnout: 0xf59e0b, shell: 0x0284c7 };
                case 'dog':
                    return { body: 0xd97706, belly: 0xfef3c7, limb: 0xb45309, beakOrSnout: 0xfde68a, shell: 0x78350f };
                case 'cat':
                    return { body: 0x94a3b8, belly: 0xf1f5f9, limb: 0x64748b, beakOrSnout: 0xfda4af, shell: 0x475569 };
                case 'turtle':
                default:
                    return { body: 0x22c55e, belly: 0xfef08a, limb: 0x16a34a, beakOrSnout: 0x4ade80, shell: 0x15803d };
            }
        }

        function buildToonCharacter(specCosmetics) {
            const pal = getSpeciesPalette(specCosmetics.species);
            const root = new THREE.Group();

            // Torso
            const torso = new THREE.Mesh(new THREE.BoxGeometry(1.35, 1.65, 1.05), toonMat(pal.body));
            torso.position.y = 1.95;
            torso.castShadow = true;
            addOutline(torso, 1.05);
            root.add(torso);

            // Belly patch
            const belly = new THREE.Mesh(new THREE.BoxGeometry(1.02, 1.25, 0.25), toonMat(pal.belly));
            belly.position.set(0, 1.9, 0.48);
            root.add(belly);

            // Removable Shell
            const cShell = new THREE.Mesh(new THREE.CylinderGeometry(0.85, 0.95, 1.55, 12, 1, false, 0, Math.PI), toonMat(pal.shell));
            cShell.rotation.z = Math.PI / 2;
            cShell.rotation.y = -Math.PI / 2;
            cShell.position.set(0, 1.98, -0.52);
            cShell.visible = Boolean(specCosmetics.shellOn);
            addOutline(cShell, 1.05);
            root.add(cShell);

            // Head Group
            const cHead = new THREE.Group();
            cHead.position.set(0, 3.25, 0.12);
            root.add(cHead);

            const headBox = new THREE.Mesh(new THREE.BoxGeometry(1.25, 1.15, 1.2), toonMat(pal.body));
            headBox.castShadow = true;
            addOutline(headBox, 1.05);
            cHead.add(headBox);

            // Species ear / beak / snout accents
            if (specCosmetics.species === 'dog' || specCosmetics.species === 'cat') {
                const earGeo = specCosmetics.species === 'cat'
                    ? new THREE.ConeGeometry(0.28, 0.6, 4)
                    : new THREE.BoxGeometry(0.32, 0.65, 0.25);
                const leftEar = new THREE.Mesh(earGeo, toonMat(pal.limb));
                leftEar.position.set(-0.46, 0.78, 0.05);
                if (specCosmetics.species === 'dog') leftEar.rotation.z = 0.35;
                cHead.add(leftEar);

                const rightEar = new THREE.Mesh(earGeo, toonMat(pal.limb));
                rightEar.position.set(0.46, 0.78, 0.05);
                if (specCosmetics.species === 'dog') rightEar.rotation.z = -0.35;
                cHead.add(rightEar);
            }

            // Eyes
            const eyeGeo = new THREE.BoxGeometry(0.24, 0.28, 0.12);
            const pupilGeo = new THREE.BoxGeometry(0.12, 0.16, 0.14);
            const leftEye = new THREE.Mesh(eyeGeo, toonMat(0xffffff));
            leftEye.position.set(-0.3, 0.16, 0.58);
            const leftPupil = new THREE.Mesh(pupilGeo, toonMat(0x090d16));
            leftPupil.position.set(0, 0, 0.02);
            leftEye.add(leftPupil);
            cHead.add(leftEye);

            const rightEye = new THREE.Mesh(eyeGeo, toonMat(0xffffff));
            rightEye.position.set(0.3, 0.16, 0.58);
            const rightPupil = new THREE.Mesh(pupilGeo, toonMat(0x090d16));
            rightPupil.position.set(0, 0, 0.02);
            rightEye.add(rightPupil);
            cHead.add(rightEye);

            // Visible Mouth Cavity & Articulated Jaw for Lip-Sync
            const mouthDark = new THREE.Mesh(new THREE.BoxGeometry(0.66, 0.28, 0.25), toonMat(0x2a0812));
            mouthDark.position.set(0, -0.24, 0.52);
            cHead.add(mouthDark);

            const tongue = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.12, 0.2), toonMat(0xfb7185));
            tongue.position.set(0, -0.3, 0.56);
            cHead.add(tongue);

            const cJaw = new THREE.Mesh(new THREE.BoxGeometry(0.76, 0.2, 0.65), toonMat(pal.beakOrSnout));
            cJaw.position.set(0, -0.34, 0.34);
            addOutline(cJaw, 1.06);
            cHead.add(cJaw);

            // Christmas Hat
            const cHat = new THREE.Group();
            cHat.position.set(0, 0.62, 0.04);
            cHead.add(cHat);

            if (specCosmetics.hat === 'santa') {
                const brim = new THREE.Mesh(new THREE.BoxGeometry(1.38, 0.22, 1.32), toonMat(0xffffff));
                const cone = new THREE.Mesh(new THREE.ConeGeometry(0.68, 0.95, 10), toonMat(0xef4444));
                cone.position.set(0, 0.52, -0.05);
                cone.rotation.x = -0.25;
                const pom = new THREE.Mesh(new THREE.SphereGeometry(0.18, 8, 8), toonMat(0xffffff));
                pom.position.set(0, 0.96, -0.22);
                cHat.add(brim, cone, pom);
            } else if (specCosmetics.hat === 'antlers') {
                [-0.38, 0.38].forEach((xPos, idx) => {
                    const dir = idx === 0 ? -1 : 1;
                    const mainBranch = new THREE.Mesh(new THREE.CylinderGeometry(0.07, 0.09, 0.78, 6), toonMat(0x92400e));
                    mainBranch.position.set(xPos, 0.36, 0);
                    mainBranch.rotation.z = -dir * 0.25;
                    const tine = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.07, 0.36, 6), toonMat(0xb45309));
                    tine.position.set(xPos + dir * 0.16, 0.52, 0.05);
                    tine.rotation.z = -dir * 0.85;
                    cHat.add(mainBranch, tine);
                });
            } else if (specCosmetics.hat === 'elf') {
                const band = new THREE.Mesh(new THREE.BoxGeometry(1.34, 0.2, 1.28), toonMat(0xfbbf24));
                const cap = new THREE.Mesh(new THREE.ConeGeometry(0.65, 0.9, 10), toonMat(0x16a34a));
                cap.position.set(0, 0.48, -0.04);
                const bell = new THREE.Mesh(new THREE.SphereGeometry(0.16, 8, 8), toonMat(0xfef08a));
                bell.position.set(0, 0.92, -0.08);
                cHat.add(band, cap, bell);
            }

            // Festive Scarf
            const scarfColor = scarfPresets[specCosmetics.scarfIdx % scarfPresets.length].color;
            const cScarf = new THREE.Mesh(new THREE.BoxGeometry(1.44, 0.26, 1.16), toonMat(scarfColor));
            cScarf.position.set(0, 2.74, 0.03);
            addOutline(cScarf, 1.05);
            root.add(cScarf);

            // Back Accessory
            const cBack = new THREE.Group();
            cBack.position.set(0, 2.1, -0.95);
            root.add(cBack);

            const backPreset = backPresets[specCosmetics.backIdx % backPresets.length];
            if (backPreset.type === 'gift') {
                const box = new THREE.Mesh(new THREE.BoxGeometry(0.62, 0.62, 0.42), toonMat(0xe11d48));
                const ribbonV = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.64, 0.45), toonMat(0xfacc15));
                const ribbonH = new THREE.Mesh(new THREE.BoxGeometry(0.64, 0.14, 0.45), toonMat(0xfacc15));
                cBack.add(box, ribbonV, ribbonH);
            } else if (backPreset.type === 'cane') {
                const stick = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.09, 1.4, 8), toonMat(0xffffff));
                stick.rotation.z = 0.25;
                const tip = new THREE.Mesh(new THREE.TorusGeometry(0.22, 0.09, 8, 12, Math.PI), toonMat(0xef4444));
                tip.position.set(-0.18, 0.68, 0);
                tip.rotation.z = 0.25;
                cBack.add(stick, tip);
            }

            // Arms
            const armGeo = new THREE.BoxGeometry(0.38, 1.15, 0.38);
            const cLeftArm = new THREE.Mesh(armGeo, toonMat(pal.limb));
            cLeftArm.position.set(-0.92, 2.15, 0);
            addOutline(cLeftArm, 1.06);
            root.add(cLeftArm);

            const cRightArm = new THREE.Mesh(armGeo, toonMat(pal.limb));
            cRightArm.position.set(0.92, 2.15, 0);
            addOutline(cRightArm, 1.06);
            root.add(cRightArm);

            // Legs
            const legGeo = new THREE.BoxGeometry(0.44, 1.1, 0.48);
            const cLeftLeg = new THREE.Mesh(legGeo, toonMat(pal.limb));
            cLeftLeg.position.set(-0.38, 0.55, 0);
            addOutline(cLeftLeg, 1.06);
            root.add(cLeftLeg);

            const cRightLeg = new THREE.Mesh(legGeo, toonMat(pal.limb));
            cRightLeg.position.set(0.38, 0.55, 0);
            addOutline(cRightLeg, 1.06);
            root.add(cRightLeg);

            return {
                root,
                head: cHead,
                jaw: cJaw,
                leftArm: cLeftArm,
                rightArm: cRightArm,
                leftLeg: cLeftLeg,
                rightLeg: cRightLeg,
                shell: cShell
            };
        }

        function rebuildLocalPlayerMesh() {
            if (!scene) return;
            const prevPos = playerGroup ? playerGroup.position.clone() : new THREE.Vector3(playerState.x, playerState.y, playerState.z);
            const prevRotY = playerGroup ? playerGroup.rotation.y : playerState.yaw;

            if (playerGroup) {
                scene.remove(playerGroup);
            }

            const built = buildToonCharacter(cosmetics);
            playerGroup = built.root;
            headGroup = built.head;
            jawMesh = built.jaw;
            leftArm = built.leftArm;
            rightArm = built.rightArm;
            leftLeg = built.leftLeg;
            rightLeg = built.rightLeg;
            shellMesh = built.shell;

            playerGroup.position.copy(prevPos);
            playerGroup.rotation.y = prevRotY;
            playerGroup.visible = cameraMode !== 'first';
            scene.add(playerGroup);
        }

        // =========================================================================
        // 5000x5000 WINTER SANDBOX & EDGE TOILETS
        // =========================================================================
        function createToiletMesh(x, z) {
            const group = new THREE.Group();
            group.position.set(x, 0, z);

            const porcelain = toonMat(0xf8fafc);
            const rimMat = toonMat(0x38bdf8);
            const waterMat = new THREE.MeshBasicMaterial({ color: 0x0284c7 });

            // Giant Toilet Base
            const base = new THREE.Mesh(new THREE.CylinderGeometry(28, 32, 34, 20), porcelain);
            base.position.y = 17;
            addOutline(base, 1.03);
            group.add(base);

            // Bowl Rim
            const bowlRim = new THREE.Mesh(new THREE.TorusGeometry(26, 5.5, 12, 24), rimMat);
            bowlRim.rotation.x = Math.PI / 2;
            bowlRim.position.y = 34;
            group.add(bowlRim);

            // Water inside
            const water = new THREE.Mesh(new THREE.CircleGeometry(22, 20), waterMat);
            water.rotation.x = -Math.PI / 2;
            water.position.y = 26;
            group.add(water);

            // Tank at back
            const tank = new THREE.Mesh(new THREE.BoxGeometry(46, 42, 18), porcelain);
            tank.position.set(0, 48, -24);
            addOutline(tank, 1.03);
            group.add(tank);

            // Flush handle
            const handle = new THREE.Mesh(new THREE.BoxGeometry(8, 3, 4), toonMat(0xfbbf24));
            handle.position.set(25, 56, -24);
            group.add(handle);

            scene.add(group);
            toilets.push({ x, z, group });
        }

        function initScene() {
            const canvas = document.getElementById('game-canvas');
            renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));

            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x0b223d);
            scene.fog = new THREE.FogExp2(0x0f2d4e, 0.00045);

            camera = new THREE.PerspectiveCamera(65, window.innerWidth / window.innerHeight, 0.2, 4200);

            // Lights
            const hemi = new THREE.HemisphereLight(0xe0f2fe, 0x1e3a5f, 1.15);
            scene.add(hemi);

            const dirLight = new THREE.DirectionalLight(0xfffbeb, 1.25);
            dirLight.position.set(180, 320, 140);
            scene.add(dirLight);

            // 5000 x 5000 Snow Ground
            const groundGeo = new THREE.PlaneGeometry(MAP_HALF_SIZE * 2, MAP_HALF_SIZE * 2, 32, 32);
            const groundMat = toonMat(0xe2f1ff);
            const ground = new THREE.Mesh(groundGeo, groundMat);
            ground.rotation.x = -Math.PI / 2;
            scene.add(ground);

            // Center Festive Plaza Ring & Christmas Tree
            const plaza = new THREE.Mesh(new THREE.CylinderGeometry(36, 40, 0.6, 24), toonMat(0xbae6fd));
            plaza.position.set(0, 0.2, -16);
            scene.add(plaza);

            const treeGroup = new THREE.Group();
            treeGroup.position.set(0, 0, -24);
            const trunk = new THREE.Mesh(new THREE.CylinderGeometry(1.4, 2.0, 5, 8), toonMat(0x78350f));
            trunk.position.y = 2.5;
            treeGroup.add(trunk);

            [
                { r: 7.5, h: 8, y: 7.5, c: 0x15803d },
                { r: 5.5, h: 7, y: 12.5, c: 0x16a34a },
                { r: 3.4, h: 6, y: 17, c: 0x22c55e }
            ].forEach((tier) => {
                const cone = new THREE.Mesh(new THREE.ConeGeometry(tier.r, tier.h, 10), toonMat(tier.c));
                cone.position.y = tier.y;
                addOutline(cone, 1.04);
                treeGroup.add(cone);
            });

            const star = new THREE.Mesh(new THREE.OctahedronGeometry(1.5, 0), toonMat(0xfacc15));
            star.position.y = 21;
            treeGroup.add(star);
            scene.add(treeGroup);

            // Scatter Pines, Snowmen, and Gift Crates across the 5000x5000 map
            const pineTrunkGeo = new THREE.CylinderGeometry(0.8, 1.2, 6, 7);
            const pineLeafGeo = new THREE.ConeGeometry(5.2, 13, 8);
            const trunkMat = toonMat(0x6b3e26);
            const leafMat = toonMat(0x166534);

            for (let i = 0; i < 240; i++) {
                const angle = (i * 2.39996) % (Math.PI * 2);
                const radius = 55 + Math.sqrt(i / 240) * (MAP_HALF_SIZE - 260);
                const tx = Math.cos(angle) * radius;
                const tz = Math.sin(angle) * radius;

                const pine = new THREE.Group();
                pine.position.set(tx, 0, tz);

                const pTrunk = new THREE.Mesh(pineTrunkGeo, trunkMat);
                pTrunk.position.y = 3;
                const pLeaves = new THREE.Mesh(pineLeafGeo, leafMat);
                pLeaves.position.y = 11.5;
                pine.add(pTrunk, pLeaves);
                scene.add(pine);
            }

            // Giant Toilets at the 4 Edges of the 5000x5000 Map (-2420 / +2420)
            const edgeCoord = MAP_HALF_SIZE - 85;
            createToiletMesh(0, -edgeCoord);
            createToiletMesh(0, edgeCoord);
            createToiletMesh(-edgeCoord, 0);
            createToiletMesh(edgeCoord, 0);

            // Snow Particles
            const snowCount = 1400;
            const snowPositions = new Float32Array(snowCount * 3);
            for (let i = 0; i < snowCount; i++) {
                snowPositions[i * 3] = (Math.random() - 0.5) * 320;
                snowPositions[i * 3 + 1] = Math.random() * 140;
                snowPositions[i * 3 + 2] = (Math.random() - 0.5) * 320;
            }
            const snowGeo = new THREE.BufferGeometry();
            snowGeo.setAttribute('position', new THREE.BufferAttribute(snowPositions, 3));
            const snowMat = new THREE.PointsMaterial({ color: 0xffffff, size: 1.4, transparent: true, opacity: 0.85 });
            snowPoints = new THREE.Points(snowGeo, snowMat);
            scene.add(snowPoints);

            // Local Character
            rebuildLocalPlayerMesh();
            syncCosmeticsUI();
        }

        // =========================================================================
        // REMOTE PLAYERS (MULTIPLAYER)
        // =========================================================================
        function updateRemotePlayer(pid, data) {
            let entry = remotePlayers.get(pid);
            const remoteCosm = data.cosmetics || cosmetics;

            if (!entry) {
                const built = buildToonCharacter(remoteCosm);
                scene.add(built.root);
                entry = {
                    ...built,
                    group: built.root,
                    cosKey: JSON.stringify(remoteCosm)
                };
                remotePlayers.set(pid, entry);
            } else {
                const nextKey = JSON.stringify(remoteCosm);
                if (entry.cosKey !== nextKey) {
                    const pos = entry.group.position.clone();
                    scene.remove(entry.group);
                    const rebuilt = buildToonCharacter(remoteCosm);
                    rebuilt.root.position.copy(pos);
                    scene.add(rebuilt.root);
                    entry = {
                        ...rebuilt,
                        group: rebuilt.root,
                        cosKey: nextKey
                    };
                    remotePlayers.set(pid, entry);
                }
            }

            if (typeof data.x === 'number' && typeof data.y === 'number' && typeof data.z === 'number') {
                entry.group.position.lerp(new THREE.Vector3(data.x, data.y, data.z), 0.35);
            }
            if (typeof data.yaw === 'number') {
                entry.group.rotation.y = data.yaw;
            }
            if (entry.jaw) {
                const openVal = data.talking ? Math.max(0.15, data.mouthOpen || 0.6) : 0;
                entry.jaw.rotation.x = openVal * 0.42;
            }
            const swing = data.moving ? Math.sin(performance.now() * 0.012) * 0.55 : 0;
            if (entry.leftLeg) entry.leftLeg.rotation.x = swing;
            if (entry.rightLeg) entry.rightLeg.rotation.x = -swing;
            if (entry.leftArm) entry.leftArm.rotation.x = -swing * 0.8;
            if (entry.rightArm) entry.rightArm.rotation.x = swing * 0.8;
        }

        function removeRemotePlayer(pid) {
            const entry = remotePlayers.get(pid);
            if (entry && entry.group && scene) {
                scene.remove(entry.group);
            }
            remotePlayers.delete(pid);
            updateOnlineCountUI();
        }

        // =========================================================================
        // VOICE CHAT / LIP-SYNC
        // =========================================================================
        async function toggleMicrophone() {
            if (micEnabled) {
                micEnabled = false;
                if (micStream) {
                    micStream.getTracks().forEach((t) => t.stop());
                    micStream = null;
                }
                document.getElementById('hud-mic-btn').textContent = '🎤 Mic: OFF';
                showToast('Microphone Off');
                return;
            }

            try {
                if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
                    showToast('Mic unsupported — use Hold Talk (T)');
                    return;
                }
                micStream = await navigator.mediaDevices.getUserMedia({ audio: true, video: false });
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                audioCtx = audioCtx || new AudioContextClass();
                if (audioCtx.state === 'suspended') {
                    await audioCtx.resume();
                }
                const src = audioCtx.createMediaStreamSource(micStream);
                analyser = audioCtx.createAnalyser();
                analyser.fftSize = 256;
                src.connect(analyser);
                micEnabled = true;
                document.getElementById('hud-mic-btn').textContent = '🎤 Mic: ON';
                showToast('Microphone Active — Speak to move mouth!');
            } catch (err) {
                console.warn('Mic permission denied or unavailable:', err);
                showToast('Mic blocked — use Hold Talk (T)');
            }
        }

        function updateLipSync(nowSec) {
            let level = 0;

            if (micEnabled && analyser) {
                const bins = new Uint8Array(analyser.frequencyBinCount);
                analyser.getByteFrequencyData(bins);
                let sum = 0;
                for (let i = 0; i < bins.length; i++) sum += bins[i];
                const avg = sum / bins.length;
                if (avg > 14) {
                    level = Math.min(1, (avg - 12) / 55);
                }
            }

            if (holdTalking) {
                const wave = 0.55 + 0.45 * Math.sin(nowSec * 18);
                level = Math.max(level, wave);
            }

            isTalking = level > 0.08;
            mouthOpenAmount += (level - mouthOpenAmount) * 0.35;

            if (jawMesh) {
                jawMesh.rotation.x = mouthOpenAmount * 0.44;
            }
        }

        // =========================================================================
        // GAMEPLAY & ANIMATION LOOP
        // =========================================================================
        function triggerToiletRespawn() {
            if (playerState.flushing) return;
            playerState.flushing = true;
            playerState.flushTimer = 1.0;
            showToast('🚽 FLUSHED! Respawning at Plaza...');
        }

        function updatePlayerMovement(dt) {
            if (!playerGroup) return;

            if (playerState.flushing) {
                playerState.flushTimer -= dt;
                playerState.y -= 18 * dt;
                playerGroup.rotation.y += 14 * dt;
                playerGroup.position.set(playerState.x, playerState.y, playerState.z);
                if (playerState.flushTimer <= 0) {
                    playerState.flushing = false;
                    playerState.x = 0;
                    playerState.y = 0;
                    playerState.z = 0;
                    playerState.vx = 0;
                    playerState.vy = 0;
                    playerState.vz = 0;
                    playerState.yaw = 0;
                    playerGroup.position.set(0, 0, 0);
                    playerGroup.rotation.set(0, 0, 0);
                }
                return;
            }

            let forwardInput = 0;
            let rightInput = 0;
            if (inGame) {
                if (keysPressed.has('KeyW') || keysPressed.has('ArrowUp')) forwardInput += 1;
                if (keysPressed.has('KeyS') || keysPressed.has('ArrowDown')) forwardInput -= 1;
                if (keysPressed.has('KeyD') || keysPressed.has('ArrowRight')) rightInput += 1;
                if (keysPressed.has('KeyA') || keysPressed.has('ArrowLeft')) rightInput -= 1;
            }

            const speed = 26;
            const moveLen = Math.hypot(forwardInput, rightInput);
            playerState.moving = moveLen > 0.01;

            if (playerState.moving) {
                const nf = forwardInput / moveLen;
                const nr = rightInput / moveLen;
                const sinY = Math.sin(orbitYaw);
                const cosY = Math.cos(orbitYaw);

                const worldX = sinY * nf + cosY * nr;
                const worldZ = cosY * nf - sinY * nr;

                playerState.vx = worldX * speed;
                playerState.vz = worldZ * speed;
                playerState.yaw = Math.atan2(worldX, worldZ);
            } else {
                playerState.vx *= 0.8;
                playerState.vz *= 0.8;
            }

            if (inGame && (keysPressed.has('Space')) && playerState.onGround) {
                playerState.vy = 16.5;
                playerState.onGround = false;
                playerState.jumping = true;
            }

            // Gravity
            playerState.vy -= 38 * dt;
            playerState.x += playerState.vx * dt;
            playerState.y += playerState.vy * dt;
            playerState.z += playerState.vz * dt;

            // Clamp inside 5000x5000 bounds
            const limit = MAP_HALF_SIZE - 20;
            playerState.x = Math.max(-limit, Math.min(limit, playerState.x));
            playerState.z = Math.max(-limit, Math.min(limit, playerState.z));

            if (playerState.y <= 0) {
                playerState.y = 0;
                playerState.vy = 0;
                playerState.onGround = true;
                playerState.jumping = false;
            }

            // Check Edge Toilets
            for (let i = 0; i < toilets.length; i++) {
                const t = toilets[i];
                const dist = Math.hypot(playerState.x - t.x, playerState.z - t.z);
                if (dist < TOILET_TRIGGER_RADIUS) {
                    triggerToiletRespawn();
                    break;
                }
            }

            playerGroup.position.set(playerState.x, playerState.y, playerState.z);
            playerGroup.rotation.y = playerState.yaw;

            // Limb & Breathing Animation
            const nowSec = performance.now() * 0.001;
            const legSwing = playerState.moving ? Math.sin(nowSec * 12) * 0.65 : 0;
            if (leftLeg) leftLeg.rotation.x = legSwing;
            if (rightLeg) rightLeg.rotation.x = -legSwing;
            if (leftArm) leftArm.rotation.x = -legSwing * 0.85 + Math.sin(nowSec * 3) * 0.05;
            if (rightArm) rightArm.rotation.x = legSwing * 0.85 - Math.sin(nowSec * 3) * 0.05;
            if (headGroup) headGroup.position.y = 3.25 + Math.sin(nowSec * 2.6) * 0.05;

            const posBadge = document.getElementById('hud-pos-badge');
            if (posBadge) {
                posBadge.textContent = `${Math.round(playerState.x)}, ${Math.round(playerState.z)}`;
            }
        }

        function updateCamera() {
            if (!camera) return;

            if (cameraMode === 'first' && inGame) {
                camera.position.set(playerState.x, playerState.y + 3.45, playerState.z);
                const lookX = playerState.x + Math.sin(orbitYaw) * Math.cos(orbitPitch) * 20;
                const lookY = playerState.y + 3.45 + Math.sin(orbitPitch) * 20;
                const lookZ = playerState.z + Math.cos(orbitYaw) * Math.cos(orbitPitch) * 20;
                camera.lookAt(lookX, lookY, lookZ);
            } else {
                const targetX = playerState.x;
                const targetY = playerState.y + 2.5;
                const targetZ = playerState.z;

                const camX = targetX - Math.sin(orbitYaw) * Math.cos(orbitPitch) * orbitDistance;
                const camY = Math.max(1.2, targetY + Math.sin(orbitPitch) * orbitDistance);
                const camZ = targetZ - Math.cos(orbitYaw) * Math.cos(orbitPitch) * orbitDistance;

                camera.position.set(camX, camY, camZ);
                camera.lookAt(targetX, targetY, targetZ);
            }

            if (snowPoints) {
                snowPoints.position.set(playerState.x, 0, playerState.z);
            }
        }

        let lastFrameTime = performance.now();
        function animate() {
            requestAnimationFrame(animate);
            try {
                const now = performance.now();
                const dt = Math.min(0.05, (now - lastFrameTime) * 0.001);
                lastFrameTime = now;

                updatePlayerMovement(dt);
                updateLipSync(now * 0.001);
                updateCamera();

                if (snowPoints) {
                    const posAttr = snowPoints.geometry.getAttribute('position');
                    for (let i = 1; i < posAttr.count * 3; i += 3) {
                        posAttr.array[i] -= 18 * dt;
                        if (posAttr.array[i] < 0) posAttr.array[i] = 140;
                    }
                    posAttr.needsUpdate = true;
                }

                if (renderer && scene && camera) {
                    renderer.render(scene, camera);
                }
            } catch (err) {
                console.error('Frame error:', err);
            }
        }

        // =========================================================================
        // ROOM CODE & EVENT BINDINGS
        // =========================================================================
        function generateRoomCode() {
            const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
            let code = '';
            for (let i = 0; i < 6; i++) {
                code += chars[Math.floor(Math.random() * chars.length)];
            }
            return code;
        }

        async function enterRoom(rawCode, isHost) {
            const cleanCode = (rawCode || '').trim().toUpperCase().replace(/[^A-Z0-9]/g, '').slice(0, 6);
            if (!cleanCode) {
                showToast('Enter a valid room code or click HOST');
                return;
            }

            activeRoomCode = cleanCode;
            const roomBadge = document.getElementById('hud-room-badge');
            const roomCodeSpan = document.getElementById('hud-room-code');
            if (roomBadge && roomCodeSpan) {
                roomCodeSpan.textContent = activeRoomCode;
                roomBadge.classList.remove('hidden');
                roomBadge.classList.add('flex');
            }

            startGame();

            const mp = window.multiplayerAPI || multiplayerAPI;
            if (mp && typeof mp.joinRoom === 'function') {
                await mp.joinRoom(activeRoomCode);
                if (mp.hasCloud) {
                    showToast(isHost ? `Hosting Room ${activeRoomCode}` : `Joined Room ${activeRoomCode}`);
                } else {
                    showToast(`Entered Room ${activeRoomCode} (Standalone Mode)`);
                }
            }
            updateOnlineCountUI();
        }

        function leaveRoom() {
            const mp = window.multiplayerAPI || multiplayerAPI;
            if (mp && typeof mp.leaveRoom === 'function') {
                mp.leaveRoom();
            }
            activeRoomCode = null;
            const roomBadge = document.getElementById('hud-room-badge');
            if (roomBadge) {
                roomBadge.classList.add('hidden');
                roomBadge.classList.remove('flex');
            }
            updateOnlineCountUI();
            showToast('Left Room');
        }

        function bindUIEvents() {
            document.getElementById('skip-intro-btn')?.addEventListener('click', dismissIntro);
            document.getElementById('play-solo-btn')?.addEventListener('click', startGame);
            document.getElementById('hud-menu-btn')?.addEventListener('click', openMainMenu);

            document.getElementById('menu-host-btn')?.addEventListener('click', () => {
                const code = generateRoomCode();
                const input = document.getElementById('menu-room-input');
                if (input) input.value = code;
                enterRoom(code, true);
            });

            document.getElementById('menu-join-btn')?.addEventListener('click', () => {
                const input = document.getElementById('menu-room-input');
                enterRoom(input ? input.value : '', false);
            });

            document.getElementById('hud-copy-code-btn')?.addEventListener('click', () => {
                if (!activeRoomCode) return;
                const helper = document.createElement('textarea');
                helper.value = activeRoomCode;
                document.body.appendChild(helper);
                helper.select();
                try {
                    document.execCommand('copy');
                    showToast(`Copied Code: ${activeRoomCode}`);
                } catch (e) {
                    showToast(`Room Code: ${activeRoomCode}`);
                }
                document.body.removeChild(helper);
            });

            document.getElementById('hud-leave-room-btn')?.addEventListener('click', leaveRoom);

            // Species buttons
            document.querySelectorAll('.species-btn').forEach((btn) => {
                btn.addEventListener('click', () => {
                    cosmetics.species = btn.dataset.species;
                    syncCosmeticsUI();
                    rebuildLocalPlayerMesh();
                });
            });

            // Hat buttons
            document.querySelectorAll('.hat-btn').forEach((btn) => {
                btn.addEventListener('click', () => {
                    cosmetics.hat = btn.dataset.hat;
                    syncCosmeticsUI();
                    rebuildLocalPlayerMesh();
                });
            });

            // Shell toggles
            const toggleShell = () => {
                cosmetics.shellOn = !cosmetics.shellOn;
                syncCosmeticsUI();
                if (shellMesh) shellMesh.visible = cosmetics.shellOn;
            };
            document.getElementById('menu-shell-toggle')?.addEventListener('click', toggleShell);
            document.getElementById('hud-shell-btn')?.addEventListener('click', toggleShell);

            // Scarf & Back cycles
            document.getElementById('cycle-scarf-btn')?.addEventListener('click', () => {
                cosmetics.scarfIdx = (cosmetics.scarfIdx + 1) % scarfPresets.length;
                syncCosmeticsUI();
                rebuildLocalPlayerMesh();
            });

            document.getElementById('cycle-back-btn')?.addEventListener('click', () => {
                cosmetics.backIdx = (cosmetics.backIdx + 1) % backPresets.length;
                syncCosmeticsUI();
                rebuildLocalPlayerMesh();
            });

            // HUD quick controls
            const toggleCam = () => {
                cameraMode = cameraMode === 'third' ? 'first' : 'third';
                applyCameraMode();
            };
            document.getElementById('hud-cam-btn')?.addEventListener('click', toggleCam);

            document.getElementById('hud-species-btn')?.addEventListener('click', () => {
                const idx = speciesList.indexOf(cosmetics.species);
                cosmetics.species = speciesList[(idx + 1) % speciesList.length];
                syncCosmeticsUI();
                rebuildLocalPlayerMesh();
            });

            document.getElementById('hud-mic-btn')?.addEventListener('click', toggleMicrophone);

            const talkBtn = document.getElementById('hud-talk-btn');
            if (talkBtn) {
                const startTalk = (e) => {
                    e.preventDefault();
                    holdTalking = true;
                };
                const stopTalk = () => {
                    holdTalking = false;
                };
                talkBtn.addEventListener('mousedown', startTalk);
                talkBtn.addEventListener('touchstart', startTalk, { passive: false });
                window.addEventListener('mouseup', stopTalk);
                window.addEventListener('touchend', stopTalk);
            }

            // Touch D-Pad & Jump
            document.querySelectorAll('.touch-key').forEach((btn) => {
                const keyCode = btn.dataset.key;
                if (!keyCode) return;
                const press = (e) => {
                    e.preventDefault();
                    keysPressed.add(keyCode);
                };
                const release = () => {
                    keysPressed.delete(keyCode);
                };
                btn.addEventListener('touchstart', press, { passive: false });
                btn.addEventListener('touchend', release);
                btn.addEventListener('touchcancel', release);
                btn.addEventListener('mousedown', press);
                btn.addEventListener('mouseup', release);
            });

            // Keyboard controls
            window.addEventListener('keydown', (e) => {
                if (document.activeElement && document.activeElement.tagName === 'INPUT') return;
                keysPressed.add(e.code);
                if (e.code === 'KeyV' && inGame) {
                    toggleCam();
                }
                if (e.code === 'KeyT' && inGame) {
                    holdTalking = true;
                }
            });

            window.addEventListener('keyup', (e) => {
                keysPressed.delete(e.code);
                if (e.code === 'KeyT') {
                    holdTalking = false;
                }
            });

            // Pointer look orbit
            const canvas = document.getElementById('game-canvas');
            canvas.addEventListener('pointerdown', (e) => {
                isDraggingLook = true;
                dragMoved = false;
                lastPointerX = e.clientX;
                lastPointerY = e.clientY;
            });

            window.addEventListener('pointermove', (e) => {
                if (!isDraggingLook) return;
                const dx = e.clientX - lastPointerX;
                const dy = e.clientY - lastPointerY;
                if (Math.abs(dx) > 2 || Math.abs(dy) > 2) dragMoved = true;
                lastPointerX = e.clientX;
                lastPointerY = e.clientY;

                orbitYaw -= dx * 0.0065;
                orbitPitch = Math.max(-0.35, Math.min(1.15, orbitPitch + dy * 0.0055));
            });

            window.addEventListener('pointerup', () => {
                isDraggingLook = false;
            });

            window.addEventListener('resize', () => {
                try {
                    if (!camera || !renderer) return;
                    camera.aspect = window.innerWidth / window.innerHeight;
                    camera.updateProjectionMatrix();
                    renderer.setSize(window.innerWidth, window.innerHeight);
                } catch (err) {
                    console.error('Resize error:', err);
                }
            });
        }

        // Boot
        bindUIEvents();
        try {
            initScene();
            animate();
        } catch (err) {
            console.error('Game initialization error:', err);
        }

        setTimeout(() => {
            if (!introDismissed) {
                dismissIntro();
            }
        }, 2600);
    </script>

    <!-- Cloud Multiplayer Module (Activates when Firebase environment variables are injected) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, onSnapshot, collection, deleteDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        const appId = typeof __app_id !== 'undefined' && __app_id ? __app_id : 'hexforge-winter-sandbox';
        let db = null;
        let auth = null;
        let authReady = false;

        function getPlayerDocRef(code, uid) {
            return doc(db, 'artifacts', appId, 'public', 'data', `room_${code}`, uid);
        }

        function getRoomCollectionRef(code) {
            return collection(db, 'artifacts', appId, 'public', 'data', `room_${code}`);
        }

        async function initCloudAuth() {
            if (typeof __firebase_config === 'undefined' || !__firebase_config) {
                return;
            }
            try {
                const firebaseConfig = typeof __firebase_config === 'string' ? JSON.parse(__firebase_config) : __firebase_config;
                if (!firebaseConfig || !firebaseConfig.apiKey) return;

                const app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);

                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }

                onAuthStateChanged(auth, (user) => {
                    if (user) {
                        currentUserId = user.uid;
                        window.currentUserId = user.uid;
                        authReady = true;
                        if (window.multiplayerAPI) {
                            window.multiplayerAPI.hasCloud = Boolean(db && authReady);
                        }
                        const statusEl = document.getElementById('menu-cloud-status');
                        if (statusEl && window.multiplayerAPI?.hasCloud) {
                            statusEl.textContent = 'Cloud Room Sync Ready';
                        }
                    }
                });

                if (auth.currentUser) {
                    currentUserId = auth.currentUser.uid;
                    window.currentUserId = auth.currentUser.uid;
                    authReady = true;
                }
            } catch (err) {
                console.warn('Cloud multiplayer skipped:', err);
            }
        }

        window.multiplayerAPI = {
            ready: true,
            hasCloud: false,
            async joinRoom(code) {
                if (!authReady && typeof __firebase_config !== 'undefined' && __firebase_config) {
                    await initCloudAuth();
                }
                this.hasCloud = Boolean(db && authReady);
                if (!this.hasCloud || !auth.currentUser) {
                    updateOnlineCountUI();
                    return;
                }

                currentUserId = auth.currentUser.uid;
                window.currentUserId = auth.currentUser.uid;

                if (unsubscribeRoom) {
                    try { unsubscribeRoom(); } catch (e) {}
                    unsubscribeRoom = null;
                }
                if (syncInterval) {
                    clearInterval(syncInterval);
                    syncInterval = null;
                }

                const pushState = async () => {
                    if (!auth.currentUser || !db || !activeRoomCode) return;
                    try {
                        await setDoc(getPlayerDocRef(activeRoomCode, currentUserId), {
                            uid: currentUserId,
                            x: playerState.x,
                            y: playerState.y,
                            z: playerState.z,
                            yaw: playerState.yaw,
                            moving: playerState.moving,
                            jumping: playerState.jumping,
                            talking: isTalking,
                            mouthOpen: mouthOpenAmount,
                            cosmetics: { ...cosmetics },
                            updatedAt: Date.now()
                        }, { merge: true });
                    } catch (err) {
                        console.warn('Sync write failed:', err);
                    }
                };

                await pushState();
                syncInterval = setInterval(pushState, 120);

                unsubscribeRoom = onSnapshot(
                    getRoomCollectionRef(code),
                    (snapshot) => {
                        const now = Date.now();
                        snapshot.docChanges().forEach((change) => {
                            const data = change.doc.data();
                            const pid = change.doc.id;
                            if (!pid || pid === currentUserId) return;

                            if (change.type === 'removed' || !data || (now - (data.updatedAt || 0) > 10000)) {
                                removeRemotePlayer(pid);
                                return;
                            }

                            updateRemotePlayer(pid, data);
                        });
                        updateOnlineCountUI();
                    },
                    (error) => {
                        console.warn('Room listener error:', error);
                    }
                );
            },
            leaveRoom() {
                const codeToLeave = activeRoomCode;
                if (unsubscribeRoom) {
                    try { unsubscribeRoom(); } catch (e) {}
                    unsubscribeRoom = null;
                }
                if (syncInterval) {
                    clearInterval(syncInterval);
                    syncInterval = null;
                }
                if (db && auth && auth.currentUser && codeToLeave) {
                    deleteDoc(getPlayerDocRef(codeToLeave, auth.currentUser.uid)).catch(() => {});
                }
                remotePlayers.forEach((p) => {
                    if (p.group && scene) scene.remove(p.group);
                });
                remotePlayers.clear();
                updateOnlineCountUI();
            }
        };
        multiplayerAPI = window.multiplayerAPI;

        initCloudAuth().then(() => {
            if (window.multiplayerAPI) {
                window.multiplayerAPI.hasCloud = Boolean(db && authReady);
            }
        });
    </script>
</body>
</html>
