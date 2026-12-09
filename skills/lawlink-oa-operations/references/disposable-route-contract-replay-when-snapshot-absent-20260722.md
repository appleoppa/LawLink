# Disposable route-contract replay when snapshot is already absent

## Trigger

Use during closeout when `/Users/appleoppa/.pi/workspace/tmp/<snapshot>` is already absent before the agent begins the requested deletion/verification sequence.

## Evidence pattern

1. Perform the read-only live baseline first: canonical HEAD/status, protected dirty-file SHA-256, plist SHA-256, launchd state, production `3100 /login`, and 5432 listener state. Do not read `.env` or query production DB.
2. Confirm `snapshot_absent=true`. Do not recreate the disposable tree just to rerun old gates, and do not report `deleted_this_run=true`.
3. Reuse the approved patch and existing logs. Independently run `git apply --check` against the untouched canonical tree.
4. Obtain route preimages from the current canonical bytes. For postimages, apply the patch only in a newly created ephemeral directory; hash the resulting files and assert the Next 16 shape (`params: Promise<...>`, one entry await, local destructured id/matterId). Remove the ephemeral directory after readback.
5. Write a hash-only manifest and final report under the approved verification directory. The patch must be minimal and must not contain `node_modules`, `.next`, build outputs, `.env`, credentials, connection URLs, or case/client data.
6. Candidate HTTP smoke is `BLOCKED_HTTP_SMOKE` when no independently authorized staging `.next-build` exists. A production `3100 /login` HTTP 200 is boundary evidence only, never candidate smoke evidence.
7. Final readback must include `snapshot_absent=true`, canonical status still limited to the pre-existing protected dirty file, protected source SHA unchanged, plist SHA unchanged, `3100 /login` HTTP 200, and 5432 listener-only confirmation. No launchd operation and no 5432 connection/query/write.

## Classification

- Existing patch/logs reused: `REUSED_EXISTING_EVIDENCE`.
- Patch applicability and ephemeral hash validation pass: `PATCH_EVIDENCE_COMPLETE`.
- Snapshot was absent before this run: `DELETION_ACTION=NOT_PERFORMED; SNAPSHOT_ABSENT=true`.
- No staging candidate server: `HTTP_SMOKE=BLOCKED_HTTP_SMOKE`.
- Full-suite nonzero from unrelated import/collection failures remains the real test rc and must be recorded, not converted to PASS.
