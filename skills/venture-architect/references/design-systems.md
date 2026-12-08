# Design Systems & Ideas-as-Systems

Use for UI products **and** to force any hypothesis to behave like a coherent system instead of a feature pile.

---

## A. Design system stack (interfaces)

A real system includes:

1. **Principles** — decision rules (“clarity over decoration”, “density for power users”, “accessible by default”)
2. **Tokens** — named decisions (color roles, spacing, type, radius, elevation, motion)
3. **Components** — UI built from tokens
4. **Patterns** — recurring jobs (empty states, errors, “needs you” lists)
5. **Governance** — what may change and how

### Token tiers

- **Primitive** — raw (`blue-500`, `space-16`)
- **Semantic** — meaning (`color.text.primary`, `color.action.danger`)
- **Component** — optional early (`button.primary.bg`)

Name by **purpose**, not appearance. `color.text.danger` survives rebrand; `red-600` does not.

**v0 minimum:** 6–10 colors (with states), 4–6 spacing steps, 4–6 type sizes, 2–3 radii. Enough for coherence; not a full enterprise kit.

### Atomic mental model

Atoms → molecules → organisms → templates/pages. Dependencies flow upward. Do not invent one-off atoms per screen.

### Constraints define the system

Limited type scale, limited spacing, one primary action per view, consistent feedback language. What you forbid creates identity.

### Non-UI systems

CLIs, extensions, ambient tools still need: output hierarchy, success/failure feedback, stable verbs/objects, explicit principles (“never block the terminal”, “one line by default”, “speak only at high confidence”).

---

## B. Ideas as systems (every hypothesis)

| Question | Required answer |
|----------|-----------------|
| Principles | 2–4 rules that govern decisions |
| Constraints | What the product refuses to do or become |
| Primary object / behavior | One main noun or ambient loop |
| Extension rule | How you reject a seductive feature |

**Strong principles (examples)**

- Only acts in background; no dashboard as home surface
- One primary object: Issue; everything else is a view or action
- Local data is source of truth; cloud is optional sync
- Never exposes a chat input; intelligence is behind deterministic actions
- Defaults are extreme; configuration is rare

**Weak (kill or rewrite)**

- “Simple, powerful, user-centric”
- “AI + dashboards + collaboration + integrations”
- “We’ll add what users ask” with no filter

---

## C. Pipeline usage

- **Phase 2:** principles + constraints + primary object on every hypothesis
- **Phase 3.5:** Do principles constrain real choices? What popular feature gets rejected?
- **Phase 4:** System Principles as a first-class section; Visual & UX Essence must reflect those rules (density, silence, hierarchy), not generic “clean UI”

### Kill heuristics (system lens)

- Cannot state principles → feature sludge
- Principles fit any product → slogans
- Every competitor feature “could fit” → no wedge
- UX text relies on modern/clean/AI → design neuroslop

Strong products feel obvious once their rules are visible. Force the rules into the open.
