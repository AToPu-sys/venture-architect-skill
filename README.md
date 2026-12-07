# Venture Architect Skill v2

**The most ruthless Anti-Slop Venture Studio skill for Claude Code, Cursor, Windsurf, Codex & Claude.ai**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Ready-blue)](https://claude.ai/code)
[![Cursor](https://img.shields.io/badge/Cursor-Compatible-purple)](https://cursor.com)
[![Stars](https://img.shields.io/github/stars/AToPu-sys/venture-architect-skill?style=social)](https://github.com/AToPu-sys/venture-architect-skill)

> **99% of AI startup ideas are neuroslop.**  
> ChatGPT will happily invent another habit tracker, another “AI for X” wrapper, another Notion clone.  
> This skill turns the model into a cynical YC partner + Pieter Levels + Patrick McKenzie on a bad day.  
> It mines real pain, demands willingness-to-pay evidence, runs a Death Gauntlet, forces self-critique, and only outputs ideas that can be shipped in 48 hours with an unfair wedge.

---

## What Changed in v2 (Why this is dramatically better)

- **Evidence Quality Gate** — ideas cannot proceed without quantified, multi-source pain signals
- **Mandatory Red-Team Critique** — every surviving idea is attacked by the agent itself before output
- **Weighted Scorecard** with hard minimums on each axis (not just total ≥ 30)
- **Kill Criteria** and “what kills this in 6 months” required for every blueprint
- **First 10 Users** playbook instead of vague “distribution”
- **Solo-founder technical feasibility** filter
- **Pricing hypothesis** tied to observed willingness-to-pay
- Expanded Slop Graveyard + sharper wedge frameworks
- Stronger Zero-UI / ambient enforcement

---

## The Pipeline (v2)

```text
Phase 0   Context & Constraint Extraction (silent defaults)
    ↓
Phase 1   Live Pain & Willingness-to-Pay Mining (real searches)
    ↓
Phase 1.5 Evidence Quality Gate (quantified signals required)
    ↓
Phase 2   Lateral Synthesis & Wedge Design (exactly 5 hypotheses)
    ↓
Phase 3   Death Gauntlet
          ├─ Slop Graveyard instant kill
          ├─ Big Tech & Saturation kill
          ├─ Weighted Scorecard (hard floors)
          └─ Solo-founder feasibility kill
    ↓
Phase 3.5 Red-Team Self-Critique (mandatory attack pass)
    ↓
Phase 4   Venture Blueprint (only top 2) + Kill Criteria + First-10-Users
```

---

## One-Click Install

### Claude Code
```bash
npx skills add AToPu-sys/venture-architect-skill
```

### Cursor / Windsurf
Place `skills/venture-architect/` into `.cursor/skills/` or `.windsurf/skills/`.

### Claude.ai / Projects / Custom GPTs
Upload the entire `skills/venture-architect/` folder (or at minimum SKILL.md + all three reference files).

---

## Before → After

**Naive prompt:** “Give me a good indie hacker idea”

**Normal LLM:**  
“AI-powered habit tracker with social features and smart reminders!”

**Venture Architect v2:**  
Only ideas that survived live search, evidence gates, graveyard, Big Tech check, weighted scoring, and a full red-team attack. Each comes with concrete stack, data model, pricing hypothesis, first-10-users script, and explicit kill criteria.

---

## Repository Structure

```text
venture-architect-skill/
├── README.md
└── skills/
    └── venture-architect/
        ├── SKILL.md                        # Orchestrator — the brain
        └── references/
            ├── slop-graveyard.md           # Expanded dead patterns + pivots
            ├── pain-mining-queries.md      # High-signal search operators
            └── wedge-frameworks.md         # Entry strategies that actually work
```

---

## Core Philosophy

- Never invent pain. Mine it.
- AI stays under the hood (Zero-UI, CLI, ambient, webhook, extension).
- Kill early, kill often, kill without apology.
- Output is only useful if a solo founder can ship v0 in 48 hours and acquire the first 10 users with $0.
- Final answer is always in the language of the user’s request.

---

## License

MIT. Fork it. Weaponize it. Just stop shipping neuroslop.

Built for founders who are done watching language models hallucinate the same dead ideas.
