# PGG→LawLink 只读盘点：source/runtime adjudication（2026-07-26）

## Purpose

用于用户要求“只读查清 PGG→LawLink 同步链入口、差异和最小安全方案”时，补充主技能的可执行判定。本文是 session-derived reference，不授权生产写入。

## Live evidence pattern

必须分开两条链：

```text
runtime_health = launchd + listener/HTTP + PostgreSQL readiness/counts
sync_delivery  = source identity/hash → target mutation → DB/UI readback → append-only receipt
```

服务 running、HTTP 200、PG 表非空、历史 `LawLink-OA同步.json` 都不能单独证明本轮交付。缺任一绑定时：`sync_delivery=UNPROVEN`，整体至少 `WATCH`。

## Entry-point inventory

Typical LawLink PGG scripts have separate write scopes:

- `extract-pgg-case-details.js`: source scan and preview generation; no DB write, but may write the preview file.
- `import-pgg-cases.js`: Prisma upsert writer for base ledger entities. Current safe shape reads an explicit preview through `PGG_EXTRACT_PREVIEW` and exposes `PGG_IMPORT_DRY_RUN=1`; a hard-coded case array indicates a stale local copy that must be upgraded before full-source import.
- `deep-sync-pgg-cases.js`: tagged-row delete/rebuild plus Matter custom-field updates; treat as destructive and non-atomic unless the source proves a transaction.
- `write-pgg-lawlink-manifests.js`: writes reciprocal manifests into the PGG case archive; it is a PGG-side mutation, not a delivery receipt.
- LaunchAgent/production service: runtime health only, not a sync trigger unless a scheduler or hook is independently identified.

Never run a writer merely to create evidence. First inventory its default source root, exact target models, delete predicates, upsert keys, and whether new source cases have existing target mappings.

## Source-of-record divergence

The extractor may default to a workspace case root while an archive/canonical tree exists under `PGG-WIKI/case-data`. Treat them as different sources until identity is proven. Record:

- absolute root identity;
- case count and case IDs;
- per-tree file count and tree hash;
- manifest count and manifest metadata hash;
- active release/source script hashes;
- source cases without `Matter` mappings.

Do not merge trees by union, filename, or title. A newer workspace-only case is a bounded `WATCH` and requires explicit source selection before any write plan.

## Stable target keys

Prefer stable, schema-backed keys:

- `Matter.internalCode` and `firmCaseNo`;
- `Client.internalCode`;
- `MatterClient(matterId, clientId)`;
- `MatterMember(matterId, userId)`;
- `MatterProcedure(matterId, order)`.

Read the live Prisma schema before inventing enum values or SQL. LawLink Prisma model tables are commonly PascalCase and must be quoted in PostgreSQL, e.g. `"Matter"`, `"Client"`, `"Document"`.

## Minimum safe implementation

1. Read active LaunchAgent structural fields first: label, program, working directory, log targets, state/pid. Do not print environment values.
2. Resolve the source root and produce a metadata-only case inventory/tree hash. Do not read or emit case正文 in the audit report.
3. Run only the extractor/preview step under an explicit output path; preserve its exit code and preview hash.
4. Build a target mutation plan. If the preview contains source cases without Matter mappings, first use the preview-driven baseline importer to create/upsert those stable mappings; do not let deep-sync silently skip them. Refuse deep-sync when the source tree is ambiguous, the importer is stale/hard-coded, or backup and append-only receipt paths are unavailable.
5. Before authorized mutation, create and verify a native live-DB backup. Do not reuse historical Docker commands unless a current Docker target is verified; after Docker→Homebrew migration, use the live localhost:5432 connection.
6. Execute only an allowlisted case set and allowlisted fields. Do not infer legal facts, approval, review, finance, or final-document status from filenames/regex alone.
7. Read back bounded DB counts and stable IDs, then separately verify the matter page/UI. Do not select business正文 or sensitive rows for a metadata-only audit.
8. Write a create-new append-only delivery receipt binding source hash, active script/release hash, backup hash, target keys, mutation summary, DB/UI readback and status. Never overwrite a prior manifest/receipt.
9. If any step is missing, stop at `WATCH`/`UNPROVEN`; do not promote the result by rerunning the writer.

## Known anti-patterns

- Treating a manifest generated weeks earlier as current consistency proof.
- Treating 7 existing LawLink Matters as evidence that a workspace containing 11 PGG cases is fully synchronized.
- Running deep-sync when its preview includes cases without Matter mappings.
- Using a Docker `docker exec lawlink-db pg_dump` recipe after the live database has moved to native Homebrew PostgreSQL.
- Treating a tagged delete/recreate loop as atomic idempotency.
- Reporting runtime health and sync delivery as one PASS.

## Reporting template

```text
runtime_health=PASS|WATCH|BLOCKED
source_root=<identity only>
source_cases=<count>
manifest_metadata=PASS|WATCH|BLOCKED
candidate_mutations=<bounded model/key summary>
sync_delivery=PROVEN|UNPROVEN|BLOCKED
overall=PASS|WATCH|BLOCKED
writes_performed=none (read-only audit)
```

Do not include case正文, secrets, environment values, cookies, tokens, or unredacted log bodies.
