<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>EDITVERSE — Cinematic Video Editing Portfolio</title>
<meta name="description" content="EDITVERSE — Professional freelance video editor portfolio. Cinematic storytelling, color grading, music videos, and wedding films." />

<!-- Professional Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Playfair+Display:wght@600;800&display=swap" rel="stylesheet">

<style>
  :root{
    --bg:#0a0a0a;
    --surface:#101010;
    --muted:#bfbfbf;
    --white:#ffffff;
    --accent:#e10600;
    --glass: rgba(255,255,255,0.03);
    --radius:10px;
  }

  *{margin:0;padding:0;box-sizing:border-box}
  html,body{height:100%;scroll-behavior:smooth}
  body{
    font-family:'Poppins', sans-serif;
    background:linear-gradient(180deg,var(--bg),#050505);
    color:var(--white);
    -webkit-font-smoothing:antialiased;
    line-height:1.6;
  }

  /* Header */
  header{
    position:sticky;top:0;z-index:100;
    backdrop-filter:blur(6px);
    background:rgba(10,10,10,0.75);
    border-bottom:1px solid rgba(255,255,255,0.04);
  }
  .nav-inner{
    display:flex;align-items:center;justify-content:space-between;
    padding:18px 5vw;
  }
  .brand{
    display:flex;align-items:center;gap:12px;text-decoration:none;color:var(--white);
  }
  .logo{
    width:46px;height:46px;border-radius:8px;
    background:linear-gradient(135deg,var(--surface),#1b1b1b);
    display:flex;align-items:center;justify-content:center;
    font-weight:800;color:var(--accent);font-family:'Playfair Display';
    box-shadow:0 6px 18px rgba(0,0,0,0.6),inset 0 -6px 14px rgba(255,255,255,0.03);
  }
  nav ul{display:flex;list-style:none;gap:24px}
  nav a{
    color:var(--muted);text-decoration:none;font-weight:600;font-size:0.95rem;
    transition:all .2s ease;padding:8px 10px;border-radius:8px;
  }
  nav a:hover{color:var(--white);background:var(--glass)}
  .cta{
    color:var(--accent);border:1px solid rgba(255,255,255,0.08);
    padding:8px 14px;border-radius:8px;font-weight:700;text-decoration:none;
    transition:all .2s ease;
  }
  .cta:hover{transform:translateY(-2px);}

  /* Hero */
  .hero{
    display:flex;align-items:center;justify-content:space-between;
    padding:100px 5vw;flex-wrap:wrap;gap:40px;
  }
  .hero-left{
    flex:1 1 500px;
  }
  .hero-left h1{
    font-family:'Playfair Display',serif;
    font-size:clamp(36px,6vw,70px);
    line-height:1.05;margin-bottom:16px;
  }
  .hero-left p{
    color:var(--muted);font-size:1.1rem;margin-bottom:24px;max-width:700px;
  }
  .actions{display:flex;gap:14px;flex-wrap:wrap}
  .btn{
    padding:12px 22px;border-radius:10px;font-weight:700;cursor:pointer;
    transition:all .2s ease;border:none;
  }
  .btn-primary{
    background:linear-gradient(90deg,var(--accent),#ff3434);
    color:#fff;box-shadow:0 8px 24px rgba(225,16,0,0.2);
  }
  .btn-ghost{
    background:transparent;border:1px solid rgba(255,255,255,0.08);color:#fff;
  }
  .btn:hover{transform:translateY(-3px);}

  .showreel{
    flex:1 1 460px;
    background:rgba(255,255,255,0.02);
    padding:14px;border-radius:12px;
    border:1px solid rgba(255,255,255,0.04);
  }
  .video-wrap{position:relative;padding-top:56.25%;border-radius:8px;overflow:hidden;background:#000;}
  .video-wrap iframe,.video-wrap video{position:absolute;top:0;left:0;width:100%;height:100%;}
  .video-meta{display:flex;justify-content:space-between;align-items:center;margin-top:10px;color:var(--muted);}
  .tag{color:var(--accent);font-weight:700;font-size:0.85rem;}

  /* Sections */
  section{padding:80px 5vw;}
  section h2{
    font-family:'Playfair Display',serif;
    font-size:2rem;margin-bottom:14px;
  }
  .muted{color:var(--muted)}

  /* Grid Portfolio */
  .grid{
    display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:20px;
  }
  .card{
    background:rgba(255,255,255,0.02);
    border:1px solid rgba(255,255,255,0.04);
    border-radius:12px;overflow:hidden;
  }
  .thumb{
    aspect-ratio:16/9;background-size:cover;background-position:center;
    position:relative;display:flex;align-items:center;justify-content:center;
  }
  .thumb .play{
    width:60px;height:60px;border-radius:50%;background:rgba(0,0,0,0.5);
    display:grid;place-items:center;color:var(--accent);font-size:20px;font-weight:800;
  }
  .meta{padding:14px;}

  /* Services */
  .services{display:flex;flex-wrap:wrap;gap:18px;}
  .service{
    flex:1 1 300px;
    background:rgba(255,255,255,0.02);
    padding:22px;border-radius:12px;
    border:1px solid rgba(255,255,255,0.03);
  }

  /* About */
  .about{display:flex;align-items:center;gap:30px;flex-wrap:wrap;}
  .avatar{
    width:220px;height:220px;border-radius:12px;
    background:linear-gradient(180deg,#111,#0b0b0b);
    display:flex;align-items:center;justify-content:center;
    font-size:42px;font-weight:800;color:var(--accent);
    border:1px solid rgba(255,255,255,0.03);
  }

  /* Contact */
  .contact-grid{
    display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:start;
  }
  form{
    display:flex;flex-direction:column;gap:12px;
    background:rgba(255,255,255,0.02);
    padding:20px;border-radius:12px;border:1px solid rgba(255,255,255,0.04);
  }
  input,textarea{
    background:transparent;border:1px solid rgba(255,255,255,0.08);
    padding:12px;border-radius:8px;color:#fff;outline:none;font-size:0.95rem;
  }
  input::placeholder,textarea::placeholder{color:rgba(255,255,255,0.3)}
  .socials a{
    display:inline-block;padding:10px 14px;border-radius:8px;
    background:rgba(255,255,255,0.03);color:var(--muted);
    text-decoration:none;font-weight:600;
  }

  footer{
    border-top:1px solid rgba(255,255,255,0.04);
    padding:30px 5vw;color:var(--muted);text-align:center;
  }

  /* Responsive */
  @media(max-width:900px){
    .hero{flex-direction:column;}
    .contact-grid{grid-template-columns:1fr;}
  }

</style>
</head>
<body>
<header>
  <div class="nav-inner">
    <a class="brand" href="#home">
      <div class="logo">EV</div>
      <div>
        <div style="font-weight:800;letter-spacing:1px;">EDITVERSE</div>
        <div style="font-size:0.8rem;color:var(--muted)">Cinematic Editing</div>
      </div>
    </a>
    <nav>
      <ul>
        <li><a href="#work">Work</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
    <a class="cta" href="#contact">Hire Me</a>
  </div>
</header>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-left">
    <h1>I Edit Emotions, Not Just Videos — <span style="color:var(--accent)">EDITVERSE</span></h1>
    <p>Hi, मैं Anmol हूँ — freelance video editor और cinematographer. मैं cinematic storytelling, color grading और emotionally-driven edits बनाता हूँ जो audience के दिल तक पहुँचते हैं।</p>
    <div class="actions">
      <button class="btn btn-primary" onclick="scrollToSection('work')">Watch Work</button>
      <button class="btn btn-ghost" onclick="scrollToSection('contact')">Get a Quote</button>
    </div>
    <div style="margin-top:18px;color:var(--muted);font-size:0.95rem">
      <strong>Specialties:</strong> Music Videos • Wedding Films • Short Films • Color Grade • Reels
    </div>
  </div>

  <aside class="showreel">
    <div class="video-wrap" id="video-wrap">
      <div style="position:absolute;inset:0;display:flex;align-items:center;justify-content:center;color:var(--muted);font-weight:600">
        <div style="text-align:center">
          <div style="font-size:18px;margin-bottom:6px">Showreel Placeholder</div>
          <div style="font-size:13px;color:rgba(255,255,255,0.35)">Add your YouTube link in the script below</div>
        </div>
      </div>
    </div>
    <div class="video-meta">
      <div><div class="tag">SHOWREEL</div><div class="muted" style="margin-top:6px">Cinematic Edits • Storytelling • Grade</div></div>
    </div>
  </aside>
</section>

<!-- WORK -->
<section id="work">
  <h2>Selected Work</h2>
  <p class="muted" style="margin-bottom:16px">कुछ recent projects — cinematic storytelling और music-driven edits।</p>
  <div class="grid">
    <article class="card">
      <div class="thumb" style="background-image:url('https://images.unsplash.com/photo-1518779578993-ec3579fee39f?q=80&w=1600&auto=format&fit=crop');">
        <div class="play">▶</div>
      </div>
      <div class="meta">
        <div style="font-weight:700">Cinematic Short — "Pal"</div>
        <div class="muted">Color Grade • Narrative • 2:12</div>
      </div>
    </article>
    <article class="card">
      <div class="thumb" style="background-image:url('https://images.unsplash.com/photo-1526178611993-5b8f1d0d8b5a?q=80&w=1600&auto=format&fit=crop');">
        <div class="play">▶</div>
      </div>
      <div class="meta">
        <div style="font-weight:700">Music Video — "Dil Ke Raaste"</div>
        <div class="muted">VFX • Grade • 3:40</div>
      </div>
    </article>
    <article class="card">
      <div class="thumb" style="background-image:url('https://images.unsplash.com/photo-1492684223066-81342ee5ff30?q=80&w=1600&auto=format&fit=crop');">
        <div class="play">▶</div>
      </div>
      <div class="meta">
        <div style="font-weight:700">Wedding Film — "Saat Phere"</div>
        <div class="muted">Highlight • Story Edit • 6:20</div>
      </div>
    </article>
  </div>
</section>

<!-- SERVICES -->
<section id="services">
  <h2>Services</h2>
  <p class="muted" style="margin-bottom:12px">Professional video editing solutions for brands, artists & creators.</p>
  <div class="services">
    <div class="service">
      <h3>Wedding Films</h3>
      <p class="muted">Cinematic highlights, trailer cuts, and color grading that capture emotion.</p>
    </div>
    <div class="service">
      <h3>Music Videos</h3>
      <p class="muted">Concept-driven editing, beat sync, and professional finishing.</p>
    </div>
    <div class="service">
      <h3>Short / Brand Films</h3>
      <p class="muted">Story-focused narrative edits, pacing, and sound design.</p>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <h2>About Me</h2>
  <div class="about">
    <div class="avatar">AN</div>
    <div style="flex:1">
      <p class="muted">मेरा नाम <strong>Anmol Kumar</strong> है — मैं हमेशा कहानी को पहले रखता हूँ। मेरी editing philosophy है: <em>emotion over effects</em>. मैं Premiere Pro, DaVinci Resolve और After Effects में काम करता हूँ।</p>
      <div style="margin-top:12px">
        <strong style="color:var(--accent)">Tools:</strong>
        <div style="margin-top:8px;display:flex;flex-wrap:wrap;gap:10px;" class="muted">
          <div style="padding:6px 10px;border-radius:8px;background:rgba(255,255,255,0.03)">Premiere Pro</div>
          <div style="padding:6px 10px;border-radius:8px;background:rgba(255,255,255,0.03)">DaVinci Resolve</div>
          <div style="padding:6px 10px;border-radius:8px;background:rgba(255,255,255,0.03)">After Effects</div>
          <div style="padding:6px 10px;border-radius:8px;background:rgba(255,255,255,0.03)">FL Studio</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <h2>Contact</h2>
  <p class="muted" style="margin-bottom:12px">Project details भेजें — मैं 24–48 घंटे में reply करता हूँ।</p>
  <div class="contact-grid">
    <form onsubmit="handleForm(event)">
      <input type="text" id="name" placeholder="Your name" required>
      <input type="email" id="email" placeholder="Email address" required>
      <input type="text" id="subject" placeholder="Project / Subject" required>
      <textarea id="message" rows="6" placeholder="Brief about the project — budget / deadline / reference links" required></textarea>
      <div style="display:flex;gap:10px;flex-wrap:wrap;">
        <button type="submit" class="btn btn-primary">Send Message</button>
        <button type="button" class="btn btn-ghost" onclick="openWhatsApp()">Message on WhatsApp</button>
      </div>
      <div id="formStatus" class="muted" style="margin-top:8px;font-size:0.9rem;"></div>
    </form>

    <aside>
      <div style="background:rgba(255,255,255,0.02);padding:18px;border-radius:12px;border:1px solid rgba(255,255,255,0.03)">
        <div style="font-weight:800;font-size:1.05rem;color:var(--accent)">Availability</div>
        <div class="muted" style="margin-top:8px">Open for freelance: <strong>Yes</strong></div>
        <div style="margin-top:12px">
          <div class="small muted">Follow</div>
          <div class="socials" style="margin-top:8px">
            <a href="#" target="_blank">Instagram</a>
            <a href="#" target="_blank">YouTube</a>
            <a href="#" target
# Website
