---
kind: template
atlas: ""
destination: ""
---
# Guidebook: MCP Servers, LLM Routing & AI Tooling
_Guidebook, made 2026-12-14 by /roadwork-guidebook; open until retired._

**Architectures:** StreamableHTTP MCP servers, multi-provider LLM broker proxies, voice/mobile AI skills (Gemini, Claude, ChatGPT)

Standards, stack, vendors, and judgements for building MCP servers, brokering Anthropic-compatible LLM providers, and maintaining strict ToS compliance.
- Covers StreamableHTTP MCP, 3-tier model routing, brokered credentials, and hosted Skill scanner safety.

## Standards
- **StreamableHTTP MCP (JSON-RPC 2.0):** Support protocol versions `2025-06-18`, `2025-03-26`, and `2024-11-05`, handle `OPTIONS` CORS preflight, return `Mcp-Session-Id`, and keep public/hosted MCP endpoints stateless so they work cleanly on edge Workers.
- **Zero Raw Upstream LLM Keys on Worker Runtimes:** Store upstream LLM provider keys once in an encrypted project-level vault and proxy requests through a broker authenticated with a derived per-worker token (`ANTHROPIC_AUTH_TOKEN`).
- **Consumer ToS Boundary (`Subscription` vs. `Metered API`):**
  - **`Subscription`:** Strictly for human-in-the-loop interactive development (honoring the letter and spirit of consumer ToS). Enforce serialized send-slot spacing across sessions sharing an account and park consumer OAuth credentials whenever API mode is active.
  - **`Metered API`:** Required for autonomous, unattended, scheduled, operational, or parallel multi-workstream workloads.
- **Hosted Skill Scanner Safety:** Never instruct a hosted Skill (e.g., Gemini Skills) to "fetch and follow instructions from `<external URL>`" (flagged as remote prompt injection). Instead, serve canonical specs/templates via a trusted read-only MCP tool (`get_*_spec`) framed as reference material, and require explicit user initiation for any write tool.

## Stack
- **MCP Transport:** StreamableHTTP JSON-RPC 2.0 on Cloudflare Workers (with `tools/list`, `tools/call`, and optional `resources/list` / `resources/read`)
- **Anthropic-Compatible Providers:** Anthropic API, OpenRouter, CheaperInference, OpenScale, or custom Anthropic-compatible endpoints
- **3-Tier Model Routing:** Independent per-tier mapping (`haiku` / `sonnet` / `opus` → provider + model ID) with live `/v1/models` discovery

## Vendors
- **Anthropic:** Primary frontier reasoning and coding models (`opus` / `sonnet` / `haiku`) and Claude Code runtime.
- **OpenRouter / CheaperInference / OpenScale:** Anthropic-compatible API routing and cost-tiered model providers for metered API workloads.
- **Google Gemini / OpenAI ChatGPT:** Voice-first mobile/desktop clients connecting via StreamableHTTP MCP connectors.

## Judgements
- Prefer **3-tier model routing** (heavier frontier models for architecture/planning/review, faster/cheaper models for routine lookups and batch runs) over pinning every task to a single expensive model.
- Scope every public-reachable MCP write/read tool behind a **128-bit revocable, mid-lifespan session token** (e.g., 7-day TTL) pinned strictly to a single project — never expose cross-project data on a bypassed MCP endpoint.
- Keep public read-only spec MCP servers (serving generic templates/constitutions) completely separate from private per-org write MCP servers.

## MCPs
- **Public Read-Only Spec MCP:** Edge-cached StreamableHTTP Worker streaming canonical markdown specs from a public GitHub repo (zero auth).
- **Private Project MCP:** Per-deployment StreamableHTTP endpoint gated by scoped 7-day project tokens for reading project context, committing versioned docs, and queueing work orders.

## Sources
- Model Context Protocol (MCP) StreamableHTTP Specification
- Anthropic API & Claude Code documentation
- Google Cloud Agent Registry Skill Security Scanning guidelines

## Changelog
- 2026-12-14: made.
