<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Shamrat & Junaki Wedding</title>

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300&display=swap" rel="stylesheet">

<style>
body {
  margin: 0;
  font-family: 'Poppins', sans-serif;
  background: black;
  color: white;
  text-align: center;
  overflow: hidden;
}

/* Intro Screen */
#intro {
  position: fixed;
  width: 100%;
  height: 100%;
  background: black;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 30px;
  z-index: 10;
  cursor: pointer;
}

/* Main Content */
.container {
  display: none;
  margin-top: 80px;
  animation: fadeIn 2s ease-in-out;
}

h1 {
  font-family: 'Great Vibes', cursive;
  font-size: 60px;
}

h2 {
  font-size: 30px;
}

.box {
  background: rgba(255,255,255,0.1);
  padding: 25px;
  border-radius: 20px;
  width: 80%;
  max-width: 400px;
  margin: auto;
}

/* Countdown */
#countdown {
  font-size: 22px;
  margin-top: 15px;
}

/* Fireworks */
#fireworks {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
}

/* Animation */
@keyframes fadeIn {
  from {opacity: 0; transform: translateY(30px);}
  to {opacity: 1; transform: translateY(0);}
}
</style>
</head>

<body>

<div id="intro">💍 Tap to Open Invitation 💍</div>

<div class="container" id="main">
  <div class="box">
    <h1>Wedding Invitation</h1>
    <h2>Shamrat ❤️ Junaki</h2>

    <p>You are cordially invited</p>

    <p>📅 January 28</p>
    <p>📍 Rain or Shine Wedding Hall</p>

    <div id="countdown"></div>
  </div>
</div>

<canvas id="fireworks"></canvas>

<audio id="music" src="https://www.bensound.com/bensound-music/bensound-love.mp3" loop></audio>
<audio id="boom" src="https://www.soundjay.com/explosion/explosion-01.mp3"></audio>

<script>
// Intro Click
document.getElementById("intro").onclick = function() {
  this.style.display = "none";
  document.getElementById("main").style.display = "block";
  document.getElementById("music").play();
}

// Countdown
let targetDate = new Date("Jan 28, 2027 00:00:00").getTime();

setInterval(() => {
  let now = new Date().getTime();
  let diff = targetDate - now;

  let d = Math.floor(diff / (1000*60*60*24));
  let h = Math.floor((diff % (1000*60*60*24)) / (1000*60*60));
  let m = Math.floor((diff % (1000*60*60)) / (1000*60));
  let s = Math.floor((diff % (1000*60)) / 1000);

  document.getElementById("countdown").innerHTML =
    "⏳ " + d + "d " + h + "h " + m + "m " + s + "s left";
}, 1000);

// Fireworks
const canvas = document.getElementById("fireworks");
const ctx = canvas.getContext("2d");
const boom = document.getElementById("boom");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let fireworks = [];

function randomColor() {
  return "hsl(" + Math.random() * 360 + ",100%,60%)";
}

function createFirework() {
  let x = Math.random() * canvas.width;
  let y = Math.random() * canvas.height / 2;

  let particles = [];

  for (let i = 0; i < 60; i++) {
    particles.push({
      x: x,
      y: y,
      angle: Math.random() * 2 * Math.PI,
      speed: Math.random() * 6 + 2,
      radius: 2,
      color: randomColor()
    });
  }

  boom.currentTime = 0;
  boom.play().catch(()=>{});

  fireworks.push(particles);
}

function animate() {
  ctx.fillStyle = "rgba(0,0,0,0.2)";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  fireworks.forEach((particles, index) => {
    particles.forEach(p => {
      p.x += Math.cos(p.angle) * p.speed;
      p.y += Math.sin(p.angle) * p.speed;
      p.radius *= 0.96;

      ctx.beginPath();
      ctx.arc(p.x, p.y, p.radius, 0, Math.PI*2);
      ctx.fillStyle = p.color;
      ctx.fill();
    });

    fireworks[index] = particles.filter(p => p.radius > 0.5);
  });

  requestAnimationFrame(animate);
}

setInterval(createFirework, 700);
animate();
</script>

</body>
</html>
