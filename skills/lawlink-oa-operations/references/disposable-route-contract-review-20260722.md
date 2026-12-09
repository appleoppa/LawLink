# Disposable Next 16 route-contract review

## Reusable pattern

When validating LawLink route-handler params without touching canonical or production:

1. Capture canonical/production `git status`, HEAD, and protected dirty-file hashes first.
2. Build a source-only disposable snapshot outside both trees. Exclude `.git`, root `.env*`, root `/storage`, `/logs`, `/node_modules`, `/.next*`, and `/tmp`; do not use a broad `storage` exclusion that removes `src/lib/storage`.
3. Physically copy the already-verified dependency tree into the snapshot. Do not install dependencies and do not create a snapshot-root `node_modules` symlink.
4. Inventory dynamic handlers and inspect the generated validator under `.next-*/types/validator.ts`. In Next 16, dynamic route-handler context is `params: Promise<{...}>`; await once at entry and use the destructured local (`id`, `matterId`, etc.) throughout the handler.
5. Run the clean baseline before patching. Record exit codes honestly: a passing baseline build/typecheck can coexist with an unexercised or stale generated contract, so static contract evidence remains required.
6. Apply only the minimal patch in the disposable snapshot. Rerun lint, typecheck, `DATABASE_URL`-placeholder `prisma validate`, and build. Record logs and exits.
7. Read back snapshot diff, generated-file pre/post hashes, protected-file hashes, and canonical/production status. Mark HTTP/DB E2E as NOT RUN/BLOCKED unless an independently authorized staging server and 55432 database were actually exercised.

## Evidence boundary

The deliverable is a reviewable patch/evidence bundle, not a production fix. Do not write canonical candidate, production source, `.env`, plist, launchd state, 5432, or 3100. Never claim full PASS from build output alone and never claim rollback execution when only preimages were preserved.