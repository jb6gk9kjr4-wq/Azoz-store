<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AZOZ STORE | متجر ال عزوز</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">

<style>
  :root {
    --bg-dark: #03060d;
    --card-bg: rgba(8, 14, 28, 0.82);
    --neon-blue: #22aaff;
    --neon-blue-glow: rgba(34, 170, 255, 0.45);
    --neon-gold: #f5c451;
    --neon-gold-glow: rgba(245, 196, 81, 0.4);
    --text-main: #ffffff;
    --text-muted: #9eb0c9;
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  html {
    scroll-behavior: smooth;
  }

  body {
    font-family: 'Cairo', Tahoma, Arial, sans-serif;
    background-color: var(--bg-dark);
    /* الخلفية بالصورة التي أرفقتها */
    background-image:
      linear-gradient(180deg, rgba(3, 6, 13, 0.55) 0%, rgba(3, 6, 13, 0.72) 50%, rgba(3, 6, 13, 0.85) 100%),
      url('GEM_PHOTO_905E40DB-FC8C-4CBB-B7E1-1C7806CDA402_L0_001_AAF2F405-DE55-4F61-B5D6-5B7698DBECF7_89c1115a-c45e-4483-8c92-d5aca0f0be4e.jpeg');
    background-size: cover;
    background-position: center top;
    background-attachment: fixed;
    background-repeat: no-repeat;
    color: var(--text-main);
    line-height: 1.7;
    min-height: 100vh;
  }

  /* الشريط العلوي */
  header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(5, 9, 20, 0.85);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(34, 170, 255, 0.35);
    padding: 12px 20px;
  }

  .header-inner {
    max-width: 1100px;
    margin: auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 15px;
    flex-wrap: wrap;
  }

  .brand-box {
    display: flex;
    align-items: center;
    gap: 12px;
    text-decoration: none;
  }

  .brand-logo-img {
    width: 48px;
    height: 48px;
    border-radius: 10px;
    object-fit: cover;
    border: 2px solid var(--neon-blue);
    box-shadow: 0 0 12px var(--neon-blue-glow);
    background: #000;
  }

  .nav-links {
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
  }

  .nav-links a {
    color: var(--text-muted);
    text-decoration: none;
    font-size: 14px;
    font-weight: 600;
    transition: color 0.2s, text-shadow 0.2s;
  }

  .nav-links a:hover {
    color: var(--neon-blue);
    text-shadow: 0 0 8px var(--neon-blue-glow);
  }

  .container {
    width: 92%;
    max-width: 1050px;
    margin: auto;
    padding-bottom: 40px;
  }

  /* القسم الرئيسي - اللوقو في مربع بدل الاسم */
  .hero {
    text-align: center;
    padding: 45px 15px 30px;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .hero-logo-box {
    width: 170px;
    height: 170px;
    padding: 6px;
    border-radius: 22px;
    background: linear-gradient(135deg, #22aaff, #f5c451, #0877e8);
    box-shadow: 0 0 28px rgba(34, 170, 255, 0.45), 0 0 45px rgba(245, 196, 81, 0.18);
    margin-bottom: 18px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .hero-logo-box img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 17px;
    background: #000;
  }

  .hero p {
    color: #e6eef8;
    font-size: 16px;
    font-weight: 600;
    max-width: 560px;
    background: rgba(0, 0, 0, 0.55);
    padding: 8px 18px;
    border-radius: 999px;
    border: 1px solid rgba(34, 170, 255, 0.3);
    backdrop-filter: blur(6px);
  }

  .hero-badges {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 18px;
  }

  .badge {
    background: rgba(8, 15, 32, 0.85);
    border: 1px solid rgba(245, 196, 81, 0.45);
    color: var(--neon-gold);
    padding: 6px 14px;
    border-radius: 999px;
    font-size: 13px;
    font-weight: 700;
  }

  /* عناوين الأقسام */
  .section-title {
    margin: 38px 0 18px;
    font-size: 22px;
    font-weight: 800;
    display: flex;
    align-items: center;
    gap: 10px;
    padding-right: 12px;
    border-right: 4px solid var(--neon-blue);
    text-shadow: 0 2px 10px rgba(0, 0, 0, 0.8);
  }

  .section-title.gold {
    border-right-color: var(--neon-gold);
    color: var(--neon-gold);
  }

  /* شبكة المربعات المتجاوبة (2×2 على الجوال و4 أعمدة على الشاشات الكبيرة) */
  .grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 14px;
  }

  @media (max-width: 768px) {
    .grid {
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }
  }

  .card {
    background: var(--card-bg);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    border: 1px solid rgba(34, 170, 255, 0.35);
    border-radius: 16px;
    padding: 20px 12px;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    transition: transform 0.25s, border-color 0.25s, box-shadow 0.25s;
  }

  .card:hover {
    transform: translateY(-4px);
    border-color: var(--neon-blue);
    box-shadow: 0 0 20px var(--neon-blue-glow);
  }

  .card.gold-card {
    border-color: rgba(245, 196, 81, 0.38);
  }

  .card.gold-card:hover {
    border-color: var(--neon-gold);
    box-shadow: 0 0 20px var(--neon-gold-glow);
  }

  .symbol {
    font-size: 32px;
    margin-bottom: 6px;
  }

  .card h3 {
    font-size: 16px;
    font-weight: 800;
    color: #fff;
  }

  .card p {
    font-size: 13px;
    color: var(--text-muted);
    margin: 4px 0 12px;
  }

  .card-btn {
    background: linear-gradient(90deg, #0766cc, #22aaff);
    color: #fff;
    border: none;
    border-radius: 9px;
    padding: 9px 10px;
    font-family: inherit;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    transition: opacity 0.2s, transform 0.2s;
  }

  .card.gold-card .card-btn {
    background: linear-gradient(90deg, #c7901c, #f5c451);
    color: #000;
  }

  .card-btn:hover {
    opacity: 0.92;
    transform: scale(1.02);
  }

  /* لوحة الطلب وخانات التعبئة السوداء */
  .panel {
    background: rgba(5, 9, 18, 0.88);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid rgba(34, 170, 255, 0.4);
    border-radius: 18px;
    padding: 24px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
  }

  .form-group {
    margin-bottom: 14px;
  }

  .form-group label {
    display: block;
    font-size: 14px;
    font-weight: 700;
    color: #d7e6f8;
    margin-bottom: 6px;
  }

  /* خانات تعبئة باللون الأسود الداكن تماماً */
  input, select, textarea {
    width: 100%;
    padding: 13px 14px;
    border-radius: 10px;
    border: 1px solid #1e3a5f;
    background-color: #000000 !important;
    color: #ffffff !important;
    font-family: inherit;
    font-size: 14px;
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
    color-scheme: dark;
  }

  input::placeholder,
  textarea::placeholder {
    color: #7c8fa8;
  }

  select option {
    background-color: #000000;
    color: #ffffff;
  }

  input:focus, select:focus, textarea:focus {
    border-color: var(--neon-blue);
    box-shadow: 0 0 12px rgba(34, 170, 255, 0.35);
  }

  textarea {
    min-height: 95px;
    resize: vertical;
  }

  .submit-btn {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    width: 100%;
    padding: 14px;
    border: 0;
    border-radius: 11px;
    background: linear-gradient(90deg, #0877e8, #22aaff);
    color: #fff;
    font-family: inherit;
    font-weight: 800;
    font-size: 16px;
    cursor: pointer;
    margin-top: 10px;
    box-shadow: 0 4px 18px rgba(34, 170, 255, 0.4);
    transition: transform 0.2s, box-shadow 0.2s;
  }

  .submit-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 24px rgba(34, 170, 255, 0.6);
  }

  /* روابط التواصل */
  .links {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
  }

  @media (max-width: 600px) {
    .links {
      grid-template-columns: 1fr;
    }
  }

  .links a {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    padding: 14px;
    background: rgba(0, 0, 0, 0.78);
    border: 1px solid rgba(34, 170, 255, 0.35);
    border-radius: 11px;
    color: #fff;
    text-decoration: none;
    font-weight: 700;
    font-size: 14px;
    transition: border-color 0.2s, background 0.2s, transform 0.2s;
  }

  .links a:hover {
    border-color: var(--neon-blue);
    background: rgba(12, 32, 64, 0.9);
    transform: translateY(-2px);
  }

  /* زر واتساب عائم */
  .whatsapp-float {
    position: fixed;
    bottom: 22px;
    left: 22px;
    width: 56px;
    height: 56px;
    border-radius: 50%;
    background: linear-gradient(135deg, #16a34a, #25d366);
    color: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 28px;
    text-decoration: none;
    box-shadow: 0 6px 20px rgba(37, 211, 102, 0.5);
    z-index: 200;
    transition: transform 0.2s;
  }

  .whatsapp-float:hover {
    transform: scale(1.1);
  }

  footer {
    margin-top: 30px;
    padding: 25px 15px;
    text-align: center;
    background: rgba(3, 6, 13, 0.92);
    border-top: 1px solid rgba(34, 170, 255, 0.3);
    color: var(--text-muted);
    font-size: 13px;
  }
</style>
</head>

<body>

<header>
  <div class="header-inner">
    <a href="#" class="brand-box">
      <img src="GEM_PHOTO_9CA52C8A-8522-4D1B-ACE1-E2109AF520C3_L0_001_18E2A5D3-2444-47BD-A196-1C1E208CAD05_cecc52b4-20a0-4f76-80b5-32be5c8b9b0b.jpeg" alt="لوقو متجر ال عزوز" class="brand-logo-img">
    </a>
    <nav class="nav-links">
      <a href="#games">الألعاب</a>
      <a href="#services">الحسابات والخدمات</a>
      <a href="#order">اطلب الآن</a>
      <a href="#payment">طرق الدفع</a>
      <a href="#contact">تواصل معنا</a>
    </nav>
  </div>
</header>

<main class="container">

  <!-- البداية: اللوقو داخل مربع بدل الاسم -->
  <section class="hero">
    <div class="hero-logo-box">
      <img src="GEM_PHOTO_9CA52C8A-8522-4D1B-ACE1-E2109AF520C3_L0_001_18E2A5D3-2444-47BD-A196-1C1E208CAD05_cecc52b4-20a0-4f76-80b5-32be5c8b9b0b.jpeg" alt="AZOZ STORE Logo">
    </div>
    <p>متجرك الرقمي لشحن الألعاب والحسابات والخدمات الرقمية</p>
    <div class="hero-badges">
      <span class="badge">⚡ تنفيذ سريع</span>
      <span class="badge">🔒 تعامل آمن وموثوق</span>
      <span class="badge">💬 دعم مباشر عبر واتساب</span>
    </div>
  </section>

  <!-- قسم شحن الألعاب -->
  <h2 id="games" class="section-title">🎮 شحن الألعاب</h2>
  <div class="grid">
    <div class="card">
      <div>
        <div class="symbol">🎯</div>
        <h3>Call of Duty</h3>
        <p>شحن نقاط اللعبة</p>
      </div>
      <button type="button" class="card-btn" onclick="selectService('Call of Duty')">اطلب الآن</button>
    </div>

    <div class="card">
      <div>
        <div class="symbol">🔥</div>
        <h3>PUBG Mobile</h3>
        <p>شحن شدات ببجي</p>
      </div>
      <button type="button" class="card-btn" onclick="selectService('PUBG Mobile')">اطلب الآن</button>
    </div>

    <div class="card">
      <div>
        <div class="symbol">💎</div>
        <h3>Free Fire</h3>
        <p>شحن جواهر فري فاير</p>
      </div>
      <button type="button" class="card-btn" onclick="selectService('Free Fire')">اطلب الآن</button>
    </div>

    <div class="card">
      <div>
        <div class="symbol">🧱</div>
        <h3>Roblox</h3>
        <p>شحن روبوكس</p>
      </div>
      <button type="button" class="card-btn" onclick="selectService('Roblox')">اطلب الآن</button>
    </div>
  </div>

  <!-- قسم الحسابات والخدمات -->
  <h2 id="services" class="section-title gold">👑 الحسابات والخدمات</h2>
  <div class="grid">
    <div class="card gold-card">
      <div>
        <div class="symbol">🎮</div>
        <h3>حسابات PUBG</h3>
        <p>حسابات ببجي</p>
      </div>
      <button type="button" class="card-btn" onclick="selectService('حسابات PUBG')">اطلب الآن</button>
    </div>

    <div class="card gold-card">
      <div>
        <div class="symbol">🔥</div>
        <h3>حسابات Free Fire</h3>
        <p>حسابات فري فاير</p>
      </div>
      <button type="button" class="card-btn" onclick="selectService('حسابات Free Fire')">اطلب الآن</button>
    </div>

    <div class="card gold-card">
      <div>
        <div class="symbol">📱</div>
        <h3>TikTok</h3>
        <p>خدمات تيك توك</p>
      </div>
      <button type="button" class="card-btn" onclick="selectService('TikTok')">اطلب الآن</button>
    </div>

    <div class="card gold-card">
      <div>
        <div class="symbol">📸</div>
        <h3>Instagram</h3>
        <p>خدمات إنستغرام</p>
      </div>
      <button type="button" class="card-btn" onclick="selectService('Instagram')">اطلب الآن</button>
    </div>
  </div>

  <!-- نموذج الطلب بخانات سوداء -->
  <h2 id="order" class="section-title">🛒 اطلب الآن</h2>
  <div class="panel">
    <form id="orderForm">
      <div class="form-group">
        <label for="customer">الاسم</label>
        <input id="customer" placeholder="اكتب اسمك هنا" required>
      </div>

      <div class="form-group">
        <label for="service">الخدمة المطلوبة</label>
        <select id="service" required>
          <option value="">اختر الخدمة</option>
          <option value="Call of Duty">Call of Duty</option>
          <option value="PUBG Mobile">PUBG Mobile</option>
          <option value="Free Fire">Free Fire</option>
          <option value="Roblox">Roblox</option>
          <option value="حسابات PUBG">حسابات PUBG</option>
          <option value="حسابات Free Fire">حسابات Free Fire</option>
          <option value="TikTok">TikTok</option>
          <option value="Instagram">Instagram</option>
        </select>
      </div>

      <div class="form-group">
        <label for="details">تفاصيل الطلب أو رقم اللاعب (ID)</label>
        <input id="details" placeholder="مثال: رقم اللاعب أو الباقة المطلوبة" required>
      </div>

      <div class="form-group">
        <label for="paymentMethod">طريقة الدفع</label>
        <select id="paymentMethod">
          <option value="بنكك BOK">بنكك BOK</option>
          <option value="فوري">فوري</option>
          <option value="ماي كاشي">ماي كاشي</option>
          <option value="ريال سعودي">ريال سعودي</option>
          <option value="دولار أمريكي">دولار أمريكي</option>
        </select>
      </div>

      <div class="form-group">
        <label for="notes">ملاحظات إضافية (اختياري)</label>
        <textarea id="notes" placeholder="أي ملاحظات أخرى حول طلبك"></textarea>
      </div>

      <button type="submit" class="submit-btn">💬 إرسال الطلب عبر واتساب</button>
    </form>
  </div>

  <!-- طرق الدفع -->
  <h2 id="payment" class="section-title gold">💳 طرق الدفع</h2>
  <div class="grid">
    <div class="card gold-card"><div class="symbol">🏦</div><h3>بنكك BOK</h3></div>
    <div class="card gold-card"><div class="symbol">💵</div><h3>فوري</h3></div>
    <div class="card gold-card"><div class="symbol">💳</div><h3>ماي كاشي</h3></div>
    <div class="card gold-card"><div class="symbol">💰</div><h3>ريال سعودي / دولار</h3></div>
  </div>

  <!-- التواصل -->
  <h2 id="contact" class="section-title">🌐 تواصل معنا</h2>
  <div class="panel links">
    <a href="https://wa.me/249992383210" target="_blank">
      💬 واتساب: +24999 238 3210
    </a>
    <a href="https://whatsapp.com/channel/0029VbEXMOM4tRrmQ0cM0z1H" target="_blank">
      📢 قناة واتساب الرسمية
    </a>
    <a href="https://chat.whatsapp.com/Hdki540NHs6AvLtzxG8Hcp?s=cl&p=i&iam=2" target="_blank">
      👥 مجتمع واتساب
    </a>
    <a href="https://www.tiktok.com/@azo_6001" target="_blank">
      🎵 TikTok
    </a>
  </div>

</main>

<!-- زر واتساب عائم -->
<a href="https://wa.me/249992383210" target="_blank" class="whatsapp-float" title="تواصل معنا عبر واتساب">💬</a>

<footer>
  ♛ AZOZ STORE<br>
  متجر ال عزوز — جميع الحقوق محفوظة
</footer>

<script>
function selectService(serviceName) {
  const select = document.getElementById("service");
  select.value = serviceName;
  document.getElementById("order").scrollIntoView({ behavior: "smooth" });
  setTimeout(() => {
    document.getElementById("customer").focus();
  }, 450);
}

document.getElementById("orderForm").addEventListener("submit", function(e) {
  e.preventDefault();

  const name = document.getElementById("customer").value;
  const service = document.getElementById("service").value;
  const details = document.getElementById("details").value;
  const payment = document.getElementById("paymentMethod").value;
  const notes = document.getElementById("notes").value;

  const message = [
    "طلب جديد من AZOZ STORE 👑",
    "الاسم: " + name,
    "الخدمة: " + service,
    "التفاصيل: " + details,
    "الدفع: " + payment,
    "ملاحظات: " + (notes || "لا يوجد")
  ].join("\n");

  window.open(
    "https://wa.me/249992383210?text=" + encodeURIComponent(message),
    "_blank"
  );
});
</script>

</body>
</html>
