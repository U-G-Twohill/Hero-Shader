# Plan: Hero Shader v2 — Phase 3 Multi-pass Architecture & New Patterns

**Created:** 2026-05-08
**Status:** Draft
**Request:** Implement Phase 3 of the v2 roadmap — refactor the renderer into a multi-pass FBO pipeline, add bloom + feedback + tonemap, introduce a layered two-pattern compositor, and ship three new pattern modes (Truchet, Voronoi, Julia). Exercise the schema migration scaffold from Phase 2.

---

## Overview

### What This Plan Accomplishes

Replaces the single-pass fragment shader with a named-pass FBO pipeline (`patternA → patternB → composite → bloom → feedback → tonemap → screen`), adds three new fragment-shader pattern modes alongside the existing flowing-lines plasma, and unlocks the "MilkDrop aesthetic family" via a feedback ping-pong buffer. Schema gains a `pattern` enum + per-pattern parameters, post-FX gain bloom/feedback/tonemap controls, and the migration scaffold ships its first real migration (v1 → v2). After Phase 3, adding any new pattern is a self-contained ~half-day task.

### Why This Matters

This is the architectural lift that delivers the user's "craziest visuals possible" goal. Phases 1–2 polished a single pattern and made it shareable; Phase 3 multiplies the visual ceiling. Multi-pass FBOs unlock bloom (premium look), feedback (entire trippy/MilkDrop catalogue), layered patterns (not just one effect on screen), and a foundation for Phase 5's reaction-diffusion. The 3 new pattern modes (Truchet, Voronoi, Julia) each represent a different fundamental visual class — repetitive geometric, cellular organic, and fractal mathematical — so the visual range jumps from one family to four.

This is also the first phase where the schema migration scaffold earns its keep: dozens of new params get added, and every existing v1 saved preset must continue to render correctly without manual intervention.

---

## Current State

### Relevant Existing Structure

- **`src/shader-bg.js` (1737 lines, post-Phase 2)** — single-pass uniform-driven shader. The fragment shader exposes a `patternColor(uv) → vec3` function that does the entire flowing-lines plasma + IQ palette + domain warp. Post-FX (CA, vignette, grain) layered onto the output of `patternColor` in `main()`. Quality tier system, LFOs, seed system, archetypes, save/load, auto-cycle all in place.
- **Schema** — 35-ish parameters across Colours / Motion / Lines / Glow / Circles / Warp / Domain Warp / Spread / Scale / Palette / Post-FX. Each has `range`, `goodRange`, `scale`, `default`, `defaultMobile`, `type`, `group`, `label`. `SCHEMA_VERSION = 1`. Empty `MIGRATIONS` array ready for its first entry.
- **Pipeline currently is one `gl.drawArrays` per frame** — no FBOs, no render-to-texture, no extension dance.
- **WebGL feature detection** — `init()` tries `webgl2` first, falls back to `webgl`/`experimental-webgl`. `window.HeroShader.glVersion` records which version was negotiated.
- **Post-FX implementation** — vignette, chromatic aberration, film grain are inline in `main()` after `patternColor` returns. CA recomputes the pattern 3× when active (acceptable single-pass cost).
- **`window.HeroShader.seeds`** — full API with archetype-constrained random rolling, saved favourites, morph engine, auto-cycle.
- **`docs/parameters.md`** — Schema-as-data intro + sections for every group + Phase 1/2 additions.

### Gaps or Problems Being Addressed

1. **Single pattern.** Plasma is the only thing the shader can render. Adding any new pattern today requires extending the same monolithic function.
2. **No layering.** Two patterns blended together is impossible without a refactor. FBM-driven pattern mixing is the cheapest, most-organic way to compose patterns; needs FBO infrastructure.
3. **No feedback.** Sampling the previous frame is what makes MilkDrop/Butterchurn effects feel "alive." Currently no path to render-to-texture, so the entire feedback aesthetic family is unreachable.
4. **No bloom.** Chromatic aberration approximated in single-pass works fine; bloom does not — it needs a separable downsample/upsample chain with intermediate textures. Phase 1 deferred this with a comment that Phase 3 would deliver it.
5. **No tonemap.** Additive layers (when bloom + feedback both contribute) easily push pixel values past 1.0, which clips harshly to white. ACES filmic tonemap is the standard remedy; needs the final pixel to be a single computed RGB before display.
6. **Schema migration is a stub.** `MIGRATIONS = []` has no entries. Phase 3 will add ~17 new params, all of which need sensible v0/v1 → v2 defaults so existing saved seeds render identically.
7. **Per-pattern parameters need per-slot scoping.** A pattern slot's params (e.g. truchet density) only apply when that slot is set to truchet. The schema needs to encode this so the seeded randomiser doesn't waste rolls on params that don't affect anything.

---

## Proposed Changes

### Summary of Changes

- Add a small **pass manager** abstraction inline in `src/shader-bg.js` — handles FBO creation, sizing, ping-pong, and a clear pipeline-graph mental model.
- Refactor the renderer into named passes: `patternA → patternB? → composite → bloom? → feedback? → tonemap? → screen`. Each `?` means "if the relevant param is non-zero, otherwise the pass is skipped and the previous texture is forwarded."
- Add a single **fragment shader for the pattern stage** that branches on `u_patternA` (and `u_patternB`) to dispatch the right pattern function. Patterns: `plasma` (existing), `truchet`, `voronoi`, `julia`. One program; uniform branching is GPU-cheap.
- Add a **composite pass** that renders `mix(patternA, patternB, fbmMask(uv, time))` — the FBM-driven crossfade. Skipped when `crossfadeAmount === 0`.
- Add a **bloom pass chain** — dual-filter Kawase, 4 down × 4 up passes. Threshold-extract bright pixels; blur; add back. Skipped entirely when `bloomIntensity === 0`.
- Add a **feedback ping-pong** — two textures, alternating frames; current frame samples the previous after a zoom/rotate/fade transform; result is added to the composite. Skipped when `feedbackAmount === 0`.
- Add a **final pass** — applies tonemap (`'none' | 'reinhard' | 'aces'`), then chromatic aberration, then vignette + grain (moved here from the pattern shader for cleaner separation), writes to screen.
- Schema additions (~17 params): `pattern`, `patternB`, `crossfadeAmount`, `crossfadeMaskScale`, per-pattern params (truchet × 3, voronoi × 3, julia × 4), `bloomIntensity`, `bloomThreshold`, `bloomRadius`, `feedbackAmount`, `feedbackZoom`, `feedbackRotate`, `feedbackDecay`, `tonemap`.
- Schema migration `migrate_v1_to_v2` — first entry in the `MIGRATIONS` array. Sets sensible defaults for every new param so v1 saved presets continue to render byte-clean (modulo the tonemap default of `'none'`, which passes through unchanged).
- Update **archetypes** — each gets a curated `pattern` distribution and per-pattern param ranges. e.g. `chaotic` rolls truchet/voronoi sometimes; `vapor` favours julia; `sketch` favours truchet; `glitch` boosts feedback.
- Bump **`SCHEMA_VERSION` to 2**.
- Update playground UI: pattern selector dropdown for slot A and B, crossfade slider, bloom/feedback/tonemap controls.
- Update docs/parameters.md with Phase 3 sections.
- Update README + roadmap status.

### New Files to Create

| File Path | Purpose |
|---|---|
| `outputs/phase-3-baseline-screenshots/` (directory, populated manually) | Pre/post Phase 3 visual regression check. |
| `examples/multi-pattern-integration.html` (optional) | Demonstrates `pattern` + `patternB` + `crossfadeAmount` for a Truchet × Plasma layered hero. Decision: ship this — it's ~30 lines and showcases the headline feature. |

No new source files. Phase 3 stays inline in `src/shader-bg.js`, consistent with Phases 1–2.

### Files to Modify

| File Path | Changes |
|---|---|
| `src/shader-bg.js` | **Major work.** Add ~700 lines: pass-manager abstraction, FBO allocation, refactor render loop, new fragment shaders for each pass, 3 new pattern functions in GLSL, composite/bloom/feedback/tonemap passes, schema additions, migration v1→v2, archetype pattern enrichment, sampler updates for new param types. |
| `playground.html` | Add a Patterns section to the slider grid: pattern A/B selectors, crossfade slider, per-pattern param sliders (truchet/voronoi/julia). Add Bloom/Feedback/Tonemap sections to Post-FX. Add 3 showcase preset buttons (Truchet, Voronoi+Bloom, Julia+Feedback). |
| `docs/parameters.md` | Add Patterns / Layer compositor / Bloom / Feedback / Tonemap sections; update existing Post-FX section to note it now lives in the final pass. |
| `README.md` | Mark Phase 3 delivered; mention multi-pattern + bloom + feedback in the headline; link to `multi-pattern-integration.html`. |
| `plans/2026-05-08-v2-roadmap.md` | Bump status to `Phases 1 + 2 + 3 complete; Phases 4–5 pending`. |

### Files to Delete

None.

---

## Design Decisions

### Key Decisions Made

1. **Single fragment shader program for all patterns; branch on `u_patternA`/`u_patternB`.**
   *Rationale:* Compiling 4 separate programs (one per pattern) adds compile cost and program-switching overhead. Modern GPUs collapse uniform-controlled branches well. Cost is negligible. Simpler architecture wins. Each pattern is a `vec3 patternX(vec2 uv)` function inside the same shader; the dispatch is a small `if/else` chain.

2. **Two pattern slots (A and B), not arbitrary N.**
   *Rationale:* Two is enough for the FBM-mask crossfade pattern (the canonical "two looks blended organically" idiom). Extending to N is structurally trivial later but adds UI/state complexity now without proportional visual return.

3. **Both pattern slots SHARE the existing per-pattern params** (lineCount, lineFrequency, etc. drive plasma in either slot; truchetDensity drives truchet in either slot, etc.).
   *Rationale:* Avoids doubling the schema. Variety between slots comes from picking different pattern modes, not different params for the same mode. If users want two plasma slots with different params, that's Phase 5+ territory (would need a `patternBSeedOffset` to perturb the rng for slot B).

4. **WebGL 1 feature-detected, falls back to extension-augmented WebGL 1 if 2 unavailable.**
   *Rationale:* Already the Phase 1 approach. The only new requirement is FBO + render-to-texture, which is **base WebGL 1** (no extension needed). RGBA8 textures are universally supported. Half-float / float FBOs (better for HDR-correct bloom) are extension-only on WebGL 1; we'll feature-detect and fall back to RGBA8 with a luminance-clamp threshold trick — slightly less faithful but compatible with every device.

5. **All Phase 3 features default to OFF.**
   - `pattern: 'plasma'`, `patternB: 'plasma'`, `crossfadeAmount: 0` → only patternA renders, identical to Phase 2.
   - `bloomIntensity: 0` → bloom passes skipped entirely, no FBO chain allocated.
   - `feedbackAmount: 0` → feedback ping-pong skipped, no extra FBOs allocated.
   - `tonemap: 'none'` → bypass; output is exactly what the composite produced.
   - `crossfadeMaskScale: 1.0`, `feedbackZoom: 1.0`, `feedbackRotate: 0.0`, `feedbackDecay: 0.95` (only matter when their parent control is on).

   This means **a v1 / Phase 2 preset with no Phase 3 params is byte-clean back-compat.** The migration just stamps v2 defaults; rendering is unchanged.

6. **FBOs allocated lazily, by pipeline shape.**
   At init we don't allocate a feedback FBO unless `feedbackAmount > 0`. If the user then mutates the param to non-zero (e.g. via a roll or a slider), we allocate the FBOs at that point. Avoids blowing memory on heroes that don't use these effects. The pass manager handles this — see step 1.

7. **Bloom uses dual-filter Kawase, 4 down + 4 up, RGBA8 with threshold-clamp.**
   *Rationale:* Kawase is the best quality/cost ratio per the research. RGBA8 + threshold-clamp avoids needing float FBOs (compatible with WebGL 1 baseline). Threshold = `bloomThreshold` (default 0.7); pixels above threshold are bloomed. Bloom is added back to the composite, not multiplied — keeps the math simple and no overdrawn artefacts.

8. **Feedback uses ping-pong with affine UV transform: `previousFrame(transformedUV) * decay + currentFrame`.**
   *Rationale:* `feedbackZoom < 1.0` zooms in (creates infinite-zoom tunnels); `> 1.0` zooms out (smear effect). `feedbackRotate` rotates the previous frame's sample. `feedbackDecay` controls how quickly trails fade. This is the MilkDrop motion-vector idiom. Applied during the composite pass, before bloom (so feedback gets bloomed too — usually desirable).

9. **ACES tonemap as enum, default 'none' for back-compat.**
   - `'none'`: passthrough, identity. v1 byte-clean.
   - `'reinhard'`: `c / (c + 1)`. Compresses everything above 0; subtle.
   - `'aces'`: ACES Filmic approximation (Krzysztof Narkowicz's fit). More punchy contrast, ideal for bloom-heavy scenes.

10. **Pattern dispatch is the FIRST pass; post-FX moves to a FINAL pass.**
    Phase 1/2 had vignette/CA/grain inline at the end of `main()`. Phase 3 moves them into the final pass, which sees the bloom-and-feedback-already-applied composite. CA continues to be 3× pattern-cost when ON in the **pattern pass** (we keep the CA mechanism per-channel-pattern-recompute) — but it makes more sense to apply CA in the final pass as a UV-offset-on-input-texture (single-cost). **Decision: switch CA to final-pass UV-offset.** Cheaper, more correct, and indistinguishable visually for typical CA values (≤ 0.05).

11. **Per-pattern params declared in schema; each one's `goodRange` is what a roll uses if that pattern is active.**
    The sampler doesn't conditionally skip them — they always get sampled — but they're zero-cost if the corresponding pattern isn't active. e.g. `truchetDensity` always gets a value; if `pattern` ends up as `'plasma'`, that value is ignored. Simplifies the sampler; trivial overhead.

12. **Migration `migrate_v1_to_v2` adds ALL new params with their schema defaults.**
    Pure mechanical — iterate the new keys, write defaults if absent. Zero behavioural change for rendered output. The migration is exercised on every saved preset load that has `schemaVersion < 2`.

13. **`SCHEMA_VERSION` bumps from `1` → `2`.** All new presets save as `schemaVersion: 2`. Old saves are migrated on load and re-stamped.

14. **Archetypes get pattern variety, but conservatively.**
    Most archetype rolls still use `pattern: 'plasma'` so the look stays familiar. Maybe 20% of rolls pick a non-plasma pattern in archetypes where it makes sense (`sketch` → 30% truchet; `vapor` → 30% julia; `chaotic` → 25% voronoi). `calm` and `minimal` stay plasma-only. Tunable via the archetype constraint, which can specify a discrete probability distribution for enums.

15. **Crossfade between two patterns is opt-in via `crossfadeAmount > 0`.**
    Default `0` means patternB pass is entirely skipped — even allocated. When `crossfadeAmount > 0`, both patternA and patternB render to their own FBOs, then the composite shader does `mix(A, B, fbm_noise(uv * crossfadeMaskScale + time))`. The mask is procedural FBM, animated, evolves over time — gives the "two patterns flowing into each other" look.

16. **No new dependencies.** Same constraint as Phases 1–2.

### Alternatives Considered

- **Compile multiple shader programs (one per pattern combination).** Cleaner per-program but adds compile time and switching cost. Rejected for Phase 3; could revisit in Phase 5 if a profiler shows uniform-branch cost is real.
- **Crossfade in single-pass without FBOs.** Possible but the second pattern still has to compute, just inside the same shader — no perf saving and forecloses on independent pattern post-FX. Rejected.
- **Bloom in floating-point HDR via half-float FBOs.** Theoretically more correct (allows accumulating to >>1.0 without clipping until tonemap), but needs `EXT_color_buffer_half_float` (WebGL 2) or similar extension dance. Rejected for Phase 3 in favour of RGBA8 + threshold-clamp; can upgrade in Phase 4+ if quality complaints surface.
- **Reaction-diffusion as Phase 3.** Roadmap defers it to Phase 5. Stays deferred — RD needs the same FBO infrastructure but is its own thing; Phase 3 already has plenty of scope.
- **Particle system / curl-noise trails as a pattern.** Needs vertex shaders / instanced rendering / transform feedback — bigger architectural lift than Phase 3 takes on. Phase 5+ if at all.
- **Crossfade vs morph.** Still parameter-space morph in Phase 2; Phase 3's FBO infrastructure could now support visual crossfade between **presets** (two FBOs, alpha blend). I'm leaving the parameter morph in place from Phase 2 because it works fine when presets share an archetype; the pattern-crossfade introduced here is a different concept (two patterns within one preset, not two presets). A future phase could add visual preset-crossfade using the same FBO infrastructure.

### Open Questions

None — every decision is documented above. The implementation is large but well-scoped.

---

## Step-by-Step Tasks

### Step 1: Pass-manager abstraction

Add a `// === PASS MANAGER (Phase 3) ===` block in `src/shader-bg.js`. Tiny abstraction that handles FBO lifecycle.

**Public surface:**

```js
function createFbo(gl, width, height, format) {
  // returns { fbo, tex, width, height, format }
}
function resizeFbo(gl, fbo, width, height) { ... }
function deleteFbo(gl, fbo) { ... }

// Convenience: single-target full-res FBO
function fullFbo(gl, format) { ... }
// Convenience: half-res chain (for bloom)
function halfChain(gl, count, format) { ... }
```

**Implementation sketch:**

- Each FBO ties together one framebuffer + one RGBA8 colour attachment + width/height.
- Resize: delete and re-create the texture/framebuffer at the new dimensions, return the same handle (so callers don't need to update references — actually callers DO need to update because we return a new tex object. Change to: mutate the FBO object's fields in place).
- Allocation strategy: pool of FBO handles keyed by purpose ('pattern_a', 'pattern_b', 'composite', 'bloom_h_0' through 'bloom_h_3', 'bloom_v_0' through 'bloom_v_3', 'feedback_a', 'feedback_b'). Allocate on first use; cache thereafter; resize when canvas resizes.

**Files affected:**
- `src/shader-bg.js` — pass manager.

---

### Step 2: New fragment shader sources for each pass

Five new fragment shaders alongside the existing pattern shader. Defined as string arrays joined with `\n`, just like the existing shader.

#### 2.1 Pattern shader (replaces existing fragment shader)

The existing shader's `patternColor(uv) → vec3` becomes one of four pattern dispatch targets. Rename it to `plasmaPattern`.

Add three new pattern functions:

**Truchet:**
```glsl
vec3 truchetPattern(vec2 uv) {
  vec2 p = uv * u_truchetDensity;
  vec2 cell = floor(p);
  vec2 local = fract(p);
  float h = hash21(cell + vec2(0.13, 0.71));
  float rot = step(0.5, h);
  if (rot > 0.5) local = vec2(local.y, 1.0 - local.x);
  // Quarter-circle arcs
  float d = min(abs(length(local) - 0.5), abs(length(local - vec2(1.0, 1.0)) - 0.5));
  float line = smoothstep(u_truchetLineWidth, u_truchetLineWidth - u_truchetSmoothing, d);
  vec3 fg = u_paletteMode > 0.5 ? iqPalette(h, u_paletteA, u_paletteB, u_paletteC, u_paletteD) : u_lineColor.rgb;
  vec3 bg = mix(u_bgColor1.rgb, u_bgColor2.rgb, uv.x);
  return mix(bg, fg, line);
}
```

**Voronoi (F1, F2, F2-F1):**
```glsl
vec3 voronoiPattern(vec2 uv) {
  vec2 p = uv * u_voronoiCellSize;
  vec2 cell = floor(p);
  vec2 local = fract(p);
  float f1 = 8.0, f2 = 8.0;
  for (int dy = -1; dy <= 1; dy++) {
    for (int dx = -1; dx <= 1; dx++) {
      vec2 neighbor = vec2(float(dx), float(dy));
      float h = hash21(cell + neighbor + vec2(31.7, 7.9));
      vec2 site = neighbor + vec2(hash21(cell + neighbor + vec2(0.31, 0.41)),
                                  hash21(cell + neighbor + vec2(0.71, 0.13))) * u_voronoiJitter
                  - local;
      float d = dot(site, site);
      if (d < f1) { f2 = f1; f1 = d; }
      else if (d < f2) { f2 = d; }
    }
  }
  f1 = sqrt(f1); f2 = sqrt(f2);
  float v = u_voronoiMode < 0.5 ? f1
          : u_voronoiMode < 1.5 ? f2
          : f2 - f1;
  v = clamp(v, 0.0, 1.0);
  vec3 fg = u_paletteMode > 0.5 ? iqPalette(v, u_paletteA, u_paletteB, u_paletteC, u_paletteD) : u_lineColor.rgb;
  vec3 bg = mix(u_bgColor1.rgb, u_bgColor2.rgb, uv.x);
  return mix(bg, fg, v);
}
```

**Julia:**
```glsl
vec3 juliaPattern(vec2 uv) {
  vec2 c = vec2(u_juliaConstantX, u_juliaConstantY);
  vec2 z = (uv - 0.5) * u_juliaZoom * vec2(2.0, 2.0 * u_resolution.y / u_resolution.x);
  float iter = 0.0;
  const int MAX_JULIA = 128;
  for (int i = 0; i < MAX_JULIA; i++) {
    if (float(i) >= u_juliaIterations) break;
    if (dot(z, z) > 4.0) break;
    z = vec2(z.x*z.x - z.y*z.y, 2.0*z.x*z.y) + c;
    iter += 1.0;
  }
  float t = iter / u_juliaIterations;
  // Smooth iteration count for nicer banding.
  float smooth = t - log2(log2(max(dot(z, z), 1.001))) / u_juliaIterations;
  smooth = clamp(smooth, 0.0, 1.0);
  vec3 fg = u_paletteMode > 0.5 ? iqPalette(smooth + u_time * u_paletteSpeed, u_paletteA, u_paletteB, u_paletteC, u_paletteD)
                                : mix(u_bgColor1.rgb, u_lineColor.rgb, smooth);
  vec3 bg = mix(u_bgColor1.rgb, u_bgColor2.rgb, uv.x);
  return mix(bg, fg, smoothstep(0.0, 0.05, 1.0 - smooth));
}
```

**Pattern dispatch:**
```glsl
vec3 dispatchPattern(int which, vec2 uv) {
  if (which == 0) return plasmaPattern(uv);
  if (which == 1) return truchetPattern(uv);
  if (which == 2) return voronoiPattern(uv);
  if (which == 3) return juliaPattern(uv);
  return vec3(0.0);
}
```

The pattern shader's `main()` becomes:
```glsl
void main() {
  vec2 uv = gl_FragCoord.xy / u_resolution.xy;
  uv = kaleido(uv, u_kaleidoscopeSegments);  // kaleido stays in pattern pass
  gl_FragColor = vec4(dispatchPattern(int(u_activePattern), uv), 1.0);
}
```

We render the pattern shader twice if `crossfadeAmount > 0` (once for slot A, once for slot B, each with `u_activePattern` set differently).

#### 2.2 Composite shader

```glsl
uniform sampler2D u_texA;
uniform sampler2D u_texB;
uniform sampler2D u_feedbackTex;
uniform float u_crossfadeAmount;
uniform float u_crossfadeMaskScale;
uniform float u_feedbackAmount;
uniform mat3 u_feedbackTransform;  // 3x3 affine: zoom + rotate + offset
uniform float u_feedbackDecay;
uniform float u_time;
uniform vec2 u_resolution;

void main() {
  vec2 uv = gl_FragCoord.xy / u_resolution.xy;
  vec3 colA = texture2D(u_texA, uv).rgb;
  vec3 col;
  if (u_crossfadeAmount > 0.0) {
    float mask = fbm(uv * u_crossfadeMaskScale + vec2(u_time * 0.05));
    vec3 colB = texture2D(u_texB, uv).rgb;
    col = mix(colA, colB, smoothstep(0.4, 0.6, mask + u_crossfadeAmount - 0.5));
  } else {
    col = colA;
  }
  if (u_feedbackAmount > 0.0) {
    vec3 fbCenter = vec3(uv - 0.5, 1.0);
    vec3 fbXfm = u_feedbackTransform * fbCenter;
    vec2 fbUv = fbXfm.xy / fbXfm.z + 0.5;
    if (fbUv.x >= 0.0 && fbUv.x <= 1.0 && fbUv.y >= 0.0 && fbUv.y <= 1.0) {
      vec3 prev = texture2D(u_feedbackTex, fbUv).rgb * u_feedbackDecay;
      col = max(col, prev * u_feedbackAmount);  // additive-like, with max for stronger trails
    }
  }
  gl_FragColor = vec4(col, 1.0);
}
```

#### 2.3 Bloom downsample shader

Standard Kawase: average 4 samples in a 2×2 pattern at half resolution. First downsample also threshold-extracts (`max(0, c - threshold)`).

```glsl
uniform sampler2D u_input;
uniform vec2 u_inputSize;
uniform float u_bloomThreshold;
uniform float u_isFirstPass;  // 1.0 only for the first downsample
void main() {
  vec2 uv = gl_FragCoord.xy / u_inputSize;
  vec2 px = 1.0 / u_inputSize;
  vec3 c = texture2D(u_input, uv + vec2(-0.5, -0.5) * px).rgb;
  c += texture2D(u_input, uv + vec2(0.5, -0.5) * px).rgb;
  c += texture2D(u_input, uv + vec2(-0.5, 0.5) * px).rgb;
  c += texture2D(u_input, uv + vec2(0.5, 0.5) * px).rgb;
  c *= 0.25;
  if (u_isFirstPass > 0.5) c = max(c - u_bloomThreshold, 0.0);
  gl_FragColor = vec4(c, 1.0);
}
```

#### 2.4 Bloom upsample shader

Tent filter (9 samples). Add to composite at full resolution at the end.

```glsl
uniform sampler2D u_input;
uniform vec2 u_inputSize;
uniform float u_bloomRadius;
void main() {
  vec2 uv = gl_FragCoord.xy / u_inputSize;
  vec2 px = u_bloomRadius / u_inputSize;
  vec3 c = vec3(0.0);
  c += texture2D(u_input, uv + vec2(-1.0, -1.0) * px).rgb * 1.0;
  c += texture2D(u_input, uv + vec2( 0.0, -1.0) * px).rgb * 2.0;
  c += texture2D(u_input, uv + vec2( 1.0, -1.0) * px).rgb * 1.0;
  c += texture2D(u_input, uv + vec2(-1.0,  0.0) * px).rgb * 2.0;
  c += texture2D(u_input, uv + vec2( 0.0,  0.0) * px).rgb * 4.0;
  c += texture2D(u_input, uv + vec2( 1.0,  0.0) * px).rgb * 2.0;
  c += texture2D(u_input, uv + vec2(-1.0,  1.0) * px).rgb * 1.0;
  c += texture2D(u_input, uv + vec2( 0.0,  1.0) * px).rgb * 2.0;
  c += texture2D(u_input, uv + vec2( 1.0,  1.0) * px).rgb * 1.0;
  gl_FragColor = vec4(c / 16.0, 1.0);
}
```

#### 2.5 Final shader

```glsl
uniform sampler2D u_composite;
uniform sampler2D u_bloom;
uniform float u_bloomIntensity;
uniform float u_chromaticAberration;
uniform float u_vignette;
uniform float u_filmGrain;
uniform float u_tonemap;  // 0=none, 1=reinhard, 2=aces
uniform vec2 u_resolution;
uniform float u_time;
void main() {
  vec2 uv = gl_FragCoord.xy / u_resolution.xy;
  vec3 col;
  if (u_chromaticAberration > 0.0) {
    vec2 ca = (uv - 0.5) * u_chromaticAberration;
    col.r = texture2D(u_composite, uv + ca).r;
    col.g = texture2D(u_composite, uv).g;
    col.b = texture2D(u_composite, uv - ca).b;
  } else {
    col = texture2D(u_composite, uv).rgb;
  }
  if (u_bloomIntensity > 0.0) {
    col += texture2D(u_bloom, uv).rgb * u_bloomIntensity;
  }
  // Tonemap
  if (u_tonemap > 1.5) {
    // ACES Filmic (Narkowicz fit)
    vec3 x = col;
    col = clamp((x*(2.51*x+0.03))/(x*(2.43*x+0.59)+0.14), 0.0, 1.0);
  } else if (u_tonemap > 0.5) {
    col = col / (col + 1.0);
  }
  if (u_vignette > 0.0) {
    float v = smoothstep(0.4, 1.0, length(uv - 0.5));
    col *= mix(1.0, 1.0 - v, u_vignette);
  }
  if (u_filmGrain > 0.0) {
    float n = hash21(uv * u_resolution.xy + u_time * 60.0) - 0.5;
    col += n * u_filmGrain;
  }
  gl_FragColor = vec4(col, 1.0);
}
```

**Files affected:**
- `src/shader-bg.js` — five new shader source strings.

---

### Step 3: Schema additions for Phase 3

Add to the `SCHEMA` const, in the same order as existing groups but appended at the end (CRITICAL: never reorder existing entries — that would break Phase 2 seeded rolls).

**New entries:**

```js
// === Phase 3 additions ===

// Pattern selection
pattern: {
  type: 'enum', default: 'plasma',
  options: ['plasma', 'truchet', 'voronoi', 'julia'],
  group: 'Patterns', label: 'Pattern A',
  description: 'Primary pattern slot. plasma = the v1 flowing lines; truchet = tile patterns; voronoi = cellular; julia = fractal.'
},
patternB: {
  type: 'enum', default: 'plasma',
  options: ['plasma', 'truchet', 'voronoi', 'julia'],
  group: 'Patterns', label: 'Pattern B',
  description: 'Secondary pattern slot, blended via FBM mask.'
},
crossfadeAmount: {
  type: 'float', default: 0.0,
  range: [0.0, 1.0], goodRange: [0.0, 0.7], scale: 'linear',
  group: 'Patterns', label: 'Crossfade A↔B'
},
crossfadeMaskScale: {
  type: 'float', default: 4.0,
  range: [0.5, 16.0], goodRange: [1.0, 8.0], scale: 'log',
  group: 'Patterns', label: 'Crossfade mask scale'
},

// Truchet params
truchetDensity: {
  type: 'float', default: 8.0,
  range: [2.0, 32.0], goodRange: [4.0, 16.0], scale: 'log',
  group: 'Truchet', label: 'Truchet density'
},
truchetLineWidth: {
  type: 'float', default: 0.15,
  range: [0.02, 0.4], goodRange: [0.05, 0.3], scale: 'linear',
  group: 'Truchet', label: 'Truchet line width'
},
truchetSmoothing: {
  type: 'float', default: 0.05,
  range: [0.005, 0.2], goodRange: [0.01, 0.1], scale: 'log',
  group: 'Truchet', label: 'Truchet edge smoothing'
},

// Voronoi params
voronoiCellSize: {
  type: 'float', default: 6.0,
  range: [1.0, 20.0], goodRange: [3.0, 12.0], scale: 'log',
  group: 'Voronoi', label: 'Voronoi cell size'
},
voronoiJitter: {
  type: 'float', default: 1.0,
  range: [0.0, 1.0], goodRange: [0.4, 1.0], scale: 'linear',
  group: 'Voronoi', label: 'Voronoi jitter'
},
voronoiMode: {
  type: 'enum', default: 'F2-F1',
  options: ['F1', 'F2', 'F2-F1'],
  group: 'Voronoi', label: 'Voronoi mode',
  description: 'F1 = distance to nearest site; F2 = second nearest; F2-F1 = cell edges.'
},

// Julia params
juliaConstantX: {
  type: 'float', default: -0.7,
  range: [-1.5, 1.5], goodRange: [-1.0, 1.0], scale: 'linear',
  group: 'Julia', label: 'Julia c.x'
},
juliaConstantY: {
  type: 'float', default: 0.27015,
  range: [-1.5, 1.5], goodRange: [-1.0, 1.0], scale: 'linear',
  group: 'Julia', label: 'Julia c.y'
},
juliaIterations: {
  type: 'int', default: 64,
  range: [16, 128], goodRange: [32, 96], scale: 'linear',
  group: 'Julia', label: 'Julia iterations'
},
juliaZoom: {
  type: 'float', default: 1.5,
  range: [0.5, 4.0], goodRange: [0.8, 2.5], scale: 'log',
  group: 'Julia', label: 'Julia zoom'
},

// Bloom
bloomIntensity: {
  type: 'float', default: 0.0,
  range: [0.0, 2.0], goodRange: [0.0, 1.0], scale: 'linear',
  group: 'Bloom', label: 'Bloom intensity',
  description: '0 = no bloom (default; passes are skipped). > 0 enables a 4-down/4-up Kawase chain.'
},
bloomThreshold: {
  type: 'float', default: 0.7,
  range: [0.0, 1.5], goodRange: [0.3, 1.0], scale: 'linear',
  group: 'Bloom', label: 'Bloom threshold'
},
bloomRadius: {
  type: 'float', default: 1.0,
  range: [0.5, 3.0], goodRange: [0.8, 2.0], scale: 'linear',
  group: 'Bloom', label: 'Bloom radius'
},

// Feedback
feedbackAmount: {
  type: 'float', default: 0.0,
  range: [0.0, 1.0], goodRange: [0.0, 0.8], scale: 'linear',
  group: 'Feedback', label: 'Feedback amount',
  description: '0 = off (default; ping-pong skipped). > 0 enables previous-frame sampling.'
},
feedbackZoom: {
  type: 'float', default: 1.0,
  range: [0.85, 1.15], goodRange: [0.92, 1.05], scale: 'linear',
  group: 'Feedback', label: 'Feedback zoom',
  description: '< 1 zooms in (tunnel), > 1 zooms out (smear).'
},
feedbackRotate: {
  type: 'float', default: 0.0,
  range: [-0.05, 0.05], goodRange: [-0.02, 0.02], scale: 'linear',
  group: 'Feedback', label: 'Feedback rotation'
},
feedbackDecay: {
  type: 'float', default: 0.95,
  range: [0.5, 0.99], goodRange: [0.85, 0.98], scale: 'linear',
  group: 'Feedback', label: 'Feedback decay'
},

// Tonemap
tonemap: {
  type: 'enum', default: 'none',
  options: ['none', 'reinhard', 'aces'],
  group: 'Final', label: 'Tonemap',
  description: 'none = passthrough (back-compat); reinhard = soft compression; aces = filmic.'
}
```

**Bump `SCHEMA_VERSION` from 1 to 2.**

**Files affected:**
- `src/shader-bg.js` — schema additions + version bump.

---

### Step 4: Schema migration v1 → v2

Append the first migration to the `MIGRATIONS` array.

```js
function migrate_v1_to_v2(saved) {
  // Add Phase 3 defaults to any preset that doesn't have them.
  // Pure additive — doesn't touch existing keys.
  var v3Defaults = {
    pattern: 'plasma',
    patternB: 'plasma',
    crossfadeAmount: 0.0,
    crossfadeMaskScale: 4.0,
    truchetDensity: 8.0,
    truchetLineWidth: 0.15,
    truchetSmoothing: 0.05,
    voronoiCellSize: 6.0,
    voronoiJitter: 1.0,
    voronoiMode: 'F2-F1',
    juliaConstantX: -0.7,
    juliaConstantY: 0.27015,
    juliaIterations: 64,
    juliaZoom: 1.5,
    bloomIntensity: 0.0,
    bloomThreshold: 0.7,
    bloomRadius: 1.0,
    feedbackAmount: 0.0,
    feedbackZoom: 1.0,
    feedbackRotate: 0.0,
    feedbackDecay: 0.95,
    tonemap: 'none'
  };
  if (saved.delta) {
    var newDelta = {};
    for (var k in saved.delta) newDelta[k] = saved.delta[k];
    saved.delta = newDelta;  // shallow clone (don't mutate stored object directly)
  }
  // Note: we don't add v3 defaults INTO the delta, because those defaults match
  // the rolled values when the new schema rolls. The migration only stamps the
  // version. Defaults arrive automatically through the SCHEMA on load.
  return saved;
}

var MIGRATIONS = [
  migrate_v1_to_v2  // index 1: from v1 to v2
];
```

Wait — re-reading my own code, the migration array's index `N` migrates from version `N` to `N+1`. So index `1` would migrate v1 → v2. The Phase 2 plan said "index N migrates from version N to version N+1." So `MIGRATIONS[0]` would be v0→v1 (which we don't have because v1 was the launch version and we treat anything tagged with v0 as warn-and-treat-as-v1). `MIGRATIONS[1]` is v1→v2.

But the existing `migratePreset` does `var fn = MIGRATIONS[v]` where v is the current version. For v=1 it looks at `MIGRATIONS[1]`. So we need a sparse array with index 1 set:

```js
var MIGRATIONS = [];
MIGRATIONS[1] = migrate_v1_to_v2;  // explicit index assignment
```

Or, since JS sparse arrays have `length` reflecting the highest set index + 1:

```js
var MIGRATIONS = [null, migrate_v1_to_v2];  // [v0->v1=null, v1->v2=fn]
```

Either works; using explicit index assignment is clearer.

**Files affected:**
- `src/shader-bg.js` — migration function + array entry.

---

### Step 5: Refactor render loop into multi-pass pipeline

The biggest single change. Replace the current single `gl.drawArrays` call with a sequence of pass invocations.

**Current render loop (Phase 2):**
```js
function render() {
  // ... compute time, modulated settings, tiered settings ...
  gl.useProgram(program);
  gl.uniform2f(loc.resolution, canvas.width, canvas.height);
  gl.uniform1f(loc.time, time);
  uploadUniforms(gl, loc, tiered);
  gl.bindBuffer(gl.ARRAY_BUFFER, positionBuffer);
  gl.vertexAttribPointer(loc.aPosition, 2, gl.FLOAT, false, 0, 0);
  gl.enableVertexAttribArray(loc.aPosition);
  gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
  // ...
}
```

**New render loop (Phase 3):**
```js
function render() {
  // ... compute time, modulated settings, tiered settings ...
  var s = tiered;

  // PASS 1: Render patternA → fboPatternA
  setActivePattern(s.pattern);
  drawTo(fboPatternA, patternProgram, s);

  // PASS 2 (conditional): Render patternB → fboPatternB
  if (s.crossfadeAmount > 0) {
    setActivePattern(s.patternB);
    drawTo(fboPatternB, patternProgram, s);
  }

  // PASS 3: Composite → fboComposite (samples patternA, patternB?, feedbackPrev?)
  bindCompositeUniforms(s, fboPatternA.tex, fboPatternB.tex, feedbackTex);
  drawTo(fboComposite, compositeProgram, s);

  // PASS 4–7 (conditional): Bloom downsample chain → bloomChain[0..3]
  // PASS 8–11 (conditional): Bloom upsample chain → bloomChain back up
  if (s.bloomIntensity > 0) runBloom(fboComposite, bloomChain, s);

  // Save composite into feedback ping-pong (next frame's feedbackPrev)
  if (s.feedbackAmount > 0) copyTexture(fboComposite, feedbackPing);
  swapFeedbackBuffers();

  // PASS FINAL: Final composition → screen
  bindFinalUniforms(s, fboComposite.tex, bloomChain[0].tex);
  drawToScreen(finalProgram, s);
}
```

**Helper functions to add:**
- `drawTo(fbo, program, settings)` — bind FBO, set viewport, use program, upload uniforms, draw quad.
- `drawToScreen(program, settings)` — same but with `gl.bindFramebuffer(gl.FRAMEBUFFER, null)` and the canvas viewport.
- `setActivePattern(patternName)` — sets `u_activePattern` uniform to the int corresponding to pattern name; uploads pattern-specific uniforms (truchet/voronoi/julia params).
- `runBloom(input, chain, settings)` — runs the 4-down/4-up Kawase chain.
- `copyTexture(srcFbo, dstFbo)` — simple identity-shader copy. Or, more efficiently, swap pointers.
- `swapFeedbackBuffers()` — alternates `feedbackPing` / `feedbackPong` references.

**FBO allocation strategy:**
- Always allocate: `fboPatternA`, `fboComposite`.
- Lazy-allocate when `crossfadeAmount > 0`: `fboPatternB`.
- Lazy-allocate when `bloomIntensity > 0`: `bloomChain[0..3]` (half-res, quarter-res, eighth, sixteenth).
- Lazy-allocate when `feedbackAmount > 0`: `feedbackPing`, `feedbackPong`.

When the flag transitions back to 0, deallocate (free GPU memory). Use a polled approach: each frame check `s.bloomIntensity > 0` and ensure the FBOs exist; check `s.bloomIntensity === 0` to deallocate.

**Files affected:**
- `src/shader-bg.js` — render loop refactor.

---

### Step 6: Pattern-shader uniform locations + dispatch

Update `lookupLocations` to add the new pattern-specific uniforms. Update `uploadUniforms` to include them.

The pattern shader needs:
- All existing plasma uniforms (preserved verbatim).
- `u_activePattern` (int 0=plasma, 1=truchet, 2=voronoi, 3=julia).
- Truchet: `u_truchetDensity`, `u_truchetLineWidth`, `u_truchetSmoothing`.
- Voronoi: `u_voronoiCellSize`, `u_voronoiJitter`, `u_voronoiMode` (float 0/1/2).
- Julia: `u_juliaConstantX`, `u_juliaConstantY`, `u_juliaIterations`, `u_juliaZoom`.

Note kaleidoscope moves from being applied *inside* `plasmaPattern` (in Phase 1/2) to being applied at the start of `main()` in the pattern shader, before pattern dispatch — so it affects all patterns equally.

**Files affected:**
- `src/shader-bg.js` — uniform-location lookup additions, pattern shader source updates.

---

### Step 7: Composite, bloom, final program setup

Compile and wire the four new programs:
- `compositeProgram`: shared vertex shader, composite fragment shader.
- `bloomDownsampleProgram`, `bloomUpsampleProgram`: shared vertex shader, bloom fragment shaders.
- `finalProgram`: shared vertex shader, final fragment shader.

Each program gets its own uniform-location lookup (since the uniform sets are different per program). Cache the locations at compile time, just like Phase 1's pattern-program locations.

**Files affected:**
- `src/shader-bg.js` — additional program setup at init time.

---

### Step 8: Update archetypes with pattern variety

Add `pattern` constraints to archetypes where it makes sense. The constraint shape for enum is either a fixed string (pin to one option) or an array of options to choose from uniformly.

```js
// Extend the sampler to support: pattern: ['plasma', 'truchet']  (uniform pick from list)
// In sampleEnum:
function sampleEnum(def, constraint, rng) {
  if (typeof constraint === 'string') return constraint;  // pinned
  if (Array.isArray(constraint)) return constraint[Math.floor(rng() * constraint.length)];  // pick from list
  var opts = def.options || [def.default];
  return opts[Math.floor(rng() * opts.length)];
}
```

Then in archetypes (additions only):

```js
calm:    { /* existing */, pattern: 'plasma', patternB: 'plasma', crossfadeAmount: [0, 0] },
dense:   { /* existing */, pattern: 'plasma' },
minimal: { /* existing */, pattern: 'plasma' },
chaotic: { /* existing */, pattern: ['plasma', 'voronoi', 'voronoi'], crossfadeAmount: [0, 0.5], bloomIntensity: [0.0, 0.6] },
neon:    { /* existing */, pattern: ['plasma', 'plasma', 'voronoi'], bloomIntensity: [0.3, 1.0], bloomThreshold: [0.4, 0.7], tonemap: 'aces' },
vapor:   { /* existing */, pattern: ['plasma', 'julia', 'julia'], bloomIntensity: [0.2, 0.8], feedbackAmount: [0, 0.5], feedbackZoom: [0.97, 1.02], tonemap: 'aces' },
sketch:  { /* existing */, pattern: ['plasma', 'truchet', 'truchet'] },
glitch:  { /* existing */, pattern: ['plasma', 'voronoi'], feedbackAmount: [0.3, 0.8], feedbackZoom: [0.93, 1.07], feedbackRotate: [-0.03, 0.03], bloomIntensity: [0.0, 0.5] }
```

**Files affected:**
- `src/shader-bg.js` — archetype block additions; `sampleEnum` extension.

---

### Step 9: Quality tier extensions

Bloom and feedback have real perf cost. The `applyTier` function should disable them in `low` and `minimal` tiers:

```js
function applyTier(base, tier) {
  // ... existing adjustments ...
  if (tier === 'low' || tier === 'minimal') {
    s.bloomIntensity = 0;
    s.feedbackAmount = 0;
    if (s.crossfadeAmount > 0 && tier === 'minimal') s.crossfadeAmount = 0;
  }
  return s;
}
```

**Files affected:**
- `src/shader-bg.js` — `applyTier` extensions.

---

### Step 10: Resize handling

When the canvas resizes, all FBOs must resize too. Bloom chain is at 1/2, 1/4, 1/8, 1/16 of canvas; recompute on each resize.

```js
function resize() {
  // existing resize ...
  // Resize all live FBOs:
  resizeFbo(gl, fboPatternA, canvas.width, canvas.height);
  if (fboPatternB) resizeFbo(gl, fboPatternB, canvas.width, canvas.height);
  resizeFbo(gl, fboComposite, canvas.width, canvas.height);
  if (bloomChain[0]) {
    for (var i = 0; i < 4; i++) {
      var w = Math.max(1, canvas.width >> (i + 1));
      var h = Math.max(1, canvas.height >> (i + 1));
      resizeFbo(gl, bloomChain[i], w, h);
    }
  }
  if (feedbackPing) {
    resizeFbo(gl, feedbackPing, canvas.width, canvas.height);
    resizeFbo(gl, feedbackPong, canvas.width, canvas.height);
  }
}
```

**Files affected:**
- `src/shader-bg.js` — `resize()` extensions.

---

### Step 11: Playground UI additions

Add new sections to the slider grid. Plan for the additions:

- **Pattern A** dropdown + **Pattern B** dropdown + **Crossfade A↔B** slider + **Crossfade mask scale** slider.
- **Truchet** sub-section: density, line width, smoothing.
- **Voronoi** sub-section: cell size, jitter, mode dropdown.
- **Julia** sub-section: constant X, constant Y, iterations, zoom.
- **Bloom**: intensity, threshold, radius.
- **Feedback**: amount, zoom, rotate, decay.
- **Final**: tonemap dropdown.

Plus 3 new showcase preset buttons:
- **Truchet** — pattern=truchet, density 12, line width 0.1, palette mode iq-cosine, vignette 0.4.
- **Voronoi+Bloom** — pattern=voronoi, voronoiMode F2-F1, voronoiCellSize 8, bloomIntensity 0.6, bloomThreshold 0.5.
- **Julia+Feedback** — pattern=julia, juliaConstantX -0.7, juliaConstantY 0.27, feedbackAmount 0.4, feedbackZoom 0.98, tonemap aces.

The existing slider-binding pattern handles numeric and color params automatically once the keys are in `numericControls` / `colourControls` arrays. Enum params (pattern, patternB, voronoiMode, tonemap) need new dropdown handlers — extend the `paletteMode` pattern from Phase 1 into a generic enum-handler array.

**Files affected:**
- `playground.html` — new sliders, dropdowns, presets, JS bindings.

---

### Step 12: Update sampler for enum-with-list constraint

Mentioned in Step 8 but call it out explicitly: `sampleEnum` needs to accept an Array constraint and pick uniformly from it. ~3 lines.

**Files affected:**
- `src/shader-bg.js` — `sampleEnum` (small extension).

---

### Step 13: Update docs/parameters.md

Append Phase 3 sections after the existing Seeds section:

- **Patterns** — list 4 patterns + their character; usage examples; per-pattern param tables.
- **Layer compositor** — `pattern`, `patternB`, `crossfadeAmount`, `crossfadeMaskScale` + how the FBM mask works.
- **Bloom** — `bloomIntensity`, `bloomThreshold`, `bloomRadius` + 4-down/4-up note.
- **Feedback** — `feedbackAmount`, `feedbackZoom`, `feedbackRotate`, `feedbackDecay` + the MilkDrop reference.
- **Tonemap** — `tonemap` enum + when to use each.
- **Schema versioning** — note that `schemaVersion: 2` is the new current; migration v1→v2 stamps existing favourites.

Update the existing "Post-FX (Phase 1)" section to note that vignette/CA/grain are now applied in the final pass after bloom/feedback.

**Files affected:**
- `docs/parameters.md` — Phase 3 sections.

---

### Step 14: Optional — multi-pattern integration example

Create `examples/multi-pattern-integration.html`:

```html
<!-- Truchet + Plasma layered, with bloom for premium feel -->
<header data-shader='{
  "pattern": "truchet",
  "patternB": "plasma",
  "crossfadeAmount": 0.4,
  "crossfadeMaskScale": 3.0,
  "truchetDensity": 10,
  "truchetLineWidth": 0.12,
  "bloomIntensity": 0.5,
  "bloomThreshold": 0.5,
  "tonemap": "aces",
  "vignette": 0.3
}'>
  <h1>Layered patterns.</h1>
</header>
```

**Files affected:**
- `examples/multi-pattern-integration.html` (new).

---

### Step 15: Update README.md and roadmap

- README: mark Phase 3 delivered; mention multi-pattern + bloom + feedback as headline; link `multi-pattern-integration.html`.
- Roadmap: bump status banner to `Phases 1 + 2 + 3 complete; Phases 4–5 pending`.

**Files affected:**
- `README.md`, `plans/2026-05-08-v2-roadmap.md`.

---

### Step 16: Visual + functional smoke test (manual)

Browser-only. Listed for the user to run after implementation.

**Checklist:**

- [ ] Phase 1+2 back-compat: `examples/basic-integration.html` + the v1 ICUMD playground presets render visually identical to before Phase 3. (No Phase 3 params present → defaults → all new passes skipped.)
- [ ] `examples/auto-cycle-integration.html` still cycles correctly.
- [ ] Each of the 4 patterns (plasma / truchet / voronoi / julia) renders correctly in slot A.
- [ ] `crossfadeAmount = 0.5` blends two different patterns with an organic FBM mask.
- [ ] `bloomIntensity = 0.5` produces visible glow on bright pixels; `0` is identical to no bloom.
- [ ] `feedbackAmount = 0.5` with `feedbackZoom = 0.98` produces a slow-zoom infinite-tunnel effect.
- [ ] `tonemap = 'aces'` softens highlights without destroying contrast.
- [ ] Quality tier downgrade disables bloom + feedback; observable in console + visually.
- [ ] Resize the window — all FBOs follow correctly, no stretched/wrong-sized intermediate stages.
- [ ] A v1 saved preset (manually crafted with `schemaVersion: 1` in localStorage) loads correctly and is re-stamped to v2.
- [ ] All new playground sliders update the shader live.
- [ ] 3 new showcase preset buttons each produce their named effect.
- [ ] Roll button still works; the rolled preset's pattern selection respects archetype constraints.
- [ ] No console errors during the lifecycle.

**Files affected:**
- `outputs/phase-3-baseline-screenshots/` (manual PNG captures).

---

### Step 17: Mark plan + roadmap status

After validation: update plan to Implemented, append Implementation Notes, bump roadmap.

**Files affected:**
- This plan, the roadmap.

---

## Connections & Dependencies

### Files That Reference This Area

- `src/shader-bg.js` — Phase 3 extends; major restructure.
- `playground.html` — Phase 3 adds sections.
- `examples/basic-integration.html` — unchanged.
- `examples/auto-cycle-integration.html` — unchanged.
- `examples/multi-pattern-integration.html` — new.
- `docs/parameters.md` — Phase 3 sections.
- `README.md`, `plans/2026-05-08-v2-roadmap.md` — status updates.

### Updates Needed for Consistency

- Schema version reference: anywhere v2 says `SCHEMA_VERSION = 1` becomes `SCHEMA_VERSION = 2`.
- Migrations array: gains its first entry.
- Quality tier table in `docs/parameters.md`: updated to mention bloom+feedback disablement on low/minimal.

### Impact on Existing Workflows

- **v1/Phase 2 back-compat:** preserved by construction. All Phase 3 params default to neutral values (off / passthrough / identity); without them, the pipeline skips the new passes entirely and the output is byte-clean to Phase 2.
- **Saved presets from Phase 2:** loaded → migrated v1 → v2 → re-stamped on next save. Visually identical because migration only adds defaults to params the renderer would already default-fall to anyway.
- **Production sites (icumediadesign.co.nz):** unaffected unless they opt in to Phase 3 features.
- **Toolkit commands:** unchanged.

---

## Validation Checklist

- [ ] `node --check src/shader-bg.js` passes.
- [ ] All Phase 3 sections present in shader-bg.js with `// === SECTION (Phase 3) ===` banners.
- [ ] `SCHEMA_VERSION === 2`.
- [ ] `MIGRATIONS[1]` is the v1→v2 migration function.
- [ ] All ~17 new params in SCHEMA with valid metadata (default, range, scale, group, label).
- [ ] `window.HeroShader.schemaVersion === 2`.
- [ ] Pattern dispatch: each of `pattern: 'plasma' | 'truchet' | 'voronoi' | 'julia'` produces a distinct visible result.
- [ ] `crossfadeAmount > 0` produces visible blending; `=== 0` skips patternB pass entirely (verify in console / via FBO allocation log).
- [ ] `bloomIntensity > 0` allocates bloom chain; `=== 0` does not.
- [ ] `feedbackAmount > 0` allocates feedback ping-pong; `=== 0` does not.
- [ ] Tonemap `'none'` is byte-clean passthrough; `'aces'` visibly softens highlights.
- [ ] A v1 saved preset migrates cleanly to v2 on load.
- [ ] Resize handling: FBOs follow canvas size correctly.
- [ ] Quality tier downgrade kills bloom + feedback as expected.
- [ ] Phase 1/2 back-compat: `examples/basic-integration.html` renders identically.
- [ ] Phase 2 back-compat: existing favourites in localStorage load correctly post-migration.
- [ ] Playground UI: all new sliders work; 3 new presets function.
- [ ] `examples/multi-pattern-integration.html` renders the documented Truchet+Plasma layered look.
- [ ] Bundle size of `src/shader-bg.js` documented (target < 80 KB raw).

---

## Success Criteria

The implementation is complete when:

1. **All 4 patterns render correctly** as individual `pattern` selections.
2. **Two-pattern crossfade** with FBM mask produces an organic blend, not a hard line.
3. **Bloom** is visibly different from no-bloom; subjectively "looks expensive."
4. **Feedback** at typical settings (`amount=0.5, zoom=0.98`) produces a recognisable tunnel/trail effect; at `amount=0` is identical to no feedback.
5. **Tonemap** options each produce visibly different output; `'none'` is byte-clean passthrough.
6. **v1 → v2 migration** works on a real saved preset (test: load Phase 2 favourites, see them re-stamped to v2 with no visual change).
7. **Phase 1+2 back-compat is byte-clean** — `examples/basic-integration.html` and existing playground presets render identical.
8. **Quality tier system** kills the expensive new passes on low/minimal tiers.
9. **No new dependencies.** `src/shader-bg.js` remains the single deployment file.
10. **Bundle size under 80 KB raw.**

---

## Notes

### Risks and watch-outs

- **FBO refactor is the biggest single change in any Phase so far.** Touching the render loop carries risk. Mitigation: keep the existing `gl.drawArrays`-to-screen path as a fallback when no Phase 3 features are active. Specifically: if `pattern === 'plasma' && crossfadeAmount === 0 && bloomIntensity === 0 && feedbackAmount === 0 && tonemap === 'none'`, take the v2 single-pass code path verbatim. This means the Phase 1+2 back-compat path is literally unchanged — bypassing all the new architecture when nothing's using it. **Do this.**
- **Driver quirks with multiple FBOs.** Some old GPUs (Intel HD 3000-era) struggle with 5+ active FBOs simultaneously. Mitigation: lazy allocation already keeps the FBO count to whatever's needed.
- **GLSL ES 1.00 loop limits in Julia pattern.** Same as Phase 1's `MAX_LINES = 32`: use `const int MAX_JULIA = 128; for (int i = 0; i < MAX_JULIA; i++) { if (float(i) >= u_juliaIterations) break; ... }`.
- **`mediump` precision in Julia at deep zooms.** `juliaZoom > 3` may show banding/precision artefacts on mobile. Acceptable for Phase 3; could upgrade to `highp` precision at the top of the pattern shader (or per-function) if it's a real complaint.
- **Bloom RGBA8 + threshold-clamp.** Means we can't bloom values that were genuinely above 1.0 in HDR before tonemapping. Subtle; the threshold-extract gives roughly the same look. If a future phase wants true HDR, swap the bloom FBOs to half-float (extension required on WebGL 1, baseline on WebGL 2).
- **Feedback at `feedbackZoom` very close to 1.0** can produce numerical accumulation drift over many frames. Acceptable for typical use; kicks-back on visibility-pause (when the tab is hidden, frames stop, the feedback texture stays as the last frame).
- **Performance on iGPU**: the worst case (4 patterns dispatched, crossfade on, bloom on, feedback on, tonemap=aces) is ~2-3× the cost of Phase 2's worst case. For a hero shader at 1080p, integrated GPUs handle this fine at 60fps. The auto-quality tiers will downgrade if a device falls behind.

### Future-phase hooks already in place

- **Phase 4 audio reactivity:** the new pattern functions can read audio uniforms (`u_bass`, `u_mid`, `u_treble`, `u_rms`, `u_beat`, `u_centroid`) once they're added in Phase 4. Each pattern can pick its preferred audio mapping.
- **Phase 5 reaction-diffusion:** trivial to add as a 5th pattern using the same FBO infrastructure (RD just is a pattern that needs feedback, which Phase 3 already supports).
- **Phase 5 input bus / Tweakpane:** new params get the same schema-driven UI treatment automatically.
- **Phase 5 Evolve UI:** the genetic-algorithm crossover treats Phase 3 params as just more genes; archetype-aware mutation rates apply naturally.

### Out-of-scope reminders

- No Tweakpane editor — Phase 5.
- No reaction-diffusion pattern — Phase 5 (or experimental once Phase 3 ships).
- No music reactivity — Phase 4.
- No HDR float FBOs — defer to a future quality pass.
- No new dependencies.

### Estimated effort

5–8 days of focused work. Distribution:
- ~1.5 days: pass manager + render loop refactor + back-compat fast-path verification.
- ~1 day: 3 new pattern shaders + dispatch wiring.
- ~1 day: composite shader (with crossfade + feedback sample) + final shader.
- ~1.5 days: bloom chain (4 down + 4 up + threshold logic).
- ~0.5 day: schema additions + migration v1→v2.
- ~0.5 day: archetype enrichment + sampler enum-list extension.
- ~1 day: playground UI extensions + new presets.
- ~0.5 day: docs + README + smoke test.
