<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Komal Kumar | Personal Space</title>
  <style>
    :root {
      --bg: #0f172a;
      --surface: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 2rem 1.5rem;
      max-width: 760px;
      margin: 0 auto;
    }
    header { margin: 3rem 0 2.5rem; }
    h1 { font-size: 2.5rem; font-weight: 700; letter-spacing: -0.02em; }
    .tagline { color: var(--accent); font-size: 1.15rem; margin-top: 0.4rem; }
    .bio { color: var(--muted); margin-top: 1rem; font-size: 1.05rem; }
    
    section { margin-top: 3rem; }
    h2 {
      font-size: 1.25rem;
      border-bottom: 1px solid var(--surface);
      padding-bottom: 0.5rem;
      margin-bottom: 1.25rem;
      color: var(--text);
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1rem;
    }
    .card {
      background: var(--surface);
      padding: 1.25rem;
      border-radius: 10px;
      transition: transform 0.2s ease;
    }
    .card:hover { transform: translateY(-3px); }
    .card h3 { font-size: 1.1rem; margin-bottom: 0.4rem; }
    .card p { color: var(--muted); font-size: 0.95rem; }
    
    .links { display: flex; gap: 1.25rem; flex-wrap: wrap; }
    a {
      color: var(--accent);
      text-decoration: none;
      font-weight: 500;
    }
    a:hover { text-decoration: underline; }
    footer {
      margin-top: 4rem;
      padding-top: 1.5rem;
      border-top: 1px solid var(--surface);
      color: var(--muted);
      font-size: 0.875rem;
    }
  </style>
</head>
<body>

  <header>
    <h1>Komal Kumar</h1>
    <p class="tagline">Exploring Artificial Intelligence, Code & Ideas</p>
    <p class="bio">
      Welcome to my personal corner of the internet. I build intelligent systems, 
      experiment with machine learning, and share what I learn along the way.
    </p>
  </header>

  <section>
    <h2>Featured Projects</h2>
    <div class="grid">
      <div class="card">
        <h3>Project One</h3>
        <p>A brief description of an AI model, tool, or app you built and the problem it solves.</p>
      </div>
      <div class="card">
        <h3>Project Two</h3>
        <p>Another highlight—include links to your GitHub repos or live demos.</p>
      </div>
    </div>
  </section>

  <section>
    <h2>Connect</h2>
    <div class="links">
      <a href="https://github.com" target="_blank">GitHub</a>
      <a href="https://linkedin.com" target="_blank">LinkedIn</a>
      <a href="mailto:you@example.com">Email</a>
    </div>
  </section>

  <footer>
    <p>© 2026 Komal Kumar. Hosted on GitHub Pages.</p>
  </footer>

</body>
</html>
