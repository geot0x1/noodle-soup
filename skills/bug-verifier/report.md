# Report

One report. Every bug has a status, a `file:line`, and its evidence.

## Status

- **Confirmed:** verified on the host, or reproduced on hardware by the human.
- **Needs hardware test:** host evidence supports it, but only the target can prove it. Includes a hardware test plan ([hardware-test.md](hardware-test.md)).
- **Question:** behavior looks wrong but intent is unclear. Ask; do not claim a bug.

Disproved suspicions are not reported unless the human asked about them.

## Format

```
## Confirmed
### B1. <one-line bug title>
- Where: file:line
- Impact: what goes wrong for the user or system
- Evidence: <failing test name and output | reproduction command and output | tool output | trace with file:line steps>
- Suggested fix: one or two lines

## Needs hardware test
### H1. <one-line bug title>
- Where: file:line
- Host evidence: <trace or fake-based test>
- Hardware test plan: <the plan>

## Questions
- file:line — what looks wrong — what you need to know
```

Order bugs by impact within each section. Do not pad with praise or restate the code.

## See Also

- [verify.md](verify.md): the evidence levels.
- [hardware-test.md](hardware-test.md): the plan format.
- [false-positives.md](false-positives.md): what turns a bug into a question.
