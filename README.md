index.html# rosaire-digital
Studio numérique ROSAIRE DIGITAL.
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="ROSAIRE DIGITAL — Création de visuels, flyers et CV professionnels au Burkina Faso.">
<title>ROSAIRE DIGITAL | La technologie au service de vos ambitions</title>
<style>
:root{--navy:#07132f;--blue:#08bde8;--white:#f7fbff;--muted:#a9bad0;--card:#101f40}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:var(--navy);color:var(--white);line-height:1.6}
header{padding:18px 6%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #203253}
.brand{font-weight:900;letter-spacing:1.5px;font-size:20px}.brand span{color:var(--blue)}
nav a{color:var(--white);text-decoration:none;margin-left:18px;font-size:14px}
.hero{padding:76px 7% 66px;text-align:center;background:radial-gradient(ellipse at top,#123a67 0%,var(--navy) 65%)}
.badge{display:inline-block;border:1px solid #167da4;color:#69dcfa;border-radius:30px;padding:6px 14px;font-size:12px;letter-spacing:1px}
h1{font-size:clamp(36px,7vw,62px);line-height:1.08;margin:22px auto;max-width:850px}
h1 span{color:var(--blue)}.hero p{max-width:650px;margin:0 auto 28px;color:var(--muted);font-size:17px}
.btn{display:inline-block;padding:13px 22px;border-radius:9px;background:var(--blue);color:#03142b;font-weight:800;text-decoration:none;margin:6px}
.btn.secondary{background:transparent;border:1px solid #4c729b;color:var(--white)}
section{padding:55px 7%}.section-title{text-align:center;margin:0 0 8px;font-size:30px}.sub{text-align:center;color:var(--muted);margin:0 auto 30px;max-width:600px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:17px}
.card{background:var(--card);border:1px solid #24385d;border-radius:15px;padding:23px}
.icon{font-size:27px}.card h3{margin:10px 0 5px}.card p{color:var(--muted);font-size:14px;min-height:44px}.price{color:#62ddfb;font-weight:900;font-size:21px}
.about{background:#0b1b39}.steps{max-width:760px;margin:auto;display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:16px}
.step{padding:18px;border-left:3px solid var(--blue);background:#102344;border-radius:8px}.step b{display:block;margin-bottom:5px}
.cta{text-align:center}.cta p{color:var(--muted)}
footer{text-align:center;padding:24px;color:#8ea4bf;border-top:1px solid #203253;font-size:13px}
.small{font-size:12px;color:#8ea4bf;max-width:700px;margin:18px auto 0}
@media(max-width:600px){nav{display:none}.hero{padding-top:55px}section{padding:43px 6%}}
</style>
</head>
<body>
<header>
  <div class="brand">ROSAIRE <span>DIGITAL</span></div>
  <nav><a href="#services">Services</a><a href="#apropos">À propos</a><a href="#contact">Contact</a></nav>
</header>
<main>
  <section class="hero">
    <span class="badge">STUDIO NUMÉRIQUE • BURKINA FASO</span>
    <h1>Vos idées méritent une <span>image professionnelle.</span></h1>
    <p>Des créations visuelles simples, soignées et accessibles pour présenter votre activité, vos projets et vos compétences.</p>
    <a class="btn" href="#services">Découvrir nos services</a>
    <a class="btn secondary" href="#contact">Nous contacter</a>
  </section>
  <section id="services">
    <h2 class="section-title">Nos services</h2>
    <p class="sub">Des prestations de démarrage. Le prix et le délai sont confirmés avant chaque commande.</p>
    <div class="grid">
      <article class="card"><div class="icon">🎨</div><h3>Affiche publicitaire</h3><p>Un visuel clair pour présenter une offre, un événement ou une activité.</p><div class="price">À partir de 1 500 F CFA</div></article>
      <article class="card"><div class="icon">📄</div><h3>CV professionnel</h3><p>Une mise en page lisible et organisée pour valoriser un parcours.</p><div class="price">À partir de 1 500 F CFA</div></article>
      <article class="card"><div class="icon">📱</div><h3>Visuel réseaux sociaux</h3><p>Un visuel adapté à une publication Facebook, Instagram ou WhatsApp.</p><div class="price">À partir de 1 000 F CFA</div></article>
      <article class="card"><div class="icon">📣</div><h3>Pack publicitaire</h3><p>Un ensemble de visuels coordonnés pour communiquer sur votre activité.</p><div class="price">À partir de 5 000 F CFA</div></article>
    </div>
  </section>
  <section class="about" id="apropos">
    <h2 class="section-title">À propos de ROSAIRE DIGITAL</h2>
    <p class="sub">Notre ambition est d'aider les petites activités, les associations et les particuliers à mieux présenter leurs idées grâce aux outils numériques.</p>
    <div class="steps">
      <div class="step"><b>1. Vous expliquez</b>Décrivez votre besoin et fournissez les informations utiles.</div>
      <div class="step"><b>2. Nous confirmons</b>Nous validons ensemble le prix, le délai et le contenu.</div>
      <div class="step"><b>3. Vous vérifiez</b>Vous relisez le résultat et demandez les corrections convenues.</div>
    </div>
  </section>
  <section class="cta" id="contact">
    <h2 class="section-title">Parlons de votre projet</h2>
    <p>Contactez-nous sur WhatsApp pour demander un renseignement ou un devis.</p>
    <!-- Remplacez 226XXXXXXXX par un numéro WhatsApp autorisé, au format international sans + ni espaces. -->
    <a class="btn" id="wa" href="https://wa.me/226XXXXXXXX?text=Bonjour%20ROSAIRE%20DIGITAL%2C%20je%20souhaite%20un%20renseignement." target="_blank" rel="noopener">Contacter sur WhatsApp</a>
    <p class="small">Le bouton WhatsApp sera activé après ajout d'un numéro professionnel dont le propriétaire a donné son accord. Ne publiez pas de numéro personnel sans autorisation.</p>
  </section>
</main>
<footer>© <span id="year"></span> ROSAIRE DIGITAL — La technologie au service de vos ambitions.<br>Les tarifs sont indicatifs et confirmés avant toute commande.</footer>
<script>document.getElementById('year').textContent=new Date().getFullYear();</script>
</body>
</html>