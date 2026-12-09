# Disposable snapshot existence and closeout integrity

## Durable lesson

A disposable closeout is invalid as a completed verification transaction if the snapshot is already absent when the closeout begins. `snapshot_absent=true` proves absence, but it does **not** prove that the required post-patch commands were run in that snapshot or that deletion happened after evidence readback.

## Required gate

Before any test command or deletion:

1. Assert the snapshot directory exists and record its absolute path, size, and (if applicable) source HEAD/status.
2. If absent, stop the snapshot execution path. Do not reconstruct a candidate from canonical/production merely to manufacture a rerun, and do not claim a deletion event.
3. Preserve and read back any prior logs/patches, but label them `PREVIOUS_EVIDENCE`; distinguish recorded exit codes from commands executed in the current closeout.
4. Report `CLOSEOUT_INCOMPLETE` (or `BLOCKED`) when the temporal order `run → evidence readback → delete → absent verification` cannot be established.
5. A final boundary readback may still establish that production/canonical HEAD, status, and protected hashes are unchanged, but it cannot upgrade the missing snapshot transaction to PASS.

## Evidence naming

Use explicit fields:

```text
SNAPSHOT_PRESENT_BEFORE_RUN=true|false
COMMAND_EXECUTED_IN_THIS_CLOSEOUT=true|false
EVIDENCE_SOURCE=CURRENT_RUN|PREVIOUS_EVIDENCE
DELETION_EXECUTED=true|false|NOT_VERIFIABLE
SNAPSHOT_ABSENT_AFTER_CLOSEOUT=true|false
CLOSEOUT_STATUS=PASS|INCOMPLETE|BLOCKED
```

Do not silently turn a pre-existing absent snapshot into a successful deletion receipt.
