<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Geisy Ateliê Bolos | Cardápio de Natal</title>
<meta name="description" content="Cardápio natalino do Geisy Ateliê Bolos. Atelier de confeitaria fina, encomendas exclusivas.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;600&family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,400;1,500;1,600&family=Jost:wght@400;500&family=Pinyon+Script&display=swap" rel="stylesheet">
<style>
  /* Conceito: noite de Natal. Fundo verde-pinheiro escuro, dourado da marca,
     janelas em arco para as fotos, como vitrines de um atelier. */
  :root {
    --bg: #0a1812;
    --bg-2: #10241b;
    --card: #132a20;
    --gold: #d6b06a;
    --gold-soft: #ecd7a6;
    --cream: #f7eedc;
    --muted: #b5c2b4;
    --berry: #9b2335;
    --line: rgba(214, 176, 106, .28);
    --display: "Cormorant Garamond", Georgia, "Times New Roman", serif;
    --script: "Pinyon Script", "Snell Roundhand", "Brush Script MT", cursive;
    --caps: "Cinzel", "Trajan Pro", Georgia, serif;
    --red: #e0364a;
    --green: #3fae6a;
    --body: "Jost", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    color-scheme: dark;
  }

  * { box-sizing: border-box; margin: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--bg);
    color: var(--cream);
    font-family: var(--body);
    font-size: 1rem;
    line-height: 1.6;
    padding-left: max(16px, env(safe-area-inset-left, 0px));
    padding-right: max(16px, env(safe-area-inset-right, 0px));
    overflow-x: hidden;
    background-image:
      radial-gradient(ellipse 80% 40% at 50% 0%, rgba(214,176,106,.12), transparent 70%),
      linear-gradient(180deg, var(--bg) 0%, var(--bg-2) 100%);
    background-attachment: scroll;
  }
  img { max-width: 100%; display: block; }
  a { color: inherit; }
  :focus-visible { outline: 2px solid var(--gold); outline-offset: 3px; }

  .wrap { width: 100%; max-width: 1120px; margin-inline: auto; }

  /* Neve: poucos elementos, só transform, leve em qualquer celular */
  .neve { position: fixed; inset: 0; pointer-events: none; overflow: hidden; z-index: 5; }
  .neve i {
    position: absolute; top: -12px; left: var(--x);
    width: var(--s); height: var(--s); border-radius: 50%;
    background: #fff; opacity: .75;
    animation: cair var(--d) linear var(--a) infinite;
  }
  @keyframes cair {
    from { transform: translate3d(0, -5vh, 0); }
    50%  { transform: translate3d(18px, 55vh, 0); }
    to   { transform: translate3d(-8px, 108vh, 0); }
  }

  /* Topo */
  .hero { text-align: center; padding-block: 3.5rem 2.5rem; }
  .logo {
    width: 116px; height: 116px; margin: 0 auto 1.4rem;
    border-radius: 50%; border: 1px solid var(--line);
    background: #000; display: grid; place-items: center; overflow: hidden; position: relative;
  }
  .logo img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
  .logo span { font-family: var(--display); font-size: 2.2rem; color: var(--gold); letter-spacing: .04em; }
  .selo {
    font-family: var(--caps); font-weight: 500;
    font-size: .8rem; letter-spacing: .32em; text-transform: uppercase; color: var(--gold);
  }
  h1 { margin-top: 1.1rem; font-weight: 400; }
  .h1-top {
    display: block; font-family: var(--caps); font-weight: 500; text-transform: uppercase;
    font-size: clamp(1rem, 3.6vw, 1.5rem); letter-spacing: .34em; color: var(--cream);
    padding-left: .34em; /* compensa o espaçamento da última letra */
  }
  .h1-script {
    display: block; font-family: var(--script); font-weight: 400;
    font-size: clamp(5.2rem, 24vw, 10rem); line-height: 1.05; padding: .02em .1em .12em;
    color: var(--gold);
    background: linear-gradient(180deg, #f7e6b4 0%, #d6b06a 55%, #b88a3e 100%);
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .sub {
    max-width: 34rem; margin: .6rem auto 0; color: var(--cream);
    font-family: var(--display); font-style: italic; font-weight: 500;
    font-size: clamp(1.25rem, 4vw, 1.6rem); line-height: 1.35; text-wrap: balance;
  }

  /* Pisca-pisca no topo */
  .luzes { position: relative; display: flex; justify-content: space-between; height: 38px; padding-inline: 6px; }
  .luzes::before {
    content: ""; position: absolute; left: 0; right: 0; top: 0; height: 2px;
    background: rgba(214,176,106,.5);
  }
  .luzes i {
    position: relative; display: block; width: 10px; height: 15px; margin-top: 7px;
    border-radius: 50% 50% 50% 50% / 38% 38% 62% 62%;
    background: var(--c, var(--red)); box-shadow: 0 0 12px 1px var(--c, var(--red));
    animation: piscar 2.6s ease-in-out infinite;
  }
  .luzes i::before {
    content: ""; position: absolute; left: 50%; top: -7px; width: 2px; height: 7px;
    background: rgba(214,176,106,.5); transform: translateX(-50%);
  }
  .luzes i:nth-child(3n+1) { --c: var(--red); }
  .luzes i:nth-child(3n+2) { --c: var(--gold); animation-delay: -.9s; }
  .luzes i:nth-child(3n)   { --c: var(--green); animation-delay: -1.7s; }
  .luzes i:nth-child(even) { margin-top: 13px; }
  @keyframes piscar { 0%, 100% { opacity: 1; } 50% { opacity: .38; } }

  /* Faixa de pinheiros */
  .floresta {
    height: 46px; margin-top: 2.2rem;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='88' height='46' viewBox='0 0 88 46'%3E%3Cpath d='M22 2 L34 20 H28 L38 34 H26 V44 H18 V34 H6 L16 20 H10 Z' fill='%23183f2f'/%3E%3Cg transform='translate(66 12) scale(.7) translate(-22 0)'%3E%3Cpath d='M22 2 L34 20 H28 L38 34 H26 V44 H18 V34 H6 L16 20 H10 Z' fill='%23123325'/%3E%3C/g%3E%3C/svg%3E");
    background-repeat: repeat-x; background-position: center bottom;
    -webkit-mask-image: linear-gradient(90deg, transparent, #000 18%, #000 82%, transparent);
    mask-image: linear-gradient(90deg, transparent, #000 18%, #000 82%, transparent);
  }
  .contagem {
    display: inline-block; margin-top: 1.6rem; padding: .45rem 1.1rem;
    border: 1px solid var(--line); border-radius: 999px;
    font-size: .9rem; color: var(--gold-soft);
  }
  .acoes { display: flex; flex-wrap: wrap; gap: .8rem; justify-content: center; margin-top: 1.8rem; }

  .btn {
    display: inline-flex; align-items: center; justify-content: center;
    padding: .8rem 1.5rem; border-radius: 999px; text-decoration: none;
    font-weight: 500; font-size: .95rem; letter-spacing: .02em;
    border: 1px solid var(--gold); transition: background .2s, color .2s, transform .2s;
  }
  .btn-ouro { background: var(--gold); color: #1a1408; }
  .btn-ouro:hover { background: var(--gold-soft); transform: translateY(-1px); }
  .btn-linha { color: var(--gold-soft); }
  .btn-linha:hover { background: rgba(214,176,106,.12); }

  /* Divisor */
  .fio { display: flex; align-items: center; gap: 1rem; color: var(--gold); margin-block: 1rem 2.4rem; }
  .fio::before, .fio::after { content: ""; flex: 1; height: 1px; background: var(--line); }

  h2 {
    font-family: var(--script); font-weight: 400; color: var(--gold-soft);
    font-size: clamp(3rem, 12vw, 4.8rem); line-height: 1.1; text-align: center; text-wrap: balance;
  }
  .intro {
    text-align: center; color: var(--muted); max-width: 34rem; margin: .4rem auto 0;
    font-family: var(--display); font-style: italic; font-weight: 500; font-size: 1.3rem; line-height: 1.4;
  }

  /* Cardápio */
  .grade {
    display: grid; gap: 2.2rem 1.6rem; margin-top: 2.4rem;
    grid-template-columns: repeat(auto-fill, minmax(min(100%, 260px), 1fr));
  }
  .bolo { display: flex; flex-direction: column; min-width: 0; }

  .foto {
    position: relative; aspect-ratio: 4 / 5; width: 100%;
    border-radius: 999px 999px 8px 8px;
    border: 1px solid var(--line); overflow: hidden;
    background:
      radial-gradient(circle at 50% 35%, rgba(214,176,106,.16), transparent 60%),
      var(--card);
  }
  .foto::after {   /* texto que aparece enquanto não há foto */
    content: "Sua foto aqui"; position: absolute; inset: 0; display: grid; place-items: center;
    font-family: var(--display); font-style: italic; font-size: 1.3rem; color: rgba(214,176,106,.55);
    padding-top: 22%;
  }
  .foto img { position: absolute; inset: 0; z-index: 1; width: 100%; height: 100%; object-fit: cover; }

  .info { padding: 1.1rem .4rem 0; display: flex; flex-direction: column; gap: .5rem; flex: 1; }
  .tag {
    align-self: flex-start; font-size: .68rem; letter-spacing: .16em; text-transform: uppercase;
    color: var(--cream); background: rgba(155,35,53,.6); border: 1px solid rgba(224,54,74,.55);
    padding: .22rem .75rem; border-radius: 999px;
  }
  h3 { font-family: var(--display); font-weight: 700; font-size: 1.75rem; line-height: 1.12; color: var(--gold-soft); }
  .bolo .foto { transition: box-shadow .25s, border-color .25s; }
  .bolo:hover .foto { border-color: var(--gold); box-shadow: 0 0 0 5px rgba(155,35,53,.3), 0 10px 30px rgba(0,0,0,.35); }
  .info p { color: var(--muted); font-size: .96rem; flex: 1; }
  .encomendar {
    align-self: flex-start; margin-top: .5rem; text-decoration: none; font-size: .9rem;
    color: var(--gold-soft); border-bottom: 1px solid var(--gold); padding-bottom: 2px;
    transition: color .2s, border-color .2s;
  }
  .encomendar:hover { color: #fff; border-color: #fff; }

  /* Rifas */
  .rifas {
    margin-block: 4.5rem 3rem; padding: 2.6rem 1.4rem; text-align: center;
    border: 1px solid var(--line); border-radius: 8px;
    background:
      radial-gradient(ellipse at 50% 0%, rgba(155,35,53,.38), transparent 70%),
      var(--card);
  }
  .rifas p { max-width: 30rem; margin: .8rem auto 1.6rem; color: var(--muted); }

  /* Rodapé */
  footer { text-align: center; padding-block: 1rem 3rem; color: var(--muted); font-size: .92rem; }
  footer .marca { font-family: var(--script); font-size: 2.6rem; line-height: 1.2; color: var(--gold-soft); }
  footer p + p { margin-top: .3rem; }
  footer a { color: var(--gold-soft); }

  @media (prefers-reduced-motion: reduce) {
    .neve { display: none; }
    .luzes i { animation: none; }
    html { scroll-behavior: auto; }
    .btn, .encomendar { transition: none; }
  }
</style>
</head>
<body>

<!-- Neve decorativa (leve). Para desligar, apague este bloco inteiro. -->
<div class="neve" aria-hidden="true">
  <i style="--x:4%;--s:4px;--d:14s;--a:-2s"></i><i style="--x:11%;--s:6px;--d:19s;--a:-9s"></i>
  <i style="--x:18%;--s:3px;--d:12s;--a:-5s"></i><i style="--x:26%;--s:5px;--d:17s;--a:-12s"></i>
  <i style="--x:33%;--s:4px;--d:15s;--a:-1s"></i><i style="--x:41%;--s:6px;--d:21s;--a:-14s"></i>
  <i style="--x:48%;--s:3px;--d:13s;--a:-7s"></i><i style="--x:55%;--s:5px;--d:18s;--a:-3s"></i>
  <i style="--x:62%;--s:4px;--d:16s;--a:-10s"></i><i style="--x:69%;--s:6px;--d:20s;--a:-6s"></i>
  <i style="--x:76%;--s:3px;--d:12s;--a:-11s"></i><i style="--x:83%;--s:5px;--d:17s;--a:-4s"></i>
  <i style="--x:90%;--s:4px;--d:15s;--a:-8s"></i><i style="--x:96%;--s:6px;--d:19s;--a:-13s"></i>
</div>

<main class="wrap">

  <!-- Pisca-pisca decorativo. Para tirar, apague este bloco. -->
  <div class="luzes" aria-hidden="true">
    <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
  </div>

  <header class="hero">
    <!-- LOGO: coloque o arquivo em fotos/logo.png. Enquanto não existir, aparece o monograma GAB. -->
    <div class="logo">
      <span>GAB</span>
      <img src="fotos/logo.png" alt="Logo Geisy Ateliê Bolos" onerror="this.remove()" style="position:absolute">
    </div>
    <p class="selo">Geisy Ateliê Bolos</p>
    <h1><span class="h1-top">Cardápio de</span><span class="h1-script">Natal</span></h1>
    <p class="sub">Atelier de confeitaria fina. Sabores que encantam, detalhes que impressionam.</p>
    <p class="contagem" id="contagem" hidden></p>
    <div class="acoes">
      <a class="btn btn-ouro" href="#cardapio">Ver os bolos</a>
      <a class="btn btn-linha" href="#rifas">Rifas de Natal</a>
    </div>
  </header>

  <div class="floresta" aria-hidden="true"></div>

  <div class="fio" aria-hidden="true">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M12 1l2.9 7.4L23 9.3l-6 5.2 1.9 8L12 18.2 5.1 22.5l1.9-8-6-5.2 8.1-.9z"/></svg>
  </div>

  <section id="cardapio" aria-labelledby="t-cardapio">
    <h2 id="t-cardapio">Encomendas exclusivas</h2>
    <p class="intro">Escolha o seu favorito e peça pelo WhatsApp. Também fazemos sob medida para a sua ceia.</p>

    <!--
      COMO TROCAR AS FOTOS
      1) Crie uma pasta chamada "fotos" ao lado deste arquivo.
      2) Salve cada foto lá (ex.: bolo1.jpg, bolo2.jpg...).
      3) Em cada bolo abaixo, o src já aponta para fotos/boloN.jpg. Só use o mesmo nome.
      Para trocar o nome do arquivo, edite o src="..." da tag <img>.
      Para editar nome ou descrição, altere os textos dentro de <h3> e <p>.
    -->
    <div class="grade">

      <article class="bolo">
        <div class="foto"><img src="fotos/bolo1.jpg" alt="Panetone Trufado" loading="lazy" onerror="this.remove()"></div>
        <div class="info">
          <span class="tag">Chocolate</span>
          <h3>Panetone Trufado</h3>
          <p>Massa macia e aromática de panetone, recheada com trufa cremosa de chocolate e finalizada com acabamento dourado. Perfeito para a mesa da ceia.</p>
          <a class="encomendar" href="https://wa.me/5549988123415?text=Ol%C3%A1!%20Vi%20o%20card%C3%A1pio%20de%20Natal%20e%20quero%20encomendar%3A%20Panetone%20Trufado" target="_blank" rel="noopener">Encomendar →</a>
        </div>
      </article>

      <article class="bolo">
        <div class="foto"><img src="fotos/bolo2.jpg" alt="Bolo Árvore de Natal" loading="lazy" onerror="this.remove()"></div>
        <div class="info">
          <span class="tag">Red velvet</span>
          <h3>Bolo Árvore de Natal</h3>
          <p>Red velvet úmido com creme de cream cheese e cobertura em tons de verde que forma uma árvore cheia de detalhes. Um clássico de festa.</p>
          <a class="encomendar" href="https://wa.me/5549988123415?text=Ol%C3%A1!%20Vi%20o%20card%C3%A1pio%20de%20Natal%20e%20quero%20encomendar%3A%20Bolo%20%C3%81rvore%20de%20Natal" target="_blank" rel="noopener">Encomendar →</a>
        </div>
      </article>

      <article class="bolo">
        <div class="foto"><img src="fotos/bolo3.jpg" alt="Bolo Floresta Nevada" loading="lazy" onerror="this.remove()"></div>
        <div class="info">
          <span class="tag">Coco e baunilha</span>
          <h3>Bolo Floresta Nevada</h3>
          <p>Massa branca de baunilha com recheio de coco cremoso e cobertura que lembra neve recém-caída, decorada com pinheirinhos.</p>
          <a class="encomendar" href="https://wa.me/5549988123415?text=Ol%C3%A1!%20Vi%20o%20card%C3%A1pio%20de%20Natal%20e%20quero%20encomendar%3A%20Bolo%20Floresta%20Nevada" target="_blank" rel="noopener">Encomendar →</a>
        </div>
      </article>

      <article class="bolo">
        <div class="foto"><img src="fotos/bolo4.jpg" alt="Naked Cake Vermelho" loading="lazy" onerror="this.remove()"></div>
        <div class="info">
          <span class="tag">Frutas vermelhas</span>
          <h3>Naked Cake Vermelho</h3>
          <p>Camadas de bolo de baunilha com creme leve, geleia de frutas vermelhas e frutas frescas por cima. Aparência rústica, sabor refinado.</p>
          <a class="encomendar" href="https://wa.me/5549988123415?text=Ol%C3%A1!%20Vi%20o%20card%C3%A1pio%20de%20Natal%20e%20quero%20encomendar%3A%20Naked%20Cake%20Vermelho" target="_blank" rel="noopener">Encomendar →</a>
        </div>
      </article>

      <article class="bolo">
        <div class="foto"><img src="fotos/bolo5.jpg" alt="Bolo Rena de Chocolate" loading="lazy" onerror="this.remove()"></div>
        <div class="info">
          <span class="tag">Chocolate intenso</span>
          <h3>Bolo Rena de Chocolate</h3>
          <p>Massa de chocolate bem molhadinha com brigadeiro cremoso e cobertura de ganache. A rena decorada deixa o bolo ainda mais divertido.</p>
          <a class="encomendar" href="https://wa.me/5549988123415?text=Ol%C3%A1!%20Vi%20o%20card%C3%A1pio%20de%20Natal%20e%20quero%20encomendar%3A%20Bolo%20Rena%20de%20Chocolate" target="_blank" rel="noopener">Encomendar →</a>
        </div>
      </article>

      <article class="bolo">
        <div class="foto"><img src="fotos/bolo6.jpg" alt="Bolo Pão de Mel Natalino" loading="lazy" onerror="this.remove()"></div>
        <div class="info">
          <span class="tag">Mel e especiarias</span>
          <h3>Bolo Pão de Mel Natalino</h3>
          <p>Massa especiada com mel, canela e gengibre, recheada com doce de leite e coberta com chocolate. Cheiro de Natal na cozinha.</p>
          <a class="encomendar" href="https://wa.me/5549988123415?text=Ol%C3%A1!%20Vi%20o%20card%C3%A1pio%20de%20Natal%20e%20quero%20encomendar%3A%20Bolo%20P%C3%A3o%20de%20Mel%20Natalino" target="_blank" rel="noopener">Encomendar →</a>
        </div>
      </article>

      <article class="bolo">
        <div class="foto"><img src="fotos/bolo7.jpg" alt="Bolo Estrela Dourada" loading="lazy" onerror="this.remove()"></div>
        <div class="info">
          <span class="tag">Leite Ninho</span>
          <h3>Bolo Estrela Dourada</h3>
          <p>Massa de leite Ninho com creme aveludado e geleia de damasco, coroado por uma estrela dourada. Delicado e elegante.</p>
          <a class="encomendar" href="https://wa.me/5549988123415?text=Ol%C3%A1!%20Vi%20o%20card%C3%A1pio%20de%20Natal%20e%20quero%20encomendar%3A%20Bolo%20Estrela%20Dourada" target="_blank" rel="noopener">Encomendar →</a>
        </div>
      </article>

      <article class="bolo">
        <div class="foto"><img src="fotos/bolo8.jpg" alt="Bolo Noite Feliz" loading="lazy" onerror="this.remove()"></div>
        <div class="info">
          <span class="tag">Nozes e caramelo</span>
          <h3>Bolo Noite Feliz</h3>
          <p>Bolo de nozes e frutas secas com toque de canela e calda de caramelo. Sabor de ceia em cada fatia.</p>
          <a class="encomendar" href="https://wa.me/5549988123415?text=Ol%C3%A1!%20Vi%20o%20card%C3%A1pio%20de%20Natal%20e%20quero%20encomendar%3A%20Bolo%20Noite%20Feliz" target="_blank" rel="noopener">Encomendar →</a>
        </div>
      </article>

    </div>
  </section>

  <section class="rifas" id="rifas" aria-labelledby="t-rifas">
    <h2 id="t-rifas">Rifas de Natal</h2>
    <p>Entre no nosso grupo do WhatsApp para participar das rifas e acompanhar os sorteios.</p>
    <a class="btn btn-ouro" href="https://chat.whatsapp.com/LJlEsFKKV8k53DobsaUcU1?s=cl&amp;p=i&amp;iam=2" target="_blank" rel="noopener">Entrar no grupo de rifas</a>
  </section>

</main>

<footer class="wrap">
  <p class="marca">Geisy Ateliê Bolos</p>
  <p>Atelier de confeitaria fina · Encomendas exclusivas</p>
  <p>Instagram: Geisy's delicious cakes</p>
  <p><a href="https://wa.me/5549988123415" target="_blank" rel="noopener">WhatsApp (49) 98812-3415</a></p>
</footer>

<script>
  // Contagem regressiva simples para o Natal
  (function () {
    var el = document.getElementById("contagem");
    if (!el) return;
    var hoje = new Date();
    hoje = new Date(hoje.getFullYear(), hoje.getMonth(), hoje.getDate());
    var natal = new Date(hoje.getFullYear(), 11, 25);
    var dias = Math.round((natal - hoje) / 86400000);
    if (dias < 0) return;
    el.textContent = dias === 0 ? "Hoje é Natal!" : dias === 1 ? "Falta 1 dia para o Natal" : "Faltam " + dias + " dias para o Natal";
    el.hidden = false;
  })();
</script>
</body>
</html>
