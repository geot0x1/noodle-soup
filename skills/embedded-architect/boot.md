# Boot & Startup

Startup runs once, before anything is supervised. A mistake here leaves the system in an undefined state with no watchdog and no scheduler to recover it. Keep it short, ordered, and explicit.

- **Fixed Init Order:** Run init in one documented sequence: reset reason → clocks and power → memory (RAM clear, `.data` copy, `.bss` zero) → watchdog → safe state for outputs → low-level drivers → higher-level modules → tasks → scheduler. Each step depends only on the steps before it.
- **Outputs Safe First:** Put actuators and outputs in their safe state before any driver or task can drive them ([reliability.md](reliability.md)).
- **Clocks Verified:** After configuring clocks and PLLs, wait for lock with a timeout and fall back to a known-good clock if it fails. Configure flash wait states before raising the clock.
- **Watchdog Early:** Start the watchdog as soon as clocks are stable, so a hang during init still resets the system.
- **Initialize Once, Then Run:** All allocation, queue and task creation, and peripheral setup happens before the scheduler starts. Nothing after that point allocates or creates RTOS objects.
- **Pre-Scheduler Rules:** Code that runs before the scheduler must not block on RTOS primitives or rely on tick-based delays; use busy-waits with timeouts or hardware timers.
- **Check Every Init Result:** Each init step returns a status. A failed step enters the safe state and reports the failure instead of continuing.

## Review Checklist

- Is the init order documented and does the code follow it?
- Are outputs put in their safe state before any driver or task could drive them?
- Are PLL/clock locks waited on with a timeout and a fallback?
- Is the watchdog started before the longest or riskiest init steps?
- Does anything allocate or create RTOS objects after the scheduler starts?
- Does any pre-scheduler code call blocking RTOS APIs or tick delays?
- Is every init function's return status checked?

## See Also

- [reliability.md](reliability.md): reset reason, watchdog supervision, safe state.
- [hardware.md](hardware.md): no heap after startup, stack sizing.
- [concurrency.md](concurrency.md): which RTOS calls are safe in which context.
- [report.md](report.md): boot findings are Safety or Determinism findings.
