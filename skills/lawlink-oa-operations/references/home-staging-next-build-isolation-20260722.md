# Home staging Next.js build isolation

## Trigger
Use when validating the Home/canonical LawLink source without changing the active 3100 service, production source tree, production database, `.env`, or persistent canonical artifacts.

## Proven findings

1. A valid `NODE_PATH` can support some Node CLI resolution, but TypeScript module resolution is project-root based; it is not sufficient evidence that a Home tree is buildable.
2. Next/Turbopack rejects a project `node_modules` symlink that points outside the project filesystem root. Do not use an external symlink as the production-build dependency strategy.
3. `next typegen` may mutate tracked `tsconfig.json` and `next-env.d.ts` by adding generated type references, including absolute temporary paths, even when `NEXT_DIST_DIR` points at a temporary directory.
4. `tsc --noEmit` with incremental compilation can leave a `tsconfig.tsbuildinfo` artifact unless its build-info path is explicitly isolated.

## Safe workflow

1. Read and record candidate `git status --short`, plus exact diffs for `tsconfig.json` and `next-env.d.ts`, before invoking any Next command.
2. Preserve known production-source dirty files; establish content parity only for the explicitly selected Home candidate files. Never use broad source-tree comparison that includes `.git`, build caches, logs, or `node_modules`.
3. Use a disposable staging worktree/snapshot outside canonical for Next build/type generation. Keep the candidate itself read-only for generated artifacts.
4. Place a dependency tree physically inside that disposable worktree. Reuse a previously verified dependency cache only by an isolation method compatible with the package manager and Turbopack; do not create an external `node_modules` symlink beneath canonical.
5. Direct `NEXT_DIST_DIR`, `tsBuildInfoFile`, logs, database URL, and server port to staging-only locations. Use the isolated 55432 database only after its independent readiness/owner checks.
6. After every failed or successful Next command, read back candidate `git diff -- tsconfig.json next-env.d.ts` and verify no `.next*`, `node_modules`, or build-info residue remains there. If generated files changed, restore only the recorded preimage before any further test.
7. Treat route type errors (for example, Next handler `params` changing from object to `Promise<...>`) as code blockers, not staging-environment failures. Do not bypass type checking or switch production traffic to hide them.

## Completion gate

A Home staging build is PASS only when the isolated snapshot's lint/typecheck/Prisma validation/build pass, HTTP/UI and 55432 DB readbacks pass, candidate preimage parity is clean, and 5432 plus the active 3100 process are independently unchanged. Any un-restored candidate mutation or unavailable staging database is BLOCKED, not a partial PASS.

## Boundary

This pattern does not authorize `npm install`, production database mutation, migrations on 5432, `.env` reads/writes, launchd reloads, source cutover, or production traffic changes.
