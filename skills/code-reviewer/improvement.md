# Net Improvement: At Least 1% Better

Every new commit must leave the workspace at least 1% better than before it. A change that works but makes the touched code harder to read, more complex, or noisier is a regression.

## Required Metrics

Measure these two on every review, on the base and on the change, over the **files the change touches**:

| Metric | How to measure |
|---|---|
| **Complexity** | Sum of cognitive complexity of all functions in the touched files ([complexity.md](complexity.md)). Use the project's tool (`lizard`, `radon`, `eslint`, IDE metrics); count by hand only if none exists, and say so. |
| **Warnings** | Compiler, linter, and static-analysis warnings in the touched files, from the project's own build and lint commands. |

To get the base numbers, check out the base commit in a separate worktree or stash, run the same commands, and compare.

## Optional Metrics

Report these only when the project already produces them cheaply: test coverage of touched files, duplicated blocks, dead code. Never estimate them.

## Score

For each required metric, improvement = `(before − after) / before × 100%`. A metric that was 0 and stays 0 counts as unchanged; going from 0 to anything counts as worse.

New code adds complexity. Do not count it against the change when the new functions meet the limits in [complexity.md](complexity.md) and are covered by tests; compare the pre-existing functions only.

## Verdict

- **Better:** at least one required metric improves by 1% or more, and neither gets worse.
- **Neutral:** neither improves by 1%. Suggest one concrete improvement in the touched files: name the function and the change (extract, rename, delete dead branch, fix a warning).
- **Worse:** either required metric gets worse. Blocking finding, unless the commit message gives a reason the human accepts.

Show the numbers and the commands used. If a required metric cannot be measured, say why and mark the verdict **Unmeasured** instead of guessing.

## See Also

- [complexity.md](complexity.md) and [reader-load.md](reader-load.md): where the complexity numbers come from.
- [human-audit.md](human-audit.md): a removed feature can shrink the numbers and still be a regression.
- [report.md](report.md): the net improvement table format.
