<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Web Football Pro</title>
    <style>
        body { margin: 0; overflow: hidden; background: #222; font-family: sans-serif; touch-action: none; }
        canvas { display: block; background: #2e7d32; margin: 0 auto; border: 5px solid white; }
        #ui { position: absolute; top: 10px; width: 100%; text-align: center; color: white; font-size: 24px; pointer-events: none; }
    </style>
</head>
<body>

<div id="ui">Score: <span id="score">0</span></div>
<canvas id="gameCanvas"></canvas>

<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const scoreEl = document.getElementById('score');

    // Game State
    let score = 0;
    const player = { x: 100, y: 100, size: 20, color: '#2196F3', speed: 5 };
    const ball = { x: 300, y: 200, radius: 12, dx: 0, dy: 0, friction: 0.98 };
    const keys = {};
    let touchX = null, touchY = null;

    // Resize for all devices
    function resize() {
        canvas.width = window.innerWidth * 0.9;
        canvas.height = window.innerHeight * 0.8;
        ball.x = canvas.width / 2;
        ball.y = canvas.height / 2;
    }
    window.onresize = resize;
    resize();

    // Controls
    window.onkeydown = (e) => keys[e.key.toLowerCase()] = true;
    window.onkeyup = (e) => keys[e.key.toLowerCase()] = false;

    // Mobile Touch Support
    canvas.addEventListener('touchstart', (e) => {
        touchX = e.touches[0].clientX;
        touchY = e.touches[0].clientY;
    });
    canvas.addEventListener('touchmove', (e) => {
        const dx = e.touches[0].clientX - touchX;
        const dy = e.touches[0].clientY - touchY;
        player.x += (dx / 10);
        player.y += (dy / 10);
    });

    function update() {
        // Player Movement (PC)
        if (keys['w'] || keys['arrowup']) player.y -= player.speed;
        if (keys['s'] || keys['arrowdown']) player.y += player.speed;
        if (keys['a'] || keys['arrowleft']) player.x -= player.speed;
        if (keys['d'] || keys['arrowright']) player.x += player.speed;

        // Ball Physics
        ball.x += ball.dx;
        ball.y += ball.dy;
        ball.dx *= ball.friction;
        ball.dy *= ball.friction;

        // Collision: Player & Ball
        let dist = Math.hypot(player.x - ball.x, player.y - ball.y);
        if (dist < player.size + ball.radius) {
            let angle = Math.atan2(ball.y - player.y, ball.x - player.x);
            ball.dx = Math.cos(angle) * 7;
            ball.dy = Math.sin(angle) * 7;
        }

        // Wall Bounce
        if (ball.x < 0 || ball.x > canvas.width) ball.dx *= -1;
        if (ball.y < 0 || ball.y > canvas.height) ball.dy *= -1;

        // Goal Detection (Right Side)
        if (ball.x > canvas.width - 20 && ball.y > canvas.height/3 && ball.y < (canvas.height/3)*2) {
            score++;
            scoreEl.innerText = score;
            ball.x = canvas.width / 2;
            ball.y = canvas.height / 2;
            ball.dx = 0; ball.dy = 0;
        }
    }

    function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // Pitch Lines
        ctx.strokeStyle = "rgba(255,255,255,0.5)";
        ctx.lineWidth = 2;
        ctx.strokeRect(0, canvas.height/3, 50, canvas.height/3); // Left Goal
        ctx.strokeRect(canvas.width-50, canvas.height/3, 50, canvas.height/3); // Right Goal

        // Player
        ctx.fillStyle = player.color;
        ctx.beginPath();
        ctx.arc(player.x, player.y, player.size, 0, Math.PI * 2);
        ctx.fill();

        // Ball
        ctx.fillStyle = 'white';
        ctx.beginPath();
        ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
        ctx.fill();

        update();
        requestAnimationFrame(draw);
    }

    draw();
</script>
</body>
</html>
