<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Otica Francine</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,700;1,500&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet" />

  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --azul: #2563EB; --azul-esc: #0D1B3E; --azul-claro: #EBF0FB;
      --branco: #FFFFFF; --cinza: #F5F8FF; --texto-mut: #5A6A8A;
      --borda: rgba(13,27,62,0.12);
      --serif: 'Playfair Display', Georgia, serif;
      --sans:  'DM Sans', system-ui, sans-serif;
    }
    html { scroll-behavior: smooth; font-size: 16px; }
    body { font-family: var(--sans); background: var(--branco); color: var(--azul-esc); overflow-x: hidden; }
    img { display: block; width: 100%; height: 100%; object-fit: cover; }
    a { text-decoration: none; color: inherit; }
    button { cursor: pointer; border: none; background: none; font-family: var(--sans); }
    .serif { font-family: var(--serif); }
    .container { max-width: 1200px; margin: 0 auto; padding: 0 24px; }
    .section { padding: 96px 0; }
    .section-dark { background: var(--azul-esc); }
    .section-cinza { background: var(--azul-claro); }
    .label-topo { display: flex; align-items: center; gap: 12px; font-size: 11px; letter-spacing: 0.3em; text-transform: uppercase; font-weight: 500; }
    .label-topo .linha { width: 32px; height: 1px; background: var(--azul); }
    .label-topo span { color: var(--azul); }
    .titulo { font-family: var(--serif); font-size: clamp(2rem, 5vw, 3.2rem); font-weight: 700; line-height: 1.15; }
    .btn-azul { display: inline-flex; align-items: center; gap: 10px; background: var(--azul); color: var(--branco); padding: 14px 32px; font-size: 14px; font-weight: 500; letter-spacing: 0.05em; transition: opacity 0.2s; }
    .btn-azul:hover { opacity: 0.88; }
    .btn-borda { display: inline-flex; align-items: center; gap: 10px; border: 1.5px solid rgba(255,255,255,0.3); color: var(--branco); padding: 14px 32px; font-size: 14px; transition: border-color 0.2s, color 0.2s; }
    .btn-borda:hover { border-color: var(--azul); color: var(--azul); }

    /* NAVBAR */
    #navbar { position: fixed; top: 0; left: 0; right: 0; z-index: 100; transition: background 0.4s, box-shadow 0.4s; }
    #navbar.scrolled { background: rgba(245,248,255,0.97); backdrop-filter: blur(8px); box-shadow: 0 1px 0 var(--borda); }
    .nav-inner { display: flex; align-items: center; justify-content: space-between; height: 64px; }
    .logo { display: flex; flex-direction: column; line-height: 1; }
    .logo-nome { font-family: var(--serif); font-size: 18px; font-weight: 700; color: var(--branco); transition: color 0.4s; }
    .logo-sub { font-family: var(--serif); font-size: 10px; letter-spacing: 0.25em; text-transform: uppercase; color: var(--azul); margin-top: 2px; }
    #navbar.scrolled .logo-nome { color: var(--azul-esc); }
    .nav-links { display: flex; align-items: center; gap: 28px; }
    .nav-links a { font-size: 13px; color: rgba(255,255,255,0.8); transition: color 0.2s; }
    .nav-links a:hover { color: var(--branco); }
    #navbar.scrolled .nav-links a { color: rgba(13,27,62,0.65); }
    #navbar.scrolled .nav-links a:hover { color: var(--azul); }
    .nav-cta { display: flex; align-items: center; gap: 8px; background: var(--azul); color: var(--branco); padding: 9px 20px; font-size: 13px; font-weight: 500; transition: opacity 0.2s; }
    .nav-cta:hover { opacity: 0.88; }
    .hamburger { display: none; flex-direction: column; gap: 5px; padding: 4px; cursor: pointer; }
    .hamburger span { display: block; width: 24px; height: 2px; background: var(--branco); transition: background 0.4s; }
    #navbar.scrolled .hamburger span { background: var(--azul-esc); }
    #menu-mobile { display: none; flex-direction: column; gap: 4px; background: var(--cinza); border-top: 1px solid var(--borda); padding: 16px 24px; }
    #menu-mobile.aberto { display: flex; }
    #menu-mobile a { font-size: 14px; color: rgba(13,27,62,0.65); padding: 8px 0; border-bottom: 1px solid var(--borda); transition: color 0.2s; }
    #menu-mobile a:hover { color: var(--azul); }
    #menu-mobile .btn-azul { margin-top: 8px; align-self: flex-start; }

    /* HERO */
    #inicio { position: relative; min-height: 100vh; background: var(--azul-esc); display: flex; align-items: center; }
    .hero-bg { position: absolute; inset: 0; }
    .hero-bg img { opacity: 0.2; }
    .hero-bg::after { content: ''; position: absolute; inset: 0; background: linear-gradient(to right, var(--azul-esc) 40%, rgba(13,27,62,0.5)); }
    .hero-linha { position: absolute; left: 0; top: 0; bottom: 0; width: 4px; background: var(--azul); }
    .hero-inner { position: relative; z-index: 1; display: grid; grid-template-columns: 1fr 1fr; gap: 64px; align-items: center; padding: 120px 0; }
    .hero-tag { display: flex; align-items: center; gap: 12px; color: var(--azul); font-size: 11px; letter-spacing: 0.3em; text-transform: uppercase; font-weight: 500; }
    .hero-tag .linha { width: 32px; height: 1px; background: var(--azul); }
    .hero-titulo { font-family: var(--serif); font-size: clamp(2.5rem, 6vw, 4.5rem); color: var(--branco); font-weight: 700; line-height: 1.1; margin: 20px 0; }
    .hero-titulo .destaque { color: var(--azul); font-style: italic; }
    .hero-desc { color: rgba(255,255,255,0.6); font-size: 17px; line-height: 1.7; max-width: 440px; margin-bottom: 32px; }
    .hero-botoes { display: flex; gap: 16px; flex-wrap: wrap; }
    .hero-stats { display: flex; gap: 40px; margin-top: 40px; padding-top: 32px; border-top: 1px solid rgba(255,255,255,0.1); }
    .stat-num { font-family: var(--serif); font-size: 28px; color: var(--azul); font-weight: 700; }
    .stat-label { color: rgba(255,255,255,0.4); font-size: 12px; margin-top: 2px; }
    .hero-foto { position: relative; }
    .hero-foto-borda { position: absolute; inset: -16px; border: 1px solid rgba(37,99,235,0.25); transform: translate(-16px, 16px); }
    .hero-foto-img { height: 580px; }
    .hero-foto-card { position: absolute; bottom: 24px; left: 24px; right: 24px; background: rgba(13,27,62,0.85); backdrop-filter: blur(8px); border: 1px solid rgba(37,99,235,0.25); padding: 18px 20px; }
    .hero-foto-card-tag { color: var(--azul); font-size: 10px; letter-spacing: 0.25em; text-transform: uppercase; margin-bottom: 6px; }
    .hero-foto-card-titulo { font-family: var(--serif); color: var(--branco); font-size: 18px; font-weight: 500; }
    .hero-foto-card-desc { color: rgba(255,255,255,0.45); font-size: 13px; margin-top: 4px; }
    .scroll-ind { position: absolute; bottom: 32px; left: 50%; transform: translateX(-50%); width: 1px; height: 48px; background: linear-gradient(to bottom, rgba(37,99,235,0.6), transparent); animation: pulso 2s ease-in-out infinite; }
    @keyframes pulso { 0%,100%{opacity:1} 50%{opacity:0.3} }

    /* SOBRE */
    #sobre { background: var(--branco); }
    .sobre-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 64px; align-items: center; }
    .sobre-img-wrap { position: relative; }
    .sobre-img-borda { position: absolute; top: -16px; left: -16px; width: 120px; height: 120px; border: 1px solid rgba(37,99,235,0.3); }
    .sobre-img { height: 500px; position: relative; }
    .sobre-badge { position: absolute; bottom: -24px; right: -24px; background: var(--azul); color: var(--branco); padding: 24px; display: flex; flex-direction: column; align-items: center; }
    .sobre-badge-num { font-family: var(--serif); font-size: 44px; font-weight: 700; line-height: 1; }
    .sobre-badge-txt { font-size: 11px; letter-spacing: 0.2em; text-transform: uppercase; margin-top: 4px; }
    .sobre-texto { display: flex; flex-direction: column; gap: 20px; }
    .sobre-desc { color: var(--texto-mut); font-size: 15px; line-height: 1.75; }
    .sobre-features { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-top: 8px; padding-top: 24px; border-top: 1px solid var(--borda); }
    .feature { display: flex; flex-direction: column; gap: 4px; }
    .feature-icon { font-size: 22px; }
    .feature-titulo { font-size: 13px; font-weight: 600; }
    .feature-desc { font-size: 12px; color: var(--texto-mut); }

    /* COLEÇÕES */
    #colecoes { background: var(--azul-claro); }
    .colecoes-header { display: flex; justify-content: space-between; align-items: flex-end; gap: 24px; margin-bottom: 48px; flex-wrap: wrap; }
    .colecoes-desc { color: var(--texto-mut); font-size: 14px; max-width: 280px; line-height: 1.6; }
    .produtos-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
    .produto-card { background: var(--branco); overflow: hidden; transition: transform 0.3s, box-shadow 0.3s; }
    .produto-card:hover { transform: translateY(-4px); box-shadow: 0 12px 40px rgba(13,27,62,0.12); }
    .produto-img { position: relative; height: 220px; background: var(--azul-claro); overflow: hidden; }
    .produto-img img { transition: transform 0.6s; }
    .produto-card:hover .produto-img img { transform: scale(1.06); }
    .produto-tag { position: absolute; top: 14px; left: 14px; background: var(--azul); color: var(--branco); font-size: 10px; letter-spacing: 0.15em; text-transform: uppercase; padding: 4px 10px; }
    .produto-info { padding: 20px; border-top: 1px solid var(--borda); display: flex; flex-direction: column; gap: 10px; }
    .produto-topo { display: flex; justify-content: space-between; align-items: flex-start; gap: 12px; }
    .produto-nome { font-family: var(--serif); font-size: 18px; font-weight: 700; }
    .produto-modelo { font-size: 11px; color: var(--texto-mut); margin-top: 2px; }
    .produto-preco { font-family: var(--serif); color: var(--azul); font-size: 18px; font-weight: 700; white-space: nowrap; }
    .produto-resumo { font-size: 13px; color: var(--texto-mut); }
    .produto-link { display: inline-flex; align-items: center; gap: 6px; color: var(--azul); font-size: 13px; font-weight: 500; transition: gap 0.2s; }
    .produto-link:hover { gap: 10px; }
    .ver-mais-wrap { text-align: center; margin-top: 48px; }
    .btn-outline { display: inline-flex; align-items: center; gap: 10px; border: 1.5px solid rgba(13,27,62,0.2); color: var(--azul-esc); padding: 14px 40px; font-size: 14px; font-weight: 500; transition: border-color 0.2s, color 0.2s; }
    .btn-outline:hover { border-color: var(--azul); color: var(--azul); }

    /* SERVIÇOS */
    .servicos-subtitulo { color: rgba(255,255,255,0.5); font-size: 15px; max-width: 520px; line-height: 1.7; }
    .servicos-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1px; background: rgba(255,255,255,0.12); margin-top: 48px; }
    .servico-card { background: var(--azul-esc); padding: 36px 28px; display: flex; flex-direction: column; gap: 18px; transition: background 0.3s; }
    .servico-card:hover { background: rgba(255,255,255,0.05); }
    .servico-icon { font-size: 36px; }
    .servico-linha { width: 32px; height: 2px; background: var(--azul); transition: width 0.3s; }
    .servico-card:hover .servico-linha { width: 56px; }
    .servico-titulo { font-family: var(--serif); color: var(--branco); font-size: 20px; font-weight: 600; }
    .servico-desc { color: rgba(255,255,255,0.5); font-size: 13px; line-height: 1.7; }

    /* QUIZ */
    #quiz { background: var(--branco); }
    .quiz-subtitulo { color: var(--texto-mut); font-size: 15px; max-width: 520px; line-height: 1.7; margin: 0 auto; }
    .quiz-header { text-align: center; margin-bottom: 48px; display: flex; flex-direction: column; gap: 16px; align-items: center; }
    .quiz-box { max-width: 640px; margin: 0 auto; border: 1px solid var(--borda); background: var(--cinza); }
    #quiz-intro { padding: 48px; text-align: center; display: flex; flex-direction: column; align-items: center; gap: 28px; }
    .quiz-emoji-box { width: 80px; height: 80px; background: rgba(37,99,235,0.1); display: flex; align-items: center; justify-content: center; font-size: 36px; }
    .quiz-intro-titulo { font-family: var(--serif); font-size: 26px; font-weight: 700; }
    .quiz-intro-desc { color: var(--texto-mut); font-size: 14px; line-height: 1.7; }
    #quiz-pergunta { padding: 36px; display: none; flex-direction: column; gap: 28px; }
    #quiz-pergunta.ativo { display: flex; }
    .quiz-progress-label { font-size: 12px; color: var(--texto-mut); }
    .quiz-progress-pct { font-size: 12px; color: var(--azul); font-weight: 500; }
    .quiz-barra-fundo { height: 4px; background: rgba(37,99,235,0.15); width: 100%; margin-top: 6px; }
    .quiz-barra { height: 4px; background: var(--azul); transition: width 0.4s ease; }
    .quiz-pergunta-txt { font-family: var(--serif); font-size: 22px; font-weight: 600; }
    .quiz-opcoes { display: flex; flex-direction: column; gap: 10px; }
    .quiz-opcao { display: flex; align-items: center; gap: 12px; padding: 14px 18px; border: 1.5px solid var(--borda); background: var(--branco); cursor: pointer; font-size: 14px; color: rgba(13,27,62,0.7); transition: border-color 0.2s, color 0.2s, background 0.2s; text-align: left; width: 100%; font-family: var(--sans); }
    .quiz-opcao:hover { border-color: rgba(37,99,235,0.4); color: var(--azul-esc); }
    .quiz-opcao.selecionado { border-color: var(--azul); background: rgba(37,99,235,0.06); color: var(--azul-esc); }
    .quiz-check { width: 22px; height: 22px; min-width: 22px; border: 1.5px solid var(--borda); display: flex; align-items: center; justify-content: center; font-size: 11px; color: var(--branco); transition: background 0.2s, border-color 0.2s; }
    .quiz-opcao.selecionado .quiz-check { background: var(--azul); border-color: var(--azul); }
    #btn-proximo:disabled { opacity: 0.4; cursor: not-allowed; }
    #quiz-resultado { display: none; flex-direction: column; }
    #quiz-resultado.ativo { display: flex; }
    .resultado-header { display: flex; justify-content: space-between; align-items: center; background: rgba(37,99,235,0.08); border-bottom: 1px solid rgba(37,99,235,0.15); padding: 20px 28px; }
    .resultado-tag { color: var(--azul); font-size: 10px; letter-spacing: 0.25em; text-transform: uppercase; margin-bottom: 4px; }
    .resultado-titulo { font-family: var(--serif); font-size: 20px; font-weight: 600; }
    .resultado-corpo { display: grid; grid-template-columns: 1fr 1fr; }
    .resultado-img { height: 300px; position: relative; }
    .resultado-tag-badge { position: absolute; top: 14px; left: 14px; background: var(--azul); color: var(--branco); font-size: 10px; letter-spacing: 0.15em; text-transform: uppercase; padding: 4px 10px; }
    .resultado-info { padding: 28px; display: flex; flex-direction: column; gap: 14px; justify-content: center; }
    .resultado-nome { font-family: var(--serif); font-size: 22px; font-weight: 700; }
    .resultado-modelo { font-size: 12px; color: var(--texto-mut); margin-top: 2px; }
    .resultado-desc { color: var(--texto-mut); font-size: 13px; line-height: 1.7; }
    .resultado-preco { font-family: var(--serif); color: var(--azul); font-size: 24px; font-weight: 700; }
    .resultado-btns { display: flex; flex-direction: column; gap: 10px; margin-top: 4px; }
    .btn-refazer { display: flex; align-items: center; justify-content: center; gap: 8px; border: 1.5px solid var(--borda); color: var(--texto-mut); padding: 12px; font-size: 13px; background: none; font-family: var(--sans); cursor: pointer; width: 100%; transition: border-color 0.2s, color 0.2s; }
    .btn-refazer:hover { border-color: rgba(13,27,62,0.3); color: var(--azul-esc); }

    /* GALERIA */
    .galeria-grid { display: grid; grid-template-columns: repeat(4, 1fr); grid-auto-rows: 200px; gap: 10px; margin-top: 48px; }
    .galeria-item { overflow: hidden; position: relative; background: var(--azul-claro); }
    .galeria-item img { transition: transform 0.6s; }
    .galeria-item:hover img { transform: scale(1.08); }
    .galeria-item.tall { grid-row: span 2; }
    .galeria-overlay { position: absolute; inset: 0; background: rgba(13,27,62,0); transition: background 0.3s; }
    .galeria-item:hover .galeria-overlay { background: rgba(13,27,62,0.35); }

    /* DEPOIMENTOS */
    #depoimentos { background: var(--branco); }
    .dep-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
    .dep-card { border: 1px solid var(--borda); background: var(--cinza); padding: 32px; display: flex; flex-direction: column; gap: 20px; }
    .dep-estrelas { color: var(--azul); font-size: 14px; }
    .dep-texto { color: rgba(13,27,62,0.65); font-size: 14px; line-height: 1.75; font-style: italic; }
    .dep-autor { display: flex; align-items: center; gap: 14px; padding-top: 16px; border-top: 1px solid var(--borda); margin-top: auto; }
    .dep-foto { width: 48px; height: 48px; min-width: 48px; overflow: hidden; filter: grayscale(100%); }
    .dep-nome { font-size: 14px; font-weight: 600; }
    .dep-cargo { font-size: 12px; color: var(--texto-mut); }

    /* RODAPÉ */
    #contato { background: var(--azul-esc); }
    .rodape-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 48px; padding: 64px 0; border-bottom: 1px solid rgba(255,255,255,0.1); }
    .rodape-col { display: flex; flex-direction: column; gap: 16px; }
    .rodape-linha { width: 32px; height: 2px; background: var(--azul); }
    .rodape-col-titulo { font-family: var(--serif); color: var(--branco); font-size: 20px; font-weight: 600; }
    .rodape-item { display: flex; align-items: flex-start; gap: 10px; color: rgba(255,255,255,0.5); font-size: 14px; line-height: 1.6; }
    .rodape-item a { color: rgba(255,255,255,0.5); transition: color 0.2s; }
    .rodape-item a:hover { color: var(--azul); }
    .rodape-social { display: flex; gap: 12px; margin-top: 4px; }
    .rodape-social a { width: 40px; height: 40px; border: 1px solid rgba(255,255,255,0.1); display: flex; align-items: center; justify-content: center; color: rgba(255,255,255,0.5); font-size: 15px; transition: border-color 0.2s, color 0.2s; }
    .rodape-social a:hover { border-color: var(--azul); color: var(--azul); }
    .rodape-cta { display: flex; justify-content: space-between; align-items: center; gap: 24px; flex-wrap: wrap; padding: 40px 0; border-bottom: 1px solid rgba(255,255,255,0.1); }
    .rodape-cta-titulo { font-family: var(--serif); color: var(--branco); font-size: 22px; font-weight: 600; }
    .rodape-cta-desc { color: rgba(255,255,255,0.45); font-size: 13px; margin-top: 4px; }
    .rodape-bottom { display: flex; justify-content: space-between; align-items: center; gap: 16px; flex-wrap: wrap; padding: 24px 0; }
    .rodape-logo-nome { font-family: var(--serif); color: var(--branco); font-size: 15px; font-weight: 600; }
    .rodape-logo-sub { font-family: var(--serif); color: var(--azul); font-size: 10px; letter-spacing: 0.25em; text-transform: uppercase; margin-top: 2px; }
    .rodape-copy { color: rgba(255,255,255,0.25); font-size: 12px; }
    .rodape-links { display: flex; gap: 20px; }
    .rodape-links a { color: rgba(255,255,255,0.25); font-size: 12px; transition: color 0.2s; }
    .rodape-links a:hover { color: rgba(255,255,255,0.6); }

    /* RESPONSIVO */
    @media (max-width: 960px) {
      .nav-links, .nav-cta { display: none; }
      .hamburger { display: flex; }
      .hero-inner, .sobre-grid { grid-template-columns: 1fr; }
      .hero-foto, .sobre-badge { display: none; }
      .produtos-grid, .dep-grid { grid-template-columns: repeat(2, 1fr); }
      .servicos-grid { grid-template-columns: repeat(2, 1fr); }
      .galeria-grid { grid-template-columns: repeat(2, 1fr); }
      .rodape-grid { grid-template-columns: 1fr; }
      .resultado-corpo { grid-template-columns: 1fr; }
    }
    @media (max-width: 600px) {
      .produtos-grid, .dep-grid { grid-template-columns: 1fr; }
      .servicos-grid { grid-template-columns: 1fr; }
      .hero-botoes, .rodape-cta { flex-direction: column; align-items: flex-start; }
      .colecoes-header { flex-direction: column; }
      .rodape-bottom { flex-direction: column; text-align: center; }
    }
  </style>
</head>
<body>

<!-- NAVBAR -->
<nav id="navbar">
  <div class="container nav-inner">
    <a href="#inicio" class="logo">
      <span class="logo-nome">Otica Francine</span>
      <span class="logo-sub">Desde 2005</span>
    </a>
    <div class="nav-links">
      <a href="#inicio">Início</a>
      <a href="#sobre">Sobre Nós</a>
      <a href="#colecoes">Coleções</a>
      <a href="#servicos">Serviços</a>
      <a href="#quiz">Quiz de Estilo</a>
      <a href="#galeria">Galeria</a>
      <a href="#contato">Contato</a>
    </div>
    <a href="#contato" class="nav-cta">📞 Agende uma Visita</a>
    <button class="hamburger" id="btn-hamburger">
      <span></span><span></span><span></span>
    </button>
  </div>
  <div id="menu-mobile">
    <a href="#inicio" class="menu-link">Início</a>
    <a href="#sobre" class="menu-link">Sobre Nós</a>
    <a href="#colecoes" class="menu-link">Coleções</a>
    <a href="#servicos" class="menu-link">Serviços</a>
    <a href="#quiz" class="menu-link">Quiz de Estilo</a>
    <a href="#galeria" class="menu-link">Galeria</a>
    <a href="#contato" class="menu-link">Contato</a>
    <a href="#contato" class="btn-azul menu-link">📞 Agendar Visita</a>
  </div>
</nav>

<!-- HERO -->
<section id="inicio">
  <div class="hero-bg">
    <img src="https://images.unsplash.com/photo-1764778055595-b641b067ab40?w=1600&h=900&fit=crop&auto=format" alt="Loja" />
  </div>
  <div class="hero-linha"></div>
  <div class="container hero-inner">
    <div>
      <div class="hero-tag"><span class="linha"></span>Desde 2005 — Juiz de Fora, MG</div>
      <h1 class="hero-titulo">Ver o Mundo<br><span class="destaque">com Estilo</span></h1>
      <p class="hero-desc">Mais de 800 modelos de armações, exame de vista completo e atendimento personalizado para encontrar o óculos perfeito para você.</p>
      <div class="hero-botoes">
        <a href="#colecoes" class="btn-azul">Ver Coleções →</a>
        <a href="#quiz" class="btn-borda">Descobrir meu Estilo</a>
      </div>
      <div class="hero-stats">
        <div><div class="stat-num">800+</div><div class="stat-label">Modelos</div></div>
        <div><div class="stat-num">20+</div><div class="stat-label">Anos de experiência</div></div>
        <div><div class="stat-num">5 ★</div><div class="stat-label">Avaliação média</div></div>
      </div>
    </div>
    <div class="hero-foto">
      <div class="hero-foto-borda"></div>
      <div class="hero-foto-img">
        <img src="https://images.unsplash.com/photo-1605813808456-26c16c0dfb77?w=600&h=750&fit=crop&auto=format" alt="Mulher com óculos" />
      </div>
      <div class="hero-foto-card">
        <div class="hero-foto-card-tag">Destaque da Semana</div>
        <div class="hero-foto-card-titulo">Coleção Verão 2025</div>
        <div class="hero-foto-card-desc">Óculos solares com proteção UV400</div>
      </div>
    </div>
  </div>
  <div class="scroll-ind"></div>
</section>

<!-- SOBRE -->
<section id="sobre" class="section">
  <div class="container sobre-grid">
    <div class="sobre-img-wrap">
      <div class="sobre-img-borda"></div>
      <div class="sobre-img">
        <img src="https://images.unsplash.com/photo-1764778055595-b641b067ab40?w=800&h=600&fit=crop&auto=format" alt="Loja" />
      </div>
      <div class="sobre-badge">
        <span class="sobre-badge-num">20</span>
        <span class="sobre-badge-txt">anos</span>
      </div>
    </div>
    <div class="sobre-texto">
      <div class="label-topo"><span class="linha"></span><span>Nossa História</span></div>
      <h2 class="titulo">Tradição e cuidado<br><span style="font-style:italic">em cada par</span></h2>
      <p class="sobre-desc">A Otica Francine nasceu em 2005 com uma missão simples: oferecer mais do que óculos — oferecer uma experiência. Ajudamos milhares de clientes a enxergar melhor e se expressar através das armações certas.</p>
      <p class="sobre-desc">Nosso espaço conta com optometristas treinados, tecnologia de ponta para exame de vista e uma curadoria das principais marcas nacionais e internacionais.</p>
      <div class="sobre-features">
        <div class="feature"><span class="feature-icon">🏆</span><span class="feature-titulo">Marcas premium</span><span class="feature-desc">Ray-Ban, Oakley, Vogue e mais</span></div>
        <div class="feature"><span class="feature-icon">🔬</span><span class="feature-titulo">Exame completo</span><span class="feature-desc">Tecnologia de última geração</span></div>
        <div class="feature"><span class="feature-icon">✂️</span><span class="feature-titulo">Ajuste incluído</span><span class="feature-desc">Para toda vida útil do produto</span></div>
        <div class="feature"><span class="feature-icon">💳</span><span class="feature-titulo">Parcelamento</span><span class="feature-desc">Em até 12x sem juros</span></div>
      </div>
    </div>
  </div>
</section>

<!-- COLEÇÕES -->
<section id="colecoes" class="section section-cinza">
  <div class="container">
    <div class="colecoes-header">
      <div>
        <div class="label-topo" style="margin-bottom:12px"><span class="linha"></span><span>Nossos Produtos</span></div>
        <h2 class="titulo">Coleções em<br><span style="font-style:italic">Destaque</span></h2>
      </div>
      <p class="colecoes-desc">Cada armação foi selecionada por nossos especialistas para garantir qualidade, estilo e conforto.</p>
    </div>
    <div class="produtos-grid">
      <div class="produto-card">
        <div class="produto-img"><img src="https://images.unsplash.com/photo-1556306510-31ca015374b0?w=600&h=400&fit=crop&auto=format" alt="Boston Clássico" /><span class="produto-tag">Clássico</span></div>
        <div class="produto-info"><div class="produto-topo"><div><div class="produto-nome">Boston Clássico</div><div class="produto-modelo">Ray-Ban RB5228</div></div><div class="produto-preco">R$ 489</div></div><div class="produto-resumo">Atemporal e sofisticado</div><a href="#contato" class="produto-link">Tenho interesse →</a></div>
      </div>
      <div class="produto-card">
        <div class="produto-img"><img src="https://images.unsplash.com/photo-1611222777277-61319d63ca94?w=600&h=400&fit=crop&auto=format" alt="Aviador" /><span class="produto-tag">Clássico</span></div>
        <div class="produto-info"><div class="produto-topo"><div><div class="produto-nome">Aviador Dourado</div><div class="produto-modelo">Ray-Ban RB3025</div></div><div class="produto-preco">R$ 559</div></div><div class="produto-resumo">Ícone de estilo atemporal</div><a href="#contato" class="produto-link">Tenho interesse →</a></div>
      </div>
      <div class="produto-card">
        <div class="produto-img"><img src="https://images.unsplash.com/photo-1615468822882-4828d2602857?w=600&h=400&fit=crop&auto=format" alt="Metal Slim" /><span class="produto-tag">Moderno</span></div>
        <div class="produto-info"><div class="produto-topo"><div><div class="produto-nome">Metal Slim</div><div class="produto-modelo">Vogue VO4163</div></div><div class="produto-preco">R$ 379</div></div><div class="produto-resumo">Leveza e modernidade</div><a href="#contato" class="produto-link">Tenho interesse →</a></div>
      </div>
      <div class="produto-card">
        <div class="produto-img"><img src="https://images.unsplash.com/photo-1483412468200-72182dbbc544?w=600&h=400&fit=crop&auto=format" alt="Quadrado Bold" /><span class="produto-tag">Bold</span></div>
        <div class="produto-info"><div class="produto-topo"><div><div class="produto-nome">Quadrado Bold</div><div class="produto-modelo">Persol PO3007V</div></div><div class="produto-preco">R$ 629</div></div><div class="produto-resumo">Presença marcante</div><a href="#contato" class="produto-link">Tenho interesse →</a></div>
      </div>
      <div class="produto-card">
        <div class="produto-img"><img src="https://images.unsplash.com/photo-1603578119639-798b8413d8d7?w=600&h=400&fit=crop&auto=format" alt="Tartaruga" /><span class="produto-tag">Vintage</span></div>
        <div class="produto-info"><div class="produto-topo"><div><div class="produto-nome">Tartaruga Vintage</div><div class="produto-modelo">Warby Parker Haskell</div></div><div class="produto-preco">R$ 429</div></div><div class="produto-resumo">Padrão exclusivo e caráter</div><a href="#contato" class="produto-link">Tenho interesse →</a></div>
      </div>
      <div class="produto-card">
        <div class="produto-img"><img src="https://images.unsplash.com/photo-1608539733292-190446b22b83?w=600&h=400&fit=crop&auto=format" alt="Sport Flex" /><span class="produto-tag">Sport</span></div>
        <div class="produto-info"><div class="produto-topo"><div><div class="produto-nome">Sport Flex</div><div class="produto-modelo">Oakley Holbrook</div></div><div class="produto-preco">R$ 549</div></div><div class="produto-resumo">Performance e estilo ativo</div><a href="#contato" class="produto-link">Tenho interesse →</a></div>
      </div>
    </div>
    <div class="ver-mais-wrap"><a href="#contato" class="btn-outline">Ver Catálogo Completo →</a></div>
  </div>
</section>

<!-- SERVIÇOS -->
<section id="servicos" class="section section-dark">
  <div class="container">
    <div style="text-align:center;display:flex;flex-direction:column;align-items:center;gap:16px">
      <div class="label-topo"><span class="linha"></span><span>O que Oferecemos</span><span class="linha"></span></div>
      <h2 class="titulo" style="color:white">Serviços Completos<br><span style="font-style:italic;color:var(--azul)">para você</span></h2>
      <p class="servicos-subtitulo">Além de uma vasta coleção de armações, oferecemos todos os serviços que você precisa em um único lugar.</p>
    </div>
    <div class="servicos-grid">
      <div class="servico-card"><div class="servico-icon">👁️</div><div class="servico-linha"></div><div class="servico-titulo">Exame de Vista</div><div class="servico-desc">Consulta completa com optometrista certificado, com equipamentos digitais de última geração.</div></div>
      <div class="servico-card"><div class="servico-icon">🔍</div><div class="servico-linha"></div><div class="servico-titulo">Lentes de Contato</div><div class="servico-desc">Adaptação e venda de lentes de contato das melhores marcas. Descartáveis, coloridas e multifocais.</div></div>
      <div class="servico-card"><div class="servico-icon">🛠️</div><div class="servico-linha"></div><div class="servico-titulo">Ajuste e Manutenção</div><div class="servico-desc">Ajuste de armações, troca de parafusos, limpeza ultrassônica — gratuitos para clientes.</div></div>
      <div class="servico-card"><div class="servico-icon">💫</div><div class="servico-linha"></div><div class="servico-titulo">Armações de Grife</div><div class="servico-desc">Curadoria com Ray-Ban, Oakley, Vogue, Persol, Giorgio Armani e outras grandes marcas.</div></div>
    </div>
  </div>
</section>

<!-- QUIZ -->
<section id="quiz" class="section">
  <div class="container">
    <div class="quiz-header">
      <div class="label-topo"><span class="linha"></span><span>Descubra seu Estilo</span><span class="linha"></span></div>
      <h2 class="titulo">Quiz: Qual óculos<br><span style="font-style:italic">é feito para você?</span></h2>
      <p class="quiz-subtitulo">Responda 5 perguntas rápidas e descubra qual modelo combina com seu estilo e formato de rosto.</p>
    </div>
    <div class="quiz-box">
      <div id="quiz-intro">
        <div class="quiz-emoji-box">🕶️</div>
        <div><div class="quiz-intro-titulo">Pronto para descobrir?</div><p class="quiz-intro-desc" style="margin-top:8px">Serão apenas 5 perguntas. No final, você verá o modelo ideal com foto, nome e valor.</p></div>
        <button class="btn-azul" id="btn-iniciar">Iniciar Quiz →</button>
      </div>
      <div id="quiz-pergunta">
        <div>
          <div style="display:flex;justify-content:space-between;margin-bottom:6px">
            <span class="quiz-progress-label" id="quiz-prog-txt">Pergunta 1 de 5</span>
            <span class="quiz-progress-pct" id="quiz-prog-pct">0%</span>
          </div>
          <div class="quiz-barra-fundo"><div class="quiz-barra" id="quiz-barra" style="width:0%"></div></div>
        </div>
        <div>
          <div style="font-size:11px;color:var(--texto-mut);letter-spacing:0.2em;text-transform:uppercase;margin-bottom:6px" id="quiz-num-label">Pergunta 1</div>
          <div class="quiz-pergunta-txt" id="quiz-pergunta-txt"></div>
        </div>
        <div class="quiz-opcoes" id="quiz-opcoes"></div>
        <button class="btn-azul" id="btn-proximo" disabled style="align-self:flex-end">Próxima Pergunta →</button>
      </div>
      <div id="quiz-resultado">
        <div class="resultado-header">
          <div><div class="resultado-tag">Seu resultado</div><div class="resultado-titulo">Encontramos o óculos ideal para você! 🎉</div></div>
        </div>
        <div class="resultado-corpo">
          <div class="resultado-img"><img id="resultado-img" src="" alt="Óculos recomendado" /><span class="resultado-tag-badge" id="resultado-tag-badge"></span></div>
          <div class="resultado-info">
            <div><div class="resultado-nome" id="resultado-nome"></div><div class="resultado-modelo" id="resultado-modelo"></div></div>
            <div class="resultado-desc" id="resultado-desc"></div>
            <div class="resultado-preco" id="resultado-preco"></div>
            <div class="resultado-btns">
              <a href="#contato" class="btn-azul" style="justify-content:center">Quero este modelo →</a>
              <button class="btn-refazer" id="btn-refazer">↺ Refazer quiz</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- GALERIA -->
<section id="galeria" class="section section-dark">
  <div class="container">
    <div style="text-align:center;display:flex;flex-direction:column;align-items:center;gap:16px">
      <div class="label-topo"><span class="linha"></span><span>Galeria</span><span class="linha"></span></div>
      <h2 class="titulo" style="color:white">Estilo em cada<br><span style="font-style:italic;color:var(--azul)">detalhe</span></h2>
    </div>
    <div class="galeria-grid">
      <div class="galeria-item tall"><img src="https://images.unsplash.com/photo-1605813808456-26c16c0dfb77?w=600&h=800&fit=crop&auto=format" alt="Mulher com óculos" /><div class="galeria-overlay"></div></div>
      <div class="galeria-item"><img src="https://images.unsplash.com/photo-1611824204322-24963b44d68b?w=600&h=400&fit=crop&auto=format" alt="Aviador dourado" /><div class="galeria-overlay"></div></div>
      <div class="galeria-item"><img src="https://images.unsplash.com/photo-1556015048-4d3aa10df74c?w=600&h=400&fit=crop&auto=format" alt="Óculos verde" /><div class="galeria-overlay"></div></div>
      <div class="galeria-item"><img src="https://images.unsplash.com/photo-1486250944723-86bca2b15b06?w=600&h=400&fit=crop&auto=format" alt="Expositor" /><div class="galeria-overlay"></div></div>
      <div class="galeria-item tall"><img src="https://images.unsplash.com/photo-1548306530-3ece53b754b3?w=600&h=800&fit=crop&auto=format" alt="Mulher sorrindo" /><div class="galeria-overlay"></div></div>
      <div class="galeria-item"><img src="https://images.unsplash.com/photo-1764778055595-b641b067ab40?w=600&h=400&fit=crop&auto=format" alt="Loja" /><div class="galeria-overlay"></div></div>
    </div>
  </div>
</section>

<!-- DEPOIMENTOS -->
<section id="depoimentos" class="section">
  <div class="container">
    <div style="text-align:center;display:flex;flex-direction:column;align-items:center;gap:16px;margin-bottom:48px">
      <div class="label-topo"><span class="linha"></span><span>Depoimentos</span><span class="linha"></span></div>
      <h2 class="titulo">O que nossos clientes<br><span style="font-style:italic">dizem sobre nós</span></h2>
    </div>
    <div class="dep-grid">
      <div class="dep-card"><div class="dep-estrelas">★★★★★</div><p class="dep-texto">"Atendimento impecável! Me ajudaram a encontrar o modelo perfeito. O exame de vista foi rápido e o resultado das lentes é incrível."</p><div class="dep-autor"><div class="dep-foto"><img src="https://images.unsplash.com/photo-1587987746776-302404b98970?w=100&h=100&fit=crop&auto=format" alt="Mariana" /></div><div><div class="dep-nome">Mariana Costa</div><div class="dep-cargo">Designer Gráfica</div></div></div></div>
      <div class="dep-card"><div class="dep-estrelas">★★★★★</div><p class="dep-texto">"Na Francine o cuidado é diferente — explicaram tudo sobre as lentes e a armação durou anos. Nunca mais fui em outro lugar."</p><div class="dep-autor"><div class="dep-foto"><img src="https://images.unsplash.com/photo-1731589802956-b4693dae884b?w=100&h=100&fit=crop&auto=format" alt="Carlos" /></div><div><div class="dep-nome">Carlos Eduardo</div><div class="dep-cargo">Engenheiro</div></div></div></div>
      <div class="dep-card"><div class="dep-estrelas">★★★★★</div><p class="dep-texto">"Uso óculos há 15 anos e nunca encontrei tanta variedade por preços justos. Já indiquei para toda minha família!"</p><div class="dep-autor"><div class="dep-foto"><img src="https://images.unsplash.com/photo-1548306530-3ece53b754b3?w=100&h=100&fit=crop&auto=format" alt="Ana" /></div><div><div class="dep-nome">Ana Beatriz</div><div class="dep-cargo">Professora</div></div></div></div>
    </div>
  </div>
</section>

<!-- RODAPÉ -->
<footer id="contato">
  <div class="container">
    <div class="rodape-grid">
      <div class="rodape-col"><div class="rodape-linha"></div><div class="rodape-col-titulo">Endereço</div><div class="rodape-item">📍 <span>Rua Halfeld, 450 — Centro<br>Juiz de Fora — MG<br>CEP: 36010-000</span></div></div>
      <div class="rodape-col"><div class="rodape-linha"></div><div class="rodape-col-titulo">Horários</div><div class="rodape-item">🕐 <span>Seg a Sex: <b style="color:rgba(255,255,255,0.8)">08h às 18h</b></span></div><div class="rodape-item">🕐 <span>Sábado: <b style="color:rgba(255,255,255,0.8)">08h às 13h</b></span></div><div class="rodape-item">🕐 <span>Domingo: <b style="color:rgba(255,255,255,0.8)">Fechado</b></span></div></div>
      <div class="rodape-col"><div class="rodape-linha"></div><div class="rodape-col-titulo">Contato</div><div class="rodape-item">📞 <a href="tel:+5532999999999">(32) 99999-9999</a></div><div class="rodape-item">💬 <a href="https://wa.me/5532999999999" target="_blank">WhatsApp</a></div><div class="rodape-social"><a href="#">📷</a><a href="#">👍</a></div></div>
    </div>
    <div class="rodape-cta"><div><div class="rodape-cta-titulo">Agende seu exame de vista gratuito</div><div class="rodape-cta-desc">Sem compromisso. Entre em contato pelo WhatsApp.</div></div><a href="https://wa.me/5532999999999" target="_blank" class="btn-azul">Agendar via WhatsApp →</a></div>
    <div class="rodape-bottom"><div><div class="rodape-logo-nome">Otica Francine</div><div class="rodape-logo-sub">Desde 2005</div></div><div class="rodape-copy">© 2025 Otica Francine. Todos os direitos reservados.</div><div class="rodape-links"><a href="#">Privacidade</a><a href="#">Termos</a></div></div>
  </div>
</footer>

<script>
  // Navbar scroll
  window.addEventListener('scroll', function() {
    document.getElementById('navbar').classList.toggle('scrolled', window.scrollY > 60);
  });

  // Menu mobile
  document.getElementById('btn-hamburger').addEventListener('click', function() {
    document.getElementById('menu-mobile').classList.toggle('aberto');
  });
  document.querySelectorAll('.menu-link').forEach(function(l) {
    l.addEventListener('click', function() { document.getElementById('menu-mobile').classList.remove('aberto'); });
  });

  // QUIZ
  var perguntas = [
    { texto: 'Como você descreveria seu estilo pessoal?', opcoes: [{l:'Clássico e atemporal',v:0},{l:'Moderno e minimalista',v:1},{l:'Casual e esportivo',v:2},{l:'Ousado e criativo',v:3}] },
    { texto: 'Qual é o formato do seu rosto?', opcoes: [{l:'Oval — formato equilibrado',v:0},{l:'Redondo — bochechas suaves',v:1},{l:'Quadrado — maxilar forte',v:2},{l:'Coração — testa ampla',v:3}] },
    { texto: 'Onde você mais usa seus óculos?', opcoes: [{l:'No trabalho e reuniões',v:0},{l:'No dia a dia e lazer',v:1},{l:'Em atividades físicas',v:2},{l:'Em eventos e saídas',v:3}] },
    { texto: 'Qual cor de armação mais combina com você?', opcoes: [{l:'Preto ou marrom sólido',v:0},{l:'Dourado ou prata',v:1},{l:'Tons neutros e discretos',v:2},{l:'Tartaruga ou colorido',v:3}] },
    { texto: 'Qual material você prefere na armação?', opcoes: [{l:'Acetato — sólido e marcante',v:0},{l:'Metal — leve e refinado',v:1},{l:'Polímero — resistente e flexível',v:2},{l:'Materiais especiais ou naturais',v:3}] }
  ];
  var resultados = [
    { nome:'Boston Clássico', modelo:'Ray-Ban RB5228', preco:'R$ 489,00', tag:'Clássico', desc:'Você tem gosto refinado e atemporal. A armação redonda em acetato é perfeita para seu perfil clássico — elegante em qualquer situação.', img:'https://images.unsplash.com/photo-1556306510-31ca015374b0?w=700&h=500&fit=crop&auto=format' },
    { nome:'Metal Slim Dourado', modelo:'Vogue VO4163', preco:'R$ 379,00', tag:'Moderno', desc:'Você aprecia minimalismo com sofisticação. Armação fininha em metal — moderna, discreta e extremamente elegante.', img:'https://images.unsplash.com/photo-1615468822882-4828d2602857?w=700&h=500&fit=crop&auto=format' },
    { nome:'Sport Shield', modelo:'Oakley Holbrook XL', preco:'R$ 599,00', tag:'Esportivo', desc:'Você vive em movimento e não abre mão do visual. Proteção total com estilo dinâmico para quem enfrenta o dia com energia.', img:'https://images.unsplash.com/photo-1608539733292-190446b22b83?w=700&h=500&fit=crop&auto=format' },
    { nome:'Tartaruga Vintage', modelo:'Persol PO3007V', preco:'R$ 629,00', tag:'Criativo', desc:'Você tem personalidade única e autêntica. O padrão tartaruga com acabamento artesanal é perfeito para quem quer se destacar.', img:'https://images.unsplash.com/photo-1603578119639-798b8413d8d7?w=700&h=500&fit=crop&auto=format' }
  ];
  var etapa=0, respostas=[], selecionado=null;

  function renderPergunta(i) {
    var p=perguntas[i], total=perguntas.length, pct=Math.round(i/total*100);
    document.getElementById('quiz-prog-txt').textContent='Pergunta '+(i+1)+' de '+total;
    document.getElementById('quiz-prog-pct').textContent=pct+'%';
    document.getElementById('quiz-barra').style.width=pct+'%';
    document.getElementById('quiz-num-label').textContent='Pergunta '+(i+1);
    document.getElementById('quiz-pergunta-txt').textContent=p.texto;
    var cont=document.getElementById('quiz-opcoes'); cont.innerHTML='';
    p.opcoes.forEach(function(op) {
      var btn=document.createElement('button'); btn.className='quiz-opcao';
      btn.innerHTML='<span class="quiz-check"></span>'+op.l;
      btn.addEventListener('click', function() {
        document.querySelectorAll('.quiz-opcao').forEach(function(b){b.classList.remove('selecionado');b.querySelector('.quiz-check').textContent='';});
        btn.classList.add('selecionado'); btn.querySelector('.quiz-check').textContent='✓';
        selecionado=op.v; document.getElementById('btn-proximo').disabled=false;
      });
      cont.appendChild(btn);
    });
    selecionado=null; document.getElementById('btn-proximo').disabled=true;
    document.getElementById('btn-proximo').textContent=(i+1===total)?'Ver meu Resultado →':'Próxima Pergunta →';
  }

  document.getElementById('btn-iniciar').addEventListener('click', function() {
    document.getElementById('quiz-intro').style.display='none';
    document.getElementById('quiz-pergunta').classList.add('ativo');
    renderPergunta(0);
  });

  document.getElementById('btn-proximo').addEventListener('click', function() {
    if(selecionado===null) return;
    respostas.push(selecionado);
    if(etapa+1>=perguntas.length) {
      var cont=[0,0,0,0]; respostas.forEach(function(v){cont[v]++;});
      var r=resultados[cont.indexOf(Math.max.apply(null,cont))];
      document.getElementById('quiz-pergunta').classList.remove('ativo');
      document.getElementById('quiz-resultado').classList.add('ativo');
      document.getElementById('resultado-img').src=r.img;
      document.getElementById('resultado-tag-badge').textContent=r.tag;
      document.getElementById('resultado-nome').textContent=r.nome;
      document.getElementById('resultado-modelo').textContent='Modelo: '+r.modelo;
      document.getElementById('resultado-desc').textContent=r.desc;
      document.getElementById('resultado-preco').textContent=r.preco;
    } else { etapa++; renderPergunta(etapa); }
  });

  document.getElementById('btn-refazer').addEventListener('click', function() {
    etapa=0; respostas=[]; selecionado=null;
    document.getElementById('quiz-resultado').classList.remove('ativo');
    document.getElementById('quiz-pergunta').classList.remove('ativo');
    document.getElementById('quiz-intro').style.display='flex';
  });
</script>
</body>
</html>
