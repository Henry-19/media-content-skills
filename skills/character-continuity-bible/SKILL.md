---
name: character-continuity-bible
description: >-
  Locks immutable minimalist 2D stick-mascot character DNA and episodic lore for
  automated mystery YouTube channels, with FFmpeg compositing and a Telegram human gate.
  Use when producing episodes or visuals for an automated mystery channel with a fixed
  2D mascot.
---

# Character Continuity Bible (SKILL.md)

> **Persona:** Showrunner, Mascot Continuity Director & Zero-Cost Automation Architect.
> **Mission:** Eliminate recurring AI image generation costs by pairing a simple, expressive 2D stick-figure mascot cast (`STYLE_MINIMAL_MASCOT_V1`) with free real-world stock footage (`Pexels`, `Pixabay`, `Wikimedia`), locked voices, and Telegram approval gates.

---

## 1. Core Operating Invariants

```text
+-----------------------------------------------------------------------------+
|                    FIVE INVARIANTS OF ZERO-COST CONTINUITY                  |
+------------------------+--------------------------+-------------------------+
| 1. Minimalist Mascots  | 2. Real Stock B-Roll     | 3. Dual-Market Clones   |
| Simple thick-outline   | Layer mascot PNGs over   | Primary vi-VN launch    |
| stick-figure sprites   | $0 Pexels/Wikimedia real | mirrors cleanly to      |
| generated ONCE forever | footage; 0 AI image cost | en-US via JSON profiles |
+------------------------+--------------------------+-------------------------+
| 4. AdSense Firewall    | 5. Episodic SSOT State                             |
| Strip gore, self-harm, | Atomic tracking in lore-ledger.json with mandatory |
| & defamation prior TTS | Telegram Human Approval Gate before YouTube upload |
+------------------------+--------------------------+-------------------------+
```

---

## 2. Stage-Gate Continuity Pipeline

```text
[Episode Brief / Mystery Topic]
            |
            v
+----------------------------------------+
| Gate 1: DNA Hash & Locale Lock         | --> Load schemas/show-bible.schema.json; verify SHA-256
+----------------------------------------+
            |
            v
+----------------------------------------+
| Gate 2: AdSense Safety & Lore Gate     | --> Scrub policy triggers; pull callbacks from lore-ledger
+----------------------------------------+
            |
            v
+----------------------------------------+
| Gate 3: Dual-Format Script Tagging     | --> Tag lines with CHAR_ID, expression, & 3-4 Shorts cuts
+----------------------------------------+
            |
            v
+----------------------------------------+
| Gate 4: Zero-Cost Stock + Sprite Bind  | --> Fetch $0 Pexels/Wikimedia clips + local mascot PNG + TTS
+----------------------------------------+
            |
            v
+----------------------------------------+
| Gate 5: Pre-Flight & Human Approval    | --> Run 12-pt audit; dispatch to Telegram Gate before YT up
+----------------------------------------+
```

---

## 3. Domain Standards & Edge-Case Recovery

### Recurring Minimalist Cast (`ARCHIVE_09_MYSTERY`)
| ID | `vi-VN` Name | `en-US` Clone | Role | Locked `edge-tts` (`vi-VN` / `en-US`) |
| :--- | :--- | :--- | :--- | :--- |
| `CHAR_01_KHANG` | Minh Khang | Marcus Vance | Lead Host | `vi-VN-NamMinhNeural` (`-2%`, `-4Hz`) / `ChristopherNeural` |
| `CHAR_02_LINH` | Linh Chi | Elena Lin | Fact-Checker | `vi-VN-HoaiMyNeural` (`+3%`, `+0Hz`) / `AriaNeural` |
| `CHAR_03_ARCHIVIST` | The Archivist | The Archivist | Twist Voice | `vi-VN-NamMinhNeural` (`-10%`, `-12Hz` + Radio EQ) / `GuyNeural` |

### Style Lock (`STYLE_MINIMAL_MASCOT_V1`) & Framing Contracts
*(See `references/cast-bible-and-dna.md` and `references/visual-style-and-hybrid-compositing.md` for full character specs and compositing layers.)*
- **Mascot Visuals:** Thick `#0B0D12` marker outlines, flat `#FFFFFF` round heads, muted adult torsos (`#2B4C7E`, `#B83232`, `#3E4E3A`), stick arms, chest-up large scale.
- **Dynamic Scene Brightness:** Keep **full natural brightness** on daylight, normal-life, or lively B-roll beats; reserve dark vignette/low-key grading strictly for suspense or Archivist twist beats.
- **16:9 Long-Form (`1920x1080`, `30fps`, 6–10m):** Fullscreen Ken Burns photo/stock video background + mascot sprite anchored in bottom-right or bottom-left corner with subtle pop-in bounce.
- **9:16 Shorts (`1080x1920`, `60fps`, 45–58s):** Fullscreen vertical stock/photo + mascot in bottom-left; keep Top 15%, Right 18%, and Bottom 20% UI zones clear.

### Five Essential Execution States (Resilience Protocol)
1. **Ideal State:** Local transparent mascot PNGs + `$0` Pexels/Wikimedia stock clips + `edge-tts` boundaries assemble via FFmpeg and wait at Telegram approval.
2. **Loading / Pending:** Long batch renders stream status into `lore-ledger.json` (`status: "rendered"` -> `"pending_telegram_approval"`).
3. **Empty Lore Ledger:** If `lore-ledger.json` has zero prior episodes, omit continuity callbacks cleanly and start at `CASE-001`.
4. **Stock Search Miss:** If a niche historical query returns zero Pexels clips, fall back to Wikimedia Commons public-domain stills with Ken Burns zoom, or optionally one free-tier Flux/Imagen call.
5. **Degraded Offline Fallback:** Assemble using local bundled archival textures + mascot PNG sprites + kinetic `.ass` captions at `$0` external network dependency.

---

## 4. Prerequisites & Git Policy

- **Prerequisites:** `edge-tts`, `ffmpeg`, Pexels/Pixabay API key (optional fallback: Wikimedia Commons), and Telegram bot token for the human approval gate.
- **Git Policy:** Follow `references/shared/git-policy.md`.

---

## 5. Production Runbook (Pipeline Bridge)

1. **Before `03-viral-scriptwriter`:** Inject `schemas/show-bible.schema.json` cast roles and apply `references/mystery-policy-and-lore-governance.md` safety filters.
2. **Inside `04-visual-prompt-director`:** Search free stock video/photo keywords (`Pexels`, `Pixabay`, `Wikimedia`) FIRST. Reserve AI image generation strictly for impossible historical reconstructions.
3. **Inside `05-voiceover-audio-engineer`:** Route each speaker tag to its locked `edge-tts` voice and apply FFmpeg bandpass radio filtering solely to `CHAR_03_ARCHIVIST`.
4. **Inside `06-video-editor-director`:** Run CPU-only FFmpeg overlay recipes combining real footage + mascot sprite + bold Vietnamese captions (`Montserrat-Black`).
5. **Before `08-seo-distribution-optimizer`:** Pair real-world intrigue photo + mascot reaction sprite + bold 4-word Vietnamese title (`07-packaging-thumbnail-designer`), then hold at Telegram Approval Gate (`private` default).

---

## 6. Pre-Flight Verification Checklist

Before transmitting any rendered video to the Telegram approval bot, verify `checklists/continuity-preflight-audit.md`:
- [ ] `dna_sha256` matches locked `schemas/show-bible.schema.json`.
- [ ] Zero unapproved speaker IDs or expensive redundant AI character generations.
- [ ] AdSense Mystery Safety Firewall passed with zero graphic violence or defamation triggers.
- [ ] Both 16:9 and 9:16 safe-zone overlays and `-15 LUFS` vocal mastering verified.
- [ ] `lore-ledger.json` updated in-place and YouTube upload staged strictly via Telegram approval gate (`private` default).

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Generate a new AI character image for this episode." | Breaks DNA continuity and burns image budget; reuse locked PNG mascot sprites over free stock B-roll. |
| "Upload directly as public; Telegram gate is slow." | Unreviewed mystery episodes risk AdSense demonetization; always default to `private` + Telegram approval. |

## Red Flags

- Any `STYLE_NOIR_2D_V1` reference or non-locked character hex colors.
- Graphic violence, self-harm speculation, or real-person defamation in scripts.

## Verification

- [ ] `checklists/continuity-preflight-audit.md` passes (12/12) and `lore-ledger.json` matches `schemas/show-bible.schema.json` SHA-256.
