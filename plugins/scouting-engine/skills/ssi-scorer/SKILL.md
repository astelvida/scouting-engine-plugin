---
name: ssi-scorer
description: "Scores one European AI startup against a single active thesis, GAO (Governed Agentic Ops) or VSRAI (Vertical System-of-Record AI), using the SSI v4.0 anchor rubric: each of eight dimensions is set to a 0/25/50/75/100 percent anchor, contribution equals weight times anchor percent, and the Thesis Score is the sum of the eight. Keeps Evidence Confidence, three-state Falsifier Status, and Risk Overlays separate from the number, then derives a Decision Priority of P0, P1, P2, P3, or Diligence from the decision matrix. Writes a new dated row to the live Scorecards database and never overwrites history. Use when the user says score a company, run SSI, re-score, batch score, assign a decision priority, deep-dive a company, or asks how a company rates against a thesis."
---

# SSI v4.0 — Startup Signal Index Scoring Engine

Scores a company against **one active thesis** on the SSI v4.0 anchor rubric, records Evidence Confidence, Falsifier Status, and Risk Overlays as separate fields, and derives a Decision Priority from the decision matrix. Every scoring pass is a **new dated row** in the live Scorecards database — history is never overwritten.

Before scoring, read the anchor tables (the full tables live in the references, not here):

- GAO anchor rubric: `${CLAUDE_PLUGIN_ROOT}/references/ssi-governed-agentic.md`
- VSRAI anchor rubric: `${CLAUDE_PLUGIN_ROOT}/references/ssi-vertical-sor.md`
- Pipeline card format: `${CLAUDE_PLUGIN_ROOT}/references/pipeline-card.md`
- Calibration method + live reference set: `${CLAUDE_PLUGIN_ROOT}/references/ssi-calibration-examples.md`

---

## Core method (SSI v4.0)

1. **Score the active thesis only.** A company carries exactly one active thesis, GAO **or** VSRAI. Never compose or average the two rubrics. If a company plausibly fits both, pick the thesis under which the strongest operational evidence sits, score that one, and note the secondary fit in the Evidence Notes — do not produce a blended number.
2. **Anchor selection.** For each of the eight dimensions, choose exactly one reproducible anchor: **0%, 25%, 50%, 75%, or 100%**. Do not interpolate (no 60%, no "18/20"). Pick the highest anchor whose evidence requirement is actually met.
3. **Contribution = dimension weight × anchor %.**
4. **Thesis Score = sum of the eight contributions**, on a 0–100 scale. Do not mechanically convert a legacy v3.0 score into a v4.0 score — re-anchor from evidence.
5. **Evidence Notes** must, per dimension, name the evidence that supports the selected anchor and state the unresolved facts that keep it from the next anchor up.

A high score built on weak evidence is a **Diligence** case, not a lower-quality company — see the decision matrix. A **triggered falsifier overrides the number** regardless of how high the score is.

---

## Evidence Confidence (separate from the score — never multiply it in)

Evidence Confidence describes how well the evidence is *known*, not how good the company is. It is a standalone scorecard field and must **never** be multiplied into the Thesis Score.

| Confidence | Standard |
|---|---|
| **High** | Current primary or company evidence plus independent corroboration; material architecture, deployment, and buyer claims verified. |
| **Medium** | Two or more credible sources with no major contradiction; one or more load-bearing claims still unverified. |
| **Low** | Company-only, stale, or indirect evidence; material technical, customer, or economic claims unresolved. |

Record company-reported traction **as company-reported** until independently corroborated. Source-age freshness (Verified / Refresh due / Stale) feeds this coverage judgement but does not replace it.

---

## Falsifier Status (three-state — overrides the score)

Set exactly one:

- **Clear** — no thesis-breaking condition is present on the evidence.
- **Unresolved** — a potential thesis-breaker exists but cannot yet be confirmed or dismissed.
- **Triggered** — a thesis-breaking condition is confirmed. The number is overridden; the decision is Pass or Kill.

When Unresolved or Triggered, name the reason using the Risk / Pass Reason vocabulary: `Wrapper / No Moat`, `Consulting-as-Software`, `Read-only integration`, `No domain pedigree`, `Too Early`, `Geographic Misfit`, `Commoditization Risk`, `Founder Concerns`, `Market Too Small`, `Acquired / Dead`, `Calendar-only urgency`, `Single-model architecture`, `Off-thesis`.

---

## Risk Overlays (bounded set)

Attach any that apply. Overlays flag structural risk that the anchors alone can under-weight; they do not change the Thesis Score.

`Incumbent dependency` · `Implementation burden` · `Customer concentration` · `Regulatory pathway` · `Gross-margin risk` · `Financing risk`

---

## Decision matrix → Decision Priority

Apply top-down; the first matching row wins.

| Condition | Decision Priority |
|---|---|
| Falsifier **Triggered** | **Pass or Kill** — document the reason |
| Falsifier **Unresolved** | **Diligence** |
| Evidence Confidence **Low** | **Diligence** (regardless of score) |
| Clear + High/Medium confidence + score **80–100** | **P0** |
| Clear + High/Medium confidence + score **65–79** | **P1** |
| Clear + High/Medium confidence + score **50–64** | **P2** |
| Clear + High/Medium confidence + score **< 50** | **P3 / Pass** |

A high score never overrides a Low-confidence or Unresolved-falsifier state — those route to Diligence even at 85+.

---

## Required scorecard fields (every scored record)

Populate all of these when writing a Scorecard row:

- **Company** (relation to the live Companies DB)
- **Active Thesis** — `GAO` or `VSRAI`
- **Thesis Score** — number 0–100 (sum of the eight contributions)
- **Evidence Confidence** — `High` / `Medium` / `Low`
- **Evidence Notes** — per-dimension anchor evidence + unresolved facts
- **Falsifier Status** — `Clear` / `Unresolved` / `Triggered`
- **Risk Overlays** — any of the six that apply
- **Risk / Pass Reason** — set when Falsifier is Unresolved/Triggered or the decision is Pass
- **Decision Priority** — `P0` / `P1` / `P2` / `P3` / `Diligence`
- **Rubric Version** — the text `SSI v4.0`
- **Date scored** — the run date
- **Sources** — relation to the Sources / Evidence DB rows that back the anchors

An unscored diligence worksheet (no Thesis Score assigned) must state **why** no score was given.

---

## Write target — live Scorecards DB (never overwrite history)

Write to the live Scorecards database **`8104b7df-74ed-4b8a-9ceb-0601f2480a0e`**. Each scoring pass creates a **new dated row** — never edit or overwrite a prior scorecard. A re-score is a new row with a new Date scored; the delta lives in the Evidence Notes.

The live pipeline chain is: **Sources / Evidence → Signals → Companies → Scorecards → Decisions.** Relevant IDs:

- Scorecards — `8104b7df-74ed-4b8a-9ceb-0601f2480a0e` (write target)
- Companies — `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16` (Company relation; one active thesis per company)
- Sources / Evidence — `5c57c5ea-e639-460f-87f1-a2359800a6ba` (Sources relation; one dated row per load-bearing claim)
- Decisions — `196187b0-197c-4390-b0b3-c15f889b4b28` (a Decision needs a Next step + Next review)

Minimum record rules:

- No Scorecard without **sources, eight anchors, an Evidence Confidence, and a Falsifier Status**.
- No Company without a supporting Signal and Evidence.
- Weak public evidence creates **uncertainty (Low confidence / Diligence)**, not negative evidence — do not down-score for thin sourcing; route to Diligence instead.
- On any Notion update, add a comment after the title in the form `@now - p-[the changes made]`.

Before writing, confirm the plan with the user; then create the new dated Scorecard row and link its Company and Sources relations.

---

## Input handling

- `score [company]` or `/score [company]` → single-company scoring.
- `score [company] as GAO` / `as VSRAI` → force the active thesis.
- `batch score` / `score all researching` → pull companies with Status board = `Researching` from the Companies DB and score each.
- A Notion page ID → pull that record directly.

Gather evidence from the Company record, its linked Signals and Sources, and current web / GitHub / company-doc / procurement searches. Tag every load-bearing claim with a source URL and a date, and log it to the Sources / Evidence DB as a dated row before it backs an anchor.

---

## Execution flow (single company)

1. **Assign the active thesis** — GAO or VSRAI, with a one-line reason. Find signals before reading the homepage; the homepage is marketing.
2. **Check the Companies DB** for an existing record (match on domain, then company name, then LinkedIn/website). If it exists, you will add a new Scorecard row — do not edit prior scorecards. If genuinely ambiguous, ask the user.
3. **Gather and date evidence** — one Sources / Evidence row per load-bearing claim, each with URL, source date, and freshness.
4. **Anchor each of the eight dimensions** — select 0/25/50/75/100%, compute `weight × anchor%`, and write the per-dimension Evidence Note (what proves the anchor; what is unresolved). If a dimension has no evidence, anchor it at 0% and say what is missing — do not estimate.
5. **Sum** the eight contributions → Thesis Score.
6. **Set Evidence Confidence** (High/Medium/Low) from evidence coverage — separately, never multiplied in.
7. **Set Falsifier Status** (Clear/Unresolved/Triggered); name the Risk / Pass Reason if not Clear.
8. **Attach Risk Overlays** that apply.
9. **Derive Decision Priority** from the decision matrix (a Triggered falsifier or Low confidence or Unresolved falsifier overrides the number).
10. **Present** the result (format below), then, on user confirmation, write a **new dated Scorecard row** to `8104b7df-74ed-4b8a-9ceb-0601f2480a0e` with all required fields and the Company/Sources relations, and add the `@now - p-…` comment.

---

## Output format (single company)

Present this before writing to Notion:

```
## SSI v4.0 — [Company]
Active thesis: GAO | VSRAI   (one-line reason)
Thesis Score: [X]/100   (sum of eight anchor contributions)
Evidence Confidence: High | Medium | Low
Falsifier Status: Clear | Unresolved | Triggered   (Risk/Pass Reason if not Clear)
Risk Overlays: [list or none]
Decision Priority: P0 | P1 | P2 | P3 | Diligence   (per decision matrix)

Anchor breakdown (weight × anchor% = contribution):
[Dimension]: [anchor%] × [weight] = [contribution] — [what proves this anchor; what is unresolved] (source: [URL], date: YYYY-MM-DD)
... (eight dimensions)

Conviction signal: [single strongest piece of evidence]
Unresolved / missing: [the load-bearing gap that would move confidence or the falsifier]

Rubric Version: SSI v4.0   |   Date scored: YYYY-MM-DD
```

---

## Batch scoring ("batch score" / "score all researching")

1. Pull companies with Status board = `Researching` from the Companies DB.
2. For each, check for an existing record (new Scorecard row vs. first score).
3. Score each sequentially through the execution flow above.
4. Present a summary table before any writes:
   `| Company | Active thesis | Thesis Score | Confidence | Falsifier | Decision Priority | Conviction signal |`
5. Write all rows only after user confirmation — one new dated Scorecard row per company, never overwriting history.
