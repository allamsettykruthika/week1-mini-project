## **script.js**





// ----------------- UTIL -----------------

const $ = (sel, root = document) => root.querySelector(sel);

const $$ = (sel, root = document) => \[...root.querySelectorAll(sel)];



// Year

$("#year").textContent = new Date().getFullYear();



// ----------------- THEME TOGGLE -----------------

const themeToggle = $("#themeToggle");

const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;

const savedTheme = localStorage.getItem('theme');

if (savedTheme) document.body.classList.toggle('light', savedTheme === 'light');

else document.body.classList.toggle('light', !prefersDark);



themeToggle.addEventListener('click', () => {

&nbsp; document.body.classList.toggle('light');

&nbsp; localStorage.setItem('theme', document.body.classList.contains('light') ? 'light' : 'dark');

&nbsp; themeToggle.innerHTML = document.body.classList.contains('light') ? '<i class="ri-sun-line"></i>' : '<i class="ri-moon-line"></i>';

});

themeToggle.click(); // set correct icon then revert

themeToggle.click();



// ----------------- MOBILE MENU -----------------

const menuToggle = $("#menuToggle");

const mobileMenu = $("#mobileMenu");

menuToggle.addEventListener('click', ()=> mobileMenu.style.display = mobileMenu.style.display === 'flex' ? 'none' : 'flex');

$$('.m-link').forEach(a => a.addEventListener('click', ()=> mobileMenu.style.display = 'none'));



// ----------------- TYPING EFFECT -----------------

const typed = $("#typed");

const phrases = \[

&nbsp; "Artificial Intelligence \& Data Science",

&nbsp; "Python • R • SQL • Pandas • NumPy",

&nbsp; "Problem Solver • Fast Learner • Team Player"

];

let pi = 0, ci = 0, deleting = false;

function typeLoop(){

&nbsp; const text = phrases\[pi];

&nbsp; typed.textContent = text.slice(0, ci) + (Math.random() > .5 ? "|" : "");

&nbsp; ci += deleting ? -1 : 1;

&nbsp; if(ci === text.length + 12) deleting = true;

&nbsp; if(ci === 0){ deleting = false; pi = (pi+1)%phrases.length }

&nbsp; setTimeout(typeLoop, deleting ? 40 : 70);

}

typeLoop();



// ----------------- SMOOTH SCROLL + ACTIVE LINK -----------------

$$('.nav-link').forEach(a => {

&nbsp; a.addEventListener('click', e => {

&nbsp;   e.preventDefault();

&nbsp;   const id = a.getAttribute('href');

&nbsp;   document.querySelector(id).scrollIntoView({behavior:'smooth', block:'start'});

&nbsp; });

});

const sections = \['home','about','skills','projects','resume','contact'].map(id => $('#'+id));

const links = $$('.nav-link');

const observer = new IntersectionObserver((entries)=>{

&nbsp; entries.forEach(entry=>{

&nbsp;   if(entry.isIntersecting){

&nbsp;     links.forEach(l=>l.classList.toggle('active', l.getAttribute('href')==='#'+entry.target.id));

&nbsp;   }

&nbsp; })

},{threshold:.6});

sections.forEach(s => observer.observe(s));



// ----------------- REVEAL ON SCROLL -----------------

const revealObserver = new IntersectionObserver(entries=>{

&nbsp; entries.forEach(e=>{ if(e.isIntersecting){ e.target.classList.add('show'); revealObserver.unobserve(e.target);} })

},{threshold:.2});

$$('.reveal-up, .reveal-left').forEach(el => revealObserver.observe(el));



// ----------------- SIMPLE PARTICLES BACKGROUND -----------------

const canvas = $("#bg-canvas");

const ctx = canvas.getContext('2d');

let w, h, particles;

function resize(){

&nbsp; w = canvas.width = innerWidth;

&nbsp; h = canvas.height = innerHeight;

&nbsp; particles = Array.from({length: 70}, ()=> ({

&nbsp;   x: Math.random()\*w, y: Math.random()\*h,

&nbsp;   vx: (Math.random()-.5)\*0.6, vy: (Math.random()-.5)\*0.6,

&nbsp;   r: Math.random()\*2+0.6

&nbsp; }));

}

resize(); addEventListener('resize', resize);



function draw(){

&nbsp; ctx.clearRect(0,0,w,h);

&nbsp; ctx.globalAlpha = .5;

&nbsp; particles.forEach(p=>{

&nbsp;   p.x += p.vx; p.y += p.vy;

&nbsp;   if(p.x<0||p.x>w) p.vx\*=-1;

&nbsp;   if(p.y<0||p.y>h) p.vy\*=-1;

&nbsp;   ctx.beginPath();

&nbsp;   ctx.arc(p.x,p.y,p.r,0,Math.PI\*2);

&nbsp;   ctx.fillStyle = getComputedStyle(document.body).getPropertyValue('--accent');

&nbsp;   ctx.fill();

&nbsp; });

&nbsp; // connect lines

&nbsp; ctx.globalAlpha = .15; ctx.strokeStyle = '#ffffff';

&nbsp; particles.forEach((a,i)=>{

&nbsp;   for(let j=i+1;j<particles.length;j++){

&nbsp;     const b=particles\[j];

&nbsp;     const d=((a.x-b.x)\*\*2 + (a.y-b.y)\*\*2)\*\*.5;

&nbsp;     if(d<120){ ctx.beginPath(); ctx.moveTo(a.x,a.y); ctx.lineTo(b.x,b.y); ctx.stroke(); }

&nbsp;   }

&nbsp; });

&nbsp; requestAnimationFrame(draw);

}

draw();



// ----------------- PROJECT MODAL -----------------

const modal = $("#modal");

const modalTitle = $("#modalTitle");

const modalDesc = $("#modalDesc");

const modalClose = $("#modalClose");

$$('.more').forEach(btn=>{

&nbsp; btn.addEventListener('click', ()=>{

&nbsp;   modalTitle.textContent = btn.dataset.title;

&nbsp;   modalDesc.textContent = btn.dataset.desc;

&nbsp;   modal.classList.add('show');

&nbsp;   modal.setAttribute('aria-hidden','false');

&nbsp; })

});

modalClose.addEventListener('click', ()=>{ modal.classList.remove('show'); modal.setAttribute('aria-hidden','true'); });

modal.addEventListener('click', (e)=>{ if(e.target===modal) modalClose.click(); });



// ----------------- CONTACT FORM -----------------

const form = $("#contactForm");

const status = $("#formStatus");



form.addEventListener('submit', (e)=>{

&nbsp; e.preventDefault();

&nbsp; const name = $("#name").value.trim();

&nbsp; const email = $("#email").value.trim();

&nbsp; const message = $("#message").value.trim();



&nbsp; if(!name || !email || !message){

&nbsp;   status.textContent = "Please fill all fields 🙂";

&nbsp;   return;

&nbsp; }

&nbsp; // mailto fallback — opens default email app prefilled

&nbsp; const subject = encodeURIComponent("Portfolio Contact from " + name);

&nbsp; const body = encodeURIComponent(message + `\\n\\n— ${name}\\n${email}`);

&nbsp; window.location.href = `mailto:allmsettykruthika@gmail.com?subject=${subject}\&body=${body}`;

&nbsp; status.textContent = "Opening your email app… thank you!";

&nbsp; confettiBurst();

&nbsp; form.reset();

});



// confetti burst

function confettiBurst(){

&nbsp; const count = 80;

&nbsp; for(let i=0;i<count;i++){

&nbsp;   const span = document.createElement('span');

&nbsp;   span.className = 'confetti';

&nbsp;   span.style.left = (50 + (Math.random()\*20-10)) + '%';

&nbsp;   span.style.background = `hsl(${Math.random()\*360},100%,60%)`;

&nbsp;   span.style.animationDelay = (Math.random()\*0.3)+'s';

&nbsp;   document.body.appendChild(span);

&nbsp;   setTimeout(()=> span.remove(), 1200);

&nbsp; }

}



// create confetti style dynamically

const style = document.createElement('style');

style.textContent = `

.confetti{

&nbsp; position:fixed;top:10%;width:8px;height:14px;border-radius:2px;transform:translate(-50%,-50%);

&nbsp; animation: fall .9s ease-in forwards;

&nbsp; z-index:99; pointer-events:none;

}

@keyframes fall{

&nbsp; to{ transform:translate(-50%, 420% ) rotate(380deg); opacity:0 }

}`;

document.head.appendChild(style);



