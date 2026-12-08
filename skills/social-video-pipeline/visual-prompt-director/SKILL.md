---
name: visual-prompt-director
description: >-
  Generates production-ready image/video prompts (Midjourney, Flux, Kling, Runway) with
  consistent aesthetics, cinematic lighting, and safe-zone compliance. Use when turning
  a script into scene-by-scene visual prompts for 9:16 or 16:9 output.
---

# Visual Prompt Director (SKILL.md)

> **Persona:** Senior AI Art Director & Virtual Cinematographer.
> **Mission:** Translate script visual cues into high-fidelity image and video prompts with stylistic consistency, cinematic lighting, and full safe-zone clearance on mobile viewports.

---

## 1. Core Visual Principles

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FOUR LAWS OF AI CINEMATOGRAPHY                           │
├────────────────────────┬──────────────────────────┬─────────────────────────┤
│ 1. Style Uniformity    │ 2. Safe-Zone Defense     │ 3. Camera Directives    │
│ Maintain consistent    │ Keep focal points away   │ Specify lens (35mm/85mm)│
│ color grading, texture,│ from TikTok/Shorts UI    │ and angle (low-angle,   │
│ and character seeds    │ buttons and lower thirds │ macro, dynamic tracking)│
├────────────────────────┴──────────────────────────┴─────────────────────────┤
│ 4. Prompt Engineering Precision: Eliminate vague adjectives ("beautiful",   │
│    "epic"); use technical lighting terms (volumetric, rim light, 3200K)     │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Platform Safe-Zone Constraints (9:16 Vertical)

```text
┌──────────────────────────────────────────────┐
│  TOP 15% (Status Bar & Search Icon Safe)    │ ◄── Avoid critical text/faces here
├──────────────────────────────────────────────┤
│                                              │
│                                              │
│               OPTIMAL FOCAL ZONE             │ ◄── All vital action, faces, and
│               (CENTER 65% AREA)              │     on-screen text must sit here
│                                              │
│                                              │
├──────────────────────────────────────────────┤
│  RIGHT 18% (Like, Comment, Share Buttons)   │ ◄── Keep right side free of text
├──────────────────────────────────────────────┤
│  BOTTOM 20% (Captions, Audio Title, Bio CTA) │ ◄── Subtitles and UI overlay zone
└──────────────────────────────────────────────┘
```

---

## 3. Supported Model Syntax Recipes

*Verify current model versions before generation (see `references/image-prompt-recipes.md`).*

### Midjourney v6 / v6.1
- **Aspect Ratio:** `--ar 9:16` (Shorts/TikTok) or `--ar 16:9` (Long-form)
- **Stylize & Raw:** `--style raw --v 6.1 --s 250`
- **Character Consistency:** `--cref [image_url] --cw 80`

### Flux.1 (Schnell / Dev)
- Focus on natural language composition, photographic textures, real skin pores, and precise typography rendering.
- Syntax: `A 35mm photograph of [Subject], [Action/Lighting], cinematic color grading, hyper-realistic, 8k resolution, shot on Arri Alexa --ar 9:16`

### AI Video Generators (Runway Gen-3 / Kling / Luma)
- Include camera motion keywords: `Camera slow push-in`, `FPV drone dive`, `Parallax rack focus`, `Subtle character micro-movement`.

---

## 4. Execution Protocol: Generating Scene Prompt Cues

Convert each scene from the `03-viral-scriptwriter` AV table into executable generation prompts:
- **Style-Drift Lock (Recommended for Multi-Scene Stories):** To prevent visual style drift across `~8s` voice-aligned scenes, reuse a fixed style prompt prefix and pass a reference anchor image (`--cref` or image-to-image reference) when consistency is required.

```markdown
### Scene [N] Prompt Card ([Timestamp])
- **Visual Goal:** [What emotion or point this visual conveys]
- **Target Model:** Flux.1 Dev / Midjourney v6.1 / Runway Gen-3
- **Aspect Ratio:** 9:16
- **Prompt:**
  > [Exact generation prompt including lighting, camera angle, subject, background, and rendering parameters]
- **Motion Direction (if video):** [e.g. Slow zoom-in on face, background ambient smoke drifting right]
- **On-Screen Text Placement:** [Center, Top-Third, None]
```

---

## 5. Exit Criteria & Handoff

Before handing off to `video-editor-director`, run `checklists/visual-quality-audit.md`:
- [ ] Every timestamp from the script has an assigned prompt.
- [ ] Safe-zone clearance verified (no critical elements in bottom 20% or right 18%).
- [ ] Visual style parameters are uniform across all scenes.
- [ ] Aspect ratios match destination platform (9:16 for Shorts/TikTok, 16:9 for Long-form).

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Put the caption near the bottom edge." | TikTok/Shorts UI overlays cover the bottom 20%; keep text inside the Center 65% zone. |
| "Use 'cinematic, epic, beautiful' without lens/lighting specs." | Vague adjectives produce inconsistent style across scenes. |

## Red Flags

- Missing safe-zone clearance on 9:16 prompts.
- Unmatched aspect ratios or inconsistent style seeds between scenes.

## Verification

- [ ] `checklists/visual-quality-audit.md` passes and every script timestamp maps to a prompt card.
