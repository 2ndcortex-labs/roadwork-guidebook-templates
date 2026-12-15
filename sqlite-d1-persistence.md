---
kind: template
atlas: ""
destination: ""
---
# Guidebook: SQLite & Cloudflare D1 Persistence
_Guidebook, made 2026-12-14 by /roadwork-guidebook; open until retired._

**Architectures:** D1 / SQLite-backed web apps, work-order queues, audit logs, token vaults, lightweight SaaS data layers

Standards, stack, vendors, and judgements for designing, migrating, testing, and operating SQLite and Cloudflare D1 databases.
- Focuses on real-SQLite test parity, idempotent migrations, and bounded retention.

## Standards
- **Real SQLite Test Parity:** Test every D1 query module locally against real in-memory `node:sqlite` (`new DatabaseSync(':memory:')` wrapped in a thin D1 `.prepare().bind().first()/.all()/.run()` shim) — never mock SQL strings.
- **Idempotent Schema & Safe Runtime Migrations:** Write `schema.sql` using `CREATE TABLE IF NOT EXISTS` and `CREATE INDEX IF NOT EXISTS`. When adding columns to live tables, pair `schema.sql` updates with idempotent runtime `ALTER TABLE ... ADD COLUMN ...` guards (catching duplicate-column errors cleanly) so zero-downtime deploys never fail on existing databases.
- **UTC Timestamps Everywhere:** Store all timestamps as ISO-8601 UTC strings (`new Date().toISOString()`) or integer epoch milliseconds (`*_ms`) for monotonic ordering and TTL comparisons.
- **Bounded Retention:** Every append-only log, progress feed, or completed-work table must have an explicit retention window (e.g., 60 days) and a scheduled pruning routine.
- **Parameterized Queries Only:** Always bind parameters via `?` placeholders; never interpolate user input into SQL strings.

## Stack
- **Production DB:** Cloudflare D1 (SQLite at the edge)
- **Local Test Engine:** Node.js 22+ built-in `node:sqlite` (`DatabaseSync`)
- **Encryption (Sensitive Columns):** WebCrypto AES-256-GCM (`enc_v1:<iv>:<ciphertext>`) for any stored tokens

## Vendors
- **Cloudflare D1:** Serverless SQLite database integrated natively with Cloudflare Workers.

## Judgements
- Use **SQLite / D1** as the default persistence layer for control planes, orderbooks, vaults, and multi-tenant web apps until write-throughput or analytical query volume genuinely demands Postgres or an analytics warehouse.
- Keep complex business logic and query wrappers in a dedicated data-access module (e.g., `orderbook.mjs`) separate from HTTP routing so the exact same module is unit-tested in Node.js and bundled into Workers.
- Use explicit `CHECK (...)` constraints on enum/status columns and `DEFAULT` values on all non-null columns so invalid state is rejected at the storage boundary.

## SOPs
- **Adding a Table or Column:** Update `schema.sql`, add an idempotent runtime `ensure*Column(db)` helper if altering an existing table, add a `node:sqlite` test covering both fresh and migrated schemas, and apply `schema.sql` automatically during deploy.
- **Token/Slot Serialization:** Use atomic conditional `UPDATE` / `INSERT ... ON CONFLICT DO UPDATE` statements for claims, monotonic counters, and rate-limit slots.

## Sources
- Cloudflare D1 documentation
- SQLite official documentation & Node.js `node:sqlite` API

## Changelog
- 2026-12-14: made.
