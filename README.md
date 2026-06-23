# Problem → MVP → Market (p2m)

A product de-risking pipeline as a Claude Code plugin. It walks an idea from a raw problem (or from nothing, via opportunity discovery) all the way to a PRD, a clickable prototype, pricing, go-to-market, messaging and a growth plan. One orchestrator skill (`/p2m-flow`) chains 14 stages, pauses for your decisions at every seam, and saves the artifact of each stage to `.p2m/` inside your project.

It also learns. After every stage it runs a Kaizen micro-retro, and at the end it consolidates durable lessons into an engine-memory file so the next product starts smarter than the last.

> Skills are written in Russian. The pipeline logic is language-agnostic, but the prompts and stage instructions are in Russian.

## What you get

19 skills in one plugin:

| Skill | Stage | What it does |
|---|---|---|
| `p2m-flow` | orchestrator | Runs the whole 14-stage loop with pauses and Kaizen |
| `p2m-init` | scaffold | Creates a new product project folder + `.p2m/` structure |
| `p2m-discover` | 0 | Opportunity discovery — find a problem worth solving |
| `p2m-problem-frame` | 1 | Frame and validate the problem |
| `p2m-research` | 2 | Deep market research (desk or delegated) |
| `p2m-segments` | 3 | Market segments + beachhead pick |
| `p2m-jobs` | 4 | Job graph (AJTBD) |
| `p2m-stakeholders` | 5 | Stakeholder tree + interview questions |
| `p2m-interviews` | 6 | Synthetic interviews (calibration, not real data) |
| `p2m-analysis` | 7 | 6-stage analysis with evidence linking |
| `p2m-prd` | 8 | PRD / MVP spec |
| `p2m-critic` | 9 | Red-team the PRD |
| `p2m-ux` | 10 | UX concepts → design → clickable prototype |
| `p2m-pricing` | 11 | Pricing model and tiers |
| `p2m-gtm` | 12 | Go-to-market motion and first ICP wave |
| `p2m-messaging` | 13 | Positioning, one-liner, landing copy |
| `p2m-growth` | 14 | First users + free-traffic loops |
| `p2m-kaizen` | cross-cutting | Per-stage retro + final lesson consolidation |
| `p2m-team` | cross-cutting | Pull in a sub-agent/skill when a stage needs expertise the base skills lack |

## Install

In Claude Code:

```
/plugin marketplace add euroconic/problem-to-mvp
/plugin install p2m@problem-to-mvp
```

## Use

Scaffold a new product, then run the full loop:

```
/p2m-init MyProduct one-line idea
/p2m-flow
```

Or run a single stage on its own, e.g. `/p2m-segments`, `/p2m-prd`, `/p2m-pricing`.

`/p2m-flow` starts with a fork:
- **Path A** — you already have a problem. Goes straight to framing.
- **Path B** — no problem yet. Runs opportunity discovery first, then continues.

Every stage reads the previous stage's artifact from `.p2m/`, not from memory. You stay in control at each pause.

## Engine memory

Durable lessons live in `~/.claude/p2m/LESSONS.md` (created on first run). `p2m-flow` reads it at the start of every project; `p2m-kaizen` appends to it at the end. This file is yours and stays out of the plugin, so it survives reinstalls and is never overwritten.

## Structure

```
problem-to-mvp/
├── .claude-plugin/
│   └── marketplace.json      # marketplace manifest
└── p2m/
    ├── .claude-plugin/
    │   └── plugin.json       # plugin manifest
    └── skills/
        ├── p2m-flow/
        ├── p2m-init/
        └── ... (19 skills)
```

## License

MIT © Andrew Tomin
