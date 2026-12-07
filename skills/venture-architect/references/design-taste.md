# Design Taste & Visualization Rules

How to make product hypotheses feel distinctive and concrete instead of generic SaaS/CLI sludge. Use in Phase 2, 3.5 and especially Phase 4 (Visual & UX Essence).

---

## Core Belief

Functionality is necessary but not sufficient. Products that win often feel inevitable and sharp once you see them. Generic “clean modern dashboard” energy is a form of neuroslop.

---

## Rules for Describing Products

When writing the **Visual & UX Essence** section:

1. Be concrete. Name what the user sees and does in the first 10 seconds.
2. Describe the primary interaction, not the feature list.
3. Prefer specific materials of the experience: density, speed, silence, typography feel, information hierarchy, absence of chrome.
4. Avoid empty adjectives: “clean”, “modern”, “beautiful”, “intuitive”, “seamless”, “AI-powered” — unless you immediately explain the concrete behavior behind them.
5. Ask: “Would a designer with strong taste be proud of this, or does it look like every other Bootstrap/Tailwind template?”

---

## Useful Lenses

**Density vs Breath**  
Is this a dense power tool (like a terminal, Linear, or a trading UI) or a calm single-purpose surface? Choose deliberately.

**Silence**  
What does the product refuse to show? What does it never ask the user?

**One Hero Moment**  
There should be one interaction or screen that makes the value obvious and slightly surprising.

**Personality through Constraint**  
Opinionated defaults, limited options, and strong defaults create personality faster than custom themes.

**Typography & Hierarchy (even for CLIs)**  
Even a CLI has hierarchy: what is loud, what is quiet, what is one-line vs multi-line, how errors feel.

**Motion & Feedback**  
For ambient/Zero-UI products: how does the user know it worked? A notification? A commit? A changed file? A quiet log?

---

## Examples of Strong vs Weak Description

**Weak:**  
“A clean and modern dashboard that uses AI to help teams manage tasks.”

**Strong:**  
“A single full-height list that looks closer to a terminal than a SaaS app. Each row is one running workflow. There are no pages and no sidebar. Status changes in place. The only color is a muted amber for things that need attention. Creating a new workflow is a single keyboard shortcut that opens a minimal command palette.”

**Weak:**  
“A friendly browser extension that improves your experience.”

**Strong:**  
“The extension never opens a popup. It rewrites the current page’s sidebar in place, replacing the noisy native one with a two-section view: ‘Needs you’ and ‘Waiting’. Everything else is collapsed. It feels like the original product was redesigned by someone who hated the original product.”

---

## Design Taste Check (Phase 3.5)

Before finalizing an idea, ask:

- Does this feel like a specific point of view, or like a template?
- Is there a hero interaction that is memorable?
- Can I describe the first screen/action without using the words “dashboard”, “clean”, or “AI”?
- Would removing half the UI make it stronger?

If the answer is weak, either redesign the concept or kill it.

---

## Special Cases

**CLIs**  
Describe command structure, output format, what success and failure look like, how much it talks.

**Extensions**  
Describe whether it is invisible, in-page, or badge-driven. What changes on the existing page?

**Ambient / Background**  
Describe the evidence the user sees that work happened (PR opened, file updated, email sent, ticket created).

**Local-first**  
Describe the feeling of ownership and offline capability in concrete terms.
