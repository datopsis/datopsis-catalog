# datopsis-catalog MVP plan (phase P0)

Status: **draft for owner review, 2026-12-26. Plan only.** Nothing here
authorizes code, dependencies, images or cloud workers. The owner answers the
[open decisions](#13-open-decisions-for-the-owner) one at a time.

Inputs read (all at their 2026-12-26 heads):

- Platform architecture draft (`plans/PLATFORM-ARCHITECTURE.md`, accepted
  principle and component map 2026-12-26; public copy in
  [datopsis-platform PR #1](https://github.com/datopsis/datopsis-platform/pull/1)).
- lakehouse-integration `b410ef3`: `README.md` (T1-T13), `docs/ARCHITECTURE.md`,
  `docs/AUTHZ-PLATFORM-PLAN.md` (C1-C8), `docs/PHASE-D-PLAN.md`,
  `docs/evals/phase-d-d1.md`, `phase-d-d3.md`, `phase-d-d09.md`,
  `docs/PQ-PLAN.md`, `docs/DECISIONS.md`.
- datopsis-authz `room/land-mvp` `27fa503`: `docs/CATALOG-GATEWAY.md` (D2 design,
  route inventory, issuance ledger, restrict-first, clock evidence).
- seaweedfs-ubi main: `docs/STS.md` (4.57 STS profile, limits, revocation).
- datopsis-engine main: `docs/PLAN.md` (iceberg-rust 0.11 consumer).

## 1. Goal and non-goals

datopsis-catalog is our Apache Iceberg REST catalog, in Rust. It replaces
Lakekeeper and the datopsis-authz `catalog-gateway` role in front of it. One
program does what today takes two (Lakekeeper + gateway):

1. Serves the Iceberg REST catalog API to Trino, PyIceberg, Sail and
   datopsis-engine.
2. Commits table metadata **atomically** in PostgreSQL, never losing an
   acknowledged commit.
3. Asks datopsis-authz on **every call** through the shared `authz-client`
   crate (Decision API v1). Fails closed.
4. Issues **per-user, per-table, ~15-minute STS keys** from SeaweedFS with a
   session policy naming exactly one table root. **Never remote signing.**
5. Writes an append-only **audit** record (shared audit schema) for every
   change and every key, and emits **OpenLineage** events.

Non-goals for the MVP: views, server-side scan planning, Azure/GCS storage,
multi-tenant hosting (E6: one tenant per deployment), a web UI, Lakekeeper's
management API, and any upstream server code compiled into ours.

**Removal trigger (owner decision 2026-12-26, datopsis-authz PR #25):**
`lakekeeper-authz` is a test artifact, not a product. It is deleted once
datopsis-catalog passes **every** suite it passes today on both native arches:
C1-C8, the T-series including T10 and T13, and the Phase D credential tests
D1, D2, D3 and D09. Future Lakekeeper support is via standard Iceberg REST only.

## 2. Iceberg REST scope

### 2.1 What engines use today

Today every client reaches Lakekeeper (0.15.3 in lakekeeper-ubi `342233b`) on
`/catalog/v1` through the gateway. Observed from the tests and the gateway's
pinned-source route inventory:

| Client (pinned) | What it calls | Notes |
| --- | --- | --- |
| Trino 484 (Iceberg Java 1.12.0) | config, namespace list/get/create, table list/load (`snapshots=all` or `refs`), create, commit, drop, rename, view-before-table probe, `credentials` | Needs a clean 404 for views. Vended reads pass in D3; vended writes are a known blocker |
| PyIceberg 0.12.0 | config, namespaces, table create/load/commit/drop, `credentials`, metrics | Explicit `vended-credentials` in D-profiles |
| Sail 0.7.3 | config, load/create (proposes `s3://warehouse/from_sail`), commit | Sends vended header but does not use keys: **BLOCKED** until a released Sail with upstream #3210 |
| datopsis-engine (iceberg-rust 0.11) | config, load, `credentials`, later commit | Planned; not yet qualified |
| Test harness | Lakekeeper management API (bootstrap, warehouse, whoami, roles) | Replaced by our provisioning; see 2.3 |

### 2.2 MVP endpoints

Paths relative to `/v1`, `N=/{prefix}/namespaces/{namespace}`, `T=N/tables/{table}`.
The Iceberg REST spec version we implement is pinned in the platform
"Iceberg REST profile" contract (section 8).

| Endpoint | MVP | Notes |
| --- | --- | --- |
| GET `/config?warehouse=` | yes | Returns prefix and safe defaults only. Never credentials, signer or alternate URIs |
| GET/POST `/{prefix}/namespaces`, GET/HEAD/DELETE `N`, POST `N/properties` | yes | Listing filtered by authz batch check |
| GET/POST `N/tables` | yes | Create assigns the location; callers cannot choose a location |
| GET/HEAD/DELETE `T`, POST `T` (commit) | yes | `purgeRequested` needs a separate permission; governed tables: see decision 12 |
| GET `T/credentials` | yes | The only refresh path. Fresh decision every time |
| POST `/{prefix}/tables/rename` | yes | Same warehouse only. Identity is the table UUID, so grants follow the table |
| POST `/{prefix}/transactions/commit` | yes | Atomic multi-table commit |
| POST `T/metrics` | yes | Accepted (204), forwarded to telemetry, never stored as audit |
| POST `N/register` | admin only | Used by migration. Refused for direct clients (gateway D2 rule kept) |
| Views (`N/views...`) | **no** | Clean 404 on load so Trino's probe works; create refused |
| `/{prefix}/s3/sign`, any remote signing | **never** | Unsafe on SeaweedFS (STS.md). Not routed at all |
| Scan planning (`T/plan`, tasks) | no | Later, if the engine needs it |
| OAuth `/v1/oauth/tokens` | no | Deprecated in the spec; tokens come from Rauthy |
| Unknown routes and methods | refused | Explicit allowlist, as the gateway does today |

Hardening carried over from the gateway: canonical path decoding (RFC 3986
unreserved only), duplicate header/JSON key refusal, bounded body sizes and
timeouts, `Cache-Control: no-store`, fixed sanitized error bodies, no caller
query strings forwarded anywhere.

### 2.3 Deliberately left out, compared with Lakekeeper

| Lakekeeper feature | Our MVP | Why |
| --- | --- | --- |
| Management API (projects, warehouses, users, roles, bootstrap) | No. Warehouses come from a reviewed static config plus an admin CLI | Smaller attack surface; authz owns users and grants |
| Built-in authorizer (OpenFGA, Cedar adapter) | No. Only `authz-client` | One decision point |
| Remote signing | Never | Isolation unsafe on SeaweedFS |
| Shared STS session cache per table+scope | No. Per-user sessions | Per-user audit and scope |
| Soft delete / undrop, task queue, expiration jobs | No (drop is hard; purge needs explicit permission) | Later if needed |
| Views, generic tables | No | Later |
| Azure, GCS, ADLS | No; S3 only, not compiled in | Avoids the quick-xml/Azure dependency class |
| Event streaming (CloudEvents to NATS/Kafka) | Replaced by OpenLineage outbox | Standard lineage |
| Statistics files, partition statistics | Pass through as metadata updates | Iceberg-rust applies them |

## 3. Architecture inside the catalog

```text
clients --TLS 1.3 hybrid-pq--> datopsis-catalog (one Rust binary)
   |  verify JWT (authz-client) -> Decision API v1 (authz-client) -> handler
   |  handler -> PostgreSQL (metadata, ledger, audit, lineage outbox)
   |  handler -> SeaweedFS S3 (write metadata.json with vendor identity)
   |  handler -> SeaweedFS STS AssumeRole (per-user, per-table session)
   '- lineage worker -> OpenLineage HTTP endpoint (from outbox)
```

- Library basis: Apache Iceberg Rust for the metadata model, `TableUpdate` and
  `TableRequirement` types and metadata building. Same crate version as
  datopsis-engine where possible (decision 6).
- Runtime roles: `serve` and `migrate`, like datopsis-authz. Runtime role never
  runs DDL.
- Stateless replicas. All shared state is in PostgreSQL. HA is a production
  prerequisite (fail-closed, as with Rauthy and the gateway).

## 4. Commits and concurrency on PostgreSQL

### 4.1 Rules

- The **PostgreSQL commit is the only commit point.** A response of success
  means the row change is durable (synchronous commit on).
- Every commit validates all `requirements` server-side against the current
  row, then applies `updates` with Iceberg Rust. Unknown update types refuse.
- Metadata files are written **before** the database commit, under a new
  unique name (`metadata/{version:05}-{uuid}.metadata.json`). No object is ever
  overwritten. A crash leaves at most an unreferenced file, never a broken
  pointer.
- Network calls (S3, STS, authz) never happen while a database lock is held.
  This repeats the gateway's lock-contention lesson.

### 4.2 Optimistic concurrency

1. Read the current row (`version`, `metadata_location`, metadata) without locks.
2. Check requirements. Build new metadata. Write the new metadata file.
3. Short transaction, `READ COMMITTED`:
   `UPDATE iceberg_table SET version=version+1, metadata_location=$new ...
   WHERE table_uuid=$id AND version=$seen`. Zero rows updated means conflict.
4. On conflict, re-read and re-check the **client's requirements** on the new
   base. If they still hold, re-apply (bounded: 3 attempts, jittered). If not,
   return `409 CommitFailedException`; the client retries.
5. Insert the commit log, audit and lineage outbox rows in the same transaction.

**Multi-table transactions** run the same steps for every table, then one
transaction updates all rows in **table-UUID order** (no deadlocks). Any zero
row count rolls back all tables: all or nothing.

**Isolation level:** `READ COMMITTED` with the version compare-and-swap. It is
correct because each `UPDATE` re-checks its row under a row lock, and the
transaction touches only those rows. `SERIALIZABLE` adds retries and gives
nothing extra here (decision 3). `lock_timeout` and `statement_timeout` are
set per transaction.

**Ambiguous outcomes:** if the database connection drops during commit, the
catalog does not know the result. It returns `500/502/504` with
`CommitStateUnknownException` semantics, so clients do not delete their files.
If the pinned spec version has the `Idempotency-Key` header, we honour it
(stored with the commit log for 24 h); otherwise the client reloads.

### 4.3 Schema (first migration)

| Table | Key columns | Notes |
| --- | --- | --- |
| `warehouse` | `uuid`, `name`, `storage_root`, `sts_role_arn`, `profile` | Loaded from reviewed config by `migrate` |
| `namespace` | `uuid`, `warehouse_uuid`, `path text[]`, `properties jsonb` | Unique live path per warehouse |
| `iceberg_table` | `table_uuid` (Iceberg `table-uuid`), `namespace_uuid`, `name`, `root`, `root_version`, `version bigint`, `metadata_location`, `metadata jsonb`, `dropped_at` | Unique live name per namespace; roots disjoint (checked at create and register) |
| `commit_log` | `table_uuid`, `version`, `metadata_location`, `previous`, `principal`, `decision_id`, `request_id`, `at` | Append-only |
| `credential_issuance` | issuance id, table UUID, root version, scope, principal, client, policy revision, decision id, issued/expiry, key fingerprint | Append-only; carries the D2 ledger columns. Never secrets |
| `audit_event` | shared audit schema | Append-only (trigger), runtime role INSERT/SELECT only |
| `lineage_outbox` | event id, payload, state, attempts | Delivered at least once by a worker |

Current metadata is kept in PostgreSQL (`metadata jsonb`) for fast, consistent
loads, and in the object store as the spec requires. Loads read only
PostgreSQL. Names are never identity: grants, ledger and audit use the table
UUID (architecture principle 5).

Migrations are forward-only, numbered SQL files, run by `migrate` under an
owner role. Runtime refuses to start on an unknown schema version or on an
owner/superuser/`BYPASSRLS`/`CREATEROLE` role (same checks as authz #12).

### 4.4 Crash safety

| Crash point | Result |
| --- | --- |
| Before the metadata file write | Nothing changed |
| After the file write, before DB commit | Orphan file; pointer unchanged; client sees error or unknown state |
| During DB commit | PostgreSQL decides atomically; client gets unknown state and reloads |
| After DB commit, before response | Commit durable; client gets unknown state; reload shows it |
| Lineage worker crash | Outbox row stays pending; redelivered (consumers deduplicate by event id) |

Orphan metadata files are listed by a later maintenance command, never
auto-deleted in the MVP.

### 4.5 PostgreSQL TLS and PQ client policy

Per PQ-PLAN and the 2026-12-14 decisions:

- `verify-full` against the internal CA, SCRAM, TLS 1.3 only.
- Named crypto profiles (`hybrid-pq` default preferring `X25519MLKEM768`,
  `classical-compat`, later `cnsa2`). No hardcoded groups; unknown profile or
  unavailable provider refuses startup before readiness.
- Today Lakekeeper's sqlx client to PostgreSQL is a documented **classical
  residual** (H10). Our client must close it: the rustls provider choice
  (aws-lc-rs supports `X25519MLKEM768`; ring does not) is part of decision 6.
- Evidence: actual negotiated group per hop on both arches, captured as in
  `docs/PQ-EVIDENCE.md`, not inferred from configuration.
- The same profiles apply to the catalog listener, the S3/STS hop and the
  authz and Rauthy hops.

## 5. STS key issuance

### 5.1 Flow (per `LoadTable`, create response, and `GET T/credentials`)

1. Verify the caller's JWT and resolve live groups (authz-client).
2. Resolve the table by UUID and current `root_version` from PostgreSQL.
3. Decision API v1: ordinary permission **and** direct-storage eligibility
   (`direct_allowed` vs `enforcing_engine_only`). Any obligation (row filter,
   mask, restrictive tag) means no direct key, except the verified isolated
   Trino connector (mTLS binding, as in the gateway).
4. Build the session policy from the table root (never from caller input).
5. Append an issuance **intent** row to the ledger (own short transaction)
   with the worst-case expiry `now + 900 s + S`. Then call SeaweedFS STS `AssumeRole` with the catalog's non-admin vendor identity,
   `DurationSeconds=900`, the session policy, and a non-secret session name
   (issuance id only; the token is readable).
6. Validate the returned keys: total lifetime <= 900 s, temporary fields
   present, no static alternative.
7. Short transaction: recheck policy revision and `root_version`, complete the
   ledger row with the actual expiry, append the audit row, commit. **No key
   leaves before the commit.** A failed or partial issuance keeps its intent
   row, so the ledger counts every key STS may have issued and the latest
   expiry is never an underestimate.
8. Return keys with `s3.session-token-expires-at-ms` so clients refresh.

### 5.2 Session policy shape

| Scope | Actions | Resource |
| --- | --- | --- |
| read | `s3:GetObject`, `s3:GetObjectVersion`; `s3:ListBucket` with `s3:prefix` = `{root}/*` | `arn:aws:s3:::{bucket}/{root}/*` |
| read-write | read plus `s3:PutObject`, `s3:DeleteObject`, `s3:AbortMultipartUpload`, `s3:ListMultipartUploadParts` | same root only |

- One table per session. No bucket-wide list. Never `s3:*`.
- The role is the ceiling (warehouse prefix); the session policy only narrows.
- If the normalized policy exceeds SeaweedFS's 2048-character limit, **deny**,
  never broaden.
- Policy is compared to the bound form SeaweedFS returns (array form, D2
  lesson) in contract tests.

### 5.3 Per-user, refresh and caching

- A session belongs to exactly one (principal, table, scope). Lakekeeper's
  shared per-table cache is not reproduced.
- MVP issues a fresh session per issuance (no cache). Measure STS call rates at
  concurrency 1/8/32 on both arches before considering a per-user cache
  (decision 4).
- Refresh is `GET T/credentials` at about 600 s (300 s before expiry) with
  jitter. Every refresh is a new decision. Refusal never falls back to any
  static key.

### 5.4 Revocation bounds (unchanged from Phase D decisions)

- New issuance refused within **R <= 5 s** of a grant or group revocation.
- Residual for already-issued keys: **R + L + S <= 910 s** (L = 900 s,
  S <= 5 s clock lag), only with verified clock health. Unknown clock health
  means no issuance (signed clock evidence, as in the gateway).
- No per-session revocation in SeaweedFS. Emergency: STS signing-key rotation
  plus restart (disruptive, qualified operator procedure).
- Restrict-first `pending -> draining -> effective` stays. Authz owns the
  classification; the catalog owns the issuance ledger.
- **Drain input** (agreed with the authz coordinator 2026-12-26, specified in
  the STS key issuance contract): authz **pulls**. When a restriction enters
  `draining`, authz asks the catalog, with its own service identity, for the
  latest unexpired key expiry per affected table UUID and scope (read or
  write). The answer carries table UUID, scope, latest expiry (RFC 3339 UTC),
  the ledger watermark it is valid as of, and the contract version. It is an
  optimization only: new decisions are restrictive at once, and if the catalog
  does not answer or answers badly, authz uses change time + 900 s + allowed
  clock skew. Authz never reports `effective` earlier than proven. No push on
  each issuance, so authz stays out of the issuance hot path.

## 6. Authorization, audit and lineage

### 6.1 authz-client and Decision API v1

Decision API v1 is being drafted by the datopsis-authz coordinator as a
datopsis-platform PR. **We plan against it and do not invent it.** What the
catalog needs from it, to be checked against the draft:

- Batch checks (listing filters one call per page).
- Resource by table UUID and namespace UUID, never by name.
- Actions at least: list, read metadata, create, commit (write), drop, purge,
  rename, issue-read-key, issue-write-key.
- Response: decision, obligations (typed), policy revision, decision id, cache
  lifetime. The authz coordinator confirmed (2026-12-26) that v1 covers batch
  checks, UUID resource ids, issue-read-key/issue-write-key actions and typed
  obligations, and references our drain-input contract instead of copying it. Obligations mean "no direct key".
- Fail closed on timeout, error or unknown version.

Until v1 is merged and pinned, implementation slices that need it stay
BLOCKED. Earlier slices use a deny-all stub behind the same trait (decision 5).

### 6.2 Audit

Every catalog change, every refusal from a verified caller, and every key
issued is appended to `audit_event` in the **shared audit schema** (owned by
datopsis-authz, specified in datopsis-platform), in the same transaction as
the change. No secrets, tokens or raw access key ids. Refusals use fixed codes.

### 6.3 OpenLineage

- Events from the `lineage_outbox`, written in the commit transaction.
- Create, schema change, commit (snapshot added), rename and drop emit dataset
  events with schema and version facets. Key issuance emits a read/write access
  event (exact event type set by the lineage contract).
- Delivery: at least once over HTTPS to a configured endpoint, bounded retry,
  dedup by event id. Lineage outage never blocks commits.

## 7. Qualification plan

Every case starts **BLOCKED**. Missing prerequisites never count as PASS.
Identical assertions on **native amd64 and arm64**, no emulation. Heavy runs in
GitHub Actions only (CI-first).

### 7.1 Removal trigger suites (must pass to delete lakekeeper-authz)

| Suite | Source | What changes for us |
| --- | --- | --- |
| C1-C8 | AUTHZ-PLATFORM-PLAN 5a | Same assertions with datopsis-catalog as the catalog |
| T1-T12 | lakehouse-integration README | Catalog swapped; T4 checks our PostgreSQL rows; T6 adds our startup refusals; T8 kills our catalog |
| T10 (Sail interop) | README | Sail reads/writes through us; static-key path until Sail vending ships |
| T13 (authenticated) | T13.md | Rauthy + authz + our catalog |
| D1 (D01-D03) | Phase D | Our issuance: real-engine use, cross-table denial, read-only denial |
| D2 (D04-D06) | gateway D2 | Every issuance route, forged identity, expiry, refresh, revocation within R, outages fail closed |
| D3 (D07-D08) | Phase D | Trino trusted connector, PyIceberg, two-team isolation, long sessions across expiry. Sail stays BLOCKED as today |
| D09 | Phase D | Token broker still works against our catalog |
| TLS / PQ | Phase A, PQ Step 1 | Listener inventory, negatives, negotiated-group evidence per hop |

Known upstream reds that are not ours stay recorded, not waived: Sail vended
credentials, Trino post-IdP-outage restart, Trino vended writes.

### 7.2 New catalog suites

- **K-concurrency:** N=8/32 concurrent appenders on one table, exact rows and
  linear snapshot history; conflicting schema changes (one wins, one 409);
  multi-table transaction all-or-nothing under conflict; rename during commit;
  drop/recreate with same name keeps grants on the old UUID.
- **K-crash:** kill catalog, PostgreSQL and S3 at each crash point in 4.4 (fault
  injection hooks in test builds only); no acknowledged commit lost, no broken
  pointer, orphans only.
- **K-compat:** Trino 484, PyIceberg 0.12.0, Sail (0.7.3 and the next release),
  datopsis-engine on iceberg-rust 0.11; Iceberg REST spec conformance tests
  (candidate: Apache Iceberg's REST compatibility kit, CI only; decision 6).
- **K-isolation:** no route returns credentials outside 5.1, path-encoding and
  location containment negatives (gateway G1), register refused for clients.
- **K-migration:** section 9 cutover and rollback on a copy of the fixture.
- **K-perf:** load/commit/issuance latency p50/p95/max and STS calls per second
  on both arches; reported, not gated, in the MVP.

### 7.3 Image

Hardened rootless UBI image later, with all gates blocking: Trivy/Grype OS
findings, RustSec on the shipped binary (cargo-auditable), yanked crates never
ship, strict provenance. Minimal dependency set; no Azure/GCS code.

### 7.4 CI placement

Required `lint`/`test`: unit, contract and mocked race tests, `cargo
check`/`clippy`. Nightly and on-demand: the system suites through
lakehouse-integration profiles (owned there, changed by its coordinator).
Estimate per full qualification: 60-120 runner minutes per arch; measure after
the first slice.

## 8. Contracts this repo pins

All start or change as datopsis-platform PRs (contract rule). Pins go into
`docs/CONTRACTS.md` here once they exist.

| Contract | Owner repo | Status |
| --- | --- | --- |
| Decision API v1 + `authz-client` | datopsis-authz | Draft in progress (authz coordinator) |
| Shared audit schema | datopsis-authz | Not yet drafted |
| Iceberg REST profile (spec version, endpoints in 2.2, errors) | datopsis-catalog | To draft after plan approval |
| STS key issuance (policy shape, lifetime, refresh, ledger fields) | datopsis-catalog | To draft after plan approval |
| Lineage events | datopsis-catalog | To draft after plan approval |
| Drain input (latest issued expiry per table and scope, authz pulls) | datopsis-catalog (authz reviews) | Agreed 2026-12-26; drafted in the STS issuance contract PR |

## 9. Migration from Lakekeeper

Table metadata and data files in SeaweedFS do not move. Only the catalog
pointers move.

1. **Prepare:** load warehouse config; verify Lakekeeper table ids equal Iceberg
   `table-uuid` (if not, a mapping table keeps authz grants valid).
2. **Freeze:** make the warehouse read-only (revoke write grants in authz, which
   applies at once), wait for in-flight commits.
3. **Export:** read every namespace, table, `metadata_location` and properties
   through Lakekeeper's standard REST API (no reads of its private schema).
4. **Import:** admin-only register into datopsis-catalog by metadata location,
   keeping the UUID. Verify count, UUIDs, `metadata_location` and current
   snapshot ids match exactly.
5. **Switch:** point clients (the gateway route or DNS) to datopsis-catalog;
   unfreeze writes.
6. **Rollback:** before the first write, switch back (Lakekeeper is unchanged).
   After writes, re-register the newest metadata locations in Lakekeeper (drop
   + register) for changed tables; this path is tested in K-migration before
   any real cutover. Keep Lakekeeper and its database for a set window
   (decision 9).

## 10. Slices and effort

Engineering-day ranges are planning estimates, not measurements.

| Slice | Content | Effort (eng-days) |
| --- | --- | --- |
| K0 Spike (go/no-go) | Namespaces + tables + single-table commit on PostgreSQL with Iceberg Rust; STS issuance against seaweedfs-ubi; PyIceberg and Trino load/commit; both arches | 8-14 |
| K1 Commits | Multi-table transactions, retry, idempotency, migrations, crash hooks, K-concurrency/K-crash | 8-15 |
| K2 Issuance | Session policies, ledger, refresh, clock evidence, trusted Trino binding, D1/D2 equivalents | 8-14 |
| K3 Authz | `authz-client` on every route, listing filters, C1-C8, T13 (needs Decision API v1) | 6-12 |
| K4 Audit + lineage | Shared audit schema, outbox, worker | 4-8 |
| K5 Qualification | lakehouse-integration profiles, T-series, D3, D09, TLS/PQ evidence | 8-15 |
| K6 Image | Hardened UBI image and gates | 5-10 |
| K7 Migration | Export/import tool, K-migration, cutover runbook | 4-8 |
| **Total** | | **51-96** |

Owner check-in after K0 (go/no-go) and after each later slice.

## 11. Risks

- **Correctness of a new commit path.** Our code becomes the thing that can
  lose data. Mitigation: Iceberg Rust for metadata, CAS on one row, K-crash.
- **Iceberg Rust maturity.** Some update types (e.g. statistics, encryption,
  v3 fields) may lag Java. Unsupported updates refuse; compatibility tests
  find gaps early.
- **Client quirks.** Trino's view probe and `snapshots=` forms, Sail's location
  proposals, PyIceberg refresh. Covered by K-compat.
- **Decision API v1 timing.** K3 is blocked until it is merged.
- **STS load.** Per-user sessions mean more STS calls than Lakekeeper's shared
  cache. Measure; cache per user only if needed.
- **SeaweedFS limits:** no session revocation, 2048-char policies, one-host STS
  qualification, single signing key.
- **HA and clocks.** Fail-closed means outages stop the catalog. HA and clock
  evidence are production prerequisites.
- **Sail stays BLOCKED** for protected data until a released Sail uses vended
  keys (not caused by this catalog).

## 12. Alternatives, honestly

| Option | For | Against |
| --- | --- | --- |
| **Own catalog (this plan)** | Owns the security path; per-user keys; no Lakekeeper adapter churn or dependency advisories (quick-xml, yanked serde); one hop instead of gateway + catalog; closes the PostgreSQL PQ residual | Most work (51-96 eng-days); we carry commit correctness |
| Keep Lakekeeper + gateway | Works and is qualified today (D1-D3, C1-C8) | Breaks the accepted principle; RustSec/yanked reds tied to upstream; adapter rewrites per release; shared sessions; two hops |
| Apache Polaris | Mature REST catalog, STS vending, active Apache community | Java (we are leaving Java); its own RBAC beside Cedar; third-party server on the security path |
| Apache Gravitino | Multi-catalog federation | Java, large surface, much more than we need |
| Project Nessie | Git-like branches, REST support | Java; momentum lower; own authz model |

Recommendation: own catalog, spike-first (K0 with a cap), keep Lakekeeper +
gateway running until the removal trigger passes.

## 13. Open decisions for the owner

One question each, with a recommendation. Asked one at a time.

1. **Spike first?** Run K0 as a capped spike (14 eng-days), then go/no-go.
   *Recommend: yes.*
2. **REST scope:** accept section 2.2 (no views, no scan planning, no
   management API, never remote signing) for the MVP? *Recommend: yes.*
3. **Isolation level:** `READ COMMITTED` with version compare-and-swap rather
   than `SERIALIZABLE`? *Recommend: READ COMMITTED + CAS.*
4. **Key caching:** fresh STS session per issuance in the MVP, decide a per-user
   cache only from measurements? *Recommend: yes, no cache first.*
5. **Before Decision API v1 lands:** build K0-K2 behind a deny-all authz stub
   trait, with K3 blocked until v1 is merged? *Recommend: yes.*
6. **Dependencies for K0:** approve a candidate list (Iceberg Rust at the
   engine's version, tokio/axum/hyper, rustls with aws-lc-rs, one PostgreSQL
   driver, SigV4 signing for STS, serde) for the spike only, each through the
   RustSec and yanked gates, list submitted as a PR first? *Recommend: yes, list
   reviewed per crate before use.*
7. **Warehouse provisioning:** reviewed static config plus an admin CLI
   instead of a management API? *Recommend: yes.*
8. **Drain input contract:** authz pulls the latest issued expiry per table and
   scope from the catalog, as an optimization with a conservative fallback,
   specified in the STS issuance contract (section 5.4)? *Recommend: yes. The
   authz coordinator agreed this shape on 2026-12-26.*
9. **Rollback window after cutover:** keep Lakekeeper and its database ready
   for 30 days? *Recommend: 30 days.*
10. **Catalog gateway role:** retire datopsis-authz `catalog-gateway` together
    with lakekeeper-authz at the removal trigger, since datopsis-catalog does
    all its jobs natively? *Recommend: yes. The authz coordinator also
    recommends retiring it.*
11. **Contract drafting:** this coordinator drafts the Iceberg REST profile,
    STS issuance and lineage contract PRs in datopsis-platform after plan
    approval? *Recommend: yes.*

12. **Governed-table metadata for direct callers:** snapshot summaries
    (`total-records` and similar) and history reveal what a row filter hides.
    The proposed Decision API v1 (datopsis-platform PR #3, `b12a741`) denies
    `table.describe` on a table governed for the caller unless it is a verified
    enforcing engine (reason `requires_enforcing_engine`); the catalog returns
    403 for that `LoadTable`. Should we keep it deny-only, instead of later
    adding a schema-only view for direct callers? *Recommend: deny-only for the
    MVP; revisit schema-only only if a real direct-client need appears.*
