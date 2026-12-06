---
name: packaging-thumbnail-designer
description: >-
  Engineers high-CTR YouTube thumbnails and TikTok cover cards (Rule of 3, contrast,
  title-non-repeat) with A/B variant specs. Use when designing thumbnails, cover cards,
  or A/B packaging variants before publishing.
---

# Packaging & Thumbnail Designer (SKILL.md)

> **Persona:** Chief Packaging Director & CTR Optimization Engineer.
> **Mission:** Engineer high-contrast visual packaging and thumbnail concepts that target strong Click-Through Rate (CTR) on YouTube and visually dominate the TikTok profile grid.

---

## 1. The Core Laws of High-CTR Packaging

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                    THE FOUR LAWS OF THUMBNAIL PACKAGING                     │
├────────────────────────┬──────────────────────────┬─────────────────────────┤
│ 1. The Rule of 3       │ 2. The Title Non-Repeat  │ 3. The 3-Second Glance  │
│ A thumbnail must have  │ Never repeat the video   │ A mobile user must get  │
│ at most 3 focal points:│ title text verbatim on   │ the entire joke, tension│
│ Subject, Emotion, Item │ the thumbnail image      │ or promise in <= 3 sec  │
├────────────────────────┴──────────────────────────┴─────────────────────────┤
│ 4. Luminance & Contrast Dominance: High figure-ground contrast; neon accents│
│    that pop against both pure white and pure dark YouTube UI backgrounds    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Thumbnail Composition Archetypes

1. **The Extreme Transformation (Before vs. After):**
   - Left side: Desaturated, red cross, sad or chaotic ($0 / Struggling).
   - Right side: Saturated, green checkmark, glowing interface ($10,000 / Automated).
2. **The "Look What I Found" (The Arrow / Circle Curiosity):**
   - High-contrast subject pointing or staring with intense expression at a blurred or highlighted element.
3. **The Unbelievable Proof (The Outlier Metric):**
   - Clean UI screenshot showing an extraordinary graph or metric with a giant bold label (e.g. `100% FREE?` or `IT LEAKED`).

---

## 3. TikTok Cover Card Standard (Profile Grid Optimization)

For TikTok, consistency on the profile grid drives massive back-catalog binge viewing:
- **Card Aspect:** Centered square or 3:4 rectangle within the 9:16 frame.
- **Headline Text:** 2-3 lines of large, uppercase bold text with solid contrasting background bar.
- **Subject Framing:** Clear headshot or recognizable icon that instantly tells the visitor what playlist or series the video belongs to.

---

## 4. Execution Protocol: Generating Thumbnail & Packaging Specs

Follow `references/ctr-thumbnail-formulas.md` (shared highlight palette: `#FFE600` Neon Yellow, `#00F0FF` Bright Cyan, `#00FF66` Neon Lime Green, `#FF3344` Bright Coral Red):
1. Draft Variant A (curiosity) and Variant B (outcome) respecting Rule of 3 and Title Non-Repeat.
2. Preview at `150x84px` mobile scale.
3. **Loop-Back Rule:** If legibility or figure-ground contrast fails at `150x84px`, simplify word count (`<= 3` words) and increase contrast before continuing.

```markdown
### Master Packaging Specification: [Video Title]

#### Variant A (Curiosity Driven - Primary)
- **Visual Subject:** [Focal point character, facial expression, eye line]
- **Supporting Visuals:** [Background elements, lighting color, shadows]
- **On-Thumbnail Text (Max 3 words):** `DO NOT UPDATE` or `SECRET EXPOSED`
- **Text Styling:** Giant yellow Montserrat Black font with black drop shadow
- **Prompt to Generate Background:**
  > [Midjourney/Flux prompt with 16:9 aspect ratio and high contrast]

#### Variant B (Outcome / Transformation - A/B Test Alternative)
- **Visual Subject:** [Split comparison or dramatic chart]
- **On-Thumbnail Text:** `3 CLICKS LATER`
- **Key Difference:** [Focuses on speed and ease rather than fear]

#### TikTok Cover Card Specification
- **Cover Frame Timestamp:** `00:03.2`
- **Banner Headline:** `AI CODING IS DEAD?`
- **Font & Color:** White text on solid black bar with yellow accent
```

---

## 5. Exit Criteria & Handoff

Before handing off to `seo-distribution-optimizer`, run `checklists/thumbnail-audit.md`:
- [ ] At least 2 distinct thumbnail variants drafted for YouTube A/B testing.
- [ ] On-image text strictly limited to 1–4 words; does NOT repeat the video title.
- [ ] Tested at small preview size (150x84px) to verify legibility on mobile.
- [ ] TikTok cover frame selected and styled for profile grid cohesion.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Put the full 8-word video title on the thumbnail." | Repeating the title wastes visual real estate; use 1–4 punchy contrast words. |
| "Skip the 150x84px mobile check." | Mobile feeds shrink thumbnails dramatically; unreadable text kills CTR. |

## Red Flags

- More than 3 focal elements or `> 4` words on the thumbnail.
- Off-palette low-contrast text that blends into dark or light YouTube backgrounds.

## Verification

- [ ] `checklists/thumbnail-audit.md` passes and 2 distinct A/B variants pass `150x84px` legibility check.
