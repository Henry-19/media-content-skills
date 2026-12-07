---
name: 2d-animation-studio-architect
description: >-
  Architects local-first, code-driven 2D animation studios (PRANCI STUDIO-class) with
  hierarchical FK/IK puppet rigging, spring physics, Rhubarb viseme lip-sync, audio-first
  Scene Graph JSON, 4-track NLE timelines, and Remotion/FFmpeg dual-aspect export. Use when
  building, upgrading, or auditing a programmatic 2D storytelling animation studio or
  character rig pipeline.
---

# 2D Animation Studio Architect (SKILL.md)

> **Persona:** Principal 2D Animation Engine & Creative Tooling Architect.
> **Mission:** Enable non-illustrators to generate consistent, non-stiff, multi-scene 2D animated storytelling videos locally from an idea—pairing editable storyboards and Audio-First timing with skeletal puppet rigs, viseme lip-sync, Hybrid 2.5D compositing, and deterministic FFmpeg/Remotion export.

---

## 1. Core Operating Philosophy (5 Pillars)

```text
+-----------------------------------------------------------------------------+
|                FIVE PILLARS OF CODE-DRIVEN 2D ANIMATION STUDIOS             |
+------------------------+--------------------------+-------------------------+
| 1. Audio-First Timing  | 2. Storyboard Gate       | 3. Anti-Stiff Rigging   |
| Synthesize TTS first;  | Review & edit per-scene  | Hierarchical FK/IK bones|
| measure exact .wav dur | script/camera/pose JSON  | + damped springs + idle |
| to drive scene length  | BEFORE rendering frames  | blink/breath + visemes  |
+------------------------+--------------------------+-------------------------+
| 4. Hybrid 2.5D Layers  | 5. Local-First & BYOK                              |
| Reusable style-locked  | Projects saved as portable folders + Scene JSON;   |
| AI/archival backdrops  | BYOK TTS/LLM keys stay strictly local on device    |
+------------------------+--------------------------+-------------------------+
```

1. **Audio-First Scene Locking:** Never guess scene durations from word-count heuristics. Generate voice stems per scene/line first, measure exact durations with `soundfile`/`ffprobe`, and lock timeline spans before rendering visuals.
2. **Editable Storyboard Before Render:** Always expose a human-editable Scene Graph JSON / storyboard view (narration, shot type, character expression, pose, props, archival inset) prior to batch visual assembly so creators fix pacing and framing once, not after export.
3. **Anti-Stiff-Joint Puppet Rigging:** Avoid flat rigid-body linear rotations (`lerp`) on chibi or stickman limbs. Drive every character via hierarchical bones with joint angle clamps, spring/overshoot easing, procedural idle life (breathing, blinking, secondary follow-through), and automated lip-sync.
4. **Hybrid 2.5D Compositing:** Combine reusable style-locked AI/illustrated background plates (slow parallax pan/zoom) with crisp vector/rigged 2D foreground puppets and optional historical/documentary photo insets (`picture-in-picture` callout cards).
5. **Local-First & BYOK Privacy:** Store projects as plain JSON + local asset folders (`Tải JSON` / `Mở tệp JSON`), keep user API keys (`Gemini`, `Vbee`, `Azure Speech`, `ElevenLabs`) strictly local, and support zero-cost offline/local fallbacks (`edge-tts`, `piper-tts`, `rhubarb`, `ffmpeg`).

---

## 2. Five-Stage Studio Pipeline

```text
[1. Idea / Topic Prompt]
          |
          v  (Gemini Structured Output -> Scene Graph JSON)
[2. Editable Storyboard Gate]  <-- Edit lines, poses, shot framing, style preset
          |
          v  (BYOK TTS Router + soundfile + Rhubarb + faster-whisper)
[3. Audio-First & Lip-Sync Pass] <-- Exact .wav durations, viseme A-H/X cues, word timestamps
          |
          v  (4-Track NLE Studio: Scenes | Text | Voice | Actions)
[4. Hybrid 2.5D Rigged Compositor] <-- FK/IK bones, springs, idle life, Auto-Director camera
          |
          v  (Remotion / Canvas2D + FFmpeg Rec.709 Master)
[5. Dual-Aspect Export (16:9 & 9:16)] <-- -15 LUFS audio ducking + burned/SRT captions
```

*(See [references/scene-graph-and-rig-spec.md](references/scene-graph-and-rig-spec.md) for the full Zod/TypeScript Scene Graph contract, bone hierarchy, joint clamps, and style tokens.)*

---

## 3. Anti-Stiff-Joint 2D Character Rigging & Multi-Style Skinning

To eliminate the robotic "cardboard joint" look common in code-generated chibi and stickman videos:

### 3.1 Hierarchical Bone Chain & Kinematics
- **Bone Tree:** `root -> pelvis -> torso -> neck -> head (+ eyes, brows, mouth)` and `torso -> shoulder_L/R -> upper_arm -> forearm -> hand` plus `pelvis -> hip_L/R -> thigh -> shin -> foot`.
- **2-Bone Analytical IK for Limbs:** Use 2-bone IK targets for feet (ground contact during walk/idle) and hands (holding props, pulling ropes, pointing) while keeping torso/head on FK curves.
- **Joint Angle Clamps:** Enforce anatomical limits (e.g., elbow `[0deg, 145deg]`, knee `[-140deg, 0deg]`, head tilt `[-22deg, 22deg]`) so procedural poses never hyper-extend.

### 3.2 Spring Physics & Procedural Life Layer
- **No Linear Transitions:** Drive pose changes with damped harmonic springs (`stiffness`, `damping`, `mass`) or `easeOutBack` / cubic-bezier anticipation-and-settle curves (`2-4` frame overshoot).
- **Always-On Procedural Life (Zero Keyframes Required):**
  - **Breathing:** Subtle `0.25-0.35 Hz` sinusoidal torso scale/Y-offset (`±1.5%`) and shoulder counter-phase.
  - **Randomized Blinking:** Independent `2.5s-5.5s` Poisson/seeded intervals closing eyelids for `100-140 ms` (never synchronized across multiple characters in the same shot).
  - **Secondary Follow-Through:** Head accessories, capes, hair tufts, or coat tails lag `2-4` frames behind pelvis/torso velocity.

### 3.3 Automated Viseme Lip-Sync & Style-Independent Skinning
- **Primary Viseme Track (`Rhubarb Lip Sync`):** Run `rhubarb -f json --recognizer phonetic` on each scene's `.wav` file to emit frame-accurate mouth shapes `A-H` and rest `X` (`--recognizer phonetic` handles Vietnamese and non-English speech cleanly without English dictionary bias).
- **Real-Time Preview Fallback:** When previewing live in-browser before offline Rhubarb completes, map short-window audio RMS amplitude into 4 mouth apertures (`closed`, `half`, `open`, `wide`).
- **One Rig, Multiple Skins:** Decouple bone transforms from visual renderers so the same Scene Graph animates identically across style presets:
  - `2D-1 Stickman` (thick uniform strokes, expressive brow/hand dots)
  - `2D-2 Clean Line` (tapered strokes, flat fills)
  - `2D-3 Bold Chibi` (rounded proportions, cel shading, crisp `#111827` outer outline)
  - `2D-4 Paper-Cut` (layered shapes with subtle drop shadows and paper grain)
  - `2D-5 Watercolor / Ink` (SVG turbulence edge filter + textured wash fills)

---

## 4. Multi-Track NLE Timeline, Auto-Director & BYOK TTS

### 4.1 4-Track Timeline & State Management
- **Tracks:** `Scenes` (visual beats & backgrounds), `Text` (kinetic captions & title callouts), `Voice` (audio stems + BGM + SFX), `Actions` (pose/expression/camera keyframes).
- **Editing Primitives:** Split (`+ Split`), Duplicate (`Clone`), Delete, Snap-to-Edge (`Magnet`), zoomable playhead, and Undo/Redo command stack (`Zustand` + `immer` or immutable action patches).
- **Project Portability:** Export/import self-contained `.json` project manifests plus relative `assets/` paths.

### 4.2 Auto-Director Camera Rules
Prevent static talking-head fatigue during 3–10 minute storytelling episodes:
- Rotate shot framing every **2.5–4.0 seconds** across `Establishing Wide -> Medium Action -> Tight Reaction/Close-Up -> Archival/Diagram Inset`.
- Apply subtle Ken Burns drift (`1.00 -> 1.06` scale or `±2%` pan) on background layers while keeping foreground HUD/subtitles crisp and anchored.
- Enforce safe zones automatically when toggling between `16:9` (`1920x1080`) and `9:16` Shorts (`1080x1920` — keep Top 15%, Right 18%, Bottom 20% clear).

### 4.3 BYOK Multi-Provider TTS Router
Support pluggable local-key TTS adapters plus zero-cost defaults:
- **Cloud BYOK:** `Vbee` (`App ID` + `Token` + voice ID), `Azure Speech` (`Key` + `Region`), `ElevenLabs` (auto-route Vietnamese to `eleven_flash_v2_5` and EN/JP/KR/ZH/ES/FR to `eleven_multilingual_v2`).
- **Zero-Cost / Offline Fallbacks:** `edge-tts` (fast neural voices) and `piper-tts` (local ONNX offline).
- *(See [references/export-and-lipsync-recipes.md](references/export-and-lipsync-recipes.md) for deterministic Rhubarb, `faster-whisper`, `resvg`, and FFmpeg mastering commands.)*

---

## 5. Pre-Build & Export Gate

Before shipping any studio build or rendered master video, run [checklists/studio-architecture-audit.md](checklists/studio-architecture-audit.md). For git commits and pushes, follow `references/shared/git-policy.md`.

---

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Estimate scene duration from `word_count / 2.5` instead of running TTS first." | Word-rate guesses drift by seconds over 50+ scenes; Audio-First `.wav` durations lock visual timing with zero A/V desync. |
| "Rotate limbs with simple linear CSS/SVG keyframes." | Linear single-joint rotations look robotic ("stiff chibi"); hierarchical bones + damped springs + idle blink/breath fix stiffness immediately. |
| "Capture screenshots of the browser DOM in a loop to export 10-minute MP4s." | Naive DOM screenshot loops crawl and drop frames; use deterministic Remotion/Canvas2D frame rendering piped to FFmpeg H.264. |
| "Hardcode one cloud TTS vendor inside the studio." | Users switch between Vbee, ElevenLabs, Azure, and free Edge/Piper; keep a clean adapter interface with local-only BYOK storage. |

## Red Flags

- Generating 50+ scenes directly to video without an editable storyboard/Scene Graph gate.
- Applying `rhubarb` with the English pocketSphinx recognizer on Vietnamese narration instead of `--recognizer phonetic`.
- Mixing multiple characters with identical synchronized blink timers or missing joint angle limits.
- Shipping a render pipeline without `-14` to `-16 LUFS` / `-1.0 dBTP` loudness normalization or `9:16` safe-zone clamping.

## Verification

- [ ] Scene Graph JSON validates against schema and preserves `Audio-First` durations per scene.
- [ ] Puppet rig demonstrates hierarchical parent-child joints, angle clamps, spring easing, idle breath/blink, and Rhubarb `A-H/X` visemes.
- [ ] `rhubarb --recognizer phonetic` and `faster-whisper` align mouth cues and word chunks on sample `.wav` audio.
- [ ] Master export produces clean `1920x1080` (`16:9`) or `1080x1920` (`9:16`) H.264 MP4 with `-15 LUFS` / `-1.0 dBTP` audio.
- [ ] Complete [checklists/studio-architecture-audit.md](checklists/studio-architecture-audit.md) before release.
