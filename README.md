<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chirag Ghansham Shah — Full Stack Developer</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #060610;
    --surface: #0d0d1f;
    --card: #111128;
    --border: rgba(138, 75, 255, 0.18);
    --accent: #8a4bff;
    --accent2: #c77dff;
    --accent3: #00f5d4;
    --text: #e8e8ff;
    --muted: #7b7ba0;
    --glow: rgba(138, 75, 255, 0.4);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Syne', sans-serif;
    overflow-x: hidden;
    min-height: 100vh;
  }

  /* ── NOISE OVERLAY ── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    opacity: 0.35;
    pointer-events: none;
    z-index: 0;
  }

  /* ── ANIMATED GRID BG ── */
  .grid-bg {
    position: fixed; inset: 0;
    background-image:
      linear-gradient(rgba(138, 75, 255, 0.06) 1px, transparent 1px),
      linear-gradient(90deg, rgba(138, 75, 255, 0.06) 1px, transparent 1px);
    background-size: 60px 60px;
    animation: gridDrift 20s linear infinite;
    pointer-events: none;
    z-index: 0;
  }
  @keyframes gridDrift {
    0% { transform: translate(0, 0); }
    100% { transform: translate(60px, 60px); }
  }

  /* ── ORBS ── */
  .orb {
    position: fixed;
    border-radius: 50%;
    filter: blur(100px);
    pointer-events: none;
    z-index: 0;
  }
  .orb-1 {
    width: 600px; height: 600px;
    top: -200px; left: -200px;
    background: radial-gradient(circle, rgba(138,75,255,0.15) 0%, transparent 70%);
    animation: orbFloat1 15s ease-in-out infinite;
  }
  .orb-2 {
    width: 500px; height: 500px;
    bottom: -100px; right: -100px;
    background: radial-gradient(circle, rgba(0,245,212,0.12) 0%, transparent 70%);
    animation: orbFloat2 18s ease-in-out infinite;
  }
  .orb-3 {
    width: 400px; height: 400px;
    top: 50%; left: 50%;
    background: radial-gradient(circle, rgba(199,125,255,0.08) 0%, transparent 70%);
    animation: orbFloat3 22s ease-in-out infinite;
  }
  @keyframes orbFloat1 { 0%,100%{transform:translate(0,0)} 50%{transform:translate(80px,60px)} }
  @keyframes orbFloat2 { 0%,100%{transform:translate(0,0)} 50%{transform:translate(-60px,-80px)} }
  @keyframes orbFloat3 { 0%,100%{transform:translate(-50%,-50%)} 50%{transform:translate(-40%,-60%)} }

  /* ── LAYOUT ── */
  .container {
    position: relative;
    z-index: 1;
    max-width: 960px;
    margin: 0 auto;
    padding: 0 24px 80px;
  }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 80px 0 60px;
    gap: 24px;
  }

  .hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: rgba(138,75,255,0.1);
    border: 1px solid var(--border);
    border-radius: 100px;
    padding: 6px 18px;
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    color: var(--accent2);
    letter-spacing: 0.1em;
    animation: fadeInDown 0.6s ease both;
  }
  .hero-badge::before {
    content: '';
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--accent3);
    box-shadow: 0 0 8px var(--accent3);
    animation: pulse 2s ease infinite;
  }
  @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.6;transform:scale(1.4)} }

  .hero-name {
    font-size: clamp(40px, 8vw, 86px);
    font-weight: 800;
    line-height: 1.0;
    letter-spacing: -0.03em;
    animation: fadeInUp 0.7s 0.1s ease both;
  }
  .hero-name .line1 { color: var(--text); }
  .hero-name .line2 {
    background: linear-gradient(135deg, var(--accent) 0%, var(--accent2) 50%, var(--accent3) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-size: 200% 200%;
    animation: fadeInUp 0.7s 0.1s ease both, gradientShift 5s ease infinite;
  }
  @keyframes gradientShift {
    0%,100%{background-position:0% 50%}
    50%{background-position:100% 50%}
  }

  .hero-role {
    font-family: 'Space Mono', monospace;
    font-size: clamp(13px, 2vw, 16px);
    color: var(--muted);
    letter-spacing: 0.15em;
    text-transform: uppercase;
    animation: fadeInUp 0.7s 0.2s ease both;
  }
  .hero-role span { color: var(--accent3); }

  .hero-desc {
    max-width: 520px;
    font-size: 16px;
    color: var(--muted);
    line-height: 1.7;
    animation: fadeInUp 0.7s 0.3s ease both;
  }

  /* ── TYPEWRITER ── */
  .typewriter-wrap {
    font-family: 'Space Mono', monospace;
    font-size: 14px;
    color: var(--accent3);
    animation: fadeInUp 0.7s 0.35s ease both;
  }
  .typewriter-text::after {
    content: '|';
    animation: blink 0.7s step-end infinite;
  }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0} }

  /* ── SOCIAL LINKS ── */
  .social-row {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    justify-content: center;
    animation: fadeInUp 0.7s 0.45s ease both;
  }
  .social-btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 10px 20px;
    border-radius: 8px;
    border: 1px solid var(--border);
    background: rgba(138,75,255,0.06);
    color: var(--text);
    text-decoration: none;
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 0.04em;
    transition: all 0.25s ease;
    position: relative;
    overflow: hidden;
  }
  .social-btn::before {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(135deg, var(--accent), var(--accent3));
    opacity: 0;
    transition: opacity 0.25s ease;
  }
  .social-btn:hover::before { opacity: 0.12; }
  .social-btn:hover {
    border-color: var(--accent);
    transform: translateY(-2px);
    box-shadow: 0 8px 30px rgba(138,75,255,0.2);
  }
  .social-btn span { position: relative; z-index: 1; }
  .social-btn svg { position: relative; z-index: 1; flex-shrink: 0; }

  /* ── SECTION ── */
  .section { margin-top: 80px; }
  .section-label {
    font-family: 'Space Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--accent3);
    margin-bottom: 8px;
    opacity: 0;
    transform: translateY(20px);
    transition: all 0.5s ease;
  }
  .section-title {
    font-size: clamp(26px, 4vw, 36px);
    font-weight: 800;
    color: var(--text);
    margin-bottom: 40px;
    opacity: 0;
    transform: translateY(20px);
    transition: all 0.5s 0.1s ease;
  }
  .section-label.visible,
  .section-title.visible { opacity: 1; transform: translateY(0); }

  /* ── CODE CARD ── */
  .code-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    overflow: hidden;
    opacity: 0;
    transform: translateY(30px);
    transition: all 0.6s 0.2s ease;
    position: relative;
  }
  .code-card.visible { opacity: 1; transform: translateY(0); }
  .code-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--accent), var(--accent3));
  }
  .code-header {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 14px 20px;
    background: rgba(255,255,255,0.02);
    border-bottom: 1px solid var(--border);
  }
  .dot { width: 12px; height: 12px; border-radius: 50%; }
  .dot-r { background: #ff5f57; }
  .dot-y { background: #ffbd2e; }
  .dot-g { background: #28ca41; }
  .code-filename {
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    color: var(--muted);
    margin-left: 8px;
  }
  .code-body {
    padding: 24px;
    font-family: 'Space Mono', monospace;
    font-size: 13px;
    line-height: 1.9;
    overflow-x: auto;
  }
  .c-kw { color: #ff79c6; }
  .c-cls { color: #8be9fd; }
  .c-prop { color: #50fa7b; }
  .c-str { color: #f1fa8c; }
  .c-comm { color: #6272a4; }
  .c-bool { color: #bd93f9; }
  .c-ind { padding-left: 28px; display: block; }

  /* ── SKILLS GRID ── */
  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 16px;
  }
  .skill-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 20px;
    transition: all 0.3s ease;
    opacity: 0;
    transform: translateY(20px) scale(0.97);
    position: relative;
    overflow: hidden;
  }
  .skill-card::after {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: 14px;
    background: linear-gradient(135deg, var(--accent), var(--accent3));
    opacity: 0;
    transition: opacity 0.3s ease;
  }
  .skill-card:hover::after { opacity: 0.05; }
  .skill-card:hover {
    border-color: var(--accent);
    transform: translateY(-4px) scale(1);
    box-shadow: 0 12px 40px rgba(138,75,255,0.18);
  }
  .skill-card.visible { opacity: 1; transform: translateY(0) scale(1); }
  .skill-category {
    font-family: 'Space Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--accent3);
    margin-bottom: 10px;
  }
  .skill-title {
    font-size: 15px;
    font-weight: 700;
    color: var(--text);
    margin-bottom: 10px;
  }
  .skill-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }
  .tag {
    font-size: 11px;
    padding: 3px 10px;
    border-radius: 100px;
    background: rgba(138,75,255,0.12);
    border: 1px solid rgba(138,75,255,0.2);
    color: var(--accent2);
    font-family: 'Space Mono', monospace;
  }

  /* ── COMPETITIVE CODING ── */
  .oj-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
    gap: 16px;
  }
  .oj-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 22px;
    text-decoration: none;
    color: var(--text);
    transition: all 0.3s ease;
    opacity: 0;
    transform: translateY(20px);
    display: flex;
    flex-direction: column;
    gap: 10px;
    position: relative;
    overflow: hidden;
  }
  .oj-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    opacity: 0;
    transition: opacity 0.3s ease;
  }
  .oj-card:hover { transform: translateY(-5px); box-shadow: 0 16px 50px rgba(0,0,0,0.4); }
  .oj-card:hover::before { opacity: 1; }
  .oj-card.visible { opacity: 1; transform: translateY(0); }

  .oj-lc::before { background: #ffa116; }
  .oj-cc::before { background: #5b4638; }
  .oj-hr::before { background: #00ea64; }
  .oj-gfg::before { background: #0f9d58; }

  .oj-name {
    font-size: 16px;
    font-weight: 700;
  }
  .oj-handle {
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    color: var(--muted);
  }
  .oj-icon {
    width: 36px; height: 36px;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 18px;
    margin-bottom: 4px;
  }

  /* ── STATS ── */
  .stats-row {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    gap: 16px;
    margin-top: 40px;
  }
  .stat-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 24px 20px;
    text-align: center;
    opacity: 0;
    transform: scale(0.95);
    transition: all 0.5s ease;
    position: relative;
    overflow: hidden;
  }
  .stat-card::before {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 3px;
    background: linear-gradient(90deg, var(--accent), var(--accent3));
    transform: scaleX(0);
    transition: transform 0.5s ease;
    transform-origin: left;
  }
  .stat-card:hover::before { transform: scaleX(1); }
  .stat-card.visible { opacity: 1; transform: scale(1); }
  .stat-num {
    font-size: 36px;
    font-weight: 800;
    background: linear-gradient(135deg, var(--accent), var(--accent3));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .stat-label {
    font-family: 'Space Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.1em;
    color: var(--muted);
    margin-top: 4px;
    text-transform: uppercase;
  }

  /* ── DIVIDER ── */
  .divider {
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--border), transparent);
    margin: 60px 0;
  }

  /* ── FOOTER ── */
  footer {
    text-align: center;
    padding: 40px 0;
    border-top: 1px solid var(--border);
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    color: var(--muted);
    position: relative;
    z-index: 1;
  }
  footer a { color: var(--accent2); text-decoration: none; }

  /* ── ANIMATIONS ── */
  @keyframes fadeInDown {
    from { opacity: 0; transform: translateY(-20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeInUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ── SCROLLBAR ── */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 3px; }

  /* ── CURSOR GLOW ── */
  .cursor-glow {
    position: fixed;
    width: 400px; height: 400px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(138,75,255,0.08) 0%, transparent 70%);
    pointer-events: none;
    transform: translate(-50%, -50%);
    transition: left 0.15s ease, top 0.15s ease;
    z-index: 0;
  }
</style>
</head>
<body>

<div class="cursor-glow" id="cursorGlow"></div>
<div class="grid-bg"></div>
<div class="orb orb-1"></div>
<div class="orb orb-2"></div>
<div class="orb orb-3"></div>

<div class="container">

  <!-- HERO -->
  <section class="hero">
    <div class="hero-badge">
      <span>Available for work</span>
    </div>

    <h1 class="hero-name">
      <div class="line1">Chirag Ghansham</div>
      <div class="line2">Shah</div>
    </h1>

    <p class="hero-role">Full Stack Java Developer &nbsp;<span>·</span>&nbsp; India 🇮🇳</p>

    <p class="hero-desc">
      Building robust enterprise solutions from microservices to polished UIs.
      I approach every problem like a designer—structured, thoughtful, user-focused.
    </p>

    <div class="typewriter-wrap">
      &gt; <span class="typewriter-text" id="typewriter"></span>
    </div>

    <div class="social-row">
      <a href="https://linkedin.com/in/chirag-shah-9615432b2" class="social-btn" target="_blank">
        <svg width="15" height="15" fill="currentColor" viewBox="0 0 24 24"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
        <span>LinkedIn</span>
      </a>
      <a href="mailto:chiragshah835@gmail.com" class="social-btn" target="_blank">
        <svg width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
        <span>Email</span>
      </a>
      <a href="https://twitter.com/@chiragshah69520" class="social-btn" target="_blank">
        <svg width="15" height="15" fill="currentColor" viewBox="0 0 24 24"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.401 6.231H2.744l7.73-8.835L1.254 2.25H8.08l4.261 5.632L18.244 2.25zm-1.161 17.52h1.833L7.084 4.126H5.117L17.083 19.77z"/></svg>
        <span>Twitter</span>
      </a>
      <a href="https://chirag-shah.tiiny.site/" class="social-btn" target="_blank">
        <svg width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>
        <span>Resume</span>
      </a>
    </div>
  </section>

  <!-- ABOUT CODE -->
  <section class="section">
    <div class="section-label animate">// identity.java</div>
    <div class="section-title animate">Who I Am</div>
    <div class="code-card animate">
      <div class="code-header">
        <div class="dot dot-r"></div>
        <div class="dot dot-y"></div>
        <div class="dot dot-g"></div>
        <span class="code-filename">Chirag.java</span>
      </div>
      <div class="code-body">
        <span class="c-kw">public class</span> <span class="c-cls">Chirag</span> {<br>
        <span class="c-ind"><span class="c-kw">private</span> String <span class="c-prop">location</span> = <span class="c-str">"India 🇮🇳"</span>;</span>
        <span class="c-ind"><span class="c-kw">private</span> String <span class="c-prop">role</span> = <span class="c-str">"Full Stack Java Developer"</span>;</span>
        <span class="c-ind"><span class="c-kw">private</span> String <span class="c-prop">focus</span> = <span class="c-str">"Microservices &amp; Cloud Architecture"</span>;</span>
        <span class="c-ind"><span class="c-kw">private</span> String[] <span class="c-prop">expertise</span> = {<span class="c-str">"Java"</span>, <span class="c-str">"Spring Boot"</span>, <span class="c-str">"React"</span>, <span class="c-str">"Microservices"</span>};</span>
        <span class="c-ind"><span class="c-kw">private</span> String <span class="c-prop">philosophy</span> = <span class="c-str">"Structured. Thoughtful. User-focused."</span>;</span>
        <span class="c-ind"><span class="c-kw">private boolean</span> <span class="c-prop">availableForWork</span> = <span class="c-bool">true</span>; <span class="c-comm">// ✨</span></span>
        }
      </div>
    </div>
  </section>

  <!-- STATS -->
  <div class="stats-row">
    <div class="stat-card animate">
      <div class="stat-num" data-target="3">0</div>
      <div class="stat-label">Years Experience</div>
    </div>
    <div class="stat-card animate" style="transition-delay:0.1s">
      <div class="stat-num" data-target="4">0</div>
      <div class="stat-label">Coding Platforms</div>
    </div>
    <div class="stat-card animate" style="transition-delay:0.2s">
      <div class="stat-num" data-target="10">0</div>
      <div class="stat-label">Tech Stack+</div>
    </div>
    <div class="stat-card animate" style="transition-delay:0.3s">
      <div class="stat-num" data-target="100">0</div>
      <div class="stat-label">Problems Solved+</div>
    </div>
  </div>

  <div class="divider"></div>

  <!-- SKILLS -->
  <section class="section">
    <div class="section-label animate">// arsenal.config</div>
    <div class="section-title animate">Tech Arsenal</div>
    <div class="skills-grid">

      <div class="skill-card animate">
        <div class="skill-category">Backend</div>
        <div class="skill-title">☕ Java & Spring</div>
        <div class="skill-tags">
          <span class="tag">Java</span><span class="tag">Spring Boot</span><span class="tag">Hibernate</span><span class="tag">REST APIs</span>
        </div>
      </div>

      <div class="skill-card animate" style="transition-delay:0.05s">
        <div class="skill-category">Frontend</div>
        <div class="skill-title">🎨 UI / React</div>
        <div class="skill-tags">
          <span class="tag">React</span><span class="tag">Angular</span><span class="tag">Tailwind</span><span class="tag">JS/TS</span>
        </div>
      </div>

      <div class="skill-card animate" style="transition-delay:0.1s">
        <div class="skill-category">Database</div>
        <div class="skill-title">🗄️ Data Stores</div>
        <div class="skill-tags">
          <span class="tag">MySQL</span><span class="tag">PostgreSQL</span><span class="tag">MongoDB</span>
        </div>
      </div>

      <div class="skill-card animate" style="transition-delay:0.15s">
        <div class="skill-category">Cloud & DevOps</div>
        <div class="skill-title">☁️ Infrastructure</div>
        <div class="skill-tags">
          <span class="tag">AWS</span><span class="tag">Docker</span><span class="tag">Kubernetes</span><span class="tag">Jenkins</span>
        </div>
      </div>

      <div class="skill-card animate" style="transition-delay:0.2s">
        <div class="skill-category">Architecture</div>
        <div class="skill-title">🔧 Microservices</div>
        <div class="skill-tags">
          <span class="tag">Spring Cloud</span><span class="tag">Kafka</span><span class="tag">REST</span><span class="tag">gRPC</span>
        </div>
      </div>

      <div class="skill-card animate" style="transition-delay:0.25s">
        <div class="skill-category">Tools</div>
        <div class="skill-title">⚙️ Ecosystem</div>
        <div class="skill-tags">
          <span class="tag">Git</span><span class="tag">Maven</span><span class="tag">Gradle</span><span class="tag">Figma</span>
        </div>
      </div>

    </div>
  </section>

  <div class="divider"></div>

  <!-- COMPETITIVE CODING -->
  <section class="section">
    <div class="section-label animate">// competitive.profiles</div>
    <div class="section-title animate">Competitive Coding</div>
    <div class="oj-grid">

      <a href="https://www.leetcode.com/chirag_shah835" class="oj-card oj-lc animate" target="_blank">
        <div class="oj-icon" style="background:rgba(255,161,22,0.12)">🟡</div>
        <div class="oj-name">LeetCode</div>
        <div class="oj-handle">chirag_shah835</div>
      </a>

      <a href="https://www.codechef.com/users/chirag_shah_01" class="oj-card oj-cc animate" style="transition-delay:0.08s" target="_blank">
        <div class="oj-icon" style="background:rgba(91,70,56,0.25)">🟤</div>
        <div class="oj-name">CodeChef</div>
        <div class="oj-handle">chirag_shah_01</div>
      </a>

      <a href="https://www.hackerrank.com/@chiragshah835" class="oj-card oj-hr animate" style="transition-delay:0.16s" target="_blank">
        <div class="oj-icon" style="background:rgba(0,234,100,0.1)">🟢</div>
        <div class="oj-name">HackerRank</div>
        <div class="oj-handle">@chiragshah835</div>
      </a>

      <a href="https://auth.geeksforgeeks.org/user/chiragsclyu" class="oj-card oj-gfg animate" style="transition-delay:0.24s" target="_blank">
        <div class="oj-icon" style="background:rgba(15,157,88,0.1)">🔵</div>
        <div class="oj-name">GeeksforGeeks</div>
        <div class="oj-handle">chiragsclyu</div>
      </a>

    </div>
  </section>

</div>

<footer>
  <p>Crafted with <span style="color:#ff5f7e">♥</span> and Java &nbsp;·&nbsp;
    <a href="mailto:chiragshah835@gmail.com">chiragshah835@gmail.com</a>
  </p>
</footer>

<script>
// ── CURSOR GLOW ──
const glow = document.getElementById('cursorGlow');
document.addEventListener('mousemove', e => {
  glow.style.left = e.clientX + 'px';
  glow.style.top = e.clientY + 'px';
});

// ── TYPEWRITER ──
const phrases = [
  'Building scalable backends...',
  'Crafting reactive UIs...',
  'Solving hard problems...',
  'Cloud. Code. Coffee.',
  'availableForWork = true ✨'
];
let pi = 0, ci = 0, deleting = false;
const el = document.getElementById('typewriter');
function type() {
  const phrase = phrases[pi];
  if (!deleting) {
    el.textContent = phrase.slice(0, ++ci);
    if (ci === phrase.length) { deleting = true; setTimeout(type, 1800); return; }
  } else {
    el.textContent = phrase.slice(0, --ci);
    if (ci === 0) { deleting = false; pi = (pi + 1) % phrases.length; }
  }
  setTimeout(type, deleting ? 35 : 65);
}
setTimeout(type, 1200);

// ── SCROLL REVEAL ──
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('visible');
      observer.unobserve(e.target);
    }
  });
}, { threshold: 0.12 });

document.querySelectorAll('.animate, .section-label, .section-title, .code-card, .skill-card, .oj-card, .stat-card').forEach(el => {
  observer.observe(el);
});

// ── COUNTER ANIMATION ──
function animateCounter(el, target) {
  let current = 0;
  const step = Math.ceil(target / 40);
  const interval = setInterval(() => {
    current = Math.min(current + step, target);
    el.textContent = current + (target >= 10 ? '+' : '');
    if (current >= target) clearInterval(interval);
  }, 30);
}

const counterObserver = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      const num = e.target.querySelector('.stat-num');
      if (num && !num.dataset.animated) {
        num.dataset.animated = true;
        animateCounter(num, parseInt(num.dataset.target));
      }
    }
  });
}, { threshold: 0.3 });

document.querySelectorAll('.stat-card').forEach(el => counterObserver.observe(el));
</script>

</body>
</html>
