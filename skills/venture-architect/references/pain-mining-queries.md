# Pain Mining Queries (High-Signal)

Templates for discovering real frustration and willingness-to-pay. Replace `[brackets]`. Prefer recent results. Run multiple variations. Quantity of searches matters less than quality of evidence captured.

---

## 1. Reddit — Frustration & Money Signals

```
site:reddit.com "I would pay" OR "I'd pay" OR "willing to pay" OR "take my money" [domain]
site:reddit.com "is there a tool" OR "looking for a tool" OR "alternative to" [pain]
site:reddit.com "hate" OR "sucks" OR "nightmare" OR "hell" (Salesforce OR Jira OR Notion OR QuickBooks OR HubSpot OR Zendesk OR Workday)
site:reddit.com ("Excel" OR "Google Sheet" OR "spreadsheet") ("I built" OR "we use" OR "maintaining" OR "macro" OR "script")
site:reddit.com "self-hosted" OR "open source" ("I wish" OR "missing" OR "abandoned" OR "no longer maintained")
site:reddit.com "workaround" OR "Rube Goldberg" OR "duct tape" OR "held together" [process]
site:reddit.com/r/SaaS OR site:reddit.com/r/Entrepreneur OR site:reddit.com/r/startups ("paying customers" OR "MRR" OR "validated")
```

Vertical examples:
```
site:reddit.com/r/sysadmin OR site:reddit.com/r/msp ("billing" OR "ticketing" OR "invoicing") ("manual" OR "painful")
site:reddit.com/r/webdev OR site:reddit.com/r/devops ("boilerplate" OR "I always have to" OR "sick of")
site:reddit.com/r/accounting ("QuickBooks" OR "Xero") ("export" OR "reconciliation" OR "API")
```

---

## 2. Hacker News

```
site:news.ycombinator.com "Ask HN" ("tool for" OR "alternative to" OR "how do you")
site:news.ycombinator.com "I would pay" OR "take my money" OR "shut up and take my money"
site:news.ycombinator.com "abandoned" OR "unmaintained" OR "looking for maintainer"
site:news.ycombinator.com ("Excel" OR "spreadsheet") ("ops" OR "finance" OR "business")
```

Algolia shortcuts:
```
https://hn.algolia.com/?q=%22I%20would%20pay%22&sort=byDate
https://hn.algolia.com/?q=abandoned%20OR%20unmaintained&sort=byDate
https://hn.algolia.com/?q=%22internal%20tool%22&sort=byDate
```

---

## 3. GitHub — Abandoned Demand & Payment Language

```
"I would pay" OR "happy to pay" OR "willing to sponsor" OR "looking for paid support" is:issue is:open
"abandoned" OR "unmaintained" OR "looking for maintainer" is:issue is:open stars:>100
stars:>500 pushed:<2024-06-01 is:public archived:false
"we maintain our own fork" OR "private fork" is:issue
label:enhancement is:open comments:>15 stars:>200
```

Look for:
- High-star repos with stagnant commits but active issue commentary
- Issues with many 👍 and payment language
- Discussions of paid hosted versions that never materialized

---

## 4. X / Twitter

```
"I would pay" OR "take my money" OR "someone build" (tool OR app OR SaaS OR script)
"looking for a tool" OR "any tool that" OR "alternative to" since:2025-01-01
"Salesforce" OR "Jira" OR "Notion" OR "Airtable" ("sucks" OR "too expensive" OR "overkill")
"Excel" OR "Google Sheets" ("automation" OR "hate" OR "nightmare")
```

---

## 5. Internal Tools, Scripts & No-Code Proxies (High WTP Signal)

```
"Google Apps Script" OR "Excel VBA" OR "Airtable script" OR "Notion API" ("I wrote" OR "I built")
"Zapier" OR "Make.com" OR "n8n" ("too expensive" OR "hitting limits" OR "complex" OR "brittle")
"Retool" OR "Appsmith" OR "Budibase" ("expensive" OR "limited" OR "self-hosted")
"internal tool" OR "admin dashboard" OR "ops tool" ("we built" OR "I maintain")
```

These are gold because people are already spending time or money.

---

## 6. Enterprise / Big Suite Pain

```
"Salesforce" ("too complex" OR "too expensive" OR "technical debt" OR "admin")
"Jira" ("workflow" OR "permissions" OR "slow" OR "hate")
"Notion" ("database" OR "permissions" OR "slow" OR "moved away")
"QuickBooks" OR "Xero" OR "NetSuite" ("integration" OR "export" OR "API pain")
"Workday" OR "ServiceNow" OR "SAP" ("implementation" OR "consultant" OR "nightmare")
```

---

## Execution Rules for the Agent

1. Run a minimum of 6–8 targeted searches across platforms before synthesizing.
2. Prefer primary evidence (quotes, counts, dates) over summaries.
3. Recent pain (2025–2026) > old pain, unless it is a long-standing abandoned high-star project.
4. Distinguish “people complain” from “people already pay or burn serious time”. Only the latter strongly supports willingness-to-pay.
5. When you find a high-star abandoned repo, inspect the issue tracker and forks. Demand often hides there.
6. Keep 4–6 concrete evidence items per promising pain cluster for the Scorecard and Blueprint.

Adapt queries aggressively to the domain under exploration. Generic searches produce generic ideas.
