# Alternatives, Tradeoffs, and a Recommendation

Before designing new code or refactoring, decide whether the human needs to choose.

## When to Wait

Present the options and wait for a choice only when the realistic options differ in **behavior, public interfaces, scope, or effort**. Otherwise pick the smallest sensible option, state it and the reason in one line, and proceed.

Also proceed without waiting when the human has already chosen, or when running unattended (as a subagent or in CI): pick the recommendation and record the alternatives in the report.

## 1. Alternatives

Give two to four real options that each reach the goal. Always consider the smallest one: reuse or delete existing code, or change nothing. Skip options nobody would pick.

## 2. Tradeoffs

For each option, state briefly:

- **Shape:** what the code looks like afterwards and which files and modules change.
- **Cost:** size of the diff, risk of breaking behavior, and effort to verify.
- **Benefit:** what gets simpler, faster, safer, or easier to test.
- **Downside:** new coupling, new code to maintain, or behavior/interface changes. A behavior or interface change makes the option a redesign.

A small table works well when there are three or more options.

## 3. Recommendation

Pick one option and say why in one or two sentences, tied to the tradeoffs above. Prefer the smallest change that reaches the target shape.


## See Also

- [reuse.md](reuse.md): find the reuse and deletion options first.
- [refactoring.md](refactoring.md): the smallest change that reaches the target shape.
- [verify.md](verify.md): the verification cost of each option.
