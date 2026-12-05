# Always Deslop

Slop is code and text that looks busy but carries nothing: the residue of generating instead of thinking. Remove it from every change before you hand it off, in your own code and in the code you touch.

This file is the single list of what to remove. [refactoring.md](refactoring.md) and [comments.md](comments.md) point here.

## Code Slop

- **Redundant validators and defensive noise:** null checks, `try/catch`, and validation for cases the types, callers, or earlier guards already rule out.
- **Swallowed errors:** `catch` blocks that log and continue, or return a default that hides the failure.
- **Dead code:** unreachable branches; unused functions, types, constants, variables, and imports.
- **Orphan references:** config keys, flags, docs, tests, and build entries for code that no longer exists.
- **Speculative generality:** interfaces with one implementation, factories that build one thing, config options nobody sets, parameters nobody passes.
- **One-caller wrappers:** functions and classes that only forward a call and add a name but no behavior. Inline them.
- **Leftovers:** debug prints, commented-out code, TODOs you could just do.
- **Redundant conversions:** casting to the type it already is, copying data that is only read, re-checking a value just checked.
- **Inconsistent style:** code that does not match the conventions of the file around it.

## Text Slop

- Comments that restate the code ([comments.md](comments.md)).
- Docstrings that repeat the function name in a sentence.
- Log and error messages padded with filler ("Successfully completed the operation of...").
- Commit messages and reports that narrate effort instead of stating what changed.

## The Pass

Before verifying, reread the whole diff once with one question per line: does removing this change behavior or understanding? If not, delete it.

## See Also

- [comments.md](comments.md): the comment rules slop most often breaks.
- [refactoring.md](refactoring.md): subtracting dead code and one-caller wrappers.
- [verify.md](verify.md): the deslop pass runs before verification.
