<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SISTEN CRIS | Streaming</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', sans-serif;
        }

        body {
            background: linear-gradient(135deg, #020617, #0f172a);
            color: white;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 30px;
            background: #020617;
            box-shadow: 0 0 10px black;
            position: sticky;
            top: 0;
        }

        header h1 {
            color: #38bdf8;
        }

        nav a {
            color: white;
            margin-left: 20px;
            text-decoration: none;
            transition: 0.3s;
        }

        nav a:hover {
            color: #38bdf8;
        }

        .hero {
            padding: 60px 20px;
            text-align: center;
        }

        .hero h2 {
            font-size: 40px;
            margin-bottom: 10px;
        }

        .hero p {
            color: #94a3b8;
        }

        .contenedor {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            padding: 30px;
        }

        .card {
            background: #1e293b;
            border-radius: 12px;
            padding: 15px;
            text-align: center;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.5);
        }

        .card img {
            width: 100%;
            height: 100px;
            object-fit: contain;
            background: white;
            border-radius: 8px;
        }

        .card h3 {
            margin: 10px 0;
        }

        .card a {
            display: inline-block;
            margin-top: 8px;
            padding: 8px 12px;
            background: #38bdf8;
            color: black;
            border-radius: 6px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        .card a:hover {
            background: #0ea5e9;
        }

        footer {
            text-align: center;
            padding: 15px;
            background: #020617;
            margin-top: 20px;
            color: #94a3b8;
        }
    </style>
</head>

<body>

<header>
    <h1>SISTEN CRIS</h1>
    <nav>
        <a href="#">Inicio</a>
        <a href="#">Plataformas</a>
        <a href="#">Contacto</a>
    </nav>
</header>

<section class="hero">
    <h2>Plataformas de Streaming</h2>
    <p>Explora las mejores plataformas de entretenimiento digital</p>
</section>

<section class="contenedor">

    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Netflix_2015_logo.svg">
        <h3>Netflix</h3>
        <a href="https://www.netflix.com" target="_blank">Visitar</a>
    </div>

    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/f/f1/Prime_Video.png">
        <h3>Prime Video</h3>
        <a href="https://www.primevideo.com" target="_blank">Visitar</a>
    </div>

    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/3/3e/Disney%2B_logo.svg">
        <h3>Disney+</h3>
        <a href="https://www.disneyplus.com" target="_blank">Visitar</a>
    </div>

    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/1/17/HBO_Max_Logo.svg">
        <h3>HBO Max</h3>
        <a href="https://www.hbomax.com" target="_blank">Visitar</a>
    </div>

    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/e/e4/Spotify_logo_with_text.svg">
        <h3>Spotify</h3>
        <a href="https://www.spotify.com" target="_blank">Visitar</a>
    </div>

    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/b/b8/YouTube_Logo_2017.svg">
        <h3>YouTube</h3>
        <a href="https://www.youtube.com" target="_blank">Visitar</a>
    </div>

    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/2/28/Apple_TV_Plus_Logo.svg">
        <h3>Apple TV+</h3>
        <a href="https://tv.apple.com" target="_blank">Visitar</a>
    </div>

    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Crunchyroll_Logo.png">
        <h3>Crunchyroll</h3>
        <a href="https://www.crunchyroll.com" target="_blank">Visitar</a>
    </div>

</section>

<footer>
    <p>© 2026 SISTEN CRIS | Página Profesional</p>
</footer>

</body>
</html>
