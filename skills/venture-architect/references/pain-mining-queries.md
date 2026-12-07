# Pain Mining Queries

Production-grade search patterns for discovering real frustration and willingness-to-pay signals.  
Use these as templates. Replace placeholders in `[brackets]`. Run multiple variations. Prefer recent results (past 12–24 months) unless hunting for long-standing abandoned projects.

---

## 1. Reddit — Frustration & Willingness-to-Pay

```
site:reddit.com "I would pay" OR "I'd pay" OR "willing to pay" OR "take my money" [domain or tool]
site:reddit.com "is there a tool" OR "looking for a tool" OR "alternative to" [pain point]
site:reddit.com "hate" OR "sucks" OR "nightmare" OR "hell" (Salesforce OR Jira OR Notion OR QuickBooks OR HubSpot OR Zendesk)
site:reddit.com "Excel" OR "spreadsheet" OR "Google Sheet" ("I built" OR "we use" OR "maintaining") (automation OR script OR macro)
site:reddit.com "self-hosted" OR "open source" ("I wish" OR "missing" OR "abandoned" OR "no longer maintained")
site:reddit.com/r/SaaS OR site:reddit.com/r/Entrepreneur OR site:reddit.com/r/startups "validated" OR "paying customers" OR "MRR"
site:reddit.com "workaround" OR "Rube Goldberg" OR "duct tape" [process]
```

Industry-specific examples:

```
site:reddit.com/r/sysadmin OR site:reddit.com/r/msp ("billing" OR "invoicing" OR "ticketing") ("manual" OR "painful" OR "hate")
site:reddit.com/r/webdev OR site:reddit.com/r/javascript ("boilerplate" OR "scaffolding" OR "I always have to")
site:reddit.com/r/accounting OR site:reddit.com/r/bookkeeping ("QuickBooks" OR "Xero") ("export" OR "reconciliation" OR "nightmare")
```

---

## 2. Hacker News

```
site:news.ycombinator.com "Ask HN" ("tool for" OR "alternative to" OR "how do you")
site:news.ycombinator.com "I would pay" OR "take my money" OR "shut up and take my money"
site:news.ycombinator.com "abandoned" OR "unmaintained" OR "looking for maintainer"
site:news.ycombinator.com "Excel" OR "spreadsheet" ("business" OR "ops" OR "finance")
site:news.ycombinator.com "Show HN" ("I built" OR "side project") (comment saturation or high engagement)
```

Also search via HN Algolia:

```
https://hn.algolia.com/?q=%22I%20would%20pay%22&sort=byDate
https://hn.algolia.com/?q=abandoned%20OR%20unmaintained&sort=byDate
```

---

## 3. GitHub — Abandoned Demand & Issue Pain

```
"I would pay" OR "happy to pay" OR "willing to sponsor" OR "looking for paid support" is:issue is:open
"abandoned" OR "unmaintained" OR "looking for maintainer" is:issue is:open stars:>100
stars:>500 pushed:<2024-01-01 is:public  # high-star, low-activity candidates
"is there any way" OR "how can I" OR "feature request" label:enhancement is:open comments:>10
"fork" "maintained" "private" OR "we maintain our own" is:issue
```

Useful GitHub search UI filters:
- `is:public archived:false stars:>200 pushed:<2023-06-01`
- Sort by recently updated issues on high-star repos that have gone quiet.

Look inside popular repos for:
- Long-running open issues with many 👍
- Comments saying “we built an internal tool for this”
- Discussions about paid hosted versions that never appeared

---

## 4. X / Twitter

```
"I would pay" OR "take my money" OR "someone build" (tool OR app OR SaaS OR script)
"looking for a tool" OR "any tool that" OR "alternative to" -filter:replies
"Excel" OR "Google Sheets" ("automation" OR "script" OR "hate")
"Salesforce" OR "Jira" OR "Notion" OR "Airtable" ("sucks" OR "too expensive" OR "overkill")
```

Also monitor:
- Lists of indie hackers and indie makers
- Posts from people complaining about internal tools

---

## 5. Product Hunt, Indie Hackers, Forums

```
site:producthunt.com "I wish" OR "missing feature" OR "would be perfect if"
site:indiehackers.com "I would pay" OR "validated idea" OR "paying customers"
site:news.ycombinator.com OR site:reddit.com "internal tool" OR "we built our own"
```

---

## 6. Excel / Script / Internal Tool Proxies

These are high-signal because people already invest time or money:

```
"Google Apps Script" OR "Excel VBA" OR "Airtable script" OR "Notion API" ("I wrote" OR "I built" OR "shared")
"Zapier" OR "Make.com" OR "n8n" ("too expensive" OR "hitting limits" OR "complex")
"internal tool" OR "admin dashboard" OR "ops tool" ("we use" OR "I maintain")
"Retool" OR "Appsmith" OR "Budibase" ("expensive" OR "limited" OR "self-hosted")
```

---

## 7. Big Tech / Enterprise Pain

```
"Salesforce" ("too complex" OR "too expensive" OR "admin" OR "technical debt")
"Jira" ("workflow" OR "permissions" OR "slow" OR "hate")
"Notion" ("database" OR "permissions" OR "slow" OR "moved to")
"QuickBooks" OR "Xero" OR "NetSuite" ("integration" OR "export" OR "API" OR "pain")
"Workday" OR "ServiceNow" OR "SAP" ("implementation" OR "consultant" OR "nightmare")
```

---

## Execution Tips for the Agent

1. Run at least 6–8 targeted searches across different platforms before synthesizing.
2. Prefer primary evidence (quotes, issue counts, upvote scores) over summaries.
3. Note the date of the complaint. Pain that is still being voiced in 2025–2026 is more valuable.
4. Distinguish between “people complain” and “people already pay or spend serious time”. The latter is gold.
5. When you find an abandoned high-star repo, open the issue tracker and the fork network. That is often where the real demand hides.
6. Save 3–5 concrete pieces of evidence per promising pain cluster. You will need them for the Scorecard.

These queries are starting points. Adapt ruthlessly to the domain the user is exploring.
