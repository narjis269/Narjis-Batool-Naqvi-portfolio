# Narjis-Batool-Naqvi-portfolio
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Narjis Batool Naqvi | DevOps Engineer</title>
<meta name="description" content="Narjis Batool Naqvi, DevOps Engineer: Linux, Docker, Kubernetes, Terraform, Ansible, Jenkins and CI/CD on AWS.">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/space-grotesk@5/400.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/space-grotesk@5/600.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/space-grotesk@5/700.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/jetbrains-mono@5/400.css">
<style>
  :root{
    --bg:#05070f; --bg2:#0a0f1f; --card:rgba(18,26,48,.55); --line:rgba(120,160,255,.16);
    --text:#e8ecf8; --muted:#93a0bf; --cyan:#3ee6ff; --violet:#8b5cf6; --pink:#ff4fd8; --green:#4ade80;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{background:var(--bg);color:var(--text);font-family:"Space Grotesk",system-ui,-apple-system,Segoe UI,sans-serif;line-height:1.6;overflow-x:hidden}
  a{color:inherit;text-decoration:none}
  #bg{position:fixed;inset:0;z-index:0;display:block}
  .wrap{position:relative;z-index:1}
  .container{width:min(1120px,92vw);margin:0 auto}

  /* nav */
  nav{position:fixed;top:0;left:0;right:0;z-index:20;backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);background:rgba(5,7,15,.55);border-bottom:1px solid var(--line)}
  nav .container{display:flex;align-items:center;justify-content:space-between;height:64px}
  .logo{font-weight:700;letter-spacing:.5px;font-size:1.15rem}
  .logo span{background:linear-gradient(90deg,var(--cyan),var(--violet));-webkit-background-clip:text;background-clip:text;color:transparent}
  nav ul{display:flex;gap:28px;list-style:none;font-size:.95rem;color:var(--muted)}
  nav ul a:hover{color:var(--cyan)}
  .menu-btn{display:none;background:none;border:1px solid var(--line);color:var(--text);border-radius:10px;padding:6px 10px;font-size:1.1rem;cursor:pointer}

  /* hero */
  .hero{min-height:100vh;display:flex;align-items:center;padding-top:64px}
  .hero-inner{max-width:680px}
  .tag{display:inline-flex;align-items:center;gap:8px;font-family:"JetBrains Mono",monospace;font-size:.82rem;color:var(--cyan);border:1px solid rgba(62,230,255,.35);background:rgba(62,230,255,.07);padding:6px 14px;border-radius:999px;margin-bottom:22px}
  .dot{width:8px;height:8px;border-radius:50%;background:var(--green);box-shadow:0 0 10px var(--green);animation:pulse 1.8s infinite}
  @keyframes pulse{50%{opacity:.35}}
  h1{font-size:clamp(2.6rem,6.5vw,4.8rem);line-height:1.05;font-weight:700;letter-spacing:-1px}
  h1 .grad{background:linear-gradient(100deg,var(--cyan) 10%,var(--violet) 55%,var(--pink));-webkit-background-clip:text;background-clip:text;color:transparent}
  .role{font-family:"JetBrains Mono",monospace;font-size:clamp(1rem,2.2vw,1.25rem);color:var(--muted);margin:18px 0 26px;min-height:1.6em}
  .role b{color:var(--text);font-weight:400}
  .caret{display:inline-block;width:10px;background:var(--cyan);margin-left:3px;animation:blink 1s steps(1) infinite}
  @keyframes blink{50%{opacity:0}}
  .hero p.lead{color:var(--muted);font-size:1.08rem;max-width:580px}
  .btns{display:flex;flex-wrap:wrap;gap:14px;margin-top:34px}
  .btn{display:inline-flex;align-items:center;gap:10px;padding:13px 24px;border-radius:12px;font-weight:600;transition:transform .25s,box-shadow .25s,background .25s}
  .btn.primary{background:linear-gradient(100deg,var(--cyan),var(--violet));color:#050712;box-shadow:0 10px 30px -8px rgba(62,230,255,.55)}
  .btn.primary:hover{transform:translateY(-3px);box-shadow:0 16px 40px -8px rgba(139,92,246,.7)}
  .btn.ghost{border:1px solid var(--line);background:rgba(255,255,255,.03)}
  .btn.ghost:hover{border-color:var(--cyan);transform:translateY(-3px)}
  .scroll-hint{position:absolute;bottom:28px;left:50%;transform:translateX(-50%);font-family:"JetBrains Mono",monospace;font-size:.75rem;color:var(--muted);letter-spacing:2px}

  /* sections */
  section{padding:110px 0}
  .eyebrow{font-family:"JetBrains Mono",monospace;color:var(--cyan);font-size:.85rem;letter-spacing:1px}
  h2{font-size:clamp(1.9rem,4vw,2.8rem);margin:8px 0 14px;letter-spacing:-.5px}
  .sub{color:var(--muted);max-width:620px;margin-bottom:46px}

  .card{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:28px;backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);transform-style:preserve-3d;transition:border-color .3s, box-shadow .3s;will-change:transform}
  .card:hover{border-color:rgba(62,230,255,.45);box-shadow:0 25px 60px -25px rgba(62,230,255,.35)}
  .tilt{transform:perspective(900px) rotateX(0) rotateY(0)}
  .lift{transform:translateZ(40px)}

  /* about */
  .about-grid{display:grid;grid-template-columns:1.3fr 1fr;gap:28px}
  .about-grid p{color:var(--muted);margin-bottom:14px}
  .about-grid p strong{color:var(--text)}
  .stats{display:grid;grid-template-columns:1fr 1fr;gap:16px}
  .stat{text-align:center;padding:24px 12px}
  .stat .num{font-size:2.4rem;font-weight:700;background:linear-gradient(120deg,var(--cyan),var(--violet));-webkit-background-clip:text;background-clip:text;color:transparent}
  .stat .lbl{color:var(--muted);font-size:.88rem}

  /* skills */
  .skills{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
  .skill{padding:26px 22px}
  .skill .ico{width:48px;height:48px;border-radius:14px;display:grid;place-items:center;font-size:1.5rem;margin-bottom:16px;background:linear-gradient(140deg,rgba(62,230,255,.18),rgba(139,92,246,.18));border:1px solid var(--line)}
  .skill h3{font-size:1.12rem;margin-bottom:4px}
  .skill .yrs{font-family:"JetBrains Mono",monospace;font-size:.78rem;color:var(--cyan)}
  .skill p{color:var(--muted);font-size:.9rem;margin-top:10px}
  .bar{height:5px;border-radius:9px;background:rgba(255,255,255,.07);margin-top:16px;overflow:hidden}
  .bar i{display:block;height:100%;width:0;border-radius:9px;background:linear-gradient(90deg,var(--cyan),var(--violet));transition:width 1.4s cubic-bezier(.2,.8,.2,1)}

  /* experience */
  .timeline{position:relative;padding-left:34px}
  .timeline::before{content:"";position:absolute;left:9px;top:6px;bottom:6px;width:2px;background:linear-gradient(var(--cyan),var(--violet),transparent)}
  .job{position:relative;margin-bottom:26px}
  .job::before{content:"";position:absolute;left:-31px;top:34px;width:14px;height:14px;border-radius:50%;background:var(--bg);border:3px solid var(--cyan);box-shadow:0 0 14px var(--cyan)}
  .job-head{display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px;margin-bottom:12px}
  .job h3{font-size:1.2rem}
  .job .meta{font-family:"JetBrains Mono",monospace;font-size:.8rem;color:var(--cyan)}
  .job ul{list-style:none;color:var(--muted)}
  .job li{padding-left:22px;position:relative;margin:8px 0}
  .job li::before{content:"▹";position:absolute;left:0;color:var(--cyan)}

  /* projects */
  .projects{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
  .proj{display:flex;flex-direction:column;padding:0;overflow:hidden}
  .proj .thumb{height:170px;position:relative;overflow:hidden;border-bottom:1px solid var(--line)}
  .proj .thumb canvas{width:100%;height:100%;display:block}
  .proj .thumb .badge{position:absolute;top:14px;left:14px;font-family:"JetBrains Mono",monospace;font-size:.72rem;padding:4px 10px;border-radius:999px;background:rgba(5,7,15,.7);border:1px solid var(--line);color:var(--green)}
  .proj .body{padding:24px;display:flex;flex-direction:column;flex:1}
  .proj h3{font-size:1.2rem;margin-bottom:8px}
  .proj p{color:var(--muted);font-size:.92rem;flex:1}
  .chips{display:flex;flex-wrap:wrap;gap:7px;margin:16px 0 18px}
  .chip{font-family:"JetBrains Mono",monospace;font-size:.72rem;padding:4px 10px;border-radius:8px;background:rgba(62,230,255,.08);border:1px solid rgba(62,230,255,.22);color:#bdf6ff}
  .links{display:flex;gap:16px;font-size:.9rem;font-weight:600}
  .links a{color:var(--cyan)}
  .links a:hover{text-decoration:underline}

  /* pipeline */
  .pipe{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;margin-top:10px}
  .stage{flex:1;min-width:120px;text-align:center;padding:18px 10px}
  .stage .s-ico{font-size:1.6rem}
  .stage .s-name{font-weight:600;margin-top:6px}
  .stage .s-tool{font-family:"JetBrains Mono",monospace;font-size:.72rem;color:var(--muted)}
  .arrow{color:var(--cyan);font-size:1.3rem;opacity:.7}

  /* contact */
  .contact{text-align:center}
  .contact .card{max-width:760px;margin:0 auto;padding:50px 30px}
  .contact .btns{justify-content:center}
  footer{text-align:center;padding:34px 0 40px;color:var(--muted);font-size:.85rem;border-top:1px solid var(--line)}

  .reveal{opacity:0;transform:translateY(40px);transition:opacity .9s ease, transform .9s ease}
  .reveal.in{opacity:1;transform:none}

  @media (max-width:960px){
    .skills{grid-template-columns:repeat(2,1fr)}
    .projects{grid-template-columns:1fr}
    .about-grid{grid-template-columns:1fr}
  }
  @media (max-width:720px){
    nav ul{display:none;position:absolute;top:64px;left:0;right:0;flex-direction:column;gap:0;background:rgba(5,7,15,.96);border-bottom:1px solid var(--line)}
    nav ul.open{display:flex}
    nav ul li a{display:block;padding:14px 6vw}
    .menu-btn{display:block}
    .skills{grid-template-columns:1fr}
    .arrow{display:none}
    section{padding:80px 0}
  }
  @media (prefers-reduced-motion:reduce){.reveal{opacity:1;transform:none}}
</style>
</head>
<body>
<canvas id="bg"></canvas>

<div class="wrap">
<nav>
  <div class="container">
    <a href="#home" class="logo">narjis<span>.devops</span></a>
    <button class="menu-btn" id="menuBtn" aria-label="Menu">☰</button>
    <ul id="menu">
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#experience">Experience</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </div>
</nav>

<header class="hero" id="home">
  <div class="container">
    <div class="hero-inner">
      <div class="tag"><span class="dot"></span> Available for DevOps roles</div>
      <h1>Hi, I'm <span class="grad">Narjis Batool Naqvi</span></h1>
      <div class="role">$ whoami → <b id="typed"></b><span class="caret">&nbsp;</span></div>
      <p class="lead">DevOps Engineer with 3 years of hands-on Linux experience. I containerize applications, automate infrastructure with code, and build CI/CD pipelines that ship to the cloud safely.</p>
      <div class="btns">
        <a href="#projects" class="btn primary">View Projects →</a>
        <a href="Narjis_Batool_Naqvi_CV.pdf" target="_blank" rel="noopener" class="btn ghost">⬇ Download CV</a>
      </div>
    </div>
  </div>
  <div class="scroll-hint">SCROLL ↓</div>
</header>

<section id="about">
  <div class="container">
    <div class="eyebrow reveal">01 // about</div>
    <h2 class="reveal">Linux at the core, automation everywhere</h2>
    <div class="about-grid">
      <div class="card tilt reveal">
        <div class="lift">
          <p>I'm a <strong>DevOps Engineer</strong> based between <strong>Dammam, Saudi Arabia</strong> and <strong>Rawalpindi, Pakistan</strong>, working with remote, cross-functional teams.</p>
          <p>My foundation is <strong>Linux system administration</strong>: users and permissions, storage (partitions, LVM, swap), systemd services, networking, SELinux and troubleshooting from logs.</p>
          <p>On top of that I build with <strong>Docker, Kubernetes, Terraform, Ansible and Jenkins</strong>, and deploy to <strong>AWS</strong> with secure, keyless setups.</p>
        </div>
      </div>
      <div class="stats">
        <div class="card stat tilt reveal"><div class="num lift" data-count="3" data-suffix="+">0</div><div class="lbl">Years of Linux</div></div>
        <div class="card stat tilt reveal"><div class="num lift" data-count="8">0</div><div class="lbl">Core DevOps tools</div></div>
        <div class="card stat tilt reveal"><div class="num lift" data-count="3">0</div><div class="lbl">Featured projects</div></div>
        <div class="card stat tilt reveal"><div class="num lift" data-count="3">0</div><div class="lbl">Languages spoken</div></div>
      </div>
    </div>
  </div>
</section>

<section id="skills">
  <div class="container">
    <div class="eyebrow reveal">02 // skills</div>
    <h2 class="reveal">The toolbox</h2>
    <p class="sub reveal">From a bare Linux server to an automated, containerized deployment.</p>
    <div class="skills">
      <div class="card skill tilt reveal"><div class="lift"><div class="ico">🐧</div><h3>Linux</h3><div class="yrs">3 years experience</div><p>Server admin, storage &amp; LVM, systemd, SELinux, shell scripting.</p><div class="bar"><i data-w="95"></i></div></div></div>
      <div class="card skill tilt reveal"><div class="lift"><div class="ico">🐳</div><h3>Docker</h3><div class="yrs">Containers</div><p>Dockerfiles, images, Compose, Nginx containers, registries.</p><div class="bar"><i data-w="85"></i></div></div></div>
      <div class="card skill tilt reveal"><div class="lift"><div class="ico">☸️</div><h3>Kubernetes</h3><div class="yrs">Orchestration</div><p>Pods, Deployments, Services, kubectl, rolling updates.</p><div class="bar"><i data-w="75"></i></div></div></div>
      <div class="card skill tilt reveal"><div class="lift"><div class="ico">🏗️</div><h3>Terraform</h3><div class="yrs">Infrastructure as Code</div><p>AWS S3, CloudFront, IAM roles and EC2 as reusable code.</p><div class="bar"><i data-w="80"></i></div></div></div>
      <div class="card skill tilt reveal"><div class="lift"><div class="ico">⚙️</div><h3>Ansible</h3><div class="yrs">Configuration</div><p>Playbooks, inventories and repeatable server setup.</p><div class="bar"><i data-w="75"></i></div></div></div>
      <div class="card skill tilt reveal"><div class="lift"><div class="ico">🔁</div><h3>CI/CD</h3><div class="yrs">Pipelines</div><p>Build, test and deploy on every push with automated checks.</p><div class="bar"><i data-w="80"></i></div></div></div>
      <div class="card skill tilt reveal"><div class="lift"><div class="ico">🤖</div><h3>Jenkins</h3><div class="yrs">Automation server</div><p>Pipeline jobs, Jenkinsfiles, build triggers and agents.</p><div class="bar"><i data-w="75"></i></div></div></div>
      <div class="card skill tilt reveal"><div class="lift"><div class="ico">☁️</div><h3>AWS &amp; Git</h3><div class="yrs">Cloud &amp; versioning</div><p>EC2, S3, IAM, VPC, CloudWatch, CloudFront; Git workflows.</p><div class="bar"><i data-w="80"></i></div></div></div>
    </div>

    <div class="card reveal" style="margin-top:28px">
      <div class="eyebrow" style="margin-bottom:6px">how I ship</div>
      <div class="pipe">
        <div class="stage"><div class="s-ico">💻</div><div class="s-name">Code</div><div class="s-tool">Git</div></div>
        <div class="arrow">→</div>
        <div class="stage"><div class="s-ico">🤖</div><div class="s-name">Build</div><div class="s-tool">Jenkins</div></div>
        <div class="arrow">→</div>
        <div class="stage"><div class="s-ico">🐳</div><div class="s-name">Package</div><div class="s-tool">Docker</div></div>
        <div class="arrow">→</div>
        <div class="stage"><div class="s-ico">🏗️</div><div class="s-name">Provision</div><div class="s-tool">Terraform</div></div>
        <div class="arrow">→</div>
        <div class="stage"><div class="s-ico">☸️</div><div class="s-name">Run</div><div class="s-tool">Kubernetes</div></div>
      </div>
    </div>
  </div>
</section>

<section id="experience">
  <div class="container">
    <div class="eyebrow reveal">03 // experience</div>
    <h2 class="reveal">Where I've worked</h2>
    <p class="sub reveal">Hands-on work on real servers, remote teams and cloud deployments.</p>
    <div class="timeline">
      <div class="job reveal">
        <div class="card tilt"><div class="lift">
          <div class="job-head"><h3>DevOps Engineer</h3><span class="meta">Remote · Freelance &amp; Projects</span></div>
          <ul>
            <li>Built and deployed applications on AWS with Terraform: private S3, CloudFront with Origin Access Control, and keyless IAM roles.</li>
            <li>Containerized web apps with Docker and Nginx, and set up CI/CD pipelines with Jenkins for automated build and deploy.</li>
            <li>Managed configuration with Ansible playbooks and ran workloads on Kubernetes.</li>
          </ul>
        </div></div>
      </div>
      <div class="job reveal">
        <div class="card tilt"><div class="lift">
          <div class="job-head"><h3>Linux Administration &amp; DevOps</h3><span class="meta">Remote Stations · Islamabad, Pakistan</span></div>
          <ul>
            <li>Administered Linux servers: user and permission management, package installation, systemd services, cron jobs and SSH remote access.</li>
            <li>Wrote shell scripts to automate backups, log rotation and service health checks, reducing manual work.</li>
            <li>Analyzed system logs and metrics to diagnose and fix server issues, and documented fixes for the team.</li>
            <li>Worked with Git (branching, pull/merge requests, conflict resolution) in an Agile team.</li>
          </ul>
        </div></div>
      </div>
    </div>
  </div>
</section>

<section id="projects">
  <div class="container">
    <div class="eyebrow reveal">04 // projects</div>
    <h2 class="reveal">Things I've built</h2>
    <p class="sub reveal">Real deployments, live on the internet.</p>
    <div class="projects">
      <div class="card proj tilt reveal">
        <div class="thumb"><canvas data-shape="moon"></canvas><span class="badge">● LIVE</span></div>
        <div class="body">
          <h3>Hilal Ramadan App</h3>
          <p>A bilingual (English / Arabic) Ramadan companion with prayer and iftar times. Deployed to AWS with Terraform: private S3 bucket behind CloudFront (OAC), an IAM role instead of access keys, and HTTPS by default.</p>
          <div class="chips"><span class="chip">Terraform</span><span class="chip">AWS S3</span><span class="chip">CloudFront</span><span class="chip">IAM</span><span class="chip">EC2</span></div>
          <div class="links"><a href="https://d1ety1w4uoegdv.cloudfront.net" target="_blank" rel="noopener">Live demo ↗</a><a href="https://github.com/narjis269/hilal-ramadan" target="_blank" rel="noopener">GitHub ↗</a></div>
        </div>
      </div>
      <div class="card proj tilt reveal">
        <div class="thumb"><canvas data-shape="net"></canvas><span class="badge">● LIVE</span></div>
        <div class="body">
          <h3>XZORA by CloudBand</h3>
          <p>An AI agent for engineering teams that watches logs for errors, investigates the cause against the code, and prepares a fix on a branch. Integrates with log sources such as CloudWatch and Kubernetes, Git hosts, ticketing tools and chat notifications.</p>
          <div class="chips"><span class="chip">Kubernetes</span><span class="chip">CloudWatch</span><span class="chip">GitHub</span><span class="chip">CI/CD</span></div>
          <div class="links"><a href="https://xzora.ai/#integrations" target="_blank" rel="noopener">Integrations ↗</a><a href="https://xzora.ai" target="_blank" rel="noopener">Website ↗</a></div>
        </div>
      </div>
      <div class="card proj tilt reveal">
        <div class="thumb"><canvas data-shape="stack"></canvas><span class="badge">● DEPLOYED</span></div>
        <div class="body">
          <h3>LAMP Stack on AWS Lightsail</h3>
          <p>Built a production web server on Ubuntu 24.04: Apache virtual hosts, PHP, MySQL, UFW and Lightsail firewall rules, and free HTTPS with Certbot. Solved real issues like MySQL out-of-memory kills (added swap) and a corrupted data directory.</p>
          <div class="chips"><span class="chip">Linux</span><span class="chip">Apache</span><span class="chip">MySQL</span><span class="chip">PHP</span><span class="chip">Certbot</span></div>
          <div class="links"><a href="#contact">Ask me about it →</a></div>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="contact" class="contact">
  <div class="container">
    <div class="card tilt reveal"><div class="lift">
      <div class="eyebrow">05 // contact</div>
      <h2>Let's build something reliable</h2>
      <p class="sub" style="margin:0 auto 10px">Open to DevOps roles and freelance projects, remote or in KSA and Pakistan.</p>
      <div class="btns">
        <a href="mailto:narjisinfo369@gmail.com" class="btn primary">✉ narjisinfo369@gmail.com</a>
        <a href="https://www.linkedin.com/in/narjis-n-2a098778/" target="_blank" rel="noopener" class="btn ghost">in LinkedIn</a>
        <a href="Narjis_Batool_Naqvi_CV.pdf" target="_blank" rel="noopener" class="btn ghost">⬇ CV</a>
      </div>
    </div></div>
  </div>
</section>

<footer>© <span id="yr"></span> Narjis Batool Naqvi · Built with Three.js · Served from a Docker + Nginx container</footer>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
(function(){
  document.getElementById('yr').textContent = new Date().getFullYear();
  var menu=document.getElementById('menu');
  document.getElementById('menuBtn').onclick=function(){menu.classList.toggle('open')};
  menu.querySelectorAll('a').forEach(function(a){a.onclick=function(){menu.classList.remove('open')}});

  /* typing */
  var words=["DevOps Engineer","Linux Administrator","Docker & Kubernetes","Terraform on AWS","CI/CD with Jenkins"],wi=0,ci=0,del=false,el=document.getElementById('typed');
  (function type(){
    var w=words[wi];
    el.textContent=w.slice(0,ci);
    if(!del&&ci<w.length){ci++;setTimeout(type,80)}
    else if(!del){del=true;setTimeout(type,1600)}
    else if(ci>0){ci--;setTimeout(type,40)}
    else{del=false;wi=(wi+1)%words.length;setTimeout(type,300)}
  })();

  /* reveal + bars + counters */
  var io=new IntersectionObserver(function(es){es.forEach(function(e){
    if(!e.isIntersecting) return;
    e.target.classList.add('in');
    e.target.querySelectorAll('.bar i').forEach(function(b){b.style.width=b.dataset.w+'%'});
    e.target.querySelectorAll('[data-count]').forEach(function(n){
      var t=+n.dataset.count,c=0,suf=n.dataset.suffix||'';var iv=setInterval(function(){c++;n.textContent=c+(c>=t?suf:'');if(c>=t)clearInterval(iv)},180)});
    io.unobserve(e.target);
  })},{threshold:.15});
  document.querySelectorAll('.reveal').forEach(function(r){io.observe(r)});

  /* 3D tilt on cards */
  if(matchMedia('(hover:hover)').matches){
    document.querySelectorAll('.tilt').forEach(function(c){
      c.addEventListener('mousemove',function(e){
        var r=c.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5;
        c.style.transform='perspective(900px) rotateY('+(x*12)+'deg) rotateX('+(-y*12)+'deg) translateY(-4px)';
      });
      c.addEventListener('mouseleave',function(){c.style.transform='perspective(900px) rotateX(0) rotateY(0)'});
    });
  }

  if(typeof THREE==='undefined'){document.getElementById('bg').style.background='radial-gradient(circle at 70% 30%,#1b1f4a,#05070f 60%)';return;}

  /* ===== Background 3D scene ===== */
  var canvas=document.getElementById('bg');
  var renderer;
  try{renderer=new THREE.WebGLRenderer({canvas:canvas,antialias:true,alpha:true});}catch(err){canvas.style.background='radial-gradient(circle at 70% 30%,#1b1f4a,#05070f 60%)';return;}
  renderer.setPixelRatio(Math.min(devicePixelRatio,2));
  var scene=new THREE.Scene();
  scene.fog=new THREE.FogExp2(0x05070f,0.035);
  var camera=new THREE.PerspectiveCamera(60,1,0.1,200);
  camera.position.set(0,0,14);

  scene.add(new THREE.AmbientLight(0x6070ff,0.6));
  var p1=new THREE.PointLight(0x3ee6ff,2.2,60);p1.position.set(8,6,10);scene.add(p1);
  var p2=new THREE.PointLight(0xff4fd8,1.6,60);p2.position.set(-10,-6,6);scene.add(p2);

  var core=new THREE.Group();scene.add(core);
  var ico=new THREE.Mesh(new THREE.IcosahedronGeometry(2.4,1),new THREE.MeshStandardMaterial({color:0x1a2350,metalness:.7,roughness:.25,flatShading:true,emissive:0x0b1030}));
  core.add(ico);
  var wire=new THREE.LineSegments(new THREE.EdgesGeometry(new THREE.IcosahedronGeometry(2.45,1)),new THREE.LineBasicMaterial({color:0x3ee6ff,transparent:true,opacity:.55}));
  core.add(wire);
  var ring1=new THREE.Mesh(new THREE.TorusGeometry(4.2,0.03,8,160),new THREE.MeshBasicMaterial({color:0x8b5cf6}));ring1.rotation.x=Math.PI/2.4;core.add(ring1);
  var ring2=new THREE.Mesh(new THREE.TorusGeometry(5.2,0.02,8,160),new THREE.MeshBasicMaterial({color:0x3ee6ff,transparent:true,opacity:.6}));ring2.rotation.x=Math.PI/1.8;ring2.rotation.y=.5;core.add(ring2);

  /* orbiting tool nodes with labels */
  function labelTex(txt,col){
    var c=document.createElement('canvas');c.width=256;c.height=64;var g=c.getContext('2d');
    g.font='600 30px "Space Grotesk", sans-serif';g.textAlign='center';g.textBaseline='middle';
    g.shadowColor=col;g.shadowBlur=12;g.fillStyle='#e8ecf8';g.fillText(txt,128,32);
    var t=new THREE.CanvasTexture(c);return t;
  }
  var tools=[["Linux",0x4ade80],["Docker",0x3ee6ff],["Kubernetes",0x8b5cf6],["Terraform",0xa78bfa],["Ansible",0xff4fd8],["Jenkins",0xfbbf24],["CI/CD",0x3ee6ff],["AWS",0xfb923c]];
  var nodes=[];
  tools.forEach(function(t,i){
    var g=new THREE.Group();
    var m=new THREE.Mesh(new THREE.SphereGeometry(.28,24,24),new THREE.MeshStandardMaterial({color:t[1],emissive:t[1],emissiveIntensity:.8,metalness:.3,roughness:.3}));
    g.add(m);
    var halo=new THREE.Mesh(new THREE.SphereGeometry(.5,16,16),new THREE.MeshBasicMaterial({color:t[1],transparent:true,opacity:.12}));g.add(halo);
    var sp=new THREE.Sprite(new THREE.SpriteMaterial({map:labelTex(t[0],'#'+t[1].toString(16).padStart(6,'0')),transparent:true,depthWrite:false}));
    sp.scale.set(2.2,.55,1);sp.position.y=.75;g.add(sp);
    scene.add(g);
    nodes.push({g:g,r:4.6+(i%3)*.9,a:i/tools.length*Math.PI*2,s:.12+(i%4)*.03,tilt:(i%2?.35:-.3)});
  });
  var linkGeo=new THREE.BufferGeometry();
  var linkPos=new Float32Array(tools.length*6);
  linkGeo.setAttribute('position',new THREE.BufferAttribute(linkPos,3));
  var links=new THREE.LineSegments(linkGeo,new THREE.LineBasicMaterial({color:0x3ee6ff,transparent:true,opacity:.18}));
  scene.add(links);

  /* starfield */
  var N=1600,sg=new THREE.BufferGeometry(),sp=new Float32Array(N*3);
  for(var i=0;i<N;i++){sp[i*3]=(Math.random()-.5)*120;sp[i*3+1]=(Math.random()-.5)*120;sp[i*3+2]=-Math.random()*90+20;}
  sg.setAttribute('position',new THREE.BufferAttribute(sp,3));
  var stars=new THREE.Points(sg,new THREE.PointsMaterial({color:0x9fb4ff,size:.09,transparent:true,opacity:.8}));
  scene.add(stars);

  /* grid floor */
  var grid=new THREE.GridHelper(120,80,0x3ee6ff,0x1a2350);grid.position.y=-7;grid.material.transparent=true;grid.material.opacity=.25;scene.add(grid);

  var mx=0,my=0,scrollY=0;
  addEventListener('mousemove',function(e){mx=e.clientX/innerWidth-.5;my=e.clientY/innerHeight-.5});
  addEventListener('scroll',function(){scrollY=window.scrollY});
  function resize(){
    renderer.setSize(innerWidth,innerHeight,false);
    camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();
    core.position.x=innerWidth>960?4.2:0;
    core.position.y=innerWidth>960?0:-1.5;
  }
  addEventListener('resize',resize);resize();

  var clock=new THREE.Clock();
  (function loop(){
    var t=clock.getElapsedTime();
    var sp=scrollY/innerHeight;
    core.rotation.y=t*.25+sp*1.2;core.rotation.x=Math.sin(t*.3)*.2+sp*.4;
    ring1.rotation.z=t*.4;ring2.rotation.z=-t*.3;
    ico.scale.setScalar(1+Math.sin(t*1.6)*.03);
    nodes.forEach(function(n,i){
      var a=n.a+t*n.s;
      n.g.position.set(core.position.x+Math.cos(a)*n.r,core.position.y+Math.sin(a)*n.r*n.tilt+Math.sin(t+i)*.3,Math.sin(a)*n.r*.8);
      linkPos[i*6]=core.position.x;linkPos[i*6+1]=core.position.y;linkPos[i*6+2]=0;
      linkPos[i*6+3]=n.g.position.x;linkPos[i*6+4]=n.g.position.y;linkPos[i*6+5]=n.g.position.z;
    });
    linkGeo.attributes.position.needsUpdate=true;
    stars.rotation.y=t*.01;stars.position.z=sp*6;
    grid.position.z=(t*2)%1.5;
    camera.position.x+=(mx*3-camera.position.x)*.04;
    camera.position.y+=(-my*2-sp*1.5-camera.position.y)*.04;
    camera.lookAt(core.position.x*.5,core.position.y*.5-sp*.5,0);
    renderer.render(scene,camera);
    requestAnimationFrame(loop);
  })();

  /* ===== Small 3D scenes in project cards ===== */
  document.querySelectorAll('.thumb canvas').forEach(function(cv){
    var r=new THREE.WebGLRenderer({canvas:cv,antialias:true,alpha:true});r.setPixelRatio(Math.min(devicePixelRatio,2));
    var s=new THREE.Scene(),c=new THREE.PerspectiveCamera(45,2,.1,50);c.position.set(0,0,7);
    s.add(new THREE.AmbientLight(0x8090ff,.7));var l=new THREE.PointLight(0x3ee6ff,2,30);l.position.set(4,4,6);s.add(l);
    var l2=new THREE.PointLight(0xff4fd8,1.2,30);l2.position.set(-5,-3,4);s.add(l2);
    var g=new THREE.Group();s.add(g);var shape=cv.dataset.shape;
    if(shape==='moon'){
      var moon=new THREE.Mesh(new THREE.SphereGeometry(1.5,48,48),new THREE.MeshStandardMaterial({color:0xf5e6b8,roughness:.9,emissive:0x2a2410}));
      var shade=new THREE.Mesh(new THREE.SphereGeometry(1.52,48,48),new THREE.MeshBasicMaterial({color:0x0a0f1f}));shade.position.set(.8,.35,.6);
      g.add(moon);g.add(shade);
      for(var k=0;k<40;k++){var st=new THREE.Mesh(new THREE.SphereGeometry(.03,6,6),new THREE.MeshBasicMaterial({color:0xffffff}));st.position.set((Math.random()-.5)*12,(Math.random()-.5)*5,-2);g.add(st);}
    }else if(shape==='net'){
      var pts=[];for(var k=0;k<14;k++){var v=new THREE.Vector3((Math.random()-.5)*4,(Math.random()-.5)*2.6,(Math.random()-.5)*3);pts.push(v);
        var m=new THREE.Mesh(new THREE.SphereGeometry(.12,16,16),new THREE.MeshStandardMaterial({color:k%2?0x3ee6ff:0x8b5cf6,emissive:k%2?0x3ee6ff:0x8b5cf6,emissiveIntensity:.7}));m.position.copy(v);g.add(m);}
      var lp=[];pts.forEach(function(a,i){pts.forEach(function(b,j){if(j>i&&a.distanceTo(b)<1.9){lp.push(a.x,a.y,a.z,b.x,b.y,b.z)}})});
      var lg=new THREE.BufferGeometry();lg.setAttribute('position',new THREE.Float32BufferAttribute(lp,3));
      g.add(new THREE.LineSegments(lg,new THREE.LineBasicMaterial({color:0x3ee6ff,transparent:true,opacity:.45})));
    }else{
      var cols=[0x3ee6ff,0x8b5cf6,0xff4fd8,0x4ade80];
      cols.forEach(function(col,k){var b=new THREE.Mesh(new THREE.BoxGeometry(2.6,.36,1.6),new THREE.MeshStandardMaterial({color:0x141c3a,metalness:.6,roughness:.3}));b.position.y=1.05-k*.7;g.add(b);
        var e=new THREE.LineSegments(new THREE.EdgesGeometry(b.geometry),new THREE.LineBasicMaterial({color:col}));e.position.copy(b.position);g.add(e);
        var led=new THREE.Mesh(new THREE.SphereGeometry(.06,8,8),new THREE.MeshBasicMaterial({color:col}));led.position.set(1.05,b.position.y,.81);g.add(led);});
    }
    var hover=0;cv.parentNode.parentNode.addEventListener('mouseenter',function(){hover=1});cv.parentNode.parentNode.addEventListener('mouseleave',function(){hover=0});
    var sp=0;
    function size(){var w=cv.clientWidth,h=cv.clientHeight;if(!w)return;r.setSize(w,h,false);c.aspect=w/h;c.updateProjectionMatrix();}
    addEventListener('resize',size);size();
    (function lp(){sp+=(hover?.03:.008);g.rotation.y=sp;g.rotation.x=Math.sin(sp*.7)*.15;r.render(s,c);requestAnimationFrame(lp)})();
  });
})();
</script>
</body>
</html>
