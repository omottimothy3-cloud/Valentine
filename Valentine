<!DOCTYPE html><html lang="en">
‎<head>
‎  <meta charset="UTF-8" />
‎  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
‎  <title>Be My Valentine 💖</title>
‎  <style>
‎    * { box-sizing: border-box; }
‎    body {
‎      margin: 0;
‎      min-height: 100vh;
‎      display: flex;
‎      align-items: center;
‎      justify-content: center;
‎      background: radial-gradient(circle at top, #ffb3c7, #ff4d6d);
‎      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
‎      overflow: hidden;
‎    }canvas {
‎  position: fixed;
‎  inset: 0;
‎  pointer-events: none;
‎  z-index: 10;
‎}
‎
‎.card {
‎  background: rgba(255, 255, 255, 0.95);
‎  padding: 40px 30px 45px;
‎  border-radius: 28px;
‎  text-align: center;
‎  box-shadow: 0 30px 60px rgba(0,0,0,0.25);
‎  max-width: 360px;
‎  width: 90%;
‎  position: relative;
‎  animation: popIn 0.8s ease;
‎  z-index: 20;
‎}
‎
‎@keyframes popIn {
‎  from { transform: scale(0.7); opacity: 0; }
‎  to { transform: scale(1); opacity: 1; }
‎}
‎
‎h1 {
‎  color: #ff3366;
‎  margin-bottom: 12px;
‎  font-size: 1.6rem;
‎}
‎
‎p {
‎  color: #555;
‎  margin-bottom: 28px;
‎  font-size: 0.95rem;
‎}
‎
‎.buttons {
‎  display: flex;
‎  gap: 16px;
‎  justify-content: center;
‎}
‎
‎button {
‎  border: none;
‎  padding: 14px 22px;
‎  font-size: 1rem;
‎  border-radius: 999px;
‎  cursor: pointer;
‎  transition: all 0.25s ease;
‎}
‎
‎#yesBtn {
‎  background: linear-gradient(135deg, #ff4d6d, #ff1f5a);
‎  color: white;
‎  font-weight: 600;
‎  box-shadow: 0 10px 20px rgba(255,77,109,0.4);
‎}
‎
‎#noBtn {
‎  background: #f1f1f1;
‎  color: #444;
‎}
‎
‎.success { display: none; }
‎
‎  </style>
‎</head>
‎<body>
‎  <canvas id="confetti"></canvas>
‎  <div class="hearts" id="hearts"></div>  <div class="card" id="card">
‎    <h1>Hi sugar 💕</h1>
‎    <p>Will you be my Valentine?</p><div class="buttons">
‎  <button id="yesBtn">Yes 💖</button>
‎  <button id="noBtn">No 🙈</button>
‎</div>
‎
‎  </div>  <div class="card success" id="success">
‎    <h1>I love you 💖🥰</h1>
‎    <p>You just made my heart explode 😭💘<br/>Happy Valentine’s, my love.<br/><br/><strong>Text me now 😘</strong></p>
‎  </div>  <script>
‎    const yesBtn = document.getElementById('yesBtn');
‎    const noBtn = document.getElementById('noBtn');
‎    const card = document.getElementById('card');
‎    const success = document.getElementById('success');
‎    const canvas = document.getElementById('confetti');
‎    const ctx = canvas.getContext('2d');
‎    let yesScale = 1;
‎
‎    canvas.width = window.innerWidth;
‎    canvas.height = window.innerHeight;
‎
‎    noBtn.addEventListener('click', () => {
‎      noBtn.textContent = 'Are you sure? 😅';
‎      yesScale += 0.3;
‎      yesBtn.style.transform = `scale(${yesScale})`;
‎      noBtn.style.transform = `translate(${Math.random()*120-60}px, ${Math.random()*80-40}px)`;
‎    });
‎
‎    function startCelebration() {
‎      let particles = [];
‎      for (let i = 0; i < 150; i++) {
‎        particles.push({
‎          x: canvas.width / 2,
‎          y: canvas.height / 2,
‎          vx: (Math.random() - 0.5) * 12,
‎          vy: (Math.random() - 0.7) * 12,
‎          size: Math.random() * 6 + 4,
‎          color: `hsl(${Math.random() * 360}, 100%, 60%)`
‎        });
‎      }
‎
‎      function animate() {
‎        ctx.clearRect(0, 0, canvas.width, canvas.height);
‎        particles.forEach(p => {
‎          p.x += p.vx;
‎          p.y += p.vy;
‎          p.vy += 0.15;
‎          ctx.fillStyle = p.color;
‎          ctx.fillRect(p.x, p.y, p.size, p.size);
‎        });
‎        requestAnimationFrame(animate);
‎      }
‎      animate();
‎    }
‎  </script></body>
‎</html>
