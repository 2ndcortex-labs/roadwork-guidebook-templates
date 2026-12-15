# 2nd Cortex Labs — Roadwork Guidebook Templates

Reusable, organization-wide **Roadwork Guidebook Templates** (`kind: template`) capturing 2nd Cortex Labs' preferred architectures, stacks, vendors, standards, and engineering judgements.

## Available Templates

| Template Slug | Fits Architectures |
|---|---|
| [`cloudflare-workers-d1`](./cloudflare-workers-d1.md) | Edge APIs, operational dashboards, MCP servers, webhooks, lightweight SaaS backends |
| [`railway-containers-tunnels`](./railway-containers-tunnels.md) | Stateful workers, long-running Docker runtimes, persistent-volume services |
| [`secrets-and-zero-trust`](./secrets-and-zero-trust.md) | All web apps, internal platforms, and external client deliverables (Plane A vs. Plane B) |
| [`github-repos-and-git-ops`](./github-repos-and-git-ops.md) | Multi-repo products, 2-Org Ops vs. Target setups, automated Git workflows |
| [`mcp-and-llm-routing`](./mcp-and-llm-routing.md) | StreamableHTTP MCP servers, LLM broker proxies, voice/mobile AI connectors |
| [`node-esm-and-bash-cli`](./node-esm-and-bash-cli.md) | CLI toolkits, automation scripts, zero-dependency Node.js 22+ services |
| [`sqlite-d1-persistence`](./sqlite-d1-persistence.md) | D1 / SQLite web apps, queues, orderbooks, audit logs, encrypted vaults |
| [`ops-dashboards-and-ui`](./ops-dashboards-and-ui.md) | Operational dashboards, internal admin consoles, real-time monitoring UIs |

## Use With Roadwork

Point your project's `guidebook-templates` setting (in `roadwork/config.json` or via `ROADWORK_CONFIG` in `.claude/settings.json`) to this repository:

```text
/roadwork-config guidebook-templates https://github.com/2ndcortex-labs/roadwork-guidebook-templates
```

Or via `ROADWORK_CONFIG` in `.claude/settings.json`:

```json
{
  "env": {
    "ROADWORK_CONFIG": "{\"guidebook-templates\":\"https://github.com/2ndcortex-labs/roadwork-guidebook-templates\"}"
  }
}
```

Then list and pull any template inside a Roadwork session:

```text
/roadwork-guidebook
/roadwork-guidebook template: cloudflare-workers-d1
```
