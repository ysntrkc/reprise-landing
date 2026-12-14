# reprise.fyi

The landing page for [Reprise](https://github.com/ysntrkc/reprise), an offline-first training log
for the web and Android that works with your AI assistant. Plain HTML and CSS, no build and no
JavaScript.

Preview: `python3 -m http.server 8000`, then open http://localhost:8000.

Deploy: `npx wrangler deploy` (after `npx wrangler login`). Cloudflare serves this directory as a
Worker with static assets only, described in `wrangler.jsonc`; its custom domain makes Cloudflare
keep the DNS record for `reprise.fyi` itself. `.assetsignore` keeps the repository's own files
off the site. A push to `main` does not deploy.

Copies from the Reprise app repository, which stays their source of truth: when one changes there,
copy it here too.

- `fonts/` and `reprise-mark.svg`: `docs/design-system/` (the Signal design system).
- The colour values at the top of `styles.css`: `docs/design-system/tokens.json` (Night and Day).
- `img/`: `docs/screenshots/`.

`og.png` is the 1200 × 630 link preview: the page's own type and `img/pwa-session.png`, rendered
with Playwright. Every present-tense claim on the page was checked against the app on 2026-12-14;
a change to a feature it names must update the page.
