# 2D Animation Studio Pre-Build & Export Audit Checklist

## A. Architecture & Data Contract
- [ ] Scene Graph validates cleanly against `ProjectSchema` (`16:9` / `9:16`, fps, style token, scenes).
- [ ] Storyboard edit gate exists *before* full batch rendering (narration, pose, expression, and shot type are editable per scene).
- [ ] All BYOK credentials (`Gemini`, `Vbee`, `Azure`, `ElevenLabs`) remain strictly local and are stripped from exported `.json` project files.

## B. Anti-Stiff-Joint Puppet Rigging
- [ ] Characters use hierarchical parent-child bones (`root -> pelvis -> torso -> head/limbs`) with joint angle limits.
- [ ] Transitions use damped springs or `easeOutBack` curves (zero raw linear robotic limb snaps).
- [ ] Always-on procedural life runs cleanly (`0.25-0.35 Hz` breathing + randomized `2.5s-5.5s` blinks + secondary lag).
- [ ] Viseme cues (`A-H`, `X`) are generated with `rhubarb --recognizer phonetic` (or verified RMS fallback during live scrub).

## C. Audio-First Timeline & Auto-Director
- [ ] Every scene's `durationSec` is locked from measured TTS `.wav` duration, never guessed from character/word counts.
- [ ] Camera shot changes or visual beats occur every `2.5-4.0s` (no prolonged static frames).
- [ ] `9:16` Shorts layout keeps Top 15%, Right 18%, and Bottom 20% UI zones clear of subtitles and critical faces.

## D. Render & Master Export QA
- [ ] Master audio passes `48 kHz` stereo resampling, BGM sidechain ducking, and `-15 LUFS` / `-1.0 dBTP` ceiling.
- [ ] Master MP4 encodes cleanly in `yuv420p` Rec.709 with `+faststart` and zero A/V drift on 5+ minute timelines.
- [ ] Temporary scratch `.wav`/frame PNG folders are purged after verified export.
