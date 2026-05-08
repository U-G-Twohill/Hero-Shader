# Research: Audio-Reactive WebGL Fragment Shaders in the Browser

> Generated 2026-05-08 as part of the v2 expansion brief. Reference material for the upgrade roadmap at `plans/2026-05-08-v2-roadmap.md`.

Research report for adding optional music reactivity to the Hero-Shader flowing-lines plasma effect. The current shader (`src/shader-bg.js`) exposes `u_time` and `u_resolution` uniforms only and runs from `requestAnimationFrame`; the goal is to layer in a minimum set of audio-driven uniforms (and optionally a spectrum texture) without breaking the no-input default mode.

---

## 1. Audio Capture Sources in the Browser

| Source | Practical? | Notes |
|---|---|---|
| `<audio>` element + `createMediaElementSource` | Yes | Cleanest path. Same-origin or `crossorigin="anonymous"` + CORS headers required, otherwise the analyser returns **silence (zeros)** with no error. This is the #1 trap. |
| File upload + `decodeAudioData` -> `AudioBufferSourceNode` | Yes | User picks a local file via `<input type="file">`. No CORS issue. Must rebuild the source node on every play (buffer sources are one-shot). |
| `getUserMedia({ audio: true })` (mic) | Yes | Universal support. Requires HTTPS (or `localhost`). Set `echoCancellation: false`, `noiseSuppression: false`, `autoGainControl: false` for clean spectra — defaults are tuned for voice calls and crush music. |
| `getDisplayMedia({ audio: true })` (tab/system audio) | Partial | Chrome/Edge: works on **tab share** (user picks a tab and ticks "Share tab audio"). **Entire screen audio** works on Windows only. **Window audio** not supported anywhere. Firefox: video only. Safari: no audio capture at all. |
| True system audio (loopback) | No (web) | Requires OS routing (VB-Cable, BlackHole, Loopback) or a browser extension. Not solvable from a plain web page. |
| Spotify Web Playback SDK | No | Audio is rendered in an isolated EME/DRM pipeline. Track metadata + analysis JSON IS available from the Web API (segments, beats, tatums, bars, loudness). |
| YouTube IFrame API | No | Cross-origin iframe; only via `getDisplayMedia` tab capture. |
| SoundCloud / Vimeo embeds | No | Same iframe isolation. |

**Recommended for Hero-Shader:** offer three modes — *file upload*, *mic*, and *tab capture* (Chrome-gated, with a graceful fallback message). Skip streaming services entirely.

---

## 2. Web Audio Analysis Primitives

### AnalyserNode

The default workhorse. One node, two outputs:

- `getByteFrequencyData(Uint8Array)` — magnitude spectrum, 0–255, log-scaled in dB internally (`minDecibels` / `maxDecibels` define the mapping).
- `getByteTimeDomainData(Uint8Array)` — raw waveform, 128 = silence.
- `getFloatFrequencyData(Float32Array)` — same spectrum but in dB. Useful when you want to apply your own curve.

**fftSize tradeoffs** (output bin count = fftSize/2):

| fftSize | Bins | Hz/bin @ 48 kHz | Time window | Use |
|---|---|---|---|---|
| 256 | 128 | 187.5 | 5.3 ms | Low-res, very snappy. Fine for 3-band envelope. |
| 1024 | 512 | 46.9 | 21.3 ms | **Sweet spot** for visualizers. |
| 2048 | 1024 | 23.4 | 42.7 ms | Good for spectrum-as-texture. |
| 4096 | 2048 | 11.7 | 85.3 ms | Enough resolution for chromagram; latency starts to feel noticeable. |
| 8192 | 4096 | 5.9 | 170.7 ms | Pitch detection territory; too laggy for beat sync. |

`smoothingTimeConstant` (0–1) does an internal exponential decay. 0.7–0.85 looks "musical"; 0 is twitchy; 0.95+ feels syrupy.

### Frequency band splitting

The two practical conventions:

1. **Three-band (bass/mid/treble)** — sum bin magnitudes in roughly 20–250 Hz, 250–2000 Hz, 2000–16 000 Hz. Convert Hz to bin via `bin = Hz * fftSize / sampleRate`. Divide by bin count and normalise to 0–1.
2. **Octave / log bands** — bin edges at 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192, 16 384 Hz (10 bands). Matches how the ear works. Linear bin display ("equalizer bars going up the spectrum") looks wrong because linear bins waste 80% of pixels on the top octave.

### Beat / onset / tempo

| Technique | Cost | Realtime? | Notes |
|---|---|---|---|
| Energy-based beat detection (compare instantaneous energy to local average) | Cheap | Yes | The MIT 1999 paper algorithm; ~20 lines of JS. Works well on kick-driven music, fails on legato. |
| Spectral flux onset | Moderate | Yes | Sum of positive bin-to-bin deltas. Better than energy for dense mixes. |
| Comb-filter / autocorrelation BPM | Expensive | Borderline | What `web-audio-beat-detector` does — needs ~5 s of audio. Run **once** on a decoded buffer. |
| `meyda` (npm) | Moderate | Yes | Feature extractor: RMS, ZCR, spectral centroid/rolloff/flatness, MFCC, chroma. Good drop-in. |
| `aubiojs` (Emscripten port of aubio) | Expensive | Borderline | Onset, pitch, BPM. Heavy. |
| Spotify Audio Analysis API | Free | Pre-baked | If you can identify the track, this gives you beats/bars/sections to the millisecond. |

### Lower-cost features worth grabbing

- **RMS** — `sqrt(mean(timeDomain^2))`. Cheapest loudness proxy.
- **Spectral centroid** — magnitude-weighted mean bin index. "Brightness".
- **Zero-crossing rate** — counts sign changes. Cheap noisiness/sibilance detector.
- **Spectral flatness** — geometric/arithmetic mean ratio. Distinguishes tonal (low) from noise/cymbal (high).

These four together give you a surprisingly rich feature set for ~0.1 ms/frame.

### Chromagram / pitch class

12-bin pitch class profile. Practical with `meyda` but **overkill for a background plasma shader**. Useful only for key-locked colour palettes.

---

## 3. Sending Audio Data to the GPU

### Single-float uniforms (recommended baseline)

The 90% solution. Push 4–8 floats per frame:

```js
gl.uniform1f(uBass, bass);
gl.uniform1f(uMid, mid);
gl.uniform1f(uTreble, treble);
gl.uniform1f(uRMS, rms);
gl.uniform1f(uBeat, beatPulse);    // exponentially decaying after each onset
gl.uniform1f(uCentroid, centroid); // 0..1
```

This is what 95% of modern audio-reactive shaders on Shadertoy actually use. Cheap, no texture management, no precision concerns.

### Spectrum-as-texture

When the shader wants to *sample* the spectrum (e.g. draw a frequency-coloured ring):

```js
// once
spectrumTex = gl.createTexture();
gl.bindTexture(gl.TEXTURE_2D, spectrumTex);
gl.texImage2D(gl.TEXTURE_2D, 0, gl.LUMINANCE, 256, 1, 0,
              gl.LUMINANCE, gl.UNSIGNED_BYTE, null);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);

// every frame
analyser.getByteFrequencyData(specBytes);
gl.bindTexture(gl.TEXTURE_2D, spectrumTex);
gl.texSubImage2D(gl.TEXTURE_2D, 0, 0, 0, 256, 1,
                 gl.LUMINANCE, gl.UNSIGNED_BYTE, specBytes);
```

Notes:
- **`texSubImage2D` not `texImage2D`** — re-allocating the texture each frame is the most common perf bug.
- **uint8 + LINEAR filter** is the standard. Float textures (R32F) require `OES_texture_float` / WebGL2 and are usually unnecessary.
- **256 bins** is enough; even Shadertoy's built-in audio channel is 512x2.

### History / waveform texture

For "scrolling spectrogram" or trail effects: a 2D texture where row 0 is current frame, rows 1..N are previous frames. Either shift rows on the CPU and re-upload, or ping-pong two framebuffers in the shader.

### CPU-side smoothing (this is where it looks good vs bad)

Raw `getByteFrequencyData` already smooths via `smoothingTimeConstant`, but for visuals you want **asymmetric attack/release** (peak meter style):

```js
const ATTACK = 0.4;   // how fast to rise
const RELEASE = 0.05; // how slowly to fall

function follow(prev, target) {
  const k = target > prev ? ATTACK : RELEASE;
  return prev + (target - prev) * k;
}
```

Bass typically wants `ATTACK 0.3, RELEASE 0.04` (let it sustain). Treble wants `ATTACK 0.6, RELEASE 0.2` (snappy in and out). **This single trick is the difference between "twitchy spectrum analyser" and "musical".**

Also useful: **noise floor subtraction** (`max(0, value - 0.05)` then renormalise) and **peak-hold** (track the last N seconds' max per band; divide current by it for auto-gain).

---

## 4. Mapping Audio Features to Visual Parameters

Conventions from established visualizers (Butterchurn/MilkDrop, projectM, AVS, Magic Music Visuals):

| Audio feature | Visual parameter |
|---|---|
| Bass (60–250 Hz) envelope | Scale pulse, warp amplitude, zoom, line thickness |
| Mid (250–2000 Hz) envelope | Hue rotation, secondary motion, position offsets |
| Treble (2 kHz+) envelope | Grain, noise overlay, sparkle/glitter, edge brightness |
| Sub bass (< 60 Hz) | Slow large-scale warp, camera dolly |
| RMS (overall) | Master brightness, saturation, vignette |
| Beat pulse (decaying) | Strobe flash, scale snap, palette index advance |
| Spectral centroid | Colour temperature (low = warm, high = cool), particle size |
| Spectral flatness | Switch between line/particle modes (tonal vs noisy) |

### Drum-kit-aware mappings

- **Kick (50–100 Hz transient)** → scale snap, radial pulse from centre
- **Snare (200 Hz body + 5 kHz crack)** → flash, palette flip, screen shake
- **Hi-hat / cymbal (8 kHz+ noisy)** → grain texture, edge sparkle
- **Sustained pads (low spectral flux)** → slow colour drift, no transient response

This is what makes Butterchurn presets feel choreographed — bass band drives `zoom`, treble drives `wave_a`, beat drives `wave_x` jitter.

### Avoiding the twitchy look

Five techniques, all standard:
1. **Asymmetric attack/release** (above) — slow release on bass.
2. **Hysteresis** on threshold-triggered effects: trigger at 0.7, reset at 0.4.
3. **Beat-locked phase** — instead of `phase += rms * dt`, do `phase += baseSpeed * dt; if (beat) phase += 0.25`. Animation never stops, just gets nudged.
4. **Minimum smoothing of 60 ms** on anything that drives geometry.
5. **Drive *change rate*, not value** — let audio modulate `dHue/dt` rather than `hue` directly.

### Long-window features (drop / build detection)

Track RMS over a 2–5 second sliding window vs a 30 second window. When short/long ratio jumps above ~1.4 you've hit a drop; below ~0.6 you're in a breakdown. Use this for **scene state changes** — switch palette, change shader mode.

### The scope/oscilloscope primitive

The classic "wiggling line" sampled from `getByteTimeDomainData`. Implement as a 1D texture sampled in the fragment shader. Cheap, iconic, works at any audio energy level.

---

## 5. Open-Source Visualizers Worth Studying

### Butterchurn (https://butterchurnviz.com)

The gold standard. WebGL port of Geiss's MilkDrop 2 (Winamp). Architecture:

A Butterchurn preset is a JSON object containing ~80 named per-frame variables (`zoom`, `rot`, `decay`, `wave_r/g/b/a`, `wave_x/y`, `mv_x/y`, ...) plus optional GLSL strings for warp and composite shaders, plus per-frame and per-pixel equations originally written in MilkDrop's mini-language (transpiled to JS at preset-load time). Audio bands `bass`, `mid`, `treb` and their attenuated counterparts `bass_att`, `mid_att`, `treb_att` are exposed as built-in variables — this attack/release pair *is* the secret sauce.

The renderer has two passes: a **warp shader** that samples the previous frame with per-pixel UV distortion (this creates the trailing/feedback look), then a **composite shader** for final tonemap/colour. On top of those, presets can declare up to 4 **custom waves** (parametric oscilloscope curves) and 4 **custom shapes** (instanced quads).

Importing presets directly: **yes** — `butterchurn` (npm) and `butterchurn-presets` ship with thousands of community presets. Bundle size is significant (~2 MB minified). For a hero-shader use case, cherry-pick a handful.

### projectM

C++ MilkDrop port, compiled to WASM via Emscripten (`projectM-emscripten`). Larger and slower-loading than Butterchurn. Compatible with the same `.milk` preset format.

### Winamp AVS

`.avs` preset format is binary and stack-based. Modern web ports: **Webamp** (Jordan Eldredge) embeds an AVS-compatible visualizer renderer.

### Three.js / p5.js

- `three.js/examples/webaudio_visualizer_audio.html` — minimal AnalyserNode → vertex shader displacement.
- `p5.sound` — `FFT` and `Amplitude` classes wrap AnalyserNode.
- `Tone.js` — synthesis/scheduling library. `Tone.Analyser` available; real value is *generating* music when you want a clock-locked source.

For Hero-Shader: study Butterchurn's **`bass_att` / `mid_att` / `treb_att` envelope follower implementation** (it's ~20 lines), copy the *idea*, don't take the dependency.

---

## 6. Performance Considerations

### FFT cost

AnalyserNode runs the FFT on the audio thread, so the cost shows up as *sample rate × overhead*, not per-frame. Calling `getByteFrequencyData` is just a memcpy of the latest analysis frame. Real budget: **< 0.1 ms per frame** at fftSize 2048. Ignore it.

If you do your own analysis (chroma, MFCC, beat tracking) in `requestAnimationFrame`, push it to an `AudioWorklet` or plain `Worker` if it gets above ~1 ms.

### GPU upload cost

`gl.uniform1f` is free. `gl.texSubImage2D` on a 256×1 LUMINANCE texture is ~10 µs. Even a 2048×128 history texture is sub-millisecond.

### Latency budget

Web Audio's analysis lag: roughly `fftSize / sampleRate` (the FFT window length) + ~3–10 ms of buffer latency. Expect 25–50 ms behind real audio. For a background shader, 30 ms of lag is invisible.

### When *not* to recompute every frame

Cap analysis at 60 Hz even if rAF runs faster. Beat detection in particular benefits from a fixed timestep (every 10–20 ms) regardless of frame rate.

---

## 7. Reactivity Modes / Personalities

Five distinct flavours, all implementable with the same underlying analyser:

| Mode | What's different | Feel | Good for |
|---|---|---|---|
| **Direct** | Uniforms = current band envelopes, low smoothing | Twitchy, energetic | EDM, music-video content |
| **Mood** | Uniforms = RMS-over-2–5 s, centroid-over-2–5 s | Slow drift, ambient | Hero backgrounds, marketing sites |
| **Beat-quantised** | Uniforms only update on detected onsets (then ease) | Clean, choreographed | Hip hop, drums-driven music |
| **Drop-aware** | Scene state machine on long-window energy changes | Cinematic | Build/drop tracks |
| **Hybrid** | Different params on different timescales | Most musical | Default if you build it once |

For Hero-Shader, **Mood mode is the right default** for a hero/landing background. Direct mode is the on-demand "show off" toggle.

A practical hybrid recipe:
- Hue: 5 s spectral centroid (slow)
- Saturation: 1 s RMS (medium)
- Warp amplitude: bass envelope (fast, asymmetric)
- Line speed: fixed + small beat-pulse advance
- Vignette: long-window RMS (very slow)

---

## 8. Mic-Specific Concerns

1. **Disable voice processing.** Always pass `{ audio: { echoCancellation: false, noiseSuppression: false, autoGainControl: false } }`.
2. **Manual auto-gain.** Track a 5-second running max per band. Divide current by max. Clamp to [0, 1].
3. **Silence gate.** Below an RMS threshold (~0.01), force all envelopes to zero. Hysteresis: gate on at 0.015, off at 0.005.
4. **Echo / room boom.** Bass from a phone mic in a small room is extreme. High-pass at 80 Hz, or remap bass band to 100–250 Hz.
5. **Permission UX.** Show a button — never call `getUserMedia` on page load. The button doubles as the user gesture that creates AudioContext.

---

## 9. What Does NOT Need a Beat Detector

Strong opinion: **3-band envelope follower + RMS gets you 80% of the visual impact for 5% of the engineering cost.**

Minimum-viable feature set:

```js
const bass    = avg(spec, bassBins);    // 20–250 Hz
const mid     = avg(spec, midBins);     // 250–2000 Hz
const treble  = avg(spec, trebleBins);  // 2k–16k Hz
const rms     = Math.sqrt(avg(timeDomain.map(v => v*v)));
// Each passed through asymmetric attack/release smoother
// Plus an optional onset flag from spectral flux
```

Six floats. Six uniforms. Five envelope followers. Maybe 60 lines of code total.

What you gain by going further:
- **BPM lock**: predict the next beat for transitions. Significant code, subtle visual difference.
- **Onset detection**: useful — adds a "snare flash" primitive. Spectral flux is cheap; do this.
- **Drop awareness**: useful for whole-scene transitions, but only if the shader has discrete states.
- **Key / chroma**: nearly invisible to viewers unless you really sell it. Skip.

**Recommended scope for Hero-Shader v2:**

1. Six uniforms: `u_bass`, `u_mid`, `u_treble`, `u_rms`, `u_beat` (decaying pulse), `u_centroid`.
2. Optional 256-bin spectrum texture `u_spectrum`.
3. Three reactivity modes in the UI: Off / Mood / Direct.
4. Three sources in the UI: File / Mic / Tab capture (Chrome).
5. Mood mode is default-on; everything is off by default if no user gesture has happened.

This is a 1-week feature, not a 1-month feature.

---

## Quick API Reference

```js
// Bootstrap (must be in a user-gesture handler)
const ctx = new (window.AudioContext || window.webkitAudioContext)();
const analyser = ctx.createAnalyser();
analyser.fftSize = 1024;
analyser.smoothingTimeConstant = 0.8;
analyser.minDecibels = -90;
analyser.maxDecibels = -10;

// Source A: <audio> element
const audioEl = document.querySelector('audio');
audioEl.crossOrigin = 'anonymous';
const src = ctx.createMediaElementSource(audioEl);
src.connect(analyser);
analyser.connect(ctx.destination);

// Source B: file
const buf = await ctx.decodeAudioData(await file.arrayBuffer());
const node = ctx.createBufferSource();
node.buffer = buf;
node.connect(analyser);
analyser.connect(ctx.destination);
node.start();

// Source C: mic
const stream = await navigator.mediaDevices.getUserMedia({
  audio: { echoCancellation: false, noiseSuppression: false, autoGainControl: false }
});
ctx.createMediaStreamSource(stream).connect(analyser);
// Do NOT connect analyser to destination for mic (would feed back).

// Source D: tab audio (Chrome/Edge)
const stream = await navigator.mediaDevices.getDisplayMedia({ video: true, audio: true });
const audioTrack = stream.getAudioTracks()[0];
ctx.createMediaStreamSource(new MediaStream([audioTrack])).connect(analyser);

// Per-frame
const spec = new Uint8Array(analyser.frequencyBinCount);
analyser.getByteFrequencyData(spec);
```

---

## Browser Compatibility Cheat Sheet

| Feature | Chrome/Edge | Firefox | Safari |
|---|---|---|---|
| AnalyserNode + AudioContext | Yes | Yes | Yes |
| `<audio>` + MediaElementSource (cross-origin) | Yes (CORS) | Yes (CORS) | Yes (CORS) |
| `getUserMedia({audio})` | Yes | Yes | Yes (HTTPS only) |
| `getDisplayMedia({audio})` — tab | Yes | No | No |
| `getDisplayMedia({audio})` — full screen | Windows only | No | No |
| AudioWorklet | Yes | Yes | Yes |
| WebGL2 R8 textures for spectrum | Yes | Yes | Yes |

The only platform with a wall is **Safari for tab capture** — provide file/mic as fallback.

---

**Headline recommendations:**

- Ship six uniforms (`u_bass`, `u_mid`, `u_treble`, `u_rms`, `u_beat`, `u_centroid`) before anything else; that's the 80/20.
- Source order of priority: file upload, mic, tab capture (Chrome only). Skip Spotify/YouTube.
- Asymmetric attack/release per band is the single most important DSP detail.
- Default mode for a hero background should be Mood (long-window envelopes), not Direct.
- Butterchurn is the reference implementation; copy the `bass_att/mid_att/treb_att` envelope idea, don't take the 2 MB dependency.
- Beat detection is optional — onset detection (spectral flux, ~30 lines) is enough for "snare flash".
