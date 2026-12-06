# Choose the Target

A good target is a promise the code makes, where breaking it harms users or hardware and tests rarely reach the case that breaks it. Choose the strongest such target in the repo, not the easiest to verify. Answer from the code. Ask the user only what you cannot observe.

## Candidates, strongest first

| Target | Property to state | Typical tool |
|---|---|---|
| ISR and task sharing data | No lost update, no torn read, no use of a half-written value | TLA+ or Spin model |
| Lock and queue use across tasks | No deadlock, no priority-inversion stall, bounded blocking | TLA+ model |
| State machine (connection, power, OTA, motor) | Every state reachable-safe, no illegal transition, always able to reach the safe state | TLA+ model |
| Power-loss recovery (flash, NVS, journal, OTA swap) | After a crash at any step, boot finds a valid image or record | TLA+ model with a crash action |
| Ring buffer, pool allocator, queue | No overflow, no double free, indices stay in range, full and empty are distinct | CBMC or Frama-C on the real code |
| Protocol parser, framing, CRC input | No out-of-bounds read or write for any byte sequence up to N | CBMC on the real code |
| Fixed-point and timer math | No overflow, no division by zero, no wrap error at the tick rollover | CBMC or Frama-C on the real code |
| Safety interlock | The output is never enabled while a precondition is false | CBMC on the real code, or a model |

## Pick by

1. **Harm.** What happens on the device, to the user, or to the hardware if it breaks.
2. **Test reach.** Races, rare orderings, crash-at-step-k, and large input spaces are out of reach of unit tests. Pick those first.
3. **Stability.** Prefer code that will stay put. A target that changes weekly makes the verify skill rot.
4. **Tractability.** The state space or loop bound must fit the tool. If it does not, narrow the property before narrowing the claim.

## State it

Write two plain sentences before touching any tool:

- **Property:** what must always hold, in the code's nouns ("`rx_head` never passes `rx_tail` without `overrun` set").
- **Harm:** what breaks if it does not hold.

If you cannot write both, the target is not ready.
