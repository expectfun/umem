```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Local Image Generation on a MacBook — Unified Memory</title>
  <meta name="description" content="Installment 004 of Unified Memory: a local draft on running open image-generation models on a 48 GB MacBook, and what the local stack can and cannot do.">
  <style>
    :root {
      --bg: #f6f3ec;
      --surface: #fffdf8;
      --ink: #24201a;
      --ink-soft: #5a5348;
      --ink-faint: #8a8275;
      --accent: #8a5a2b;
      --accent-soft: #b07d4a;
      --line: #e2dccd;
      --line-strong: #cfc6b2;
      --code-bg: #efe9db;
      --code-ink: #6b4a26;
      --focus: #1f6feb;
      --placeholder-bg: #efe7d6;
      --placeholder-ink: #6b5a3e;
      --placeholder-line: #d8c9a8;
      --shadow: 0 1px 2px rgba(36,32,26,.05), 0 8px 24px rgba(36,32,26,.06);
      --radius: 14px;
      --measure: 42rem;
    }

    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #16130e;
        --surface: #1e1a13;
        --ink: #ece4d4;
        --ink-soft: #b3a892;
        --ink-faint: #8c8271;
        --accent: #d9a066;
        --accent-soft: #c08a52;
        --line: #2e281d;
        --line-strong: #3d3526;
        --code-bg: #262016;
        --code-ink: #e0b07a;
        --focus: #6cb6ff;
        --placeholder-bg: #241e14;
        --placeholder-ink: #c9b892;
        --placeholder-line: #4a3f2b;
        --shadow: 0 1px 2px rgba(0,0,0,.35), 0 10px 30px rgba(0,0,0,.45);
      }
    }

    * { box-sizing: border-box; }

    html { -webkit-text-size-adjust: 100%; }

    body {
      margin: 0;
      background: var(--bg);
      color: var(--ink);
      font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
      font-size: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
      line-height: 1.75;
      overflow-x: hidden;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    a { color: var(--accent); text-underline-offset: 3px; text-decoration-thickness: 1px; }
    a:hover { color: var(--accent-soft); }

    :focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 3px;
      border-radius: 4px;
    }

    .skip-link {
      position: absolute;
      left: -9999px;
      top: 0;
      background: var(--accent);
      color: #fff;
      padding: 0.6rem 1rem;
      border-radius: 0 0 8px 0;
      z-index: 100;
      font-family: ui-sans-serif, system-ui, sans-serif;
      font-size: 0.9rem;
    }
    .skip-link:focus { left: 0; }

    .site-header {
      border-bottom: 1px solid var(--line);
      background: var(--surface);
    }
    .site-header .inner {
      max-width: 62rem;
      margin: 0 auto;
      padding: 1rem 1.25rem;
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      gap: 0.35rem 1rem;
    }
    .site-name {
      font-family: ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      font-weight: 700;
      letter-spacing: 0.01em;
      font-size: 1.05rem;
      text-decoration: none;
      color: var(--ink);
    }
    .site-name:hover { color: var(--accent); }
    .tagline {
      font-family: ui-sans-serif, system-ui, sans-serif;
      font-size: 0.85rem;
      color: var(--ink-faint);
      font-style: italic;
    }
    .site-nav {
      margin-left: auto;
      font-family: ui-sans-serif, system-ui, sans-serif;
      font-size: 0.85rem;
    }
    .site-nav a { color: var(--ink-soft); }
    .site-nav a:hover { color: var(--accent); }

    main {
      flex: 1 0 auto;
      width: 100%;
      max-width: 62rem;
      margin: 0 auto;
      padding: clamp(1.25rem, 4vw, 2.5rem) clamp(1rem, 5vw, 2rem) 3rem;
    }

    article {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: clamp(1.25rem, 4vw, 2.5rem);
    }

    .post-header {
      max-width: var(--measure);
      margin: 0 auto 1.5rem;
    }
    .kicker {
      font-family: ui-sans-serif, system-ui, sans-serif;
      font-size: 0.78rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--accent);
      margin: 0 0 0.75rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.5rem;
    }
    .draft-badge {
      background: var(--accent);
      color: #fff;
      font-size: 0.68rem;
      letter-spacing: 0.1em;
      padding: 0.15rem 0.5rem;
      border-radius: 999px;
      text-transform: uppercase;
    }
    h1 {
      font-size: clamp(1.7rem, 1.1rem + 2.6vw, 2.6rem);
      line-height: 1.15;
      margin: 0 0 0.75rem;
      letter-spacing: -0.01em;
    }
    .provisional {
      font-family: ui-sans-serif, system-ui, sans-serif;
      font-size: 0.8rem;
      color: var(--ink-faint);
      font-style: italic;
    }
    .meta {
      font-family: ui-sans-serif, system-ui, sans-serif;
      font-size: 0.85rem;
      color: var(--ink-soft);
      margin: 1rem 0 0;
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem 1rem;
    }
    .meta time { color: var(--ink); }

    figure#lead-example {
      max-width: var(--measure);
      margin: 1.5rem auto 2rem;
      padding: 0;
    }
    figure#lead-example img {
      width: 100%;
      height: auto;
      display: block;
      border-radius: 10px;
      border: 1px solid var(--line);
    }
    figure#lead-example figcaption {
      font-family: ui-sans-serif, system-ui, sans-serif;
      font-size: 0.82rem;
      color: var(--ink-faint);
      margin-top: 0.6rem;
      line-height: 1.5;
    }

    .image-placeholder {
      width: 100%;
      aspect-ratio: 16 / 10;
      background: var(--placeholder-bg);
      border: 2px dashed var(--placeholder-line);
      border-radius: 10px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 1.5rem;
      color: var(--placeholder-ink);
      font-family: ui-sans-serif, system-ui, sans-serif;
      font-size: 0.9rem;
      line-height: 1.5;
    }
    .image-placeholder .ph-glyph {
      font-size: 1.8rem;
      margin-bottom: 0.5rem;
      opacity: 0.7;
    }
    .image-placeholder strong { display: block; margin-bottom: 0.35rem; }

    #post-text {
      max-width: var(--measure);
      margin: 0 auto;
    }
    #post-text p {
      margin: 0 0 1.25rem;
    }
    #post-text p:last-child { margin-bottom: 0; }
    #post-text a { color: var(--accent); }

    section#how-made {
      max-width: var(--measure);
      margin: 2.5rem auto 0;
      padding-top: 1.75rem;
      border-top: 1px solid var(--line);
    }
    section#how-made h2 {
      font-family: ui-sans-serif, system-ui, sans-serif;
      font-size: 1.1rem;
      letter-spacing: 0.02em;
      margin: 0 0 0.75rem;
    }
    section#how-made p {
      font-size: 0.95rem;
      color: var(--ink-soft);
      margin: 0 0 1rem;
    }
    section#how-made ul {
      margin: 0 0 1rem;
      padding-left: 1.1rem;
      font-size: 0.92rem;
      color: var(--ink-soft);
    }
    section#how-made li { margin-bottom: 0.4rem; }
    section#how-made code {
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 0.85em;
      background: var(--code-bg);
      color: var(--code-ink);
      padding: 0.1em 0.35em;
      border-radius: 5px;
    }
    section#how-made a { color: var(--accent); }
    .provenance-note {
      font-size: 0.85rem;
      color: var(--ink-faint);
      font-style: italic;
    }

    .site-footer {
      border-top: 1px solid var(--line);
      background: var(--surface);
    }
    .site-footer .inner {
      max-width: 62rem;
      margin: 0 auto;
      padding: 1.25rem;
      font-family: ui-sans-serif, system-ui, sans-serif;
      font-size: 0.82rem;
      color: var(--ink-faint);
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem 1rem;
      align-items: baseline;
    }
    .site-footer a { color: var(--ink-soft); }
    .site-footer a:hover { color: var(--accent); }
    .site-footer .draft-tag { color: var(--accent); }

    @media (max-width: 480px) {
      .site-nav { margin-left: 0; width: 100%; }
      article { padding: 1.1rem; }
    }
  </style>
</head>
<body>
  <a class="skip-link" href="#post-text">Skip to the essay</a>

  <header class="site-header">
    <div class="inner">
      <a class="site-name" href="../../index.html">Unified Memory</a>
      <span class="tagline">it works on my machine</span>
      <nav class="site-nav" aria-label="Site">
        <a href="../../index.html">Home</a>
      </nav>
    </div>
  </header>

  <main>
    <article>
      <header class="post-header">
        <p class="kicker">
          <span class="draft-badge">Local draft</span>
          <span>Installment 004</span>
        </p>
        <h1>Local Image Generation on a MacBook</h1>
        <p class="provisional">Provisional title — not yet published.</p>
        <p class="meta">
          <span>Published <time datetime="2026-11-29">2026-11-29</time></span>
          <span>Status: local draft</span>
        </p>
      </header>

      <figure id="lead-example">
        {{LEAD_IMAGE_HTML}}
      </figure>

      <div id="post-text">
        {{ESSAY_HTML}}
      </div>

      <section id="how-made">
        <h2>How this page was made</h2>
        <p>
          This is a local draft, not a published post. The essay was dictated and transcribed through the existing local
          Whisper large-v3-turbo / whisper.cpp workflow, cleaned up locally by Qwen3.8-27B, and checked against the raw
          text by GPT-6.1 Sol through Happy. No independent listening review is claimed.
        </p>
        <p>
          The page layout, CSS, and this provisional title were authored by local <code>qwen/qwen3.8-27b</code> (MLX 4-bit,
          LM Studio native REST API, reasoning off, temperature 0.3, 32,768-token context) on the author's MacBook with
          48 GB unified memory. GPT-6.1 Sol mechanically inserts the checked prose and finalizes factual metadata; it does
          not design this page or write its CSS. Image selection, the final file, and publication are pending.
        </p>
        <ul>
          <li>Checked prose: <a href="text.md">text.md</a></li>
          <li>Processing notes: <a href="processing.md">processing.md</a></li>
          <li>Source dictation: <a href="../../dictation/20261129-1556-post004.txt">20261129-1556-post004.txt</a></li>
          <li>Cleanup prompt: <a href="../../prompts/012-cleanup-post004.md">012-cleanup-post004.md</a></li>
          <li>Page prompt: <a href="../../prompts/013-page-post004.md">013-page-post004.md</a></li>
          <li>Raw cleanup output: <a href="{{RAW_CLEANUP}}">{{RAW_CLEANUP}}</a></li>
          <li>Raw page output: <a href="{{RAW_PAGE}}">{{RAW_PAGE}}</a></li>
        </ul>
        <p>
          Run metadata — cleanup time: <code>{{CLEANUP_TIME}}</code>; page generation time: <code>{{PAGE_TIME}}</code>;
          attempts: <code>{{ATTEMPTS}}</code>; frontier fixes: <code>{{FRONTIER_FIXES}}</code>; left as generated:
          <code>{{LEFT_AS_GENERATED}}</code>.
        </p>
        <p class="provenance-note">
          The source's cloud-architecture explanations and local/cloud performance comparisons remain tentative. No checks
          are claimed to have passed, and the author has not approved publication.
        </p>
      </section>
    </article>
  </main>

  <footer class="site-footer">
    <div class="inner">
      <span class="draft-tag">Local draft — not published</span>
      <span>Unified Memory · it works on my machine</span>
      <a href="../../index.html">Back to home</a>
    </div>
  </footer>
</body>
</html>
```
