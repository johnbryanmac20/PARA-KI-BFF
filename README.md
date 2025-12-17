<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Putanginamo Kupal Ka Boi</title>
  <meta name="description" content="A flashy website showing a bold message.">
  <link rel="icon" href="favicon.ico" type="image/x-icon">

  <style>
    /* Fullscreen body */
    body {
      margin: 0;
      height: 100vh;
      overflow: hidden;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #000;
      font-family: 'Arial Black', sans-serif;
    }

    /* Glowing & flashing text */
    h1 {
      font-size: 6em;
      text-align: center;
      color: #ff0000;
      text-transform: uppercase;
      text-shadow: 0 0 5px #ff0000, 0 0 10px #ff0000, 0 0 20px #ff0000, 0 0 40px #ff3300, 0 0 80px #ff6600;
      animation: flicker 1.5s infinite alternate, glow 2s infinite alternate;
    }

    @keyframes flicker {
      0% {opacity: 1;}
      20% {opacity: 0.6;}
      40% {opacity: 1;}
      60% {opacity: 0.8;}
      80% {opacity: 1;}
      100% {opacity: 0.9;}
    }

    @keyframes glow {
      0% {text-shadow: 0 0 5px #ff0000, 0 0 10px #ff0000, 0 0 20px #ff0000, 0 0 40px #ff3300, 0 0 80px #ff6600;}
      50% {text-shadow: 0 0 10px #ff3300, 0 0 20px #ff3300, 0 0 30px #ff6600, 0 0 60px #ff9900, 0 0 100px #ffcc00;}
      100% {text-shadow: 0 0 5px #ff0000, 0 0 10px #ff0000, 0 0 20px #ff0000, 0 0 40px #ff3300, 0 0 80px #ff6600;}
    }

    /* Particle canvas */
    canvas {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
    }

    /* Responsive for smaller screens */
    @media (max-width: 600px) {
      h1 {
        font-size: 3em;
      }
    }
  </style>
</head>
<body>
  <canvas id="particles"></canvas>
  <h1>Putanginamo Kupal Ka Boi</h1>

  <script>
    // Particle effect
    const canvas = document.getElementById('particles');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    const particlesArray = [];
    const colors = ['#ff0000', '#ff3300', '#ff6600', '#ff9900'];

    class Particle {
      constructor() {
        this.x = Math.random() * canvas.width;
        this.y = Math.random() * canvas.height;
        this.size = Math.random() * 3 + 1;
        this.speedX = Math.random() * 2 - 1;
        this.speedY = Math.random() * 2 - 1;
        this.color = colors[Math.floor(Math.random() * colors.length)];
      }
      update() {
        this.x += this.speedX;
        this.y += this.speedY;
        if(this.x < 0 || this.x > canvas.width) this.speedX *= -1;
        if(this.y < 0 || this.y > canvas.height) this.speedY *= -1;
      }
      draw() {
        ctx.fillStyle = this.color;
        ctx.beginPath();
        ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
        ctx.fill();
      }
    }

    function init() {
      for(let i = 0; i < 200; i++) {
        particlesArray.push(new Particle());
      }
    }

    function animate() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      particlesArray.forEach(p => {
        p.update();
        p.draw();
      });
      requestAnimationFrame(animate);
    }

    init();
    animate();

    window.addEventListener('resize', () => {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    });
  </script>
</body>
</html>
