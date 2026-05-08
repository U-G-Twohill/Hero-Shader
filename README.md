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
│   ├── shader-bg.js              ← production version (constants, fastest)
│   └── shader-bg-playground.js   ← tuner version (uniforms, live-updating)
├── examples/
│   └── basic-integration.html    ← minimal "drop into a page" example
└── docs/
    └── parameters.md             ← every parameter, what it does, sane ranges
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

## Production vs Playground build

Two JS files do almost the same thing:

- **`shader-bg.js`** — bakes config values as compile-time GLSL constants. Slightly faster at runtime. Used in production sites.
- **`shader-bg-playground.js`** — uses GLSL uniforms instead, so values can be updated live from JS. Used by the tuner page only. Not for production.

If you change parameters in production code, you change them via the `data-shader` JSON attribute — no JS changes needed.

---

## Browser support

- WebGL 1.0 (every browser made in the last decade)
- ES5+ (no transpilation needed)
- Auto-skips on browsers without WebGL or with `prefers-reduced-motion: reduce` set

---

## Roadmap / future work

This is a v1 extraction. Things that aren't here yet but probably should be:

- **Performance fallback system** — measure FPS, progressively reduce quality if a device can't keep up. Currently only a binary mobile/desktop split.
- **Per-page palette system** based on colour psychology — see [`docs/palette-system.md`](docs/palette-system.md) once that research is in.
- **Click / mouse interaction** — perturb the shader where the user touches.
- **Logo eye-blink animation** for the ICU logo specifically — tracked separately.
- **Alternative shader patterns** beyond flowing lines (orbs, Voronoi cells, particle field) selectable per-page.

---

## License

Use it as you like.
