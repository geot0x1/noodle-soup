# Concurrency & Real-Time Determinism

- **Tiny ISRs:** Do the absolute minimum in interrupt context (capture register/flag, push to ring buffer or notify task, exit). Never block, allocate, or perform heavy processing inside an ISR.
- **Deadlock-Free by Design:** Enforce strict lock ordering, keep critical sections brief, prefer message-passing/lock-free SPSC queues over shared mutable state, and use mutexes with priority inheritance when sharing resources.
- **Explicit Ownership:** Every buffer, peripheral handle, and shared variable must have unambiguous thread/ISR ownership and proper `volatile`/atomic semantics.
- **`volatile` Is Not Synchronization:** Use `volatile` only for memory-mapped registers and flags written by an ISR and read by a task. Use atomics, critical sections, or RTOS primitives when ordering or read-modify-write matters.
- **No Torn Accesses:** A value wider than the CPU's native access (e.g. a 64-bit counter on a 32-bit MCU), or any read-modify-write, shared with an ISR or another task must be accessed atomically or inside a critical section.

## ISR Complexity Limits

Interrupt handlers have stricter limits than other functions:

| Metric | Limit |
|---|---|
| Cyclomatic complexity | ≤ 3 |
| Loops | none, except a FIFO drain bounded by the hardware FIFO depth |
| Calls | only `FromISR` RTOS APIs, register access, and lock-free queue push |
| Length | ≤ 15 lines |

Everything else follows the project's normal function limits. Move work over these limits into a task woken by the ISR.

## Review Checklist

- Does every ISR stay within the limits above?
- Does any ISR block, allocate, print/log, or call a non-`FromISR` RTOS API?
- Is every lock acquired in the same documented order on every path?
- Is any critical section longer than a few instructions, or does it call a function that may block?
- Does every shared variable have one documented owner and correct `volatile`/atomic handling?
- Are any wide or read-modify-write accesses shared between ISR and task without protection?
- Do mutexes used across priorities have priority inheritance enabled?

## See Also

- [hardware.md](hardware.md): bounded waits and interrupt-driven I/O.
- [architecture.md](architecture.md): keep RTOS primitives out of host-testable core logic.
- [reliability.md](reliability.md): watchdog supervision of every task.
- [report.md](report.md): Safety and Determinism findings.
