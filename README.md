<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>ProPlumb 24/7 | Emergency Plumbing Services</title>
  <meta name="description" content="Fast, reliable plumbing in [Your City]. 24/7 emergency service. Call now!">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    * { margin:0; padding:0; box-sizing:border-box; }
    body { font-family: 'Poppins', sans-serif; line-height:1.6; color:#333; background:#f8f9fa; }
    a { text-decoration:none; color:#007bff; }
    .container { max-width:1200px; margin:auto; padding:0 20px; }

    /* Header */
    header { background:#0d3b66; color:white; padding:1rem 0; position:fixed; width:100%; z-index:100; box-shadow:0 2px 10px rgba(0,0,0,0.1); }
    .header-inner { display:flex; justify-content:space-between; align-items:center; }
    .logo { font-size:1.8rem; font-weight:700; }
    .logo span { color:#f4d35e; }
    nav a { color:white; margin-left:1.5rem; font-weight:600; }
    nav a:hover { color:#f4d35e; }

    /* Hero */
    .hero { background:linear-gradient(rgba(13,59,102,0.8), rgba(13,59,102,0.8)), url('https://images.unsplash.com/photo-1581092160562-40aa08e78837?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80'); background-size:cover; background-position:center; color:white; text-align:center; padding:120px 20px 80px; }
    .hero h1 { font-size:3rem; margin-bottom:1rem; }
    .hero p { font-size:1.2rem; max-width:700px; margin:0 auto 2rem; }
    .btn { display:inline-block; background:#f4d35e; color:#0d3b66; padding:12px 30px; border-radius:50px; font-weight:600; transition:0.3s; }
    .btn:hover { background:#ee9b00; transform:scale(1.05); }

    /* Services */
    .services { padding:80px 0; background:white; }
    .section-title { text-align:center; margin-bottom:3rem; font-size:2.2rem; color:#0d3b66; }
    .grid { display:grid; grid-template-columns:repeat(auto-fit, minmax(250px,1fr)); gap:2rem; }
    .card { background:#f8f9fa; padding:2rem; border-radius:10px; text-align:center; box-shadow:0 5px 15px rgba(0,0,0,0.05); transition:0.3s; }
    .card:hover { transform:translateY(-10px); box-shadow:0 15px 30px rgba(0,0,0,0.1); }
    .card i { font-size:3rem; color:#f4d35e; margin-bottom:1rem; }
    .card h3 { margin:1rem 0; color:#0d3b66; }

    /* About */
    .about { padding:80px 0; background:#f1f3f5; }
    .about .grid { grid-template-columns:1fr 1fr; gap:3rem; align-items:center; }
    .about img { width:100%; border-radius:10px; }
    .about-text h2 { font-size:2.2rem; margin-bottom:1rem; color:#0d3b66; }

    /* Testimonials */
    .testimonials { padding:80px 0; background:white; }
    .testimonial { background:#f8f9fa; padding:2rem; border-radius:10px; margin-bottom:1.5rem; font-style:italic; }
    .testimonial p { margin-bottom:1rem; }
    .author { font-weight:600; color:#0d3b66; }

    /* Contact */
    .contact { padding:80px 0; background:#0d3b66; color:white; text-align:center; }
    .contact h2 { margin-bottom:1.5rem; }
    .contact p { margin:1rem 0; font-size:1.1rem; }
    .contact .btn { background:#f4d35e; color:#0d3b66; }

    /* Footer */
    footer { background:#0a2a4d; color:#ccc; text-align:center; padding:2rem 0; font-size:0.9rem; }

    @media (max-width:768px) {
      .hero h1 { font-size:2.2rem; }
      .about .grid { grid-template-columns:1fr; }
      nav { display:none; }
    }
  </style>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"/>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="container header-inner">
      <div class="logo">Pro<span>Plumb</span></div>
      <nav>
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero">
    <div class="container">
      <h1>24/7 Emergency Plumbing</h1>
      <p>Fast, licensed plumbers in [Your City]. Leaks, clogs, installs — we fix it all.</p>
      <a href="tel:+15551234567" class="btn">Call Now: (555) 123-4567</a>
    </div>
  </section>

  <!-- Services -->
  <section class="services" id="services">
    <div class="container">
      <h2 class="section-title">Our Services</h2>
      <div class="grid">
        <div class="card">
          <i class="fas fa-toilet"></i>
          <h3>Drain Cleaning</h3>
          <p>Clear clogs fast with hydro-jetting.</p>
        </div>
        <div class="card">
          <i class="fas fa-faucet"></i>
          <h3>Leak Repair</h3>
          <p>Pipes, faucets, water heaters — fixed same day.</p>
        </div>
        <div class="card">
          <i class="fas fa-tools"></i>
          <h3>Installations</h3>
          <p>New sinks, toilets, water lines.</p>
        </div>
        <div class="card">
          <i class="fas fa-clock"></i>
          <h3>24/7 Emergency</h3>
          <p>We’re here when you need us most.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- About -->
  <section class="about" id="about">
    <div class="container grid">
      <div>
        <img src="https://images.unsplash.com/photo-1621905252472-7b8c2b8b8c2b?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Plumber at work">
      </div>
      <div class="about-text">
        <h2>Licensed & Trusted Since 2018</h2>
        <p>We’re a family-owned plumbing company serving [Your City] with <strong>100% satisfaction guarantee</strong>.</p>
        <p>Licensed • Insured • Background-checked techs</p>
        <ul style="margin:1rem 0; padding-left:1.5rem;">
          <li>✓ Same-day service</li>
          <li>✓ Upfront pricing</li>
          <li>✓ 1-year warranty on repairs</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Testimonials -->
  <section class="testimonials">
    <div class="container">
      <h2 class="section-title">What Clients Say</h2>
      <div class="testimonial">
        <p>"Saved us during a flood at 2 AM. Professional and fast!"</p>
        <div class="author">— Sarah M., Downtown</div>
      </div>
      <div class="testimonial">
        <p>"Replaced our water heater in under 2 hours. Great price!"</p>
        <div class="author">— John D., Westside</div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section class="contact" id="contact">
    <div class="container">
      <h2>Need Help Now?</h2>
      <p><strong>Call:</strong> <a href="tel:+15551234567" style="color:#f4d35e;">(555) 123-4567</a></p>
      <p><strong>Email:</strong> info@proplumb247.com</p>
      <p>We serve [Your City] & surrounding areas</p>
      <a href="mailto:info@proplumb247.com" class="btn">Send Email</a>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <div class="container">
      <p>&copy; 2025 ProPlumb 24/7. All rights reserved. | <a href="#" style="color:#f4d35e;">Privacy Policy</a></p>
    </div>
  </footer>

</body>
</html>

