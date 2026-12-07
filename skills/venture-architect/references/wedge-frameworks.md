# Wedge Frameworks

Battle-tested entry strategies that create asymmetric advantage against both incumbents and other startups. Use these deliberately in Phase 2.

---

## 1. Come for the Tool, Stay for the Network

**Pattern:** Offer a sharply useful single-player tool that solves an acute pain. Once users are hooked, introduce multiplayer or data-network effects that make leaving costly.

**Classic examples:** Dropbox (file sync → sharing), Figma (design tool → multiplayer), Notion (notes → team workspace), early GitHub.

**How to apply:**
- The free or cheap tool must be genuinely better at one narrow job than anything else.
- Network value should emerge from usage data, shared artifacts, or collaboration, not from forced social features.
- Avoid building the network first. No one comes for the network.

**Anti-pattern:** Launching with “community” or “marketplace” as the primary value prop.

---

## 2. Unbundling Bloated Enterprise Software

**Pattern:** Take one painful workflow inside Salesforce, Jira, ServiceNow, Workday, SAP, etc., and do it 10× better and faster for a specific persona or vertical.

**Why it works:** Enterprise suites optimize for checkbox features and procurement, not for speed or delight of the actual user. The people who suffer are rarely the buyers.

**Execution rules:**
- Target a user who feels the pain daily (AE, recruiter, support agent, warehouse manager).
- Integrate one-way or two-way with the system of record so you are additive, not a rip-and-replace.
- Price on value to that persona or team, not on enterprise seat licenses.

**Strong variants:**
- Vertical unbundling (only for dental clinics, only for independent insurance agents).
- Role unbundling (only the reporting layer, only the approval flow, only the onboarding checklist).

---

## 3. Local-First & Privacy-Paranoid Architectures

**Pattern:** Keep the source of truth on the user’s device or infrastructure. Sync is optional, encrypted, and user-controlled. AI runs locally or on the user’s own keys whenever possible.

**When it is a real wedge:**
- Regulated industries, journalists, lawyers, health, high-security engineering teams.
- Users who have already been burned by SaaS data policies or outages.
- Products where offline capability is a feature, not a fallback.

**Implementation notes:**
- CRDTs or simple file-based storage + sync.
- Explicit data ownership messaging.
- “Works fully offline” as a first-class claim.

**Trap:** Claiming “privacy” while still requiring a cloud account and sending prompts to a third-party LLM by default.

---

## 4. Zero-UI / Ambient AI

**Pattern:** The product does useful work without the user opening a dashboard or typing a prompt. It runs as a background worker, CLI daemon, browser extension, webhook listener, email parser, calendar observer, or file watcher.

**Examples of good Zero-UI:**
- A GitHub Action that opens PRs.
- A browser extension that rewrites a page in place.
- A CLI that runs on git commit or on a cron.
- An email address that turns incoming messages into structured tasks.
- A Slack/Teams bot that only speaks when it has high-confidence output.

**Design test:** If the primary interface is still a chat box or a big empty prompt field, it is not Zero-UI.

**Advantage:** Dramatically lower activation energy and higher habit formation. Also much harder for generic chat UIs to copy.

---

## 5. Engineering as Marketing (Trojan Horse Micro-Tool)

**Pattern:** Ship a free, high-quality, narrowly scoped open-source tool or free hosted utility that solves one painful problem extremely well. Use it as the top-of-funnel for a paid product that sits next to it.

**Why it works:** Developers and technical operators distrust marketing sites but trust useful code. A good free tool earns attention, GitHub stars, and word-of-mouth that money cannot buy.

**Rules for the free tool:**
- It must be complete and useful on its own (not crippleware).
- It should naturally surface the need for the paid layer (collaboration, history, team features, hosted convenience, compliance, higher limits).
- Distribution happens via GitHub, HN, Reddit, Dev.to, changelogs, and “I made this” posts.

**Classic moves:**
- Free CLI → paid dashboard / team features.
- Free browser extension → paid backend / sync / analytics.
- Free static analyzer → paid CI integration + policy management.
- Free single-player → paid multiplayer.

---

## 6. Additional High-Leverage Patterns

**Opinionated Vertical Software**  
Do one job for one profession better than horizontal tools. Encode real workflow knowledge so the product feels like it was built by someone who did the job.

**Data Exhaust as Moat**  
The product generates proprietary data or labels as a side effect of usage. That data improves the product in ways competitors cannot easily replicate.

**Workflow Replacement, Not Feature Addition**  
Instead of “AI features inside the old tool”, become the new place the work actually happens. Then optionally sync back to the system of record.

**Reverse ETL / Action Layer**  
Many teams have data in warehouses and dashboards. The missing piece is reliable, auditable actions that write back into operational systems. That layer is often underserved.

**Status as a Service (narrow)**  
Give a specific tribe a way to signal competence or progress that is hard to fake (e.g., verified shipping streaks, public architecture decision records, reproducible benchmarks).

---

## How to Use This File in Phase 2

For each of the 5 hypotheses you generate:

1. Explicitly name which wedge framework(s) you are applying.
2. State the unfair advantage in one sentence.
3. Prefer combinations (e.g., Zero-UI + Engineering as Marketing + Unbundling).
4. If you cannot name a credible wedge, the idea is probably generic and will die in the Death Gauntlet.

Wedges are not optional decoration. They are the reason the product can survive contact with reality.
