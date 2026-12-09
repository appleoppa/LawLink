# Home disposable staging gate: replay and E2E closeout

## Durable workflow lessons

For a LawLink Home/canonical candidate gate, a first failure caused by copied generated artifacts must not be treated as a source verdict. Build a disposable snapshot, physically copy an already-verified dependency tree, and exclude root runtime/generated directories including `.git`, `.env*`, `/storage`, `/logs`, `/node_modules`, `/.next*`, and `/tmp` when `tmp` contains Next typegen output. Record preimages for `next-env.d.ts`, `tsconfig.json`, and `tsconfig.tsbuildinfo` before each Next command.

Run the clean baseline in this order:

1. `npm run lint` before any type generation.
2. `npm run typecheck` (allows Next typegen to write only inside the disposable snapshot).
3. `DATABASE_URL` may be set to a non-secret staging-only placeholder for `prisma validate`; never read or print `.env`.
4. `npm run prisma:validate`.
5. `NEXT_DIST_DIR=.next-staging npm run build`.

Capture each command's exit code and log. If a failure is from generated route validator output, classify it separately from a source contract failure. Next 16 dynamic route handlers require `params: Promise<{...}>` and must await/deconstruct params; do not disable typechecking or patch production to obtain a pass.

## E2E completion gate

A clean lint/typecheck/Prisma/build pass is only the **build gate**. Overall Home staging E2E remains incomplete unless the separately authorized disposable staging PostgreSQL instance on port 55432 is independently ready, HTTP/UI smoke is run against a staging-only server/port, and DB/HTTP readbacks are recorded. If 55432 or a staging server is unavailable, report `E2E=NOT_RUN/BLOCKED`, not overall PASS.

After testing, verify production 3100/5432 state, production plist hash, dirty protected-file hashes, and canonical working-tree status are unchanged. Preserve logs and hashes under the approved archive; do not claim rollback execution when only rollback preimages were preserved.

## Evidence fields

Record: snapshot path; source HEAD/status; tracked-file parity and missing/extra files; critical dirty-file hash; dependency metadata; symlink check; command/exit/log; generated-file pre/post hashes; staging DB readiness; HTTP/UI routes; production boundary readback; rollback status. Never include connection URLs containing credentials, `.env` contents, client/matter data, or secret values.
