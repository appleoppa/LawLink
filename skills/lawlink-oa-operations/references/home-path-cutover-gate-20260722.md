# Home-path production cutover gate — reusable evidence pattern

## Scope

Use for a LawLink Home/canonical source candidate before any production path cutover. This is a preparation gate only: no production start/restart, plist edit, 5432 operation, `.env` output, or dependency installation.

## Source parity gate

- Record `git status --short`, HEAD, and tracked-file counts for production and candidate.
- Compare SHA-256 only over the selected tracked source set; exclude `.git`, caches, logs, build outputs, `node_modules`, and secrets.
- Treat pre-existing dirty files as protected preimages. Explicitly hash critical dirty instrumentation files and require byte preservation in the candidate.
- Report tracked files missing from the candidate even if the two repositories share the same HEAD. A same-commit result is not proof that the candidate working tree is complete.

## Dependency/build isolation

- Do not use an external `node_modules` symlink beneath a Next/Turbopack project; Next may reject it as outside the project filesystem root.
- Do not run `npm install`/`npm ci` as part of this gate.
- If production dependencies are reused, copy them physically into a disposable snapshot outside both canonical trees. Record dependency metadata hashes; never modify production `node_modules`.
- Run candidate scripts only inside the snapshot. Direct generated outputs there; retain logs only long enough to record real exit codes and root causes, then remove the snapshot.
- Before and after each Next command, compare `next-env.d.ts`, `tsconfig.json`, and `tsconfig.tsbuildinfo`. Next type generation and `tsc --incremental` can create or mutate generated artifacts even when `NEXT_DIST_DIR` is isolated.
- A successful Next compile followed by TypeScript failure is a build failure, not a PASS.

## Root-cause classification

For Next 16 route type errors, inspect generated route validator output and classify source contract failures separately from dependency/environment failures. In particular, Next 16 expects route handler context `params: Promise<{...}>`; handlers using synchronous `{ params: {...} }` are blockers and must not be hidden with disabled typechecking.

## Boundary and closeout

- Record plist hash and hash-only WorkingDirectory/log target metadata; do not print values from `.env` or connection URLs.
- Probe 3100/5432/55432 state read-only. Do not start staging unless separately authorized.
- Require production dirty status, plist hash, production dependency metadata, and candidate symlink absence to be unchanged after the test.
- A gate report should state E2E gaps explicitly: staging DB, HTTP/UI smoke, and unresolved source/type blockers.
- Include future atomic rollback steps, but clearly mark them unexecuted. Keep the old production source/build as the rollback preimage; do not use destructive DB SQL for an application rollback.

## Session evidence

See `references/home-path-cutover-gate-20260722.md` for the concrete route examples, exit codes, hashes, and sanitized report structure from the 2026-07-22 gate.
