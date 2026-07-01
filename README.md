<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🌺 I'm Sorry</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,Helvetica,sans-serif;
}

body{
    background:linear-gradient(to bottom,#0d0d0d,#1c1c1c);
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
    overflow:hidden;
}

/* Stars */
.stars{
    position:fixed;
    width:100%;
    height:100%;
    background:
    radial-gradient(white 1px, transparent 1px),
    radial-gradient(white 1px, transparent 1px);
    background-size:120px 120px;
    background-position:0 0,60px 60px;
    opacity:.15;
    animation:twinkle 6s infinite alternate;
}

@keyframes twinkle{
from{opacity:.1;}
to{opacity:.3;}
}

/* Rain */
.rain{
    position:fixed;
    width:100%;
    height:100%;
    background-image:
    linear-gradient(transparent 95%,rgba(255,255,255,.3));
    background-size:2px 22px;
    animation:rain 0.5s linear infinite;
    opacity:.2;
}

@keyframes rain{
from{transform:translateY(-20px);}
to{transform:translateY(20px);}
}

.container{
    position:relative;
    z-index:10;
    width:90%;
    max-width:700px;
    background:rgba(255,255,255,.08);
    backdrop-filter:blur(10px);
    border:1px solid rgba(255,255,255,.1);
    border-radius:20px;
    padding:40px;
    text-align:center;
    animation:fadeIn 1.5s;
}

@keyframes fadeIn{
from{
opacity:0;
transform:translateY(20px);
}
to{
opacity:1;
transform:translateY(0);
}
}

.flower{
font-size:60px;
animation:pulse 2s infinite;
}

@keyframes pulse{
0%,100%{transform:scale(1);}
50%{transform:scale(1.15);}
}

h2{
margin-top:15px;
}

.subtitle{
color:#cfcfcf;
margin:15px 0 35px;
}

button{
padding:15px 35px;
font-size:18px;
border:none;
border-radius:12px;
background:#ff6b81;
color:white;
cursor:pointer;
transition:.3s;
box-shadow:0 0 20px rgba(255,107,129,.5);
}

button:hover{
transform:scale(1.05);
box-shadow:0 0 35px rgba(255,107,129,.8);
}

#message{
display:none;
margin-top:35px;
text-align:left;
line-height:1.8;
font-size:18px;
animation:fadeIn 1.5s;
white-space:pre-line;
}

#footer{
display:none;
margin-top:30px;
font-style:italic;
color:#bdbdbd;
animation:fadeIn 2s;
}
</style>

</head>

<body>

<div class="stars"></div>
<div class="rain"></div>

<div class="container">

<div class="flower">🌺</div>

<h2>Hey, Aro.</h2>

<p class="subtitle">
I made this because I wanted to say something.
</p>

<button onclick="showMessage()" id="btn">
🌺 Please... I'm Sorry
</button>

<div id="message">

Sorry aro, I didn't mean to crash out on you cro.

I know I messed up, and I regret how I acted.

It's okay if you want to break ties. I'll respect your decision, and I won't hold it against you.

I just didn't want to leave things without letting you know that I'm genuinely sorry.

I hope life treats you well, and I hope you find people who make you smile.

Thank you for everything.

Take care, Aro. 🌺

</div>

<div id="footer">
No need to reply. I just wanted to apologize.
</div>

</div>

<script>
function showMessage(){

document.getElementById("btn").style.display="none";

document.getElementById("message").style.display="block";

setTimeout(function(){
document.getElementById("footer").style.display="block";
},1000);

}
</script>

</body>
</html># Arohini
