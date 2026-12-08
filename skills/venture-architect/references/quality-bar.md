# Quality Bar — Good vs Bad Output

Use this before finalizing Phase 4. If a blueprint looks like the Bad column, fix or kill it.

---

## One-Line Hook

| Bad | Good |
|-----|------|
| AI-powered platform that helps teams work smarter | CLI that opens a PR to rightsizing Terraform when cloud spend spikes on a watched service |
| An innovative solution for managing tasks | Browser extension that replaces Jira’s “my open bugs” view with a two-bucket list: Needs you / Waiting |

---

## Evidence

| Bad | Good |
|-----|------|
| Developers struggle with cloud costs | Multiple r/devops threads (2025) describing weekly spreadsheets to track idle nodes; HN comments on “we pay a FinOps contractor $4k/mo”; GitHub issues on abandoned cost-tools asking for paid support |
| People want better notes | — (too vague; fail gate) |

---

## System Principles

| Bad | Good |
|-----|------|
| Simple, powerful, user-centric | (1) Only writes infrastructure changes as PRs — never applies them. (2) One primary object: CostAnomaly. (3) No dashboard as home surface; email + PR only. (4) Refuses multi-cloud abstraction in v0. |

---

## Visual & UX Essence

| Bad | Good |
|-----|------|
| Clean modern UI with intuitive AI insights | No home dashboard. User gets one email: service name, $ delta, link to PR. PR body is a fixed template: table of resources, proposed change, estimated monthly saving. CLI `costwatch status` prints three lines max. |
| Friendly chatbot sidebar | Extension never opens a popup. It rewrites the host app’s existing sidebar into two sections. Native noise is collapsed. |

---

## Pricing

| Bad | Good |
|-----|------|
| Freemium with free AI tier | $29/mo flat for one cloud account, justified by replacing a recurring contractor hour or Zapier+sheet stack already observed in research |
| Contact sales | Public $19–49/mo; annual 2 months free after retention signal |

---

## First-10-Users

| Bad | Good |
|-----|------|
| Post on social media and Product Hunt | (1) Show HN with working CLI + one sample PR. (2) Comment on three active r/devops cost threads with the exact pain quote + link. (3) Outreach template: “Saw your comment on idle ASGs — built a bot that only opens PRs, doesn’t apply. Worth a look?” |

---

## Kill Criteria

| Bad | Good |
|-----|------|
| If it doesn’t work out | No paying user after 40 qualified conversations; cannot get 10 people to run the CLI in 21 days at $0; AWS/GCP ships native “open a PR” rightsizing at comparable friction |

---

## Whole-blueprint smell tests

Fail the blueprint if:

- Evidence section could be written without any search
- Principles could apply to any SaaS product
- UX description depends on “AI”, “clean”, or “modern”
- Distribution does not name a specific community or channel
- Architecture needs a team or vague “microservices”
- Scorecard floors were soft-pedaled (“almost 7”)

Pass only when a skeptical founder could start building the same day without inventing missing pieces.
