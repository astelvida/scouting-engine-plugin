# Scouting Engine

European AI startup scouting engine by **Sevda Anefi** (Signals Over Stories).
A regulation-in sourcing model: start from regulatory structure and workflow
architecture, then find the companies building into them — yielding 6–12 months of
lead time over generalist AI funds.

> Consolidated from **eu-ai-scout + scouting-automation + scouting-os** on
> **2026-07-15** into a single plugin, `scouting-engine` v5.0.0. Methodology: **SSI v4.0**.

## What it is

A weekly, evidence-first pipeline that discovers under-the-radar European AI companies,
scores them against two theses, and manages their lifecycle in Notion. Scanners surface
unscored longlists; the orchestrator drives the live write chain (Sources/Evidence →
Signals → Companies → Scorecards → Decisions); every write passes a human review gate;
outreach is drafted, never auto-sent.

### The two theses (only two)

- **GAO — Governed Agentic Ops:** runtime governance, observability, evaluation,
  audit evidence, human oversight, policy enforcement, and compliance infrastructure
  that makes agentic AI deployable in regulated environments. EU AI Act / DORA /
  NIS2-native. Durable value = **deployment permission**.
- **VSRAI — Vertical System-of-Record AI:** workflow-native AI that becomes, extends,
  or controls the system of record where regulated work happens (health, finance,
  insurance, legal, public). Write-path + domain data + workflow hooks compound.
  Durable value = **workflow gravity**.

Each record carries **exactly one active thesis**; a secondary read is noted in the
Scorecard Evidence Notes, not tagged as a second thesis.

## SSI v4.0 (anchor-based, 100 pts, active thesis only)

Score the thesis, not generic company quality. For each of the eight dimensions choose
one reproducible anchor (0 / 25 / 50 / 75 / 100%); contribution = weight × anchor%;
Thesis Score = the sum. Evidence Confidence (High/Medium/Low) is kept **separate** from
the score. A three-state Falsifier (Clear / Unresolved / Triggered) overrides the score.

**GAO dimensions:** Runtime control and intervention 20 · Buyer traction and budget
ownership 15 · Technical defensibility and cross-stack independence 15 · Regulatory
embeddedness and audit evidence 15 · Deployment repeatability and implementation burden
10 · Regulatory-technical team fit 10 · Distribution advantage 10 · Capital efficiency 5.

**VSRAI dimensions:** System-of-record write-back and workflow ownership 20 · Buyer
traction and operational deployment 15 · Data rights and learning-loop advantage 15 ·
Workflow lock-in and removal consequences 15 · Team domain pedigree 10 · Regulatory
pathway and evidence quality 10 · Unit economics and implementation scalability 10 ·
Market timing 5.

### Decision matrix (priority, not a tier formula)

| Condition | Decision Priority |
|---|---|
| Falsifier Triggered | Pass / Kill |
| Falsifier Unresolved, or Low Evidence Confidence | Diligence |
| Clear + High/Medium confidence + score 80–100 | P0 |
| Clear + High/Medium confidence + score 65–79 | P1 |
| Clear + High/Medium confidence + score 50–64 | P2 |
| Clear + High/Medium confidence + score < 50 | P3 / Pass |

Risk Overlays (Incumbent dependency · Implementation burden · Customer concentration ·
Regulatory pathway · Gross-margin risk · Financing risk) are recorded, not scored.

## File tree

```
scouting-engine/
├── .claude-plugin/
│   └── plugin.json          # name, version 5.0.0, userConfig.APIFY_TOKEN (sensitive)
├── .mcp.json                # Apify stdio server; token via ${user_config.APIFY_TOKEN}
├── CLAUDE.md                # canonical operating contract (rules mirrored into skills)
├── README.md                # this file
├── agents/                  # 5 Sonnet scanner agents (WebSearch/WebFetch only, no writes)
│   ├── regulatory-scanner.md
│   ├── github-scanner.md
│   ├── procurement-scanner.md
│   ├── talent-scanner.md
│   └── events-scanner.md
├── skills/                  # orchestration + scoring + lifecycle + outreach
└── references/              # notion-schema, dedup-guard, signal-format, tool-map
```

## Live Notion pipeline (5-DB chain)

Operating flow: **Sources / Evidence → Signals → Companies → Scorecards → Decisions**
(Thesis Map supports sourcing; Canonical Specs holds the rubric).

- Sources / Evidence — `5c57c5ea-e639-460f-87f1-a2359800a6ba`
- Signals — `62ed0d65-b863-49ae-8290-fbd5c1f11255`
- Companies — `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16`
- Scorecards — `8104b7df-74ed-4b8a-9ceb-0601f2480a0e`
- Decisions — `196187b0-197c-4390-b0b3-c15f889b4b28`

**Minimum record rules:** no Company without a supporting Signal + Evidence; no
Scorecard without Sources, eight anchors, Confidence, and Falsifier Status; no Decision
without a Next step + Next review. Scorecard history is append-only — never overwritten.

## 3-layer signal architecture

1. **Regulatory proximity** (highest alpha) — CNIL/BfDI/AESIA/AP/ICO/EU AI Office
   sandboxes; EBA/EIOPA/ESMA/EMA/Findata/Health Data Hub; CEN-CENELEC standards.
2. **Technical architecture** — GitHub governance depth, /audit dirs, OpenTelemetry,
   HITL, guardrails (GAO); FHIR/FpML/ACORD schemas, bidirectional write-path APIs
   (VSRAI).
3. **Market timing / momentum** — TED procurement awards, senior hires
   (enterprise → startup), industry-conference speakers, grants (EIC/CORDIS).

## How to run

Invoke skills as `/scouting-engine:<skill>`. Core run modes:

| Run mode | What it does |
|---|---|
| `/scouting-engine:weekly` | Full pipeline (scan → write chain → score+enrich → decide+outreach) with human gates. Output: top 10 max + watchlist. |
| `/scouting-engine:regscan` (+ `ghscan` / `procscan` / `talentscan` / `eventscan`) | Single-channel scan; returns an unscored longlist only. |
| `/scouting-engine:ssi-scorer` | SSI v4.0 scoring; writes a new dated Scorecard row and assigns Decision Priority. |
| `/scouting-engine:enricher` | Enrich P0/P1 companies into Companies + Sources/Evidence. |
| `/scouting-engine:outreach` | Draft signal-anchored founder emails to Gmail (P0, never auto-sent); set Status → Outreach and log a Decision. |
| `/scouting-engine:discover` | Ecosystem mapping around a validated company; new Companies at Inbox + manual-channel Signals. |
| `/scouting-engine:pipeline` | Manage the Companies Status board and Decisions ledger; stale + orphaned-signal cleanup. |

The weekly orchestrator spawns the 5 scanner agents in parallel, collects longlists,
then runs the write chain, scoring, and (optionally) outreach — with a human review gate
before every write.

## Setup

Requires MCP connections: **Notion** (the live 5-DB chain), **Gmail** (draft-only
outreach), **Apify** (scraping). Set the Apify token in plugin config (`APIFY_TOKEN`,
stored securely) — the `.mcp.json` reads it as `${user_config.APIFY_TOKEN}`.
WebSearch/WebFetch are built in and act as the Apify fallback.

## Guardrails

- 30-day rolling signal window on every source query.
- No source without a date; every Signal carries a Date, every Evidence row a Source date + basis + Last verified.
- Dedup cascade before every Companies write.
- Evidence Confidence kept separate from the Thesis Score; a Triggered falsifier overrides the score.
- Scorecard history is append-only — never overwritten.
- Human review gate before any write, score change, or outreach; nothing auto-sends.
- The `@now - p-[changes]` comment on every create or update.
