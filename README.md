<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rawan Abuakleh — IT Student &amp; Computer Vision Developer</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&family=Inter:wght@400;500;600&display=swap');

  :root{
    --bg: #0a1420;
    --bg-2: #0e1b29;
    --panel: #101f30;
    --line: #24384c;
    --text: #eaeef2;
    --text-dim: #8fa3b5;
    --text-faint: #5c7286;
    --accent: #4fe0c7;
    --accent-dim: #2c7a6d;
    --coral: #ff7a56;
    --mono: 'JetBrains Mono', monospace;
    --display: 'Space Grotesk', sans-serif;
    --body: 'Inter', sans-serif;
  }

  *{ box-sizing: border-box; margin:0; padding:0; }

  html{ scroll-behavior: smooth; }

  body{
    background: var(--bg);
    color: var(--text);
    font-family: var(--body);
    line-height: 1.6;
    overflow-x: hidden;
    background-image:
      radial-gradient(circle at 15% 8%, rgba(79,224,199,0.07), transparent 40%),
      radial-gradient(circle at 85% 60%, rgba(255,122,86,0.05), transparent 45%);
  }

  ::selection{ background: var(--accent); color: var(--bg); }

  a{ color: inherit; text-decoration: none; }

  .wrap{ max-width: 1080px; margin: 0 auto; padding: 0 32px; }

  /* ---------- Detection-frame signature element ---------- */
  .bbox{
    position: relative;
    border: 1px solid var(--line);
    background: rgba(16,31,48,0.5);
  }
  .bbox::before, .bbox::after,
  .bbox .c2::before, .bbox .c2::after{
    content:"";
    position:absolute;
    width:14px; height:14px;
    border: 2px solid var(--accent);
    opacity: 0.85;
  }
  .bbox::before{ top:-1px; left:-1px; border-right:none; border-bottom:none; }
  .bbox::after{ top:-1px; right:-1px; border-left:none; border-bottom:none; }
  .bbox .c2::before{ bottom:-1px; left:-1px; border-right:none; border-top:none; }
  .bbox .c2::after{ bottom:-1px; right:-1px; border-left:none; border-top:none; }

  .tag{
    position:absolute;
    top:-11px; left:14px;
    background: var(--accent);
    color: var(--bg);
    font-family: var(--mono);
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 0.03em;
    padding: 2px 8px;
    border-radius: 2px;
  }

  /* ---------- Nav ---------- */
  nav{
    position: sticky; top:0; z-index: 50;
    backdrop-filter: blur(10px);
    background: rgba(10,20,32,0.75);
    border-bottom: 1px solid var(--line);
  }
  nav .wrap{
    display:flex; align-items:center; justify-content:space-between;
    height: 64px;
  }
  .brand{
    font-family: var(--mono);
    font-size: 14px;
    color: var(--accent);
    letter-spacing: 0.02em;
  }
  .brand span{ color: var(--text-faint); }
  .navlinks{ display:flex; gap: 28px; font-family: var(--mono); font-size: 13px; color: var(--text-dim); }
  .navlinks a:hover{ color: var(--accent); }

  /* ---------- Hero ---------- */
  header.hero{
    padding: 120px 0 100px;
    position: relative;
  }
  .eyebrow{
    font-family: var(--mono);
    font-size: 12px;
    color: var(--accent);
    letter-spacing: 0.12em;
    text-transform: uppercase;
    display:flex; align-items:center; gap:10px;
    margin-bottom: 22px;
  }
  .eyebrow .dot{
    width:7px; height:7px; border-radius:50%;
    background: var(--accent);
    box-shadow: 0 0 10px var(--accent);
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse{ 0%,100%{ opacity:1 } 50%{ opacity:0.35 } }

  h1.name{
    font-family: var(--display);
    font-weight: 700;
    font-size: clamp(2.6rem, 6vw, 4.6rem);
    letter-spacing: -0.02em;
    line-height: 1.03;
    max-width: 900px;
  }
  h1.name .hl{ color: var(--accent); }

  .role{
    margin-top: 22px;
    font-family: var(--body);
    font-size: 1.15rem;
    color: var(--text-dim);
    max-width: 620px;
  }

  .hero-meta{
    display:flex; gap:14px; flex-wrap:wrap;
    margin-top: 40px;
  }
  .meta-pill{
    font-family: var(--mono);
    font-size: 12px;
    color: var(--text-dim);
    border: 1px solid var(--line);
    padding: 7px 14px;
    border-radius: 3px;
    display:flex; align-items:center; gap:8px;
  }
  .meta-pill b{ color: var(--accent); font-weight:500; }

  /* ---------- Section shell ---------- */
  section{ padding: 90px 0; border-top: 1px solid var(--line); }
  .sec-head{ display:flex; align-items:baseline; gap: 16px; margin-bottom: 48px; }
  .sec-num{ font-family: var(--mono); color: var(--accent-dim); font-size: 13px; }
  .sec-title{
    font-family: var(--display);
    font-size: 1.9rem;
    font-weight: 600;
    letter-spacing: -0.01em;
  }
  .sec-sub{ color: var(--text-faint); font-size: 0.95rem; margin-top: -30px; margin-bottom: 40px; max-width: 560px; }

  /* ---------- About ---------- */
  .about-grid{ display:grid; grid-template-columns: 1.1fr 0.9fr; gap: 56px; align-items:start; }
  .about-text p{ color: var(--text-dim); margin-bottom: 18px; font-size: 1.02rem; }
  .about-text strong{ color: var(--text); font-weight: 600; }

  .focus-list{ display:flex; flex-direction:column; gap: 12px; }
  .focus-item{
    display:flex; align-items:flex-start; gap: 12px;
    font-family: var(--mono); font-size: 13px; color: var(--text-dim);
    padding: 12px 14px;
    border: 1px solid var(--line);
    border-radius: 3px;
    background: rgba(16,31,48,0.4);
  }
  .focus-item::before{ content: "▸"; color: var(--accent); flex-shrink:0; }

  @media (max-width: 800px){
    .about-grid{ grid-template-columns: 1fr; }
  }

  /* ---------- Skills ---------- */
  .skill-groups{
    display:grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 18px;
  }
  @media (max-width: 700px){ .skill-groups{ grid-template-columns: 1fr; } }

  .skill-card{
    padding: 24px 22px 20px;
  }
  .skill-card .inner{ position:relative; }
  .skill-cat{
    font-family: var(--mono);
    font-size: 11px;
    color: var(--text-faint);
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin-bottom: 14px;
  }
  .skill-chips{ display:flex; flex-wrap:wrap; gap: 8px; }
  .chip{
    font-family: var(--body);
    font-size: 13px;
    color: var(--text);
    padding: 5px 11px;
    border: 1px solid var(--line);
    border-radius: 20px;
    background: rgba(79,224,199,0.04);
  }

  /* ---------- Projects ---------- */
  .projects{ display:flex; flex-direction:column; gap: 22px; }
  .project{
    padding: 28px 30px;
    display:grid;
    grid-template-columns: 90px 1fr auto;
    gap: 26px;
    align-items:start;
    transition: border-color 0.2s ease;
  }
  .project .inner{ display:contents; }
  .project:hover{ border-color: var(--accent-dim); }
  .conf{
    font-family: var(--mono);
    font-size: 12px;
    color: var(--accent);
    text-align: left;
  }
  .conf .num{ font-size: 22px; font-weight: 600; display:block; }
  .proj-title{ font-family: var(--display); font-size: 1.2rem; font-weight: 600; margin-bottom: 8px; }
  .proj-desc{ color: var(--text-dim); font-size: 0.95rem; max-width: 520px; }
  .proj-tags{ display:flex; flex-wrap:wrap; gap:6px; margin-top: 14px; }
  .proj-tags span{
    font-family: var(--mono); font-size: 10.5px; color: var(--text-faint);
    border: 1px solid var(--line); padding: 3px 8px; border-radius: 2px;
  }
  @media (max-width: 700px){
    .project{ grid-template-columns: 1fr; }
    .conf{ display:flex; align-items:center; gap: 10px; }
    .conf .num{ display:inline; font-size:16px; }
  }

  /* ---------- Experience ---------- */
  .timeline{ position: relative; padding-left: 28px; }
  .timeline::before{
    content:""; position:absolute; left:5px; top:6px; bottom:6px;
    width:1px; background: var(--line);
  }
  .t-item{ position:relative; padding-bottom: 36px; }
  .t-item:last-child{ padding-bottom:0; }
  .t-item::before{
    content:""; position:absolute; left:-28px; top:5px;
    width:11px; height:11px; border-radius:50%;
    background: var(--bg); border: 2px solid var(--accent);
  }
  .t-date{ font-family: var(--mono); font-size: 11.5px; color: var(--text-faint); margin-bottom: 6px; }
  .t-role{ font-family: var(--display); font-size: 1.05rem; font-weight:600; }
  .t-org{ color: var(--accent); font-size: 0.9rem; margin-bottom: 8px; }
  .t-desc{ color: var(--text-dim); font-size: 0.93rem; max-width: 640px; }

  /* ---------- Footer / Connect ---------- */
  footer{ padding: 90px 0 60px; text-align:center; border-top: 1px solid var(--line); }
  footer .sec-title{ font-size: 2.2rem; margin-bottom: 14px; }
  footer p{ color: var(--text-dim); max-width: 460px; margin: 0 auto 34px; }
  .connect-btn{
    display:inline-flex; align-items:center; gap:10px;
    font-family: var(--mono); font-size: 13px;
    color: var(--bg); background: var(--accent);
    padding: 13px 26px; border-radius: 3px;
    font-weight: 500;
    transition: transform 0.15s ease, box-shadow 0.15s ease;
  }
  .connect-btn:hover{ transform: translateY(-2px); box-shadow: 0 8px 24px rgba(79,224,199,0.25); }
  .foot-meta{ margin-top: 60px; font-family: var(--mono); font-size: 11px; color: var(--text-faint); }

  @media (prefers-reduced-motion: reduce){
    *{ animation: none !important; transition: none !important; scroll-behavior: auto !important; }
  }

  :focus-visible{ outline: 2px solid var(--accent); outline-offset: 3px; }
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <div class="brand">RAWAN<span>.abuakleh</span></div>
    <div class="navlinks">
      <a href="#about">about</a>
      <a href="#skills">skills</a>
      <a href="#projects">projects</a>
      <a href="#experience">experience</a>
      <a href="#connect">connect</a>
    </div>
  </div>
</nav>

<header class="hero">
  <div class="wrap">
    <div class="eyebrow"><span class="dot"></span>available — Bethlehem, Palestine</div>
    <h1 class="name">Rawan Abuakleh<br>builds <span class="hl">systems that see</span> and software that works.</h1>
    <p class="role">Information Technology student at Al-Quds University, working across computer vision, full-stack development, and backend systems — with an Erasmus+ semester at Freie Universität Berlin along the way.</p>
    <div class="hero-meta">
      <div class="meta-pill"><b>IT</b> student, Al-Quds University</div>
      <div class="meta-pill"><b>CV</b> object detection &amp; YOLO</div>
      <div class="meta-pill"><b>DE</b> Erasmus+, Berlin 2025</div>
    </div>
  </div>
</header>

<section id="about">
  <div class="wrap">
    <div class="sec-head"><span class="sec-num">01</span><span class="sec-title">About</span></div>
    <div class="about-grid">
      <div class="about-text">
        <p>I'm an <strong>Information Technology undergraduate</strong> combining academic coursework with international exposure through the Erasmus+ program in Berlin. My work spans <strong>technical support, full-stack web development,</strong> and <strong>network administration</strong> — and lately, a growing focus on computer vision and machine learning.</p>
        <p>I like turning ideas into working applications: from marine debris detection models to restaurant-finder apps, I'm most interested in the point where a system starts to understand or act on the world around it.</p>
      </div>
      <div class="focus-list">
        <div class="focus-item">Computer vision &amp; object detection (YOLO, PyTorch)</div>
        <div class="focus-item">Full-stack web &amp; mobile development</div>
        <div class="focus-item">Backend systems, databases, software architecture</div>
        <div class="focus-item">Network fundamentals &amp; security</div>
      </div>
    </div>
  </div>
</section>

<section id="skills">
  <div class="wrap">
    <div class="sec-head"><span class="sec-num">02</span><span class="sec-title">Technical Skills</span></div>
    <div class="skill-groups">

      <div class="skill-card bbox"><span class="tag">Programming</span><div class="c2"></div>
        <div class="inner">
          <div class="skill-chips">
            <span class="chip">Python</span><span class="chip">JavaScript</span><span class="chip">TypeScript</span><span class="chip">SQL</span>
          </div>
        </div>
      </div>

      <div class="skill-card bbox"><span class="tag">Web &amp; Mobile</span><div class="c2"></div>
        <div class="inner">
          <div class="skill-chips">
            <span class="chip">React</span><span class="chip">React Native</span><span class="chip">Django</span><span class="chip">Node.js</span><span class="chip">Express</span>
          </div>
        </div>
      </div>

      <div class="skill-card bbox"><span class="tag">AI &amp; Computer Vision</span><div class="c2"></div>
        <div class="inner">
          <div class="skill-chips">
            <span class="chip">Machine Learning</span><span class="chip">Computer Vision</span><span class="chip">YOLO</span><span class="chip">PyTorch</span>
          </div>
        </div>
      </div>

      <div class="skill-card bbox"><span class="tag">Databases &amp; Tools</span><div class="c2"></div>
        <div class="inner">
          <div class="skill-chips">
            <span class="chip">PostgreSQL</span><span class="chip">MongoDB</span><span class="chip">Git</span><span class="chip">GitHub</span><span class="chip">Docker</span>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<section id="projects">
  <div class="wrap">
    <div class="sec-head"><span class="sec-num">03</span><span class="sec-title">Projects</span></div>
    <div class="sec-sub">Current research centers on AI-based marine debris detection — evaluating object detection models across datasets and environments.</div>

    <div class="projects">

      <div class="project bbox"><span class="tag">detected</span><div class="c2"></div>
        <div class="inner">
          <div class="conf"><span class="num">0.94</span>research</div>
          <div>
            <div class="proj-title">Marine Debris Detection</div>
            <div class="proj-desc">Computer vision project for detecting marine debris using object detection models, evaluating their performance across different environments and datasets.</div>
            <div class="proj-tags"><span>Computer Vision</span><span>YOLO</span><span>PyTorch</span></div>
          </div>
        </div>
      </div>

      <div class="project bbox"><span class="tag">detected</span><div class="c2"></div>
        <div class="inner">
          <div class="conf"><span class="num">0.88</span>web app</div>
          <div>
            <div class="proj-title">Computerized Maintenance Management System</div>
            <div class="proj-desc">A web-based system for managing industrial equipment, maintenance records, and maintenance operations.</div>
            <div class="proj-tags"><span>Full-Stack</span><span>Database Design</span></div>
          </div>
        </div>
      </div>

      <div class="project bbox"><span class="tag">detected</span><div class="c2"></div>
        <div class="inner">
          <div class="conf"><span class="num">0.85</span>mobile</div>
          <div>
            <div class="proj-title">Restaurant Finder</div>
            <div class="proj-desc">A React Native app using an external restaurant API, location services, and local storage for managing favorite restaurants.</div>
            <div class="proj-tags"><span>React Native</span><span>Location API</span><span>Local Storage</span></div>
          </div>
        </div>
      </div>

      <div class="project bbox"><span class="tag">detected</span><div class="c2"></div>
        <div class="inner">
          <div class="conf"><span class="num">0.80</span>python</div>
          <div>
            <div class="proj-title">Travel Tracker</div>
            <div class="proj-desc">A Python-based application for managing and tracking travel experiences.</div>
            <div class="proj-tags"><span>Python</span><span>Node.js</span></div>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<section id="experience">
  <div class="wrap">
    <div class="sec-head"><span class="sec-num">04</span><span class="sec-title">Experience</span></div>
    <div class="timeline">

      <div class="t-item">
        <div class="t-date">Mar 2025 — Jul 2025</div>
        <div class="t-role">Erasmus Student</div>
        <div class="t-org">Freie Universität Berlin, Germany</div>
        <div class="t-desc">Completed a summer semester through the Erasmus+ Scholarship, taking database and mobile communications courses.</div>
      </div>

      <div class="t-item">
        <div class="t-date">Jun 2024 — Jul 2024</div>
        <div class="t-role">Full-Stack Development Training</div>
        <div class="t-org">Nizwa University, Oman</div>
        <div class="t-desc">Built a travel tracker website from scratch with Node.js, HTML, and CSS. Participated in Photoshop sessions to strengthen web design skills.</div>
      </div>

      <div class="t-item">
        <div class="t-date">Dec 2023</div>
        <div class="t-role">Information Technology Trainee</div>
        <div class="t-org">Beit Jala Pharmaceutical Company, Bethlehem</div>
        <div class="t-desc">Supported 250+ devices, managed Windows Server 2022 accounts and permissions, configured antivirus and firewalls, ran backups and recovery, and delivered Excel training. Gained hands-on experience with RAID and OSPF routing.</div>
      </div>

      <div class="t-item">
        <div class="t-date">Since Sep 2023</div>
        <div class="t-role">IT Student</div>
        <div class="t-org">Al-Quds University, Abu Dis</div>
        <div class="t-desc">Dual-studies Bachelor's in Information Technology — cross-platform mobile development with React Native, web development, Python (OOP), assembly fundamentals, and network security.</div>
      </div>

    </div>
  </div>
</section>

<footer id="connect">
  <div class="wrap">
    <span class="sec-num">05</span>
    <div class="sec-title">Let's connect.</div>
    <p>Open to opportunities in software development, AI, and computer vision. Reach out on LinkedIn or by email.</p>
    <a class="connect-btn" href="https://www.linkedin.com/in/rawan-abuakleh-07989331b/" target="_blank" rel="noopener">
      → linkedin.com/in/rawan-abuakleh
    </a>
    <div class="foot-meta">Bethlehem, Palestine · abuaklehrawan@gmail.com</div>
  </div>
</footer>

</body>
</html>
