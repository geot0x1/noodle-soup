# Complexity

Measure every function the change adds or modifies. Use a tool when the project has one (`lizard`, `radon`, `pmccabe`, `eslint complexity`, IDE metrics); otherwise count by hand and say so.

## Metrics

- **Cyclomatic complexity (CC):** 1 + the number of decision points (`if`, `else if`, `case`, `for`, `while`, `catch`, `&&`, `||`, `?:`).
- **Cognitive complexity:** add 1 per break in linear flow, plus 1 per level of nesting at that point. Deep nesting costs more than flat branches.
- **Length:** lines of code, excluding blank lines.
- **Nesting depth:** deepest level of nested blocks.
- **Parameters:** number of arguments.

## Limits

| Metric | Good | Review | Bad |
|---|---|---|---|
| Cyclomatic | ≤ 5 | 6–10 | > 10 |
| Cognitive | ≤ 7 | 8–15 | > 15 |
| Length | ≤ 20 | 21–30 | > 30 |
| Nesting | ≤ 2 | 3 | > 3 |
| Parameters | ≤ 3 | 4 | > 4 |

Follow the project's own limits when it defines them.

## Suggest Small Functions

For every function in **Review** or **Bad**, propose a concrete split:

- Name each extracted function and say which lines move into it.
- Replace nested conditions with guard clauses.
- Replace long `switch`/`if` chains with lookup tables or polymorphism where it reads better.
- Group related parameters into a struct or parameter object.

Show the before and after scores you expect.

## See Also

- [reader-load.md](reader-load.md): low scores do not excuse code that is still hard to read.
- [improvement.md](improvement.md): complexity is compared before and after.
- [report.md](report.md): the complexity table format and severities.
