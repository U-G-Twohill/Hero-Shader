# Per-Page Palette System

A research-grounded framework for picking shader colours and palette per page without spending hours guessing.

This doc has two parts. **Part 1** is the system — the conceptual framework that lets you pick a sensible palette for any page in any project, not just ICUMD. **Part 2** is the concrete recommendation for ICUMD's eight pages — a starting point to load into the tuner.

---

## Part 1 — The system

### Three principles from the research

**1. Contrast > colour.** Most colour-psychology claims you'll read online are weakly supported pop-psychology. The widely-cited "red CTA beats green by 21%" HubSpot test wasn't proving red is universally better — it was proving that *in that page's context*, red created higher contrast than green and drew more attention. The principle that actually matters: **whatever colour you pick, it has to stand out from its neighbours**. A blue CTA on a blue background disappears. ([source](https://www.damos.co/our-blog/digital-marketing/color-psychology-in-digital-marketing-branding-and-web-design-the-ultimate-2026-guide))

**2. The 60-30-10 rule.** A balanced palette is roughly 60% primary (background, structural surfaces), 30% secondary (cards, sections, supporting accents), 10% accent (CTAs, highlights, key states). If everything is brand colour, nothing is brand colour. ([source](https://www.elegantthemes.com/blog/design/color-palettes-for-balanced-web-design))

**3. HSL is the right axis to think in.** Don't reach for hex codes when designing variation. Think in three dimensions:
- **Hue** — the colour identity. Different hue = different feel.
- **Saturation** — intensity. 0% = grey, 100% = vivid.
- **Lightness** — brightness. 0% = black, 100% = white.

The strongest pattern for multi-page palettes: **lock saturation and lightness, vary hue per page**. That way every page reads as the same family but each has its own personality. Variation in S or L feels accidental; variation in H feels intentional.

The convention from current consensus on saturation tiers ([source](https://www.learnui.design/blog/the-hsb-color-system-practicioners-primer.html)):
- **80–100% saturation** — attention-grabbing accents, CTAs, "look here" elements
- **40–70% saturation** — brand colours and identity. Most tech brands live here. Distinctive but liveable.
- **0–30% saturation** — backgrounds, neutrals, secondary surfaces

### Warm vs cool, decoded

The "warm = energy, cool = calm" mapping has cultural weight in Western web design even if the universal-meaning claims are oversold. Treat it as a useful convention, not a law:

- **Warm (reds, oranges, yellows; H ~340°–60°)** — action, urgency, energy, friendliness, warmth, playfulness. Best for: CTAs, conversion pages, contact/sales, anything you want clicked.
- **Cool (cyans, blues, purples; H ~180°–280°)** — calm, trust, professionalism, technology, contemplation. Best for: information pages, technical content, brand identity, anything where credibility matters more than urgency.
- **Bridge (greens, teals; H ~120°–180°)** — growth, balance, freshness. Common compromise for B2B brands that want trust signals but warmth too.

For an agency selling web/digital services to NZ small businesses, **the brand anchor should be cool** (trust + professionalism + technical competence). **CTAs should warm shift** (orange/coral) for action contrast. **Pages between those poles** can hue-shift along the axis based on intent.

### A practical decision flow for any page

For each page, ask in order:

1. **What's the page's job?** One-word intent: convert / inform / orient / showcase / contemplate / answer / introduce / convert.
2. **Where on the warm-cool axis does that job live?** Convert → warmer. Contemplate → cooler. Orient → middle (brand colour).
3. **What saturation tier?** Hub/landing pages should sit at brand saturation (40–70%). Inner pages can soften (30–60%). Action pages punch up (60–80%).
4. **Lock lightness across pages.** Don't vary lightness page-to-page in the brand colour — it makes the brand feel inconsistent. Reserve lightness changes for component states (hover, active, disabled).
5. **One accent only per page** beyond the brand colour. Two accents = noise.

This gives you a `H, S, L` triple per page. Plug it into the shader's `lineColor` (and optionally background gradient endpoints) via the tuner, copy the JSON, paste into `data-shader`. Done.

### What this system *doesn't* solve

Worth being honest about the limits:

- **A/B testing beats theory** for high-stakes pages (Contact, conversion landing pages). If you have a way to measure click-through, do it.
- **Accessibility (contrast ratios)** is non-negotiable and not the same as "looks good". Verify body-text-on-background hits at least 4.5:1 (WCAG AA). The shader is decorative so it's exempt, but text overlaying it isn't. ([source](https://designsystem.digital.gov/utilities/color/))
- **Cultural variation** — the warm/cool conventions hold in Western contexts but vary elsewhere. For a NZ-only audience that's fine.
- **Brand drift** — if you give every page its own hue, the brand can fragment. Discipline: keep saturation and lightness locked, only vary hue, and stay within ~30°–60° of the brand colour for most pages.

---

## Part 2 — ICUMD specific recommendations

ICUMD's brand anchor is blue (HSL roughly `210°, 100%, 50%` — equivalent to `#007AFF` or RGB `[0.0, 0.48, 1.0]`). The shader's background gradient is dark navy → slightly warmer dark navy and stays consistent across all pages — that's the visual continuity. Only the **line colour** shifts page-to-page, plus subtle adjustments to speed/density per page intent.

### Per-page palette

For each page, three values: a **hue** (degrees), a **saturation** (%), and a **lightness** (%). I've also given the resulting RGB as floats for direct paste into a `lineColor` array, plus a one-line rationale.

| Page | Intent | H° | S% | L% | RGB float | Mood |
|---|---|---|---|---|---|---|
| **Home** | Orient → brand | 210 | 100 | 50 | `[0.00, 0.48, 1.00]` | Anchor — pure brand identity (matches existing #007AFF) |
| **About** | Contemplate | 200 | 60 | 55 | `[0.28, 0.64, 0.82]` | Slightly desaturated, slightly warmer cool — calm trust |
| **Services** | Orient → hub | 210 | 100 | 50 | `[0.00, 0.48, 1.00]` | Same as Home — parent-page identity |
| **Design** | Showcase creative | 260 | 80 | 60 | `[0.49, 0.28, 0.92]` | Violet-shift — creative/imaginative without leaving the cool half |
| **Solutions** | Show technical | 190 | 100 | 50 | `[0.00, 0.83, 1.00]` | Cyan-electric — tech, automation, energy |
| **Portfolio** | Showcase work | 40 | 90 | 55 | `[0.96, 0.69, 0.15]` | Warm gold — premium, validating, "look at this" |
| **FAQ** | Answer / inform | 210 | 30 | 45 | `[0.32, 0.45, 0.59]` | Desaturated brand — quiet, secondary, low-energy |
| **Contact** | Convert / action | 15 | 90 | 60 | `[0.96, 0.42, 0.24]` | Warm coral — action, warmth, "click here" |

### Per-page rationale (longer form)

**Home** — Brand colour at full saturation. The visitor's first impression *is* the brand. Don't dilute. Existing config is already correct; no change.

**About** — Calmer than Home. Saturation drops to 60% to feel reflective. Hue shifts very slightly cooler (200° vs 210°) to feel introspective rather than declarative. Lightness up slightly to feel airy. The page is about who you are, not what you sell — should feel like a slow conversation, not a pitch.

**Services** — Same as Home. This is the parent of Design and Solutions; it shouldn't have its own personality, it should feel like the trunk that branches into the two service lines. Visitors learn the visual identity here, then sub-pages deviate.

**Design** — Shifts violet (260°). Reasoning: design/creative work has cultural associations with imagination, craft, playfulness — purple has historically carried those signals in Western design. Stays cool (in the blue family) so it still feels on-brand, but the hue shift is large enough (~50°) to be clearly different. Saturation high (80%) because design work should look vivid.

**Solutions** — Shifts cyan-electric (190°). Reasoning: automation/integration/technical work reads as "tech" and "energetic"; cyan signals modernity and electricity. The hue shift goes the *other way* from Design (cooler, not warmer). This visual contrast between Design's purple and Solutions' cyan reinforces the "two arms of the business" structure.

**Portfolio** — Shifts to warm gold (40°). This is the only page in the cool→warm warm-territory besides Contact. Reasoning: portfolio is about validation and showcasing — gold has cultural weight as "valuable, premium, look at what we've made". Saturation high (90%) because portfolio cards should feel rich. The big jump from blue brand to gold is intentional — portfolio is the page where prospects move from "interesting" to "convinced", which warrants its own visual moment.

**FAQ** — Saturation drops to 30%, hue stays brand. Reasoning: FAQ is a reading page. It should be quiet and not compete for attention. Desaturated brand colour signals "you're still in the same site, but this content is utility, not pitch". Lower lightness (45%) makes the lines fade further into the background.

**Contact** — Warm coral (15°). The biggest hue shift in the whole system. Reasoning: Contact is the page where conversion happens. Warm action colours have measurable conversion advantages over cool colours when used as visual cues toward the form. Saturation high (90%) for energy. The page feels emotionally different from the rest of the site — that's the point. The visitor has decided to act, the page validates the decision visually.

### Suggested density / motion settings per page

Hue alone isn't enough — the *character* of the animation should also vary slightly. Recommended tuner settings to pair with the hues above:

| Page | overallSpeed | lineCount | warpAmplitude | glowSpread | Notes |
|---|---|---|---|---|---|
| Home | 0.20 | 16 | 1.0 | 0.5 | Default — balanced |
| About | 0.12 | 10 | 0.6 | 0.4 | Slow, sparse, low-glow — contemplative |
| Services | 0.18 | 14 | 1.0 | 0.5 | Slightly less than Home — hub feel |
| Design | 0.22 | 14 | 1.4 | 0.7 | Higher warp + glow — creative chaos |
| Solutions | 0.25 | 18 | 1.3 | 0.6 | Fastest, densest — energetic tech |
| Portfolio | 0.18 | 12 | 0.8 | 0.5 | Steady, clean — let the work speak |
| FAQ | 0.10 | 8 | 0.4 | 0.3 | Slowest, sparsest, quiet |
| Contact | 0.20 | 12 | 1.0 | 0.6 | Energetic but not chaotic — invites action |

These are starting points. Open `playground.html`, click the page's preset, then tweak from there.

---

## How to use this system going forward

1. **For ICUMD's existing pages** — load each preset in the tuner, swap `lineColor` to the recommendation in the table, adjust to taste, copy minimal JSON, paste into the page's `data-shader` attribute.
2. **For a new client project** — go through the page-intent decision flow (Part 1 §"A practical decision flow"). Land on H, S, L per page. Use the tuner to dial in. Save the JSON. The same framework that produced ICUMD's palette should produce a coherent palette for any agency, info site, or product site.
3. **When in doubt, fewer hues** — five distinct hues across an 8-page site is plenty. If a page doesn't have a strong reason to deviate, use the brand hue.

---

## What's deliberately not covered yet

- **Accessibility audits per palette.** Each page's recommended palette should be checked against WCAG AA contrast ratios for body text overlaying the shader. Not done in this doc.
- **A/B testing methodology.** Once ICUMD has real conversion data, the Contact page palette in particular is worth testing — the warm shift is theory, not proven for this audience.
- **Dark mode parity.** Currently the shader assumes a dark theme site. A light-theme version would need different background gradient endpoints and likely darker line colours.
- **Logo / static asset palette extension.** The static brand identity (logo, headings, buttons) is locked at brand blue. This system only governs the *shader* per page. Whether to extend the per-page hue to other elements (e.g. a small accent under the page title) is a separate decision.

---

## Sources

- [Color Psychology in Marketing & Web Design: 2026 Guide — Damos](https://www.damos.co/our-blog/digital-marketing/color-psychology-in-digital-marketing-branding-and-web-design-the-ultimate-2026-guide)
- [Web Design Trends 2026 — No Panic Design](https://www.nopanicdesign.com/blog/web-design-trends-2026-colors-fonts/)
- [The HSB Color System: A Practitioner's Primer — Learn UI Design](https://www.learnui.design/blog/the-hsb-color-system-practicioners-primer.html)
- [Defining Colors in your Design System — UX Collective](https://uxdesign.cc/defining-colors-in-your-design-system-828148e6210a)
- [Practical Color Theory That Scales — concrete CMS](https://www.concretecms.com/about/blog/web-design/practical-color-theory-that-scales-choosing-colors-for-the-web)
- [Color | U.S. Web Design System (USWDS)](https://designsystem.digital.gov/utilities/color/)
- [5 Color Palettes for Balanced Web Design 2026 — Elegant Themes](https://www.elegantthemes.com/blog/design/color-palettes-for-balanced-web-design)
- [Color Theory in UI Design — Atmos](https://atmos.style/blog/color-theory-ui-design)
