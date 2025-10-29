mon_nouveau_site/
│
├─ index.html
├─ style.cssimg {
    border-radius: 10px;  /* coins arrondis */
    margin: 10px;
    box-shadow: 2px 2px 10px rgba(0,0,0,0.3); /* petite ombre */
}

└─ script.js  (optionnel, pour animations ou interactions)
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mon Nouveau Site</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Bienvenue sur mon nouveau site 😎</h1>
    </header>

    <main>
        <section id="apropos">
            <h2>À propos de moi</h2>
            <p>Je suis Nizar et je kiffe créer des sites web.</p>
        </section>

        <section id="portfolio">
            <h2>Mes projets</h2>
            <p>Ici, je mettrai mes projets cools.</p>
        </section>

        <section id="contact">
            <h2>Contact</h2>
            <p>Envoyez-moi un email : nizar@email.com</p>
        </section>
    </main>

    <footer>
        <p>© 2025 Nizar</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
