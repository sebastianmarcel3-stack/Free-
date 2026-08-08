# Free-<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,user-scalable=no">
<title>Shadow Quest</title>

<style>
*{box-sizing:border-box}
html,body{
  margin:0;
  width:100%;
  height:100%;
  overflow:hidden;
  background:#080b18;
  font-family:Arial,sans-serif;
}
canvas{
  display:block;
  width:100%;
  height:100%;
}
#hud{
  position:fixed;
  top:10px;
  left:10px;
  right:10px;
  display:flex;
  justify-content:space-between;
  color:white;
  z-index:5;
  font-weight:bold;
}
.box{
  background:#0008;
  padding:8px 12px;
  border-radius:12px;
}
#menu{
  position:fixed;
  inset:0;
  display:flex;
  justify-content:center;
  align-items:center;
  background:#050718ee;
  color:white;
  z-index:10;
  text-align:center;
}
.panel{
  background:#121832;
  padding:30px;
  border-radius:25px;
  width:90%;
  max-width:400px;
}
h1{
  color:#ffd84d;
  font-size:42px;
}
button{
  border:0;
  border-radius:15px;
  padding:15px 22px;
  margin:7px;
  color:white;
  background:linear-gradient(135deg,#7048ff,#367cff);
  font-size:18px;
  font-weight:bold;
}
#controls{
  position:fixed;
  bottom:20px;
  left:0;
  right:0;
  display:flex;
  justify-content:space-between;
  padding:0 20px;
  z-index:6;
}
.control{
  width:65px;
  height:65px;
  border-radius:50%;
  background:#ffffff25;
  border:2px solid #ffffff55;
  color:white;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:27px;
  margin:5px;
}
.group{
  display:flex;
}
</style>
</head>

<body>

<canvas id="game"></canvas>

<div id="hud">
  <div class="box">❤️ <span id="life">3</span></div>
  <div class="box">⭐ <span id="score">0</span></div>
  <div class="box">🪙 <span id="coins">0</span></div>
  <div class="box">Level <span id="level">1</span>/7</div>
</div>

<div id="controls">
  <div class="group">
    <div class="control" id="left">◀</div>
    <div class="control" id="right">▶</div>
  </div>

  <div class="group">
    <div class="control" id="jump">⬆</div>
    <div class="control" id="attack">⚔️</div>
  </div>
</div>

<div id="menu">
  <div class="panel">
    <h1>⚔️ SHADOW QUEST</h1>
    <p>Besiege Gegner, sammle Münzen und schaffe alle 7 Level!</p>
    <button onclick="startGame()">▶ SPIEL STARTEN</button>
  </div>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

let W,H;
function resize(){
  W=canvas.width=innerWidth;
  H=canvas.height=innerHeight;
}
addEventListener("resize",resize);
resize();

const levels=[
 ["Zauberwald","#263b82","#17283b"],
 ["Wüste","#c76b3d","#3d2018"],
 ["Eisberg","#56c9ee","#173b5d"],
 ["Vulkan","#8c2027","#19060a"],
 ["Dunkle Burg","#30243e","#09070d"],
 ["Schattenwelt","#28134f","#07020d"],
 ["Dämonenfestung","#901526","#16030a"]
];

let level=1;
let score=0;
let coins=0;
let lives=3;
let playing=false;
let keys={left:false,right:false};

let player={
 x:100,
 y:200,
 w:40,
 h:55,
 vx:0,
 vy:0,
 grounded:false,
 attacking:false,
 attackTime:0
};

let enemies=[];
let coinList=[];
let worldWidth=5000;
let camera=0;

function startGame(){
  document.getElementById("menu").style.display="none";
  level=1;
  score=0;
  coins=0;
  lives=3;
  loadLevel();
  playing=true;
}

function loadLevel(){

  enemies=[];
  coinList=[];

  player.x=100;
  player.y=H-250;
  player.vx=0;
  player.vy=0;

  worldWidth=4500+level*300;

  for(let i=0;i<4+level;i++){
    enemies.push({
      x:600+i*500,
      y:H-145,
      w:50,
      h:50,
      hp:level>=7?5:2,
      alive:true,
      speed:1+level*.1
    });
  }

  for(let i=0;i<10+level*2;i++){
    coinList.push({
      x:400+i*280,
      y:H-230-(i%3)*60,
      taken:false
    });
  }

  updateHUD();
}

function updateHUD(){
  document.getElementById("life").textContent=lives;
  document.getElementById("score").textContent=score;
  document.getElementById("coins").textContent=coins;
  document.getElementById("level").textContent=level;
}

function jump(){
  if(playing && player.grounded){
    player.vy=-14;
    player.grounded=false;
  }
}

function attack(){

  if(!playing || player.attackTime>0)return;

  player.attackTime=20;
  player.attacking=true;

  enemies.forEach(e=>{
    if(!e.alive)return;

    
    let d
