# Venture Architect Skill

**Production-grade Anti-Slop Venture Studio for Claude Code, Cursor, Windsurf, Codex & Claude.ai**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Ready-blue)](https://claude.ai/code)
[![Cursor](https://img.shields.io/badge/Cursor-Compatible-purple)](https://cursor.com)
[![Stars](https://img.shields.io/github/stars/AToPu-sys/venture-architect-skill?style=social)](https://github.com/AToPu-sys/venture-architect-skill)

> **Why 99% of AI-generated startup ideas are pure neuroslop**  
> Most LLMs happily invent "AI-powered habit trackers", "ChatGPT wrappers for X", and "Notion + AI" clones.  
> This skill forces the model to behave like a cynical Y Combinator partner + Pieter Levels + Patrick McKenzie:  
> mine real pain, verify willingness-to-pay, kill anything Big Tech already owns, and ship only 48-hour MVPs with unfair wedges.

---

## The 6-Phase Anti-Slop Pipeline

```text
┌─────────────────────────────────────────────────────────────┐
│  Phase 0  │  Context & Constraint Extraction                │
│           │  (Solo-Founder / $0 budget / 48h MVP defaults)  │
├─────────────────────────────────────────────────────────────┤
│  Phase 1  │  Live Pain & Willingness-to-Pay Mining          │
│           │  Reddit / HN / X / GitHub Issues dorks          │
├─────────────────────────────────────────────────────────────┤
│  Phase 2  │  Lateral Synthesis & Wedge Design               │
│           │  Zero-UI, Trojan Horse, Unbundling, Local-first │
├─────────────────────────────────────────────────────────────┤
│  Phase 3  │  The Death Gauntlet                             │
│           │  Slop Graveyard + Big Tech + Scorecard ≥ 30/40  │
├─────────────────────────────────────────────────────────────┤
│  Phase 4  │  Venture Blueprint Output (YC format)           │
│           │  Only 2 survivors. Full architecture + Day-1    │
└─────────────────────────────────────────────────────────────┘
```

---

## One-Click Install

### Claude Code
```bash
npx skills add AToPu-sys/venture-architect-skill
```

### Cursor / Windsurf
1. Clone or download this repo
2. Place `skills/venture-architect/` into your project’s `.cursor/skills/` or `.windsurf/skills/` directory
3. Or reference the `SKILL.md` path in your rules

### Claude.ai / Claude Projects
Upload the entire `skills/venture-architect/` folder as Project Knowledge, or paste `SKILL.md` + the three reference files.

### ChatGPT / Custom GPTs
Upload `SKILL.md` and the three files under `references/` as knowledge files. Instruct the GPT: “Always follow the Venture Architect pipeline defined in SKILL.md”.

---

## Before vs After

**Naive ChatGPT prompt:**  
“Give me a startup idea for indie hackers”

**Typical output (neuroslop):**  
“An AI-powered habit tracker with social features and smart reminders!”

**With `venture-architect` skill:**

> **One-Line Hook**  
> CLI that turns any abandoned GitHub repo with >50 open issues into a paid micro-SaaS by auto-generating a hosted issue dashboard + Stripe billing in 48 hours.
>
> **Scorecard**  34/40  
> Pain Intensity 9 · Unfair Wedge 8 · Distribution 9 · Zero-Prompt UX 8  
>
> **Evidence**  
> - 1,200+ GitHub issues containing “I would pay for…” on abandoned tools  
> - Multiple Reddit threads of freelancers maintaining private forks of dead open-source projects  
>
> **48-Hour MVP**  
> - Go + SQLite + Stripe Checkout + simple web dashboard  
> - AI only used offline to map issues → pricing tiers (never exposed to user)

---

## Repository Structure

```text
venture-architect-skill/
├── README.md
└── skills/
    └── venture-architect/
        ├── SKILL.md                        # Orchestrator (brain + full pipeline)
        └── references/
            ├── slop-graveyard.md           # 40+ dead patterns + pivots
            ├── pain-mining-queries.md      # Production search dorks
            └── wedge-frameworks.md         # Trojan Horse, Zero-UI, etc.
```

---

## Philosophy

- AI must stay **under the hood**. Zero-prompt, Zero-UI, ambient, CLI, webhook, browser extension.
- Every idea must survive the **Death Gauntlet** against the Slop Graveyard and Big Tech.
- Output is always **actionable**: concrete stack, data model, and Day-1 distribution playbook.
- Final answer is always delivered **in the language of the user’s request**.

---

## License

MIT. Steal it, fork it, make money with it. Just don’t ship more neuroslop.

---

Built for people who are tired of watching LLMs invent the same ten dead ideas.
