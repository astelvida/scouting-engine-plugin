---
name: discover
description: >
  Ecosystem reverse-engineering around one validated P0 or P1 seed company — surfaces three to
  five adjacent companies via a six-point orbit checklist (customers, competitors, integration
  partners, investor portfolio, team alumni, conference co-presenters) run as parallel searches.
  Creates each adjacent as a Companies row at Status Inbox with a manual-channel Signal that
  records the seed linkage. Use when the user says discover a company, reverse-engineer a company,
  map the ecosystem, find adjacents, surface adjacents, or who else is in a company's space.
  Confirm before writing any discovered company to Notion.
---

# Discover — Ecosystem Reverse-Engineering

When a P0/P1 is validated, the regulated-AI space is small — one strong company surfaces three to five more. Each validated seed with a strong Scorecard should yield ~3 new candidates.

**Live DBs:**
- Companies — `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16`
- Signals — `62ed0d65-b863-49ae-8290-fbd5c1f11255`
- Sources / Evidence — `5c57c5ea-e639-460f-87f1-a2359800a6ba`

Read `${CLAUDE_PLUGIN_ROOT}/references/notion-schema.md` for fields and `references/dedup-guard.md` before any add. Source patterns: `references/source-registry.md`. Add the `@now - p-[changes]` comment on every write.

## Orbit checklist — map the seed's orbit (run as parallel searches)

Run these via WebSearch + Apify in one turn where possible:

1. **Customers** — listed customers, case studies, logo walls. `"[Company]" customer OR client case study`.
2. **Competitors** — who they compare against (G2/Capterra, their own "vs" pages). `"[Company]" alternative OR competitor "[niche]"` + `site:github.com "[shared dependency]" EU`.
3. **Integration partners** — marketplace listings, "built on"/press releases, system-of-record queries. `"[Company]" integration OR "built on"`.
4. **Investor portfolio** — what else the lead investor has backed in Europe in the same thesis.
5. **Team alumni** — where the team came from; Apify `harvestapi/linkedin-company` → filter alumni now at EU AI startups < 200 employees.
6. **Conference co-presenters** — who else presented at the same regulated-industry events (not AI conferences).

Bonus regulatory co-appearance search: `"[Company]" "JTC 21" OR "EU AI Office"` + shared sandbox/standards rosters.

## Output

```
| Company | Found via | Relationship to seed | Thesis (GAO/VSRAI) | Signal strength | Source URL |
```

Rank by thesis fit and signal strength; return the strongest 3–5. Each row needs a source URL.

## Writing discovered companies

Confirm before any write. For each adjacent the user keeps, write the chain:

1. **Sources / Evidence (`5c57c5ea…`)** — one dated row per load-bearing claim behind the adjacency (URL, Publisher, Type, Claim, Claim Type `Fact`/`Inference`/`Uncertainty`, Confidence, Source date + basis).
2. **Companies (`f0d6a68b…`)** — new row: Company, **Thesis** = the single most fitting active thesis (`GAO` | `VSRAI`), Stage, **Status board = `Inbox`**, Country, One-liner, Website, Sources relation.
3. **Signals (`62ed0d65…`)** — new row: **Channel = `manual`**, Evidence Strength, Date, Action Taken = `Added to pipeline`, Company relation, Sources relation. **Capture the seed linkage in the Observation** (e.g. "Surfaced as integration partner of [Seed] — [relationship]; found via [orbit step]") and in the related Sources rows. The live Companies DB has no seed/stack columns, so the linkage lives in the Signal Observation and Sources, not a company field.

Discovered adjacents are candidates at `Inbox`, not scored entries — hand them to `ssi-scorer` when a deep dive begins. Do not invent a select option; `manual` is the correct Channel for orbit/ecosystem discovery.
