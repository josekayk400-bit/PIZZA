<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PIZZA 🍕 — Lanches & Hamburgueria</title>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Barlow:wght@400;500;600;700;900&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --red: #E8151B;
      --red-dark: #B01014;
      --red-light: #FF3A40;
      --yellow: #FFD000;
      --yellow-dark: #E6A800;
      --black: #0A0A0A;
      --dark: #111111;
      --dark2: #1A1A1A;
      --dark3: #222222;
      --gray: #888;
      --white: #fff;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'Barlow', sans-serif;
      background: var(--black);
      color: var(--white);
      overflow-x: hidden;
    }

    /* ─── SCROLLBAR ─── */
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: var(--black); }
    ::-webkit-scrollbar-thumb { background: var(--red); border-radius: 3px; }

    /* ─── NOISE OVERLAY ─── */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
      pointer-events: none;
      z-index: 1000;
      opacity: 0.3;
    }

    /* ─── HERO ─── */
    .hero {
      position: relative;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      overflow: hidden;
      background: var(--black);
    }

    .hero-bg {
      position: absolute;
      inset: 0;
      background:
        radial-gradient(ellipse 80% 60% at 50% 0%, rgba(232,21,27,0.35) 0%, transparent 70%),
        radial-gradient(ellipse 50% 40% at 80% 80%, rgba(255,208,0,0.12) 0%, transparent 60%);
    }

    .hero-stripes {
      position: absolute;
      inset: 0;
      background: repeating-linear-gradient(
        -45deg,
        transparent,
        transparent 40px,
        rgba(255,255,255,0.015) 40px,
        rgba(255,255,255,0.015) 41px
      );
    }

    .hero-content {
      position: relative;
      z-index: 2;
    }

    .hero-badge {
      display: inline-block;
      background: var(--yellow);
      color: var(--black);
      font-size: 0.7rem;
      font-weight: 900;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      padding: 6px 16px;
      border-radius: 2px;
      margin-bottom: 20px;
      animation: fadeUp 0.6s ease both;
    }

    .hero-title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(7rem, 22vw, 16rem);
      line-height: 0.9;
      color: var(--white);
      text-shadow:
        4px 4px 0 var(--red),
        8px 8px 0 rgba(232,21,27,0.4);
      animation: fadeUp 0.6s 0.1s ease both;
      letter-spacing: -0.02em;
    }

    .hero-emoji {
      display: inline-block;
      animation: spin 6s linear infinite;
    }

    .hero-sub {
      font-size: clamp(1rem, 3vw, 1.3rem);
      font-weight: 500;
      color: rgba(255,255,255,0.6);
      margin-top: 12px;
      letter-spacing: 0.05em;
      animation: fadeUp 0.6s 0.2s ease both;
    }

    .hero-sub span { color: var(--yellow); font-weight: 700; }

    .hero-cta {
      margin-top: 40px;
      display: flex;
      gap: 14px;
      justify-content: center;
      flex-wrap: wrap;
      animation: fadeUp 0.6s 0.3s ease both;
    }

    .btn-primary {
      background: var(--red);
      color: var(--white);
      font-family: 'Barlow', sans-serif;
      font-weight: 800;
      font-size: 1rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      padding: 16px 36px;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      transition: all 0.2s;
      text-decoration: none;
      display: inline-block;
      box-shadow: 0 4px 20px rgba(232,21,27,0.4);
    }
    .btn-primary:hover {
      background: var(--red-light);
      transform: translateY(-2px);
      box-shadow: 0 8px 30px rgba(232,21,27,0.6);
    }

    .btn-secondary {
      background: transparent;
      color: var(--yellow);
      font-family: 'Barlow', sans-serif;
      font-weight: 800;
      font-size: 1rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      padding: 14px 36px;
      border: 2px solid var(--yellow);
      border-radius: 4px;
      cursor: pointer;
      transition: all 0.2s;
      text-decoration: none;
      display: inline-block;
    }
    .btn-secondary:hover {
      background: var(--yellow);
      color: var(--black);
      transform: translateY(-2px);
    }

    .hero-scroll {
      position: absolute;
      bottom: 30px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      color: rgba(255,255,255,0.3);
      font-size: 0.7rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      animation: bounce 2s ease infinite;
    }
    .hero-scroll::before {
      content: '';
      width: 1px;
      height: 40px;
      background: linear-gradient(to bottom, transparent, rgba(255,255,255,0.3));
    }

    /* ─── STATS BAR ─── */
    .stats-bar {
      background: var(--red);
      padding: 14px 20px;
      display: flex;
      justify-content: center;
      gap: clamp(20px, 5vw, 60px);
      flex-wrap: wrap;
      position: relative;
      overflow: hidden;
    }
    .stats-bar::after {
      content: '';
      position: absolute;
      inset: 0;
      background: repeating-linear-gradient(90deg, transparent, transparent 100px, rgba(0,0,0,0.1) 100px, rgba(0,0,0,0.1) 101px);
    }
    .stat {
      text-align: center;
      position: relative;
      z-index: 1;
    }
    .stat-num {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 1.8rem;
      line-height: 1;
      color: var(--yellow);
    }
    .stat-label {
      font-size: 0.65rem;
      font-weight: 700;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      opacity: 0.85;
    }

    /* ─── SECTION HEADER ─── */
    .section-header {
      text-align: center;
      padding: 60px 20px 40px;
    }
    .section-label {
      font-size: 0.7rem;
      font-weight: 900;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--red);
      margin-bottom: 12px;
    }
    .section-title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(2.5rem, 8vw, 5rem);
      letter-spacing: 0.02em;
      line-height: 1;
      color: var(--white);
    }
    .section-title span { color: var(--yellow); }

    /* ─── CATEGORY TABS ─── */
    .category-tabs {
      display: flex;
      justify-content: center;
      gap: 10px;
      padding: 0 20px 36px;
      flex-wrap: wrap;
    }
    .tab-btn {
      background: var(--dark2);
      color: rgba(255,255,255,0.5);
      border: 1px solid rgba(255,255,255,0.08);
      font-family: 'Barlow', sans-serif;
      font-weight: 700;
      font-size: 0.8rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      padding: 10px 22px;
      border-radius: 30px;
      cursor: pointer;
      transition: all 0.2s;
    }
    .tab-btn:hover { border-color: var(--red); color: var(--white); }
    .tab-btn.active {
      background: var(--red);
      color: var(--white);
      border-color: var(--red);
      box-shadow: 0 4px 16px rgba(232,21,27,0.4);
    }

    /* ─── MENU GRID ─── */
    .menu-section {
      background: var(--dark);
      padding-bottom: 60px;
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 16px;
      padding: 0 20px;
      max-width: 1200px;
      margin: 0 auto;
    }

    .category-group { display: none; }
    .category-group.active { display: contents; }

    .menu-card {
      background: var(--dark2);
      border: 1px solid rgba(255,255,255,0.06);
      border-radius: 12px;
      overflow: hidden;
      transition: all 0.25s;
      position: relative;
    }
    .menu-card:hover {
      transform: translateY(-4px);
      border-color: rgba(232,21,27,0.4);
      box-shadow: 0 12px 40px rgba(0,0,0,0.5);
    }

    .card-emoji-wrap {
      height: 130px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 4rem;
      position: relative;
      overflow: hidden;
    }
    .card-emoji-wrap::after {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(ellipse at center, rgba(232,21,27,0.1) 0%, transparent 70%);
    }

    .card-tag {
      position: absolute;
      top: 10px;
      left: 10px;
      background: var(--yellow);
      color: var(--black);
      font-size: 0.6rem;
      font-weight: 900;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      padding: 3px 8px;
      border-radius: 2px;
    }
    .card-tag.hot { background: var(--red); color: var(--white); }

    .card-body {
      padding: 16px 18px 18px;
    }

    .card-name {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 1.5rem;
      letter-spacing: 0.05em;
      margin-bottom: 4px;
    }

    .card-desc {
      font-size: 0.8rem;
      color: rgba(255,255,255,0.45);
      line-height: 1.5;
      margin-bottom: 14px;
    }

    .card-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .card-price {
      display: flex;
      flex-direction: column;
    }
    .price-label { font-size: 0.65rem; color: rgba(255,255,255,0.35); letter-spacing: 0.1em; text-transform: uppercase; }
    .price-value {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 1.6rem;
      color: var(--yellow);
      line-height: 1;
    }

    .add-btn {
      width: 44px;
      height: 44px;
      background: var(--red);
      color: var(--white);
      border: none;
      border-radius: 50%;
      font-size: 1.4rem;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.2s;
      box-shadow: 0 4px 12px rgba(232,21,27,0.4);
      flex-shrink: 0;
    }
    .add-btn:hover {
      background: var(--red-light);
      transform: scale(1.1);
    }
    .add-btn:active { transform: scale(0.95); }

    /* ─── CART ─── */
    .cart-section {
      background: var(--black);
      padding: 0 20px 80px;
      max-width: 700px;
      margin: 0 auto;
    }

    .cart-box {
      background: var(--dark2);
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: 16px;
      overflow: hidden;
    }

    .cart-header {
      padding: 20px 24px;
      border-bottom: 1px solid rgba(255,255,255,0.07);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .cart-title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 1.6rem;
      letter-spacing: 0.05em;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .cart-count {
      background: var(--red);
      color: var(--white);
      font-family: 'Barlow', sans-serif;
      font-size: 0.75rem;
      font-weight: 900;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .clear-btn {
      background: transparent;
      border: 1px solid rgba(255,255,255,0.15);
      color: rgba(255,255,255,0.4);
      font-family: 'Barlow', sans-serif;
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.05em;
      padding: 6px 14px;
      border-radius: 4px;
      cursor: pointer;
      transition: all 0.2s;
    }
    .clear-btn:hover { border-color: var(--red); color: var(--red); }

    .cart-empty {
      padding: 50px 24px;
      text-align: center;
      color: rgba(255,255,255,0.2);
    }
    .cart-empty-icon { font-size: 3rem; margin-bottom: 12px; }
    .cart-empty p { font-size: 0.9rem; letter-spacing: 0.05em; }

    .cart-items { padding: 0; list-style: none; }

    .cart-item {
      display: flex;
      align-items: center;
      gap: 14px;
      padding: 14px 24px;
      border-bottom: 1px solid rgba(255,255,255,0.05);
      animation: slideIn 0.25s ease both;
    }
    .cart-item-emoji { font-size: 1.5rem; width: 36px; text-align: center; }
    .cart-item-info { flex: 1; }
    .cart-item-name { font-weight: 700; font-size: 0.9rem; }
    .cart-item-price { font-size: 0.8rem; color: var(--yellow); font-weight: 600; margin-top: 2px; }
    .cart-item-remove {
      background: transparent;
      border: none;
      color: rgba(255,255,255,0.2);
      font-size: 1.1rem;
      cursor: pointer;
      padding: 4px 8px;
      border-radius: 4px;
      transition: all 0.2s;
      line-height: 1;
    }
    .cart-item-remove:hover { color: var(--red); background: rgba(232,21,27,0.1); }

    .cart-footer {
      padding: 20px 24px;
      border-top: 1px solid rgba(255,255,255,0.07);
    }

    .cart-total-row {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      margin-bottom: 20px;
    }
    .total-label { font-size: 0.75rem; color: rgba(255,255,255,0.4); letter-spacing: 0.15em; text-transform: uppercase; margin-bottom: 4px; }
    .total-value {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 2.4rem;
      color: var(--yellow);
      line-height: 1;
    }
    .total-items { font-size: 0.8rem; color: rgba(255,255,255,0.3); text-align: right; }

    .whatsapp-btn {
      width: 100%;
      background: #25D366;
      color: var(--white);
      font-family: 'Barlow', sans-serif;
      font-weight: 800;
      font-size: 1.05rem;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      padding: 18px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: all 0.2s;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      box-shadow: 0 6px 24px rgba(37,211,102,0.3);
    }
    .whatsapp-btn:hover {
      background: #20bd5a;
      transform: translateY(-2px);
      box-shadow: 0 10px 32px rgba(37,211,102,0.5);
    }
    .whatsapp-btn:disabled {
      background: var(--dark3);
      color: rgba(255,255,255,0.2);
      box-shadow: none;
      cursor: not-allowed;
      transform: none;
    }
    .whatsapp-icon { font-size: 1.3rem; }

    /* ─── TOAST ─── */
    .toast {
      position: fixed;
      bottom: 30px;
      left: 50%;
      transform: translateX(-50%) translateY(100px);
      background: var(--dark2);
      border: 1px solid rgba(255,255,255,0.1);
      border-left: 3px solid var(--yellow);
      color: var(--white);
      font-weight: 600;
      font-size: 0.85rem;
      padding: 12px 22px;
      border-radius: 8px;
      white-space: nowrap;
      z-index: 9999;
      transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
      box-shadow: 0 8px 32px rgba(0,0,0,0.5);
    }
    .toast.show { transform: translateX(-50%) translateY(0); }

    /* ─── FOOTER ─── */
    footer {
      background: var(--dark);
      border-top: 1px solid rgba(255,255,255,0.05);
      text-align: center;
      padding: 40px 20px;
    }
    .footer-logo {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 3rem;
      color: var(--red);
      letter-spacing: 0.1em;
      text-shadow: 2px 2px 0 var(--yellow);
    }
    .footer-text {
      font-size: 0.8rem;
      color: rgba(255,255,255,0.25);
      margin-top: 10px;
      letter-spacing: 0.1em;
    }

    /* ─── ANIMATIONS ─── */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    @keyframes bounce {
      0%, 100% { transform: translateX(-50%) translateY(0); }
      50% { transform: translateX(-50%) translateY(8px); }
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateX(-12px); }
      to { opacity: 1; transform: translateX(0); }
    }

    /* ─── RESPONSIVE ─── */
    @media (max-width: 600px) {
      .hero-title { text-shadow: 3px 3px 0 var(--red); }
      .stats-bar { gap: 16px; }
      .menu-grid { grid-template-columns: 1fr 1fr; gap: 12px; }
      .card-body { padding: 12px 14px 14px; }
      .card-name { font-size: 1.2rem; }
      .cart-section { padding: 0 12px 60px; }
    }
    @media (max-width: 380px) {
      .menu-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

<!-- ─── HERO ─── -->
<section class="hero" id="home">
  <div class="hero-bg"></div>
  <div class="hero-stripes"></div>
  <div class="hero-content">
    <div class="hero-badge">🔥 Aberto agora · Delivery disponível</div>
    <h1 class="hero-title">PIZZA<span class="hero-emoji">🍕</span></h1>
    <p class="hero-sub">Os melhores lanches da cidade — <span>rápido, gostoso, na sua mão</span></p>
    <div class="hero-cta">
      <a href="#cardapio" class="btn-primary">Ver Cardápio</a>
      <a href="#pedido" class="btn-secondary">Meu Pedido</a>
    </div>
  </div>
  <div class="hero-scroll">scroll</div>
</section>

<!-- ─── STATS ─── -->
<div class="stats-bar">
  <div class="stat">
    <div class="stat-num">+500</div>
    <div class="stat-label">Pedidos/Mês</div>
  </div>
  <div class="stat">
    <div class="stat-num">20min</div>
    <div class="stat-label">Tempo Médio</div>
  </div>
  <div class="stat">
    <div class="stat-num">4.9★</div>
    <div class="stat-label">Avaliação</div>
  </div>
  <div class="stat">
    <div class="stat-num">R$0</div>
    <div class="stat-label">Entrega Grátis</div>
  </div>
</div>

<!-- ─── MENU ─── -->
<section class="menu-section" id="cardapio">
  <div class="section-header">
    <div class="section-label">🍔 Escolha o seu</div>
    <h2 class="section-title">Card<span>á</span>pio</h2>
  </div>

  <div class="category-tabs">
    <button class="tab-btn active" onclick="filterCategory('todos')">Todos</button>
    <button class="tab-btn" onclick="filterCategory('burgers')">🍔 Hambúrgueres</button>
    <button class="tab-btn" onclick="filterCategory('pizzas')">🍕 Pizzas</button>
    <button class="tab-btn" onclick="filterCategory('bebidas')">🥤 Bebidas</button>
    <button class="tab-btn" onclick="filterCategory('combos')">⭐ Combos</button>
  </div>

  <div class="menu-grid">
    <!-- BURGERS -->
    <div class="menu-card" data-cat="burgers">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#1e0a0a,#1a1010);">
        <span>🍔</span>
        <span class="card-tag">clássico</span>
      </div>
      <div class="card-body">
        <div class="card-name">X-Burger</div>
        <div class="card-desc">Pão brioche, hambúrguer 150g, queijo, alface, tomate e maionese especial.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">por apenas</span>
            <span class="price-value">R$12</span>
          </div>
          <button class="add-btn" onclick="addItem('X-Burger 🍔', 12)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <div class="menu-card" data-cat="burgers">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#1a100a,#18100a);">
        <span>🥩</span>
        <span class="card-tag hot">🔥 top</span>
      </div>
      <div class="card-body">
        <div class="card-name">X-Tudo</div>
        <div class="card-desc">Pão brioche, hambúrguer duplo, bacon, ovo, queijo, cheddar, alface e tomate.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">por apenas</span>
            <span class="price-value">R$18</span>
          </div>
          <button class="add-btn" onclick="addItem('X-Tudo 🥩', 18)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <div class="menu-card" data-cat="burgers">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#0a140a,#101810);">
        <span>🌿</span>
      </div>
      <div class="card-body">
        <div class="card-name">X-Salada</div>
        <div class="card-desc">Pão integral, hambúrguer grelhado, mix de folhas, tomate, pepino e molho fit.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">por apenas</span>
            <span class="price-value">R$15</span>
          </div>
          <button class="add-btn" onclick="addItem('X-Salada 🌿', 15)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <div class="menu-card" data-cat="burgers">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#1a0a0a,#160808);">
        <span>🔥</span>
        <span class="card-tag hot">🌶 picante</span>
      </div>
      <div class="card-body">
        <div class="card-name">X-Bacon</div>
        <div class="card-desc">Pão australiano, hambúrguer 200g, bacon crocante, cheddar e jalapeños.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">por apenas</span>
            <span class="price-value">R$20</span>
          </div>
          <button class="add-btn" onclick="addItem('X-Bacon 🔥', 20)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <!-- PIZZAS -->
    <div class="menu-card" data-cat="pizzas">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#1a100a,#16100a);">
        <span>🍕</span>
        <span class="card-tag">favorita</span>
      </div>
      <div class="card-body">
        <div class="card-name">Pizza Calabresa</div>
        <div class="card-desc">Molho de tomate artesanal, muçarela, calabresa fatiada e orégano.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">por apenas</span>
            <span class="price-value">R$25</span>
          </div>
          <button class="add-btn" onclick="addItem('Pizza Calabresa 🍕', 25)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <div class="menu-card" data-cat="pizzas">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#0e120a,#0a100a);">
        <span>🧀</span>
      </div>
      <div class="card-body">
        <div class="card-name">Pizza 4 Queijos</div>
        <div class="card-desc">Muçarela, parmesão, provolone e catupiry no molho de tomate temperado.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">por apenas</span>
            <span class="price-value">R$28</span>
          </div>
          <button class="add-btn" onclick="addItem('Pizza 4 Queijos 🧀', 28)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <div class="menu-card" data-cat="pizzas">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#1a0a10,#160a0e);">
        <span>🍗</span>
        <span class="card-tag hot">🔥 top</span>
      </div>
      <div class="card-body">
        <div class="card-name">Pizza Frango</div>
        <div class="card-desc">Frango desfiado temperado, catupiry, muçarela e milho verde.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">por apenas</span>
            <span class="price-value">R$26</span>
          </div>
          <button class="add-btn" onclick="addItem('Pizza Frango 🍗', 26)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <!-- BEBIDAS -->
    <div class="menu-card" data-cat="bebidas">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#0a0e1a,#0a0c18);">
        <span>🥤</span>
      </div>
      <div class="card-body">
        <div class="card-name">Refrigerante</div>
        <div class="card-desc">Coca-Cola, Guaraná, Sprite ou Fanta. Lata 350ml gelada.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">por apenas</span>
            <span class="price-value">R$6</span>
          </div>
          <button class="add-btn" onclick="addItem('Refrigerante 🥤', 6)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <div class="menu-card" data-cat="bebidas">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#0a1814,#081410);">
        <span>🧃</span>
      </div>
      <div class="card-body">
        <div class="card-name">Suco Natural</div>
        <div class="card-desc">Laranja, limão, maracujá ou abacaxi. 500ml feito na hora.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">por apenas</span>
            <span class="price-value">R$9</span>
          </div>
          <button class="add-btn" onclick="addItem('Suco Natural 🧃', 9)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <div class="menu-card" data-cat="bebidas">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#0a0a12,#080810);">
        <span>🍺</span>
      </div>
      <div class="card-body">
        <div class="card-name">Água / Água com Gás</div>
        <div class="card-desc">Mineral gelada, sem ou com gás. 500ml.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">por apenas</span>
            <span class="price-value">R$4</span>
          </div>
          <button class="add-btn" onclick="addItem('Água 💧', 4)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <!-- COMBOS -->
    <div class="menu-card" data-cat="combos">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#1a120a,#16100a);">
        <span>⭐</span>
        <span class="card-tag">combo</span>
      </div>
      <div class="card-body">
        <div class="card-name">Combo Clássico</div>
        <div class="card-desc">X-Burger + Fritas P + Refrigerante. A combinação perfeita!</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">de R$24 por</span>
            <span class="price-value">R$20</span>
          </div>
          <button class="add-btn" onclick="addItem('Combo Clássico ⭐', 20)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <div class="menu-card" data-cat="combos">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#1a0a0a,#160808);">
        <span>👑</span>
        <span class="card-tag hot">🔥 supremo</span>
      </div>
      <div class="card-body">
        <div class="card-name">PIZZA Supremo</div>
        <div class="card-desc">X-Tudo + Fritas G + Refrigerante + sobremesa. O combo dos campeões!</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">de R$36 por</span>
            <span class="price-value">R$30</span>
          </div>
          <button class="add-btn" onclick="addItem('PIZZA Supremo 👑', 30)" title="Adicionar">+</button>
        </div>
      </div>
    </div>

    <div class="menu-card" data-cat="combos">
      <div class="card-emoji-wrap" style="background: linear-gradient(135deg,#0a0e1a,#0a0c16);">
        <span>🍕🥤</span>
      </div>
      <div class="card-body">
        <div class="card-name">Combo Pizza</div>
        <div class="card-desc">Pizza Calabresa (fatia dupla) + 2 Refrigerantes gelados.</div>
        <div class="card-footer">
          <div class="card-price">
            <span class="price-label">de R$38 por</span>
            <span class="price-value">R$32</span>
          </div>
          <button class="add-btn" onclick="addItem('Combo Pizza 🍕', 32)" title="Adicionar">+</button>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ─── CART ─── -->
<section class="cart-section" id="pedido">
  <div class="section-header">
    <div class="section-label">🛒 revisar e finalizar</div>
    <h2 class="section-title">Seu <span>Pedido</span></h2>
  </div>

  <div class="cart-box">
    <div class="cart-header">
      <div class="cart-title">
        Carrinho
        <span class="cart-count" id="cart-count">0</span>
      </div>
      <button class="clear-btn" onclick="clearCart()">Limpar tudo</button>
    </div>

    <div id="cart-empty" class="cart-empty">
      <div class="cart-empty-icon">🛒</div>
      <p>Seu carrinho está vazio.<br>Adicione itens do cardápio!</p>
    </div>

    <ul class="cart-items" id="cart-list"></ul>

    <div class="cart-footer">
      <div class="cart-total-row">
        <div>
          <div class="total-label">Total do pedido</div>
          <div class="total-value">R$ <span id="total">0,00</span></div>
        </div>
        <div class="total-items" id="total-items"></div>
      </div>
      <button class="whatsapp-btn" id="whatsapp-btn" onclick="sendWhatsApp()" disabled>
        <span class="whatsapp-icon">📱</span>
        Pedir pelo WhatsApp
      </button>
    </div>
  </div>
</section>

<!-- ─── FOOTER ─── -->
<footer>
  <div class="footer-logo">PIZZA 🍕</div>
  <p class="footer-text">Os melhores lanches da cidade — feitos com amor e muito sabor</p>
  <p class="footer-text" style="margin-top:8px;">© 2025 PIZZA Lanches & Hamburgueria</p>
</footer>

<!-- ─── TOAST ─── -->
<div class="toast" id="toast"></div>

<script>
  let cart = [];

  function addItem(name, price) {
    cart.push({ name, price });
    updateCart();
    showToast(`${name} adicionado! ✅`);
    // Pulse animation on count
    const count = document.getElementById('cart-count');
    count.style.transform = 'scale(1.5)';
    setTimeout(() => count.style.transform = '', 250);
  }

  function removeItem(index) {
    cart.splice(index, 1);
    updateCart();
  }

  function clearCart() {
    if (cart.length === 0) return;
    cart = [];
    updateCart();
    showToast('Carrinho limpo 🗑️');
  }

  function updateCart() {
    const list = document.getElementById('cart-list');
    const totalEl = document.getElementById('total');
    const countEl = document.getElementById('cart-count');
    const emptyEl = document.getElementById('cart-empty');
    const whatsBtn = document.getElementById('whatsapp-btn');
    const totalItems = document.getElementById('total-items');

    list.innerHTML = '';

    const total = cart.reduce((sum, item) => sum + item.price, 0);

    if (cart.length === 0) {
      emptyEl.style.display = 'block';
      whatsBtn.disabled = true;
      totalItems.textContent = '';
    } else {
      emptyEl.style.display = 'none';
      whatsBtn.disabled = false;
      totalItems.textContent = `${cart.length} ${cart.length === 1 ? 'item' : 'itens'}`;

      cart.forEach((item, index) => {
        const li = document.createElement('li');
        li.className = 'cart-item';
        li.innerHTML = `
          <span class="cart-item-emoji">${getEmoji(item.name)}</span>
          <div class="cart-item-info">
            <div class="cart-item-name">${item.name}</div>
            <div class="cart-item-price">R$ ${item.price.toFixed(2).replace('.', ',')}</div>
          </div>
          <button class="cart-item-remove" onclick="removeItem(${index})" title="Remover">✕</button>
        `;
        list.appendChild(li);
      });
    }

    totalEl.textContent = total.toFixed(2).replace('.', ',');
    countEl.textContent = cart.length;
    countEl.style.transition = 'transform 0.2s';
  }

  function getEmoji(name) {
    if (name.includes('🍔')) return '🍔';
    if (name.includes('🥩')) return '🥩';
    if (name.includes('🌿')) return '🌿';
    if (name.includes('🔥')) return '🔥';
    if (name.includes('🍕')) return '🍕';
    if (name.includes('🧀')) return '🧀';
    if (name.includes('🍗')) return '🍗';
    if (name.includes('🥤')) return '🥤';
    if (name.includes('🧃')) return '🧃';
    if (name.includes('💧')) return '💧';
    if (name.includes('⭐')) return '⭐';
    if (name.includes('👑')) return '👑';
    return '🍽️';
  }

  function sendWhatsApp() {
    if (cart.length === 0) return;

    const total = cart.reduce((sum, item) => sum + item.price, 0);
    let message = '🍕 *Pedido PIZZA*\n\n';
    message += '*Itens:*\n';

    cart.forEach(item => {
      message += `• ${item.name} — R$ ${item.price.toFixed(2).replace('.', ',')}\n`;
    });

    message += `\n💰 *Total: R$ ${total.toFixed(2).replace('.', ',')}*\n`;
    message += '\n📍 _Aguardo confirmação do endereço!_';

    const phone = '5583999999999'; // ← COLOQUE SEU NÚMERO AQUI
    const url = `https://wa.me/${phone}?text=${encodeURIComponent(message)}`;
    window.open(url, '_blank');
  }

  function filterCategory(cat) {
    // Update tab buttons
    document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
    event.target.classList.add('active');

    // Show/hide cards
    const cards = document.querySelectorAll('.menu-card');
    cards.forEach(card => {
      if (cat === 'todos' || card.dataset.cat === cat) {
        card.style.display = '';
        card.style.animation = 'fadeUp 0.3s ease both';
      } else {
        card.style.display = 'none';
      }
    });
  }

  function showToast(msg) {
    const toast = document.getElementById('toast');
    toast.textContent = msg;
    toast.classList.add('show');
    setTimeout(() => toast.classList.remove('show'), 2500);
  }
</script>
</body>
</html>
