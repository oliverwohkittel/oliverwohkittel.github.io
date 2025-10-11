<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3D Portfolio – Dein Name</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background-color: #111;
      color: #eee;
      line-height: 1.6;
      text-align: center;
    }
    header {
      padding: 2rem;
      background: #1a1a1a;
    }
    h1 { font-weight: 600; margin-bottom: 0.5rem; }
    h2 { margin-top: 3rem; }
    video {
      width: 90%;
      max-width: 800px;
      border-radius: 10px;
      margin-top: 1rem;
      box-shadow: 0 0 20px rgba(0,0,0,0.5);
    }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1rem;
      padding: 2rem;
    }
    .gallery img {
      width: 100%;
      border-radius: 10px;
      transition: transform 0.3s;
    }
    .gallery img:hover {
      transform: scale(1.05);
    }
    footer {
      background: #1a1a1a;
      padding: 2rem;
      margin-top: 3rem;
    }
    a {
      color: #ffcc66;
      text-decoration: none;
      font-weight: 600;
    }
    a:hover { text-decoration: underline; }
  </style>
</head>
<body>
  <header>
    <h1>Dein Name</h1>
    <p>3D Artist | Animator | Motion Designer</p>
  </header>

  <section id="reel">
    <h2>Demo Reel</h2>
    <!-- Du kannst entweder ein eingebettetes YouTube-Video oder eine lokale Datei nutzen -->
    <iframe width="800" height="450"
      src="https://www.youtube.com/embed/DEIN_VIDEO_ID"
      title="Demo Reel"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </section>

  <section id="works">
    <h2>Arbeiten</h2>
    <div class="gallery">
      <img src="images/work1.jpg" alt="3D Render 1">
      <img src="images/work2.jpg" alt="3D Render 2">
      <img src="images/work3.jpg" alt="3D Render 3">
    </div>
  </section>

  <footer>
    <h2>Kontakt</h2>
    <p>E-Mail: <a href="mailto:deinemail@example.com">deinemail@example.com</a></p>
    <p><a href="https://www.artstation.com/deinprofil" target="_blank">ArtStation</a> |
       <a href="https://www.linkedin.com/in/deinprofil" target="_blank">LinkedIn</a> |
       <a href="https://www.instagram.com/deinprofil" target="_blank">Instagram</a></p>
  </footer>
</body>
</html>
