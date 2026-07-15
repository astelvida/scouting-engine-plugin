---
name: pipeline
description: >
  Manages the live Notion Companies Status board and the Decisions ledger — status transitions,
  pipeline health reports, stale-entry cleanup, and orphaned-signal maintenance when a company is
  passed, killed, or removed. Logs every status change as a Decisions row with a rationale, next
  step, and next review, and runs the dedup guard before adding entries. Use when the user says
  pipeline report, pipeline status, move a company to a stage, show P0s, what is in the pipeline,
  clean up stale entries, orphaned signals, update the board, stage a company, pass a company, or
  asks how the pipeline is looking.
---

# Pipeline — Companies Board + Decisions Ledger

Manages the live pipeline lifecycle: the **Companies** Status board and the **Decisions** ledger, backed by the **Signals** DB for orphan maintenance. Every status change is recorded as a Decisions row; nothing is passed or killed without a rationale and a next verification action.

**Live DBs:**
- Companies — `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16`
- Decisions — `196187b0-197c-4390-b0b3-c15f889b4b28`
- Signals — `62ed0d65-b863-49ae-8290-fbd5c1f11255`
- Sources / Evidence — `5c57c5ea-e639-460f-87f1-a2359800a6ba`

Read `${CLAUDE_PLUGIN_ROOT}/references/notion-schema.md` for exact fields and options, and `references/dedup-guard.md` before any add. Add the `@now - p-[changes]` comment on every create or update.

## Status board (Companies → Status board)

`Inbox → Researching → Watchlist → Active → Outreach → Portfolio` and terminal `Passed` / `Dead`.

| Value | Meaning |
|---|---|
| `Inbox` | Newly promoted; not yet worked |
| `Researching` | Active deep dive / scoring in progress |
| `Watchlist` | Real but not yet actionable; monitor for signal strengthening |
| `Active` | In focus; deserves a P0/P1 next action |
| `Outreach` | Founder outreach staged or sent (set by the outreach skill) |
| `Portfolio` | Invested |
| `Passed` | Declined — requires a rationale |
| `Dead` | Acquired, shut down, or off-thesis — requires a rationale |

## Operations

| User says | Do |
|---|---|
| "pipeline report" / "what's in the pipeline" | Report (below) |
| "move [company] to [status]" / "stage [company]" | Transition + Decisions row |
| "pass [company]" / "kill [company]" | Terminal transition — ask for the rationale first |
| "clean up stale" / "anything stale" | Stale cleanup |
| "orphaned signals" | Signals maintenance |
| "add [company]" | New entry — run the dedup guard first, confirm before writing |

## Report format

```
# Pipeline Report — W##-YYYY
Companies: N | P0: X | P1: Y | P2: Z | Diligence: D

## P0 / P1 focus
| Company | Active thesis | Latest score | Priority | Status board | Days in status | Lead signal |

## By status board
[Count per status: Inbox / Researching / Watchlist / Active / Outreach / Portfolio / Passed / Dead]

## Stale (>14 days, no movement)
| Company | Status | Days idle | Suggested action |

## Recommended actions (3 specific)
```

Read priority and score from the company's **most recent** Scorecard row (never overwrite Scorecard history — read the latest dated row).

## Transitions

`notion-update-page` on the Companies row: set **Status board**, and add the `@now - p-[changes]` comment noting the change and reason. Then log a **Decisions** row (`196187b0…`): Type (`Promote` | `Pass` | `Kill` | `Outreach` | `Meeting` | `Note`), Company relation, Rationale, **Next step** and **Next review** (both required), Date, Channel where relevant, Sources relation. **No Decision without a next verification action. Moving to `Passed` or `Dead` always requires a rationale — ask for it.**

## Stale cleanup

Flag companies where the last activity (latest Signal Date or last Status change) is > 14 days old and Status board ∉ {`Portfolio`, `Passed`, `Dead`}. For each, suggest: Advance · Watchlist · Pass. Confirm before applying, then record each change as a Decisions row.

## Orphaned-signal maintenance

When a company is passed, killed, or removed, its Signals must not be left dangling (canonical rule: flag or re-link attached signals to avoid orphans).

1. Query **Signals** (`62ed0d65…`) for entries whose `Company` relation points to the removed/archived company (or is now empty after removal).
2. For each: re-link to the surviving Company (if this was a dedup merge), or annotate the Observation `[Orphaned — parent Passed/Dead YYYY-MM-DD]` and set Action Taken = `Passed`, or leave it as a dated historical observation if it is still independently useful.
3. Present the list and the proposed action; confirm before writing.

Also surface true orphans on request: Signals with no `Company` relation at all.
