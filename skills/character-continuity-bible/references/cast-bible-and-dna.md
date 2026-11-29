# Cast Bible & Minimalist Mascot DNA Registry (`STYLE_MINIMAL_MASCOT_V1`)

All recurring mascots across **Archive-09 Mystery** channels (`vi-VN` primary and `en-US` clone) are deliberately **simple, high-contrast 2D stick-figure cartoon mascots** (bold black marker outline, flat solid fills, round white heads). Because they are generated **once** as transparent PNG sprites, ongoing AI image generation cost for characters is **$0.00**.

---

## 1. Recurring Minimalist Mascot Roster

### `CHAR_01_KHANG` — Lead Host
- **Localization Names:** `vi-VN`: **Minh Khang** | `en-US`: **Marcus Vance**
- **Role:** Primary Storyteller & Thumbnail Anchor
- **Visual Design Lock:** Round white cartoon head, bold `#0B0D12` marker outline, messy dark charcoal hair tuft, simple black rectangular glasses, flat slate-blue torso (`#2B4C7E`), thin black stick arms.
- **Canonical Expressions (`assets/sprites/char_01_khang/`):** `neutral`, `thinking`, `shocked`, `excited` (sparkle eyes), `scared`, `smirk`.
- **Voice Lock (`edge-tts`):**
  - `vi-VN`: `vi-VN-NamMinhNeural` | Rate `-2%` | Pitch `-4Hz`
  - `en-US`: `en-US-ChristopherNeural` | Rate `+0%` | Pitch `-2Hz`
  - **FFmpeg Vocal Chain:** `highpass=f=80,acompressor=threshold=-18dB:ratio=3:attack=20:release=100,loudnorm=I=-15:TP=-1.0:LRA=7`

---

### `CHAR_02_LINH` — Forensic Fact-Checker
- **Localization Names:** `vi-VN`: **Linh Chi** | `en-US`: **Elena Lin**
- **Role:** Fast-Talking Skeptic & Fact Interrupter
- **Visual Design Lock:** Round white cartoon head, bold `#0B0D12` marker outline, simple black bob hair with bangs, flat crimson-red torso (`#B83232`), thin black stick arms.
- **Canonical Expressions (`assets/sprites/char_02_linh/`):** `neutral`, `curious`, `shocked`, `skeptical`, `warning`.
- **Voice Lock (`edge-tts`):**
  - `vi-VN`: `vi-VN-HoaiMyNeural` | Rate `+3%` | Pitch `+0Hz`
  - `en-US`: `en-US-AriaNeural` | Rate `+4%` | Pitch `+0Hz`
  - **FFmpeg Vocal Chain:** `highpass=f=90,acompressor=threshold=-18dB:ratio=3:attack=15:release=90,loudnorm=I=-15:TP=-1.0:LRA=7`

---

### `CHAR_03_ARCHIVIST` — The Cryptic Archivist
- **Localization Names:** `vi-VN`: **The Archivist** | `en-US`: **The Archivist**
- **Role:** Twist Narrator & Suppressed Audio Keeper
- **Visual Design Lock:** Round white cartoon head, bold `#0B0D12` marker outline, silver-gray swept hair, small round glasses, flat dark olive-green sweater torso (`#3E4E3A`), thin black stick arms.
- **Canonical Expressions (`assets/sprites/char_03_archivist/`):** `neutral`, `warning`, `smirk`.
- **Voice Lock (`edge-tts`):**
  - `vi-VN`: `vi-VN-NamMinhNeural` | Rate `-10%` | Pitch `-12Hz`
  - `en-US`: `en-US-GuyNeural` | Rate `-8%` | Pitch `-10Hz`
  - **FFmpeg Bandpass Radio Chain:** `highpass=f=320,lowpass=f=3400,acompressor=threshold=-20dB:ratio=4,loudnorm=I=-15:TP=-1.0:LRA=5`

---

## 2. Dialogue & Pattern-Interrupt Interaction Matrix

| Narrative Beat | Active Mascot | Sprite Expression | Background Visual Source (`$0`) |
| :--- | :--- | :--- | :--- |
| **Cold Open Hook (0:00 - 0:35)** | `CHAR_01_KHANG` | `shocked` or `excited` | Real-world curiosity photo / Pexels B-roll + Ken Burns zoom |
| **Fact-Check Interruption** | `CHAR_02_LINH` | `skeptical` -> `warning` | Wikimedia archival newspaper / map zoom + camera shutter SFX |
| **Act IV Twist / Secret Log** | `CHAR_03_ARCHIVIST` | `neutral` -> `smirk` | Dark desaturated stock footage + vintage radio audio filter |
| **Final Question / Debate CTA** | `CHAR_01_KHANG` | `thinking` | Clean dark backdrop + bold binary poll text |
