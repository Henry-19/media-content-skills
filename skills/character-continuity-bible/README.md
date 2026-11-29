# Character Continuity Bible (`ARCHIVE_09_MYSTERY` — Minimalist Mascot Edition)

[![GitHub Stars](https://img.shields.io/github/stars/Henry-19/character-continuity-bible?style=for-the-badge&logo=github)](https://github.com/Henry-19/character-continuity-bible)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![skills.sh](https://img.shields.io/badge/skills.sh-Compatible-0a0a0a.svg?style=for-the-badge)](https://skills.sh)

Production-grade Agent Skill and Show Bible locking **simple, expressive 2D stick-figure mascot characters** (`STYLE_MINIMAL_MASCOT_V1`) layered over **free real-world stock photos & videos** (`Pexels`, `Pixabay`, `Wikimedia`), reducing recurring AI image generation costs to **$0** while maintaining 100% channel brand continuity across 16:9 Long-Form and 9:16 Shorts.

## ⚡ Quick Install

```bash
npx skills add Henry-19/character-continuity-bible -g
```

---

## 1. Directory Structure

```text
character-continuity-bible/
├── SKILL.md                                           # Core agent instructions & stage-gates (<130 lines)
├── README.md                                          # Overview, provenance matrix, and setup guide
├── .gitignore                                         # Excludes API secrets, .mp4/.mp3 renders, Python cache
├── schemas/
│   ├── show-bible.schema.json                         # Machine-readable SSOT mascot, voice, & style manifest
│   └── lore-ledger.template.json                      # Episodic continuity & Telegram approval state template
├── references/
│   ├── cast-bible-and-dna.md                          # Minimalist Mascot DNA cards & edge-tts voice locks
│   ├── visual-style-and-hybrid-compositing.md         # STYLE_MINIMAL_MASCOT_V1 spec & $0 FFmpeg recipes
│   └── mystery-policy-and-lore-governance.md          # 5-Act blueprint, Shorts slicer, & AdSense safety firewall
├── checklists/
│   └── continuity-preflight-audit.md                  # 12-point pre-render & pre-publish quality rubric
└── assets/
    ├── reference-sheets/                              # Master mascot & concept sheets
    └── sprites/                                       # Alpha-cutout transparent PNG mascot sprites
        ├── char_01_khang/
        ├── char_02_linh/
        ├── char_03_archivist/
        └── backgrounds/
```

---

## 2. Synthesis Provenance Matrix

| Foundation Skill / Repo | Extracted Pattern | Diagnosed Limitation | Synthesized Mutation Applied |
| :--- | :--- | :--- | :--- |
| **`social-video-pipeline`** | 9-stage creator pipeline (`03`–`08` script, visuals, audio, editing, packaging) | No persistent cast DNA or cost-free visual continuity | Injected `show-bible.schema.json` + `$0` minimalist mascot sprite layering |
| **`phase-state-governor`** | Deterministic stage-gates, SSOT state sync, zero-junk hygiene | Software-engineering centric; lacked episodic storytelling & human publish gates | Adapted into `lore-ledger.template.json` + mandatory Telegram Approval Gate |
| **`llm-token-optimizer`** | Model tier routing & structured schema compression | Over-reliance on expensive image generation APIs | Replaced per-scene AI images with `$0` Pexels/Wikimedia stock + static PNG mascots |
| **`meta-skill-synthesizer`** | Strict 100% English standard, `<250`-line `SKILL.md`, Sole Author policy | Meta-framework only without domain assets | Applied 12-point pre-ship audit and bundled reference mascot sheets |

---

## 3. Quick Start & Dual-Market Usage

### Primary Channel (`vi-VN` — Archive 09 Mystery)
1. **Cut Sprites Once:** Crop each mascot pose from `assets/reference-sheets/cast_minimal_mascot_sheet.png` onto transparent PNGs in `assets/sprites/{char_id}/`.
2. **Fetch `$0` Real Stock B-Roll:** Pull real-world photos/videos from Pexels, Pixabay, or Wikimedia Commons matching each episode's keywords.
3. **Render & Approve:** FFmpeg composites fullscreen B-roll + mascot corner reaction + bold Vietnamese captions, then sends a preview to your Telegram Bot for 1-tap approval before `private` YouTube upload.

### Cloning to English Global Channel (`en-US`)
Switch `active_locale` in `lore-ledger.json` from `"vi-VN"` to `"en-US"`. All mascot PNG sprites and stock B-roll assets remain **100% reusable**, while `edge-tts` automatically routes to `en-US-ChristopherNeural`, `en-US-AriaNeural`, and `en-US-GuyNeural`.
