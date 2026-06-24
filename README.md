# Zach Whalen — Cyberpunk CV Portfolio

A single-page, self-contained portfolio site generated from `ZWhalen-CMDS-CV.pdf`.
Heavy on the **cyberpunk aesthetic** and, by design, on the **animation**: a perspective
neon grid, CRT scanlines and flicker, glitching channel-split headings, a looping
typewriter, scroll-reveal sections, hover RGB distortion, and a live terminal clock.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole site — embedded CSS + JS, no build step, no external/network dependencies. |
| `CONTENT.md` | The CV transcribed into clean markdown. This is the human-editable source of truth for the content. |
| `.nojekyll` | Tells GitHub Pages to serve `index.html` as-is (no Jekyll processing). |
| `ZWhalen-CMDS-CV.pdf` | The original CV. |

## View locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this branch (already done).
2. In the repo: **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `claude/tender-dijkstra-5clg60` and folder `/ (root)`, then **Save**.
5. After a minute the site is live at the URL GitHub shows on that page.

## Updating the content

Edit `CONTENT.md` for your own reference, then mirror any changes into the matching
section markup in `index.html` (the HTML holds its own copy so the page stays a single
zero-dependency file).

## Accessibility

The site honors `prefers-reduced-motion`: when a visitor has reduced-motion enabled,
the most aggressive effects (glitch layers, scanline roll, grid scroll, reveal slides)
are disabled while the cyberpunk styling remains.
