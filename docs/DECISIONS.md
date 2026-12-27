# Decisions

Owner decisions for datopsis-catalog, newest last. Never delete an entry;
mark superseded ones and link the replacement.

## 2026-12-26: Own Iceberg REST catalog replaces Lakekeeper

- **Principle: libraries, not other people's servers.** We own the security
  path in Rust (datopsis-authz, datopsis-catalog, datopsis-engine) and embed
  libraries (Cedar, Apache Iceberg Rust, DataFusion, Arrow). Upstream servers
  (Rauthy, SeaweedFS, PostgreSQL, nginx) are used only over standard
  protocols. None of our code is compiled into third-party servers.
- **datopsis-catalog** is our Iceberg REST catalog and replaces Lakekeeper:
  atomic commits, authorization on every call through the shared
  `authz-client` crate (datopsis-authz Decision API v1), per-user per-table
  ~15-minute STS keys from SeaweedFS, OpenLineage events and audit records in
  the shared audit schema. Remote signing is never offered.
- **Contract rule.** Contract changes (Iceberg REST profile, STS key
  issuance, Decision API, audit, lineage) start as PRs in
  datopsis-platform, reviewed by the datopsis coordinator and affected
  component coordinators, then the owner. This repo pins the contract
  versions it implements.

## 2026-12-26: lakekeeper-authz is a test artifact, not a product

- `lakekeeper-authz` is only a test artifact. It is deleted once
  datopsis-catalog passes the same acceptance suites it passes today, on both
  native arches: C1-C8, the T-series including T10 and T13, and the Phase D
  credential tests D1, D2, D3 and D09. This is the removal trigger in
  [PLAN.md](PLAN.md#71-removal-trigger-suites-must-pass-to-delete-lakekeeper-authz).
- Future Lakekeeper support is via standard Iceberg REST only.
- Record: [datopsis-authz PR #25](https://github.com/datopsis/datopsis-authz/pull/25).
