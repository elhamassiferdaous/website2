# website2

Portfolio personnel — artiste 3D & développeur créatif. Single-file build: `index.html` (Three.js hero via CDN, FR/EN i18n with `localStorage`, no build step).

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
| City / timezone | Hero eyebrow + clock uses `Africa/Casablanca` (`Intl.DateTimeFormat` in the script) |
| Project images | `picsum.photos/seed/…` URLs in each `<article class="project">` — replace `src` (and keep `width`/`height`), alt text is translated via `data-i18n-alt` |
| Project copy, roles, years | `I18N.fr` / `I18N.en` dictionaries keys `work.p1…p5.*` |
| Portrait | About section `picsum.photos/seed/portrait-ye` `<img>` |
| Social links | Footer `.socials` list (`href`s) |
| Domain / OG image | `<link rel="canonical">`, `og:url`, `og:image` in `<head>` |
| Accent colour | `--accent` / `--accent-soft` in `:root` (one colour, used sparingly) |
| Availability line | `hero.availability` + `footer.availability` in both dictionaries |

## Notes

- Language toggle (FR/EN) persists in `localStorage` (`elhamassiferdaous-portfolio-lang`) and translates all copy, `<html lang>`, title and meta description. Default: saved choice, else FR.
- The Three.js chrome knot pauses off-screen, renders a single static frame on weak mobile GPUs / `prefers-reduced-motion`, and degrades to a plain dark background if WebGL is unavailable.
- Project cards tilt at most 4° on hover (fine pointers only); all motion is disabled under `prefers-reduced-motion`.
