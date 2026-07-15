---
name: eventscan
description: >
  Industry-event and customer-signal scanner — surfaces European AI startups presenting at
  regulated-industry conferences (not AI conferences), mines co-authored customer case studies,
  joint presentations, and integration-marketplace listings, and applies the absence-of-hype
  filter. If a company is speaking at HIMSS Europe it's selling to hospital systems; if it's at an
  AI summit it's selling to other AI companies. Use when the user asks to run eventscan, check
  conference speakers, mine events or customer references, find startups at HIMSS Europe /
  InsurTech Connect / Finovate / RegTech Summit / EBA / ESMA events, do customer-signal mining, or
  apply the absence-of-hype filter. Covers both theses: GAO (Governed Agentic Ops) and VSRAI
  (Vertical System-of-Record AI). Produces an unscored longlist; SSI scoring happens downstream.
  Triggers include run eventscan, event scan, conference speakers, customer signal mining, case
  study discovery, absence of hype, integration marketplace.
allowed-tools: WebSearch, WebFetch
---

# EVENTSCAN — Industry Event & Customer Signal Scanner

The best GAO and VSRAI companies present at **industry** events — healthcare IT, banking-regulation forums, insurance innovation summits — not AI conferences. Speaking at HIMSS Europe means selling to hospital systems; speaking at an AI summit means selling to other AI companies. Companies presenting at regulated-industry conferences are at a go-to-market inflection, and a joint presentation with an enterprise customer is the single strongest Layer-3 signal.

**Output:** LONGLIST (unscored, no Notion writes for new companies).

Before starting, read these shared references at the plugin root:
- `references/source-registry.md` — industry-event list with URLs and the anti-source list.
- `references/dedup-guard.md`, `references/signal-format.md`, `references/freshness-ladder.md`.

Thesis tagging is provisional; the downstream scorer applies `references/ssi-governed-agentic.md` and `references/ssi-vertical-sor.md`.

---

## Target events (merged concise list)

Healthcare IT — HIMSS Europe, EHDS conferences, Digital Health Forum Europe.
Financial services / RegTech — EBA annual innovation conference, Money20/20 Europe, RegTech Summit (A-Team), ESMA fintech workshops, BaFin Tech, Finovate Europe, Open Banking Expo.
Insurance — InsurTech Connect Europe, EIOPA annual conference.
Legal / compliance — LegalTech Europe, compliance-technology conferences.

Per event, search (compute dates at runtime; never hardcode years):
```
"[conference name] [year] speakers" AI startup
"[conference name] [year] exhibitors" AI compliance
"[conference name] [year] agenda" "artificial intelligence"
```
If an agenda URL is found, WebFetch it to extract all speaker companies. The goal is companies that did NOT appear in the regulatory / GitHub / procurement / talent scans but show up where their customers are.

## Customer signal mining

For companies already surfaced by other scans, escalate signal quality:
- **Co-authored case studies** (stronger than logo walls): `"[company]" "case study"` co-authored with a named enterprise customer (PDF or blog).
- **Joint conference presentations:** `"[company]" "presented with" OR "co-presented"` — two companies on the same slide at a regulated-industry conference is real.
- **Enterprise employee endorsements on LinkedIn:** an enterprise employee's own post about the vendor beats any press release.
- **Integration partnership announcements + marketplaces:** check the company's press page and marketplaces — Salesforce AppExchange, Microsoft Azure Marketplace, Epic App Orchard, Guidewire Marketplace. A live marketplace listing is a workflow-integration signal.

## The absence-of-hype filter (bullish)

Paradoxically, elevate conviction for companies that combine strong Layer 1–2 signals (sandbox, procurement, compliance hires, GitHub depth) with **absence** of hype:
- Low Twitter/X presence and following.
- No AI-summit / AI-conference appearances.
- No generalist VC press (no TechCrunch, no Sifted profile).

These are often the highest-conviction thesis-aligned companies — selling to CISOs and compliance heads who don't attend AI summits, invisible to the generalist AI investor precisely because they're doing real work. After a strong Layer 1–3 hit, deliberately check for the absence of tech-press coverage, AI-conference mentions, and a large social following; if the real signal is strong AND hype is absent, elevate.

## Signal strength (merged bands)

- **Strong** — joint presentation with an enterprise customer, or invited by a regulator to present; live production-deployment demo (not a PoC).
- **Moderate** — solo production demo.
- **Weak** — panel participation only.

## Anti-patterns

- AI summits and "AI + Big Data Expo" speaker lists are the opposite of alpha — every generic AI company is there. Skip them for discovery.
- Press releases are company-authored — treat as marketing unless independently confirmed. "Featured in Forbes/Wired" is a hype signal, not a customer signal.
- Exhibitors include many companies just buying booth space; invited **speakers** at industry-specific events are the stronger signal.

---

## Date freshness

30-day rolling window on the event/publication date, computed at runtime; never hardcode years. Upcoming-event agendas count when published within the window. Apply `references/freshness-ladder.md` to every surviving row.

## Output — LONGLIST only

Unscored longlist — the orchestrator writes surviving rows into the live **Signals** DB (`62ed0d65…`) with **Channel = `eventscan`**; scoring (SSI v4.0) is downstream. No Notion writes here for new companies (updates to existing pipeline companies are permitted). Each row carries the `references/signal-format.md` fields plus mandatory dating: `source_published_date`, `detected_at`, `updated_at`, and a direct `Source URL`.

```
# EVENTSCAN Longlist — [date]
## Companies Found: [N] | Customer References: [N co-presented with named enterprise]
[Table: Company | Event | Presence Type | Co-Presenter/Customer | source_published_date | detected_at | Source URL | Strength | Thesis]
## Absence-of-Hype flags: [companies with strong Layer 1–3 signal and no hype footprint]
```

When invoked inside the weekly orchestrator, this scan spawns the `events-scanner` agent (Layer 3). The agent returns this longlist as its final message; the orchestrator dedups and scores it. Nothing here writes to Notion or disk.
