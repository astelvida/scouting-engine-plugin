---
name: enricher
description: >
  Company and team deep-dive enrichment for P0 and P1 pipeline companies — funding history, last
  raise, headcount, investors, named customers, founder profiles, the domain-expert density ratio,
  and a contact-email waterfall. Uses Apify LinkedIn scrapers with WebSearch fallback, runs the
  dedup cascade before any write, and records each claim as a dated Sources/Evidence row with a
  Confidence and a Claim Type. Use when the user says enrich a company, deep dive on a company,
  team scan, founder scan, enrich P0s, enrich P1s, company deep dive, funding history for a
  company, or who is on the team at a company.
---

# Enricher — Company + Team Deep-Dive

Deep-dives P0/P1 companies with funding, headcount, investors, customers, team composition, and the domain-expert density ratio. Uses Apify LinkedIn scrapers + WebSearch. Writes structured facts into **Companies** and one dated **Sources / Evidence** row per load-bearing claim.

**Live DBs:**
- Companies — `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16`
- Sources / Evidence — `5c57c5ea-e639-460f-87f1-a2359800a6ba`

Before starting, read `${CLAUDE_PLUGIN_ROOT}/references/tool-map.md` for exact Apify tool names and fallbacks, `references/notion-schema.md` for fields, and `references/dedup-guard.md` before any write. Add the `@now - p-[changes]` comment on every write.

---

## Part 1 — Company enrichment

| Field | Method |
|---|---|
| Funding history | WebSearch: `"[company]" "raised" OR "funding" OR "series" OR "seed"` |
| Last raise | Parse the most recent round: amount + date + lead investor |
| Headcount | Apify LinkedIn company scraper → employee count. Fallback: WebSearch |
| Key investors | Funding news + Crunchbase (Apify website-content-crawler, fallback WebFetch) |
| Key customers | WebSearch: `"[company]" "case study" OR "customer" OR "deployed"` — capture the evidence level (named + workflow detail > logo wall) |
| Recent news | WebSearch: `"[company]" site:techcrunch.com OR site:sifted.eu OR site:eu-startups.com` |

Treat a funding announcement as **signal, not proof of product quality**. Record company-reported traction as company-reported until independently corroborated.

---

## Part 2 — Team scan

### Founder profiles
For each key founder / C-suite:
1. Find the LinkedIn profile via WebSearch: `site:linkedin.com/in/ "[founder name]" "[company]"`.
2. Scrape with `mcp__Apify__dev_fusion-slash-Linkedin-Profile-Scraper`.
3. Extract prior roles, education, domain expertise, and years in the target vertical.

### Domain-expert density ratio
- **Domain experts (a):** clinical, regulatory, compliance, underwriting, actuarial, risk, audit, governance, legal, medical, pharmaceutical, insurance, banking.
- **ML/AI engineers (b):** ML, machine learning, AI, data science, deep learning, NLP, computer vision, research engineer.
- **Ratio = a / b** — ≥ 0.5 bullish, 0.3–0.49 positive, 0.2–0.29 watch, < 0.2 bearish.

### Contact discovery — email waterfall (P0 contacts; try in order)
1. `mcp__Apify__code_crafter-slash-leads-finder`
2. Apollo MCP `apollo:enrich-lead` (if connected)
3. Company website contact/team pages via `WebFetch`
4. WebSearch: `"[founder name]" email OR contact`
5. Flag for manual lookup if all fail. Never guess an address and never use `info@` without explicit confirmation.

---

## Notion writes

Run the dedup cascade before writing. Confirm with the user first.

**Sources / Evidence (`5c57c5ea…`)** — one dated row per load-bearing claim (funding, headcount, a named customer, a founder background): URL, Publisher, Type, Claim, **Claim Type** (`Fact` | `Inference` | `Uncertainty`), **Confidence** (`High` | `Medium` | `Low`), Source date + Source date basis, Last verified, Company relation. Keep facts and interpretation on separate rows.

**Companies (`f0d6a68b…`)** — update the summary fields the schema supports and relate the new Sources rows:

| Field | Value |
|---|---|
| One-liner | Tighten with the enriched positioning if warranted |
| Stage | Correct from the parsed last raise (Pre-seed / Seed / Series A / …) |
| Country | Confirm from HQ evidence |
| Sources | Relate every Sources/Evidence row created above |

Richer facts that the Companies schema has no field for (founding-team backgrounds, exact headcount, named investors, named customers, last-raise details, domain ratio) live in the **Sources / Evidence** rows and are carried into the Scorecard Evidence Notes by `ssi-scorer` — do not invent Company columns.

## Output

```
# ENRICHMENT — [Company]
Funding: [last raise details] (Sources logged)
Team: [N] employees | Domain ratio: [a:b] ([ratio], read)
Key founders: [names + 1-line backgrounds]
Investors: [list]
Customers: [named + evidence level]
Sources/Evidence rows written: [N] | Company updated: [fields]
Gaps: [what could not be found — say exactly what is missing; flag for manual]
```
