# Snapshot-absent replay artifact readback

## Purpose

A reusable closeout pattern for replaying evidence when the disposable snapshot is already absent. This complements the route-contract replay procedure; it is not a production deployment or test recipe.

## Required fresh evidence

1. Run `git apply --check` against the untouched canonical tree and record the exact command and exit code.
2. Create a new ephemeral directory containing only the required source files and minimal Git context. Apply the patch there, assert the contract shape, compute preimage/postimage SHA-256 and byte counts, remove the directory, and verify it is absent.
3. Scan the patch by path and content for `.env`, `node_modules`, `.next`, build outputs, secrets, URLs, and case/PII identifiers without opening secret files.
4. Write the report, JSON manifest, and command/exit-code receipt. Then read all three back and validate their structure and values.
5. Perform a final live readback of canonical/production HEAD, status, protected source hashes, snapshot absence, and ephemeral absence.

## Serialization pitfalls

- Do not build receipt lines with an unexpanded template placeholder such as `snapshot_absent={manifest["snapshot_absent"]}`. Read the written receipt back and require literal `snapshot_absent=true` / `false`.
- Do not use `.strip()` when validating `git status --short`; its leading index/worktree status spaces are meaningful. Preserve raw stdout or use `splitlines()` before trimming only trailing newlines.
- Do not assume list indexes in a mixed command-results array. Prefer named result records or explicit final-state fields; otherwise a correct command run can be written into the wrong manifest field.
- The manifest must distinguish `snapshot_absent=true` from `deleted_this_run=false`, and must distinguish fresh replay checks from reused historical logs.

## Evidence provenance and cross-artifact consistency

- Assign every operational claim one of three provenance classes: `fresh_replay`, `historical_reused`, or `not_run_blocked`.
- Current task prohibitions override generic reference checklists. When 3100, 5432, plist, or launchctl probes are forbidden, omit them and record `NOT_RUN/BLOCKED`; do not reuse an older HTTP 200, PID, listener, or plist hash as current evidence.
- Historical evidence may remain for audit continuity, but place it under an explicit `historical-only` heading with its original time/source. Never put it under “final live readback” or “this run.”
- Cross-check the human report, JSON manifest, command receipt, and final summary after writing. A single contradiction—such as manifest `http=NOT_RUN/BLOCKED` while a final report states current HTTP 200—must be corrected before closeout.
- For a field claimed fresh, require a same-run command receipt or independently repeated parent readback. File existence and a child-agent summary are not sufficient provenance.

## Acceptance

The artifact closeout is complete only when JSON parses, all four route assertions are true, all fresh command exit codes are recorded, the safe scan has no hits, the ephemeral and snapshot paths are absent, and the final live readback matches the initial boundary state. Historical nonzero tests remain nonzero and must never be rewritten as full green. HTTP/DB gates stay `NOT_RUN/BLOCKED` when no independently authorized staging environment exists. All artifacts must agree on evidence provenance; historical production probes cannot satisfy a fresh-readback gate.
