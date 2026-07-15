# Notion Database Schemas — LIVE v4.0

Canonical field lists and database IDs for the **live** scouting-engine Notion pipeline: the five-DB operating chain under the "Scouting — Live Operating Hub", plus the two supporting DBs (Thesis Map, Canonical Specs). Every write must respect these exact field names, types, and option values — Notion rejects writes to select/multi-select options that do not already exist.

> **⛔ ARCHIVED — NEVER WRITE TO THESE.** The following legacy database IDs are archived ("ARCHIVE — Legacy … pre-v2.0") and MUST NOT receive any write:
> - `6abacccb` — old Companies / Dealflow DB (archived)
> - `d67eb9f0` — old Signals / Signal Log DB (archived)
> - `d9490769` — old Memos DB (archived)
>
> If any skill, prompt, or code still points at `6abacccb`, `d67eb9f0`, or `d9490769`, repoint it to the live IDs below. The live methodology is **SSI v4.0**; the archived DBs were built for the retired free-scoring method and must be treated as read-only history only.

## Contents

- [Operating flow](#operating-flow)
- [Minimum record rules](#minimum-record-rules)
- [Never overwrite Scorecard history](#never-overwrite-scorecard-history)
- [Sources / Evidence DB](#sources--evidence-db)
- [Signals DB](#signals-db)
- [Companies DB](#companies-db)
- [Scorecards DB](#scorecards-db)
- [Decisions DB](#decisions-db)
- [Thesis Map DB (sourcing support)](#thesis-map-db-sourcing-support)
- [Canonical Specs DB (rubric home)](#canonical-specs-db-rubric-home)
- [Comment convention](#comment-convention)
- [Thesis vocabulary](#thesis-vocabulary)

---

## Operating flow

```
Sources / Evidence  →  Signals  →  Companies  →  Scorecards  →  Decisions
```

- **Sources / Evidence** is the evidence spine: one dated row per source and per load-bearing claim. Every other DB relates back to it.
- **Signals** are dated observations worth tracking, each tied to a Company and to its Sources.
- **Companies** are promoted entities, each with exactly **one** active thesis (GAO or VSRAI).
- **Scorecards** are SSI v4.0 assessments — append-only, never overwritten.
- **Decisions** record the action taken and the required next verification step.

Two supporting DBs sit outside the linear chain:
- **Thesis Map** supports sourcing (segments, catalysts, scouting posture).
- **Canonical Specs** houses the SSI v4.0 rubric.

## Minimum record rules

- **No Company** without a supporting Signal and Evidence.
- **No Scorecard** without sources, all eight anchors, an Evidence Confidence, and a Falsifier Status.
- **No Decision** without a next verification action (a `Next step` plus a `Next review` date).
- Weak public evidence creates **uncertainty** — it is not negative evidence. Record company-reported traction as company-reported until independently corroborated.

## Never overwrite Scorecard history

Each scoring pass is a **new dated Scorecard row**. Do not edit a prior Scorecard's score, confidence, or falsifier state in place — create a new row with a fresh `Date scored`. History is the point: it shows how conviction moved over time.

---

## Sources / Evidence DB

**ID:** `5c57c5ea-e639-460f-87f1-a2359800a6ba`

The evidence spine. One dated row per source and per load-bearing claim.

| Field | Type | Options / Notes |
|---|---|---|
| Source | title | Source name |
| URL | url | Direct link to the evidence |
| Publisher | text | Publishing entity |
| Type | select | `Primary / Regulatory` · `Company` · `Press` · `Database` · `Analyst` · `Other` |
| Claim | text | The specific claim this row supports |
| Claim Type | select | `Fact` · `Inference` · `Uncertainty` |
| Confidence | select | `High` · `Medium` · `Low` |
| Source date | date | The date attached to the source |
| Source date basis | select | `Published` · `Updated` · `Effective` · `Captured` |
| Last verified | date | Date the claim was last re-checked |
| Freshness | formula | Computed freshness state (see `freshness-ladder.md`) |
| Signals | relation | → Signals DB |
| Companies | relation | → Companies DB |
| Scorecards | relation | → Scorecards DB |
| Decisions | relation | → Decisions DB |
| Thesis Map | relation | → Thesis Map DB |

**Claim Type vs Confidence** are distinct axes: `Claim Type` records whether the claim is a `Fact`, an `Inference`, or an `Uncertainty`; `Confidence` records how well-corroborated the evidence is. Keep facts and interpretation separate at the row level.

## Signals DB

**ID:** `62ed0d65-b863-49ae-8290-fbd5c1f11255`

Dated observations worth tracking. See `signal-format.md` for the entry template.

| Field | Type | Options / Notes |
|---|---|---|
| Signal | title | "Company — Event (key detail)" |
| Observation | text | What was observed and why it matters |
| Channel | select | `regscan` · `ghscan` · `procscan` · `talentscan` · `eventscan` · `grantscan` · `patentscan` · `spinoutscan` · `manual` |
| Evidence Strength | select | `Strong` · `Medium` · `Weak` |
| Date | date | Date of the observation |
| Action Taken | select | `Logged only` · `Added to pipeline` · `Updated existing` · `Deep-dive triggered` · `Passed` |
| Company | relation | → Companies DB |
| Sources | relation | → Sources / Evidence DB |

## Companies DB

**ID:** `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16`

Promoted companies. Each carries **exactly one** active thesis.

| Field | Type | Options / Notes |
|---|---|---|
| Company | title | Company name |
| Thesis | select | `GAO` · `VSRAI` — exactly one active thesis per company |
| Stage | select | `Pre-seed` · `Seed` · `Series A` · `Series B` · `Series C+` · `Acquired` · `Unknown` |
| Status board | select | `Inbox` · `Researching` · `Watchlist` · `Active` · `Outreach` · `Portfolio` · `Passed` · `Dead` |
| Country | select | EU member states + `Other` |
| One-liner | text | Plain-English description |
| Website | url | Company website |
| Sources | relation | → Sources / Evidence DB |
| Thesis Map | relation | → Thesis Map DB |

**One active thesis:** unlike the archived multi-select model, the live Companies DB `Thesis` field is a single select. A company that genuinely reads across both theses is scored under whichever is the **active** thesis for the pass; note the secondary read in the Scorecard Evidence Notes rather than tagging two theses here.

## Scorecards DB

**ID:** `8104b7df-74ed-4b8a-9ceb-0601f2480a0e`

SSI v4.0 assessments. **NEVER overwrite history — each scoring pass is a new dated row.**

| Field | Type | Options / Notes |
|---|---|---|
| Scorecard | title | Scorecard label |
| Company | relation | → Companies DB |
| Active Thesis | select | `GAO` · `VSRAI` — score the active thesis only, never compose the two |
| Thesis Score | number | 0–100. Sum of the eight anchor contributions |
| Evidence Confidence | select | `High` · `Medium` · `Low` — knowledge coverage, kept SEPARATE from the score |
| Evidence Notes | text | Evidence supporting each anchor + unresolved facts |
| Falsifier Status | select | `Clear` · `Unresolved` · `Triggered` — a Triggered falsifier overrides the score |
| Risk Overlays | multi_select | `Incumbent dependency` · `Implementation burden` · `Customer concentration` · `Regulatory pathway` · `Gross-margin risk` · `Financing risk` |
| Risk / Pass Reason | select | `Wrapper / No Moat` · `Consulting-as-Software` · `Read-only integration` · `No domain pedigree` · `Too Early` · `Geographic Misfit` · `Commoditization Risk` · `Founder Concerns` · `Market Too Small` · `Acquired / Dead` · `Calendar-only urgency` · `Single-model architecture` · `Off-thesis` |
| Decision Priority | select | `P0` · `P1` · `P2` · `P3` · `Diligence` |
| Rubric Version | text | Always `SSI v4.0` |
| Date scored | date | Date of this scoring pass |
| Sources | relation | → Sources / Evidence DB |

Required on every scored record: Company, Active Thesis, Thesis Score, Evidence Confidence, Evidence Notes, Falsifier Status, Rubric Version = `SSI v4.0`, Date scored, Decision Priority. Populate Risk Overlays and Sources when applicable. An unscored diligence worksheet must state why no Thesis Score was assigned.

## Decisions DB

**ID:** `196187b0-197c-4390-b0b3-c15f889b4b28`

The action ledger. No Decision without a next verification action.

| Field | Type | Options / Notes |
|---|---|---|
| Decision | title | Decision label |
| Type | select | `Promote` · `Pass` · `Kill` · `Outreach` · `Meeting` · `Note` |
| Company | relation | → Companies DB |
| Rationale | text | Why this decision |
| Next step | text | The next verification action — REQUIRED |
| Next review | date | When to re-check — REQUIRED |
| Date | date | Decision date |
| Channel | select | `Email` · `LinkedIn` · `Intro` · `Event` · `Internal` |
| Sources | relation | → Sources / Evidence DB |

## Thesis Map DB (sourcing support)

**ID:** `bc905d6f-59b9-4f9d-86d7-41f63a2c199e`

Holds segments, catalysts, and scouting posture. Supports sourcing; it is not part of the linear Sources → Decisions chain. Companies and Sources relate into it.

## Canonical Specs DB (rubric home)

**ID:** `39d50a40-90d3-803c-8fda-000b852a1bba`

Houses the SSI v4.0 rubric. Change only with dated evidence plus a version note. Treat as the source of truth for the anchors, weights, and decision matrix used by every Scorecard.

---

## Comment convention

On any Notion update, add a comment after the title:

```
@now - p-[the changes made]
```

`@now` resolves to the current timestamp; `p-[…]` describes the changes made in that pass. Apply this on every create and every update across all five DBs.

## Thesis vocabulary

Two theses only. Exactly one is active per Company record and per Scorecard.

| Value | Meaning |
|---|---|
| `GAO` (Governed Agentic Ops) | Runtime governance, observability, evaluation, audit evidence, human oversight, policy enforcement, and compliance infrastructure that makes enterprise AI and agentic workflows deployable in regulated environments. |
| `VSRAI` (Vertical System-of-Record AI) | Workflow-native AI that becomes, extends, or controls the system of record where regulated work is created, verified, stored, and acted upon. |

There is no third thesis. Never reintroduce legacy labels (`Compliance AI Moat`, `Vertical AI in Regulated Industries`, or the old parenthetical `Governed Agentic Ops (GAO)` / `Vertical SoR AI (VSRAI)` multi-select strings) — the live `Thesis` and `Active Thesis` fields use the bare values `GAO` and `VSRAI`.
