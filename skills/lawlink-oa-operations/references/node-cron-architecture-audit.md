# LawLink node-cron architecture audit — durable review pattern

Use for read-only reviews of missed executions, startup compensation, and the boundary between Next.js and cron.

## Live-first evidence order

1. Read the active LaunchAgent structural fields only: `Label`, `ProgramArguments`, `WorkingDirectory`, stdout/stderr paths, `KeepAlive`, `ThrottleInterval`. Never print inherited environment blocks.
2. Read the declared wrapper script and resolve the active release. Do not assume `/Users/appleoppa/.pi/workspace/LawLink` is the consumer.
3. Verify the process chain and listener:
   ```bash
 launchctl print gui/$(id -u)/ai.pi.lawlink
   ps -axo pid,ppid,etime,command
   lsof -nP -iTCP:3100 -sTCP:LISTEN
   ```
4. Hash the workspace and active-release scheduler, instrumentation, job, package, and relevant schema files. Report divergence as a provenance boundary.
5. Perform content-free log statistics only: regular-file state, size, mtime, bounded counts of `missed execution`, `FAILED_CRON`, and startup markers. Never print notification/case/user content.
6. Inspect the installed `node-cron` source in the active release. In 4.2.1, `scheduler/runner.js` warns when `expectedNextExecution < currentDate`, advances the slot, and invokes `onMissedExecution`; it does not call the normal job callback for the missed slot.

## Same-process determination

If `instrumentation.ts` dynamically imports `scheduler.ts` under production Node.js and the active process chain is `npm run start → next-server`, classify cron as in-process with Next.js. A listener PID plus an npm parent is not a separate worker. Search LaunchAgents for a dedicated LawLink cron owner; do not confuse with LawLink.

## Compensation and idempotency gates

Inspect all of the following, not only the scheduler:

- startup recovery window and slot calculation;
- in-memory `started`/`runningJobs` guards;
- whether `cron.schedule(..., { noOverlap: true })` is enabled;
- successful audit lookup and write ordering;
- notification helper and Prisma schema uniqueness;
- every job's destructive or externally visible side effects.

`findFirst → run/create → audit` is not atomic cross-restart idempotency. An `AuditLog` index is not a uniqueness constraint. An in-memory Set only protects one process. A notification `findFirst` followed by `create` is not an exactly-once guarantee without a database unique key or durable ledger.

Classify startup replay explicitly:

- weekly/broadcast delivery: do not auto-replay until a durable per-recipient delivery key/ledger exists;
- retention/destructive cleanup: do not startup-replay;
- reminder scans: only narrow-slot compensation, with atomic deduplication;
- ordinary overdue scans: prefer a durable worker scan over pretending a missed wall-clock slot is an exactly-once event.

## Test evidence

Run focused tests from a dependency-complete active release or disposable candidate, never against production HTTP/DB. Record exact result. Minimum useful coverage:

- Shanghai timezone slot boundaries;
- before/inside/after recovery window;
- no-overlap/long callback behavior;
- concurrent recovery claim race;
- negative tests for broadcast and destructive cleanup;
- repeated reminder calls and database-level uniqueness behavior;
- failure/retry state transitions.

A passing scheduler unit test that mocks `findFirst` does not prove cross-process idempotency.

## Minimal long-term target

Give cron one independent process owner and remove actual registration from the Next.js web process. Keep job functions reusable, but move lifecycle/claiming into a worker entrypoint and dedicated LaunchAgent. Add a durable execution ledger with an atomic unique slot claim, then add notification uniqueness such as `(userId, refType, refId, reminderSlot)`. Treat worker plist changes, active-release cutover, Prisma migration, production restart, and env changes as separately authorized production actions.
