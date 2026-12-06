# Minimalist Mascot Style (`STYLE_MINIMAL_MASCOT_V1`) & Zero-Cost Compositing

Built for **CPU-only workstations** and **near-zero AI spend**: simple, high-readability stick-figure mascot PNGs sit cleanly in the corner over free real-world stock photos and videos (`Pexels`, `Pixabay`, `Wikimedia Commons`), matching proven high-CTR Vietnamese storytelling channels.

---

## 1. Visual Architecture: 3-Layer Zero-AI-Cost Stack

```text
+----------------------------------------------------------------------------+
|                    3-LAYER ZERO-AI-COST COMPOSITING STACK                  |
+----------------------------------------------------------------------------+
| Layer 3 (Top):    Bold Kinetic Captions (.ass) + Channel Badge Top-Right   |
| Layer 2 (Middle): Static Transparent Mascot PNG Sprite ($0, 0% AI Drift)   |
| Layer 1 (Base):   Fullscreen Real Stock Video / Photo (Pexels / Wikimedia) |
+----------------------------------------------------------------------------+
```

### Why Minimalist Stick-Mascots Win on Cost & Retention
1. **$0 Recurring Character Cost:** Once the 3 mascots' PNG expressions are cut out, you never pay an AI image API to draw your hosts again.
2. **Instant Thumbnail Readability:** A white-faced, thick-outlined cartoon mascot placed over a vivid real-world mystery photo creates effortless figure-ground pop on mobile screens.
3. **Zero Style Clash:** Flat cartoon mascots blend naturally on top of *any* real-world photograph or stock clip without triggering "uncanny AI valley".

---

## 2. B-Roll Acquisition Priority (Cost Waterfall)

1. **Tier 0 — Free Stock Video (`$0`):** Pexels Video API (200 requests/hour default) / Pixabay API (100 requests/minute default) for moody streets, oceans, kitchens, forests, clocks, old books.
2. **Tier 0 — Public Domain Archival Photos (`$0`):** Wikimedia Commons / Library of Congress historical photos with slow FFmpeg Ken Burns zoom/pan.
3. **Optional Fallback (Only when no real photo exists):** One free-tier Cloudflare Workers AI (`@cf/black-forest-labs/flux-1-schnell`) or Vertex AI / Gemini API Imagen call.

---

## 3. Dual-Format FFmpeg Production Recipes (CPU-Ready)

### Format A: YouTube Long-Form (`1920x1080`, `30fps`)
Fullscreen real stock clip/photo matched to scene mood (**keep full natural brightness for daylight/normal-life/food/travel beats; apply subtle `vignette=PI/5` ONLY on tense nighttime or twist beats**) + expressive mascot sprite anchored bottom-right (`x=W-w-40, y=H-h`) + bold white/yellow Vietnamese subtitles.

```bash
# Add ",vignette=PI/5" inside [bg] filter ONLY for dark/tense scenes; omit on bright scenes
ffmpeg -y \
  -stream_loop -1 -t 6.0 -i real_stock_broll_01.mp4 \
  -loop 1 -t 6.0 -i assets/sprites/char_01_khang/char_01_khang_shocked_left.png \
  -i voice_scene_01.mp3 \
  -filter_complex "\
    [0:v]scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080[bg];\
    [1:v]scale=-1:640,format=rgba[host];\
    [bg][host]overlay=x=W-w-40:y=H-h:shortest=1,subtitles=captions_16x9.ass[vout]" \
  -map "[vout]" -map 2:a \
  -c:v libx264 -preset medium -crf 18 -r 30 -pix_fmt yuv420p \
  -c:a aac -b:a 192k -shortest scene_01_16x9.mp4
```

### Format B: YouTube Shorts (`1080x1920`, `60fps`)
Fullscreen vertical stock/photo (**full natural brightness on daylight scenes; optional vignette solely for suspense/Archivist twists**) + mascot sprite tucked neatly in bottom-left (`x=20, y=1040`) clear of the bottom 20% UI bar (`y>1536`) and right 18% interaction buttons (`x>885`), paired with large kinetic `.ass` captions.

```bash
ffmpeg -y \
  -stream_loop -1 -t 4.0 -i real_stock_vertical_01.mp4 \
  -loop 1 -t 4.0 -i assets/sprites/char_01_khang/char_01_khang_excited_left.png \
  -i voice_short_01.mp3 \
  -filter_complex "\
    [0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920[bg];\
    [1:v]scale=420:-1,format=rgba[host];\
    [bg][host]overlay=x=20:y=1040:shortest=1,ass=captions_9x16.ass[vout]" \
  -map "[vout]" -map 2:a \
  -c:v libx264 -preset medium -crf 18 -r 60 -pix_fmt yuv420p \
  -c:a aac -b:a 192k -shortest short_clip_01_9x16.mp4
```

---

## 4. High-CTR Thumbnail Formula (Matching Proven Stickman Channels)
1. **Background:** 1 vivid, high-intrigue real photograph (e.g., mysterious object, glowing discovery, strange place).
2. **Foreground Right:** Mascot PNG reaction (`excited` / `shocked` / `scared`) scaled large on the right third.
3. **Foreground Left/Bottom:** Bold 4–6 word Vietnamese headline in pure `#FFFFFF` and `#D93838`/`#FFE600` with thick black outline (`Montserrat-Black`), keeping the bottom-right video duration pill clear.
