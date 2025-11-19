<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>APY — Galaxy Beats</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: radial-gradient(circle at center, #3a1c71, #1a2a6c, #000);
            color: white;
        }

        .hero {
            text-align: center;
            padding: 100px 20px;
            background: url('https://images.unsplash.com/photo-1444703686981-a3abbc4d4fe3') center/cover no-repeat;
            background-blend-mode: overlay;
            background-color: rgba(0,0,50,0.5);
        }

        .hero h1 {
            font-size: 4rem;
            letter-spacing: 5px;
            text-shadow: 0 0 15px cyan;
        }

        .hero p {
            font-size: 1.3rem;
            margin-top: 10px;
            opacity: 0.8;
        }

        .section {
            padding: 50px 20px;
            max-width: 900px;
            margin: auto;
        }

        h2 {
            text-transform: uppercase;
            margin-bottom: 20px;
            text-shadow: 0 0 10px violet;
        }

        .beat {
            background: rgba(255,255,255,0.05);
            padding: 15px 20px;
            border-radius: 12px;
            margin-bottom: 20px;
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255,255,255,0.1);
        }

        .beat h3 {
            margin: 0 0 10px;
            letter-spacing: 1px;
            color: #c7a4ff;
        }

        audio {
            width: 100%;
        }

        footer {
            text-align: center;
            padding: 20px;
            opacity: 0.7;
            font-size: 0.9rem;
        }

        a {
            color: #8fd2ff;
        }
    </style>
</head>

<body>

    <!-- SECTION HERO -->
    <div class="hero">
        <h1>APY</h1>
        <p>Galaxy Beats — Mélodies Noires, Vibes Spatiales</p>
    </div>

    <!-- SECTION BEATS -->
    <div class="section">
        <h2>Mes Beats</h2>

        <!-- 🔊 COPIE CE BLOC POUR AJOUTER UN NOUVEAU BEAT -->
        <div class="beat">
            <h3>Exemple — Space Dreams</h3>
            <audio controls src="URL_DE_TA_PROD.mp3"></audio>
        </div>
        <!-- 🔊 FIN DU BLOC À COPIER -->
    </div>

    <!-- SECTION À PROPOS -->
    <div class="section">
        <h2>À propos</h2>
        <p>
            Je suis APY.  
            Je fabrique des constellations sonores, des mélodies sombres et poétiques.  
            Chaque beat est un voyage — entre galaxies, nébuleuses et émotions profondes.
        </p>
    </div>

    <!-- CONTACT -->
    <div class="section">
        <h2>Contact</h2>
        <p>Instagram : <a href="https://instagram.com/" target="_blank">@toninsta</a></p>
        <p>Email : apy.prods@gmail.com</p>
    </div>

    <footer>
        © 2025 APY — Galaxy Universe
    </footer>

</body>
</html>
