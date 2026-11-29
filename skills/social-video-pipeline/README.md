# Social Video Creator Pipeline: YouTube & TikTok Monetization Suite

[![GitHub Stars](https://img.shields.io/github/stars/Henry-19/social-video-pipeline?style=for-the-badge&logo=github)](https://github.com/Henry-19/social-video-pipeline)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![skills.sh](https://img.shields.io/badge/skills.sh-Compatible-0a0a0a.svg?style=for-the-badge)](https://skills.sh)

An end-to-end suite of production-grade micro-skills forged using the `meta-skill-synthesizer` and `find-skills` methodologies. Designed for automated or agent-assisted content creation, from initial niche market research to post-production rendering and multi-stream monetization.

## ⚡ Quick Install

```bash
npx skills add Henry-19/social-video-pipeline -g
```

---

## 1. Pipeline Architecture & Workflow

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                   SOCIAL VIDEO END-TO-END PIPELINE                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [ Phase 1: Market Intelligence & Strategy ]                                │
│    ├── 01-niche-trend-hunter          (RPM Tiers, Outlier Detection)        │
│    └── 02-content-strategy-planner    (30-Day Calendars, 70-20-10 Rule)     │
│                         │                                                   │
│                         ▼                                                   │
│  [ Phase 2: Creative Narrative & Scripting ]                                │
│    └── 03-viral-scriptwriter          (3s Hook, Retention Pacing, AV Table) │
│                         │                                                   │
│                         ▼                                                   │
│  [ Phase 3: Asset Engineering & Pre-Production ]                            │
│    ├── 04-visual-prompt-director      (Flux/Midjourney/Kling 9:16 Prompts)  │
│    └── 05-voiceover-audio-engineer    (TTS SSML, SFX Cues, LUFS Mastering)  │
│                         │                                                   │
│                         ▼                                                   │
│  [ Phase 4: Assembly & Post-Production ]                                    │
│    ├── 06-video-editor-director       (1.5s Pacing, Kinetic Captions, H.264)│
│    └── 07-packaging-thumbnail-designer(Rule of 3, Squint Test, A/B Specs)  │
│                         │                                                   │
│                         ▼                                                   │
│  [ Phase 5: Distribution & Monetization ]                                   │
│    ├── 08-seo-distribution-optimizer  (50-Char Titles, 2x2x2 Tags, Schedule)│
│    └── 09-monetization-funnel-architect(SaaS Affiliates, AdSense, Leads)    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Micro-Skills Directory Overview

| Step | Micro-Skill Name | Core Responsibility | Primary Output |
| :--- | :--- | :--- | :--- |
| **01** | [`01-niche-trend-hunter`](file:///d:/SkillAgent/social-video-pipeline/skills/01-niche-trend-hunter/SKILL.md) | High-RPM niche selection & outlier competitor research | Niche Opportunity Card & 3 Content Angles |
| **02** | [`02-content-strategy-planner`](file:///d:/SkillAgent/social-video-pipeline/skills/02-content-strategy-planner/SKILL.md) | 30-day cross-platform roadmap & series framework | Publishing Calendar & 5-Video Batch Queue |
| **03** | [`03-viral-scriptwriter`](file:///d:/SkillAgent/social-video-pipeline/skills/03-viral-scriptwriter/SKILL.md) | 3-second hooks, open loops, and AV formatting | Complete Two-Column AV Script |
| **04** | [`04-visual-prompt-director`](file:///d:/SkillAgent/social-video-pipeline/skills/04-visual-prompt-director/SKILL.md) | Midjourney / Flux / Kling scene generation prompts | Scene Prompt Sheet with Safe Zones |
| **05** | [`05-voiceover-audio-engineer`](file:///d:/SkillAgent/social-video-pipeline/skills/05-voiceover-audio-engineer/SKILL.md) | Neural TTS, phonetic tuning, SFX cues, LUFS mastering | Spoken Audio Block & SFX Timeline Cue Sheet |
| **06** | [`06-video-editor-director`](file:///d:/SkillAgent/social-video-pipeline/skills/06-video-editor-director/SKILL.md) | Cut velocity (1.5s-2.5s), kinetic typography, render specs| Timeline Assembly Cue & Export Configuration |
| **07** | [`07-packaging-thumbnail-designer`](file:///d:/SkillAgent/social-video-pipeline/skills/07-packaging-thumbnail-designer/SKILL.md) | High-CTR thumbnail engineering & TikTok cover cards | Multi-Variant A/B Packaging Spec |
| **08** | [`08-seo-distribution-optimizer`](file:///d:/SkillAgent/social-video-pipeline/skills/08-seo-distribution-optimizer/SKILL.md) | Title optimization (<55 chars), 2x2x2 tags, descriptions | Ready-to-Publish Metadata Package |
| **09** | [`09-monetization-funnel-architect`](file:///d:/SkillAgent/social-video-pipeline/skills/09-monetization-funnel-architect/SKILL.md) | AdSense, SaaS recurring affiliates, digital products | Channel Monetization & Bio Funnel Plan |

---

## 3. How to Use This Suite

### Option A: End-to-End Automated Pipeline
Instruct an agent:
> *"Run the Social Video Creator Pipeline on the topic: [Your Idea/Niche]. Execute all 9 stages sequentially using PIPELINE_ORCHESTRATOR.md and output the complete production package."*

### Option B: Standalone Micro-Skill Execution
Each micro-skill is fully modular and self-contained with its own `SKILL.md`, `references/`, and `checklists/`. You can invoke any individual step:
- Only need a viral script? Load `03-viral-scriptwriter`.
- Only need high-converting thumbnails? Load `07-packaging-thumbnail-designer`.
- Only need image prompts for Midjourney or Flux? Load `04-visual-prompt-director`.

---

## 4. Governance & Quality Standards
- **100% English Technical Deliverables:** All instructions, schemas, and prompts adhere strictly to clean English standards.
- **Zero Fluff & High Information Density:** Every micro-skill enforces mathematical benchmarks (WPM, LUFS, cut frequency, RPM brackets).
- **Stage-Gate Integrity:** Every micro-skill provides an explicit pre-flight audit checklist to verify quality before downstream handoff.
