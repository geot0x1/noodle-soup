# Leave the repository a little better

“1% better” describes the direction of each commit. Every commit should make one concrete improvement within its scope and preserve the behavior people rely on, except where the change intentionally revises it.

## Judge the change

1. Name what improves and for whom. A commit can fix a defect, deliver a capability, clarify a contract, or make code easier to maintain.
2. Show the difference using evidence that fits the claim. For a boundary fix, a test that fails before and passes after can establish the entire gain. For a readability change, point to the code a maintainer can now follow more easily.
3. Check what the change costs. Explain any tradeoff and flag avoidable regressions. Use before-and-after measurements when they help establish a benefit or cost.

## Verdict

- **Better** when the evidence shows a concrete gain and justifies any tradeoffs.
- **Neutral** when the change makes no meaningful difference.
- **Worse** when the costs outweigh the benefit. Identify the regression and its impact.
- **Unclear** when the available evidence cannot establish the outcome. State what would settle it.

Keep suggested improvements within the commit’s purpose. A focused fix can earn **Better** on its own.
