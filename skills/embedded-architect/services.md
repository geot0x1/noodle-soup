# Services & Caller-Facing APIs

A service hides resource management behind a public API. Callers never sequence internal steps.

- **Boundary Only When Earned:** A module gets a public header only if it owns state, hides a dependency, or enforces a rule. Otherwise it stays `static` in one file. No generic service framework.
- **Representation:** Use direct calls for fixed hardware and explicit objects for multiple instances (`manager_poll(&manager, &status)`). Follow [architecture.md](architecture.md) for binding.
- **Parameters:** Choose one C signature. Use `network_init()` for a fixed device or `network_init(&gsm)` when the caller provides a device that outlives the service.
- **Call direction:** Protocol adapter calls application policy (timing), which calls the board module (mapping and interlocks), which calls the chip driver (sequencing and conversion).
- **Header Contract:** Public header in `include/`, private files beside the source. Each public function states caller context, blocking bound, pointer ownership, units, failure state, and what a repeat call does.
- **Async start:** Validate inputs and report local failures immediately. Guard all start paths against duplicates. Publish readiness separately. Bound retries and report exhaustion.
- **Ownership:** Identify one owner, such as a polling loop or task. Serialize shared access. Document when settings become durable, when they take effect and what happens if either step fails.
- **Status:** Copy a consistent snapshot under synchronization when shared. Separate commanded state, actual state and last measurement with validity. Document callback argument lifetimes.
- **Real Reasons:** A refusal carries the reason from the guard that refused, never one inferred afterwards from other state.

## Review Checklist

- Does every public header own state, hide a dependency, or enforce a rule?
- Is each operation table justified by runtime selection, alternate implementations or tests?
- Must a caller order the service's internal steps or include its private headers?
- Can startup wait on a peer or start the same resource twice?
- Can readers see torn state or retain borrowed data past its lifetime?
- Can two instances of an explicit object share hidden static state?

## See Also

- [architecture.md](architecture.md): injected interfaces and include boundaries.
- [concurrency.md](concurrency.md): owner tasks, queues, and locks behind status copies.
- [boot.md](boot.md): where start calls run in the init order.
