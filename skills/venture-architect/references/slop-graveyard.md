# Slop Graveyard

A living blacklist of dead, saturated, or structurally doomed product patterns observed 2023–2026.  
Any idea that matches a pattern below is killed on sight. The “Pivot” column exists only for founders who insist on staying in the same rough domain.

Format: **Dead Pattern → Why it is garbage → Viable Pivot Direction**

---

## Consumer AI

1. **AI Habit Tracker / Streak App** → Everyone already has one; retention is near zero; Apple and Google ship native versions → Pivot: highly opinionated accountability system for one specific high-stakes habit (e.g., “ship code every day or lose $X to charity via Stripe”).
2. **AI Journal / Diary with mood analysis** → Privacy theater + low willingness-to-pay; Day One and Apple Journal already exist → Pivot: structured decision journal for founders or investors that auto-extracts lessons and surfaces them before similar decisions.
3. **AI Girlfriend / Companion Chat** → Saturated, high moderation cost, regulatory risk, race to the bottom on NSFW → Pivot: narrow professional role-play (interview practice, sales call practice) with measurable improvement metrics.
4. **AI Meal Planner / Recipe Generator** → Commodity; every LLM does it; grocery integration is the hard part and owned by bigger players → Pivot: constraint-heavy planner for specific medical diets that generates shopping lists compatible with one regional supermarket API.
5. **AI Fitness Form Checker via camera** → Hard computer vision, liability, and users already have trainers or free YouTube → Pivot: offline-first form checker that runs entirely on-device and exports anonymized data only when the user opts in for progress tracking.
6. **AI Dream Interpreter** → Pure entertainment, zero retention, zero willingness-to-pay → Kill. No pivot worth the tokens.
7. **AI Personal Stylist / Outfit Recommender** → Fashion is taste + fit + inventory; pure LLM output looks generic → Pivot: closet inventory + laundry cycle + weather that simply tells you “wear X today” with one tap.
8. **Generic AI Life Coach** → No skin in the game, advice is generic, users churn after the novelty → Pivot: coach that only works if the user connects real data sources (calendar, bank, GitHub) and is scored on outcomes.

## B2B Wrappers & “Chat with your X”

9. **ChatGPT wrapper over PDFs / Notion / Confluence** → OpenAI, Anthropic, Google, Notion, and every note app already shipped this → Pivot: domain-specific extraction that produces structured, auditable artifacts (e.g., compliance checklist from SOC2 docs) instead of chat.
10. **AI Customer Support Chatbot that “learns your docs”** → Extremely crowded; Intercom, Zendesk, Freshdesk, and open-source all play here; quality ceiling is low without human review → Pivot: support ticket auto-triage + draft that never sends without human approval and measures deflection rate.
11. **AI CRM that replaces Salesforce** → You will not replace Salesforce. You will die trying → Pivot: single-purpose CRM for one vertical (e.g., independent insurance agents) that syncs one-way into Salesforce.
12. **AI Meeting Notes + Summary** → Otter, Fireflies, Grain, Zoom, Google, Microsoft all do this → Pivot: meeting notes that automatically create and assign tickets in the team’s existing tracker with zero extra UI.
13. **AI Email Writer / Inbox Zero Assistant** → Superhuman, Shortwave, and native Gmail features already compete; pure generation is commodity → Pivot: email that only drafts replies when the incoming message matches a strict set of rules the user defined once.
14. **“Chat with your Database” / Text-to-SQL** → Every BI tool and cloud provider is shipping this; correctness and permissioning are nightmares → Pivot: read-only natural language queries that produce versioned, shareable SQL files and never execute without review.
15. **AI Contract Reviewer for startups** → Legal liability + existing specialized tools → Pivot: red-flag highlighter that only surfaces clauses matching a founder’s pre-defined risk checklist.

## DevTools Slop

16. **Yet another AI Code Review bot** → GitHub Copilot, CodeRabbit, Cursor, and a dozen others → Pivot: review bot that only comments on the 3–5 project-specific invariants the team cares about (defined in a simple config).
17. **AI that writes your README / docs from code** → Commodity; many free tools exist → Pivot: docs that stay in sync by failing CI when the public API surface changes without corresponding doc updates.
18. **Generic AI Pair Programmer Chat** → Cursor, Copilot, Cody, Continue, etc. already own this UX → Pivot: specialized agent for one painful workflow (e.g., migrating from library A to B across a monorepo).
19. **AI Test Generator that sprays low-value tests** → Noise > signal; teams turn them off → Pivot: characterization test generator that locks existing behavior before a risky refactor.
20. **AI that “optimizes” your cloud bill with generic tips** → Cloud providers already surface this; actionable automation is rare → Pivot: one-click rightsizing recommendations that open a PR with the exact Terraform/Kubernetes change.
21. **New AI-powered low-code / no-code builder** → Extremely crowded; retention and complexity walls are high → Pivot: extremely opinionated builder for one vertical workflow that exports clean code the user can actually own.
22. **AI Changelog / Release Notes Generator** → Trivial prompt; many open-source scripts exist → Pivot: changelog that also updates the public roadmap status and notifies only the customers who requested the feature.

## Content & Social

23. **AI Newsletter Writer** → Everyone can do this; differentiation is distribution and taste → Pivot: newsletter that only goes out when a monitored data source actually changes (price, regulation, GitHub release, etc.).
24. **AI Social Media Scheduler + Caption Generator** → Buffer, Typefully, Hypefury, native tools → Pivot: scheduler that posts only when engagement signals from previous posts cross a threshold the user sets.
25. **AI Thumbnail / Image Generator for YouTube** → Midjourney, Flux, native Canva, CapCut → Pivot: thumbnail that A/B tests two variants automatically via the YouTube API and keeps the winner.
26. **AI that turns blog posts into Twitter threads** → Trivial and saturated → Pivot: thread that includes real-time data pulls or live metrics the author cares about.
27. **Generic AI Content Repurposing Tool** → Many exist; output quality is mediocre → Pivot: repurposer that enforces a strict house style guide and rejects anything that violates it.

## Miscellaneous Dead Ends

28. **AI that “builds your entire startup from a prompt”** → Demo-ware; collapses under real requirements → Kill.
29. **Marketplace for AI Agents** → Premature; discovery, reliability, and payment problems are unsolved → Kill or wait.
30. **AI Personal Finance Advisor that connects to bank** → Regulatory, security, and trust barriers are extreme; existing apps are entrenched → Pivot: offline-first envelope budgeting with AI only used to categorize and explain once.
31. **AI that generates pitch decks** → VCs can smell them; founders who need this usually have deeper problems → Pivot: pitch deck critic that scores against a published checklist from a specific accelerator.
32. **Blockchain + AI anything** → Still mostly solution looking for a problem in 2026 → Kill unless there is a clear, narrow, non-speculative use case with existing users.
33. **AI Resume Builder / LinkedIn Optimizer** → Race to the bottom; every job seeker has access to the same models → Pivot: resume that is generated from real GitHub / portfolio activity and updates automatically.
34. **AI Interview Answer Generator** → Candidates using them get filtered; companies are adapting → Pivot: interview practice that scores the candidate against the actual job description and recorded company values.
35. **Generic “AI for X industry” without a wedge** → Pure positioning, no product → Kill.
36. **AI that summarizes podcasts / YouTube videos** → Already shipped by the platforms or free tools → Pivot: summary that extracts only action items and people mentioned, then creates CRM entries.
37. **AI Browser Agent that “does tasks for you”** → Reliability still low; security surface huge; Big Tech will own the trusted path → Pivot: extremely narrow agent for one repetitive browser workflow inside a single SaaS the user already pays for.
38. **Open-source AI wrapper that is just a thin UI over an API** → No moat, instant copy → Pivot: open-source tool that solves a painful local workflow and has a clear paid hosted or support layer.
39. **AI that promises “10x productivity” with no measurable metric** → Marketing language, not a product → Kill.
40. **Another AI note-taking app** → Notion, Obsidian, Reflect, Capacities, Apple Notes… → Pivot: note app that is actually a structured thinking tool for one profession (e.g., security researchers, traders) with domain-specific templates and export formats.

---

## Quick Kill Heuristics

- Does the core value prop still work if you remove the LLM? If yes, the LLM is decoration.
- Is the primary interface a chat box? High chance of death.
- Can Google or OpenAI ship a “good enough” version inside an existing product in < 6 months? Assume they will.
- Are there already 5+ GitHub repos with > 500 stars doing the same thing? Dead.
- Does the idea require the user to change a deep habit? Assume they won’t.

When in doubt, kill it and move on.
