<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">

<title>Retro Wrestling Arcade</title>

<style>

*{
box-sizing:border-box;
font-family:monospace;
}

body{
margin:0;
background:#090b16;
color:white;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
overflow:hidden;
}

#game{
width:100%;
max-width:430px;
height:100vh;
background:#111827;
padding:12px;
display:flex;
flex-direction:column;
gap:12px;
}


h1{
text-align:center;
color:#ffd700;
font-size:22px;
}


.screen{
display:none;
flex-direction:column;
gap:12px;
}

.active{
display:flex;
}


.cards{
display:grid;
grid-template-columns:1fr 1fr;
gap:10px;
}


.card{
background:#1f2937;
border:2px solid #374151;
border-radius:12px;
padding:10px;
height:120px;
text-align:center;
}


.card.selected{
border-color:#ffd700;
background:#374151;
}


button{

background:#ffd700;
border:none;
padding:14px;
border-radius:10px;
font-weight:bold;

}


canvas{
background:#111;
border:3px solid #ef4444;
border-radius:12px;
width:100%;
height:260px;
}


.bar{
height:12px;
background:#333;
border-radius:10px;
overflow:hidden;
}

.hp{
height:100%;
background:#22c55e;
width:100%;
}


.name{
font-size:18px;
}


.box{

background:#1f2937;
padding:15px;
border-radius:10px;
min-height:70px;

}


</style>

</head>


<body>


<div id="game">


<div id="menu" class="screen active">

<h1>RETRO WRESTLING</h1>


<div class="cards" id="roster"></div>


<button onclick="start()">
START MATCH
</button>


</div>




<div id="match" class="screen">


<div>

<div id="p1"></div>
<div class="bar">
<div id="hp1" class="hp"></div>
</div>


</div>



<canvas id="ring" width="400" height="260"></canvas>



<div>

<div id="p2"></div>
<div class="bar">
<div id="hp2" class="hp"></div>
</div>


</div>


<div class="box" id="text">

Il match sta per iniziare...

</div>


<button onclick="move()">

PROSSIMA MOSSA

</button>


</div>



</div>




<script>


const fighters=[


{
name:"Tribal King",
real:"Roman Reigns",
power:96,
color:"#111",
finisher:"Island Spear"
},


{
name:"American Dream",
real:"Cody Rhodes",
power:95,
color:"#eee",
finisher:"Cross Legacy"
},


{
name:"Visionary",
real:"Seth Rollins",
power:93,
color:"#9333ea",
finisher:"Stomp Driver"
},


{
name:"Night Queen",
real:"Rhea Ripley",
power:94,
color:"#111",
finisher:"Riptide X"
},


{
name:"Cleaner",
real:"Kenny Omega",
power:92,
color:"#2563eb",
finisher:"Omega Blade"
},


{
name:"Salt King",
real:"MJF",
power:91,
color:"#eab308",
finisher:"Diamond Hit"
},


{
name:"Wild Fighter",
real:"Jon Moxley",
power:90,
color:"#991b1b",
finisher:"Death Strike"
},


{
name:"Aerial",
real:"Will Ospreay",
power:93,
color:"#16a34a",
finisher:"Sky Crash"
}


];


let chosen=[];

let a,b;

let hpA=100;
let hpB=100;


const roster=document.getElementById("roster");


fighters.forEach((f,i)=>{


let c=document.createElement("div");

c.className="card";

c.innerHTML=`

<div style="
width:50px;
height:50px;
background:${f.color};
margin:auto;
border-radius:8px">
</div>

<b>${f.name}</b>
<br>
OVR ${f.power}

`;


c.onclick=()=>{


if(chosen.includes(i)){

chosen=chosen.filter(x=>x!==i);
c.classList.remove("selected");

}

else if(chosen.length<2){

chosen.push(i);
c.classList.add("selected");

}


};


roster.appendChild(c);



});





function start(){


if(chosen.length!==2)return;


a=fighters[chosen[0]];
b=fighters[chosen[1]];


hpA=100;
hpB=100;


document.getElementById("menu").classList.remove("active");

document.getElementById("match").classList.add("active");


p1.innerHTML=a.name;
p2.innerHTML=b.name;


draw();


}



function move(){


let attacker=Math.random()>0.5?a:b;

let defender=attacker===a?b:a;


let dmg=Math.floor(Math.random()*15)+8;


dmg+=Math.floor((attacker.power-defender.power)/3);



if(defender===a){

hpA-=dmg;

hpA=Math.max(0,hpA);

hp1.style.width=hpA+"%";


}else{


hpB-=dmg;

hpB=Math.max(0,hpB);

hp2.style.width=hpB+"%";

}



text.innerHTML=

attacker.name+
" usa una mossa devastante contro "+
defender.name+
"!<br><br>Danno: "+
dmg;



draw();



if(hpA<=0 || hpB<=0){


let winner=hpA<=0?b:a;


text.innerHTML=

"🏆 "+winner.name+
" VINCE!<br>FINISHER: "+
winner.finisher;


}



}



function draw(){


let c=document.getElementById("ring");

let ctx=c.getContext("2d");


ctx.clearRect(0,0,400,260);



ctx.fillStyle="#222";

ctx.fillRect(0,0,400,260);



ctx.strokeStyle="#ef4444";

ctx.lineWidth=5;


ctx.strokeRect(40,40,320,160);



drawGuy(ctx,130,150,a.color);

drawGuy(ctx,250,150,b.color);



}



function drawGuy(ctx,x,y,color){


ctx.fillStyle=color;


ctx.fillRect(x,y-40,30,30);


ctx.fillStyle="#ffd6a5";


ctx.fillRect(x+5,y-55,20,20);



ctx.fillStyle=color;


ctx.fillRect(x,y,30,50);



ctx.fillRect(x-10,y+50,10,25);

ctx.fillRect(x+30,y+50,10,25);



ctx.fillRect(x-15,y+10,15,10);

ctx.fillRect(x+30,y+10,15,10);



}



draw();



</script>


</body>
</html>
