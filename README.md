
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Gustavo Ventura | Portfólio</title>
<meta name="description" content="Portfólio profissional de Gustavo Ventura.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;500;600&family=Source+Sans+3:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#0a0a0f; --surface:#111118; --line:#23232e; --text:#e8e8ee; --muted:#9a9aa8;
  --accent:#6ec6d8; --accent-dim:rgba(110,198,216,.14);
  --head:"Outfit",system-ui,sans-serif; --body:"Source Sans 3",system-ui,sans-serif;
  --wrap:1080px;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:80px}
body{background:var(--bg);color:var(--text);font:400 1.0625rem/1.65 var(--body);-webkit-font-smoothing:antialiased}
a{color:inherit;text-decoration:none}
:focus-visible{outline:2px solid var(--accent);outline-offset:3px;border-radius:4px}
.wrap{width:min(var(--wrap),100% - 2.5rem);margin-inline:auto}
section{padding:6.5rem 0}
h1,h2,h3{font-family:var(--head);font-weight:500;line-height:1.1;letter-spacing:-.02em}
h2{font-size:clamp(1.8rem,4vw,2.5rem);margin-bottom:2.5rem}

/* Navbar */
nav{position:fixed;inset:0 0 auto;z-index:10;transition:background .3s,border-color .3s,backdrop-filter .3s;border-bottom:1px solid transparent}
nav.scrolled{background:rgba(10,10,15,.72);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);border-color:var(--line)}
nav .wrap{display:flex;justify-content:space-between;align-items:center;height:68px}
.logo{font-family:var(--head);font-weight:600;font-size:1.15rem;letter-spacing:-.01em}
.links{display:flex;gap:1.75rem;font-size:.95rem;color:var(--muted)}
.links a{transition:color .2s}.links a:hover{color:var(--text)}
@media(max-width:620px){.links{gap:1rem;font-size:.88rem}.links a:nth-child(n+4){display:none}}

/* Hero */
.hero{min-height:100svh;display:flex;align-items:center;padding:7rem 0 5rem;position:relative;overflow:hidden}
.hero::before{content:"";position:absolute;inset:0;background-image:linear-gradient(var(--line) 1px,transparent 1px),linear-gradient(90deg,var(--line) 1px,transparent 1px);background-size:64px 64px;opacity:.35;mask-image:radial-gradient(ellipse 70% 60% at 75% 40%,#000 0,transparent 75%);-webkit-mask-image:radial-gradient(ellipse 70% 60% at 75% 40%,#000 0,transparent 75%)}
.hero .wrap{position:relative}
.hero h1{font-size:clamp(3rem,10vw,7rem);font-weight:300;letter-spacing:-.045em;max-width:12ch}
.role{margin-top:1.5rem;font-family:var(--head);font-size:clamp(1.1rem,2.4vw,1.45rem);color:var(--accent)}
.lead{margin-top:1.25rem;max-width:58ch;color:var(--muted);font-size:1.15rem}
.cta{display:flex;flex-wrap:wrap;gap:.8rem;margin-top:2.5rem}
.btn{display:inline-flex;align-items:center;gap:.5rem;padding:.8rem 1.4rem;border-radius:8px;border:1px solid var(--line);font-weight:600;font-size:.98rem;transition:transform .2s,border-color .2s,background .2s,color .2s}
.btn svg{width:18px;height:18px;fill:currentColor}
.btn:hover{border-color:var(--accent);transform:translateY(-2px)}
.btn.primary{background:var(--accent);border-color:var(--accent);color:#06161a}
.btn.primary:hover{background:#8ad6e5}

/* Sobre */
.about{display:grid;gap:3rem;grid-template-columns:1fr}
@media(min-width:860px){.about{grid-template-columns:1.2fr 1fr;gap:5rem}}
.about p{color:var(--muted);max-width:62ch}.about p+p{margin-top:1rem}
.skills h3{font-size:1.1rem;margin-bottom:1rem;color:var(--text)}
.tags{display:flex;flex-wrap:wrap;gap:.5rem}
.tag{padding:.35rem .8rem;border-radius:999px;background:var(--accent-dim);border:1px solid rgba(110,198,216,.25);color:var(--accent);font-size:.9rem;transition:background .2s}
.tag:hover{background:rgba(110,198,216,.24)}

/* Projetos */
.grid{display:grid;gap:1.25rem;grid-template-columns:repeat(auto-fill,minmax(min(100%,320px),1fr))}
.card{--c:var(--accent);position:relative;display:flex;flex-direction:column;background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:1.6rem 1.6rem 1.4rem 1.9rem;overflow:hidden;transition:transform .25s,border-color .25s,box-shadow .25s}
.card::before{content:"";position:absolute;left:0;top:0;bottom:0;width:4px;background:var(--c)}
.card::after{content:"";position:absolute;inset:0;background:radial-gradient(400px circle at 100% 0,color-mix(in srgb,var(--c) 14%,transparent),transparent 60%);opacity:0;transition:opacity .3s;pointer-events:none}
.card:hover{transform:translateY(-4px);border-color:color-mix(in srgb,var(--c) 60%,var(--line));box-shadow:0 14px 40px -18px color-mix(in srgb,var(--c) 55%,transparent)}
.card:hover::after{opacity:1}
.card-top{display:flex;align-items:center;gap:.6rem;margin-bottom:1rem;color:var(--muted);font-size:.9rem}
.dot{width:10px;height:10px;border-radius:50%;background:var(--c)}
.card h3{font-size:1.35rem;margin-bottom:.6rem}
.card p{color:var(--muted);font-size:1rem;flex:1}
.card .tags{margin-top:1.2rem}
.card .tag{background:transparent;border-color:var(--line);color:var(--muted);font-size:.82rem;padding:.2rem .65rem}
.repo{margin-top:1.2rem;font-weight:600;font-size:.95rem;color:var(--c)}
.repo::after{content:"";position:absolute;inset:0}

/* Experiência */
.timeline{border-left:1px solid var(--line);margin-left:.4rem}
.job{position:relative;padding:0 0 2.6rem 2rem}
.job:last-child{padding-bottom:0}
.job::before{content:"";position:absolute;left:-5px;top:.55rem;width:9px;height:9px;border-radius:50%;background:var(--bg);border:2px solid var(--accent)}
.job h3{font-size:1.2rem}
.job .meta{color:var(--accent);font-size:.95rem;margin:.2rem 0 .6rem}
.job p{color:var(--muted);max-width:64ch}

/* Contato */
.contact{border-top:1px solid var(--line);padding:6rem 0 3rem}
.contact h2{max-width:16ch;margin-bottom:1.2rem}
.contact p{color:var(--muted);max-width:52ch}
.foot{margin-top:4rem;color:var(--muted);font-size:.88rem}

/* Entrada: um único movimento no hero, revelação suave nas demais seções */
.hero .wrap>*{opacity:0;transform:translateY(14px);animation:in .8s cubic-bezier(.2,.7,.2,1) forwards}
.hero .wrap>*:nth-child(2){animation-delay:.12s}.hero .wrap>*:nth-child(3){animation-delay:.24s}.hero .wrap>*:nth-child(4){animation-delay:.36s}
@keyframes in{to{opacity:1;transform:none}}
.reveal{opacity:0;transform:translateY(18px);transition:opacity .7s ease,transform .7s ease}
.reveal.on{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{animation:none!important;transition:none!important}.reveal,.hero .wrap>*{opacity:1;transform:none}}
</style>
</head>
<body>

<nav id="nav">
  <div class="wrap">
    <a class="logo" href="#topo" id="logo"></a>
    <div class="links">
      <a href="#sobre">Sobre</a><a href="#projetos">Projetos</a><a href="#experiencia">Experiência</a><a href="#contato">Contato</a>
    </div>
  </div>
</nav>

<main id="topo">
  <header class="hero">
    <div class="wrap">
      <h1 id="name"></h1>
      <p class="role" id="role"></p>
      <p class="lead" id="summary"></p>
      <div class="cta">
        <a class="btn primary" href="#projetos">Ver projetos</a>
        <a class="btn" id="btn-in" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4.98 3.5a2.5 2.5 0 1 1 0 5 2.5 2.5 0 0 1 0-5ZM3 9.75h4V21H3V9.75Zm6.5 0h3.8v1.6h.06c.53-1 1.82-2.06 3.75-2.06 4 0 4.74 2.64 4.74 6.07V21h-4v-5.1c0-1.22-.02-2.78-1.7-2.78-1.7 0-1.96 1.33-1.96 2.7V21h-4V9.75Z"/></svg>LinkedIn
        </a>
        <a class="btn" id="btn-gh" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2a10 10 0 0 0-3.16 19.5c.5.1.68-.22.68-.48v-1.7c-2.78.6-3.37-1.34-3.37-1.34-.45-1.16-1.1-1.47-1.1-1.47-.9-.62.07-.6.07-.6 1 .07 1.53 1.03 1.53 1.03.9 1.52 2.34 1.08 2.9.83.09-.65.35-1.08.63-1.33-2.22-.25-4.55-1.11-4.55-4.94 0-1.1.39-1.99 1.03-2.69-.1-.25-.45-1.27.1-2.65 0 0 .84-.27 2.75 1.02a9.5 9.5 0 0 1 5 0c1.9-1.29 2.74-1.02 2.74-1.02.55 1.38.2 2.4.1 2.65.64.7 1.03 1.6 1.03 2.69 0 3.84-2.34 4.69-4.57 4.94.36.31.68.92.68 1.85v2.74c0 .27.18.58.69.48A10 10 0 0 0 12 2Z"/></svg>GitHub
        </a>
      </div>
    </div>
  </header>

  <section id="sobre">
    <div class="wrap reveal">
      <h2>Sobre mim</h2>
      <div class="about">
        <div id="about-text"></div>
        <div class="skills"><h3>Competências</h3><div class="tags" id="skills"></div></div>
      </div>
    </div>
  </section>

  <section id="projetos">
    <div class="wrap reveal">
      <h2>Projetos</h2>
      <div class="grid" id="projects"></div>
    </div>
  </section>

  <section id="experiencia">
    <div class="wrap reveal">
      <h2>Experiência profissional</h2>
      <div class="timeline" id="jobs"></div>
    </div>
  </section>
</main>

<footer class="contact" id="contato">
  <div class="wrap reveal">
    <h2 id="closing-title"></h2>
    <p id="closing-text"></p>
    <div class="cta">
      <a class="btn primary" id="btn-mail" hidden></a>
      <a class="btn" id="f-in" target="_blank" rel="noopener">LinkedIn</a>
      <a class="btn" id="f-gh" target="_blank" rel="noopener">GitHub</a>
    </div>
    <p class="foot" id="foot"></p>
  </div>
</footer>

<script>
/* ============================================================
   DADOS DO PORTFÓLIO — edite apenas este bloco.
   Os textos entre colchetes são provisórios: o LinkedIn bloqueia
   leitura automática e nenhum link do GitHub foi informado.
   ============================================================ */
const DATA = {
  name: "Gustavo Ventura",
  role: "[Seu título profissional]",
  summary: "[Resumo de 2 a 3 linhas sobre o que você faz, com quais dados e para resolver quais problemas.]",
  linkedin: "https://www.linkedin.com/in/gustavo-ventura-8435392b7/",
  github: "https://github.com/SEU-USUARIO",
  email: "",
  about: [
    "[Parágrafo 1: sua trajetória e o tipo de problema em que você é mais útil.]",
    "[Parágrafo 2: como você trabalha, o que busca e o que está aprendendo agora.]"
  ],
  skills: ["Python", "SQL", "[Ferramenta]", "[Framework]", "[Cloud]"],
  projects: [
    { name: "[nome-do-repositorio-1]", lang: "Python", url: "https://github.com/SEU-USUARIO/repositorio-1",
      desc: "[O que o projeto faz e qual problema resolve.]", stack: ["Python", "[Lib]"] },
    { name: "[nome-do-repositorio-2]", lang: "SQL", url: "https://github.com/SEU-USUARIO/repositorio-2",
      desc: "[O que o projeto faz e qual problema resolve.]", stack: ["SQL", "[Banco]"] },
    { name: "[nome-do-repositorio-3]", lang: "JavaScript", url: "https://github.com/SEU-USUARIO/repositorio-3",
      desc: "[O que o projeto faz e qual problema resolve.]", stack: ["JavaScript", "[Lib]"] }
  ],
  jobs: [
    { title: "[Cargo]", company: "[Empresa]", period: "[Ano] – Atual", desc: "[Resultado concreto do seu trabalho, em uma ou duas frases.]" },
    { title: "[Cargo]", company: "[Empresa]", period: "[Ano] – [Ano]", desc: "[Resultado concreto do seu trabalho, em uma ou duas frases.]" }
  ],
  closingTitle: "Vamos conversar sobre dados.",
  closingText: "Estou aberto a conversas sobre projetos, vagas e colaborações. Escreva por e-mail ou pelo LinkedIn."
};

/* Cor de personalidade por linguagem principal */
const LANG = {
  Python:"#4b8bbe", SQL:"#e38c00", JavaScript:"#f0db4f", TypeScript:"#3d7dd8", Java:"#e4694f",
  Scala:"#dc4a4a", "Jupyter Notebook":"#f37726", R:"#2a7fc1", Go:"#00add8", Shell:"#6fc276",
  HTML:"#e8663a", CSS:"#8a63d2", "C#":"#7a5ac8", Rust:"#d98c5f"
};

const $ = id => document.getElementById(id);
const el = (tag, cls, text) => { const e = document.createElement(tag); if (cls) e.className = cls; if (text) e.textContent = text; return e; };

document.title = DATA.name + " | Portfólio";
$("logo").textContent = DATA.name;
$("name").textContent = DATA.name;
$("role").textContent = DATA.role;
$("summary").textContent = DATA.summary;
["btn-in","f-in"].forEach(i => $(i).href = DATA.linkedin);
["btn-gh","f-gh"].forEach(i => $(i).href = DATA.github);
$("closing-title").textContent = DATA.closingTitle;
$("closing-text").textContent = DATA.closingText;
$("foot").textContent = "© " + new Date().getFullYear() + " " + DATA.name;
if (DATA.email) { const m = $("btn-mail"); m.hidden = false; m.href = "mailto:" + DATA.email; m.textContent = DATA.email; }

DATA.about.forEach(t => $("about-text").appendChild(el("p", "", t)));
DATA.skills.forEach(s => $("skills").appendChild(el("span", "tag", s)));

DATA.projects.forEach(p => {
  const card = el("article", "card");
  card.style.setProperty("--c", LANG[p.lang] || "var(--accent)");
  const top = el("div", "card-top"); top.append(el("span", "dot"), el("span", "", p.lang));
  const tags = el("div", "tags"); p.stack.forEach(s => tags.appendChild(el("span", "tag", s)));
  const link = el("a", "repo", "Ver repositório no GitHub");
  link.href = p.url; link.target = "_blank"; link.rel = "noopener";
  card.append(top, el("h3", "", p.name), el("p", "", p.desc), tags, link);
  $("projects").appendChild(card);
});

DATA.jobs.forEach(j => {
  const d = el("article", "job");
  d.append(el("h3", "", j.title), el("p", "meta", j.company + ", " + j.period), el("p", "", j.desc));
  $("jobs").appendChild(d);
});

/* Navbar com blur ao rolar */
const nav = $("nav");
const onScroll = () => nav.classList.toggle("scrolled", scrollY > 24);
addEventListener("scroll", onScroll, { passive: true }); onScroll();

/* Revelação ao rolar */
const io = new IntersectionObserver(es => es.forEach(e => { if (e.isIntersecting) { e.target.classList.add("on"); io.unobserve(e.target); } }), { threshold: .12 });
document.querySelectorAll(".reveal").forEach(n => io.observe(n));
</script>
</body>
</html>
