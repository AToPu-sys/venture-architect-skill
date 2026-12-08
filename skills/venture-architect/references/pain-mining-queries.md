# Pain Mining Queries

Templates for real frustration and willingness-to-pay. Replace `[brackets]`. Prefer recent results. Capture primary evidence, not summaries.

---

## Reddit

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
site:reddit.com/r/sysadmin OR site:reddit.com/r/msp ("billing" OR "ticketing") ("manual" OR "painful")
site:reddit.com/r/webdev OR site:reddit.com/r/devops ("boilerplate" OR "I always have to" OR "sick of")
site:reddit.com/r/accounting ("QuickBooks" OR "Xero") ("export" OR "reconciliation" OR "API")
```

## Hacker News

```
site:news.ycombinator.com "Ask HN" ("tool for" OR "alternative to" OR "how do you")
site:news.ycombinator.com "I would pay" OR "take my money"
site:news.ycombinator.com "abandoned" OR "unmaintained" OR "looking for maintainer"
```

Algolia: `https://hn.algolia.com/?q=%22I%20would%20pay%22&sort=byDate`

## GitHub

```
"I would pay" OR "happy to pay" OR "willing to sponsor" OR "looking for paid support" is:issue is:open
"abandoned" OR "unmaintained" OR "looking for maintainer" is:issue is:open stars:>100
stars:>500 pushed:<2024-06-01 is:public archived:false
"we maintain our own fork" OR "private fork" is:issue
label:enhancement is:open comments:>15 stars:>200
```

Inspect high-star stagnant repos: issue 👍 counts, paid-support asks, forks.

## X

```
"I would pay" OR "take my money" OR "someone build" (tool OR app OR SaaS OR script)
"looking for a tool" OR "alternative to" since:2025-01-01
"Salesforce" OR "Jira" OR "Notion" ("sucks" OR "too expensive" OR "overkill")
```

## Workarounds (strong WTP proxy)

```
"Google Apps Script" OR "Excel VBA" OR "Airtable script" OR "Notion API" ("I wrote" OR "I built")
"Zapier" OR "Make.com" OR "n8n" ("too expensive" OR "hitting limits" OR "brittle")
"Retool" OR "Appsmith" OR "Budibase" ("expensive" OR "limited" OR "self-hosted")
"internal tool" OR "admin dashboard" ("we built" OR "I maintain")
```

## Enterprise suite pain

```
"Salesforce" ("too complex" OR "too expensive" OR "technical debt")
"Jira" ("workflow" OR "permissions" OR "hate")
"Notion" ("database" OR "permissions" OR "moved away")
"QuickBooks" OR "Xero" OR "NetSuite" ("integration" OR "export" OR "API pain")
"Workday" OR "ServiceNow" OR "SAP" ("implementation" OR "nightmare")
```

---

## Agent rules

1. ≥ 6 targeted searches before synthesis.
2. Prefer quotes, counts, dates over paraphrases.
3. “Complains” ≠ “pays or burns time weekly”. Only the latter supports WTP.
4. Keep 4–6 concrete evidence items per cluster for the blueprint.
5. Adapt queries to the domain; generic queries produce generic ideas.
