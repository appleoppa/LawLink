# Staging HTTP/DB E2E credential and closeout gate

## Durable lesson

For a disposable LawLink snapshot using Home staging PostgreSQL, credential safety is a precondition to the HTTP phase, not a problem to solve after starting services.

## Bounded sequence

1. Read-only preflight: verify production `5432` readiness, production `3100` PID/HTTP, canonical status, protected dirty-file hashes, production plist hash, and the staging data directory plus existing restore evidence.
2. Confirm a safe, already-approved credential injection path for the staging server. Do not read `.env`, enumerate or print secret values, copy credentials into the snapshot, or record secrets in logs/receipts. Presence checks may report only `present/absent`.
3. If injection is unavailable or cannot be proven, classify `HTTP_DB_E2E=BLOCKED`; do not start the staging HTTP server. Do not bypass with guessed credentials or by exposing production configuration.
4. If staging PostgreSQL is already running, use it only on `55432`; otherwise start the existing staging cluster using its established data directory/startup options. Never touch `5432`, and never run drop/create/restore/migrate or business writes for this gate.
5. Read-only DB checks: `pg_isready`, connection identity, table/object count, table-owner summary, and non-sensitive business counts. Avoid selecting rows or case/customer/document contents.
6. Select an idle non-`3100` staging HTTP port. Start a tracked bounded server from the snapshot using the existing `.next-build`; record PID, command shape without secrets, exit code, and redacted logs.
7. Probe `/login`, `/api/health`, `/api/auth/csrf`, and at least one DB-backed read-only path. If authentication blocks the DB-backed path, record the exact status/classification without attempting login using unapproved credentials.
8. Stop the bounded HTTP server and staging PostgreSQL. Verify no staging listener remains.
9. Re-read production `3100` PID/HTTP, `5432` readiness, production plist hash, dirty instrumentation hash, and canonical status. Compare against preflight; any unauthorized difference is a blocker.
10. Write a redacted receipt only into an existing approved evidence directory. Include route status/headers only as needed, DB readiness/counts/owner counts, PIDs/ports, exit codes, hashes, and `PASS`/`NOT RUN`/`BLOCKED` classifications. Exclude URLs containing credentials, `.env` contents, secrets, and raw case/customer data.

## Closeout invariant

A blocked HTTP phase is not complete while a staging database remains running. Cleanup is part of the bounded transaction and must happen before the final report. A build pass or successful DB readiness alone never upgrades the HTTP/DB E2E result to PASS.
