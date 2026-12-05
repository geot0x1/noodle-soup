# Cover Each Use Case

Test what the code is for, not how it is written. Every behavior a caller relies on has a test.

## List the Use Cases

Read the public interface, its callers, and its documentation. For each function or module, list:

- **Normal cases:** each distinct thing a caller uses it for.
- **Boundaries:** empty, zero, one, maximum, just over maximum, first/last element.
- **Invalid input:** wrong type, out of range, null, malformed data.
- **Failure paths:** each error the code reports or handles (timeout, I/O failure, full buffer).
- **State transitions:** each valid transition, and rejected invalid ones, for stateful code.

## Cover Them

- One test per use case. A test name states the case.
- Cover distinct behaviors, not every input. Pick one representative per equivalence class plus its boundaries.
- Test through the public interface. Inject fakes for hardware, time, network, and storage.
- Use coverage tools to find untested branches, then ask which use case each one belongs to. Coverage is a hint, not the goal.

## See Also

- [test-doubles.md](test-doubles.md): fakes that script failures for failure-path cases.

- [lean-tests.md](lean-tests.md): one case, one test, no duplicates.
- [test-shape.md](test-shape.md): naming tests after their case.
- [root-cause.md](root-cause.md): bugs reveal use cases that were missing.
