---
name: html-ppt
description: HTML PPT Studio — author professional static HTML presentations in many styles, layouts, and animations, all driven by templates. Use when the user asks for a presentation, PPT, slides, keynote, deck, slideshow, "幻灯片", "演讲稿", "做一份 PPT", "做一份 slides", a reveal-style HTML deck, a 小红书 图文, or any kind of multi-slide pitch/report/sharing document that should look tasteful and be usable with keyboard navigation. Triggers include keywords like "presentation", "ppt", "slides", "deck", "keynote", "reveal", "slideshow", "幻灯片", "演讲稿", "分享稿", "小红书图文", "talk slides", "pitch deck", "tech sharing", "technical presentation", "피피티", "발표자료", "발표 자료 만들어줘", "슬라이드 만들어줘", "카드뉴스", "발표 대본", "프레젠테이션".
---

# html-ppt — HTML PPT Studio

Author professional HTML presentations as static files. One theme file = one
look. One layout file = one page type. One animation class = one entry effect.
All pages share a token-based design system in `assets/base.css`.

## Install

```bash
npx skills add https://github.com/lewislulu/html-ppt-skill
```

One command, no build. Pure static HTML/CSS/JS with only CDN webfonts.

## What the skill gives you

- **36 themes** (`assets/themes/*.css`) — minimal-white, editorial-serif, soft-pastel, sharp-mono, arctic-cool, sunset-warm, catppuccin-latte/mocha, dracula, tokyo-night, nord, solarized-light, gruvbox-dark, rose-pine, neo-brutalism, glassmorphism, bauhaus, swiss-grid, terminal-green, xiaohongshu-white, rainbow-gradient, aurora, blueprint, memphis-pop, cyberpunk-neon, y2k-chrome, retro-tv, japanese-minimal, vaporwave, midcentury, corporate-clean, academic-paper, news-broadcast, pitch-deck-vc, magazine-bold, engineering-whiteprint
- **16 full-deck templates** (`templates/full-decks/<name>/`) — complete multi-slide decks with scoped `.tpl-<name>` CSS. 8 extracted from real-world decks (xhs-white-editorial, graphify-dark-graph, knowledge-arch-blueprint, hermes-cyber-terminal, obsidian-claude-gradient, testing-safety-alert, xhs-pastel-card, dir-key-nav-minimal), 8 scenario scaffolds (pitch-deck, product-launch, tech-sharing, weekly-report, xhs-post 3:4, course-module, **presenter-mode-reveal** — 演讲者模式专用, **kr-lecture-neon** — 한국어 연수·강의용 대형 텍스트)
- **31 layouts** (`templates/single-page/*.html`) with realistic demo data
- **27 CSS animations** (`assets/animations/animations.css`) via `data-anim`
- **5 section-cover animations** (`assets/animations/section-covers.css`) — gear / shrink / build / ray / star, CSS-only chapter transitions for long decks
- **20 canvas FX animations** (`assets/animations/fx/*.js`) via `data-fx` — particle-burst, confetti-cannon, firework, starfield, matrix-rain, knowledge-graph (force-directed), neural-net (pulses), constellation, orbit-ring, galaxy-swirl, word-cascade, letter-explode, chain-react, magnetic-field, data-stream, gradient-blob, sparkle-trail, shockwave, typewriter-multi, counter-explosion
- **Keyboard runtime** (`assets/runtime.js`) — arrows, T (theme), A (anim), F/O, **S (presenter mode: magnetic-card popup with CURRENT / NEXT / SCRIPT / TIMER cards)**, N (notes drawer), R (reset timer in presenter)
- **FX runtime** (`assets/animations/fx-runtime.js`) — auto-inits `[data-fx]` on slide enter, cleans up on leave
- **Showcase decks** for themes / layouts / animations / full-decks gallery
- **Headless Chrome render script** for PNG export

## When to use

Use when the user asks for any kind of slide-based output or wants to turn
text/notes into a presentable deck. Prefer this over building from scratch.

### 🎤 Presenter Mode (演讲者模式 + 逐字稿)

If the user mentions any of: **演讲 / 分享 / 讲稿 / 逐字稿 / speaker notes / presenter view / 演讲者视图 / 提词器**, or says things like "我要去给团队讲 xxx", "要做一场技术分享", "怕讲不流畅", "想要一份带逐字稿的 PPT" — **use the `presenter-mode-reveal` full-deck template** and write 150–300 words of 逐字稿 in each slide's `<aside class="notes">`.

See [references/presenter-mode.md](references/presenter-mode.md) for the full authoring guide including the 3 rules of speaker script writing:
1. **不是讲稿，是提示信号** — 加粗核心词 + 过渡句独立成段
2. **每页 150–300 字** — 2–3 分钟/页的节奏
3. **用口语，不用书面语** — "因此"→"所以"，"该方案"→"这个方案"

All full-deck templates support the S key presenter mode (it's built into `runtime.js`). **S opens a new popup window with 4 magnetic cards**:
- 🔵 **CURRENT** — pixel-perfect iframe preview of the current slide
- 🟣 **NEXT** — pixel-perfect iframe preview of the next slide
- 🟠 **SPEAKER SCRIPT** — large-font 逐字稿 (scrollable)
- 🟢 **TIMER** — elapsed time + slide counter + prev/next/reset buttons

Each card is **draggable by its header** and **resizable by the bottom-right corner handle**. Card positions/sizes persist to `localStorage` per deck. A "Reset layout" button restores the default arrangement.

**Why the previews are pixel-perfect**: each preview is an `<iframe>` that loads the actual deck HTML with a `?preview=N` query param; `runtime.js` detects this and renders only slide N with no chrome. So the preview uses the **same CSS, theme, fonts, and viewport as the audience view** — colors and layout are guaranteed identical.

**Smooth navigation**: on slide change, the presenter window sends `postMessage({type:'preview-goto', idx:N})` to each iframe. The iframe just toggles `.is-active` between slides — **no reload, no flicker**. The two windows also stay in sync via `BroadcastChannel`.

Only `presenter-mode-reveal` is designed from the ground up around the feature with proper example 逐字稿 on every slide.

Keyboard in presenter window: `← →` navigate (syncs audience) · `R` reset timer · `Esc` close popup.
Keyboard in audience window: `S` open presenter · `T` cycle theme · `← →` navigate (syncs presenter) · `F` fullscreen · `O` overview.

## Before you author anything — ALWAYS ask or recommend

**Do not start writing slides until you understand three things.** Either ask
the user directly, or — if they already handed you rich content — propose a
tasteful default and confirm.

1. **Content & audience.** What's the deck about, how many slides, who's
   watching (engineers / execs / 小红书读者 / 学生 / VC)?
2. **Style / theme.** Which of the 36 themes fits? If unsure, recommend 2-3
   candidates based on tone:
   - Business / investor pitch → `pitch-deck-vc`, `corporate-clean`, `swiss-grid`
   - Tech sharing / engineering → `tokyo-night`, `dracula`, `catppuccin-mocha`,
     `terminal-green`, `blueprint`
   - 小红书图文 → `xiaohongshu-white`, `soft-pastel`, `rainbow-gradient`,
     `magazine-bold`
   - Academic / report → `academic-paper`, `editorial-serif`, `minimal-white`
   - 한국어 연수 / 강의 (large room) → full-deck `kr-lecture-neon` (→ references/kr-lecture-decks.md)
   - Edgy / cyber / launch → `cyberpunk-neon`, `vaporwave`, `y2k-chrome`,
     `neo-brutalism`
3. **Starting point.** One of the 14 full-deck templates, or scratch? Point
   to the closest `templates/full-decks/<name>/` and ask if it fits. If the
   user's content suggests something obvious (e.g. "我要做产品发布会" →
   `product-launch`), propose it confidently instead of asking blindly.

A good opening message looks like:

> 我可以给你做这份 PPT！先确认三件事：
> 1. 大致内容 / 页数 / 观众是谁？
> 2. 风格偏好？我建议从这 3 个主题里选一个：`tokyo-night`（技术分享默认好看）、`xiaohongshu-white`（小红书风）、`corporate-clean`（正式汇报）。
> 3. 要不要用我现成的 `tech-sharing` 全 deck 模板打底？

Only after those are clear, scaffold the deck and start writing.

## Quick start

1. **Scaffold a new deck.** From the repo root:
   ```bash
   ./scripts/new-deck.sh my-talk
   open examples/my-talk/index.html
   ```
2. **Pick a theme.** Open the deck and press `T` to cycle. Or hard-code it:
   ```html
   <link rel="stylesheet" id="theme-link" href="../assets/themes/aurora.css">
   ```
   Catalog in [references/themes.md](references/themes.md).
3. **Pick layouts.** Copy `<section class="slide">...</section>` blocks out of
   files in `templates/single-page/` into your deck. Replace the demo data.
   Catalog in [references/layouts.md](references/layouts.md).
4. **Add animations.** Put `data-anim="fade-up"` (or `class="anim-fade-up"`) on
   any element. On `<ul>`/grids, use `anim-stagger-list` for sequenced reveals.
   For canvas FX, use `<div data-fx="knowledge-graph">...</div>` and include
   `<script src="../assets/animations/fx-runtime.js"></script>`.
   Catalog in [references/animations.md](references/animations.md).
5. **Use a full-deck template.** Copy `templates/full-decks/<name>/` into
   `examples/my-talk/` as a starting point. Each folder is self-contained with
   scoped CSS. Catalog in [references/full-decks.md](references/full-decks.md)
   and gallery at `templates/full-decks-index.html`.
6. **Render to PNG.**
   ```bash
   ./scripts/render.sh templates/theme-showcase.html       # one shot
   ./scripts/render.sh examples/my-talk/index.html 12      # 12 slides
   ```

## Authoring rules (important)

- **Always start from a template.** Don't author slides from scratch — copy the
  closest layout from `templates/single-page/` first, then replace content.
- **Use tokens, not literal colors.** Every color, radius, shadow should come
  from CSS variables defined in `assets/base.css` and overridden by a theme.
  Good: `color: var(--text-1)`. Bad: `color: #111`.
- **Don't invent new layout files.** Prefer composing existing ones. Only add
  a new `templates/single-page/*.html` if none of the 30 fit.
- **Respect chrome slots.** `.deck-header`, `.deck-footer`, `.slide-number`
  and the progress bar are provided by `assets/base.css` + `runtime.js`.
- **Keyboard-first.** Always include `<script src="../assets/runtime.js"></script>`
  so the deck supports ← → / T / A / F / S / O / hash deep-links.
- **One `.slide` per logical page.** `runtime.js` makes `.slide.is-active`
  visible; all others are hidden.
- **Supply notes.** Wrap speaker notes in `<div class="notes">…</div>` inside
  each slide. Press S to open the overlay.
- **NEVER put presenter-only text on the slide itself.** Descriptive text like
  "这一页展示了……" or "Speaker: 这里可以补充……" or small explanatory captions
  aimed at the presenter MUST go inside `<div class="notes">`, NOT as visible
  `<p>` / `<span>` elements on the slide. The `.notes` class is `display:none`
  by default — it only appears in the S overlay. Slides should contain ONLY
  audience-facing content (titles, bullet points, data, charts, images).
- **Operator chrome must be HIDDEN by default, not just unobtrusive.** The
  keyboard-hint bar (`#help`, e.g. "← → 이동 · O 전체보기 · F 전체화면") and the
  presenter-mode button (`#pbtn`, "발표자 화면 S") are instructions for the
  *speaker*. On a projector or a shared screen the audience sees them, and they
  read as clutter the presenter forgot to remove. Ship them with
  `hidden style="display:none"` and keep the key handlers (← → / O / F / S)
  fully functional — the speaker knows the keys; the room does not need to.
  The same rule applies to anything else addressed to whoever is driving the
  deck. Only the slide-number HUD (`#hud`) stays visible, because it serves the
  audience ("어디까지 왔나"), not the operator. If the speaker wants the hints
  back on a rehearsal copy, they remove the two attributes.
- **16:9 is locked at every window size (letterbox). Never ship a deck that
  only fills one window size.** Design at **1920×1080 px** and let the stage
  scale: `assets/base.css` makes `.deck` a fixed 1920×1080 box centred with
  `transform: translate(-50%,-50%) scale(var(--deck-scale))`, and `runtime.js`
  sets `--deck-scale = min(innerWidth/1920, innerHeight/1080)` on load and
  resize. Consequences:
  - Size type, padding and gaps in **px against 1920×1080** — never `vw`/`vh`/
    `vmin` inside slides (they track the window, not the stage, and break the
    ratio). Window-relative units are allowed only for decoration outside `.deck`.
  - Any deck that does **not** use `base.css`/`runtime.js` (inlined single-file
    decks, `kr-lecture-neon`, fixed 1280×720 print decks) must carry the same
    two pieces itself — a `@media screen` block that centres the fixed-size
    slide with `transform: translate(-50%,-50%) scale(var(--s))` plus a
    `resize` listener that sets `--s = min(innerWidth/W, innerHeight/H)`.
    `@media print` keeps the slide at its original size.
  - **Verify before handing over**: open the deck in a wide window and in a
    narrow/tall window — the slide must stay 16:9, centred, unclipped, with no
    scrollbar, and `document.querySelectorAll('.slide')` must show no
    `scrollHeight > clientHeight`. A fixed `width:1280px;height:720px` slide
    with no screen scaling sticks to the top-left on big screens and is clipped
    on laptops — this shipped once (2026-10, 강서양천 7급 deck) and is the bug
    this rule exists to prevent.
- **The cover (slide 1) carries only the title and the organisation name.**
  No date, no duration ("60분", "4시간"), no audience ("5급 이상", "7급"),
  no speaker name, no pills/tag rows, no year in the kicker. When the schedule
  or audience changes, every one of those becomes a correction, and the deck
  can't be reused for another cohort or agency. Put that information in the
  speaker's lecture plan / `<aside class="notes">`, not on the slide. A
  subtitle is allowed only if it stays true regardless of when or for whom the
  talk is given. The template `templates/single-page/cover.html` shows a
  generic keynote cover with pills and a dated footer — **strip those** when
  using it for a lecture deck.
- **No footer or corner label carrying the audience, course name, date or
  other detail on any slide.** `.deck-footer`/`.deck-header` lines like
  "중학교 행정실 7급 · AI 행정업무 개선" or "교육연수원 · 강사명" are too small
  to read from the room and only add noise. Keep the bottom of the slide empty
  except the slide number (`.slide-number`/HUD). Chapter wayfinding is done by
  the chapter colour (top bar) and the chapter cover, not by footer text.
- **The first slide of every chapter gets a rich, eye-catching animation — every
  deck, by default.** The deck cover, each chapter cover / `section-divider`, and
  the closing slide are where the audience must *feel* that a new part starts.
  Body slides stay calm (at most one entry animation), chapter openers go big.
  A chapter opener stacks **three layers**:
  1. **Backdrop** — a `section-covers.css` layer (`fx-gear` / `fx-shrink` /
     `fx-build` / `fx-ray` / `fx-star`) chosen to match the chapter's meaning,
     tinted by the chapter's `--acc`.
  2. **Live canvas FX** — one `data-fx` effect behind the title (`particle-burst`,
     `shockwave`, `galaxy-swirl`, `constellation`, `starfield`, `orbit-ring`,
     `firework` for the closing, `knowledge-graph`/`neural-net` for AI chapters).
     Include `assets/animations/fx-runtime.js`; it starts on slide enter and
     stops on leave.
  3. **Title entry** — `data-anim` on the big chapter number and title
     (`zoom-pop`, `blur-in`, `glitch-in`, `neon-glow`, `stagger-list` for the
     chapter TOC), staggered 150–300 ms so the elements land in sequence.
  Rules: one distinct palette per chapter (the animation uses that chapter's
  accent); keep text readable over the FX (FX at `z-index:0`, content above,
  dim the canvas to ~0.35–0.6 opacity if it competes); **never animate body
  text that the audience must read while you talk**; leave
  `prefers-reduced-motion` handling intact. Inlined single-file decks that
  cannot load `assets/` must inline equivalent CSS keyframes for the opener —
  lift them from `templates/full-decks/kr-lecture-neon/` (5 cover animations).
  Check: step to each chapter opener and confirm the effect actually runs (a
  canvas that never starts is the usual failure — missing `fx-runtime.js`).

## Writing guide

See [references/authoring-guide.md](references/authoring-guide.md) for a
step-by-step walkthrough: file structure, naming, how to transform an outline
into a deck, how to choose layouts and themes per audience, how to do a
Chinese + English deck, and how to export.

## Catalogs (load when needed)

- [references/themes.md](references/themes.md) — all 36 themes with when-to-use.
- [references/layouts.md](references/layouts.md) — all 31 layout types.
- [references/animations.md](references/animations.md) — 27 CSS + 20 canvas FX animations.
- [references/full-decks.md](references/full-decks.md) — all 16 full-deck templates.
- [references/kr-lecture-decks.md](references/kr-lecture-decks.md) — **한국어 연수·강의용 덱** (large room / hundreds-on-Zoom): Korean line breaking, back-row sizing, chapter colour wayfinding, chart pitfalls, print-to-PDF, presenter window.
- [references/presenter-mode.md](references/presenter-mode.md) — **演讲者模式 + 逐字稿编写指南（技术分享/演讲必看）**.
- [references/authoring-guide.md](references/authoring-guide.md) — full workflow.

## File structure

```
html-ppt/
├── SKILL.md                 (this file)
├── references/              (detailed catalogs, load as needed)
├── assets/
│   ├── base.css             (tokens + primitives — do not edit per deck)
│   ├── fonts.css            (webfont imports)
│   ├── runtime.js           (keyboard + presenter + overview + theme cycle)
│   ├── themes/*.css         (36 token overrides, one per theme)
│   └── animations/
│       ├── animations.css   (27 named CSS entry animations)
│       ├── fx-runtime.js    (auto-init [data-fx] on slide enter)
│       ├── section-covers.css (5 CSS-only chapter-cover animations)
│       └── fx/*.js          (20 canvas FX modules: particles/graph/fireworks…)
├── templates/
│   ├── deck.html                  (minimal 6-slide starter)
│   ├── theme-showcase.html        (36 slides, iframe-isolated per theme)
│   ├── layout-showcase.html       (iframe tour of all 31 layouts)
│   ├── animation-showcase.html    (20 FX + 27 CSS animation slides)
│   ├── full-decks-index.html      (gallery of all 14 full-deck templates)
│   ├── full-decks/<name>/         (14 scoped multi-slide deck templates)
│   └── single-page/*.html         (31 layout files with demo data)
├── scripts/
│   ├── new-deck.sh                (scaffold a deck from deck.html)
│   └── render.sh                  (headless Chrome → PNG)
└── examples/demo-deck/            (complete working deck)
```

## Rendering to PNG

`scripts/render.sh` wraps headless Chrome at
`/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`. For multi-slide
capture, runtime.js exposes `#/N` deep-links, and render.sh iterates 1..N.

```bash
./scripts/render.sh templates/single-page/kpi-grid.html        # single page
./scripts/render.sh examples/demo-deck/index.html 8 out-dir    # 8 slides, custom dir
```

## Keyboard cheat sheet

```
←  →  Space  PgUp  PgDn  Home  End    navigate
F                                       fullscreen
S                                       open presenter window (magnetic cards: current/next/script/timer)
N                                       quick notes drawer (bottom overlay)
R                                       reset timer (in presenter window)
?preview=N                              URL param — force preview-only mode (single slide, no chrome)
O                                       slide overview grid
T                                       cycle themes (reads data-themes attr)
A                                       cycle demo animation on current slide
#/N in URL                              deep-link to slide N
Esc                                     close all overlays
```

## License & author

MIT. Copyright (c) 2026 lewis &lt;sudolewis@gmail.com&gt;.
