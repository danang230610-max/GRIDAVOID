<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>GRIDAVOID - SMK PGRI 2 JOMBANG</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap" rel="stylesheet">
    
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <style>
        :root {
            --neon-blue: #00d2ff;
            --neon-green: #00ff88;
            --neon-red: #ff0055;
            --neon-gold: #ffcc00;
            --bg-dark: #020202;
            --glass: rgba(0, 210, 255, 0.05);
            --glass-border: rgba(0, 210, 255, 0.2);
        }

        body { margin: 0; background: var(--bg-dark); display: flex; justify-content: center; align-items: center; height: 100vh; font-family: 'Orbitron', sans-serif; color: white; overflow: hidden; touch-action: none; }
        
        #game-container { 
            position: relative; 
            border: 1px solid var(--glass-border); 
            border-radius: 20px; 
            box-shadow: 0 0 50px rgba(0,0,0,1), inset 0 0 20px rgba(0,210,255,0.1); 
            overflow: hidden;
            background: #000;
            width: 400px;
            height: 600px;
        }

        #game-container::after {
            content: ""; position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.1) 50%);
            background-size: 100% 4px; pointer-events: none; z-index: 100;
        }

        canvas { background: #000; display: block; filter: contrast(1.2) brightness(1.1) saturate(1.1); width: 100%; height: 100%; }

        #agent-tag {
            position: absolute; top: 25px; left: 25px; z-index: 180;
            display: flex; flex-direction: column; align-items: flex-start;
            pointer-events: none; border-left: 2px solid var(--neon-blue); padding-left: 10px;
        }
        .tag-label { font-size: 8px; color: var(--neon-blue); letter-spacing: 2px; }
        #active-nickname { font-size: 14px; color: #fff; text-shadow: 0 0 10px var(--neon-blue); text-transform: uppercase; }

        .modal { 
            position: absolute; top: 0; left: 0; width: 100%; height: 100%; 
            background: rgba(0, 5, 10, 0.85);
            display: flex; flex-direction: column; justify-content: center; align-items: center; 
            z-index: 200; text-align: center; backdrop-filter: blur(15px);
            transition: all 0.5s ease;
        }

        .hidden { opacity: 0; pointer-events: none; transform: scale(1.1); }

        #nickInput {
            background: rgba(255,255,255,0.05); border: 1px solid var(--neon-blue);
            color: white; padding: 15px; font-family: 'Orbitron'; text-align: center;
            margin: 20px 0; width: 220px; outline: none; border-radius: 4px;
            letter-spacing: 2px;
        }

        h1 { font-size: 42px; font-weight: 700; color: #fff; text-shadow: 0 0 10px var(--neon-blue), 0 0 30px var(--neon-blue); margin: 0; letter-spacing: 8px; animation: pulseGlow 2s infinite; }
        .text-eliminated { font-size: 28px; letter-spacing: 12px; color: var(--neon-red); text-shadow: 0 0 15px var(--neon-red); }

        @keyframes pulseGlow {
            0%, 100% { text-shadow: 0 0 10px var(--neon-blue), 0 0 20px var(--neon-blue); }
            50% { text-shadow: 0 0 20px var(--neon-blue), 0 0 40px var(--neon-blue), 0 0 60px var(--neon-blue); }
        }

        .school-tag { color: var(--neon-green); font-size: 10px; letter-spacing: 4px; margin-bottom: 30px; opacity: 0.8; border-bottom: 1px solid var(--neon-green); padding-bottom: 5px; }
        .btn-list { display: flex; flex-direction: column; gap: 12px; width: 260px; margin-top: 20px; }
        
        button.main-btn { 
            position: relative; padding: 14px; font-size: 11px; cursor: pointer; 
            border: 1px solid var(--glass-border); background: var(--glass); 
            color: white; border-radius: 4px; transition: all 0.3s;
            text-transform: uppercase; letter-spacing: 3px; font-family: 'Orbitron';
            overflow: hidden;
        }

        button.main-btn:hover { background: rgba(0, 210, 255, 0.15); border-color: var(--neon-blue); box-shadow: 0 0 15px rgba(0, 210, 255, 0.4); transform: translateY(-2px); }

        /* MODIFIKASI BAGIAN PANDUAN AGAR RAPI */
        .guide-content {
            text-align: left;
            width: 85%;
            background: rgba(255, 255, 255, 0.03);
            padding: 15px;
            border-radius: 12px;
            border: 1px solid var(--glass-border);
            margin: 15px 0;
            max-height: 350px;
            overflow-y: auto;
        }
        .guide-item {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 12px;
            padding-bottom: 8px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }
        .guide-item:last-child { border-bottom: none; margin-bottom: 0; }
        .guide-icon {
            font-size: 22px;
            min-width: 35px;
            text-align: center;
            filter: drop-shadow(0 0 5px rgba(255,255,255,0.2));
        }
        .guide-text { font-size: 10px; line-height: 1.4; flex: 1; color: #ccc; }
        .guide-label { font-weight: bold; display: block; margin-bottom: 2px; letter-spacing: 1px; font-size: 11px; }

        #ui-layer { position: absolute; top: 0; left: 0; width: 100%; padding: 25px; box-sizing: border-box; display: flex; justify-content: space-between; align-items: flex-start; pointer-events: none; z-index: 150; }
        .stat-box { background: rgba(0, 10, 20, 0.7); padding: 12px 20px; border-radius: 2px; border-left: 3px solid var(--neon-blue); backdrop-filter: blur(10px); }
        #shield-indicator { margin-top: 8px; font-size: 10px; color: var(--neon-green); text-transform: uppercase; letter-spacing: 2px; display: none; }

        .leaderboard-list { width: 80%; margin: 20px 0; border-top: 1px solid var(--glass-border); padding-top: 15px; }
        .leader-item { display: flex; justify-content: space-between; padding: 8px 15px; background: rgba(255,255,255,0.05); margin-bottom: 5px; border-radius: 4px; font-size: 14px; border-right: 2px solid var(--neon-blue); }
        .leader-rank { color: var(--neon-gold); font-weight: bold; }

        .char-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 15px; margin: 25px 0; }
        .char-btn { font-size: 26px; background: rgba(255,255,255,0.03); border: 1px solid var(--glass-border); border-radius: 12px; padding: 12px; cursor: pointer; transition: 0.3s; }
        .selected-char { border-color: var(--neon-blue); background: rgba(0,210,255,0.1); box-shadow: 0 0 15px var(--neon-blue); transform: scale(1.1); }
        .back-link { margin-top: 15px; color: rgba(255,255,255,0.4); cursor: pointer; font-size: 11px; text-transform: uppercase; letter-spacing: 2px; }
    </style>
</head>
<body>

    <div id="game-container">
        <div id="agent-tag" class="hidden">
            <span class="tag-label">AGEN_AKTIF</span>
            <span id="active-nickname">UNKNOWN</span>
        </div>

        <div id="ui-layer" class="hidden">
            <div class="stat-box">
                <div style="font-size: 9px; color: var(--neon-blue); letter-spacing: 2px;">SKOR_DATA</div>
                <div id="scoreText" style="font-size: 24px; color: #fff; font-weight: bold;">0</div>
                <div id="shield-indicator">🛡️ Perisai Aktif</div>
            </div>
            <button id="pause-btn" style="pointer-events: auto; background: none; border: 1px solid var(--glass-border); color: #fff; width: 40px; height: 40px; border-radius: 50%; cursor:pointer;" onclick="togglePause()">II</button>
        </div>

        <canvas id="gameCanvas"></canvas>

        <div id="loginMenu" class="modal">
            <div class="school-tag">PAGE: SMK PGRI 2 JOMBANG</div>
            <h1 style="font-size: 24px;">AKSES SISTEM</h1>
            <p style="font-size: 10px; color: #888; margin-top: 10px;">MASUKKAN IDENTITAS ANDA, PEMAIN</p>
            <input type="text" id="nickInput" maxlength="12" placeholder="NAMA KODE..." autocomplete="off">
            <button class="main-btn" onclick="confirmIdentity()">Masuk Grid</button>
        </div>

        <div id="lobbyMenu" class="modal hidden">
            <div class="school-tag">PAGE: SMK PGRI 2 JOMBANG</div>
            <h1>GRIDAVOID</h1>
            <div id="localBestDisplay" style="font-size: 10px; color: var(--neon-gold); margin-bottom: 15px; letter-spacing: 2px;">
                SKOR TERBAIK: <span id="bestScoreVal">0</span>
            </div>
            <div class="btn-list">
                <button class="main-btn" onclick="showScreen('difficultyMenu')">Mulai Misi</button>
                <button class="main-btn" onclick="showScreen('leaderboardMenu')">Papan Skor</button>
                <button class="main-btn" onclick="showScreen('guideMenu')">Cara Bermain</button>
                <button class="main-btn" onclick="showScreen('settingMenu')">Pilih Hero</button>
            </div>
        </div>

        <div id="guideMenu" class="modal hidden">
            <h1 style="font-size: 28px;">PANDUAN</h1>
            <div class="guide-content">
                <div class="guide-item">
                    <div class="guide-icon" style="font-size: 18px; color: var(--neon-blue);">🎮</div>
                    <div class="guide-text">
                        <span class="guide-label" style="color: var(--neon-blue);">MISI UTAMA</span>
                        Gunakan tombol arah atau A/D untuk menghindari benda yang jatuh.
                    </div>
                </div>

                <div class="guide-item">
                    <div class="guide-icon">🛡️</div>
                    <div class="guide-text">
                        <span class="guide-label" style="color: var(--neon-green);">PERISAI</span>
                        Melindungi Anda dari 1 benturan. Aktif otomatis saat diambil.
                    </div>
                </div>

                <div class="guide-item">
                    <div class="guide-icon">⭐</div>
                    <div class="guide-text">
                        <span class="guide-label" style="color: var(--neon-gold);">BINTANG EMAS</span>
                        Bonus +5 poin dan meningkatkan pengganda skor (Combo).
                    </div>
                </div>

                <div class="guide-item">
                    <div class="guide-icon">👾</div>
                    <div class="guide-text">
                        <span class="guide-label" style="color: var(--neon-red);">ZIGZAG</span>
                        Musuh berbahaya dengan pola gerakan liar ke kiri dan kanan.
                    </div>
                </div>

                <div class="guide-item">
                    <div class="guide-icon" style="font-size: 18px;">🔥</div>
                    <div class="guide-text">
                        <span class="guide-label">SISTEM COMBO</span>
                        Hindari musuh berturut-turut untuk melipatgandakan perolehan skor!
                    </div>
                </div>
            </div>
            <div class="back-link" onclick="showScreen('lobbyMenu')">[ Kembali Ke Lobi ]</div>
        </div>

        <div id="leaderboardMenu" class="modal hidden">
            <h1 style="font-size: 28px;">PLAYER TERBAIK</h1>
            <div id="leaderboardContainer" class="leaderboard-list"></div>
            <div class="back-link" onclick="showScreen('lobbyMenu')">[ Kembali ]</div>
        </div>

        <div id="difficultyMenu" class="modal hidden">
            <h1 style="font-size: 28px;">PILIH LEVEL</h1>
            <div class="btn-list">
                <button class="main-btn" style="border-color:var(--neon-green); color:var(--neon-green);" onclick="startGame(0.02, 4)">Pemula (Rookie)</button>
                <button class="main-btn" onclick="startGame(0.04, 6)">Elit (Elite)</button>
                <button class="main-btn" style="border-color:var(--neon-red); color:var(--neon-red);" onclick="startGame(0.08, 10)">Pro (Expert)</button>
            </div>
            <div class="back-link" onclick="showScreen('lobbyMenu')">[ Kembali ]</div>
        </div>

        <div id="settingMenu" class="modal hidden">
            <h1 style="font-size: 28px;">PILIH UNIT</h1>
            <div class="char-grid">
                <button class="char-btn selected-char" onclick="selectHero('🤖', this)">🤖</button>
                <button class="char-btn" onclick="selectHero('🚀', this)">🚀</button>
                <button class="char-btn" onclick="selectHero('👾', this)">👾</button>
                <button class="char-btn" onclick="selectHero('🦊', this)">🦊</button>
            </div>
            <button class="main-btn" onclick="showScreen('lobbyMenu')">Konfirmasi</button>
        </div>

        <div id="pauseMenu" class="modal hidden">
            <h1 style="font-size: 32px;">MISI DITUNDA</h1>
            <div class="btn-list">
                <button class="main-btn" onclick="togglePause()">Lanjutkan</button>
                <button class="main-btn" style="border-color:var(--neon-red); color:var(--neon-red);" onclick="showScreen('lobbyMenu')">Batalkan Misi</button>
            </div>
        </div>

        <div id="gameOverMenu" class="modal hidden">
            <h1 class="text-eliminated">TERELIMINASI</h1>
            <p style="letter-spacing: 3px; font-size: 11px; margin-top: 15px; color: rgba(255,255,255,0.6);">SKOR AKHIR</p>
            <h2 id="finalScore" style="font-size: 54px; margin: 5px 0; color: #fff;">0</h2>
            <div id="syncStatus" style="color: var(--neon-gold); font-size: 9px; margin-bottom: 10px;">MENYINKRONKAN KE CLOUD...</div>
            <div class="btn-list">
                <button class="main-btn" onclick="restartGame()" style="border-color: var(--neon-green); color: var(--neon-green);">Coba Lagi</button>
                <button class="main-btn" onclick="showScreen('lobbyMenu')">Menu Utama</button>
            </div>
        </div>
    </div>

    <script>
        // --- FIREBASE SETUP ---
        const firebaseConfig = {
            databaseURL: "https://gridavoid-default-rtdb.asia-southeast1.firebasedatabase.app/"
        };
        firebase.initializeApp(firebaseConfig);
        const database = firebase.database();

        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");
        canvas.width = 400; canvas.height = 600;

        let nickname = "";
        let gameState = "LOGIN", score = 0;
        let enemies = [], powerups = [], stars = [], particles = [];
        let diffSpawn = 0.02, diffSpeed = 4, distortion = 0, shakeTime = 0;
        let hasShield = false, shieldPulse = 0, gridOffset = 0;
        let combo = 0, comboTimer = 0, playerTrails = [];

        const player = { x: 180, y: 520, w: 40, h: 40, speed: 9, icon: "🤖" };
        const keys = {};

        // --- DATA MANAGEMENT ---
        function saveGameData() {
            const gameData = { lastNickname: nickname, lastHero: player.icon };
            localStorage.setItem('gridAvoid_session', JSON.stringify(gameData));
        }

        function loadGameData() {
            const savedData = localStorage.getItem('gridAvoid_session');
            if (savedData) {
                const data = JSON.parse(savedData);
                if (data.lastNickname) document.getElementById('nickInput').value = data.lastNickname;
                if (data.lastHero) {
                    player.icon = data.lastHero;
                    updateHeroSelectionUI(data.lastHero);
                }
            }
            document.getElementById('bestScoreVal').innerText = localStorage.getItem('gridAvoid_highScore') || 0;
        }

        function updateHeroSelectionUI(icon) {
            document.querySelectorAll('.char-btn').forEach(btn => {
                if(btn.innerText === icon) btn.classList.add('selected-char');
                else btn.classList.remove('selected-char');
            });
        }

        // --- CORE ENGINE ---
        for(let i=0; i<60; i++) stars.push({x: Math.random()*canvas.width, y: Math.random()*canvas.height, s: Math.random()*2+1, sp: Math.random()*3+1});

        window.addEventListener("keydown", e => keys[e.code] = true);
        window.addEventListener("keyup", e => keys[e.code] = false);

        function confirmIdentity() {
            const input = document.getElementById('nickInput').value.trim();
            nickname = input || "AGEN_" + Math.floor(Math.random()*999);
            document.getElementById('active-nickname').innerText = nickname;
            document.getElementById('agent-tag').classList.remove('hidden');
            saveGameData();
            showScreen('lobbyMenu');
        }

        function updateLeaderboard(finalScore) {
            if(finalScore <= 0) return;
            let localBest = localStorage.getItem('gridAvoid_highScore') || 0;
            if (finalScore > parseInt(localBest)) localStorage.setItem('gridAvoid_highScore', finalScore);

            database.ref('leaderboard').push({
                name: nickname.toUpperCase(),
                score: finalScore,
                timestamp: Date.now()
            }).then(() => {
                document.getElementById('syncStatus').innerText = "COBA LAGI LEK";
            }).catch(() => {
                document.getElementById('syncStatus').innerText = "MODE OFFLINE (SIMPAN LOKAL)";
            });
        }

        function displayLeaderboard() {
            const container = document.getElementById('leaderboardContainer');
            container.innerHTML = '<div style="color:var(--neon-blue); font-size:10px;">MENGAKSES DATA CLOUD...</div>';
            database.ref('leaderboard').orderByChild('score').limitToLast(5).once('value', (snapshot) => {
                const board = [];
                snapshot.forEach((child) => { board.push(child.val()); });
                board.reverse();
                container.innerHTML = '';
                if(board.length === 0) {
                    container.innerHTML = '<div style="color:gray; font-size:12px;">BELUM ADA DATA</div>';
                    return;
                }
                board.forEach((entry, index) => {
                    const item = document.createElement('div');
                    item.className = 'leader-item';
                    item.innerHTML = `<span><span class="leader-rank">#${index+1}</span> ${entry.name}</span><span style="color:white;">${entry.score} PTS</span>`;
                    container.appendChild(item);
                });
            });
        }

        function showScreen(id) {
            document.querySelectorAll('.modal').forEach(m => m.classList.add('hidden'));
            const target = document.getElementById(id);
            if(target) target.classList.remove('hidden');
            
            if(id === 'leaderboardMenu') displayLeaderboard();
            if(id === 'lobbyMenu') {
                gameState = "LOBBY";
                document.getElementById('ui-layer').classList.add('hidden');
                document.getElementById('agent-tag').classList.remove('hidden');
                document.getElementById('bestScoreVal').innerText = localStorage.getItem('gridAvoid_highScore') || 0;
            }
        }

        function selectHero(icon, btn) {
            player.icon = icon;
            updateHeroSelectionUI(icon);
            saveGameData();
        }

        function createParticle(x, y, color) {
            for(let i=0; i<3; i++) {
                particles.push({ x: x, y: y, vx: (Math.random()-0.5)*2, vy: Math.random()*2, life: 1, color: color, size: Math.random()*3 });
            }
        }

        function drawNeonGrid() {
            ctx.strokeStyle = "rgba(0, 210, 255, 0.15)"; ctx.lineWidth = 1;
            gridOffset = (gridOffset + 2) % 40;
            for (let y = gridOffset; y < canvas.height; y += 40) { ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(canvas.width, y); ctx.stroke(); }
            for (let x = 0; x <= canvas.width; x += 40) { ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, canvas.height); ctx.stroke(); }
        }

        function togglePause() {
            if (gameState === "PLAYING") { gameState = "PAUSED"; showScreen('pauseMenu'); }
            else if (gameState === "PAUSED") { gameState = "PLAYING"; document.getElementById('pauseMenu').classList.add('hidden'); }
        }

        function startGame(sp, speed) {
            diffSpawn = sp; diffSpeed = speed;
            score = 0; enemies = []; powerups = []; particles = []; hasShield = false; 
            distortion = 2; shakeTime = 0; combo = 0; playerTrails = [];
            player.x = 180; gameState = "PLAYING";
            document.getElementById('scoreText').innerText = "0";
            document.querySelectorAll('.modal').forEach(m => m.classList.add('hidden'));
            document.getElementById('ui-layer').classList.remove('hidden');
            document.getElementById('agent-tag').classList.add('hidden');
        }

        function restartGame() { startGame(diffSpawn, diffSpeed); }

        function update() {
            stars.forEach(s => { s.y += s.sp; if(s.y > canvas.height) s.y = -10; });
            if (gameState !== "PLAYING") return;

            playerTrails.push({x: player.x, y: player.y});
            if(playerTrails.length > 20) playerTrails.shift();

            if(comboTimer > 0) comboTimer--; else combo = 0;
            let currentSpeed = diffSpeed + (Math.floor(score / 15) * 0.6);

            createParticle(player.x + 20, player.y + 35, "rgba(0, 210, 255, 0.3)");
            particles.forEach((p, i) => { p.x += p.vx; p.y += p.vy; p.life -= 0.02; if(p.life <= 0) particles.splice(i, 1); });

            if (keys["ArrowLeft"] || keys["KeyA"]) player.x -= player.speed;
            if (keys["ArrowRight"] || keys["KeyD"]) player.x += player.speed;
            player.x = Math.max(0, Math.min(canvas.width - player.w, player.x));

            if (Math.random() < diffSpawn) {
                let type = Math.random() > 0.85 ? 'zigzag' : 'normal';
                enemies.push({ x: Math.random()*370, y: -50, w: 30, h: 30, sp: currentSpeed + Math.random()*2, type: type, angle: 0 });
            }
            if (Math.random() < 0.005) enemies.push({x: Math.random()*370, y: -50, w: 30, h: 30, sp: currentSpeed + 6, type: 'gold'});
            if (Math.random() < 0.002 && !hasShield) powerups.push({x: Math.random()*370, y: -50});

            powerups.forEach((p, i) => {
                p.y += 3;
                if (player.x < p.x+30 && player.x+player.w > p.x && player.y < p.y+30 && player.y+player.h > p.y) {
                    hasShield = true; powerups.splice(i, 1); distortion = 15;
                }
            });

            for (let i = enemies.length - 1; i >= 0; i--) {
                let e = enemies[i]; e.y += e.sp;
                if(e.type === 'zigzag') { e.angle += 0.1; e.x += Math.sin(e.angle) * 3; }

                if (player.x < e.x+25 && player.x+player.w > e.x && player.y < e.y+25 && player.y+player.h > e.y) {
                    if (hasShield) {
                        hasShield = false; enemies.splice(i, 1); distortion = 20; shakeTime = 12; combo = 0;
                        for(let j=0; j<15; j++) createParticle(e.x, e.y, "#00ff88");
                    } else {
                        gameState = "GAMEOVER"; distortion = 40; shakeTime = 25;
                        updateLeaderboard(score);
                        document.getElementById('finalScore').innerText = score;
                        showScreen('gameOverMenu');
                        document.getElementById('ui-layer').classList.add('hidden');
                    }
                }
                if (e.y > canvas.height) { 
                    combo++; comboTimer = 100;
                    let multi = combo > 15 ? 3 : (combo > 5 ? 2 : 1);
                    score += (e.type === 'gold' ? 5 : 1) * multi; 
                    enemies.splice(i, 1); 
                    document.getElementById('scoreText').innerText = score; 
                }
            }
            if (distortion > 2) distortion *= 0.92; else distortion = 2;
            document.getElementById('shield-indicator').style.display = hasShield ? 'block' : 'none';
        }

        function drawLayer(off, col) {
            ctx.save(); ctx.translate(off, 0); ctx.globalCompositeOperation = "screen"; ctx.fillStyle = col;
            ctx.font = "40px Arial"; ctx.textAlign = "center";
            ctx.fillText(player.icon, player.x + 20, player.y + 35);
            enemies.forEach(e => {
                ctx.save(); ctx.translate(e.x + 15, e.y + 15);
                if(e.type === 'gold') { ctx.font = "30px Arial"; ctx.fillText("⭐", 0, 10); } 
                else {
                    let trail = ctx.createLinearGradient(0, 0, 0, -30);
                    trail.addColorStop(0, col); trail.addColorStop(1, "transparent");
                    ctx.fillStyle = trail; ctx.beginPath(); ctx.moveTo(-8, 0); ctx.lineTo(0, -35); ctx.lineTo(8, 0); ctx.fill();
                    ctx.fillStyle = "#222"; ctx.beginPath(); ctx.arc(0, 0, 10, 0, Math.PI*2); ctx.fill();
                    ctx.fillStyle = col; ctx.beginPath(); ctx.arc(-2, -2, 3, 0, Math.PI*2); ctx.fill();
                }
                ctx.restore();
            });
            powerups.forEach(p => { ctx.font = "30px Arial"; ctx.fillText("🛡️", p.x + 15, p.y + 25); });
            ctx.restore();
        }

        function draw() {
            ctx.save();
            if (shakeTime > 0) { ctx.translate(Math.random()*6-3, Math.random()*6-3); shakeTime--; }
            ctx.fillStyle = "#000"; ctx.fillRect(0, 0, canvas.width, canvas.height);
            drawNeonGrid();
            ctx.fillStyle = "rgba(255, 255, 255, 0.4)";
            stars.forEach(s => ctx.fillRect(s.x, s.y, s.s, s.s + (gameState === "PLAYING" ? 12 : 0)));
            
            if(gameState === "PLAYING") {
                ctx.save();
                ctx.globalCompositeOperation = 'lighter';
                playerTrails.forEach((t, i) => {
                    let ratio = i / playerTrails.length;
                    ctx.globalAlpha = ratio * 0.5;
                    ctx.shadowBlur = 15 * ratio; ctx.shadowColor = "#00d2ff";
                    ctx.font = "40px Arial"; ctx.textAlign = "center";
                    ctx.fillText(player.icon, t.x + 20, t.y + 35);
                });
                ctx.restore();
                if(combo > 1) {
                    ctx.fillStyle = combo > 15 ? "#ffcc00" : (combo > 5 ? "#00ff88" : "#fff");
                    ctx.font = "bold 14px Orbitron"; ctx.textAlign = "center";
                    ctx.fillText("X" + combo, player.x + 20, player.y - 15);
                }
            }
            particles.forEach(p => { ctx.globalAlpha = p.life; ctx.fillStyle = p.color; ctx.fillRect(p.x, p.y, p.size, p.size); });
            ctx.globalAlpha = 1;

            if (gameState !== "LOBBY" && gameState !== "LOGIN") {
                drawLayer(-distortion, "#ff0055"); drawLayer(distortion, "#00d2ff"); drawLayer(0, "#00ff88");
                if (hasShield) {
                    shieldPulse += 0.1; ctx.beginPath();
                    ctx.arc(player.x+20, player.y+20, 35 + Math.sin(shieldPulse)*5, 0, Math.PI*2);
                    ctx.strokeStyle = "rgba(0, 255, 136, 0.6)"; ctx.lineWidth = 3; ctx.stroke();
                }
            }
            ctx.restore();
            update(); requestAnimationFrame(draw);
        }

        window.onload = loadGameData;
        draw();
    </script>
</body>
</html>
