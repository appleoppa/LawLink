# Home Staging LawLink PostgreSQL Restore Boundary

## Purpose

A reproducible, evidence-first sequence for rebuilding only the Home staging LawLink database while proving that the 5432 production database was not touched.

## Preconditions

- Confirm the user explicitly authorized the staging destructive operation.
- Record the staging data directory and rollback dump.
- Keep the LawLink source worktree unchanged; preserve any pre-existing dirty files.
- Never print `.env`, passwords, tokens, or inherited launchd environments.

## Sequence

1. Read-only baseline on `127.0.0.1:5432`: `pg_isready` plus a small set of business-table counts.
2. Start the Home PostgreSQL cluster on `127.0.0.1:55432` only.
3. On `55432` and database `postgres`, run `DROP DATABASE lawlink WITH (FORCE)` and `CREATE DATABASE lawlink OWNER lawlink` only after the terminal approval gate is visibly approved.
4. Restore the custom dump to `55432` as `lawlink`, using `pg_restore --no-owner`.
5. Read back staging counts and table-owner count; require the expected owner and parity with the saved baseline where appropriate.
6. Stop the staging cluster.
7. Read back 5432 readiness and the same production counts. Any difference is a blocker.

## Failure handling

- A chat confirmation does not substitute for the terminal destructive-operation approval. If the tool approval times out, stop; do not retry, rephrase, or bypass the command.
- Do not run `DROP`, `CREATE`, `pg_restore`, `pg_ctl stop`, or a data-directory operation against port 5432.
- A staging process being `running` is not completion; require owner, counts, restore result, shutdown state, and production readback.
- Do not call a restored staging database production-ready until the application, schema, and data gates are separately verified.

## Evidence contract

Record only non-secret evidence: ports, readiness, exit codes, table counts, owner counts, dump hash, and staging log path/hash. Do not store connection secrets or raw case/customer data in the skill or session.
