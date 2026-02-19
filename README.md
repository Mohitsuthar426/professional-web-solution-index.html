# professional-web-solution-index.html
Modern, mobile-first online shop website built with HTML, CSS, and JavaScript. Features a clean professional UI, privacy-focused flow, secure messaging-style interaction, and QR-based payments. Optimized for fast performance and easy deployment on GitHub Pages or Netlify.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Professional Web Solutions</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
*{box-sizing:border-box}
body{
  margin:0;
  font-family:'Segoe UI',sans-serif;
  background:#0b0f14;
  color:#eaeaea;
}

/* HEADER */
header{
  padding:60px 20px;
  text-align:center;
  background:radial-gradient(circle at top,#16222a,#0b0f14);
}
header h1{
  margin:0;
  font-size:32px;
  letter-spacing:1px;
}
header p{
  opacity:0.8;
  margin-top:10px;
}

/* SECTIONS */
section{
  padding:30px 20px;
  max-width:1000px;
  margin:auto;
}

/* CARD */
.card{
  background:#111722;
  border:1px solid #1f2937;
  border-radius:14px;
  padding:25px;
  margin-bottom:25px;
}
.card h3{
  margin-top:0;
}
.price{
  font-size:26px;
  color:#00ffd5;
  font-weight:600;
}

/* LIST */
ul{
  padding-left:18px;
}
li{
  margin:8px 0;
  opacity:0.9;
}

/* BUTTON */
.btn{
  display:inline-block;
  margin-top:15px;
  padding:12px 22px;
  background:#00ffd5;
  color:#000;
  text-decoration:none;
  border-radius:10px;
  font-weight:600;
}
.btn:hover{
  background:#00c9aa;
}

/* CEO */
.ceo{
  text-align:center;
  margin-top:40px;
  opacity:0.85;
}

/* FOOTER */
footer{
  text-align:center;
  padding:15px;
  font-size:14px;
  border-top:1px solid #1f2937;
  opacity:0.7;
}
</style>
</head>

<body>

<header>
  <h1>Professional Web & Digital Solutions</h1>
  <p>Secure • Modern • Client-Ready Websites</p>
</header>

<section>

  <div class="card">
    <h3>Starter Website</h3>
    <p class="price">₹1,999</p>
    <ul>
      <li>1–3 Pages</li>
      <li>Mobile Friendly Design</li>
      <li>WhatsApp Integration</li>
      <li>Fast Delivery</li>
    </ul>
    <a class="btn" href="https://wa.me/918469885630?text=I%20want%20Starter%20Website">
      Contact on WhatsApp
    </a>
  </div>

  <div class="card">
    <h3>Business Website</h3>
    <p class="price">₹4,999</p>
    <ul>
      <li>5–8 Pages</li>
      <li>Advanced UI Design</li>
      <li>Contact & Inquiry Form</li>
      <li>Premium Look</li>
    </ul>
    <a class="btn" href="https://wa.me/918469885630?text=I%20want%20Business%20Website">
      Contact on WhatsApp
    </a>
  </div>

  <div class="card">
    <h3>Advanced / Custom Website</h3>
    <p class="price">₹9,999+</p>
    <ul>
      <li>Login System</li>
      <li>Online Shop / Services</li>
      <li>Custom Features</li>
      <li>Full Support</li>
    </ul>
    <a class="btn" href="https://wa.me/918469885630?text=I%20need%20Advanced%20Website">
      Discuss Project
    </a>
  </div>

  <div class="ceo">
    <p><strong>CEO:</strong> Mohit Suthar</p>
    <p>Founder & Lead Developer</p>
  </div>

</section>

<footer>
  © 2026 Professional Web Solutions | Secure Client Service
</footer>

</body>
</html>
