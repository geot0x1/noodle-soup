# Reader Load

Code must be structured and pleasant to read. If a reader has to stop, scroll back, hold several things in their head, or run the code mentally to understand it, mark it **bad code**.

## Signs of Reader Load

- **Unclear names:** abbreviations, generic names (`data`, `tmp`, `handle`, `mgr`), or names that lie about what the thing does.
- **Too much at once:** functions that mix levels of abstraction, e.g. business rules next to byte parsing.
- **Deep nesting:** more than two levels of `if`/`for`/`switch`; missing guard clauses.
- **Hidden state:** globals, mutation far from declaration, functions with side effects their name does not mention.
- **Magic:** bare numbers and strings, implicit conversions, clever one-liners that need a second read.
- **Long parameter lists:** more than four parameters, or boolean flags that switch behavior.
- **Scattered logic:** one concept split across distant files, or duplicated logic that drifts.
- **Noise and slop:** comments that restate the code, commented-out code, dead code, defensive checks for impossible cases, swallowed errors, wrappers that only forward, abstractions with one implementation.
- **Added where removal would do:** new code written when deleting, inlining, or reusing existing code would reach the same goal.

## The Test

Ask: could a competent engineer new to this codebase understand this function in one read? If not, it is bad code. Say what makes it slow to read and what shape would fix it.

## See Also

- [complexity.md](complexity.md): measure the functions that feel heavy.
- [improvement.md](improvement.md): reader-load findings count toward the before/after comparison.
- [report.md](report.md): reader load in the Bad range is a Blocking finding.
