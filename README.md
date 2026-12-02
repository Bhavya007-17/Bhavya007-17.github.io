# Bhavya Dosi — portfolio

Personal robotics portfolio: a warm dark React site that leads with real project footage. The home page opens with a decorative 3D robot arm, then a slim "In motion" filmstrip of five small project tiles, then eight project cards; each project opens as a case study (problem, how it works, design decisions, sourced results, what didn't work, what's next, gallery). One project also links to a frame-material trade study. Built with Vite for GitHub Pages; no backend or API keys.

## Run locally

Use Node.js 24 (as in the deployment workflow):

```bash
npm ci
npm run dev
```

`npm run build` writes `dist/`, `npm run verify` checks the content, the media and the built bundle, and `npm run preview` serves the production build. The site must be served over HTTP.

## Publish on GitHub Pages

1. Create the repository `Bhavya007-17.github.io`.
2. Add this folder at the repository root, including `.github/workflows/deploy.yml` and `package-lock.json`. Do not commit `node_modules/` or `dist/`.
3. In **Settings → Pages → Build and deployment**, choose **GitHub Actions**.
4. Push to `main`. The workflow builds, verifies, and deploys to `https://bhavya007-17.github.io/`.

Relative asset paths and hash routes work on both user and project Pages sites without rewrite rules.

## Edit the content

All text lives in data files; the components only render it.

- `src/data/projects.json` has two parts.
  - `profile`: name, headline, availability, summary, links, education, experience, `skills` (groups of `{name, projects: [project ids]}`; each skill links to the first project listed) and `reel` (exactly 5 tiles `{project, type, src, poster?, caption}` for the home filmstrip; `type` is `video` or `image`, and videos need a `poster`).
  - `projects`: eight case studies, in this order: `hive`, `project-nova`, `robotic-arm`, `amphibious-robot`, `ros2-micromouse-sync`, `act-training`, `autonomous-drone`, `jarvis-agentic-orchestrator`. Each has `id, name, status, role, team, timeline, domains[], summary, chips[]` (2–3 result chips for the card), `card` and `hero` media, `facts[]` (key numbers), `tldr[3]` (What / How / Result), `problem`, `steps[]` (title, text, optional media), `decisions[]`, `results[]` (`value, label, source`: every number names its source), `failures[]` (title, text, optional media), `next[]`, `gallery[]`, `links[]` (`label, url, kind`) and optional `documents[]` (`label`, `href` such as `#/study/amphibious-frame`). `failures`, `gallery` and `links` may be empty; a project needs at least one link or document.
  - A media object is `{type: "video" | "image", src, poster?, alt, caption?, captions?}`. Videos need a `poster`; every media object needs `alt` text. A video may carry `captions`, the path of a `.vtt` file (for example `./media/hive/concept.vtt`, the narration of the HIVE concept film); it is rendered as a captions track that is off by default, so viewers turn it on with the player's CC control and it never doubles with on-screen text. Paths look like `./media/<project-id>/<file>`.
- `src/data/tradeStudies.json`: trade-study data; totals are computed on the page from scores × weights.
- `public/media/<project-id>/`: one folder per project holding its footage and stills. Every `.mp4` has a same-name `.jpg` poster. Budgets: loop clips (`loop*.mp4`, 960×540, a few seconds, no audio, H.264 with `+faststart`) ≤ 1.5 MB; other videos ≤ 12 MB; JPG/WebP ≤ 400 KB; PNG ≤ 600 KB (screenshots with fine text only); all of `public/media` ≤ 90 MB.
- `public/og.png`: 1200×630 link preview. Its absolute URL and the canonical address are set in `index.html`.

Project IDs appear in links such as `#/project/hive`; keep them stable. `#/project/p1` still resolves to `act-training`. Trade studies live at `#/study/<id>`.

Captions and labels must say what the footage is: simulation is called simulation, CAD is called design, the amphibious clip is a bench test of the ring-duct prototype, and ACT dataset clips are scripted-expert demonstrations, not a trained policy; Nova’s island footage is its demo scene with scripted data; HIVE fleet screenshots are simulated or emulated cars.

## Components

- `App.jsx`: hash routing (with scroll restoration for Back), header, hero, home sections. The hero shows the greeting, availability and actions beside the arm; the "In motion" filmstrip sits directly under it.
- `ArmHero.jsx` and `armMotion.js`: the hero arm, a decorative procedural Three.js model (not a real robot, no data behind it) that picks and places a cube in a loop. It is lazy-loaded, so Three.js is a separate chunk that only the home page requests. It obeys the motion toggle (frozen on its current frame while paused), stops rendering while off screen, and falls back to a vector drawing when WebGL is unavailable.
- `Filmstrip.jsx`: the "In motion" strip, a single row of five small 16:9 tiles (a swipeable row on phones), each linking to its project and named by its caption. Video tiles are muted loops that load and play only while on screen and never while motion is paused; image tiles are stills.
- `ProjectCard.jsx`: one card per project (HIVE spans two columns on wide screens).
- `MediaThumb.jsx`: renders a media object. Videos use `preload="none"` and a poster; looping card/step videos are muted and play only while at least half visible. A missing file falls back to its poster, then to the alt text. A `captions` file becomes a `<track kind="captions">` without `default`.
- `CaseStudy.jsx`: the case-study page template.
- `Gallery.jsx`: gallery grid plus a keyboard-accessible native `<dialog>` lightbox (Enter opens, Escape or a click outside closes, focus returns to the thumbnail). Step and hero images open in it too.
- `Skills.jsx`: the skill pills; hovering or focusing one lists the projects that show it.
- `MotionToggle.jsx` and `useInView.js`: the site-wide motion control and the in-view and motion hooks (see below).
- `TradeStudy.jsx`: the trade-study page.

## Design and behavior

Warm charcoal surfaces, cream text, copper links, and red reserved for status and one highlighted chip per card. Fonts are DM Sans and Instrument Serif. Text is at least 12 px and nothing overflows horizontally at 390, 768 or 1440 px.

Motion: nothing autoplays with sound, and nothing loads video it does not need. The hero arm and the filmstrip are in the first screens, so the arm's Three.js chunk is the one sizeable download on the home page. Hero videos on case studies show a poster with controls and never autoplay. The header has one **Pause motion / Play motion** toggle that stops the hero arm (it freezes on its current frame), the filmstrip and every card and step loop, and keeps new ones from starting; the choice is remembered in `localStorage` (the site still works if storage is unavailable). With no saved choice, motion is paused when the system asks for reduced motion.

## `npm run verify`

Run after `npm run build` (set `VERIFY_DIST=<dir>` for another build folder, `VERIFY_SKIP_DIST=1` to skip only the bundle checks). It fails on:

- project order or missing/empty required fields, wrong counts (chips 2–3, TL;DR 3, at least 3 steps, 2 decisions, 2 results), results without a `source`, missing card/hero, no link or document;
- a reel that is not exactly 5 clips, or reel/skill entries pointing at unknown projects;
- forbidden keys (`source`, `sources`, `notes`, `kind`, `featured` outside the places that use them) and placeholder text (TODO, TBD, lorem, FIXME);
- any `./media/...` path that does not exist, any file in `public/media` that nothing references, any video without a `.jpg` poster, and any file over its size budget;
- a media object (card, hero, step, failure, gallery) without a valid `type` (`image` or `video`), without `alt` text, or a video without a `poster`; a filmstrip tile without a valid `type`, `src` or `caption`, or a video tile without a `poster`;
- a document button `#/study/<id>` whose study is not in `tradeStudies.json`;
- the built JavaScript containing phrases that must not ship.
