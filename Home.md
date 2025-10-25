<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Team Solidarity | Solidaire. Compétitive. Déterminée.</title>
  <style>
    /* --- RESET --- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Poppins', sans-serif;
      background-color: #0a0a0a;
      color: #fff;
    }

    /* --- NAVBAR --- */
    header {
      position: fixed;
      top: 0;
      width: 100%;
      background: rgba(0,0,0,0.8);
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15px 50px;
      z-index: 1000;
      backdrop-filter: blur(10px);
    }

    header img {
      width: 70px;
    }

    nav ul {
      display: flex;
      list-style: none;
      gap: 30px;
    }

    nav ul li a {
      color: #fff;
      text-decoration: none;
      font-weight: 600;
      transition: color 0.3s;
    }

    nav ul li a:hover {
      color: #ff8af2;
    }

    /* --- HERO --- */
    .hero {
      height: 100vh;
      background: linear-gradient(180deg, #ffbdf7 0%, #1a1a1a 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
    }

    .hero img {
      width: 150px;
      margin-bottom: 20px;
    }

    .hero h1 {
      font-size: 4em;
      color: #000;
      letter-spacing: 2px;
    }

    .hero p {
      font-size: 1.2em;
      color: #222;
      margin-top: 10px;
    }

    .hero a {
      margin-top: 30px;
      display: inline-block;
      background: #ff66c4;
      color: #fff;
      padding: 15px 30px;
      border-radius: 30px;
      text-decoration: none;
      font-weight: bold;
      transition: background 0.3s;
    }

    .hero a:hover {
      background: #ff89d7;
    }

    /* --- SECTIONS --- */
    section {
      padding: 100px 20px;
      max-width: 1200px;
      margin: auto;
      text-align: center;
    }

    section h2 {
      font-size: 2.5em;
      color: #ff89d7;
      margin-bottom: 20px;
    }

    section p {
      color: #ccc;
      font-size: 1.1em;
      margin-bottom: 40px;
    }

    /* --- ROSTER --- */
    .roster {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 40px;
    }

    .member {
      background: #1a1a1a;
      border-radius: 15px;
      padding: 20px;
      width: 250px;
      transition: transform 0.3s;
    }

    .member:hover {
      transform: scale(1.05);
    }

    .member img {
      width: 100%;
      border-radius: 10px;
      margin-bottom: 15px;
    }

    .member h3 {
      color: #fff;
      margin-bottom: 5px;
    }

    .member p {
      color: #aaa;
      font-size: 0.9em;
    }

    /* --- CONTACT --- */
    .socials a {
      display: inline-block;
      margin: 10px;
      color: #fff;
      background: #ff66c4;
      padding: 10px 20px;
      border-radius: 20px;
      text-decoration: none;
      font-weight: bold;
      transition: background 0.3s;
    }

    .socials a:hover {
      background: #ff89d7;
    }

    /* --- FOOTER --- */
    footer {
      background: #111;
      color: #777;
      text-align: center;
      padding: 20px;
      font-size: 0.9em;
      margin-top: 50px;
    }

    /* --- SPACING FIX FOR HEADER --- */
    .spacer {
      height: 80px;
    }
  </style>
</head>

<body>
  <!-- HEADER -->
  <header>
    <img src="https://image.noelshack.com/fichiers/2025/43/6/1761427971-4.png">
    <nav>
      <ul>
        <li><a href="#about">À propos</a></li>
        <li><a href="#roster">Roster</a></li>
        <li><a href="#recruit">Recrutement</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <div class="spacer"></div>

  <!-- HERO -->
  <section class="hero">
    <img src="https://image.noelshack.com/fichiers/2025/43/6/1761427971-4.png">
    <h1>Team Solidarity</h1>
    <p>Solidaire. Compétitive. Déterminée.</p>
    <a href="#recruit">Rejoindre la team</a>
  </section>

  <!-- ABOUT -->
  <section id="about">
    <h2>À propos</h2>
    <p>
      Team Solidarity est une équipe compétitive Fortnite, fondée sur la solidarité et la passion du jeu.  
      Notre objectif : progresser ensemble, représenter fièrement nos valeurs et performer en compétition.
    </p>
  </section>

  <!-- ROSTER -->
  <section id="roster">
    <h2>Roster</h2>
    <div class="roster">
      <div class="member">
        <img src="https://s2.qwant.com/thumbr/474x593/e/4/28f7f0a1811037aedf39d62c9492b6b305edd1aa65c018fba255494ec7874b/OIP.wOOmuygAb_OHmIkEj1iGUAHaJR.jpg?u=https%3A%2F%2Ftse.mm.bing.net%2Fth%2Fid%2FOIP.wOOmuygAb_OHmIkEj1iGUAHaJR%3Fpid%3DApi&q=0&b=1&p=0&a=0">
        <h3>@Yarkx-YT</h3>
        <p>Fondateur/Youtubeur</p>
    </div>
  </section>

  <!-- RECRUTEMENT -->
  <section id="recruit">
    <h2>Recrutement</h2>
    <p>
      Tu veux rejoindre une équipe solide, motivée et ambitieuse ?  
      Rejoins Team Solidarity et montre ce que tu vaux 💪
    </p>
    <a href="https://docs.google.com/forms/d/e/1FAIpQLSePk6Dsmvpn62IrLvDTBK3VyiUL8GI5j3BWb6dq_IxsOWemWA/viewform?usp=header" class="socials">Formulaire de recrutement</a>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <h2>Nous rejoindre</h2>
    <p>Retrouve-nous sur nos réseaux !</p>
    <div class="socials">
      <a href="https://discord.gg/PHfw4bnrRq" target="_blank">Discord</a>
      <a href="https://www.youtube.com/@Solidarityofficiel" target="_blank">YouTube</a>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    © 2025 Team Solidarity — Tous droits réservés 🌙
  </footer>
</body>
</html>