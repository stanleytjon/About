- hello-world
- This repository is for practicing the GitHub Flow
- I'm Stanley Tjon
- Unreal Engine 5 game developer
- Living in the age of AI just like you! 
- AI or SI? How come people are afraid of it?
- Do you like AI or SI?
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hello World | Stanley Tjon</title>
  <style>
    :root {
      --bg: #0d1117;
      --card: #161b22;
      --border: #30363d;
      --text: #c9d1d9;
      --heading: #ffffff;
      --accent: #58a6ff;
      --ue-accent: #a371f7;
    }

    body {
      margin: 0;
      padding: 2rem 1rem;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      display: flex;
      justify-content: center;
    }

    .container {
      max-width: 720px;
      width: 100%;
    }

    header {
      background-color: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 2rem;
      margin-bottom: 1.5rem;
    }

    .repo-tag {
      display: inline-block;
      font-family: monospace;
      font-size: 0.9rem;
      color: var(--accent);
      background: rgba(88, 166, 255, 0.1);
      border: 1px solid rgba(88, 166, 255, 0.3);
      padding: 0.25rem 0.65rem;
      border-radius: 20px;
      margin-bottom: 0.75rem;
    }

    h1 {
      color: var(--heading);
      margin: 0.25rem 0;
      font-size: 2rem;
    }

    .subtitle {
      color: #8b949e;
      margin-top: 0;
      font-size: 1rem;
    }

    .badge {
      display: inline-block;
      margin-top: 0.5rem;
      padding: 0.3rem 0.75rem;
      font-size: 0.85rem;
      font-weight: 600;
      color: #fff;
      background: linear-gradient(135deg, #238636, #1f6feb);
      border-radius: 6px;
    }

    .card {
      background-color: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1.75rem 2rem;
      margin-bottom: 1.5rem;
    }

    h2 {
      color: var(--heading);
      font-size: 1.3rem;
      margin-top: 0;
      border-bottom: 1px solid var(--border);
      padding-bottom: 0.5rem;
    }

    .poll-box {
      margin-top: 1.25rem;
      padding-top: 1rem;
      border-top: 1px dashed var(--border);
    }

    .btn-group {
      display: flex;
      gap: 0.75rem;
      margin-top: 0.75rem;
      flex-wrap: wrap;
    }

    button {
      background-color: #21262d;
      color: var(--heading);
      border: 1px solid var(--border);
      padding: 0.5rem 1.1rem;
      border-radius: 6px;
      cursor: pointer;
      font-size: 0.95rem;
      transition: all 0.2s ease;
    }

    button:hover {
      border-color: var(--accent);
      background-color: #30363d;
    }

    #poll-response {
      margin-top: 0.85rem;
      font-weight: 500;
      color: var(--ue-accent);
    }
  </style>
</head>
<body>

  <main class="container">
    <!-- Repository & Profile Header -->
    <header>
      <span class="repo-tag">📁 hello-world</span>
      <h1>I'm Stanley Tjon</h1>
      <p class="subtitle">This repository is for practicing the GitHub Flow.</p>
      <span class="badge">🎮 Unreal Engine 5 Game Developer</span>
    </header>

    <!-- Thoughts on AI & SI -->
    <section class="card">
      <h2>Living in the Age of AI Just Like You!</h2>
      <p>
        <strong>AI or SI? How come people are afraid of it?</strong>
      </p>
      <p>
        Whether we call it Artificial Intelligence (AI) or Synthetic Intelligence (SI), rapid change naturally sparks uncertainty—especially around creativity, workflows, and the future of work. For developers and creators, though, it is also becoming a powerful co-pilot for building worlds faster.
      </p>

      <!-- Interactive Question -->
      <div class="poll-box">
        <p><strong>Do you like AI or SI?</strong></p>
        <div class="btn-group">
          <button onclick="vote('AI (Artificial Intelligence)')">🤖 Team AI</button>
          <button onclick="vote('SI (Synthetic Intelligence)')">🧬 Team SI</button>
          <button onclick="vote('Both — excited for the future!')">🚀 Both</button>
        </div>
        <p id="poll-response"></p>
      </div>
    </section>
  </main>

  <script>
    function vote(choice) {
      document.getElementById('poll-response').textContent =
        `You chose: ${choice} — Welcome to the conversation!`;
    }
  </script>

</body>
</html>
