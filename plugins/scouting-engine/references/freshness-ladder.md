# Freshness Ladder

The 5-state ladder that converts a source's age (and contradiction status) into a visible freshness state. In the live pipeline this is **already implemented as the `Freshness` formula on the Sources / Evidence DB** (`5c57c5ea-e639-460f-87f1-a2359800a6ba`). This file is the conceptual model behind that formula and the rule for how freshness flows into confidence.

Freshness is computed from the Sources row's `Source date` (interpreted via `Source date basis` = `Published` / `Updated` / `Effective` / `Captured`) and `Last verified`, relative to the current run date. Compute age dynamically — never hardcode a year.

## The five states

| State | Label | Trigger | Confidence ceiling |
|---|---|---|---|
| 🟩 | **Verified** | Source dated or re-verified within the last **90 days** (≤90d) | May support **High** source confidence |
| 🟧 | **Refresh due** | **90–180 days** old, not yet contradicted | Caps at **Medium** source confidence; queue a re-check |
| 🟥 | **Stale** | **>180 days** old, OR contradicted by a newer primary source | **Low** source confidence; context only — must not lift a Scorecard alone |
| 🟦 | **Unsourced** | No URL / no date on file | **Cannot** contribute; flag for manual sourcing |
| 🟨 | **Redundant** | Duplicative of an existing source/signal (same Company + claim + approximate date) or otherwise non-contributory | Excluded; do not double-count |

Boundaries are inclusive at the lower edge: 0–90d = 🟩, 90–180d = 🟧, >180d = 🟥. A source that is fresh by date but directly contradicted by a newer primary source drops straight to 🟥 regardless of age.

## How it attaches to a source

Every Sources / Evidence row resolves to exactly one freshness state, recomputed whenever the row is touched:

1. No `URL` or no date → 🟦 **Unsourced**.
2. Duplicative of an existing source/signal (see `dedup-guard.md`) → 🟨 **Redundant** (do not create a new row).
3. Otherwise compute `age = run_date − (Last verified, else Source date)`:
   - ≤90d → 🟩, 90–180d → 🟧, >180d → 🟥.
4. If a newer primary source contradicts the claim → force 🟥; note the contradiction in the `Claim` / linked Signal `Observation`.
5. Re-verifying a source resets it to 🟩 by updating `Last verified` to the current date.

Freshness is dynamic. On every refresh run, 🟩 sources age into 🟧 and 🟥 unless re-verified.

## How it feeds Confidence (two distinct fields)

Freshness feeds **two** confidence fields, and it is **not** identical to either:

1. **Sources / Evidence `Confidence` (High / Medium / Low)** — per-source. The freshness state is the **ceiling** on this, not a floor:
   - 🟩 → up to High · 🟧 → up to Medium · 🟥 → Low (context only) · 🟦 → not scored · 🟨 → not scored.
   - A 🟩 source can still be Low confidence for other reasons (weak publisher, single channel, `Claim Type` = `Uncertainty`); freshness merely caps it by age.

2. **Scorecard `Evidence Confidence` (High / Medium / Low)** — assessment-wide. **This is NOT the freshness ladder.** Per the SSI v4.0 rubric, Evidence Confidence describes **knowledge coverage** — how well-corroborated the load-bearing claims are — **not age**:
   - **High:** current primary/company evidence plus independent corroboration; material architecture, deployment and buyer claims verified.
   - **Medium:** ≥2 credible sources, no major contradiction; one or more load-bearing claims unverified.
   - **Low:** company-only, stale or indirect evidence; material claims unresolved.

   Freshness contributes to Evidence Confidence (stale evidence pushes toward Low) but does not set it. A Scorecard can rest on 🟩 sources and still be Medium/Low if key claims lack independent corroboration; conversely, corroboration cannot rescue an assessment built only on 🟦/🟥 evidence.

## How it affects scoring and priority

- **Scoring gate:** only 🟩 and 🟧 sources may support a Thesis Score anchor. 🟥 sources inform narrative/context but cannot lift an anchor unless they are the *only* evidence — in which case note the age explicitly and hold source confidence at Low. 🟦 and 🟨 never score.
- **Priority interaction (SSI v4.0 decision matrix):** priority is not a score-only tier. Per the rubric, **Low Evidence Confidence → Diligence regardless of Thesis Score**, and an **Unresolved falsifier → Diligence**. So an assessment resting mostly on 🟧/🟥 sources will usually land in **Diligence**, not P0/P1 — flag it and schedule a refresh before acting. Only `Clear` falsifier + High/Medium confidence lets the score band map to P0 (80–100) / P1 (65–79) / P2 (50–64) / P3 (<50).

## Quick reference

```
🟩 Verified    ≤90d                 → source conf up to High,   scores
🟧 Refresh due 90–180d              → source conf up to Medium, scores (re-check queued)
🟥 Stale       >180d / contradicted → Low,        context only
🟦 Unsourced   no URL/date          → not scored, needs sourcing
🟨 Redundant   duplicate            → excluded

Freshness ≠ Scorecard Evidence Confidence.
Freshness = age of a source. Evidence Confidence = knowledge coverage of the whole assessment.
```
