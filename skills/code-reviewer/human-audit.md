# Human Audit

Mark a finding **HUMAN AUDIT** when the change may break something or remove a feature that the human may not know about. For merge requests this check is mandatory; never approve an MR with an open human-audit item.

## What to Look For

- **Removed features:** deleted functions, endpoints, commands, config options, UI elements, CLI flags, or code paths that something may still use.
- **Changed behavior:** different defaults, return values, error handling, ordering, timing, units, or rounding.
- **Changed contracts:** public API signatures, wire/file formats, database schemas, message layouts, register maps.
- **Lost safety:** removed validation, bounds checks, timeouts, retries, locks, or error paths.
- **Silent scope creep:** changes not mentioned in the commit message or MR description.
- **Removed or weakened tests:** deleted assertions, skipped tests, loosened tolerances.

## How to Check

- Search for remaining callers and references of anything removed or renamed.
- Compare the diff to the stated intent. Anything the description does not mention is suspect.
- Check that tests still cover the changed behavior.

## How to Report

For each item: what changed, `file:line`, who or what may depend on it, and the question the human must answer, e.g. "Was removing `--legacy-mode` intended? `scripts/deploy.sh:42` still uses it."

## See Also

- [improvement.md](improvement.md): removed tests and weakened checks also count as a regression.
- [report.md](report.md): HUMAN AUDIT is the top severity and blocks merge.
