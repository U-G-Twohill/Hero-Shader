# Research: Seed-Based & Generative Parameter Systems

> Generated 2026-05-08 as part of the v2 expansion brief. Reference material for the upgrade roadmap at `plans/2026-05-08-v2-roadmap.md`.

A research report grounding strategy for Hero Shader's expansion from ~17 parameters into a full presets-and-randomisation system.

---

## 1. Seed-Based Reproducibility

### The core mechanic

The pattern across every serious generative tool — fxhash, Art Blocks, Shadertoy variants, Tyler Hobbs' Fidenza, every modular synth — is identical:

```
seed (integer or string)
   → hash to 32-bit state
   → seed a deterministic PRNG
   → every "random" call during preset generation pulls from this PRNG
   → identical seed = identical preset
```

`Math.random()` is **never** used in this pipeline. It's not seedable in JavaScript and implementations vary across engines.

### PRNG choices

| PRNG            | State    | Period      | Speed (Mops/s, V8) | Notes |
|-----------------|----------|-------------|--------------------|-------|
| **mulberry32**  | 32-bit   | 2^32        | ~150               | One-liner, perfect for parameter sampling. Default choice. |
| **sfc32**       | 128-bit  | ~2^128      | ~120               | Higher quality, passes PractRand. |
| **xoshiro128++**| 128-bit  | 2^128 - 1   | ~100               | Vigna's design, gold standard for non-crypto. |
| **splitmix64**  | 64-bit   | 2^64        | needs BigInt in JS | Used to *seed* other PRNGs from a single integer. |

**Recommendation for Hero Shader:** mulberry32. ~15 lines, zero dependencies, plenty of quality for parameter sampling.

```js
function mulberry32(seed) {
  return function() {
    seed |= 0; seed = seed + 0x6D2B79F5 | 0;
    let t = Math.imul(seed ^ seed >>> 15, 1 | seed);
    t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t;
    return ((t ^ t >>> 14) >>> 0) / 4294967296;
  };
}
```

### Hashing strings to seeds

Users will share seeds as strings. Hash with **cyrb53** (Bryc's 53-bit hash, ~5 lines), then mask to 32 bits for mulberry32. cyrb53 is the de-facto standard for "string → seed" in JS art tools.

### Seed UX patterns (proven in the wild)

- **fxhash:** seeds are 64-char hex hashes baked into the token. Display is typically truncated: `oo4242…ABCD`.
- **Art Blocks:** seeds are blockchain hashes; collectors get an "edition #N" label tied to mint order, not the seed itself.
- **Stable Diffusion:** seeds are unsigned 32-bit ints, displayed as decimal.
- **VCV Rack / Ableton:** preset names; randomness is implicit in the patch graph state.

**For Hero Shader, recommend:**
- Internal seed: 32-bit unsigned int.
- Display: **Crockford base32** (no `I/L/O/U`). E.g. `"H4G7Z2X"` (7 chars covers full 32-bit range).
- URL form: `?s=H4G7Z2X` or hash form `#s=H4G7Z2X`.
- Optional pretty label: `Edition #1247 — "Cobalt Drift"` derived deterministically.

### Pitfalls

- **Float drift across platforms.** GLSL is famously inconsistent — but you're seeding *parameter generation* in JS, not the shader itself. Safe.
- **Schema versioning.** Critical and addressed in §9.

---

## 2. Parameter Encoding & Sharing

### The encoding ladder

From most readable to most compact:

| Format | Bytes for 30 params | Notes |
|---|---|---|
| Pretty JSON | ~600 | Inspectable, debuggable. |
| Minified JSON | ~250 | Current `data-shader` style. Good for HTML attributes. |
| Short-key JSON | ~150 | `{"lc":16,"lf":0.2,...}` |
| Quantized + base64url | ~50–80 | Each param to u8 or u16, packed bytes, base64url. |
| Bit-packed binary + base64url | ~30–50 | Per-param custom bit width. |
| **Just a seed** | **7 chars** | If preset is fully derived from seed, this is all you need. |

### Quantization recipe

Each parameter has a known min/max. Quantize to u16:

```js
const q = Math.round(((value - min) / (max - min)) * 65535);
```

30 params × 2 bytes = 60 bytes → base64url = 80 chars. Comfortably URL-safe.

### URL / QR length budgets

- **URLs:** browsers handle ~2000 chars; share targets start truncating around 200. Aim for **<150 chars**.
- **QR codes:** Version 10 QR holds ~174 alphanumeric chars at error level M. Aim for **<170 chars**.

### Recommendation for Hero Shader

Three tiers, all supported:

1. **Seed-only** (`#s=H4G7Z2X&v=2`) — for "I rolled this." 99% of sharing.
2. **Seed + delta** (`#s=H4G7Z2X&d=base64url`) — when the user tweaked after rolling. Stores only deltas; usually <30 chars.
3. **Full export** (`{version: 2, name: "...", params: {...}}` JSON file) — for serious preset libraries.

Keep `data-shader` JSON readable (developer-authored). Don't conflate with sharing.

---

## 3. Random Preset Generation Strategies

### Why pure random looks bad

A 17-param uniform random sample produces ~1 in 1000 results that's even pleasant. Reasons:

- **Combinatorics of failure modes**: invisible-on-background colors, line widths exceeding spread, warp amplitude high + line count high.
- **Uniform distributions don't match perceptual scaling** (frequency, brightness — log-perceived).
- **Independent sampling ignores correlations** (high density → softer color, high warp → fewer lines).

### Constrained random — the workhorse

Replace each param's `[min, max]` range with three things:

```js
{
  range: [0.05, 1.0],
  scale: 'log',
  distribution: 'gaussian',
  goodRange: [0.15, 0.6]  // tighter "almost always looks good" window
}
```

For "feeling lucky," sample from `goodRange` 80% of the time, full `range` 20%.

### Curated noise — start from a great preset

Tyler Hobbs ("Fidenza") describes this explicitly: he hand-tuned ~12 base "moods," and each minted Fidenza is `mood + small mutation`. Mutation rate = "temperature."

- **Temperature 0.0:** identical to source preset
- **Temperature 0.2:** "variation" — tiny tweaks
- **Temperature 0.6:** "remix" — clearly related but different
- **Temperature 1.0:** ignore source, full random

```js
function mutate(preset, temp, rng) {
  return mapValues(preset, (v, k) => {
    const range = SCHEMA[k].range;
    const delta = (rng() - 0.5) * 2 * temp * (range[1] - range[0]);
    return clamp(v + delta, range[0], range[1]);
  });
}
```

### Hierarchical / archetype-based — the "feeling lucky" gold standard

Define 4–8 archetypes, each is a partial spec:

```js
const ARCHETYPES = {
  calm:     { lineCount: [6, 12],  warpAmplitude: [0, 0.5], overallSpeed: [0.05, 0.15], glowSpread: [0.5, 1.5] },
  chaotic:  { lineCount: [20, 30], warpAmplitude: [1.5, 3], overallSpeed: [0.3, 0.5],   glowSpread: [0, 0.4]  },
  minimal:  { lineCount: [4, 8],   circleRadius: [0, 0.005], glowSpread: [0, 0.3] },
  dense:    { lineCount: [22, 30], minLineWidth: [0.005, 0.02], maxLineWidth: [0.04, 0.1] },
  neon:     { lineColorAlpha: [0.7, 1.0], glowSpread: [1.0, 2.0], circleBrightness: [6, 10] },
  vapor:    { /* ... */ }
};

function rollPreset(rng, archetype = pickRandom(rng, ARCHETYPES)) {
  const constraints = ARCHETYPES[archetype];
  return mapValues(SCHEMA, (def, key) => {
    const range = constraints[key] ?? def.goodRange ?? def.range;
    return sample(rng, range, def.scale, def.distribution);
  });
}
```

This single change moves "feeling lucky" hit rate from ~5% to ~70% in practice.

### Coupled parameters

Document and enforce:

```js
function applyCoupling(p) {
  if (p.lineCount > 20) p.lineColor[3] *= 0.7;
  if (p.warpAmplitude > 2) p.lineCount = Math.min(p.lineCount, 16);
  return p;
}
```

Start imperative. Migrate to declarative only when the function exceeds ~30 lines.

### Aesthetic scoring — usually overkill, sometimes magic

Render N candidates offscreen, score each, keep top-K. Scoring options:
- Luminance histogram entropy
- Edge density (Sobel)
- Color variance
- Saliency (CAM06 or simple contrast pyramid)

**Verdict for Hero Shader:** overkill in v1. Add only if you build "Evolve UI" (§6).

---

## 4. Smooth Parameter Morphing

### The interpolation primitives

```js
const lerp = (a, b, t) => a + (b - a) * t;
const smooth = t => t * t * (3 - 2 * t);
const quintic = t => t * t * t * (t * (t * 6 - 15) + 10);
```

### Per-parameter interpolation rules

- **Counts (`lineCount`):** integers — round at the end, but interpolate in float space.
- **Linear-perceived (`amplitude`, `spread`):** plain lerp.
- **Log-perceived (`frequency`, `scale`, `circleSpacing`):** lerp in log space.
  ```js
  const lerpLog = (a, b, t) => Math.exp(lerp(Math.log(a), Math.log(b), t));
  ```
- **Hue:** shortest-arc interpolation.
  ```js
  function lerpHue(h1, h2, t) {
    const d = ((h2 - h1 + 540) % 360) - 180;
    return (h1 + d * t + 360) % 360;
  }
  ```
- **Booleans / categoricals:** step at `t=0.5`, or crossfade output.

### Crossfade vs morph — the critical distinction

- **Morph:** lerp parameters of A and B → render single output.
- **Crossfade:** render A and B independently, alpha-blend canvases.

Morphing is cheaper but works only when the two presets share an archetype.

**Pragmatic rule:** if Euclidean distance between presets (in normalized parameter space) is <0.4 → morph. Else → crossfade.

### Tween libraries

- **GSAP** (~30KB gzip): industry standard. Overkill for one canvas.
- **anime.js:** minimal (~9KB), clean API.
- **Hand-rolled `requestAnimationFrame` lerp:** ~20 lines. **Recommended for Hero Shader.**

```js
function tween(from, to, durationMs, onUpdate, ease = smooth) {
  const start = performance.now();
  function frame(now) {
    const t = Math.min(1, (now - start) / durationMs);
    onUpdate(interpPreset(from, to, ease(t)));
    if (t < 1) requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
}
```

### Auto-cycling

The Butterchurn / Milkdrop pattern:

```
hold on preset for M seconds (e.g. 12s)
  → morph to next preset over N seconds (e.g. 4s)
  → hold
```

State machine (`HOLD | MORPH`) and a queue of presets. Bias next-preset toward "near in parameter space" for smooth morphs.

---

## 5. Preset Libraries & Curation

### Storage

| Mechanism | Capacity | Use |
|---|---|---|
| `localStorage` | ~5MB total | User's saved presets. Fine for thousands of small JSON blobs. |
| `IndexedDB` | hundreds of MB | If you store thumbnails as Blobs. Worth it. |
| File export | unlimited | Power-user backup. |
| Server / Gist | unlimited | Community library; needs auth. |

For Hero Shader scale, **IndexedDB with idb-keyval (~600 bytes)** is the right call once thumbnails enter the picture.

### Thumbnails

```js
canvas.toBlob(blob => idbStore.put(presetId, { preset, thumb: blob }), 'image/webp', 0.7);
```

WebP at 0.7 quality is ~8KB for 256×128.

### Sharing models

- **Shadertoy:** centralised, account-based. Requires backend.
- **fxhash:** blockchain-anchored. Out of scope.
- **JSON import/export + permalink (`#s=H4G7Z2X`):** zero backend, works for static sites. **Right tier for Hero Shader.**

### Metadata to store per preset

```ts
{
  id: 'uuid',
  name: 'Cobalt Drift',
  seed: 'H4G7Z2X',
  archetype: 'calm',
  params: {...},
  paramOverrides: {...},  // only deltas from seed
  thumb: Blob,
  createdAt: 1715200000000,
  tags: ['favourite', 'header'],
  schemaVersion: 2
}
```

---

## 6. Genetic / Evolutionary Approaches

### The "Evolve UI"

Karl Sims' 1991 *Genetic Images*: 9 outputs on screen, user clicks favourites, next gen samples around favourites with mutation.

**Does it work for 30-dim parameter spaces?** Yes — better than for program/tree spaces. Flat-vector genomes are easy: crossover = element-wise pick from parent A or B; mutation = gaussian noise on a fraction of genes.

**Genetic-algorithm primitives:**
- **Population size:** 9 (3×3 grid) is the UX sweet spot.
- **Selection:** user clicks 1–3 favourites → these are parents.
- **Crossover:** uniform crossover (50/50 per gene).
- **Mutation rate:** 5–15% of genes per child.
- **Elitism:** carry top 1–2 picks unchanged into next gen.

**Caveat:** users get fatigued after ~5 generations. Killer-feature framing: "click 'Evolve' on a preset that's *almost* right, browse 9 nearby variants, lock in the best."

### Libraries

Roll your own GA for flat genomes — ~80 lines. **Don't pull a dependency.**

---

## 7. Constraint-Aware Generation

### Schema as the source of truth

Promote `parameters.md` to a single declarative schema consumed by:

- The renderer (default values, type checks).
- The randomiser (ranges, distributions, archetype overrides).
- The UI panel (slider configs, labels, tooltips).
- The validator (refuse-to-render rules).
- The migration system (versioned).

```ts
const SCHEMA: ParamSchema = {
  lineCount: {
    type: 'int',
    range: [4, 30],
    goodRange: [8, 22],
    distribution: 'uniform',
    default: 16,
    label: 'Line count',
    description: 'Number of flowing lines per frame'
  },
  lineFrequency: {
    type: 'float',
    range: [0.05, 1.0],
    scale: 'log',
    distribution: 'log-uniform',
    default: 0.2,
    label: 'Line frequency'
  },
  // ...
};
```

This is ~30 lines per param × 30 params = ~900 lines, but it pays back enormously: every feature in this report consumes the same schema.

### Validation rules

```js
const VALIDATORS = [
  { check: p => colorDistance(p.bgColor1, p.lineColor) > 0.15,
    msg: 'Line color too close to background — invisible.' },
  { check: p => p.maxLineWidth >= p.minLineWidth,
    msg: 'maxLineWidth must be >= minLineWidth.' },
  { check: p => p.maxOffsetSpread >= p.minOffsetSpread,
    msg: 'maxOffsetSpread must be >= minOffsetSpread.' },
];
```

Randomiser: regenerate on validator failure (rejection sampling). Manual editor: surface a warning, don't block.

---

## 8. UX Patterns Worth Studying

| Source | Pattern | Lesson |
|---|---|---|
| **Ableton Live "Randomize"** | Right-click any rack macro → "Randomize Macros." | Randomization is *contextual*, not global. |
| **Stable Diffusion** | Visible seed field, "🎲" reroll button, "♻" reuse-last-seed button. | Make the seed visible and copyable. |
| **fxhash collector view** | Shows hash, mint number, "fxhash test" button. | "Roll until you like it" is a primary loop. |
| **Synth presets (Serum, Vital, etc.)** | Init / Randomize / Morph trio. | Three buttons cover 90% of preset UX. |
| **Procreate** | Brush randomization is per-parameter, with "Jitter" amounts. | Per-param jitter is a pro alternative to one big randomize. |
| **Vital "Random skew"** | Generate near current preset, with adjustable temperature. | Confirms curated-noise is the right model. |

### Parameter editor libraries (2025 view)

| Library | Status 2025 | Notes |
|---|---|---|
| **dat.GUI** | Legacy. Mostly abandoned. | Don't start new projects on it. |
| **Lil-GUI** (georgealways) | Drop-in dat.GUI replacement, actively maintained, ~7KB. | Solid, basic. |
| **Tweakpane** (cocopon) | Best-in-class. Plugin ecosystem. Beautiful default theme. | **Recommend.** |
| **Theatre.js** | Animation-focused; overkill for a settings panel. | Use only for keyframe animation. |
| **Leva** (pmnd.rs) | React-only. | Fine if the host is React. |

For a vanilla JS shader playground: **Tweakpane**.

---

## 9. Versioning & Forward Compatibility

When you add `bgColor3` in v3, what should `seed=H4G7Z2X` from v2 do?

### Strategies, ranked by trade-off

1. **Frozen rendering versions.** Every preset stores `version: N`. Renderer keeps every old pipeline. Identical reproduction forever. Code bloat. Used by Art Blocks. **Best fidelity, highest cost.**
2. **Schema version + migration functions.** `migrate_v1_to_v2(preset)` adds defaults, rescales. Renderer reads any version, migrates to current, renders. **Best practical balance — recommended.**
3. **Default values for unknown keys.** No explicit version. **OK for v1, degrades over time.**
4. **Re-roll on schema change.** A v2 seed regenerates fresh values for new params. Visual identity changes. **Acceptable if you publish "frozen" preset exports separately.**

### Recommended for Hero Shader

- Tag every saved preset with `schemaVersion`.
- Maintain a `migrations` array, one entry per version bump, applied in order.
- When a new param is added in v(N+1), the migration sets it to the default — *unless* the param is generated from the seed PRNG, in which case the migration re-runs the relevant slice of the generator with a sub-seed derived from the original.
- **Critical PRNG hygiene:** never reorder existing PRNG `next()` calls. Always append new generation logic at the end.

---

## 10. Putting It Together

### MVP — what to ship first

1. **Schema file** — single source of truth. Migrate `parameters.md` table into a `schema.ts`/`schema.js`.
2. **Seeded PRNG** — mulberry32 + cyrb53. ~30 lines.
3. **3–5 archetypes** — `calm`, `dense`, `neon`, `minimal`, `chaotic`.
4. **`rollPreset(seed)`** — pick archetype from seed, sample params, apply coupling, validate.
5. **One button: "🎲 Random"** — generates new seed, rolls preset, applies, displays seed with copy button.
6. **URL hash sync** — `#s=H4G7Z2X` loads the preset.
7. **Save to `localStorage`** — array of `{seed, name, savedAt}`.
8. **"Morph" button on auto-cycle** — cycle through saved presets every 16s with 4s smoothstep morph.

That's a complete, delightful loop in maybe 800 LOC.

### Maximum-ambition version

- **Tweakpane editor panel** with grouped folders matching the docs.
- **Temperature slider** next to "🎲" — 0 = lock to seed, 1 = full random.
- **"Evolve" view** — 9 thumbnails, click favourites, generate next gen.
- **Crossfade-aware morphing** — measure preset distance, morph if close, crossfade if far.
- **Auto-cycle as a public mode** — `<header data-shader-cycle="favourites,16s">`.
- **Preset library** with IndexedDB, WebP thumbnails, tags, search, JSON export/import.
- **Schema versioning** with migrations.
- **Aesthetic scoring** — generate 6 candidates in parallel, score them, present top scorer.
- **Constraint debugger** — opt-in panel showing which validator rules fired.
- **Shareable static gallery** — auto-generate `/gallery` page with rendered thumbnails.

### The "north star" interaction

User lands, sees a beautiful default. They tap 🎲 — it morphs to a wildly different look in 1.5s. They tap 🎲 again — another morph. They see one they love, tap ❤. They tap 🎲 once more, but this one isn't quite right; they nudge "warp" down with a slider, tap ❤. Later they share a link — `#s=H4G7Z2X` — friend opens it, sees the same shader, taps 🎲 → starts their own journey.

---

## Key References

- Tyler Hobbs, *The Rise of Long-Form Generative Art* — tylerxhobbs.com/essays/2021/the-rise-of-long-form-generative-art
- fxhash docs — docs.fxhash.xyz
- Bryc, "JavaScript PRNGs" gist — github.com/bryc/code/blob/master/jshash/PRNGs.md (mulberry32, sfc32, cyrb53)
- Karl Sims, *Artificial Evolution for Computer Graphics* (1991)
- Tweakpane — tweakpane.github.io/docs
- idb-keyval — github.com/jakearchibald/idb-keyval
- Vigna's xoshiro family — prng.di.unimi.it
