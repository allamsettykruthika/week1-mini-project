## **style.css**



:root{

&nbsp; --bg:#0b1021;

&nbsp; --bg-alt:#0e1530;

&nbsp; --text:#eaeefb;

&nbsp; --muted:#b8c2ea;

&nbsp; --accent:#ffd166;

&nbsp; --card:#121a3a;

&nbsp; --glass:rgba(255,255,255,.08);

&nbsp; --shadow:0 10px 30px rgba(0,0,0,.35);

}

\*{box-sizing:border-box}

html,body{height:100%}

html{scroll-behavior:smooth}

body{

&nbsp; margin:0;

&nbsp; font-family:'Poppins',system-ui,-apple-system,Segoe UI,Roboto;

&nbsp; color:var(--text);

&nbsp; background: radial-gradient(60rem 60rem at 80% -10%, #2546a8 0%, transparent 60%),

&nbsp;             radial-gradient(60rem 60rem at -20% 10%, #371b78 0%, transparent 60%),

&nbsp;             var(--bg);

&nbsp; overflow-x:hidden;

}



/\* THEME (light) \*/

body.light{

&nbsp; --bg:#f7f8ff;

&nbsp; --bg-alt:#ffffff;

&nbsp; --text:#0b1021;

&nbsp; --muted:#334;

&nbsp; --accent:#1e90ff;

&nbsp; --card:#ffffff;

&nbsp; --glass:rgba(0,0,0,.05);

&nbsp; background:#f7f8ff;

}



/\* Background canvas \& blobs \*/

\#bg-canvas{

&nbsp; position:fixed;inset:0;z-index:-2;

}

.blob{

&nbsp; position:fixed;z-index:-1;width:42vmax;height:42vmax;filter:blur(60px);opacity:.3;

&nbsp; background:conic-gradient(from 90deg, #7c3aed, #0ea5e9, #22c55e, #f59e0b, #7c3aed);

&nbsp; border-radius:50%;

&nbsp; animation:float 14s ease-in-out infinite alternate;

}

.blob-1{top:-10vmax;left:-10vmax}

.blob-2{bottom:-12vmax;right:-8vmax;animation-duration:18s}

@keyframes float{

&nbsp; to{transform:translate(3vmax,3vmax) scale(1.05) rotate(30deg)}

}



/\* Nav \*/

.nav {

&nbsp; position: fixed;  /\* 🔥 change sticky → fixed \*/

&nbsp; top: 0;

&nbsp; left: 0;

&nbsp; width: 100%;      /\* make navbar full width \*/

&nbsp; z-index: 1000;    /\* stays above all sections \*/

&nbsp; display: flex;

&nbsp; align-items: center;

&nbsp; justify-content: space-between;

&nbsp; padding: .9rem 1.25rem;

&nbsp; background: rgba(9,14,36,.6);

&nbsp; backdrop-filter: blur(10px);

&nbsp; box-shadow: var(--shadow);

}



.brand{color:var(--text);text-decoration:none;font-weight:800;letter-spacing:.5px}

.brand span{color:var(--accent)}

\#nav-links{display:flex;gap:1rem;align-items:center}

.nav-link{color:var(--muted);text-decoration:none;padding:.35rem .6rem;border-radius:12px}

.nav-link:hover{color:var(--text);background:var(--glass)}

.nav-link.active{color:var(--bg);background:var(--accent)}

.nav-actions{display:flex;gap:.5rem;align-items:center}

\#themeToggle,#menuToggle{

&nbsp; background:var(--glass);border:0;color:var(--text);padding:.5rem .65rem;border-radius:12px;cursor:pointer

}

.hamburger{display:none}



/\* Mobile menu \*/

.mobile-menu{

&nbsp; position:fixed;inset:60px 12px auto 12px;background:rgba(9,14,36,.95);

&nbsp; border:1px solid rgba(255,255,255,.1);border-radius:16px;

&nbsp; display:none;flex-direction:column;padding:.6rem;z-index:40;

}

.mobile-menu a{padding:.8rem;border-radius:12px;color:var(--text);text-decoration:none}

.mobile-menu a:hover{background:var(--glass)}



/\* Sections \*/

.section {

&nbsp; padding: 120px 20px;  /\* instead of 90px \*/

&nbsp; max-width: 1100px;

&nbsp; margin: 0 auto;

}

.section.alt{background:linear-gradient(180deg,var(--bg) 0,var(--bg-alt) 100%);border-radius:24px}

.section-title{font-size:2.2rem;margin:0 0 .4rem 0;text-align:center}

.section-subtitle{text-align:center;color:var(--muted);margin:0 0 2rem}



.hero {

&nbsp; display: grid;

&nbsp; grid-template-columns: 1fr 1fr;

&nbsp; gap: 20px;              /\* reduced gap \*/

&nbsp; align-items: center;

&nbsp; min-height: 75vh;       /\* less vertical gap \*/

&nbsp; padding: 80px 20px 40px;

}

.hero-content {

&nbsp; max-width: 600px;

&nbsp; margin: 0 auto;

}

.accent{color:var(--accent)}

.subtitle{font-size:1.2rem;color:var(--muted);min-height:2.2rem}

.quick-cards{display:flex;gap:.8rem;flex-wrap:wrap;margin:1.2rem 0}

.qcard{

&nbsp; display:flex;align-items:center;gap:.4rem;padding:.6rem .85rem;border-radius:14px;

&nbsp; text-decoration:none;color:var(--text);background:var(--glass);border:1px solid rgba(255,255,255,.08)

}

.qcard:hover{transform:translateY(-2px);box-shadow:var(--shadow)}

.cta{

&nbsp; display:inline-flex;align-items:center;gap:.6rem;padding:.8rem 1.1rem;border-radius:16px;

&nbsp; background:var(--accent);color:var(--bg);text-decoration:none;font-weight:700;box-shadow:var(--shadow)

}

.hero-portrait {

&nbsp; display: flex;

&nbsp; justify-content: center;

&nbsp; align-items: center;

}



/\* About \*/

.about-grid{

&nbsp; display:grid;grid-template-columns:repeat(2,1fr);gap:18px

}

.about-card{

&nbsp; background:linear-gradient(180deg,rgba(255,255,255,.08),rgba(255,255,255,.04));

&nbsp; border:1px solid rgba(255,255,255,.12);border-radius:18px;padding:18px;box-shadow:var(--shadow)

}

.about-card h3{margin:.2rem 0 1rem}

.bullets{margin:.4rem 0 .2rem 0;padding-left:18px}

.bullets li{margin:.4rem 0}



/\* Skills \*/

.skills-wrap{

&nbsp; display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px

}

.skill{

&nbsp; background:var(--glass);border:1px solid rgba(255,255,255,.1);

&nbsp; padding:14px;border-radius:14px;text-align:center;font-weight:600

}

.skill i{margin-right:.4rem}



/\* Projects \*/

.projects-grid {

&nbsp; display: grid;

&nbsp; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));

&nbsp; gap: 2rem;

}



.project-card {

&nbsp; display: flex;

&nbsp; flex-direction: column;

&nbsp; justify-content: space-between; /\* ensures button stays at bottom \*/

&nbsp; height: 100%; /\* force equal height \*/

&nbsp; background: #0b122b;

&nbsp; border-radius: 16px;

&nbsp; overflow: hidden;

&nbsp; padding: 1rem;

}

.p-img{height:170px;background-size:cover;background-position:center}

.p-body{padding:16px;display:flex;flex-direction:column;gap:10px}

.tags{display:flex;gap:6px;flex-wrap:wrap}

.tags span{background:var(--glass);border:1px solid rgba(255,255,255,.08);padding:4px 8px;border-radius:999px;font-size:.8rem}

.btn-outline{

&nbsp; background:transparent;border:1px solid var(--accent);color:var(--accent);

&nbsp; padding:8px 12px;border-radius:12px;cursor:pointer

}

.btn-outline:hover{background:var(--accent);color:var(--bg)}

.btn{

&nbsp; background:var(--accent);color:var(--bg);border:0;padding:10px 14px;border-radius:14px;cursor:pointer;text-decoration:none;

&nbsp; display:inline-flex;gap:.5rem;align-items:center

}



/\* Resume \*/

.resume-wrap{display:grid;grid-template-columns:1.2fr .8fr;gap:16px}

.resume-card{

&nbsp; background:var(--glass);border:1px solid rgba(255,255,255,.1);border-radius:16px;padding:16px;margin-bottom:12px

}

.resume-card.small{font-size:.95rem}



/\* Contact \*/

.contact-grid{display:grid;grid-template-columns:1fr .7fr;gap:20px}

.contact-form{

&nbsp; background:var(--card);border:1px solid rgba(255,255,255,.1);border-radius:18px;padding:16px;box-shadow:var(--shadow)

}

.field{display:flex;flex-direction:column;margin-bottom:12px}

.field input,.field textarea{

&nbsp; padding:12px;border-radius:12px;background:rgba(255,255,255,.06);

&nbsp; border:1px solid rgba(255,255,255,.15);color:var(--text);outline:none

}

.field input:focus,.field textarea:focus{border-color:var(--accent);box-shadow:0 0 0 3px rgba(255,209,102,.2)}

.form-status{min-height:22px;margin-top:8px;color:var(--muted)}

.contact-card{

&nbsp; background:linear-gradient(180deg,rgba(255,255,255,.08),rgba(255,255,255,.04));

&nbsp; border:1px solid rgba(255,255,255,.1);border-radius:18px;padding:18px;box-shadow:var(--shadow)

}

.socials{display:flex;gap:10px;margin-top:10px}

.socials a{

&nbsp; width:40px;height:40px;display:grid;place-items:center;border-radius:12px;

&nbsp; background:var(--glass);border:1px solid rgba(255,255,255,.08);color:var(--text);text-decoration:none

}



/\* Footer \*/

.footer{padding:22px 16px;text-align:center;color:var(--muted)}



/\* Modal \*/

.modal{position:fixed;inset:0;background:rgba(0,0,0,.55);display:none;align-items:center;justify-content:center;padding:16px;z-index:60}

.modal.show{display:flex}

.modal-dialog{

&nbsp; max-width:620px;width:100%;background:var(--bg-alt);border:1px solid rgba(255,255,255,.12);

&nbsp; border-radius:18px;padding:20px;position:relative;box-shadow:var(--shadow)

}

.modal-close{

&nbsp; position:absolute;top:10px;right:10px;border:0;background:transparent;color:var(--text);font-size:1.4rem;cursor:pointer

}



/\* Reveal animations \*/

.reveal-up{opacity:0;transform:translateY(24px);transition:all .7s ease}

.reveal-left{opacity:0;transform:translateX(24px);transition:all .7s ease}

.show.reveal-up{opacity:1;transform:none}

.show.reveal-left{opacity:1;transform:none}



/\* Responsive \*/

@media (max-width:980px){

&nbsp; .hero{grid-template-columns:1fr; text-align:center}

&nbsp; .hero-portrait{order:-1;margin-bottom:10px}

&nbsp; .about-grid{grid-template-columns:1fr}

&nbsp; .resume-wrap{grid-template-columns:1fr}

&nbsp; .contact-grid{grid-template-columns:1fr}

&nbsp; #nav-links{display:none}

&nbsp; .hamburger{display:block}

}

.portrait-circle {

&nbsp; width: 240px;   /\* smaller portrait \*/

&nbsp; height: 240px;

&nbsp; border-radius: 50%;

&nbsp; position: relative;

&nbsp; overflow: hidden;

&nbsp; border: 6px solid var(--accent);

&nbsp; box-shadow: var(--shadow);

}

.portrait-circle img.profile-pic {

&nbsp;   width: 100%;

&nbsp; height: 100%;

&nbsp; object-fit: cover;

}



.portrait-circle .watermark {

&nbsp;   position: absolute;

&nbsp; bottom: 10px;

&nbsp; right: 15px;

&nbsp; font-size: 1.8rem;

&nbsp; font-weight: 800;

&nbsp; color: rgba(255,255,255,.7);

}



