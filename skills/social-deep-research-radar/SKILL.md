---
name: social-deep-research-radar
description: >-
  Proactive multi-source social and technical trend radar (last 30 days) across GitHub,
  Hacker News, Reddit, X, YouTube, and TikTok, ending in Adopt/Trial/Watch/Skip
  verdicts. Use when researching a topic, tool, or emerging trend across recent
  practitioner discussions.
---

# Social & Tech Deep Research Radar (SKILL.md)

Proactively investigates any topic, tool, or emerging trend across the last 30 days of practitioner discussions and open-source releases — delivering verified, hype-free intelligence rather than outdated summaries.

---

## 1. Core Operating Philosophy (5 Laws of Signal-Driven Research)

1. **Recency-Anchored (Last 30 Days First):** Prioritize developments, releases, benchmarks, and community sentiment from the last 30 days; explicitly date every claim and source.
2. **Multi-Source Triangulation:** Never rely on a single platform or hype thread. Cross-check across at least 3 independent source classes: (a) Code/Releases (`GitHub`), (b) Technical Practitioners (`Hacker News`, `Reddit`), and (c) Creator/Market Signal (`YouTube`, `TikTok`, `X`).
3. **Hype vs. Reality Filter:** Separate viral marketing demos from verified practitioner reports (real bugs, latency, pricing, lock-in, maintenance status).
4. **Live Repo Verification:** Verify every surfaced GitHub repository via `gh repo view` / `gh search repos` (stars, recent push date, license, open issues) before recommending adoption.
5. **Decision-Ready Output:** End every research brief with concrete `Adopt / Trial / Watch / Skip` verdicts tailored to the user's stack.

---

## 2. Four-Stage Research Radar Pipeline

```text
[Research Topic / Question]
             │
             ▼
┌────────────────────────────────────────────────────────┐
│ Stage 1: Query Fan-Out (Parallel Multi-Platform)       │ ── GitHub (gh) + Web (Reddit, HN, X, YT, TikTok)
└────────────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────┐
│ Stage 2: Source Triage & Repo Verification             │ ── Check stars, recency, license, real user feedback
└────────────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────┐
│ Stage 3: Consensus vs. Contrarian Synthesis            │ ── Extract agreement, controversies, gotchas, benchmarks
└────────────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────┐
│ Stage 4: Actionable Radar Brief & Knowledge Handoff    │ ── BLUF, Ranked Table, Adopt/Skip Verdicts, Next Actions
└────────────────────────────────────────────────────────┘
```

---

## 3. Standard Radar Briefing Format

1. **Executive BLUF (2–3 sentences):** What actually changed in the last 30 days and why it matters.
2. **Top Verified Repos, Tools & Releases Table:** `Name | Source | Stars / Traction | What's New | Verdict (Adopt/Trial/Watch/Skip)`.
3. **Practitioner Consensus vs. Real Gotchas:** What works in production vs. recurring complaints/limitations reported on Reddit/HN/GitHub Issues.
4. **Recommended Next Actions:** Exact commands, links to inspect deeper (handoff to `social-link-knowledge-extractor` for deep video breakdowns or `meta-skill-synthesizer` for skill forging).

### Example Commands & Radar Brief
```bash
gh search repos "<topic>" --sort stars --limit 10 --json fullName,stargazersCount,pushedAt,licenseInfo
gh repo view <owner/repo> --json description,stargazerCount,pushedAt,licenseInfo,issues
```
- **Example BLUF:** "In the last 30 days, practitioners converged on `<tool>` (`owner/repo`, MIT, pushed 2 days ago) for X, while flagging Y latency gotcha on Windows."
- **Verdict:** `Trial` on non-critical paths; `Watch` for v2 stability.

---

## 4. Constraints & Guardrails

- **Zero Uncited Claims:** Every metric, benchmark, or trend claim must cite its source and approximate date.
- **No Auth/CAPTCHA Bypass:** Use public search, `gh` CLI, and sanctioned APIs only; never bypass login walls or anti-bot gates.
- **Git Policy:** Follow `references/shared/git-policy.md`.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Summarize from memory; this tool hasn't changed." | Tooling ecosystems shift monthly; verify last-30-day releases and `gh repo view`. |
| "Trust the viral X/TikTok thread alone." | Cross-check across at least 3 source classes (GitHub + HN/Reddit + Creator signal). |

## Red Flags

- Citing repos or star counts without live `gh repo view` / search verification.
- Missing `Adopt / Trial / Watch / Skip` verdicts or source dates.

## Verification

See `checklists/research-radar-audit.md` before delivering any research brief.
