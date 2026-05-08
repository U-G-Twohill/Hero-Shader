# Hero Shader Parameters

Every value the shader takes, what it does, default, and a sensible range to play within.

All parameters are optional — set only the ones you want to override. Rest take defaults.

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

## Warp distortion

Distortion applied to the lines, giving them an organic look.

| Parameter | Default | Range | What it does |
|---|---|---|---|
| `warpFrequency` | `0.5` | `0`–`3` | Distortion tightness. Higher = tighter swirls. |
| `warpAmplitude` | `1.0` | `0`–`3` | Distortion strength. `0` = perfectly straight horizontal lines. Higher = chaotic. |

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

## Mobile auto-reductions

When the script detects `window.innerWidth <= 768`, these defaults kick in instead of the standard ones (production `shader-bg.js` only — playground always renders at full quality):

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
```
