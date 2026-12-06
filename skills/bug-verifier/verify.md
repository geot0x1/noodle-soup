# Verify Before You Report

A bug is verified when you can show the input or condition, the path through the code, and the wrong result. Use the strongest evidence you can produce on the host.

## Evidence, Strongest First

1. **Failing test:** a unit or integration test that fails on the current code for the reason you claim. Keep it in scratch unless the human asks to add it.
2. **Reproduction:** a script, harness, or command that shows the wrong output or crash.
3. **Tool output:** a sanitizer (ASan, UBSan, TSan), static analyzer, or compiler warning that points at the exact line and matches your claim.
4. **Trace:** a step-by-step walk through the code with concrete values, from a reachable input to the wrong result. Every step cites `file:line`. Use this only when 1–3 are not possible on the host.

A trace that needs an assumption you did not check ("if the caller passes null...") is not verification. Check the callers.

## Reachability

A bug only counts if real inputs can reach it. Show at least one real caller, configuration, or external input that triggers the path.

## When Host Evidence Is Not Enough

Timing, interrupt interleaving, DMA and cache behavior, peripheral quirks, power and brownout, and real sensor or RF input usually cannot be proven on the host. Give the best host evidence you have (often a trace or a test against a fake), then write a hardware test plan ([hardware-test.md](hardware-test.md)).

## See Also

- [false-positives.md](false-positives.md): disprove first, then verify.
- [hardware-test.md](hardware-test.md): when only the target can prove it.
- [report.md](report.md): how each evidence level is shown.
