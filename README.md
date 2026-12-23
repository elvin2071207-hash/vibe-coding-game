<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>接金幣大作戰 | Vibe Coding Game</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; }
    body {
      background: #1a1a2e;
      color: #fff;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      overflow: hidden;
    }
    #hud {
      width: 100%;
      max-width: 400px;
      display: flex;
      justify-content: space-between;
      padding: 12px 20px;
      font-size: 20px;
      font-weight: bold;
      background: #16213e;
      border-radius: 12px 12px 0 0;
    }
    canvas {
      background: #0f3460;
      border-radius: 0 0 12px 12px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.5);
      touch-action: none;
    }
    #overlay {
      position: absolute;
      background: rgba(15, 52, 96, 0.9);
      padding: 30px;
      border-radius: 16px;
      text-align: center;
      border: 2px solid #e94560;
    }
    button {
      margin-top: 15px;
      padding: 12px 28px;
      font-size: 18px;
      font-weight: bold;
      color: #fff;
      background: #e94560;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
    button:active { transform: scale(0.95); }
  </style>
</head>
<body>
  <div id="hud">
    <span>分數: <span id="score">0</span></span>
    <span>生命: <span id="lives">❤️❤️❤️</span></span>
  </div>
  <canvas id="gameCanvas" width="360" height="520"></canvas>

  <div id="overlay">
    <h2 id="title">🪙 接金幣大作戰</h2>
    <p id="desc" style="margin-top: 10px; color: #ccc;">左右滑動接住金幣，避開炸彈！</p>
    <button onclick="startGame()">開始遊戲</button>
  </div>

  <script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const scoreEl = document.getElementById('score');
    const livesEl = document.getElementById('lives');
    const overlay = document.getElementById('overlay');

    let score = 0, lives = 3, gameRunning = false;
    let basket = { x: 140, y: 460, w: 80, h: 20 };
    let items = [];
    let spawnTimer = 0;

    function updateBasket(clientX) {
      const rect = canvas.getBoundingClientRect();
      let x = clientX - rect.left - basket.w / 2;
      if (x < 0) x = 0;
      if (x > canvas.width - basket.w) x = canvas.width - basket.w;
      basket.x = x;
    }

    canvas.addEventListener('touchmove', e => {
      e.preventDefault();
      updateBasket(e.touches[0].clientX);
    }, { passive: false });
    canvas.addEventListener('mousemove', e => {
      if (gameRunning) updateBasket(e.clientX);
    });

    function startGame() {
      score = 0; lives = 3; items = [];
      scoreEl.textContent = score;
      livesEl.textContent = '❤️❤️❤️';
      overlay.style.display = 'none';
      gameRunning = true;
      requestAnimationFrame(loop);
    }

    function gameOver() {
      gameRunning = false;
      document.getElementById('title').textContent = '💥 遊戲結束';
      document.getElementById('desc').textContent = `你的最終得分：${score} 分`;
      overlay.style.display = 'block';
    }

    function loop() {
      if (!gameRunning) return;
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // 畫籃子
      ctx.fillStyle = '#f9a826';
      ctx.beginPath();
      ctx.roundRect(basket.x, basket.y, basket.w, basket.h, 8);
      ctx.fill();

      // 產生掉落物
      spawnTimer++;
      if (spawnTimer > 35) {
        spawnTimer = 0;
        const isBomb = Math.random() < 0.25;
        items.push({
          x: Math.random() * (canvas.width - 30) + 15,
          y: -20,
          speed: 3 + Math.random() * 2 + score * 0.05,
          type: isBomb ? 'bomb' : 'coin'
        });
      }

      // 更新與繪製掉落物
      ctx.font = '26px Arial';
      ctx.textAlign = 'center';
      for (let i = items.length - 1; i >= 0; i--) {
        let it = items[i];
        it.y += it.speed;
        ctx.fillText(it.type === 'coin' ? '🪙' : '💣', it.x, it.y);

        // 碰撞偵測
        if (it.y > basket.y - 10 && it.y < basket.y + basket.h &&
            it.x > basket.x - 10 && it.x < basket.x + basket.w + 10) {
          if (it.type === 'coin') {
            score += 10;
            scoreEl.textContent = score;
          } else {
            lives--;
            livesEl.textContent = '❤️'.repeat(Math.max(0, lives));
            if (lives <= 0) return gameOver();
          }
          items.splice(i, 1);
          continue;
        }
        if (it.y > canvas.height + 20) items.splice(i, 1);
      }
      requestAnimationFrame(loop);
    }
  </script>
</body>
</html>
