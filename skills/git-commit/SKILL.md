---
name: git-commit
description: Create Git commits when the user asks to commit changes. When splitting changes, make each commit a coherent step that leaves the repository working.
disable-model-invocation: true
---

# Git Commit

Follow the user's requested commit scope and grouping. When grouping is left to you, split changes only when each commit has a clear purpose and leaves the repository in a working state.

- Keep interdependent changes in the same commit. For example, include a breaking API rename and its required caller updates together.
- A later commit may build on an earlier one if the earlier commit is already complete and valid on its own. For example, a compatible helper can land before a feature that uses it.
- Review the staged diff for each commit. When practical, run relevant checks against the staged state, since unstaged changes can hide a broken intermediate state.
- If a proposed commit needs a later commit to build or behave correctly, regroup the dependent changes before committing.
