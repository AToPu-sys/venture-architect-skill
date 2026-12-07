# Wedge Frameworks (Sharpened)

Entry strategies that create asymmetric advantage. Use them deliberately and name them in Phase 2. Combining two is often stronger than using one.

---

## 1. Come for the Tool, Stay for the Network

Offer a sharply useful single-player tool that solves acute pain. Once hooked, introduce multiplayer or data-network effects that raise switching costs.

**Rules:**
- The free/cheap tool must be genuinely best-in-class at one narrow job.
- Network value must emerge from real usage (shared artifacts, data, collaboration), not forced social features.
- Never launch with “community” as the primary value prop.

**Classic references:** Dropbox, Figma, early Notion, early GitHub.

---

## 2. Unbundling Bloated Enterprise Software

Extract one painful workflow from Salesforce, Jira, ServiceNow, Workday, SAP, etc., and make it dramatically faster and better for a specific persona or vertical.

**Why it works:** Suites optimize for procurement checkboxes. Daily users suffer.

**Execution:**
- Target the person who feels the pain every day, not the buyer.
- Be additive (sync with system of record) rather than rip-and-replace.
- Price on value to that persona/team.

**Strong variants:** Vertical unbundling or role unbundling.

---

## 3. Local-First & Privacy-Paranoid

Source of truth lives on the user’s device or infrastructure. Sync is optional, encrypted, and user-controlled. AI runs locally or on user-controlled keys when possible.

**Real wedge when:** Regulated industries, high-security teams, users burned by SaaS outages or data policies, offline-first needs.

**Trap:** Claiming privacy while defaulting to third-party LLM calls and requiring cloud accounts.

---

## 4. Zero-UI / Ambient AI

The product performs useful work without the user opening a dashboard or typing prompts. Surfaces: background worker, CLI daemon, browser extension, webhook, email parser, calendar observer, file watcher, GitHub Action, silent Slack bot.

**Design test:** If the primary interface is still a chat box or large empty prompt, it is not Zero-UI.

**Advantage:** Far lower activation energy and harder for generic chat UIs to copy.

---

## 5. Engineering as Marketing (Trojan Horse)

Ship a free, high-quality, narrowly scoped open-source tool or free hosted utility that solves one painful problem extremely well. Use it as top-of-funnel for a paid layer that sits beside it.

**Rules for the free tool:**
- Complete and useful on its own (not crippleware).
- Naturally surfaces the need for the paid layer (team features, history, hosted convenience, compliance, higher limits).
- Distribution via GitHub, HN, Reddit, changelogs, “I made this” posts.

**Common successful shapes:** Free CLI → paid dashboard; free extension → paid backend; free analyzer → paid CI/policy layer.

---

## 6. Additional High-Leverage Patterns

**Opinionated Vertical Software**  
One job for one profession, encoded with real workflow knowledge so it feels built by a practitioner.

**Workflow Replacement (not feature addition)**  
Become the new place the work happens, then optionally sync back to the system of record.

**Data Exhaust as Moat**  
Usage generates proprietary data or labels that improve the product in ways competitors cannot easily copy.

**Action Layer / Reverse ETL**  
Many teams have data and dashboards. Reliable, auditable write-back into operational systems is often underserved.

**Status as a Service (narrow)**  
Give a specific tribe a hard-to-fake signal of competence or progress.

**Constraint as Feature**  
Extremely opinionated defaults and limited surface area can be a feature for users drowning in flexibility.

---

## How to Apply in Phase 2

For each of the 5 hypotheses:

1. Explicitly name the wedge framework(s) used.
2. State the unfair advantage in one precise sentence.
3. Prefer combinations (Zero-UI + Trojan Horse, Unbundling + Local-first, etc.).
4. If you cannot articulate a credible structural wedge, the idea is generic and will die in the Gauntlet.

Wedges are not decoration. They are the reason the product can survive contact with reality and with Big Tech.
