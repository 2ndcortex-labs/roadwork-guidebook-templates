---
kind: template
atlas: ""
destination: ""
---
# Guidebook: GitHub Repositories, Multi-Org & Git Ops
_Guidebook, made 2026-12-14 by /roadwork-guidebook; open until retired._

**Architectures:** Multi-repo software products, 2-Org Ops vs. Target setups, automated and agent-assisted Git workflows

Standards, stack, vendors, and judgements for repository topology, least-privilege GitHub authentication, and safe automated Git operations.
- Clearly defines Target Repos, Reference Repos, and Operational Register Repos.

## Standards
- **Three Distinct Repository Roles:**
  - **Target Repo *(a.k.a. `Trusted repo` — Read/Write)*:** Where all **versioned work product** (code, configs, docs, assets) lives and is committed/pushed. No build work starts without an assigned Target Repo.
  - **Reference Repo *(Read-Only)*:** External or sibling repositories consulted for context only; excluded from write/push permissions and `Source control:` lists.
  - **Operational Register Repo (`nexus-*`):** Holds structured lifecycle metadata (charter, plans, gates) — never holds application work product.
- **2-Org GitHub Model:** Cleanly separate the **Ops Org** (holding operational/oversight repos) from an optional **Project Target Org** (holding product/client code repos), supporting per-repo Fine-Grained Tokens (FGTs) with Target Org token fallback.
- **URL-Scoped Git Credentials:** Use a URL-scoped `git` credential helper so each repository receives only its own R/W or RO token (never a broad global personal access token with write access to unrelated repos).
- **Pre-Commit Secret Scanning:** Scan staged diffs for common token/key patterns before committing automated documentation or configuration updates.

## Stack
- **Source Hosting:** GitHub (Fine-Grained Personal Access Tokens, GitHub REST API, GitHub Actions)
- **Git Workflows:** `git sparse-checkout --cone` (for isolated multi-workstream doc trees), URL-scoped `git-credential` helper, rebase-retry push wrappers
- **Claude Code Safety:** `autoMode.environment` (`Trusted repo:` + tight per-workspace `Source control:` in `.claude/settings.local.json`)

## Vendors
- **GitHub:** Canonical Git hosting, repository permissions, and REST API automation.

## Judgements
- Prefer **Fine-Grained Tokens (FGTs)** scoped to single repositories (Read-Only for Reference repos, Read/Write for Target repos) over classic org-wide PATs.
- Use **isolated sparse-checkout clones** per concurrent worker/session when multiple agents read/write different subdirectories of a shared documentation repo so `.git/index.lock` collisions never occur.
- Always seed persistent `user.name` and `user.email` in container/automation environments before running any `git commit` to avoid mid-workflow author-identity halts.
- Never force-push shared `main` branches; use `git pull --rebase` with bounded retry loops for automated documentation commits.

## SOPs
- **Seating a Target Repo:** Assign the repository in the project's Target Repo pool, sync its scoped token and `autoMode.environment` (`Trusted repo` / `Source control`), and verify write access via `git push --dry-run` before building.
- **Removing Access:** Unseat the repo from the workspace and immediately revoke/remove its credential entry on the next sync.

## Sources
- GitHub Fine-Grained Personal Access Token documentation
- Git `sparse-checkout` & `gitcredentials` documentation
- 2nd Cortex Labs multi-org Git operations

## Changelog
- 2026-12-14: made.
