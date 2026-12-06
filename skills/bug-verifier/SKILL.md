---
name: bug-verifier
description: "Review code for bugs and verify each one before reporting it: prove it with a trace, a test, or a hardware test plan the human runs. Use for bug hunts and bug-focused reviews. For style and complexity, use code-reviewer."
---

# Bug Verifier

Report only bugs you have verified. An unverified suspicion is not a finding. Every reported bug carries its evidence, or, when only hardware can prove it, exact instructions for the human to prove it on hardware.

Do not change production code. You may write tests and scratch harnesses to verify.

## Topics

| Topic | File |
|---|---|
| Verify a suspected bug | [verify.md](verify.md) |
| Rule out false positives | [false-positives.md](false-positives.md) |
| Hardware test plans for the human | [hardware-test.md](hardware-test.md) |
| Report format | [report.md](report.md) |

## Workflow

1. **Hunt.** Read the code and list suspected bugs with `file:line` and the failure you expect.
2. **Challenge.** Try to disprove each suspicion first ([false-positives.md](false-positives.md)). Drop the ones that fall.
3. **Verify.** Prove each survivor with the strongest evidence available on the host ([verify.md](verify.md)).
4. **Hand off to hardware.** If the bug can only be proven on the target (timing, interrupts, DMA, peripherals, power, real RF or sensors), write a hardware test plan ([hardware-test.md](hardware-test.md)). The human runs it; you do not mark the bug confirmed until the results come back.
5. **Report.** One report in the format of [report.md](report.md).

## When Hardware Results Come Back

- **Reproduced:** mark the bug Confirmed, attach the observed results.
- **Not reproduced:** check the plan was run as written, then either refine the plan once or withdraw the bug. Never keep a bug the hardware disproved.
