# Hardware Empathy, Memory & Speed

- **Respect Footprint & Cycles:** Favor zero-copy data paths, static/compile-time sizing, fixed-width types, and cache/alignment awareness. Avoid dynamic heap allocation (`malloc`/`new`) and heap-allocating containers after startup.
- **Use the Hardware Properly:** Leverage DMA, hardware FIFOs, timers, and interrupts instead of wasteful CPU polling. Bound every hardware status wait with an explicit timeout.
- **No Recursion:** Never write recursive functions—keep call stacks deterministic and statically analyzable.
- **Size Stacks From Measurement:** Set task stack sizes from measured high-water marks plus a stated margin. Keep large buffers out of the stack: make them static or owned by a module.
- **Explicit Byte Order and Layout:** At wire, file, and register boundaries, serialize field by field with explicit endianness. Never `memcpy` a C struct onto the wire or rely on compiler padding; use packed structs only for register maps.
- **Alignment for DMA and Cache:** Align DMA buffers to the DMA and cache-line requirements of the part, and clean/invalidate the cache around transfers where the core has one.

## Review Checklist

- Is there any `malloc`, `new`, or heap-backed container after initialization?
- Is there any recursion, direct or indirect?
- Does every loop that waits on hardware have a timeout or an iteration bound?
- Is the CPU polling a flag where DMA, a FIFO, or an interrupt would do?
- Are stack sizes justified by measured high-water marks? Are there large local arrays?
- Are multi-byte fields at wire/file boundaries serialized with explicit endianness?
- Are DMA buffers aligned, and is cache maintenance done around each transfer?
- Are fixed-width types used for data with a defined size?

## See Also

- [boot.md](boot.md): allocation and setup happen before the scheduler starts.

- [architecture.md](architecture.md): keep DMA, FIFOs, and timers behind the HAL.
- [concurrency.md](concurrency.md): interrupts and DMA completion hand off to tasks.
- [reliability.md](reliability.md): what happens when a bounded wait times out.
- [report.md](report.md): Determinism and Footprint findings.
