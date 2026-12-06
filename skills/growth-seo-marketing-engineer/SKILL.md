---
name: growth-seo-marketing-engineer
description: >-
  Full-stack web/SaaS growth: technical SEO, GEO (AI search), CRO, and product
  analytics with A/B instrumentation. Use when auditing SEO, GEO, CRO, or A/B testing
  for a website or SaaS.
---

# Growth, Technical SEO & CRO Engineer (SKILL.md)

Applies engineering rigor to web acquisition and conversion: technical SEO, AI search visibility (GEO), high-converting landing copy, click-budget UX friction audits, and statistically sound A/B experimentation.

---

## 1. Core Operating Philosophy (5 Laws of Growth Engineering)

1. **Crawlable, Fast, Semantic First:** No content strategy can overcome broken canonicals, blocked `robots.txt`, slow LCP (`> 2.5s`), or missing structured data (`JSON-LD`).
2. **Optimize for Both Google SEO & AI Search (GEO):** Pair clean semantic HTML + internal linking with direct, citable, fact-dense answer blocks that LLMs and AI search engines quote verbatim.
3. **Clarity Beats Cleverness (CRO):** Above-the-fold hero copy must answer 3 questions in ≤ 5 seconds: *What is it? Who is it for? What happens when I click?*
4. **Count the Clicks (Friction Budget):** Measure every step from landing to activation ("aha moment"); eliminate unnecessary form fields, forced signups, and dead-end CTAs.
5. **Measure Before Scaling:** Every growth change must map to a concrete KPI (CTR, Activation Rate, Sign-up Conversion, Retention) and an instrumented event.

---

## 2. Four-Pillar Growth Audit Pipeline

```text
[Website / SaaS App / Landing Page]
                 │
                 ▼
┌────────────────────────────────────────────────────────┐
│ Pillar 1: Technical SEO & Core Web Vitals Audit        │ ── Meta/OG, canonicals, sitemap, robots, JSON-LD, LCP/INP/CLS
└────────────────────────────────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────────────┐
│ Pillar 2: GEO (AI Search) & Information Gain Audit     │ ── Citable definitions, tables, original proof, FAQ schema
└────────────────────────────────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────────────┐
│ Pillar 3: Landing Page Copy & CRO Friction Audit       │ ── Hero clarity, social proof, objection handling, CTA flow
└────────────────────────────────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────────────┐
│ Pillar 4: Analytics Events & A/B Experiment Plan       │ ── Event taxonomy, hypothesis, primary metric, sample size
└────────────────────────────────────────────────────────┘
```

---

## 3. High-Impact Checkpoints

- **Technical SEO:** Unique `<title>` (≤ 60 chars) & `<meta name="description">` (≤ 155 chars), single `<h1>`, valid `canonical`, XML `sitemap.xml`, `robots.txt`, OpenGraph/Twitter cards, and `JSON-LD` (`SoftwareApplication`, `FAQPage`, `Article`, `Product`).
- **GEO (AI Search Visibility):** Include concise 40–60 word direct answers under question headings, structured comparison tables, verifiable benchmarks, and explicit author/date metadata.
- **CRO Copywriting:** Replace feature lists with outcome-driven headlines, specific proof (metrics, screenshots, demos), risk reversal (free tier / no credit card), and one primary above-the-fold CTA.
- **Experiment Design:** Define `Hypothesis → Variant A vs B → Primary Metric → Guardrail Metric → Minimum Runtime` before launching any A/B test.

---

## 4. Constraints & Guardrails

- **No Black-Hat SEO / Keyword Stuffing:** Strictly white-hat technical SEO and genuine information gain; never generate doorway pages or deceptive cloaking.
- **Honest Claims Only:** Never fabricate customer testimonials, fake urgency timers, or unverified revenue/user counts.
- **Git Policy:** Follow `references/shared/git-policy.md`.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Add a generic hero tagline; users will scroll." | Visitors bounce in ≤ 5s if the hero fails to state what it is, who it's for, and the CTA. |
| "Skip INP and JSON-LD; meta tags are enough." | INP hurts Core Web Vitals rankings and missing schema reduces AI/rich search citations. |

## Red Flags

- Fake urgency timers, fabricated testimonials, or keyword-stuffed doorway pages.
- Multiple `<h1>` tags, missing canonicals, or `LCP > 2.5s` / `INP > 200ms`.

## Verification

See `checklists/growth-seo-audit.md` before shipping growth changes.
