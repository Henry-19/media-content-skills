# Lip-Sync, Alignment, Rasterization & Export Recipes

Deterministic CLI recipes for local-first 2D animation studios on Windows/Linux/macOS.

---

## 1. Viseme Lip-Sync with Rhubarb (`--recognizer phonetic`)

Always pass `--recognizer phonetic` for Vietnamese or mixed-language narration so Rhubarb does not force English word dictionary assumptions:

```bash
# 1) Convert any MP3/OGG voice stem to 16kHz mono PCM WAV if needed
ffmpeg -y -i scene_01.mp3 -ar 16000 -ac 1 -c:a pcm_s16le scene_01_16k.wav

# 2) Extract frame-accurate viseme cues (A-H, X) as JSON
rhubarb -f json --recognizer phonetic -o scene_01_mouth.json scene_01_16k.wav
```

Sample output structure consumed by the Studio timeline & puppet mouth renderer:
```json
{
  "metadata": { "soundFile": "scene_01_16k.wav", "duration": 4.82 },
  "mouthCues": [
    { "start": 0.00, "end": 0.14, "value": "X" },
    { "start": 0.14, "end": 0.29, "value": "D" }
  ]
}
```

---

## 2. Word-Level Timestamps & Exact Audio Duration (`faster-whisper` + `soundfile`)

Use `soundfile` for exact duration locking and `faster-whisper` (`int8` on CPU) for kinetic caption word chunks:

```python
import json
import soundfile as sf
from faster_whisper import WhisperModel

audio_path = "scene_01_16k.wav"
info = sf.info(audio_path)
duration_sec = round(info.duration, 3)

model = WhisperModel("small", device="cpu", compute_type="int8")
segments, _ = model.transcribe(audio_path, language="vi", word_timestamps=True)

words = []
for seg in segments:
    for w in seg.words or []:
        words.append({
            "word": w.word.strip(),
            "startSec": round(w.start, 3),
            "endSec": round(w.end, 3),
        })

with open("scene_01_timing.json", "w", encoding="utf-8") as f:
    json.dump({"durationSec": duration_sec, "words": words}, f, ensure_ascii=False, indent=2)
```

---

## 3. High-DPI SVG Asset Rasterization (`resvg`)

When pre-rendering static SVG props, archival cards, or layered paper-cut backgrounds for Canvas2D/Remotion/FFmpeg:

```bash
resvg --width 1920 --height 1080 scene_bg.svg scene_bg.png
```

---

## 4. Broadcast Audio Mastering & Dual-Aspect Video Export (`FFmpeg`)

### 4.1 Voiceover Normalization + BGM Sidechain Ducking (`48 kHz`, `-15 LUFS`, `-1.0 dBTP`)
```bash
ffmpeg -y -i voice_master.wav -i bgm_loop.wav -filter_complex "\
  [0:a]aresample=48000,aformat=channel_layouts=stereo,loudnorm=I=-15:TP=-1.0:LRA=11[v]; \
  [1:a]aresample=48000,aformat=channel_layouts=stereo,volume=-18dB[m]; \
  [m][v]sidechaincompress=threshold=0.02:ratio=6:attack=30:release=350[mduck]; \
  [v][mduck]amix=inputs=2:duration=first:normalize=0,alimiter=limit=-1.0dB[out]" \
  -map "[out]" -c:a aac -b:a 320k -ar 48000 audio_master.m4a
```

### 4.2 Deterministic Master Video Encode (`16:9` & `9:16`)
```bash
# 16:9 YouTube Master (1920x1080 @ 30fps, Rec.709)
ffmpeg -y -framerate 30 -i frames/%06d.png -i audio_master.m4a \
  -c:v libx264 -profile:v high -level 4.2 -pix_fmt yuv420p \
  -crf 18 -preset medium -colorspace bt709 -color_primaries bt709 -color_trc bt709 \
  -c:a copy -movflags +faststart master_16x9.mp4

# 9:16 Shorts/TikTok Master (1080x1920 @ 60fps, Rec.709)
ffmpeg -y -framerate 60 -i frames_vertical/%06d.png -i audio_master.m4a \
  -c:v libx264 -profile:v high -level 4.2 -pix_fmt yuv420p \
  -crf 18 -preset medium -colorspace bt709 -color_primaries bt709 -color_trc bt709 \
  -c:a copy -movflags +faststart master_9x16.mp4
```

### 4.3 Remotion Parallel Render (When Using Remotion Engine)
```bash
npx remotion render src/index.ts MainEpisode out/master_16x9.mp4 --codec=h264 --crf=18
```
