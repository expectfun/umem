```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Inkling 2 Mini on my MacBook — Unified Memory</title>
<style>
  :root {
    --bg: #faf7f2;
    --surface: #ffffff;
    --text: #24211c;
    --muted: #5d564b;
    --accent: #8a5a2b;
    --border: #e3dccf;
    --link: #7a4a1c;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #171512;
      --surface: #211e19;
      --text: #ece6db;
      --muted: #b3aa9c;
      --accent: #d2a468;
      --border: #38332b;
      --link: #e0b57f;
    }
  }
  * { box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body {
    margin: 0;
    background: var(--bg);
    color: var(--text);
    font-family: Georgia, "Iowan Old Style", "Times New Roman", serif;
    line-height: 1.75;
    font-size: 1.125rem;
  }
  .wrap { max-width: 44rem; margin: 0 auto; padding: 0 1.25rem; }
  header.site {
    border-bottom: 1px solid var(--border);
    background: var(--surface);
  }
  .site-inner { display: flex; justify-content: space-between; align-items: baseline; gap: 1rem; padding: 0.9rem 0; flex-wrap: wrap; }
  .site-name { font-weight: bold; letter-spacing: 0.02em; text-decoration: none; color: var(--text); font-size: 1.05rem; }
  .tagline { color: var(--muted); font-style: italic; font-size: 0.9rem; margin: 0; }
  a { color: var(--link); text-decoration: underline; text-underline-offset: 2px; }
  a:focus-visible, button:focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; border-radius: 4px; }
  main { padding: 2rem 0 3rem; }
  article header.post-head { margin-bottom: 1.5rem; }
  .kicker { text-transform: uppercase; letter-spacing: 0.12em; font-size: 0.75rem; color: var(--accent); font-weight: bold; margin: 0 0 0.4rem; }
  h1 { font-size: clamp(1.7rem, 5vw, 2.4rem); line-height: 1.25; margin: 0 0 0.6rem; }
  .meta { color: var(--muted); font-size: 0.9rem; margin: 0; }
  #post-text p { margin: 0 0 1.4rem; }
  figure.photo { margin: 2rem 0; background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 0.75rem; }
  figure.photo img { width: 100%; height: auto; display: block; border-radius: 6px; }
  figcaption { color: var(--muted); font-size: 0.9rem; margin-top: 0.6rem; line-height: 1.5; }
  .exhibit { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 1.25rem; margin: 2.5rem 0; }
  .exhibit h2 { font-size: 1.35rem; margin: 0 0 0.4rem; }
  .exhibit .lede { color: var(--muted); font-size: 0.95rem; margin: 0 0 1.25rem; }
  .seq { display: grid; gap: 0.9rem; }
  @media (min-width: 640px) { .seq { grid-template-columns: repeat(3, 1fr); } }
  .card { border: 1px solid var(--border); border-radius: 8px; padding: 0.9rem; background: var(--bg); display: flex; flex-direction: column; gap: 0.5rem; }
  .card h3 { font-size: 1rem; margin: 0; line-height: 1.35; }
  .card .who { color: var(--muted); font-size: 0.82rem; margin: 0; }
  .card blockquote { margin: 0; padding-left: 0.7rem; border-left: 3px solid var(--accent); font-style: italic; color: var(--text); font-size: 0.95rem; line-height: 1.55; }
  .card .note { font-size: 0.85rem; color: var(--muted); margin: auto 0 0; }
  .caveat { border-left: 4px solid var(--accent); background: var(--surface); padding: 0.8rem 1rem; border-radius: 6px; font-size: 0.92rem; color: var(--muted); margin-top: 1.25rem; }
  section#how-made { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 1.5rem; margin: 2.5rem 0 0; }
  #how-made h2 { font-size: 1.35rem; margin: 0 0 0.8rem; }
  #how-made p, #how-made li { color: var(--text); font-size: 0.98rem; line-height: 1.65; }
  #how-made ul { padding-left: 1.3rem; margin: 0.5rem 0 1rem; }
  .links { display: flex; flex-wrap: wrap; gap: 0.5rem 1.25rem; margin-top: 0.75rem; font-size: 0.95rem; }
  footer { border-top: 1px solid var(--border); padding: 1.2rem 0 2rem; color: var(--muted); font-size: 0.85rem; }
</style>
</head>
<body>
<header class="site">
  <div class="wrap site-inner">
    <a class="site-name" href="../../index.html">Unified Memory</a>
    <p class="tagline">it works on my machine</p>
  </div>
</header>

<main class="wrap">
  <article>
    <header class="post-head">
      <p class="kicker">Unified Memory · Post 003</p>
      <h1>A small local model in a hallway</h1>
      <p class="meta">2026-11-22 · Provisional title, pending author review</p>
    </header>

    <div id="post-text">{{ESSAY_HTML}}</div>

    <figure class="photo">
      <img src="capybara.png" alt="A brown capybara sitting on a tiled hallway floor, looking to the right, with blurred figures in the background" width="1024" height="1024">
      <figcaption>The supplied image: an AI-generated picture of a capybara in what looks like a hallway. The author identifies this as the same generated capybara picture across the three naming interactions below; it is not established as a real subway location.</figcaption>
    </figure>

    <section class="exhibit" aria-labelledby="exhibit-title">
      <h2 id="exhibit-title">Exhibit — the naming sequence</h2>
      <p class="lede">One generated capybara picture, three harnesses, three filenames. This is an informal anecdote with differing prompts and tools — not an identical-conditions comparison, and no fresh classification was run on the other models for this page.</p>
      <div class="seq">
        <div class="card">
          <h3>1 · Qwen3.8 27B (pi-adapted) — Pi, 2026-11-21</h3>
          <p class="who">Configured local alias qwen3.8-pi; exact quantization/adaptation unestablished. It could not view the image directly in that setup, tried OCR, then after a user hint used Apple Vision VNClassifyImageRequest.</p>
          <blockquote>“Done. Here’s the mapping based on Vision classification:”</blockquote>
          <p class="note">Apple’s text classification put prairie_dog at rank 12, score 0.030273438 — below people, adult, animal, mammal, rodent, art and statue. This is a ranking score, not a probability; it should not be read as a confident top prediction. The file was renamed zd-outdoor-statue-prairie-dogs.png. Qwen used tool output here; this is not the model looking at pixels itself.</p>
        </div>
        <div class="card">
          <h3>2 · Gemma 4 E4B — Bionic, 2026-11-21</h3>
          <p class="who">Given zd-outdoor-statue-prairie-dogs.png. Exact first excerpt:</p>
          <blockquote>“This image (`zd-outdoor-statue-prairie-dogs.png`) depicts a scene featuring a realistic, large-scale statue or depiction of a raccoon.”</blockquote>
          <p class="note">After the user asked “Could that be another animal”: “However, based on the general physical characteristics in the image—especially the characteristic mask and bushy tail structure—it most closely resembles a large, lifelike depiction of an **American Raccoon**.” The claimed mask and bushy tail are not visible in the supplied image. It was later renamed zd-RaccoonStatue.png. This is the logged answer after the non-leading follow-up; it does not prove a further explicit capybara-hint exchange.</p>
        </div>
        <div class="card">
          <h3>3 · Inkling 2 Mini — Bionic, 2026-11-22</h3>
          <p class="who">User asked “Do you see” with zd-RaccoonStatue.png; Bionic view_images quality high. Exact excerpt:</p>
          <blockquote>“The animal has a broad head, small rounded ears, a dark muzzle with a slightly pinkish nose/chin, and short legs — it actually looks more like a **capybara** than a raccoon.”</blockquote>
          <p class="note">Exact concluding excerpt: “So despite the filename (`zd-RaccoonStatue.png`), the content doesn’t read as a raccoon statue; it reads as a capybara-like creature in a hallway.” After the rename request it became zd-CapybaraHallway.png. This image conversation was in Bionic; the separate Hello World page was in Pi. The author says it is AI-generated — not an established real subway location.</p>
        </div>
      </div>
      <div class="caveat">Caveat: differing harnesses, prompts and misleading filenames throughout; the low-ranked Apple Vision prairie_dog label is a ranking score, not a calibrated probability. Historical evidence only — no fresh classification was run today.</div>
    </section>

    <section id="how-made" aria-labelledby="how-made-title">
      <h2 id="how-made-title">How this page was made</h2>
      <p>Dictation transcribed with the author’s existing local Whisper large-v3-turbo / whisper.cpp workflow; cleaned by Inkling 2 Mini; checked against the raw text transcript by GPT-6.1 Sol through Happy (no audio review claimed). Page and provisional title by Inkling 2 Mini, thinkingmachines/inkling-2-mini, local LM Studio native REST API, GGUF Q4_K_M from lmstudio-community/Inkling-2-Mini-GGUF, 32,768-token context, temperature 0.3, low reasoning, author’s MacBook with 48 GB unified memory. Actual capybara PNG supplied to the page generation request, alongside cleaned essay and selected historical quotes. First cleanup attempt at default/high reasoning used all 16,000 output tokens on reasoning with no prose; retried with low reasoning — that failure is preserved here.</p>
      <p>GPT-6.1 Sol mechanically inserted the checked essay into Inkling’s requested placeholder; it did not design the page or write its CSS. Publication and title approval are pending.</p>
      <ul>
        <li>Cleanup time: {{CLEANUP_TIME}}</li>
        <li>Page time: {{PAGE_TIME}}</li>
        <li>Attempts: {{ATTEMPTS}}</li>
        <li>Frontier fixes: {{FRONTIER_FIXES}}</li>
        <li>Left as generated: {{LEFT_AS_GENERATED}}</li>
      </ul>
      <div class="links">
        <a href="text.md">checked prose text.md</a>
        <a href="processing.md">processing notes processing.md</a>
        <a href="../../dictation/20261122-1318-post003.txt">raw dictation</a>
        <a href="../../prompts/010-cleanup-post003.md">cleanup prompt</a>
        <a href="../../prompts/011-page-post003.md">page prompt</a>
        <a href="{{RAW_CLEANUP}}">raw cleanup reply</a>
        <a href="{{RAW_PAGE}}">raw page reply</a>
      </div>
    </section>
  </article>
</main>

<footer>
  <div class="wrap">Unified Memory · it works on my machine · Post 003</div>
</footer>
</body>
</html>
```
