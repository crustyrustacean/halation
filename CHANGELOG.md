# Changelog

All notable changes to the Halation project will be documented in this file.

## [0.16.0] - 2026-12-18

### Changed — HEIC support removed; uploads are JPEG/PNG/WebP only

The `heic` crate (and every HEIC decoder) carries licensing encumbrance —
the pure-Rust `heic` crate is dual-licensed AGPL-3.0-only OR commercial,
and the format's underlying HEVC codec is patent-encumbered regardless of
implementation. To keep Halation fully permissively licensed, the server
no longer decodes HEIC:

- Removed the `heic` dependency; `decode_image` now rejects ISOBMFF
  (`ftyp`) containers with the standard unsupported-image error.
- Upload form accepts JPEG, PNG, and WebP. iPhones still upload straight
  from the Photos app: Safari transcodes HEIC to JPEG on-device as long
  as the file input does not advertise `image/heic`.
- HEIC conversion now happens off-server (e.g. ImageMagick on a desktop).
- Legacy originals stored before this change keep their stored keys and
  render fine; only new uploads are affected.
- Dropped the vestigial `libheif-dev`/`libheif1` apt layers from the
  Docker build and CI (nothing linked against libheif).
- Trimmed `image` to `jpeg`/`png`/`webp` features, dropping the unused
  rav1e/AVIF encoder chain (its `libfuzzer-sys` dep is NCSA-licensed).
- Added `deny.toml` with a permissive-only license allow-list and a
  `cargo-deny` CI job so licensing is enforced going forward.
- Updated `serde_json` to 1.0.157 (RUSTSEC-2026-0649/-0650/-0659) and
  `pin-project-lite` past its yanked 0.2.18.

## [0.15.1] - 2026-11-25

### Changed — `flux-limiter` 0.9 & dependency updates

- Upgraded `flux-limiter` from `0.8.3` to `0.9.0` and switched `RateLimiter` to
  `MonotonicClock::new()`, making login/registration rate limiting immune to
  backwards wall-clock steps (NTP adjustments or Fly Machine suspend/resume)
  and picking up lock-free atomic updates on the hot path.
- Updated 21 lockfile dependencies via `cargo update`.

### Added — CI pipeline gating Fly.io deploys

- Added reusable `.github/workflows/ci.yml` running `cargo fmt --all -- --check`,
  `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`,
  and `rustsec/audit-check@v2`.
- Gated `.github/workflows/deploy.yml` on `ci` passing before deploying to Fly.io.

## [0.15.0] - 2026-11-23

### Changed — Fly.io deployment target

Retired the DigitalOcean droplet + Caddy + Docker Compose setup (`Caddyfile`
and `docker-compose.yml` removed) in favor of **Fly.io**:

- Added `fly.toml` with a persistent `/data` volume mount (`halation_data`),
  HTTPS enforcement, `/health_check`, and `1gb` VM sizing for HEIC/JPEG
  decoding.
- Updated `Dockerfile` to use `lukemathwalker/cargo-chef:latest-rust-1-bookworm`,
  pre-create `/data` owned by `appuser`, and default `APP_ENVIRONMENT=production`.
- Updated `client_ip()` in auth handlers to prefer `Fly-Client-IP` (falling
  back to the last `X-Forwarded-For` entry), and fixed `login_ip` session
  metadata to record the resolved IP.
- Added a production startup guard (`assert_production_ready`) that refuses to
  boot with the checked-in dev signing key or a short key (< 64 bytes).
- Rewrote `docs/DEPLOYMENT.md` and `cargo xtask deploy` for Fly.io.

### Changed — `confik` + TOML configuration

Replaced `config` (YAML) and `serde-aux` with `confik` (TOML + `secrecy`):

- Migrated `configuration/{base,local,production}.yaml` to `.toml`.
- `base.toml` and `production.toml` are loaded without `.allow_secrets()`, so
  `confik` rejects secrets placed in checked-in production config files;
  `local.toml` opts in for out-of-the-box local dev and tests.
- Added configurable `application.static_dir` and `database.max_connections`.

### Changed — Postgres swapped for embedded SQLite

Leveraged the `DatabaseBackend` trait to replace Postgres with embedded SQLite
(WAL mode, `foreign_keys = ON`, `busy_timeout = 5s`):

- Replaced `src/database/postgres.rs` with `src/database/sqlite.rs`
  (`SqliteDatabase`) and `PostgresSessionStore` with `SqliteSessionStore`.
- Replaced Postgres migrations with a clean SQLite initial schema in
  `migrations/20261123000000_initial.{up,down}.sql`.
- Local dev (`cargo run`) and the full integration test suite (`cargo test`)
  now run with zero Docker dependencies.

### Changed — explicit `AppDeps` dependency injection & request IDs

Aligned the server structure with the `AppDeps` pattern:

- `src/bin/main.rs` constructs concrete dependencies (`SqliteDatabase`,
  `TeraRenderer`, `StorageBackend`, `SqliteSessionStore`, `RateLimiter`,
  `Geocoder`) and passes `AppDeps` to `Application::build`.
- Route handlers now extract `web::Data<dyn DatabaseBackend>`,
  `web::Data<dyn TemplateRenderer>`, and `web::Data<dyn StorageBackend>`
  directly instead of `web::Data<Box<dyn ...>>`.
- Added `x-request-id` UUID middleware in `src/telemetry.rs`, returned 404 for
  missing `/static` files, and removed the unused `actix-cors` dependency.

## [0.14.2] - 2026-10-02

### Fixed — rate limiting keyed on the proxy's address

`peer_ip()` read the socket peer address. Behind Caddy that is always Caddy,
so the login limiter's key was one address shared by **every visitor in the
world**. It was therefore a global throttle: unlimited attempts from any
single source were permitted, and one noisy client could lock everyone else
out of logging in. Same for registration.

`client_ip()` now consults `X-Forwarded-For` when
`application.trusted_proxy` is set, and `production.yaml` sets it. The
**last** entry is used, deliberately: a proxy appends the address it
observed, so the tail is what the trusted hop actually saw. Taking the
first entry — which is what Actix's `realip_remote_addr` does, and what
`tracing-actix-web` logs as `http.client_ip` — takes the leftmost value,
which is the one a client can set to anything. Unparseable values fall back
to the socket address rather than a shared literal.

### Fixed — an Actix `app_data` type collision

Registering the new flag as a bare `web::Data<bool>` overwrote the existing
`registration_open` one: Actix keys `app_data` by type, so two
indistinguishable `Data<bool>` values collide and handlers asking for
`Data<bool>` silently receive the wrong one. Every `/register` request
started reading `trusted_proxy` (false) and 303-ed to `/register/closed`
with registration fully open.

Resolved with a `TrustedProxy` newtype, which has its own `TypeId`.
`registration_flag_and_trusted_proxy_flag_do_not_collide` pins the pairing
from both directions.

## [0.14.1] - 2026-09-30

### Restored — the EXIF row on the photo page

The camera metadata (make, model, lens, aperture, shutter, ISO, date taken)
was removed from `/p/{id}` in 0.14.0, when the photo page was simplified to
"just the photograph". That was the wrong call: the data is the interesting
part of a photography site, and it had been on this page since 0.3.0.

No data was lost at any point — `media.exif` is still captured at upload and
still stored; it only stopped being rendered. Your photos kept their EXIF
throughout, which is why this was a one-template fix rather than a rebuild.

The row now sits below the caption instead of inside the media block, so it
reads as a footnote to the photograph. The CSS is unchanged from 0.13.0.
GPS is still deliberately not rendered; the location chip covers the "where"
without publishing coordinates to anyone who can view the photo.

The test that pinned the removal is rewritten rather than deleted. It had
asserted `!body.contains("TestModel")` — a test that asserts *absence* is
what made the removal look deliberate and would have kept blessing it
forever.

## [0.14.0] - 2026-09-30

### Removed — manual rotate

Manual rotation is gone. Rotation on upload was the real requirement, and it
is handled by the pipeline: EXIF orientation is applied at decode time, so a
photo already has the right orientation the moment it is stored. The button
on top of that was a second mechanism for the same outcome, and it was never
actually usable — it only worked on a freshly restarted server.

Removed: the `/fragments/media/{id}/rotate` route, the `MediaRotation` struct,
three `DatabaseBackend` methods (`media_for_rotation`, `apply_rotation`,
`load_media_block_for_media`) and their Postgres implementations, the
`rotate_cw` helper, the `can_rotate` context key, the template row, and the
CSS.

**If a photo is upside down, it is an upload-pipeline bug, not a missing
button.** The derivative set is regenerable from the original, so the fix
path is a re-upload rather than a repair.

### Changed — the photo page shows the photograph at full size

`/p/{id}` showed the `medium` derivative (640px). It now shows the `large`
derivative (1080px) — the feed already gives a glance at `medium`, and the
page you click through to is the page you arrived at to look at the
photograph. `large` is already generated and stored for every upload, so
this needed no pipeline work.

The EXIF metadata row was also removed here, on the reasoning that the page
should be "just the photograph". That was wrong, and 0.14.1 puts it back.
A multi-photo post renders as a grid of `large` images, since linking each
photo back to the permalink you are already on would be circular.

The `DatabaseBackend` trait is three methods shorter as a result.

### Changed — template edits now take effect without a restart

`TeraRenderer` loaded every template once at boot, so editing a template
appeared to do nothing until you restarted the server. That cost real time
today: a fixed `data-on:click` was still being served as `data-on-click`
by a running instance, and it read as "the fix didn't work".

Outside production the renderer now snapshots template mtimes before each
render and re-reads anything that moved, including additions and deletions.
In production it is off — a stat per template per render buys nothing when
nothing should be editing a deployed template.

The engine moved behind an `RwLock` because `Tera::full_reload` needs
`&mut self` while `render` is `&self` and shared across requests. A failed
reload keeps the last good template set and warns, rather than turning
every request into a 500 mid-edit.

### Fixed — every interactive control in the app was inert

The "Load more photos" button, the follow/unfollow button, and the rotate
control did nothing in a browser, and had since the initial scaffold. No
server-side test could catch it: the fragments were correct all along.

Two independent faults, both silent — no console error in either case:

- `static/datastar.js` is an ES module (it ends in `export {...}`), but
  `base.html` loaded it as a classic script. The browser threw
  `SyntaxError: Unexpected token 'export'` and discarded the entire file.
  Now `type="module"`.
- The attribute syntax was wrong for the bundled Datastar v1. It splits a
  plugin from its key on a **colon** — `data-on:click`, not
  `data-on-click`. With a hyphen it looks for a plugin named `on-click`,
  finds none, and drops the attribute without a word. All three templates
  corrected (`load_more_button`, `follow_button`, `post_media_block`).

The load-more fragment also re-rendered its own `#load-more-zone`
container, nesting a duplicate `id` into the previous one on every page
after the first. It now patches the button alone
(`partials/load_more_button.html`); the zone wrapper stays in
`load_more.html`.

### Added — `cargo xtask e2e`

Drives a real Chromium over the DevTools Protocol, clicks the real
load-more button, and exits non-zero if the post count does not move.
Starts the app itself (memory storage, so it cannot touch real object
storage) or takes `--url`; `--db` selects a database, `--keep` leaves the
app running. Dependency-free, like the rest of `xtask`.

This exists because the bug above was invisible to every other test: the
SSE fragments were well formed, the routes were correct, and only a real
click in a real browser showed otherwise. `HALATION_E2E_DEBUG=1` prints
the browser's console, exceptions, and `/fragments/` requests.

Also fixed while building it: `json_field` truncated nested JSON at the
first `}`; the WebSocket reader took the mask bit from the wrong header
byte; Chrome 154 omits the port from `webSocketDebuggerUrl`; and
`Runtime.evaluate` needs `awaitPromise` for async probes.

## [0.13.0] - 2026-09-24

### Added — registration close (shareable portfolio mode)

Registration can be shut while the platform is under active development —
existing members log in unaffected, anonymous visitors can browse.

- `application.registration_open` config flag (default `true`; env
  `APP_APPLICATION__REGISTRATION_OPEN`), `production.yaml` ships `false`
- `GET/POST /register` → 303 `/register/closed` when shut — the POST
  refuses before rate-limit budget or any database work, so curl can't
  create accounts either
- New `/register/closed` page; the nav Register link and the login page's
  sign-up nudge hide while closed (site-wide flags now ride the template
  renderer via `TeraRenderer::with_site` — handlers stay out of it)
- New test module `registration_closed` (open renders, closed redirects +
  hides links, refused POST creates no account); `spawn_app_with` tweaks
  config per test

### Changed — per-user storage partitioning

Media objects are now owner-scoped in object storage. Keys move from the
global `{media_id}/…` namespace to `{owner_id}/{media_id}/…`, making each
user's media a prefix operation (bulk list/delete, audits) and keeping a
literal per-user-bucket backend open as a future option.

- `media_key(owner, media, name)` is the single key construction point
  (`services/media.rs`); `is_legacy_key` detects pre-partitioning keys
- `process_and_store` / `store_derivatives` take the owner and write
  owner-scoped keys — the upload route passes the uploading user, rotate
  passes the media's owner
- **`backfill_media_keys` bin** migrates existing objects: copy-then-update
  (rows repointed in one transaction only after every object is copied),
  legacy objects left in place, idempotent, `--dry-run` supported. Ships in
  the deploy image; on the droplet:
  `docker compose exec app /app/backfill_media_keys --dry-run`
- Dockerfile builds and ships both binaries
- Serving is unchanged: `/media/{media_id}/{variant}` resolves keys through
  the database, so URLs and browser caches are unaffected

83 tests green (37 lib + 40 API + 3 backfill + 3 registration), zero
warnings on `--all-targets`.

## [0.12.0] - 2026-09-23

### Changed — relational storage behind a `DatabaseBackend` trait

Routes talked to `PgPool` directly, with SQL scattered across `posts.rs`,
`follows.rs`, `users.rs`, and inline handler queries. 

- **`database.rs`** — `DatabaseError` (`NotFound`/`Operation`,
  `ResponseError`, mirroring `StorageError`) and the async
  `DatabaseBackend` trait: every relational operation the app performs,
  named in domain terms.
- **`database/postgres.rs`** — `PostgresDatabase { pool }`; every SQL
  statement now lives in this one file.
- **Routes** inject `web::Data<Box<dyn DatabaseBackend>>`; the raw pool
  is no longer app data. The actix session store keeps its pool —
  sessions are infrastructure, not domain storage.
- **Store modules keep the types**: `posts.rs` (cards, views, hashtag
  parsing, `MediaRotation`), `follows.rs` (`AccountSummary`),
  `users.rs` (`User`/`NewUser`/`UserStoreError`). Their free SQL
  functions moved into the trait implementation.
- **Upload pipeline restructured**: every file is decoded and stored
  first, then `create_post_with_media` persists post + hashtags + media
  rows + derivative rows + links + location in one store-side
  transaction — no DB connection is held across image decode or object
  storage I/O anymore.
- **Rotation** persists regenerated derivatives' storage keys alongside
  dimensions and sizes, keeping the database the single source of truth
  for where bytes live (also the hook for the planned per-user storage
  partitioning).
- Removed the superseded `insert_media`/`MediaRow` path from
  `services/media.rs`; tidied five pre-existing warnings in test
  targets (`cargo clippy` without `--all-targets` skips tests).

74 tests green (34 lib + 40 API).

## [0.11.0] - 2026-09-22

### Phase 4 — the social graph

- **Migration**: `follows` (composite PK = idempotent follows, cascade
  delete, both lookup indexes)
- **Follow store** (`follows.rs`): follow/unfollow (idempotent),
  is_following, follower/following counts, follower/following account
  lists (with server-computed avatar initials), user lookup by username
- **Follow/unfollow fragments**: `POST/DELETE
  /fragments/users/{username}/follow` inside the CSRF-guarded scope —
  returns the follow-button partial (Datastar swaps it in place);
  401 anon, 403 without `Datastar-Request`, 404 unknown account,
  400 self-follow; idempotent duplicates
- **Profile page**: follower/following counts (linked to list pages) and
  the follow button (owner and anonymous visitors see none)
- **Follower/following list pages** at
  `/u/{username}/followers` and `/following` — unknown accounts 404
- 74 tests green (34 lib + 40 API), zero warnings. New social suite
  covers auth, CSRF, ownership, idempotency, graph persistence,
  list pages, and the round trip

## [0.10.0] - 2026-09-21

### Added — deployment stack (droplet-ready)

- `docker-compose.yml` is now the deployment unit: app + postgres +
  **Caddy** (automatic HTTPS for `$DOMAIN`). Postgres is reachable only
  inside the compose network; the app publishes to loopback; Caddy owns
  ports 80/443 on the host.
- `Caddyfile`: `{$DOMAIN}` → reverse_proxy app:8000; certificates are
  obtained and renewed automatically once DNS points at the server.
- Required compose variables fail fast with instructions when missing
  (DOMAIN, POSTGRES_PASSWORD, HALATION_SESSION_SIGNING_KEY) — set them
  in `.env` next to the R2 values, and `docker compose up -d`.
- `.env.example` gains the compose section; README deployment section
  reworked. Full runbook lives in the planning doc.

Bump to 0.10.0.

## [0.9.0] - 2026-09-21

### Fixed — R2 configuration never reached OpenDAL

`APP_STORAGE__R2__BUCKET` (and friends) never actually mapped into the
config: the `__` separator produces the nested path `storage.r2.bucket`,
while `StorageSettings` declared flat `r2_bucket` fields — so the bucket
name stayed empty and OpenDAL failed at boot with "The bucket is
misconfigured" (ConfigInvalid). Reproduced, then fixed.

- `StorageSettings` now nests R2 credentials under `r2: R2Settings`,
  matching the `__`-separator env convention exactly:
  `APP_STORAGE__R2__BUCKET / __ENDPOINT / __ACCESS_KEY / __SECRET_KEY`
  (so `.env` files written per the v0.8.1 docs work unchanged)
- `configuration/base.yaml` storage section restructured to the nested
  shape; `fs_root` moved into the R2 group (bucket path prefix)
- serde mapping locked by unit tests: nested env shape → StorageSettings,
  plus defaults when the r2 section is absent entirely
- Deep health honestly reports storage unavailability against fake
  credentials (verified); manual rotate + upload flows unchanged

Bump to 0.9.0 — the storage config surface changed shape.

## [0.8.1] - 2026-09-21

### Fixed — environment loading + secret hygiene

- **`.env` is now loaded**: dotenvy runs first in `main`, so local runs
  pick up `.env` (dev convenience; production containers configure via
  real env vars instead).
- **`.env` untracked from git** (it had been committed with dev-only
  credentials) and added to `.gitignore`; `.env.example` added as the
  full variable map, including the commented Cloudflare R2 block.

## [0.8.0] - 2026-09-21

### Added — production container (DigitalOcean-ready)

- **Multi-stage `Dockerfile`** (cargo-chef pattern, ported from
  metallian-photos): dependency-cached release builds, `libheif-dev` in
  the builder, slim runtime with `libheif1` + ca-certificates + curl,
  non-root `appuser`, `HEALTHCHECK` on `/health_check`
- **`docker-compose.yml`**: local production-like stack (app + postgres:17
  with persistent volume); the app self-creates + self-migrates its
  database on boot
- **`.dockerignore`**: lean build context (no target/, .git, tests, .env)
- Verified: image builds, runs as `appuser`, healthcheck healthy,
  register-through-container persists to Postgres
- Deployment targets: DO App Platform (builds from the Dockerfile) or a
  droplet with docker compose; managed Postgres note: create the
  `halation` database in the control panel (or grant CREATEDB — the app
  self-creates when the user has rights); `APP_DATABASE__REQUIRE_SSL`
  defaults true in production and DO managed Postgres supports it

## [0.7.1] - 2026-09-21

### Fixed — card layout breathing room

- **Permalink page**: the location chip, caption, and tags rendered bare
  inside the card with no padding at all (the `.post-body` wrapper only
  existed on feed cards) — they now share the same padded body block.
- **Feed cards**: bumped the post body's bottom padding (4px → 16px) so
  captions and tags no longer hug the footer divider.
- **EXIF meta rows** now carry horizontal padding on permalinks instead
  of running edge-to-edge.
- **Location chip** now overlays the photo (top-left, translucent navy,
  gold dot) exactly like the mockup, instead of floating orphaned in the
  card flow. Rotate response keeps the buttons alive across replacements
  (context carried `can_rotate` through).

Cosmetic only — all 65 tests pass unchanged.

## [0.7.0] - 2026-09-20

### Added — beauty pass: the design contract lands

- **Full design system** in `screen.css`, ported from the mockup:
  Tumblr-dashboard navy (#001935), white cards with 8px radius and soft
  shadows, gold (#ffb02e) accents, blue links, 604px column
- **Topbar chrome**: sticky translucent navy with blur, gold-accented
  brand, nav (Feed / Recent / Upload / Log out)
- **Post cards** styled like the mockup: white card, 2-up photo sets,
  caption body, tag links, owner + date footer
- **Profile page**: identity card (gradient avatar with initial, display
  name, handle, bio, post count, joined date) over a 3-column thumb grid
- **Forms**: card-wrapped stacked forms (login, register, upload) with
  gold-focus inputs and gold submit buttons; error pills; success notices
- **Location chips** styled (gold dot + navy-tint pill); **load-more**
  pill on navy; styled 404/error cards; footer
- Zero behavior changes — all 65 tests green untouched; the restyle is
  verified by the same page-render tests added in v0.3.1

## [0.6.0] - 2026-09-20

### Phase 3.5 — orientation fix, reverse geocoding, manual rotate

- **EXIF orientation is now applied by the pipeline.** Portrait phone
  photos carry a rotation in their EXIF Orientation tag; the image crate
  does not apply it on decode, and our derivatives are EXIF-stripped —
  so sideways photos were baked in forever. The pipeline now reads the
  tag (kamadak) and bakes the rotation into every derivative.
- **Reverse geocoding**: uploads with GPS EXIF get a location chip
  ("Discovery Park"-style) via Nominatim (OpenStreetMap), best-effort
  with a 3s timeout — offline or disabled simply means no chip.
  Privacy note: this sends coordinates to OSM at upload time; disable
  with `geocode.enabled: false` in config.
- **Manual rotate**: owners get a per-photo rotate button on permalinks
  (owner-only, 403 otherwise; 401 unauthenticated). Rotation re-derives
  all variants from the stored original (EXIF orientation + cumulative
  manual rotation), bumps the media version as a cache buster, and
  patches the page in place via Datastar. Originals are never modified.
- 65 tests green (32 lib incl. hand-built EXIF orientation fixture and
  Nominatim parser; 33 API incl. rotate ownership/version/dimensions,
  unauthenticated 401, location chip rendering).

## [0.5.0] - 2026-09-20

### Phase 3 — the app becomes browsable

- **Migrations**: `hashtags` + `post_hashtags` (CITEXT tags, cascade delete)
- **Hashtag parsing**: `#tag` tokens extracted from captions on post
  creation (lowercase, deduped, checked-constrained at the DB), rendered
  as links on cards and permalinks
- **Feed pages**: `/` (global timeline until follows land in Phase 5) and
  `/recent` — post cards (photo / photo-set / caption / tags / owner /
  date) with **keyset cursor pagination**, never OFFSET
- **Load-more fragment**: `GET /fragments/feed?before={post_id}` — first
  customer of the CSRF-guarded `/fragments` scope; returns a Datastar SSE
  stream of two patches: cards inserted before the button, button
  replaced with the next cursor (or removed when exhausted)
- **Profile pages**: `/u/{username}` — identity card (avatar initial,
  display name, bio, post count, joined date) over a 3-column thumbnail
  grid; backed by the read-only `ProfileView` (no email, no hash);
  unknown accounts get a styled 404
- **Hashtag pages**: `/hashtags/{tag}`
- **EXIF meta row** on permalinks: camera, lens, date, ƒ/, exposure, ISO,
  focal length, GPS decimal degrees — rendered from `media.exif`
- 58 tests green (28 lib incl. hashtag parser + pipeline contracts;
  30 API incl. feed chronology, fragment pagination + exhaustion, hashtag
  flow, profile grid isolation, EXIF meta row via committed fixture)

## [0.4.0] - 2026-09-20

### Added — self-bootstrapping database

- **`cargo run` on a fresh machine now just works**: on boot the app
  creates its database if missing (SQLSTATE 3D000 → CREATE DATABASE via
  the maintenance connection), applies all migrations (sqlx-tracked,
  idempotent), and fails fast with an actionable message when Postgres
  itself is unreachable — no more silent lazy-pool 500s.
- **`scripts/init_dev_db.sh` hardened**: creates or starts the dev
  container, waits for readiness, and — deliberately — no longer applies
  migrations itself. Applying them twice (script + app) broke boot with
  "relation users already exists"; migrations belong to the app now.
- New integration test: building against a nonexistent database
  bootstraps it fully (create + migrate + serve).
- README documents the two-command flow.

## [0.3.1] - 2026-09-20

### Fixed

- **Template rendering on bare GETs**: Tera 2 errors when rendering an
  undefined variable, and `GET /register`, `GET /login` and `GET /upload`
  never rendered in tests (every auth test asserted redirects or error
  paths) — so `{{ username }}`, `{{ email }}` and the unpassed `errors`
  list 500'd every fresh page visit. Templates now carry `default` filters
  and handlers pass complete contexts.
- **Dev database missing**: the `halation` database didn't exist in the
  docker container (tests create throwaway DBs; nothing created the dev
  one). `scripts/init_dev_db.sh` now creates + migrates it (idempotent,
  psql-only — no sqlx-cli), with `--clean` to sweep throwaway test
  databases. README documents the flow; `.env` aligned to `halation`.
- 48 tests green (5 new page-render tests covering every route and state:
  fresh login/register pages, registered notice, upload page logged in,
  permalink without caption). Verified end-to-end via curl: register →
  login → upload → permalink → derivative serving.

## [0.3.0] - 2026-09-20

### Phase 2 — Media pipeline + MVP composer (login → upload → see your photo)

- **Migrations**: `media` (owner, kind, storage_key, mime, dimensions,
  size, sha256, `exif` JSONB) + `media_derivatives` (thumb/medium/large) +
  `posts` + `post_media` (photo sets, positions preserved)
- **Media pipeline** (`services::media`): sniff (JPEG/PNG/WebP native, HEIC
  via `heic` crate conversion), decode, EXIF extraction (Make/Model/Lens,
  DateTimeOriginal, ƒ/, exposure, ISO, focal length, GPS → decimal) into
  `media.exif` JSONB, sha256, derivatives at JPEG q85 — thumb 300×300 cover
  crop, medium 640 / large 1080 long-edge caps with no upscaling; every
  derivative is EXIF-free by construction (privacy by pipeline)
- **Storage keys**: `StorageBackend` evolved from Uuid keys to path keys
  (`{media_id}/original.{ext}`, `{media_id}/{variant}.jpg`); contract tests
  follow
- **Composer** (`GET/POST /upload`, auth-gated): multipart, up to 4 images
  + caption, 50 MB request cap, per-transaction media + post persistence
- **Permalink** (`GET /p/{post_id}`): photo set (2-up grid, mockup-style)
  + caption + owner + date
- **Serving** (`GET /media/{id}/{variant}`): public thumb/medium/large with
  immutable cache headers; `original` is never publicly served (it carries
  EXIF/GPS) — 404 by design
- 43 tests green (25 lib incl. HEIC fixture + hand-built EXIF segment +
  derivative contracts; 18 API incl. upload round-trip, auth gates, 422
  rejection, original-never-served, photo sets)

## [0.2.0] - 2026-09-20

### Phase 1 — Authentication

- **Registration** (`GET/POST /register`): open registration, classic form POST →
  redirect (no-JS friendly); username `[a-z0-9_]{3,30}` (CHECK-constrained),
  unique email, argon2id password hashing; duplicate handle/email → 409,
  validation failures → 422 with inline errors
- **Login/Logout** (`GET/POST /login`, `POST /logout`): username-or-email
  identifier; constant-time argon2id verification with a single generic
  failure message; logout purges the server-side session record
- **Server-side sessions**: custom Postgres `SessionStore` impl for
  `actix-session` (save/load/update/update_ttl/delete over the `sessions`
  table); actix state stored as JSONB alongside Halation metadata (user_id,
  user_agent, ip, sliding 7-day TTL); expired rows swept on load
- **Middleware**: `IdentityMiddleware` + `SessionMiddleware` wired in
  `startup.rs`, `/health_check` untouched by session work
- **CSRF**: `require_datastar_request_header` guard middleware for the future
  `/fragments` scope — mutations without the header get 403
- **Rate limiting**: flux-limiter (GCRA) on login (per IP + identifier) and
  registration (per IP); denials carry `Retry-After`
- **Migrations**: `users` (CITEXT handles, partial unique indexes so deleted
  accounts recycle their names) and `sessions` (nullable user_id for
  anonymous sessions)
- 30 tests green: 13 lib (password, guard, rate limiter, mailer, storage
  contract, template) + 13 API integration (full register → login →
  authenticated page → logout → revocation lifecycle, rate limiting, session
  store round-trip incl. expiry sweep) + 4 carried from Phase 0

## [0.1.0] - 2026-09-20

### Phase 0 — Scaffold

- **Seeded from `actix-web-sqlx-starter` v0.2.1**
  - bin/lib split, configuration layering, telemetry, test harness
  - Postgres via sqlx (per-test throwaway databases)
- **Ported from `metallian-photos`**
  - `StorageBackend` trait: in-memory fake with contract tests, OpenDAL S3/R2 impl
  - `TemplateRenderer` trait + Tera implementation
  - vendored Datastar bundle (`static/datastar.js`) — server-rendered hypermedia footing
- **New**
  - `Mailer` trait with `NoopMailer` stub (Mailtrap integration lands later)
  - `/health_check` (liveness, dependency-free) and `/api/v1/health` (deep: database + storage)
  - placeholder home page and error page
