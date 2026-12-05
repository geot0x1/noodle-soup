# Find the Root Cause Before You Touch It

A symptom is where the failure shows up. The root cause is the first place the code does something wrong. Fix the root cause.

## Find It

1. Start from the failing test ([prove-broken.md](prove-broken.md)).
2. Trace the wrong value backwards to where it was first produced. Check inputs, state, and assumptions at each step.
3. Ask "why?" until the answer is a line of code or a wrong assumption, not another symptom.
4. Check for siblings: other callers or code paths with the same mistake.

Do not fix by adding a special case, clamp, retry, or `null` check at the symptom unless the cause truly lies outside the code you own, and say so if it does.

## When a Test Fails: Test or Code?

**When a test fails:** check both the test and the code before changing either. Is the test asserting the intended behavior with correct setup and expected values? Does the code meet that contract? Change the test only when the test is wrong; if the intended behavior is unclear, ask the human.

Check:

- **Is the test right?** Does it assert the documented or intended behavior? Is its setup, input, or expected value wrong? Is it relying on timing, order, or shared state?
- **Is the code right?** Does it meet the contract the test asserts? Did a recent change alter behavior on purpose or by accident?

State the conclusion and the evidence.

## See Also

- [prove-broken.md](prove-broken.md): the failing test that starts the search.
- [use-cases.md](use-cases.md): add a test for each sibling bug you find.
