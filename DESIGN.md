# DESIGN.md — elhamassiferdaous portfolio

## World
Dark editorial portfolio (impeccable mode: **Experience** — the artifact leads, chrome recedes).
The pinned brief wins over generic-default warnings: near-black paper `#0d0d0b`, off-white ink
`#ece7dd`, one vermilion accent `#ff5a26` used sparingly (availability dot, active states,
reflections in the chrome). Secondary surfaces `#131311` / `#1a1a17`; hairlines at 16%/8% ink.
`--faint` is `#8f897d` (AA on both grounds).

## Type
- Display: **Clash Display** 600 — uppercase hero, tight tracking (-0.025em at display sizes,
  size-specific per apple-design), line-height 0.88; section headings sentence case (no caps eyebrow costume).
- Text: **Satoshi** 400/500/700, line-height 1.6, measures ≤62ch.
- Data only: **JetBrains Mono** for clock, meta rows, FPS readout — measurement, not decoration.
  Tabular numerals on data. Themed browser surfaces: selection, scrollbar, caret, focus rings from the palette.

## Layout
Equal left/right content edges (`--pad`). Hero: type left, WebGL chrome knot cropped off the
right edge (the one deliberate overflow). Work: **pinned chapters** — sticky visual stage left,
project chapters scroll right (mobile: image-over-text rows). Services: interactive lab, not cards.
About: offset-framed visual + statement text. Footer: oversized closing type (peak-end).

## Motion thesis (one focal sequence + one dealt moment, everything else is feedback)
- **Focal:** hero entrance — headline lines rise through masks, staggered 50–90ms, expo ease-out;
  copy fades in after, never before the headline lands.
- **Dealt moment 1 (work):** pinned stage scrub — each image *develops* once (film look:
  grayscale/blur → colour/sharp) as its chapter crosses mid-viewport; stage meta + progress track the chapter.
- **Dealt moment 2 (about):** word-highlight — statement words light in scroll order inside their section only.
- **Feedback (emil/apple):** press = `scale(.97)` on pointer-down, 120ms ease-out; hover lifts/moves a
  *child*, never the hovered element; underlines draw; drags track 1:1 with pointer capture and hand
  velocity to inertia on release; no tilt, no scroll fade-ups on every section, no infinite loops.
- **Budget:** transform/opacity/clip-path/filter only; WebGL paused off-screen/hidden; reduced-motion
  and weak GPUs get finished static states (demos stay operable, nothing stays hidden).

## Interactive service demonstrations (the lab)
1. **CGI** — draggable CSS-3D wireframe cube (velocity inertia, keyboard arrows).
2. **Motion** — deterministic scrub timeline (range + play/pause, all motion a function of progress).
3. **WebGL** — live 2D-canvas sphere (points/wireframe toggle) with a real FPS readout.
4. **Direction** — before/after clip-path comparison (drag + range keyboard control).

## Skills applied (and how conflicts were resolved)
Read in full and combined: `frontend-design`, `design-taste-frontend` (+ moments/craft rules),
`impeccable` (+ animate, craft-floor), `apple-design`, `emil-design-eng`, `uxui-workflow`
(wide→narrow internally; building now per instruction instead of checkpoint stops),
`cro`, `marketing-psychology`, `copywriting` (situation B: keep the dry voice, fix structure),
`image`, `media-use`, `hyperframes` / `-cli` / `-registry` (deterministic timelines, snapshot-review
loop; no video rendered — static site), `style-sampling` (borrow grammar, never identity),
`wowerpoint` (lock the narrative/copy before layout).
Conflicts resolved by "the brief wins": WebGL hero and dark/vermilion world stay (pinned);
taste/emil win on removing tilt, generic reveals, and the marquee loop.
`astryx` was searched for in the whole installed library — **not found**, so nothing was applied from it.

## Imagery
Project visuals are cohesive local SVG key art in `assets/` (amber-on-black, matched to each
project story) because AI generation was unavailable (empty API balance on both default and
free models). They are honest placeholders: swap each `assets/*.svg` for the real render/photo
(same filename or update `src`), keep the translated alt text. Portrait is a studio silhouette
for the same reason — replace with a real portrait.
