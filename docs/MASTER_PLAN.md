# Humidor — Master Plan

Consolidated from `ANALYSIS_ARCH.md`, `ANALYSIS_BUGS.md`, `ANALYSIS_FEATURES.md`. Duplicate
findings (same root cause reported from multiple angles) have been merged into one entry with
all source tags kept for traceability. Ordered: High → Medium → Low; no particular order within
a tier unless noted.

Tags: `[ARCH]` architecture doc, `[BUG]` bug doc, `[FEAT]` feature doc.

Last verified against the code: 2026-11-01. Entry numbers are stable IDs (referenced from commits
and docs), not a ranking. Open entries cite function names rather than line ranges, since line
numbers drift; line ranges on completed entries are historical.

---

## High Priority
- [x] 0. **[NEW, found during #15]** `revoke_share`/`delete_public_share`/`revoke_public_share` returning 404 for
  an already-gone share fell through warp's `.or()` chain into `delete_humidor` (missing `path::end()` let it match
  any DELETE under `/humidors/{id}/**`), silently **deleting the entire humidor and its cigars**. Triggerable via a
  UI double-click (`revokeShare`/`deletePublicShare` don't disable their button while in flight); owner-only, no
  cross-user exposure. Fixed: `path::end()` added to `update_humidor`/`delete_humidor`.
  Files: `src/routes/humidors.rs`, `src/routes/organizers.rs`
  *Also fixed (same session, user asked to extend it): the identical gap in 5 organizer route pairs
  (brands/sizes/origins/strengths/ring-gauges, 10 filters) in `src/routes/organizers.rs`. Lower severity there —
  no destructive cascade, since no longer-path route exists to fall through from — but the same bug class
  (a garbage-suffixed `PUT .../{id}/garbage` silently updated the record). Mutation-checked; covered by
  `tests/organizer_route_end_tests.rs`.*
  *Residual (cosmetic): `revokeShare`/`deletePublicShare` in `static/app.js` still don't disable their button while the
  request is in flight. After the route fix a repeat click just gets a 404 and an error toast.*

- [x] 1. JWT secret resolution duplicated & diverged — runtime falls back to the hardcoded
  sentinel `"INVALID_SECRET_NOT_CONFIGURED"`, a full authentication bypass on any deployment
  without an explicit `JWT_SECRET`. **[ARCH 1.2] [BUG H1]**
  Files: `src/main.rs:35-135`, `src/handlers/auth.rs:50-74`
- [x] 2. Backup endpoints access control gap — `POST /api/v1/setup/restore` has no auth at all
  (anonymous DB wipe + admin takeover); backup list/download use `with_current_user` instead of
  `with_admin`, so any authenticated user can download a full-DB export of every user's data.
  **[BUG H2] [FEAT #2 security part]**
  Files: `src/routes/backups.rs`, `src/handlers/backups.rs`, `src/services/backup.rs`
- [x] 3. Backup path-traversal guards are lexical no-ops — `starts_with(backups_dir)` on a
  joined `../` path always passes; attacker-controlled multipart filename in upload/setup-restore
  can write outside the backups directory. **[ARCH 4.1]**
  Files: `src/handlers/backups.rs:65-67,163-170,222-229`
- [x] 4. Stored XSS in cigar rendering — user-controlled fields (`notes`, `wrapper`, `binder`,
  `filler`, `name`, `retail_link`, ...) interpolated unescaped into `innerHTML` on shared/public
  humidor pages; JWT lives in `localStorage` and is stealable. `escapeHtml()` exists but isn't
  used on these paths. **[BUG H3]**
  Files: `static/app.js:1067-1114,3520`
- [x] 5. SSRF via cigar-scrape endpoint — arbitrary URL fetched server-side with no scheme
  restriction or private/loopback-IP filtering. **[BUG H5]**
  Files: `src/handlers/cigars.rs:887-902`, `src/services/mod.rs:62-85,481-500`
- [x] 6. Permissive CORS default combines `allow_any_origin()` with `allow_credentials(true)` —
  invalid per the Fetch/CORS spec and a real credential-leak misconfiguration for any cookie-based
  flow. **[ARCH 1.6] [BUG H4]**
  Files: `src/main.rs:545-557,617-628`
- [x] 7. SMTP startup validation checks env vars the mailer never reads (`SMTP_USERNAME`/
  `SMTP_FROM` vs. actual `SMTP_USER`/`SMTP_FROM_EMAIL`) — a fail-fast validator that certifies
  broken configs as good, or rejects working ones. **[ARCH 1.3] [BUG M4]**
  Files: `src/main.rs:167-211`, `src/services/email.rs:18-29`, `src/handlers/auth.rs:945-960`
- [ ] 8. Three coexisting error-handling regimes across handlers; DB/internal error strings
  leaked to clients in several handlers; many endpoints return `200 OK` on failure so clients
  can't distinguish success from error by status code. **[ARCH 3.1] [ARCH 1.9] [BUG M5] [BUG M6]**
  Files: `src/handlers/humidors.rs`, `src/handlers/backups.rs`, `src/handlers/auth.rs`,
  `src/handlers/cigars.rs`, `src/errors.rs`
  *Phases 1-4 done: error text no longer leaks; no 200-on-failure remains (regex sweep of `src/handlers/**`).
  **Left unchecked deliberately** for one residual: 36 sites (`auth.rs` 15, `humidors.rs` 21; the 7 in dead `images.rs` went away with #12)
  use correct statuses but an ad-hoc `{"error": "<text>"}` body instead of `AppError`'s
  `{"error": CODE, "message": text}`. Readers of `error` as display text: `login.js:60`, `forgot-password.js:84`,
  `reset-password.js:115-116`. **Recommendation: leave as is** — converting only buys body-shape consistency and
  would show codes ("UNAUTHORIZED") instead of messages unless all readers are updated in the same change, with
  service-worker cache-busters bumped (stale cached JS) and external API clients (if any) at risk. If ever done:
  convert sites + update those readers + bump cache-busters together.*
- [x] 9. Dual-crate layout — `main.rs` re-declares the entire module tree privately instead of
  depending on the library crate; doubles compile time and lets bin/lib types (e.g. two `DbPool`
  aliases) drift apart silently. **[ARCH 1.1]**
  Files: `src/main.rs:3-9`, `src/lib.rs:4-10`, `Cargo.toml:6-12`
- [x] 10. Middleware → handler dependency inversion; authorization predicates
  (`can_view_humidor`, `can_manage_humidor`) live in an unrelated handler file with no owning
  module. **[ARCH 1.4]**
  Files: `src/middleware/auth.rs:3`, `src/handlers/humidor_shares.rs`, `src/handlers/humidors.rs:2`,
  `src/handlers/cigars.rs:659`
- [x] 11. `.env` containing a real-looking `JWT_SECRET` and DB credentials is tracked in git
  despite being gitignored. **[ARCH 2.1]**
  Files: `.env`, `.gitignore:12`
  *Done: `.env` untracked (local copy kept), `.gitignore` covers `.env.*`, and `scripts/preflight.sh` fails if secret
  files are tracked. History still contains the file (dev placeholders; rewrite not recommended) — treat the committed
  JWT secret / default DB password as public. Since pushed (no unpushed commits as of 2026-11-01).*
- [x] 12. `src/handlers/images.rs` — 159 lines of dead, unrouted multipart image-upload code;
  misleads anyone searching for how uploads actually work (they're base64 JSON, not multipart).
  **[ARCH 2.2] [BUG L1]**
  Files: `src/handlers/images.rs`, `src/handlers/mod.rs`
- [x] 13. Smoking journal / tasting sessions with ratings — biggest expected-feature gap for a
  cigar-inventory app; new `smoking_sessions` table + endpoints, reusing the existing
  quantity-decrement pattern. **[FEAT #1]**
- [x] 14. Per-user data export (CSV/JSON) of the requesting user's own collection. **[FEAT #2
  feature part]**
- [x] 15. Email notifications for share/revoke events — `EmailService` infrastructure already
  paid for, just needs two more methods and fire-and-forget calls from the share handlers.
  **[FEAT #3]**

## Medium Priority

- [ ] 16. `PORT` is parsed twice with two different defaults (9898 vs 3000); the logged port can
  differ from the bound port. Docker Compose and the Dockerfile healthcheck use 9898 and compose sets
  `PORT` (as does the NixOS module), so it only bites when `PORT` is unset or unparseable (e.g. a
  bare `cargo run`): the log says 9898 while the server binds 3000. **[ARCH 1.5] [BUG L2]**
  Files: `src/main.rs` (the "Get server port" block in `main`, and the `PORT` read just before `warp::serve`)
- [ ] 17. `serve_index` and `serve_shared_humidor` re-read `static/index.html` from disk on every
  request, and `serve_index` carries a hardcoded fallback page with a setup-check script that
  duplicates logic now handled elsewhere. (The original string-replace injection is gone: the
  logged-out redirect is now a script in `index.html`'s `<head>`, and `login.js` sends first-run
  visitors to `/setup.html`.) **[ARCH 1.7]**
  Files: `src/main.rs` (`serve_index`, `serve_shared_humidor`)
- [ ] 18. The scraper implementation (most of the 536-line `services/mod.rs`) lives directly in the
  module root instead of its own module. (`url_guard.rs` was already split out by #5.) **[ARCH 1.8]**
  Files: `src/services/mod.rs`
- [ ] 19. Route-module boundaries don't consistently match handler-module boundaries (four
  different mapping conventions coexist). **[ARCH 2.3]**
- [x] 20. Committed development debris: `src/main.rs.backup` (stale pre-#9 copy of `main.rs`),
  `build-errors.txt` (repo root), `src/services/cigar_scraper.py` (orphaned Python duplicate of
  the Rust scraper). **[ARCH 2.4]**
  Fixed: all three deleted.
- [ ] 21. Test harness manually re-creates the `wish_list` table under a stale "V8 migration not
  embedded yet" comment. V8 *is* embedded (`embed_migrations!` in `main.rs`) and the harness runs
  the runner first, so the block is redundant, and it has already drifted (`TIMESTAMP` vs V8's
  `TIMESTAMPTZ`). The runner result is also discarded with `let _ =`, which hides migration
  failures. Fix: delete the block and make a runner failure fatal. **[ARCH 4.2]**
  Files: `tests/common/mod.rs` (setup function), `migrations/V8__create_wish_list_table.sql`
- [ ] 22. `base64` crate declared in `Cargo.toml` but never used. **[ARCH 5.1]**
- [ ] 23. `transfer_ownership` ("transfer all humidors" branch) deletes shares for the target
  user's entire humidor collection, not just the transferred ones, because the delete query runs
  after reassignment (the query binds `to_user_id`, which now owns every humidor it already had
  plus the transferred ones). **[BUG M1]**
  Files: `src/handlers/admin/users.rs` (`transfer_ownership`, `delete_shares_query`)
- [ ] 24. `get_humidor_cigars` selects columns (`c.brand`, `c.size`, `c.origin`, `c.strength`)
  that don't exist on the `cigars` table (it has `brand_id`/`size_id`/... — see V5) — the endpoint
  always 500s. The route is live (`src/routes/humidors.rs`). Needs a failing test first. **[BUG M2]**
  Files: `src/handlers/humidors.rs` (`get_humidor_cigars`), `migrations/V5__create_cigars_table.sql`
- [ ] 25. No password strength/length validation anywhere (setup, admin-create, change,
  reset all accept empty/weak passwords). **[BUG M3]**
- [ ] 26. Service worker caches authenticated API GET responses and never clears them on
  logout — a shared device can see the previous user's cached inventory offline. Only
  `/api/v1/export` was exempted (by #14); `logout()` still clears just `localStorage`, and every
  other `/api/` GET goes through `networkFirstStrategy(..., DYNAMIC_CACHE)`. **[BUG M4b]**
  Files: `static/sw.js` (fetch handler, `networkFirstStrategy`), `static/app.js` (`logout`)
- [ ] 27. Random-recommendation SQL built by string interpolation (`preference_filter`: quote-doubled
  strings and a parsed `i32`; safe today only because of a Postgres default setting) instead of
  bound parameters. **[BUG M7]**
  Files: `src/handlers/cigars.rs` (`get_random_cigar`)
- [ ] 28. `transfer_cigar` opens a transaction, then `verify_cigar_ownership(&pool, ...)` and
  `verify_humidor_ownership(&pool, ...)` take further pool connections while it is held
  (starvation risk under load). The in-transaction fetch also requires `h.user_id = auth.user_id`,
  which disagrees with the shared-edit-permission check done just before it. **[BUG M8]**
  Files: `src/handlers/cigars.rs` (`transfer_cigar`)
- [ ] 29. Row extraction inconsistency: positional `row.get(N)` is the norm (~400 call sites by
  grep) but named `row.get("col")` is also used in ~95, so it is not confined to the middleware —
  positional access breaks silently if a SELECT column list is reordered. **[ARCH 3.2]**
- [ ] 30. Validation is a trait for some request types (cigar/humidor/organizer models) and
  ad-hoc handler code for others (user/auth/share request types — the security-sensitive ones).
  **[ARCH 3.3]**
- [ ] 31. Scraper never captures price or image despite `Cigar` having `price`/`image_url`
  columns and the scraped pages containing both. (The orphaned `cigar_scraper.py` is already
  deleted, see #20.) **[FEAT #4]**
- [ ] 32. Collection analytics dashboard — server-side aggregation endpoint (`GET
  /api/v1/stats`) grouped by brand/origin/strength/value-over-time/humidor fill %. **[FEAT #5]**
- [ ] 33. Wish list → "Mark as purchased" flow, closing the want→own loop. **[FEAT #6]**
- [ ] 34. Humidity/temperature manual reading log per humidor (new table + endpoints + simple
  UI trend). **[FEAT #7]**
- [ ] 35. Scheduled automatic backups via an interval env var, reusing existing
  `create_backup`/`list_backups`/`delete_backup`. **[FEAT #8]**

## Low Priority

- [ ] 36. 83 repetitions of `warp::path("api")` (the `api/v1` prefix) across route files instead of
  one shared prefix filter. **[ARCH 1.10]**
- [ ] 37. `/metrics` endpoint is unauthenticated (it exposes request paths and timings to anyone who
  can reach the port). Consider promoting to Medium if the service is ever exposed publicly
  without a reverse proxy restricting it. **[ARCH 1.11]**
- [ ] 38. `rustfmt.toml` pins edition 2021 while the crate is edition 2024. **[ARCH 2.5]**
- [ ] 39. Handler naming inconsistency: `_handler` suffix only in `backups.rs` to avoid a
  naming collision. **[ARCH 2.6]**
- [ ] 40. Two re-export conventions coexist: curated `pub use` lists vs. glob exports. **[ARCH 2.7]**
- [ ] 41. Error helper macros (`db_error!`, `validation_error!`, `not_found!`) defined and never
  used. **[ARCH 3.4]**
- [ ] 42. Scattered `#[allow(dead_code)]` (9 sites) with no stated intent. #9 is fixed, so they no
  longer mask a dual-crate problem; most sit on `pub` items in the library crate, where rustc
  doesn't warn anyway, so many are probably removable. `with_optional_auth`
  (`src/middleware/auth.rs`) is genuinely unused. **[ARCH 3.5]**
- [ ] 43. `ScrapedCigarData.size` field is declared but never populated by any scraper. **[ARCH 4.3]**
- [ ] 44. Committed prose instructing automated tools to ignore "Rust 2.0" alerts — fragile
  process-patching that should be configured in the alerting tool instead. **[ARCH 4.5]**
  Files: `.github/IGNORE_FALSE_ALERTS.md`, a comment in `Dockerfile`, mentions in
  `docs/ANALYSIS_ARCH.md` and this file
- [ ] 45. Root-level/`docs/` clutter mixes durable reference docs with one-off session
  writeups, with no archive convention. **[ARCH 4.6]**
- [ ] 46. `tokio-test` dev-dependency is unused. **[ARCH 5.2]**
- [ ] 47. `metrics-exporter-prometheus`'s `http-listener` feature is enabled but never used
  (metrics are served through the app's own warp route). **[ARCH 5.3]**
- [ ] 48. `once_cell::Lazy` used for a single static that `std::sync::LazyLock` now covers on
  this toolchain. **[ARCH 5.4]**
- [ ] 49. `rand 0.8` uses APIs renamed/deprecated in the 0.9 line — flag for the pinned-dependency
  migration plan. **[ARCH 5.5]**
- [ ] 50. `zip 0.6` (handles uploaded backup archives) is the oldest pinned dependency and now has
  three open advisories (RUSTSEC-2026-0367/0368/0369, ignored in `.cargo/audit.toml` with a review
  date of 2027-01-20; Humidor never calls `extract()`, enforced by `clippy.toml`). Exposure is lower
  than first assessed because restore is admin-only (#2), but it is still step 4 of Phase 3 in
  `docs/DEPENDENCY_UPDATES_PLAN.md`, behind `jsonwebtoken`. Decide whether to move it first;
  migrating removes the ignores. Pinned-dependency rule applies: do this only as an explicit
  migration task. **[ARCH 5.6]**
- [ ] 51. Dead unreachable branch in `transfer_cigar` (`existing_cigar` is a hardcoded `None`).
  **[BUG L3]**
  Files: `src/handlers/cigars.rs` (`transfer_cigar`)
- [ ] 52. Username enumeration via login timing (non-existent user skips bcrypt, wrong password
  doesn't). **[BUG L4]**
  Files: `src/handlers/auth.rs` (`login`)
- [ ] 53. `forgot_password` never invalidates a user's prior reset tokens, widening the abuse
  window. **[BUG L5]**
  Files: `src/handlers/auth.rs` (`forgot_password`, `reset_password`)
- [ ] 54. `delete_cigar` acquires two pool connections for one operation. **[BUG L6]**
  Files: `src/handlers/cigars.rs` (`delete_cigar`)
- [ ] 55. `with_current_user` flattens all DB errors (pool exhaustion and query failure) to
  `401 Unauthorized`, so DB blips look like forced logouts instead of `503`/`500`. **[BUG L7]**
  Files: `src/middleware/auth.rs` (`with_current_user`)
- [ ] 56. `validate_length` counts UTF-8 bytes (`str::len`), not characters — multi-byte input
  (emoji/CJK) hits limits earlier than users would expect. **[BUG L8]**
  Files: `src/validation.rs` (`validate_length`)
- [ ] 57. Share expiration for user-to-user shares (public link shares already have this;
  `humidor_shares` doesn't). **[FEAT #9]**
- [x] 58. In-app toast notification system to replace blocking `alert()` calls. **[FEAT #10]**
  *Done: `showToast` in `static/app.js` is used throughout and `app.js` has no `alert()` calls. One
  `alert()` remains in `static/setup.js` (redirect-failure path); convert it if touching that file.*
- [ ] 59. Aging tracker — display "time in humidor" computed from `purchase_date`. **[FEAT #11]**
- [ ] 60. Low-stock indicators & restock nudges using existing `quantity`/`retail_link` fields.
  **[FEAT #12]**
- [ ] 61. PWA push notifications / background sync. Originally gated on #15 proving demand; #15
  has shipped but there is no usage signal, so this stays parked until someone asks for it.
  Explicitly not offline-write sync — that needs a rearchitecture. **[FEAT #13]**

---

## Deliberately not included (per source docs)

- User groups / bulk sharing, activity audit log — real value only at multi-tenant scale this
  self-hosted app doesn't target.
- Offline-first editing — conflict resolution would be a rearchitecture.
- IoT hygrometer integrations — #34's manual logging covers most of the value.
- Organizer per-user scoping — documented as an intentional, settled design decision.
