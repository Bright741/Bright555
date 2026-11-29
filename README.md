# Bright555

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BRIGHT55</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#100d20;
 color:white;
}
header{
 background:#21183b;
 padding:20px;
 text-align:center;
 border-bottom:2px solid gold;
}
header h1{
 color:gold;
 font-size:32px;
 margin:0;
}
header p{color:#ddd}
nav{
 display:flex;
 justify-content:space-around;
 background:#30234f;
 padding:14px 5px;
}
nav a{color:white;text-decoration:none;font-weight:bold}
.container{padding:18px}
.welcome{
 background:linear-gradient(120deg,#493078,#17102d);
 padding:25px;
 border-radius:15px;
 text-align:center;
}
.welcome h2{color:gold}
.btn{
 background:gold;
 color:#160e25;
 border:0;
 padding:12px 22px;
 border-radius:8px;
 font-weight:bold;
 margin-top:10px;
}
.wallet{
 background:#251b40;
 padding:20px;
 border-radius:12px;
 margin-top:18px;
 text-align:center;
}
.wallet h2{color:gold}
.games{
 display:grid;
 grid-template-columns:1fr 1fr;
 gap:14px;
 margin-top:15px;
}
.game{
 background:#291f45;
 padding:25px 10px;
 border-radius:12px;
 text-align:center;
 border:1px solid #57447e;
}
.game .emoji{font-size:38px}
.game h3{color:gold}
.game button{
 background:#e8b923;
 border:0;
 padding:9px 16px;
 border-radius:7px;
 font-weight:bold;
}
footer{
 text-align:center;
 padding:25px;
 color:#aaa;
}
</style>
</head>
<body>

<header>
<h1>BRIGHT55</h1>
<p>Play • Enjoy • Have Fun</p>
</header>

<nav>
<a href="#home">Home</a>
<a href="#games">Games</a>
<a href="#wallet">Wallet</a>
</nav>

<div class="container" id="home">
<div class="welcome">
<h2>WELCOME TO BRIGHT55</h2>
<p>Your Entertainment Gaming Platform</p>
<button class="btn" onclick="document.getElementById('games').scrollIntoView()">Explore Games</button>
</div>

<div class="wallet" id="wallet">
<h2>DEMO WALLET</h2>
<p>Your Demo Credits</p>
<h1 id="credits">1000</h1>
<button class="btn" onclick="addCredits()">Add Demo Credits</button>
</div>

<h2 id="games">🎮 Game Categories</h2>
<div class="games">
<div class="game">
<div class="emoji">🎰</div>
<h3>Slots Demo</h3>
<button onclick="play('Slots Demo')">Play Now</button>
</div>
<div class="game">
<div class="emoji">🎣</div>
<h3>Fishing Demo</h3>
<button onclick="play('Fishing Demo')">Play Now</button>
</div>
<div class="game">
<div class="emoji">⚽</div>
<h3>Sports</h3>
<button onclick="play('Sports')">Explore</button>
</div>
<div class="game">
<div class="emoji">🧩</div>
<h3>Puzzle</h3>
<button onclick="play('Puzzle')">Play Now</button>
</div>
</div>
</div>

<footer>
<p>© 2026 BRIGHT55</p>
<p>Free Demo Entertainment Platform</p>
</footer>

<script>
let credits=1000;

function addCredits(){
 credits+=100;
 document.getElementById("credits").innerText=credits;
 alert("100 Demo Credits Added!");
}

function play(game){
 alert(game+" Demo Coming Soon!");
}
</script>

</body>
</html>
