# Audio Mastering & Free Tooling Reference

## Recommended Tool Stack
- **AI Voice Synthesis:** ElevenLabs (Standard), OpenAI TTS (`tts-1-hd`), Edge-TTS (Free CLI fallback via Python `edge-tts`).
- **Background Music Sources:** YouTube Audio Library, Pixabay Music (Free Commercial), Epidemic Sound, Artlist.
- **SFX Libraries:** Freesound.org, Pixabay Sound Effects, CapCut built-in sound effects.
- **Audio Processing / Mastering:** Audacity (Free), Adobe Podcast Enhance (Free AI speech cleaner), DaVinci Fairlight.

## Python Quick Script for Free High-Quality Edge-TTS
```bash
# Generate natural neural voice for free using edge-tts CLI
edge-tts --voice en-US-ChristopherNeural --text "If you are still doing this manually in twenty twenty-six, you are literally burning money." --write-media voiceover.mp3
```

## Mastering Chain Directives
1. **High-Pass Filter:** Cut everything below 80 Hz to eliminate room rumble.
2. **De-Esser:** Tame harsh sibilance between 5 kHz and 8 kHz.
3. **Compressor:** 3:1 ratio, 20ms attack, 100ms release, 3-4 dB gain reduction on vocal peaks.
4. **Limiter:** Ceiling set at -1.0 dBTP.
