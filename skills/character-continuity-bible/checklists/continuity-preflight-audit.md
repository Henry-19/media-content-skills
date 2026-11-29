# Continuity & Production Pre-Flight Audit Checklist

Execute this 12-point verification checklist before sending any rendered video to the Telegram Human Approval Gate.

---

## 1. Character & Style Continuity
- [ ] **1. DNA Hash Match:** `dna_sha256` in active `lore-ledger.json` matches the locked `schemas/show-bible.schema.json`.
- [ ] **2. Cast Consistency:** Every dialogue line maps explicitly to `CHAR_01_KHANG`, `CHAR_02_LINH`, or `CHAR_03_ARCHIVIST` with zero unlisted speaker aliases.
- [ ] **3. Wardrobe & Accessory Integrity:** No AI B-roll frame or newly cut sprite alters trench coat, burgundy blazer, glasses, or cardigan attributes.
- [ ] **4. Palette & Ink Compliance:** Visual assets strictly follow `STYLE_NOIR_2D_V1` (`#0B0D12`, `#161B26`, `#E8DFC8`, `#E59A3C`, `#C92A2A`) with bold black ink outlines and zero 3D/photorealistic bleed.

---

## 2. Audio & Dual-Format Framing
- [ ] **5. Voice Lock Enforcement:** `edge-tts` voices, rate offsets, and pitch offsets match the active locale (`vi-VN` or `en-US`), with bandpass radio EQ applied exclusively to `CHAR_03_ARCHIVIST`.
- [ ] **6. Broadcast Loudness:** Integrated vocal loudness normalized to `-15 LUFS` with `-1.0 dBTP` ceiling and BGM ducked at `-25 dB`.
- [ ] **7. 16:9 Long-Form Framing:** Host sprite sits cleanly in Left 35% without clipping evidence frames in Right 65%.
- [ ] **8. 9:16 Shorts Safe-Zone Clearance:** Zero faces, evidence clues, or kinetic captions encroach on Top 15%, Right 18%, or Bottom 20% UI zones.

---

## 3. Policy, Lore & Approval Gate
- [ ] **9. Mystery Safety Firewall:** Script text and visual prompts contain zero graphic violence, self-harm triggers, or defamatory real-person accusations.
- [ ] **10. Localization Readiness:** Subtitle font supports full Vietnamese diacritics (`Montserrat-Black` / `Oswald-Bold`) without fallback tofu boxes (`[?]`).
- [ ] **11. Lore Ledger Updated:** `case_id`, `short_ids`, and `continuity_callbacks` recorded atomically in `lore-ledger.json` with zero scratch files left in workspace.
- [ ] **12. Human Telegram Gate Armed:** Video delivered to Telegram preview queue with `[Approve]` / `[Reject]` triggers; YouTube API upload defaults to `private`.
