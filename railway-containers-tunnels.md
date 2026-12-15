---
kind: template
atlas: ""
destination: ""
---
# Guidebook: Railway Containers & Private Cloudflare Tunnels
_Guidebook, made 2026-12-14 by /roadwork-guidebook; open until retired._

**Architectures:** Long-running stateful workers, Dockerized agent runtimes, persistent-volume services, private internal tools

Standards, stack, vendors, and judgements for running stateful containers on Railway with private-only ingress over Cloudflare Tunnels behind Cloudflare Access.
- Covers container isolation, persistent volume layout, zero-public-port networking, and health/lifecycle hygiene.

## Standards
- **Zero public Railway domains:** Never expose a stateful worker container directly on a public Railway URL; route all HTTP/WebSocket ingress exclusively through an outbound `cloudflared` Cloudflare Tunnel bound to a Cloudflare Access-protected hostname.
- Keep all persistent configuration, credentials, and runtime state under a dedicated mounted volume directory (e.g., `/workspace/.config/`, directory mode `0700`, secret files mode `0600`) strictly outside project Git worktrees.
- Bind internal HTTP gateways, preview servers, and MCP servers to `127.0.0.1` only so `cloudflared` is the sole ingress path.
- Make container entrypoints idempotent on restart: re-verify permissions, seed persistent git identity if absent, restore config symlinks, and cleanly resume background processes.

## Stack
- **Container Host:** Railway (Dockerfile builds, persistent `/workspace` volumes, GraphQL API for provisioning & usage telemetry)
- **Private Ingress:** `cloudflared` (Cloudflare Tunnel token-based outbound connector)
- **Zero Trust Auth:** Cloudflare Access (interactive SSO for browsers + Service Token headers `CF-Access-Client-Id` / `CF-Access-Client-Secret` for headless/CLI clients)
- **Container Runtime:** Node.js 22+, Bash (`set -euo pipefail`), `tmux` (for persistent interactive terminal sessions), `git`

## Vendors
- **Railway:** Container hosting, persistent volumes, and live compute cost telemetry. Preferred over raw VMs for fast Docker deploys, simple persistent storage, and GraphQL automation.
- **Cloudflare:** Tunnels (`cloudflared`) and Cloudflare Access for private, zero-open-port ingress.

## Judgements
- Choose **Railway + Cloudflare Tunnel** over Cloudflare Workers whenever a service needs long-running processes, local Git checkouts, `tmux`/PTY sessions, native binaries, or multi-gigabyte persistent disk storage.
- Prefer **hot-sync endpoints** (authenticated over the private tunnel) that update container config/secrets and reload live environment variables without requiring a full Railway container restart.
- Keep container images lean and deterministic; persist user/session state on the mounted volume rather than baking environment-specific state into images.

## Hosts
- **Compute & Volumes:** Railway services with mounted persistent `/workspace` volume
- **Ingress:** Outbound `cloudflared` daemon routing `<slug>.<domain>` → `127.0.0.1:<gateway-port>` and `<slug>-preview.<domain>` → `127.0.0.1:<preview-port>`

## SOPs
- **Health Verification:** Always expose an unauthenticated-internal (tunnel-protected) `GET /health` endpoint returning `200 OK` with process status and uptime.
- **Preview Isolation:** Serve operator visual previews from a dedicated local server bound to `127.0.0.1` with strict symlink and path-traversal guards.

## Sources
- Railway Docs & GraphQL API reference
- Cloudflare Zero Trust Tunnels & Access documentation
- 2nd Cortex Labs container worker templates

## Changelog
- 2026-12-14: made.
