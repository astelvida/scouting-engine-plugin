---
name: weekly
description: >
  Master orchestrator for the weekly European AI scouting run. Dispatches the five scanner
  agents (regulatory-scanner, github-scanner, procurement-scanner, talent-scanner,
  events-scanner) in parallel, then runs the live Notion write chain — Sources/Evidence →
  Signals → Companies → Scorecards → Decisions — with a human review gate before every write
  and every email. Scoring runs through the ssi-scorer skill on the SSI v4.0 decision matrix;
  evidence confidence stays separate from score; outreach is drafted, never auto-sent. Produces
  a top-10-max ranked report plus a watchlist. Use when the user says run the weekly scan,
  weekly scouting run, run all channels, full pipeline scan, run the scouting engine, Monday
  scan, or asks where this week's run stands. For a single channel, use that channel's scanner
  or skill instead.
---

# Weekly — Scouting Run Orchestrator

Runs the full weekly workflow: **SCAN → WRITE CHAIN → SCORE + ENRICH → DECIDE + OUTREACH**, with a human review gate before every Notion write and every email. Scanner agents return unscored longlists only. All scoring runs through the `ssi-scorer` skill on the **SSI v4.0** anchor rubric and decision matrix. Nothing is emailed automatically.

Canonical rules live in `${CLAUDE_PLUGIN_ROOT}/CLAUDE.md` (does not auto-load — read it if unsure). Shared context: `${CLAUDE_PLUGIN_ROOT}/references/notion-schema.md` (live 5-DB schema + IDs), `dedup-guard.md`, `signal-format.md`, `freshness-ladder.md`, `tool-map.md`.

## Live pipeline DBs (write chain)

Operating flow: **Sources / Evidence → Signals → Companies → Scorecards → Decisions.** Never write to any archived DB.

| DB | ID | Role |
|---|---|---|
| Sources / Evidence | `5c57c5ea-e639-460f-87f1-a2359800a6ba` | Evidence spine — one dated row per source and per load-bearing claim |
| Signals | `62ed0d65-b863-49ae-8290-fbd5c1f11255` | Dated observations (Channel, Evidence Strength, Date, Sources relation) |
| Companies | `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16` | Promoted entities — one active Thesis (GAO/VSRAI), Stage, Status board |
| Scorecards | `8104b7df-74ed-4b8a-9ceb-0601f2480a0e` | SSI v4.0 assessments — append-only, never overwrite history |
| Decisions | `196187b0-197c-4390-b0b3-c15f889b4b28` | Action ledger — every row needs Next step + Next review |

**Minimum record rules (enforce at every write):**
- No **Company** without a supporting **Signal** and **Evidence** row.
- No **Scorecard** without Sources, all eight anchors, an Evidence Confidence, and a Falsifier Status.
- No **Decision** without a next verification action (Next step + Next review).
- Weak public evidence creates **uncertainty**, not negative evidence. Record company-reported traction as company-reported until independently corroborated.
- **Never overwrite Scorecard history** — each scoring pass is a new dated row.

**Comment convention:** on every create or update across any DB, add a comment after the title: `@now - p-[the changes made]`.

---

## Pre-Flight

1. **Compute week label** `W##-YYYY` from today's date. Never hardcode the year.
2. **Compute the 30-day signal window** from today. Every scanner is told to reject anything older.
3. **Verify MCP connections** (per `references/tool-map.md`):
   - Notion — test with `notion-search` against the live Companies DB (`f0d6a68b…`). If it fails, STOP: the pipeline cannot write without it.
   - Gmail — test with `gmail_get_profile`. If it fails, note it and continue; skip the outreach phase.
   - Apify — check whether Apify tools are present. Optional — scanners fall back to WebSearch.
4. **Check pipeline state:** count Companies by Status board; count Signals from the past 7 days. If more than ~10 signals are already logged this week, confirm with the user this is not an accidental re-run.
5. **Present the plan and the connector status, then confirm** before proceeding.

---

## Phase 1 — SCAN (5 scanner agents, in parallel)

Dispatch all five scanner agents **in ONE message** (one turn, five `Agent` tool calls) so they run truly in parallel. They are first-class plugin subagents — call them by name; each already carries its own instructions, Sonnet model, and `WebSearch`/`WebFetch`-only tool restriction, so the prompt only needs the runtime parameters.

```
In a single message, launch:

  subagent_type: scouting-engine:regulatory-scanner
    "Execute regulatory scanning for week W##-YYYY, signal window: last 30 days.
     Return your structured longlist as your final message."

  subagent_type: scouting-engine:github-scanner
    "Execute GitHub architecture scanning for week W##-YYYY, activity window: last 30 days.
     Return your structured longlist as your final message."

  subagent_type: scouting-engine:procurement-scanner
    "Execute TED/CORDIS procurement scanning for week W##-YYYY, signal window: last 30 days.
     Return your structured longlist as your final message."

  subagent_type: scouting-engine:talent-scanner
    "Execute talent-movement scanning for week W##-YYYY, signal window: last 30 days.
     Return your structured longlist as your final message."

  subagent_type: scouting-engine:events-scanner
    "Execute industry-event scanning for week W##-YYYY.
     Return your structured longlist as your final message."
```

Each scanner returns its longlist **as its final assistant message** — the orchestrator reads that returned text, nothing else. Scanners never write to Notion or to files. Each row carries its `Channel` value equal to the scanner name (`regscan` / `ghscan` / `procscan` / `talentscan` / `eventscan`).

**Error handling — empty or failed agent.** If any agent errors, times out, or returns an empty table (header plus "no qualifying signals in window"), do not silently drop that channel. Re-run that one channel **inline and sequentially** using the matching scan logic (invoke the corresponding scanner again, or run the channel's searches directly with WebSearch/WebFetch). Note in the report whether the channel ran clean, was re-run, or genuinely returned nothing.

### Merge & Deduplicate

Consolidate all five longlists. Merge by company name with fuzzy matching ("Deeploy BV" = "Deeploy"; run the cascade in `references/dedup-guard.md` conceptually):
- Accumulate every channel a company appeared in.
- Keep the strongest lead signal (Layer 1 regulatory > Layer 2 technical > Layer 3 market).
- **Cross-channel validation:** the same company in 2+ channels is a materially stronger signal — flag these.
- Match each candidate against existing Companies (`f0d6a68b…`) so an existing entity is UPDATED, never duplicated.

### HUMAN REVIEW GATE

Present the merged, deduped set: total companies discovered, total signals, and which companies appeared in 2+ channels. **No writes yet** — the write chain begins in Phase 2 after confirmation.

---

## Phase 2 — WRITE CHAIN: Sources/Evidence → Signals → Companies (gated)

After the user confirms, write the surviving longlist into the live chain, in order. Add the `@now - p-[changes]` comment on every create/update.

**Step A — Sources / Evidence (`5c57c5ea…`).** For each load-bearing claim behind a surviving signal, create a dated row: Source (title), URL, Publisher, Type (`Primary / Regulatory` | `Company` | `Press` | `Database` | `Analyst` | `Other`), Claim, **Claim Type** (`Fact` | `Inference` | `Uncertainty`), Confidence (`High` | `Medium` | `Low`), Source date + Source date basis (`Published` | `Updated` | `Effective` | `Captured`), Last verified. Keep facts and interpretation on separate rows.

**Step B — Signals (`62ed0d65…`).** Create one Signal per dated observation: Signal (title), Observation, **Channel** = scanner name (`regscan` / `ghscan` / `procscan` / `talentscan` / `eventscan`, or `manual` for orbit-discovered), **Evidence Strength** (`Strong` | `Medium` | `Weak`), **Date**, Action Taken, and the **Sources** relation to Step A. For an existing company, set Action Taken = `Updated existing` and relate to that Company.

**Step C — Companies (`f0d6a68b…`).** Promote a candidate to a Company only when it has a supporting Signal **and** Evidence (minimum record rule). Fields: Company (title), **Thesis** = exactly one active thesis (`GAO` | `VSRAI` — never both; note any secondary read in the Scorecard later), Stage, **Status board** = `Inbox` on first promotion (advance to `Researching` when a deep dive starts), Country, One-liner, Website, and the **Sources** relation. Back-relate the Signal's Company.

### HUMAN REVIEW GATE

Present the Sources/Signals/Companies written and confirm before scoring.

---

## Phase 3 — SCORE + ENRICH (sequential)

**Step A — Enrich (via `enricher`).** For companies heading into scoring at `Researching`, run `enricher` first (funding, headcount, investors, team, domain-ratio, contacts). Enrichment writes into Companies + Sources/Evidence (Confidence + Claim Type per claim). Skip any already enriched this week.

**Step B — Score (via `ssi-scorer`).** Invoke `ssi-scorer` over the promoted companies. It scores the **active thesis only** on the SSI v4.0 anchor rubric, keeps Evidence Confidence separate from the score, sets a three-state Falsifier Status, records Risk Overlays, and assigns a **Decision Priority** from the matrix:

| Condition | Decision Priority |
|---|---|
| Falsifier Triggered | Pass or Kill (document reason) |
| Falsifier Unresolved | Diligence |
| Low Evidence Confidence | Diligence (regardless of score) |
| Clear + High/Medium confidence + score 80–100 | **P0** |
| Clear + High/Medium confidence + score 65–79 | **P1** |
| Clear + High/Medium confidence + score 50–64 | **P2** |
| Clear + High/Medium confidence + score < 50 | **P3 / Pass** |

`ssi-scorer` writes each pass as a **new dated Scorecard row** (`8104b7df…`) — never overwriting history — with Sources, all eight anchors, Evidence Confidence, Falsifier Status, Decision Priority, and Rubric Version = `SSI v4.0`.

### HUMAN REVIEW GATE

Present combined enrichment + scoring results. **Confirm before Scorecard writes.**

---

## Phase 4 — DECIDE + OUTREACH (sequential)

**Step A — Decisions (`196187b0…`).** For each scored company, log a Decisions row: Type (`Promote` | `Pass` | `Kill` | `Outreach` | `Meeting` | `Note`), Rationale, **Next step** and **Next review** (both required — no Decision without a next verification action), Date, and Channel where relevant. Advance the company's Status board to match (e.g. Promote → `Active`, Pass → `Passed`, Kill → `Dead`).

**Step B — Outreach (via `outreach`, P0 only).** Invoke `outreach` for P0 companies. It stages Gmail drafts, sets Companies Status board → `Outreach`, and logs a Decisions row (Type = `Outreach`, Channel, Next step, Next review). Skip any company already at `Outreach` or later.

### HUMAN REVIEW GATE

The user reviews drafts in Gmail. **Do not send.** No `gmail_send_message`, ever.

---

## Weekly Report — top 10 max + watchlist

The goal is the **10 companies** with the strongest thesis fit, freshest signal stack, and clearest next action — not the longest list. Require ≥ 3 independent signal channels for a company to enter the top 10, unless one signal is exceptionally strong (named public procurement award, regulator-backed deployment, official sandbox participation, official standards-body role, or a named regulated-customer case study with workflow detail).

```
# Weekly Scouting Report — W##-YYYY

## Run scope
Date: | Run mode: weekly | Thesis scope: GAO + VSRAI | Geography: Europe
Stage scope: | Exclusions (raised < 6 months, unless reference comp): | Channels run:

## Summary
[3 sentences: companies scanned, signals found, scores assigned, outreach staged.]

## Ranked Top 10 (max)
| Rank | Company | Active thesis | Thesis Score | Decision Priority | Evidence Confidence | Falsifier | HQ | Stage | Key signal | Next action |
|---:|---|---|---:|---|---|---|---|---|---|---|

## New companies promoted: N
| Company | Channel(s) | Active thesis | Score | Priority | Status board |

## Signals logged: N
| Channel | Count |

## Score changes (new dated Scorecard rows)
| Company | Previous score/priority | New score/priority | What moved |

## Watchlist (below top 10 / needs a channel)
| Company | Reason to monitor | Missing signal | Next review date |

## Stale pipeline (>30 days without signal)
| Company | Last signal date | Suggested action |

## Outreach queue (DRAFTS — do not send without review)
| Company | Draft link | Subject |

## Source quality notes
Stale claims: | Unsourced claims: | Dead links: | Duplicate entities: | Rows needing manual review:
```

---

## Error Handling

- Notion MCP fails → STOP; cannot write without DB access.
- Gmail MCP fails → skip the outreach phase, note in report.
- Apify unavailable/timeout → scanners fall back to WebSearch for that channel.
- Scanner agent fails or returns empty → re-run that one channel inline and sequentially; note it in the report.
- Dedup ambiguous → err toward UPDATE, never create a duplicate; when genuinely unsure, ask the user.
- A minimum record rule cannot be met (e.g. no Evidence for a Company) → do not write that record; flag what is missing.
- Never skip a human review gate.
