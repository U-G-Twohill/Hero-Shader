# Hero Shader

A small WebGL background animation library: animated flowing lines with customisable warp, glow, and travelling-circle accents. Designed to live behind a page hero, configurable per-page via a single `data-shader` JSON attribute.

Originally built for [icumediadesign.co.nz](https://icumediadesign.co.nz). Extracted to this repo so the same shader can be reused across other client sites and iterated on independently of any one project.

---

## What's in this repo

```
Hero-Shader/
├── README.md              ← you are here
├── playground.html        ← live tuner (open in browser)
├── src/
│   └── shader-bg.js              ← unified shader (uniform-driven, used everywhere)
├── examples/
│   └── basic-integration.html    ← minimal "drop into a page" example
└── docs/
    ├── parameters.md             ← every parameter, what it does, sane ranges
    └── palette-system.md         ← per-page palette research note
```

---

## How to use it on any site

**1.** Copy `src/shader-bg.js` into your site's JS folder.

**2.** Add a `<header>` with a `data-shader` attribute and any per-page settings:

```html
<header class="header" data-shader='{"lineCount":12,"overallSpeed":0.15,"lineColor":[0.0,0.5,1.0,0.5]}'>
    <div class="header-content">
        <h1>Your Page Title</h1>
    </div>
</header>
```

**3.** Add a tiny bit of CSS so the canvas fills the header:

```css
.header { position: relative; overflow: hidden; }
.shader-canvas { position: absolute; inset: 0; width: 100%; height: 100%; }
.header > *:not(.shader-canvas) { position: relative; z-index: 1; }
```

**4.** Include the script before `</body>`:

```html
<script src="js/shader-bg.js"></script>
```

That's it. The shader picks up the first element with `data-shader` (or falls back to `.header`), parses the JSON, and renders. It auto-pauses when offscreen or the tab is hidden, and respects `prefers-reduced-motion`.

---

## How to tune a configuration for a new page

1. Open `playground.html` in any browser (no build step — just file:// or a static server).
2. Either start from a preset (Home / About / etc.) or a blank slate (Defaults), then move sliders / pick colours until the hero looks right.
3. Click **Copy minimal JSON**.
4. Paste into your page's `<header data-shader='...'>` attribute.

The minimal JSON only contains values that differ from the shader defaults — small and explicit. The full JSON is also available if you want every value listed for clarity.

See [`docs/parameters.md`](docs/parameters.md) for what each parameter does.

---

## How to roll, save, and share a look (Phase 2)

The shader has a built-in seeded random preset generator. In the playground:

1. Click **🎲 Roll** until you see a look you like (or press <kbd>R</kbd>).
2. Optionally constrain the roll with the **archetype** dropdown (calm / dense / neon / vapor / sketch / glitch / minimal / chaotic).
3. Tweak any sliders to taste.
4. Click **💾 Save** to keep it (saved to your browser's localStorage).
5. Click **Copy** to grab a shareable URL like `playground.html#s=H4G7Z2X&a=neon` — anyone who opens it sees the same look.

For production, drop a seed straight into your hero:

```html
<header data-shader='{"seed":"H4G7Z2X","archetype":"neon"}'>...</header>
```

Or rotate through multiple seeds automatically:

```html
<header data-shader-cycle='{"seeds":["H4G7Z2X","B3D8E1Y"],"hold":12,"morph":4}'>...</header>
```

See [`examples/auto-cycle-integration.html`](examples/auto-cycle-integration.html) for a full auto-cycle example. Full API and the 8 archetypes documented in [`docs/parameters.md`](docs/parameters.md).

---

## One file, one build

`src/shader-bg.js` powers both production sites and the playground. It's uniform-driven (every parameter is a GLSL uniform), so the shader compiles exactly once per page load — quality-tier downgrades and playground edits update uniforms only. Earlier versions split this into two near-duplicate files; v2 unified them.

If you change parameters in production code, you change them via the `data-shader` JSON attribute — no JS changes needed.

---

## Browser support

- WebGL 1.0 (every browser made in the last decade)
- ES5+ (no transpilation needed)
- Auto-skips on browsers without WebGL or with `prefers-reduced-motion: reduce` set

---

## Roadmap / future work

The full upgrade plan lives at [`plans/2026-05-08-v2-roadmap.md`](plans/2026-05-08-v2-roadmap.md). Five phases.

**Phase 1 (delivered):** schema-as-data, IQ cosine palette, IQ-style domain warp, in-shader post-FX (vignette, chromatic aberration, film grain, kaleidoscope), per-parameter LFO modulation, unified production+playground build. See [`docs/parameters.md`](docs/parameters.md) for the new parameters.

**Phase 2 (delivered):** seeded random preset generation (mulberry32 + cyrb53), 8 archetypes (calm / dense / minimal / chaotic / neon / vapor / sketch / glitch), 7-char Crockford-base32 seed codes, URL hash sync (`#s=…`), localStorage favourites with seed+delta encoding, smooth parameter morphing (log-correct + shortest-arc HSL hue lerp), auto-cycle mode for production via `data-shader-cycle`, schema versioning + migration scaffold. See the "Seeds & generative system" section in [`docs/parameters.md`](docs/parameters.md).

**Coming up:**

- **Phase 3 — Multi-pass architecture.** FBO pipeline, bloom, feedback (MilkDrop family), and new pattern modes (Truchet, Voronoi, Julia fractal). Will introduce the first schema migration.
- **Phase 4 — Music reactivity.** File / mic / Chrome-tab audio sources, three reactivity modes (Off / Mood / Direct), six audio uniforms.
- **Phase 5 — Polish.** Tweakpane editor in the playground, input bus (mouse / scroll / orientation), Evolve UI, reaction-diffusion as a bonus pattern.

Background research is in [`outputs/research/`](outputs/research/).

---

## License

Use it as you like.
