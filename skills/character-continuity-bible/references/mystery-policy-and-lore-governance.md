# Mystery Narrative Structure, AdSense Safety Firewall & Lore Governance

High retention in mystery storytelling demands tight structural pacing, zero demonetization triggers, and disciplined cross-episode continuity.

---

## 1. 5-Act Long-Form Case Blueprint (6–10 Minutes)

| Act & Time Window | Active Lead | Narrative Function | Retention / Pattern Interrupt Rule |
| :--- | :--- | :--- | :--- |
| **Act I: Cold Open Paradox** (`0:00 - 0:35`) | `CHAR_01_KHANG` | Drop directly into the single most impossible physical detail or time anomaly. Zero channel intro. | Switch evidence cut every `2.5s` max; open an unresolved primary mystery loop. |
| **Act II: Archival Timeline** (`0:35 - 2:30`) | `CHAR_01_KHANG` | Ground the date, geography, and official consensus narrative over `BG_01_ARCHIVE_DESK`. | Insert timestamp card graphic and archival map zoom at `01:30`. |
| **Act III: Forensic Breakdown** (`2:30 - 5:15`) | `CHAR_02_LINH` | Dismantle the official timeline step by step using physical evidence over `BG_02_EVIDENCE_WALL`. | Alternate `CHAR_01` and `CHAR_02` dialogue every `40s`; introduce two competing hypotheses. |
| **Act IV: The Archivist Twist** (`5:15 - 7:45`) | `CHAR_03_ARCHIVIST` | Reveal suppressed log, declassified memo, or eyewitness recording over `BG_03_TAPE_VAULT`. | Trigger audio shift (bandpass radio filter + tape static) to re-capture mid-video retention dip. |
| **Act V: Enigma & Next Breadcrumb** (`7:45 - 8:45`) | `CHAR_01_KHANG` | Summarize unresolved facts without fabricating closure; drop teaser callback for next `CASE-ID`. | End on a high-engagement binary question prompting viewer comments. |

---

## 2. Long-to-Shorts Extraction Matrix (1 Long-Form -> 3–4 Shorts)

Never re-write Shorts from scratch after finishing a long-form script. Design 4 self-contained 45–58 second slices directly inside the master episode outline:

1. **Short A — The Impossible Opening Hook (`45s`):** Condenses Act I paradox into a standalone cliffhanger ending with `"Full breakdown in pinned video."`
2. **Short B — The Forensic Contradiction (`50s`):** Extracts `CHAR_02_LINH` isolating the single physical clue that disproves the official cover story.
3. **Short C — The Vault Tape Reveal (`52s`):** Showcases `CHAR_03_ARCHIVIST` delivering the chilling Act IV recording fragment in vertical 9:16 framing.
4. **Short D — Theory Showdown (`45s`):** Presents Theory 1 vs. Theory 2 side by side and invites viewers to vote in comments (`CHAR_01` + `CHAR_02` rapid back-and-forth).

---

## 3. YouTube AdSense Mystery Safety Firewall

Graphic true-crime phrasing triggers automatic yellow-icon demonetization (`Limited Ads`) or age-restriction flags. Every generated `vi-VN` or `en-US` script MUST pass through this deterministic substitution filter before TTS rendering:

| High-Risk Trigger Concept | Policy Risk | Compliant Investigative Substitute |
| :--- | :--- | :--- |
| Graphic injury, blood splatter, mutilation | Graphic violence / shock | Describe forensic markers clinically: *"unexplained trace evidence"*, *"damaged clothing fibers"*, *"forensic anomaly"* |
| Self-harm or suicide speculation | Strict YouTube Community Strike | Frame strictly around *"unexplained disappearance"*, *"abrupt loss of contact"*, or omit entirely if central |
| Accusing living private individuals of crime | Defamation / Harassment | Reference only verified public historical records, anonymized identifiers (`Witness K`), or documented official proceedings |
| Medical diagnosis / dangerous cures | Medical misinformation | Attribute claims explicitly to *"archived 1970s case notes"* and add standard historical disclaimer |
| Explicit weapon execution mechanics | Advertiser-unfriendly content | Refer to *"ballistic discrepancies"* or *"unaccounted forensic timing"* without graphic reenactment visuals |

> [!WARNING]
> Visual prompts and mascot compositions under `STYLE_MINIMAL_MASCOT_V1` must NEVER depict blood pools, corpses, firearms pointed at heads, or distressed minors. Represent danger symbolically via shadows, empty shoes, overturned coffee cups, cracked eyeglasses, or red evidence pins.

---

## 4. Episodic Lore & Human-in-the-Loop Governance

Inspired by `phase-state-governor` single-source-of-truth discipline:
1. **Lore Ledger Sync:** After generating an episode package, register its `case_id`, featured characters, and `continuity_callbacks` in `lore-ledger.json` (modeled on `schemas/lore-ledger.template.json`).
2. **Immutable Status Progression:**
   `draft` -> `rendered` -> `pending_telegram_approval` -> `approved` -> `published`
3. **Mandatory Human Gate:** Automated YouTube upload pipelines MUST halt at `pending_telegram_approval` until an explicit Telegram callback (`Approve` / `Reject`) from the channel owner updates status to `approved`. Uploaded videos default to YouTube `privacyStatus: "private"` for final manual scheduling.
