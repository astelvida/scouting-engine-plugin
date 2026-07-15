# Pipeline Card Template

Use this format for every company added to a run output. Every field must have a source and date. Separate FACT / INFERENCE / SPECULATION. Scoring fields follow **SSI v4.0** (anchor-based; confidence, falsifier, overlays, and decision are separate from the Thesis Score).

---

```
## [COMPANY NAME]

**HQ:** [City, Country]
**Founded:** [Year]
**Sector:** [From taxonomy — e.g., AI Governance, Vertical AI — Healthcare]
**Stage:** [Pre-Seed / Seed / Series A / Series B / Series C+ / Acquired / Unknown]
**Headcount:** [N or estimate + source]
**Active Thesis:** [GAO — Governed Agentic Ops / VSRAI — Vertical SoR AI]   (exactly one)

**One-liner:** [What they do in <15 words. No jargon.]

### Scoring (SSI v4.0)
**Thesis Score:** [N/100]   (sum of eight anchor contributions on the active-thesis rubric)
**Evidence Confidence:** [High / Medium / Low]   (separate from the score — never multiplied in)
**Falsifier Status:** [Clear / Unresolved / Triggered]   (+ Risk/Pass Reason if not Clear)
**Risk Overlays:** [Incumbent dependency / Implementation burden / Customer concentration / Regulatory pathway / Gross-margin risk / Financing risk — any that apply, or none]
**Decision Priority:** [P0 / P1 / P2 / P3 / Diligence]   (from the decision matrix; Diligence when Low confidence OR Unresolved falsifier, regardless of score)
**Rubric Version:** SSI v4.0
**Date scored:** [YYYY-MM-DD]

### Anchors (with sources and dates)
| Dimension | Anchor % | Weight | Contribution | Evidence (what proves the anchor; what is unresolved) | Source | Date |
|---|---:|---:|---:|---|---|---|
| [Dimension 1] | [0/25/50/75/100] | [W] | [W×%] | [Specific evidence + unresolved fact] | [URL] | [YYYY-MM-DD] |
| [Dimension 2] | [0/25/50/75/100] | [W] | [W×%] | [Specific evidence + unresolved fact] | [URL] | [YYYY-MM-DD] |
| ... | ... | ... | ... | ... | ... | ... |
| **Thesis Score** |  |  | **[N/100]** |  |  |  |

### Key Signal
[Single most important recent development. One sentence with source + date.]

### Funding
**Last Known Raise:** [Amount, Stage, Date, Lead Investor]
**Total Raised:** [Amount]
**Key Investors:** [Names]
**Est. Next Round:** [Amount, Timeline — SPECULATION]

### Team
**Founders:** [Names + 1-line backgrounds]
**Notable Hires:** [Recent senior hires relevant to thesis]
**Domain Expert Ratio:** [% of team with regulated industry background — INFERENCE if estimated]

### Discovery Path
**How found:** [Which scan channel surfaced this company — regscan / ghscan / procscan / talentscan / eventscan / grantscan / spinoutscan / manual]
**Original signal:** [The first thing that caught attention]
**Cross-references:** [Other channels where the company appeared]

### Verdict
[2-3 sentences. FACT / INFERENCE / SPECULATION separated.]
- **Bull case:** [The obvious positive narrative]
- **Bear case:** [The contrarian negative — what could go wrong]
- **Edge:** [What we see that the market doesn't]

### Falsifier & unresolved evidence
[The thesis-breaking condition being tracked, its current state (Clear / Unresolved / Triggered), and the specific fact that would resolve it.]
- "[If X is confirmed, the thesis breaks — Pass/Kill]"
- "[Load-bearing claim still unverified — resolves confidence Low → Medium/High]"

### Links
- Website: [URL]
- GitHub: [URL or "Not public"]
- LinkedIn: [URL]
- Crunchbase: [URL or "Not listed"]

### Status
**Status board:** [Inbox / Researching / Watchlist / Active / Outreach / Portfolio / Passed / Dead]
**Next Action:** [What to do next — with a next-review date]
**Check Again:** [Date for next review]
```

---

## Label Guide

**FACT:** Observable, verifiable data. GitHub stats, funding announced, regulatory filing.
**INFERENCE:** Reasonable conclusion from facts. "Hiring 3 compliance engineers suggests EU AI Act product roadmap."
**SPECULATION:** Best guess from limited data. "Likely raising Series A in Q3 based on hiring velocity."

Always tag which category each claim falls into.

## Notes

- **One active thesis per card.** Score only that thesis's anchor rubric; do not blend GAO and VSRAI numbers.
- **Confidence, falsifier, and overlays are separate from the score.** A high Thesis Score with Low confidence or an Unresolved falsifier is a **Diligence** case, not a P0/P1 — the decision matrix governs, not the number.
- **Rubric Version is always `SSI v4.0`.** Each scoring pass is a new dated Scorecard row in Notion (`8104b7df-74ed-4b8a-9ceb-0601f2480a0e`); never overwrite history.
