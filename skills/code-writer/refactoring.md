# Refactoring

A refactor changes shape, never behavior. If the target shape needs a behavior, contract, or public interface change, it is a redesign: name it and route it to Feature.

## 1. Define the Target Shape

State in one or two sentences what the code should look like when you are done. The smallest change that reaches that shape ships. Anything beyond it is a separate change.

When the realistic target shapes really differ, present them with their tradeoffs and a recommendation per [alternatives.md](alternatives.md) before changing code.

## 2. Subtract Before You Add

Remove before introducing the new shape. Each removal shrinks what the new shape has to accommodate.

Run the code slop list in [deslop.md](deslop.md) over the code you are reshaping: dead code, one-caller wrappers, redundant validators, orphan references, and the rest.

No code is the best code. Prefer removing code to adding it: prefer deleting to rewriting, and rewriting to adding.

## 3. Reshape

- Split god functions and god files into focused units with clear names.
- Merge duplicated logic into one shared function.
- Move code to the module where it belongs; fix dependencies that point the wrong way (core logic must not depend on frameworks, I/O, or hardware).

Keep the scope to the code the task touches and what it directly depends on. Do not rewrite unrelated parts of the codebase.

## 4. Prove It Is Unchanged

Follow [verify.md](verify.md). A refactor is done only when behavior is proven identical on the real artifact.

## See Also

- [alternatives.md](alternatives.md): choose the target shape before changing code.
- [reuse.md](reuse.md): find the existing code to merge into.
- [readability.md](readability.md): the standard the reshaped code must meet.
- [deslop.md](deslop.md): the full list of what to remove while subtracting.
- [comments.md](comments.md): which comments are allowed to stay.
- [verify.md](verify.md): prove behavior is unchanged and order the commits.
