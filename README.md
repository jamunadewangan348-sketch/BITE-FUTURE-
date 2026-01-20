<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BITE FUTURE | Shoes Brand</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }
    body {
      background: radial-gradient(circle at top, #0b1a1a, #000000 60%);
      color: #ffffff;
      overflow-x: hidden;
    }

    header {
      padding: 20px 50px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(0,0,0,0.6);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid rgba(0,255,204,0.2);
    }
    header h1 {
      color: #00ffcc;
      letter-spacing: 4px;
      text-shadow: 0 0 15px #00ffcc;
    }
    nav a {
      color: #fff;
      margin-left: 20px;
      text-decoration: none;
      font-weight: 500;
      position: relative;
    }
    nav a::after {
      content: '';
      position: absolute;
      width: 0;
      height: 2px;
      background: #00ffcc;
      left: 0;
      bottom: -5px;
      transition: 0.3s;
    }
    nav a:hover::after { width: 100%; }

    .hero {
      height: 90vh;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 50px;
      position: relative;
    }
    .hero::before {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(120deg, transparent, rgba(0,255,204,0.08), transparent);
      animation: scan 6s linear infinite;
    }
    @keyframes scan {
      0% { transform: translateX(-100%); }
      100% { transform: translateX(100%); }
    }

    .hero-text { max-width: 520px; z-index: 1; }
    .hero-text h2 {
      font-size: 52px;
      margin-bottom: 20px;
      line-height: 1.2;
    }
    .hero-text span {
      color: #00ffcc;
      text-shadow: 0 0 20px #00ffcc;
    }
    .hero-text p { color: #ccc; margin-bottom: 30px; }

    .btn {
      padding: 14px 34px;
      background: linear-gradient(135deg, #00ffcc, #00cca3);
      color: #000;
      border: none;
      font-weight: 700;
      cursor: pointer;
      border-radius: 30px;
      box-shadow: 0 0 25px rgba(0,255,204,0.6);
      transition: transform 0.3s, box-shadow 0.3s;
    }
    .btn:hover {
      transform: scale(1.08);
      box-shadow: 0 0 40px rgba(0,255,204,0.9);
    }

    .hero-img img {
      width: 430px;
      filter: drop-shadow(0 0 35px #00ffcc);
      animation: float 4s ease-in-out infinite;
      z-index: 1;
    }
    @keyframes float {
      0%,100% { transform: translateY(0); }
      50% { transform: translateY(-20px); }
    }

    section { padding: 90px 50px; }
    .section-title {
      text-align: center;
      font-size: 38px;
      margin-bottom: 50px;
      text-shadow: 0 0 15px rgba(0,255,204,0.4);
    }

    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 35px;
    }
    .card {
      background: linear-gradient(160deg, #111, #1a1a1a);
      padding: 25px;
      border-radius: 20px;
      text-align: center;
      border: 1px solid rgba(0,255,204,0.2);
      transition: transform 0.3s, box-shadow 0.3s;
    }
    .card:hover {
      transform: translateY(-12px);
      box-shadow: 0 0 35px rgba(0,255,204,0.4);
    }
    .card img { width: 100%; margin-bottom: 15px; }
    .card h3 { margin-bottom: 10px; }
    .card p { color: #aaa; margin-bottom: 15px; }

    footer {
      background: rgba(0,0,0,0.7);
      text-align: center;
      padding: 25px;
      color: #777;
      border-top: 1px solid rgba(0,255,204,0.2);
    }

    @media (max-width: 768px) {
      .hero { flex-direction: column; text-align: center; }
      .hero-img img { width: 300px; margin-top: 30px; }
    }
  </style>
</head>
<body>

  <header>
    <h1>BITE FUTURE</h1>
    <nav>
      <a href="#">Home</a>
      <a href="#products">Products</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <div class="hero">
    <div class="hero-text">
      <h2>Step Into The <span>Future</span></h2>
      <p>High-performance futuristic shoes designed for speed, comfort, and style.</p>
      <button class="btn">Shop Now</button>
    </div>
    <div class="hero-img">
      <img src="https://i.imgur.com/8QfQ5ZC.png" alt="Future Shoe" />
    </div>
  </div>

  <section id="products">
    <h2 class="section-title">Our Collection</h2>
    <div class="products">
      <div id="cart-panel" style="position:fixed;right:-320px;top:0;width:300px;height:100vh;background:#0b1a1a;border-left:1px solid rgba(0,255,204,0.3);padding:20px;transition:0.4s;z-index:999;">
        <h3 style="color:#00ffcc;margin-bottom:15px;">Your Cart 🛒</h3>
        <ul id="cart-items" style="list-style:none;color:#ccc;font-size:14px;"></ul>
        <p id="cart-total" style="margin-top:15px;font-weight:600;"></p>
        <button class="btn" style="width:100%;margin-top:20px;">Buy Now</button>
      </div>

      <div class="card">
        <img src="https://i.imgur.com/6IUbEME.png" />
        <h3>BITE X1</h3>
        <p>Ultra light | ₹2,999</p>
        <button class="btn" onclick="addToCart('BITE X1',2999)">Add to Cart</button>
      </div>
      <div class="card">
        <img src="https://i.imgur.com/6IUbEME.png" />
        <h3>BITE X1</h3>
        <p>Ultra light | ₹2,999</p>
        <button class="btn" onclick="addToCart('BITE X1',2999)">Add to Cart</button>
      </div>
      <div class="card">
        <img src="https://i.imgur.com/6IUbEME.png" />
        <h3>BITE X1</h3>
        <p>Ultra light | ₹2,999</p>
        <button class="btn" onclick="addToCart('BITE X1',2999)">Add to Cart</button>
      </div>
    </div>
  </section>

  <section id="about">
    <h2 class="section-title">About BITE FUTURE</h2>
    <p style="max-width:800px;margin:auto;text-align:center;color:#ccc;">BITE FUTURE is a next-generation footwear brand focused on innovation, futuristic design, and everyday performance. Built for the next generation.</p>
  </section>

  <section id="contact">
    <h2 class="section-title">Contact Us</h2>
    <p style="text-align:center;color:#ccc;">Email: support@bitefuture.com<br>Instagram: @bitefuture</p>
  </section>

  <footer>
    <p>© 2026 BITE FUTURE. All Rights Reserved.</p>
  </footer>

  <script>
    let cart = [];
    function addToCart(name, price) {
      cart.push({ name, price });
      document.getElementById('cart-panel').style.right = '0';
      renderCart();
    }
    function renderCart() {
      const list = document.getElementById('cart-items');
      list.innerHTML = '';
      let total = 0;
      cart.forEach(item => {
        total += item.price;
        const li = document.createElement('li');
        li.textContent = item.name + ' - ₹' + item.price;
        list.appendChild(li);
      });
      document.getElementById('cart-total').textContent = 'Total: ₹' + total;
    }
  </script>
</body>
</html>

