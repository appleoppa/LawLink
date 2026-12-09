# Node-cron standalone worker split — 2026-07-26

## Problem pattern

LawLink used `src/instrumentation.ts` to import `src/server/cron/scheduler.ts` inside the same `next-server` process. node-cron 4.2.1 reports a missed execution when that process blocks long enough to cross a scheduled slot. A 15-minute startup recovery window reduces loss after restart but does not remove same-process heartbeat risk.

## Minimal reversible design

Keep the existing scheduler logic and move only ownership of its timers:

```text
ai.pi.lawlink (existing launchd service)
└── run-lawlink-with-cron.sh (supervisor)
    ├── next start -p 3100 -H 0.0.0.0
    └── node_modules/.bin/tsx src/server/cron/standalone.ts
```

1. Make `src/instrumentation.ts` a deliberate noop. Do not leave a conditional dynamic import, or the HTTP process may still register a duplicate scheduler.
2. Add `src/server/cron/standalone.ts` that imports and calls the existing `registerCronJobs()` and handles SIGTERM/SIGINT.
3. Start the worker and HTTP server as separate children from the existing LawLink wrapper. If either child exits, terminate the sibling and exit non-zero so the existing launchd KeepAlive policy restarts the service.
4. Do not create a new periodic plist and do not move LawLink tasks into `pgg-batch-evolution-scheduler`; LawLink is a long-running HTTP service with a local child worker.

## Evidence gates

Before activation:

- Back up active release `instrumentation.ts`, `scheduler.ts`, wrapper, and relevant package metadata.
- Sync workspace/source to active release only within the allowlisted files.
- Verify source/active SHA-256 parity.
- Run focused scheduler tests, ESLint, `tsc --noEmit`, `npm run typecheck`, `prisma validate`, and production `next build`.

After activation:

- Read `launchctl print gui/$(id -u)/ai.pi.lawlink` structural fields only.
- Read the process tree and prove the cron worker PID is distinct from `next-server`.
- Probe `/api/health` and `/login`.
- Read the latest `CRON_SCHEDULER_STARTED` audit row and its `recoveredJobs` field.
- Count missed-execution markers for the current active PID or fresh runtime interval; preserve historical warnings.
- Keep `PASS_WITH_WATCH` if historical misses remain or if startup compensation is still only a bounded window.

## Failure semantics

- `launchd state=running` proves only service liveness; separate worker PID and task-level audit prove scheduler loading.
- `last exit code=143` immediately after `kickstart -k` is the expected termination code for the replaced old process; only interpret it with current `state=running` and fresh PID.
- A successful build or focused mocked test does not prove the active consumer loaded the split. Restart and read back the active process chain.
- Historical log cleanup is forbidden as a way to claim zero misses.
- This split does not provide exactly-once delivery across restarts. `findFirst → create`, in-memory overlap guards, and AuditLog rows are not atomic uniqueness claims; durable ledger/unique constraint work remains a separate gate.
