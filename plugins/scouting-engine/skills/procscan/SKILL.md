---
name: procscan
description: >
  EU procurement and research-grant signal scanner — detects AI companies winning public-sector
  contracts (TED plus national portals) and EU research grants (CORDIS Horizon Europe, Digital
  Europe Programme). Government procurement validates buyer fit in a way VCs cannot fake. Use when
  the user asks to run procscan, scan public procurement, check TED, find public-sector AI
  contracts, check CORDIS or EU grants, or scan national procurement portals (OpenTender, UK
  Contracts Finder, France / Germany / Netherlands). Covers both theses: GAO (Governed Agentic
  Ops) and VSRAI (Vertical System-of-Record AI). Produces an unscored longlist; SSI scoring
  happens downstream. Triggers include run procscan, procurement scan, TED contracts, CORDIS
  grants, government contracts, award notices, subcontractor.
allowed-tools: WebSearch, WebFetch
---

# PROCSCAN — EU Procurement + Research Grant Signal Scanner

Government procurement validates product-market fit with exactly the buyer profile the theses target: compliance-first, high-stakes, regulated. A €500K EBA contract is a stronger signal than a €3M Series A. TED is public and searchable, yet almost no one in VC monitors it systematically.

**Output:** LONGLIST (unscored, no Notion writes for new companies).

Before starting, read these shared references at the plugin root:
- `references/source-registry.md` — TED / OpenTender / CORDIS URLs and search patterns.
- `references/dedup-guard.md`, `references/signal-format.md`, `references/freshness-ladder.md`.

Thesis tagging is provisional; the downstream scorer applies `references/ssi-governed-agentic.md` and `references/ssi-vertical-sor.md`.

---

## Signal 1 — TED contract award notices

Primary source: `ted.europa.eu`. Compute dates at runtime; never hardcode years.
```
site:ted.europa.eu "artificial intelligence" contract award
site:ted.europa.eu "machine learning" healthcare OR banking award notice
site:ted.europa.eu "AI" compliance OR "risk management" OR audit governance award
site:ted.europa.eu "AI system" "high-risk" OR "conformity assessment" procurement
```
Filter for Services/Supplies (not just framework agreements), high-risk sectors (healthcare, financial services, social protection, public administration, defence/security), and value > €100K (smaller contracts rarely name the AI vendor). **Award notices only — a tender announcement is not an award.**

Extract per notice: contractor, buyer (contracting authority), title, value (EUR), award date, domain, and **role** (prime / named subcontractor / platform vendor). Named subcontractors are often where the actual AI company appears. Boost if the buyer is a regulator (EBA, ECB, EIOPA, EMA, national FSA).

## Signal 2 — CORDIS / Horizon Europe grants

```
site:cordis.europa.eu "artificial intelligence" OR "machine learning" project
"Horizon Europe" OR "Digital Europe Programme" "AI" SME OR startup compliance OR governance
```
Extract: company, project title, grant value, start date, consortium partners and role.

## Secondary portals (merged nuance)

Cross-reference and dig deeper beyond TED:
- **OpenTender.eu** — structured procurement data; good for historical contract patterns of pipeline companies.
- **UK Contracts Finder** (`contractsfinder.service.gov.uk`) — post-Brexit but same regulated buyer profile.
- **National portals** — France `marches-publics.gouv.fr`, Germany `vergabe.bund.de`, Netherlands `tenderned.nl`.

---

## Signal bands (merged)

**Strong**
- Named as the AI system provider (not just a systems integrator).
- Contract in a high-risk EU AI Act domain; value suggests real implementation scope (>€500K) or buyer is a regulator.
- Repeat/renewal contracts with the same buyer, or a pattern across multiple notices in one sector.
- CORDIS: consortium lead + >€1M.

**Weak**
- Part of a large consortium where the AI role is unclear; framework-agreement listing (potential supplier, not confirmed vendor); IT-services contract that merely mentions AI.
- CORDIS: observer / associated partner.

**Red flags**
- Contract won by a large consultancy (Accenture, Capgemini) possibly using the startup as a hidden subcontractor — dig, but the startup isn't the prime.
- Research-only contracts with an academic institution as prime — not commercial validation.

## Anti-patterns

- Don't conflate "government using AI" with "startup winning a government contract" — many awards go to SAP, Microsoft, etc.
- A tender announcement is not a contract award; only awards are confirmatory.
- Framework agreements are potential-supplier lists, not revenue.

---

## Date freshness

30-day rolling window on notice/award/publication date, computed at runtime; never hardcode years. Apply `references/freshness-ladder.md` to every surviving row.

## Output — LONGLIST only

Unscored longlist — the orchestrator writes surviving rows into the live **Signals** DB (`62ed0d65…`) with **Channel = `procscan`**; scoring (SSI v4.0) is downstream. No Notion writes here for new companies (updates to existing pipeline companies are permitted). Each row carries the `references/signal-format.md` fields plus mandatory dating: `source_published_date`, `detected_at`, `updated_at`, and a direct `Source URL`.

```
# PROCSCAN Longlist — [date]
## TED Awards: [N] | CORDIS Grants: [N] | Secondary-portal hits: [N]
[Table: Company | Buyer/Programme | Contract/Project | Role | Value EUR | source_published_date | detected_at | Source URL | Strength | Thesis]
```

When invoked inside the weekly orchestrator, this scan spawns the `procurement-scanner` agent (Layer 3). The agent returns this longlist as its final message; the orchestrator dedups and scores it. Nothing here writes to Notion or disk.
