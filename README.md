<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Suriyadharshini P | AI & Full Stack Developer</title>

<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --bg:#080914;
  --card:#13162a;
  --purple:#a78bfa;
  --cyan:#67e8f9;
  --white:#f5f3ff;
  --muted:#a4a9bf;
}
*{margin:0;padding:0;box-sizing:border-box;scroll-behavior:smooth}
body{background:var(--bg);color:var(--white);font-family:'DM Sans',sans-serif;overflow-x:hidden}
a{text-decoration:none;color:inherit}
#particles{position:fixed;inset:0;width:100%;height:100%;z-index:-2;pointer-events:none}
body:before{content:"";position:fixed;width:400px;height:400px;background:#713cff;filter:blur(160px);opacity:.16;top:5%;left:-150px;z-index:-1;pointer-events:none}
body:after{content:"";position:fixed;width:400px;height:400px;background:#00d9ff;filter:blur(170px);opacity:.10;right:-150px;bottom:0;z-index:-1;pointer-events:none}

nav{
 position:fixed;top:15px;left:50%;transform:translateX(-50%);
 width:90%;max-width:1200px;padding:16px 25px;
 display:flex;justify-content:space-between;align-items:center;
 background:#111326d9;backdrop-filter:blur(20px);
 border:1px solid #ffffff20;border-radius:15px;z-index:100
}
.logo{font:700 23px 'Space Grotesk';background:linear-gradient(90deg,var(--purple),var(--cyan));color:transparent;background-clip:text}
nav ul{display:flex;gap:22px;list-style:none}
nav ul a{font-size:12px;color:var(--muted);transition:.3s}
nav ul a:hover{color:var(--cyan)}
.menu{display:none;background:none;color:white;border:0;font-size:25px}
section{padding:105px 9%;max-width:1450px;margin:auto}
.hero{min-height:100vh;display:flex;align-items:center;justify-content:space-between;gap:40px;padding-top:140px}
.hero-content{max-width:680px}
.eyebrow{display:inline-block;padding:9px 15px;border:1px solid #a78bfa66;border-radius:30px;color:var(--purple);font-size:12px;margin-bottom:25px;background:#a78bfa12}
.hero h1{font:700 clamp(42px,6vw,75px)/1.12 'Space Grotesk';letter-spacing:-2px}
.gradient{background:linear-gradient(90deg,#c4b5fd,#818cf8,#67e8f9);background-size:200%;color:transparent;background-clip:text;animation:gradient 4s linear infinite}
@keyframes gradient{to{background-position:200%}}
.typing{color:var(--cyan);font:500 24px 'Space Grotesk';margin:22px 0;min-height:35px}
.hero p{color:var(--muted);line-height:1.9;font-size:15px}
.buttons{display:flex;gap:14px;flex-wrap:wrap;margin-top:28px}
.btn{padding:13px 21px;border-radius:9px;font-weight:700;font-size:13px;display:inline-block;transition:.3s}
.primary{background:linear-gradient(110deg,#c4b5fd,#67e8f9);color:#080914}
.outline{border:1px solid var(--purple);color:white}
.btn:hover{transform:translateY(-5px);box-shadow:0 10px 25px #8b5cf644}
.hero-visual{width:300px;height:300px;flex-shrink:0;border-radius:50%;display:grid;place-items:center;position:relative;background:radial-gradient(circle,#39245e,#131326);border:1px solid #a78bfa88;box-shadow:0 0 70px #8b5cf633;animation:float 4s ease-in-out infinite}
.hero-visual span{font-size:95px}
.orbit{position:absolute;inset:-25px;border:1px dashed #a78bfa88;border-radius:50%;animation:rotate 15s linear infinite}
.orbit:after{content:"";position:absolute;top:25px;left:45px;width:15px;height:15px;background:var(--cyan);border-radius:50%;box-shadow:0 0 20px var(--cyan)}
@keyframes rotate{to{transform:rotate(360deg)}}
@keyframes float{50%{transform:translateY(-15px)}}

.heading{text-align:center;margin-bottom:45px}
.heading small{color:var(--cyan);letter-spacing:3px;font-size:11px}
.heading h2{font:700 clamp(30px,4vw,43px) 'Space Grotesk';margin-top:12px}
.heading h2 span{color:var(--purple)}
.about-box{max-width:850px;margin:auto;padding:35px;text-align:center;background:var(--card);border:1px solid #ffffff18;border-radius:17px;color:var(--muted);line-height:2}
.about-box strong{color:var(--purple)}
.stats,.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:20px;margin-top:30px}
.stat,.card{background:linear-gradient(140deg,#171a31,#101222);border:1px solid #ffffff19;border-radius:15px;padding:25px;transition:.35s}
.stat{text-align:center}
.stat h3{font:700 32px 'Space Grotesk';color:var(--cyan)}
.stat p{color:var(--muted);font-size:12px;margin-top:8px}
.card:hover,.stat:hover{transform:translateY(-8px);border-color:#a78bfa99;box-shadow:0 15px 40px #8b5cf622}
.card-icon{font-size:32px;margin-bottom:16px}
.card h3{font:600 19px 'Space Grotesk';margin-bottom:12px;color:var(--purple)}
.card p{font-size:13px;color:var(--muted);line-height:1.8}
.tags{display:flex;gap:8px;flex-wrap:wrap;margin-top:17px}
.tags span{background:#a78bfa18;border:1px solid #a78bfa35;color:#c4b5fd;padding:6px 11px;border-radius:20px;font-size:11px}
.card-link{display:inline-block;margin-top:20px;color:var(--cyan);font-size:13px}
.card-link:hover{color:var(--purple)}
.project-card{display:flex;flex-direction:column;min-height:290px}
.project-card .card-link{margin-top:auto;padding-top:20px}
.date{color:var(--cyan)!important;font-size:11px!important;margin-bottom:10px}
.cert-list{max-width:900px;margin:auto;display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:12px}
.cert{background:#15182d;border:1px solid #ffffff17;border-radius:10px;padding:15px;color:var(--muted);font-size:13px}
.cert strong{color:var(--purple)}
.achievement{max-width:800px;margin:auto;text-align:center;padding:40px;background:linear-gradient(120deg,#241b47,#102d3d);border:1px solid #a78bfa66;border-radius:20px}
.achievement h2{font:700 clamp(45px,8vw,70px) 'Space Grotesk';color:var(--cyan)}
.achievement p{color:var(--muted);margin-top:12px;line-height:1.8}
.contact-box{max-width:750px;margin:auto;text-align:center;padding:40px 20px;background:linear-gradient(130deg,#19162e,#10232e);border:1px solid #a78bfa66;border-radius:20px}
.contact-box p{color:var(--muted);margin:18px 0 25px;line-height:1.8}
.socials{display:flex;justify-content:center;gap:12px;flex-wrap:wrap}
.socials a{border:1px solid #ffffff30;border-radius:8px;padding:10px 18px;font-size:13px}
.socials a:hover{border-color:var(--cyan);color:var(--cyan)}
footer{text-align:center;padding:25px;border-top:1px solid #ffffff15;color:#858ba0;font-size:12px}
.reveal{opacity:0;transform:translateY(35px);transition:.8s}
.reveal.show{opacity:1;transform:translateY(0)}

@media(max-width:850px){
 .hero{flex-direction:column-reverse;text-align:center;justify-content:center}
 .hero-visual{width:220px;height:220px}
 .hero-visual span{font-size:70px}
 .hero p{margin:auto}
 .buttons{justify-content:center}
}
@media(max-width:650px){
 nav{width:94%;padding:13px 17px}
 .menu{display:block}
 nav ul{display:none;position:absolute;top:60px;left:0;right:0;background:#15172b;padding:20px;border-radius:12px;flex-direction:column;text-align:center;gap:20px}
 nav ul.open{display:flex}
 section{padding:85px 6%}
 .about-box{padding:23px}
}
@media(prefers-reduced-motion:reduce){
 *,*::before,*::after{animation:none!important;transition:none!important;scroll-behavior:auto!important}
 .reveal{opacity:1;transform:none}
}
</style>
</head>

<body>
<canvas id="particles"></canvas>

<nav>
 <a class="logo" href="#home">Surii.dev ✦</a>
 <button class="menu" id="menuBtn" aria-label="Open navigation">☰</button>
 <ul id="navLinks">
  <li><a href="#home">Home</a></li>
  <li><a href="#about">About</a></li>
  <li><a href="#skills">Skills</a></li>
  <li><a href="#projects">Projects</a></li>
  <li><a href="#experience">Experience</a></li>
  <li><a href="#certifications">Certifications</a></li>
  <li><a href="#contact">Contact</a></li>
 </ul>
</nav>

<!-- HOME -->
<section class="hero" id="home">
 <div class="hero-content">
  <div class="eyebrow">✦ AI & DATA SCIENCE STUDENT</div>
  <h1>Hi, I'm<br><span class="gradient">Suriyadharshini.</span></h1>
  <div class="typing"><span id="typingText"></span><span> |</span></div>
  <p>
   B.Tech Artificial Intelligence and Data Science student at
   KIT, passionate about software development, artificial
   intelligence and solving real-world problems through technology.
  </p>
  <div class="buttons">
   <a href="#projects" class="btn primary">Explore My Work ↗</a>
   <a href="#contact" class="btn outline">Let's Connect</a>
   <a href="resume.pdf" download class="btn outline">⬇ Download Resume</a>
  </div>
 </div>
 <div class="hero-visual"><div class="orbit"></div><span>👩🏻‍💻</span></div>
</section>

<!-- ABOUT -->
<section id="about" class="reveal">
 <div class="heading"><small>GET TO KNOW ME</small><h2>About <span>Me</span></h2></div>
 <div class="about-box">
  I'm <strong>Suriyadharshini P</strong>, a B.Tech Artificial
  Intelligence and Data Science student at Kalaignarkarunanidhi
  Institute of Technology, Coimbatore.
  <br><br>
  I am interested in Full Stack Development, Python Programming,
  Machine Learning and Deep Learning. I enjoy building applications,
  learning emerging technologies and improving my problem-solving
  skills through consistent coding practice.
 </div>
 <div class="stats">
  <div class="stat"><h3>8.88</h3><p>Current CGPA / 10</p></div>
  <div class="stat"><h3>500+</h3><p>CodeChef Streak Days</p></div>
  <div class="stat"><h3>3</h3><p>Featured Projects</p></div>
  <div class="stat"><h3>2028</h3><p>Expected Graduation</p></div>
 </div>
</section>

<!-- EDUCATION -->
<section class="reveal">
 <div class="heading"><small>MY ACADEMIC JOURNEY</small><h2><span>Education</span></h2></div>
 <div class="grid">
  <div class="card">
   <div class="card-icon">🎓</div>
   <h3>KIT – Kalaignarkarunanidhi Institute of Technology</h3>
   <p>B.Tech – Artificial Intelligence and Data Science</p>
   <div class="tags"><span>2024 – 2028</span><span>Coimbatore</span><span>CGPA 8.88</span></div>
  </div>
 </div>
</section>

<!-- SKILLS -->
<section id="skills" class="reveal">
 <div class="heading"><small>MY TECH TOOLKIT</small><h2>Technical <span>Skills</span></h2></div>
 <div class="grid">
  <div class="card">
   <div class="card-icon">💻</div><h3>Programming</h3>
   <p>Programming languages and fundamentals.</p>
   <div class="tags"><span>Python</span><span>Java</span><span>C</span><span>C++</span></div>
  </div>
  <div class="card">
   <div class="card-icon">🎨</div><h3>Web Development</h3>
   <p>Frontend development and interactive web applications.</p>
   <div class="tags"><span>HTML</span><span>CSS</span><span>JavaScript</span><span>React.js</span></div>
  </div>
  <div class="card">
   <div class="card-icon">⚙️</div><h3>Backend</h3>
   <p>Server-side development and application integration.</p>
   <div class="tags"><span>Node.js</span></div>
  </div>
  <div class="card">
   <div class="card-icon">🗄️</div><h3>Database</h3>
   <p>Database management and cloud database services.</p>
   <div class="tags"><span>MySQL</span><span>Firebase</span></div>
  </div>
  <div class="card">
   <div class="card-icon">🤖</div><h3>AI & Machine Learning</h3>
   <p>Artificial intelligence concepts and model development.</p>
   <div class="tags"><span>Machine Learning</span><span>Deep Learning</span></div>
  </div>
  <div class="card">
   <div class="card-icon">🛠️</div><h3>Developer Tools</h3>
   <p>Tools used for development and version control.</p>
   <div class="tags"><span>VS Code</span><span>GitHub</span></div>
  </div>
 </div>
</section>

<!-- PROJECTS -->
<section id="projects" class="reveal">
 <div class="heading"><small>WHAT I'VE BUILT</small><h2>Featured <span>Projects</span></h2></div>
 <div class="grid">

  <div class="card project-card">
   <div class="card-icon">💼</div>
   <h3>Job Search and Application Management System</h3>
   <p>
    Developed a full-stack job search and application management
    system for browsing job listings and tracking applications.
    Implemented user authentication, profile management and
    role-based access for job seekers and recruiters.
   </p>
   <div class="tags"><span>MERN Stack</span><span>REST APIs</span></div>
   <a class="card-link" href="https://github.com/Suriyadharshini29" target="_blank">View GitHub ↗</a>
  </div>

  <div class="card project-card">
   <div class="card-icon">📚</div>
   <h3>Personalized Study Material Generator</h3>
   <p>
    Developed a platform that generates customized study materials
    based on user-selected subjects and learning goals.
    Created a recommendation engine to suggest relevant notes,
    quizzes and learning resources.
   </p>
   <div class="tags"><span>AI</span><span>Gemini API</span><span>PDF</span></div>
   <a class="card-link" href="https://github.com/Suriyadharshini29/Study-Material-Generator" target="_blank">View GitHub ↗</a>
  </div>

  <div class="card project-card">
   <div class="card-icon">🧠</div>
   <h3>AI Wound Analysis System</h3>
   <p>
    Developed an AI-powered wound analysis system to classify
    wound types from uploaded medical images. Integrated deep
    learning models for image processing and automated
    wound identification, with a web interface for predictions.
   </p>
   <div class="tags"><span>AI</span><span>Deep Learning</span><span>Image Processing</span></div>
   <a class="card-link" href="https://github.com/Suriyadharshini29" target="_blank">View GitHub ↗</a>
  </div>

 </div>
</section>

<!-- INTERNSHIPS -->
<section id="experience" class="reveal">
 <div class="heading"><small>MY PROFESSIONAL JOURNEY</small><h2>Internship <span>Experience</span></h2></div>
 <div class="grid">

  <div class="card">
   <div class="card-icon">🌐</div>
   <p class="date">COIMBATORE · OFFLINE</p>
   <h3>LearnLogicify Technologies</h3>
   <p><strong>MERN Stack Intern</strong></p>
   <p>Developed responsive MERN stack application features,
   built RESTful APIs, integrated frontend components with
   backend services and managed MongoDB data.</p>
   <div class="tags"><span>MongoDB</span><span>Express</span><span>React</span><span>Node.js</span></div>
  </div>

  <div class="card">
   <div class="card-icon">🐍</div>
   <p class="date">1-MONTH VIRTUAL INTERNSHIP</p>
   <h3>Oasis Infobyte</h3>
   <p><strong>Python Programming Intern</strong></p>
   <p>Worked on application development, REST API design,
   database integration, testing and debugging.</p>
   <div class="tags"><span>Python</span><span>APIs</span><span>Testing</span></div>
  </div>

  <div class="card">
   <div class="card-icon">🚀</div>
   <p class="date">BANGALORE · 4-WEEK ONLINE</p>
   <h3>Webstack Academy (WSA)</h3>
   <p><strong>MERN Stack Development Intern</strong></p>
   <p>Developed full-stack application features, integrated
   REST APIs and responsive frontend components, and
   performed debugging and testing.</p>
   <div class="tags"><span>MERN</span><span>REST APIs</span><span>MongoDB</span></div>
  </div>

 </div>
</section>

<!-- ACHIEVEMENTS -->
<section class="reveal">
 <div class="heading"><small>MILESTONES & SUCCESS</small><h2>My <span>Achievements</span></h2></div>
 <div class="achievement">
  <h2>500+ DAYS 🔥</h2>
  <h3>CodeChef Continuous Coding Streak</h3>
  <p>Maintained a 500-day continuous coding streak,
  achieved Division 3 and demonstrated consistency
  and commitment to problem-solving.</p>
 </div>
 <div class="grid">
  <div class="card"><div class="card-icon">🏆</div><h3>Second Prize</h3><p>Annual Day Competition conducted by KIT.</p></div>
  <div class="card"><div class="card-icon">💡</div><h3>24-Hour Hackathon</h3><p>Participated in an offline hackathon and built a functional solution under time constraints.</p></div>
  <div class="card"><div class="card-icon">🌟</div><h3>Salesforce Trailblazer</h3><p>Achieved Innovator rank with 39 badges and 13,125 Trailhead points.</p></div>
 </div>
</section>

<!-- CERTIFICATIONS -->
<section id="certifications" class="reveal">
 <div class="heading"><small>CONTINUOUS LEARNING</small><h2>Certifications & <span>Courses</span></h2></div>
 <div class="cert-list">
  <div class="cert"><strong>Google</strong> – Foundations of Cybersecurity</div>
  <div class="cert"><strong>Cisco</strong> – Introduction to Cybersecurity</div>
  <div class="cert"><strong>Cisco</strong> – Operating System Fundamentals</div>
  <div class="cert"><strong>Cisco</strong> – Python Essentials 1 & 2</div>
  <div class="cert"><strong>AWS</strong> – AWS Certified Solutions Architect</div>
  <div class="cert"><strong>Infosys Springboard</strong> – Java Programming Fundamentals</div>
  <div class="cert"><strong>Infosys Springboard</strong> – Java 11 Beyond Basics</div>
  <div class="cert"><strong>Infosys Springboard</strong> – Natural Language Processing Fundamentals</div>
  <div class="cert"><strong>Microsoft</strong> – Work Smarter with Microsoft Word</div>
  <div class="cert"><strong>TATA Forage</strong> – Cybersecurity Analyst Job Simulation</div>
  <div class="cert"><strong>JPMorgan Chase Forage</strong> – Quantitative Research Job Simulation</div>
  <div class="cert"><strong>Coursera</strong> – Artificial Intelligence Essentials</div>
  <div class="cert"><strong>Coursera</strong> – Introduction to Cyber Attacks</div>
  <div class="cert"><strong>Coursera</strong> – HTML, CSS and JavaScript</div>
  <div class="cert"><strong>HCL / GUVI</strong> – Google AI Studio and ChatGPT for Everyone</div>
  <div class="cert"><strong>GUVI</strong> – Data Engineering and Big Data</div>
 </div>
</section>

<!-- CONTACT -->
<section id="contact" class="reveal">
 <div class="heading"><small>LET'S CONNECT</small><h2>Get In <span>Touch</span></h2></div>
 <div class="contact-box">
  <h2>Let's create something amazing! ✨</h2>
  <p>Open to learning, collaboration and exciting opportunities
  in software development and AI.</p>
  <div class="buttons" style="justify-content:center">
   <a class="btn primary" href="mailto:suriyadharshini29@gmail.com">Send Me an Email ↗</a>
   <a class="btn outline" href="resume.pdf" download>Download Resume ↓</a>
  </div>
  <br><br>
  <div class="socials">
   <a href="https://github.com/Suriyadharshini29" target="_blank">GitHub ↗</a>
   <a href="https://www.linkedin.com/" target="_blank">LinkedIn ↗</a>
   <a href="mailto:suriyadharshini29@gmail.com">Email ✉</a>
  </div>
  <p style="margin-top:20px">Tiruppur, Tamil Nadu, India</p>
 </div>
</section>

<footer>
 Designed & Developed with ❤️ by Suriyadharshini P
 <br><br>© 2026 All Rights Reserved.
</footer>

<script>
// Typing effect
const words=["AI & Data Science Student","Full Stack Developer","Python Programmer","Problem Solver","AI Enthusiast"];
let wi=0,ci=0,del=false;
function type(){
 const el=document.getElementById("typingText");
 el.textContent=words[wi].substring(0,ci);
 if(!del && ci<words[wi].length){ci++;setTimeout(type,85)}
 else if(del && ci>0){ci--;setTimeout(type,40)}
 else{
  del=!del;
  if(!del)wi=(wi+1)%words.length;
  setTimeout(type,700);
 }
}
type();

// Mobile navigation
const menuBtn=document.getElementById("menuBtn");
const navLinks=document.getElementById("navLinks");
menuBtn.onclick=()=>navLinks.classList.toggle("open");
navLinks.querySelectorAll("a").forEach(a=>{
 a.onclick=()=>navLinks.classList.remove("open");
});

// Scroll reveal
const observer=new IntersectionObserver(entries=>{
 entries.forEach(e=>{
  if(e.isIntersecting){
   e.target.classList.add("show");
   observer.unobserve(e.target);
  }
 });
},{threshold:.12});
document.querySelectorAll(".reveal").forEach(el=>observer.observe(el));

// Floating particles
const canvas=document.getElementById("particles");
const ctx=canvas.getContext("2d");
let particles=[];
function resize(){
 const ratio=Math.min(window.devicePixelRatio||1,2);
 canvas.width=innerWidth*ratio;
 canvas.height=innerHeight*ratio;
 canvas.style.width=innerWidth+"px";
 canvas.style.height=innerHeight+"px";
 ctx.setTransform(ratio,0,0,ratio,0,0);
 particles=Array.from({length:55},()=>({
  x:Math.random()*innerWidth,
  y:Math.random()*innerHeight,
  r:Math.random()*1.8+.5,
  speed:Math.random()*.4+.1
 }));
}
function animate(){
 ctx.clearRect(0,0,innerWidth,innerHeight);
 particles.forEach(p=>{
  p.y-=p.speed;
  if(p.y<0){p.y=innerHeight;p.x=Math.random()*innerWidth}
  ctx.beginPath();
  ctx.arc(p.x,p.y,p.r,0,Math.PI*2);
  ctx.fillStyle="rgba(167,139,250,.7)";
  ctx.fill();
 });
 requestAnimationFrame(animate);
}
window.addEventListener("resize",resize);
resize();
animate();
</script>

</body>
</html>
