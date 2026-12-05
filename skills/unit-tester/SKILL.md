---
name: unit-tester
description: "Write or fix unit tests: prove the bug with a failing test, find the root cause, cover each use case, skip useless tests. For review without tests, use code-reviewer."
---

# Unit Tester

Tests exist to catch real breakage. Every test must protect a behavior someone relies on; every bug fix starts with a test that fails.

## Topics

| Topic | File |
|---|---|
| Reproduce the bug with a failing test first | [prove-broken.md](prove-broken.md) |
| Find the root cause before changing code | [root-cause.md](root-cause.md) |
| Cover each use case | [use-cases.md](use-cases.md) |
| Skip unnecessary tests | [lean-tests.md](lean-tests.md) |
| How a good test reads | [test-shape.md](test-shape.md) |
| Fakes, stubs, and mocks | [test-doubles.md](test-doubles.md) |

## When Fixing a Bug

1. Write a test that fails because of the bug ([prove-broken.md](prove-broken.md)).
2. Find the root cause ([root-cause.md](root-cause.md)).
3. Fix the root cause, not the symptom. The failing test now passes and no other test breaks.

## When a Test Fails

Decide whether the test or the code is wrong before changing either one ([root-cause.md](root-cause.md)). Never edit a test just to make it pass.

## When Adding Tests

1. List the use cases of the code under test ([use-cases.md](use-cases.md)).
2. Write one focused test per case ([test-shape.md](test-shape.md)), replacing slow or nondeterministic dependencies with doubles ([test-doubles.md](test-doubles.md)).
3. Drop every test that adds no protection ([lean-tests.md](lean-tests.md)).

## Report

Return: the use cases covered, the tests added or removed, the root cause of any bug, and the test run result with its output.
