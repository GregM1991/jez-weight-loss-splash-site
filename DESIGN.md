---
name: Jez Weight Loss Splash Site
description: A warm, restrained, data-led celebration of Jez's weight loss journey with cool royal-green pop-out accents.
colors:
  paper: "oklch(96.8% 0.012 138)"
  paper-deep: "oklch(92.5% 0.024 136)"
  ink: "oklch(22% 0.026 140)"
  ink-soft: "oklch(38% 0.035 140)"
  rule: "oklch(83% 0.03 138)"
  green: "oklch(43% 0.13 158)"
  green-deep: "oklch(31% 0.095 158)"
  green-light: "oklch(84% 0.09 154)"
  mint: "oklch(75% 0.105 178)"
  gold: "oklch(82% 0.105 96)"
typography:
  display:
    fontFamily: "ui-rounded, Avenir Next, Avenir, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(4rem, 19vw, 11rem)"
    fontWeight: 900
    lineHeight: 0.88
    letterSpacing: "-0.036em"
  headline:
    fontFamily: "ui-rounded, Avenir Next, Avenir, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(2rem, 6vw, 4.75rem)"
    fontWeight: 880
    lineHeight: 0.94
    letterSpacing: "-0.053em"
  body:
    fontFamily: "ui-rounded, Avenir Next, Avenir, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(1.05rem, 2.3vw, 1.35rem)"
    lineHeight: 1.55
  label:
    fontFamily: "ui-rounded, Avenir Next, Avenir, Segoe UI, system-ui, sans-serif"
    fontSize: "0.78rem"
    fontWeight: 800
    letterSpacing: "0.08em"
rounded:
  sm: "0.85rem"
  lg: "1.75rem"
spacing:
  page: "clamp(1rem, 4vw, 4rem)"
  section-y: "clamp(2.4rem, 8vw, 5.5rem)"
  hero-y: "clamp(2rem, 8vw, 6rem)"
components:
  stat-pill:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "clamp(1rem, 4vw, 1.45rem)"
  stat-pill-accent:
    backgroundColor: "{colors.green}"
    textColor: "{colors.paper}"
    rounded: "{rounded.sm}"
    padding: "clamp(1rem, 4vw, 1.45rem)"
  hero-panel:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "clamp(1.15rem, 4vw, 2rem)"
  closing-card:
    backgroundColor: "{colors.green-deep}"
    textColor: "{colors.paper}"
    rounded: "{rounded.lg}"
    padding: "clamp(1.5rem, 6vw, 3.4rem)"
  closing-seal:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.green-deep}"
    rounded: "999px"
    width: "clamp(8rem, 28vw, 13rem)"
---

# Design System: Jez Weight Loss Splash Site

## 1. Overview

**Creative North Star: "The Toast at the Good Table"**

The implemented visual system is a restrained, warm, mobile-first celebration that behaves like a sincere toast among friends. It leads with a huge typographic achievement, uses real CSV-derived numbers as the proof, and saves its colour for cool royal-green moments that feel earned rather than sporty.

The page should feel polished, generous, and mate-to-mate. It is not a gym brand, not a medical report, not a dashboard, and not a corny party invite. It uses scale, warmth, and calm pacing first; playful accents are punctuation, not the whole sentence. The current implementation adds small toast-mark accents, intersection-based reveals, animated counters, and a deep-green closing seal so the final beat feels celebratory without turning into party clutter.

**Key Characteristics:**
- Warm tinted paper surfaces, never pure white.
- Cool royal-green achievement accents, never neon gym green.
- One warm rounded sans stack with oversized, confident hierarchy.
- Flat-by-default panels with fine borders and soft ambient lift only where useful.
- Cheeky copy layered over a sincere, heartfelt well done.

## 2. Colors

The palette uses warm green-tinted neutrals with a cooler royal-green accent family. Gold appears only as a small celebratory counterpoint.

### Primary
- **Cool Royal Green**: Primary achievement accent for hero numbers, strongest stat pills, milestone moments, chart highlights, and closing congratulations.
- **Deep Royal Green**: Dark celebratory surface for emotional closing cards or strong contrast blocks.
- **Pale Cool Green**: Ambient highlight glow and soft background tint.

### Secondary
- **Fresh Mint**: Analogous supporting accent for later timeline details or tiny data flourishes. It should stay subordinate to Cool Royal Green.
- **Muted Toast Gold**: Small celebratory counterpoint, currently used as the circular hero-panel accent. It should never become a confetti palette.

### Neutral
- **Warm Paper**: Main page background and panel surface.
- **Deepened Paper**: Slightly darker tonal surface for wide stats or quiet emphasis.
- **Warm Ink**: Primary text. Never use pure black.
- **Soft Ink**: Secondary copy, descriptions, dates, and supporting values.
- **Soft Rule**: Dividers, borders, and quiet structure.

### Named Rules

**The Pop-Out Rule.** The surface stays calm so the green moments can land. Use Cool Royal Green for proof points: the headline achievement, total loss, chart progression, milestones, and the final well done.

**The No Gym Green Rule.** Greens must feel cool, royal, generous, and celebratory. Neon lime, protein-tub green, black-and-green aggression, and motivational-poster contrast are forbidden.

## 3. Typography

**Display Font:** ui-rounded, Avenir Next, Avenir, Segoe UI, system-ui, sans-serif
**Body Font:** ui-rounded, Avenir Next, Avenir, Segoe UI, system-ui, sans-serif
**Label/Mono Font:** None.

**Character:** The type is warm, sturdy, rounded, and plainspoken. The personality comes from scale and weight contrast, not from a decorative display family.

### Hierarchy
- **Display** (900, clamp(4rem, 19vw, 11rem), line-height 0.88, letter-spacing -0.036em): Hero achievement only. Big enough to feel like a toast, not a metric widget.
- **Headline** (880, clamp(2rem, 6vw, 4.75rem), line-height 0.94, letter-spacing -0.053em): Section headings and closing-card headlines.
- **Title** (840–880, clamp(1.35rem, 5vw, 2.2rem), tight line-height, nearly neutral tracking): Stat readout values and future milestone titles.
- **Body** (clamp(1.05rem, 2.3vw, 1.35rem), line-height 1.55): Intro copy, explanations, and note-card prose. Keep prose at 65ch max.
- **Label** (800, 0.78rem, 0.08em letter-spacing, uppercase): Eyebrows and small proof labels. Use sparingly.

### Named Rules

**The One Warm Voice Rule.** Use the single warm rounded sans stack everywhere. Do not add a display serif, gym-style condensed face, or lazy monospace technical costume.

**The Mate-To-Mate Rule.** Copy should sound like a polished friend. Cheeky is allowed; cheesy is forbidden.

## 4. Elevation

The system is flat by default. Depth comes from tonal layering, fine borders, big type, and spacing. The hero panel has one soft ambient shadow; most stat surfaces stay border-and-tone only.

### Shadow Vocabulary
- **Ambient Panel Lift** (`0 1.4rem 4rem oklch(30% 0.06 158 / 0.11)`): Use only for the main hero panel or a similarly important featured surface.

### Named Rules

**The Flat Toast Rule.** Surfaces are calm at rest. If everything floats, nothing feels special.

## 5. Components

### Buttons
- **Shape:** Gently rounded and tactile (0.85rem to 1.75rem depending on size).
- **Primary:** Cool Royal Green background with Warm Paper text.
- **Hover / Focus:** Slight lift or colour deepening with visible focus. No bounce, no elastic motion.
- **Secondary / Ghost:** Warm Paper or transparent treatment with Soft Rule borders.

### Chips
- **Style:** Small warm-neutral tags with Cool Royal Green text or fine borders.
- **State:** Informational by default. Do not imply filters unless a later slice introduces real filtering.

### Cards / Containers
- **Corner Style:** Soft but not bubbly (0.85rem for stat pills, 1.75rem for hero and note cards).
- **Background:** Warm Paper, Deepened Paper, or Deep Royal Green for the emotional closing beat.
- **Shadow Strategy:** Flat by default. Ambient Panel Lift only for a featured object.
- **Border:** Fine Soft Rule border. Coloured side stripes are forbidden.
- **Internal Padding:** Fluid and generous, with tighter rhythm inside readout rows.

### Navigation
- **Style:** Minimal or absent. This is a single-page scroll, not an app shell.

### Hero Readout Panel
A rounded, lightly lifted panel that gives the hero proof without turning it into a dashboard. Rows use simple top borders and baseline-aligned labels/values. Total loss receives green emphasis.

### Stat Pills
A small set of varied stat surfaces. Avoid identical card-grid monotony: use different widths, one accent pill, one quiet pill, and varied tone.

### Closing Card
A deep-green closing surface for sincere copy, paired with a rotated gold circular seal for the final achievement number. It should feel like the host raising a glass, not a modal, alert, badge wall, or novelty certificate.

### Reveal Motion
Sections reveal with a short upward fade only when JavaScript is available and reduced motion is not requested. Hero toast marks scale in once, and counters animate from zero to their final CSV-derived values. The page remains readable without JavaScript.

## 6. Do's and Don'ts

### Do:
- **Do** lead with Jez's achievement and make the scale obvious immediately.
- **Do** use Cool Royal Green for achievement, progress, milestones, and closing congratulations.
- **Do** keep the base warm, restrained, and mobile-readable.
- **Do** use OKLCH colours and green-tinted neutrals instead of pure black or white.
- **Do** use responsive motion that clarifies pacing and state.
- **Do** keep humour cheeky, affectionate, and clearly supportive.
- **Do** present the 1800 calorie target only as context for discipline, not as diet advice.

### Don't:
- **Don't** use gym bro aesthetics, aggressive fitness branding, black-and-neon green, protein-brand energy, or motivational-poster visual language.
- **Don't** use body-shaming, roast humour, before/after tropes, progress photo spectacle, or make Jez the punchline.
- **Don't** make the site feel like a clinical dashboard, medical report, analytics product, or filter-heavy app.
- **Don't** make the copy or look/feel overly corny, cheesy, or childish.
- **Don't** use childish party styling, novelty-only data gimmicks, confetti overload, or cheap celebration graphics.
- **Don't** include diet advice, nutrition-plan framing, or a formal health disclaimer.
- **Don't** use side-stripe borders, gradient text, decorative glassmorphism, identical card grids, or the hero-metric template.
