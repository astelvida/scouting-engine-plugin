---
description: Score a company against the SSI v4.0 rubric (GAO / VSRAI) by handing off to the ssi-scorer skill. Pass a company name or Notion page as the argument.
disable-model-invocation: true
---

Invoke the `ssi-scorer` skill to score `$ARGUMENTS` on the SSI v4.0 anchor rubric (the active thesis — GAO or VSRAI). It runs the dedup cascade, records evidence confidence separately from the score, sets a three-state falsifier status, assigns a Decision Priority from the matrix, and writes a new dated Scorecard row (never overwriting history). With no argument, score all companies whose Status board is `Researching`.
