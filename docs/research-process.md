# Research Process Notes

**Date:** 2026-05-08
**Researcher:** Claude (Opus 4.7) on behalf of Uriah Twohill
**Goal:** Produce a research-grounded system for choosing per-page hero shader palettes for ICUMD, that's also reusable as a method for future projects.
**Constraints:** Solo trader, limited time per session, needs to feel principled rather than guesswork, can't rely solely on training-data assumptions.

---

## Why this doc exists

`palette-system.md` is the *output* — the system + the ICUMD-specific recommendations. This doc is the *process* — what was searched, what was read, how findings were synthesised, and what I'd do differently next time. Useful when revisiting palette decisions in 6 months and trying to remember why a particular call was made, or when applying the same method to a new project.

---

## Search queries used

Three targeted Web Searches via Claude's web tool (May 2026):

1. **"color psychology web design conversion agency 2026 evidence based"** — looking for current consensus on what's actually backed by evidence vs. what's pop-psychology repeating itself.
2. **"per-page color palette system design hierarchy primary accent multi-page website"** — looking for established frameworks that govern multi-page palette structure.
3. **"page intent hue variation HSL design system warm cool calls to action"** — looking for tactical guidance on HSL-based palette systems and the warm/cool axis.

Three searches was enough to triangulate. A fourth search on "WCAG contrast ratios shader background" would have strengthened the accessibility section but I deferred it as out of scope for v1.

---

## Sources used and what each contributed

In rough order of usefulness:

### Primary sources

- **[Damos — Color Psychology in Marketing & Web Design: 2026 Guide](https://www.damos.co/our-blog/digital-marketing/color-psychology-in-digital-marketing-branding-and-web-design-the-ultimate-2026-guide)** — Most useful single source. Made the *contrast > colour* point clearly with citation to the famous HubSpot red-button A/B test, including the deconstruction that the test wasn't proving "red wins" but "high-contrast wins". Also the orange CTA stat (2.4% lift over green, 3.1% over blue) and the 7:1 vs 4.5:1 contrast → 23% readability / 15% conversion difference.

- **[Learn UI Design — The HSB Color System: A Practitioner's Primer](https://www.learnui.design/blog/the-hsb-color-system-practicioners-primer.html)** — Best source for the saturation tier framework (80–100 = accents, 40–70 = brand, 0–30 = neutrals). Practical, designer-written, no fluff.

- **[Elegant Themes — 5 Color Palettes for Balanced Web Design 2026](https://www.elegantthemes.com/blog/design/color-palettes-for-balanced-web-design)** — Source for the 60-30-10 rule articulation. Plain English explanation of the proportional split.

### Secondary sources

- **[UX Collective — Defining Colors in your Design System](https://uxdesign.cc/defining-colors-in-your-design-system-828148e6210a)** — Reinforced the "lock S+L, vary H" pattern for multi-page systems. Good theoretical framing.

- **[concrete CMS — Practical Color Theory That Scales](https://www.concretecms.com/about/blog/web-design/practical-color-theory-that-scales-choosing-colors-for-the-web)** — Useful for the warm/cool axis distinctions. Some material overlapped with other sources.

- **[USWDS — Using color](https://designsystem.digital.gov/utilities/color/)** — Government design system, excellent on accessibility framing (WCAG AA/AAA) and on the discipline of having a small, considered palette. Less useful for the "feel" / psychology side but rock-solid on rigour.

- **[Atmos — Color Theory in UI Design](https://atmos.style/blog/color-theory-ui-design)** — Decent overview, didn't add much new beyond the others.

- **[No Panic Design — Web Design Trends 2026](https://www.nopanicdesign.com/blog/web-design-trends-2026-colors-fonts/)** — Source for the "Monochrome Pop" trend (grayscale + one accent = high conversion focus). I noted it as a possible future direction but didn't apply it to ICUMD's v1.

### Sources I noticed but didn't use

A few of the search results looked more SEO-bait than substance and I skipped them after a glance — they restated common truisms ("blue means trust, red means urgency") without supporting evidence. The good sources distinguish between the cultural conventions and what's actually measured; the weaker sources don't.

---

## Synthesis approach

Three passes:

**Pass 1 — Extract claims.** Read each source, note any concrete claim (data point, framework, rule). Discard claims I'd seen contradicted in other sources. Keep claims that triangulated across multiple authors.

**Pass 2 — Identify the actual disagreements.** A few topics had genuine disagreement:
- "Does colour psychology work?" — Some sources said yes universally; better sources said it's contextual / cultural / weak as a universal rule.
- "Should brand colour be cool or warm for B2B?" — Most sources said cool, but the specifics varied.
- "How many accent colours per page?" — Anything from 1 to 4 in different sources.

I sided with the more rigorous sources (the ones that distinguished between "cultural convention" and "evidence") and noted disagreements in the output doc rather than papering over them.

**Pass 3 — Build the framework.** Three principles emerged that survived scrutiny:
1. Contrast > colour
2. 60-30-10 proportional rule
3. HSL-based variation (lock S+L, vary H)

Plus the warm/cool axis as a useful (non-universal) convention.

I then mapped each ICUMD page to a position on the warm/cool axis based on its *job* (orient, convert, contemplate, showcase, etc.) and computed the resulting H/S/L. RGB values came from HSL→RGB conversion.

---

## Process notes for future palette work

Things that worked, things to do differently:

### What worked

- **Doing the research before any UI work.** Going to the tuner cold and tweaking until something "looked good" would have eaten hours and produced something inconsistent. The framework cut the decision tree dramatically — once you've decided "this page is cool / contemplative / saturated 60%", you've already narrowed to maybe a 30° hue range.
- **Triangulating across sources.** Single-source palette guides tend to oversell. Cross-referencing exposed which claims actually held up.
- **Naming the disagreements honestly in the output.** The palette doc says "the warm/cool axis is a useful convention, not a universal law" rather than pretending the convention is objective. Future readers (or future me) will trust the doc more for it.

### What I'd do differently

- **Verify HSL→RGB conversions programmatically.** I did the conversions by hand and made small arithmetic errors that ended up in the v1 of the palette doc table. Caught when implementing — the corrected values are now in this same commit. For future palette work, do the conversion in JS in the playground and copy from there.
- **Run a fourth search on accessibility.** Specifically, contrast ratios when overlaying body text on a coloured shader background. The shader is decorative so itself is exempt from WCAG, but body text on top of it isn't. That's a real launch-prep concern not addressed in the palette doc.
- **Look at one or two real competitor agency sites for comparison.** Pure first-principles design without reality-checking against the competitive set risks producing something theoretically-sound but visually out-of-step with the market. Should be part of any future palette pass — pick 3 NZ web agencies, screenshot their colour usage, compare.
- **Validate the system on a fresh project before declaring it generalised.** The framework is supposed to work for any project, but I only tested it on ICUMD's eight pages. The Track A queue has Simmons / InfoFocus / Permissible coming up — those will be the actual test of whether the system holds up.

---

## Reproducing this for another project

If a new project needs a per-page palette:

1. **Skim the sources above** to internalise the three principles. Reading time ~30 minutes for the primary three.
2. **List every page in the project** with its single-word intent (orient, convert, contemplate, etc.).
3. **Pick a brand anchor hue + saturation + lightness.** This is page 1's value; don't deviate from it on the brand-anchor page.
4. **Walk each page through the decision flow** in `palette-system.md` Part 1 §"A practical decision flow". Land on H/S/L per page.
5. **Convert HSL → RGB float in the playground** (not by hand). Paste into a `lineColor` array.
6. **Open the playground**, load each page's HSL into the colour pickers, dial in the alpha and the density/motion settings, copy minimal JSON.
7. **Paste into each page's `data-shader` attribute.**
8. **Take screenshots, compare side-by-side.** If any two pages feel "the same", increase hue separation. If any page feels "off-brand", reduce hue distance from the anchor.
9. **Iterate**, commit a v1, move on.

Total time for a new project of ~8 pages: probably 90 minutes including the screenshot comparison pass.

---

## Open research questions

Things I'd want answered if doing this again rigorously:

1. **What's the actual measured impact of warm vs cool shader colours on Contact-page conversion?** All the data I found is on button colours, not background animations. The "Contact = warm coral" call is theory transferred from CTAs.
2. **Is there a perceptual-saturation correction needed?** Pure HSL doesn't account for human perception of saturation; some hues at 100% saturation feel less saturated than others. OKLCH or HCT colour spaces correct for this. Whether the difference matters for a hero shader at 30–60% line opacity is unclear.
3. **Mobile viewport screens compress saturation.** A subtly-coloured hero on a low-end Android phone may flatten to near-grey. Whether to compensate (boost saturation on mobile) or accept (keep desktop palette) is an open call.
4. **Dark mode vs light mode parity.** Currently the shader assumes dark theme. A light-theme version would need entirely different background gradient endpoints.

These are all "nice to investigate" rather than blocking. The v1 system is good enough to ship.
