<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Utkarsh Pandey — 99.1% Pure</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
<style>
:root{
  --bg:#0a0a0c;
  --surface:#131412;
  --green:#39ff14;
  --green-dim:#146607;
  --red:#c81e1e;
  --text:#f4f1e8;
  --muted:#8b8b82;
  --glass:rgba(57,255,20,0.05);
  --glass-border:rgba(244,241,232,0.09);
}
*{margin:0;padding:0;box-sizing:border-box;cursor:none;}
html{scroll-behavior:smooth;}
body{background:var(--bg);color:var(--text);font-family:'Inter',sans-serif;overflow-x:hidden;width:100%;-webkit-font-smoothing:antialiased;}
::-webkit-scrollbar{width:0;}
.font-display{font-family:'Oswald',sans-serif;letter-spacing:0.02em;font-weight:600;text-transform:uppercase;}
.font-mono{font-family:'IBM Plex Mono',monospace;}

/* ============ CURSOR ============ */
.cursor-dot{position:fixed;width:5px;height:5px;background:var(--green);border-radius:50%;pointer-events:none;z-index:10002;transform:translate(-50%,-50%);box-shadow:0 0 8px var(--green);}
.cursor-ring{position:fixed;width:30px;height:30px;border:1px solid rgba(57,255,20,0.5);border-radius:50%;pointer-events:none;z-index:10001;transform:translate(-50%,-50%);transition:width .3s,height .3s,border-color .3s,background .3s;}
.cursor-ring.hover{width:60px;height:60px;border-color:var(--green);background:rgba(57,255,20,0.08);}

/* ============ AMBIENT LAYERS ============ */
#canvas-container{position:fixed;top:0;left:0;width:100vw;height:100vh;z-index:1;pointer-events:none;}
.vignette{position:fixed;inset:0;pointer-events:none;z-index:2;background:radial-gradient(ellipse at center, transparent 25%, rgba(10,10,12,0.92) 92%);}
.grain{position:fixed;inset:0;pointer-events:none;z-index:9996;opacity:0.045;mix-blend-mode:overlay;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3'/%3E%3C/filter%3E%3Crect width='200' height='200' filter='url(%23n)'/%3E%3C/svg%3E");}
.hazard-overlay{position:fixed;inset:0;pointer-events:none;z-index:9994;background:rgba(57,255,20,0.025);opacity:0;}

/* ============ LOADER ============ */
#loader{position:fixed;inset:0;z-index:10005;background:var(--bg);display:flex;align-items:center;justify-content:center;flex-direction:column;gap:22px;transition:opacity .9s ease,visibility .9s;}
#loader.hidden{opacity:0;visibility:hidden;}
.loader-text{font-family:'Oswald',sans-serif;font-size:20px;letter-spacing:0.18em;color:var(--green);text-transform:uppercase;text-shadow:0 0 14px rgba(57,255,20,0.7),0 0 32px rgba(57,255,20,0.3);}
.loader-bar{width:220px;height:2px;background:rgba(244,241,232,0.08);position:relative;overflow:hidden;}
.loader-fill{position:absolute;top:0;left:0;height:100%;width:0%;background:var(--green);box-shadow:0 0 10px var(--green);}
.loader-percent{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--muted);letter-spacing:0.3em;text-transform:uppercase;}

/* ============ NAV ============ */
nav{position:fixed;top:0;left:0;right:0;z-index:100;padding:24px 32px;display:flex;justify-content:space-between;align-items:center;}
.nav-logo{font-family:'Oswald',sans-serif;font-size:19px;color:var(--green);text-decoration:none;letter-spacing:0.06em;font-weight:700;text-shadow:0 0 10px rgba(57,255,20,0.5);}
.menu-btn{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:0.15em;font-weight:500;display:flex;align-items:center;gap:8px;background:transparent;border:1px solid var(--glass-border);padding:10px 16px;transition:all .3s;}
.menu-btn:hover{color:var(--text);border-color:var(--green);box-shadow:0 0 12px rgba(57,255,20,0.25);}

#menu-overlay{position:fixed;inset:0;z-index:9000;background:rgba(10,10,12,0.98);backdrop-filter:blur(16px);display:flex;flex-direction:column;justify-content:space-between;opacity:0;visibility:hidden;transition:opacity .4s,visibility .4s;overflow-y:auto;}
#menu-overlay.active{opacity:1;visibility:visible;}
.menu-nav{display:flex;justify-content:space-between;align-items:center;padding:24px 32px;flex-shrink:0;}
.menu-links{flex:1;display:flex;flex-direction:column;justify-content:center;padding:0 8vw;gap:10px;}
.menu-link{font-family:'Oswald',sans-serif;font-size:clamp(24px,4vw,42px);color:transparent;-webkit-text-stroke:1px var(--text);text-decoration:none;line-height:1.25;display:flex;align-items:center;gap:20px;opacity:0;transform:translateY(20px);transition:color .4s,-webkit-text-stroke .4s,transform .4s;white-space:nowrap;text-transform:uppercase;}
#menu-overlay.active .menu-link{opacity:1;transform:translateY(0);}
#menu-overlay.active .menu-link:nth-child(1){transition-delay:.08s;}
#menu-overlay.active .menu-link:nth-child(2){transition-delay:.14s;}
#menu-overlay.active .menu-link:nth-child(3){transition-delay:.2s;}
#menu-overlay.active .menu-link:nth-child(4){transition-delay:.26s;}
#menu-overlay.active .menu-link:nth-child(5){transition-delay:.32s;}
.menu-link span{font-family:'IBM Plex Mono',monospace;font-size:13px;color:var(--green);}
.menu-link:hover{color:var(--green);-webkit-text-stroke:1px transparent;transform:translateX(14px);text-shadow:0 0 16px rgba(57,255,20,0.5);}
.menu-socials{display:flex;gap:24px;padding:32px 8vw;border-top:1px solid var(--glass-border);flex-wrap:wrap;flex-shrink:0;}
.menu-socials a{font-family:'IBM Plex Mono',monospace;font-size:13px;color:var(--muted);text-decoration:none;letter-spacing:0.1em;transition:color .3s;}
.menu-socials a:hover{color:var(--green);}

/* ============ BUTTONS ============ */
.btn-magnetic{position:relative;overflow:hidden;display:inline-flex;align-items:center;gap:14px;padding:17px 30px;background:transparent;color:var(--text);font-family:'IBM Plex Mono',monospace;font-weight:500;font-size:12px;text-decoration:none;border:1px solid var(--green);text-transform:uppercase;letter-spacing:0.15em;transition:color .3s,box-shadow .3s;}
.btn-magnetic .btn-content{position:relative;z-index:2;display:flex;align-items:center;gap:10px;}
.btn-magnetic::before{content:'';position:absolute;top:0;left:0;width:0;height:100%;background:var(--green);transition:width .5s cubic-bezier(.16,1,.3,1);z-index:1;}
.btn-magnetic:hover::before{width:100%;}
.btn-magnetic:hover{color:var(--bg);box-shadow:0 0 24px rgba(57,255,20,0.4);}

/* ============ SECTION LABEL ============ */
section{position:relative;z-index:10;}
.section-label{font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:0.3em;color:var(--green);text-transform:uppercase;margin-bottom:20px;display:flex;align-items:center;gap:14px;}
.section-label::before{content:'';width:28px;height:1px;background:var(--green);}
.section-label .tag{color:var(--muted);}

/* ============ HERO — PERIODIC TABLE NAME ============ */
#hero{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:110px 5vw 60px;position:relative;}
.hero-eyebrow{font-family:'IBM Plex Mono',monospace;font-size:12px;letter-spacing:0.35em;color:var(--muted);text-transform:uppercase;margin-bottom:28px;opacity:0;}
.hero-eyebrow.visible{animation:fadeUp 1s ease forwards;}
@keyframes fadeUp{from{opacity:0;transform:translateY(12px);}to{opacity:1;transform:translateY(0);}}

.element-name{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;max-width:1100px;}
.element-tile{width:clamp(46px,7vw,86px);height:clamp(46px,7vw,86px);border:2px solid var(--green);position:relative;display:flex;align-items:center;justify-content:center;background:rgba(57,255,20,0.04);opacity:0;transform:translateY(24px) rotateX(30deg);box-shadow:0 0 18px rgba(57,255,20,0.15) inset;}
.element-tile .num{position:absolute;top:4px;left:6px;font-family:'IBM Plex Mono',monospace;font-size:clamp(7px,0.9vw,10px);color:var(--green);}
.element-tile .sym{font-family:'Oswald',sans-serif;font-size:clamp(20px,3.2vw,38px);font-weight:700;color:var(--text);text-shadow:0 0 10px rgba(57,255,20,0.5);}
.element-tile .weight{position:absolute;bottom:4px;font-family:'IBM Plex Mono',monospace;font-size:clamp(6px,0.7vw,8px);color:var(--muted);}

.hero-sub{font-size:15px;color:var(--muted);max-width:620px;text-align:center;margin-top:44px;line-height:1.7;font-weight:300;opacity:0;transform:translateY(20px);transition:all 1s ease .6s;font-family:'IBM Plex Mono',monospace;padding:0 16px;}
.hero-sub.visible{opacity:1;transform:translateY(0);}
.hero-cta{opacity:0;transform:translateY(20px);transition:all 1s ease .9s;margin-top:36px;}
.hero-cta.visible{opacity:1;transform:translateY(0);}

/* ============ MANIFESTO / EVIDENCE TAG ============ */
#manifesto{min-height:55vh;display:flex;align-items:center;justify-content:center;padding:100px 32px;}
.tag-box{max-width:880px;border:1px dashed var(--glass-border);padding:48px 40px;position:relative;background:rgba(57,255,20,0.02);}
.tag-box::before{content:'EVIDENCE — EXHIBIT 01-A';position:absolute;top:-13px;left:24px;background:var(--bg);padding:0 10px;font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--green);letter-spacing:0.15em;}
.manifesto-text{font-family:'Oswald',sans-serif;font-size:clamp(20px,3vw,34px);font-weight:500;line-height:1.5;text-align:center;color:var(--muted);letter-spacing:0.01em;text-transform:none;}
.manifesto-text .word{display:inline-block;opacity:0;filter:blur(6px);transform:translateY(14px);margin-right:0.22em;}
.manifesto-text .word.highlight{color:var(--green);text-shadow:0 0 10px rgba(57,255,20,0.5);}

/* ============ ABOUT / PROFILE CARD ============ */
#about{max-width:1000px;margin:0 auto;padding:100px 32px;}
.profile-card{border:1px solid var(--glass-border);background:rgba(255,255,255,0.012);padding:44px;position:relative;}
.profile-card::before{content:'SUBJECT FILE';position:absolute;top:-13px;left:28px;background:var(--bg);padding:0 10px;font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--green);letter-spacing:0.15em;}
.profile-row{display:flex;justify-content:space-between;padding:10px 0;border-bottom:1px solid var(--glass-border);font-family:'IBM Plex Mono',monospace;font-size:13px;}
.profile-row:last-of-type{border-bottom:none;}
.profile-row .k{color:var(--muted);text-transform:uppercase;letter-spacing:0.1em;}
.profile-row .v{color:var(--text);text-align:right;}
.profile-desc{margin-top:28px;font-size:14.5px;color:var(--muted);line-height:1.8;font-weight:300;}
.profile-desc b{color:var(--text);font-weight:600;}

/* ============ PROJECTS (COOKS) ============ */
#projects{max-width:1400px;margin:0 auto;padding:100px 32px;}
.project-item{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:center;margin-bottom:110px;border:1px solid var(--glass-border);padding:32px;position:relative;background:rgba(255,255,255,0.012);}
.project-item::before{content:attr(data-file);position:absolute;top:-13px;left:28px;background:var(--bg);padding:0 10px;font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--green);letter-spacing:0.15em;text-transform:uppercase;}
.project-item:last-child{margin-bottom:0;}
.project-item:nth-child(even) .project-visual{order:2;}
.project-visual{border:1px solid var(--glass-border);padding:28px;min-height:280px;display:flex;flex-direction:column;justify-content:center;gap:22px;background:radial-gradient(circle at 30% 20%, rgba(57,255,20,0.06), transparent 60%);}
.purity-label{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:0.15em;display:flex;justify-content:space-between;}
.purity-label .pct{color:var(--green);font-weight:600;}
.purity-meter{width:100%;height:10px;background:rgba(244,241,232,0.06);position:relative;overflow:hidden;}
.purity-fill{height:100%;width:0%;background:linear-gradient(90deg,var(--green-dim),var(--green));box-shadow:0 0 12px rgba(57,255,20,0.6);}
.stat-line{display:flex;justify-content:space-between;font-family:'IBM Plex Mono',monospace;font-size:12px;color:var(--muted);padding:6px 0;border-bottom:1px dashed var(--glass-border);}
.stat-line .val{color:var(--green);}
.project-info{padding:0 12px;}
.project-meta{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--green);text-transform:uppercase;letter-spacing:0.2em;margin-bottom:14px;}
.project-title{font-family:'Oswald',sans-serif;font-size:clamp(22px,3.2vw,38px);line-height:1.15;margin-bottom:18px;color:var(--text);font-weight:700;text-transform:uppercase;}
.project-desc{font-size:14.5px;color:var(--muted);line-height:1.75;margin-bottom:26px;font-weight:300;}
.project-link{display:inline-flex;align-items:center;gap:10px;color:var(--green);text-decoration:none;font-family:'IBM Plex Mono',monospace;font-size:12px;text-transform:uppercase;letter-spacing:0.1em;border-bottom:1px solid var(--green-dim);padding-bottom:7px;transition:all .3s;}
.project-link:hover{color:var(--green);border-color:var(--green);text-shadow:0 0 8px rgba(57,255,20,0.5);}

/* ============ SKILLS (THE FORMULA) ============ */
#skills{min-height:80vh;display:flex;align-items:center;padding:100px 32px;}
.skills-content{max-width:1400px;margin:0 auto;width:100%;}
.skills-grid{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:start;}
.formula-group{margin-bottom:34px;}
.formula-group:last-child{margin-bottom:0;}
.formula-group h4{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--green);text-transform:uppercase;letter-spacing:0.2em;margin-bottom:14px;}
.skill-list{display:flex;flex-wrap:wrap;gap:10px;}
.skill-tag{padding:10px 18px;border:1px solid var(--glass-border);font-size:11px;color:var(--text);font-family:'IBM Plex Mono',monospace;transition:all .3s;text-transform:uppercase;letter-spacing:0.08em;background:rgba(255,255,255,0.01);position:relative;}
.skill-tag::before{content:'';width:6px;height:6px;border-radius:50%;background:var(--green);display:inline-block;margin-right:8px;box-shadow:0 0 6px var(--green);}
.skill-tag:hover{border-color:var(--green);color:var(--green);background:rgba(57,255,20,0.06);}

/* ============ CERTIFICATIONS (EVIDENCE LOCKER) ============ */
#certificates{min-height:80vh;display:flex;align-items:center;padding:100px 32px;}
.cert-content{max-width:1400px;margin:0 auto;width:100%;}
.cert-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:18px;}
.cert-card{background:rgba(255,255,255,0.015);border:1px solid var(--glass-border);padding:26px;transition:all .3s;position:relative;}
.cert-card::before{content:'EXHIBIT ' attr(data-num);position:absolute;top:12px;right:14px;font-family:'IBM Plex Mono',monospace;font-size:9px;color:var(--muted);letter-spacing:0.1em;}
.cert-card:hover{border-color:var(--green);background:rgba(57,255,20,0.04);transform:translateY(-4px);}
.cert-icon{font-size:20px;color:var(--green);margin-bottom:18px;}
.cert-title{font-family:'Oswald',sans-serif;font-size:15px;margin-bottom:8px;color:var(--text);line-height:1.3;font-weight:600;text-transform:uppercase;}
.cert-org{font-size:10.5px;color:var(--muted);text-transform:uppercase;letter-spacing:0.1em;font-family:'IBM Plex Mono',monospace;}

/* ============ EVIDENCE BOARD (OPERATIONS CHECKLIST) ============ */
#evidence{padding:100px 32px;max-width:1000px;margin:0 auto;}
.board{border:1px solid var(--glass-border);background:rgba(255,255,255,0.012);padding:40px;}
.board-cols{display:grid;grid-template-columns:1fr 1fr;gap:40px;}
.board-item{display:flex;align-items:center;gap:12px;padding:10px 0;font-family:'IBM Plex Mono',monospace;font-size:13px;color:var(--muted);border-bottom:1px dashed var(--glass-border);}
.board-item .mark{width:16px;height:16px;border:1px solid var(--green);display:flex;align-items:center;justify-content:center;font-size:10px;color:var(--green);flex-shrink:0;}
.board-item.done{color:var(--text);}
.board-item.done .mark{background:var(--green);color:var(--bg);box-shadow:0 0 8px rgba(57,255,20,0.5);}
.board-item.progress .mark{border-color:var(--green);color:var(--green);}

/* ============ FOOTER / CONTACT ============ */
#contact{padding:100px 32px 60px;position:relative;z-index:10;border-top:1px solid var(--glass-border);margin-top:60px;}
.contact-content{max-width:1200px;margin:0 auto;text-align:center;}
.footer-contact-links{display:flex;flex-wrap:wrap;justify-content:center;gap:18px;margin-bottom:48px;}
.footer-link{display:flex;align-items:center;gap:10px;color:var(--muted);text-decoration:none;font-size:12.5px;transition:all .3s;border:1px solid var(--glass-border);padding:12px 20px;font-family:'IBM Plex Mono',monospace;}
.footer-link:hover{color:var(--green);border-color:var(--green);box-shadow:0 0 14px rgba(57,255,20,0.2);}
.footer-bottom{padding-top:28px;border-top:1px solid var(--glass-border);font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:0.2em;font-family:'IBM Plex Mono',monospace;}

/* ============ RESPONSIVE ============ */
@media (max-width:900px){
  *{cursor:auto;}
  .cursor-dot,.cursor-ring{display:none;}
  nav{padding:16px 20px;}
  .element-tile{width:clamp(34px,11vw,50px);height:clamp(34px,11vw,50px);}
  .hero-sub{font-size:13px;}
  #manifesto,#about,#projects,#skills,#certificates,#evidence,#contact{padding-left:20px;padding-right:20px;padding-top:70px;padding-bottom:70px;}
  .skills-grid,.board-cols{grid-template-columns:1fr;gap:32px;}
  .project-item{grid-template-columns:1fr;gap:28px;margin-bottom:56px;padding:22px;}
  .project-item:nth-child(even) .project-visual{order:0;}
  .menu-links{padding:0 24px;}
  .menu-socials{padding:28px 24px;}
  .profile-row{flex-direction:column;gap:4px;}
  .profile-row .v{text-align:left;}
}
</style>
</head>
<body>

<div id="loader">
  <div class="loader-text">Cooking A Batch</div>
  <div class="loader-bar"><div class="loader-fill" id="loader-fill"></div></div>
  <div class="loader-percent" id="loader-percent">0%</div>
</div>

<div class="cursor-dot" id="cursor-dot"></div>
<div class="cursor-ring" id="cursor-ring"></div>

<div id="canvas-container"></div>
<div class="vignette"></div>
<div class="grain"></div>
<div class="hazard-overlay" id="hazard-overlay"></div>

<nav>
  <a href="#hero" class="nav-logo" data-hover>U.P</a>
  <div class="menu-btn" id="menu-btn" data-hover>Menu <span style="margin-left:2px;">+</span></div>
</nav>

<div id="menu-overlay">
  <div class="menu-nav">
    <a href="#hero" class="nav-logo" data-hover>U.P</a>
    <div class="menu-btn" id="menu-close" data-hover>Close <span style="margin-left:2px;">×</span></div>
  </div>
  <div class="menu-links">
    <a href="#hero" class="menu-link" data-hover><span>00</span> Home</a>
    <a href="#about" class="menu-link" data-hover><span>01</span> Subject File</a>
    <a href="#projects" class="menu-link" data-hover><span>02</span> Cooks</a>
    <a href="#skills" class="menu-link" data-hover><span>03</span> Formula</a>
    <a href="#certificates" class="menu-link" data-hover><span>04</span> Evidence</a>
    <a href="#contact" class="menu-link" data-hover><span>05</span> Contact</a>
  </div>
  <div class="menu-socials">
    <a href="https://www.linkedin.com/in/pandeyutkarrsh/" target="_blank" data-hover>LINKEDIN</a>
    <a href="https://github.com/utkarshizm" target="_blank" data-hover>GITHUB</a>
    <a href="mailto:pandeyutkarsh060@gmail.com" data-hover>EMAIL</a>
  </div>
</div>

<main>

  <section id="hero">
    <div class="hero-eyebrow" id="hero-eyebrow">Albuquerque, New Mexico · Batch №1</div>
    <div class="element-name" id="element-name"></div>
    <p class="hero-sub" id="hero-sub">AI &amp; Data Scientist turning raw data into 99.1% pure intelligence — RAG pipelines, ML models, and large-scale ETL, cooked to spec every time.</p>
    <div class="hero-cta" id="hero-cta">
      <a href="#projects" class="btn-magnetic" data-hover><span class="btn-content">View The Cooks <i class="fas fa-flask"></i></span></a>
    </div>
  </section>

  <section id="manifesto">
    <div class="tag-box">
      <p class="manifesto-text" id="manifesto-text">
        <span class="word">I</span> <span class="word">am</span> <span class="word">not</span> <span class="word">in</span> <span class="word">the</span> <span class="word highlight">data</span> <span class="word">business.</span> <span class="word">I</span> <span class="word">am</span> <span class="word">in</span> <span class="word">the</span> <span class="word highlight">empire</span> <span class="word">business</span> <span class="word">—</span> <span class="word">turning</span> <span class="word">raw</span> <span class="word">numbers</span> <span class="word">into</span> <span class="word highlight">decisions</span> <span class="word">people</span> <span class="word">can</span> <span class="word">act</span> <span class="word">on.</span>
      </p>
    </div>
  </section>

  <section id="about">
    <div class="section-label">Subject File <span class="tag">// Element: Da — Data</span></div>
    <h2 class="font-display" style="font-size:clamp(30px,5.5vw,58px);margin-bottom:44px;line-height:1.1;color:var(--text);">The <span style="color:var(--green);text-shadow:0 0 16px rgba(57,255,20,0.4);">Cook</span></h2>
    <div class="profile-card">
      <div class="profile-row"><span class="k">Name</span><span class="v">Utkarsh Pandey</span></div>
      <div class="profile-row"><span class="k">Alias</span><span class="v">Heisenberg of Data</span></div>
      <div class="profile-row"><span class="k">Position</span><span class="v">AI &amp; Data Scientist</span></div>
      <div class="profile-row"><span class="k">Status</span><span class="v" style="color:var(--green);">Cooking</span></div>
      <div class="profile-row"><span class="k">Operations</span><span class="v">Data · AI · Engineering</span></div>
      <div class="profile-row"><span class="k">Education</span><span class="v">B.Tech ECE, JSS Academy of Technical Education, Noida (2023–2027)</span></div>
      <div class="profile-row"><span class="k">Seeking</span><span class="v">Data Science / AI / GenAI / Data Engineering internships</span></div>
      <p class="profile-desc">I'm <b>Utkarsh Pandey</b>, a final-year Electronics &amp; Communication Engineering student cooking up systems across <b>Data Science, Data Engineering, Generative AI, and Business Intelligence</b>. My work ranges from large-scale ETL pipelines to RAG applications and interactive analytics — every batch tested, every pipeline pure. Currently synthesizing RAG pipelines, AI agents, and LLM applications. Ran a 100+ member technology community — led, not laundered.</p>
    </div>
  </section>

  <section id="projects">
    <div class="section-label">Operations <span class="tag">// Batch Log</span></div>
    <h2 class="font-display" style="font-size:clamp(30px,5.5vw,58px);margin-bottom:80px;line-height:1.1;color:var(--text);">The <span style="color:var(--green);text-shadow:0 0 16px rgba(57,255,20,0.4);">Cooks</span></h2>

    <div class="project-item" data-file="Batch 01 — NYC Taxi ETL">
      <div class="project-visual">
        <div class="purity-label"><span>Batch Purity</span><span class="pct">99.1%</span></div>
        <div class="purity-meter"><div class="purity-fill" data-target="99"></div></div>
        <div class="stat-line"><span>Volume</span><span class="val">3.5M+ records / month</span></div>
        <div class="stat-line"><span>Architecture</span><span class="val">Bronze → Silver → Gold</span></div>
        <div class="stat-line"><span>Superlab</span><span class="val">Azure Databricks</span></div>
        <div class="stat-line" style="border-bottom:none;"><span>Contamination Found</span><span class="val">$863K anomaly (removed)</span></div>
      </div>
      <div class="project-info">
        <div class="project-meta">PySpark · Databricks · Delta Lake · Azure</div>
        <h3 class="project-title">NYC Taxi ETL Pipeline</h3>
        <p class="project-desc">A scalable Bronze→Silver→Gold pipeline processing real-world NYC TLC taxi data on Azure Databricks, orchestrated via a scheduled Databricks Workflow. Traced a corrupted $863K fare on a 1.6-mile trip that skewed revenue aggregates ~5×, and shut it down with an explicit validation filter. Kept aggregation cost sub-linear with <code>percentile_approx</code>, verified deterministic across 3 consecutive cooks, and built self-updating date logic that needs zero maintenance.</p>
        <a href="https://github.com/utkarshizm/nyc-taxi-etl-pipeline" target="_blank" class="project-link" data-hover>Read The DEA File <i class="fas fa-arrow-up-right-from-square" style="font-size:10px;"></i></a>
      </div>
    </div>

    <div class="project-item" data-file="Batch 02 — DocSoft">
      <div class="project-visual">
        <div class="purity-label"><span>Batch Purity</span><span class="pct">99.1%</span></div>
        <div class="purity-meter"><div class="purity-fill" data-target="99"></div></div>
        <div class="stat-line"><span>Latency</span><span class="val">1.48s p50</span></div>
        <div class="stat-line"><span>Verification</span><span class="val">6/6 facts resolved</span></div>
        <div class="stat-line"><span>Distribution</span><span class="val">Docker + CI/CD</span></div>
        <div class="stat-line" style="border-bottom:none;"><span>Isolation</span><span class="val">Tenant-scoped keys</span></div>
      </div>
      <div class="project-info">
        <div class="project-meta">RAG · LangChain · FastAPI · Pinecone</div>
        <h3 class="project-title">DocSoft</h3>
        <p class="project-desc">A production-grade RAG system for natural-language Q&amp;A across enterprise documents — no cut product, every answer traceable back to its source. Semantic chunking, vector retrieval, cross-encoder reranking, and page-level citation tracing keep the batch pure, shipped behind tenant isolation and full CI/CD.</p>
        <a href="https://docsoft-tueu.onrender.com/docs" target="_blank" class="project-link" data-hover>Walk Into The Lab <i class="fas fa-arrow-up-right-from-square" style="font-size:10px;"></i></a>
      </div>
    </div>

    <div class="project-item" data-file="Batch 03 — Olist">
      <div class="project-visual">
        <div class="purity-label"><span>Revenue At Risk</span><span class="pct">39.6%</span></div>
        <div class="purity-meter"><div class="purity-fill" data-target="40"></div></div>
        <div class="stat-line"><span>Customers</span><span class="val">94,398</span></div>
        <div class="stat-line"><span>Revenue</span><span class="val">R$15.6M</span></div>
        <div class="stat-line"><span>At-Risk</span><span class="val">23,082 customers</span></div>
        <div class="stat-line" style="border-bottom:none;"><span>Projected ROI</span><span class="val">~900%</span></div>
      </div>
      <div class="project-info">
        <div class="project-meta">SQL · Python · Streamlit</div>
        <h3 class="project-title">Olist — The Money Operation</h3>
        <p class="project-desc">An end-to-end SQL-to-Streamlit analytics system investigating customer behavior, revenue concentration, and retention risk — tracking exactly where the money's leaking before the whole operation goes under. Identified a 23,082-customer at-risk segment worth 39.6% of revenue and proposed a reactivation strategy projecting ~900% ROI.</p>
        <a href="https://olist-revenue-retention.streamlit.app/" target="_blank" class="project-link" data-hover>Review The Operation <i class="fas fa-arrow-up-right-from-square" style="font-size:10px;"></i></a>
      </div>
    </div>

    <div class="project-item" data-file="Batch 04 — Zomato">
      <div class="project-visual">
        <div class="purity-label"><span>Records Cleaned</span><span class="pct">51,717+</span></div>
        <div class="purity-meter"><div class="purity-fill" data-target="95"></div></div>
        <div class="stat-line"><span>Distribution</span><span class="val">Power BI Dashboard</span></div>
        <div class="stat-line"><span>Model</span><span class="val">Custom DAX measures</span></div>
        <div class="stat-line" style="border-bottom:none;"><span>Surveillance</span><span class="val">Geographic heat maps</span></div>
      </div>
      <div class="project-info">
        <div class="project-meta">Python · Power BI · DAX</div>
        <h3 class="project-title">Zomato — The Territory Operation</h3>
        <p class="project-desc">Cleaned and analyzed 51,717+ Bangalore restaurant records to map out high-opportunity territory before anyone else could move in. Built an interactive Power BI dashboard with custom DAX measures, cross-chart filtering, and geographic heat maps surfacing the segments worth expanding into.</p>
        <a href="https://utkrsh.lovable.app/projects/zomato" target="_blank" class="project-link" data-hover>View The Territory <i class="fas fa-arrow-up-right-from-square" style="font-size:10px;"></i></a>
      </div>
    </div>
  </section>

  <section id="skills">
    <div class="skills-content">
      <div class="section-label">Ingredients <span class="tag">// The Formula</span></div>
      <h2 class="font-display" style="font-size:clamp(30px,5.5vw,58px);margin-bottom:56px;line-height:1.1;color:var(--text);">The <span style="color:var(--green);text-shadow:0 0 16px rgba(57,255,20,0.4);">Lab</span></h2>
      <div class="skills-grid">
        <div>
          <div class="formula-group">
            <h4>AI &amp; Machine Learning</h4>
            <div class="skill-list">
              <span class="skill-tag">Python</span><span class="skill-tag">Scikit-Learn</span><span class="skill-tag">Pandas</span><span class="skill-tag">NumPy</span>
            </div>
          </div>
          <div class="formula-group">
            <h4>Generative AI</h4>
            <div class="skill-list">
              <span class="skill-tag">LangChain</span><span class="skill-tag">OpenAI API</span><span class="skill-tag">Google Gemini</span><span class="skill-tag">Azure AI</span>
            </div>
          </div>
        </div>
        <div>
          <div class="formula-group">
            <h4>Data Engineering</h4>
            <div class="skill-list">
              <span class="skill-tag">PySpark</span><span class="skill-tag">Databricks</span><span class="skill-tag">Delta Lake</span><span class="skill-tag">SQL</span><span class="skill-tag">Azure</span>
            </div>
          </div>
          <div class="formula-group">
            <h4>Analytics</h4>
            <div class="skill-list">
              <span class="skill-tag">Power BI</span><span class="skill-tag">Tableau</span><span class="skill-tag">Streamlit</span><span class="skill-tag">Plotly</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="certificates">
    <div class="cert-content">
      <div class="section-label">Credentials <span class="tag">// Verified &amp; Sealed</span></div>
      <h2 class="font-display" style="font-size:clamp(30px,5.5vw,58px);margin-bottom:56px;line-height:1.1;color:var(--text);">The DEA <span style="color:var(--green);text-shadow:0 0 16px rgba(57,255,20,0.4);">File</span></h2>
      <div class="cert-grid">
        <div class="cert-card" data-num="01" data-hover><div class="cert-icon"><i class="fab fa-google"></i></div><h3 class="cert-title">Google AI Professional Certificate</h3><div class="cert-org">Google · Coursera</div></div>
        <div class="cert-card" data-num="02" data-hover><div class="cert-icon"><i class="fab fa-microsoft"></i></div><h3 class="cert-title">Azure AI Essentials Professional Certificate</h3><div class="cert-org">Microsoft · LinkedIn</div></div>
        <div class="cert-card" data-num="03" data-hover><div class="cert-icon"><i class="fab fa-hackerrank"></i></div><h3 class="cert-title">SQL (Advanced) Skill Certification</h3><div class="cert-org">HackerRank</div></div>
        <div class="cert-card" data-num="04" data-hover><div class="cert-icon"><i class="fas fa-brain"></i></div><h3 class="cert-title">GenAI 360: Generative AI Fundamentals</h3><div class="cert-org">Activeloop</div></div>
        <div class="cert-card" data-num="05" data-hover><div class="cert-icon"><i class="fab fa-github"></i></div><h3 class="cert-title">GitHub Professional Certificate</h3><div class="cert-org">GitHub</div></div>
        <div class="cert-card" data-num="06" data-hover><div class="cert-icon"><i class="fas fa-chart-line"></i></div><h3 class="cert-title">Career Essentials in Data Analysis</h3><div class="cert-org">Microsoft · LinkedIn</div></div>
        <div class="cert-card" data-num="07" data-hover><div class="cert-icon"><i class="fas fa-university"></i></div><h3 class="cert-title">Quantitative Research Job Simulation</h3><div class="cert-org">JPMorgan Chase · Forage</div></div>
        <div class="cert-card" data-num="08" data-hover><div class="cert-icon"><i class="fas fa-robot"></i></div><h3 class="cert-title">GenAI Powered Data Analytics Simulation</h3><div class="cert-org">Tata Group · Forage</div></div>
        <div class="cert-card" data-num="09" data-hover><div class="cert-icon"><i class="fas fa-database"></i></div><h3 class="cert-title">Data Analytics Job Simulation</h3><div class="cert-org">Deloitte Australia · Forage</div></div>
      </div>
    </div>
  </section>

  <section id="evidence">
    <div class="section-label">Case Status <span class="tag">// Ongoing Investigation</span></div>
    <h2 class="font-display" style="font-size:clamp(30px,5.5vw,58px);margin-bottom:44px;line-height:1.1;color:var(--text);">The Evidence <span style="color:var(--green);text-shadow:0 0 16px rgba(57,255,20,0.4);">Board</span></h2>
    <div class="board">
      <div class="board-cols">
        <div>
          <div class="board-item done"><span class="mark">✓</span> Data Science</div>
          <div class="board-item done"><span class="mark">✓</span> Machine Learning</div>
          <div class="board-item done"><span class="mark">✓</span> Generative AI</div>
          <div class="board-item done"><span class="mark">✓</span> RAG Applications</div>
          <div class="board-item done"><span class="mark">✓</span> Data Engineering</div>
        </div>
        <div>
          <div class="board-item done"><span class="mark">✓</span> PySpark &amp; Azure Databricks</div>
          <div class="board-item done"><span class="mark">✓</span> Delta Lake</div>
          <div class="board-item done"><span class="mark">✓</span> Business Intelligence</div>
          <div class="board-item progress"><span class="mark">›</span> AI Agents &amp; Advanced RAG</div>
          <div class="board-item progress"><span class="mark">›</span> Production-Scale AI Systems</div>
        </div>
      </div>
    </div>
  </section>

  <footer id="contact">
    <div class="contact-content">
      <div class="section-label" style="justify-content:center;">Contact <span class="tag">// Better Call Utkarsh</span></div>
      <h2 class="font-display" style="font-size:clamp(34px,6vw,66px);margin-bottom:44px;line-height:1.1;color:var(--text);">Let's <span style="color:var(--green);text-shadow:0 0 16px rgba(57,255,20,0.4);">Cook</span></h2>
      <div class="footer-contact-links">
        <a href="mailto:pandeyutkarsh060@gmail.com" class="footer-link" data-hover><i class="fas fa-envelope"></i> pandeyutkarsh060@gmail.com</a>
        <a href="https://www.linkedin.com/in/pandeyutkarrsh/" target="_blank" class="footer-link" data-hover><i class="fab fa-linkedin"></i> LinkedIn</a>
        <a href="https://github.com/utkarshizm" target="_blank" class="footer-link" data-hover><i class="fab fa-github"></i> GitHub</a>
        <a href="https://utkarshizm.github.io/Portfolio/" target="_blank" class="footer-link" data-hover><i class="fas fa-door-open"></i> Portfolio</a>
      </div>
      <div class="footer-bottom">© 2026 Utkarsh Pandey · 99.1% Pure · The Lab Is Always Open</div>
    </div>
  </footer>

</main>

<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
gsap.registerPlugin(ScrollTrigger);

/* ============ LOADER ============ */
const loader=document.getElementById('loader');
const loaderFill=document.getElementById('loader-fill');
const loaderPercent=document.getElementById('loader-percent');
let progress=0;
const loadInterval=setInterval(()=>{
  progress+=Math.random()*14+5;
  if(progress>=100){progress=100;clearInterval(loadInterval);
    setTimeout(()=>{loader.classList.add('hidden');initHero();},450);}
  loaderFill.style.width=progress+'%';
  loaderPercent.textContent=Math.floor(progress)+'%';
},180);

/* ============ CURSOR ============ */
const cursorDot=document.getElementById('cursor-dot');
const cursorRing=document.getElementById('cursor-ring');
let mouseX=-1000,mouseY=-1000,ringX=0,ringY=0;
document.addEventListener('mousemove',e=>{
  mouseX=e.clientX;mouseY=e.clientY;
  cursorDot.style.left=mouseX+'px';cursorDot.style.top=mouseY+'px';
});
function animateCursor(){
  ringX+=(mouseX-ringX)*0.15;ringY+=(mouseY-ringY)*0.15;
  cursorRing.style.left=ringX+'px';cursorRing.style.top=ringY+'px';
  requestAnimationFrame(animateCursor);
}
animateCursor();
document.querySelectorAll('[data-hover],a,button').forEach(el=>{
  el.addEventListener('mouseenter',()=>cursorRing.classList.add('hover'));
  el.addEventListener('mouseleave',()=>cursorRing.classList.remove('hover'));
});

/* ============ MENU ============ */
const menuBtn=document.getElementById('menu-btn');
const menuClose=document.getElementById('menu-close');
const menuOverlay=document.getElementById('menu-overlay');
menuBtn.addEventListener('click',()=>menuOverlay.classList.add('active'));
menuClose.addEventListener('click',()=>menuOverlay.classList.remove('active'));
document.querySelectorAll('.menu-link,.menu-socials a').forEach(l=>l.addEventListener('click',()=>menuOverlay.classList.remove('active')));

/* ============ PERIODIC-TABLE HERO NAME ============ */
const elementData=[
  {sym:'U',num:1,w:'1.008'},
  {sym:'Tk',num:2,w:'12.01'},
  {sym:'Ar',num:3,w:'39.95'},
  {sym:'Sh',num:4,w:'32.06'},
  {sym:'Pa',num:5,w:'30.97'},
  {sym:'Nd',num:6,w:'144.2'},
  {sym:'E',num:7,w:'16.00'},
  {sym:'Y',num:8,w:'88.91'}
];
const nameContainer=document.getElementById('element-name');
elementData.forEach((el,i)=>{
  const tile=document.createElement('div');
  tile.className='element-tile';
  tile.innerHTML=`<span class="num">${el.num}</span><span class="sym">${el.sym}</span><span class="weight">${el.w}</span>`;
  tile.style.transitionDelay=(i*0.08)+'s';
  nameContainer.appendChild(tile);
});

function initHero(){
  document.getElementById('hero-eyebrow').classList.add('visible');
  document.querySelectorAll('.element-tile').forEach(t=>{
    gsap.to(t,{opacity:1,y:0,rotateX:0,duration:0.9,ease:'back.out(1.6)',delay:parseFloat(t.style.transitionDelay)});
  });
  document.getElementById('hero-sub').classList.add('visible');
  document.getElementById('hero-cta').classList.add('visible');
}

/* ============ AMBIENT HAZARD FLICKER ============ */
const hazardOverlay=document.getElementById('hazard-overlay');
function randomFlicker(){
  const delay=Math.random()*7000+4000;
  setTimeout(()=>{
    gsap.timeline()
      .to(hazardOverlay,{opacity:0.4,duration:0.06})
      .to(hazardOverlay,{opacity:0,duration:0.1})
      .to(hazardOverlay,{opacity:0.25,duration:0.05})
      .to(hazardOverlay,{opacity:0,duration:0.18});
    randomFlicker();
  },delay);
}
randomFlicker();

/* ============ MANIFESTO TEXT REVEAL ============ */
gsap.to('.manifesto-text .word',{
  opacity:1,filter:'blur(0px)',y:0,duration:.7,stagger:.035,ease:'power3.out',
  scrollTrigger:{trigger:'#manifesto',start:'top 75%',toggleActions:'play none none reverse'}
});

/* ============ PROFILE CARD REVEAL ============ */
gsap.from('.profile-row',{
  opacity:0,x:-20,duration:.6,stagger:.08,ease:'power3.out',
  scrollTrigger:{trigger:'.profile-card',start:'top 80%'}
});
gsap.from('.profile-desc',{
  opacity:0,y:20,duration:.8,delay:.4,ease:'power3.out',
  scrollTrigger:{trigger:'.profile-card',start:'top 80%'}
});

/* ============ PROJECT REVEALS + PURITY METERS ============ */
document.querySelectorAll('.project-item').forEach(item=>{
  const visual=item.querySelector('.project-visual');
  const info=item.querySelector('.project-info');
  const fill=item.querySelector('.purity-fill');
  gsap.from(visual,{scrollTrigger:{trigger:item,start:'top 82%'},y:80,opacity:0,duration:1,ease:'power3.out'});
  gsap.from(info,{scrollTrigger:{trigger:item,start:'top 75%'},y:40,opacity:0,duration:1,delay:.15,ease:'power3.out'});
  gsap.to(fill,{
    width:fill.dataset.target+'%',duration:1.4,ease:'power2.out',
    scrollTrigger:{trigger:item,start:'top 78%'}
  });
});

gsap.utils.toArray('.section-label,h2,.cert-card,.formula-group,.board-item').forEach(el=>{
  gsap.from(el,{y:50,opacity:0,duration:.9,ease:'power3.out',scrollTrigger:{trigger:el,start:'top 88%'}});
});

/* ============ THREE.JS — DRIFTING CRYSTAL SHARDS ============ */
const container=document.getElementById('canvas-container');
const scene=new THREE.Scene();
scene.fog=new THREE.FogExp2(0x0a0a0c,0.045);

const camera=new THREE.PerspectiveCamera(65,window.innerWidth/window.innerHeight,0.1,120);
camera.position.set(0,0,18);

const renderer=new THREE.WebGLRenderer({antialias:true,alpha:true,powerPreference:'high-performance'});
renderer.setSize(window.innerWidth,window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio,2));
container.appendChild(renderer.domElement);

const PARTICLE_COUNT=800;
const positions=new Float32Array(PARTICLE_COUNT*3);
for(let i=0;i<PARTICLE_COUNT;i++){
  positions[i*3]=(Math.random()-0.5)*60;
  positions[i*3+1]=(Math.random()-0.5)*40;
  positions[i*3+2]=(Math.random()-0.5)*40;
}
const particleGeo=new THREE.BufferGeometry();
particleGeo.setAttribute('position',new THREE.BufferAttribute(positions,3));

const particleMat=new THREE.ShaderMaterial({
  uniforms:{ uTime:{value:0}, uPixelRatio:{value:Math.min(window.devicePixelRatio,2)} },
  vertexShader:`
    uniform float uTime;
    uniform float uPixelRatio;
    void main(){
      vec3 pos = position;
      pos.y += mod(uTime*1.1 + position.x*3.0, 40.0) - 20.0;
      vec4 mv = modelViewMatrix * vec4(pos,1.0);
      gl_PointSize = (55.0 / -mv.z) * uPixelRatio;
      gl_Position = projectionMatrix * mv;
    }
  `,
  fragmentShader:`
    void main(){
      float d = length(gl_PointCoord - vec2(0.5));
      float a = smoothstep(0.5, 0.0, d);
      vec3 col = mix(vec3(0.22,1.0,0.08), vec3(0.08,0.6,0.05), 0.12);
      gl_FragColor = vec4(col, a*0.55);
    }
  `,
  transparent:true,
  depthWrite:false,
  blending:THREE.AdditiveBlending
});
const particles=new THREE.Points(particleGeo,particleMat);
scene.add(particles);

const greenLight1=new THREE.PointLight(0x39ff14,3,60);
greenLight1.position.set(-10,4,10);
scene.add(greenLight1);
const greenLight2=new THREE.PointLight(0x39ff14,1.2,50);
greenLight2.position.set(12,-6,-6);
scene.add(greenLight2);
scene.add(new THREE.AmbientLight(0x102010,0.6));

let targetMX=0,targetMY=0,curMX=0,curMY=0;
document.addEventListener('mousemove',e=>{
  targetMX=(e.clientX/window.innerWidth-0.5);
  targetMY=(e.clientY/window.innerHeight-0.5);
});

ScrollTrigger.create({
  trigger:'body',start:'top top',end:'bottom bottom',scrub:1.4,
  onUpdate:self=>{
    const p=self.progress;
    camera.position.z=18-p*10;
    camera.rotation.z=p*0.2;
  }
});

const clock=new THREE.Clock();
function animate(){
  const t=clock.getElapsedTime();
  particleMat.uniforms.uTime.value=t;
  curMX+=(targetMX-curMX)*0.04;
  curMY+=(targetMY-curMY)*0.04;
  camera.position.x+=(curMX*4-camera.position.x)*0.03;
  camera.position.y+=(-curMY*4-camera.position.y)*0.03;
  camera.lookAt(0,0,0);
  greenLight1.intensity=2.6+Math.sin(t*2.6)*0.6;
  particles.rotation.y=t*0.01;
  renderer.render(scene,camera);
  requestAnimationFrame(animate);
}
animate();

window.addEventListener('resize',()=>{
  camera.aspect=window.innerWidth/window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth,window.innerHeight);
});

/* ============ MAGNETIC BUTTONS ============ */
document.querySelectorAll('.btn-magnetic').forEach(btn=>{
  btn.addEventListener('mousemove',e=>{
    const r=btn.getBoundingClientRect();
    const x=e.clientX-r.left-r.width/2;
    const y=e.clientY-r.top-r.height/2;
    gsap.to(btn,{x:x*0.35,y:y*0.35,duration:.4,ease:'power2.out'});
  });
  btn.addEventListener('mouseleave',()=>gsap.to(btn,{x:0,y:0,duration:.7,ease:'elastic.out(1,0.3)'}));
});
</script>
</body>
</html>
