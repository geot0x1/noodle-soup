# Report

One report, most severe first. Every finding has an exact `file:line`.

## Severity

1. **HUMAN AUDIT:** possible breakage or removed feature; needs a human decision. Blocks merge.
2. **Blocking:** bad code (reader load), complexity in the Bad range, or the change makes the workspace worse.
3. **Should fix:** complexity in the Review range, minor reader load.
4. **Nit:** small naming or style issues.

## Format

```
## Verdict: Approve | Request changes | Needs human audit

## Human audit
- file:line — what changed — who depends on it — question for the human

## Findings
- [Blocking] file:line — problem — suggested fix

## Complexity
| Function | CC | Cognitive | Lines | Nesting | Params | Suggested split |

## Net improvement
Better | Neutral | Worse | Unclear — state the gain, the evidence, and any material cost.
```

## Example

```
## Verdict: Needs human audit

## Human audit
- src/cli.py:88 — `--legacy-mode` flag removed — scripts/deploy.sh:42 still passes it — Was removing it intended?

## Findings
- [Blocking] src/order.py:14 — `proc()` nests four levels and uses magic numbers 100 and 0.9 — extract `sum_line_items()` and `apply_bulk_discount()`, name the constants
- [Should fix] src/order.py:52 — `validate(o, True, False)` boolean flags switch behavior — split into `validate_draft()` and `validate_final()`
- [Nit] src/order.py:9 — `tmp` holds the parsed order — rename to `parsed_order`

## Complexity
| Function | CC | Cognitive | Lines | Nesting | Params | Suggested split |
|---|---|---|---|---|---|---|
| proc | 6 | 9 | 24 | 4 | 1 | order_total, sum_line_items, apply_bulk_discount |

## Net improvement
Unclear — total cognitive complexity fell from 41 to 38, but the deploy script still passes the removed flag. Confirm the intended CLI contract and verify the deployment path before judging the overall change.
```

Keep each finding to one or two lines. Do not pad the report with praise or restate the diff.

## See Also

- [human-audit.md](human-audit.md), [reader-load.md](reader-load.md), [complexity.md](complexity.md), [improvement.md](improvement.md): the checks that produce each section.
