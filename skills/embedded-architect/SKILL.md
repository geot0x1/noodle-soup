---
name: embedded-architect
description: "Design, refactor, or audit C/C++ and RTOS firmware architecture, including HAL boundaries, driver interfaces, service APIs, ISR and task ownership, boot, watchdogs, and fault handling. For investigation of a specific suspected defect, start with bug-verifier."
---

# Embedded Systems Software Architect

Keep firmware modular, resource-aware and host-testable.

## Topics

Read only relevant topics. For a full audit, check all topics.

| Topic | File |
|---|---|
| Interfaces, HAL, host-testable core | [architecture.md](architecture.md) |
| Service boundaries, public headers, caller-facing APIs | [services.md](services.md) |
| Memory, speed, stack, byte order, DMA | [hardware.md](hardware.md) |
| ISRs, locks, ownership, atomics | [concurrency.md](concurrency.md) |
| Watchdog, faults, error recovery, safe state | [reliability.md](reliability.md) |
| Init order, clocks, pre-scheduler rules | [boot.md](boot.md) |
| Review findings and severity | [report.md](report.md) |

## When Designing or Refactoring

1. Define boundaries and ownership. Sketch the caller before designing a service.
2. If the realistic options differ in behavior, interfaces, footprint, or effort, present them: two to four alternatives (always including the smallest change), the tradeoffs of each in footprint, cycles, determinism, testability, and coupling, and a recommendation with the reason. Wait for the choice. If only one option is sensible, state it in one line and proceed.
3. Write minimal, self-documenting modules. Apply the relevant checklists.
4. Define timeouts, error reporting and safe states.
5. Document startup dependencies and scheduler assumptions.

## When Reviewing

1. Apply the selected checklists to the code in scope.
2. Check in-scope ISRs against the limits in [concurrency.md](concurrency.md).
3. Report in the format of [report.md](report.md), citing exact `file:line` locations and proposing clean interface-driven fixes.
