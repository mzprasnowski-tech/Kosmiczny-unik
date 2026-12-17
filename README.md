<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Kosmiczny Unik</title>
    <link rel="manifest" href="manifest.json">
    <style>
        * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
        html, body { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background: #05060a; color: white; font-family: 'Segoe UI', sans-serif; touch-action: none; }
        canvas { display: block; width: 100%; height: 100%; }
        #ui { position: absolute; top: 20px; left: 20px; right: 20px; display: flex; justify-content: space-between; font-size: 20px; font-weight: bold; pointer-events: none; text-shadow: 0 0 10px #00d2ff; }
        .modal { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); text-align: center; background: rgba(10, 15, 28, 0.92); padding: 30px; border-radius: 16px; border: 2px solid #00d2ff; box-shadow: 0 0 25px rgba(0, 210, 255, 0.4); width: 85%; max-width: 340px; }
        h1 { margin: 0 0 10px; font-size: 26px; color: #00d2ff; letter-spacing: 1px; }
        p { margin: 8px 0; font-size: 18px; color: #d0d8e8; }
        button { background: linear-gradient(45deg, #00d2ff, #0072ff); color: white; border: none; padding: 15px 30px; font-size: 18px; font-weight: bold; border-radius: 10px; cursor: pointer; margin-top: 20px; width: 100%; box-shadow: 0 4px 15px rgba(0, 114, 255, 0.4); }
        button:active { transform: scale(0.96); }
    </style>
</head>
<body>
    <div id="ui">
        <div>Wynik: <span id="score">0</span></div>
        <div>Rekord: <span id="bestScore">0</span></div>
    </div>

    <div id="startScreen" class="modal">
        <h1>KOSMICZNY UNIK</h1>
        <p>Przesuwaj palcem po ekranie, aby omijać asteroidy.</p>
        <button onclick="startGame()">START GRY</button>
    </div>

    <div id="gameOver" class="modal" style="display: none;">
        <h1 style="color: #ff4b2b;">KONIEC GRY</h1>
        <p>Twój wynik: <span id="finalScore">0</span></p>
        <p>Najlepszy wynik: <span id="finalBest">0</span></p>
        <button onclick="startGame()">ZAGRAJ PONOWNIE</button>
    </div>

    <canvas id="gameCanvas"></canvas>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreEl = document.getElementById('score');
        const bestScoreEl = document.getElementById('bestScore');
        const startScreenEl = document.getElementById('startScreen');
        const gameOverEl = document.getElementById('gameOver');
        const finalScoreEl = document.getElementById('finalScore');
        const finalBestEl = document.getElementById('finalBest');

        let score = 0;
        let bestScore = localStorage.getItem('kosmicznyUnikBest') || 0;
        bestScoreEl.innerText = bestScore;

        let isRunning = false;
        let asteroids = [];
        let stars = [];
        let spawnTimer = null;
        let speedMultiplier = 1;

        const player = { x: 0, y: 0, w: 42, h: 52 };

        function resizeCanvas() {
            canvas.width = window.innerWidth || document.documentElement.clientWidth;
            canvas.height = window.innerHeight || document.documentElement.clientHeight;
            player.y = canvas.height - 110;
            if (!isRunning) {
                player.x = canvas.width / 2 - player.w / 2;
            }
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        // Gwiazdy w tle
        for (let i = 0; i < 60; i++) {
            stars.push({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height,
                size: Math.random() * 2 + 0.5,
                speed: Math.random() * 1.5 + 0.5
            });
        }

        function movePlayer(clientX) {
            if (!isRunning) return;
            player.x = clientX - player.w / 2;
            if (player.x < 5) player.x = 5;
            if (player.x + player.w > canvas.width - 5) player.x = canvas.width - player.w - 5;
        }

        window.addEventListener('touchstart', e => {
            if (isRunning && e.touches.length > 0) movePlayer(e.touches[0].clientX);
        }, { passive: true });

        window.addEventListener('touchmove', e => {
            if (isRunning && e.touches.length > 0) movePlayer(e.touches[0].clientX);
        }, { passive: true });

        window.addEventListener('mousemove', e => {
            if (isRunning && e.buttons === 1) movePlayer(e.clientX);
        });

        function spawnAsteroid() {
            if (!isRunning) return;
            const size = Math.random() * 38 + 26;
            asteroids.push({
                x: Math.random() * (canvas.width - size),
                y: -size - 10,
                size: size,
                speed: (Math.random() * 3 + 3.2) * speedMultiplier
            });
            const nextSpawn = Math.max(260, 780 - score * 6);
            spawnTimer = setTimeout(spawnAsteroid, nextSpawn);
        }

        function drawPlayer() {
            // Płomień silnika
            ctx.fillStyle = '#ff9900';
            ctx.beginPath();
            ctx.moveTo(player.x + player.w * 0.3, player.y + player.h);
            ctx.lineTo(player.x + player.w * 0.5, player.y + player.h + (Math.random() * 15 + 8));
            ctx.lineTo(player.x + player.w * 0.7, player.y + player.h);
            ctx.fill();

            // Kadłub statku
            ctx.fillStyle = '#00d2ff';
            ctx.beginPath();
            ctx.moveTo(player.x + player.w / 2, player.y);
            ctx.lineTo(player.x + player.w, player.y + player.h);
            ctx.lineTo(player.x + player.w / 2, player.y + player.h - 10);
            ctx.lineTo(player.x, player.y + player.h);
            ctx.closePath();
            ctx.fill();
        }

        function update() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Rysowanie gwiazd
            ctx.fillStyle = '#ffffff';
            stars.forEach(s => {
                s.y += s.speed * (isRunning ? speedMultiplier : 0.4);
                if (s.y > canvas.height) { s.y = 0; s.x = Math.random() * canvas.width; }
                ctx.globalAlpha = 0.6;
                ctx.fillRect(s.x, s.y, s.size, s.size);
            });
            ctx.globalAlpha = 1;

            drawPlayer();

            if (!isRunning) {
                requestAnimationFrame(update);
                return;
            }

            // Asteroidy i kolizje
            for (let i = asteroids.length - 1; i >= 0; i--) {
                let a = asteroids[i];
                a.y += a.speed;

                ctx.fillStyle = '#ff4b2b';
                ctx.beginPath();
                ctx.arc(a.x + a.size / 2, a.y + a.size / 2, a.size / 2, 0, Math.PI * 2);
                ctx.fill();

                ctx.strokeStyle = '#ff8e72';
                ctx.lineWidth = 2;
                ctx.stroke();

                // Uczciwy hitbox (lekko mniejszy niż grafika)
                const hitMargin = a.size * 0.18;
                if (player.x + 6 < a.x + a.size - hitMargin &&
                    player.x + player.w - 6 > a.x + hitMargin &&
                    player.y + 8 < a.y + a.size - hitMargin &&
                    player.y + player.h - 6 > a.y + hitMargin) {
                    endGame();
                    break;
                }

                if (a.y > canvas.height) {
                    asteroids.splice(i, 1);
                    score++;
                    scoreEl.innerText = score;
                    speedMultiplier += 0.012;
                }
            }

            requestAnimationFrame(update);
        }

        function startGame() {
            resizeCanvas();
            clearTimeout(spawnTimer);
            score = 0;
            speedMultiplier = 1;
            asteroids = [];
            player.x = canvas.width / 2 - player.w / 2;
            scoreEl.innerText = '0';
            startScreenEl.style.display = 'none';
            gameOverEl.style.display = 'none';
            isRunning = true;
            spawnAsteroid();
        }

        function endGame() {
            isRunning = false;
            clearTimeout(spawnTimer);
            if (score > bestScore) {
                bestScore = score;
                localStorage.setItem('kosmicznyUnikBest', bestScore);
                bestScoreEl.innerText = bestScore;
            }
            finalScoreEl.innerText = score;
            finalBestEl.innerText = bestScore;
            gameOverEl.style.display = 'block';
        }

        update();
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Kosmiczny Unik</title>
    <style>
        body { margin: 0; overflow: hidden; background: #090a0f; color: white; font-family: sans-serif; touch-action: none; }
        canvas { display: block; }
        #ui { position: absolute; top: 20px; left: 20px; font-size: 24px; font-weight: bold; pointer-events: none; }
        #gameOver { display: none; position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); text-align: center; background: rgba(0,0,0,0.8); padding: 30px; border-radius: 15px; border: 2px solid #00d2ff; }
        button { background: #00d2ff; border: none; padding: 15px 30px; font-size: 20px; font-weight: bold; border-radius: 8px; cursor: pointer; margin-top: 15px; }
    </style>
</head>
<body>
    <div id="ui">Wynik: <span id="score">0</span></div>
    <div id="gameOver">
        <h1>KONIEC GRY</h1>
        <p>Twój wynik: <span id="finalScore">0</span></p>
        <button onclick="resetGame()">ZAGRAJ PONOWNIE</button>
    </div>
    <canvas id="gameCanvas"></canvas>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreEl = document.getElementById('score');
        const gameOverEl = document.getElementById('gameOver');
        const finalScoreEl = document.getElementById('finalScore');

        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        let score = 0;
        let isGameOver = false;
        let player = { x: canvas.width / 2 - 20, y: canvas.height - 100, w: 40, h: 50, color: '#00d2ff' };
        let asteroids = [];
        let speedMultiplier = 1;

        // Sterowanie dotykiem i myszką
        function movePlayer(clientX) {
            if (!isGameOver) {
                player.x = clientX - player.w / 2;
                if (player.x < 0) player.x = 0;
                if (player.x + player.w > canvas.width) player.x = canvas.width - player.w;
            }
        }
        window.addEventListener('touchmove', e => movePlayer(e.touches[0].clientX));
        window.addEventListener('mousemove', e => { if(e.buttons === 1) movePlayer(e.clientX); });

        function spawnAsteroid() {
            if (isGameOver) return;
            const size = Math.random() * 40 + 25;
            asteroids.push({
                x: Math.random() * (canvas.width - size),
                y: -size,
                size: size,
                speed: (Math.random() * 3 + 3) * speedMultiplier
            });
            setTimeout(spawnAsteroid, Math.max(250, 800 - score * 5));
        }

        function update() {
            if (isGameOver) return;
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Rysowanie statku (trójkąt)
            ctx.fillStyle = player.color;
            ctx.beginPath();
            ctx.moveTo(player.x + player.w / 2, player.y);
            ctx.lineTo(player.x + player.w, player.y + player.h);
            ctx.lineTo(player.x, player.y + player.h);
            ctx.closePath();
            ctx.fill();

            // Asteroidy i kolizje
            ctx.fillStyle = '#ff4b2b';
            for (let i = asteroids.length - 1; i >= 0; i--) {
                let a = asteroids[i];
                a.y += a.speed;
                ctx.beginPath();
                ctx.arc(a.x + a.size/2, a.y + a.size/2, a.size/2, 0, Math.PI * 2);
                ctx.fill();

                // Prosta detekcja kolizji
                if (player.x < a.x + a.size * 0.8 &&
                    player.x + player.w > a.x + a.size * 0.2 &&
                    player.y < a.y + a.size * 0.8 &&
                    player.y + player.h > a.y + a.size * 0.2) {
                    endGame();
                }

                if (a.y > canvas.height) {
                    asteroids.splice(i, 1);
                    score++;
                    scoreEl.innerText = score;
                    speedMultiplier += 0.01;
                }
            }
            requestAnimationFrame(update);
        }

        function endGame() {
            isGameOver = true;
            finalScoreEl.innerText = score;
            gameOverEl.style.display = 'block';
        }

        function resetGame() {
            score = 0;
            speedMultiplier = 1;
            asteroids = [];
            isGameOver = false;
            scoreEl.innerText = '0';
            gameOverEl.style.display = 'none';
            spawnAsteroid();
            update();
        }

        spawnAsteroid();
        update();
    </script>
</body>
</html>
# Kosmiczny-unik