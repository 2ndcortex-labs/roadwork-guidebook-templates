---
kind: template
atlas: ""
destination: ""
---
# Guidebook: Node.js 22 ESM & Bash CLI Engineering
_Guidebook, made 2026-12-14 by /roadwork-guidebook; open until retired._

**Architectures:** CLI toolkits, automation scripts, zero-dependency Node.js services, validation harnesses

Standards, stack, vendors, and judgements for writing crisp, portable, zero-bloat Node.js 22+ ESM modules and hardened Bash scripts.
- Emphasizes standard-library built-ins, deterministic testing, and safe shell hygiene.

## Standards
- **Node.js 22+ Built-Ins First:** Use native ESM (`.mjs`), `node:sqlite`, `node:crypto` (WebCrypto / `timingSafeEqual`), `node:http`, `node:fs`, `node:assert/strict`, and native `fetch` before adding any third-party npm package.
- **Hardened Bash (`set -euo pipefail`):** Every `.sh` script must declare `#!/usr/bin/env bash`, enable `set -euo pipefail`, quote variable expansions (`"${VAR}"`), clean up temp dirs via `trap 'rm -rf "${TMP}"' EXIT`, and have its executable bit (`chmod +x`) verified in CI.
- **Safe Env & Input Parsing:** Parse `.env` files with a dedicated line parser (never `eval` or unsanitized `source` of untrusted files); validate slugs with strict regex (`^[a-z0-9][a-z0-9-]{0,62}$`); reject path traversal (`..`) and symlink escapes.
- **Single-Command End-to-End Validation:** Maintain a deterministic `./scripts/validate.sh` that checks executable bits, `bash -n`, `node --check`, unit tests, and real integration paths in one run.

## Stack
- **Runtime:** Node.js 22+ (ESM `.mjs`, `node:sqlite`, `node:crypto`, `node:test` / `node:assert/strict`)
- **Shell:** Bash (macOS + Linux portable — avoid GNU-only `sed -i` flags without portable wrappers)
- **Tooling:** `git`, `curl`, `jq`-free JSON handling via `node -e` / `node --input-type=module` when Node is already present

## Vendors
- **Node.js (LTS 22+):** Primary cross-platform scripting and server runtime.

## Judgements
- Reach for **Node.js ESM** instead of complex Bash whenever a script needs JSON parsing, HTTP retry logic, cryptography, or SQLite queries — keep Bash thin for process orchestration and environment wiring.
- Keep zero-build `.mjs` files directly runnable in both Node.js (for fast local testing) and Cloudflare Workers (where compatible) to avoid slow bundler feedback loops.
- Prefer explicit, self-contained helper modules with named exports over deep framework abstractions.

## Coding Standards
- Always use constant-time comparison (`crypto.timingSafeEqual`) for Bearer tokens and HMAC signatures.
- Never log raw secret values or full `process.env` dumps; log key names, counts, and masked lengths only.
- Always bound retries and timeouts (`--max-time`, `AbortSignal.timeout`) on every network call so automation never hangs indefinitely.

## Sources
- Node.js 22 API Documentation (`node:sqlite`, `node:crypto`, `node:assert`)
- ShellCheck & POSIX/Bash hardening guidelines

## Changelog
- 2026-12-14: made.
