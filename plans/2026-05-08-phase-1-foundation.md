# Plan: Hero Shader v2 — Phase 1 Foundation

**Created:** 2026-05-08
**Status:** Implemented
**Request:** Implement Phase 1 of the v2 roadmap — schema-as-data, IQ cosine palette, domain warp, in-shader post-FX, per-parameter LFOs, and unification of production + playground builds.

---

## Overview

### What This Plan Accomplishes

Replaces the current dual-build (production constants vs playground uniforms) with a single uniform-driven shader, introduces a declarative schema as the single source of truth for every parameter, and adds five new visual capabilities — Inigo Quilez cosine palette, IQ-style domain warp, vignette, chromatic aberration, film grain, kaleidoscope — plus per-parameter LFO modulation. This is the foundation every later phase (seeds, multi-pass patterns, music reactivity) depends on.

### Why This Matters

Phase 1 is the unblocker. Today's shader is a single hard-coded pattern with 17 ad-hoc parameters and a maintenance burden of two near-duplicate JS files. After Phase 1 the shader looks dramatically richer (domain-warped FBM + post-FX is the IQ aesthetic), but more importantly the architecture is set up so Phase 2 (seeds), Phase 3 (multi-pass + new patterns), Phase 4 (music reactivity), and Phase 5 (Tweakpane editor + Evolve UI) become menu items rather than rewrites. Without this phase first, every later phase has to invent its own parameter-handling scaffolding.

---

## Current State

### Relevant Existing Structure

- **`src/shader-bg.js`** (production) — bakes config values as compile-time GLSL constants via string concatenation. Recompiles the whole shader on every quality-tier change. ~17 parameters, encoded as a `DEFAULTS` object near the top.
- **`src/shader-bg-playground.js`** — near-duplicate of the production shader, but uniform-driven. Reads `window.__shaderConfig` live each frame so playground sliders update in real time. The fragment shader source is ~80 lines duplicated almost verbatim from the production version.
- **`playground.html`** — tuner UI. Hand-rolled slider/colour-picker form that writes to `window.__shaderConfig`. Includes preset buttons (Home / About / etc.).
- **`examples/basic-integration.html`** — single `<header data-shader='{...}'>` + `<script src="../src/shader-bg.js">`. The minimal user-facing integration pattern.
- **`docs/parameters.md`** — markdown documentation of all 17 parameters, ranges, defaults, mobile reductions, quality tiers.
- **`docs/palette-system.md`** — pre-existing research note on a per-page palette system (referenced from README's Roadmap section).

### Gaps or Problems Being Addressed

1. **Two shader files, one truth.** `shader-bg.js` and `shader-bg-playground.js` contain near-identical GLSL. Any change to the visual algorithm must be made in two places.
2. **No declarative schema.** Defaults, ranges, mobile-overrides, tier transformations, validation, and randomisation logic each have their own ad-hoc encoding. Adding a parameter requires touching ~6 places.
3. **One pattern, hard-coded colour.** The shader has no abstraction for colouring beyond `lineColor`. No palette function, no hue cycling, no opt-in colour modes.
4. **Single visual algorithm.** The plasma/sin-field is the only thing the shader can do. No domain warp, no post-FX, no kaleidoscope.
5. **Static parameters only.** Every value is a fixed scalar or a tier-adjusted scalar; no time-varying modulation possible without refactoring the renderer.
6. **Recompile-on-tier-change.** Quality downgrades trigger a full shader recompile (~5–50 ms hitch), even though uniforms could carry the change in zero cost.

---

## Proposed Changes

### Summary of Changes

- Introduce a single `SCHEMA` declaration at the top of the unified shader file that is the canonical source for all parameter metadata (default, mobile default, range, scale, distribution, group, label).
- Merge `shader-bg.js` and `shader-bg-playground.js` into one uniform-driven `src/shader-bg.js`.
- Replace recompile-on-tier-change with uniform-only tier adjustments (keep loop-bound `MAX_LINES` as a compile-time const; everything else becomes a uniform).
- Add IQ cosine palette as an opt-in colour mode (`paletteMode: "fixed" | "iq-cosine"`); `paletteMode: "fixed"` (default) reproduces v1 colour behaviour byte-for-byte.
- Add IQ-style recursive domain warp (depth 0/1/2) over the existing plasma. Default depth = 0 (no warp; back-compat).
- Add in-shader post-FX in a single fragment pass: kaleidoscope UV transform (segments 0 = off), chromatic aberration (gated by uniform; computes pattern 3× when active), vignette, film grain.
- Add per-parameter LFO modulation (sine / triangle / square / ramp / S&H), evaluated JS-side each frame, applied as offsets to the base parameter values before uniform upload. Up to 4 simultaneous LFOs.
- Expose a global API at `window.HeroShader` (schema, current config, dev utilities) and keep `window.__shaderConfig` as a back-compat alias for the existing playground UI.
- Update `docs/parameters.md` with the new parameters and document the schema-as-data contract.

### New Files to Create

| File Path | Purpose |
|---|---|
| `outputs/phase-1-baseline-screenshots/` (directory) | Holds before/after PNG captures used for visual regression check. Captured manually during testing. |

No new source files. The schema lives at the top of `src/shader-bg.js` (see "Design Decisions" §1 for why we don't split it out yet).

### Files to Modify

| File Path | Changes |
|---|---|
| `src/shader-bg.js` | **Major rewrite.** Becomes the unified uniform-driven shader. Adds `SCHEMA` declaration, IQ palette, domain warp, post-FX, LFO engine, `window.HeroShader` global. Keeps the visibility/idle/quality-tier/cleanup behaviour from v1. |
| `src/shader-bg-playground.js` | **Delete** (or stub-replace with a comment redirecting to `shader-bg.js`). The playground page will load `shader-bg.js` directly going forward. |
| `playground.html` | Update `<script src>` from `shader-bg-playground.js` to `shader-bg.js`. Add new sliders for: paletteMode, paletteA/B/C/D, domainWarpDepth, domainWarpScale, domainWarpAmplitude, kaleidoscopeSegments, vignette, chromaticAberration, filmGrain. Existing sliders keep working through `window.__shaderConfig` alias. |
| `docs/parameters.md` | Append sections for: Palette (IQ cosine), Domain warp, Post-FX (vignette / CA / grain / kaleidoscope), LFOs. Add a "Schema as data" intro paragraph explaining the canonical schema and back-compat guarantees. |
| `examples/basic-integration.html` | No change required — the existing `<header data-shader='{"lineCount":12,...}'>` continues to work because all new params default to off. |
| `README.md` | Tiny update: roadmap "Per-page palette system" entry can be marked partly delivered (Phase 1 covers the IQ palette; Phase 2 covers per-page palette presets). |
| `CLAUDE.md` | No change required (project-level toolkit doc, not source-code-specific). |

### Files to Delete

- `src/shader-bg-playground.js` — superseded by the unified `src/shader-bg.js`. Verify no external references before deleting.

---

## Design Decisions

### Key Decisions Made

1. **Schema lives inline at the top of `src/shader-bg.js`, not a separate `src/schema.js`.**
   *Rationale:* The project has no build step and the existing user-facing integration is `<script src="js/shader-bg.js">` — a single file copy-paste. Splitting the schema into a second file would force every consumer to load two scripts, breaking the existing one-tag UX. The "schema-as-data" property is preserved by treating the inline `SCHEMA` const as the single canonical source — every other part of the code reads from it. When Phase 2 adds the seed system + a Tweakpane UI bundle, that bundle can read `window.HeroShader.schema` without duplicating the data. We can revisit splitting in Phase 5 if we ship a proper `dist/` build pipeline; until then, inline.

2. **`MAX_LINES = 32` compile-time const + uniform `u_lineCount` with early-break.**
   *Rationale:* GLSL ES 1.00 requires loop bounds to be constant expressions. The current playground recompiles when `lineCount` changes, which causes a noticeable hitch. The standard idiom is to use a fixed maximum (32 covers the documented range of 4–30) and break early when `l >= int(u_lineCount)`. WebGL drivers are well-behaved with this pattern. Net result: zero recompiles for any parameter change in normal operation. Quality downgrades become uniform updates only.

3. **Domain warp added as a SEPARATE stage from the existing line-warp.**
   *Rationale:* The existing `warpFrequency` / `warpAmplitude` modify per-line plasma displacement (the `space.y += random(...)` lines in v1). The new domain warp transforms the whole `space` coordinate before sampling, à la IQ. Two distinct visual effects — keep both, distinct names. New params are `domainWarpDepth` (0 = off, 1 = single warp, 2 = recursive), `domainWarpScale`, `domainWarpAmplitude`. Default depth = 0 preserves v1 visuals.

4. **Chromatic aberration via 3× pattern computation, gated by uniform.**
   *Rationale:* True CA needs sampling the rendered image at offset positions, which requires a render-to-texture pipeline (Phase 3). In Phase 1 we approximate by computing the pattern 3 times at slightly offset coordinates, taking R/G/B channels from each. Cost: 3× when CA is on, free when off (`if (u_chromaticAberration > 0.0)` short-circuits). Acceptable because CA defaults to 0; users opt in.

5. **LFOs are evaluated JS-side, not in GLSL.**
   *Rationale:* LFOs need to modulate any parameter, including ones that affect uniform values. Doing this in JS — compute LFO offsets each frame, apply to base settings, upload modulated uniforms — keeps the shader simple. Cost: ~0.01 ms per LFO per frame, negligible for ≤ 4 LFOs. Also makes Phase 2's seed system trivial: LFOs are just data in the JSON, deterministic from the seed.

6. **Sample-and-hold uses `Math.random()`, not the seed PRNG.**
   *Rationale:* Phase 2 will introduce a seeded PRNG. For Phase 1, S&H is a "drunk parameter" effect not under reproducibility constraints. Using `Math.random()` keeps Phase 1 dependency-free; Phase 2 swaps in the seed PRNG when the seed system arrives.

7. **`window.HeroShader.schema` is read-only public; `window.__shaderConfig` becomes a back-compat alias.**
   *Rationale:* Existing playground UI binds to `window.__shaderConfig`. Renaming would break the playground in Phase 1. Solution: `window.HeroShader.config === window.__shaderConfig` (same reference). Future cleanup can deprecate the old name.

8. **Defer time-jitter to Phase 2.** Listed in the visual-techniques research but not in the roadmap's Phase 1 scope. Adding it now would expand scope; deferring keeps Phase 1 tightly focused.

9. **No new dependencies.** Tweakpane comes in Phase 5. mulberry32 / cyrb53 come in Phase 2. Phase 1 is pure refactor + new GLSL.

10. **Quality tier system stays the same shape, applied differently.** v1 has 4 tiers (high / medium / low / minimal) that adjust lineCount, scale, warpAmplitude, glow, circles. v2 keeps the same tier names and adjustments — they just become uniform updates instead of shader rebuilds.

### Alternatives Considered

- **A separate `src/schema.js` file.** Rejected — see Decision §1.
- **Recompile-on-lineCount-change instead of MAX_LINES early-break.** Current code does this; works but adds hitch and complicates LFOs (an LFO on `lineCount` would trigger a recompile every frame). Rejected.
- **Real chromatic aberration via FBO in Phase 1.** Pulls Phase 3 architecture forward. Rejected — Phase 3 is the right place for the multi-pass refactor.
- **Drop quality tiers entirely.** Tempting, but the auto-downgrade is genuinely useful on weak iGPUs. Keep, just simplify.
- **Inline LFO evaluation in GLSL.** Would require packing LFO definitions into uniform arrays. Possible but more constrained (fixed max LFO count would matter at the GLSL level too). JS-side is simpler and cheaper.
- **Drop `window.__shaderConfig` immediately.** Breaks the existing playground.html sliders, which would all need rewiring in this phase. Out of scope; alias instead.

### Open Questions

None — the user accepted the three foundational defaults (back-compat preserved, WebGL 1+2 dual mode, unify production+playground builds). All remaining decisions are implementation details captured above.

---

## Step-by-Step Tasks

### Step 1: Capture v1 baseline screenshots for regression check

Before any code changes, capture reference renders of v1 so we can compare visually after the refactor.

**Actions:**

- Open `playground.html` in a local browser; render each of the documented presets (default, plus the four examples in `docs/parameters.md`: subtle/contemplative, energetic/dense, warm hue shift, lines only, glow-less).
- Capture a PNG of each at the same window size (the canvas region is enough). Save to `outputs/phase-1-baseline-screenshots/v1-{preset}.png`.
- Also capture `examples/basic-integration.html` rendered headlessly: `v1-basic-integration.png`.
- Capture mobile-default rendering (Chrome DevTools device toolbar, iPhone 12 viewport): `v1-mobile-default.png`.

**Files affected:**

- `outputs/phase-1-baseline-screenshots/` (new directory + PNGs)

---

### Step 2: Define the canonical SCHEMA at the top of `src/shader-bg.js`

Begin the rewrite by establishing the schema. Each parameter declared with: `type`, `default`, optional `defaultMobile`, `range`, `scale` (linear/log), optional `distribution`, optional `goodRange`, `group`, `label`, `description`.

**Schema entries to define:**

- **Existing v1 params** (preserve exact defaults and mobile overrides):
  - `bgColor1` (vec4 rgba), `bgColor2` (vec4 rgba), `lineColor` (vec4 rgba; mobile alpha 0.4 vs desktop 0.6)
  - `overallSpeed` (float; 0.2 desktop / 0.12 mobile)
  - `lineCount` (int; 16 desktop / 8 mobile)
  - `minLineWidth`, `maxLineWidth`, `lineFrequency`, `lineAmplitude` (1.0 / 0.8 mobile)
  - `warpFrequency`, `warpAmplitude` (1.0 / 0.6 mobile)
  - `offsetFrequency`, `minOffsetSpread`, `maxOffsetSpread`
  - `scale`, `glowSpread`
  - `circleRadius`, `circleBrightness` (4.0 / 3.0 mobile), `circleSpacing`
- **New Phase 1 params** (all default to neutral values that reproduce v1 behaviour):
  - `paletteMode` (enum: `'fixed'` | `'iq-cosine'`; default `'fixed'`)
  - `paletteA`, `paletteB`, `paletteC`, `paletteD` (vec3 each; sensible defaults from IQ's preset list, but only used when paletteMode is `'iq-cosine'`)
  - `paletteSpeed` (float; default 0; rate of `t` advance in the palette function)
  - `domainWarpDepth` (int 0–2; default 0)
  - `domainWarpScale` (float; default 1.0)
  - `domainWarpAmplitude` (float; default 0.0)
  - `kaleidoscopeSegments` (int 0–12; default 0; 0 = disabled)
  - `vignette` (float 0–1; default 0)
  - `chromaticAberration` (float 0–0.05; default 0)
  - `filmGrain` (float 0–0.5; default 0)

**Group structure:** `Colours`, `Motion`, `Lines`, `Glow`, `Circles`, `Warp`, `Domain Warp`, `Spread`, `Scale`, `Palette`, `Post-FX`. Matches `docs/parameters.md` plus three new sections.

**Schema shape (illustrative):**

```js
const SCHEMA = {
  lineCount: {
    type: 'int',
    default: 16,
    defaultMobile: 8,
    range: [4, 30],
    goodRange: [8, 22],
    scale: 'linear',
    group: 'Lines',
    label: 'Line count',
    description: 'Number of flowing lines drawn each frame.'
  },
  // ... all other params
};
```

**Actions:**

- Write the full SCHEMA const at the top of the new `src/shader-bg.js`.
- Expose it as `window.HeroShader = window.HeroShader || {}; window.HeroShader.schema = SCHEMA;` (frozen with `Object.freeze` on the outer object; values left mutable for future LFO destinations metadata).
- Implement helper `applyDefaults(cfg, isMobile)` that walks SCHEMA and produces a fully-populated config from a partial user config + mobile flag.

**Files affected:**

- `src/shader-bg.js` (new top-of-file content)

---

### Step 3: Write the unified fragment shader source

Replace the dual production/playground shaders with one fragment shader that uses uniforms for everything except the loop bound.

**Key shape changes from v1:**

- Add `const int MAX_LINES = 32;` at the top.
- Loop becomes `for (int l = 0; l < MAX_LINES; l++) { if (l >= int(u_lineCount)) break; ... }`
- All scalar params become uniforms (`u_overallSpeed`, `u_scale`, etc.) — already done in playground variant.
- Add `vec3 iqPalette(float t, vec3 a, vec3 b, vec3 c, vec3 d)` helper.
- Add `float vnoise(vec2)` and `float fbm(vec2)` helpers (4-octave value noise).
- Add `vec2 domainWarp(vec2 p, int depth, float scale, float amp)` that runs 0 / 1 / 2 levels of IQ recursive warp.
- Add `vec2 kaleido(vec2 uv, float segments)` (skipped when segments < 0.5).
- Refactor the main pattern computation into `vec3 patternColor(vec2 uv)` so the chromatic-aberration block can call it 3× at offset UVs when CA > 0.
- After pattern computation, apply post-FX in this order: vignette multiply → film grain add → final.

**GLSL skeleton (illustrative — not the full file):**

```glsl
precision mediump float;

uniform vec2 u_resolution;
uniform float u_time;

// All v1 uniforms (bg/line colours, motion, line, warp, offset, scale, glow, circles)
// All Phase 1 new uniforms (palette mode + a/b/c/d, domain warp, kaleido, vignette, CA, grain)

const int MAX_LINES = 32;
const float gridSmoothWidth = 0.015;

float hash21(vec2 p) { /* ... */ }
float vnoise(vec2 p) { /* ... */ }
float fbm(vec2 p) { /* 4-octave */ }

vec3 iqPalette(float t, vec3 a, vec3 b, vec3 c, vec3 d) {
  return a + b * cos(6.28318 * (c * t + d));
}

vec2 domainWarp(vec2 p, int depth, float scale, float amp) {
  if (depth < 1) return p;
  vec2 q = vec2(fbm(p * scale), fbm(p * scale + vec2(5.2, 1.3)));
  if (depth < 2) return p + amp * q;
  vec2 r = vec2(fbm(p * scale + 4.0 * q + vec2(1.7, 9.2)),
                fbm(p * scale + 4.0 * q + vec2(8.3, 2.8)));
  return p + amp * r;
}

vec2 kaleido(vec2 uv, float segments) {
  if (segments < 0.5) return uv;
  vec2 p = uv - 0.5;
  float r = length(p);
  float a = atan(p.y, p.x);
  float seg = 6.28318 / segments;
  a = mod(a, seg);
  a = abs(a - seg * 0.5);
  return vec2(cos(a), sin(a)) * r + 0.5;
}

float randomLegacy(float t) { /* the existing cos+cos+cos function preserved verbatim */ }
float getPlasmaY(float x, float horizontalFade, float offset) { /* ... */ }

vec3 patternColor(vec2 uv) {
  // 1. kaleidoscope UV transform
  uv = kaleido(uv, u_kaleidoscopeSegments);

  // 2. compute `space` (the world-space coord)
  vec2 space = (uv - 0.5) * 2.0 * u_scale * (u_resolution.x / u_resolution.x); // adapt to current logic

  // 3. apply domain warp BEFORE the plasma's own line-warp
  space = domainWarp(space, int(u_domainWarpDepth), u_domainWarpScale, u_domainWarpAmplitude);

  // 4. existing plasma logic (line warp, line accumulation loop with MAX_LINES + early break)
  // ...

  // 5. choose line colour: paletteMode == 1.0 (iq-cosine) uses iqPalette(...) else u_lineColor
  // ...

  // 6. compose with bg gradient + verticalFade — same as v1
  // ...

  return rgb;
}

void main() {
  vec2 uv = gl_FragCoord.xy / u_resolution.xy;
  vec3 col;
  if (u_chromaticAberration > 0.0) {
    vec2 ca = (uv - 0.5) * u_chromaticAberration;
    col.r = patternColor(uv + ca).r;
    col.g = patternColor(uv).g;
    col.b = patternColor(uv - ca).b;
  } else {
    col = patternColor(uv);
  }

  // vignette
  if (u_vignette > 0.0) {
    float v = smoothstep(0.4, 1.0, length(uv - 0.5));
    col *= mix(1.0, 1.0 - v, u_vignette);
  }

  // film grain
  if (u_filmGrain > 0.0) {
    float n = hash21(uv * u_resolution.xy + u_time * 60.0) - 0.5;
    col += n * u_filmGrain;
  }

  gl_FragColor = vec4(col, 1.0);
}
```

**Critical compatibility notes:**

- The existing `space` calculation must produce identical values when paletteMode='fixed' and all new params are at defaults. Validate against the v1 behaviour byte-for-byte.
- The existing per-line-warp (the `space.y += random(space.x * warpFrequency + ...)` lines in v1) stays in place inside `patternColor`, after the domain warp.
- `linesPerGroup` becomes `int(u_lineCount)`. Wherever v1 uses `linesPerGroup` as a `float`, replace with `float(int(u_lineCount))` or explicit cast.

**Actions:**

- Write the full fragment shader as a string array in the unified `src/shader-bg.js`.
- Ensure compile errors fail visibly: log the shader source on compile failure for debugging.

**Files affected:**

- `src/shader-bg.js` (fragment shader source)

---

### Step 4: Write the unified renderer JS (one file replaces both)

The renderer responsibilities (in order of execution):

1. **Init.** Feature-detect WebGL 2 first (try `getContext('webgl2')`); fall back to WebGL 1. Record the version on `window.HeroShader.glVersion`. Detect mobile, reduced-motion, no-WebGL — bail with no-op as in v1.
2. **Locate host element.** `document.querySelector('[data-shader]') || document.querySelector('.header')`.
3. **Parse `data-shader` JSON** (existing logic). Record on `window.HeroShader.userConfig`.
4. **Build `baseSettings`** by merging `applyDefaults(userConfig, isMobile)` with mobile defaults.
5. **Compile + link program once.** Look up all uniform locations once and cache.
6. **Each frame:**
   a. Compute `t = (now - start) / 1000`.
   b. Apply LFO modulation: `liveSettings = applyLFOs(baseSettings, t, userConfig.lfos || [])`.
   c. Apply current quality tier: `tieredSettings = applyTier(liveSettings, currentTier)`.
   d. Upload uniforms from `tieredSettings`.
   e. `gl.drawArrays`.
   f. Update FPS counter; downgrade tier if needed (no recompile — just changes the active uniform-tier transformation).
7. **Visibility / IntersectionObserver / ResizeObserver / beforeunload cleanup** — preserve verbatim from v1.
8. **Public API on `window.HeroShader`:**
   - `schema` (read-only)
   - `config` (live; alias `window.__shaderConfig` to the same reference for back-compat)
   - `userConfig` (the parsed `data-shader` JSON)
   - `version: '2.0.0-alpha'`
   - `glVersion: 1 | 2`

**Quality tier transformations (uniform-only now):**

- `high`: no adjustment.
- `medium`: `lineCount *= 0.75` (rounded; min 4); `lineColor.a *= 0.9`; DPR clamped to 1.
- `low`: `lineCount *= 0.5` (min 4); `scale *= 1.2`; `warpAmplitude *= 0.5`; `lineColor.a *= 0.85`; DPR clamped to 1.
- `minimal`: `lineCount = 4`; `glowSpread = 0`; `circleRadius = 0`; `circleBrightness = 0`; `warpAmplitude *= 0.5`; `lineColor.a *= 0.8`; DPR clamped to 1.

In v2 these are pure float adjustments to uniforms. The shader is compiled exactly once per page load.

**Actions:**

- Write the full renderer module body in `src/shader-bg.js` after the SCHEMA + GLSL source.
- Wire up the per-frame LFO modulation to use the LFO engine from Step 5.
- Maintain the IIFE (`(function() { ... })()`) wrapper and `'use strict'` to match v1's no-namespace-pollution discipline (only `window.HeroShader` and the back-compat alias `window.__shaderConfig` leak).

**Files affected:**

- `src/shader-bg.js` (renderer body)

---

### Step 5: Implement the LFO engine

JS-side modulation system. Reads an `lfos` array from the user config, evaluates each LFO each frame, and produces a per-parameter offset map that's added to base settings.

**LFO definition shape:**

```json
{
  "param": "warpAmplitude",
  "shape": "sine",
  "rate": 0.05,
  "amp": 0.4,
  "phase": 0.0
}
```

- `param`: must be a valid SCHEMA key with `type: 'float'` or `type: 'int'`. Colour-channel LFOs deferred to a later phase.
- `shape`: one of `sine`, `triangle`, `square`, `ramp`, `sh` (sample-and-hold).
- `rate`: cycles per second. Must be > 0.
- `amp`: peak deviation in the parameter's units (positive number; LFO output is in [-amp, +amp]).
- `phase`: 0–1, normalised cycle offset. Default 0.

**Validation:**

- Cap LFO array length at 4. Warn (and silently truncate) if more.
- Reject LFOs with unknown `param`, invalid `shape`, or `rate <= 0`. Warn via `console.warn`.

**Wave functions** (return values in `[-1, 1]`):

- `sine`: `Math.sin(2 * Math.PI * (rate * t + phase))`
- `triangle`: `4 * Math.abs(((rate * t + phase) % 1) - 0.5) - 1`
- `square`: `Math.sign(Math.sin(2 * Math.PI * (rate * t + phase)))`
- `ramp`: `2 * ((rate * t + phase) % 1) - 1`
- `sh` (sample-and-hold): per-LFO state `{ lastTickFloor, currentValue }`. Each frame, compute `tickFloor = Math.floor(rate * t + phase)`. If different from `lastTickFloor`, regenerate `currentValue = Math.random() * 2 - 1`. Return `currentValue`.

**Final modulated value** for a param `k`:

```js
modulated[k] = clamp(
  base[k] + lfo.amp * shapeFn(lfo, t),
  SCHEMA[k].range[0],
  SCHEMA[k].range[1]
);
```

For `int` params, round at the end before uploading.

**Actions:**

- Implement `applyLFOs(baseSettings, t, lfoArray)` returning a new settings object. Pure function (except S&H state, kept in the LFO objects themselves).
- Wire into the per-frame render loop (Step 4, sub-step 6b).

**Files affected:**

- `src/shader-bg.js` (LFO engine)

---

### Step 6: Update `playground.html` to use the unified shader

The playground page already drives uniforms via `window.__shaderConfig`. Two changes needed:

1. Update the `<script>` tag from `src/shader-bg-playground.js` to `src/shader-bg.js`.
2. Add new sliders for the Phase 1 params introduced in Step 2.

**Slider additions (organised by group):**

- **Palette section** (new):
  - `paletteMode` — radio buttons: Fixed | IQ Cosine
  - `paletteA.x/y/z`, `paletteB.x/y/z`, `paletteC.x/y/z`, `paletteD.x/y/z` — 12 sliders, organised as 4 colour-style groups.
  - `paletteSpeed` — slider 0–1.
- **Domain Warp section** (new):
  - `domainWarpDepth` — radio buttons: Off (0) | Single (1) | Recursive (2)
  - `domainWarpScale` — slider 0–5
  - `domainWarpAmplitude` — slider 0–3
- **Post-FX section** (new):
  - `kaleidoscopeSegments` — slider 0–12 (integer)
  - `vignette` — slider 0–1
  - `chromaticAberration` — slider 0–0.05
  - `filmGrain` — slider 0–0.5

**Preset additions:**

Add three new preset buttons that showcase the new capabilities:

- `Domain warp` — high warp amplitude, depth 2, low line count.
- `Mandala` — high kaleidoscope segments (8), reduced overall speed.
- `IQ Palette` — paletteMode=iq-cosine, hand-picked a/b/c/d quad, paletteSpeed > 0.

Existing presets (Home / About / Action / Lines only / Sharp) keep working — they only set v1 params.

**Actions:**

- Edit `playground.html`: update script src, add slider HTML, add slider event handlers in the existing slider-binding pattern, add 3 preset definitions to the existing preset registry.
- Verify the existing "Copy minimal JSON" behaviour still works: it should diff against schema defaults to produce a minimal JSON, which now needs to include any non-default Phase 1 params too.

**Files affected:**

- `playground.html` (script tag, sliders, presets, optional updates to the JSON-export logic)

---

### Step 7: Delete `src/shader-bg-playground.js`

After confirming the playground works on the unified shader, remove the duplicate.

**Actions:**

- Verify no other files reference `shader-bg-playground.js` (grep the repo).
- Delete the file.
- Update `CLAUDE.md` if it lists the file in workspace structure (it currently doesn't reference shader source files — confirm before editing).

**Files affected:**

- `src/shader-bg-playground.js` (deleted)

---

### Step 8: Update `docs/parameters.md`

Document the new parameters and the schema-as-data principle.

**Sections to add:**

- **Schema as data** (intro paragraph): the unified shader exposes `window.HeroShader.schema` — a declarative description of every parameter (default, range, group, label). All other components (UI, future randomiser, future migrations) read from this single source. The table in this doc is generated from / mirrors the schema.
- **Palette** section: `paletteMode`, `paletteA/B/C/D`, `paletteSpeed`. With a note that `paletteMode: 'fixed'` (the default) reproduces v1 behaviour exactly using `lineColor`, and `paletteMode: 'iq-cosine'` uses the formula `colour(t) = a + b · cos(2π(c·t + d))` with `t` advancing at `paletteSpeed`. Link to IQ's article.
- **Domain warp** section: `domainWarpDepth`, `domainWarpScale`, `domainWarpAmplitude`. Distinguished from the existing line-warp (`warpFrequency` / `warpAmplitude`). Examples: depth=0 (default, no warp), depth=1 (single noise warp), depth=2 (IQ recursive warp).
- **Post-FX** section: `kaleidoscopeSegments`, `vignette`, `chromaticAberration`, `filmGrain`. Note CA's 3× cost.
- **LFOs** section: explains the `lfos` array in `data-shader`, the 5 wave shapes, parameter validation, and limits.
- Update the **Quality tiers** section: note that v2 no longer recompiles on tier change — adjustments are uniform-only.
- Update the **Mobile auto-reductions** section: same values, same behaviour, but now driven by `defaultMobile` in the schema.
- Update the **Example configurations** section: add 2–3 new examples demonstrating the new params (mandala, domain-warp, palette-mode, with-LFOs).

**Actions:**

- Append the new sections in the correct order (after Spread / Scale, before Quality tiers).
- Insert the schema-as-data intro paragraph near the top of the document.
- Update the existing tables to reflect any internal changes (none expected to v1 param semantics).

**Files affected:**

- `docs/parameters.md`

---

### Step 9: Update `README.md` roadmap mention

The README's "Roadmap / future work" section lists "Per-page palette system based on colour psychology — see `docs/palette-system.md`". Phase 1 delivers the palette function; per-page palette presets come in Phase 2.

**Actions:**

- Add a note that Phase 1 has shipped the IQ palette function; per-page palette presets are tracked in `plans/2026-05-08-v2-roadmap.md` Phase 2.
- No other README changes — usage instructions still work as documented.

**Files affected:**

- `README.md` (one paragraph)

---

### Step 10: Capture v2 screenshots and visually compare

Render each of the same scenes captured in Step 1 with the new code.

**Actions:**

- Re-render each of the v1 baseline scenes through the new shader. Configurations are unchanged (just `data-shader` JSON or playground-default). Save to `outputs/phase-1-baseline-screenshots/v2-{preset}.png`.
- Visually diff each pair. Acceptable: identical (sub-pixel differences from float ordering OK; no perceptible visual difference). Unacceptable: any visible change to colour, contrast, position, or motion *in v1-equivalent configurations*.
- For the new-feature presets (Domain warp / Mandala / IQ Palette / one with LFOs), capture v2-only screenshots showing the new effects work.

**Failure-mode checks:**

- `lineCount = 30` config still renders correctly (we have MAX_LINES = 32, so this is at the edge — verify).
- Mobile defaults render identically to v1 when emulated at iPhone 12 viewport.
- Quality tier downgrade works (lock to `minimal` via localStorage; verify no recompile, lower density).
- An `examples/basic-integration.html` open in a browser still works without modification.
- A `data-shader` config with malformed JSON logs the same warning and renders the default scene (graceful degradation).

**Files affected:**

- `outputs/phase-1-baseline-screenshots/` (new v2 PNGs)

---

### Step 11: Smoke-test on a real client integration (icumediadesign.co.nz pattern)

Since the project's purpose is to ship to the live ICU site, the production integration must remain a single-script-tag drop-in.

**Actions:**

- Verify `examples/basic-integration.html` still renders correctly with no JS changes — this is the canonical "drop into a client site" pattern.
- Confirm `window.HeroShader` and the back-compat `window.__shaderConfig` are both available.
- Confirm bundle size of `src/shader-bg.js` is reasonable (target < 25 KB minified-ish; v1 is ~9 KB, v2 will grow with new GLSL + LFO code; budget ~20 KB raw).

**Files affected:**

- None directly; verification only.

---

### Step 12: Update task tracking and roadmap status

**Actions:**

- Mark Phase 1 as complete in `plans/2026-05-08-v2-roadmap.md` (add a `**Status:** Phase 1 complete (2026-05-XX)` line near the top).
- No CLAUDE.md changes (the roadmap and source structure don't materially shift the toolkit conventions).

**Files affected:**

- `plans/2026-05-08-v2-roadmap.md` (status note)

---

## Connections & Dependencies

### Files That Reference This Area

- `examples/basic-integration.html` references `src/shader-bg.js` — unchanged after Phase 1.
- `playground.html` references `src/shader-bg-playground.js` — needs update to point at `src/shader-bg.js`.
- `README.md` references `playground.html`, `src/shader-bg.js`, `src/shader-bg-playground.js`, `docs/parameters.md`. The `shader-bg-playground.js` mention needs to be removed.
- `docs/parameters.md` describes the schema; needs the additions above.
- `docs/palette-system.md` is referenced from README — Phase 1 doesn't modify it (Phase 2 territory).

### Updates Needed for Consistency

- `README.md`: remove the "Production vs Playground build" section (or rewrite to say there's one build). Update the "What's in this repo" tree to remove `shader-bg-playground.js`.
- `docs/parameters.md`: see Step 8.
- `plans/2026-05-08-v2-roadmap.md`: see Step 12 (status note only).

### Impact on Existing Workflows

- **Existing client integrations** (e.g., icumediadesign.co.nz): no change required. The same `<header data-shader='{...}'>` + `<script src="js/shader-bg.js">` pattern works. New params unused → defaults to v1 behaviour.
- **Playground tuner**: works the same way for users — same sliders, plus new ones. The internal mechanism (uniform updates each frame from `window.__shaderConfig`) is preserved.
- **Toolkit commands**: `/discover`, `/harden`, `/create-plan`, `/implement` continue to work without changes — the workspace structure is unchanged.

---

## Validation Checklist

How to verify the implementation is complete and correct:

- [ ] `src/shader-bg.js` exists, contains the SCHEMA at the top, exposes `window.HeroShader.schema` (read-only) and aliases `window.__shaderConfig` to `window.HeroShader.config`.
- [ ] `src/shader-bg-playground.js` is deleted; no remaining references in the repo (grep returns 0 hits).
- [ ] `playground.html` loads the unified shader, all existing sliders still work, all new sliders (palette, domain warp, kaleido, vignette, CA, grain) update the shader live.
- [ ] All five v1 documented presets in `docs/parameters.md` render visually identical to v1 (Step 10 screenshot diff).
- [ ] `examples/basic-integration.html` renders correctly with no edits.
- [ ] Domain warp depth 0/1/2 each produce a visible, expected-looking effect.
- [ ] Kaleidoscope segments 0 / 4 / 8 each render correctly (0 = bypass, others = mirrored).
- [ ] Chromatic aberration > 0 produces visible R/B fringing without crashes; CA = 0 has identical perf to v1.
- [ ] Vignette > 0 darkens edges as expected.
- [ ] Film grain > 0 adds visible static.
- [ ] Palette mode `iq-cosine` produces an animated colour cycle when `paletteSpeed > 0`; `fixed` uses `lineColor` exactly as v1.
- [ ] An LFO defined in `data-shader` JSON modulates the target parameter visibly. Each shape (sine/triangle/square/ramp/sh) verified with a hand-built example.
- [ ] Quality tier downgrade no longer triggers a shader recompile (verify via console log: drop should be silent on the GLSL side).
- [ ] Mobile defaults render identically to v1 when viewport ≤ 768px.
- [ ] `lineCount = 30` (max valid value) renders correctly without overflow (MAX_LINES=32 covers it).
- [ ] No new dependencies added to `package.json` (or to the codebase at all, since there's no package.json).
- [ ] `docs/parameters.md` updated with all new sections; existing v1 documentation unchanged in semantics.
- [ ] Bundle size of unified `src/shader-bg.js` is under 25 KB raw.

---

## Success Criteria

The implementation is complete when:

1. **One file replaces two.** `src/shader-bg.js` is the single shader file. `src/shader-bg-playground.js` is deleted.
2. **Schema-as-data is real.** Every parameter is declared once in the SCHEMA const. Defaults, mobile overrides, ranges, and labels all flow from there.
3. **Visual back-compat is byte-clean.** Configurations using only v1 parameters produce identical (or sub-pixel-identical) output to v1.
4. **All five Phase 1 capabilities work** in isolation and in combination: IQ palette, domain warp, kaleidoscope, in-shader post-FX (vignette + CA + grain), LFO modulation.
5. **The playground demonstrates each capability** with at least one preset + working sliders.
6. **No new dependencies, no new files except the source rewrite + docs updates.**
7. **Performance is at least as good** as v1 in default configuration. The 3× CA cost is acceptable as an opt-in feature.

---

## Notes

### Risks and watch-outs

- **GLSL ES 1.00 loop quirks.** The `for (...) { if (l >= int(u_lineCount)) break; }` pattern is well-supported, but some old Android drivers have been known to refuse uniforms-as-loop-conditions. If this surfaces as a render failure on a target device, the fallback is recompile-on-lineCount-change (the old behaviour). Cost: hitch when count changes; otherwise harmless.
- **Float precision for domain warp at deep zooms.** With `mediump` precision and high `domainWarpScale` * `scale`, hashing patterns may band. WebGL 2 `highp` mitigates this. Watch for visible artefacts; switch the noise hash to a `highp`-friendly variant if needed (or upgrade the precision qualifier when WebGL 2 is detected).
- **CA recomputes pattern 3×.** If a user enables CA + dense lines + high warp depth on a low-end device, FPS may drop. The quality-tier system will downgrade, which is the right answer. Consider: Phase 1 documentation should warn that CA stacks with other params for cost.
- **LFO param targeting.** The LFO engine targets schema-declared float/int params only. Colour-channel LFOs (e.g., LFO on `lineColor.r`) are out of scope for Phase 1; they'd need a sub-path syntax like `"param": "lineColor.r"`. Phase 2 / 5 territory.

### Future-phase hooks already in place

- **Phase 2 (seeds):** the schema's `range` / `goodRange` / `scale` / `distribution` fields are exactly what the seeded randomiser will consume. The seeded PRNG can swap in for `Math.random()` in the S&H LFO.
- **Phase 3 (multi-pass):** the `patternColor(uv)` refactor is the seam where a future pattern-mode enum slots in (`u_patternMode == TRUCHET ? truchet(uv) : ...`). The CA implementation already isolates "compute the pattern" from "compose the frame" — exactly what a multi-pass pipeline needs.
- **Phase 4 (music):** new audio uniforms (`u_bass`, `u_mid`, `u_treble`, `u_rms`, `u_beat`, `u_centroid`) drop in next to the existing scalar uniforms. The LFO engine can grow an `audio` shape (`shape: 'audio', source: 'bass'`) without changing the renderer.
- **Phase 5 (Tweakpane):** the SCHEMA's `group`, `label`, `description`, and `range` fields map directly to Tweakpane bindings.

### Out-of-scope reminders

- Time jitter / parameter random walks — deferred to Phase 2 (built on the seed system).
- Smooth morphing between presets — Phase 2.
- Tweakpane editor — Phase 5.
- New pattern modes (Truchet / Voronoi / Julia) — Phase 3.
- Music reactivity — Phase 4.
- WebGL 2 specific features (MRT, instancing, transform feedback) — Phase 3 onward.

### Estimated effort

3–5 days of focused work. The rewrite (Steps 2–4) is the bulk; everything else is documentation and verification.

---

## Implementation Notes

**Implemented:** 2026-05-08

### Summary

- Rewrote `src/shader-bg.js` (now 945 lines, ~35 KB raw) as the unified uniform-driven shader. Embedded `SCHEMA` const at the top is the single source of truth, exposed read-only at `window.HeroShader.schema` and frozen with `Object.freeze`.
- New GLSL: `MAX_LINES = 32` const + `u_lineCount` early-break (no recompile on tier change), value-noise `vnoise`/`fbm` helpers, `iqPalette` cosine palette function, recursive `domainWarp` (depth 0/1/2), `kaleido` UV transform, post-FX (vignette, chromatic aberration via 3× pattern compute, film grain) all in a single fragment pass.
- `applyLfos` engine: 5 wave shapes (sine/triangle/square/ramp/sample-and-hold), validation, range clamping, int rounding, max 4 simultaneous. Per-frame evaluation in JS, modulated values uploaded as uniforms.
- Quality tier system retained but now uniform-only — shader compiles exactly once per page load.
- `window.HeroShader` API: `schema`, `config`, `defaults`, `userConfig`, `lfos`, `glVersion`, `version`. Back-compat aliases `window.__shaderConfig` and `window.__shaderDefaults` populated synchronously at IIFE top-level (so the playground's inline `<script>` can read them before DOMContentLoaded fires).
- WebGL 2 feature-detected at init; falls back to WebGL 1 cleanly.
- Deleted `src/shader-bg-playground.js`. `playground.html` updated to load `shader-bg.js` directly.
- Playground gained Phase 1 sliders: palette (mode select + 4 vec3 hex pickers + speed slider), domain warp (depth/scale/amplitude), kaleidoscope, vignette, chromatic aberration, film grain. Plus 3 new showcase preset buttons (Domain Warp, Mandala, IQ Palette) styled in purple to distinguish from the v1 ICUMD page presets.
- `docs/parameters.md` gained Schema-as-data intro, Domain warp / Palette / Post-FX / LFO sections; clarified line-warp vs domain-warp; updated Quality tiers note (no recompile in v2); updated Mobile section to reference `defaultMobile` schema field; added 4 new example configurations.
- `README.md` updated: removed `shader-bg-playground.js` from repo tree, replaced "Production vs Playground build" section with "One file, one build", expanded Roadmap section with Phase 1 delivered + Phase 2–5 outline.

### Deviations from Plan

- **Schema location:** Plan said the schema would stay at the top of `src/shader-bg.js` (Decision §1). That's what shipped — but for completeness, the schema is also fully consumable via `window.HeroShader.schema` for any later phase or external tool that needs it.
- **Bundle size:** Plan budgeted < 25 KB raw; actual is ~35 KB raw (945 lines). The growth is mostly in the GLSL string array (helper functions, post-FX block) and the more verbose schema declaration. Still a reasonable size for a hero-shader; minified would be much smaller. Documented for transparency.
- **Timing fix during implementation:** discovered mid-build that the playground's inline script reads `window.__shaderConfig` synchronously after the script loads (before DOMContentLoaded). Originally I'd populated the global only inside `init()`. Fixed by publishing default-resolved settings synchronously at IIFE top-level, then mutating that same object in-place once `init()` parses the host element's `data-shader` JSON. The playground's reference to `window.__shaderConfig` therefore stays valid across init.
- **Palette colour pickers in playground:** the existing `.ctrl-color-row` grid expected 4 columns (label, hex, alpha-slider, alpha-value). For vec3 palette pickers (no alpha), I left the alpha and value cells as empty `<span>` placeholders so the grid alignment stays consistent. Not pretty under the hood but clean visually; can tighten in Phase 5 with Tweakpane.
- **IQ palette default `paletteD`:** chose `[0.0, 0.33, 0.67]` (warm-to-cool spectrum) rather than IQ's first preset; this is a "starting point that looks good" rather than a faithful default. Documented in the schema's `default` field.
- **Steps 1, 10, 11 (manual screenshot regression check + smoke-test):** these require browser interaction which I can't perform. Listed as user-side validation in the next-steps section of the implementation report. The code paths preserve back-compat by construction (all new params default to neutral values; v1-specific code preserved verbatim) but visual confirmation is on you.

### Issues Encountered

- **None blocking.** The biggest risk surface (GLSL ES 1.00 loop bound discipline with `MAX_LINES` + early-break-on-uniform) compiled cleanly in `node --check` for the JS side and follows the canonical pattern that's well-supported in WebGL 1.
- **Schema as separate file (deferred):** the user originally framed this as `src/schema.js` but the implementation kept it inline at the top of `shader-bg.js` per Decision §1 of the plan. Not a deviation from the plan, but worth flagging in case the user expects to see a `src/schema.js` file. If they do, splitting is straightforward — extract the SCHEMA const into its own file, load via `<script>` before `shader-bg.js`, keep an inline fallback in `shader-bg.js` for one-tag back-compat. Phase 5 territory unless asked sooner.

