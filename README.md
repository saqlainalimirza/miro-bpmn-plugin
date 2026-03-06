# BPMN Swim Lane Flowchart Builder for Miro

A Claude Code plugin that builds professional, publication-quality BPMN-style swim lane flowcharts on Miro boards.

## What It Does

Just tell it your workflow and it builds a complete BPMN flowchart in Miro:

- **Swim lanes** — Auto-creates color-coded lanes for each role
- **Timeline columns** — Date-based columns with weekday/weekend handling
- **Process shapes** — Positioned precisely in the right lane and date column
- **Annotations** — Trigger labels, troubleshooting chains, and notes
- **Connectors** — Optional arrows (or skip them and add manually)

## Install

```bash
/plugin install miro-bpmn
```

## Usage

```
/miro-bpmn [board-url-or-id]
```

The skill will walk you through providing:

1. **Miro Board** — Board URL or ID
2. **API Token** — Your Miro API token
3. **Chart Title** — Name for the flowchart
4. **Roles** — Who are the actors (becomes swim lanes)
5. **Process Flow** — Steps, who does what, when
6. **Dates** — Optional timeline (weekdays only by default)
7. **Annotations** — Triggers, notes, miscommunication details

## Features

- **Smart z-ordering** — Backgrounds render behind shapes automatically
- **8 built-in color palettes** — One per role, fully coordinated (label, shape, border, lane background)
- **Troubleshooting chains** — Orange-bordered shapes for iterative fix attempts
- **Special shapes** — Start (green), cancellation/rejection (red), decision points
- **Notes boxes** — Separate boxes for miscommunication details (not cluttering the flow)
- **Weekday-only mode** — Skips weekends, calculates day-of-week labels correctly

## What's Inside

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill — workflow, rules, input gathering |
| `miro-api-reference.md` | Complete Miro REST API v2 reference + Python templates |
| `color-system.md` | 8-role color palette with 4 colors per role |
| `layout-guide.md` | Swim lane dimensions, column spacing, positioning formulas |
| `pitfalls.md` | 17 documented pitfalls and their fixes |

## Requirements

- [Claude Code](https://claude.ai/claude-code) CLI or VS Code extension
- A [Miro](https://miro.com) account with API access
- Miro API token (get from https://miro.com/app/settings/user-profile/apps)

## Built By

[Scaletopia](https://scaletopia.com) — Built from real-world experience creating GTM operation flowcharts across 4+ iterations.

## License

MIT
