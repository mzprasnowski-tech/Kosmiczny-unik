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