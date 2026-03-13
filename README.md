<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>吉米娃娃接應援</title>

<style>

body{
margin:0;
background:#1e1b4b;
font-family:sans-serif;
color:white;
text-align:center;
}

h2{
margin:10px;
}

#game{
width:420px;
height:600px;
margin:auto;
background:linear-gradient(#7c3aed,#312e81);
position:relative;
overflow:hidden;
border-radius:20px;
box-shadow:0 0 20px rgba(0,0,0,0.5);
}

#player{
position:absolute;
bottom:20px;
left:180px;
font-size:60px;
transition:0.1s;
}

.item{
position:absolute;
font-size:32px;
}

#scoreBoard{
font-size:20px;
}

#comboText{
position:absolute;
top:50%;
left:50%;
transform:translate(-50%,-50%);
font-size:40px;
display:none;
color:yellow;
}

</style>
</head>

<body>

<h2>🧸 吉米娃娃接應援 ❤️</h2>

<div id="scoreBoard">
分數：<span id="score">0</span>
</div>

<div id="game">

<div id="comboText"></div>

<div id="player">🧸</div>

</div>

<script>

let player=document.getElementById("player")
let game=document.getElementById("game")

let score=0
let combo=0

let types=["❤️","🎤","🏁","⭐","🪨","👑"]

function spawn(){

drop()

setTimeout(spawn,800)

}

spawn()

function drop(){

let item=document.createElement("div")

item.className="item"

let type=types[Math.floor(Math.random()*types.length)]

item.innerHTML=type

item.dataset.type=type

item.style.left=Math.random()*380+"px"

item.style.top="0px"

game.appendChild(item)

let fall=setInterval(()=>{

let y=parseInt(item.style.top)

item.style.top=y+5+"px"

let playerRect=player.getBoundingClientRect()

let itemRect=item.getBoundingClientRect()

if(

itemRect.bottom>playerRect.top &&

itemRect.left<playerRect.right &&

itemRect.right>playerRect.left

){

scoreHandle(type)

item.remove()

clearInterval(fall)

}

if(y>600){

combo=0

item.remove()

clearInterval(fall)

}

},30)

}

function scoreHandle(type){

if(type=="❤️"){score+=10;combo++}
if(type=="🎤"){score+=20;combo++}
if(type=="🏁"){score+=30;combo++}
if(type=="⭐"){score+=50;combo++}
if(type=="👑"){score+=100;combo++}

if(type=="🪨"){score-=20;combo=0}

document.getElementById("score").innerText=score

if(combo>=5){

let comboText=document.getElementById("comboText")

comboText.innerText="COMBO x"+combo

comboText.style.display="block"

setTimeout(()=>{

comboText.style.display="none"

},800)

}

}

document.addEventListener("mousemove",move)

document.addEventListener("touchmove",e=>{

move(e.touches[0])

})

function move(e){

let rect=game.getBoundingClientRect()

let x=e.clientX-rect.left-30

if(x<0)x=0

if(x>380)x=380

player.style.left=x+"px"

}

</script>

</body>
</html>
