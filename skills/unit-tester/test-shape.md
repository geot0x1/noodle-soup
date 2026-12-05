# Test Shape

A test is read far more often than it is written. Make the failure message alone explain what broke.

- **Name the case:** `<unit>_<scenario>_<expected result>`, e.g. `ring_buffer_push_when_full_returns_overflow`. Follow the project's naming convention if it has one.
- **Arrange, Act, Assert:** set up, do one thing, check the result. Separate the three with a blank line.
- **One behavior per test.** Several asserts are fine when they describe the same behavior.
- **Deterministic:** no real time, randomness, network, or shared state. Inject clocks, seeds, and fakes.
- **Independent:** tests run in any order and alone.
- **Readable data:** small literal inputs and named constants for expected values. No logic (loops, branches) in the test body; use a parameterized test instead.
- **Fast:** unit tests run in milliseconds. Anything slower belongs in an integration suite.

## See Also

- [test-doubles.md](test-doubles.md): injecting clocks, seeds, and fakes.

- [use-cases.md](use-cases.md): which case each test is named after.
- [lean-tests.md](lean-tests.md): what not to write.
- [prove-broken.md](prove-broken.md): reproductions follow the same shape.
