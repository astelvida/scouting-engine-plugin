# Signal Entry Format — LIVE Signals DB

How to write a row in the live **Signals DB** (`62ed0d65-b863-49ae-8290-fbd5c1f11255`). A Signal is a dated observation worth tracking, tied to one Company and to its supporting Sources.

> The old Signal Log DB (`d67eb9f0`) is **archived** — never write to it. Its "three mandatory timestamps" model no longer lives on the signal; dating and verification now live on the **Sources / Evidence DB** (see [Where the timestamps went](#where-the-timestamps-went)).

## Naming convention

Signal title (the `Signal` field): `"Company — Event (key detail)"`.

Examples:
- "Deeploy — Dutch AP AI sandbox acceptance, March 2026"
- "TORTUS AI — FHIR bidirectional EHR write-path, NHS trust deployment"
- "RegulateFlow — CEN-CENELEC JTC 21 active contributor"
- "SettleAI — Procurement Win (EUR450K, ECB)"
- "Sarah Chen — VP Compliance at Barclays → Head of Product at Alinia"

## Fields (live Signals DB)

Every Signal row uses exactly these fields:

| Field | Type | How to populate |
|---|---|---|
| Signal | title | "Company — Event (key detail)" |
| Observation | text | 2–3 sentences: what was found, why it matters, how it dates. Separate fact from interpretation. |
| Channel | select | One of: `regscan` · `ghscan` · `procscan` · `talentscan` · `eventscan` · `grantscan` · `patentscan` · `spinoutscan` · `manual` |
| Evidence Strength | select | `Strong` · `Medium` · `Weak` |
| Date | date | Date of the observation |
| Action Taken | select | `Logged only` · `Added to pipeline` · `Updated existing` · `Deep-dive triggered` · `Passed` |
| Company | relation | → Companies DB (`f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16`) — create/link the company first |
| Sources | relation | → Sources / Evidence DB (`5c57c5ea-e639-460f-87f1-a2359800a6ba`) — link the dated evidence row(s) |

The nine `Channel` values map one-to-one to the sourcing scans. Pick the channel that actually surfaced the signal; use `manual` only when no scan applies.

## Where the timestamps went

The retired Signal Log required three timestamps on the signal itself (`source_published_date`, `detected_at`, `updated_at`). In the live model those responsibilities move to the **Sources / Evidence DB**, one dated row per source and per load-bearing claim:

| Old concept | Lives now on Sources / Evidence as |
|---|---|
| `source_published_date` (when the evidence was published) | `Source date` **+** `Source date basis` = `Published` |
| — (was implicit) | `Source date basis` = `Updated` / `Effective` / `Captured` for non-publication dates |
| `detected_at` / `updated_at` (when we saw / last touched it) | `Last verified` (date the claim was last re-checked) |

So: the **Signal** carries a single `Date` (the observation date). The **evidence dating** — publication vs update vs effective vs capture, plus last-verified — is recorded on the linked Sources row via `Source date`, `Source date basis`, and `Last verified`. This is what drives the `Freshness` formula on the Sources DB.

## Evidence must be linked, not asserted

A Signal with no linked Sources row is unsupported. Before writing a Signal:

1. Create or update the **Sources / Evidence** row(s): set `URL`, `Publisher`, `Type`, `Claim`, `Claim Type` (`Fact` / `Inference` / `Uncertainty`), `Confidence`, `Source date`, `Source date basis`, `Last verified`.
2. Create or link the **Company** row.
3. Write the **Signal**, relating it to both.

This satisfies the minimum record rule: no Company without a supporting Signal and Evidence.

## Freshness attachment

Freshness is computed on the **Sources / Evidence DB** (`Freshness` formula) from `Source date` / `Source date basis` / `Last verified`, and feeds each source's `Confidence`. See `freshness-ladder.md` for the 5-state ladder (🟩 ≤90d · 🟧 90–180d · 🟥 >180d or contradicted · 🟦 unsourced · 🟨 redundant) and how it caps confidence. A signal built only on stale (🟥) or unsourced (🟦) evidence informs context only; it does not lift a Scorecard.

## Pre-write checklist

Block the write if any item fails:

- [ ] `Signal` title follows "Company — Event (key detail)"
- [ ] `Channel` set to the scan that surfaced it (or `manual`)
- [ ] `Evidence Strength` set
- [ ] `Date` (observation date) set
- [ ] `Action Taken` set
- [ ] `Company` relation linked
- [ ] At least one `Sources` relation linked, and that Sources row has `URL` + `Source date` + `Source date basis` + `Last verified`
- [ ] Dedup checked — not a re-log of an existing signal (see `dedup-guard.md`)
- [ ] Notion comment added after title: `@now - p-[the changes made]`

## Rules

- Never log the same event from a different source as a new Signal — link the extra source to the existing Signal's `Sources` relation instead.
- Check the Signals DB for existing entries before creating (signal dedup — see `dedup-guard.md`); a duplicate is marked 🟨 Redundant, not created anew.
- All dates are dynamic — compute relative to the run date, never hardcode a year.
- Two theses only: GAO or VSRAI. The active thesis lives on the Company / Scorecard, not on the Signal.
