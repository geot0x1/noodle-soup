# Verify and Ship

## 1. Prove Behavior on the Real Artifact

"It compiles" proves nothing. Prove the behavior on the thing that ships:

- Run the existing tests, and add or update tests for new behavior.
- Exercise the real artifact: run the binary, call the endpoint, flash the board, open the UI. Compare its output before and after for a refactor.
- **When a test fails:** check both the test and the code before changing either. Is the test asserting the intended behavior with correct setup and expected values? Does the code meet that contract? Change the test only when the test is wrong; if the intended behavior is unclear, ask the human.

## 2. Confirm the Change Is Worth Keeping

Reread the diff as a reviewer and ask:

- Is the result clearly simpler or more correct than what was there?
- Did the diff shrink the code, or grow it only as much as the new behavior requires?
- Are there unclear names, long functions, duplicated logic, or stray comments left?

If the change does not pay for itself, revert it.

## 3. Small Ordered Commits (When Asked)

Do this only when the human asks you to commit or to prepare a merge request. Otherwise leave the changes uncommitted and describe them in the report in the order below.

When committing, rewrite history into small commits that each build and pass tests, in this order:

1. Subtractions: deletions and collapses.
2. Pure moves and renames.
3. Reshaping.
4. New behavior.

Each commit does one thing and says what it does. Only rewrite history on your own unpublished branch.

## See Also

- [deslop.md](deslop.md): the pass that runs before verification.

- [refactoring.md](refactoring.md): the subtract, move, reshape steps the commit order follows.
- [readability.md](readability.md) and [comments.md](comments.md): the checklist for rereading the diff.
- [alternatives.md](alternatives.md): the recommended option the result should match.
