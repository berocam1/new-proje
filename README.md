<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bir Hikâye</title>

<style>
:root{
  --pink:#e91e63;
  --dark:#0b0612;
}

body{
  margin:0;
  min-height:100vh;
  background:radial-gradient(circle at top,#2b1b2f 0%,#090012 100%);
  display:flex;
  justify-content:center;
  align-items:center;
  font-family:'Segoe UI',sans-serif;
  overflow:hidden;
  color:#fff;
  transition:background 10s linear;
}

/* Kart */
.card{
  background:rgba(255,255,255,.96);
  color:#333;
  width:92%;
  max-width:440px;
  padding:30px;
  border-radius:30px;
  text-align:center;
  box-shadow:0 35px 70px rgba(0,0,0,.5);
  animation:heartbeat 4s infinite;
  z-index:2;
}

@keyframes heartbeat{
  0%,100%{transform:scale(1)}
  50%{transform:scale(1.03)}
}

/* Giriş */
input{
  width:100%;
  padding:13px;
  border-radius:25px;
  border:1px solid #ccc;
  text-align:center;
  font-size:15px;
  margin:12px 0;
}

button{
  padding:13px 24px;
  border-radius:30px;
  border:none;
  font-size:14px;
  cursor:pointer;
  transition:.3s;
}

.enter{
  background:#3a1c40;
  color:#fff;
}
.enter:hover{transform:scale(1.05)}

.yes{
  background:var(--pink);
  color:#fff;
}
.yes:hover{transform:scale(1.12)}

.no{
  background:#eee;
  color:#666;
}

/* Yazılar */
p{
  font-size:15px;
  line-height:1.7;
  min-height:24px;
}

.question{
  font-size:19px;
  font-weight:bold;
  color:var(--pink);
  margin:24px 0;
}

.result{
  display:none;
  margin-top:22px;
  font-size:16px;
  font-weight:bold;
  color:var(--pink);
}

/* Düşen objeler */
.fall{
  position:fixed;
  top:-30px;
  animation:fall linear forwards;
  z-index:1;
}

@keyframes fall{
  to{
    transform:translateY(130vh) rotate(360deg);
    opacity:0;
  }
}

/* Yıldız */
.star{
  position:fixed;
  width:2px;
  height:2px;
  background:white;
  opacity:.6;
}
</style>
</head>

<body>

<div class="card">
  <!-- LOGIN -->
  <div id="login">
    <p>Bu sayfa rastgele açılmaz…</p>
    <p>Bir anı, bir anahtar ister 🔐</p>
    <input type="password" id="password" placeholder="Şifre">
    <button class="enter" onclick="checkPassword()">Giriş</button>
  </div>

  <!-- CONTENT -->
  <div id="content" style="display:none">
    <p class="type"></p>
    <p class="type"></p>
    <p class="type"></p>
    <p class="type"></p>

    <div class="question">Benimle çıkar mısın?</div>

    <button class="yes" onclick="accept()">Evet 💖</button>
    <button class="no" id="noBtn">Hayır 🙈</button>

    <div class="result" id="result"></div>
  </div>
</div>

<!-- MÜZİK -->
<audio id="music" loop>
  <source src="https://www.bensound.com/bensound-music/bensound-tenderness.mp3">
</audio>

<script>
/* ===== AYARLAR ===== */
const PASSWORD="1710";
const NAME="Buse";

/* Metinler */
const texts=[
  "Bazı hisler sessizce başlar…",
  "Ne zaman geldiğini fark etmezsin.",
  "27 Mayıs’ta başlayan bu hikâye,",
  "zamanla kalbin bir parçası oldu."
];

/* LOGIN */
function checkPassword(){
  if(password.value===PASSWORD){
    login.style.display="none";
    content.style.display="block";
    startTyping();
    fadeInMusic();
    createStars();
    if(navigator.vibrate) navigator.vibrate(200);
  }else{
    alert("Bu hikâye herkese açılmaz… 💫");
  }
}

/* TYPE */
function startTyping(){
  const els=document.querySelectorAll(".type");
  let i=0,j=0;
  function type(){
    if(i<texts.length){
      if(j<texts[i].length){
        els[i].innerHTML+=texts[i][j++];
        setTimeout(type,45);
      }else{
        i++;j=0;
        setTimeout(type,500);
      }
    }
  }
  type();
}

/* MUSIC */
function fadeInMusic(){
  const m=music;
  m.volume=0;
  m.play();
  let v=0;
  const f=setInterval(()=>{
    if(v<0.65){
      v+=0.02;
      m.volume=v;
    }else clearInterval(f);
  },200);
}

/* EVET */
function accept(){
  result.style.display="block";
  result.innerText=`${NAME}… bu hikâye artık ikimizin 💕`;
  for(let i=0;i<70;i++)createFall();
  if(navigator.vibrate) navigator.vibrate([100,60,120]);
}

/* FALL */
function createFall(){
  const e=document.createElement("div");
  e.className="fall";
  e.innerText=["💖","🌹","✨"][Math.floor(Math.random()*3)];
  e.style.left=Math.random()*100+"vw";
  e.style.fontSize=Math.random()*14+18+"px";
  e.style.animationDuration=(Math.random()*3+4)+"s";
  document.body.appendChild(e);
  setTimeout(()=>e.remove(),8000);
}

/* HAYIR KAÇIYOR */
noBtn.addEventListener("mouseover",()=>{
  noBtn.style.transform=
    `translate(${Math.random()*240-120}px,${Math.random()*240-120}px)`;
});

/* STARS */
function createStars(){
  for(let i=0;i<60;i++){
    const s=document.createElement("div");
    s.className="star";
    s.style.left=Math.random()*100+"vw";
    s.style.top=Math.random()*100+"vh";
    s.style.opacity=Math.random();
    document.body.appendChild(s);
  }
}
</script>

</body>
</html># new-proje