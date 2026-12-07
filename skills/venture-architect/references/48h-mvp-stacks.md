# 48-Hour MVP Stacks

Boring, proven combinations that a strong solo founder can actually ship in a weekend. Prefer these in Phase 4 unless the user has a strong existing preference.

---

## General Principles

- Boring technology wins at this stage.
- One database, one deploy target, minimal moving parts.
- Auth only if truly required for v0. Many tools can start with magic links, API keys, or even no auth.
- LLM calls should be offline, batch, or one-shot background — never in the critical synchronous path if avoidable.
- Deploy to something that takes minutes (Railway, Fly, Render, Vercel, Cloudflare, a single VPS).

---

## Recommended Stacks by Product Type

### CLI + Optional Hosted Backend
- Language: Go, Rust, or TypeScript (Bun/Node)
- Distribution: Homebrew / npm / direct binary + GitHub releases
- Backend (if needed): Go or Node + SQLite or Postgres + Stripe
- Auth: API keys or simple device flow

### Browser Extension
- Plasmo or plain WXT + TypeScript
- Storage: chrome.storage or IndexedDB
- Backend (optional): minimal Cloudflare Worker or single Node service
- Monetization: license key or Stripe Customer Portal

### Simple Web App / Dashboard
- Next.js or SvelteKit + TypeScript
- DB: SQLite (Turso/LibSQL) or Postgres (Neon/Supabase)
- Auth: Magic link (Clerk/Lucia/Auth.js) only if required
- Payments: Stripe Checkout + Customer Portal
- Hosting: Vercel / Railway / Fly

### GitHub Action / CI Tool
- TypeScript or Go
- Runs in GitHub’s environment
- Paid layer: org-level policy, dashboard, or hosted runners later

### Webhook / Background Worker / Email Parser
- Node or Go
- Queue: none at first, or a simple DB-backed queue
- Trigger: Stripe webhooks, GitHub webhooks, inbound email (e.g. Resend/Postmark), cron

### Local-First / Privacy Tool
- Tauri or plain Electron only if necessary; prefer web + local storage or pure CLI
- Sync later; v0 can be fully local
- SQLite on device

---

## What to Deliberately Leave Out of v0

- Multi-tenant complex permissions
- Real-time collaboration
- Mobile apps
- Heavy analytics
- Custom domain onboarding flows
- Anything that requires a second service “just in case”

---

## LLM Placement Rules

- Prefer: offline analysis, batch jobs, one-shot generation of config or mappings, background summarization.
- Avoid: synchronous chat in the main user loop for v0.
- If the product needs AI, hide it. The user should feel they are using a precise tool, not “talking to AI”.
