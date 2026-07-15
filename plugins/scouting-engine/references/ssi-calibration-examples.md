# SSI v4.0 Calibration

The former SSI v3.0 worked examples in this file are **invalid** under SSI v4.0 — they used the retired 8-dimension-per-thesis point rubric, free 0–20 scoring, confidence multiplied into the score, and a formula-driven tier. v4.0 scores differently, so those numbers do not transfer. Calibrate against the **live, dated v4.0 scorecards in Notion** (named below), not against static examples in this file.

## How to calibrate under v4.0 anchors

1. **One active thesis.** Decide GAO or VSRAI first and score only that rubric. Never compose or average the two.
2. **Anchor, don't interpolate.** For each of the eight dimensions, pick the single highest anchor — **0%, 25%, 50%, 75%, or 100%** — whose *Required evidence* is actually met. If you cannot cite the evidence, you cannot claim the anchor. There is no 60% and no "18/20".
3. **Contribution = weight × anchor%.** Read the anchor tables in `ssi-governed-agentic.md` (GAO) and `ssi-vertical-sor.md` (VSRAI). **Thesis Score = sum of the eight contributions** (0–100).
4. **Confidence is separate.** Set Evidence Confidence (High/Medium/Low) from how well the evidence is *known* — never multiply it into the score. Company-reported traction stays company-reported until independently corroborated.
5. **Falsifier overrides the number.** A Triggered falsifier routes to Pass/Kill regardless of score; Unresolved or Low confidence routes to Diligence regardless of score.
6. **Decision Priority comes from the matrix**, not the number alone (see the decision matrix in `SKILL.md`).

**Anchor-selection discipline (the usual calibration errors):**

- Weak or thin public evidence is **uncertainty, not a low anchor** for a proven capability — but you may only claim an anchor you can evidence. When the capability is genuinely unobservable, anchor conservatively **and** set confidence Low (→ Diligence), rather than guessing a middle anchor.
- Pilot ≠ production. "Paid pilot" and "named production buyer with renewal" are different anchors on the traction dimensions — hold the line.
- Read-only or content-generation VSRAI anchors at **0%** on write-back, however polished the product.
- A demo or advisory guardrail is **25%** on GAO runtime control, not 50% — 50% requires constraining a real action in a pilot.
- Adjacent GAO (generic eval / observability / dashboards without cross-stack runtime ownership) will cap low on runtime control and technical defensibility; that is expected, not a scoring error.

## Live calibration reference set (Notion, tagged `SSI v4.0 — 2026-07-15`)

Use these calibrated scorecards as the reference set. Each was scored on the v4.0 anchor rubric on 2026-07-15 and lives as a dated row in the live Scorecards DB (`8104b7df-74ed-4b8a-9ceb-0601f2480a0e`). Open the actual row to read its per-dimension anchors, Evidence Notes, confidence, falsifier state, and Decision Priority — do not rely on remembered numbers, and do not reproduce anchors from memory here.

**GAO reference scorecards**

- LatticeFlow AI
- Deeploy
- Mindgard
- Flank AI

**VSRAI reference scorecards**

- TORTUS
- Auxilius.ai
- Myriad AI
- Better Medicine

When scoring a new company, pull the two or three reference scorecards closest in thesis, stage, and evidence profile, and check your anchor choices against how those live rows were anchored for the same dimensions. This keeps anchoring consistent across runs without hardcoding numbers into the plugin.

> No scores or anchors for the reference companies are inlined in this file on purpose — the live Notion rows are the single source of truth, and copying numbers here would let them drift. Read them in Notion.
