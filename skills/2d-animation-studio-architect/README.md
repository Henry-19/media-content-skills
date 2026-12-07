# 2D Animation Studio Architect (`2d-animation-studio-architect`)

An AI Agent Skill for building local-first, code-driven 2D animation studios (PRANCI STUDIO-class) that turn ideas into multi-scene storytelling videos with consistent characters, smooth rigged joints, automatic lip-sync, and editable multi-track timelines.

## Quick Install

```bash
npx skills add Henry-19/2d-animation-studio-architect -g
```

## What It Covers

- **Audio-First Scene Graph JSON:** Locks scene durations from synthesized `.wav` stems and word timestamps (`faster-whisper` + `soundfile`).
- **Editable Storyboard Gate:** Review and tweak per-scene lines, poses, shot framing, and archival insets before rendering.
- **Anti-Stiff-Joint 2D Puppet Rigging:** Hierarchical FK/2-bone IK bones, joint angle clamps, damped spring physics, idle breathing/blinking, and `Rhubarb Lip Sync` (`--recognizer phonetic`) visemes skinned across `stickman`, `clean-line`, `chibi-bold`, `paper-cut`, and `watercolor-ink` styles.
- **4-Track NLE Timeline & Auto-Director:** `Scenes`, `Text`, `Voice`, and `Actions` tracks with Undo/Redo, shot rotation, and `16:9` / `9:16` safe zones.
- **BYOK Multi-TTS & Deterministic Export:** Pluggable `Vbee`, `Azure`, `ElevenLabs`, `edge-tts`, and `piper-tts` routing with `Remotion` / `Canvas2D` + `FFmpeg` Rec.709 `-15 LUFS` mastering.

## License

MIT
