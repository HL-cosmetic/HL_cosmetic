<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HL COSMETIC</title>
  <style>
    :root {
      --bg: #fdf6f8;
      --surface: #ffffff;
      --surface-soft: #fae8ef;
      --primary: #b8336a;
      --primary-dark: #8e214f;
      --text: #24171d;
      --muted: #6e5862;
      --border: #edd5df;
      --shadow: 0 10px 28px rgba(184, 51, 106, 0.08);
      --radius: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      min-height: 100vh;
    }

    header {
      background: var(--surface-soft);
      border-bottom: 1px solid var(--border);
      padding: 24px 16px 20px;
      text-align: center;
    }

    .brand-title {
      font-size: 1.85rem;
      font-weight: 800;
      color: var(--primary);
      letter-spacing: 1px;
    }

    .brand-sub {
      color: var(--muted);
      font-size: 0.95rem;
      margin-top: 4px;
    }

    .nav-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin-top: 16px;
    }

    button {
      font-family: inherit;
      cursor: pointer;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      padding: 9px 16px;
      border-radius: 10px;
      font-size: 0.92rem;
      font-weight: 600;
      transition: 0.2s ease;
    }

    button:hover {
      border-color: var(--primary);
    }

    button.active,
    button.primary {
      background: var(--primary);
      color: #ffffff;
      border-color: var(--primary);
    }

    button.primary:hover {
      background: var(--primary-dark);
    }

    main {
      max-width: 1020px;
      margin: 0 auto;
      padding: 24px 16px 48px;
    }

    .hero {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 28px 20px;
      text-align: center;
      box-shadow: var(--shadow);
      margin-bottom: 22px;
    }

    .hero h1 {
      font-size: 1.55rem;
      margin-bottom: 8px;
      color: var(--text);
    }

    .hero p {
      color: var(--muted);
      margin-bottom: 16px;
      font-size: 0.98rem;
    }

    .hero-badge {
      display: inline-block;
      background: var(--surface-soft);
      color: var(--primary);
      font-weight: 700;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.9rem;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 22px;
    }

    .controls input,
    .controls select {
      font-family: inherit;
      flex: 1 1 220px;
      padding: 11px 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      font-size: 0.95rem;
      outline: none;
    }

    .controls input:focus,
    .controls select:focus {
      border-color: var(--primary);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
      gap: 18px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .product-img-box {
      width: 100%;
      height: 190px;
      border-radius: 12px;
      background: var(--surface-soft);
      border: 1px solid var(--border);
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 12px;
    }

    .product-img-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .img-fallback {
      font-size: 2.6rem;
    }

    .category-tag {
      display: inline-block;
      background: var(--surface-soft);
      color: var(--primary);
      font-size: 0.8rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 8px;
      margin-bottom: 8px;
    }

    .product-name {
      font-size: 1.15rem;
      font-weight: 700;
      margin-bottom: 6px;
    }

    .product-desc {
      color: var(--muted);
      font-size: 0.9rem;
      margin-bottom: 10px;
    }

    .product-price {
      font-size: 1.08rem;
      font-weight: 800;
      color: var(--primary);
    }

    .panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
      box-shadow: var(--shadow);
      display: none;
    }

    .panel.visible {
      display: block;
    }

    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 0;
      border-bottom: 1px solid var(--border);
      gap: 10px;
      flex-wrap: wrap;
    }

    .cart-total {
      margin-top: 16px;
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--primary);
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    .empty-msg {
      text-align: center;
      color: var(--muted);
      padding: 28px 12px;
      grid-column: 1 / -1;
    }

    footer {
      background: var(--surface-soft);
      border-top: 1px solid var(--border);
      text-align: center;
      padding: 16px;
      color: var(--primary);
      font-weight: 700;
      font-size: 0.92rem;
      margin-top: 32px;
    }
  </style>
</head>
<body>
  <header>
    <div class="brand-title">HL COSMETIC</div>
    <div class="brand-sub" id="brandSub">فڕۆشگای ئۆنلاین بۆ جوانی و چاودێری</div>

    <div class="nav-bar">
      <button id="btnProducts" class="active" onclick="showSection('products')">بەرهەمەکان</button>
      <button id="btnCart" onclick="showSection('cart')">سەبەتە <span id="cartCount">0</span></button>
      <button id="btnLang" onclick="toggleLanguage()">English</button>
    </div>
  </header>

  <main>
    <section class="hero">
      <h1 id="heroTitle">جوانییەکەت لێرە دەست پێدەکات ✨</h1>
      <p id="heroDesc">بەرهەمەکانی جوانکاری ببینە و بە ئاسانی داواکاری بنێرە.</p>
      <span class="hero-badge">HL COSMETIC</span>
    </section>

    <div id="productsSection">
      <div class="controls">
        <input
          type="text"
          id="searchInput"
          placeholder="گەڕان بە ناوی بەرهەم..."
          oninput="renderProducts()"
        />
        <select id="categoryFilter" onchange="renderProducts()">
          <option value="all">هەموو جۆرەکان</option>
          <option value="چاودێری پێست">چاودێری پێست</option>
          <option value="شامپۆ">شامپۆ</option>
          <option value="کرێم">کرێم</option>
        </select>
      </div>

      <div class="grid" id="productsGrid"></div>
    </div>

    <section class="panel" id="cartSection">
      <h2 id="cartTitle" style="margin-bottom: 14px;">سەبەتەی کڕین</h2>
      <div id="cartItems"></div>
      <div class="cart-total">
        <span id="cartTotalLabel">کۆی گشتی:</span>
        <span id="cartTotalValue">0 IQD</span>
      </div>
      <div style="margin-top: 18px;">
        <button class="primary" id="checkoutBtn" onclick="checkoutOrder()">ناردنی داواکاری</button>
      </div>
    </section>
  </main>

  <footer id="footerText">HL COSMETIC • فڕۆشگای ئۆنلاین</footer>

  <script>
    const CATALOG_PRODUCTS = [
      {
        id: "aveeno-baby",
        name: "Aveeno baby",
        categoryKu: "چاودێری پێست",
        categoryEn: "Skincare",
        price: 10000,
        image: <!doctype html>
<html lang="ku" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>HL COSMETIC | فرۆشگای جوانکاری</title>
<style>
:root{--pink:#c34d78;--pink-dark:#9e315b;--dark:#29232a;--soft:#fff3f7;--line:#eadde3}
*{box-sizing:border-box}
body{margin:0;font-family:Tahoma,Arial,sans-serif;background:#fffafb;color:var(--dark)}
header{background:linear-gradient(120deg,#f9dce7,#fff5f8);padding:24px 16px;text-align:center}
header h1{margin:0;color:var(--pink-dark);letter-spacing:2px;font-size:30px}
header p{margin:8px 0 0;color:#674d59}
nav{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;padding:12px;background:#fff;position:sticky;top:0;z-index:3;border-bottom:1px solid var(--line)}
button{border:0;border-radius:10px;padding:10px 14px;background:var(--pink);color:#fff;font-weight:bold;cursor:pointer}
button:hover{background:var(--pink-dark)}
button.secondary{background:#f5e5ec;color:#73364f}
main{max-width:1100px;margin:auto;padding:18px}
.hero{background:var(--soft);border:1px solid var(--line);border-radius:18px;padding:22px;text-align:center;margin:10px 0 20px}
.hero h2{color:var(--pink-dark);margin:0 0 8px}
.badge{display:inline-block;background:#f8e3ec;color:#96375e;padding:4px 10px;border-radius:20px;font-size:12px;font-weight:bold}
.tools{display:flex;gap:9px;flex-wrap:wrap;margin:15px 0}
input,select{width:100%;padding:11px;border:1px solid #dfcbd4;border-radius:9px;font:inherit;background:#fff}
.tools input{flex:1;min-width:190px}
.tools select{width:auto;min-width:145px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:15px}
.card{background:#fff;border:1px solid var(--line);border-radius:15px;overflow:hidden;box-shadow:0 3px 12px #4a1e3010;display:flex;flex-direction:column}
.photo{height:190px;background:linear-gradient(135deg,#ffe6ef,#fff6f9);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;padding:12px;text-align:center;border-bottom:1px solid var(--line);overflow:hidden}
.photo img{width:100%;height:100%;object-fit:contain;background:#fff;display:block}
.photo-tag{background:#fff;color:var(--pink-dark);border:1px solid #ecc6d5;padding:6px 12px;border-radius:999px;font-size:13px;font-weight:bold}
.photo-sub{font-size:12px;color:#755764}
.info{padding:13px;display:flex;flex-direction:column;flex:1}
.info h3{margin:0 0 6px;color:#8e3156;font-size:16px}
.price{color:#a73561;font-weight:bold;margin:8px 0;font-size:15px}
.small{font-size:12px;color:#806d76;line-height:1.5}
.desc{font-size:13px;color:#4f3e46;line-height:1.6;margin:6px 0 12px;flex:1}
.actions{display:flex;gap:7px;flex-wrap:wrap;margin-top:auto}
.actions button{flex:1}
section.panel{background:#fff;border:1px solid var(--line);border-radius:15px;padding:17px;margin:18px 0}
h2,h3{color:#8e3156}
.formgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px}
label{display:block;font-size:13px;margin:8px 0 5px;color:#624a55}
.hidden{display:none!important}
.cartrow{display:flex;justify-content:space-between;gap:10px;border-bottom:1px solid var(--line);padding:10px 0;align-items:center}
.pay-options{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:10px;margin:12px 0}
.pay-card{border:2px solid var(--line);border-radius:12px;padding:12px;cursor:pointer;background:#fff}
.pay-card.active{border-color:var(--pink);background:var(--soft)}
.pay-card b{display:block;color:var(--pink-dark);margin-bottom:4px}
.pay-card span{font-size:12px;color:#5f4a54;line-height:1.5;display:block}
.fib-box{background:#fff3f7;border:1px solid #e6b8cb;border-radius:12px;padding:14px;margin:14px 0;font-size:13px;line-height:1.7}
.fib-num{display:inline-block;background:#fff;border:1px dashed var(--pink);padding:4px 10px;border-radius:8px;font-weight:bold;color:var(--pink-dark);margin:4px 0}
.cart-actions{margin-top:14px}
footer{text-align:center;padding:24px;background:#fff0f5;color:#745a66;margin-top:30px}
</style>
</head>
<body>

<header>
  <h1>HL COSMETIC</h1>
  <p id="tagline">فرۆشگای ئۆنلاین بۆ جوانی و چاودێری</p>
</header>

<nav>
  <button onclick="go('shop')" id="navShop">بەرهەمەکان</button>
  <button class="secondary" onclick="go('cart')" id="navCart">سەبەتە <span id="cartCount">0</span></button>
  <button class="secondary" onclick="toggleLang()" id="langBtn">English</button>
</nav>

<main>
  <div class="hero">
    <h2 id="welcome">جوانییەکەت لێرە دەست پێدەکات ✨</h2>
    <p id="welcomeText">بەرهەمەکانی جوانکاری ببینە و بە ئاسانی داواکاری بنێرە.</p>
    <span class="badge">HL COSMETIC</span>
  </div>

  <div id="shop">
    <div class="tools">
      <input id="search" placeholder="گەڕان بە ناوی بەرهەم (بۆ نموونە Aveeno، شامپۆ، کرێم)..." oninput="renderProducts()">
      <select id="category" onchange="renderProducts()">
        <option value="">هەموو جۆرەکان</option>
        <option value="پێست">پێست</option>
        <option value="شامپۆ">شامپۆ</option>
        <option value="قژ">قژ</option>
        <option value="کرێم">کرێم</option>
        <option value="میکاپ">میکاپ</option>
      </select>
    </div>
    <div class="grid" id="products"></div>
  </div>

  <section id="cart" class="panel hidden">
    <h2 id="cartTitle">سەبەتەی کڕین</h2>
    <div id="cartItems"></div>
    <h3 id="total">کۆی گشتی: 0 دینار</h3>

    <h3 id="buyerTitle">زانیاری کڕیار</h3>
    <div class="formgrid">
      <div>
        <label id="lblName">ناوی تەواو</label>
        <input id="buyer" placeholder="ناوی کڕیار">
      </div>
      <div>
        <label id="lblPhone">ژمارەی مۆبایل</label>
        <input id="phone" placeholder="07xxxxxxxxx">
      </div>
      <div>
        <label id="lblAddress">ناونیشانی گەیاندن</label>
        <input id="address" placeholder="شار، گەڕەک، ناونیشان">
      </div>
    </div>

    <h3 id="payTitle">شێوازی پارەدان هەڵبژێرە</h3>
    <div class="pay-options">
      <div class="pay-card active" id="optCash" onclick="selectPay('cash')">
        <b id="cashTitle">💵 کاش لە کاتی گەیاندن (پێشنیارکراو)</b>
        <span id="cashDesc">پارەکە لە کاتی گەیشتنی بەرهەمەکە بە دەست دەدەیت بە گەیەنەر.</span>
      </div>
      <div class="pay-card" id="optFib" onclick="selectPay('fib')">
        <b id="fibTitle">💳 گواستنەوەی FIB</b>
        <span id="fibDesc">گواستنەوەی خێرا و ئۆنلاین لە ڕێگەی ئەپی First Iraqi Bank.</span>
      </div>
    </div>

    <div id="fibBox" class="fib-box hidden">
      <b id="fibBoxHead">ڕێنمایی پارەدان بە FIB:</b><br>
      <span id="fibBoxBody">بڕی کۆی گشتی بنێرە بۆ ئەم ژمارە هەژمارەی FIB:</span><br>
      <span class="fib-num">07705404807</span><br>
      <span id="fibBoxNote">دوای ناردنی پارەکە، کرتە لە دوگمەی خوارەوە بکە تا داواکارییەکە ڕاستەوخۆ لە واتساپ بنێردرێت و وێنەی پسووڵەکەش بنێریت.</span>
    </div>

    <div class="cart-actions">
      <button onclick="sendOrder()" id="waOrderBtn">ناردنی داواکاری لە واتساپ (کاش لە کاتی گەیاندن)</button>
    </div>
  </section>
</main>

<footer>HL COSMETIC • فرۆشگای ئۆنلاین</footer>

<script>
const WHATSAPP_NUMBER = "9647705404807";
const FIB_NUMBER = "07705404807";

const PRODUCTS = [
  {
    id: "aveeno-baby-soothing-relief",
    name: "Aveeno Baby Soothing Relief Emollient Cream (150ml)",
    image: "IMG_2773.jpeg",
    tag: "AVEENO BABY",
    sub: "Soothing Relief • 150ml",
    cat: "پێست",
    price: 12000,
    desc: "بۆ چی بەکاردێت: کرێمی هێورکەرەوەی پێستی وشک و هەستیاری منداڵان بە شۆفانی سروشتی و ڤیتامین E."
  },
  {
    id: "aveeno-baby",
    name: "Aveeno Baby Daily Care - لۆشنی شێدارکەرەوەی منداڵان (75ml)",
    image: <!doctype html>
<html lang="ku" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>HL COSMETIC | فرۆشگای جوانکاری</title>
<style>
:root{--pink:#c34d78;--pink-dark:#9e315b;--dark:#29232a;--soft:#fff3f7;--line:#eadde3}
*{box-sizing:border-box}
body{margin:0;font-family:Tahoma,Arial,sans-serif;background:#fffafb;color:var(--dark)}
header{background:linear-gradient(120deg,#f9dce7,#fff5f8);padding:24px 16px;text-align:center}
header h1{margin:0;color:var(--pink-dark);letter-spacing:2px;font-size:30px}
header p{margin:8px 0 0;color:#674d59}
nav{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;padding:12px;background:#fff;position:sticky;top:0;z-index:3;border-bottom:1px solid var(--line)}
button{border:0;border-radius:10px;padding:10px 14px;background:var(--pink);color:#fff;font-weight:bold;cursor:pointer}
button:hover{background:var(--pink-dark)}
button.secondary{background:#f5e5ec;color:#73364f}
main{max-width:1100px;margin:auto;padding:18px}
.hero{background:var(--soft);border:1px solid var(--line);border-radius:18px;padding:22px;text-align:center;margin:10px 0 20px}
.hero h2{color:var(--pink-dark);margin:0 0 8px}
.badge{display:inline-block;background:#f8e3ec;color:#96375e;padding:4px 10px;border-radius:20px;font-size:12px;font-weight:bold}
.tools{display:flex;gap:9px;flex-wrap:wrap;margin:15px 0}
input,select{width:100%;padding:11px;border:1px solid #dfcbd4;border-radius:9px;font:inherit;background:#fff}
.tools input{flex:1;min-width:190px}
.tools select{width:auto;min-width:145px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:15px}
.card{background:#fff;border:1px solid var(--line);border-radius:15px;overflow:hidden;box-shadow:0 3px 12px #4a1e3010;display:flex;flex-direction:column}
.photo{height:190px;background:linear-gradient(135deg,#ffe6ef,#fff6f9);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;padding:12px;text-align:center;border-bottom:1px solid var(--line);overflow:hidden}
.photo img{width:100%;height:100%;object-fit:contain;background:#fff;display:block}
.photo-tag{background:#fff;color:var(--pink-dark);border:1px solid #ecc6d5;padding:6px 12px;border-radius:999px;font-size:13px;font-weight:bold}
.photo-sub{font-size:12px;color:#755764}
.info{padding:13px;display:flex;flex-direction:column;flex:1}
.info h3{margin:0 0 6px;color:#8e3156;font-size:16px}
.price{color:#a73561;font-weight:bold;margin:8px 0;font-size:15px}
.small{font-size:12px;color:#806d76;line-height:1.5}
.desc{font-size:13px;color:#4f3e46;line-height:1.6;margin:6px 0 12px;flex:1}
.actions{display:flex;gap:7px;flex-wrap:wrap;margin-top:auto}
.actions button{flex:1}
section.panel{background:#fff;border:1px solid var(--line);border-radius:15px;padding:17px;margin:18px 0}
h2,h3{color:#8e3156}
.formgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px}
label{display:block;font-size:13px;margin:8px 0 5px;color:#624a55}
.hidden{display:none!important}
.cartrow{display:flex;justify-content:space-between;gap:10px;border-bottom:1px solid var(--line);padding:10px 0;align-items:center}
.pay-options{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:10px;margin:12px 0}
.pay-card{border:2px solid var(--line);border-radius:12px;padding:12px;cursor:pointer;background:#fff}
.pay-card.active{border-color:var(--pink);background:var(--soft)}
.pay-card b{display:block;color:var(--pink-dark);margin-bottom:4px}
.pay-card span{font-size:12px;color:#5f4a54;line-height:1.5;display:block}
.fib-box{background:#fff3f7;border:1px solid #e6b8cb;border-radius:12px;padding:14px;margin:14px 0;font-size:13px;line-height:1.7}
.fib-num{display:inline-block;background:#fff;border:1px dashed var(--pink);padding:4px 10px;border-radius:8px;font-weight:bold;color:var(--pink-dark);margin:4px 0}
.cart-actions{margin-top:14px}
footer{text-align:center;padding:24px;background:#fff0f5;color:#745a66;margin-top:30px}
</style>
</head>
<body>

<header>
  <h1>HL COSMETIC</h1>
  <p id="tagline">فرۆشگای ئۆنلاین بۆ جوانی و چاودێری</p>
</header>

<nav>
  <button onclick="go('shop')" id="navShop">بەرهەمەکان</button>
  <button class="secondary" onclick="go('cart')" id="navCart">سەبەتە <span id="cartCount">0</span></button>
  <button class="secondary" onclick="toggleLang()" id="langBtn">English</button>
</nav>

<main>
  <div class="hero">
    <h2 id="welcome">جوانییەکەت لێرە دەست پێدەکات ✨</h2>
    <p id="welcomeText">بەرهەمەکانی جوانکاری ببینە و بە ئاسانی داواکاری بنێرە.</p>
    <span class="badge">HL COSMETIC</span>
  </div>

  <div id="shop">
    <div class="tools">
      <input id="search" placeholder="گەڕان بە ناوی بەرهەم (بۆ نموونە Aveeno، شامپۆ، کرێم)..." oninput="renderProducts()">
      <select id="category" onchange="renderProducts()">
        <option value="">هەموو جۆرەکان</option>
        <option value="پێست">پێست</option>
        <option value="شامپۆ">شامپۆ</option>
        <option value="قژ">قژ</option>
        <option value="کرێم">کرێم</option>
        <option value="میکاپ">میکاپ</option>
      </select>
    </div>
    <div class="grid" id="products"></div>
  </div>

  <section id="cart" class="panel hidden">
    <h2 id="cartTitle">سەبەتەی کڕین</h2>
    <div id="cartItems"></div>
    <h3 id="total">کۆی گشتی: 0 دینار</h3>

    <h3 id="buyerTitle">زانیاری کڕیار</h3>
    <div class="formgrid">
      <div>
        <label id="lblName">ناوی تەواو</label>
        <input id="buyer" placeholder="ناوی کڕیار">
      </div>
      <div>
        <label id="lblPhone">ژمارەی مۆبایل</label>
        <input id="phone" placeholder="07xxxxxxxxx">
      </div>
      <div>
        <label id="lblAddress">ناونیشانی گەیاندن</label>
        <input id="address" placeholder="شار، گەڕەک، ناونیشان">
      </div>
    </div>

    <h3 id="payTitle">شێوازی پارەدان هەڵبژێرە</h3>
    <div class="pay-options">
      <div class="pay-card active" id="optCash" onclick="selectPay('cash')">
        <b id="cashTitle">💵 کاش لە کاتی گەیاندن (پێشنیارکراو)</b>
        <span id="cashDesc">پارەکە لە کاتی گەیشتنی بەرهەمەکە بە دەست دەدەیت بە گەیەنەر.</span>
      </div>
      <div class="pay-card" id="optFib" onclick="selectPay('fib')">
        <b id="fibTitle">💳 گواستنەوەی FIB</b>
        <span id="fibDesc">گواستنەوەی خێرا و ئۆنلاین لە ڕێگەی ئەپی First Iraqi Bank.</span>
      </div>
    </div>

    <div id="fibBox" class="fib-box hidden">
      <b id="fibBoxHead">ڕێنمایی پارەدان بە FIB:</b><br>
      <span id="fibBoxBody">بڕی کۆی گشتی بنێرە بۆ ئەم ژمارە هەژمارەی FIB:</span><br>
      <span class="fib-num">07705404807</span><br>
      <span id="fibBoxNote">دوای ناردنی پارەکە، کرتە لە دوگمەی خوارەوە بکە تا داواکارییەکە ڕاستەوخۆ لە واتساپ بنێردرێت و وێنەی پسووڵەکەش بنێریت.</span>
    </div>

    <div class="cart-actions">
      <button onclick="sendOrder()" id="waOrderBtn">ناردنی داواکاری لە واتساپ (کاش لە کاتی گەیاندن)</button>
    </div>
  </section>
</main>

<footer>HL COSMETIC • فرۆشگای ئۆنلاین</footer>

<script>
const WHATSAPP_NUMBER = "9647705404807";
const FIB_NUMBER = "07705404807";

const PRODUCTS = [
  {
    id: "aveeno-baby-soothing-relief",
    name: "Aveeno Baby Soothing Relief Emollient Cream (150ml)",
    image: "IMG_2773.jpeg",
    tag: "AVEENO BABY",
    sub: "Soothing Relief • 150ml",
    cat: "پێست",
    price: 12000,
    desc: "بۆ چی بەکاردێت: کرێمی هێورکەرەوەی پێستی وشک و هەستیاری منداڵان بە شۆفانی سروشتی و ڤیتامین E."
  },
  {
    id: "aveeno-baby",
    name: "Aveeno Baby Daily Care - لۆشنی شێدارکەرەوەی منداڵان (75ml)",
    image: <!doctype html>
<html lang="ku" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>HL COSMETIC | فرۆشگای جوانکاری</title>
<style>
:root{--pink:#c34d78;--pink-dark:#9e315b;--dark:#29232a;--soft:#fff3f7;--line:#eadde3}
*{box-sizing:border-box}
body{margin:0;font-family:Tahoma,Arial,sans-serif;background:#fffafb;color:var(--dark)}
header{background:linear-gradient(120deg,#f9dce7,#fff5f8);padding:24px 16px;text-align:center}
header h1{margin:0;color:var(--pink-dark);letter-spacing:2px;font-size:30px}
header p{margin:8px 0 0;color:#674d59}
nav{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;padding:12px;background:#fff;position:sticky;top:0;z-index:3;border-bottom:1px solid var(--line)}
button{border:0;border-radius:10px;padding:10px 14px;background:var(--pink);color:#fff;font-weight:bold;cursor:pointer}
button:hover{background:var(--pink-dark)}
button.secondary{background:#f5e5ec;color:#73364f}
main{max-width:1100px;margin:auto;padding:18px}
.hero{background:var(--soft);border:1px solid var(--line);border-radius:18px;padding:22px;text-align:center;margin:10px 0 20px}
.hero h2{color:var(--pink-dark);margin:0 0 8px}
.badge{display:inline-block;background:#f8e3ec;color:#96375e;padding:4px 10px;border-radius:20px;font-size:12px;font-weight:bold}
.tools{display:flex;gap:9px;flex-wrap:wrap;margin:15px 0}
input,select{width:100%;padding:11px;border:1px solid #dfcbd4;border-radius:9px;font:inherit;background:#fff}
.tools input{flex:1;min-width:190px}
.tools select{width:auto;min-width:145px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:15px}
.card{background:#fff;border:1px solid var(--line);border-radius:15px;overflow:hidden;box-shadow:0 3px 12px #4a1e3010;display:flex;flex-direction:column}
.photo{height:190px;background:linear-gradient(135deg,#ffe6ef,#fff6f9);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;padding:12px;text-align:center;border-bottom:1px solid var(--line);overflow:hidden}
.photo img{width:100%;height:100%;object-fit:contain;background:#fff;display:block}
.photo-tag{background:#fff;color:var(--pink-dark);border:1px solid #ecc6d5;padding:6px 12px;border-radius:999px;font-size:13px;font-weight:bold}
.photo-sub{font-size:12px;color:#755764}
.info{padding:13px;display:flex;flex-direction:column;flex:1}
.info h3{margin:0 0 6px;color:#8e3156;font-size:16px}
.price{color:#a73561;font-weight:bold;margin:8px 0;font-size:15px}
.small{font-size:12px;color:#806d76;line-height:1.5}
.desc{font-size:13px;color:#4f3e46;line-height:1.6;margin:6px 0 12px;flex:1}
.actions{display:flex;gap:7px;flex-wrap:wrap;margin-top:auto}
.actions button{flex:1}
section.panel{background:#fff;border:1px solid var(--line);border-radius:15px;padding:17px;margin:18px 0}
h2,h3{color:#8e3156}
.formgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px}
label{display:block;font-size:13px;margin:8px 0 5px;color:#624a55}
.hidden{display:none!important}
.cartrow{display:flex;justify-content:space-between;gap:10px;border-bottom:1px solid var(--line);padding:10px 0;align-items:center}
.pay-options{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:10px;margin:12px 0}
.pay-card{border:2px solid var(--line);border-radius:12px;padding:12px;cursor:pointer;background:#fff}
.pay-card.active{border-color:var(--pink);background:var(--soft)}
.pay-card b{display:block;color:var(--pink-dark);margin-bottom:4px}
.pay-card span{font-size:12px;color:#5f4a54;line-height:1.5;display:block}
.fib-box{background:#fff3f7;border:1px solid #e6b8cb;border-radius:12px;padding:14px;margin:14px 0;font-size:13px;line-height:1.7}
.fib-num{display:inline-block;background:#fff;border:1px dashed var(--pink);padding:4px 10px;border-radius:8px;font-weight:bold;color:var(--pink-dark);margin:4px 0}
.cart-actions{margin-top:14px}
footer{text-align:center;padding:24px;background:#fff0f5;color:#745a66;margin-top:30px}
</style>
</head>
<body>

<header>
  <h1>HL COSMETIC</h1>
  <p id="tagline">فرۆشگای ئۆنلاین بۆ جوانی و چاودێری</p>
</header>

<nav>
  <button onclick="go('shop')" id="navShop">بەرهەمەکان</button>
  <button class="secondary" onclick="go('cart')" id="navCart">سەبەتە <span id="cartCount">0</span></button>
  <button class="secondary" onclick="toggleLang()" id="langBtn">English</button>
</nav>

<main>
  <div class="hero">
    <h2 id="welcome">جوانییەکەت لێرە دەست پێدەکات ✨</h2>
    <p id="welcomeText">بەرهەمەکانی جوانکاری ببینە و بە ئاسانی داواکاری بنێرە.</p>
    <span class="badge">HL COSMETIC</span>
  </div>

  <div id="shop">
    <div class="tools">
      <input id="search" placeholder="گەڕان بە ناوی بەرهەم (بۆ نموونە Aveeno، شامپۆ، کرێم)..." oninput="renderProducts()">
      <select id="category" onchange="renderProducts()">
        <option value="">هەموو جۆرەکان</option>
        <option value="پێست">پێست</option>
        <option value="شامپۆ">شامپۆ</option>
        <option value="قژ">قژ</option>
        <option value="کرێم">کرێم</option>
        <option value="میکاپ">میکاپ</option>
      </select>
    </div>
    <div class="grid" id="products"></div>
  </div>

  <section id="cart" class="panel hidden">
    <h2 id="cartTitle">سەبەتەی کڕین</h2>
    <div id="cartItems"></div>
    <h3 id="total">کۆی گشتی: 0 دینار</h3>

    <h3 id="buyerTitle">زانیاری کڕیار</h3>
    <div class="formgrid">
      <div>
        <label id="lblName">ناوی تەواو</label>
        <input id="buyer" placeholder="ناوی کڕیار">
      </div>
      <div>
        <label id="lblPhone">ژمارەی مۆبایل</label>
        <input id="phone" placeholder="07xxxxxxxxx">
      </div>
      <div>
        <label id="lblAddress">ناونیشانی گەیاندن</label>
        <input id="address" placeholder="شار، گەڕەک، ناونیشان">
      </div>
    </div>

    <h3 id="payTitle">شێوازی پارەدان هەڵبژێرە</h3>
    <div class="pay-options">
      <div class="pay-card active" id="optCash" onclick="selectPay('cash')">
        <b id="cashTitle">💵 کاش لە کاتی گەیاندن (پێشنیارکراو)</b>
        <span id="cashDesc">پارەکە لە کاتی گەیشتنی بەرهەمەکە بە دەست دەدەیت بە گەیەنەر.</span>
      </div>
      <div class="pay-card" id="optFib" onclick="selectPay('fib')">
        <b id="fibTitle">💳 گواستنەوەی FIB</b>
        <span id="fibDesc">گواستنەوەی خێرا و ئۆنلاین لە ڕێگەی ئەپی First Iraqi Bank.</span>
      </div>
    </div>

    <div id="fibBox" class="fib-box hidden">
      <b id="fibBoxHead">ڕێنمایی پارەدان بە FIB:</b><br>
      <span id="fibBoxBody">بڕی کۆی گشتی بنێرە بۆ ئەم ژمارە هەژمارەی FIB:</span><br>
      <span class="fib-num">07705404807</span><br>
      <span id="fibBoxNote">دوای ناردنی پارەکە، کرتە لە دوگمەی خوارەوە بکە تا داواکارییەکە ڕاستەوخۆ لە واتساپ بنێردرێت و وێنەی پسووڵەکەش بنێریت.</span>
    </div>

    <div class="cart-actions">
      <button onclick="sendOrder()" id="waOrderBtn">ناردنی داواکاری لە واتساپ (کاش لە کاتی گەیاندن)</button>
    </div>
  </section>
</main>

<footer>HL COSMETIC • فرۆشگای ئۆنلاین</footer>

<script>
const WHATSAPP_NUMBER = "9647705404807";
const FIB_NUMBER = "07705404807";

const PRODUCTS = [
  {
    id: "aveeno-baby-soothing-relief",
    name: "Aveeno Baby Soothing Relief Emollient Cream (150ml)",
    image: "IMG_2773.jpeg",
    tag: "AVEENO BABY",
    sub: "Soothing Relief • 150ml",
    cat: "پێست",
    price: 12000,
    desc: "بۆ چی بەکاردێت: کرێمی هێورکەرەوەی پێستی وشک و هەستیاری منداڵان بە شۆفانی سروشتی و ڤیتامین E."
  },
  {
    id: "aveeno-baby",
    name: "Aveeno Baby Daily Care - لۆشنی شێدارکەرەوەی منداڵان (75ml)",
    image: "FE5F5500-9604-4D8E-8598-B9849C26BF0E.jpeg",
    tag: "AVEENO BABY",
    sub: "Daily Care • 75ml",
    cat: "پێست",
    price: 12000,
    desc: "بۆ چی بەکاردێت: شێدارکردنەوەی پێستی هەستیاری منداڵان بۆ ٢٤ کاتژمێر بە شۆفانی سروشتی، بەبێ بۆن و ماددەی زیانبەخش."
  },
  {
    id: "madeca-cream",
    name: "Madeca Cream Time Reverse Zero (15ml) - کرێمی مادێکا",
    tag: "MADECA CREAM",
    sub: "Time Reverse Zero • 15ml",
    cat: "کرێم",
    price: 5000,
    desc: "بۆ چی بەکاردێت: شێدارکردنەوە و هێورکردنەوەی پێست بە پێکهاتەی Centella Asiatica و Sodium Hyaluronate."
  },
  {
    id: "daily-shampoo",
    name: "شامپۆی چاودێری ڕۆژانەی قژ",
    tag: "SHAMPOO",
    sub: "چاودێری ڕۆژانەی قژ",
    cat: "شامپۆ",
    price: 10000,
    desc: "بۆ چی بەکاردێت: پاککردنەوەی نەرمی قژ و پێستی سەر و پاراستنی نەرمی و بریقەی قژ."
  }
];

let lang = "ku";
let selectedPayment = "cash";
let cart = [];
try { cart = JSON.parse(localStorage.getItem("hl_cosmetic_cart") || "[]"); } catch (e) { cart = []; }

function $(id) { return document.getElementById(id); }

function saveCart() {
  try { localStorage.setItem("hl_cosmetic_cart", JSON.stringify(cart)); } catch (e) {}
}

function money(n) {
  const num = Number(n || 0).toLocaleString("en-US");
  return lang === "ku" ? `${num} دینار` : `IQD ${num}`;
}

function esc(s) {
  return String(s || "").replace(/[&<>"']/g, c => ({
    "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
  }[c]));
}

function go(page) {
  $("shop").classList.toggle("hidden", page !== "shop");
  $("cart").classList.toggle("hidden", page !== "cart");
  if (page === "cart") {
    renderCart();
    updatePaymentUI();
  }
  window.scrollTo(0, 0);
}

function renderPhoto(p) {
  const fallback = `<div class="photo-tag">${esc(p.tag)}</div><div class="photo-sub">${esc(p.sub)}</div>`;
  if (!p.image) return fallback;
  return `<img src="${esc(p.image)}" alt="${esc(p.name)}" onerror="this.parentElement.innerHTML=${esc(JSON.stringify(fallback))}">`;
}

function renderProducts() {
  const q = ($("search").value || "").trim().toLowerCase();
  const cat = $("category").value;
  const filtered = PRODUCTS.filter(p =>
    (p.name.toLowerCase().includes(q) || p.desc.toLowerCase().includes(q)) && (!cat || p.cat === cat)
  );

  $("products").innerHTML = filtered.length
    ? filtered.map(p => `
      <article class="card">
        <div class="photo">
          ${renderPhoto(p)}
        </div>
        <div class="info">
          <h3>${esc(p.name)}</h3>
          <div class="small">${esc(p.cat)}</div>
          <div class="price">${money(p.price)}</div>
          <p class="desc">${esc(p.desc)}</p>
          <div class="actions">
            <button onclick="addToCart('${p.id}')">${lang === "ku" ? "زیادکردن بۆ سەبەتە" : "Add to Cart"}</button>
          </div>
        </div>
      </article>
    `).join("")
    : `<p>${lang === "ku" ? "هیچ بەرهەمێک نەدۆزرایەوە." : "No products found."}</p>`;
}

function addToCart(id) {
  const existing = cart.find(item => item.id === id);
  if (existing) existing.qty += 1;
  else cart.push({ id, qty: 1 });
  saveCart();
  updateCount();
  alert(lang === "ku" ? "بەرهەمەکە خرایە سەبەتەوە" : "Added to cart");
}

function updateCount() {
  const count = cart.reduce((sum, item) => sum + Number(item.qty || 0), 0);
  $("cartCount").textContent = count;
}

function getTotal() {
  return cart.reduce((sum, item) => {
    const p = PRODUCTS.find(x => x.id === item.id);
    return sum + (p ? Number(p.price) * Number(item.qty) : 0);
  }, 0);
}

function renderCart() {
  if (!cart.length) {
    $("cartItems").innerHTML = `<p>${lang === "ku" ? "سەبەتەکەت بەتاڵە." : "Your cart is empty."}</p>`;
    $("total").textContent = (lang === "ku" ? "کۆی گشتی: " : "Total: ") + money(0);
    return;
  }

  $("cartItems").innerHTML = cart.map(item => {
    const p = PRODUCTS.find(x => x.id === item.id);
    if (!p) return "";
    return `
      <div class="cartrow">
        <div>
          <b>${esc(p.name)}</b>
          <div class="small">${money(p.price)} × ${item.qty}</div>
        </div>
        <div>
          <button class="secondary" onclick="changeQty('${p.id}', -1)">−</button>
          <span style="margin:0 6px">${item.qty}</span>
          <button class="secondary" onclick="changeQty('${p.id}', 1)">+</button>
          <button class="secondary" onclick="removeItem('${p.id}')">×</button>
        </div>
      </div>
    `;
  }).join("");

  $("total").textContent = (lang === "ku" ? "کۆی گشتی: " : "Total: ") + money(getTotal());
}

function changeQty(id, delta) {
  const item = cart.find(x => x.id === id);
  if (item) item.qty += delta;
  cart = cart.filter(x => x.qty > 0);
  saveCart();
  updateCount();
  renderCart();
}

function removeItem(id) {
  cart = cart.filter(x => x.id !== id);
  saveCart();
  updateCount();
  renderCart();
}

function selectPay(method) {
  selectedPayment = method;
  updatePaymentUI();
}

function updatePaymentUI() {
  const isFib = selectedPayment === "fib";
  $("optCash").classList.toggle("active", !isFib);
  $("optFib").classList.toggle("active", isFib);
  $("fibBox").classList.toggle("hidden", !isFib);

  if (lang === "ku") {
    $("waOrderBtn").textContent = isFib
      ? "ناردنی داواکاری لە واتساپ (گواستنەوەی FIB)"
      : "ناردنی داواکاری لە واتساپ (کاش لە کاتی گەیاندن)";
  } else {
    $("waOrderBtn").textContent = isFib
      ? "Send Order on WhatsApp (FIB Transfer)"
      : "Send Order on WhatsApp (Cash on Delivery)";
  }
}

function sendOrder() {
  if (!cart.length) {
    alert(lang === "ku" ? "سەرەتا بەرهەمێک بخەرە سەبەتە" : "Please add a product to cart first");
    return;
  }

  const buyer = $("buyer").value.trim();
  const phone = $("phone").value.trim();
  const address = $("address").value.trim();

  if (!buyer || !phone || !address) {
    alert(lang === "ku" ? "تکایە ناو، ژمارەی مۆبایل و ناونیشان بنووسە" : "Please enter name, phone, and address");
    return;
  }

  const lines = cart.map(item => {
    const p = PRODUCTS.find(x => x.id === item.id);
    if (!p) return "";
    return `• ${p.name} × ${item.qty} = ${money(p.price * item.qty)}`;
  }).filter(Boolean).join("\n");

  const isFib = selectedPayment === "fib";
  const paymentText = isFib ? "گواستنەوەی FIB" : "کاش لە کاتی گەیاندن";
  const fibLine = isFib ? `\nژمارەی FIB: ${FIB_NUMBER}` : "";

  const message =
    `داواکاری نوێ - HL COSMETIC\n` +
    `ناو: ${buyer}\n` +
    `مۆبایل: ${phone}\n` +
    `ناونیشان: ${address}\n` +
    `بەرهەمەکان:\n${lines}\n` +
    `کۆی گشتی: ${money(getTotal())}\n` +
    `شێوازی پارەدان: ${paymentText}${fibLine}`;

  const waUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
  window.location.href = waUrl;
}

function toggleLang() {
  lang = lang === "ku" ? "en" : "ku";
  document.documentElement.lang = lang;
  document.documentElement.dir = lang === "ku" ? "rtl" : "ltr";
  $("langBtn").textContent = lang === "ku" ? "English" : "کوردی";
  $("navShop").textContent = lang === "ku" ? "بەرهەمەکان" : "Products";
  $("navCart").innerHTML = (lang === "ku" ? "سەبەتە " : "Cart ") + `<span id="cartCount">0</span>`;
  updateCount();
  $("tagline").textContent = lang === "ku" ? "فرۆشگای ئۆنلاین بۆ جوانی و چاودێری" : "Online beauty and skincare store";
  $("welcome").textContent = lang === "ku" ? "جوانییەکەت لێرە دەست پێدەکات ✨" : "Your beauty starts here ✨";
  $("welcomeText").textContent = lang === "ku" ? "بەرهەمەکانی جوانکاری ببینە و بە ئاسانی داواکاری بنێرە." : "Browse beauty products and place your order easily.";
  $("payTitle").textContent = lang === "ku" ? "شێوازی پارەدان هەڵبژێرە" : "Choose Payment Method";
  $("cashTitle").textContent = lang === "ku" ? "💵 کاش لە کاتی گەیاندن (پێشنیارکراو)" : "💵 Cash on Delivery (Recommended)";
  $("cashDesc").textContent = lang === "ku" ? "پارەکە لە کاتی گەیشتنی بەرهەمەکە بە دەست دەدەیت بە گەیەنەر." : "Pay in cash upon delivery when your order arrives.";
  $("fibTitle").textContent = lang === "ku" ? "💳 گواستنەوەی FIB" : "💳 FIB Transfer";
  $("fibDesc").textContent = lang === "ku" ? "گواستنەوەی خێرا و ئۆنلاین لە ڕێگەی ئەپی First Iraqi Bank." : "Fast online transfer via First Iraqi Bank app.";
  $("fibBoxHead").textContent = lang === "ku" ? "ڕێنمایی پارەدان بە FIB:" : "FIB Payment Instructions:";
  $("fibBoxBody").textContent = lang === "ku" ? "بڕی کۆی گشتی بنێرە بۆ ئەم ژمارە هەژمارەی FIB:" : "Send the total amount to this FIB account number:";
  $("fibBoxNote").textContent = lang === "ku"
    ? "دوای ناردنی پارەکە، کرتە لە دوگمەی خوارەوە بکە تا داواکارییەکە ڕاستەوخۆ لە واتساپ بنێردرێت و وێنەی پسووڵەکەش بنێریت."
    : "After transferring, tap the button below to send your order on WhatsApp along with your receipt screenshot.";
  renderProducts();
  if (!$("cart").classList.contains("hidden")) {
    renderCart();
    updatePaymentUI();
  }
}

renderProducts();
updateCount();
updatePaymentUI();
</script>
</body>
</html>
    tag: "AVEENO BABY",
    sub: "Daily Care • 75ml",
    cat: "پێست",
    price: 12000,
    desc: "بۆ چی بەکاردێت: شێدارکردنەوەی پێستی هەستیاری منداڵان بۆ ٢٤ کاتژمێر بە شۆفانی سروشتی، بەبێ بۆن و ماددەی زیانبەخش."
  },
  {
    id: "madeca-cream",
    name: "Madeca Cream Time Reverse Zero (15ml) - کرێمی مادێکا",
    tag: "MADECA CREAM",
    sub: "Time Reverse Zero • 15ml",
    cat: "کرێم",
    price: 5000,
    desc: "بۆ چی بەکاردێت: شێدارکردنەوە و هێورکردنەوەی پێست بە پێکهاتەی Centella Asiatica و Sodium Hyaluronate."
  },
  {
    id: "daily-shampoo",
    name: "شامپۆی چاودێری ڕۆژانەی قژ",
    tag: "SHAMPOO",
    sub: "چاودێری ڕۆژانەی قژ",
    cat: "شامپۆ",
    price: 10000,
    desc: "بۆ چی بەکاردێت: پاککردنەوەی نەرمی قژ و پێستی سەر و پاراستنی نەرمی و بریقەی قژ."
  }
];

let lang = "ku";
let selectedPayment = "cash";
let cart = [];
try { cart = JSON.parse(localStorage.getItem("hl_cosmetic_cart") || "[]"); } catch (e) { cart = []; }

function $(id) { return document.getElementById(id); }

function saveCart() {
  try { localStorage.setItem("hl_cosmetic_cart", JSON.stringify(cart)); } catch (e) {}
}

function money(n) {
  const num = Number(n || 0).toLocaleString("en-US");
  return lang === "ku" ? `${num} دینار` : `IQD ${num}`;
}

function esc(s) {
  return String(s || "").replace(/[&<>"']/g, c => ({
    "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
  }[c]));
}

function go(page) {
  $("shop").classList.toggle("hidden", page !== "shop");
  $("cart").classList.toggle("hidden", page !== "cart");
  if (page === "cart") {
    renderCart();
    updatePaymentUI();
  }
  window.scrollTo(0, 0);
}

function renderPhoto(p) {
  const fallback = `<div class="photo-tag">${esc(p.tag)}</div><div class="photo-sub">${esc(p.sub)}</div>`;
  if (!p.image) return fallback;
  return `<img src="${esc(p.image)}" alt="${esc(p.name)}" onerror="this.parentElement.innerHTML=${esc(JSON.stringify(fallback))}">`;
}

function renderProducts() {
  const q = ($("search").value || "").trim().toLowerCase();
  const cat = $("category").value;
  const filtered = PRODUCTS.filter(p =>
    (p.name.toLowerCase().includes(q) || p.desc.toLowerCase().includes(q)) && (!cat || p.cat === cat)
  );

  $("products").innerHTML = filtered.length
    ? filtered.map(p => `
      <article class="card">
        <div class="photo">
          ${renderPhoto(p)}
        </div>
        <div class="info">
          <h3>${esc(p.name)}</h3>
          <div class="small">${esc(p.cat)}</div>
          <div class="price">${money(p.price)}</div>
          <p class="desc">${esc(p.desc)}</p>
          <div class="actions">
            <button onclick="addToCart('${p.id}')">${lang === "ku" ? "زیادکردن بۆ سەبەتە" : "Add to Cart"}</button>
          </div>
        </div>
      </article>
    `).join("")
    : `<p>${lang === "ku" ? "هیچ بەرهەمێک نەدۆزرایەوە." : "No products found."}</p>`;
}

function addToCart(id) {
  const existing = cart.find(item => item.id === id);
  if (existing) existing.qty += 1;
  else cart.push({ id, qty: 1 });
  saveCart();
  updateCount();
  alert(lang === "ku" ? "بەرهەمەکە خرایە سەبەتەوە" : "Added to cart");
}

function updateCount() {
  const count = cart.reduce((sum, item) => sum + Number(item.qty || 0), 0);
  $("cartCount").textContent = count;
}

function getTotal() {
  return cart.reduce((sum, item) => {
    const p = PRODUCTS.find(x => x.id === item.id);
    return sum + (p ? Number(p.price) * Number(item.qty) : 0);
  }, 0);
}

function renderCart() {
  if (!cart.length) {
    $("cartItems").innerHTML = `<p>${lang === "ku" ? "سەبەتەکەت بەتاڵە." : "Your cart is empty."}</p>`;
    $("total").textContent = (lang === "ku" ? "کۆی گشتی: " : "Total: ") + money(0);
    return;
  }

  $("cartItems").innerHTML = cart.map(item => {
    const p = PRODUCTS.find(x => x.id === item.id);
    if (!p) return "";
    return `
      <div class="cartrow">
        <div>
          <b>${esc(p.name)}</b>
          <div class="small">${money(p.price)} × ${item.qty}</div>
        </div>
        <div>
          <button class="secondary" onclick="changeQty('${p.id}', -1)">−</button>
          <span style="margin:0 6px">${item.qty}</span>
          <button class="secondary" onclick="changeQty('${p.id}', 1)">+</button>
          <button class="secondary" onclick="removeItem('${p.id}')">×</button>
        </div>
      </div>
    `;
  }).join("");

  $("total").textContent = (lang === "ku" ? "کۆی گشتی: " : "Total: ") + money(getTotal());
}

function changeQty(id, delta) {
  const item = cart.find(x => x.id === id);
  if (item) item.qty += delta;
  cart = cart.filter(x => x.qty > 0);
  saveCart();
  updateCount();
  renderCart();
}

function removeItem(id) {
  cart = cart.filter(x => x.id !== id);
  saveCart();
  updateCount();
  renderCart();
}

function selectPay(method) {
  selectedPayment = method;
  updatePaymentUI();
}

function updatePaymentUI() {
  const isFib = selectedPayment === "fib";
  $("optCash").classList.toggle("active", !isFib);
  $("optFib").classList.toggle("active", isFib);
  $("fibBox").classList.toggle("hidden", !isFib);

  if (lang === "ku") {
    $("waOrderBtn").textContent = isFib
      ? "ناردنی داواکاری لە واتساپ (گواستنەوەی FIB)"
      : "ناردنی داواکاری لە واتساپ (کاش لە کاتی گەیاندن)";
  } else {
    $("waOrderBtn").textContent = isFib
      ? "Send Order on WhatsApp (FIB Transfer)"
      : "Send Order on WhatsApp (Cash on Delivery)";
  }
}

function sendOrder() {
  if (!cart.length) {
    alert(lang === "ku" ? "سەرەتا بەرهەمێک بخەرە سەبەتە" : "Please add a product to cart first");
    return;
  }

  const buyer = $("buyer").value.trim();
  const phone = $("phone").value.trim();
  const address = $("address").value.trim();

  if (!buyer || !phone || !address) {
    alert(lang === "ku" ? "تکایە ناو، ژمارەی مۆبایل و ناونیشان بنووسە" : "Please enter name, phone, and address");
    return;
  }

  const lines = cart.map(item => {
    const p = PRODUCTS.find(x => x.id === item.id);
    if (!p) return "";
    return `• ${p.name} × ${item.qty} = ${money(p.price * item.qty)}`;
  }).filter(Boolean).join("\n");

  const isFib = selectedPayment === "fib";
  const paymentText = isFib ? "گواستنەوەی FIB" : "کاش لە کاتی گەیاندن";
  const fibLine = isFib ? `\nژمارەی FIB: ${FIB_NUMBER}` : "";

  const message =
    `داواکاری نوێ - HL COSMETIC\n` +
    `ناو: ${buyer}\n` +
    `مۆبایل: ${phone}\n` +
    `ناونیشان: ${address}\n` +
    `بەرهەمەکان:\n${lines}\n` +
    `کۆی گشتی: ${money(getTotal())}\n` +
    `شێوازی پارەدان: ${paymentText}${fibLine}`;

  const waUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
  window.location.href = waUrl;
}

function toggleLang() {
  lang = lang === "ku" ? "en" : "ku";
  document.documentElement.lang = lang;
  document.documentElement.dir = lang === "ku" ? "rtl" : "ltr";
  $("langBtn").textContent = lang === "ku" ? "English" : "کوردی";
  $("navShop").textContent = lang === "ku" ? "بەرهەمەکان" : "Products";
  $("navCart").innerHTML = (lang === "ku" ? "سەبەتە " : "Cart ") + `<span id="cartCount">0</span>`;
  updateCount();
  $("tagline").textContent = lang === "ku" ? "فرۆشگای ئۆنلاین بۆ جوانی و چاودێری" : "Online beauty and skincare store";
  $("welcome").textContent = lang === "ku" ? "جوانییەکەت لێرە دەست پێدەکات ✨" : "Your beauty starts here ✨";
  $("welcomeText").textContent = lang === "ku" ? "بەرهەمەکانی جوانکاری ببینە و بە ئاسانی داواکاری بنێرە." : "Browse beauty products and place your order easily.";
  $("payTitle").textContent = lang === "ku" ? "شێوازی پارەدان هەڵبژێرە" : "Choose Payment Method";
  $("cashTitle").textContent = lang === "ku" ? "💵 کاش لە کاتی گەیاندن (پێشنیارکراو)" : "💵 Cash on Delivery (Recommended)";
  $("cashDesc").textContent = lang === "ku" ? "پارەکە لە کاتی گەیشتنی بەرهەمەکە بە دەست دەدەیت بە گەیەنەر." : "Pay in cash upon delivery when your order arrives.";
  $("fibTitle").textContent = lang === "ku" ? "💳 گواستنەوەی FIB" : "💳 FIB Transfer";
  $("fibDesc").textContent = lang === "ku" ? "گواستنەوەی خێرا و ئۆنلاین لە ڕێگەی ئەپی First Iraqi Bank." : "Fast online transfer via First Iraqi Bank app.";
  $("fibBoxHead").textContent = lang === "ku" ? "ڕێنمایی پارەدان بە FIB:" : "FIB Payment Instructions:";
  $("fibBoxBody").textContent = lang === "ku" ? "بڕی کۆی گشتی بنێرە بۆ ئەم ژمارە هەژمارەی FIB:" : "Send the total amount to this FIB account number:";
  $("fibBoxNote").textContent = lang === "ku"
    ? "دوای ناردنی پارەکە، کرتە لە دوگمەی خوارەوە بکە تا داواکارییەکە ڕاستەوخۆ لە واتساپ بنێردرێت و وێنەی پسووڵەکەش بنێریت."
    : "After transferring, tap the button below to send your order on WhatsApp along with your receipt screenshot.";
  renderProducts();
  if (!$("cart").classList.contains("hidden")) {
    renderCart();
    updatePaymentUI();
  }
}

renderProducts();
updateCount();
updatePaymentUI();
</script>
</body>
</html>B9849C26BF0E.jpeg",
    tag: "AVEENO BABY",
    sub: "Daily Care • 75ml",
    cat: "پێست",
    price: 12000,
    desc: "بۆ چی بەکاردێت: شێدارکردنەوەی پێستی هەستیاری منداڵان بۆ ٢٤ کاتژمێر بە شۆفانی سروشتی، بەبێ بۆن و ماددەی زیانبەخش."
  },
  {
    id: "madeca-cream",
    name: "Madeca Cream Time Reverse Zero (15ml) - کرێمی مادێکا",
    tag: "MADECA CREAM",
    sub: "Time Reverse Zero • 15ml",
    cat: "کرێم",
    price: 5000,
    desc: "بۆ چی بەکاردێت: شێدارکردنەوە و هێورکردنەوەی پێست بە پێکهاتەی Centella Asiatica و Sodium Hyaluronate."
  },
  {
    id: "daily-shampoo",
    name: "شامپۆی چاودێری ڕۆژانەی قژ",
    tag: "SHAMPOO",
    sub: "چاودێری ڕۆژانەی قژ",
    cat: "شامپۆ",
    price: 10000,
    desc: "بۆ چی بەکاردێت: پاککردنەوەی نەرمی قژ و پێستی سەر و پاراستنی نەرمی و بریقەی قژ."
  }
];

let lang = "ku";
let selectedPayment = "cash";
let cart = [];
try { cart = JSON.parse(localStorage.getItem("hl_cosmetic_cart") || "[]"); } catch (e) { cart = []; }

function $(id) { return document.getElementById(id); }

function saveCart() {
  try { localStorage.setItem("hl_cosmetic_cart", JSON.stringify(cart)); } catch (e) {}
}

function money(n) {
  const num = Number(n || 0).toLocaleString("en-US");
  return lang === "ku" ? `${num} دینار` : `IQD ${num}`;
}

function esc(s) {
  return String(s || "").replace(/[&<>"']/g, c => ({
    "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
  }[c]));
}

function go(page) {
  $("shop").classList.toggle("hidden", page !== "shop");
  $("cart").classList.toggle("hidden", page !== "cart");
  if (page === "cart") {
    renderCart();
    updatePaymentUI();
  }
  window.scrollTo(0, 0);
}

function renderPhoto(p) {
  const fallback = `<div class="photo-tag">${esc(p.tag)}</div><div class="photo-sub">${esc(p.sub)}</div>`;
  if (!p.image) return fallback;
  return `<img src="${esc(p.image)}" alt="${esc(p.name)}" onerror="this.parentElement.innerHTML=${esc(JSON.stringify(fallback))}">`;
}

function renderProducts() {
  const q = ($("search").value || "").trim().toLowerCase();
  const cat = $("category").value;
  const filtered = PRODUCTS.filter(p =>
    (p.name.toLowerCase().includes(q) || p.desc.toLowerCase().includes(q)) && (!cat || p.cat === cat)
  );

  $("products").innerHTML = filtered.length
    ? filtered.map(p => `
      <article class="card">
        <div class="photo">
          ${renderPhoto(p)}
        </div>
        <div class="info">
          <h3>${esc(p.name)}</h3>
          <div class="small">${esc(p.cat)}</div>
          <div class="price">${money(p.price)}</div>
          <p class="desc">${esc(p.desc)}</p>
          <div class="actions">
            <button onclick="addToCart('${p.id}')">${lang === "ku" ? "زیادکردن بۆ سەبەتە" : "Add to Cart"}</button>
          </div>
        </div>
      </article>
    `).join("")
    : `<p>${lang === "ku" ? "هیچ بەرهەمێک نەدۆزرایەوە." : "No products found."}</p>`;
}

function addToCart(id) {
  const existing = cart.find(item => item.id === id);
  if (existing) existing.qty += 1;
  else cart.push({ id, qty: 1 });
  saveCart();
  updateCount();
  alert(lang === "ku" ? "بەرهەمەکە خرایە سەبەتەوە" : "Added to cart");
}

function updateCount() {
  const count = cart.reduce((sum, item) => sum + Number(item.qty || 0), 0);
  $("cartCount").textContent = count;
}

function getTotal() {
  return cart.reduce((sum, item) => {
    const p = PRODUCTS.find(x => x.id === item.id);
    return sum + (p ? Number(p.price) * Number(item.qty) : 0);
  }, 0);
}

function renderCart() {
  if (!cart.length) {
    $("cartItems").innerHTML = `<p>${lang === "ku" ? "سەبەتەکەت بەتاڵە." : "Your cart is empty."}</p>`;
    $("total").textContent = (lang === "ku" ? "کۆی گشتی: " : "Total: ") + money(0);
    return;
  }

  $("cartItems").innerHTML = cart.map(item => {
    const p = PRODUCTS.find(x => x.id === item.id);
    if (!p) return "";
    return `
      <div class="cartrow">
        <div>
          <b>${esc(p.name)}</b>
          <div class="small">${money(p.price)} × ${item.qty}</div>
        </div>
        <div>
          <button class="secondary" onclick="changeQty('${p.id}', -1)">−</button>
          <span style="margin:0 6px">${item.qty}</span>
          <button class="secondary" onclick="changeQty('${p.id}', 1)">+</button>
          <button class="secondary" onclick="removeItem('${p.id}')">×</button>
        </div>
      </div>
    `;
  }).join("");

  $("total").textContent = (lang === "ku" ? "کۆی گشتی: " : "Total: ") + money(getTotal());
}

function changeQty(id, delta) {
  const item = cart.find(x => x.id === id);
  if (item) item.qty += delta;
  cart = cart.filter(x => x.qty > 0);
  saveCart();
  updateCount();
  renderCart();
}

function removeItem(id) {
  cart = cart.filter(x => x.id !== id);
  saveCart();
  updateCount();
  renderCart();
}

function selectPay(method) {
  selectedPayment = method;
  updatePaymentUI();
}

function updatePaymentUI() {
  const isFib = selectedPayment === "fib";
  $("optCash").classList.toggle("active", !isFib);
  $("optFib").classList.toggle("active", isFib);
  $("fibBox").classList.toggle("hidden", !isFib);

  if (lang === "ku") {
    $("waOrderBtn").textContent = isFib
      ? "ناردنی داواکاری لە واتساپ (گواستنەوەی FIB)"
      : "ناردنی داواکاری لە واتساپ (کاش لە کاتی گەیاندن)";
  } else {
    $("waOrderBtn").textContent = isFib
      ? "Send Order on WhatsApp (FIB Transfer)"
      : "Send Order on WhatsApp (Cash on Delivery)";
  }
}

function sendOrder() {
  if (!cart.length) {
    alert(lang === "ku" ? "سەرەتا بەرهەمێک بخەرە سەبەتە" : "Please add a product to cart first");
    return;
  }

  const buyer = $("buyer").value.trim();
  const phone = $("phone").value.trim();
  const address = $("address").value.trim();

  if (!buyer || !phone || !address) {
    alert(lang === "ku" ? "تکایە ناو، ژمارەی مۆبایل و ناونیشان بنووسە" : "Please enter name, phone, and address");
    return;
  }

  const lines = cart.map(item => {
    const p = PRODUCTS.find(x => x.id === item.id);
    if (!p) return "";
    return `• ${p.name} × ${item.qty} = ${money(p.price * item.qty)}`;
  }).filter(Boolean).join("\n");

  const isFib = selectedPayment === "fib";
  const paymentText = isFib ? "گواستنەوەی FIB" : "کاش لە کاتی گەیاندن";
  const fibLine = isFib ? `\nژمارەی FIB: ${FIB_NUMBER}` : "";

  const message =
    `داواکاری نوێ - HL COSMETIC\n` +
    `ناو: ${buyer}\n` +
    `مۆبایل: ${phone}\n` +
    `ناونیشان: ${address}\n` +
    `بەرهەمەکان:\n${lines}\n` +
    `کۆی گشتی: ${money(getTotal())}\n` +
    `شێوازی پارەدان: ${paymentText}${fibLine}`;

  const waUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
  window.location.href = waUrl;
}

function toggleLang() {
  lang = lang === "ku" ? "en" : "ku";
  document.documentElement.lang = lang;
  document.documentElement.dir = lang === "ku" ? "rtl" : "ltr";
  $("langBtn").textContent = lang === "ku" ? "English" : "کوردی";
  $("navShop").textContent = lang === "ku" ? "بەرهەمەکان" : "Products";
  $("navCart").innerHTML = (lang === "ku" ? "سەبەتە " : "Cart ") + `<span id="cartCount">0</span>`;
  updateCount();
  $("tagline").textContent = lang === "ku" ? "فرۆشگای ئۆنلاین بۆ جوانی و چاودێری" : "Online beauty and skincare store";
  $("welcome").textContent = lang === "ku" ? "جوانییەکەت لێرە دەست پێدەکات ✨" : "Your beauty starts here ✨";
  $("welcomeText").textContent = lang === "ku" ? "بەرهەمەکانی جوانکاری ببینە و بە ئاسانی داواکاری بنێرە." : "Browse beauty products and place your order easily.";
  $("payTitle").textContent = lang === "ku" ? "شێوازی پارەدان هەڵبژێرە" : "Choose Payment Method";
  $("cashTitle").textContent = lang === "ku" ? "💵 کاش لە کاتی گەیاندن (پێشنیارکراو)" : "💵 Cash on Delivery (Recommended)";
  $("cashDesc").textContent = lang === "ku" ? "پارەکە لە کاتی گەیشتنی بەرهەمەکە بە دەست دەدەیت بە گەیەنەر." : "Pay in cash upon delivery when your order arrives.";
  $("fibTitle").textContent = lang === "ku" ? "💳 گواستنەوەی FIB" : "💳 FIB Transfer";
  $("fibDesc").textContent = lang === "ku" ? "گواستنەوەی خێرا و ئۆنلاین لە ڕێگەی ئەپی First Iraqi Bank." : "Fast online transfer via First Iraqi Bank app.";
  $("fibBoxHead").textContent = lang === "ku" ? "ڕێنمایی پارەدان بە FIB:" : "FIB Payment Instructions:";
  $("fibBoxBody").textContent = lang === "ku" ? "بڕی کۆی گشتی بنێرە بۆ ئەم ژمارە هەژمارەی FIB:" : "Send the total amount to this FIB account number:";
  $("fibBoxNote").textContent = lang === "ku"
    ? "دوای ناردنی پارەکە، کرتە لە دوگمەی خوارەوە بکە تا داواکارییەکە ڕاستەوخۆ لە واتساپ بنێردرێت و وێنەی پسووڵەکەش بنێریت."
    : "After transferring, tap the button below to send your order on WhatsApp along with your receipt screenshot.";
  renderProducts();
  if (!$("cart").classList.contains("hidden")) {
    renderCart();
    updatePaymentUI();
  }
}

renderProducts();
updateCount();
updatePaymentUI();
</script>
</body>
</html>
        icon: "🧴",
        descKu: "بەرهەمی چاودێری پێست بە کوالێتی بەرز بۆ نەرمی و پاراستن.",
        descEn: "Gentle skincare product formulated for softness and daily care."
      },
      {
        id: "dove-shampoo",
        name: "Dove",
        categoryKu: "شامپۆ",
        categoryEn: "Shampoo",
        price: 10000,
        image: "dove.jpg",
        icon: "🫧",
        descKu: "شامپۆی دۆڤ بۆ خاوکردنەوە و نەرمکردنی قژ.",
        descEn: "Dove smoothing shampoo for soft, silky, and manageable hair."
      }
    ];

    let currentLang = "ckb";
    let cart = [];

    const CATEGORIES = {
      all: { ckb: "هەموو جۆرەکان", en: "All Categories" },
      "چاودێری پێست": { ckb: "چاودێری پێست", en: "Skincare" },
      "شامپۆ": { ckb: "شامپۆ", en: "Shampoo" },
      "کرێم": { ckb: "کرێم", en: "Cream" }
    };

    const UI_TEXT = {
      ckb: {
        dir: "rtl",
        brandSub: "فڕۆشگای ئۆنلاین بۆ جوانی و چاودێری",
        btnProducts: "بەرهەمەکان",
        btnCart: "سەبەتە",
        btnLang: "English",
        heroTitle: "جوانییەکەت لێرە دەست پێدەکات ✨",
        heroDesc: "بەرهەمەکانی جوانکاری ببینە و بە ئاسانی داواکاری بنێرە.",
        searchPlaceholder: "گەڕان بە ناوی بەرهەم...",
        addToCart: "زیادکردن بۆ سەبەتە",
        cartTitle: "سەبەتەی کڕین",
        cartTotalLabel: "کۆی گشتی:",
        checkoutBtn: "ناردنی داواکاری",
        emptyCart: "سەبەتەکەت بەتاڵە.",
        noProducts: "هیچ بەرهەمێک نەدۆزرایەوە.",
        orderSent: "داواکارییەکەت ئامادە کرا! تکایە لە ڕێگەی پەیوەندییەوە تەواوی بکە.",
        footerText: "HL COSMETIC • فڕۆشگای ئۆنلاین"
      },
      en: {
        dir: "ltr",
        brandSub: "Online Beauty & Care Store",
        btnProducts: "Products",
        btnCart: "Cart",
        btnLang: "کوردی",
        heroTitle: "Your Beauty Journey Starts Here ✨",
        heroDesc: "Browse our beauty and care items and place your order easily.",
        searchPlaceholder: "Search product name...",
        addToCart: "Add to Cart",
        cartTitle: "Shopping Cart",
        cartTotalLabel: "Total:",
        checkoutBtn: "Place Order",
        emptyCart: "Your cart is empty.",
        noProducts: "No products found.",
        orderSent: "Your order summary is ready! Please confirm via contact.",
        footerText: "HL COSMETIC • Online Store"
      }
    };

    function formatIQD(amount) {
      return Number(amount).toLocaleString("en-US") + " IQD";
    }

    function updateCategoryOptions() {
      const select = document.getElementById("categoryFilter");
      const currentVal = select.value;
      Array.from(select.options).forEach((opt) => {
        const catObj = CATEGORIES[opt.value];
        if (catObj) {
          opt.textContent = currentLang === "ckb" ? catObj.ckb : catObj.en;
        }
      });
      select.value = currentVal;
    }

    function toggleLanguage() {
      currentLang = currentLang === "ckb" ? "en" : "ckb";
      const t = UI_TEXT[currentLang];

      document.documentElement.lang = currentLang;
      document.documentElement.dir = t.dir;

      document.getElementById("brandSub").textContent = t.brandSub;
      document.getElementById("btnProducts").textContent = t.btnProducts;
      document.getElementById("btnCart").innerHTML = `${t.btnCart} <span id="cartCount">${getTotalQty()}</span>`;
      document.getElementById("btnLang").textContent = t.btnLang;
      document.getElementById("heroTitle").textContent = t.heroTitle;
      document.getElementById("heroDesc").textContent = t.heroDesc;
      document.getElementById("searchInput").placeholder = t.searchPlaceholder;
      document.getElementById("cartTitle").textContent = t.cartTitle;
      document.getElementById("cartTotalLabel").textContent = t.cartTotalLabel;
      document.getElementById("checkoutBtn").textContent = t.checkoutBtn;
      document.getElementById("footerText").textContent = t.footerText;

      updateCategoryOptions();
      renderProducts();
      renderCart();
    }

    function showSection(section) {
      const productsSec = document.getElementById("productsSection");
      const cartSec = document.getElementById("cartSection");
      const btnP = document.getElementById("btnProducts");
      const btnC = document.getElementById("btnCart");

      if (section === "cart") {
        productsSec.style.display = "none";
        cartSec.classList.add("visible");
        btnP.classList.remove("active");
        btnC.classList.add("active");
        renderCart();
      } else {
        productsSec.style.display = "block";
        cartSec.classList.remove("visible");
        btnC.classList.remove("active");
        btnP.classList.add("active");
        renderProducts();
      }
    }

    function renderProducts() {
      const grid = document.getElementById("productsGrid");
      const query = document.getElementById("searchInput").value.trim().toLowerCase();
      const selectedCat = document.getElementById("categoryFilter").value;
      const t = UI_TEXT[currentLang];

      const filtered = CATALOG_PRODUCTS.filter((item) => {
        const matchesName = item.name.toLowerCase().includes(query);
        const matchesCat = selectedCat === "all" || item.categoryKu === selectedCat;
        return matchesName && matchesCat;
      });

      if (filtered.length === 0) {
        grid.innerHTML = `<div class="empty-msg">${t.noProducts}</div>`;
        return;
      }

      grid.innerHTML = filtered
        .map((item) => {
          const desc = currentLang === "ckb" ? item.descKu : item.descEn;
          const catLabel = currentLang === "ckb" ? item.categoryKu : item.categoryEn;
          return `
            <div class="card">
              <div>
                <div class="product-img-box">
                  <img
                    src="${item.image}"
                    alt="${item.name}"
                    onerror="this.style.display='none'; this.nextElementSibling.style.display='block';"
                  />
                  <span class="img-fallback" style="display:none;">${item.icon}</span>
                </div>
                <span class="category-tag">${catLabel}</span>
                <div class="product-name">${item.name}</div>
                <div class="product-desc">${desc}</div>
              </div>
              <div>
                <div class="product-price" style="margin-bottom: 10px;">${formatIQD(item.price)}</div>
                <button class="primary" style="width: 100%;" onclick="addToCart('${item.id}')">${t.addToCart}</button>
              </div>
            </div>
          `;
        })
        .join("");
    }

    function getTotalQty() {
      return cart.reduce((sum, item) => sum + item.qty, 0);
    }

    function updateCartBadge() {
      const badge = document.getElementById("cartCount");
      if (badge) badge.textContent = getTotalQty();
    }

    function addToCart(productId) {
      const product = CATALOG_PRODUCTS.find((p) => p.id === productId);
      if (!product) return;

      const existing = cart.find((item) => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartBadge();
    }

    function removeFromCart(productId) {
      cart = cart.filter((item) => item.id !== productId);
      updateCartBadge();
      renderCart();
    }

    function renderCart() {
      const container = document.getElementById("cartItems");
      const totalEl = document.getElementById("cartTotalValue");
      const t = UI_TEXT[currentLang];

      if (cart.length === 0) {
        container.innerHTML = `<p class="empty-msg">${t.emptyCart}</p>`;
        totalEl.textContent = formatIQD(0);
        return;
      }

      let total = 0;
      container.innerHTML = cart
        .map((item) => {
          const lineTotal = item.price * item.qty;
          total += lineTotal;
          return `
            <div class="cart-item">
              <div>
                <strong>${item.name}</strong> × ${item.qty}
                <div style="color: var(--muted); font-size: 0.88rem;">${formatIQD(lineTotal)}</div>
              </div>
              <button onclick="removeFromCart('${item.id}')">✕</button>
            </div>
          `;
        })
        .join("");

      totalEl.textContent = formatIQD(total);
    }

    function checkoutOrder() {
      const t = UI_TEXT[currentLang];
      if (cart.length === 0) {
        alert(t.emptyCart);
        return;
      }
      alert(t.orderSent);
    }

    renderProducts();
  </script>
</body>
</html>
