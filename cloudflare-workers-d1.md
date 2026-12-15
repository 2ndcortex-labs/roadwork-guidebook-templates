---
kind: template
atlas: ""
destination: ""
---
# Guidebook: Cloudflare Workers & D1 Edge Services
_Guidebook, made 2026-12-14 by /roadwork-guidebook; open until retired._

**Architectures:** Edge APIs, operational dashboards, StreamableHTTP MCP servers, webhooks, lightweight SaaS backends

Standards, stack, vendors, and engineering judgements for building and operating Cloudflare Workers with D1 SQLite and Cloudflare Access.
- Covers Worker structure, D1 persistence, Zero Trust access rules, and zero-secret deployments.

## Standards
- Write Workers as clean ES modules (`.mjs` or TypeScript compiling to ESM) with zero unnecessary runtime dependencies.
- Apply strict security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Cache-Control: no-store` on authenticated/admin routes) to all HTML and API responses.
- Protect every state-mutating browser route with both Cloudflare Access identity verification and an explicit CSRF header check (`X-Requested-With: fetch` or equivalent).
- Encrypt sensitive tokens stored in D1 at rest using AES-256-GCM with keys derived from Worker secrets — never store plaintext third-party credentials in D1 rows.
- Never write raw secrets to disk, `wrangler.jsonc`, or git; sync Worker secrets in memory at deploy time.

## Stack
- **Runtime:** Cloudflare Workers (ESM, `compatibility_date` >= `2025-03-01`)
- **Database:** Cloudflare D1 (SQLite) with local `node:sqlite` parity for unit/integration tests
- **Routing & Domains:** Cloudflare Workers Custom Domains (preferred over raw `workers.dev` URLs)
- **CLI / Deploy:** `wrangler` or official `cf` CLI
- **Edge Security:** Cloudflare Access (Zero Trust) for interactive UIs; path-scoped Access Bypass apps only for token-gated or public read-only endpoints

## Vendors
- **Cloudflare:** Workers, D1, DNS, Custom Domains, Access (Zero Trust), Tunnels. Preferred for low-latency global edge execution, zero cold-start operational UIs, and unified DNS + Zero Trust management.

## Judgements
- Choose **Cloudflare Workers + D1** over containers whenever the workload is request/response HTTP, webhooks, MCP JSON-RPC, scheduled cron jobs, or lightweight dashboards without long-running stateful processes or local filesystem requirements.
- Prefer **Custom Domains** on Workers over manual DNS + route rules so TLS certificates and DNS records are managed atomically.
- Keep public/bypassed endpoints strictly path-scoped (e.g., `/mcp/*`, `/api/ingest/*`) and gate every mutating or private read call with a constant-time-compared Bearer or 128-bit scoped session token.
- Isolate multiple deployments sharing one Cloudflare account by zone/domain filtering and explicitly namespaced Worker and D1 database names.

## Hosts
- **Edge Compute:** Cloudflare Workers (`wrangler.jsonc` / `cf` deploy)
- **Scheduled Jobs:** Cloudflare Workers `cron` triggers for daily retention pruning and background housekeeping

## SOPs
- **Deploy Checklist:** Run full local validation suite against real `node:sqlite` → apply idempotent `schema.sql` → deploy Worker → sync encrypted secrets in memory → verify `/health` returns `200 OK`.
- **Adding a Token-Gated Public Endpoint:** Add the route in the Worker with constant-time token validation, then add the exact path to the Cloudflare Access path-scoped Bypass application.

## Sources
- Cloudflare Workers & D1 official documentation
- 2nd Cortex Labs production Worker deployments and validation suites

## Changelog
- 2026-12-14: made.
