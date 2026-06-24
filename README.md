<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MY K-POP SIDE (salwa)</title>
  <!-- Font Awesome & Google Fonts -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Quicksand', sans-serif;
    }

    body {
      background: #f8f0f7;
      color: #2d1b2b;
    }

    /* header */
    .top-bar {
      background: #6a1b4d;
      color: white;
      padding: 8px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      font-size: 14px;
    }
    .top-bar a {
      color: #ffd9f0;
      text-decoration: none;
      margin-left: 15px;
    }
    .top-bar a:hover {
      color: white;
    }

    .main-header {
      background: white;
      padding: 12px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      box-shadow: 0 2px 10px rgba(106, 27, 77, 0.1);
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .logo h1 {
      font-size: 28px;
      font-weight: 700;
      color: #6a1b4d;
    }
    .logo h1 i {
      color: #ff7eb3;
      margin-right: 8px;
    }
    .logo span {
      font-size: 14px;
      font-weight: 400;
      color: #a05a7e;
      display: block;
      margin-top: -6px;
      letter-spacing: 1px;
    }

    .nav-links {
      display: flex;
      gap: 25px;
      align-items: center;
      flex-wrap: wrap;
    }
    .nav-links a {
      text-decoration: none;
      color: #2d1b2b;
      font-weight: 600;
      font-size: 16px;
      transition: 0.3s;
    }
    .nav-links a:hover {
      color: #b34180;
      transform: translateY(-2px);
    }
    .nav-links .cart-icon {
      position: relative;
      font-size: 22px;
      color: #6a1b4d;
    }
    .nav-links .cart-icon span {
      position: absolute;
      top: -10px;
      right: -12px;
      background: #e84393;
      color: white;
      font-size: 12px;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 30px;
    }
    .btn-login {
      background: #6a1b4d;
      color: white !important;
      padding: 8px 18px;
      border-radius: 50px;
      font-weight: 600;
      transition: 0.3s;
    }
    .btn-login:hover {
      background: #8a2b62;
      transform: scale(1.05);
    }

    /* hero animasi uang */
    .hero-money {
      background: linear-gradient(145deg, #fce4ec, #f8e0f0);
      padding: 30px 20px;
      display: flex;
      justify-content: center;
      align-items: center;
      flex-wrap: wrap;
      gap: 30px;
      border-bottom: 3px solid #d9b0c9;
    }
    .money-box {
      display: flex;
      align-items: center;
      gap: 15px;
      background: white;
      padding: 12px 28px;
      border-radius: 60px;
      box-shadow: 0 8px 20px rgba(106, 27, 77, 0.15);
    }
    .money-box i {
      font-size: 34px;
      color: #27ae60;
      animation: spinMoney 3s infinite linear;
    }
    @keyframes spinMoney {
      0% { transform: rotateY(0deg) scale(1); }
      50% { transform: rotateY(180deg) scale(1.1); }
      100% { transform: rotateY(360deg) scale(1); }
    }
    .money-box .saldo {
      font-weight: 700;
      font-size: 18px;
      color: #2d1b2b;
    }
    .money-box .saldo span {
      color: #6a1b4d;
      background: #f1d9e9;
      padding: 3px 14px;
      border-radius: 40px;
      margin-left: 8px;
    }
    .btn-topup {
      background: #ffb3d1;
      border: none;
      padding: 10px 25px;
      border-radius: 40px;
      font-weight: 700;
      color: #4a1a3a;
      cursor: pointer;
      transition: 0.3s;
      box-shadow: 0 4px 8px rgba(0,0,0,0.05);
    }
    .btn-topup:hover {
      background: #ff8fba;
      transform: scale(1.03);
    }

    /* kategori filter */
    .category-filter {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 25px;
    }
    .category-filter button {
      background: white;
      border: 2px solid #d9b0c9;
      padding: 8px 22px;
      border-radius: 40px;
      font-weight: 600;
      color: #4a1a3a;
      cursor: pointer;
      transition: 0.2s;
    }
    .category-filter button:hover, .category-filter button.active {
      background: #6a1b4d;
      color: white;
      border-color: #6a1b4d;
    }

    /* produk grid */
    .container {
      max-width: 1300px;
      margin: 30px auto;
      padding: 0 20px;
    }
    .section-title {
      font-size: 28px;
      font-weight: 700;
      color: #4a1a3a;
      border-left: 8px solid #b34180;
      padding-left: 18px;
      margin-bottom: 25px;
    }
    .product-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 25px;
    }
    .product-card {
      background: white;
      border-radius: 28px;
      padding: 16px 12px 18px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.04);
      transition: 0.25s ease;
      text-align: center;
      border: 1px solid #f0dce8;
    }
    .product-card:hover {
      transform: translateY(-10px);
      box-shadow: 0 18px 35px rgba(106, 27, 77, 0.15);
      border-color: #d9a5c4;
    }
    .product-card img {
      width: 100%;
      height: 160px;
      object-fit: cover;
      border-radius: 20px;
      background: #fce8f2;
    }
    .product-card .badge {
      display: inline-block;
      background: #e84393;
      color: white;
      font-size: 11px;
      padding: 2px 12px;
      border-radius: 30px;
      margin-top: 6px;
      font-weight: 700;
    }
    .product-card h3 {
      font-size: 16px;
      margin: 10px 0 4px;
      color: #2d1b2b;
    }
    .product-card .price {
      font-weight: 700;
      color: #b34180;
      font-size: 18px;
    }
    .product-card .price small {
      font-size: 12px;
      color: #8f6f82;
      font-weight: 400;
      text-decoration: line-through;
      margin-left: 6px;
    }
    .btn-buy {
      background: #6a1b4d;
      color: white;
      border: none;
      padding: 10px 0;
      width: 100%;
      border-radius: 40px;
      font-weight: 700;
      margin-top: 12px;
      cursor: pointer;
      transition: 0.2s;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      font-size: 14px;
    }
    .btn-buy:hover {
      background: #8a2b62;
      transform: scale(1.02);
    }

    /* K-POP INFO & MUSIK */
    .kpop-section {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 30px;
      margin-top: 40px;
    }
    @media (max-width: 900px) {
      .kpop-section {
        grid-template-columns: 1fr;
      }
    }

    .kpop-info {
      background: white;
      border-radius: 30px;
      padding: 24px 28px;
      border: 1px solid #eddae6;
      box-shadow: 0 8px 20px rgba(0,0,0,0.04);
    }
    .kpop-info h3 {
      font-size: 22px;
      color: #6a1b4d;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .kpop-info h3 i {
      color: #e84393;
    }
    .kpop-info .news-item {
      padding: 12px 0;
      border-bottom: 1px solid #f1e0eb;
      display: flex;
      gap: 14px;
      align-items: flex-start;
    }
    .kpop-info .news-item:last-child {
      border-bottom: none;
    }
    .kpop-info .news-item .date {
      font-size: 12px;
      color: #a05a7e;
      font-weight: 700;
      min-width: 70px;
      background: #f8eef5;
      padding: 2px 10px;
      border-radius: 20px;
      text-align: center;
    }
    .kpop-info .news-item p {
      font-size: 15px;
      line-height: 1.5;
      color: #2d1b2b;
    }
    .kpop-info .news-item p strong {
      color: #b34180;
    }

    /* Player Musik */
    .music-player {
      background: white;
      border-radius: 30px;
      padding: 24px 28px;
      border: 1px solid #eddae6;
      box-shadow: 0 8px 20px rgba(0,0,0,0.04);
    }
    .music-player h3 {
      font-size: 22px;
      color: #6a1b4d;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .music-player h3 i {
      color: #e84393;
    }
    .playlist {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .playlist .song {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 16px;
      background: #f8f0f7;
      border-radius: 50px;
      transition: 0.2s;
      cursor: pointer;
    }
    .playlist .song:hover {
      background: #f0dce8;
    }
    .playlist .song .info {
      display: flex;
      align-items: center;
      gap: 14px;
    }
    .playlist .song .info .num {
      font-weight: 700;
      color: #a05a7e;
      font-size: 14px;
      width: 28px;
      text-align: center;
    }
    .playlist .song .info .title {
      font-weight: 600;
      color: #2d1b2b;
    }
    .playlist .song .info .artist {
      font-size: 13px;
      color: #8f6f82;
      margin-left: 8px;
    }
    .playlist .song .play-btn {
      background: #6a1b4d;
      color: white;
      border: none;
      width: 36px;
      height: 36px;
      border-radius: 50%;
      cursor: pointer;
      transition: 0.2s;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .playlist .song .play-btn:hover {
      background: #8a2b62;
      transform: scale(1.05);
    }
    .playlist .song .play-btn.playing {
      background: #e84393;
    }
    .now-playing {
      margin-top: 16px;
      text-align: center;
      padding: 12px;
      background: #fce8f2;
      border-radius: 40px;
      font-weight: 600;
      color: #4a1a3a;
    }
    .now-playing i {
      color: #e84393;
      margin-right: 8px;
    }

    /* keranjang */
    .cart-side {
      background: white;
      padding: 18px 20px 25px;
      border-radius: 30px;
      margin-top: 40px;
      box-shadow: 0 8px 25px rgba(0,0,0,0.05);
      border: 1px solid #eddae6;
    }
    .cart-side h2 {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 22px;
      color: #4a1a3a;
      border-bottom: 2px dashed #d9b0c9;
      padding-bottom: 12px;
    }
    .cart-items {
      min-height: 70px;
      padding: 10px 0;
    }
    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 0;
      border-bottom: 1px solid #f1e0eb;
    }
    .cart-item span {
      font-weight: 600;
    }
    .cart-total {
      font-size: 20px;
      font-weight: 700;
      margin-top: 12px;
      text-align: right;
      color: #6a1b4d;
    }

    /* footer */
    .footer-info {
      background: #2d1b2b;
      color: #f0dce8;
      padding: 30px 20px;
      margin-top: 40px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 15px;
    }
    .footer-info div i {
      width: 28px;
      color: #ffb3d1;
    }
    .footer-info a {
      color: #ffb3d1;
      text-decoration: none;
    }
    .footer-info a:hover {
      color: white;
    }

    /* login modal */
    .modal {
      display: none;
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(0,0,0,0.5);
      justify-content: center;
      align-items: center;
      z-index: 999;
    }
    .modal-content {
      background: white;
      padding: 35px 30px;
      border-radius: 40px;
      max-width: 380px;
      width: 90%;
      text-align: center;
      animation: fadeUp 0.3s;
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .modal-content h2 {
      color: #6a1b4d;
      margin-bottom: 20px;
    }
    .modal-content input {
      width: 100%;
      padding: 12px 16px;
      margin: 8px 0;
      border: 2px solid #e8d5e2;
      border-radius: 60px;
      font-weight: 500;
    }
    .modal-content .btn-login-modal {
      background: #6a1b4d;
      color: white;
      border: none;
      padding: 12px;
      width: 100%;
      border-radius: 60px;
      font-weight: 700;
      font-size: 18px;
      cursor: pointer;
      transition: 0.2s;
    }
    .modal-content .btn-login-modal:hover {
      background: #8a2b62;
    }
    .modal-close {
      float: right;
      font-size: 26px;
      cursor: pointer;
      color: #6a1b4d;
    }

    /* responsive */
    @media (max-width: 700px) {
      .main-header { flex-direction: column; gap: 12px; align-items: start; }
      .top-bar { flex-direction: column; align-items: start; gap: 5px; }
      .hero-money { flex-direction: column; align-items: stretch; }
      .money-box { justify-content: center; }
    }
  </style>
</head>
<body>

<!-- TOP BAR -->
<div class="top-bar">
  <div><i class="fas fa-phone-alt"></i> 2005200404112008 &nbsp;|&nbsp; <i class="fas fa-envelope"></i> ricky20@gmail.com</div>
  <div>
    <i class="fas fa-map-pin"></i> Jl. Harapan Cinta No.23
    <a href="#" id="loginOpenBtn"><i class="fas fa-user-circle"></i> Login</a>
  </div>
</div>

<!-- HEADER -->
<header class="main-header">
  <div class="logo">
    <h1><i class="fas fa-music"></i> MY K-POP SIDE</h1>
    <span>salwa · your vibe, your album</span>
  </div>
  <div class="nav-links">
    <a href="#">HOME</a>
    <a href="#">ALBUMS</a>
    <a href="#">MD</a>
    <a href="#">EVENT</a>
    <a href="#" class="cart-icon" id="cartToggle">
      <i class="fas fa-shopping-bag"></i>
      <span id="cartCount">0</span>
    </a>
    <a href="#" class="btn-login" id="loginOpenBtn2"><i class="fas fa-sign-in-alt"></i> LOGIN</a>
  </div>
</header>

<!-- HERO UANG + SALDO -->
<div class="hero-money">
  <div class="money-box">
    <i class="fas fa-coins"></i>
    <div class="saldo">SALDO <span id="saldoDisplay">Rp 150.000</span></div>
  </div>
  <button class="btn-topup" id="topupBtn"><i class="fas fa-plus-circle"></i> Isi Saldo +Rp 50.000</button>
  <div style="font-size:14px; color:#7a4d6a;"><i class="fas fa-gift"></i> dapatkan bonus 5% tiap top up!</div>
</div>

<!-- PRODUK -->
<div class="container">
  <h2 class="section-title"><i class="fas fa-compact-disc"></i> ALL PRODUCTS</h2>
  
  <!-- Filter Kategori -->
  <div class="category-filter">
    <button class="active" data-filter="all">All</button>
    <button data-filter="album">Album</button>
    <button data-filter="lightstick">Lightstick</button>
    <button data-filter="photocard">Photocard</button>
    <button data-filter="md">MD / Merch</button>
  </div>

  <div class="product-grid" id="productGrid">
    <!-- ALBUM -->
    <div class="product-card" data-category="album" data-id="1" data-name="BTS - BE (Deluxe)" data-price="185000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=BTS+BE" alt="BTS BE">
      <span class="badge">Best Seller</span>
      <h3>BTS - BE (Deluxe)</h3>
      <div class="price">Rp 185.000 <small>Rp 210.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="album" data-id="2" data-name="BLACKPINK - BORN PINK" data-price="165000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=BLACKPINK+BORN+PINK" alt="BLACKPINK">
      <h3>BLACKPINK - BORN PINK</h3>
      <div class="price">Rp 165.000 <small>Rp 190.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="album" data-id="3" data-name="NCT 127 - 2 BADDIES" data-price="175000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=NCT+127+2+BADDIES" alt="NCT">
      <h3>NCT 127 - 2 BADDIES</h3>
      <div class="price">Rp 175.000 <small>Rp 200.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="album" data-id="4" data-name="TWICE - BETWEEN 1&2" data-price="155000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=TWICE+BETWEEN+1%262" alt="TWICE">
      <h3>TWICE - BETWEEN 1&2</h3>
      <div class="price">Rp 155.000 <small>Rp 175.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="album" data-id="5" data-name="SEVENTEEN - FACE THE SUN" data-price="198000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=SEVENTEEN+FACE+THE+SUN" alt="SEVENTEEN">
      <h3>SEVENTEEN - FACE THE SUN</h3>
      <div class="price">Rp 198.000 <small>Rp 225.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="album" data-id="6" data-name="STRAY KIDS - MAXIDENT" data-price="168000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=STRAY+KIDS+MAXIDENT" alt="SKZ">
      <h3>STRAY KIDS - MAXIDENT</h3>
      <div class="price">Rp 168.000 <small>Rp 189.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="album" data-id="7" data-name="NEWJEANS - Get Up" data-price="145000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=NEWJEANS+GET+UP" alt="NEWJEANS">
      <span class="badge">New</span>
      <h3>NEWJEANS - Get Up</h3>
      <div class="price">Rp 145.000 <small>Rp 168.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="album" data-id="8" data-name="IVE - I've IVE" data-price="158000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=IVE+IVE" alt="IVE">
      <h3>IVE - I've IVE</h3>
      <div class="price">Rp 158.000 <small>Rp 180.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>

    <!-- LIGHTSTICK -->
    <div class="product-card" data-category="lightstick" data-id="9" data-name="BTS Army Bomb Ver.3" data-price="350000">
      <img src="https://placehold.co/400x400/f0dce8/6a1b4d?text=ARMY+BOMB" alt="Army Bomb">
      <span class="badge">Official</span>
      <h3>BTS Army Bomb Ver.3</h3>
      <div class="price">Rp 350.000 <small>Rp 400.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="lightstick" data-id="10" data-name="BLACKPINK Hammer Bong" data-price="320000">
      <img src="https://placehold.co/400x400/f0dce8/6a1b4d?text=HAMMER+BONG" alt="Hammer Bong">
      <h3>BLACKPINK Hammer Bong</h3>
      <div class="price">Rp 320.000 <small>Rp 370.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="lightstick" data-id="11" data-name="SEVENTEEN Carat Bong" data-price="340000">
      <img src="https://placehold.co/400x400/f0dce8/6a1b4d?text=CARAT+BONG" alt="Carat Bong">
      <h3>SEVENTEEN Carat Bong</h3>
      <div class="price">Rp 340.000 <small>Rp 390.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="lightstick" data-id="12" data-name="TWICE Candy Bong Z" data-price="310000">
      <img src="https://placehold.co/400x400/f0dce8/6a1b4d?text=CANDY+BONG+Z" alt="Candy Bong">
      <h3>TWICE Candy Bong Z</h3>
      <div class="price">Rp 310.000 <small>Rp 360.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>

    <!-- PHOTOCARD -->
    <div class="product-card" data-category="photocard" data-id="13" data-name="BTS Photocard Set (7pcs)" data-price="85000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=BTS+PC" alt="BTS PC">
      <h3>BTS Photocard Set (7pcs)</h3>
      <div class="price">Rp 85.000 <small>Rp 110.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="photocard" data-id="14" data-name="BLACKPINK PC Set" data-price="78000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=BLACKPINK+PC" alt="BP PC">
      <h3>BLACKPINK Photocard Set</h3>
      <div class="price">Rp 78.000 <small>Rp 99.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="photocard" data-id="15" data-name="NCT Photocard Random" data-price="45000">
      <img src="https://placehold.co/400x400/fce8f2/b34180?text=NCT+PC" alt="NCT PC">
      <span class="badge">Random</span>
      <h3>NCT Photocard Random</h3>
      <div class="price">Rp 45.000 <small>Rp 60.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>

    <!-- MD / MERCH -->
    <div class="product-card" data-category="md" data-id="16" data-name="BTS Logo Hoodie" data-price="280000">
      <img src="https://placehold.co/400x400/f0dce8/6a1b4d?text=BTS+HOODIE" alt="BTS Hoodie">
      <h3>BTS Logo Hoodie (Black)</h3>
      <div class="price">Rp 280.000 <small>Rp 320.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="md" data-id="17" data-name="BLACKPINK T-Shirt" data-price="195000">
      <img src="https://placehold.co/400x400/f0dce8/6a1b4d?text=BP+TSHIRT" alt="BP Tee">
      <h3>BLACKPINK T-Shirt (Pink)</h3>
      <div class="price">Rp 195.000 <small>Rp 230.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="md" data-id="18" data-name="SEVENTEEN Keychain" data-price="65000">
      <img src="https://placehold.co/400x400/f0dce8/6a1b4d?text=SEVENTEEN+KEY" alt="SVT Keychain">
      <h3>SEVENTEEN Official Keychain</h3>
      <div class="price">Rp 65.000 <small>Rp 85.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="md" data-id="19" data-name="TWICE Tote Bag" data-price="120000">
      <img src="https://placehold.co/400x400/f0dce8/6a1b4d?text=TWICE+TOTE" alt="TWICE Tote">
      <h3>TWICE Tote Bag (Limited)</h3>
      <div class="price">Rp 120.000 <small>Rp 150.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="md" data-id="20" data-name="STRAY KIDS Sticker Pack" data-price="35000">
      <img src="https://placehold.co/400x400/f0dce8/6a1b4d?text=SKZ+STICKER" alt="SKZ Sticker">
      <h3>STRAY KIDS Sticker Pack</h3>
      <div class="price">Rp 35.000 <small>Rp 50.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
    <div class="product-card" data-category="md" data-id="21" data-name="IVE Poster Set" data-price="55000">
      <img src="https://placehold.co/400x400/f0dce8/6a1b4d?text=IVE+POSTER" alt="IVE Poster">
      <h3>IVE Poster Set (3pcs)</h3>
      <div class="price">Rp 55.000 <small>Rp 75.000</small></div>
      <button class="btn-buy add-to-cart"><i class="fas fa-cart-plus"></i> Beli</button>
    </div>
  </div>

  <!-- K-POP INFO & MUSIK -->
  <div class="kpop-section">
    <!-- Info K-POP -->
    <div class="kpop-info">
      <h3><i class="fas fa-newspaper"></i> K-POP UPDATE</h3>
      <div class="news-item">
        <span class="date">24 Jun</span>
        <p><strong>BTS</strong> merilis lagu baru "Take Two" untuk merayakan ulang tahun ke-10 ARMY!</p>
      </div>
      <div class="news-item">
        <span class="date">23 Jun</span>
        <p><strong>BLACKPINK</strong> dikonfirmasi akan mengadakan tur dunia "BORN PINK" di 30 kota.</p>
      </div>
      <div class="news-item">
        <span class="date">22 Jun</span>
        <p><strong>NEWJEANS</strong> comeback dengan mini album "Get Up" dan langsung mendominasi chart.</p>
      </div>
      <div class="news-item">
        <span class="date">21 Jun</span>
        <p><strong>SEVENTEEN</strong> memecahkan rekor penjualan album "FML" dengan 6 juta kopi!</p>
      </div>
      <div class="news-item">
        <span class="date">20 Jun</span>
        <p><strong>IVE</strong> merilis MV "I AM" yang telah mencapai 100 juta views di YouTube.</p>
      </div>
    </div>

    <!-- Player Musik -->
    <div class="music-player">
      <h3><i class="fas fa-headphones"></i> K-POP PLAYLIST</h3>
      <div class="playlist" id="playlist">
        <div class="song" data-src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3">
          <div class="info">
            <span class="num">01</span>
            <span class="title">Dynamite</span>
            <span class="artist">BTS</span>
          </div>
          <button class="play-btn"><i class="fas fa-play"></i></button>
        </div>
        <div class="song" data-src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3">
          <div class="info">
            <span class="num">02</span>
            <span class="title">How You Like That</span>
            <span class="artist">BLACKPINK</span>
          </div>
          <button class="play-btn"><i class="fas fa-play"></i></button>
        </div>
        <div class="song" data-src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3">
          <div class="info">
            <span class="num">03</span>
            <span class="title">HOT</span>
            <span class="artist">SEVENTEEN</span>
          </div>
          <button class="play-btn"><i class="fas fa-play"></i></button>
        </div>
        <div class="song" data-src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3">
          <div class="info">
            <span class="num">04</span>
            <span class="title">OMG</span>
            <span class="artist">NEWJEANS</span>
          </div>
          <button class="play-btn"><i class="fas fa-play"></i></button>
        </div>
        <div class="song" data-src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-5.mp3">
          <div class="info">
            <span class="num">05</span>
            <span class="title">ELEVEN</span>
            <span class="artist">IVE</span>
          </div>
          <button class="play-btn"><i class="fas fa-play"></i></button>
        </div>
        <div class="song" data-src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-6.mp3">
          <div class="info">
            <span class="num">06</span>
            <span class="title">Thunderous</span>
            <span class="artist">STRAY KIDS</span>
          </div>
          <button class="play-btn"><i class="fas fa-play"></i></button>
        </div>
        <div class="song" data-src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-7.mp3">
          <div class="info">
            <span class="num">07</span>
            <span class="title">Kick Back</span>
            <span class="artist">NCT 127</span>
          </div>
          <button class="play-btn"><i class="fas fa-play"></i></button>
        </div>
        <div class="song" data-src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-8.mp3">
          <div class="info">
            <span class="num">08</span>
            <span class="title">The Feels</span>
            <span class="artist">TWICE</span>
          </div>
          <button class="play-btn"><i class="fas fa-play"></i></button>
        </div>
      </div>
      <div class="now-playing" id="nowPlaying">
        <i class="fas fa-music"></i> Tidak ada lagu diputar
      </div>
    </div>
  </div>

  <!-- KERANJANG -->
  <div class="cart-side" id="cartSection">
    <h2><i class="fas fa-shopping-bag"></i> Keranjang Belanja</h2>
    <div class="cart-items" id="cartItems">
      <p style="color:#9a7a8a;">Keranjang kosong. Yuk isi!</p>
    </div>
    <div class="cart-total">Total: <span id="cartTotal">Rp 0</span></div>
    <button class="btn-buy" style="width:auto; padding:12px 30px; margin-top:10px;" id="checkoutBtn"><i class="fas fa-credit-card"></i> Checkout</button>
  </div>
</div>

<!-- FOOTER -->
<div class="footer-info">
  <div><i class="fas fa-phone-alt"></i> 2005200404112008</div>
  <div><i class="fas fa-envelope"></i> ricky20@gmail.com</div>
  <div><i class="fas fa-map-marker-alt"></i> Jl. Harapan Cinta No.23</div>
  <div><i class="far fa-copyright"></i> 2025 MY K-POP SIDE (salwa)</div>
</div>

<!-- LOGIN MODAL -->
<div class="modal" id="loginModal">
  <div class="modal-content">
    <span class="modal-close" id="loginCloseBtn">&times;</span>
    <h2><i class="fas fa-user-astronaut"></i> Login</h2>
    <input type="text" placeholder="Username / Email" value="salwa.kpop">
    <input type="password" placeholder="Password" value="••••••••">
    <button class="btn-login-modal" id="loginModalBtn"><i class="fas fa-sign-in-alt"></i> Masuk</button>
    <p style="margin-top:12px; font-size:13px; color:#7a4d6a;">demo: salwa.kpop / 123456</p>
  </div>
</div>

<script>
  (function() {
    // State
    let cart = [];
    let saldo = 150000;
    let currentAudio = null;
    let currentSongIndex = -1;

    // DOM refs
    const cartItemsDiv = document.getElementById('cartItems');
    const cartTotalSpan = document.getElementById('cartTotal');
    const cartCountSpan = document.getElementById('cartCount');
    const saldoDisplay = document.getElementById('saldoDisplay');
    const productGrid = document.getElementById('productGrid');
    const nowPlaying = document.getElementById('nowPlaying');

    function updateUI() {
      // update cart
      if (cart.length === 0) {
        cartItemsDiv.innerHTML = `<p style="color:#9a7a8a;">Keranjang kosong. Yuk isi!</p>`;
      } else {
        let html = '';
        let total = 0;
        cart.forEach((item, idx) => {
          total += item.price * item.qty;
          html += `<div class="cart-item">
            <span>${item.name} x${item.qty}</span>
            <span>Rp ${(item.price * item.qty).toLocaleString()}</span>
            <button class="remove-item" data-index="${idx}" style="background:none; border:none; color:#c0392b; font-size:18px; cursor:pointer;"><i class="fas fa-trash-alt"></i></button>
          </div>`;
        });
        cartItemsDiv.innerHTML = html;
        cartTotalSpan.textContent = 'Rp ' + total.toLocaleString();
        // attach remove events
        document.querySelectorAll('.remove-item').forEach(btn => {
          btn.addEventListener('click', function() {
            const idx = parseInt(this.dataset.index);
            cart.splice(idx, 1);
            updateUI();
          });
        });
      }
      // total & count
      const totalQty = cart.reduce((acc, i) => acc + i.qty, 0);
      cartCountSpan.textContent = totalQty;
      // saldo
      saldoDisplay.textContent = 'Rp ' + saldo.toLocaleString();
    }

    // Add to cart
    document.querySelectorAll('.add-to-cart').forEach(btn => {
      btn.addEventListener('click', function() {
        const card = this.closest('.product-card');
        const id = card.dataset.id;
        const name = card.dataset.name;
        const price = parseInt(card.dataset.price);

        const existing = cart.find(item => item.id === id);
        if (existing) {
          existing.qty += 1;
        } else {
          cart.push({ id, name, price, qty: 1 });
        }
        updateUI();
        // animasi
        this.innerHTML = '<i class="fas fa-check"></i> Ditambahkan';
        setTimeout(() => {
          this.innerHTML = '<i class="fas fa-cart-plus"></i> Beli';
        }, 800);
      });
    });

    // Checkout
    document.getElementById('checkoutBtn').addEventListener('click', function() {
      if (cart.length === 0) {
        alert('Keranjang masih kosong!');
        return;
      }
      const total = cart.reduce((acc, i) => acc + (i.price * i.qty), 0);
      if (saldo < total) {
        alert(`Saldo tidak cukup! Saldo: Rp ${saldo.toLocaleString()}, total: Rp ${total.toLocaleString()}`);
        return;
      }
      saldo -= total;
      cart = [];
      updateUI();
      alert('🎉 Pembelian berhasil! Terima kasih sudah berbelanja di MY K-POP SIDE (salwa)');
    });

    // Topup
    document.getElementById('topupBtn').addEventListener('click', function() {
      const bonus = Math.floor(50000 * 0.05);
      saldo += 50000 + bonus;
      updateUI();
      alert(`✅ Saldo bertambah Rp 50.000 + bonus ${bonus} = Rp ${(50000+bonus).toLocaleString()}`);
    });

    // Login modal
    const modal = document.getElementById('loginModal');
    const openBtns = document.querySelectorAll('#loginOpenBtn, #loginOpenBtn2');
    const closeBtn = document.getElementById('loginCloseBtn');
    openBtns.forEach(b => b.addEventListener('click', (e) => {
      e.preventDefault();
      modal.style.display = 'flex';
    }));
    closeBtn.addEventListener('click', () => modal.style.display = 'none');
    window.addEventListener('click', (e) => {
      if (e.target === modal) modal.style.display = 'none';
    });
    document.getElementById('loginModalBtn').addEventListener('click', function() {
      alert('✅ Login berhasil! Selamat datang di MY K-POP SIDE (salwa)');
      modal.style.display = 'none';
    });

    // cart toggle
    document.getElementById('cartToggle').addEventListener('click', function(e) {
      e.preventDefault();
      document.getElementById('cartSection').scrollIntoView({ behavior: 'smooth' });
    });

    // FILTER KATEGORI
    document.querySelectorAll('.category-filter button').forEach(btn => {
      btn.addEventListener('click', function() {
        document.querySelectorAll('.category-filter button').forEach(b => b.classList.remove('active'));
        this.classList.add('active');
        const filter = this.dataset.filter;
        document.querySelectorAll('.product-card').forEach(card => {
          if (filter === 'all' || card.dataset.category === filter) {
            card.style.display = 'block';
          } else {
            card.style.display = 'none';
          }
        });
      });
    });

    // === MUSIC PLAYER ===
    const playButtons = document.querySelectorAll('.play-btn');
    const songs = document.querySelectorAll('.song');

    function stopAllSongs() {
      if (currentAudio) {
        currentAudio.pause();
        currentAudio = null;
      }
      playButtons.forEach(btn => {
        btn.classList.remove('playing');
        btn.innerHTML = '<i class="fas fa-play"></i>';
      });
      nowPlaying.innerHTML = '<i class="fas fa-music"></i> Tidak ada lagu diputar';
    }

    playButtons.forEach((btn, index) => {
      btn.addEventListener('click', function(e) {
        e.stopPropagation();
        const songEl = this.closest('.song');
        const src = songEl.dataset.src;
        const title = songEl.querySelector('.title').textContent;
        const artist = songEl.querySelector('.artist').textContent;

        // Jika lagu yang sama diputar, pause
        if (currentAudio && currentSongIndex === index && !currentAudio.paused) {
          currentAudio.pause();
          this.classList.remove('playing');
          this.innerHTML = '<i class="fas fa-play"></i>';
          nowPlaying.innerHTML = '<i class="fas fa-music"></i> Tidak ada lagu diputar';
          currentAudio = null;
          currentSongIndex = -1;
          return;
        }

        // Stop semua lagu yang sedang diputar
        stopAllSongs();

        // Play lagu baru
        currentAudio = new Audio(src);
        currentAudio.play();
        currentSongIndex = index;
        this.classList.add('playing');
        this.innerHTML = '<i class="fas fa-pause"></i>';
        nowPlaying.innerHTML = `<i class="fas fa-play-circle"></i> Sedang diputar: <strong>${title}</strong> - ${artist}`;

        currentAudio.addEventListener('ended', function() {
          stopAllSongs();
          currentSongIndex = -1;
        });
      });
    });

    // animasi uang
    setInterval(() => {
      const coin = document.querySelector('.money-box i');
      if (coin) {
        coin.style.transform = 'rotateY(360deg) scale(1.1)';
        setTimeout(() => coin.style.transform = 'rotateY(0deg) scale(1)', 400);
      }
    }, 3000);

    // init UI
    updateUI();

  })();
</script>

</body>
</html>
