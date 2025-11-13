<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Avoid the Blocks</title>
<style>
  body { margin:0; overflow:hidden; background: linear-gradient(to bottom, #87cefa, #1e3c72);}
  canvas { display:block; margin:auto; background:#f0f0f0;}
</style>
</head>
<body>
<canvas id="gameCanvas"></canvas>
<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
canvas.width = 512;
canvas.height = 384;

let player = {x: canvas.width/2-15, y: canvas.height-30, w:30, h:30, speed:5};
let keys = {};
let blocks = [];
let score = 0;
let gameOver = false;

document.addEventListener('keydown', e => keys[e.key] = true);
document.addEventListener('keyup', e => keys[e.key] = false);

function spawnBlock() {
    const size = 30;
    const x = Math.random() * (canvas.width - size);
    blocks.push({x:x, y:-size, w:size, h:size, speed:2 + score/50});
}

function update() {
    if(keys['ArrowLeft']) player.x -= player.speed;
    if(keys['ArrowRight']) player.x += player.speed;
    if(player.x <0) player.x=0;
    if(player.x + player.w > canvas.width) player.x = canvas.width - player.w;

    blocks.forEach(b => { b.y += b.speed; });
    blocks = blocks.filter(b => b.y < canvas.height);

    blocks.forEach(b => {
        if(player.x < b.x+b.w && player.x+player.w > b.x &&
           player.y < b.y+b.h && player.y+player.h > b.y) gameOver = true;
    });

    if(!gameOver) score += 0.01;
}

function draw() {
    ctx.clearRect(0,0,canvas.width,canvas.height);
    ctx.fillStyle = "red";
    ctx.fillRect(player.x, player.y, player.w, player.h);
    ctx.fillStyle = "blue";
    blocks.forEach(b => ctx.fillRect(b.x, b.y, b.w, b.h));
    ctx.fillStyle = "black";
    ctx.font = "16px Arial";
    ctx.fillText("Score: "+Math.floor(score), 10,20);
}

function loop() {
    if(!gameOver) {
        update();
        draw();
        requestAnimationFrame(loop);
    } else {
        ctx.fillStyle = "black";
        ctx.font = "24px Arial";
        ctx.fillText("Game Over! Score: "+Math.floor(score), 100, canvas.height/2);
    }
}

setInterval(spawnBlock, 1000);
loop();
</script>
</body>
</html>

