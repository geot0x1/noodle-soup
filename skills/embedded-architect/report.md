# Review Report

One report, most severe first. Every finding has an exact `file:line` and a suggested fix.

## Severity

1. **Safety:** wrong init order, outputs not safe at boot, races, deadlocks, ISR blocking or over the ISR limits, missing timeouts, unhandled faults, no safe state, ignored errors.
2. **Determinism:** heap use after startup, recursion, unbounded loops, unmeasured stack sizes, boot waiting on an external event.
3. **Architecture:** concrete-driver coupling, vendor/RTOS headers above the HAL, core logic that cannot run in host tests, service internals leaking to callers.
4. **Footprint:** wasted RAM, flash, or cycles; polling where hardware would do the work.

## Format

```
## Verdict: Approve | Request changes

## Findings
- [Safety] file:line — problem — suggested fix
- [Determinism] file:line — problem — suggested fix
- [Architecture] file:line — problem — suggested fix
- [Footprint] file:line — problem — suggested fix

## ISRs
| ISR | CC | Loops | Lines | Non-ISR-safe calls | Within limits |
```

Keep each finding to one or two lines. If a checklist area could not be checked (no source for a driver, no stack measurements), say so.

## See Also

- [architecture.md](architecture.md), [services.md](services.md), [hardware.md](hardware.md), [concurrency.md](concurrency.md), [reliability.md](reliability.md), [boot.md](boot.md): the checklists that produce the findings.
