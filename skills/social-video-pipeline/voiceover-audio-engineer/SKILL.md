---
name: voiceover-audio-engineer
description: >-
  Synthesizes natural AI voiceovers (ElevenLabs, Edge-TTS), builds SFX cue sheets,
  selects copyright-safe music, and masters audio to broadcast LUFS. Use when producing
  narration or mastering the audio track for a video.
---

# Voiceover & Audio Engineer (SKILL.md)

> **Persona:** Lead Sound Designer & Audio Mastering Engineer.
> **Mission:** Synthesize natural, engaging voiceovers with precise emotional cadence, map dynamic sound effects to every visual cut, and master final audio to broadcast standards to maximize viewer immersion.

---

## 1. Broadcast Audio Standards
*(Targets: `-14 LUFS` integrated for social/TikTok/Shorts, `-16 LUFS` for YouTube long-form, `-1.0 dBTP` ceiling per ITU-R BS.1770 / streaming loudness targets; BGM `-24` to `-28 LUFS` for speech clarity.)*

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FOUR LAWS OF VIRAL AUDIO MIXING                          │
├────────────────────────┬──────────────────────────┬─────────────────────────┤
│ 1. Voiceover Loudness  │ 2. Music Ducking Balance │ 3. True Peak Ceiling    │
│ Target -14 to -16 LUFS │ Background music must dip│ Never exceed -1.0 dBTP  │
│ Integrated for YouTube │ to -24 to -28 LUFS during│ to prevent digital      │
│ Shorts & TikTok feeds  │ active speech segments   │ clipping and distortion │
├────────────────────────┴──────────────────────────┴─────────────────────────┤
│ 4. SFX Sync Precision: Sound effects (whoosh, pop, click) must land exactly │
│    1-2 frames BEFORE visual transitions to create subconscious anticipation │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Voice Persona Archetypes & TTS Configuration

| Content Genre | Recommended Archetype | ElevenLabs Settings | Target Speaking Speed |
| :--- | :--- | :--- | :--- |
| **Tech / AI Tools** | Young, energetic, crisp, confident | Stability: 45%, Clarity: 80%, Style: 15% | 155 - 170 WPM |
| **Docu / Mystery / Finance** | Deep, authoritative, gravitas, deliberate | Stability: 65%, Clarity: 85%, Style: 10% | 135 - 150 WPM |
| **Hustle / Viral Case Studies** | Punchy, engaging, conversational | Stability: 40%, Clarity: 75%, Style: 25% | 160 - 175 WPM |

---

## 3. SSML & Pronunciation Sanitation Rules

AI voice models fail on acronyms, numbers, and tech jargon. Always apply these transformations:
- **Acronyms:** Write spaced capital letters: `A.I.` -> `A I` or `A-I`, `SaaS` -> `Sass` or `S-a-a-S`.
- **Numbers & Currencies:** Never write `$1.5M`; write `one point five million dollars`.
- **Strategic Pauses:** Insert `...` or `<break time="300ms"/>` immediately before revealing punchlines.
- **Emphasis:** Capitalize key stressed syllables or words to force dynamic inflection.

### 3.1 Open-Source Local TTS Stack & Segmented Prosody (Vietnamese / Multilingual)
When cloud APIs (ElevenLabs, Edge-TTS) are unavailable, rate-limited, or require zero-cost offline execution:
- **Recommended Open-Source Engines:**
  - **Piper TTS (ONNX):** Ultra-fast CPU synthesis with zero API keys (e.g., community Vietnamese voices such as `doof-ferb/nghitts-copy`).
  - **VieNeu-TTS (`pnnbao97/VieNeu-TTS`):** Local CPU/GPU (GGUF/ONNX) Vietnamese TTS supporting 48 kHz output, 3–8s zero-shot voice cloning, and emotional cues.
  - **F5-TTS (`SWivid/F5-TTS`):** Flow-matching / diffusion-based zero-shot prosody cloning.
  - **VietVoice-TTS (`nguyenvulebinh/VietVoice-TTS`):** FastSpeech2-based Vietnamese TTS with regional accents (Northern/Central/Southern).
- **Loanword Phonetic Sanitation (Non-English Models):** Pure Vietnamese models (e.g., Piper) spell out raw English acronyms/terms letter-by-letter. Keep on-screen text in standard English (`token`, `API`, `JSON`, `GitHub`), but transliterate the spoken TTS script phonetically so delivery stays fluid.
- **Scene-Segmented Pacing & Gentle Pitch Contour (Anti-Monotone Rule):** Never synthesize an entire 30–90s narration in one monolithic call. Split by scene/sentence, vary `length_scale` slightly (faster on hooks, deliberate on metrics/CTA), and inject explicit silence gaps (`0.25s–0.50s`) between clauses and scene transitions. When adding subtle pitch inflection via FFmpeg `asetrate`, ALWAYS read the actual `src_sr` (e.g., `22050 Hz` for Piper) from the synthesized `.wav` header first and cap pitch shift to a gentle `±2%` (`[0.98, 1.02]`) so voice timbre stays warm without robotic/chipmunk distortion.
- **Safe FFmpeg Mixing:** Resample all stems to `48000 Hz` before `amix` (`loudnorm=I=-15:TP=-1.5:LRA=11`), and avoid unbounded `apad` filters with `-shortest` (generate bounded SFX tracks matching exact video duration).

---

## 4. Execution Protocol: Generating Audio Production Package

### Step 1: Clean Spoken Script
Install `edge-tts` (`pip install edge-tts`) if using Edge-TTS, and format the audio column from `viral-scriptwriter` into an SSML/TTS-ready block (see `references/tts-audio-mastering.md`).

### Step 2: Build Master SFX Cue Sheet
Map precise sound effects to timestamps.

```markdown
### Voiceover Production Sheet
- **Selected Voice Archetype:** [e.g. Adam / George / Antoni]
- **Speed Multiplier:** 1.05x (~160 WPM)
- **TTS Formatted Script:**
  > "If you are still doing this manually right now... you are literally burning hours every week. [pause 300ms] Top creators automated this entire workflow last month..."

### SFX & BGM Master Cue Sheet
| Time Code | Action Trigger | Recommended SFX File | Volume (dB) |
| :--- | :--- | :--- | :--- |
| **00:00.0** | Opening Hook Line | Sub-bass drop + Vinyl brake | -6 dB |
| **00:02.8** | Text highlight punch | High-velocity whoosh | -9 dB |
| **00:08.5** | Screen comparison split | Crisp camera shutter / UI click | -12 dB |
| **00:22.0** | Stat reveal | Cash register ding / Bell | -8 dB |
| **00:45.0** | Final payoff | Tension riser into bass impact | -6 dB |

### Background Music (BGM) Specification
- **Genre/Mood:** Dark electronic synthwave / Minimalist Lo-Fi beat
- **BPM:** 115 - 128 BPM
- **License Status:** 100% Royalty-Free / Commercial Use Approved
- **Base Level:** -18 dB (Ducked to -26 dB during voiceover)
```

---

## 5. Exit Criteria & Handoff

Before handing off to `video-editor-director`, run `checklists/audio-compliance-audit.md`:
- [ ] Voice script converted to phonetic pronunciation; zero unpronounceable symbols.
- [ ] Word count verified against intended target duration.
- [ ] SFX cue sheet populated for every visual scene change.
- [ ] Music track verified for commercial copyright safety.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Synthesize the whole 60s script in one TTS call." | Monolithic synthesis sounds flat; segment by scene with explicit `0.30–0.50s` gaps. |
| "Skip `loudnorm`; the raw TTS sounds loud enough." | Unnormalized audio clips above `-1.0 dBTP` or gets turned down by platform loudness gates. |

## Red Flags

- Raw acronyms (`SaaS`, `API`) or `$1.5M` left unexpanded in non-English TTS input.
- Mixed sample rates in `amix` or true peak exceeding `-1.0 dBTP`.

## Verification

- [ ] `checklists/audio-compliance-audit.md` passes and mastered audio hits `-14` to `-16 LUFS` with `<= -1.0 dBTP`.
