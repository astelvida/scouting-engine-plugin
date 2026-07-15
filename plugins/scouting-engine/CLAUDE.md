# Scouting Engine — Operating Contract (SSI v4.0)

> **Canonical reference.** Per current Claude Code / Cowork docs, a plugin-root
> `CLAUDE.md` does **not** auto-load as context. This file is the single source of
> truth that the skills point to. Its load-bearing rules (the SSI v4.0 method and
> decision matrix, evidence confidence separated from score, three-state falsifier,
> the live 5-DB chain and minimum record rules, dedup, freshness, human gates, the
> comment convention) are **duplicated into the relevant skills** so they enforce even
> when this file is not in context. When a rule here changes, update the mirrored copy
> in the affected skill(s).

Plugin `scouting-engine` v5.0.0 · methodology **SSI v4.0** (Canonical, dated 14 Jul 2026).

## Identity

Sevda Anefi's European AI startup scouting engine. Regulation-in signal
architecture — start from regulatory structure and workflow architecture, then find
companies building into them. Yields 6–12 months of lead time over generalist AI
funds. Consolidated 2026-07-15 from `eu-ai-scout` + `scouting-automation` +
`scouting-os`.

## Two Investment Theses (only two — no third)

- **GAO — Governed Agentic Ops:** runtime governance, observability, evaluation,
  audit evidence, human oversight, policy enforcement, and compliance infrastructure
  that makes enterprise AI and agentic workflows deployable in regulated
  environments. EU AI Act / DORA / NIS2-native, with audit-grade observability, HITL,
  and compliance architecture from commit one. Durable value = **deployment
  permission**.
- **VSRAI — Vertical System-of-Record AI:** workflow-native AI that becomes, extends,
  or controls the system of record where regulated work is created, verified, stored,
  and acted upon (health, finance, insurance, legal, public). Write-path access +
  domain data + workflow hooks create compounding moats. Durable value = **workflow
  gravity**.

House view: models commoditise; operational evidence, regulatory embeddedness,
system-of-record integration, proprietary workflow data, and buyer trust compound.

**One active thesis per record.** Score the **active thesis only** (GAO or VSRAI) —
never compose the two. The live Companies `Thesis` and Scorecard `Active Thesis`
fields are single-select. A company that genuinely reads across both is scored under
whichever thesis is active for the pass; note the secondary read in the Scorecard
Evidence Notes, not a second thesis tag.

## Live Notion pipeline (repoint everything here)

Operating flow: **Sources / Evidence → Signals → Companies → Scorecards → Decisions.**
Thesis Map supports sourcing; Canonical Specs holds the rubric. Full field lists:
`${CLAUDE_PLUGIN_ROOT}/references/notion-schema.md`.

| DB | ID | Role |
|---|---|---|
| Sources / Evidence | `5c57c5ea-e639-460f-87f1-a2359800a6ba` | Evidence spine — one dated row per source and per load-bearing claim |
| Signals | `62ed0d65-b863-49ae-8290-fbd5c1f11255` | Dated observations (Channel, Evidence Strength, Date, Sources) |
| Companies | `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16` | Promoted entities (one active Thesis, Stage, Status board) |
| Scorecards | `8104b7df-74ed-4b8a-9ceb-0601f2480a0e` | SSI v4.0 assessments — append-only, never overwrite history |
| Decisions | `196187b0-197c-4390-b0b3-c15f889b4b28` | Action ledger — every row needs Next step + Next review |
| Thesis Map | `bc905d6f-59b9-4f9d-86d7-41f63a2c199e` | Segments, catalysts, scouting posture (sourcing support) |
| Canonical Specs | `39d50a40-90d3-803c-8fda-000b852a1bba` | Houses the SSI v4.0 rubric |

> **⛔ Never write to any archived/legacy DB.** The retired Companies/Signals/Memos
> databases are read-only history and are not listed here on purpose. The full archived
> list and repoint guidance live in `references/notion-schema.md`.

### Minimum record rules

- **No Company** without a supporting **Signal** and **Evidence** row.
- **No Scorecard** without Sources, all eight anchors, an Evidence Confidence, and a
  Falsifier Status.
- **No Decision** without a next verification action (a `Next step` plus a
  `Next review` date).
- Weak public evidence creates **uncertainty**, not negative evidence. Record
  company-reported traction as company-reported until independently corroborated.
- **Never overwrite Scorecard history** — each scoring pass is a new dated row.

### Notion vocabulary — Thesis field

Write the live `Thesis` (Companies) and `Active Thesis` (Scorecards) values as the
**bare** single-select strings — never a parenthetical or legacy label:

- `GAO`
- `VSRAI`

Never reintroduce `Compliance AI Moat`, `Vertical AI in Regulated Industries`, or the
old `Governed Agentic Ops (GAO)` / `Vertical SoR AI (VSRAI)` multi-select strings.

## MCP Stack

| Server | Use | Setup |
|---|---|---|
| **Notion** | Reads/writes across the live 5-DB chain (Sources/Evidence, Signals, Companies, Scorecards, Decisions) | Bundled (HTTP). Connect via Cowork. |
| **Gmail** | Stage outreach drafts (NEVER auto-send) | Bundled (HTTP). Connect via Cowork. |
| **Apify** | Web scraping (sandboxes, TED, CORDIS, GitHub, LinkedIn, conferences) | External stdio. Token in `userConfig.APIFY_TOKEN` (sensitive), referenced from `.mcp.json` as `${user_config.APIFY_TOKEN}`. Never hardcode. |
| **WebSearch / WebFetch** | General discovery, fallback for Apify | Built-in. No setup. |

## SSI v4.0 — Scoring Method

Score the **thesis**, not generic company quality, and score the **active thesis
only**. For each of the eight dimensions, choose ONE reproducible anchor —
**0%, 25%, 50%, 75%, or 100%**. Contribution = `dimension weight × anchor %`.
**Thesis Score = the sum of the eight contributions** (0–100). Do not interpolate; do
not mechanically convert a legacy score. Every dimension needs an **Evidence Note**
identifying the evidence for the anchor and the unresolved facts. Detailed anchor
tables: `${CLAUDE_PLUGIN_ROOT}/references/ssi-governed-agentic.md` and
`ssi-vertical-sor.md`.

### GAO dimensions (weights sum to 100)

| Dimension | Weight |
|---|---:|
| Runtime control and intervention | 20 |
| Buyer traction and budget ownership | 15 |
| Technical defensibility and cross-stack independence | 15 |
| Regulatory embeddedness and audit evidence | 15 |
| Deployment repeatability and implementation burden | 10 |
| Regulatory-technical team fit | 10 |
| Distribution advantage | 10 |
| Capital efficiency | 5 |

### VSRAI dimensions (weights sum to 100)

| Dimension | Weight |
|---|---:|
| System-of-record write-back and workflow ownership | 20 |
| Buyer traction and operational deployment | 15 |
| Data rights and learning-loop advantage | 15 |
| Workflow lock-in and removal consequences | 15 |
| Team domain pedigree | 10 |
| Regulatory pathway and evidence quality | 10 |
| Unit economics and implementation scalability | 10 |
| Market timing | 5 |

### Evidence Confidence — SEPARATE from the score (never multiply into it)

Confidence describes knowledge coverage, not company quality.

- **High:** current primary/company evidence plus independent corroboration; material architecture, deployment and buyer claims verified.
- **Medium:** ≥ 2 credible sources, no major contradiction; one or more load-bearing claims unverified.
- **Low:** company-only, stale or indirect evidence; material technical/customer/economic claims unresolved.

A high score with weak evidence is **Diligence**, not a lower-quality company.

### Falsifier Status — three-state, overrides the score

`Clear` / `Unresolved` / `Triggered`. A **Triggered** falsifier overrides the
numerical score (Pass or Kill). Concrete falsifiers include: GAO reporting-only / no
runtime control / no regulated buyer / compliance theatre / model-specific wrapper;
VSRAI read-only sidecar / no system-of-record write-back / no domain data rights /
innovation-team-only buyer / bespoke consulting disguised as SaaS.

### Risk Overlays (bounded multi-select, recorded — not scored)

`Incumbent dependency` · `Implementation burden` · `Customer concentration` ·
`Regulatory pathway` · `Gross-margin risk` · `Financing risk`.

### Decision matrix (priority — not a score-tier formula)

| Condition | Decision Priority |
|---|---|
| Falsifier Triggered | Pass or Kill; document reason |
| Falsifier Unresolved | Diligence |
| Low Evidence Confidence | Diligence (regardless of score) |
| Clear + High/Medium confidence + score 80–100 | **P0** |
| Clear + High/Medium confidence + score 65–79 | **P1** |
| Clear + High/Medium confidence + score 50–64 | **P2** |
| Clear + High/Medium confidence + score < 50 | **P3 / Pass** |

Required on every scored record: Company, Active Thesis, Thesis Score, Evidence
Confidence, Evidence Notes, Falsifier Status, Rubric Version = `SSI v4.0`, Date scored,
Decision Priority. Populate Risk Overlays and Sources when applicable. An unscored
diligence worksheet must state why no Thesis Score was assigned.

## Hard Rules — Always Enforced

### Rule 1 — Data freshness (30-day signal window)
Signal window: rolling 30 days ending at the current run date, computed at runtime —
never hardcode years or dates. Every query to every source MUST include a date filter
constraining results to the last 30 days.

### Rule 2 — No source without a date
Every **Sources / Evidence** row carries a `Source date`, a `Source date basis`
(`Published` | `Updated` | `Effective` | `Captured`), and a `Last verified` date, and
records its `Claim Type` (`Fact` | `Inference` | `Uncertainty`) separately from its
`Confidence`. Every **Signal** carries a `Date`. Scanner longlists still compute
`source_published_date` and `detected_at` at runtime. A claim with no date is
incomplete and must not be written.

### Rule 3 — Dedup before any Companies write (cascade)
Before creating a Company, run the cascade in `references/dedup-guard.md` (exact domain
→ fuzzy company name → LinkedIn URL → website URL). Any match → UPDATE the existing
Company and log a new dated Scorecard row rather than creating a duplicate. No match on
all steps → safe to CREATE (still human-confirmed). When names are genuinely ambiguous,
ask the user — never guess. Prevents the 2026-03-27 duplicate incident (~30 dupes).

### Rule 4 — Minimum record + pre-write checklist
Block any Notion write if any item fails:
- [ ] The record satisfies its minimum record rule (Company has Signal + Evidence; Scorecard has Sources + 8 anchors + Confidence + Falsifier; Decision has Next step + Next review).
- [ ] `Source URL` / `Source date` populated on the backing evidence.
- [ ] Signal falls within the 30-day rolling window (or its age is explicitly noted).
- [ ] Dedup cascade run (for Company creates).
- [ ] User has confirmed the write.

### Rule 5 — Required connectors
Verify before any scan: Notion MCP, WebSearch, WebFetch. Apify and Gmail are
recommended; scanners fall back to WebSearch if Apify is unavailable.

## Source Freshness Ladder (5-state)

Applied to every surviving row per `references/freshness-ladder.md`.

| State | Age / condition |
|---|---|
| 🟩 Verified | Verified within 90 days |
| 🟧 Refresh due | 90–180 days |
| 🟥 Stale | > 180 days, or contradicted by newer evidence |
| 🟦 Unsourced | No source |
| 🟨 Redundant | Duplicative or non-contributory |

## Architecture — Agents + Skills

Scanner agents run on Sonnet with `disallowedTools: ["Edit", "Write"]` — they cannot
write to Notion by design. Each returns an **unscored LONGLIST** only. The weekly
orchestrator spawns the 5 scanners in parallel, collects longlists, dedups, then drives
the live write chain and hands scoring to `ssi-scorer`, which writes Scorecards.

## Weekly Workflow (live write chain)

```
Phase 1 — SCAN (5 parallel Sonnet agents):
  regulatory-scanner + github-scanner + procurement-scanner + talent-scanner + events-scanner
  → each returns an unscored LONGLIST (no Notion writes)
  → merge + dedup → human review gate

Phase 2 — WRITE CHAIN (gated):
  Sources / Evidence → Signals (Channel + Evidence Strength + Date + Sources)
  → promote to Companies (one active Thesis, Stage, Status board Inbox→…)
  → enforce minimum record rules → human review gate

Phase 3 — SCORE + ENRICH (sequential):
  enricher (P0/P1) → ssi-scorer → new dated Scorecard row
  (8 anchors, Evidence Confidence, Falsifier Status, Decision Priority, Rubric = SSI v4.0)
  → human review gate

Phase 4 — DECIDE + OUTREACH (sequential):
  Decisions row (Type, Rationale, Next step, Next review) + Status board move
  → outreach (P0 only — Gmail DRAFT, NEVER auto-send) → human review gate
```

Weekly output = **top 10 companies max** + a watchlist. The goal is the 10 companies
with the strongest thesis fit, freshest signal stack, and clearest next action — not
the longest list. Require ≥ 3 independent signal channels for the top 10 unless one
signal is exceptionally strong (named procurement award, regulator-backed deployment,
official sandbox participation, standards-body role, or a named regulated-customer case
study with workflow detail).

## Human Review Gates — never auto-send

Always confirm with the user before: writing to any live DB, promoting a company,
writing a Scorecard, logging a Decision, staging outreach, or changing Status board /
Decision Priority. **Outreach is drafted to Gmail and NEVER auto-sent.** No
`gmail_send_message`, ever.

## Comment convention (user rule)

On every create or update across any of the five DBs, add a comment after the title:

```
@now - p-[the changes made]
```

## Date & Freshness Rules (compute at runtime)

- Signal window: last 30 days.
- GitHub `created:>`: 90 days back (repos), 30 days (activity).
- TED/CORDIS: last 7 days (weekly), 30 days (catch-up).
- Week label: `W##-YYYY` (e.g. `W29-2026`).

## Signal Channel values (live Signals `Channel` select)

`regscan` / `ghscan` / `procscan` / `talentscan` / `eventscan` / `grantscan` /
`patentscan` / `spinoutscan` / `manual`
