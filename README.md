<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Bujii ❤️</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Comic Sans MS', cursive;
}

body{
background:linear-gradient(135deg,#ff9a9e,#fad0c4);
overflow:hidden;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
}

.container{
width:90%;
max-width:700px;
}

.page{
display:none;
animation:fadeIn 1s;
}

.active{
display:block;
}

@keyframes fadeIn{
from{opacity:0;transform:scale(0.9);}
to{opacity:1;transform:scale(1);}
}

h1{
color:white;
margin-bottom:20px;
}

button{
padding:12px 25px;
border:none;
border-radius:30px;
font-size:18px;
cursor:pointer;
margin:10px;
}

.yes{
background:#ff4081;
color:white;
}

.no{
background:white;
color:#ff4081;
position:relative;
}

.rose{
font-size:100px;
animation:bounce 1.5s infinite;
}

@keyframes bounce{
50%{transform:translateY(-20px);}
}

.hearts{
position:fixed;
width:100%;
height:100%;
pointer-events:none;
}

.heart{
position:absolute;
color:red;
font-size:25px;
animation:float 5s linear infinite;
}

@keyframes float{
0%{
transform:translateY(100vh);
opacity:1;
}
100%{
transform:translateY(-100px);
opacity:0;
}
}

.final-heart{
font-size:150px;
color:red;
animation:pulse 1s infinite;
}

@keyframes pulse{
50%{transform:scale(1.2);}
}

.message{
font-size:24px;
color:white;
margin-top:20px;
}
</style>
</head>
<body>

<div class="hearts" id="hearts"></div>

<div class="container">

<!-- Rose Delivery -->
<div class="page active" id="page0">
<div class="rose">🌹💐🌹</div>
<h1>A Special Bouquet Delivered For My Bujii ❤️</h1>
<button class="yes" onclick="nextPage()">Open Surprise ✨</button>
</div>

<!-- Questions -->
<div class="page" id="page1">
<h1>Do you love me Bujii? 🥹👉🏻👈🏻</h1>
<button class="yes" onclick="nextPage()">YES ❤️</button>
<button class="no" onmouseover="moveButton(this)">NO 😭</button>
</div>

<div class="page" id="page2">
<h1>Will you always stay with me? 🥺💞</h1>
<button class="yes" onclick="nextPage()">YES ❤️</button>
<button class="no" onmouseover="moveButton(this)">NO</button>
</div>

<div class="page" id="page3">
<h1>Can I get unlimited hugs from you? 🤗</h1>
<button class="yes" onclick="nextPage()">YES ❤️</button>
<button class="no" onmouseover="moveButton(this)">NO</button>
</div>

<div class="page" id="page4">
<h1>Will you let me make you smile forever? 😊💕</h1>
<button class="yes" onclick="nextPage()">YES ❤️</button>
<button class="no" onmouseover="moveButton(this)">NO</button>
</div>

<div class="page" id="page5">
<h1>Are you my favorite person in the whole world? 🌍❤️</h1>
<button class="yes" onclick="nextPage()">YES ❤️</button>
<button class="no" onmouseover="moveButton(this)">NO</button>
</div>

<div class="page" id="page6">
<h1>Can we create countless beautiful memories together? ✨🥰</h1>
<button class="yes" onclick="nextPage()">YES ❤️</button>
<button class="no" onmouseover="moveButton(this)">NO</button>
</div>

<!-- Final -->
<div class="page" id="page7">
<div class="final-heart">❤️</div>

<div class="message">
<h2>For My Sweetest Bujii 💖</h2>
<br>
Thank you for being the most precious part of my life. 🥹❤️<br><br>

Every moment with you feels magical ✨<br>
Every smile of yours brightens my day ☀️<br>
Every memory with you is my favorite memory 💞<br><br>

Take Care Bujii ❤️<br>
I Love You So Much 🥹👉🏻👈🏻💕
</div>
</div>

</div>

<script>
let current=0;

function nextPage(){
document.getElementById("page"+current).classList.remove("active");
current++;
document.getElementById("page"+current).classList.add("active");
}

function moveButton(btn){
let x=Math.random()*400-200;
let y=Math.random()*300-150;
btn.style.transform=`translate(${x}px,${y}px)`;
}

function createHeart(){
const heart=document.createElement("div");
heart.classList.add("heart");
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"vw";
heart.style.animationDuration=(Math.random()*3+3)+"s";
document.getElementById("hearts").appendChild(heart);

setTimeout(()=>{
heart.remove();
},5000);
}

setInterval(createHeart,300);
</script>

</body>
</html>
