# Prove It's Broken Before You Touch It

Do not change production code until a test shows the problem.

1. **Reproduce first.** Write the smallest test that triggers the reported behavior through the public interface.
2. **Watch it fail.** Run it against the unchanged code. It must fail, and fail for the reason in the bug report, not because of a typo, missing setup, or a compile error.
3. **Assert the correct behavior.** The test states what *should* happen, so it passes once the bug is fixed and keeps guarding against regression.
4. **Then fix.** Only now change the code. The test turns green; nothing else turns red.

## Example

Bug report: "Pushing into a full ring buffer overwrites the oldest item instead of returning an overflow error."

```c
void test_ring_buffer_push_when_full_returns_overflow(void)
{
    RingBuffer buffer;
    ring_buffer_init(&buffer, 2);
    ring_buffer_push(&buffer, 10);
    ring_buffer_push(&buffer, 20);

    RingBufferStatus status = ring_buffer_push(&buffer, 30);

    TEST_ASSERT_EQUAL(RING_BUFFER_OVERFLOW, status);
    TEST_ASSERT_EQUAL(10, ring_buffer_peek_oldest(&buffer));
}
```

Run it on the unchanged code: it fails because `status` is `RING_BUFFER_OK` and the oldest item is `20`. That is the reported bug, so the reproduction is valid. Now find the root cause and fix it.

If you cannot make a test fail, you have not found the bug yet. Do not guess a fix. Report what you tried and what you observed.

A test that passed before the fix proves nothing about the fix.

## See Also

- [root-cause.md](root-cause.md): the failing test is your probe for finding the cause.
- [test-shape.md](test-shape.md): keep the reproduction small and readable.
