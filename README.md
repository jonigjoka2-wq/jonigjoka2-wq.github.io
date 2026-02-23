<!DOCTYPE html>
<html lang="sq">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shërbime Kreative</title>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --primary: #00d4ff;
  --secondary: #ff00ff;
  --light-bg: #f4f4f8;
  --dark-bg: #0f0f15;
  --light-text: #121212;
  --dark-text: #ffffff;
}

* { margin:0; padding:0; box-sizing:border-box; font-family: 'Montserrat', sans-serif; }

body.light { background: var(--light-bg); color: var(--light-text); transition:0.5s; }
body.dark { background: var(--dark-bg); color: var(--dark-text); transition:0.5s; }

header {
  position: fixed;
  top:0; left:0; right:0;
  display:flex; justify-content: space-between; align-items: center;
  padding:20px 50px; background: rgba(0,0,0,0.7);
  z-index: 1000; backdrop-filter: blur(10px);
}
header img { height: 60px; }
.navbar button { margin-left: 15px; padding:10px 20px; border:none; border-radius:50px; font-weight:600; background: linear-gradient(90deg, var(--primary), var(--secondary)); color:white; cursor:pointer; transition:0.3s; }
.navbar button:hover { transform: scale(1.1); }

.theme-toggle { cursor:pointer; padding:10px 20px; border:2px solid var(--primary); border-radius:50px; transition:0.3s; }
.theme-toggle:hover { transform:scale(1.05); background: var(--primary); color:white; }

.hero {
  height:100vh; display:flex; align-items:center; justify-content:center; flex-direction:column;
  background: linear-gradient(120deg, #0f0f15, #12121d);
  position: relative; overflow:hidden;
}
#particles {
  position:absolute; top:0; left:0; width:100%; height:100%; z-index:0;
}
.hero-content { position:relative; z-index:1; text-align:center; animation:fadeIn 2s ease-in-out;}
.hero h1 { font-size:4rem; color:white; margin-bottom:20px; }
.hero p { font-size:1.5rem; color:white; }

@keyframes fadeIn { from {opacity:0; transform: translateY(-50px);} to {opacity:1; transform:translateY(0);} }

section { padding:120px 50px; max-width:1200px; margin:auto; }
h2 { margin-bottom:50px; font-size:2.5rem; text-align:center; }

.pricing { display:flex; gap:50px; flex-wrap:wrap; justify-content:center; }
.card {
  flex:1 1 300px; border-radius:25px;
  padding:30px; background: linear-gradient(135deg, rgba(0,212,255,0.15), rgba(255,0,255,0.15));
  backdrop-filter: blur(10px); border:2px solid transparent;
  position:relative; overflow:hidden; cursor:pointer; transition:0.5s;
  opacity:0; transform:translateY(50px); 
}
.card.show { opacity:1; transform:translateY(0); transition:0.8s ease-out; }
.card::before {
  content:""; position:absolute; top:0; left:0; width:100%; height:100%;
  background: linear-gradient(45deg, var(--primary), var(--secondary), var(--primary));
  opacity:0; transition:0.5s; z-index:0; filter: blur(30px);
}
.card:hover::before { opacity:0.3; }
.card:hover { transform:scale(1.05); border:2px solid var(--primary); box-shadow:0 15px 40px rgba(0,0,0,0.35); }
.card h3 { margin-bottom:15px; font-size:1.8rem; color: var(--primary); position:relative; z-index:1; }
.card p { margin-bottom:10px; font-size:1rem; line-height:1.5; position:relative; z-index:1; }

footer { text-align:center; padding:60px; background: linear-gradient(90deg, var(--primary), var(--secondary)); color:white; font-size:1rem; }

.page { display:none; }
.page.active { display:block; }

.navbar { display:flex; flex-wrap:wrap; }

@media(max-width:768px){
  .pricing { flex-direction:column; }
  header { flex-direction:column; gap:15px; padding:15px 20px; }
  .hero h1 { font-size:3rem; }
  .hero p { font-size:1.2rem; }
}
</style>
</head>
<body class="light">
<header>
  <div class="navbar">
    <button onclick="showPage('website')">Faqja e Webside</button>
    <button onclick="showPage('logos')">Logo</button>
    <button onclick="showPage('video')">Video</button>
  </div>
  <div class="theme-toggle" onclick="toggleTheme()">Ndrysho Temën</div>
</header>

<div class="hero">
  <div id="particles"></div>
  <div class="hero-content">
    <h1>Shërbime Kreative, Dhe Profesionale</h1>
    <p>Krijojmë eksperienca digjitale që mbeten në mendje</p>
  </div>
</div>

<!-- Website Page -->
<section id="website" class="page active">
  <h2>Shërbime për Webside</h2>
  <div class="pricing">
    <div class="card">
      <h3>Webside Bazike</h3>
      <p>3 faqe të thjeshta, responsive.</p>
      <p>Perfekte për biznese të vogla.</p>
      <p>Cmimi: 39.99€</p>
    </div>
    <div class="card">
      <h3>Webside Premium</h3>
      <p>10+ faqe, SEO e optimizuar, forma & galeri përfshirë.</p>
      <p>Animacione të personalizuara dhe elemente interaktive.</p>
      <p>Cmimi: 59.99€</p>
    </div>
  </div>
</section>

<!-- Logos Page -->
<section id="logos" class="page">
  <h2>Dizajn Logo</h2>
  <div class="pricing">
    <div class="card">
      <h3>Logo Bazike</h3>
      <p>1 koncept, 2 rishikime.</p>
      <p>Format PNG i rezolucion të lartë.</p>
      <p>Cmimi: 7.99€</p>
    </div>
    <div class="card">
      <h3>Logo Premium</h3>
      <p>3 koncepte, rishikime të pakufizuara.</p>
      <p>Vektore, PNG dhe favicon përfshirë.</p>
      <p>Cmimi: 11.99€</p>
    </div>
  </div>
</section>

<!-- Video Page -->
<section id="video" class="page">
  <h2>Editimi dhe Problemet me Video</h2>
  <div class="pricing">
    <div class="card">
      <h3>Editim Bazik</h3>
      <p>Editim perfekt per biznese te vogla.</p>
      <p>Cmimi: 14.99€</p>
    </div>
    <div class="card">
      <h3>Editim Premium</h3>
      <p>Editim me gjate i punuar dhe me profesional.</p>
      <p>Cmimi: 21.99€</p>
    </div>
  </div>
</section>

<footer>
  <p>&copy; 2026 Shërbime Kreative</p>
  <p>WhatsApp: +383 45 718 302 | Viber: +383 45 718 302</p>
</footer>

<script src="https://cdn.jsdelivr.net/particles.js/2.0.0/particles.min.js"></script>
<script>
function showPage(pageId){
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById(pageId).classList.add('active');
}

function toggleTheme(){
  document.body.classList.toggle('dark');
  document.body.classList.toggle('light');
}

// Scroll animation for cards
const cards = document.querySelectorAll('.card');
function checkCards(){
  const triggerBottom = window.innerHeight / 5 * 4;
  cards.forEach(card => {
    const cardTop = card.getBoundingClientRect().top;
    if(cardTop < triggerBottom){ card.classList.add('show'); }
  });
}
window.addEventListener('scroll', checkCards);
checkCards();

// Particles background
particlesJS("particles", {
  "particles": {
    "number": { "value": 80, "density": {"enable": true, "value_area": 800} },
    "color": {"value": "#00d4ff"},
    "shape": {"type": "circle"},
    "opacity": {"value":0.5,"random":true},
    "size":{"value":3,"random":true},
    "line_linked":{"enable":true,"distance":150,"color":"#00d4ff","opacity":0.2,"width":1},
    "move":{"enable":true,"speed":2,"direction":"none","random":true,"straight":false,"out_mode":"out"}
  },
  "interactivity": {"detect_on":"canvas","events":{"onhover":{"enable":true,"mode":"repulse"}}},
  "retina_detect": true
});
</script>

</body>
</html>
