---
name: outreach
description: >
  Drafts signal-anchored cold outreach emails for P0 and P1 European AI founders under Sevda
  Anefi's name. Anchors each 150-word-max email on the exact signal that surfaced the company,
  runs a contact-email waterfall, stages the draft in Gmail, sets the company's Status board to
  Outreach, and logs a Decisions row. Runs on the default model for writing quality and NEVER
  auto-sends. Use when the user says draft outreach, write a cold email to a company, outreach to
  P0s, contact a founder, reach out to a company, prepare emails, or asks how to email a founder.
---

# Outreach — Signal-Anchored Founder Emails

Enriches → drafts → saves to Gmail → updates the board + ledger. **Never auto-sends.** This skill runs on the **default model** for maximum writing quality (do not delegate the drafting to a smaller model).

**Sender:** Sevda Anefi · sevda.m.anefi@gmail.com

**Live DBs:**
- Companies — `f0d6a68b-1497-41ef-9b4f-d6b0e8f35e16`
- Decisions — `196187b0-197c-4390-b0b3-c15f889b4b28`
- Signals — `62ed0d65-b863-49ae-8290-fbd5c1f11255`

Read `${CLAUDE_PLUGIN_ROOT}/references/notion-schema.md` and `references/tool-map.md`. Add the `@now - p-[changes]` comment on every Notion write.

## Input
- Single: "/outreach [company]".
- Batch: "outreach to P0s" → query Companies for the current-priority set (P0 first) whose Status board is `Active` (or the latest Scorecard is P0). Process one company at a time.

If the company has not been enriched yet, flag it and suggest running `enricher` first.

## Fetch signal context
From the Company row: active Thesis, Stage, Status board, One-liner, Website, Country. From the latest Scorecard: Thesis Score, Decision Priority, Evidence Notes. From Signals: the specific dated observation that surfaced the company. **The lead signal is the email anchor.**

## Founder enrichment (parallel)
- Apify `dev_fusion/Linkedin-Profile-Scraper` — founder LinkedIn.
- Apify `harvestapi/linkedin-company` — headcount.
- WebSearch — website, press, blog, talks.

Extract: founder first name, a credibility-building previous role, and specific technical choices to reference.

## Draft the email (≤ 150 words)
1. **Hook (1 sentence):** the exact signal — not "I was researching European AI."
2. **Conviction (1–2 sentences):** why GAO or VSRAI fits *their* exact product/architecture.
3. **Credibility (1 sentence):** Sevda's background — JPMorgan SPG → Morgan Stanley S&T → production engineering (DAZN, Duffel, Funding Circle) → built a therapy chatbot before LLMs were a category → now thesis-led European AI scouting. Earned, not name-dropped.
4. **Ask (1 sentence):** a 20-minute call on one specific technical question.
5. **Kicker (1 line):** company-specific — would not work for any other founder.

**Voice:** sub-10-word subject line; em-dash rhythm; precise, never round numbers. Ban: "ecosystem", "space", "exciting", "passionate", "landscape", "love what you're building".

## Self-check (fail → revise before saving)
Word count ≤ 150 · signal in the hook · no clichés · specific subject line · specific kicker · light, single ask.

## Contact email waterfall (try in order)
1. `mcp__Apify__code_crafter-slash-leads-finder`
2. Apollo MCP `apollo:enrich-lead` (if connected)
3. `WebFetch` the company contact/team page
4. Flag for manual (LinkedIn InMail or website form). **Never guess, and never use `info@` without explicit confirmation.**

## Stage & update
1. `gmail_create_draft` — To: founder email (or flag if unknown); Subject: signal-referencing, < 10 words; Body: per template.
2. **Companies** (`f0d6a68b…`): set Status board → `Outreach`; add the `@now - p-[changes]` comment.
3. **Decisions** (`196187b0…`): log a row — Type = `Outreach`, Company relation, Rationale (the signal anchor + why now), Channel (`Email` | `LinkedIn` | `Intro` | `Event` | `Internal`), **Next step** and **Next review** (both required, e.g. "follow up if no reply by [date]"), Date, Sources relation.
4. Return the draft link for review in Gmail.

## Rules
- **NEVER** call `gmail_send_message`. Draft only — a human sends.
- One email per company; do not spam multiple team members.
- If Status board is already `Outreach` or later, skip unless the user explicitly requests re-outreach.
- No Decision without a Next step + Next review.

## Output
```
# OUTREACH STAGED — [Company]
Draft ID: [id] | To: [email] | Subject: [subject line]
Channel: Email | Status board → Outreach | Decisions row logged (Next review: [date])
Status: Ready for review in Gmail drafts (NOT sent)
```
