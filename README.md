<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🍧 Warung Es Cendol - Game Jualan</title>
    <style>
        :root {
            --cream: #fff8e7;
            --brown-dark: #5d3a1a;
            --brown: #8b5e3c;
            --brown-light: #c4956a;
            --orange-warm: #e8924f;
            --orange-soft: #f7c89c;
            --gold: #d4a853;
            --green-cendol: #5d9c3e;
            --red-gula: #b8453a;
            --white-coconut: #fef9f0;
            --pink-sweet: #f2c4b3;
            --card-bg: #fdf3e0;
            --shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', 'Poppins', sans-serif;
            background: linear-gradient(180deg, #fdf3e0 0%, #fce4c5 25%, #fad3a8 50%, #f8c794 75%, #f0b878 100%);
            background-attachment: fixed;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 10px;
            position: relative;
            overflow-x: hidden;
        }

        /* Background decorations */
        body::before {
            content: '';
            position: fixed;
            top: -50px;
            left: -50px;
            width: 200px;
            height: 200px;
            background: radial-gradient(circle, rgba(255, 200, 140, 0.4) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
        }
        body::after {
            content: '';
            position: fixed;
            bottom: -30px;
            right: -30px;
            width: 180px;
            height: 180px;
            background: radial-gradient(circle, rgba(255, 180, 120, 0.35) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
        }

        .game-container {
            background: linear-gradient(180deg, #fef9f0 0%, #fdf3e0 40%, #fbe8d0 100%);
            border-radius: 24px;
            box-shadow: 0 10px 40px rgba(90, 50, 20, 0.3), 0 0 0 4px #d4a853, 0 0 0 8px #8b5e3c;
            padding: 20px 24px;
            max-width: 750px;
            width: 100%;
            position: relative;
            z-index: 1;
            border: 3px solid #c4956a;
        }

        /* Header */
        .header {
            text-align: center;
            margin-bottom: 16px;
            position: relative;
        }
        .header .banner {
            display: inline-block;
            background: linear-gradient(135deg, #8b5e3c, #5d3a1a);
            color: #fdf3e0;
            padding: 8px 28px;
            border-radius: 50px;
            font-size: 1.6em;
            font-weight: 800;
            letter-spacing: 1px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.4);
            box-shadow: 0 4px 15px rgba(90, 40, 10, 0.4);
            position: relative;
        }
        .header .banner::after {
            content: '🍧';
            position: absolute;
            right: -18px;
            top: 50%;
            transform: translateY(-50%);
            font-size: 1.5em;
            animation: bounce-icon 0.7s ease-in-out infinite alternate;
        }
        .header .banner::before {
            content: '🧊';
            position: absolute;
            left: -18px;
            top: 50%;
            transform: translateY(-50%);
            font-size: 1.5em;
            animation: bounce-icon 0.7s ease-in-out 0.3s infinite alternate;
        }
        @keyframes bounce-icon {
            0% {
                transform: translateY(-50%) translateY(0);
            }
            100% {
                transform: translateY(-50%) translateY(-8px);
            }
        }

        .subtitle {
            color: #8b5e3c;
            font-size: 0.9em;
            margin-top: 2px;
            font-style: italic;
            letter-spacing: 0.5px;
        }

        /* Info bar */
        .info-bar {
            display: flex;
            justify-content: space-around;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 14px;
            background: rgba(139, 94, 60, 0.1);
            border-radius: 16px;
            padding: 12px 16px;
            border: 2px dashed #c4956a;
        }
        .info-item {
            text-align: center;
            min-width: 70px;
        }
        .info-label {
            font-size: 0.7em;
            color: #8b5e3c;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 600;
        }
        .info-value {
            font-size: 1.6em;
            font-weight: 800;
            color: #5d3a1a;
            line-height: 1.1;
        }
        .info-value.score {
            color: #b8453a;
        }
        .info-value.timer {
            color: #e8924f;
            transition: color 0.3s;
        }
        .info-value.timer.urgent {
            color: #d32f2f;
            animation: pulse-timer 0.6s ease-in-out infinite;
        }
        @keyframes pulse-timer {
            0%,
            100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.15);
            }
        }
        .info-value.orders {
            color: #5d9c3e;
        }

        /* Customer area */
        .customer-area {
            background: linear-gradient(135deg, #fef5e7, #fde8cd);
            border-radius: 18px;
            padding: 16px 18px;
            margin-bottom: 14px;
            text-align: center;
            border: 3px solid #e8cfa0;
            position: relative;
            min-height: 130px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            transition: all 0.4s;
        }
        .customer-area.waiting {
            border-color: #ccc;
            opacity: 0.7;
        }
        .customer-avatar {
            font-size: 4em;
            animation: float-customer 2s ease-in-out infinite;
            transition: all 0.3s;
        }
        @keyframes float-customer {
            0%,
            100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-10px);
            }
        }
        .customer-bubble {
            background: #fff;
            border-radius: 20px 20px 20px 5px;
            padding: 14px 20px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            margin-top: 8px;
            font-weight: 600;
            color: #5d3a1a;
            font-size: 0.95em;
            max-width: 90%;
            position: relative;
            border: 2px solid #f0d5a8;
            line-height: 1.4;
        }
        .customer-bubble .order-highlight {
            display: inline-block;
            background: #fde8cd;
            padding: 2px 10px;
            border-radius: 12px;
            font-weight: 700;
            color: #b8453a;
            margin: 2px 0;
        }
        .no-customer {
            color: #999;
            font-style: italic;
            font-size: 1em;
        }

        /* Preparation area */
        .prep-title {
            font-weight: 700;
            color: #5d3a1a;
            margin-bottom: 8px;
            font-size: 0.9em;
            text-align: center;
            letter-spacing: 1px;
            text-transform: uppercase;
        }
        .ingredients-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 8px;
            margin-bottom: 10px;
        }
        @media (max-width: 500px) {
            .ingredients-grid {
                grid-template-columns: repeat(3, 1fr);
            }
            .header .banner {
                font-size: 1.2em;
                padding: 6px 18px;
            }
            .game-container {
                padding: 14px 10px;
                border-radius: 16px;
            }
        }
        .ingredient-btn {
            background: #fef9f0;
            border: 3px solid #e0c9a0;
            border-radius: 14px;
            padding: 10px 6px;
            cursor: pointer;
            font-weight: 600;
            font-size: 0.78em;
            color: #5d3a1a;
            transition: all 0.2s;
            text-align: center;
            position: relative;
            user-select: none;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
        }
        .ingredient-btn:hover {
            border-color: #d4a853;
            background: #fffdf5;
            transform: translateY(-3px);
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.15);
        }
        .ingredient-btn:active {
            transform: scale(0.94);
            background: #fde8cd;
            border-color: #b8453a;
        }
        .ingredient-btn.selected {
            border-color: #5d9c3e !important;
            background: #e8f5e0 !important;
            box-shadow: 0 0 0 4px rgba(93, 156, 62, 0.3);
            animation: pop-select 0.3s ease;
        }
        @keyframes pop-select {
            0% {
                transform: scale(0.9);
            }
            60% {
                transform: scale(1.08);
            }
            100% {
                transform: scale(1);
            }
        }
        .ingredient-icon {
            font-size: 2em;
            display: block;
            margin-bottom: 3px;
        }
        .ingredient-name {
            font-size: 0.85em;
            line-height: 1.2;
        }

        /* Preview & Serve */
        .serve-area {
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
            justify-content: center;
            margin-bottom: 8px;
        }
        .preview-glass {
            background: linear-gradient(180deg, #fffef9 0%, #fef5e7 60%, #fde8cd 100%);
            border: 3px solid #c4956a;
            border-radius: 12px 12px 20px 20px;
            padding: 10px 16px;
            min-width: 140px;
            text-align: center;
            font-size: 0.85em;
            color: #5d3a1a;
            font-weight: 500;
            box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.05);
            min-height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-direction: column;
            gap: 2px;
        }
        .preview-glass .glass-icon {
            font-size: 2.5em;
        }
        .btn-serve {
            background: linear-gradient(135deg, #e8924f, #d4702a);
            color: #fff;
            border: none;
            border-radius: 50px;
            padding: 14px 28px;
            font-size: 1em;
            font-weight: 700;
            cursor: pointer;
            letter-spacing: 1px;
            box-shadow: 0 6px 18px rgba(180, 80, 30, 0.4);
            transition: all 0.25s;
            text-transform: uppercase;
        }
        .btn-serve:hover {
            background: linear-gradient(135deg, #f5a564, #e08038);
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(180, 80, 30, 0.5);
        }
        .btn-serve:active {
            transform: scale(0.94);
        }
        .btn-serve:disabled {
            background: #ccc;
            cursor: not-allowed;
            box-shadow: none;
            color: #999;
        }
        .btn-reset-small {
            background: transparent;
            border: 2px solid #c4956a;
            color: #8b5e3c;
            border-radius: 50px;
            padding: 6px 14px;
            cursor: pointer;
            font-weight: 600;
            font-size: 0.8em;
            transition: all 0.2s;
        }
        .btn-reset-small:hover {
            background: #fde8cd;
        }

        /* Feedback */
        .feedback {
            text-align: center;
            font-weight: 700;
            font-size: 1em;
            min-height: 28px;
            transition: all 0.3s;
            margin-top: 4px;
        }
        .feedback.success {
            color: #5d9c3e;
            animation: pop-feedback 0.5s ease;
        }
        .feedback.error {
            color: #d32f2f;
            animation: shake 0.4s ease;
        }
        @keyframes pop-feedback {
            0% {
                transform: scale(0.5);
                opacity: 0;
            }
            70% {
                transform: scale(1.2);
            }
            100% {
                transform: scale(1);
                opacity: 1;
            }
        }
        @keyframes shake {
            0%,
            100% {
                transform: translateX(0);
            }
            25% {
                transform: translateX(-8px);
            }
            50% {
                transform: translateX(8px);
            }
            75% {
                transform: translateX(-5px);
            }
        }

        /* Game Over overlay */
        .overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.65);
            z-index: 100;
            justify-content: center;
            align-items: center;
        }
        .overlay.show {
            display: flex;
        }
        .overlay-card {
            background: #fef9f0;
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            max-width: 420px;
            width: 90%;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.4);
            border: 4px solid #d4a853;
        }
        .overlay-card h2 {
            color: #5d3a1a;
            font-size: 1.8em;
            margin-bottom: 8px;
        }
        .overlay-card .final-score {
            font-size: 3em;
            font-weight: 800;
            color: #b8453a;
        }
        .overlay-card button {
            background: linear-gradient(135deg, #e8924f, #c9702a);
            color: #fff;
            border: none;
            padding: 12px 30px;
            border-radius: 50px;
            font-size: 1.1em;
            font-weight: 700;
            cursor: pointer;
            margin-top: 16px;
            letter-spacing: 1px;
            transition: all 0.2s;
        }
        .overlay-card button:hover {
            transform: scale(1.05);
            box-shadow: 0 8px 20px rgba(180, 80, 30, 0.5);
        }

        /* Celebration particles */
        .particles-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 200;
        }
        .particle {
            position: absolute;
            font-size: 1.5em;
            animation: particle-fall 1.5s ease-out forwards;
            pointer-events: none;
        }
        @keyframes particle-fall {
            0% {
                opacity: 1;
                transform: translateY(0) rotate(0deg) scale(1);
            }
            100% {
                opacity: 0;
                transform: translateY(400px) rotate(720deg) scale(0.2);
            }
        }

        .streak-badge {
            display: inline-block;
            background: #ffd700;
            color: #5d3a1a;
            padding: 4px 10px;
            border-radius: 20px;
            font-weight: 700;
            font-size: 0.8em;
            animation: glow-streak 1s ease-in-out infinite;
        }
        @keyframes glow-streak {
            0%,
            100% {
                box-shadow: 0 0 8px rgba(255, 200, 0, 0.6);
            }
            50% {
                box-shadow: 0 0 20px rgba(255, 180, 0, 1);
            }
        }
    </style>
</head>
<body>

    <div class="game-container">
        <!-- Header -->
        <div class="header">
            <div class="banner">Warung Es Cendol</div>
            <div class="subtitle">🍧 Sajikan pesanan pelanggan dengan tepat! 🍧</div>
        </div>

        <!-- Info Bar -->
        <div class="info-bar">
            <div class="info-item">
                <div class="info-label">⏱️ Timer</div>
                <div class="info-value timer" id="timerDisplay">2:00</div>
            </div>
            <div class="info-item">
                <div class="info-label">⭐ Skor</div>
                <div class="info-value score" id="scoreDisplay">0</div>
            </div>
            <div class="info-item">
                <div class="info-label">📦 Pesanan</div>
                <div class="info-value orders" id="ordersServed">0</div>
            </div>
            <div class="info-item" id="streakContainer" style="display:none;">
                <div class="info-label">🔥 Streak</div>
                <div class="info-value" style="font-size:1.2em;" id="streakDisplay">0</div>
            </div>
        </div>

        <!-- Customer Area -->
        <div class="customer-area" id="customerArea">
            <div class="customer-avatar" id="customerAvatar">👨‍🦰</div>
            <div class="customer-bubble" id="customerBubble">
                <span class="no-customer">Menunggu pelanggan...</span>
            </div>
        </div>

        <!-- Preparation Area -->
        <div class="prep-title">🧑‍🍳 Pilih Bahan untuk Meracik Es Cendol:</div>
        <div class="ingredients-grid" id="ingredientsGrid">
            <!-- Generated by JS -->
        </div>

        <!-- Serve Area -->
        <div class="serve-area">
            <div class="preview-glass" id="previewGlass">
                <span class="glass-icon">🥛</span>
                <span style="font-size:0.8em;color:#999;">Gelas kosong</span>
            </div>
            <button class="btn-serve" id="btnServe" disabled>🍹 Sajikan!</button>
            <button class="btn-reset-small" id="btnClear">↩ Batal</button>
        </div>

        <!-- Feedback -->
        <div class="feedback" id="feedback"></div>
    </div>

    <!-- Game Over Overlay -->
    <div class="overlay" id="gameOverOverlay">
        <div class="overlay-card">
            <h2>⏰ Waktu Habis!</h2>
            <p style="color:#8b5e3c;">Total pesanan tersaji:</p>
            <div class="final-score" id="finalOrders">0</div>
            <p style="color:#8b5e3c;">Skor Akhir: <strong id="finalScore">0</strong></p>
            <button id="btnRestart">🔁 Main Lagi</button>
        </div>
    </div>

    <!-- Particles Container -->
    <div class="particles-container" id="particlesContainer"></div>

    <script>
        (function() {
            // --- GAME DATA ---
            const INGREDIENTS = [
                { id: 'cendol', name: 'Cendol Hijau', icon: '🍏', color: '#5d9c3e' },
                { id: 'santan', name: 'Santan Gurih', icon: '🥥', color: '#fef9f0' },
                { id: 'gula_merah', name: 'Gula Merah', icon: '🍯', color: '#b8453a' },
                { id: 'es_batu', name: 'Es Batu', icon: '🧊', color: '#c8e8f8' },
                { id: 'durian', name: 'Daging Durian', icon: '🫒', color: '#f0d060' },
                { id: 'nangka', name: 'Buah Nangka', icon: '🍈', color: '#f5c842' },
                { id: 'ketan_hitam', name: 'Ketan Hitam', icon: '🫘', color: '#3e2a47' },
                { id: 'kelapa_muda', name: 'Kelapa Muda', icon: '🧉', color: '#fefefe' },
                { id: 'susu_kental', name: 'Susu Kental', icon: '🥛', color: '#fffbe6' },
                { id: 'sirup_cocopandan', name: 'Sirup Cocopandan', icon: '🍷', color: '#e891a0' },
                { id: 'alpukat', name: 'Alpukat', icon: '🥑', color: '#6b8e4e' },
                { id: 'tapai', name: 'Tapai Ketan', icon: '🍚', color: '#f5e6c8' },
            ];

            // Menu models (combinations that form a valid "model es cendol")
            const MENU_MODELS = [
                {
                    name: 'Es Cendol Original',
                    required: ['cendol', 'santan', 'gula_merah', 'es_batu'],
                    icon: '🍧',
                    points: 10
                }, {
                    name: 'Es Cendol Durian',
                    required: ['cendol', 'santan', 'gula_merah', 'es_batu', 'durian'],
                    icon: '🍧',
                    points: 18
                }, {
                    name: 'Es Cendol Nangka',
                    required: ['cendol', 'santan', 'gula_merah', 'es_batu', 'nangka'],
                    icon: '🍧',
                    points: 16
                }, {
                    name: 'Es Cendol Ketan Hitam',
                    required: ['cendol', 'santan', 'gula_merah', 'es_batu', 'ketan_hitam'],
                    icon: '🍧',
                    points: 17
                }, {
                    name: 'Es Cendol Kelapa Muda',
                    required: ['cendol', 'santan', 'gula_merah', 'es_batu', 'kelapa_muda'],
                    icon: '🍧',
                    points: 15
                }, {
                    name: 'Es Cendol Susu',
                    required: ['cendol', 'santan', 'gula_merah', 'es_batu', 'susu_kental'],
                    icon: '🍧',
                    points: 14
                }, {
                    name: 'Es Cendol Cocopandan',
                    required: ['cendol', 'santan', 'gula_merah', 'es_batu', 'sirup_cocopandan'],
                    icon: '🍧',
                    points: 13
                }, {
                    name: 'Es Cendol Alpukat',
                    required: ['cendol', 'santan', 'gula_merah', 'es_batu', 'alpukat'],
                    icon: '🍧',
                    points: 16
                }, {
                    name: 'Es Cendol Campur Spesial',
                    required: ['cendol', 'santan', 'gula_merah', 'es_batu', 'nangka', 'kelapa_muda',
                        'susu_kental'
                    ],
                    icon: '🍨',
                    points: 25
                }, {
                    name: 'Es Cendol Tapai',
                    required: ['cendol', 'santan', 'gula_merah', 'es_batu', 'tapai'],
                    icon: '🍧',
                    points: 15
                },
            ];

            const CUSTOMER_AVATARS = ['👨‍🦰', '👩‍🦱', '👴', '👧', '👨', '👩‍🦳', '🧑', '👲', '👳‍♀️', '👨‍🦲', '👩‍🦰', '🧕'];
            const CUSTOMER_NAMES = ['Pak Budi', 'Bu Sari', 'Kakek Usman', 'Dinda', 'Mas Anto', 'Mbak Rini', 'Om Heri',
                'Tante Lina', 'Bang Joko', 'Nenek Sumi', 'Dik Rara', 'Kak Fira'
            ];

            // --- STATE ---
            let selectedIngredients = [];
            let currentOrder = null; // { model, customerName, customerAvatar }
            let score = 0;
            let ordersServed = 0;
            let streak = 0;
            let bestStreak = 0;
            let timeLeft = 120; // 2 menit = 120 detik
            let timerInterval = null;
            let gameActive = true;
            let customerWaiting = false;

            // --- DOM ELEMENTS ---
            const timerDisplay = document.getElementById('timerDisplay');
            const scoreDisplay = document.getElementById('scoreDisplay');
            const ordersServedDisplay = document.getElementById('ordersServed');
            const streakDisplay = document.getElementById('streakDisplay');
            const streakContainer = document.getElementById('streakContainer');
            const customerArea = document.getElementById('customerArea');
            const customerAvatar = document.getElementById('customerAvatar');
            const customerBubble = document.getElementById('customerBubble');
            const ingredientsGrid = document.getElementById('ingredientsGrid');
            const previewGlass = document.getElementById('previewGlass');
            const btnServe = document.getElementById('btnServe');
            const btnClear = document.getElementById('btnClear');
            const feedback = document.getElementById('feedback');
            const gameOverOverlay = document.getElementById('gameOverOverlay');
            const finalOrders = document.getElementById('finalOrders');
            const finalScore = document.getElementById('finalScore');
            const btnRestart = document.getElementById('btnRestart');
            const particlesContainer = document.getElementById('particlesContainer');

            // --- FUNCTIONS ---
            function formatTime(seconds) {
                const m = Math.floor(seconds / 60);
                const s = seconds % 60;
                return m + ':' + (s < 10 ? '0' : '') + s;
            }

            function updateUI() {
                timerDisplay.textContent = formatTime(timeLeft);
                scoreDisplay.textContent = score;
                ordersServedDisplay.textContent = ordersServed;
                streakDisplay.textContent = streak;

                if (timeLeft <= 30) {
                    timerDisplay.classList.add('urgent');
                } else {
                    timerDisplay.classList.remove('urgent');
                }
                if (streak >= 3) {
                    streakContainer.style.display = 'block';
                } else {
                    streakContainer.style.display = 'none';
                }
                updatePreviewGlass();
                updateServeButton();
            }

            function updatePreviewGlass() {
                if (selectedIngredients.length === 0) {
                    previewGlass.innerHTML =
                        '<span class="glass-icon">🥛</span><span style="font-size:0.8em;color:#999;">Gelas kosong</span>';
                } else {
                    const icons = selectedIngredients.map(id => {
                        const ing = INGREDIENTS.find(i => i.id === id);
                        return ing ? ing.icon : '❓';
                    });
                    previewGlass.innerHTML =
                        `<span class="glass-icon">🍹</span><span style="font-size:0.75em;">${icons.join(' ')}</span>`;
                }
            }

            function updateServeButton() {
                btnServe.disabled = !currentOrder || selectedIngredients.length === 0 || !gameActive;
            }

            function renderIngredients() {
                ingredientsGrid.innerHTML = '';
                INGREDIENTS.forEach(ing => {
                    const btn = document.createElement('button');
                    btn.className = 'ingredient-btn';
                    if (selectedIngredients.includes(ing.id)) {
                        btn.classList.add('selected');
                    }
                    btn.innerHTML = `<span class="ingredient-icon">${ing.icon}</span><span class="ingredient-name">${ing.name}</span>`;
                    btn.addEventListener('click', () => toggleIngredient(ing.id));
                    ingredientsGrid.appendChild(btn);
                });
            }

            function toggleIngredient(id) {
                if (!gameActive) return;
                if (selectedIngredients.includes(id)) {
                    selectedIngredients = selectedIngredients.filter(i => i !== id);
                } else {
                    selectedIngredients.push(id);
                }
                renderIngredients();
                updatePreviewGlass();
                updateServeButton();
                clearFeedback();
            }

            function clearSelection() {
                selectedIngredients = [];
                renderIngredients();
                updatePreviewGlass();
                updateServeButton();
                clearFeedback();
            }

            function clearFeedback() {
                feedback.textContent = '';
                feedback.className = 'feedback';
            }

            function setFeedback(msg, type) {
                feedback.textContent = msg;
                feedback.className = 'feedback ' + type;
                setTimeout(() => {
                    if (feedback.textContent === msg) {
                        clearFeedback();
                    }
                }, 2500);
            }

            function spawnParticles(x, y, count = 15) {
                const emojis = ['🌟', '✨', '💫', '🎉', '🍧', '🧊', '💚', '🧡', '💰', '⭐'];
                for (let i = 0; i < count; i++) {
                    const particle = document.createElement('span');
                    particle.className = 'particle';
                    particle.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                    particle.style.left = (x + (Math.random() - 0.5) * 200) + 'px';
                    particle.style.top = (y + (Math.random() - 0.5) * 80) + 'px';
                    particle.style.animationDuration = (1 + Math.random() * 1.5) + 's';
                    particle.style.fontSize = (1 + Math.random() * 2) + 'em';
                    particlesContainer.appendChild(particle);
                    setTimeout(() => particle.remove(), 1600);
                }
            }

            function getRandomMenuModel() {
                return MENU_MODELS[Math.floor(Math.random() * MENU_MODELS.length)];
            }

            function getRandomCustomer() {
                const idx = Math.floor(Math.random() * CUSTOMER_AVATARS.length);
                return {
                    avatar: CUSTOMER_AVATARS[idx],
                    name: CUSTOMER_NAMES[idx] || 'Pelanggan',
                };
            }

            function generateOrder() {
                const model = getRandomMenuModel();
                const customer = getRandomCustomer();
                currentOrder = {
                    model: model,
                    customerName: customer.name,
                    customerAvatar: customer.avatar,
                };
                customerWaiting = true;
                customerArea.classList.remove('waiting');
                customerAvatar.textContent = customer.avatar;
                customerBubble.innerHTML = `
                    <strong>${customer.name}:</strong><br>
                    "Mbak/Mas, saya pesan <span class="order-highlight">${model.icon} ${model.name}</span> ya!"
                    <br><small style="color:#8b5e3c;">(Butuh: ${model.required.map(r => {
                        const ing = INGREDIENTS.find(i => i.id === r);
                        return ing ? ing.icon : r;
                    }).join(' ')})</small>
                `;
                clearSelection();
                clearFeedback();
                updateServeButton();
                // Small animation
                customerAvatar.style.transform = 'scale(1.2)';
                setTimeout(() => { customerAvatar.style.transform = 'scale(1)'; }, 200);
            }

            function serveOrder() {
                if (!gameActive || !currentOrder || selectedIngredients.length === 0) return;

                const requiredSet = new Set(currentOrder.model.required);
                const selectedSet = new Set(selectedIngredients);

                // Check if exactly matches
                const isExactMatch =
                    requiredSet.size === selectedSet.size &&
                    [...requiredSet].every(id => selectedSet.has(id));

                if (isExactMatch) {
                    // SUCCESS!
                    const bonusPoints = Math.floor(timeLeft / 10);
                    const streakBonus = streak >= 3 ? streak * 5 : 0;
                    const totalPoints = currentOrder.model.points + bonusPoints + streakBonus;

                    score += totalPoints;
                    ordersServed++;
                    streak++;
                    if (streak > bestStreak) bestStreak = streak;

                    setFeedback(`✅ Tepat! +${totalPoints} poin (Bonus waktu: +${bonusPoints}, Streak: +${streakBonus})`,
                        'success');
                    spawnParticles(window.innerWidth / 2, window.innerHeight / 2, 20);

                    // Reset for next order
                    currentOrder = null;
                    customerWaiting = false;
                    clearSelection();
                    updateServeButton();

                    // New customer after short delay
                    customerArea.classList.add('waiting');
                    customerBubble.innerHTML = '<span class="no-customer">Pelanggan senang! 🎉 Menunggu berikutnya...</span>';
                    customerAvatar.textContent = '🙂';

                    const delay = 1000 + Math.random() * 2000;
                    setTimeout(() => {
                        if (gameActive) {
                            generateOrder();
                        }
                    }, delay);

                } else {
                    // FAIL - wrong ingredients
                    streak = 0;
                    const penalty = 5;
                    score = Math.max(0, score - penalty);
                    setFeedback(`❌ Komposisi salah! Coba lagi. -${penalty} poin. Streak reset.`, 'error');
                    // Keep the same order, just clear selection
                    clearSelection();
                    updateServeButton();
                }
                updateUI();
            }

            function timeOut() {
                gameActive = false;
                clearInterval(timerInterval);
                timerDisplay.textContent = '0:00';
                timerDisplay.classList.add('urgent');
                btnServe.disabled = true;

                // Show game over
                finalOrders.textContent = ordersServed;
                finalScore.textContent = score;
                gameOverOverlay.classList.add('show');

                customerBubble.innerHTML = '<span class="no-customer">⏰ Waktu berjualan habis!</span>';
                customerAvatar.textContent = '😴';
                customerArea.classList.add('waiting');
            }

            function restartGame() {
                // Reset state
                score = 0;
                ordersServed = 0;
                streak = 0;
                bestStreak = 0;
                timeLeft = 120;
                gameActive = true;
                customerWaiting = false;
                currentOrder = null;
                selectedIngredients = [];
                clearFeedback();

                // Reset UI
                gameOverOverlay.classList.remove('show');
                timerDisplay.classList.remove('urgent');
                customerArea.classList.remove('waiting');
                customerAvatar.textContent = '👨‍🦰';
                customerBubble.innerHTML = '<span class="no-customer">Menunggu pelanggan...</span>';
                clearSelection();
                renderIngredients();
                updateUI();
                updateServeButton();

                // Clear old timer
                if (timerInterval) clearInterval(timerInterval);

                // Start timer
                timerInterval = setInterval(() => {
                    if (!gameActive) return;
                    timeLeft--;
                    updateUI();
                    if (timeLeft <= 0) {
                        timeOut();
                    }
                }, 1000);

                // Generate first order after short delay
                setTimeout(() => {
                    if (gameActive) generateOrder();
                }, 800);
            }

            // --- EVENT LISTENERS ---
            btnServe.addEventListener('click', serveOrder);
            btnClear.addEventListener('click', clearSelection);
            btnRestart.addEventListener('click', restartGame);

            // Keyboard shortcuts
            document.addEventListener('keydown', (e) => {
                if (!gameActive) return;
                if (e.key === 'Enter' || e.key === ' ') {
                    e.preventDefault();
                    if (!btnServe.disabled) serveOrder();
                }
                if (e.key === 'Escape' || e.key === 'Backspace') {
                    e.preventDefault();
                    clearSelection();
                }
                // Number keys 1-9 for ingredients
                const num = parseInt(e.key);
                if (num >= 1 && num <= INGREDIENTS.length) {
                    e.preventDefault();
                    toggleIngredient(INGREDIENTS[num - 1].id);
                }
            });

            // --- INIT ---
            function init() {
                renderIngredients();
                updateUI();
                updateServeButton();
                if (timerInterval) clearInterval(timerInterval);
                timerInterval = setInterval(() => {
                    if (!gameActive) return;
                    timeLeft--;
                    updateUI();
                    if (timeLeft <= 0) {
                        timeOut();
                    }
                }, 1000);
                // First customer
                setTimeout(() => {
                    if (gameActive) generateOrder();
                }, 600);
            }

            init();

            console.log('🍧 Warung Es Cendol siap!');
            console.log('📋 Menu tersedia:', MENU_MODELS.map(m => m.name).join(', '));
            console.log('🕹️  Gunakan klik pada bahan, lalu tekan "Sajikan" atau Enter');
            console.log('⌨️  Shortcut: Angka 1-' + INGREDIENTS.length + ' untuk pilih bahan, Enter untuk sajikan, Esc untuk batal');
        })();
    </script>
</body>
</html>
