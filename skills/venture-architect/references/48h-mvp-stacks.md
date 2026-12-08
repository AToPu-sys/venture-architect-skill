# 48-Hour MVP Stacks

Boring wins. One DB, one deploy target, minimal services.

## Principles

- Auth only if required (magic link, API key, or none)
- LLM offline/batch/one-shot — not in the synchronous critical path if avoidable
- Deploy in minutes: Railway, Fly, Render, Vercel, Cloudflare, single VPS

## By shape

**CLI ± backend:** Go / Rust / TS (Bun); Homebrew/npm/binaries; SQLite or Postgres; Stripe; API keys.  
**Extension:** Plasmo or WXT + TS; chrome.storage; optional Worker; license key or Stripe.  
**Web app:** Next or SvelteKit + TS; SQLite (Turso) or Postgres (Neon); magic link only if needed; Stripe Checkout; Vercel/Railway/Fly.  
**GitHub Action:** TS or Go; paid layer later (org policy/dashboard).  
**Webhook / worker / email:** Node or Go; DB-backed queue if needed; Stripe/GitHub/email/cron triggers.  
**Local-first:** Prefer CLI or web+local storage over Electron; SQLite on device; sync later.

## Leave out of v0

Complex multi-tenant permissions, realtime collab, mobile, heavy analytics, custom-domain onboarding theater, “just in case” extra services.

## LLM placement

Prefer offline analysis, batch jobs, one-shot config/mapping, background summarize. Avoid main-loop chat in v0. User should feel a precise tool, not “talking to AI”.
