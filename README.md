# Auto taksi M&M Majdanpek
<!DOCTYPE html>
<html lang="sr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Auto taksi M&M — Brzo i sigurno do cilja</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: 'Segoe UI', Arial, sans-serif; color: #222; line-height: 1.6; }
  a { text-decoration: none; color: inherit; }

  header {
    position: fixed; top: 0; width: 100%; z-index: 100;
    background: rgba(15,15,15,0.95); color: #fff;
    display: flex; justify-content: space-between; align-items: center;
    padding: 15px 40px; transition: background .3s;
  }
  .logo { font-size: 22px; font-weight: bold; color: #ffc107; letter-spacing: .5px; }
  nav a { margin-left: 25px; font-size: 15px; transition: color .2s; }
  nav a:hover { color: #ffc107; }
  .menu-toggle { display: none; font-size: 26px; cursor: pointer; }

  .hero {
    height: 100vh; min-height: 600px;
    background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.7)),
      url('https://images.unsplash.com/photo-1494976388531-d1058494cdd8?w=1600') center/cover;
    display: flex; flex-direction: column; justify-content: center; align-items: center;
    text-align: center; color: #fff; padding: 0 20px;
  }
  .hero h1 { font-size: 48px; margin-bottom: 15px; }
  .hero p { font-size: 20px; margin-bottom: 30px; max-width: 600px; }
  .btn {
    display: inline-block; background: #ffc107; color: #111;
    padding: 14px 32px; border-radius: 50px; font-weight: bold;
    font-size: 17px; transition: transform .2s, background .2s; border: none; cursor: pointer;
  }
  .btn:hover { transform: scale(1.05); background: #ffca2c; }

  section { padding: 80px 40px; max-width: 1200px; margin: auto; }
  h2 { text-align: center; font-size: 34px; margin-bottom: 50px; }
  h2::after {
    content: ''; display: block; width: 70px; height: 4px;
    background: #ffc107; margin: 12px auto 0; border-radius: 2px;
  }

  .services { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px,1fr)); gap: 30px; }
  .card {
    background: #f8f8f8; padding: 35px 25px; border-radius: 16px;
    text-align: center; transition: transform .2s, box-shadow .2s;
  }
  .card:hover { transform: translateY(-8px); box-shadow: 0 10px 30px rgba(0,0,0,0.1); }
  .card .icon { font-size: 42px; margin-bottom: 15px; }
  .card h3 { margin-bottom: 10px; }

  .pricing { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px,1fr)); gap: 25px; }
  .price-card {
    border: 2px solid #eee; border-radius: 16px; padding: 30px; text-align: center;
    transition: border-color .2s;
  }
  .price-card:hover { border-color: #ffc107; }
  .price-card .amount { font-size: 34px; font-weight: bold; color: #ffc107; margin: 15px 0; }

  .contact-wrap { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; }
  form { display: flex; flex-direction: column; gap: 15px; }
  input, textarea {
    padding: 14px; border: 1px solid #ddd; border-radius: 10px;
    font-size: 15px; font-family: inherit;
  }
  input:focus, textarea:focus { outline: 2px solid #ffc107; border-color: transparent; }
  .contact-info p { margin-bottom: 12px; font-size: 17px; }
  .contact-info .label { font-weight: bold; }

  footer {
    background: #111; color: #aaa; text-align: center;
    padding: 30px 20px; font-size: 14px;
  }
  footer a { color: #ffc107; }

  @media (max-width: 768px) {
    header { padding: 15px 20px; }
    nav { display: none; flex-direction: column; position: absolute; top: 100%; left: 0;
          width: 100%; background: rgba(15,15,15,0.98); padding: 20px; }
    nav.open { display: flex; }
    nav a { margin: 10px 0; }
    .menu-toggle { display: block; }
    .hero h1 { font-size: 32px; }
    section { padding: 60px 20px; }
    .contact-wrap { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<header>
  <div class="logo">🚕 Auto taksi M&M</div>
  <span class="menu-toggle" onclick="document.querySelector('nav').classList.toggle('open')">☰</span>
  <nav>
    <a href="#usluge">Usluge</a>
    <a href="#cenovnik">Cenovnik</a>
    <a href="#kontakt">Kontakt</a>
  </nav>
</header>

<section class="hero">
  <h1>Auto taksi M&M</h1>
  <p>Brzo, sigurno i pouzdano do vašeg cilja — dostupni 24 sata, 7 dana u nedelji.</p>
  <a href="#kontakt" class="btn">📞 Pozovi taksi</a>
</section>

<section id="usluge">
  <h2>Naše usluge</h2>
  <div class="services">
    <div class="card">
      <div class="icon">🕐</div>
      <h3>24/7 Dostupnost</h3>
      <p>Tu smo za vas u svako doba dana i noći, svakog dana u nedelji.</p>
    </div>
    <div class="card">
      <div class="icon">✈️</div>
      <h3>Transfer do aerodroma</h3>
      <p>Bezbedan i tačan prevoz do aerodroma uz unapred dogovorenu cenu.</p>
    </div>
    <div class="card">
      <div class="icon">👨‍👩‍👧</div>
      <h3>Porodični prevoz</h3>
      <p>Prostrana vozila prilagođena porodicama i putovanjima sa decom.</p>
    </div>
    <div class="card">
      <div class="icon">💳</div>
      <h3>Plaćanje karticom</h3>
      <p>Plaćajte gotovinom ili karticom — bez dodatnih troškova.</p>
    </div>
  </div>
</section>

<section id="cenovnik">
  <h2>Cenovnik</h2>
  <div class="pricing">
    <div class="price-card">
      <h3>Kratke relacije</h3>
      <div class="amount">300 RSD</div>
      <p>Polazak (start) + 50 RSD/km</p>
    </div>
    <div class="price-card">
      <h3>Aerodrom</h3>
      <div class="amount">1500 RSD</div>
      <p>Fiksna cena do aerodroma</p>
    </div>
    <div class="price-card">
      <h3>Međugradski</h3>
      <div class="amount">od 40 RSD/km</div>
      <p>Povoljne cene za duža putovanja</p>
    </div>
    <div class="price-card">
      <h3>Noćni prevoz</h3>
      <div class="amount">+20%</div>
      <p>Dodatak na cenu od 22h do 06h</p>
    </div>
  </div>
</section>

<section id="kontakt">
  <h2>Kontakt</h2>
  <div class="contact-wrap">
    <div class="contact-info">
      <p><span class="label">📞 Telefon:</span> 011 123 4567</p>
      <p><span class="label">📱 Mobilni:</span> 064 123 4567</p>
      <p><span class="label">📧 Email:</span> info@autotaximm.rs</p>
      <p><span class="label">📍 Adresa:</span> Bulevar Kralja Aleksandra 100, Beograd</p>
      <p><span class="label">🕐 Radno vreme:</span> 24 sata, 7 dana u nedelji</p>
    </div>
    <form onsubmit="event.preventDefault(); alert('Hvala! Auto taksi M&M će vas kontaktirati uskoro.'); this.reset();">
      <input type="text" placeholder="Vaše ime" required>
      <input type="tel" placeholder="Broj telefona" required>
      <input type="text" placeholder="Polazna adresa">
      <input type="text" placeholder="Odredište">
      <textarea rows="4" placeholder="Dodatne informacije (opciono)"></textarea>
      <button type="submit" class="btn">Pošalji zahtev</button>
    </form>
  </div>
</section>

<footer>
  © 2026 Auto taksi M&M. Sva prava zadržana. | <a href="#top">Na vrh ↑</a>
</footer>

</body>
</html>
