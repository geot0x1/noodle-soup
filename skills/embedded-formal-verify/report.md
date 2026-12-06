# Hand-Off Report

Written for the firmware owner, who must trust the result without learning the verification language.

## Format

1. **Verified.** The property and the harm, one plain sentence each.
2. **Tool and why.** One or two sentences.
3. **Result.** Pass, or each break with its counterexample as a numbered sequence in the code's words, with `file:line` per step, and whether you replayed it on the real code.
4. **Bounds and assumptions.** What the pass covers. Mark the assumptions only hardware can confirm.
5. **Not covered.** What the check leaves out.
6. **Proof the check can fail.** The broken variants you tried and what each produced.
7. **Run it.** The command, the tool version, the runtime, and the path to the project-local skill you left.
8. **Next target.** Only if you found a close one.

## Rules

- Say "no counterexample up to bound N", not "proved", for bounded checks.
- Report each break with the rule it broke and what the user must decide. Do not fix product code unless asked.
- If a counterexample is unreplayed, say so and mark it unconfirmed.
- Point to `embedded-architect` for the fix design and `unit-tester` for the regression test.
