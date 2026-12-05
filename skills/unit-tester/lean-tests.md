# Avoid Unnecessary Tests

Every test costs reading time, run time, and maintenance. Keep only tests that would catch a real break.

## Do Not Write

- **Duplicates:** two tests that fail for the same reason. Keep the clearer one.
- **Trivial code tests:** getters, setters, constructors that only assign, constants.
- **Framework and library tests:** behavior of the language, standard library, or third-party code.
- **Implementation tests:** asserting private calls, call order, or internal structure that can change without changing behavior.
- **Mock echoes:** tests that only check a mock returned what it was told to.
- **Coverage padding:** tests written to raise a percentage without asserting meaningful behavior.

## The Test

For each test ask: what realistic change to the code would make this test fail, and would that change be a bug? If the answer is "none" or "a harmless refactor", delete the test.

## See Also

- [use-cases.md](use-cases.md): what each remaining test must cover.
- [test-shape.md](test-shape.md): one behavior per test keeps duplicates visible.
