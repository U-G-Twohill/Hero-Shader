# Research: WebGL Shader Visual Techniques

> Generated 2026-05-08 as part of the v2 expansion brief. Reference material for the upgrade roadmap at `plans/2026-05-08-v2-roadmap.md`.

A reference report for extending Hero Shader from one flowing-lines plasma into a multi-pattern, multi-layer, post-processed visual engine. Prioritized by bang-per-buck on integrated GPUs running WebGL 1 single-quad, with WebGL 2 callouts where they matter.

---

## 1. Pattern Families

Ranked roughly by bang-per-buck for a single full-screen fragment pass.

### S-tier (high impact, low cost)

**Plasma / additive sin field** *(current shader)*
Sum of sine waves over rotated/scaled coordinates produces flowing color fields. Params: number of harmonics, frequencies, phase offsets, amplitude weights, time scaling. Cost: ~5–20 ALU ops per harmonic, trivially cheap. The bedrock of demoscene visuals.

**Domain warping (Inigo Quilez style)**
Sample a noise field, then use that result to offset the coordinates into another noise field — recursively. `q = fbm(p); r = fbm(p + q); color = fbm(p + r)`. Params: warp depth (1, 2, or 3 levels), warp magnitude per level, base noise scale. Cost: each level is N FBM evaluations; 2 levels of 4-octave FBM ≈ 12 noise lookups (~moderate). Visually transformative — turns a flat noise into a living, organic painting. **Highest "wow per line of code" of any technique.**

**Kaleidoscope / radial symmetry**
Convert UV to polar `(r, θ)`, modulo `θ` by `2π/N`, mirror by `abs(θ - π/N)`, sample any underlying pattern. Params: segment count N, center offset, rotation, optional spiral term. Cost: ~10 ALU ops on top of base pattern. Instant-payoff: makes any pattern look like a hand-cut mandala.

**FBM (Fractal Brownian Motion) over value/gradient noise**
Sum of N octaves of noise at doubling frequencies and halving amplitudes. Params: octave count (3–6), lacunarity (~2.0), gain (~0.5), seed offset. Cost: dominated by noise primitive — value noise is ~6 lookups + lerps per octave; gradient (Perlin/Simplex) is heavier. Use **Simplex** in 2D (cheaper, no axis bias), **value noise** if you need 8+ octaves cheap. Foundation for warping, terrain-like fields, clouds.

**Truchet tiles**
Quantize UV into a grid, hash each cell to pick from a small set of primitives (arcs, triangles, lines), draw with SDF. Params: tile density, primitive set, rotation randomness, line width. Cost: very cheap — one hash + 1–2 SDFs per pixel. Pairs beautifully with kaleidoscope and domain warp. Underrated; produces "designer-poster" looks effortlessly.

### A-tier (great impact, moderate cost)

**Voronoi / cellular (Worley)**
For each pixel, find distance to nearest of N hash-jittered grid points. Output `F1`, `F2`, or `F2 - F1` for cell-edge effects. Params: cell size, jitter amount, distance metric (Euclidean / Manhattan / Chebyshev), F1/F2 mode. Cost: 9-cell neighborhood lookup ≈ 9 hashes per pixel — moderate. F2-F1 gives the iconic crystalline veining; multi-octave cellular makes "stone" textures.

**Metaballs**
Sum `1/distance²` from a handful of moving centers, threshold at a value. Params: ball count (4–16), radii, motion paths, threshold for outline vs fill. Cost: O(N) per pixel where N is ball count — 16 balls fine, 64 fine on iGPU. Use SDF smooth-union (`smin`) for soft blobs; add color blending between balls for chromatic blob fields.

**Raymarched SDFs (basic)**
March a ray against signed-distance functions. For 2D-feeling output, use orthographic camera + simple shapes (spheres, torus, boxes) with `smin` blending. Params: shape list, smin radius, fog, glow accumulation per step. Cost: ~32–64 march steps × SDF cost; integrated GPU handles 64 steps × 4 primitives at 1080p / 60fps. Glow accumulation (`glow += 0.01 / (0.01 + d*d)`) inside the march loop is the cheapest "good" volumetric effect.

**Curl noise flow fields (analytic, not simulated)**
Compute curl of a noise field analytically: `vec2 curl = vec2(dN/dy, -dN/dx)` via finite differences on FBM. Sample at the pixel and offset color/coords, or accumulate by stepping along the curl. Params: noise scale, time evolution, step count for trails, integration length. Cost: 2 noise samples for the gradient (cheap), or N samples if accumulating. Produces silky organic flow far better than a simple `sin`-warp.

**Spectral / interference / moiré**
Multiply or add two near-frequency periodic patterns: `sin(p*f1) * sin(p*f2)`, or compute `cos(distance from A) + cos(distance from B)` for two-source interference. Params: source positions/count, frequencies, phase. Cost: dirt cheap. Hugely under-explored; gives that "physics-textbook diffraction pattern" look that reads as instantly intelligent.

### B-tier (high impact, higher cost or requires feedback)

**Reaction-diffusion (Gray-Scott / BZ)**
Two-channel feedback: `du/dt = Du*∇²u - uv² + F(1-u)`. Requires ping-pong framebuffers. Params: feed rate F, kill rate K, diffusion ratios. Cost: cheap per step, but needs **30–200 steps per frame** to evolve visibly — typically you run a few steps per frame and let it accumulate. Produces zebra stripes, coral, mitosis patterns no other technique matches. **Requires WebGL with FLOAT or HALF_FLOAT framebuffer support** — WebGL 1 needs `OES_texture_half_float` extension; WebGL 2 has it baseline.

**Fluid sim approximations**
Stable-fluids style: ping-pong velocity + dye textures, advect (sample backward along velocity), apply forces, project to divergence-free (Jacobi iterations on pressure). Params: viscosity, dissipation, force injection, Jacobi iteration count (20–40). Cost: 4–6 passes per frame, each cheap individually but needs multiple framebuffers. Pavel Dobryakov's WebGL fluid demo is the canonical reference. **Best feedback effect in the catalog** but the most architecturally demanding.

**Fractals (Mandelbrot / Julia)**
Iterate `z = z² + c` until escape; color by iteration count or `log(log|z|)` for smooth bands. Params: center, zoom, max iterations (64–512), Julia seed `c`, coloring function. Cost: average iter count × ~8 ops. Smooth-iteration coloring + palette function = poster-art quality. **Float precision is the bottleneck** at deep zooms in WebGL 1 — WebGL 2 highp helps.

**Kaleidoscopic IFS / Mandelbox**
Repeated fold/scale: `p = abs(p) - offset; p *= scale;` in a loop. Params: fold offset, scale, rotation between folds, iteration count. Cost: 8–16 iterations of cheap math. Combined with raymarching, produces the Syntopia/Fragmentarium "alien temple" look. With 2D folding alone, it's nearly free and stunning.

**Lichtenberg / lightning branching**
Procedural recursive splitting from a seed point — typically computed per-pixel by SDF-to-tree, or by hashing branch positions. Practical fragment-only approach: many short noisy line segments accumulated with hashed seeds; or use **Worley F2-F1 ridges + threshold + glow** for a fast lightning-look. Params: branch count, jaggedness (noise scale on path), thickness, glow falloff. Cost: depends on approach — Worley-ridge fakes are cheap; true recursive trees are expensive without compute shaders.

### C-tier (expensive or niche)

**Curl-noise particle flow rendered as trails**
True particle accumulation needs vertex/instanced rendering or compute. Fragment-only fake: stepwise march along curl noise, accumulating shaded samples per pixel — works but limited to ~16–32 steps. **WebGL 2 transform feedback or compute is the right tool.** Bang-per-buck is poor in WebGL 1; reasonable in WebGL 2.

**Flow fields with arrow-sampled streamlines**
Like above but render explicit streamlines. Best done with line-instanced geometry, not pure fragment.

**Audio-spectrum / Winamp line-spectrum**
Sample FFT bins (uploaded as 1D texture from Web Audio API), draw bars/lines/circular spectrum. Cost: trivial. Bang-per-buck **enormous** when audio is involved — must include if there's any music input.

---

## 2. Post-Processing FX Stack

The list, from most-impact-per-pixel to least. All assume one or more additional full-screen passes consuming the previous render target.

| FX | Cost | Passes/FBOs | Notes |
|---|---|---|---|
| **Bloom (dual-filter Kawase)** | Moderate | 4–6 (downsample chain + composite) | Best quality/cost ratio. ~4 down + 4 up at half-res each step. Single-pass Gaussian is cheaper but blurrier per-cost. Use linear-filtering downsample tricks. |
| **Chromatic aberration** | Trivial | 1 | Sample R/G/B at slightly offset UVs, often radially. Free, instant "expensive look". |
| **Vignette** | Trivial | 0 (in-shader) | `smoothstep(0.4, 1.0, length(uv-0.5))` multiply. Always include. |
| **Film grain** | Trivial | 0 (in-shader) | Hash(uv + time) added to luminance. Mix with luma, not RGB, for cinematic feel. |
| **Scanlines / CRT** | Cheap | 0 (in-shader) | `mix(1, 0.85, mod(gl_FragCoord.y, 2.0))`. Add barrel distortion + RGB mask for full CRT. Lottes' CRT shader is the reference. |
| **Pixelation / mosaic** | Trivial | 0 or 1 | `floor(uv*N)/N` before sampling. |
| **Edge detection** | Cheap | 1 | Sobel/Roberts on 8 neighbors. Combine with original via `mix` for "ink outline". |
| **Posterization** | Trivial | 0 | `floor(c*levels)/levels`. Pair with edge detection for cel-shading. |
| **Color grading (LUT)** | Cheap | 1 | 32³ tile LUT in a 2D texture. Industry-standard. Lift/gamma/gain is even cheaper if no LUT. |
| **Hue rotation** | Trivial | 0 | RGB→HSV→shift→RGB, or rotation matrix in YIQ space. |
| **Kaleidoscope post** | Cheap | 1 | Polar-fold UVs before sampling input texture. |
| **Feedback / echo** | Cheap per frame | 2 (ping-pong) | Render last frame back, slightly transformed (zoom, rotate, fade). Cornerstone of MilkDrop aesthetic. |
| **Motion blur** | Moderate | 1 + velocity buffer | True version needs velocity. Cheap fake: blend with previous frame buffer (= directional feedback). |
| **DoF on 2D** | Cheap | 1–2 | Variable blur radius based on a pseudo-depth field (e.g. luminance or noise). Looks great paired with bloom. |
| **Dithering** | Trivial | 0 | Bayer matrix or blue-noise texture lookup before quantization. Essential for low-bit aesthetics and for hiding banding in dark gradients. |
| **Noise overlay** | Trivial | 0 | Same shape as grain but colored/structured. |

**Minimum viable stack:** vignette + chromatic aberration + grain + tone-map curve, all in-shader, zero extra framebuffers, instant "pro" feel.

**Next tier up:** add bloom (one downsample chain) and feedback (ping-pong) — these two cover 80% of "trippy visualizer" character.

---

## 3. Layering & Blending Architectures

### Single-pass composition (simplest)
Compute pattern A and pattern B in the same shader, blend with a mask. Mask can be:
- A scalar uniform (crossfade slider)
- A scalar derived from a third pattern (FBM-driven mix gives organic transitions)
- A radial/UV gradient

Cost: A + B + mask ALU. **No framebuffers needed.** Limit: total instruction count and texture-lookup count.

### Multi-pass with framebuffers
Each pattern renders to its own texture, then a composite pass blends. Required when:
- A pattern needs feedback (RD, fluid, motion echo)
- You need many patterns (fragment program gets too big)
- Post-FX needs the full image (bloom, edge detection)

**Blend modes worth supporting:**
- **Additive** (`a + b`) — energy, glow, lights
- **Screen** (`1 - (1-a)*(1-b)`) — softer additive, stays in [0,1]
- **Multiply** (`a*b`) — shadows, masks
- **Overlay/Soft-light** — contrast-preserving combine
- **Difference** (`abs(a-b)`) — chromatic, glitchy
- **Lighten/Darken max/min** — punchy
- **Linear/normal with mask alpha** — standard layering

### Displacement chaining
Sample pattern A, use its value as UV offset when sampling pattern B: `B(uv + scale * A(uv))`. This is the in-shader equivalent of Photoshop's "displace". Stacking 2–3 of these IS domain warping. Single-pass-friendly.

### Minimum framebuffer count for the example "A + B with crossfade + Bloom + CA"

- **Tightest:** 4 FBOs.
  - FBO1 = composite of A and B (single shader does both + blend)
  - FBOs 2–3 = bloom downsample/upsample chain (can ping-pong; reuse 2 textures in a 4-step chain by overwriting)
  - FBO4 = final = sample FBO1 + bloom result, apply CA + tone-map → screen
- **Comfortable:** 6 FBOs. Separate A and B (lets you cache one if it's expensive), separate downsample chain (4 textures), final pass.
- **WebGL 2 with MRT:** can reduce by writing multiple targets in one pass (e.g. emissive + base from the same pattern shader).

### Mask-driven compositing pattern
The key idiom: build a "mask shader" that outputs a single channel (often FBM, noise, gradient, or radial) and use it as the mix factor between layers. Animating the mask is more visually interesting than animating the layers themselves.

---

## 4. Color Systems

**Inigo Quilez palette function** — `color(t) = a + b * cos(2π * (c*t + d))` with `a, b, c, d` as `vec3`s. Four numbers per channel, infinite tasteful palettes, smooth and seamless. **This single function should be the default coloring system.** IQ's palette page has dozens of preset `(a,b,c,d)` quads.

**Gradient maps from 1D LUT** — sample a 1D (or thin 2D) texture by some scalar of the pattern (luminance, noise value, distance). Lets users design palettes externally (Photoshop gradient export). Industry-standard for visualizers.

**HSV/HSL cycling** — convert RGB→HSV, shift hue by time, convert back. Cheap, dramatic. Hue rotation matrix in linear RGB (≈YIQ rotation) is even cheaper and avoids HSV's chroma artifacts.

**OKLab / OKLCH** — perceptually uniform; gradient interpolation in OKLab looks dramatically better than RGB lerp (no muddy mid-tones between complementary colors). Slightly more math but worth it for any explicit two-color blend. ~20 ops to convert each way.

**Palette-from-image** — extract dominant colors from an uploaded image (k-means or median cut, done in JS once, fed in as uniforms). Lets users theme the visual to a brand color or photo.

**Per-layer palette + global hue offset** — each pattern layer has its own palette; a global hue rotation cycles all of them together. Simple, powerful.

**Bonus: tonemapping** — even non-HDR shaders benefit from a soft `c / (c + 1)` Reinhard or ACES-fit tonemap on the final output. Allows accumulation past 1.0 (bloom, additive layers) without clipping to white.

---

## 5. Advanced Motion Controls

**Per-layer time multipliers** — each layer has its own `timeScale` and `timeOffset`. Lets the foreground race while the background drifts.

**Multiple time axes** — `time`, `slow_time = time*0.1`, `fast_time = time*4`, `bar_time` (audio-synced) — sample each pattern with whichever axis suits. Most underrated upgrade in any visualizer.

**Scrubbing / rewind** — store time as a controllable variable, allow user to drag a timeline. Trivially adds replay/scrub UI value.

**Time noise / jitter** — `t + amp * noise(t * freq)`. Produces "jittery hand" or "drunken" motion. Set `amp` to small values for human feel, large for chaos.

**Beat-synced phase-locked time** — instead of linear time, drive phase from audio beat detection: `phase += beatDelta`, snap to bar boundaries. Use bar-quantized phase to drive structural changes (palette shifts, layer crossfades) on the downbeat.

**Parameter LFOs** — each parameter can be `static + amp * waveform(t * rate + phase)`. Waveforms: sine, triangle, square, ramp, sample-and-hold (random value held for 1 period). Identical concept to modular synth LFOs; same UX works (rate, amp, shape, phase).

**Random walks / smoothed mutation** — for parameters that should drift but not oscillate: `target` reseeds randomly every N seconds, current value cosine-interpolates toward `target`. Catmull-Rom or cosine ease produces organic parameter motion that feels designed.

**Macro automation** — define a "scene" as a snapshot of all parameters; interpolate between scenes over time (or beat-synced). This is how MilkDrop presets work — it's a scene-graph in time.

---

## 6. References Worth Studying

### Foundational reading
- **Inigo Quilez's site** (iquilezles.org) — articles on noise, distance functions, raymarching, palette generation, smooth minimum, domain warping, and rendering. The single highest-value resource.
- **The Book of Shaders** (Patricio González Vivo & Jen Lowe, thebookofshaders.com) — best gentle-yet-deep introduction to fragment shaders.
- **Shadertoy** (shadertoy.com) — sort by "Popular All Time". Specific shaders to study:
  - "Seascape" by TDM
  - "Protean clouds" by nimitz
  - "Apollian" / "Apollian with a twist" by Kali
  - "Octgrams" by whisky_shusuky
  - "Truchet + Kaleidoscope FTW" series
  - IQ's "Warping" demo
  - "Auroras" by nimitz
  - "Combustible Voronoi" by Shane

### Libraries / code to lift
- **hg_sdf** (Mercury / Christophe Schied) — GLSL SDF library: primitives, operators, repetition, folding. Drop-in.
- **lygia** (Patricio González Vivo, github.com/patriciogonzalezvivo/lygia) — modular GLSL shader library: noise, color, generative, lighting, math. WebGL 1 compatible. **Treat this as a stdlib.**
- **glsl-noise** (Ashima/Stefan Gustavson) — canonical Simplex noise implementations.
- **Three.js postprocessing** (and its companion `postprocessing` npm package by Vanruesc) — production-quality bloom, SSAO, DOF, glitch, smaa.
- **Pavel Dobryakov's WebGL fluid demo** (github.com/PavelDoGreat/WebGL-Fluid-Simulation) — gold standard for stable-fluids in the browser.

### Live-visual / music-visualizer ecosystem
- **Butterchurn** (github.com/jberg/butterchurn) — MilkDrop 2 ported to WebGL. Per-pixel equation evaluator, motion vectors, custom waves, custom shapes.
- **projectM** (github.com/projectM-visualizer/projectm) — C++ MilkDrop port.
- **Hydra** (hydra.ojack.xyz, by Olivia Jack) — JavaScript live-coding visual synth, fragment-shader-backed. Excellent reference for a chainable layer/blend API design.
- **VEDA** / **glslViewer** / **ShaderGif** — runtime environments worth borrowing UI patterns from.
- **KodeLife** — commercial; great UX inspiration for parameter binding.

### Demoscene / fractal-specific
- **Fragmentarium** & **Mandelbulber** — for kaleidoscopic IFS and Mandelbox techniques.
- **Syntopia** (Mikael Hvidtfeldt Christensen's blog) — KIFS deep dives.
- **Pouet.net** demoscene productions — for raw inspiration.

### Color / palette
- **IQ's "Palettes" article** (iquilezles.org/articles/palettes) — the cosine palette function plus presets.
- **ColorBox / Coolors / Adobe Color** — for sourcing palettes that go into the (a,b,c,d) fitter.
- **Björn Ottosson's OKLab post** (bottosson.github.io/posts/oklab) — definitive perceptual-color reference.

---

## 7. Interaction Inputs

Ranked by signal richness and ease of capture in a browser.

### Strong, easy
- **Mouse position** — drives center of warp/kaleidoscope/zoom. Smooth with one-pole filter.
- **Mouse velocity** — drives turbulence, parameter LFO depth.
- **Click/tap impulses** — inject ripples, particle bursts, palette flips.
- **Touch trails (multi-touch)** — render trails in a feedback buffer. Phenomenal on mobile.
- **Scroll position** — page-scroll-driven parameter changes. Excellent for hero-shader-on-marketing-site.
- **Viewport size / aspect** — responsive composition.
- **Time-of-day / system clock** — palette warmth shift (cool morning, warm sunset).
- **Idle time** — escalate complexity (or simplify) when user hasn't interacted in 30s.

### Useful, mobile-flavored
- **Device orientation (gyro / accelerometer)** — `DeviceOrientationEvent` (with permission on iOS). Tilt drives parallax.
- **Pointer pressure** — `PointerEvent.pressure`, supported on stylus/Force Touch.
- **Hover proximity** — distance from mouse to a region drives local warp.

### Niche / situational
- **Battery level**, **Network type**, **Visibility / focus**, **Page metrics (FPS)** for auto-tune.
- **Geolocation / weather** — pull live data, drive palette/density.
- **Webcam motion** — capture frame, compute frame-difference, drive warp.
- **Mic input level (non-music)** — RMS volume drives any parameter.

### Aggregating inputs
Build an **input bus** abstraction: every input source produces normalized scalars in [0,1] or [-1,1]. Any parameter can be bound to any input via a small modulation matrix (input × scale + offset). Patch-cable model — scales effortlessly.

---

## WebGL 1 vs WebGL 2 — What Actually Unlocks

Most of this report runs in WebGL 1 with extensions. Things that **meaningfully** improve in WebGL 2:

- **Float / half-float framebuffers baseline** — no extension dance for HDR, RD, fluid sim. Big QoL.
- **Multiple render targets (MRT)** — output to 4–8 framebuffers in one pass. Halves passes for split base/emissive/mask outputs.
- **Instanced rendering** baseline — particle/streamline rendering becomes practical without `ANGLE_instanced_arrays`.
- **Transform feedback** — particle systems on the GPU without compute shaders.
- **3D textures / texture arrays** — proper LUTs (32³ instead of tiled 2D).
- **GLSL ES 3.00** — `textureLod` everywhere, integer ops, bitwise hashes, `flat` interpolation, `switch`, dynamic loop bounds, structs as uniforms work properly.
- **Uniform Buffer Objects** — pass dozens of parameters cleanly.
- **`textureGather`** — 4-sample fetches in one op.

Things WebGL 2 doesn't solve: no compute shaders (WebGPU does). For real particle sims and large-data work, plan to migrate to WebGPU eventually.

---

## Bang-per-Buck Shortlist (Build Order Recommendation)

If implementing for maximum visual range vs. effort, here is the suggested order:

1. **IQ cosine palette function** — replace any hard-coded color logic. Half-day. Massive variety unlock.
2. **Domain warp (1–2 levels) over current plasma** — ten lines of code. Transforms the current shader into something IQ-tier.
3. **Kaleidoscope post-transform + vignette + grain + chromatic aberration** — all in-shader, no FBOs. One day. Production polish.
4. **Bloom (dual-filter Kawase, ~4 passes)** — one day. Carries the entire "premium" feel.
5. **FBM-driven mask crossfade between two patterns** — adds the second pattern slot and architecture for N patterns. One day.
6. **Per-layer time axes + parameter LFOs** — JS-side mostly. Half-day. Massive motion vocabulary unlock.
7. **Add Truchet, Voronoi, and one fractal (Julia) as pattern modes** — each ~half-day with the architecture in place.
8. **Feedback buffer (ping-pong) with zoom/rotate/fade** — one day. Unlocks the entire MilkDrop aesthetic family.
9. **Audio FFT input + beat detection** — one day with Web Audio API. Reactivity = the killer feature.
10. **Reaction-diffusion as a pattern mode** — one day given feedback architecture. The visual ceiling rises sharply here.

---

## Closing Notes

The single most leveraged decision is committing to a **layered architecture** early: pattern → modulation → composite → post-FX → output, with named buffers and a parameter bus. Once that exists, every technique in this report becomes a plug-in. Without it, each new effect rewrites the shader.

The second most leveraged decision is the **palette function** — IQ's cosine palette pays for itself within an hour and removes color choices as a friction point forever after.

Everything else is content.
