<!doctype html>
<html lang="en">
<head>
  <!-- ============================================================
       Bobby Lopez Photography — Coming Soon
       ─────────────────────────────────────────────────────────────
       Single-file page. All CSS is inlined in the <style> block
       below. The only external dependency is Google Fonts.

       Fonts:
         Space Grotesk — geometric sans-serif, wordmark + body
         Space Mono    — monospace, labels + small metadata text

       Color palette (defined as CSS custom properties in :root):
         --bg         #0a0a0a    near-black background
         --ink        #ece8df    warm off-white, main text
         --ink-dim    #8a847a    dimmed text (labels, subtitles)
         --ink-faint  #2a2823    very faint (borders, separators)
         --ember      oklch(...)  warm amber, hover accent only
       ============================================================ -->

  <meta charset="utf-8" />

  <!-- Tells mobile browsers: use device width, don't scale/zoom -->
  <meta name="viewport" content="width=device-width, initial-scale=1" />

  <title>Bobby Lopez Photography — Coming Soon</title>

  <!-- Shown in search results and browser tabs -->
  <meta name="description" content="Bobby Lopez Photography — New work from across the world. Coming soon." />

  <!-- ── Open Graph ─────────────────────────────────────────────
       These tags control how the page looks when shared on social
       media (Instagram, Twitter/X, iMessage, Slack, etc.).
       Replace og:image with a real photo once one is ready.
  ──────────────────────────────────────────────────────────────── -->
  <meta property="og:type"        content="website" />
  <meta property="og:url"         content="https://www.bobbylopezphotography.com/" />
  <meta property="og:title"       content="Bobby Lopez Photography — Coming Soon" />
  <meta property="og:description" content="New work from across the world — people, places, the long way around. Arriving soon." />
  <meta property="og:image"       content="assets/images/ui/og-image.jpg" />

  <!-- Twitter / X card variant -->
  <meta name="twitter:card"  content="summary_large_image" />
  <meta name="twitter:title" content="Bobby Lopez Photography — Coming Soon" />

  <!-- ── Google Fonts ──────────────────────────────────────────
       preconnect hints tell the browser to open the connection
       early so fonts load faster.
  ──────────────────────────────────────────────────────────────── -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600&family=Space+Mono:wght@400&display=swap" rel="stylesheet" />

  <style>

    /* ==========================================================
       DESIGN TOKENS
       CSS custom properties act like variables. Change a value
       here and it updates everywhere on the page automatically.
       ========================================================== */
    :root {
      --bg:        #0a0a0a;              /* near-black background              */
      --ink:       #ece8df;              /* warm off-white: main text           */
      --ink-dim:   #8a847a;              /* dimmed: labels, subtitles           */
      --ink-faint: #2a2823;              /* very faint: borders, separators     */
      --ember:     oklch(0.78 0.12 55);  /* warm amber: hover accent only       */
    }

    /* ==========================================================
       RESET & BASE
       A minimal reset so browsers don't add unexpected spacing or
       sizing quirks. box-sizing: border-box means padding and
       borders are included in an element's declared width/height.
       ========================================================== */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
    }

    body {
      background: var(--bg);
      color: var(--ink);
      font-family: "Space Grotesk", system-ui, sans-serif;
      font-weight: 400;
      -webkit-font-smoothing: antialiased;  /* crisper text rendering on macOS/iOS */
      text-rendering: optimizeLegibility;   /* better kerning on all platforms     */
      overflow: hidden; /* no scrollbar on desktop; overridden on mobile below */
    }

    /* ==========================================================
       SUBTLE TEXTURE
       Two barely-visible radial gradients prevent a wide black
       field from feeling completely dead. The ::before pseudo-
       element is fixed so it covers the full viewport, sits
       behind all content (z-index 0), and never intercepts clicks
       (pointer-events: none).
       ========================================================== */
    body::before {
      content: "";
      position: fixed;
      inset: 0;  /* shorthand: top 0, right 0, bottom 0, left 0 */
      pointer-events: none;
      z-index: 0;
      background-image:
        radial-gradient(ellipse at 20% 30%, rgba(236,232,223,0.025), transparent 60%),
        radial-gradient(ellipse at 80% 80%, rgba(236,232,223,0.018), transparent 55%);
    }

    /* ==========================================================
       PAGE FRAME
       CSS Grid with 3 rows:
         Row 1 (auto)  — header: fits its content height
         Row 2 (1fr)   — center: expands to fill remaining space
         Row 3 (auto)  — footer: fits its content height

       justify-items + text-align: center everything horizontally.
       ========================================================== */
    .frame {
      position: relative;
      z-index: 1;          /* sits above the body::before texture layer */
      height: 100vh;
      width: 100vw;
      /* clamp(min, preferred, max) — responsive padding */
      padding: clamp(28px, 4vw, 56px);
      display: grid;
      grid-template-rows: auto 1fr auto;
      align-items: center;
      justify-items: center;
      text-align: center;
    }

    /* ==========================================================
       TOP BAR
       A single line of small monospace metadata: animated pulse
       dot, "In progress", separator, "Photographer".
       ========================================================== */
    .topbar {
      align-self: start;  /* pin to the top of row 1 */
      display: flex;
      align-items: center;
      gap: 14px;
      font-family: "Space Mono", monospace;
      font-size: 11px;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      color: var(--ink-dim);
    }

    /* Amber pulsing dot — signals the site is "alive / in progress" */
    .topbar .pulse {
      display: inline-block;
      width: 6px;
      height: 6px;
      background: var(--ember);
      border-radius: 50%;
      animation: pulse 2.6s ease-in-out infinite;
    }

    /* Thin horizontal rule used as a separator between label segments */
    .topbar .sep {
      width: 18px;
      height: 1px;
      background: var(--ink-faint);
      display: inline-block;
    }

    /* The dot fades between dim (0.3) and full (1.0) opacity */
    @keyframes pulse {
      0%, 100% { opacity: 0.3; }
      50%       { opacity: 1;   }
    }

    /* ==========================================================
       CENTER STACK
       Wordmark + copy block, stacked vertically.
       translateY(-2vh) nudges the block slightly above true center —
       a classic optical correction that prevents centered content
       from feeling like it's sinking.
       ========================================================== */
    .center {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: clamp(36px, 5vw, 72px); /* responsive gap: tighter on mobile */
      transform: translateY(-2vh);
    }

    /* The primary name / title — largest type on the page */
    .wordmark {
      font-weight: 500;
      /* fluid font-size: scales with viewport width between 40px and 92px */
      font-size: clamp(40px, 6vw, 92px);
      line-height: 0.95;          /* tight line-height for large display type */
      letter-spacing: -0.03em;    /* slight negative tracking at display size */
      text-align: center;
    }

    /* "A site, in development" — thin subtitle under the name */
    .wordmark .l2 {
      display: block;
      font-weight: 300;
      color: var(--ink-dim);
      letter-spacing: 0.42em;       /* wide tracking for all-caps small text */
      text-transform: uppercase;
      font-size: clamp(11px, 0.9vw, 13px);
      margin: 26px auto 0;
      padding-top: 20px;
      border-top: 1px solid var(--ink-faint);  /* hairline rule above subtitle */
      width: max-content;
      max-width: 100%;
      /* optical balance: letter-spacing adds space after each letter but not
         before the first; padding-left shifts the block right to re-center it */
      padding-left: 0.42em;
    }

    /* The single evocative line of body copy */
    .copy {
      /* ch units = width of the "0" character in the current font;
         28ch limits the line length for comfortable reading */
      max-width: 28ch;
    }

    .copy p {
      font-weight: 300;
      font-size: clamp(20px, 2vw, 30px);
      line-height: 1.3;
      letter-spacing: -0.01em;
      color: var(--ink);
      text-wrap: balance; /* prevents a single orphaned word on the last line */
    }

    /* The trailing clause uses dimmed ink for a natural fade-out */
    .copy p .soft {
      color: var(--ink-dim);
    }

    /* ==========================================================
       BOTTOM ROW
       Instagram link (the only CTA) + city list underneath.
       ========================================================== */
    .bottom {
      align-self: end;  /* pin to the bottom of row 3 */
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 24px;
    }

    /* Instagram link — inline-flex so the glyph, handle, and arrow
       sit on one line and can be spaced independently */
    .ig {
      display: inline-flex;
      align-items: center;
      gap: 14px;
      text-decoration: none;
      color: var(--ink);
      font-size: 15px;
      padding: 12px 0;
      border-bottom: 1px solid var(--ink);
      /* Transitions animate the color change and the gap widening on hover */
      transition: color 220ms ease, border-color 220ms ease, gap 220ms ease;
    }

    /* On hover: turn amber and widen the gap so the arrow appears to advance */
    .ig:hover {
      color: var(--ember);
      border-bottom-color: var(--ember);
      gap: 20px;
    }

    /* "IG" — small monospace prefix label */
    .ig-glyph {
      font-family: "Space Mono", monospace;
      font-size: 12px;
      letter-spacing: 0.16em;
      color: var(--ink-dim);
      transition: color 220ms ease;
    }

    .ig:hover .ig-glyph {
      color: var(--ember);
    }

    /* Diagonal arrow — nudged up 1px to optically sit on the text baseline */
    .ig-arrow {
      font-family: "Space Mono", monospace;
      font-size: 13px;
      transform: translateY(-1px);
    }

    /* City list — monospace, wide tracking, all-caps */
    .footrule {
      font-family: "Space Mono", monospace;
      font-size: 10px;
      letter-spacing: 0.24em;
      text-transform: uppercase;
      color: var(--ink-dim);
    }

    /* Slash separator between city names */
    .footrule .dot {
      color: var(--ink-faint);
      margin: 0 12px;
    }

    /* ==========================================================
       MOBILE OVERRIDES  (screens 720px wide or narrower)
       Allow the page to scroll, reset the optical nudge, and let
       the grid rows breathe with a fixed gap instead of 1fr.
       ========================================================== */
    @media (max-width: 720px) {
      body { overflow-y: auto; }

      .frame {
        min-height: 100vh;
        height: auto;
        row-gap: 60px;
      }

      /* Remove the optical nudge — it's unnecessary on small screens */
      .center { transform: none; }
    }

  </style>
</head>
<body>

  <main class="frame">

    <!-- ── TOP BAR ─────────────────────────────────────────────
         Animated pulse dot + two short status labels.
         The Space Mono + wide letter-spacing give it a quiet,
         gallery-metadata feeling.
    ──────────────────────────────────────────────────────────── -->
    <header class="topbar">
      <span class="pulse"></span>
      <span>In progress</span>
      <span class="sep"></span>
      <span>Photographer</span>
    </header>

    <!-- ── CENTER STACK ───────────────────────────────────────
         The wordmark is the largest element on the page.
         Below it, one line of copy does all the storytelling.
         Nothing else competes.
    ──────────────────────────────────────────────────────────── -->
    <section class="center">

      <h1 class="wordmark">
        Bobby Lopez<br />Photography
        <span class="l2">A site, in development</span>
      </h1>

      <div class="copy">
        <p>
          New work from across the world
          <span class="soft">— people, places, the long way around. Arriving soon.</span>
        </p>
      </div>

    </section>

    <!-- ── BOTTOM ─────────────────────────────────────────────
         Instagram is the only call to action on the page.
         Cities below it anchor the page geographically.
    ──────────────────────────────────────────────────────────── -->
    <footer class="bottom">

      <a class="ig"
         href="https://instagram.com/bobbylopezphotography"
         target="_blank"
         rel="noopener noreferrer">
        <span class="ig-glyph">IG</span>
        <span>@bobbylopezphotography</span>
        <span class="ig-arrow">↗</span>
      </a>

      <div class="footrule">
        New York
        <span class="dot">/</span>
        Tokyo
        <span class="dot">/</span>
        Bangkok
        <span class="dot">/</span>
        Hanoi
      </div>

    </footer>

  </main>

</body>
</html>
