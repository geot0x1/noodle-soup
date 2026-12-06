# Model the Code Faithfully

A model that does not match the code verifies nothing. Every part of the model or harness points to code a reviewer can open, and names come from this repo.

## Atomicity

The indivisible steps in the model are the indivisible steps in the code. Be precise about what the hardware guarantees.

- A 32-bit aligned load or store on a 32-bit core is one step. A 64-bit access, a read-modify-write (`x++`, `x |= m`), and a struct copy are several.
- `volatile` does not make an access atomic and does not order it against other accesses.
- For each critical section, identify which ISRs the configured mask excludes and whether another core or DMA can access the same state. Combine steps only when doing so preserves every interleaving and intermediate state that matters to the property.
- Compiler and CPU reordering is invisible to the model. If correctness depends on ordering, name the barrier or atomic in the code, and record it as an assumption.

## TLA+ patterns

- One variable per shared object. One process or action per task and per ISR.
- Give each ISR action a guard that reflects its trigger, priority, and the current mask. If a power-fail ISR can preempt a task between its fault check and its valve-enable write, model the check and write as separate actions. Let the ISR latch the fault and disable the valve between them, then let the task resume at the write.
- Model each load and store in the code as its own action when it is not atomic. Use a program counter per task (`pc[task]`), with labels that name the source line.
- Model a crash as an action enabled at every step of a write sequence. After it, reset volatile state and keep persistent state, then run the boot path. This is how power-loss recovery is checked.
- Model a timeout or a lost message as an action that may fire at any time.
- Model blocking with `await`-style guards: an action is enabled only when the lock is free or the queue is non-empty.

## CBMC harness patterns

```c
int nondet_int(void);
unsigned char nondet_uchar(void);

void harness(void)
{
    uint8_t frame[MAX_FRAME];
    size_t length = nondet_uchar();
    __CPROVER_assume(length <= MAX_FRAME);
    for (size_t i = 0; i < length; ++i)
    {
        frame[i] = nondet_uchar();
    }
    parse_frame(frame, length);
}
```

- Use `__CPROVER_assume` only for a precondition the real caller guarantees. Cite the caller. An over-strong assume hides bugs.
- Add `assert` for the property at the point it must hold.
- Stub each HAL call with a function that returns a nondeterministic value inside its real range, including error returns.
- Drive a stateful module with a nondeterministic sequence of calls, bounded by a loop, and assert the invariant after each.

## Assumptions to write down

List every assumption the check rests on, and mark which ones only hardware can confirm: single core, aligned access, interrupt priorities, no nested interrupts, the flash write granularity, the maximum time between two events. Each one goes in the project-local skill.

## Counterexamples

Tell each counterexample as a short numbered sequence in the code's words, with a `file:line` per step. Then replay it against the real code as a host test, or as a hardware plan when timing or peripherals are involved. If the replay does not fail, treat the model as wrong until you prove otherwise.
