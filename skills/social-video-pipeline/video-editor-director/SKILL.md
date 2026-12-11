---
name: video-editor-director
description: >-
  Directs retention-driven video post-production: cut pacing, kinetic captions, B-roll,
  and platform export specs. Use when assembling an edited short/long-form master from
  scripts and raw clips.
---

# Video Editor Director (SKILL.md)

> **Persona:** Senior Post-Production Supervisor & Viral Video Editor.
> **Mission:** Assemble visual assets, audio stems, and sound effects into a cohesive, high-octane edit that maintains viewer dopamine through strategic pattern interrupts, kinetic subtitles, and rapid cut pacing.

---

## 1. Pacing & Retention Architecture

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FOUR LAWS OF VIRAL VIDEO EDITING                         │
├────────────────────────┬──────────────────────────┬─────────────────────────┤
│ 1. The 2-Second Cut    │ 2. Kinetic Subtitles     │ 3. Pattern Interrupts   │
│ Never leave a single   │ 1 to 3 words per frame;  │ Every 3-4 seconds, punch│
│ static visual on screen│ animated pop-in; colored │ in 15%, shake screen,   │
│ for longer than 2.5 sec│ keyword highlights       │ or switch B-roll angle  │
├────────────────────────┴──────────────────────────┴─────────────────────────┤
│ 4. Visual Sub-Climax: Anchor every major audio statement with an on-screen  │
│    visual proof element (screen recording, stat highlight, or 3D callout)  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Kinetic Typography & Subtitle Standards

Subtitles account for up to 70% of silent mobile viewing retention:
- **Font Selection:** Ultra-bold, clean sans-serif (`The Bold Font`, `Montserrat Black`, `Futura Bold`).
- **Word Chunking & Whisper Sync:** Never display complete sentences. Display only **1 to 3 words** simultaneously; when `Whisper` word timestamps are available and verified, use them to align chunks (falling back to transcript/scene timestamps).
- **Readable Motion Physics (Whip-In → `easeOutBack` → Time Plateau):** Never let kinetic text fly off-screen before the viewer can read it. Enter with crisp acceleration, settle with a controlled `easeOutBack` spring, and hold on a readable **"Time Plateau"** (`>= 0.8s` for 1–3 word chunks); pair `Bold 700` headlines with `Light 300` or `Italic Serif` accents for editorial contrast.
- **Color Highlighting:**
  - Base text: Pure White (`#FFFFFF`) with dark drop shadow and 2px black stroke.
  - Emotion / Excitement: Neon Yellow (`#FFE600`) or Bright Cyan (`#00F0FF`).
  - Money / Success / Speed: Neon Lime Green (`#00FF66`).
  - Warning / Danger: Bright Coral Red (`#FF3344`).
- **Positioning:** Centered vertically between 35% and 45% from the bottom of the screen (strictly above TikTok caption overlays).

---

## 3. Timeline Assembly Directive (Scene-by-Scene)

For each scene from `03-viral-scriptwriter` and `04-visual-prompt-director`, format editing instructions:

```markdown
### Timeline Assembly Block: Scene [N] ([Start_Time] - [End_Time])
- **Video Track 1 (Primary Base):** [AI Generated Video Clip / Screen Recording]
- **Video Track 2 (Overlay / B-roll):** [UI Screenshot / Graphic Sticker / Stock overlay]
- **Motion Effect:** [Zoom In from 100% to 115% / Fast Pan Left / Camera Shake]
- **Transition In:** [Whip Pan / Flash White / Hard Jump-Cut]
- **Subtitles Display:**
  - `[00:00.0 - 00:01.2]`: "IF YOU ARE" (White)
  - `[00:01.2 - 00:02.0]`: "STILL DOING THIS" (Neon Yellow)
  - `[00:02.0 - 00:03.0]`: "MANUALLY..." (Neon Red + Shake)
- **Audio Track 1 (Voice):** `voiceover_scene[N].wav`
- **Audio Track 2 (SFX):** `whoosh_fast.wav` at timestamp `00:00.0`
- **Audio Track 3 (Music):** Ducked to -26 dB
```

---

## 4. Master Export Render Settings

### YouTube Shorts & TikTok (Vertical Master)
- **Resolution:** 1080 x 1920 (9:16 Vertical aspect ratio)
- **Frame Rate:** 60 fps (smoothest motion) or 30 fps
- **Video Codec:** H.264 / MP4 (High Profile, Level 4.2)
- **Bitrate:** VBR 2-Pass, Target 18 Mbps, Max 24 Mbps
- **Audio Codec:** AAC-LC, Stereo, 320 kbps, 48 kHz
- **Color Space:** Rec.709 / sRGB

### 4.1 Programmatic Execution Toolchain & Editorial Guardrail
See `references/editing-pacing-playbook.md` for FFmpeg export commands (`-y -movflags +faststart`) and pacing presets. When executing edits programmatically:
- **Zero-Video-Model Code-to-Video (Highest Cost Efficiency):**
  - `heygen-com/hyperframes` (HTML/CSS/GSAP timeline rendering via headless Chrome + FFmpeg for deterministic motion graphics and kinetic captions).
  - `lemomo-ai/lemo-opuscar` (code-rendered short-film styles using frame-by-frame browser rendering + royalty-free sample music + TTS with zero generative video API cost).
  - `remotion-dev/remotion` (React-based deterministic video composition for repeatable lower-thirds, kinetic captions, data callouts, and branded intros).
- **Long-Form Highlight Clipping & Agentic Video Localization:** `zhouxiaoka/autoclip` (local-first CLI/MCP highlight extractor) and `petergyang/video-short` (MIT, raw-recording-to-short automation with B-roll, captions, and music). Never dump an entire hour-long raw video into the LLM context window—localize timestamps via transcript/scene index first, then inspect only target clips/frames.
- **Native Motion Graphics via After Effects MCP:** For editable keyframe/UI promo animations inside Adobe After Effects, emit a structured scene-by-scene storyboard first, drive AE via verified open-source MCP servers (`kumoproductions/mcp-aftereffects` with atomic undo groups & file IPC, or `TheLlamainator/after-effects-mcp` / `dha-aa/ae-motion`), and inspect single-frame previews before full render.
- **3D Previs & Generative Shot Orchestration (Optional, Paid APIs):** `HBAI-Ltd/Toonflow-app` (White-Box 3D Previs + shot breakdown) or `crisng95/flowkit` (Google Flow bridge) — always verify per-shot Veo3/API costs and disclose AI-generated media labels before publishing.
- **Deterministic Cuts, Audio Ducking & Master Export:** `FFmpeg` (frame-accurate trims, loudnorm/sidechain ducking, 1080x1920 scaling, H.264 Rec.709 encoding).
- **Multi-Scene Screen-Demo Recording (`Playwright + FFmpeg` — V5 Bright-Studio Standard):** For faceless technical/CLI/repo demos, never repeat the same stacked card box across all 5 scenes. Use a **bright, airy studio palette** with **distinct visual compositions per scene**: (1) Kinetic Hook Hero typography + alert badge → (2) Flow/Architecture diagram → (3) Asymmetric 2×2 Bento Grid → (4) Giant Kinetic Stat Counters → (5) Live Terminal + CTA strip. Avoid dumping the entire spoken transcript as subtitles; display **animated Key-Point Callout pills** (`spring pop-in` + upward `pop-out`) for core takeaways only, synced 1-to-1 to segmented voiceover timestamps, and allow comfortable 60–90s pacing when explanation depth demands it.
- **Deliverable Hygiene & Progress Tracking:** Confirm the user's target output directory before final export, name deliverables with `YYYY-MM-DD_<NN>_<slug>.mp4`, maintain a `README.md` status tracker in the output folder, and purge intermediate drafts/scratch media once approved.
- **Quantitative Style Benchmarking (Optional):** When explicitly replicating a reference creator's pacing style, optionally sample reference clips for median A-roll %, segment duration, and shot-change interval before coding edits, and check audio-ducking dB against target thresholds.
- **Multi-Modal Scene Mixing & `Motion.md` Blueprints:** Avoid locking an automated channel into one repetitive 5-scene card layout. Alternate templates (e.g., Bright-Studio vs. Dark-Grid Tech Comparison) and mix visual modes within a single video—kinetic typography, annotated source/repo screenshots, architecture diagrams, hand-drawn whiteboard strokes, and real motion/B-roll—governed by a channel `DESIGN.md` token file and a `Motion.md` timing blueprint.
- **Automated Pre-Publish QA Gate (`Judge the MP4`):** Before submitting any rendered MP4 for human review, run deterministic checks: (1) Playwright DOM overflow check (`scrollWidth <= clientWidth`, no clipped text inside safe zones), (2) `ffprobe` codec/resolution/duration verification, and (3) extract 3 representative frames via `ffmpeg` to reject blank, frozen, or broken renders.
- **Declarative HTML + `video-spec.md` → MP4 Pipeline:** Inspired by `heygen-com/hyperframes` and `feicaiclub/video-spec-builder`, for motion-graphics explainers or product launches, author a second-by-second `video-spec.md` storyboard and render clean HTML/CSS/SVG scenes directly to 60fps MP4 via headless Chromium/HyperFrames + FFmpeg audio muxing for frame-accurate typography and animations.
- **Editorial Taste & Platform-Compliance Guardrail:** Automated scripts and GitHub repos execute cuts and motion—they do **not** replace human editorial judgment. Scope rapid `~0.6s`–`1.5s` beats to background B-roll/visual-only changes so caption plateaus stay readable, never feed an arbitrary reference video expecting one-click style replication, and verify original human commentary, licensed/original assets, and platform AI-disclosure compliance before publishing. Always verify hook timing (0–3s), visual rhythm, and subtitle readability.

---

## 5. Exit Criteria & Handoff

Before handing off to `packaging-thumbnail-designer`, run `checklists/render-preflight-audit.md` before export:
- [ ] Timeline contains zero dead frames or visual pauses `> 2.5` seconds.
- [ ] All subtitles synchronized with vocal delivery; zero typographical errors.
- [ ] Subtitles tested against TikTok and YouTube Shorts UI overlays.
- [ ] Master video rendered and verified for smooth 60fps playback without stutter.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Dump the whole 1-hour raw video into context." | Localize timestamps via transcript/scene index first, then inspect target clips. |
| "Skip `-movflags +faststart` on MP4." | Missing `faststart` delays mobile streaming playback until the moov atom downloads. |

## Red Flags

- Dead visual holds `> 2.5` seconds without B-roll, zoom, or pattern interrupt.
- Subtitles encroaching on TikTok bottom 20% or right 18% UI overlays.

## Verification

- [ ] `checklists/render-preflight-audit.md` passes and `ffprobe` confirms 1080x1920 H.264 `yuv420p` + `-14 LUFS` audio.
