# Boot & Startup

Check startup code, RTOS port and board configuration before assuming which clocks, interrupts or watchdogs are active.

- **Init order:** Document target dependencies from reset through runtime initialization, drivers and scheduler or main loop. Capture reset flags before clearing them.
- **Outputs Safe First:** Put actuators and outputs in their safe state before any driver or task can drive them ([reliability.md](reliability.md)).
- **Clocks Verified:** After configuring clocks and PLLs, wait for lock with a timeout and fall back to a known-good clock if it fails. Configure flash wait states before raising the clock.
- **Watchdog:** Account for an already running watchdog. Enable supervision early and verify the worst-case startup time against its deadline.
- **Resources:** Preallocate application resources before scheduler start. Defer peripheral work requiring RTOS services to a task.
- **Before scheduling:** Avoid blocking RTOS calls and scheduler delays. Bound hardware waits with a time source that advances throughout the wait.
- **FreeRTOS on Cortex-M:** Early kernel calls can leave interrupts masked until scheduler start. Check the port, interrupt priorities and HAL time source. If masking stops the tick, finish tick-dependent work before those calls or defer it to a task.
- **Never Wait on the Outside World:** Boot never waits on a link, server, or peer ([services.md](services.md)).
- **Failures:** Check every init result. Enter a safe state on required failures. Continue only when safe without the failed component. Report degradation and disable dependents. Never auto-format storage.

## Review Checklist

- Is the init order documented and does the code follow it?
- Are outputs put in their safe state before any driver or task could drive them?
- Are PLL/clock locks waited on with a timeout and a fallback?
- Is the watchdog started before the longest or riskiest init steps?
- Are application resources preallocated before scheduler start?
- Can pre-scheduler code block on the RTOS?
- Can interrupt masking stall a timeout clock?
- Can boot wait on a link, server, or peer?
- Is every init status checked, and does each failure take its required or degradable path?

## See Also

- [reliability.md](reliability.md): reset reason, watchdog supervision, safe state.
- [hardware.md](hardware.md): no heap after startup, stack sizing.
- [concurrency.md](concurrency.md) covers RTOS calling contexts.
- [report.md](report.md) classifies boot findings.
