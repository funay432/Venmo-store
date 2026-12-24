# Venmo-store
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Venmo Store</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    :root {
      --bg: #050d1a;
      --bg-2: #0a1b33;
      --card: #0b1c35;
      --border: rgba(96, 165, 250, 0.25);
      --blue: #1d6fd8;
      --blue-2: #2589ff;
      --text: #f8fafc;
      --muted: #94a3b8;
      --ok: #10b981;
      --bad: #ef4444;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      color: var(--text);
      background: radial-gradient(circle at 50% 0%, #163a6b 0%, var(--bg-2) 38%, var(--bg) 100%);
      min-height: 100vh;
      padding-bottom: 84px;
    }
    .snow-cap { position: relative; overflow: hidden; }
    .snow-cap::before {
      content: "";
      position: absolute;
      top: 0; left: 0; right: 0; height: 8px;
      background: repeating-radial-gradient(circle at 12px 0px, #fff 0 8px, transparent 9px 24px);
      opacity: 0.72;
      pointer-events: none;
    }
    .wrap { max-width: 520px; margin: 0 auto; padding: 12px; }
    .hero {
      border-radius: 18px; padding: 16px;
      background: linear-gradient(160deg, rgba(24, 61, 110, 0.92), rgba(6, 17, 34, 0.96));
      border: 1px solid var(--border);
      display: flex; justify-content: space-between; align-items: center; gap: 12px;
      margin-bottom: 12px;
    }
    .hero h1 { margin: 0; font-size: 25px; }
    .hero p { margin: 4px 0 8px; color: #cbd5e1; font-size: 13px; }
    .pills { display: flex; flex-wrap: wrap; gap: 6px; }
    .pill {
      font-size: 11px; padding: 4px 9px; border-radius: 999px;
      background: rgba(15, 23, 42, 0.75); border: 1px solid rgba(148, 163, 184, 0.25);
    }
    .v-badge {
      width: 74px; height: 74px; flex: 0 0 74px; border-radius: 20px;
      background: linear-gradient(145deg, #38bdf8, #1d4ed8);
      display: grid; place-items: center; font-size: 40px; font-weight: 900; color: #fff;
      position: relative; box-shadow: 0 10px 28px rgba(37, 137, 255, 0.35);
    }
    .v-badge::after { content: "🎅"; position: absolute; top: -14px; right: -8px; font-size: 24px; transform: rotate(18deg); }
    .quick-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 14px; }
    .quick-card {
      background: var(--card); border: 1px solid var(--border); border-radius: 16px;
      padding: 12px; display: flex; align-items: center; justify-content: space-between;
      cursor: pointer; text-align: left; color: var(--text); text-decoration: none;
    }
    .quick-left { display: flex; align-items: center; gap: 10px; }
    .q-ico { width: 34px; height: 34px; border-radius: 50%; border: 1.5px solid #60a5fa; display: grid; place-items: center; font-size: 15px; }
    .q-title { font-size: 14px; font-weight: 700; }
    .q-sub { font-size: 11px; color: var(--muted); }
    .sec-title { font-size: 20px; font-weight: 800; margin: 12px 2px 10px; }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: 18px; padding: 12px; margin-bottom: 10px;
    }
    .pack-card { padding: 10px; display: flex; flex-direction: column; gap: 8px; margin-bottom: 0; }
    .pack-art {
      position: relative; height: 120px; border-radius: 13px;
      background: radial-gradient(circle at 50% 25%, #1e4b85, #071326 78%);
      display: flex; align-items: center; justify-content: center;
    }
    .pack-qty {
      position: absolute; top: 8px; right: 8px;
      background: rgba(5, 13, 26, 0.85); border: 1px solid rgba(148, 163, 184, 0.35);
      border-radius: 999px; padding: 2px 8px; font-size: 12px; font-weight: 700;
    }
    .pouch {
      width: 74px; height: 92px; border-radius: 10px;
      background: linear-gradient(165deg, #1e293b, #090d16);
      border: 1px solid rgba(148, 163, 184, 0.35);
      display: flex; flex-direction: column; align-items: center; justify-content: center;
    }
    .pouch .v { color: #38bdf8; font-weight: 900; font-size: 18px; line-height: 1; }
    .pouch .name { font-size: 10px; font-weight: 800; letter-spacing: 0.6px; margin-top: 4px; }
    .pouch .sub { font-size: 7px; color: var(--muted); margin-top: 2px; }
    .pack-meta { display: flex; justify-content: space-between; align-items: baseline; padding: 0 2px; }
    .pack-name { font-size: 14px; font-weight: 700; }
    .pack-price { font-size: 14px; font-weight: 800; }
    .pack-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; }
    .btn {
      border: 0; border-radius: 11px; padding: 9px 8px;
      font-size: 12px; font-weight: 700; cursor: pointer; color: #fff; text-decoration: none;
      display: inline-flex; align-items: center; justify-content: center;
    }
    .btn-ghost { background: rgba(15, 23, 42, 0.9); border: 1px solid rgba(148, 163, 184, 0.3); }
    .btn-primary { background: linear-gradient(180deg, var(--blue-2), var(--blue)); }
    .btn-ok { background: linear-gradient(180deg, #10b981, #059669); }
    .ind-card {
      margin-top: 10px; display: grid; grid-template-columns: 92px 1fr; gap: 12px; align-items: center;
    }
    .stepper {
      display: inline-flex; align-items: center; gap: 8px;
      background: rgba(5, 13, 26, 0.85); padding: 4px 8px; border-radius: 10px; border: 1px solid var(--border);
    }
    .stepper button {
      width: 28px; height: 28px; border-radius: 8px; border: 0;
      background: var(--blue); color: #fff; font-size: 16px; font-weight: 700; cursor: pointer;
    }
    .panel { display: none; }
    .panel.active { display: block; }
    .row { display: flex; gap: 8px; margin-top: 8px; }
    .row input {
      flex: 1; background: rgba(5, 13, 26, 0.9); border: 1px solid var(--border);
      border-radius: 11px; padding: 10px 12px; color: #fff; font-size: 14px;
    }
    .pay-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }
    .pay-btn {
      background: rgba(8, 20, 39, 0.92); border: 1.5px solid var(--border);
      border-radius: 14px; padding: 11px; color: #fff; text-align: left; cursor: pointer;
      font-weight: 700; font-size: 13px;
    }
    .pay-btn.selected { border-color: #38bdf8; background: rgba(29, 111, 216, 0.25); }
    .pay-box {
      margin-top: 12px; padding: 12px; border-radius: 14px;
      background: rgba(5, 13, 26, 0.78); border: 1px solid var(--border);
    }
    .mono {
      font-family: monospace; word-break: break-all; font-size: 12px;
      background: rgba(2, 6, 15, 0.75); padding: 8px 10px; border-radius: 10px; margin-top: 6px;
    }
    .rating-box { display: grid; grid-template-columns: 100px 1fr; gap: 12px; align-items: center; }
    .bar-row { display: grid; grid-template-columns: 28px 1fr 38px; gap: 8px; align-items: center; font-size: 12px; margin: 4px 0; }
    .bar-track { height: 7px; border-radius: 999px; background: rgba(148,163,184,0.2); overflow: hidden; }
    .bar-fill { height: 100%; background: linear-gradient(90deg, #38bdf8, #2563eb); }
    .status-pill { padding: 4px 10px; border-radius: 999px; font-size: 12px; font-weight: 700; }
    .st-paid { background: rgba(16,185,129,0.2); color: #34d399; }
    .st-cancel { background: rgba(239,68,68,0.2); color: #f87171; }
    .bottom-nav {
      position: fixed; left: 0; right: 0; bottom: 0;
      background: rgba(5, 14, 29, 0.97); border-top: 1px solid var(--border);
      display: grid; grid-template-columns: repeat(5, 1fr); padding: 6px 4px 10px; z-index: 20;
    }
    .nav-btn {
      background: none; border: 0; color: var(--muted);
      display: flex; flex-direction: column; align-items: center; gap: 3px;
      font-size: 11px; font-weight: 600; cursor: pointer; position: relative;
    }
    .nav-btn.active { color: #fff; }
    .nav-btn.active .nav-ico { background: rgba(37, 137, 255, 0.25); border: 1px solid #60a5fa; border-radius: 10px; padding: 2px 10px; }
    .cart-badge {
      position: absolute; top: -2px; right: 16px;
      background: #2589ff; color: #fff; font-size: 10px; font-weight: 800;
      min-width: 17px; height: 17px; border-radius: 999px; display: grid; place-items: center;
    }
    .modal-backdrop {
      position: fixed; inset: 0; background: rgba(2, 6, 15, 0.8);
      display: none; align-items: center; justify-content: center; padding: 16px; z-index: 50;
    }
    .modal-backdrop.open { display: flex; }
    .modal { width: 100%; max-width: 440px; background: #0a1b33; border: 1px solid var(--border); border-radius: 18px; padding: 16px; }
    .toast {
      position: fixed; left: 50%; bottom: 84px; transform: translateX(-50%) translateY(16px);
      background: #0f294d; color: #fff; border: 1px solid #60a5fa;
      padding: 10px 16px; border-radius: 12px; font-size: 13px; font-weight: 700;
      opacity: 0; pointer-events: none; transition: 0.22s ease; z-index: 80;
    }
    .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
  </style>
</head>
<body>
  <div class="wrap">
    <section id="tab-home" class="panel active">
      <div class="hero snow-cap">
        <div>
          <h1>Venmo Store</h1>
          <p>Надёжные аккаунты Venmo</p>
          <div class="pills">
            <span class="pill">⚡ Быстро</span>
            <span class="pill">🛡 Надёжно</span>
            <span class="pill">📈 Выгодно</span>
          </div>
        </div>
        <div class="v-badge">V</div>
      </div>

      <div class="quick-row">
        <button class="quick-card snow-cap" type="button" onclick="openInfo()">
          <div class="quick-left">
            <div class="q-ico">i</div>
            <div><div class="q-title">Информация</div><div class="q-sub">Правила, гарантии и FAQ</div></div>
          </div>
          <span>›</span>
        </button>
        <a class="quick-card snow-cap" href="https://t.me/rootingnobili" target="_blank" rel="noopener">
          <div class="quick-left">
            <div class="q-ico">🎧</div>
            <div><div class="q-title">Поддержка</div><div class="q-sub">Ответим на ваши вопросы</div></div>
          </div>
          <span>›</span>
        </a>
      </div>

      <div class="sec-title">🔥 Выберите пак</div>
      <div class="grid-2" id="packsGrid"></div>

      <div class="card ind-card snow-cap">
        <div class="pack-art" style="height:106px;">
          <div class="pouch" style="width:62px;height:80px;">
            <div class="v">V</div>
            <div class="name" style="font-size:8px;">INDIVIDUAL</div>
            <div class="sub">1–50</div>
          </div>
        </div>
        <div>
          <div style="font-size:16px;font-weight:800;">Individual Pack</div>
          <div style="font-size:12px;color:var(--muted);margin:2px 0 8px;">От 1 до 50 аккаунтов</div>
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
            <div class="stepper">
              <button type="button" onclick="changeInd(-1)">−</button>
              <span id="indQty">1</span>
              <button type="button" onclick="changeInd(1)">+</button>
            </div>
            <strong id="indPrice">$12.50</strong>
          </div>
          <div class="pack-actions">
            <button class="btn btn-ghost" type="button" onclick="addIndividualToCart()">🛒 В корзину</button>
            <button class="btn btn-primary" type="button" onclick="openCheckoutFor(indQty, 'Individual Pack')">⚡ Купить</button>
          </div>
        </div>
      </div>
    </section>

    <section id="tab-bonus" class="panel">
      <div class="card snow-cap">
        <div style="font-size:11px;letter-spacing:1.2px;color:#60a5fa;font-weight:800;">БОНУСНАЯ ПРОГРАММА</div>
        <h2 style="margin:6px 0 4px;">Получайте 5%</h2>
        <p style="margin:0;color:var(--muted);font-size:13px;">Приглашайте друзей и получайте бонус с их покупок</p>
        <div class="card snow-cap" style="margin-top:12px;text-align:center;">
          <span style="font-size:28px;font-weight:900;color:#38bdf8;">5%</span>
          <span style="color:#cbd5e1;margin-left:8px;">с каждого оплаченного заказа</span>
        </div>
        <div style="font-size:13px;font-weight:700;margin-top:12px;">Реферальная ссылка</div>
        <div class="row">
          <input id="refLink" readonly value="https://t.me/venmo_store_bot?start=ref_0" />
          <button class="btn btn-primary" type="button" style="padding:0 14px;" onclick="copyText(refLink.value)">Копировать</button>
        </div>
        <div class="quick-row" style="margin-top:12px;margin-bottom:0;">
          <div class="card snow-cap" style="margin:0;"><div class="q-sub">Приглашено</div><div style="font-size:22px;font-weight:800;margin-top:4px;">0</div></div>
          <div class="card snow-cap" style="margin:0;"><div class="q-sub">Баланс</div><div style="font-size:22px;font-weight:800;margin-top:4px;">$0.00</div></div>
        </div>
      </div>
    </section>

    <section id="tab-cart" class="panel">
      <div class="card snow-cap">
        <h2 style="margin:0 0 10px;">Оформление заказа</h2>
        <div id="cartItems"></div>
      </div>

      <div class="card snow-cap">
        <div style="font-weight:700;">Промокод</div>
        <div class="row">
          <input id="promoInput" placeholder="VIP10 или VENMO5" />
          <button class="btn btn-primary" type="button" style="padding:0 14px;" onclick="applyPromo()">Применить</button>
        </div>
        <div id="promoStatus" style="font-size:12px;color:var(--ok);margin-top:6px;"></div>
      </div>

      <div class="card snow-cap">
        <div style="font-weight:700;">Способ оплаты</div>
        <div class="pay-grid" id="payGrid">
          <button class="pay-btn selected" type="button" data-pay="CryptoBot" onclick="selectPay(this)">🔷 CryptoBot</button>
          <button class="pay-btn" type="button" data-pay="xRocket" onclick="selectPay(this)">🚀 xRocket</button>
          <button class="pay-btn" type="button" data-pay="USDT_TRC20" onclick="selectPay(this)">₮ USDT TRC20</button>
          <button class="pay-btn" type="button" data-pay="GRAM_TON" onclick="selectPay(this)">💎 GRAM / TON</button>
          <button class="pay-btn" type="button" data-pay="Telegram_Stars" onclick="selectPay(this)">⭐ Telegram Stars</button>
          <button class="pay-btn" type="button" data-pay="Balance" onclick="selectPay(this)">💰 Баланс бота</button>
        </div>

        <div class="pay-box" id="payDetailsBox"></div>

        <div style="display:flex;justify-content:space-between;align-items:center;margin:14px 0 10px;font-size:16px;font-weight:800;">
          <span>Итого</span>
          <span id="cartTotal">$12.50</span>
        </div>
        <button class="btn btn-primary" type="button" style="width:100%;padding:13px;font-size:15px;" onclick="payNow()">
          ⚡ Оплатить сейчас
        </button>
      </div>
    </section>

    <section id="tab-reviews" class="panel">
      <div class="card snow-cap">
        <div class="rating-box">
          <div style="text-align:center;">
            <div class="v-badge" style="margin:0 auto 6px;width:62px;height:62px;font-size:30px;">V</div>
            <div style="font-size:12px;color:var(--muted);">Venmo Store</div>
          </div>
          <div>
            <div style="font-size:30px;font-weight:900;">4.8<span style="font-size:15px;color:var(--muted);">/5</span></div>
            <div style="color:#f59e0b;font-size:15px;">★★★★★</div>
            <div style="font-size:12px;color:var(--muted);margin-bottom:6px;">3 864 оценки</div>
            <div class="bar-row"><span>5★</span><div class="bar-track"><div class="bar-fill" style="width:88%"></div></div><span>88%</span></div>
            <div class="bar-row"><span>4★</span><div class="bar-track"><div class="bar-fill" style="width:8%"></div></div><span>8%</span></div>
            <div class="bar-row"><span>3★</span><div class="bar-track"><div class="bar-fill" style="width:2%"></div></div><span>2%</span></div>
            <div class="bar-row"><span>2★</span><div class="bar-track"><div class="bar-fill" style="width:1%"></div></div><span>1%</span></div>
            <div class="bar-row"><span>1★</span><div class="bar-track"><div class="bar-fill" style="width:1%"></div></div><span>1%</span></div>
          </div>
        </div>
      </div>

      <div class="card snow-cap" style="display:flex;gap:10px;align-items:center;">
        <div style="color:var(--ok);font-size:20px;font-weight:900;">✓</div>
        <div><div style="font-weight:700;">Отзывы только от покупателей</div><div style="font-size:12px;color:var(--muted);">Оставить отзыв можно после оплаченной покупки</div></div>
      </div>

      <div class="card snow-cap">
        <div style="font-weight:800;">андрей морозов</div>
        <div style="color:#f59e0b;font-size:13px;">★★★★★</div>
        <div style="font-size:13px;margin:6px 0;">взял starter, выдало сразу после оплаты</div>
        <div style="font-size:12px;color:var(--muted);">Starter Pack</div>
      </div>

      <a class="btn btn-primary" style="display:block;text-align:center;padding:12px;" href="https://t.me/otzivsadasd" target="_blank" rel="noopener">Открыть канал отзывов</a>
    </section>

    <section id="tab-orders" class="panel">
      <div style="font-size:11px;letter-spacing:1.2px;color:#60a5fa;font-weight:800;">ИСТОРИЯ</div>
      <h2 style="margin:4px 0 12px;">Мои заказы</h2>
      <div id="ordersList"></div>
    </section>
  </div>

  <nav class="bottom-nav">
    <button class="nav-btn active" type="button" data-tab="tab-home" onclick="switchTab(this)"><span class="nav-ico">🏠</span>Главная</button>
    <button class="nav-btn" type="button" data-tab="tab-bonus" onclick="switchTab(this)"><span class="nav-ico">🎁</span>Бонусы</button>
    <button class="nav-btn" type="button" data-tab="tab-cart" onclick="switchTab(this)"><span class="cart-badge" id="cartBadge">1</span><span class="nav-ico">🛒</span>Корзина</button>
    <button class="nav-btn" type="button" data-tab="tab-reviews" onclick="switchTab(this)"><span class="nav-ico">☆</span>Отзывы</button>
    <button class="nav-btn" type="button" data-tab="tab-orders" onclick="switchTab(this)"><span class="nav-ico">📦</span>Заказы</button>
  </nav>

  <div class="modal-backdrop" id="modalBackdrop" onclick="if(event.target===this)closeModal()">
    <div class="modal snow-cap" id="modalBody"></div>
  </div>
  <div class="toast" id="toast"></div>

  <script>
    const UNIT_PRICE = 12.50;
    const STARS_PER_ITEM = 250;
    const XROCKET_ADDR = "0xA8D57f36cDfC8a7b5C53fB058D56C5f3AB86767B";
    const GRAM_TON_WALLET = "UQA4IeoAt9Gz3vKxOCjoT39rqaGWgBDG73qvIJ4vr2-1RGcj";
    const API_BASE = ""; // Если бэкенд прокинут по HTTPS, укажи сюда URL (например https://api.example.com)

    const PACKS = [
      { title: "Lite Pack", label: "LITE", qty: 1, price: 12.50 },
      { title: "Starter Pack", label: "STARTER", qty: 3, price: 37.50 },
      { title: "Smart Pack", label: "SMART", qty: 5, price: 62.50 },
      { title: "Pro Pack", label: "PRO", qty: 10, price: 125.00 },
      { title: "Premium Pack", label: "PREMIUM", qty: 20, price: 225.00 },
      { title: "Ultimate Pack", label: "ULTIMATE", qty: 30, price: 337.50 },
    ];

    const tg = window.Telegram?.WebApp;
    if (tg) { tg.ready(); tg.expand(); }

    const user = tg?.initDataUnsafe?.user;
    const userHandle = user?.username ? `@${user.username}` : `ID ${user?.id || "guest"}`;
    if (user?.id) {
      document.getElementById("refLink").value = `https://t.me/venmo_store_bot?start=ref_${user.id}`;
    }

    let cart = [{ title: "Lite Pack", qty: 1, unitPrice: 12.50 }];
    let selectedPay = "CryptoBot";
    let discountRate = 0;
    let indQty = 1;

    const orders = JSON.parse(localStorage.getItem("venmo_orders") || "null") || [
      { id: "#e285cf47", title: "Lite Pack", qty: 1, price: "$10.00", date: "22.12.2026, 17:02:21", status: "paid", items: "GJZDUQWRLHFY:vcmgrpglsp" },
      { id: "#9f6fe070", title: "Lite Pack", qty: 1, price: "$12.50", date: "22.12.2026, 17:01:17", status: "cancel", items: "" },
    ];

    function toast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.add("show");
      clearTimeout(window.__t);
      window.__t = setTimeout(() => el.classList.remove("show"), 2000);
    }

    function copyText(txt) {
      navigator.clipboard?.writeText(txt).catch(() => {});
      toast("Скопировано");
    }

    function renderPacks() {
      document.getElementById("packsGrid").innerHTML = PACKS.map((p, i) => `
        <div class="card pack-card snow-cap">
          <div class="pack-art">
            <span class="pack-qty">×${p.qty}</span>
            <div class="pouch"><div class="v">V</div><div class="name">${p.label}</div><div class="sub">DIGITAL PACK</div></div>
          </div>
          <div class="pack-meta"><span class="pack-name">${p.title}</span><span class="pack-price">$${p.price.toFixed(2)}</span></div>
          <div class="pack-actions">
            <button class="btn btn-ghost" type="button" onclick="addPack(${i})">🛒 В корзину</button>
            <button class="btn btn-primary" type="button" onclick="openCheckoutFor(${p.qty}, '${p.title}')">⚡ Купить</button>
          </div>
        </div>
      `).join("");
    }

    function changeInd(d) {
      indQty = Math.min(50, Math.max(1, indQty + d));
      document.getElementById("indQty").textContent = indQty;
      document.getElementById("indPrice").textContent = `$${(indQty * UNIT_PRICE).toFixed(2)}`;
    }

    function addPack(i) {
      const p = PACKS[i];
      const found = cart.find((x) => x.title === p.title);
      if (found) found.qty += p.qty;
      else cart.push({ title: p.title, qty: p.qty, unitPrice: p.price / p.qty });
      renderCart();
      toast("Добавлено в корзину");
    }

    function addIndividualToCart() {
      const found = cart.find((x) => x.title === "Individual Pack");
      if (found) found.qty = Math.min(50, found.qty + indQty);
      else cart.push({ title: "Individual Pack", qty: indQty, unitPrice: UNIT_PRICE });
      renderCart();
      toast("Individual Pack добавлен");
    }

    function openCheckoutFor(qty, title) {
      cart = [{ title, qty, unitPrice: UNIT_PRICE }];
      renderCart();
      switchTab(document.querySelector('.nav-btn[data-tab="tab-cart"]'));
    }

    function getTotalQty() { return cart.reduce((s, i) => s + i.qty, 0) || 1; }
    function getTotalUsd() {
      const raw = cart.reduce((s, i) => s + i.qty * i.unitPrice, 0);
      return +(raw * (1 - discountRate)).toFixed(2);
    }

    function renderCart() {
      const totalQty = cart.reduce((s, i) => s + i.qty, 0);
      document.getElementById("cartBadge").textContent = totalQty;
      const box = document.getElementById("cartItems");
      if (!cart.length) {
        box.innerHTML = `<div style="color:var(--muted);font-size:13px;">Корзина пуста</div>`;
      } else {
        box.innerHTML = cart.map((item, idx) => `
          <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px solid rgba(148,163,184,0.15);">
            <div>
              <div style="font-weight:700;">${item.title}</div>
              <div style="font-size:12px;color:var(--muted);">${item.qty} шт. · $${(item.qty * item.unitPrice).toFixed(2)}</div>
            </div>
            <div class="stepper">
              <button type="button" onclick="updCart(${idx}, -1)">−</button>
              <span>${item.qty}</span>
              <button type="button" onclick="updCart(${idx}, 1)">+</button>
            </div>
          </div>
        `).join("");
      }
      document.getElementById("cartTotal").textContent = `$${getTotalUsd().toFixed(2)}`;
      renderPayDetails();
    }

    function updCart(idx, d) {
      cart[idx].qty += d;
      if (cart[idx].qty <= 0) cart.splice(idx, 1);
      renderCart();
    }

    function applyPromo() {
      const code = document.getElementById("promoInput").value.trim().toUpperCase();
      if (code === "VIP10") discountRate = 0.10;
      else if (code === "VENMO5") discountRate = 0.05;
      else {
        discountRate = 0;
        document.getElementById("promoStatus").textContent = "Промокод не найден (попробуй VIP10)";
        renderCart();
        return;
      }
      document.getElementById("promoStatus").textContent = `Применена скидка ${Math.round(discountRate * 100)}%`;
      renderCart();
    }

    function selectPay(btn) {
      document.querySelectorAll(".pay-btn").forEach((b) => b.classList.remove("selected"));
      btn.classList.add("selected");
      selectedPay = btn.dataset.pay;
      renderPayDetails();
    }

    function renderPayDetails() {
      const box = document.getElementById("payDetailsBox");
      const qty = getTotalQty();
      const usd = getTotalUsd();
      const stars = qty * STARS_PER_ITEM;
      const tonLink = `ton://transfer/${GRAM_TON_WALLET}?text=${encodeURIComponent(userHandle)}`;

      if (selectedPay === "xRocket") {
        box.innerHTML = `
          <div style="font-size:13px;font-weight:700;">🚀 xRocket адрес (к оплате: $${usd.toFixed(2)})</div>
          <div class="mono">${XROCKET_ADDR}</div>
          <div class="pack-actions" style="margin-top:8px;">
            <button class="btn btn-ghost" type="button" onclick="copyText('${XROCKET_ADDR}')">Копировать</button>
            <button class="btn btn-ok" type="button" onclick="sendPaidClaim('xRocket', ${usd})">✅ Я оплатил</button>
          </div>`;
      } else if (selectedPay === "GRAM_TON") {
        box.innerHTML = `
          <div style="font-size:13px;font-weight:700;">💎 GRAM / TON кошелёк</div>
          <div class="mono">${GRAM_TON_WALLET}</div>
          <div style="font-size:12px;color:var(--muted);margin-top:6px;">Комментарий: <b>${userHandle}</b></div>
          <div class="pack-actions" style="margin-top:8px;">
            <a class="btn btn-primary" href="${tonLink}">Открыть кошелёк</a>
            <button class="btn btn-ok" type="button" onclick="sendPaidClaim('GRAM_TON', ${usd})">✅ Я оплатил</button>
          </div>`;
      } else if (selectedPay === "Telegram_Stars") {
        box.innerHTML = `
          <div style="font-size:13px;font-weight:700;">⭐ Оплата звёздами: <b>${stars} XTR</b></div>
          <div style="font-size:12px;color:var(--muted);margin-top:4px;">Инвойс откроется в Telegram или уйдёт в бота.</div>`;
      } else {
        box.innerHTML = `
          <div style="font-size:13px;font-weight:700;">Способ: ${selectedPay}</div>
          <div style="font-size:12px;color:var(--muted);margin-top:4px;">Заказ на <b>${qty} шт.</b> ($${usd.toFixed(2)}) уйдёт в бота для автовыдачи.</div>`;
      }
    }

    async function payNow() {
      const qty = getTotalQty();
      const usd = getTotalUsd();
      const stars = qty * STARS_PER_ITEM;
      const promo = document.getElementById("promoInput").value.trim();

      if (API_BASE && tg?.initData) {
        try {
          if (selectedPay === "Telegram_Stars") {
            const res = await fetch(`${API_BASE}/api/stars-invoice`, {
              method: "POST",
              headers: { "Content-Type": "application/json", "X-Tg-Init-Data": tg.initData },
              body: JSON.stringify({ qty, promo }),
            });
            const data = await res.json();
            if (data.invoice_url && tg.openInvoice) {
              tg.openInvoice(data.invoice_url, (status) => {
                if (status === "paid") {
                  saveLocalOrder(qty, usd, "paid");
                  toast("Оплата Stars прошла!");
                }
              });
              return;
            }
          } else if (selectedPay === "Balance") {
            const res = await fetch(`${API_BASE}/api/pay-balance`, {
              method: "POST",
              headers: { "Content-Type": "application/json", "X-Tg-Init-Data": tg.initData },
              body: JSON.stringify({ qty, method: "balance", promo }),
            });
            const data = await res.json();
            if (res.ok && data.ok) {
              saveLocalOrder(qty, usd, "paid", (data.items || []).join("\n"));
              toast("Оплачено с баланса!");
              return;
            }
          }
        } catch {}
      }

      const payload = JSON.stringify({
        action: selectedPay === "Telegram_Stars" ? "stars_invoice" : "buy",
        qty, usd, stars, method: selectedPay, promo,
      });

      if (tg && tg.initData) {
        tg.sendData(payload);
      } else {
        saveLocalOrder(qty, usd, "paid");
        toast(`Заказ (${qty} шт., ${selectedPay}) сформирован`);
      }
    }

    async function sendPaidClaim(method, usd) {
      const qty = getTotalQty();
      if (API_BASE && tg?.initData) {
        try {
          await fetch(`${API_BASE}/api/claim-payment`, {
            method: "POST",
            headers: { "Content-Type": "application/json", "X-Tg-Init-Data": tg.initData },
            body: JSON.stringify({ method, qty, usd }),
          });
          toast("Заявка отправлена админу");
          return;
        } catch {}
      }
      const payload = JSON.stringify({ action: "paid_claim", method, usd, qty });
      if (tg && tg.initData) tg.sendData(payload);
      else toast("Заявка на проверку оплаты отправлена");
    }

    function saveLocalOrder(qty, usd, status, items = "") {
      orders.unshift({
        id: "#" + Math.random().toString(16).slice(2, 10),
        title: "Venmo Pack",
        qty,
        price: `$${usd.toFixed(2)}`,
        date: new Date().toLocaleString("ru-RU"),
        status,
        items: items || (status === "paid" ? "Выдано ботом после проверки" : ""),
      });
      localStorage.setItem("venmo_orders", JSON.stringify(orders));
      renderOrders();
    }

    function renderOrders() {
      document.getElementById("ordersList").innerHTML = orders.map((o, i) => `
        <div class="card snow-cap">
          <div style="display:flex;justify-content:space-between;align-items:center;">
            <strong>Заказ ${o.id}</strong>
            <span class="status-pill ${o.status === "paid" ? "st-paid" : "st-cancel"}">${o.status === "paid" ? "Оплачен" : "Отменён"}</span>
          </div>
          <div style="font-size:13px;color:#cbd5e1;margin-top:6px;">${o.title}<br>${o.qty} аккаунтов · ${o.price}<br><span style="color:var(--muted);">${o.date}</span></div>
          ${o.items ? `<button class="btn btn-ghost" type="button" style="margin-top:8px;" onclick="toggleOrd(${i})">▶ Показать выданный товар</button><div id="ord-${i}" class="mono" style="display:none;">${o.items}</div>` : ""}
        </div>
      `).join("");
    }

    function toggleOrd(i) {
      const el = document.getElementById(`ord-${i}`);
      el.style.display = el.style.display === "none" ? "block" : "none";
    }

    function switchTab(btn) {
      document.querySelectorAll(".nav-btn").forEach((b) => b.classList.remove("active"));
      document.querySelectorAll(".panel").forEach((p) => p.classList.remove("active"));
      btn.classList.add("active");
      document.getElementById(btn.dataset.tab).classList.add("active");
    }

    function openInfo() {
      document.getElementById("modalBody").innerHTML = `
        <h3 style="margin:0 0 8px;">Информация и FAQ</h3>
        <p style="font-size:13px;color:#cbd5e1;line-height:1.55;">
          • <b>xRocket:</b> <code>${XROCKET_ADDR}</code><br>
          • <b>GRAM / TON:</b> <code>${GRAM_TON_WALLET}</code><br>
          • Выдача от 10 шт. приходит файлом <b>.txt</b>.<br>
          • Поддержка: <a href="https://t.me/rootingnobili" style="color:#38bdf8;">@rootingnobili</a>.
        </p>
        <button class="btn btn-primary" type="button" style="width:100%;margin-top:12px;" onclick="closeModal()">Закрыть</button>`;
      document.getElementById("modalBackdrop").classList.add("open");
    }
    function closeModal() { document.getElementById("modalBackdrop").classList.remove("open"); }

    renderPacks();
    renderCart();
    renderOrders();
  </script>
</body>
</html>
