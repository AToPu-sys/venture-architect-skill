# Venture Architect Skill

**Production anti-slop skill for Claude Code, Cursor, Windsurf, Codex, and Claude.ai**

Turns an LLM from a generator of generic startup ideas into a disciplined venture filter: live pain mining, willingness-to-pay evidence, originality and competitor checks, creative but constrained synthesis, design-system coherence, and 48-hour MVP blueprints.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/AToPu-sys/venture-architect-skill?style=social)](https://github.com/AToPu-sys/venture-architect-skill)

---

## What it optimizes for

| Goal | How |
|------|-----|
| Fewer, better ideas | Hard evidence gates + Death Gauntlet |
| Evidence quality | Research depth matched to the decision; proxies are not treated as purchases |
| Shipability | Solo-founder 48h feasibility floor |
| Non-generic products | Originality checks + creative synthesis + design taste + system principles |
| Monetization realism | Pricing tied to observed WTP + first-10-users playbook |
| Kill discipline | Explicit kill criteria on every blueprint |

It will often return **zero** ideas. That is correct behavior when evidence or feasibility fails.

---

## Install

```bash
npx skills add AToPu-sys/venture-architect-skill
```

**Cursor / Windsurf:** copy `skills/venture-architect/` into your skills directory.  
**Claude.ai / Custom GPT:** upload the full `skills/venture-architect/` folder as knowledge.

---

## Pipeline (short)

```text
0     Context (solo / $0 / 48h defaults)
1     Live pain & WTP mining
1.5   Evidence quality gate
2     Creative synthesis + wedge + system principles
3     Death Gauntlet (slop → originality → Big Tech → scorecard → feasibility)
3.5   Red-team + design taste + system coherence
4     Blueprint × 2 max (or honest zero)
```

---

## Structure

```text
skills/venture-architect/
├── SKILL.md                 # Orchestrator — single source of behavior
└── references/
    ├── quality-bar.md       # Good vs bad output examples
    ├── slop-graveyard.md
    ├── originality-anti-slop.md  # Similarity checks, evidence labels, and redesign rules
    ├── pain-mining-queries.md
    ├── wedge-frameworks.md
    ├── successful-wedges.md
    ├── creative-synthesis.md
    ├── design-taste.md
    ├── design-systems.md
    ├── distribution-channels.md
    ├── validation-scripts.md
    ├── pricing-psychology.md
    ├── monetization-patterns.md
    ├── 48h-mvp-stacks.md
    └── kill-signals.md
```

---

## Design choices (why this is structured this way)

1. **English internally, user language externally** — agents follow complex procedures more reliably in English; users get the answer in their language.
2. **Modular references** — load only what the phase needs; avoid context sludge.
3. **Hard floors, not vibes** — scorecard axes have minimums; failing one axis kills the idea.
4. **Systems over features** — every survivor must state principles and constraints.
5. **Honest zero** — refusing to invent demand is a feature.

---

## License

MIT.
