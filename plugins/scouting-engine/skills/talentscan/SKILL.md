---
name: talentscan
description: >
  Talent-movement signal scanner — detects senior regulatory, compliance, clinical, actuarial, and
  domain professionals moving from incumbents (regulators, banks, insurers, pharma) into small
  European AI startups, and computes domain-expert density ratios. A VP of Regulatory Affairs
  joining a 20-person AI startup has done more diligence than most VCs. Use when the user asks to
  run talentscan, check hiring signals, scan talent movement, find regulatory or clinical hires at
  startups, read hiring velocity as a fundraise signal, or compute team composition at a company.
  Covers per-thesis hire archetypes for GAO (Governed Agentic Ops) and VSRAI (Vertical
  System-of-Record AI). Produces an unscored longlist; SSI scoring happens downstream. Triggers
  include run talentscan, talent movements, Thursday scan, regulatory hires, ex-regulators joining
  startups, domain expert ratio, hiring velocity.
allowed-tools: WebSearch, WebFetch
---

# TALENTSCAN — Talent Movement Signal Scanner

Medium-high alpha, and the strongest **confirmatory** signal in VC. Regulated-industry executives don't take startup risk lightly; when a VP/Director-level regulatory or domain leader leaves a top-5 bank, insurer, or regulator for a sub-100-person AI startup, it signals (1) the product is credible, (2) they carry domain credibility to sell it, and (3) the startup can now close enterprise buyers that wouldn't otherwise take the call.

**Output:** LONGLIST (unscored, no Notion writes for new companies).

Before starting, read these shared references at the plugin root:
- `references/source-registry.md` — hiring-signal sources and search patterns.
- `references/dedup-guard.md`, `references/signal-format.md`, `references/freshness-ladder.md`.

Thesis tagging is provisional; the downstream scorer applies `references/ssi-governed-agentic.md` and `references/ssi-vertical-sor.md`.

---

## Signal 1 — Senior regulatory/domain hires into startups

Target: senior regulatory, compliance, clinical, or domain professionals who joined a startup (<100 employees) in the recent window. Seniority sets base strength:
- C-suite (CCO, CRO, CMO) or VP / Head of → **Strong**
- Director / Senior Manager → **Moderate**
- Manager / individual contributor → **Weak** (log, don't escalate)

Search (compute dates at runtime; never hardcode years):
```
"joined" OR "hired" ("compliance" OR "regulatory" OR "risk") "AI startup" Europe
"head of compliance" OR "VP regulatory" OR "chief compliance officer" AI startup Europe appointed
"former" OR "ex-" ("FCA" OR "BaFin" OR "EBA" OR "ESMA" OR "EIOPA" OR "EMA" OR "CNIL") startup joined
"clinical" OR "underwriting" OR "actuarial" "joined" AI startup Europe
```

### Per-thesis hire archetypes (merged nuance)

**GAO (Governed Agentic Ops):**
- Former national DPA staff → AI startup
- Enterprise regulatory-affairs lead (banking/pharma/insurance) → Head of Product/Compliance
- AI auditor or conformity-assessment professional → startup
- Legal engineer (hybrid law + engineering)
- Ex-CISO / Chief Risk Officer at a regulated entity → AI startup

**VSRAI (Vertical System-of-Record AI):**
- Ex-clinician (MD, nurse) → Head of Clinical Product at a health-AI startup
- Ex-underwriter or actuary → AI insurance startup
- Ex-bank compliance officer → AML/KYC AI startup
- Ex-regulator (FCA, BaFin, EBA) → RegTech startup
- Ex-procurement/EPM executive at pharma → supply-chain AI

## Signal 2 — Domain-expert density ratio

For each pipeline company at P1+ priority, compute the ratio of domain experts to ML/AI engineers.
- **Domain experts (a):** clinical, regulatory, compliance, underwriting, actuarial, risk, audit, governance, legal, medical, pharmaceutical, insurance, banking.
- **ML/AI engineers (b):** ML, machine learning, AI, data science, deep learning, NLP, computer vision, research engineer.

| Ratio a/b | Signal | Interpretation |
|---|---|---|
| ≥ 0.5 | Bullish | Strong domain density |
| 0.3–0.49 | Positive | Healthy balance |
| 0.2–0.29 | Watch | Domain expertise thin |
| < 0.2 | Bearish | ML-heavy — flag as wrapper risk |

## Hiring-velocity fundraise signal (merged nuance)

A startup hiring **3+ senior people in 30 days** is almost always post- or pre-fundraise. If not yet announced, flag as a potential fundraise signal (INFERENCE); if recently announced, hiring velocity confirms capital deployment into GTM. A pre-seed/seed company hiring a **Head of Compliance** or **Regulatory Lead** is an architecture signal — they're building compliance in from the start, not retrofitting.

## Anti-patterns

- **Advisory-board additions don't count** — often PR moves. Full-time hires only.
- "AI ethics" generalist advisors are cheap signals; specific regulatory/domain expertise is the bar.
- Generic "Head of Sales" / "VP Growth" hires say nothing about thesis alignment — ignore unless the background is a very specific domain.
- Founders listing prior roles on their own company page: verify via the personal profile that they actually left the incumbent. FACT only if a hire post / start date confirms; otherwise INFERENCE.

---

## Date freshness

30-day rolling window on the hire/announcement date, computed at runtime; never hardcode years. Apply `references/freshness-ladder.md` to every surviving row.

## Output — LONGLIST only

Unscored longlist — the orchestrator writes surviving rows into the live **Signals** DB (`62ed0d65…`) with **Channel = `talentscan`**; scoring (SSI v4.0) is downstream. No Notion writes here for new companies (updates to existing pipeline companies are permitted). Each row carries the `references/signal-format.md` fields plus mandatory dating: `source_published_date`, `detected_at`, `updated_at`, and a direct `Source URL`.

```
# TALENTSCAN Longlist — [date]
## Senior Hires: [N]
[Table: Person | Previous → New Role | Company | Archetype | source_published_date | detected_at | Source URL | Strength | Thesis]
## Domain-Expert Ratios (P1+ companies):
[Table: Company | Domain (a) | ML (b) | Ratio | Assessment]
## New Pipeline Candidates: [N]
```

When invoked inside the weekly orchestrator, this scan spawns the `talent-scanner` agent (Layer 3). The agent returns this longlist as its final message; the orchestrator dedups and scores it. Nothing here writes to Notion or disk.
