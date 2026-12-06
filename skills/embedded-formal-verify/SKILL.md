---
name: embedded-formal-verify
description: "Formally verify one critical property of C/C++ firmware (ISR/task races, state machines, parsers, ring buffers, overflow, flash-write recovery) with a model checker or code-level verifier, and leave a project-local skill that rechecks it on every change. Use for 'model-check this', 'prove this invariant', or when tests cannot reach the failing case. For finding bugs by review, use bug-verifier."
---

# Embedded Formal Verify

A test checks the cases someone thought to write. Formal verification checks every case in a stated scope: every interleaving in a model, every input up to a bound, or every input. Use it where a bug costs the most and tests reach the least.

Do not change production code. Findings are reported, not fixed, unless the user asks.

## Topics

| Topic | File |
|---|---|
| Pick the property worth verifying | [target.md](target.md) |
| Pick the tool that answers the question | [tools.md](tools.md) |
| Model ISRs, tasks, and hardware faithfully | [modeling.md](modeling.md) |
| The project-local skill you leave behind | [project-skill.md](project-skill.md) |
| Hand-off format | [report.md](report.md) |

## Workflow

1. **Target.** Choose one property from the code ([target.md](target.md)). If the user named an area or a bug, start there.
2. **Tool.** Choose the cheapest tool that answers it and say why ([tools.md](tools.md)).
3. **Model.** Write the model or harness so every step maps to real code ([modeling.md](modeling.md)).
4. **Break it.** Show each property failing on a broken variant of the guarded code: a removed check, a swapped step, a dropped critical section. A check that has never failed proves nothing.
5. **Run on the real code.** Report what holds, what breaks, and the counterexample in the code's terms.
6. **Leave the skill.** Write the project-local skill ([project-skill.md](project-skill.md)).
7. **Prove the skill.** Follow it once as the next agent would, on a scratch change that breaks the property in the real code. It must catch the break. Drop the scratch change and confirm the check is back where it started. A verify skill that was never run is a draft.
8. **Hand off** ([report.md](report.md)).

## Rules

- **Findings stay findings.** When the code breaks the property, report the counterexample. Never weaken the property or the model until it passes.
- **A pass covers the model or the bound, not the system.** State the bounds, the assumptions, and what is left out.
- **Model errors come first.** If a counterexample cannot be replayed on the real code, suspect the model before the code. Prove the model wrong or the bug real.
- **Replay on the target when only hardware can tell.** Timing, DMA, cache, and peripheral behavior are assumptions in the model. Hand the human a plan per bug-verifier's [hardware-test.md](../bug-verifier/hardware-test.md).
- **Cheap to rerun.** One command, a pinned tool version, a run short enough to use on every relevant change.
