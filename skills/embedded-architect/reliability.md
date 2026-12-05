# Reliability & Fault Handling

- **Supervised Watchdog:** Feed the hardware watchdog from one supervisor that checks every task has reported progress within its deadline. Never feed it from an ISR, a timer callback, or inside a loop that may hang.
- **Fault Capture:** Fault handlers (HardFault, bus/usage fault, panic) save the fault registers, program counter, and reset reason to memory that survives reset, then reset. Report the record on the next boot.
- **Peripheral Error Recovery:** Every driver detects and recovers from its peripheral's failure modes: bus lockup (I2C stuck low), NAK, overrun, framing errors, and timeouts. Recovery is bounded: after N retries, report the error upward instead of retrying forever.
- **Safe State:** Define the safe state for actuators and outputs (motors off, valves closed, outputs low) and enter it on any fatal error before resetting.
- **Brownout and Reset Reason:** Enable brownout detection, read the reset reason at boot, and act on it (log it, count repeated watchdog resets, enter safe mode after too many).
- **Errors Are Values:** Drivers and modules return explicit status codes. Never ignore a returned status; handle it or pass it up.

## Review Checklist

- Is the watchdog fed only by a supervisor that checks every task's progress?
- Does the fault handler preserve diagnostic state across reset?
- Does each driver handle its peripheral's error flags, and is recovery bounded?
- Is there a defined safe state, and is it entered on fatal errors?
- Is the reset reason read and acted on at boot?
- Is any returned status code ignored?

## See Also

- [boot.md](boot.md): where the watchdog, reset reason, and safe state are set up.

- [concurrency.md](concurrency.md): tasks report progress to the watchdog supervisor.
- [hardware.md](hardware.md): bounded waits that produce the timeouts handled here.
- [architecture.md](architecture.md): interfaces return the status codes used for recovery.
- [report.md](report.md): reliability gaps are Safety findings.
