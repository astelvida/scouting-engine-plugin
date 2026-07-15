# SSI v4.0 + Live Notion — Authoritative Re-cut Spec (verified against live Notion 2026-07-15)

This file is the single source of truth for re-cutting the scouting-engine plugin from SSI v3.0 to **SSI v4.0**. Do NOT invent anything beyond what is here. All of this was read directly from Sevda's live Notion "Scouting — Live Operating Hub" on 2026-07-15.

## 0. What changed from v3.0 (why this re-cut exists)
- Old plugins scored on **SSI v3.0** (free 0–20 points per dimension, confidence multiplied into score, formula-driven priority) and wrote to **archived** DBs (`6abacccb` Companies, `d67eb9f0` Signals, `d9490769` Memos — all "ARCHIVE — Legacy … (pre-v2.0)").
- Live methodology is **SSI v4.0** (Canonical, dated 14 Jul 2026): anchor-based scoring, evidence confidence separated from score, three-state falsifier, risk overlays, explicit decision matrix. Live pipeline is a 5-DB chain under the Operating Hub.
- **Investor Signal Quality dimension was REMOVED** in v4.0.

## 1. SSI v4.0 scoring method
- Score the **active thesis only** (GAO or VSRAI), never compose the two.
- Each dimension: choose ONE reproducible anchor — **0%, 25%, 50%, 75%, or 100%**. Contribution = `dimension weight × anchor %`. **Thesis Score = sum of the eight contributions** (0–100). Do not interpolate. Do not mechanically convert a legacy score.
- **Evidence Notes** must identify the evidence supporting each selected anchor and the unresolved facts.
- A high score with weak evidence is **Diligence**, not a lower-quality company. A **triggered falsifier overrides the numerical score.**

### GAO dimension anchors (weights sum to 100)
| Dimension | W | 0% | 25% | 50% | 75% | 100% | Required evidence |
|---|--:|---|---|---|---|---|---|
| Runtime control and intervention | 20 | No runtime path | Demo or advisory guardrail only | Can constrain one narrow action in pilot | Production enforcement with intervention and audit trail | Cross-stack enforcement; block, rollback or constrain; independently verified | Architecture/sequence diagram; production logs; intervention test; supported stacks |
| Buyer traction and budget ownership | 15 | No buyer evidence | Innovation pilot or company claim | Paid pilot with plausible owner | Named production buyer with renewal/expansion signal | Repeatable operational/security/risk budget across customers | Contracts or procurement; customer reference; budget owner; deployment and renewal dates |
| Technical defensibility and cross-stack independence | 15 | Single-host feature | Thin abstraction with platform dependency | Works across at least two stacks; moat unclear | Owns durable policy, identity or evidence asset across stacks | Demonstrated switching and control point a host cannot cheaply absorb | Integration matrix; dependency map; switching proof; technical artefact; IP/data asset |
| Regulatory embeddedness and audit evidence | 15 | Compliance marketing only | Requirements mapped but detached from controls | Evidence produced from pilot controls; acceptance unverified | Live evidence used in audit, assurance or supervised workflow | Repeatably accepted inspection-grade evidence tied to live controls | Control-to-requirement mapping; audit artefact; buyer/auditor acceptance; source law/standard |
| Deployment repeatability and implementation burden | 10 | Consulting project | Unbounded bespoke integration | Repeatable core with heavy services | Bounded deployment and improving cohort effort | Low-services, repeatable rollout across environments | Hours/FTE per deployment; time-to-value; services share; cohort trend; support load |
| Regulatory-technical team fit | 10 | No relevant depth | Claimed domain familiarity | One side of technical/domain pairing evidenced | Senior technical and regulated-domain operators | Team has shipped and sold comparable controls into supervised buyers | Named roles/employers; shipped systems; references; hiring plan; regulated-buyer experience |
| Distribution advantage | 10 | No route to buyer | Founder-led opportunistic access | One viable channel or procurement path | Repeatable direct/channel access without ceding control point | Compounding ecosystem, standard or procurement position with proven conversion | Pipeline source; conversion; channel terms; procurement wins; partner dependency |
| Capital efficiency | 5 | Financing path incompatible with milestones | Material runway/economic gaps | Plausible plan; unit economics unverified | Milestones and burn fit stage; improving margin evidence | Strong milestone delivery, gross-margin path and financing resilience | Burn/runway; revenue quality; gross margin; inference/support cost; financing plan |

**Core GAO:** runtime enforcement; agent identity/permissions; regulated evidence/conformity tied to operations; sector control planes. **Adjacent (weaker):** generic evaluation, observability, dashboard governance, point guardrails without cross-stack runtime ownership.

### VSRAI dimension anchors (weights sum to 100)
| Dimension | W | 0% | 25% | 50% | 75% | 100% | Required evidence |
|---|--:|---|---|---|---|---|---|
| System-of-record write-back and workflow ownership | 20 | Read-only or content generation | Manual copy/paste into record | Limited write-back in pilot | Production write-back into material workflow | Authoritative record/decision loop; removal breaks operations | Workflow map; system integration; permissions; production logs; user reference |
| Buyer traction and operational deployment | 15 | No buyer evidence | Innovation pilot or company claim | Paid pilot with operational user | Production buyer plus adoption and renewal/expansion signal | Repeatable operational budget and multi-customer deployment | Contracts/procurement; named workflow and owner; usage; renewal; expansion |
| Data rights and learning-loop advantage | 15 | No durable rights | Customer-specific access only | Rights support service delivery, not product learning | Contractual learning rights with measurable improvement loop | Compounding proprietary data/outcome advantage across deployments | Contract clauses; provenance/consent; retention; model-improvement method; cross-customer limits |
| Workflow lock-in and removal consequences | 15 | Convenience layer | Low switching friction | Embedded in one step; alternatives remain easy | Removal disrupts material records, decisions or downstream actions | Multi-step operating loop with high verified replacement cost | Process map; integrations; downstream consumers; switching event/reference; retention |
| Team domain pedigree | 10 | No relevant depth | Surface familiarity | One credible domain or technical leader | Balanced senior domain/technical team with workflow access | Team previously built, bought or operated the target system of record at scale | Named roles/employers; references; shipped product; buyer network; hiring gaps |
| Regulatory pathway and evidence quality | 10 | Path ignored or impossible | Generic compliance claim | Applicable path identified; evidence plan incomplete | Validation/assurance path executed in production | Repeatable approvals, safety/quality controls and audit evidence | Legal classification; approvals/certificates; validation; safety case; audit record; source law |
| Unit economics and implementation scalability | 10 | Services economics | Costs unknown or clearly unbounded | Product core with heavy deployment/support | Improving implementation, inference/support cost and gross margin | Repeatable low-service deployment with strong scaled margin | Hours/FTE; time-to-live; services share; inference/support cost; gross margin by cohort |
| Market timing | 5 | No live urgency | Narrative or distant deadline only | Buyer pain evidenced but budget timing uncertain | Live procurement, operating pressure or enforcement with budget | Multi-customer urgency and repeatable purchase timing independent of one deadline | Dated procurement; budget cycle; buyer interviews; enforcement/operating event; sales-cycle data |

Always inspect: customer concentration, incumbent API dependence, implementation hours, inference cost, scaled gross margin, renewal evidence, operational-buyer ownership.

## 2. Evidence Confidence (SEPARATE from score — never multiply into it)
- **High:** current primary/company evidence plus independent corroboration; material architecture, deployment and buyer claims verified.
- **Medium:** ≥2 credible sources, no major contradiction; one or more load-bearing claims unverified.
- **Low:** company-only, stale or indirect evidence; material technical/customer/economic claims unresolved.
Confidence describes knowledge coverage, not company quality. Record company-reported traction as company-reported until independently corroborated.

## 3. Falsifier Status (three-state, overrides score)
`Clear` / `Unresolved` / `Triggered`.

## 4. Priority / Decision matrix (replaces v3.0 tier formula)
| Condition | Decision Priority |
|---|---|
| Falsifier Triggered | Pass or Kill; document reason |
| Falsifier Unresolved | Diligence |
| Low Evidence Confidence | Diligence (regardless of score) |
| Clear + High/Medium confidence + score 80–100 | **P0** |
| Clear + High/Medium confidence + score 65–79 | **P1** |
| Clear + High/Medium confidence + score 50–64 | **P2** |
| Clear + High/Medium confidence + score < 50 | **P3 / Pass** |

## 5. Required scorecard fields (every scored record)
Company, Active Thesis, Thesis Score, Evidence Confidence, Evidence Notes, Falsifier Status, Rubric Version = `SSI v4.0`, Date scored, Decision Priority. Populate Risk Overlays and Sources when applicable. An unscored diligence worksheet must state why no Thesis Score was assigned.

## 6. LIVE Notion DBs (repoint everything here — the old IDs are ARCHIVED)
Operating flow: **Sources / Evidence → Signals → Companies → Scorecards → Decisions.** (Thesis Map supports sourcing; Canonical Specs holds the rubric.)

Minimum record rules: No Company without a supporting Signal and Evidence. No Scorecard without sources, eight anchors, confidence and falsifier state. No Decision without a next verification action. Weak public evidence creates uncertainty; it is not negative evidence. **Never overwrite Scorecard history — each scoring pass is a new dated row.**

### 🔗 Sources / Evidence — `5c57c5ea-e639-460f-87f1-a2359800a6ba`
Fields: Source (title), URL, Publisher (text), Type (Primary / Regulatory | Company | Press | Database | Analyst | Other), Claim (text), **Claim Type (Fact | Inference | Uncertainty)**, Confidence (High | Medium | Low), Source date (date), **Source date basis (Published | Updated | Effective | Captured)**, Last verified (date), Freshness (formula), relations → Signals, Companies, Scorecards, Decisions, Thesis Map. One dated row per source and load-bearing claim.

### 📡 Signals — `62ed0d65-b863-49ae-8290-fbd5c1f11255`
Fields: Signal (title), Observation (text), **Channel (regscan | ghscan | procscan | talentscan | eventscan | grantscan | patentscan | spinoutscan | manual)**, Evidence Strength (Strong | Medium | Weak), Date (date), Action Taken (Logged only | Added to pipeline | Updated existing | Deep-dive triggered | Passed), relations → Company, Sources. Dated observations worth tracking.

### 🏢 Companies — `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16`
Fields: Company (title), **Thesis (GAO | VSRAI)**, Stage (Pre-seed | Seed | Series A | Series B | Series C+ | Acquired | Unknown), **Status board (Inbox | Researching | Watchlist | Active | Outreach | Portfolio | Passed | Dead)**, Country (select, EU + Other), One-liner, Website, relations → Sources, Thesis Map. Promoted companies with exactly one active thesis.

### 📊 Scorecards — `8104b7df-74ed-4b8a-9ceb-0601f2480a0e`  (SSI v4.0 assessments; NEVER overwrite history)
Fields: Scorecard (title), Company (relation), Active Thesis (GAO | VSRAI), **Thesis Score (number 0–100)**, Evidence Confidence (High | Medium | Low), Evidence Notes (text), **Falsifier Status (Clear | Unresolved | Triggered)**, Risk Overlays (multi: Incumbent dependency | Implementation burden | Customer concentration | Regulatory pathway | Gross-margin risk | Financing risk), Risk / Pass Reason (select: Wrapper / No Moat | Consulting-as-Software | Read-only integration | No domain pedigree | Too Early | Geographic Misfit | Commoditization Risk | Founder Concerns | Market Too Small | Acquired / Dead | Calendar-only urgency | Single-model architecture | Off-thesis), **Decision Priority (P0 | P1 | P2 | P3 | Diligence)**, Rubric Version (text = "SSI v4.0"), Date scored (date), Sources (relation).

### ⚖️ Decisions — `196187b0-197c-4390-b0b3-c15f889b4b28`
Fields: Decision (title), Type (Promote | Pass | Kill | Outreach | Meeting | Note), Company (relation), Rationale (text), Next step (text), Next review (date), Date (date), Channel (Email | LinkedIn | Intro | Event | Internal), Sources (relation). No Decision without a next verification action (Next step + Next review).

### 🗺️ Thesis Map — `bc905d6f-59b9-4f9d-86d7-41f63a2c199e`  (segments, catalysts, scouting posture — sourcing support)
### 📚 Canonical Specs — `39d50a40-90d3-803c-8fda-000b852a1bba`  (houses the SSI v4.0 rubric; change only with dated evidence + version note)

## 7. Comment convention (user rule)
On any Notion update, add a comment after the title: `@now - p-[the changes made]`.

## 8. Change record (from the canonical rubric page)
- **14 Jul 2026:** removed Investor Signal Quality; separated evidence confidence from company quality; replaced confidence multiplication and formula priority with an explicit decision matrix; added bounded risk overlays and three-state falsifier status.
- **14 Jul 2026 — Phase 4 audit:** replaced ambiguous 0–5 method with dimension-specific 0/25/50/75/100 anchors; corrected the weighted-score formula; named the minimum evidence to reproduce every dimension.
