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
        image: "aveeno.jpg",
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
