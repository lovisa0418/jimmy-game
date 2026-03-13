<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>吉米娃娃接應援</title>

<style>

body{
margin:0;
background:#0f172a;
font-family:sans-serif;
color:white;
text-align:center;
}

#game{
width:420px;
height:600px;
margin:auto;
background:linear-gradient(#1e293b,#020617);
position:relative;
overflow:hidden;
border-radius:20px;
}

#player{
position:absolute;
bottom:20px;
left:180px;
font-size:60px;
}

.item{
position:absolute;
font-size:32px;
}

#scoreBoard{
padding:10px;
font-size:20px;
}

#startScreen{
position:absolute;
width:100%;
height:100%;
background:#020617;
display:flex;
flex-direction:column;
align-items:center;
justify-content:center;
z-index:10;
}

button{
padding:10px 20px;
font-size:18px;
border:none;
border-radius:10px;
background:#ef4444;
color:white;
cursor:pointer;
}

#gameOver{
position:absolute;
width:100%;
height:100%;
background:rgba(0,0,0,0.8);
display:none;
flex-direction:column;
justify-content:center;
align-items:center;
z-index:20;
}

</style>
</head>

<body>

<h2>吉米娃娃接應援 ❤️</h2>

<div id="scoreBoard">
分數：<span id="score">0</span>　
Combo：<span id="combo">0</span>
</div>

<div id="game">

<div id="startScreen">
<h1>🎤 吉米應援挑戰</h1>
<button onclick="startGame()">開始遊戲</button>
</div>

<div id="gameOver">
<h2>遊戲結束</h2>
<h3 id="finalScore"></h3>
<button onclick="restart()">再玩一次</button>
</div>

<div id="player">🧸</div>

</div>

<script>

let player = document.getElementById("player")
let game = document.getElementById("game")

let score = 0
let combo = 0
let gameRunning = false

let types = ["❤️","🎤","🏁","⭐","🪨"]

function startGame(){

document.getElementById("startScreen").style.display="none"

score=0
combo=0
gameRunning=true

spawnLoop()

setTimeout(endGame,30000)

}

function restart(){

document.getElementById("gameOver").style.display="none"

score=0
combo=0

document.getElementById("score").innerText=0
document.getElementById("combo").innerText=0

gameRunning=true

spawnLoop()

setTimeout(endGame,30000)

}

function endGame(){

gameRunning=false

document.getElementById("finalScore").innerText=
"你的分數："+score

document.getElementById("gameOver").style.display="flex"

}

function spawnLoop(){

if(!gameRunning) return

dropItem()

setTimeout(spawnLoop,800)

}

function dropItem(){

let item=document.createElement("div")
item.className="item"

let type=types[Math.floor(Math.random()*types.length)]

item.innerHTML=type
item.dataset.type=type

item.style.left=Math.random()*380+"px"
item.style.top="0px"

game.appendChild(item)

let fall=setInterval(()=>{

if(!gameRunning){
clearInterval(fall)
item.remove()
return
}

let y=parseInt(item.style.top)
item.style.top=y+5+"px"

let playerRect=player.getBoundingClientRect()
let itemRect=item.getBoundingClientRect()

if(
itemRect.bottom>playerRect.top &&
itemRect.left<playerRect.right &&
itemRect.right>playerRect.left
){

handleScore(type)

item.remove()
clearInterval(fall)

}

if(y>600){

combo=0
document.getElementById("combo").innerText=combo

item.remove()
clearInterval(fall)

}

},30)

}

function handleScore(type){

if(type=="❤️"){score+=10;combo++}
if(type=="🎤"){score+=20;combo++}
if(type=="🏁"){score+=30;combo++}
if(type=="⭐"){score+=50;combo++}

if(type=="🪨"){
score-=20
combo=0
}

document.getElementById("score").innerText=score
document.getElementById("combo").innerText=combo

}

document.addEventListener("mousemove",movePlayer)

document.addEventListener("touchmove",e=>{
movePlayer(e.touches[0])
})

function movePlayer(e){

let rect=game.getBoundingClientRect()

let x=e.clientX-rect.left-30

if(x<0)x=0
if(x>380)x=380

player.style.left=x+"px"

}

</script>

</body>
</html>
