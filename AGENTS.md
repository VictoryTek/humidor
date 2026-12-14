# AGENTS.md
**Humidor** — Rust backend web service (REST API) with a static PWA frontend, containerized with Docker/PostgreSQL. Languages: Rust (edition 2024), JavaScript/HTML/CSS (static frontend), SQL (migrations). Frameworks: warp (HTTP), tokio, deadpool-postgres / tokio-postgres, refinery (migrations). Package manager(s): Cargo (crates.io).

## Commands

Build:
- `cargo build`
- `cargo build --release`

Test:
- `cargo fmt -- --check`
- `cargo clippy --all-targets --all-features -- -D warnings`
- `cargo test --lib --verbose` (unit tests, no database needed)
- `cargo test --tests --verbose` (integration tests; needs Postgres: `docker compose up -d humidor_db`, and `TEST_DATABASE_URL` / `DATABASE_URL` / `JWT_SECRET` set as in `.github/workflows/ci.yml`)
- `cargo audit` (governed by `.cargo/audit.toml`; RUSTSEC-2025-0057, RUSTSEC-2026-0258, RUSTSEC-2026-0367/0368/0369 are intentionally ignored; read the comments there before treating one as a new finding)

Preflight (final gate): `scripts/preflight.sh` (fmt, clippy, build, unit tests, `cargo audit`, a tracked-secrets check; runs integration tests only when `TEST_DATABASE_URL` is set)
Fast verify (also run by the Stop hook): `cargo fmt -- --check && cargo clippy --all-targets --all-features -- -D warnings && cargo test --lib`

## Repository

- Key directories:
  - `src/routes/`, `src/handlers/` — warp routes and per-resource handlers (cigars, humidors, users, auth, favorites, wish list, sharing, admin, backups)
  - `src/services/` — business logic (email via `lettre`, backup, brand/cigar scraping)
  - `src/models/`, `src/middleware/` — domain models; auth, rate limiting, metrics
  - `migrations/` — versioned refinery SQL migrations, applied automatically at startup (`src/main.rs`)
  - `static/` — vanilla JS/HTML/CSS frontend, PWA manifest, service worker
  - `tests/` — integration tests (see `tests/README.md`)
  - `docs/` — design, security, and feature documentation; consult before changing sharing, permissions, or the security model
- Architecture: layered REST API — warp routes → handlers → services/models, backed by PostgreSQL through a deadpool pool, with a separately served static PWA frontend
- Constraints:
  - CI: GitHub Actions (`ubuntu-latest`), Postgres 17 service container for tests, Docker Buildx + Trivy for the docker job (`.github/workflows/ci.yml`)
  - OS requirements: on Linux, building needs OpenSSL development headers and `pkg-config` (`lettre`'s `tokio1-native-tls` pulls in `openssl-sys`)
  - Build layout: `.cargo/config.toml` sets `-fuse-ld=lld` for every target. On a machine without `lld`, build/check can fail at the link step for environment reasons
  - Large disk side-effects: `docker compose build` / the multi-stage Dockerfile produces a full image; `target/` grows to multiple GB
  - Integration tests fail or hang without a live Postgres instance
  - Migrations are forward-only and run at startup; do not add hand-rolled destructive reset or rollback logic
  - `secrets/` holds only `*.txt.example` placeholders; real secrets (`secrets/*.txt`, `.env`) are gitignored. Never print, log, or commit their contents

### Project-specific rules

- Several crates are intentionally pinned behind their latest major (see comments in `Cargo.toml` for `warp`, `jsonwebtoken`, `zip`, and `docs/DEPENDENCY_UPDATES_PLAN.md`). Do not bump them outside a task that is explicitly that migration. Documentation lookups for these crates should confirm the pinned major's API, not the latest.
- A build failure mentioning `lld`, or OpenSSL / `pkg-config`, is an environment gap, not a code defect. Report it distinctly instead of treating it as a code failure.
- If a change touches database-facing code (`src/models`, `src/handlers`, `src/services`, `migrations/`), run the integration tests too.
- Run `cargo audit` when dependencies changed.

## Forbidden commands

Never run these. Settings block them where possible.

- `docker compose down -v` / `docker-compose down --volumes` — reason: destroys the named `postgres_data` and `humidor_data` volumes (live Postgres database and uploaded images); permanent data loss. Use instead: `docker compose stop` or `docker compose down` (no volume flags)
- `docker volume rm postgres_data` / `docker volume rm humidor_data` (or compose-prefixed equivalents such as `humidor_postgres_data`) — reason: same irreversible data loss. Use instead: none — ask the user

## How to work

State the task's tier in one line before starting. If it fits two, use the larger.

- **Tier 1 — ask or explore** (questions, reading code, anything that changes no files): just answer.
- **Tier 2 — standard change** (bug fix, small feature, config or docs change, tests; a few files, no new dependency, no change to a public interface, schema, or build/CI config).
- **Tier 3 — major change** (new dependency; many files or modules; public interface, schema, or migration; security-sensitive code; build, CI, or deploy config; hard to reverse): plan mode, and **wait for approval** before editing.

For Tier 2 and 3, and whenever a workflow skill runs, load the `land` skill before the first edit: it holds the steps, the git and GitHub rules, review, merging, and commit text. If it is not installed, say so and stop at an open pull request. The user can ask for more or less process ("just do it", "full process"); forbidden commands, verification, review, and the merge rules still apply.

The git guard hook is for accidents: add no rules or parsing to it for contrived bypasses.

Merge policy: ask before merging, then merge when the `land` skill's merge rules hold. To make a human click merge instead, change this line to "Merge policy: stop at an open pull request."
