# Hardware Test Plan

When only the target can prove a bug, write a plan the human can run without reading the code. The human kicks off the test; you never claim the result.

## The Plan Must State

1. **Claim:** the bug in one sentence and what the hardware should show if it is real.
2. **Setup:** board and revision, firmware build (commit, build config, flags), and connected equipment (debugger, logic analyzer, scope, power supply, serial adapter) with how each is wired.
3. **Instrumentation:** exactly what to add, if anything: a GPIO toggle at `file:line`, a log line, a breakpoint, a counter. Keep it minimal and say how it could change timing.
4. **Steps:** numbered, concrete actions: flash, power-cycle, send this input, wait this long, press this button.
5. **Expected if the bug is real:** the observable result: a log value, a scope trace shape, a reset, a hang, a wrong byte. Give numbers where possible.
6. **Expected if the bug is not real:** what the healthy result looks like, so the outcome is unambiguous.
7. **Repetitions:** how many runs, and the failure rate that confirms the bug. Intermittent bugs need enough runs to tell a rare failure from no failure.
8. **Stress to raise the odds:** if the bug is timing-dependent, how to make it more likely: higher interrupt rate, bus load, lower clock, temperature, brownout voltage.
9. **Data to send back:** logs, captures, screenshots, counters, and the reset reason.
10. **Safety:** anything that can damage hardware or harm a person (motors, high voltage, batteries), and how to put the system in a safe state.

## Rules

- One plan per bug. Keep it to what proves or disproves that bug.
- Prefer instrumentation that does not change timing (GPIO toggles, hardware trace) over logging in hot paths and ISRs.
- If the plan needs a scratch firmware change, give it as a small patch for a separate build, never on the production branch.

## Example

```
Bug: UART RX overrun drops bytes at 921600 baud because the ISR (uart_drv.c:142) copies byte by byte.

Setup: Board rev C, build abc1234 Release. USB-serial adapter on UART2 (PA2/PA3), logic analyzer CH0 = PA3 RX, CH1 = PB0.
Instrumentation: toggle PB0 at entry and exit of USART2_IRQHandler (uart_drv.c:140, :158).
Steps:
  1. Flash, power-cycle.
  2. Send a 4096-byte known pattern from the host at 921600 baud, 10 times.
  3. Read back the receive counter over the debug shell: `uart stats`.
If real: `overrun` > 0 and received bytes < 40960; PB0 high time > 10.8 µs (one byte time) at least once.
If not real: overrun = 0, 40960 bytes, PB0 high time well under 10.8 µs.
Repetitions: 10 runs; any overrun confirms.
Stress: also run with the SPI flash logging task enabled.
Send back: `uart stats` output, logic analyzer capture of the longest PB0 pulse.
Safety: none.
```

## See Also

- [verify.md](verify.md): give the best host evidence alongside the plan.
- [report.md](report.md): bugs awaiting hardware are reported as Needs hardware test.
