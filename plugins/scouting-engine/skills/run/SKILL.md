---
name: run
description: Dispatcher for scouting-engine run modes — weekly, thesis:gao, thesis:vsrai, sector:healthcare|finserv|insurance|public, refresh:company-name, validate:longlist, archive:candidates. Use when the user types /scouting-engine:run followed by a mode to launch a scoped scouting run, a single-company refresh, or pipeline maintenance.
argument-hint: [mode] [target]
disable-model-invocation: true
allowed-tools: Agent, Read, WebSearch, WebFetch
---

# run — Scouting Engine Run Dispatcher

Thin router for the scouting-engine. Invoked explicitly as `/scouting-engine:run [mode] [target]`. It parses the mode, then hands the actual work to the correct downstream skill scoped appropriately. It does NOT re-implement any workflow — every branch delegates.

## Argument parsing

Dispatch on the raw `$ARGUMENTS` string.

- `$0` is the first token — the **mode** (e.g. `weekly`, `thesis:gao`, `refresh:Deeploy`).
- Everything after `$0` is the **target** (e.g. a company name for `refresh`).
- A mode may carry its target inline after a colon (`refresh:Deeploy`) or as a following token (`refresh Deeploy`). Accept both: strip the `refresh:` prefix from `$0`; if what remains is empty, use the following tokens as the target.
- Normalize the mode to lowercase before matching. Match on the prefix before `:` for the family (`thesis`, `sector`, `refresh`, `validate`, `archive`) and the suffix for the specific mode.

If `$ARGUMENTS` is empty or the mode does not match any row in the table below, **list the modes (see "Unrecognized" section) and stop.** Do not guess a mode.

## Dispatch table

| Mode (`$0`) | Delegate to | Scope handed to the delegate |
|---|---|---|
| `weekly` | `weekly` skill | Full two-thesis run (GAO + VSRAI). Produce top 10 max. |
| `thesis:gao` | `weekly` skill | GAO only. Focus: EU AI Act, DORA, NIS2, runtime governance, auditability, observability, policy enforcement, evals, HITL, regulated deployment permission. |
| `thesis:vsrai` | `weekly` skill | VSRAI only. Focus: system-of-record integration, regulated workflow data, write-back, workflow ownership, compliance logic, switching cost. |
| `sector:healthcare` | `weekly` skill | Sector filter: EHDS, MDR, IVDR, NHS, EHR/FHIR, clinical workflow, patient admin, clinical documentation/coding, regulated health data. |
| `sector:finserv` | `weekly` skill | Sector filter: DORA, AMLA, MiFID, AML/KYC, fraud, core banking, risk review, customer remediation, audit trails, operational resilience. |
| `sector:insurance` | `weekly` skill | Sector filter: Solvency II, claims, underwriting, fraud, policy admin, broker workflow, audit trails, regulated evidence. |
| `sector:public` | `weekly` skill | Sector filter: procurement, govtech, case management, citizen services, benefits, public administration, critical infrastructure, auditability. |
| `refresh:company-name` | `pipeline` + `ssi-scorer` | Single-company update: re-check current facts, sources, stale claims, funding status, team, product docs; re-score on SSI v4.0 via `ssi-scorer` (a new dated Scorecard row); update the Company entry via `pipeline`. Target = the company name. |
| `validate:longlist` | `pipeline` skill | Maintenance: check stale claims, dead links, duplicates, source quality, company eligibility, signal independence, out-of-scope rows. |
| `archive:candidates` | `pipeline` skill | Maintenance: identify weak, stale, duplicate, non-thesis, overfunded, or recently funded candidates for archive; flag their attached signals (avoid orphaned signal entries). |

## Routing rules

1. **weekly / thesis:* / sector:*** → invoke the `weekly` orchestrator skill, passing the scope string from the table. These are full runs; `weekly` owns the 5-scanner fan-out, scoring, and human review gates. This dispatcher only sets the scope and hands off.
2. **refresh:*** → this is a single-company path, not a full run. Require a company name (from `$0` after the colon, or from the target tokens). If no company is given, ask for one and stop. Then invoke `pipeline` to locate/refresh the Company entry and `ssi-scorer` to re-score it on SSI v4.0 (a new dated Scorecard row). Do not launch the weekly scanner fan-out.
3. **validate:longlist / archive:candidates** → invoke the `pipeline` maintenance skill in the corresponding mode. No scanning, no scoring of new companies.

Delegation is a hand-off: state the resolved mode and scope in one line, then invoke the named skill (use the Agent tool for the multi-agent `weekly` orchestrator when a subagent run is warranted). Keep this skill's own output to the routing decision — let the delegate produce the run output.

## Unrecognized / empty arguments

If `$ARGUMENTS` is empty or unrecognized, print exactly this menu and stop:

```
scouting-engine run modes:
  weekly                    Full two-thesis run (GAO + VSRAI), top 10 max
  thesis:gao                GAO-only sourcing run
  thesis:vsrai              VSRAI-only sourcing run
  sector:healthcare         Healthcare-scoped run (EHDS/MDR/IVDR/NHS/FHIR)
  sector:finserv            Finserv-scoped run (DORA/AMLA/MiFID/AML-KYC)
  sector:insurance          Insurance-scoped run (Solvency II/claims/underwriting)
  sector:public             Public-sector-scoped run (procurement/govtech)
  refresh:{company}         Refresh one company profile + SSI score
  validate:longlist         Validate the longlist (stale/dead/dup/eligibility)
  archive:candidates        Flag weak/stale/overfunded candidates for archive

Invoke as: /scouting-engine:run [mode] [target]
```

(The `{company}` above is a placeholder shown to the user; replace with an actual company name, e.g. `/scouting-engine:run refresh:Deeploy`.)

## Notes

- Invoked as `/scouting-engine:run`. `disable-model-invocation` is set, so this skill only runs when the command is used explicitly — it never auto-triggers.
- Thin dispatcher only: no scanning, scoring, or Notion writes happen here. All of that lives in `weekly`, `pipeline`, and `ssi-scorer`.
- Two theses only: GAO and VSRAI. SSI v4.0 throughout.
