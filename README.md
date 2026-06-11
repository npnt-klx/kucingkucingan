<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, shrink-to-fit=yes, viewport-fit=cover">
  <title>🐱 CYBER-KUCING 2077 - Game Pixel Cyberpunk</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
    }
    
    body {
      background: #0a0a0f;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Courier New', monospace;
      padding: 10px;
      margin: 0;
      background-image: 
        radial-gradient(circle at 30% 40%, rgba(255, 0, 128, 0.08) 0%, transparent 50%),
        radial-gradient(circle at 70% 60%, rgba(0, 255, 255, 0.08) 0%, transparent 50%);
    }

    .game-container {
      background: #12121a;
      border: 3px solid #ff00ff;
      border-radius: 20px;
      padding: 15px;
      box-shadow: 
        0 0 20px #ff00ff88,
        0 0 40px #00ffff44,
        inset 0 0 20px rgba(0,0,0,0.5);
      display: flex;
      flex-direction: column;
      align-items: center;
      max-width: 500px;
      width: 100%;
    }

    .game-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      width: 100%;
      margin-bottom: 10px;
      flex-wrap: wrap;
      gap: 8px;
    }

    .title {
      font-size: clamp(1rem, 3.5vw, 1.5rem);
      font-weight: bold;
      color: #ff00ff;
      text-shadow: 0 0 10px #ff00ff, 0 0 20px #ff00ff;
      letter-spacing: 2px;
      background: #000;
      padding: 5px 12px;
      border-radius: 8px;
      border: 2px solid #00ffff;
    }

    .score-box {
      background: #000;
      border: 2px solid #00ffff;
      border-radius: 8px;
      padding: 8px 14px;
      color: #00ffff;
      font-weight: bold;
      font-size: clamp(0.9rem, 3vw, 1.2rem);
      text-shadow: 0 0 8px #00ffff;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .lives-box {
      display: flex;
      gap: 3px;
    }

    .heart {
      font-size: 1.4rem;
      filter: drop-shadow(0 0 5px red);
    }

    canvas {
      display: block;
      width: 100%;
      height: auto;
      max-width: 400px;
      image-rendering: crisp-edges;
      image-rendering: pixelated;
      border: 3px solid #ff00ff;
      border-radius: 12px;
      box-shadow: 0 0 25px #ff00ff66;
      background: #0d0d1a;
      touch-action: manipulation;
    }

    .controls {
      display: flex;
      gap: 10px;
      margin-top: 12px;
      flex-wrap: wrap;
      justify-content: center;
      width: 100%;
    }

    .btn {
      background: #1a1a2e;
      border: 2px solid #00ffff;
      color: #00ffff;
      padding: 12px 18px;
      font-size: clamp(1rem, 3.5vw, 1.4rem);
      border-radius: 50%;
      font-weight: bold;
      cursor: pointer;
      transition: all 0.1s;
      text-shadow: 0 0 8px #00ffff;
      box-shadow: 0 0 12px #00ffff44;
      width: 55px;
      height: 55px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .btn:active {
      background: #ff00ff;
      border-color: #ff00ff;
      box-shadow: 0 0 25px #ff00ff;
      transform: scale(0.9);
      color: white;
    }

    .restart-btn {
      background: #1a1a2e;
      border: 2px solid #ff00ff;
      color: #ff00ff;
      padding: 12px 20px;
      font-size: clamp(0.9rem, 3vw, 1.1rem);
      border-radius: 25px;
      font-weight: bold;
      cursor: pointer;
      text-shadow: 0 0 8px #ff00ff;
      box-shadow: 0 0 12px #ff00ff44;
      letter-spacing: 1px;
    }

    .restart-btn:active {
      background: #ff00ff;
      color: #fff;
      box-shadow: 0 0 25px #ff00ff;
    }

    .message {
      color: #ffcc00;
      text-align: center;
      margin-top: 8px;
      font-size: clamp(0.7rem, 2.2vw, 0.9rem);
      text-shadow: 0 0 8px #ffcc00;
      min-height: 20px;
      letter-spacing: 1px;
    }

    @media (max-width: 400px) {
      .btn {
        width: 45px;
        height: 45px;
        font-size: 1.1rem;
        padding: 10px;
      }
    }
  </style>
</head>
<body>
<div class="game-container">
  <div class="game-header">
    <span class="title">🐱 CYBER-KUCING 2077</span>
    <div class="score-box">
      <span>💾</span> <span id="scoreDisplay">0</span>
    </div>
    <div class="lives-box" id="livesDisplay">
      <span class="heart">❤️</span>
      <span class="heart">❤️</span>
      <span class="heart">❤️</span>
    </div>
  </div>

  <canvas id="gameCanvas" width="400" height="400" aria-label="Game Cyberpunk Kucing Pixel"></canvas>

  <div class="message" id="messageBox">⬆️➡️⬇️⬅️  Kejar tikus cyber! 🐭</div>

  <div class="controls">
    <button class="btn" id="btnUp" aria-label="Atas">⬆️</button>
    <button class="btn" id="btnLeft" aria-label="Kiri">⬅️</button>
    <button class="btn" id="btnDown" aria-label="Bawah">⬇️</button>
    <button class="btn" id="btnRight" aria-label="Kanan">➡️</button>
  </div>

  <button class="restart-btn" id="restartButton">🔄 RESET SISTEM</button>
</div>

<script>
  (function() {
    // --- CANVAS & KONTEKS ---
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    // --- UKURAN GRID PIXEL ---
    const GRID_SIZE = 20; // 20x20 grid
    const CELL_SIZE = canvas.width / GRID_SIZE; // 20px per cell

    // --- STATE GAME ---
    let kucing = { x: 10, y: 10 };
    let tikus = { x: 15, y: 15 };

    let score = 0;
    let lives = 3;
    let gameOver = false;
    let gameWin = false;

    // Arah input (antrian)
    let nextDirection = null;
    let currentDirection = null; // 'up','down','left','right'

    // Efek partikel lucu
    let particles = [];
    let flashTimer = 0;

    // --- ELEMEN UI ---
    const scoreSpan = document.getElementById('scoreDisplay');
    const livesDiv = document.getElementById('livesDisplay');
    const messageBox = document.getElementById('messageBox');

    // --- PIXEL ART DRAWING HELPER ---
    function drawPixelArt(x, y, colorMatrix, scale = 1) {
      // colorMatrix: array 2D warna (string hex) atau null untuk transparan
      for (let row = 0; row < colorMatrix.length; row++) {
        for (let col = 0; col < colorMatrix[row].length; col++) {
          const color = colorMatrix[row][col];
          if (color) {
            ctx.fillStyle = color;
            ctx.fillRect(
              x + col * scale,
              y + row * scale,
              scale,
              scale
            );
          }
        }
      }
    }

    // --- GAMBAR KUCING PIXEL CYBERPUNK (kacamata neon, ekor) ---
    function drawKucing(gridX, gridY) {
      const px = gridX * CELL_SIZE;
      const py = gridY * CELL_SIZE;
      const s = CELL_SIZE; // 20px

      // Badan (abu-abu pixel)
      ctx.fillStyle = '#a0a0b0';
      ctx.fillRect(px + 4, py + 8, 12, 10); // badan
      // Kepala
      ctx.fillStyle = '#b8b8c8';
      ctx.fillRect(px + 5, py + 2, 10, 8);
      // Telinga
      ctx.fillStyle = '#c0c0d0';
      ctx.fillRect(px + 3, py, 4, 4);
      ctx.fillRect(px + 13, py, 4, 4);
      // Dalam telinga pink
      ctx.fillStyle = '#ff88aa';
      ctx.fillRect(px + 4, py + 1, 2, 2);
      ctx.fillRect(px + 14, py + 1, 2, 2);

      // Mata (kacamata cyber neon cyan)
      ctx.fillStyle = '#00ffff';
      ctx.fillRect(px + 6, py + 4, 3, 2);
      ctx.fillRect(px + 11, py + 4, 3, 2);
      // Sorot mata putih kecil
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(px + 7, py + 4, 1, 1);
      ctx.fillRect(px + 12, py + 4, 1, 1);

      // Hidung kecil pink
      ctx.fillStyle = '#ff6699';
      ctx.fillRect(px + 9, py + 7, 2, 1);

      // Kumis (garis pixel)
      ctx.fillStyle = '#cccccc';
      ctx.fillRect(px + 3, py + 7, 2, 1);
      ctx.fillRect(px + 15, py + 7, 2, 1);

      // Kaki
      ctx.fillStyle = '#9090a0';
      ctx.fillRect(px + 5, py + 18, 4, 2);
      ctx.fillRect(px + 11, py + 18, 4, 2);

      // Ekor (belakang, pixel neon pink)
      ctx.fillStyle = '#ff00ff';
      ctx.fillRect(px + 16, py + 12, 3, 2);
      ctx.fillRect(px + 18, py + 10, 2, 3);

      // Aksesoris cyber: antena kecil di kepala
      ctx.fillStyle = '#ff00ff';
      ctx.fillRect(px + 9, py - 1, 2, 2);
      ctx.fillStyle = '#ffff00';
      ctx.fillRect(px + 9, py - 2, 2, 1);
    }

    // --- GAMBAR TIKUS CYBER (musuh lucu) ---
    function drawTikus(gridX, gridY) {
      const px = gridX * CELL_SIZE;
      const py = gridY * CELL_SIZE;
      const s = CELL_SIZE;

      // Badan abu-abu gelap
      ctx.fillStyle = '#6b6b7a';
      ctx.fillRect(px + 5, py + 6, 10, 10);
      // Kepala
      ctx.fillStyle = '#7a7a8a';
      ctx.fillRect(px + 4, py + 2, 8, 6);
      // Telinga besar bulat
      ctx.fillStyle = '#8888aa';
      ctx.fillRect(px + 2, py, 5, 4);
      ctx.fillRect(px + 13, py, 5, 4);
      // Dalam telinga pink
      ctx.fillStyle = '#ffaacc';
      ctx.fillRect(px + 3, py + 1, 3, 2);
      ctx.fillRect(px + 14, py + 1, 3, 2);

      // Mata merah cyber (jahat)
      ctx.fillStyle = '#ff0044';
      ctx.fillRect(px + 5, py + 3, 2, 2);
      ctx.fillRect(px + 9, py + 3, 2, 2);
      // Mata putih kecil
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(px + 6, py + 3, 1, 1);
      ctx.fillRect(px + 10, py + 3, 1, 1);

      // Hidung hitam
      ctx.fillStyle = '#111';
      ctx.fillRect(px + 7, py + 6, 2, 1);

      // Gigi (putih kecil)
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(px + 7, py + 7, 1, 1);
      ctx.fillRect(px + 8, py + 7, 1, 1);

      // Kaki
      ctx.fillStyle = '#5a5a6a';
      ctx.fillRect(px + 4, py + 16, 3, 2);
      ctx.fillRect(px + 9, py + 16, 3, 2);

      // Ekor panjang
      ctx.fillStyle = '#555566';
      ctx.fillRect(px + 1, py + 9, 4, 2);
      ctx.fillRect(px, py + 10, 2, 3);

      // Topi kecil cyber (opsional)
      ctx.fillStyle = '#ffaa00';
      ctx.fillRect(px + 5, py + 1, 6, 2);
    }

    // --- PARTIKEL LUCU (bintang kecil) ---
    function spawnParticles(x, y, color) {
      for (let i = 0; i < 6; i++) {
        particles.push({
          x: x * CELL_SIZE + CELL_SIZE/2,
          y: y * CELL_SIZE + CELL_SIZE/2,
          vx: (Math.random() - 0.5) * 3,
          vy: (Math.random() - 0.5) * 3 - 1,
          life: 15,
          color: color
        });
      }
    }

    function updateParticles() {
      for (let p of particles) {
        p.x += p.vx;
        p.y += p.vy;
        p.life--;
      }
      particles = particles.filter(p => p.life > 0);
    }

    function drawParticles() {
      for (let p of particles) {
        ctx.fillStyle = p.color;
        ctx.fillRect(p.x - 1, p.y - 1, 3, 3);
      }
    }

    // --- POSISI RANDOM UNTUK TIKUS (hindari tumpuk kucing) ---
    function randomTikusPosition() {
      let newX, newY;
      do {
        newX = Math.floor(Math.random() * GRID_SIZE);
        newY = Math.floor(Math.random() * GRID_SIZE);
      } while (newX === kucing.x && newY === kucing.y);
      return { x: newX, y: newY };
    }

    // --- RESET GAME ---
    function resetGame() {
      kucing = { x: 10, y: 10 };
      tikus = randomTikusPosition();
      score = 0;
      lives = 3;
      gameOver = false;
      gameWin = false;
      nextDirection = null;
      currentDirection = null;
      particles = [];
      flashTimer = 0;
      updateUI();
      messageBox.textContent = '⬆️➡️⬇️⬅️  Kejar tikus cyber! 🐭';
    }

    // --- PERGERAKAN KUCING ---
    function moveKucing(direction) {
      if (gameOver || gameWin) return;

      let newX = kucing.x;
      let newY = kucing.y;

      switch (direction) {
        case 'up': newY--; break;
        case 'down': newY++; break;
        case 'left': newX--; break;
        case 'right': newX++; break;
        default: return;
      }

      // Cek tabrakan dinding
      if (newX < 0 || newX >= GRID_SIZE || newY < 0 || newY >= GRID_SIZE) {
        // Tabrak dinding = lucu, efek getar & kurangi live?
        flashTimer = 5;
        messageBox.textContent = '💥 Aduh! Tembok cyber! Hati-hati...';
        lives--;
        spawnParticles(kucing.x, kucing.y, '#ff0044');
        updateUI();
        if (lives <= 0) {
          gameOver = true;
          messageBox.textContent = '😿 GAME OVER! Kucingmu terjebak matrix...';
        }
        return;
      }

      // Update posisi
      kucing.x = newX;
      kucing.y = newY;

      // Cek ketemu tikus?
      if (kucing.x === tikus.x && kucing.y === tikus.y) {
        score++;
        spawnParticles(tikus.x, tikus.y, '#ffcc00');
        messageBox.textContent = '🐭✨ Dapet! Tikus cyber dilibas! +1 💾';
        tikus = randomTikusPosition();

        // Cek menang jika score cukup? (bikin seru aja)
        if (score >= 10) {
          gameWin = true;
          messageBox.textContent = '🏆 KAMU MENANG! Kucing cyber penguasa kota! 🎉';
        }
        updateUI();
      } else {
        messageBox.textContent = '🔍 Cari tikus... Gerak cepat!';
      }

      flashTimer = 0;
    }

    // --- UPDATE UI (skor, nyawa) ---
    function updateUI() {
      scoreSpan.textContent = score;

      let heartsHtml = '';
      for (let i = 0; i < 3; i++) {
        heartsHtml += i < lives ? '<span class="heart">❤️</span>' : '<span class="heart">💔</span>';
      }
      livesDiv.innerHTML = heartsHtml;
    }

    // --- GAMBAR BACKGROUND GRID CYBERPUNK ---
    function drawBackground() {
      // Grid subtle
      ctx.strokeStyle = '#1f1f3a';
      ctx.lineWidth = 0.5;
      for (let i = 0; i <= GRID_SIZE; i++) {
        ctx.beginPath();
        ctx.moveTo(i * CELL_SIZE, 0);
        ctx.lineTo(i * CELL_SIZE, canvas.height);
        ctx.stroke();
        ctx.moveTo(0, i * CELL_SIZE);
        ctx.lineTo(canvas.width, i * CELL_SIZE);
        ctx.stroke();
      }

      // Efek garis horizontal neon tipis
      ctx.strokeStyle = '#00ffff22';
      ctx.lineWidth = 1;
      for (let i = 0; i < GRID_SIZE; i += 3) {
        ctx.beginPath();
        ctx.moveTo(0, i * CELL_SIZE + 5);
        ctx.lineTo(canvas.width, i * CELL_SIZE + 5);
        ctx.stroke();
      }
    }

    // --- RENDER SEMUA ---
    function render() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Background
      drawBackground();

      // Efek flash (tabrakan)
      if (flashTimer > 0) {
        ctx.fillStyle = 'rgba(255, 0, 100, 0.3)';
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        flashTimer--;
      }

      // Gambar tikus dulu (di belakang)
      drawTikus(tikus.x, tikus.y);

      // Gambar kucing
      drawKucing(kucing.x, kucing.y);

      // Partikel
      drawParticles();

      // Overlay jika game over
      if (gameOver) {
        ctx.fillStyle = 'rgba(0,0,0,0.7)';
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = '#ff0044';
        ctx.font = 'bold 20px "Courier New"';
        ctx.textAlign = 'center';
        ctx.fillText('GAME OVER', canvas.width/2, canvas.height/2-10);
      } else if (gameWin) {
        ctx.fillStyle = 'rgba(0,0,0,0.5)';
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = '#ffcc00';
        ctx.font = 'bold 18px "Courier New"';
        ctx.textAlign = 'center';
        ctx.fillText('MENANG! 🏆', canvas.width/2, canvas.height/2);
      }
    }

    // --- GAME LOOP ---
    function gameLoop() {
      updateParticles();

      // Proses antrian arah
      if (nextDirection && !gameOver && !gameWin) {
        moveKucing(nextDirection);
        nextDirection = null; // hanya satu langkah per frame
      }

      render();
      requestAnimationFrame(gameLoop);
    }

    // --- EVENT LISTENER (KEYBOARD & TOMBOL) ---
    function handleDirection(dir) {
      if (gameOver || gameWin) return;
      // Simpan arah untuk diproses di game loop
      nextDirection = dir;
      currentDirection = dir;
    }

    // Keyboard (untuk desktop)
    window.addEventListener('keydown', (e) => {
      e.preventDefault();
      if (e.key === 'ArrowUp') handleDirection('up');
      else if (e.key === 'ArrowDown') handleDirection('down');
      else if (e.key === 'ArrowLeft') handleDirection('left');
      else if (e.key === 'ArrowRight') handleDirection('right');
      else if (e.key === 'r' || e.key === 'R') resetGame();
    });

    // Tombol UI
    document.getElementById('btnUp').addEventListener('click', () => handleDirection('up'));
    document.getElementById('btnDown').addEventListener('click', () => handleDirection('down'));
    document.getElementById('btnLeft').addEventListener('click', () => handleDirection('left'));
    document.getElementById('btnRight').addEventListener('click', () => handleDirection('right'));
    document.getElementById('restartButton').addEventListener('click', resetGame);

    // Swipe sederhana (touch) untuk mobile
    let touchStartX = 0, touchStartY = 0;
    canvas.addEventListener('touchstart', (e) => {
      e.preventDefault();
      const touch = e.touches[0];
      touchStartX = touch.clientX;
      touchStartY = touch.clientY;
    });

    canvas.addEventListener('touchend', (e) => {
      e.preventDefault();
      if (!touchStartX || !touchStartY) return;
      const touch = e.changedTouches[0];
      const dx = touch.clientX - touchStartX;
      const dy = touch.clientY - touchStartY;
      const absDx = Math.abs(dx);
      const absDy = Math.abs(dy);

      if (Math.max(absDx, absDy) < 15) return; // terlalu kecil

      if (absDx > absDy) {
        handleDirection(dx > 0 ? 'right' : 'left');
      } else {
        handleDirection(dy > 0 ? 'down' : 'up');
      }

      touchStartX = 0;
      touchStartY = 0;
    });

    // --- MULAI GAME ---
    resetGame();
    gameLoop();
  })();
</script>
</body>
</html>
