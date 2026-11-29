# Visual Prompt Quality Audit Checklist

- [ ] **Aspect Ratio Correctness:** All vertical prompts explicitly declare `--ar 9:16`.
- [ ] **Resolution & Clarity:** Prompts avoid blur, AI artifacts, extra fingers, or nonsensical background text.
- [ ] **Cohesive Aesthetic:** Does scene 1 look like it belongs in the same movie/channel as scene 5?
- [ ] **Safe-Zone Compliance:** Main subjects and action are centered; nothing vital sits in bottom 20% (UI caption zone) or right 18% (interaction buttons).
- [ ] **Model Specificity:** Prompts use syntax tailored to the target engine (Midjourney flags vs. Flux natural phrasing).
