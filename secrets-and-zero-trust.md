---
kind: template
atlas: ""
destination: ""
---
# Guidebook: Two-Plane Secrets & Zero-Trust Hygiene
_Guidebook, made 2026-12-14 by /roadwork-guidebook; open until retired._

**Architectures:** All web apps, APIs, internal automation platforms, and external client deliverables

Standards, stack, vendors, and judgements for strict blast-radius isolation across build/platform secrets (Plane A) and product runtime secrets (Plane B).
- Enforces zero raw secrets in git, chat, CLI arguments, docs, or logs.

## Standards
- **Two-Plane Separation (Non-Negotiable):**
  - **Plane A (Build / Platform Secrets):** Org-level infra, repo tokens, centralized LLM API keys, and dev/preview tooling keys managed by the build platform. Never duplicated in product docs or hardcoded in repos.
  - **Plane B (Product / Runtime Secrets):** Live production credentials (DB passwords, payment keys, customer OAuth secrets) governed strictly by the target deployment environment (Org-Standard GSM/Cloudflare/Railway OR External Target like AWS Secrets Manager, Vercel, client vault, or self-hosted `.env`).
- **Build ≠ Runtime:** Production/live credentials never enter coding workspaces, agent containers, git repositories, or planning docs (unless an internal utility workspace is explicitly authorized).
- **Secret-Store Agnostic Code:** Application code reads secrets strictly from standard runtime environment variables or platform bindings and maintains a versioned `.env.example` (key names and formats only — zero values).
- **Zero Secrets in CLI Args or Chat:** Secret management CLIs must reject raw secret values as positional CLI arguments (accepting stdin, env var, file, hidden prompt, or server-side copy only) and never print raw values to stdout/stderr.
- **Browser-Masked Secret Entry:** Human Operators enter new third-party keys through password-masked, CSRF-protected, Zero-Trust web forms — never pasted into chat.

## Stack
- **Org Vault:** Google Cloud Secret Manager (dedicated GCP Project per organization)
- **At-Rest App/Platform Vaults:** AES-256-GCM encryption in D1/SQLite for scoped repo and provider tokens
- **Zero-Disk Auth:** Deterministic HMAC-SHA256 derived Bearer tokens (computed in memory from a master secret)
- **Access Control:** Cloudflare Access Service Tokens + Fine-Grained GitHub Tokens (FGTs)

## Vendors
- **Google Cloud Secret Manager (GSM):** Canonical per-organization secret store with isolated `gcloud` profiles.
- **Cloudflare Access:** Zero Trust authentication layer for all internal web surfaces and secret drop-in forms.

## Judgements
- Prefer **centralized broker proxies** (where upstream API keys live in one encrypted vault and callers authenticate with a scoped derived token) over distributing raw upstream API keys to individual containers or machines.
- Block reserved platform/billing/tunnel/system env var names (`PATH`, `ANTHROPIC_*`, `CF_TUNNEL_TOKEN`, etc.) from being overwritten by per-workspace tooling secret loaders.
- Run automated secret-pattern scanners on staged git commits and redact token patterns (`ghp_`, `github_pat_`, `sk-ant-`, `sk-or-v1-`, `AKIA`, PEM keys) before persisting logs or telemetry.

## SOPs
- **New Project Secrets Contract:** Declare Plane B runtime secrets target (`Org-Standard` vs. `External Target`), app consumption pattern, and Dev/Preview vs. Prod-Only split before writing application code.
- **Credential Rotation:** Rotate org-level tokens in GSM and re-sync downstream services in memory; revoke per-repo FGTs immediately when a workspace seat is removed.

## Sources
- Google Cloud Secret Manager best practices
- OWASP Secrets Management Cheat Sheet
- 2nd Cortex Labs Two-Plane Secrets Architecture

## Changelog
- 2026-12-14: made.
