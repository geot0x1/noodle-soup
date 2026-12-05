# Fakes, Stubs & Mocks

Replace a dependency only when the real one is slow, nondeterministic, or unavailable in a unit test: hardware, time, network, storage, randomness, other services. Use the real code for everything else, including your own pure modules.

## Pick the Simplest Double

| Double | What it does | Use it when |
|---|---|---|
| **Stub** | Returns fixed values | The test only needs the dependency to answer |
| **Fake** | A small working implementation (in-memory store, fake clock, fake UART) | The test needs realistic behavior across several calls |
| **Mock** | Records calls and checks them | The call itself is the behavior under test (a command sent, a byte written, an alarm raised) |

Prefer a hand-written fake over a mocking library: it is plain code, readable, reusable across tests, and breaks loudly when the interface changes. Use a mocking library only when the project already uses one and a fake would be large.

## Rules

- **Double the interface, not the implementation.** Inject doubles through the same port production code uses. If there is no port to inject through, that is a design problem; see code-writer or embedded-architect.
- **Assert outcomes, not calls,** unless the call is the outcome. Checking that a mock was called with exactly the arguments you configured is a mock echo ([lean-tests.md](lean-tests.md)).
- **Keep doubles honest.** A fake must follow the real contract: same errors, same limits, same units. A fake that never fails hides failure-path bugs.
- **Control time.** Inject a clock or tick source; never sleep in a unit test.

## Firmware

- Fake the HAL port (UART, SPI, I2C, GPIO), not the vendor driver or registers.
- A fake peripheral records what was written and serves scripted reads and errors (NAK, timeout, overrun), so failure paths get tested.
- Fake the RTOS behind a thin port (queue, notify, delay) or test the logic as a plain function that the task loop calls.
- Run ISR logic as a normal function in the test; the ISR itself stays a thin wrapper.

## See Also

- [use-cases.md](use-cases.md): fakes make failure-path use cases testable.
- [lean-tests.md](lean-tests.md): mock echoes and implementation tests to avoid.
- [test-shape.md](test-shape.md): deterministic, independent tests.
