# scouting-engine-marketplace

A Claude Code / Cowork **plugin marketplace** repository owned by **Sevda Anefi**
(github: `astelvida`). It hosts a single plugin: **`scouting-engine`** — a
thesis-driven European AI scouting engine.

## What's in here

```
.
├── .claude-plugin/
│   └── marketplace.json         # marketplace manifest (this repo)
└── plugins/
    └── scouting-engine/         # the plugin (v5.0.0)
        ├── .claude-plugin/plugin.json
        ├── .mcp.json
        ├── CLAUDE.md
        ├── README.md
        ├── agents/
        ├── skills/
        └── references/
```

## The plugin

**`scouting-engine` v5.0.0** — 3-layer signal architecture, 5 parallel scanner
agents, SSI v4.0 anchor-based scoring across two theses (GAO — Governed Agentic Ops;
VSRAI — Vertical System-of-Record AI) with evidence confidence separated from score, a
three-state falsifier, and an explicit decision matrix, a dedup cascade, and the live
Notion write chain (Sources/Evidence → Signals → Companies → Scorecards → Decisions).
Consolidated from `eu-ai-scout`, `scouting-automation`, and `scouting-os` on
2026-07-15. See [`plugins/scouting-engine/README.md`](plugins/scouting-engine/README.md).

## Add this marketplace

### Cowork (claude.ai)

Use **Add from a repository** and point it at this repo's GitHub URL once pushed:

```
https://github.com/astelvida/scouting-engine-marketplace
```

Then install the **scouting-engine** plugin from the marketplace listing.

### Claude Code (CLI)

```bash
claude plugin marketplace add astelvida/scouting-engine-marketplace
claude plugin install scouting-engine@scouting-engine-marketplace
```

(Or add by full URL:
`claude plugin marketplace add https://github.com/astelvida/scouting-engine-marketplace`.)

## Notes

- All names are kebab-case (required for claude.ai sync).
- The Apify token is a per-user secret (`APIFY_TOKEN`, `sensitive: true`) declared in
  the plugin's `userConfig` — it is not stored in this repo.
