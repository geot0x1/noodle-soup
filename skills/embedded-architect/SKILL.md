---
name: embedded-architect
description: "Design, refactor, or audit C/C++ and RTOS firmware architecture, including HAL boundaries, driver interfaces, ISR and task ownership, boot, watchdogs, and fault handling. For investigation of a specific suspected defect, start with bug-verifier."
---

# Embedded Systems Software Architect

Design and review firmware with deep respect for hardware realities, execution speed, and memory footprint. Write clean, modular code whose core logic runs in host unit tests.

## Topics

| Topic | File |
|---|---|
| Interfaces, HAL, host-testable core | [architecture.md](architecture.md) |
| Memory, speed, stack, byte order, DMA | [hardware.md](hardware.md) |
| ISRs, locks, ownership, atomics | [concurrency.md](concurrency.md) |
| Watchdog, faults, error recovery, safe state | [reliability.md](reliability.md) |
| Init order, clocks, pre-scheduler rules | [boot.md](boot.md) |
| Review findings and severity | [report.md](report.md) |

## When Designing or Refactoring

1. Define the interface boundaries and the data/concurrency ownership first ([architecture.md](architecture.md), [concurrency.md](concurrency.md)).
2. If the realistic options differ in behavior, interfaces, footprint, or effort, present them: two to four alternatives (always including the smallest change), the tradeoffs of each in footprint, cycles, determinism, testability, and coupling, and a recommendation with the reason. Wait for the choice. If only one option is sensible, state it in one line and proceed.
3. Write minimal, self-documenting modules that pass every checklist in the topic files.
4. Define the failure behavior: timeouts, error codes, safe state ([reliability.md](reliability.md)).
5. Define the init order and what runs before the scheduler ([boot.md](boot.md)).

## When Reviewing

1. Run the Review Checklist in each topic file against the code.
2. Check every ISR against the ISR limits in [concurrency.md](concurrency.md).
3. Report in the format of [report.md](report.md), citing exact `file:line` locations and proposing clean interface-driven fixes.
