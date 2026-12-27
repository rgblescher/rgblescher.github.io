<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'sha256-Jp4LrLSIg59FmX+5cuxpDaHQVpPj/zpa1BD6PH1kV/8='; style-src 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; img-src data: https://oqcwwmtohlrbyecnffkc.supabase.co; connect-src https://oqcwwmtohlrbyecnffkc.supabase.co; base-uri 'none'; form-action 'self'; object-src 'none'">
  <meta name="referrer" content="strict-origin-when-cross-origin">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="description" content="Portfolio d’Annie Veilly, artiste peintre.">
  <title>Annie Veilly — Artiste peintre</title>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400&family=Jost:wght@300;400&display=swap">
  <style>
:root{--paper:#fff;--ink:#0a2240;--muted:#47607f;--accent:#2c8cbf;--accent-dark:#184f7a;--line:rgba(24,79,122,.18);--white:#fff;--radius:4px;--shadow:0 20px 50px rgba(10,34,64,.14);color-scheme:light;--rail:92px}


* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  color: var(--ink);
  background: var(--paper);
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  line-height: 1.6;
}

img {
  display: block;
  max-width: 100%;
}

a {
  color: inherit;
}
  .container{width:calc(100% - clamp(32px,5vw,96px));max-width:none;margin-inline:auto}

.skip-link {
  position: absolute;
  top: -100px;
  left: 20px;
  z-index: 10;
  padding: 10px 16px;
  color: var(--white);
  background: var(--ink);
  border-radius: 8px;
}

.skip-link:focus {
  top: 20px;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 5;
  background: rgba(245, 241, 234, 0.94);
  border-bottom: 1px solid var(--line);
  backdrop-filter: blur(12px);
}

.nav {
  min-height: 84px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.brand {
  display: inline-flex;
  flex-direction: column;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 1.35rem;
  line-height: 1.1;
  text-decoration: none;
}

.brand span {
  margin-top: 6px;
  color: var(--muted);
  font-family: Inter, ui-sans-serif, system-ui, sans-serif;
  font-size: 0.72rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 28px;
}

.nav-links a,
.footer-inner a {
  text-decoration: none;
}

.nav-links a:hover,
.footer-inner a:hover {
  color: var(--accent);
}

.nav-toggle {
  display: none;
  padding: 8px 12px;
  color: var(--ink);
  background: transparent;
  border: 1px solid var(--line);
  border-radius: 999px;
  cursor: pointer;
}

.hero {
  padding: 72px 0 88px;
  overflow: hidden;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  align-items: center;
  gap: 64px;
}

.eyebrow {
  margin: 0 0 16px;
  color: var(--accent);
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

h1,
h2 {
  margin: 0;
  font-family: Georgia, "Times New Roman", serif;
  font-weight: 400;
  line-height: 1.08;
}

h1 {
  max-width: 680px;
  font-size: clamp(2.8rem, 6vw, 5.4rem);
}

h2 {
  font-size: clamp(2rem, 4vw, 3.4rem);
}

.lead {
  max-width: 560px;
  margin: 28px 0 0;
  color: var(--muted);
  font-size: 1.12rem;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 36px;
}

.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 48px;
  padding: 12px 20px;
  color: var(--white);
  background: var(--accent);
  border: 1px solid var(--accent);
  border-radius: 999px;
  font: inherit;
  font-weight: 700;
  text-decoration: none;
  cursor: pointer;
}

.button:hover {
  background: var(--accent-dark);
  border-color: var(--accent-dark);
}

.button.secondary {
  color: var(--ink);
  background: transparent;
  border-color: var(--line);
}

.button.secondary:hover {
  background: var(--white);
}

.hero-art {
  padding: 14px;
  background: var(--white);
  border: 1px solid var(--line);
  border-radius: 28px;
  box-shadow: var(--shadow);
  transform: rotate(2deg);
}

.hero-art img {
  width: 100%;
  border-radius: 18px;
}

.section {
  padding: 88px 0;
  border-top: 1px solid var(--line);
}

.split,
.contact-grid {
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: 64px;
}

.prose {
  color: var(--muted);
}

.prose p:first-child {
  margin-top: 0;
}

.works {
  background: var(--white);
}

.section-heading {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 24px;
  margin-bottom: 36px;
}

.section-heading > p {
  max-width: 320px;
  margin: 0;
  color: var(--muted);
}

.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.gallery figure {
  margin: 0;
  overflow: hidden;
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: var(--radius);
}

.gallery img {
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  transition: transform 300ms ease;
}

.gallery figure:hover img {
  transform: scale(1.03);
}

.gallery figcaption {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 18px;
}

.gallery figcaption small {
  color: var(--muted);
}

.contact-form {
  display: grid;
  gap: 18px;
  padding: 28px;
  background: var(--white);
  border: 1px solid var(--line);
  border-radius: var(--radius);
}

.contact-form label {
  display: grid;
  gap: 8px;
  font-weight: 700;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  padding: 12px 14px;
  color: var(--ink);
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: 10px;
  font: inherit;
}

.contact-form input:focus,
.contact-form textarea:focus {
  outline: 3px solid rgba(180, 75, 54, 0.25);
  border-color: var(--accent);
}

.contact-form .button {
  justify-self: start;
}

.form-status {
  min-height: 1.5em;
  margin: 0;
  color: var(--accent-dark);
  font-weight: 700;
}

footer {
  padding: 28px 0;
  border-top: 1px solid var(--line);
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  color: var(--muted);
  font-size: 0.92rem;
}

.footer-inner p {
  margin: 0;
}

@media (max-width: 800px) {
  .nav {
    min-height: 72px;
  }

  .nav-toggle {
    display: inline-flex;
  }

  .nav-links {
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    display: none;
    flex-direction: column;
    align-items: stretch;
    gap: 0;
    padding: 12px 20px 20px;
    background: var(--paper);
    border-bottom: 1px solid var(--line);
  }

  .nav-links.open {
    display: flex;
  }

  .nav-links a {
    padding: 12px 0;
    border-bottom: 1px solid var(--line);
  }

  .hero {
    padding: 48px 0 64px;
  }

  .hero-grid,
  .split,
  .contact-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .hero-art {
    max-width: 520px;
    transform: none;
  }

  .section {
    padding: 64px 0;
  }

  .gallery {
    grid-template-columns: 1fr;
  }

  .section-heading,
  .footer-inner {
    align-items: flex-start;
    flex-direction: column;
  }
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  .gallery img {
    transition: none;
  }
}


.glass{background:rgba(255,253,249,.68);backdrop-filter:blur(18px) saturate(150%);-webkit-backdrop-filter:blur(18px) saturate(150%);border:1px solid rgba(255,255,255,.7);box-shadow:var(--shadow)}
.site-header{position:fixed;left:calc(var(--rail) + env(safe-area-inset-left));right:0;padding-top:env(safe-area-inset-top)}
.nav{min-height:68px}
.pager{position:fixed;top:0;bottom:0;right:0;left:calc(var(--rail) + env(safe-area-inset-left));overflow-x:hidden;overflow-y:auto;scroll-snap-type:y mandatory;scrollbar-width:none}
.pager::-webkit-scrollbar{display:none}
.panel{height:100%;overflow-y:auto;scroll-snap-align:start;scroll-snap-stop:always;padding:calc(68px + env(safe-area-inset-top)) 0 calc(24px + env(safe-area-inset-bottom))}
.panel .section{border:0;padding:48px 0;background:none}
.tabs{position:fixed;z-index:8;left:calc(8px + env(safe-area-inset-left));top:calc(8px + env(safe-area-inset-top));bottom:calc(8px + env(safe-area-inset-bottom));display:flex;flex-direction:column;justify-content:center;gap:10px;padding:6px;border-radius:999px;width:76px;transition:width .3s}
.tabs a{display:flex;flex-direction:column;align-items:center;padding:12px 0;border-radius:999px;text-decoration:none;font-size:.7rem;color:var(--muted);transition:.3s}
.tabs a[aria-current]{background:var(--ink);color:var(--white)}
.tabs span{max-height:20px;overflow:hidden;transition:.3s}
.tabs.small{width:58px}
.tabs.small span{max-height:0;opacity:0}
svg{width:22px;height:22px;fill:none;stroke:currentColor;stroke-width:1.6;stroke-linejoin:round;transition:transform .25s}
a:hover>svg,button:hover>svg{transform:translateY(-2px) rotate(-6deg)}
a:active>svg,button:active>svg{transform:scale(.8)}
.tabs a[aria-current] svg,.heart[aria-pressed=true] svg{animation:pop .45s}
@keyframes pop{45%{transform:scale(1.35)}}
.heart{border:0;background:none;color:var(--accent);padding:10px;cursor:pointer}
.heart svg{width:30px;height:30px}
.heart[aria-pressed=true] svg{fill:currentColor}
.stage{--w:min(230px,50vw);height:calc(var(--w)*1.25 + 70px);perspective:1100px;overflow:hidden;touch-action:pan-y;cursor:grab;display:grid;place-items:center;user-select:none}
.ring{position:relative;width:var(--w);height:calc(var(--w)*1.25);transform-style:preserve-3d;transition:transform .6s cubic-bezier(.2,.7,.2,1)}
.ring button{position:absolute;inset:0;padding:8px;border:1px solid var(--line);border-radius:14px;background:var(--white);cursor:pointer;backface-visibility:hidden}
.ring img,.gallery button img{width:100%;height:100%;object-fit:cover;border-radius:8px;pointer-events:none}
.turn{display:flex;justify-content:center;gap:12px}
.gallery button{border:1px solid var(--line);background:var(--white);border-radius:var(--radius);padding:8px;font:inherit;cursor:pointer}
.gallery button img{aspect-ratio:4/5;height:auto}
dialog{width:min(620px,calc(100% - 24px));max-height:92dvh;padding:14px;border-radius:24px;color:var(--ink)}
dialog::backdrop{background:rgba(32,32,30,.55)}
dialog[open]{animation:in .3s}
@keyframes in{from{opacity:0;transform:scale(.94)}}
.close{float:right;border:0;background:none;font-size:1.8rem;cursor:pointer;min-width:44px}
.zoom{clear:both;overflow:auto;max-height:64dvh;border-radius:14px}
.zoom img{width:100%;max-height:64dvh;object-fit:contain;cursor:zoom-in}
.zoom.on img{width:220%;max-width:none;max-height:none;cursor:zoom-out}
.meta{display:flex;justify-content:space-between;align-items:center}
.meta h3{margin:8px 0 0;font:400 1.4rem Georgia,serif}
#intro{position:fixed;inset:0;z-index:20;display:grid;place-content:center;justify-items:center;background:var(--paper);font:400 clamp(2.4rem,9vw,4.5rem) Georgia,serif;animation:out .5s 1.9s forwards}
#intro p{margin:0;animation:in 1.2s both}
#intro i{height:2px;width:120px;background:var(--accent);animation:line 1.4s .3s both}
@keyframes line{from{width:0}}
@keyframes out{to{opacity:0;visibility:hidden}}
@media(prefers-reduced-motion:reduce){#intro{display:none}*{animation:none!important;transition:none!important}}

body{font-family:Jost,system-ui,sans-serif;font-weight:300;background:radial-gradient(90% 70% at 80% 0,#0a2240,#050819 70%) fixed #050819}
h1,h2,.brand,.meta h3,#intro{font-family:"Cormorant Garamond",Georgia,serif;font-weight:300}
.brand{font-size:1.7rem}.brand span{font-family:Jost,sans-serif;text-transform:none;letter-spacing:.06em}
.eyebrow{display:none}
.works{background:none}
.glass{background:rgba(10,34,64,.55);border-color:rgba(244,247,251,.14)}
.button{color:#050819;background:#f4f7fb;border-color:#f4f7fb;border-radius:2px;font-weight:400;letter-spacing:.04em;min-height:52px;padding:12px 30px}
.button:hover{color:#f4f7fb;background:#184f7a;border-color:#2c8cbf}
.button.secondary{color:#f4f7fb;background:transparent;border-color:#2c8cbf}
.button.secondary:hover{background:#0a2240}
.hero-art{background:#0a2240;border-radius:2px;transform:none;outline:1px solid #2c8cbf;outline-offset:10px}
.hero-art img,.ring img,.gallery button img,.zoom{border-radius:0}
.ring button,.gallery button{background:#f4f7fb;border:0;border-radius:2px;padding:10px;box-shadow:var(--shadow)}
.contact-form label{font-weight:400}
.contact-form input,.contact-form textarea{background:transparent;border-width:0 0 1px;border-radius:0}
.form-status{color:#2c8cbf}
dialog{border-radius:6px}
dialog::backdrop{background:rgba(5,9,20,.82)}
.close{color:#f4f7fb}

body{background:#fff}
#intro{background:#fff}
.glass{background:rgba(244,247,251,.72);border-color:rgba(24,79,122,.14)}
.button{color:#fff;background:#0a2240;border-color:#0a2240}
.button:hover{color:#fff}
.button.secondary{color:#0a2240;border-color:#184f7a}
.button.secondary:hover{color:#0a2240;background:#f4f7fb}
.hero-art{background:#f4f7fb}
.contact-form{background:#f4f7fb}
.form-status{color:#184f7a}
.close{color:#0a2240}
dialog::backdrop{background:rgba(5,8,25,.55)}
button,.button{border-radius:14px;corner-shape:squircle}
.ring button,.gallery button{border-radius:22px;border:1px solid var(--line)}
.ring img,.gallery button img{border-radius:14px}
@supports (corner-shape:squircle){button,.button{border-radius:22px}.ring button,.gallery button{border-radius:34px}}
.tabs a{position:relative;z-index:1;justify-content:center;flex:none;height:62px;padding:0;border-radius:50%}
.tabs a[aria-current]{background:none;color:#fff}
.tabs.small a{height:44px}
.dot{position:absolute;top:0;left:0;border-radius:50%;background:#050819;transition:transform .5s cubic-bezier(.3,1.3,.5,1),width .3s,height .3s}

.panel:first-child{padding:0}
.panel:first-child .hero{position:relative;min-height:100%;padding:0;display:flex;align-items:flex-end;justify-content:center}
.hero .hero-grid{display:flex;justify-content:center;width:100%;padding:calc(84px + env(safe-area-inset-top)) 16px calc(24px + env(safe-area-inset-bottom));margin:0}
.panel:first-child .container{width:100%}
.hero .hero-art{position:absolute;inset:0;max-width:none;margin:0;padding:0;border:0;border-radius:0;outline:0;box-shadow:none;transform:none}
.hero .hero-art img{width:100%;height:100%;object-fit:cover;border-radius:0}
.hero .hero-art{z-index:0;pointer-events:none}
.hero .actions{position:relative;z-index:1;justify-content:center;align-items:center;margin:0;gap:12px}
.hero .actions .button{width:auto;min-height:48px;padding:12px 24px;color:#fff;background:rgba(15,28,44,.32);border:1px solid rgba(255,255,255,.55);border-radius:999px;backdrop-filter:blur(18px) saturate(160%);-webkit-backdrop-filter:blur(18px) saturate(160%);box-shadow:0 6px 24px rgba(0,0,0,.18),inset 0 1px 0 rgba(255,255,255,.22);text-shadow:0 1px 3px rgba(0,0,0,.35);transition:background .2s,box-shadow .2s}
.hero .actions .button:hover,.hero .actions .button:focus-visible{background:rgba(15,28,44,.55);box-shadow:0 8px 28px rgba(0,0,0,.24),inset 0 1px 0 rgba(255,255,255,.3)}
.mode{display:flex;align-items:center;gap:8px;font-size:.9rem;cursor:pointer}
.mode input{appearance:none;width:51px;height:31px;margin:0;border-radius:99px;background:#d5dde8;position:relative;cursor:pointer;transition:.25s}
.mode input::after{content:"";position:absolute;top:2px;left:2px;width:27px;height:27px;border-radius:50%;background:#fff;box-shadow:0 2px 6px rgba(5,8,25,.25);transition:.25s}
.mode input:checked{background:#184f7a}.mode input:checked::after{transform:translateX(20px)}
body:not(.admin) .admin-only{display:none}
.admin-box{margin:20px 0;padding:20px;border:1px solid var(--line);border-radius:24px;background:#f4f7fb}
.admin-box h3{margin:0 0 12px}.admin-box>label{margin:0 8px 8px 0}
#list{list-style:none;margin:0;padding:0;display:grid;gap:12px}
#list li{display:flex;flex-wrap:wrap;align-items:center;gap:10px;padding-top:12px;border-top:1px solid var(--line)}
#list img{width:52px;height:65px;object-fit:cover;border-radius:8px}
#list input[type=text]{flex:1;min-width:120px;padding:10px;font:inherit;border:1px solid var(--line);border-radius:12px}
#list .button{min-height:40px;padding:6px 14px}
.ring button{transition:transform .35s}
.stage{height:calc(var(--w)*1.25*1.45 + 50px)}
#oeuvres.section{padding-bottom:0}
#oeuvres .prose{margin-bottom:8px}
.turn .button{margin-top:8px}
#auth{width:min(380px,calc(100% - 24px));padding:24px;background:#fff}
#auth label{display:block;margin-bottom:14px}
#auth input{display:block;width:100%;padding:12px;font:inherit;border:1px solid var(--line);border-radius:12px}
#new-mail{padding:10px;font:inherit;border:1px solid var(--line);border-radius:12px}
.panel:not(:first-child) .section :is(h2,h3,p,.prose){max-width:none}
#contact .container>*{max-width:none}
.panel .section:not(.hero) :is(.prose,.lead,h2,.about-grid,.contact-grid,.gallery,form){max-width:none}
.panel>section{scroll-margin-top:calc(68px + env(safe-area-inset-top))}
#avatar{width:44px;height:44px;padding:0;border-radius:50%;corner-shape:round;border:1px solid var(--line);background:#e6ebf2;color:#47607f;display:grid;place-items:center;cursor:pointer}
#avatar.on{background:#0a2240;color:#fff}
#menu{position:fixed;inset:auto 16px auto auto;top:calc(76px + env(safe-area-inset-top));margin:0;width:260px;padding:14px;border-radius:22px;background:rgba(255,255,255,.94);color:var(--ink)}
#menu:popover-open{animation:in .25s}
#menu p{margin:0 0 8px;font-size:.85rem;overflow-wrap:anywhere;color:var(--muted)}
#menu button,#m-admin{display:flex;justify-content:space-between;width:100%;padding:12px;border:0;background:none;font:inherit;color:inherit;text-align:left;cursor:pointer;border-radius:12px}
#menu button:hover{background:#f4f7fb}
#menu [hidden]{display:none}
img{max-width:100%}
.hero h1,h2{overflow-wrap:break-word}
.tabs{overflow:hidden}
@media(max-width:600px){
:root{--rail:68px}
.tabs{left:calc(5px + env(safe-area-inset-left));width:58px;padding:4px}
.tabs.small{width:52px}
.tabs a{height:50px;font-size:.62rem}
.panel .section h2{font-size:clamp(1.6rem,8vw,2.2rem)}
.hero h1{font-size:clamp(1.6rem,7.5vw,2.2rem)}
.hero .actions .button{width:auto;padding:10px 16px}
.turn{gap:8px}.turn .button{padding:10px 16px}
}
@media(max-height:520px){
.nav{min-height:52px}.brand span{display:none}
.panel{padding-top:calc(52px + env(safe-area-inset-top));padding-bottom:8px}
.panel:first-child{padding:0}
.panel .section{padding-top:14px}
.tabs{gap:2px}.tabs a{height:46px}.tabs span{display:none}
.hero .hero-grid{padding-top:60px;padding-bottom:10px}
.hero .hero-copy{padding:14px 20px}
.hero h1{font-size:1.7rem}.hero .lead{display:none}.hero .actions{margin-top:10px}
.hero .actions .button{width:auto;min-height:42px;padding:8px 18px}
#oeuvres .prose{display:none}#oeuvres h2{font-size:1.5rem;margin:0}
.turn .button{min-height:40px;padding:6px 18px}
#menu{top:58px;max-height:calc(100dvh - 66px);overflow:auto}
}
/* Œuvres et favoris : hauteur commune, proportions conservées */
:root{--card-height:clamp(120px,min(27vw,42dvh),300px)}
.ring{height:var(--card-height)}
.ring button{inset:auto;top:0;left:50%;width:max-content;height:100%;display:flex;align-items:center;justify-content:center;padding:6px;border:2px solid #d5dce5;border-radius:6px}
.ring button img{border-radius:2px}
.ring button.au-premier-plan{box-shadow:0 12px 30px rgba(10,34,64,.28);border-color:rgba(161,139,104,.8)}
.ring button img{width:auto;height:100%;max-width:min(65vw,600px);object-fit:contain}
#favs{display:flex;flex-wrap:wrap;align-items:flex-start;gap:16px}
#favs button{height:var(--card-height);width:max-content;display:flex;align-items:center;justify-content:center}
#favs button img{height:100%;width:auto;max-width:min(70vw,600px);aspect-ratio:auto;object-fit:contain}
/* Univers */
.panel:has(>#biographie){padding:0}
.panel>#biographie.section{position:relative;min-height:100%;height:auto;display:flex;flex-direction:column;justify-content:center;align-items:center;padding:calc(88px + env(safe-area-inset-top)) clamp(22px,5vw,80px) calc(48px + env(safe-area-inset-bottom));scroll-margin-top:0;background:#fff;color:#0a2240}
.univers-texte{width:min(100%,760px);margin:auto;text-align:center;font-family:"Cormorant Garamond",Georgia,"Times New Roman",serif}
.panel .section#biographie h2{font-family:inherit;font-weight:400;font-size:clamp(2rem,4.7vw,4.2rem);line-height:1.08;letter-spacing:-.025em;margin:0 auto 30px}
.univers-texte h2::after{content:"";display:block;width:52px;height:1px;background:#a18b68;margin:24px auto 0}
.univers-texte p{text-align:left;font-size:clamp(1.15rem,1.8vw,1.55rem);font-weight:400;line-height:1.5;margin:0 auto 1em;color:#263b52;text-wrap:pretty}
.univers-texte p:last-child{margin-bottom:0}
@media(max-width:600px){
  .panel>#biographie.section{padding:calc(76px + env(safe-area-inset-top)) 18px calc(28px + env(safe-area-inset-bottom))}
  .panel .section#biographie h2{font-size:clamp(1.8rem,8vw,2.4rem);margin-bottom:22px}
  .univers-texte h2::after{margin-top:16px}
}
/* Nuances de bleu */
:root{--bleu-vif:#306be9;--bleu-sobre:#091e51;--bleu-vif-survol:#255bd0;--bleu-sobre-survol:#102b68}
.button,.button.secondary{color:#fff;background:var(--bleu-sobre);border-color:rgba(255,255,255,.22)}
.button:hover,.button.secondary:hover{color:#fff;background:var(--bleu-sobre-survol);border-color:rgba(255,255,255,.4)}
.turn [data-turn="1"],.hero .actions a[href="#oeuvres"]{color:#fff;background:var(--bleu-vif);border-color:rgba(255,255,255,.45)}
.turn [data-turn="1"]:hover,.hero .actions a[href="#oeuvres"]:hover{background:var(--bleu-vif-survol)}
.hero .actions a[href="#contact"]{background:rgba(9,30,81,.94);color:#fff;border-color:rgba(255,255,255,.5)}
.hero .actions a[href="#oeuvres"]{background:rgba(48,107,233,.96)}
.hero .actions a[href="#contact"]:hover{background:var(--bleu-sobre-survol)}
.hero .actions a[href="#oeuvres"]:hover{background:var(--bleu-vif-survol)}
.tabs.glass{background:var(--bleu-sobre);border:0}
.tabs a,.tabs a:hover,.tabs a[aria-current]{color:#fff}
.tabs .dot{background:var(--bleu-vif);box-shadow:none;border:0}
#avatar{background:var(--bleu-sobre);color:#fff}
#avatar.on{background:var(--bleu-vif);color:#fff}
/* Barre latérale sur toute la hauteur */
.tabs.glass,.tabs.small.glass{left:0;top:0;bottom:0;width:calc(var(--rail) + env(safe-area-inset-left));padding:calc(6px + env(safe-area-inset-top)) 6px calc(6px + env(safe-area-inset-bottom)) calc(6px + env(safe-area-inset-left));border-radius:0}
.tabs a{align-self:center;width:min(100%,62px)}
.tabs.small a{width:min(100%,44px)}
@media(max-width:600px){.tabs a{width:min(100%,50px)}}
@media(max-height:520px){.tabs a{width:min(100%,46px)}}

/* Ajouts */
.tabs.glass,.tabs.small.glass{width:calc(var(--rail) + env(safe-area-inset-left));transition:width .35s ease}
:root{--rail:64px}
.tabs a,.tabs.small a{flex-direction:row;justify-content:flex-start;align-self:stretch;width:auto;height:50px;border-radius:25px;padding:0 0 0 15px;gap:14px;font-size:.95rem;white-space:nowrap;overflow:hidden}
.tabs svg{flex:none}.tabs span,.tabs.small span{display:inline;max-height:none;opacity:0;transition:opacity .25s}
.tabs.glass:has(:focus-visible){width:calc(210px + env(safe-area-inset-left))}
.tabs:has(:focus-visible) span{opacity:1}
@media(hover:hover){.tabs.glass:hover{width:calc(210px + env(safe-area-inset-left))}.tabs:hover span{opacity:1}}
.tabs .dot{border-radius:25px;transition:width .35s}
.panel:first-child{overflow:hidden}.panel:nth-child(2){position:relative;z-index:1;background:#fff;box-shadow:0 -18px 40px rgba(5,8,25,.25)}
a.button,.tabs a{text-decoration:none}.hero .actions a{position:relative;overflow:hidden}
.hero .actions a:active,.tabs a:active{transform:scale(.94)}
.onde{position:absolute;width:14px;height:14px;margin:-7px;border-radius:50%;background:#fff;pointer-events:none;animation:onde .6s ease-out forwards}
@keyframes onde{from{opacity:.55}to{opacity:0;transform:scale(14)}}
.ring button{overflow:visible}.prix{display:block;font-size:.85rem;color:#0a2240;white-space:nowrap}
.ring .prix{position:absolute;top:calc(100% + 6px);left:0;right:0}
#favs button{flex-direction:column;height:auto}#favs button img{height:var(--card-height)}
#list input[aria-label=Prix]{flex:0 0 120px;min-width:0}#list input,#list select{padding:8px;font:inherit}
#menu{transform-origin:top right}#menu:popover-open{animation:bulle .35s cubic-bezier(.2,.8,.2,1)}
@keyframes bulle{from{opacity:0;transform:scale(.1)}}
#detail{width:min(760px,calc(100% - 24px));padding:20px;border:0;border-radius:28px;background:#fff;box-shadow:0 40px 90px rgba(5,8,25,.4)}
#detail[open]{animation:monte .5s cubic-bezier(.2,.8,.2,1)}
@keyframes monte{from{opacity:0;transform:translateY(60px) scale(.9)}}
#detail .zoom{background:#f4f7fb;border-radius:18px}#detail .zoom img{max-height:52dvh}
.nav-d{display:flex;justify-content:center;gap:12px;margin-top:12px}
#biographie .univers-texte h3{margin:1.6em 0 .6em;font-weight:600;font-size:1.6rem;text-align:left}
#c-photo{width:180px;height:180px;object-fit:cover;border-radius:50%;margin:16px 0}
.social{display:flex;gap:16px}
.contact-form{border-radius:24px;box-shadow:var(--shadow);transition:transform .4s,box-shadow .4s;animation:monte .7s both}
.contact-form:hover,.contact-form:focus-within{transform:translateY(-6px);box-shadow:0 30px 60px rgba(10,34,64,.22)}
#c-photo[hidden]{display:none}
/* Contact modernisé */
#contact .contact-grid{gap:32px;align-items:start}
.social a{padding:10px 18px;border:1px solid var(--line);border-radius:999px;text-decoration:none;transition:.25s}
.social a:hover{background:#0a2240;color:#fff;transform:translateY(-2px)}
#contact .contact-form{background:#fff;padding:clamp(20px,4vw,36px);border-radius:32px}
#contact .contact-form>label[hidden]{display:none}
#contact .contact-form :is(input:not([type=radio]),textarea){background:#f4f7fb;border:1px solid transparent;border-radius:16px;padding:14px 16px;transition:.25s}
#contact .contact-form :is(input,textarea):focus{background:#fff;border-color:#306be9;outline:4px solid rgba(48,107,233,.15)}
.choix{display:grid;position:relative;grid-template-columns:1fr 1fr;gap:4px;margin:0;padding:4px;border:0;border-radius:18px;}.choix label{background:#f4f7fb;border-radius:14px;padding:4px}
.choix legend{float:left;width:100%;padding:0}.choix legend+label{clear:left}.choix legend{grid-column:1/-1;margin-bottom:8px}
.contact-form .choix label{display:block;position:relative;text-align:center;cursor:pointer}
.contact-form .choix input{position:absolute;opacity:0;width:1px}
.choix span{display:block;padding:10px;border-radius:14px;transition:.25s}
.choix input:checked+span{background:#306be9;color:#fff}
.choix input:focus-visible+span{outline:2px solid #0a2240}
#contact .contact-form .button{justify-self:stretch}
.social a[hidden]{display:none}
.liens label{display:grid;gap:6px;margin:0 0 12px}.liens input{width:100%;padding:12px;font:inherit;border:1px solid var(--line);border-radius:12px}
.atelier{font-style:normal;margin:0 0 16px;color:var(--muted)}.social{flex-wrap:wrap}.social a{overflow-wrap:anywhere}
.ring .prix{display:none}
#favs .prix{display:block;padding:8px 4px 2px;font-size:1rem}
#detail{overflow-x:hidden;scrollbar-width:none}#detail::-webkit-scrollbar,#detail .zoom::-webkit-scrollbar{display:none}#detail .zoom{scrollbar-width:none;max-height:48dvh}#detail .zoom img{max-height:48dvh}
#detail .meta{display:grid;grid-template-columns:1fr auto;align-items:center;gap:4px 12px;margin-top:14px}
#detail .meta h3{margin:0;font-weight:700;font-size:1.7rem}
#d-prix{margin:4px 0 0;font-size:1.6rem;font-weight:400}
#d-buy{grid-column:2;justify-self:end}
#d-buy[hidden]{display:none}
.pager{overflow:hidden;scroll-snap-type:none}.panel{overscroll-behavior:contain}
#detail .meta>div{display:contents}#detail .meta br{display:none}
#detail .meta h3,#d-note{grid-column:1}#d-fav{grid-column:2;grid-row:1;justify-self:end}
#d-prix{grid-column:1;grid-row:3;margin:0;align-self:center}#d-buy{grid-row:3;align-self:center}
#contact .contact-grid{grid-template-columns:minmax(0,1fr);justify-items:center;gap:28px}
#contact .contact-grid>*{width:100%;max-width:640px;min-width:0;margin-inline:auto}
#contact .contact-grid>div:first-child{text-align:center}
#c-photo{margin:16px auto}#contact .social{justify-content:center}#contact .liens{text-align:left}
</style>
</head>
<body>
  <a class="skip-link" href="#contenu">Aller au contenu</a>

  <header class="site-header glass">
    <nav class="nav container" aria-label="Navigation principale">
      <a class="brand" href="#accueil">Annie Veilly<span>Artiste peintre</span></a><button type="button" id="avatar" popovertarget="menu" aria-label="Menu du compte"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="8.5" r="4"/><path d="M4 21c1-5 4.5-7 8-7s7 2 8 7"/></svg></button></nav>
  </header>

  <main id="contenu" class="pager"><div class="panel"><section class="hero" id="accueil">
      <div class="container hero-grid">
        <div class="actions">
          <a class="button" href="#oeuvres">Découvrir les œuvres</a>
          <a class="button secondary" href="#contact">Me contacter</a>
        </div>
        <div class="hero-art">
          <img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MDAgOTAwIiByb2xlPSJpbWciIGFyaWEtbGFiZWxsZWRieT0idGl0bGUgZGVzYyI+CiAgPHRpdGxlIGlkPSJ0aXRsZSI+Q29tcG9zaXRpb24gYWJzdHJhaXRlIG9yaWdpbmFsZTwvdGl0bGU+CiAgPGRlc2MgaWQ9ImRlc2MiPkRlcyBjYXJ0ZXMgc3R5bGlzw6llcywgZGVzIGNlcmNsZXMgZXQgZGVzIGZvcm1lcyBnw6lvbcOpdHJpcXVlcyBzdXIgdW4gZm9uZCBjcsOobWUuPC9kZXNjPgogIDxyZWN0IHdpZHRoPSI4MDAiIGhlaWdodD0iOTAwIiBmaWxsPSIjZThkZmQyIi8+CiAgPGNpcmNsZSBjeD0iNjIwIiBjeT0iMTcwIiByPSIxNTAiIGZpbGw9IiNkOWE0NDEiLz4KICA8Y2lyY2xlIGN4PSI2MjAiIGN5PSIxNzAiIHI9IjgyIiBmaWxsPSIjZjVmMWVhIi8+CiAgPHJlY3QgeD0iOTAiIHk9IjE1MCIgd2lkdGg9IjI1MCIgaGVpZ2h0PSIzNjAiIHJ4PSIyOCIgZmlsbD0iI2I0NGIzNiIgdHJhbnNmb3JtPSJyb3RhdGUoLTE4IDkwIDE1MCkiLz4KICA8cmVjdCB4PSIxMzAiIHk9IjE5MCIgd2lkdGg9IjI1MCIgaGVpZ2h0PSIzNjAiIHJ4PSIyOCIgZmlsbD0iI2Y1ZjFlYSIgc3Ryb2tlPSIjMjAyMDFlIiBzdHJva2Utd2lkdGg9IjgiIHRyYW5zZm9ybT0icm90YXRlKDEyIDEzMCAxOTApIi8+CiAgPHBhdGggZD0iTTE3MCAzMDBoMTcwTTE3MCAzNTBoMTEwTTE3MCA0MDBoMTUwIiBzdHJva2U9IiMyMDIwMWUiIHN0cm9rZS13aWR0aD0iMTQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDxwYXRoIGQ9Ik0wIDcwMEw4MDAgNDIwVjkwMEgwWiIgZmlsbD0iIzMxNGM1NyIvPgogIDxwYXRoIGQ9Ik0xMTAgNjUwTDQyMCA1NDBMNjkwIDY5MCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZjVmMWVhIiBzdHJva2Utd2lkdGg9IjE4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8Y2lyY2xlIGN4PSI0MTAiIGN5PSI1OTAiIHI9IjU0IiBmaWxsPSIjZDlhNDQxIi8+CiAgPHJlY3QgeD0iNTEwIiB5PSI1NjAiIHdpZHRoPSIxNzAiIGhlaWdodD0iMjQwIiByeD0iMjQiIGZpbGw9IiNmNWYxZWEiIHRyYW5zZm9ybT0icm90YXRlKDE4IDUxMCA1NjApIi8+Cjwvc3ZnPgo=" alt="Composition abstraite originale aux formes géométriques">
        </div>
      </div>
    </section></div><div class="panel"><section class="section works" id="oeuvres"><div class="container">
<h2>Œuvres</h2><p class="prose">Faites glisser pour tourner, touchez une toile pour la voir en grand.</p>
<div class="admin-only admin-box"><h3>Gérer les tableaux</h3>
<p><span id="who"></span> <button type="button" class="button secondary" id="new-admin">Autoriser un admin</button> <input type="email" id="new-mail" placeholder="E-mail du nouvel admin" aria-label="E-mail du nouvel admin"></p>
<label class="button">Ajouter un tableau<input type="file" id="add" accept="image/*" hidden></label>
<label class="button secondary">Changer l’image d’accueil<input type="file" id="hero-file" accept="image/*" hidden></label>
<p id="saved" role="status"></p><ul id="list"></ul></div>
<div class="stage" id="stage"><div class="ring" id="ring"></div></div>
<div class="turn"><button type="button" class="button secondary" data-turn="-1" aria-label="Précédente">←</button><button type="button" class="button secondary" data-turn="1" aria-label="Suivante">→</button></div>
</div></section></div><div class="panel"><section class="section" id="favoris"><div class="container"><h2>Favoris</h2>
<p class="prose" id="vide">Aucune toile gardée pour l’instant. Ouvrez une toile et touchez le cœur.</p><div class="gallery" id="favs"></div></div></section></div><div class="panel"><section class="section" id="biographie"><div class="univers-texte"><h2>Annie Veilly – La métamorphose du regard</h2><p>Artiste peintre, Annie Veilly explore la transformation du regard à travers une œuvre en constante évolution.</p><p>Formée au pastel et au figuratif, elle a longtemps cherché à capter la réalité des formes et la subtilité de la lumière, avant d'ouvrir son travail à une expression plus libre et personnelle.</p><p>Aujourd'hui, son univers s'organise autour de la couleur, du rythme et du graphisme. La carte à jouer, motif universel et intemporel, devient dans ses œuvres un terrain d'exploration plastique et symbolique, évoquant à fois mémoire collective, jeu et lien entre les générations.</p><p>Entre figuration et abstraction, Annie Veilly propose une peinture vivante et structurée, où chaque composition invite le regard à se transformer et à s'approprier l'image.</p><p>Le travail d’Annie Veilly s’inscrit dans une démarche sensible et évolutive, où le regard porté sur le monde devient matière à transformation. Son œuvre raconte avant tout une trajectoire : celle d’un passage, d’une métamorphose intérieure qui se traduit sur la toile.</p><h3>De la douceur au prisme</h3><p>Son parcours artistique débute dans la délicatesse du pastel et l’exigence du figuratif. Pendant de nombreuses années, Annie Veilly s’attache à observer le réel avec précision, cherchant à en restituer la justesse des formes et la subtilité des lumières. Cette première période est marquée par une approche presque contemplative, où chaque détail compte, où la main suit fidèlement l’œil.</p><p>Mais peu à peu, une évolution s’opère. Le regard ne se contente plus de reproduire : il interprète, il fragmente, il recompose. La réalité devient un point de départ plutôt qu’une finalité. C’est là que naît le prisme, cette nouvelle manière de voir et de traduire le monde, où la couleur et la structure prennent leur autonomie.</p><h3>La carte à jouer : mémoire et symbole</h3><p>Au cœur de cette transformation apparaît un motif singulier : la carte à jouer. Objet universel et intemporel, elle traverse les époques et les cultures comme un véritable passeport sociétal. Elle évoque à la fois le jeu, la stratégie, le hasard, mais aussi les liens humains et les moments de partage.</p><p>Dans l’œuvre d’Annie Veilly, la carte devient un support de réinterprétation graphique. Elle est détournée, recomposée, enrichie de couleurs et de signes personnels. À travers elle, l’artiste interroge la mémoire collective tout en y inscrivant sa propre écriture.</p><h3>Couleur, rythme et écriture personnelle</h3><p>La couleur occupe désormais une place centrale dans son travail. Elle ne décrit plus seulement : elle structure, elle dynamise, elle donne le rythme. Les compositions d’Annie Veilly s’apparentent à des partitions visuelles, où formes et teintes dialoguent dans une tension maîtrisée.</p><p>Son graphisme, de plus en plus affirmé, témoigne d’une volonté de dépasser les codes traditionnels pour proposer une lecture ouverte, sensible et contemporaine. Chaque œuvre devient un espace d’interprétation, où le spectateur est invité à projeter sa propre expérience.</p><h3>Une œuvre entre mémoire et transformation</h3><p>À travers cette évolution, Annie Veilly construit une œuvre profondément personnelle, à la croisée du figuratif et de l’abstraction. Elle ne renie pas ses origines techniques, mais les dépasse pour explorer un langage plus libre, plus intérieur.</p><p>Sa démarche artistique peut ainsi être perçue comme une métamorphose du regard : un passage de la représentation à la perception, du visible à l’interprété, du réel à l’imaginaire structuré.</p></div></section></div><div class="panel"><section class="section" id="activites"><div class="container"><h2>Activités</h2><p class="prose">Les expositions et actualités seront bientôt annoncées ici.</p></div></section></div><div class="panel"><section class="section" id="contact">
      <div class="container contact-grid">
        <div>
          <p class="eyebrow">Contact</p>
          <h2>Échanger au sujet d’une œuvre</h2>
          <p class="prose">Pour toute question sur une œuvre ou pour échanger avec Annie Veilly, utilisez le formulaire ci-dessous.</p>
<img id="c-photo" alt="Annie Veilly" hidden><label class="button admin-only">Changer la photo<input type="file" id="photo-file" accept="image/*" hidden></label>
<address class="atelier">Atelier sur rendez-vous<br>83120 Sainte-Maxime</address>
<p class="social"><a id="l-mail" hidden></a><a id="l-tel" hidden></a></p>
<p class="social"><a id="l-insta" target="_blank" rel="noopener noreferrer" hidden>Instagram</a><a id="l-fb" target="_blank" rel="noopener noreferrer" hidden>Facebook</a></p>
<div class="admin-only admin-box liens"><label>Lien Instagram<input type="url" id="u-insta" placeholder="https://www.instagram.com/…"></label><label>Lien Facebook<input type="url" id="u-fb" placeholder="https://www.facebook.com/…"></label><label>E-mail qui reçoit les messages<input type="email" id="u-mail"></label><label>Téléphone de contact<input type="tel" id="u-tel"></label><button type="button" class="button" id="u-save">Enregistrer</button><p id="u-msg" role="status"></p></div>
        </div>
        <form class="contact-form" id="contact-form">
          <label>Nom<input type="text" name="nom" required autocomplete="name"></label>
          <fieldset class="choix"><legend>Comment vous recontacter ?</legend><label><input type="radio" name="via" value="email" checked><span>E-mail</span></label><label><input type="radio" name="via" value="tel"><span>Téléphone</span></label></fieldset>
<label>Votre e-mail<input type="email" name="email" autocomplete="email" required></label>
<label hidden>Votre téléphone<input type="tel" name="tel" autocomplete="tel" pattern="[0-9 +().\-]{8,}" disabled></label>
<label>Message<textarea name="message" rows="5" required></textarea></label>
          <button class="button" type="submit">Envoyer le message</button>
          <p class="form-status" id="form-status" role="status"></p>
        </form>
      </div>
    </section><footer>
    <div class="container footer-inner">
      <p>© <span id="year"></span> Annie Veilly — Artiste peintre</p>
      <a href="#accueil" data-top>Haut de page</a>
    </div>
  </footer></div></main><nav class="tabs glass" aria-label="Onglets"><a href="#accueil"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 11l8-7 8 7v9h-5v-6H9v6H4z"/></svg><span>Accueil</span></a><a href="#oeuvres"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 4h16v16H4zM4 16l5-5 4 4 3-3 4 4"/></svg><span>Œuvres</span></a><a href="#favoris"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 20s-8-4.9-8-11a4.5 4.5 0 0 1 8-2.8A4.5 4.5 0 0 1 20 9c0 6.1-8 11-8 11z"/></svg><span>Favoris</span></a><a href="#biographie"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3l2.5 6.5L21 12l-6.500 2.500L12 21l-2.500-6.500L3 12l6.500-2.500z"/></svg><span>Biographie</span></a><a href="#activites"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 6h16v14H4zM4 10h16M8 3v5M16 3v5"/></svg><span>Activités</span></a><a href="#contact"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 6h18v12H3zM3 7l9 7 9-7"/></svg><span>Contact</span></a></nav><dialog id="detail" class="glass" aria-labelledby="d-titre"><button type="button" class="close" aria-label="Fermer">×</button>
<div class="zoom"><img id="d-img" alt=""></div><div class="meta"><div><h3 id="d-titre"></h3><small id="d-note"></small><p id="d-prix"></p></div>
<button type="button" class="heart" id="d-fav"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 20s-8-4.9-8-11a4.5 4.5 0 0 1 8-2.8A4.5 4.5 0 0 1 20 9c0 6.1-8 11-8 11z"/></svg></button><button type="button" class="button" id="d-buy">Acheter</button></div></dialog><div id="menu" popover class="glass"><p id="m-who">Non connecté</p>
<div id="m-out"><button type="button" id="m-login">Se connecter</button><button type="button" id="m-create">Créer un compte</button></div>
<div id="m-in" hidden><label class="mode" id="m-admin">Mode admin<input type="checkbox" id="mode" role="switch"></label><button type="button" id="m-pass">Changer le mot de passe</button><button type="button" id="logout">Se déconnecter</button></div></div>
<dialog id="auth" class="glass" aria-labelledby="au-titre"><form id="au-form">
<h3 id="au-titre"></h3>
<label>E-mail<input type="email" id="au-mail" autocomplete="username" required></label>
<label>Mot de passe (8 caractères minimum)<input type="password" id="au-pass" minlength="8" required></label>
<p id="au-msg" role="alert"></p>
<button class="button">Se connecter</button> <button type="button" class="button secondary" id="au-cancel">Annuler</button>
</form></dialog>
<div id="intro" aria-hidden="true"><p>Annie Veilly</p><i></i></div>
<script>
let W=[{"id": "t1", "src": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2MDAgNzUwIiByb2xlPSJpbWciIGFyaWEtbGFiZWxsZWRieT0idGl0bGUgZGVzYyI+CiAgPHRpdGxlIGlkPSJ0aXRsZSI+Q29tcG9zaXRpb24gbsKwMTwvdGl0bGU+CiAgPGRlc2MgaWQ9ImRlc2MiPklsbHVzdHJhdGlvbiBhYnN0cmFpdGUgb3JpZ2luYWxlIGF2ZWMgZGVzIGNhcnRlcyBzdHlsaXPDqWVzLjwvZGVzYz4KICA8cmVjdCB3aWR0aD0iNjAwIiBoZWlnaHQ9Ijc1MCIgZmlsbD0iI2Q5YTQ0MSIvPgogIDxyZWN0IHg9IjgwIiB5PSI5MCIgd2lkdGg9IjI1MCIgaGVpZ2h0PSIzNzAiIHJ4PSIyNCIgZmlsbD0iI2Y1ZjFlYSIgc3Ryb2tlPSIjMjAyMDFlIiBzdHJva2Utd2lkdGg9IjgiIHRyYW5zZm9ybT0icm90YXRlKC0xNCA4MCA5MCkiLz4KICA8cmVjdCB4PSIyNTAiIHk9IjE2MCIgd2lkdGg9IjI1MCIgaGVpZ2h0PSIzNzAiIHJ4PSIyNCIgZmlsbD0iI2I0NGIzNiIgc3Ryb2tlPSIjMjAyMDFlIiBzdHJva2Utd2lkdGg9IjgiIHRyYW5zZm9ybT0icm90YXRlKDE2IDI1MCAxNjApIi8+CiAgPGNpcmNsZSBjeD0iMzAwIiBjeT0iMzMwIiByPSI3MCIgZmlsbD0iIzMxNGM1NyIvPgogIDxwYXRoIGQ9Ik0wIDYyMEw2MDAgNDgwVjc1MEgwWiIgZmlsbD0iIzIwMjAxZSIvPgogIDxwYXRoIGQ9Ik05MCA1ODBMNTEwIDUxMCIgc3Ryb2tlPSIjZjVmMWVhIiBzdHJva2Utd2lkdGg9IjE2IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KPC9zdmc+Cg==", "alt": "Composition abstraite originale aux cartes stylisées", "titre": "Composition n°1", "note": "Illustration provisoire"}, {"id": "t2", "src": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2MDAgNzUwIiByb2xlPSJpbWciIGFyaWEtbGFiZWxsZWRieT0idGl0bGUgZGVzYyI+CiAgPHRpdGxlIGlkPSJ0aXRsZSI+Q29tcG9zaXRpb24gbsKwMjwvdGl0bGU+CiAgPGRlc2MgaWQ9ImRlc2MiPklsbHVzdHJhdGlvbiBhYnN0cmFpdGUgb3JpZ2luYWxlIGF2ZWMgZGVzIGZvcm1lcyBjb2xvcsOpZXMuPC9kZXNjPgogIDxyZWN0IHdpZHRoPSI2MDAiIGhlaWdodD0iNzUwIiBmaWxsPSIjMzE0YzU3Ii8+CiAgPGNpcmNsZSBjeD0iMTYwIiBjeT0iMTcwIiByPSIxMjAiIGZpbGw9IiNkOWE0NDEiLz4KICA8Y2lyY2xlIGN4PSI0NTAiIGN5PSIyNTAiIHI9IjkwIiBmaWxsPSIjYjQ0YjM2Ii8+CiAgPHJlY3QgeD0iMTEwIiB5PSIzMDAiIHdpZHRoPSIzODAiIGhlaWdodD0iMjUwIiByeD0iNDAiIGZpbGw9IiNmNWYxZWEiIHRyYW5zZm9ybT0icm90YXRlKC04IDExMCAzMDApIi8+CiAgPHBhdGggZD0iTTE1MCA0MjBMNDUwIDM1MCIgc3Ryb2tlPSIjMjAyMDFlIiBzdHJva2Utd2lkdGg9IjE4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8cGF0aCBkPSJNMCA2ODBMNjAwIDU2MFY3NTBIMFoiIGZpbGw9IiNiNDRiMzYiLz4KICA8Y2lyY2xlIGN4PSIzMDAiIGN5PSI1OTAiIHI9IjQ4IiBmaWxsPSIjZjVmMWVhIi8+Cjwvc3ZnPgo=", "alt": "Composition abstraite originale aux formes colorées", "titre": "Composition n°2", "note": "Illustration provisoire"}, {"id": "t3", "src": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2MDAgNzUwIiByb2xlPSJpbWciIGFyaWEtbGFiZWxsZWRieT0idGl0bGUgZGVzYyI+CiAgPHRpdGxlIGlkPSJ0aXRsZSI+Q29tcG9zaXRpb24gbsKwMzwvdGl0bGU+CiAgPGRlc2MgaWQ9ImRlc2MiPklsbHVzdHJhdGlvbiBhYnN0cmFpdGUgb3JpZ2luYWxlIGF2ZWMgZGVzIGxpZ25lcyBldCBkZXMgYXBsYXRzLjwvZGVzYz4KICA8cmVjdCB3aWR0aD0iNjAwIiBoZWlnaHQ9Ijc1MCIgZmlsbD0iI2Y1ZjFlYSIvPgogIDxwYXRoIGQ9Ik0wIDBINjAwVjI1MEwwIDQyMFoiIGZpbGw9IiNiNDRiMzYiLz4KICA8cGF0aCBkPSJNMCA1MjBMNjAwIDMwMFY3NTBIMFoiIGZpbGw9IiNkOWE0NDEiLz4KICA8cmVjdCB4PSIxMjAiIHk9IjE2MCIgd2lkdGg9IjM2MCIgaGVpZ2h0PSI0MzAiIHJ4PSIzMCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMjAyMDFlIiBzdHJva2Utd2lkdGg9IjEyIiB0cmFuc2Zvcm09InJvdGF0ZSgxMCAxMjAgMTYwKSIvPgogIDxwYXRoIGQ9Ik04MCA2MDBMNTIwIDEyME04MCAxMjBMNTIwIDYwMCIgc3Ryb2tlPSIjMzE0YzU3IiBzdHJva2Utd2lkdGg9IjE0IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8Y2lyY2xlIGN4PSIzMDAiIGN5PSIzNzUiIHI9Ijc0IiBmaWxsPSIjZjVmMWVhIiBzdHJva2U9IiMyMDIwMWUiIHN0cm9rZS13aWR0aD0iMTAiLz4KPC9zdmc+Cg==", "alt": "Composition abstraite originale aux lignes et aplats", "titre": "Composition n°3", "note": "Illustration provisoire"}, {"id": "t4", "src": "data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A//www.w3.org/2000/svg%22%20viewBox%3D%220%200%20400%20500%22%3E%3Crect%20width%3D%22400%22%20height%3D%22500%22%20fill%3D%22%23f4f7fb%22/%3E%3Crect%20x%3D%2228%22%20y%3D%2228%22%20width%3D%22344%22%20height%3D%22444%22%20fill%3D%22none%22%20stroke%3D%22%23184f7a%22/%3E%3Ctext%20x%3D%22200%22%20y%3D%22255%22%20text-anchor%3D%22middle%22%20font-family%3D%22Georgia%22%20font-size%3D%2228%22%20fill%3D%22%230a2240%22%3EToile%20%C3%A0%20venir%3C/text%3E%3C/svg%3E", "alt": "Emplacement pour une toile à venir", "titre": "Toile n°4", "note": "Emplacement réservé"}, {"id": "t5", "src": "data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A//www.w3.org/2000/svg%22%20viewBox%3D%220%200%20400%20500%22%3E%3Crect%20width%3D%22400%22%20height%3D%22500%22%20fill%3D%22%23f4f7fb%22/%3E%3Crect%20x%3D%2228%22%20y%3D%2228%22%20width%3D%22344%22%20height%3D%22444%22%20fill%3D%22none%22%20stroke%3D%22%23184f7a%22/%3E%3Ctext%20x%3D%22200%22%20y%3D%22255%22%20text-anchor%3D%22middle%22%20font-family%3D%22Georgia%22%20font-size%3D%2228%22%20fill%3D%22%230a2240%22%3EToile%20%C3%A0%20venir%3C/text%3E%3C/svg%3E", "alt": "Emplacement pour une toile à venir", "titre": "Toile n°5", "note": "Emplacement réservé"}, {"id": "t6", "src": "data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A//www.w3.org/2000/svg%22%20viewBox%3D%220%200%20400%20500%22%3E%3Crect%20width%3D%22400%22%20height%3D%22500%22%20fill%3D%22%23f4f7fb%22/%3E%3Crect%20x%3D%2228%22%20y%3D%2228%22%20width%3D%22344%22%20height%3D%22444%22%20fill%3D%22none%22%20stroke%3D%22%23184f7a%22/%3E%3Ctext%20x%3D%22200%22%20y%3D%22255%22%20text-anchor%3D%22middle%22%20font-family%3D%22Georgia%22%20font-size%3D%2228%22%20fill%3D%22%230a2240%22%3EToile%20%C3%A0%20venir%3C/text%3E%3C/svg%3E", "alt": "Emplacement pour une toile à venir", "titre": "Toile n°6", "note": "Emplacement réservé"}];
for(let n=W.length+1;n<=30;n++)W.push({...W[W.length-1],id:'t'+n,titre:`Toile n°${n}`});
const $=q=>document.querySelector(q), $$=q=>[...document.querySelectorAll(q)];
const calm=matchMedia('(prefers-reduced-motion: reduce)').matches;
const intro=$('#intro'); intro.onclick=()=>intro.remove(); setTimeout(()=>intro.remove(),2500);

const pager=$('.pager'), panels=$$('.panel'), links=$$('.tabs a'), bar=$('.tabs');
const ids=links.map(a=>a.hash);
let current=-1;
function active(i){
  if(i===current)return; current=i;
  links.forEach((a,k)=>k===i?a.setAttribute('aria-current','page'):a.removeAttribute('aria-current'));
  panels.forEach((p,k)=>p.inert=k!==i);
  bar.classList.toggle('small',panels[i].scrollTop>40);
  history.replaceState(null,'',ids[i]);
}
let anim=0, busy=false;
function go(i,smooth=true){
  cancelAnimationFrame(anim); busy=false;
  const from=pager.scrollTop, to=i*pager.clientHeight;
  if(!smooth||matchMedia('(prefers-reduced-motion: reduce)').matches||from===to){pager.scrollTop=to;return;}
  busy=true; let t0;
  const pas=t=>{t0??=t; const k=Math.min((t-t0)/1200,1); pager.scrollTop=from+(to-from)*(k<.5?4*k*k*k:1-Math.pow(-2*k+2,3)/2); if(k<1)anim=requestAnimationFrame(pas);else busy=false;};
  anim=requestAnimationFrame(pas);
}
const bords=()=>{const p=panels[current];return {haut:p.scrollTop<=1,bas:p.scrollTop+p.clientHeight>=p.scrollHeight-2};};
function voisin(d){const i=current+d;if(!busy&&i>=0&&i<panels.length)go(i);}
let depart=null;
pager.addEventListener('touchstart',e=>{depart=e.touches.length===1&&!e.target.closest('textarea')?{x:e.touches[0].clientX,y:e.touches[0].clientY,...bords()}:null;},{passive:true});
pager.addEventListener('touchend',e=>{
  if(!depart)return; const dx=e.changedTouches[0].clientX-depart.x, dy=e.changedTouches[0].clientY-depart.y;
  if(Math.abs(dy)>50&&Math.abs(dy)>Math.abs(dx)*1.2){if(dy<0&&depart.bas)voisin(1);else if(dy>0&&depart.haut)voisin(-1);}
  depart=null;
},{passive:true});
let dernier=0;
pager.addEventListener('wheel',e=>{
  if(Math.abs(e.deltaY)<=Math.abs(e.deltaX))return;
  const neuf=e.timeStamp-dernier>200; dernier=e.timeStamp;
  const b=bords(), d=Math.sign(e.deltaY);
  if(busy){e.preventDefault();return;}
  if(d>0?b.bas:b.haut){e.preventDefault();if(neuf)voisin(d);}
},{passive:false});
addEventListener('keydown',e=>{
  if(e.target.closest('input,textarea,select,dialog'))return;
  const d={PageDown:1,PageUp:-1}[e.key]; if(d){e.preventDefault();voisin(d);}
});
pager.addEventListener('scroll',()=>active(Math.round(pager.scrollTop/pager.clientHeight)),{passive:true});
panels.forEach(p=>p.addEventListener('scroll',()=>bar.classList.toggle('small',p.scrollTop>40),{passive:true}));
document.addEventListener('click',e=>{
  const a=e.target.closest('a[href^="#"]'); if(!a)return;
  if(a.hasAttribute('data-top')){e.preventDefault();panels[current].scrollTo({top:0,behavior:'smooth'});return;}
  const i=ids.indexOf(a.hash); if(i>=0){e.preventDefault();go(i);}
});
const start=Math.max(0,ids.indexOf(location.hash));
addEventListener('resize',()=>go(current,false));

let favs=[];
try{const v=JSON.parse(localStorage.getItem('av-favoris'));if(Array.isArray(v))favs=v;}catch(e){}
const dlg=$('#detail'), heart=$('#d-fav'), zoom=$('.zoom');
let shown;
const price=w=>{if(w.statut==='vendu')return 'Vendu';const v=String(w.prix||'').trim();return [/^\d+([.,]\d+)?$/.test(v)?v+' €':v,w.statut==='reserve'?'Réservé':''].filter(Boolean).join(' · ');};
function card(w,label){
  const b=document.createElement('button'); b.type='button'; b.setAttribute('aria-label',label+w.titre);
  const img=new Image(); img.src=w.src; img.alt=w.alt; const p=document.createElement('span'); p.className='prix'; p.textContent=price(w); b.append(img,p); return b;
}
function mark(){
  const on=favs.includes(shown.id);
  heart.setAttribute('aria-pressed',on);
  heart.setAttribute('aria-label',on?'Retirer des favoris':'Ajouter aux favoris');
}
function renderFavs(){
  const list=W.filter(w=>favs.includes(w.id));
  $('#favs').replaceChildren(...list.map(w=>{const b=card(w,'Voir ');b.onclick=()=>open(w);return b;}));
  $('#vide').hidden=list.length>0;
}
function open(w){shown=w;$('#d-img').src=w.src;$('#d-img').alt=w.alt;$('#d-titre').textContent=w.titre;$('#d-note').textContent=w.note;$('#d-prix').textContent=price(w);$('#d-buy').hidden=!!w.statut&&w.statut!=='vente';zoom.classList.remove('on');mark();if(!dlg.open){list=current===2?W.filter(x=>favs.includes(x.id)):W;dlg.showModal();}}
let list=W;
function slide(d){const a=list[(list.indexOf(shown)+d+list.length)%list.length];open(a);$('#d-img').animate([{opacity:0,transform:`translateX(${d*40}px)`},{opacity:1,transform:'none'}],{duration:calm?0:350,easing:'ease-out'});}
$$('[data-d]').forEach(b=>b.onclick=()=>slide(+b.dataset.d));
dlg.addEventListener('keydown',e=>{if(e.key==='ArrowLeft')slide(-1);if(e.key==='ArrowRight')slide(1);});
$('#d-buy').onclick=()=>{dlg.close();go(ids.indexOf('#contact'));$('#contact-form [name=message]').value=`Bonjour, je souhaite acheter « ${shown.titre} » ${price(shown)?' ('+price(shown)+')':''}.`;};
heart.onclick=()=>{
  favs=favs.includes(shown.id)?favs.filter(x=>x!==shown.id):[...favs,shown.id];
  try{localStorage.setItem('av-favoris',JSON.stringify(favs));}catch(e){}
  mark();renderFavs();
};
$('.close').onclick=()=>dlg.close();
dlg.addEventListener('click',e=>{if(e.target===dlg)dlg.close();});
$('#d-img').onclick=()=>zoom.classList.toggle('on');

const stage=$('#stage'), ring=$('#ring'); let step, positions=[];
const signedTurn=v=>((v%360+540)%360)-180;
function nearestCard(){
  return positions.reduce((best,p,i)=>Math.abs(signedTurn(p+angle))<Math.abs(signedTurn(positions[best]+angle))?i:best,0);
}
function snapCard(){if(positions.length)angle-=signedTurn(positions[nearestCard()]+angle);}
let angle=0, x0=null, a0=0, moved=false, radius=0;
function turn(){
  ring.style.transform=`translateZ(${-radius}px) rotateY(${angle}deg)`;
  const selected=nearestCard();
  [...ring.children].forEach((c,i)=>{
    const front=i===selected;
    c.classList.toggle('au-premier-plan',front);
    c.style.transform=`translateX(-50%) rotateY(${positions[i]??i*step}deg) translateZ(${radius+(front?8:0)}px) scale(${front?1.08:1})`;
  });
}
function layout(){
  const panel=stage.closest('.panel');
  const top=stage.getBoundingClientRect().top-panel.getBoundingClientRect().top+panel.scrollTop;
  const h=Math.max(panel.clientHeight-top-(innerHeight<520?70:108),190);
  const w=Math.round(Math.min((h-20)/(1.25*1.5),panel.clientWidth*.56,460));
  stage.style.setProperty('--w',w+'px'); stage.style.height=h+'px';
  const widths=[...ring.children].map(c=>(c.offsetWidth || w)+20);
  if(widths.length>=3){
    let lo=0, hi=Math.max(...widths)*widths.length;
    for(let n=0;n<40;n++){
      const r=(lo+hi)/2;
      if(widths.reduce((sum,v)=>sum+Math.atan(v/2/r),0)>Math.PI)lo=r;else hi=r;
    }
    radius=(lo+hi)/2;
    const half=widths.map(v=>Math.atan(v/2/radius)*180/Math.PI);
    positions=[0];
    for(let i=1;i<widths.length;i++)positions.push(positions[i-1]+half[i-1]+half[i]);
  }else{
    radius=Math.max(...widths,w);
    positions=widths.map((_,i)=>i*step);
  }
  turn();
}
function build(){
  step=360/(W.length||1); angle=0;
  ring.replaceChildren(...W.map((w,i)=>{
    const b=card(w,'Voir ');
    b.querySelector('img').addEventListener('load',layout,{once:true});
    const front=()=>((((positions[i]??i*step)+angle)%360+540)%360-180);
    b.onclick=()=>{ if(moved)return; const d=front(); if(Math.abs(d)<1)open(w); else{angle-=d;turn();} };
    b.onfocus=()=>{if(b.matches(':focus-visible')){angle-=front();turn();}stage.scrollLeft=0;};
    return b;
  }));
  layout();
}
stage.onpointerdown=e=>{x0=e.clientX;a0=angle;moved=false;};
stage.onpointermove=e=>{
  if(x0===null)return;
  const dx=e.clientX-x0;
  if(!moved&&Math.abs(dx)>6){moved=true;stage.setPointerCapture(e.pointerId);ring.style.transition='none';}
  if(moved){angle=a0+dx*.35;turn();}
};
stage.onpointerup=stage.onpointercancel=()=>{x0=null;ring.style.transition='';snapCard();turn();};
let rest;
stage.addEventListener('wheel',e=>{
  if(Math.abs(e.deltaX)<=Math.abs(e.deltaY))return;
  e.preventDefault();
  ring.style.transition='none'; angle-=e.deltaX*.25; turn();
  clearTimeout(rest);
  rest=setTimeout(()=>{ring.style.transition='';snapCard();turn();},140);
},{passive:false});
$$('[data-turn]').forEach(b=>b.onclick=()=>{
  if(!positions.length)return;
  const i=nearestCard(), next=(i+Number(b.dataset.turn)+positions.length)%positions.length;
  angle-=signedTurn(positions[next]+angle);turn();
});
addEventListener('resize',layout);

$$('[name=via]').forEach(r=>r.onchange=()=>['email','tel'].forEach(n=>{
  const c=$(`#contact-form [name=${n}]`), on=n===r.value;
  c.disabled=!on; c.required=on; c.parentElement.hidden=!on; if(!on)c.value='';
}));
$('#contact-form').addEventListener('submit',e=>{
  e.preventDefault();
  const d=new FormData(e.target), out=$('#form-status');
  const texte=`${d.get('message')}\n\n${d.get('nom')}\n${d.get('email')||d.get('tel')||''}`;
  if(social.mail){location.href=`mailto:${encodeURIComponent(social.mail).replace('%40','@')}?subject=${encodeURIComponent('Message depuis le site')}&body=${encodeURIComponent(texte)}`;out.textContent='Votre messagerie s’ouvre : appuyez sur Envoyer pour transmettre le message.';}
  else if(social.tel){location.href=`sms:${social.tel.replace(/[^0-9+]/g,'')}?&body=${encodeURIComponent(texte)}`;out.textContent='Votre application SMS s’ouvre : appuyez sur Envoyer.';}
  else out.textContent='L’envoi du message est actuellement indisponible.';
});
$('#year').textContent=new Date().getFullYear();
const dot=document.createElement('i'); dot.className='dot'; dot.setAttribute('aria-hidden','true'); bar.prepend(dot);
let lastY=null;
function place(){
  const a=links[current]; if(!a)return;
  const y=a.offsetTop, h=a.offsetHeight, from=lastY; lastY=y;
  Object.assign(dot.style,{width:a.offsetWidth+'px',height:h+'px',transform:`translate(${a.offsetLeft}px,${y}px)`});
  if(from===null||from===y||calm)return;
  const x=a.offsetLeft, d=Math.abs(y-from);
  dot.animate([{transform:`translate(${x}px,${from}px)`,height:h+'px'},{transform:`translate(${x}px,${Math.min(y,from)+d*.1}px)`,height:h+d*.8+'px',offset:.5},{transform:`translate(${x}px,${y}px)`,height:h+'px'}],{duration:650,easing:'ease-in-out'});
}
new MutationObserver(place).observe(bar,{subtree:true,attributeFilter:['aria-current','class']});
const ro=new ResizeObserver(place); ro.observe(bar); links.forEach(a=>ro.observe(a));
const heroImg=$('.hero-art img');
const URL_='https://oqcwwmtohlrbyecnffkc.supabase.co', KEY='sb_publishable_RPy7fXBgHDpGfY8hbuSa0A_UzTUM-_z';
let social={}, hero=null, photo=null, session=null, loaded=false;
const say=t=>$('#saved').textContent=t;

async function api(path,{body,headers={},method}={},retry=true){
  const raw=body instanceof Blob;
  const r=await fetch(URL_+path,{method:method||(body?'POST':'GET'),body:body&&!raw?JSON.stringify(body):body,
    headers:{apikey:KEY,...(session?{Authorization:'Bearer '+session.access_token}:{}),...(body?{'Content-Type':raw?body.type:'application/json'}:{}),...headers}});
  if(r.status===401&&retry&&session){
    session=await api('/auth/v1/token?grant_type=refresh_token',{body:{refresh_token:session.refresh_token}},false);
    keep();
    return api(path,{body,headers,method},false);
  }
  const t=await r.text(); let d=null; try{d=JSON.parse(t);}catch(e){}
  if(!r.ok){const err=new Error(d?.msg||d?.message||d?.error_description||r.status);err.code=d?.error_code||d?.code;throw err;}
  return d;
}
let queue=Promise.resolve();
function save(){
  if(!loaded){say('Liste en ligne non chargée : rechargez la page avant de modifier.');return;}
  say('Enregistrement…');
  queue=queue.then(async()=>{
    try{await api('/rest/v1/site',{body:{id:1,data:{W,hero,photo,social},updated_at:new Date().toISOString()},headers:{Prefer:'resolution=merge-duplicates'}});say('Enregistré en ligne.');}
    catch(e){say('Échec de l’enregistrement. Reconnectez-vous puis réessayez.');}
  });
}
async function shrink(file){
  const img=await createImageBitmap(file), k=Math.min(1,1600/Math.max(img.width,img.height));
  const c=document.createElement('canvas'); c.width=img.width*k; c.height=img.height*k;
  const x=c.getContext('2d'); x.fillStyle='#fff'; x.fillRect(0,0,c.width,c.height); x.drawImage(img,0,0,c.width,c.height);
  return new Promise(ok=>c.toBlob(ok,'image/jpeg',.85));
}
async function pick(input,done){
  const f=input.files[0]; if(!f)return;
  if(!loaded)return save();
  say('Envoi de l’image…');
  try{
    const name=crypto.randomUUID()+'.jpg';
    await api('/storage/v1/object/toiles/'+name,{body:await shrink(f)});
    done(URL_+'/storage/v1/object/public/toiles/'+name);
  }catch(e){say('Envoi impossible. Vérifiez le fichier et votre connexion.');return;}
  input.value=''; refresh(); save();
}
function refresh(){
  build(); renderFavs();
  $('#list').replaceChildren(...W.map(w=>{
    const li=document.createElement('li'), img=new Image(), t=document.createElement('input'), l=document.createElement('label'), f=document.createElement('input'), del=document.createElement('button');
    img.src=w.src; img.alt='';
    t.type='text'; t.value=w.titre; t.setAttribute('aria-label','Titre du tableau');
    t.onchange=()=>{w.titre=w.alt=t.value.trim()||'Sans titre';refresh();save();};
    l.className='button secondary'; l.textContent='Changer l’image';
    f.type='file'; f.accept='image/*'; f.hidden=true; l.append(f);
    f.onchange=()=>pick(f,src=>{w.src=src;w.note='';w.alt=w.titre;});
    del.type='button'; del.className='button secondary'; del.textContent='Supprimer';
    del.onclick=()=>{ if(del.textContent==='Supprimer'){del.textContent='Confirmer';return;} W=W.filter(x=>x!==w);refresh();save(); };
    const px=document.createElement('input'), st=document.createElement('select');
    px.type='text'; px.maxLength=40; px.value=w.prix||''; px.placeholder='Prix'; px.setAttribute('aria-label','Prix');
    px.onchange=()=>{w.prix=px.value;refresh();save();};
    st.append(new Option('À vendre','vente'),new Option('Réservé','reserve'),new Option('Vendu','vendu')); st.value=w.statut||'vente'; st.setAttribute('aria-label','Statut');
    st.onchange=()=>{w.statut=st.value;refresh();save();};
    li.append(img,t,px,st,l,del); return li;
  }));
}
$('#add').onchange=e=>pick(e.target,src=>{const titre=`Tableau n°${W.length+1}`;W.push({id:'t'+Date.now(),src,alt:titre,titre,note:''});});
$('#hero-file').onchange=e=>pick(e.target,src=>{hero=heroImg.src=src;});

function showPhoto(){const p=$('#c-photo');p.hidden=!photo;if(photo)p.src=photo;}
$('#photo-file').onchange=e=>pick(e.target,src=>{photo=src;showPhoto();});
const sites={insta:'instagram.com',fb:'facebook.com'};
function valid(u,d){try{const x=new URL(u);return x.protocol==='https:'&&(x.hostname===d||x.hostname.endsWith('.'+d));}catch(e){return false;}}
function showLinks(){for(const k in sites){const a=$('#l-'+k), u=social[k]||'', ok=valid(u,sites[k]);a.hidden=!ok;ok?a.href=u:a.removeAttribute('href');$('#u-'+k).value=u;}
  for(const [k,pre] of [['mail','mailto:'],['tel','tel:']]){const a=$('#l-'+k), v=social[k]||'';a.hidden=!v;a.textContent=v;v?a.href=pre+(k==='tel'?v.replace(/[^0-9+]/g,''):v):a.removeAttribute('href');$('#u-'+k).value=v;}
}
$('#u-save').onclick=()=>{
  const m=$('#u-msg'), next={};
  for(const k in sites){const u=$('#u-'+k).value.trim();if(u&&!valid(u,sites[k])){m.textContent=`Lien refusé : il doit commencer par https:// et mener à ${sites[k]}.`;return;}next[k]=u;}
  const mel=$('#u-mail'), num=$('#u-tel').value.trim();
  if(!mel.checkValidity()||(num&&!/^[0-9 +().-]{8,20}$/.test(num))){m.textContent='E-mail ou téléphone non valide.';return;}
  next.mail=mel.value.trim();next.tel=num;
  if(!loaded){m.textContent='Site non chargé : rechargez la page.';return;}
  social=next;showLinks();save();m.textContent='Enregistrement…';queue.then(()=>m.textContent=$('#saved').textContent);
};
const auth=$('#auth'), mode=$('#mode'), menu=$('#menu');
let user=null, admin=false, task='login';
function show(on){mode.checked=on;document.body.classList.toggle('admin',on);$('#who').textContent=user?'Connecté : '+user:'';layout();}
function account(){
  $('#m-who').textContent=user?user+(admin?' · admin':' · visiteur'):'Non connecté';
  $('#m-out').hidden=!!user; $('#m-in').hidden=!user; $('#m-admin').hidden=!admin;
  $('#avatar').classList.toggle('on',!!user);
}
function keep(){try{session?sessionStorage.setItem('av-session',session.refresh_token):sessionStorage.removeItem('av-session');}catch(e){}}
async function enter(){keep();admin=await api('/rest/v1/rpc/is_admin',{body:{}});user=session.user.email;account();}
function ask(t){
  task=t; menu.hidePopover(); $('#au-form').reset(); $('#au-msg').textContent='';
  const [title,action]={login:['Connexion','Se connecter'],create:['Créer un compte','Créer'],pass:['Nouveau mot de passe','Enregistrer']}[t];
  $('#au-titre').textContent=title; $('#au-form .button').textContent=action;
  $('#au-mail').disabled=t==='pass'; $('#au-mail').parentElement.hidden=t==='pass';
  $('#au-pass').autocomplete=t==='login'?'current-password':'new-password';
  auth.showModal();
  const a=$('#avatar').getBoundingClientRect(), r=auth.getBoundingClientRect();
  auth.animate([{opacity:0,transform:`translate(${a.x+a.width/2-r.x-r.width/2}px,${a.y+a.height/2-r.y-r.height/2}px) scale(.08)`},{opacity:1,transform:'none'}],{duration:calm?0:450,easing:'cubic-bezier(.2,.8,.2,1)'});
}
$('#m-login').onclick=()=>ask('login');
$('#m-create').onclick=()=>ask('create');
$('#m-pass').onclick=()=>ask('pass');
mode.onchange=()=>show(admin&&mode.checked);
$('#au-form').onsubmit=async e=>{
  e.preventDefault(); const msg=$('#au-msg'); msg.textContent='Un instant…';
  const creds={email:$('#au-mail').value.trim().toLowerCase(),password:$('#au-pass').value};
  try{
    if(task==='create'){await api('/auth/v1/signup',{body:creds});msg.textContent='Confirmez avec l’e-mail reçu, puis connectez-vous.';}
    else if(task==='pass'){await api('/auth/v1/user',{method:'PUT',body:{password:creds.password}});msg.textContent='Mot de passe modifié.';}
    else{session=await api('/auth/v1/token?grant_type=password',{body:creds});await enter();auth.close();if(admin)show(true);}
  }catch(err){msg.textContent=err.code==='email_not_confirmed'?'Confirmez d’abord votre adresse avec l’e-mail reçu.':task==='login'?'Connexion impossible : vérifiez l’e-mail et le mot de passe.':'Impossible : '+err.message;}
};
try{localStorage.removeItem('av-session');}catch(e){}
(async()=>{
  let t; try{t=sessionStorage.getItem('av-session');}catch(e){}
  if(!t)return;
  try{session=await api('/auth/v1/token?grant_type=refresh_token',{body:{refresh_token:t}});await enter();}
  catch(e){session=null;keep();}
})();
$('#au-cancel').onclick=()=>auth.close();
$('#new-admin').onclick=async()=>{
  const f=$('#new-mail'), email=f.value.trim().toLowerCase(); if(!email||!f.checkValidity()){say('Saisissez un e-mail valide.');return;}
  try{await api('/rest/v1/admins',{body:{email}});f.value='';say(email+' est autorisé. Cette personne doit maintenant créer son compte.');}
  catch(e){say(e.code==='23505'?'Cet e-mail est déjà autorisé.':'Ajout impossible.');}
};
$('#logout').onclick=async()=>{try{await api('/auth/v1/logout',{method:'POST'});}catch(e){}session=null;user=null;admin=false;keep();account();show(false);menu.hidePopover();};
refresh();
(async()=>{
  try{
    const d=(await api('/rest/v1/site?id=eq.1&select=data'))[0]?.data;
    loaded=true;
    if(d){W=d.W;hero=d.hero;photo=d.photo;social=d.social||{};showLinks();if(hero)heroImg.src=hero;showPhoto();refresh();}
  }catch(e){say('Liste en ligne indisponible.');}
})();
const home=$('#accueil');
pager.addEventListener('scroll',()=>{home.style.transform=calm?'':`translateY(${Math.min(pager.scrollTop,pager.clientHeight)*.5}px)`;},{passive:true});
$$('.hero .actions a,.tabs a[href="#accueil"],.tabs a[href="#oeuvres"],.tabs a[href="#contact"]').forEach(el=>el.addEventListener('pointerdown',e=>{
  if(calm)return; const r=el.getBoundingClientRect(), o=document.createElement('i'); o.className='onde';
  o.style.left=e.clientX-r.left+'px'; o.style.top=e.clientY-r.top+'px'; el.append(o); setTimeout(()=>o.remove(),600);
}));
go(start,false);active(start);
</script>
</body>
</html>
