# Rule Out False Positives

Try to prove yourself wrong before trying to prove the bug. A false report costs the human more time than a missed nit.

## Check Before Claiming

- **Guards upstream:** is the bad value already rejected by a caller, a type, or an earlier check?
- **Invariants:** does the design guarantee the condition never happens (single writer, init order, fixed sizes)?
- **Context:** for concurrency claims, can the two contexts really run at the same time? Check priorities, critical sections, interrupt masking, and which core runs what.
- **Configuration:** is the path compiled in for the shipped build (`#ifdef`, feature flags, config values)?
- **Intent:** is the "wrong" behavior documented or tested as intended? If so, it is a design question, not a bug.
- **Blocking vs deadlock:** a task blocked waiting for an event is not a deadlock unless nothing can ever deliver the event.

## Verdict for Each Suspicion

- **Disproved:** drop it. Mention it only if the human asked about it.
- **Unclear intent:** report it as a question, not a bug.
- **Survives:** move on to [verify.md](verify.md).

## See Also

- [verify.md](verify.md): what counts as proof once a suspicion survives.
- [report.md](report.md): where questions and disproved items go.
