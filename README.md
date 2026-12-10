# website2

Portfolio personnel — artiste 3D & développeur créatif. Single page: `index.html` + local SVG key art in `assets/` (Three.js hero via CDN, FR/EN i18n with `localStorage`, no build step). See `DESIGN.md` for the design system and motion rules.

## Run it

Option A — just open it:

```powershell
start index.html
```

Option B — local server (recommended, closest to production):

```powershell
npx serve .
# or: python -m http.server 8000
```

Then open http://localhost:8000 (or the port printed by `serve`).

Deploy: push this repo to GitHub Pages / Netlify / Cloudflare Pages — root file is `index.html`, no build command needed.

## Swap in your real stuff

Every swap point is marked `// TODO(you):` in the code (search for `TODO(you)`):

| What | Where |
|---|---|
| Name / monogram | Nav `.logo`, page `<title>`, footer © line |
| Email | `CONFIG.email` in the `<script>` at the bottom of `index.html` (updates all `mailto:` links + footer text) |
| City / timezone | Hero meta bar + clock uses `Africa/Casablanca` (`Intl.DateTimeFormat` in the script) |
| Project images | Local key art in `assets/*.svg` (stage + chapter `<img>`s) — replace each file with your real render/photo, alt text is translated via `data-i18n-alt` |
| Project copy, roles, years | `I18N.fr` / `I18N.en` dictionaries keys `work.p1…p5.*` |
| Portrait | About section `assets/studio-portrait.svg` (silhouette placeholder) |
| Social links | Footer `.socials` list (`href`s) |
| Domain / OG image | `<link rel="canonical">`, `og:url`, `og:image` in `<head>` |
| Accent colour | `--accent` / `--accent-soft` in `:root` (one colour, used sparingly) |
| Availability line | `hero.availability` + `footer.availability` in both dictionaries |

## Notes

- Language toggle (FR/EN) persists in `localStorage` (`elhamassiferdaous-portfolio-lang`) and translates all copy, `<html lang>`, title and meta description. Default: saved choice, else FR.
- The Three.js chrome knot pauses off-screen, renders a single static frame on weak mobile GPUs / `prefers-reduced-motion`, and degrades to a plain dark background if WebGL is unavailable.
- Work is a pinned-chapters gallery on desktop (sticky stage, images "develop" from grayscale to colour as each chapter activates) and stacked image/text rows on mobile.
- Services is an interactive lab: draggable 3D cube, motion scrub timeline, live canvas sphere with FPS readout, and a before/after comparison slider — all keyboard-operable, all with static finished states under `prefers-reduced-motion`.
- Press feedback (`scale(.97)` on pointer-down), a spring-lagged cursor ring (fine pointers only), and the About word-highlight are the only other motion; nothing loops infinitely and there are no scroll fade-ups.
