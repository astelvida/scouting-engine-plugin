---
name: ghscan
description: >
  GitHub technical-architecture signal scanner — separates real compliance-native builders from
  performative AI by reading code, not marketing. Use when the user asks to run ghscan, scan
  GitHub, check repo architecture, find compliance-native or EU AI Act-aware repos, assess
  governance commit velocity, check observability-as-core-module, or measure system-of-record
  integration depth (FHIR, HL7, FpML, ISO 20022, ACORD). Covers both theses: GAO (Governed
  Agentic Ops) and VSRAI (Vertical System-of-Record AI). Attributes the company behind each repo.
  Produces an unscored longlist; SSI scoring happens downstream. Triggers include run ghscan,
  GitHub scan, Tuesday scan, repo architecture, compliance repos, guardrails integration, SoR
  integration depth, FHIR integration.
allowed-tools: WebSearch, WebFetch
---

# GHSCAN — GitHub Technical Architecture Signal Scanner

High alpha. Most scouts read TechCrunch; almost none read commit histories. A company that has refactored compliance into the core since commit 1 is architecturally different from one that bolted a GDPR checkbox on in month 18. The code doesn't lie: `/audit` as a top-level module and OpenTelemetry in the first 50 commits tells you more than any pitch deck.

**Output:** LONGLIST (unscored, no Notion writes for new companies).

Before starting, read these shared references at the plugin root:
- `references/source-registry.md` — Layer-2 GitHub search patterns and dev-tool ecosystems to monitor.
- `references/dedup-guard.md`, `references/signal-format.md`, `references/freshness-ladder.md`.

Thesis tagging is provisional; the downstream scorer applies `references/ssi-governed-agentic.md` and `references/ssi-vertical-sor.md`.

**Search operator caveat:** GitHub Advanced Search operators (`language:`, `stars:`, `in:readme`, `created:`, `pushed:`) only work on github.com's own search. When using WebSearch, prefix with `site:github.com` and drop raw operators — WebSearch ignores them. Compute a `CUTOFF_DATE` = today − 30 days at runtime for github.com queries; never hardcode a year.

---

## Signal 1 — Compliance-first repo architecture (GAO)

Search rounds (append `site:github.com` for WebSearch):
```
"EU AI Act" OR "conformity assessment" OR "AI risk classification" compliance python
"model card" OR "ai audit" OR "algorithmic impact assessment" AI compliance
"guardrails" OR "human-in-the-loop" OR "agent monitoring" AI compliance
"opentelemetry" OR "langsmith" OR "arize" AI governance "audit logging" python
"ai-act" OR "aiact" OR "eu-ai-act"
```

Assess four dimensions per repo:
1. **Observability architecture** — is `/monitoring`, `/observability`, or `/audit` present from early commits and a hard dependency? Core module vs. add-on.
2. **Compliance dependency stack** — `guardrails-ai`, `nemo-guardrails`, `instructor`, `outlines`, `litellm`, `langsmith`, `arize` in deps.
3. **Governance commit velocity** — ratio of commits touching governance files vs. core over the last 30 days. 30/70+ = conviction; <10/90 = theatre. Zero commits in 30 days = inactive, flag regardless of stars.
4. **HITL patterns** — human-in-the-loop hooks and audit trails in the agent orchestration layer.

Strength: Strong (core module + early) / Moderate (retrofit).

## Signal 2 — SoR integration depth (VSRAI)

```
site:github.com "FHIR" OR "HL7" OR "DICOM" python AI
site:github.com "FpML" OR "ISDA CDM" OR "ISO 20022" python AI
site:github.com "ACORD" OR "Guidewire" OR "Duck Creek" OR "Temenos" OR "Epic" AI
```

Assess: schema alignment (real FHIR/FpML/ACORD schemas — bidirectional or read-only?), domain vocabulary (SNOMED, Bloomberg identifiers, AML typologies, underwriting logic in core code), workflow modelling, and domain-specific audit logging.

Strength: Strong (bidirectional + workflow) / Moderate (read-only).

---

## Company-behind-repo attribution (merged nuance)

A repo is only a lead once you can attribute it to a company. After a repo passes the architecture check:
1. Is the GitHub org a **company org** or a personal account?
2. Are the contributors EU-based and company-affiliated? Inspect their profiles.
3. Check `package.json` / `pyproject.toml` author and homepage fields for a company name.
4. Search the org name on LinkedIn and Crunchbase to confirm startup vs. research project.

## Anti-patterns

- **Stars are not a signal.** Regulated enterprise buyers don't care about GitHub popularity; do not rank on stars.
- A README that mentions the EU AI Act means nothing — read the code structure.
- Research/academic repos (university-email contributors, no company affiliation) are not pipeline targets.
- **Forks of major OSS (LangChain, LlamaIndex, NeMo Guardrails) are usually wrappers.** Check the original (non-merge) commits before treating a fork as a builder.

---

## Date freshness

90-day window for repo discovery, 30-day window for activity signals; compute both at runtime, never hardcode years. Apply `references/freshness-ladder.md` to every surviving row.

## Output — LONGLIST only

Unscored longlist — the orchestrator writes surviving rows into the live **Signals** DB (`62ed0d65…`) with **Channel = `ghscan`**; scoring (SSI v4.0) is downstream. No Notion writes here for new companies (updates to existing pipeline companies are permitted). Each row carries the `references/signal-format.md` fields plus mandatory dating: `source_published_date`, `detected_at`, `updated_at`, and a direct `Source URL`.

```
# GHSCAN Longlist — [date]
## New Companies: [N] | Updated: [N] | Signals: [N]
[Table: Company/Repo | Signal Type | Architecture Pattern | source_published_date | detected_at | Source URL | Strength | Thesis]
## Architecture Quality: [repos with governance commit ratio >25% or bidirectional SoR]
```

When invoked inside the weekly orchestrator, this scan spawns the `github-scanner` agent (Layer 2). The agent returns this longlist as its final message; the orchestrator dedups and scores it. Nothing here writes to Notion or disk.
