---
name: regscan
description: >
  Regulatory proximity signal scanner — the highest-alpha, lowest-noise scouting channel.
  Use when the user asks to run regscan, scan regulatory signals, check sandboxes, review EU
  AI Office or CEN-CENELEC / ISO updates, check EBA / EIOPA / ESMA / EMA innovation hubs, check
  notified-body conformity tooling, or scan national AI sandboxes and health-data authorities
  (Findata, Health Data Hub, EHDS) for European AI startup signals. Covers both theses: GAO
  (Governed Agentic Ops) and VSRAI (Vertical System-of-Record AI). Produces an unscored
  longlist; SSI scoring and Notion writes happen downstream. Triggers include run regscan,
  regulatory scan, sandbox check, Monday scan, EU AI Office updates, CEN-CENELEC scan, EBA
  innovation hub, notified body, health data authority scan.
allowed-tools: WebSearch, WebFetch
---

# REGSCAN — Regulatory Proximity Signal Scanner

Highest alpha, lowest noise. Companies in regulatory infrastructure surface **before** VC databases — they are self-selecting for compliance-native architecture. No generalist VC monitors this systematically; by the time a company is on Crunchbase, the alpha is gone.

**Output:** LONGLIST (unscored, no Notion writes for new companies).

Before starting, read these shared references at the plugin root:
- `references/source-registry.md` — canonical Layer-1 URLs and copy-paste search patterns (authoritative bookmark list; use it to target exact regulator domains).
- `references/dedup-guard.md` — check each hit against existing pipeline before treating it as new.
- `references/signal-format.md` — required fields per signal.
- `references/freshness-ladder.md` — staleness colour-coding applied at output.

Thesis tagging here is provisional. The downstream scorer applies `references/ssi-governed-agentic.md` and `references/ssi-vertical-sor.md`.

---

## Signal sub-channels

Use `references/source-registry.md` for the full, authoritative URL list. Search each channel with `site:` scoped to the registry's exact domains; append the current year dynamically — never hardcode a year. When a participant list URL is found, WebFetch it for the full roster.

### 1. National AI Act sandbox participants — GAO always; +VSRAI if sector-specific
France CNIL (`bac à sable`), Germany BfDI (`KI-Reallabor`), Spain AESIA, Netherlands AP, Italy AgID, UK ICO, Norway Datatilsynet, and the EU AI Office sandbox. Companies accepted are building compliance-native products under regulator supervision. **Strong.**

### 2. CEN-CENELEC / ISO standards contributors — GAO
JTC 21, EN 42001, ISO/IEC JTC 1 SC 42 working-group members and standards-draft contributors. Active contributor = Strong; observer = Moderate. Monthly cadence sufficient.

### 3. EU AI Office consultation submissions — GAO
Startups submitting detailed technical feedback on implementing acts / GPAI code of practice reveal capability and positioning. WebFetch the "Have Your Say" PDF submissions. Moderate → Strong for a detailed technical submission.

### 4. Sector regulator innovation hubs — VSRAI always
EBA (banking), EIOPA (insurance), ESMA (capital markets), EMA (pharma) innovation-hub acceptances, sandbox participants, AI pilot announcements. **Strong.**

### 5. National health-data authority partnerships — VSRAI
Findata (FI), Health Data Hub (FR), FDZ (DE), EHDS participants, NHS AI data access. Companies granted regulated health-data access are building on real workflow integration. **Strong.**

### 6. Notified-body conformity ecosystem — GAO (merged nuance)
Search for companies building `notified body` / `AI Act` / `conformity assessment` tooling or platforms. These are almost invisible today; conformity-assessment infrastructure is a strong GAO signal.

---

## Application vs. acceptance (hard distinction)

A sandbox **application** is a weaker signal than a sandbox **acceptance** — always flag which one the evidence shows. Do not collapse the two.

## Anti-patterns

- A company self-describing as "EU AI Act compliant" is not a regulatory signal. Require external, primary evidence (participant list, working-group roster, consultation register).
- Consultancies appear in standards bodies and hubs too. Cross-check headcount and LinkedIn; keep the focus on sub-200-employee product companies, not advisory firms.
- Stale regulator pages are noise, not alpha — apply the freshness window below.

---

## Date freshness

30-day rolling window computed at runtime. Discard signals older than 30 days unless the user explicitly requests historical data. Apply `references/freshness-ladder.md` colour-coding to every surviving row (Verified / Refresh due / Stale / Unsourced / Redundant).

## Output — LONGLIST only

This skill emits an **unscored longlist** — the orchestrator writes surviving rows into the live **Signals** DB (`62ed0d65…`) with **Channel = `regscan`**; scoring (SSI v4.0) is downstream. It does NOT write to Notion itself. If the dedup guard matches an existing pipeline company, that is an **update** (append a Signals entry / refresh its lead signal), which is always permitted.

Each row must carry the `references/signal-format.md` fields, and mandatory dating: `source_published_date` (YYYY-MM-DD or "unknown"), `detected_at` (this run's date), `updated_at`, plus a direct `Source URL`.

```
# REGSCAN Longlist — [date]
## New Companies: [N] | Updates to Existing: [N] | Signals: [N]
[Table: Company | Country | Signal | Type | source_published_date | detected_at | Source URL | Strength | Thesis]
## Notable: [cross-signal patterns]
```

When invoked inside the weekly orchestrator, this scan spawns the `regulatory-scanner` agent (Layer 1). The agent returns this longlist as its final message; the orchestrator dedups and scores it. Nothing here writes to Notion or disk.
