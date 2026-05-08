# Hero Shader Parameters

Every value the shader takes, what it does, default, and a sensible range to play within.

All parameters are optional — set only the ones you want to override. Rest take defaults.

## Schema as data

In v2 every parameter is declared once in a single `SCHEMA` object at the top of `src/shader-bg.js` and exposed read-only at `window.HeroShader.schema`. The renderer, the playground UI, and (in later phases) the seeded randomiser, validator, and migration system all read from this same declaration. This document mirrors the schema for human reference; the schema is the source of truth.

Configurations using only v1 parameters render byte-identical to v1 — every Phase 1 addition (palette mode, domain warp, post-FX, LFOs) defaults to off / neutral.

---

## Colours

Each colour is a vec4 array `[r, g, b, a]` with values 0.0–1.0.

| Parameter | Default | What it does |
|---|---|---|
| `bgColor1` | `[0.059, 0.075, 0.094, 1.0]` | Left-side gradient colour of the background |
| `bgColor2` | `[0.06, 0.14, 0.28, 1.0]` | Right-side gradient colour |
| `lineColor` | `[0.0, 0.48, 1.0, 0.6]` | Colour and opacity of the flowing lines (and circles) |

The two background colours mix horizontally across the canvas — left to right — so a subtle hue shift between them creates a sense of depth.

---

## Motion

| Parameter | Default | Sensible range | What it does |
|---|---|---|---|
| `overallSpeed` | `0.2` | `0.05`–`0.5` | Master speed multiplier. Affects line drift, warp evolution, and circle travel together. Lower = contemplative; higher = energetic. |

---

## Lines

| Parameter | Default | Range | What it does |
|---|---|---|---|
| `lineCount` | `16` | `4`–`30` | Number of flowing lines drawn each frame. More = denser. Mobile defaults to 8 to save GPU cycles. |
| `minLineWidth` | `0.02` | `0`–`0.1` | Thinnest line allowed. |
| `maxLineWidth` | `0.2` | `0.05`–`0.5` | Thickest line allowed. Each line gets a random width between these bounds. |
| `lineFrequency` | `0.2` | `0.05`–`1.0` | How rapidly the lines wave (oscillation rate). |
| `lineAmplitude` | `1.0` | `0`–`3` | Wave height. Higher = more dramatic vertical sway. |

---

## Glow

| Parameter | Default | Range | What it does |
|---|---|---|---|
| `glowSpread` | `0.5` | `0`–`2` | Smooth-line halo intensity. `0` = sharp line only, no glow. `0.5` = balanced (default). Higher = more diffuse halo around each line. |

The shader draws each line as two passes — a sharp inner edge plus a soft halo. `glowSpread` scales just the halo.

---

## Circles

Small bright dots that travel along each line, regularly spaced.

| Parameter | Default | Range | What it does |
|---|---|---|---|
| `circleRadius` | `0.01` | `0`–`0.05` | Bubble size. Set to `0` to disable circles entirely. |
| `circleBrightness` | `4.0` | `0`–`10` | Bubble glow strength. Set to `0` to disable. |
| `circleSpacing` | `25.0` | `5`–`50` | How far apart bubbles are along their travel path. Lower = more bubbles visible at once. |

---

## Line warp distortion

Per-line distortion applied to each plasma line, giving them an organic look. (Distinct from the new **Domain warp** below, which transforms the whole world-space coordinate before the line pattern is sampled.)

| Parameter | Default | Range | What it does |
|---|---|---|---|
| `warpFrequency` | `0.5` | `0`–`3` | Distortion tightness. Higher = tighter swirls. |
| `warpAmplitude` | `1.0` | `0`–`3` | Distortion strength. `0` = perfectly straight horizontal lines. Higher = chaotic. Mobile: `0.6`. |

---

## Domain warp (Phase 1)

IQ-style recursive coordinate warp applied **before** the plasma pattern, using FBM (fractal Brownian motion) to push the whole sample space around. Different beast from line warp — line warp wobbles each line individually; domain warp deforms the underlying coordinate field. Stack them for organic chaos.

| Parameter | Default | Range | What it does |
|---|---|---|---|
| `domainWarpDepth` | `0` | `0`–`2` | `0` = off (default; v1 behaviour). `1` = single noise warp. `2` = recursive (IQ "warping a warping" — the painted-flame look). |
| `domainWarpScale` | `1.0` | `0`–`5` | Frequency of the warp noise. Higher = tighter, more turbulent. |
| `domainWarpAmplitude` | `0.0` | `0`–`3` | Strength of the warp displacement. `0` = no warp regardless of depth. |

Reference: [Inigo Quilez — Painting a Picture](https://iquilezles.org/articles/warp/).

---

## Spread

Controls how lines distribute vertically and horizontally.

| Parameter | Default | Range | What it does |
|---|---|---|---|
| `offsetFrequency` | `0.5` | `0`–`2` | How much each line's position varies along the X axis. |
| `minOffsetSpread` | `0.6` | `0`–`2` | Minimum vertical gap between lines. |
| `maxOffsetSpread` | `2.0` | `0`–`5` | Maximum vertical gap. |

---

## Scale

| Parameter | Default | Range | What it does |
|---|---|---|---|
| `scale` | `5.0` | `1`–`15` | Zoom level. Higher = more zoomed out (more lines visible at once). Lower = closer in (lines look bigger). |

---

## Palette (Phase 1)

Inigo Quilez's cosine palette function: `colour(t) = a + b · cos(2π · (c · t + d))`. Four `vec3`s define an entire palette; varying `t` walks through it smoothly. `paletteMode = 'fixed'` (default) reproduces v1 behaviour exactly — the lines use `lineColor`. `paletteMode = 'iq-cosine'` overrides per-line RGB with the palette function (alpha still comes from `lineColor`).

| Parameter | Default | Range / type | What it does |
|---|---|---|---|
| `paletteMode` | `'fixed'` | `'fixed'` \| `'iq-cosine'` | Switch between fixed `lineColor` and the IQ palette function. |
| `paletteA` | `[0.5, 0.5, 0.5]` | vec3 0–1 | Offset (where the cosine wave is centred). |
| `paletteB` | `[0.5, 0.5, 0.5]` | vec3 0–1 | Amplitude (how far each channel swings). |
| `paletteC` | `[1.0, 1.0, 1.0]` | vec3 ≥ 0 | Frequency (cycles across the palette index). |
| `paletteD` | `[0.0, 0.33, 0.67]` | vec3 0–1 | Phase per channel — the colour you actually see. |
| `paletteSpeed` | `0.0` | `0`–`1` | How fast the palette index advances over time. `0` = static palette, `0.05`–`0.2` = pleasant cycling. |

Reference: [Inigo Quilez — Palettes](https://iquilezles.org/articles/palettes/).

---

## Post-FX (Phase 1)

Single-pass post-processing: kaleidoscope UV transform, vignette, chromatic aberration, film grain. All default to off so v1 configurations render unchanged.

| Parameter | Default | Range | What it does |
|---|---|---|---|
| `kaleidoscopeSegments` | `0` | `0`–`12` (int) | `0` = disabled. `4`–`12` = mirrored radial fold count. Pairs well with domain warp for mandalas. |
| `vignette` | `0.0` | `0`–`1` | Edge darkening. `0.3`–`0.7` is a tasteful range. |
| `chromaticAberration` | `0.0` | `0`–`0.05` | RGB shift amount, scales radially from centre. **Costs 3× pattern compute when > 0**, free when 0 — opt-in only. |
| `filmGrain` | `0.0` | `0`–`0.5` | Static / noise overlay amount. |

---

## Seeds & generative system (Phase 2)

Phase 2 adds deterministic, archetype-constrained random preset generation. Pass a `seed` in `data-shader` (or visit `#s=…`) and the shader rolls a coherent look from that seed. Save favourites in the playground, share them as URLs, or auto-cycle a curated list on production sites.

### How it works

```
seed (string or int)
  → cyrb53 hash → 32-bit int
  → mulberry32 PRNG
  → archetype pick (deterministic from seed if not specified)
  → constrained sampling per param (uses schema's range/goodRange/scale)
  → coupling rules + validation (rejection-sample once on failure)
  → preset
```

Same seed → same preset, every time.

### `seed` and `archetype` in `data-shader`

```html
<!-- Render a specific seed -->
<header data-shader='{"seed":"H4G7Z2X"}'>...</header>

<!-- Pin to an archetype as well -->
<header data-shader='{"seed":"H4G7Z2X","archetype":"neon"}'>...</header>

<!-- Seed plus explicit overrides (the override wins per-param) -->
<header data-shader='{"seed":"H4G7Z2X","warpAmplitude":1.5}'>...</header>
```

URL hash overrides any seed in `data-shader`: visiting `mysite.com/page#s=B3D8E1Y` always renders that seed regardless of the page's default. The hash also accepts `&a=neon` to pin the archetype.

### Archetypes

Each archetype is a parameter constraint that biases sampling toward a coherent mood. Pass `"random archetype"` (or omit) to let the seed pick.

| Name | Feel |
|---|---|
| `calm` | Slow, sparse, soft glow, no domain warp. Hero / About pages. |
| `dense` | Many tight lines, mid-warp, balanced glow. Landing pages. |
| `minimal` | Few lines, no circles, low motion. Editorial / docs sites. |
| `chaotic` | Fast, recursive domain warp, chromatic aberration. Energetic content. |
| `neon` | Bright cyan/magenta lines on dark blue/purple, heavy glow. |
| `vapor` | IQ palette in pink/cyan/yellow, dreamy with grain + vignette. |
| `sketch` | High-contrast white-on-near-black, sharp lines, no glow, grain. |
| `glitch` | Heavy chromatic aberration + grain, mid-density warp. |

### Auto-cycle (production)

For pages that should rotate through multiple looks, use a separate `data-shader-cycle` attribute. The shader holds each preset for `hold` seconds, morphs to the next over `morph` seconds, and loops indefinitely.

```html
<!-- Bare seed list -->
<header data-shader-cycle='{"seeds":["H4G7Z2X","B3D8E1Y"],"hold":12,"morph":4}'>...</header>

<!-- Per-entry archetype + delta -->
<header data-shader-cycle='{"presets":[
  {"seed":"H4G7Z2X","archetype":"neon"},
  {"seed":"B3D8E1Y","archetype":"vapor","delta":{"warpAmplitude":1.5}}
],"hold":10,"morph":3}'>...</header>
```

When `data-shader-cycle` is present it overrides any single-seed `data-shader` config. Default `hold` is 12s, `morph` is 4s. Set `"morph":0` for instant jumps.

See [`examples/auto-cycle-integration.html`](../examples/auto-cycle-integration.html) for a complete production example.

### Saved favourites & sharing

In the playground, click 💾 Save to add the current seed (with any tweaks you've made) to localStorage. Saved entries appear in the Favourites panel:

- Click a name to **morph** to it (smooth, ~1.5s).
- Click **Jump** to load instantly.
- Click ✕ to delete.
- Toggle **Auto-cycle favourites** to rotate through saved looks (needs ≥ 2).

Saved-preset format (one entry per favourite, persisted in `localStorage` under `heroshader.favourites.v1`):

```json
{
  "id": "a1b2c3",
  "schemaVersion": 1,
  "seed": "H4G7Z2X",
  "archetype": "neon",
  "name": "Cobalt drift",
  "createdAt": 1715200000000,
  "delta": { "warpAmplitude": 1.2 }
}
```

`delta` only contains parameters tweaked after rolling. Empty `delta` = fully reproducible from `seed + archetype`.

### Schema versioning

Every saved preset is stamped with `schemaVersion: 1` (the v2.0 schema). Future param additions in Phase 3+ will increment this and ship migration functions, so old saves will continue to render correctly. Unmigrated presets log a warning but still load with defaults for missing params.

### Public API

```js
window.HeroShader.seeds.roll(seedInput, archetypeName?)  // applies a rolled preset
window.HeroShader.seeds.rerollRandom(archetypeName?)     // fresh random seed
window.HeroShader.seeds.encode(intSeed)                  // int → "H4G7Z2X"
window.HeroShader.seeds.decode(seedString)               // "H4G7Z2X" → int
window.HeroShader.seeds.current()                        // { seed, archetype }
window.HeroShader.seeds.list()                           // saved favourites
window.HeroShader.seeds.save(name)                       // save current
window.HeroShader.seeds.delete(id)
window.HeroShader.seeds.rename(id, newName)
window.HeroShader.seeds.load(id)                         // jump
window.HeroShader.seeds.loadAndMorph(id, durationMs?)
window.HeroShader.seeds.startCycle(seedList, hold?, morph?)
window.HeroShader.seeds.stopCycle()
window.HeroShader.seeds.morphTo(targetParams, durationMs?)
window.HeroShader.archetypes                             // list of archetype names
window.HeroShader.schemaVersion                          // 1
```

### Notes on determinism

- Same seed → same preset, on the same code version. Floating-point ops are stable across modern browsers in practice.
- LFO sample-and-hold becomes deterministic when the preset has a seed (Phase 1 LFOs without a seed continue using `Math.random()`).
- Param iteration order in the sampler follows `Object.keys(SCHEMA)` insertion order. Reordering the schema would change rolls; new params should always be appended at the end.

---

## LFOs (Phase 1)

JavaScript-side parameter modulation evaluated each frame. Drop a small `lfos` array into your `data-shader` JSON to make any numeric param oscillate.

```json
{
  "lineCount": 16,
  "warpAmplitude": 0.5,
  "lfos": [
    { "param": "warpAmplitude", "shape": "sine", "rate": 0.05, "amp": 0.4 },
    { "param": "lineFrequency", "shape": "triangle", "rate": 0.03, "amp": 0.1 }
  ]
}
```

| Field | Type | Notes |
|---|---|---|
| `param` | string | Must be a `float`/`int` parameter from the schema. |
| `shape` | enum | `'sine'`, `'triangle'`, `'square'`, `'ramp'`, or `'sh'` (sample-and-hold). |
| `rate` | number > 0 | Cycles per second. `0.05` = a slow 20-second cycle; `1.0` = once per second. |
| `amp` | number ≥ 0 | Peak deviation from the base value. Output is in `[-amp, +amp]`. |
| `phase` | number 0–1 | Optional. Cycle offset; useful when stacking multiple LFOs. |

Up to **4 LFOs** active at once. Each output is added to the parameter's base value and clamped to the schema's `range`. Sample-and-hold uses `Math.random()` (non-seedable in Phase 1; the seeded PRNG arrives in Phase 2).

---

## Quality tiers (auto-downgrade on low FPS)

`shader-bg.js` starts at the **high** tier and drops one tier when the rolling 1-second FPS falls below 45. It does not auto-upgrade — once dropped, it stays.

| Tier      | Adjustments to the page's full settings                                                  |
|-----------|------------------------------------------------------------------------------------------|
| `high`    | None — full settings, full DPR (max 2 on retina)                                         |
| `medium`  | `lineCount` × 0.75, `lineColor` alpha × 0.9, DPR clamped to 1                            |
| `low`     | `lineCount` × 0.5, `scale` × 1.2, `warpAmplitude` × 0.5, alpha × 0.85, DPR clamped to 1  |
| `minimal` | `lineCount` = 4, `glowSpread` = 0, `circleRadius` = 0, `circleBrightness` = 0, DPR = 1   |

In v2 these adjustments are **uniform-only updates** — the shader compiles exactly once per page load. (v1 recompiled on every tier change; v2 dropped that to avoid the hitch and to make playground edits seamless.) The next 1-second window measures the new tier's framerate; if still below 45, it drops again. Floor is `minimal`.

### Manual override

Lock the shader to a specific tier (e.g. for testing or for a known low-end device):

```js
localStorage.setItem('shader-quality', 'minimal');  // 'high' | 'medium' | 'low' | 'minimal'
location.reload();
```

When an override is set, auto-downgrade is disabled. To restore default behaviour:

```js
localStorage.removeItem('shader-quality');
location.reload();
```

A console message logs each tier change: `shader-bg: dropping quality from medium → low due to low FPS`.

---

## Mobile auto-reductions

When the script detects `window.innerWidth <= 768`, the schema's `defaultMobile` field kicks in for any param that defines one:

- `lineColor` alpha: 0.6 → 0.4
- `overallSpeed`: 0.2 → 0.12
- `lineCount`: 16 → 8
- `lineAmplitude`: 1.0 → 0.8
- `warpAmplitude`: 1.0 → 0.6
- `circleBrightness`: 4.0 → 3.0
- DPR clamped to 1 (vs 2 on desktop)

You can still override any of these via `data-shader` if you want a richer mobile look — the auto-reductions only apply when you don't specify a value.

---

## Example configurations

```html
<!-- Subtle, slow, contemplative — good for "About" pages -->
<header class="header" data-shader='{"overallSpeed":0.12,"lineCount":10,"warpAmplitude":0.6}'>...</header>

<!-- Energetic, dense — good for landing pages -->
<header class="header" data-shader='{"overallSpeed":0.25,"lineCount":18,"warpAmplitude":1.3}'>...</header>

<!-- Warm hue shift — good for action / contact pages -->
<header class="header" data-shader='{"lineColor":[1.0,0.4,0.3,0.5],"bgColor2":[0.2,0.1,0.05,1.0]}'>...</header>

<!-- Lines only, no circles -->
<header class="header" data-shader='{"circleRadius":0,"circleBrightness":0}'>...</header>

<!-- Sharp, glow-less for a more technical feel -->
<header class="header" data-shader='{"glowSpread":0,"warpAmplitude":0.3}'>...</header>

<!-- Phase 1: Domain-warped flow, IQ "painted flame" look -->
<header class="header" data-shader='{"lineCount":8,"overallSpeed":0.12,"warpAmplitude":0.4,"domainWarpDepth":2,"domainWarpScale":0.6,"domainWarpAmplitude":1.2,"glowSpread":1.0}'>...</header>

<!-- Phase 1: Mandala (kaleidoscope + vignette) -->
<header class="header" data-shader='{"lineCount":12,"overallSpeed":0.1,"kaleidoscopeSegments":8,"warpAmplitude":0.6,"vignette":0.4}'>...</header>

<!-- Phase 1: IQ palette + grain + chromatic aberration -->
<header class="header" data-shader='{"lineCount":18,"paletteMode":"iq-cosine","paletteD":[0.0,0.33,0.67],"paletteSpeed":0.08,"chromaticAberration":0.008,"vignette":0.3,"filmGrain":0.05}'>...</header>

<!-- Phase 1: LFO modulating warp amplitude (slow breathing) -->
<header class="header" data-shader='{"warpAmplitude":1.0,"lfos":[{"param":"warpAmplitude","shape":"sine","rate":0.05,"amp":0.6}]}'>...</header>
```
