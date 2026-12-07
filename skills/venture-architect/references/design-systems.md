# Design Systems & Ideas-as-Systems

Practical principles from modern design systems, adapted for venture architecture. Use this both when the product has a UI and when framing **any** product idea as a coherent system instead of a feature pile.

---

## Part A — Design System Principles (for products with interface)

### 1. What a design system actually is

A design system is design decisions turned into reusable, named rules:

- **Principles** — the choices that guide decisions (e.g. “clarity over decoration”, “accessible by default”, “density for power users”)
- **Tokens** — named design decisions (color roles, spacing steps, type scale, radius, elevation, motion)
- **Components** — reusable UI elements built from tokens
- **Patterns** — solutions to recurring problems (forms, empty states, onboarding, errors)
- **Guidelines / governance** — how the system evolves and what is allowed

Without principles and tokens, a “component library” is just a pile of widgets.

### 2. Token tiers (keep this simple for 48h MVPs)

Mature systems use three tiers. For a solo 48h MVP you only need the spirit of the first two:

1. **Primitive / Reference** — raw values (`blue-500`, `space-16`, `radius-md`)
2. **Semantic** — meaning (`color.text.primary`, `color.action.danger`, `space.section`)
3. **Component** (optional early) — scoped to a specific component (`button.primary.bg`)

**Rule:** Name by purpose, not by appearance. `color.text.danger` survives a rebrand; `red-600` does not.

Minimal viable token set for v0:
- 6–10 colors (including semantic states: success, warning, danger, neutral)
- 4–6 spacing steps (often on a 4 or 8px base)
- 4–6 type sizes + weights
- 2–3 radii
- 1–2 elevation/shadow levels if needed

### 3. Atomic hierarchy (mental model)

- **Atoms** — smallest meaningful units (color, type style, spacing unit, icon, input, button)
- **Molecules** — simple combinations (search field = input + button)
- **Organisms** — sections (header, sidebar, list with filters)
- **Templates / Pages** — structure + real content

Dependencies should flow upward only. Do not invent one-off atoms for every screen.

### 4. Patterns > endless new components

Before adding a new component, ask: is this a **pattern** (a way of solving a recurring job) that can be documented and reused? Empty states, error recovery, “needs your attention” lists, confirmation flows — these create coherence faster than another card variant.

### 5. Constraints create the system

A strong system is defined as much by what it forbids as by what it allows:
- Limited type scale
- Limited spacing scale
- One primary action style per view
- No decorative shadows “because it looks nice”
- Consistent feedback language

### 6. Even non-UI products have a “system”

CLIs, extensions, and ambient tools still need:
- Consistent output hierarchy (what is loud vs quiet)
- Predictable feedback for success/failure
- Stable verbs and object names
- A small set of principles (e.g. “never blocks the terminal”, “one line by default”, “only speaks when high confidence”)

---

## Part B — Ideas as Systems (for every product hypothesis)

Most neuroslop ideas are feature lists. Strong products behave like systems:

### System test for any idea

1. **Principles** — Can you state 2–4 rules that govern product decisions?
2. **Constraints** — What does this product refuse to do or become?
3. **Primary object** — What is the one main noun the user manipulates or that the system acts on?
4. **Core loop / core behavior** — What repeats? What is the ambient behavior?
5. **Extension rule** — When a new feature is proposed, how do you decide if it belongs?

If you cannot answer these, the idea is still a pile of features.

### Examples of system principles (good)

- “Only acts in the background; never requires a new dashboard as the main surface.”
- “One primary object type: the Issue. Everything else is a view or action on issues.”
- “Local data is source of truth; cloud is optional sync.”
- “Never shows a chat input. All intelligence is hidden behind deterministic actions.”
- “Defaults are extreme and opinionated; configuration is rare and progressive.”

### Examples of weak / non-system thinking

- “It has AI, dashboards, collaboration, integrations, and mobile later.”
- “Users can do anything related to X.”
- “We’ll add features based on feedback” (with no filter for what fits the system)

### How this connects to design systems

Design systems encode visual and interaction decisions as a system.  
Product systems encode **job, behavior, and scope** decisions as a system.  
Both use the same mindset: named rules, constraints, reuse, and rejection of one-offs that break coherence.

---

## Part C — How to use this in Venture Architect

### Phase 2 (hypothesis generation)
For each of the 5 ideas:
- Write 2–4 System Principles
- State the hard constraints
- Name the primary object or primary behavior

### Phase 3.5 (critique)
Ask:
- Do the principles actually constrain decisions, or are they slogans?
- Would a random popular feature violate the system? If yes, good.
- Is the visual/UX essence consistent with the principles?

### Phase 4 (blueprint)
Always include **System Principles** as a first-class section.  
In **Visual & UX Essence**, reflect the system (density, silence, hierarchy, hero interaction) rather than generic “clean UI”.  
For 48h MVPs with UI: prefer an informal but explicit mini token mindset (limited spacing, limited type, semantic colors) so v0 does not rot into inconsistency on day 3.

---

## Quick Kill Heuristics (system lens)

- Cannot state principles → weak system → likely feature sludge
- Principles could apply to any product → too vague
- Every competitor feature “could fit” → no constraints → no wedge
- UI description relies on “modern/clean/AI” with no structural choices → design neuroslop

Strong products feel obvious after you understand their rules. Force the rules into the open.
