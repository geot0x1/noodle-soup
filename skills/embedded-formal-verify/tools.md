# Choose the Tool

Let the question choose the tool. Pick the one the repo's developers can install and run, and tell the user why.

## By question

| Question | Tool | Runs on |
|---|---|---|
| Can events happen in a bad order? (ISR vs task, crash vs write, retry vs timeout) | **TLA+ with TLC**, or Spin | A small model of the design |
| Does this function misbehave for any input? (overflow, out-of-bounds, null, bad index) | **CBMC** bounded model checker | The real C, with a harness |
| Must a contract hold at every size, not just up to a bound? | **Frama-C WP** with ACSL, or a proof assistant | The real C, with annotations |
| No verifier fits the language or toolchain | Property tests with generated inputs | The real code on the host |

Interleavings are the hard part of firmware, and tests cannot enumerate them. Default to TLA+ for ordering questions and CBMC for input questions.

## Notes per tool

**TLA+ / TLC.** Needs Java. Keep constants small or add a `CONSTRAINT`, since the state space grows fast. Write each rule as an `INVARIANT`. Write `Next` as a disjunction of named actions so counterexamples read as steps. Add an explicit end-state action, or TLC reports a deadlock on a valid final state. If the pstack `statechart` skill is installed, use it to read each result as its shortest bug path and to draw the state chart. Refer to it by name and copy none of its commands.

**CBMC.** Runs on the real C with a harness that supplies nondeterministic inputs and stubs the HAL.

```
cbmc harness.c driver.c --function harness --bounds-check --pointer-check --signed-overflow-check --unsigned-overflow-check --div-by-zero-check --unwinding-assert --unwind <N>
```

- `--unwinding-assert` is required. Without it a pass can mean the loop was cut short.
- Raise `<N>` to the real maximum loop bound, not to a convenient small number. Say the bound in the report.
- Its threading support is limited and it does not model ISR preemption. Do not use it for interleavings.
- Cross-compiled targets: verify the portable core on the host and stub registers behind the HAL. Architecture-specific intrinsics and inline assembly need a stub.

**Frama-C WP.** Use when a loop bound is not enough. Needs ACSL annotations on the code, which means editing production files. Put the annotations in a copy or get the user's approval first.

**Property tests.** Last resort. Say plainly that this samples the space and does not cover it.

## Platform

On Windows, CBMC and Frama-C are usually easier under WSL. State the install path you used, the tool version, and pin it in the project-local skill.

## Say why

One or two sentences: the question, the tool, and what it cannot answer. Example: "Ordering question across an ISR and a task, so TLA+. It models the design, not the compiled code, so each action is tied to a line."
