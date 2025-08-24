<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Team VNTX — الموقع الرسمي</title>
<style>
:root{
    --purple1:#4b0082; 
    --purple2:#8a2be2; 
    --purple3:#b794ff; 
    --surface:rgba(255,255,255,.08); 
    --surface2:rgba(255,255,255,.14);
    --dark-purple:#2a0055;
}
*{box-sizing:border-box}
body{
    margin:0;
    font-family:'Cairo',system-ui,sans-serif;
    color:#fff;
    background: linear-gradient(120deg,var(--purple1),var(--purple2) 50%,var(--purple3));
    text-align:center;
    scroll-behavior: smooth;
}
header{
    position:sticky;
    top:0;
    z-index:50;
    background:rgba(0,0,0,.45);
    backdrop-filter:blur(10px);
    padding:14px 6vw;
    display:flex;
    align-items:center;
    justify-content:space-between;
    border-bottom:1px solid rgba(255,255,255,.08)
}
header h1{margin:0;font-size:1.25rem;letter-spacing:.5px}
.btn{
    display:inline-block;
    padding:10px 18px;
    border-radius:999px;
    background:var(--purple2);
    color:#fff;
    text-decoration:none;
    font-weight:800;
    transition:.25s;
}
.btn:hover{
    transform:translateY(-2px);
    box-shadow:0 10px 30px rgba(138,43,226,.35);
}
section{
    padding:70px 6vw; 
    opacity:0; 
    transform: translateY(20px); 
    transition: all 0.6s ease-out;
}
section.show{opacity:1; transform: translateY(0);}
.title{font-size:2rem;margin-bottom:8px}
.subtitle{opacity:.9;color:#e9ddff;margin:0 0 24px}
.stats{display:flex;gap:18px;justify-content:center;flex-wrap:wrap}
.stat{min-width:200px;background:var(--surface);border:1px solid rgba(255,255,255,.08);border-radius:16px;padding:16px}
.stat .num{font-size:2.2rem;font-weight:900;color:var(--dark-purple)}
.grid{display:grid;gap:18px;grid-template-columns:repeat(auto-fit,minmax(220px,1fr))}
.card{
    background:var(--surface);
    border:1px solid rgba(255,255,255,.08);
    border-radius:50%;
    padding:14px;
    transition:.25s;
    min-height:300px;
    display:flex;
    flex-direction:column;
    justify-content:flex-start;
}
.card:hover{transform:translateY(-4px);background:var(--surface2);box-shadow:0 10px 24px rgba(138,43,226,.2)}
.card img{
    width: 100%;
    height: 100%;
    aspect-ratio: 1 / 1;
    object-fit: cover;
    border-radius: 50%;
    background:linear-gradient(120deg,var(--purple1),var(--purple2) 50%,var(--purple3)); /* نفس خلفية الموقع */
    display: block;
}
.role{
    color:#cdb8ff;
    font-weight:700;
    margin-top:6px;
}
.name{
    font-weight:900;
    font-size:1.1rem;
    margin:10px 0 4px; /* تعديل المسافة بين الاسم والدور */
}
.tiktok{display:inline-flex;align-items:center;gap:8px;color:#fff;text-decoration:none;font-weight:800;opacity:.9;margin-top:auto}
.tiktok:hover{opacity:1}
iframe{width:100%;height:310px;border:none;border-radius:16px;box-shadow:0 10px 24px rgba(0,0,0,.25)}
.videos{display:grid;gap:18px;grid-template-columns:repeat(auto-fit,minmax(300px,1fr))}
.socials{display:flex;justify-content:center;gap:14px;flex-wrap:wrap}
.socials a{
    width:auto;
    min-width:160px;
    padding:10px 14px;
    border-radius:12px;
    display:grid;
    place-items:center;
    background:var(--surface);
    border:1px solid rgba(255,255,255,.08);
    color:#fff;
    text-decoration:none;
    transition:.2s;
    font-weight:800;
}
.socials a:hover{transform:translateY(-2px);background:var(--surface2)}
footer{padding:26px 6vw;border-top:1px solid rgba(255,255,255,.08);background:rgba(0,0,0,.35)}
@media(max-width:600px){iframe{height:220px}}
#music-control{
    position:fixed;
    bottom:20px;
    right:20px;
    background:var(--purple2);
    border:none;
    border-radius:50%;
    width:60px;
    height:60px;
    font-weight:bold;
    cursor:pointer;
    color:#fff;
    box-shadow:0 8px 20px rgba(0,0,0,.35);
}
</style>
</head>
<body>

<!-- الموسيقى -->
<audio id="bg-music" autoplay loop>
  <source src="music.mp3" type="audio/mpeg">
</audio>
<button id="music-control">⏸</button>

<header>
    <h1>Team VNTX</h1>
    <a class="btn" href="https://discord.gg/vxtm" target="_blank">انضم للديسكورد</a>
</header>

<section id="welcome">
    <h2 class="title">مرحبًا بكم في الموقع الرسمي لفريق VNTX</h2>
</section>

<section id="stats">
    <h3 class="title">الإحصاءات</h3>
    <div class="stats">
        <div class="stat">
            <div id="members" class="num">0</div>
            <div>عدد الأعضاء</div>
        </div>
        <div class="stat">
            <div id="designers" class="num">0</div>
            <div>عدد المصممين</div>
        </div>
    </div>
</section>

<!-- مثال على عضو -->
<section id="owner">
    <h3 class="title">الأونر</h3>
    <div class="grid">
        <div class="card">
            <a href="https://www.tiktok.com/@2zdx_?_t=ZS-8z3z41XY9hQ&_r=1" target="_blank">
                <img src="https://i.postimg.cc/tCq5Dzyw/Screenshot-20250821-174424-com-zhiliaoapp-musically-Enlarge-Avatar-Activity.jpg" alt="ZDX">
                <div class="name">ZDX</div>
            </a>
            <div class="role">Owner</div>
            <a class="tiktok" href="https://www.tiktok.com/@2zdx_?_t=ZS-8z3z41XY9hQ&_r=1" target="_blank">TikTok</a>
        </div>
    </div>
</section>

<footer>حقوق Team VNTX - فريق فنتكس</footer>

<script>
function animateCounter(id, end, duration){
    const el = document.getElementById(id);
    let n=0; 
    const step = Math.max(10, Math.floor(duration/Math.max(end,1)));
    const timer = setInterval(()=>{
        n++; 
        el.textContent=n; 
        if(n>=end) clearInterval(timer); 
    }, step);
}
animateCounter('members', 700, 1200);
animateCounter('designers', 100, 1200);

window.addEventListener('scroll', ()=>{
    document.querySelectorAll('section').forEach(sec=>{
        const top = sec.getBoundingClientRect().top;
        if(top < window.innerHeight - 50) sec.classList.add('show');
    });
});

// زر الموسيقى
const music = document.getElementById('bg-music');
const btn = document.getElementById('music-control');
btn.addEventListener('click', ()=>{
    if(music.paused){
        music.play();
        btn.textContent = "⏸";
    }else{
        music.pause();
        btn.textContent = "▶️";
    }
});
</script>

</body>
</html>
