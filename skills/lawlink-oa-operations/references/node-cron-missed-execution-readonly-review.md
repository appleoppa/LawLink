# node-cron `missed execution` — read-only architecture review

## Trigger

Use when LawLink's active error log contains node-cron `missed execution`, especially shortly after a Next.js service restart, and the request is read-only or asks whether startup compensation is safe.

## Safe evidence collection

1. Read the active LaunchAgent **structural fields only** (`WorkingDirectory`, program path, stdout/stderr paths); do not print environment variables.
2. Compare SHA-256 of `instrumentation.ts`, `scheduler.ts`, and each job implementation between workspace and active release. Do not reason from a workspace copy when it differs.
3. Do a content-free log audit: regular-file state, size, mtime, number of matching `missed execution` records, first/last timestamps, and timestamp buckets. Do not print request bodies, notification content, cookies, or personal/case data.
4. Inspect the installed node-cron runner in the **active release**. In node-cron 4.2.1, the heartbeat warns when its expected execution time is earlier than the current wall time, explicitly attributing it to possible blocking I/O or high CPU in the same process. It advances `expectedNextExecution` and calls the missed-execution hook; it does **not** invoke the job callback for those missed slots.
5. Inspect notification helper and Prisma schema, not only the job body: a `findFirst` followed by `create` is application-level suppression, not an atomic idempotency guarantee; the existing `Notification` model has no uniqueness key on `(userId, refType, refId, time bucket)`.

## Job-by-job classification

| Job class | Existing evidence | Startup replay decision |
|---|---|---|
| Weekly broadcast | Job-level audit, but raw notification creation and no per-recipient/per-week uniqueness | **Do not auto-replay.** Requires durable key/ledger and likely schema migration before reliable compensation. |
| Archive-overdue scan | 30-day notification suppression plus success audit | Only conditionally safe in a single process; query-then-create races. Do not call it a durable catch-up path. |
| Audit retention cleanup | `deleteMany` plus cleanup audit | Do not auto-replay: destructive operation; replay time shifts the retention cutoff and creates a second audit event. |
| Deadline/hearing reminders | Same-day ref/offset suppression plus success audit | Conditionally safe only inside a narrow same-slot grace window; suppression is non-atomic. |
| Seal-backfill reminders | Three-day suppression plus success audit | Conditionally safe only inside a narrow grace window; suppression is non-atomic. |

## Minimal safe code-only direction

- Add `noOverlap: true` to node-cron schedules to prevent a new local invocation while the prior callback remains pending. This addresses overlap, **not** historical catch-up.
- Keep `runWithFailureAudit`; make a scheduler-owned in-flight guard or explicit lifecycle audit distinguish scheduled, overlap-blocked, and startup-compensation paths.
- If startup compensation is required before a ledger migration, make it opt-in in code and fail closed: only compensate a just-passed slot inside a small fixed grace window, only for the two reminder scans, sequentially, and never for weekly broadcast or retention cleanup.
- Do not represent an in-memory `started` boolean, a console log, or a success audit as cross-restart idempotency.

## Required test gates for a future patch

1. Scheduler unit test: after a blocked heartbeat, node-cron missed slots do not invoke the job callback; only an explicitly eligible compensation path does.
2. Time-bound tests: before window / inside window / after window, with `Asia/Shanghai` boundaries including a Monday weekly slot.
3. No-overlap test: long-running callback blocks the next invocation and writes the expected audit classification.
4. Job tests with mocked Prisma: repeated calls prove suppression behavior; concurrency tests must show why query-then-create is not sufficient for a durable guarantee.
5. Explicit negative tests: weekly broadcast and audit cleanup are never startup-replayed.
6. Run `npm run lint && npm run typecheck && npm run prisma:validate && npm run test:run && npm run build` from a disposable, dependency-complete candidate tree. Do not run a candidate against production port 3100 or production database.

## Boundary

A code-only patch can limit reentrancy and safely avoid dangerous replays. Exact-once cross-restart execution requires durable state and, for notification deduplication, an atomic persistence constraint/ledger; that is a separately authorized schema and deployment change.
