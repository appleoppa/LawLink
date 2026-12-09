# Disposable route-contract closeout receipt pattern

## What this session added

A disposable LawLink snapshot had four minimal Next 16 route-handler patches changing synchronous dynamic params to `params: Promise<...>`, awaiting once at handler entry, and using the local destructured id. The canonical LawLink tree and production service were not modified.

## Required closeout evidence

Record before deletion:

- snapshot absolute path and `du -sh` size;
- canonical HEAD and `git status --short`;
- protected dirty source hashes, especially `src/instrumentation.ts`;
- production plist hash;
- launchd state/PID, 3100 `/login` HTTP status, and 5432 listener/readiness;
- per-route preimage/postimage hashes or a minimal unified diff;
- generated validator and generated-file pre/post hashes;
- exact command and exit code for each gate.

Store the minimal patch and redacted logs in an approved verification/archive directory before deleting the snapshot. Never include `.env`, connection URLs containing credentials, matter/client data, or production database contents.

## Gate order and classification

Recommended order:

```text
lint
→ typecheck/typegen
→ placeholder-URL prisma validate
→ focused route-contract/static test
→ build
→ optional isolated HTTP/DB E2E on staging-only ports
→ production boundary readback
→ delete snapshot
→ snapshot_absent readback
```

A full test suite is not a substitute for a route-contract test. If unrelated suites fail, preserve the complete log and classify them as `TEST_SUITE=BLOCKED/ENVIRONMENT` unless the failure is in the changed route surface. Do not patch unrelated production code or alter test configuration just to manufacture a green result.

In the 2026-07-22 replay, lint, typecheck, and placeholder Prisma validation returned zero. The full Vitest run returned nonzero with 19 suites passing and 5 suites failing during import; 105 individual tests passed. The failures included `No such built-in module: node:` and a Vitest mock-hoisting error in an unrelated AI recommendation test. This is evidence to preserve, not a reason to claim route-contract failure or overall PASS.

Optional HTTP/DB verification is a separate authorization gate. Never exercise a candidate against production 3100/5432. Without an independently authorized staging server and PostgreSQL 55432, report `HTTP_DB_E2E=NOT_RUN/BLOCKED`.

## Destructive closeout

Deletion is allowed only after the report and patch are read back. After deletion, verify:

- `snapshot_absent=true`;
- canonical status is byte-for-byte the expected dirty baseline;
- protected source and plist hashes are unchanged;
- production launchd/HTTP/DB boundaries remain healthy;
- no canonical source, `.env`, plist, launchd state, or 5432 data was touched.

Do not claim rollback execution when only preimages and hashes were preserved.