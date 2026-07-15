# Dedup Guard — 4-Step Cascade

Run this cascade before ANY **Companies DB** write (create or update). On 27 March 2026, three sweeps created ~30 duplicates (TORTUS AI ×3, Alinia ×3, Nexos.ai ×3) because this wasn't enforced. The cascade below is the fix — never skip it.

**Live targets:** Companies DB `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16` · Signals DB `62ed0d65-b863-49ae-8290-fbd5c1f11255`. The old Dealflow (`6abacccb`) and Signal Log (`d67eb9f0`) DBs are archived — never search or write them.

## Steps

1. **Exact domain match** — The live Companies DB stores the domain inside the `Website` URL field (there is no separate `Domain` field). Normalize the candidate's domain (strip `https://`, `www.`, trailing slash) and compare against the host of each existing `Website`. Match → use that entry.

2. **Fuzzy company name match** — Search the Companies DB by name (`notion-search`). As an LLM, manually compare `Company` titles for: typos, capitalisation, missing/extra spaces, word order (e.g., "Deeploy" vs "DeepLoy"), suffixes ("TORTUS" vs "Tortus AI", "RegFlow" vs "RegFlow GmbH"), and .ai / Inc. / Labs suffixes. If the names could plausibly refer to the same company, treat as a match and verify. **When in doubt, ask the user — never guess.**

3. **LinkedIn URL match** — The live Companies DB has **no LinkedIn field**, so this check can't hit a stored column. Run it against your working evidence instead: if the candidate's LinkedIn company page matches one already captured in a linked **Sources / Evidence** row (`URL`) for an existing company, that's the same company. `[Adapted — flag]` if a LinkedIn field is later added to the Companies DB, match against it directly here.

4. **Website URL match** — Search by `Website`. Normalize URLs (strip `www.`, trailing slash, protocol) before comparing. This overlaps step 1; run it as a full-URL cross-check to catch subpath/locale variants.

## Decision

- **ANY match on ANY step** → UPDATE the existing entry. Do NOT create new.
- **No match on ALL 4 steps** → safe to CREATE new entry.
- **Ambiguous** → ask the user before writing. Never guess.

## On match — update, re-signal, and re-score

When a match is found (existing company), in the live pipeline:

1. Update the existing **Company** row's mutable fields as warranted (`Status board`, `Stage`, `One-liner`, `Website`).
2. Log the new observation as a **Signal** in the Signals DB, related to the Company and to its supporting **Sources / Evidence** row(s) — do not stuff it into the Company row. See `signal-format.md`.
3. **Re-score by creating a NEW dated Scorecard row** in Scorecards DB (`8104b7df-74ed-4b8a-9ceb-0601f2480a0e`). **Never overwrite** a prior Scorecard — history is preserved. Set `Thesis Score`, `Evidence Confidence`, `Falsifier Status`, `Rubric Version` = `SSI v4.0`, `Date scored`, and re-derive `Decision Priority` from the SSI v4.0 decision matrix (falsifier state + confidence + score band).
4. Note the score delta in the new Scorecard's `Evidence Notes`, e.g. `"SSI 62 → 71 (+9) after CNIL sandbox confirmation 2026-04-10"`.
5. Add the Notion comment on each touched record: `@now - p-[the changes made]`.

## Implementation

```
# Pseudocode for every skill that writes to the Companies DB:
1. notion-search(query=company_name, database=f0d6a68b…)   # Companies DB
2. For each result: check Website domain, name similarity, linked-Sources LinkedIn, full Website URL
3. If match  -> note the existing page_id; update + log new Signal + create new dated Scorecard
4. If no match -> create new Company, but confirm with the user first
```

## Signal dedup

Before creating a Signals DB row, search the Signals DB for existing entries with the same Company + event + approximate date. Don't re-log a signal already captured from a different scan run. A re-logged duplicate is marked 🟨 Redundant per `freshness-ladder.md` rather than created as a new Signal; link any additional source to the existing Signal's `Sources` relation instead.
