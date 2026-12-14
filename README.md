# reprise.fyi

The landing page for [Reprise](https://github.com/ysntrkc/reprise), an offline-first training log
for the web and Android that works with your AI assistant. Plain HTML and CSS, no build and no
JavaScript; Cloudflare Pages serves this directory as it is.

Preview: `python3 -m http.server 8000`, then open http://localhost:8000.

Copies from the Reprise app repository, which stays their source of truth: when one changes there,
copy it here too.

- `fonts/` and `reprise-mark.svg`: `docs/design-system/` (the Signal design system).
- The colour values at the top of `styles.css`: `docs/design-system/tokens.json` (Night and Day).
- `img/`: `docs/screenshots/`.

`og.png` is the 1200 × 630 link preview: the page's own type and `img/pwa-session.png`, rendered
with Playwright. Every present-tense claim on the page was checked against the app on 2026-12-14;
a change to a feature it names must update the page.
