

<!DOCTYPE html>

<html lang="ckb" dir="rtl">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">

<title>ڕاکەری کورد 🇹🇯</title>

<style>

*{box-sizing:border-box}

body{margin:0;background:#071b2c;color:white;font-family:Arial,sans-serif;text-align:center;overflow:hidden}

#game{width:100vw;height:100dvh;display:block;touch-action:none}

.panel{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:#071b2cdd;padding:20px}

.card{background:#102f46;border:2px solid #d6a83b;border-radius:24px;padding:25px;width:min(390px,100%);box-shadow:0 15px 50px #0008}

h1{color:#ffd45b;margin:0 0 8px;font-size:32px}

p{line-height:1.8}

button{border:0;border-radius:14px;padding:13px 20px;font-size:18px;font-weight:bold;background:#e6b83f;color:#172333;margin:6px;cursor:pointer}

button:active{transform:scale(.95)}

.choice{background:#1d526b;color:white;border:2px solid #e6b83f;min-width:115px}

#hud{position:fixed;top:12px;left:12px;right:12px;display:none;justify-content:space-between;pointer-events:none;font-size:18px;font-weight:bold;text-shadow:0 2px 5px #000}

#controls{position:fixed;bottom:20px;left:0;right:0;display:none;justify-content:space-around;direction:ltr}

#controls button{width:100px;height:65px;background:#ffffffdd;font-size:25px}

.small{font-size:13px;color:#c6d9e4}

</style>

</head>

<body>

<canvas id="game"></canvas>

<div id="hud">

 <span>⭐ خاڵ: <b id="score">0</b></span>

 <span>🪙 دراو: <b id="coins">0</b></span>

</div>

<div id="controls">

 <button id="jump">⬆️ بازدان</button>

 <button id="slide">⬇️ خلیسکان</button>

</div>

<div class="panel" id="start">

 <div class="card">

  <h1>🏃 ڕاکەری کورد</h1>

  <p>بەخێربێیت بۆ یارییەکەمان!<br>کارەکتەرەکەت هەڵبژێرە.</p>

  <button class="choice" onclick="choose('boy')">👦 کوڕی کورد</button>

  <button class="choice" onclick="choose('girl')">👧 کچی کورد</button>

  <p class="small">دواتر بازبدە و لە بەربەستەکان خۆت بپارێزە.</p>

 </div>

</div>

<div class="panel" id="over" style="display:none">

 <div class="card">

  <h1>🏁 یاری کۆتایی هات</h1>

  <p>خاڵەکانت: <b id="finalScore">0</b></p>

  <p>دراوەکانت: <b id="finalCoins">0</b></p>

  <button onclick="restart()">🔄 دووبارە یاری بکە</button>

 </div>

</div>

<script>

const canvas=document.getElementById("game");

const ctx=canvas.getContext("2d");

let W,H,ground,player,obstacles,coinsList,score,coins,speed,frame,running,gender;

let best=0;

function resize(){

 W=canvas.width=innerWidth*devicePixelRatio;

 H=canvas.height=innerHeight*devicePixelRatio;

 ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);

 W=innerWidth;H=innerHeight;ground=H-90;

}

addEventListener("resize",resize);resize();

function choose(g){

 gender=g;

 document.getElementById("start").style.display="none";

 restart();

}

function restart(){

 score=0;coins=0;speed=5;frame=0;

 obstacles=[];coinsList=[];

 player={x:W*.22,y:ground-65,vy:0,jump:false,slide:0};

 running=true;

 document.getElementById("over").style.display="none";

 document.getElementById("hud").style.display="flex";

 document.getElementById("controls").style.display="flex";

 loop();

}

function jump(){

 if(running&&!player.jump){

  player.vy=-17;player.jump=true;

 }

}

function slide(){

 if(running)player.slide=25;

}

document.getElementById("jump").ontouchstart=e=>{e.preventDefault();jump()};

document.getElementById("slide").ontouchstart=e=>{e.preventDefault();slide()};

document.getElementById("jump").onclick=jump;

document.getElementById("slide").onclick=slide;

addEventListener("keydown",e=>{

 if(e.code==="Space"||e.code==="ArrowUp")jump();

 if(e.code==="ArrowDown")slide();

});

function drawBackground(){

 let sky=ctx.createLinearGradient(0,0,0,H);

 sky.addColorStop(0,"#55b9d5");sky.addColorStop(1,"#e9d49a");

 ctx.fillStyle=sky;ctx.fillRect(0,0,W,H);

 // شاخ

 ctx.fillStyle="#477b64";

 for(let i=0;i<5;i++){

  let x=i*W/3-(frame*0.4%W/3);

  ctx.beginPath();ctx.moveTo(x-100,ground);

  ctx.lineTo(x+70,ground-210);ctx.lineTo(x+240,ground);ctx.fill();

 }

 // زەوی

 ctx.fillStyle="#39794a";ctx.fillRect(0,ground,W,H-ground);

 ctx.fillStyle="#d6b16b";ctx.fillRect(0,ground+18,W,12);

 ctx.fillStyle="#b58a4e";ctx.fillRect(0,ground+30,W,H-ground-30);

}

function drawPerson(){

 let x=player.x,y=player.y;

 let sliding=player.slide>0;

 ctx.save();

 ctx.translate(x,y);

 if(sliding)ctx.translate(0,25);

 // قاچ و شەڕواڵ

 ctx.fillStyle="#263b73";

 ctx.fillRect(-20,35,18,sliding?12:30);

 ctx.fillRect(3,35,18,sliding?12:30);

 // پێڵاو

 ctx.fillStyle="#34251c";

 ctx.fillRect(-23,sliding?43:62,23,8);

 ctx.fillRect(1,sliding?43:62,24,8);

 // کراس و پشتێن

 ctx.fillStyle=gender==="girl"?"#9b287a":"#168b73";

 ctx.beginPath();ctx.moveTo(-24,0);ctx.lineTo(24,0);

 ctx.lineTo(20,42);ctx.lineTo(-20,42);ctx.fill();

 ctx.fillStyle="#e7b63f";ctx.fillRect(-23,29,46,6);

 // دەست

 ctx.fillStyle="#d99b70";

 ctx.fillRect(-31,8,9,25);ctx.fillRect(22,8,9,25);

 // مل و سەر

 ctx.fillRect(-6,-8,12,12);

 ctx.fillStyle="#d99b70";

 ctx.beginPath();ctx.arc(0,-22,17,0,Math.PI*2);ctx.fill();

 // قژ و سەرپۆش

 ctx.fillStyle=gender==="girl"?"#3a203b":"#263b73";

 ctx.beginPath();ctx.arc(0,-28,17,Math.PI,Math.PI*2);ctx.fill();

 ctx.fillStyle="#e6b83f";

 ctx.fillRect(-14,-35,28,5);

 ctx.restore();

}

function spawn(){

 if(frame%95===0){

  obstacles.push({x:W+30,w:35,h:45+Math.random()*25});

 }

 if(frame%55===0){

  coinsList.push({x:W+20,y:ground-75-Math.random()*75,taken:false});

 }

}

function drawObjects(){

 obstacles.forEach(o=>{

  ctx.fillStyle="#b84b32";

  ctx.fillRect(o.x,ground-o.h,o.w,o.h);

  ctx.fillStyle="#f5c15a";

  ctx.fillRect(o.x+7,ground-o.h+8,7,8);

 });

 coinsList.forEach(c=>{

  if(c.taken)return;

  ctx.fillStyle="#ffd23f";

  ctx.beginPath();ctx.arc(c.x,c.y,11,0,Math.PI*2);ctx.fill();

  ctx.strokeStyle="#a96d16";ctx.lineWidth=3;ctx.stroke();

 });

}

function update(){

 frame++;score++;

 speed=5+Math.min(7,score/500);

 spawn();

 obstacles.forEach(o=>o.x-=speed);

 coinsList.forEach(c=>c.x-=speed);

 obstacles=obstacles.filter(o=>o.x>-80);

 coinsList=coinsList.filter(c=>c.x>-30&&!c.taken);

 player.y+=player.vy;

 player.vy+=0.8;

 if(player.y>=ground-65){player.y=ground-65;player.vy=0;player.jump=false}

 if(player.slide>0)player.slide--;

 let px=player.x,py=player.y;

 obstacles.forEach(o=>{

  let low=player.slide>0;

  if(o.x<px+20&&o.x+o.w>px-20&&

     ground-o.h<py+(low?35:65)&&ground>py+5){

    endGame();

  }

 });

 coinsList.forEach(c=>{

  if(Math.abs(c.x-px)<25&&Math.abs(c.y-(py+20))<35){

   c.taken=true;coins++;

  }

 });

 document.getElementById("score").textContent=score;

 document.getElementById("coins").textContent=coins;

}

function endGame(){

 running=false;

 document.getElementById("finalScore").textContent=score;

 document.getElementById("finalCoins").textContent=coins;

 document.getElementById("over").style.display="flex";

 document.getElementById("controls").style.display="none";

}

function loop(){

 if(!running)return;

 ctx.clearRect(0,0,W,H);

 drawBackground();update();drawObjects();drawPerson();

 requestAnimationFrame(loop);

}

</script>

</body>

</html>
