# Reuse Before You Write

- Search the codebase for code that already does the job, or most of it: helpers, utilities, base classes, types, constants. Search before writing anything new.
- Learn the project's conventions (naming, layout, error handling, test style) from the code around you and match them.
- Never write a second version of logic that already exists. Reuse it. If it almost fits, generalize it, then use it from both places.
- Prefer configuring or extending existing code over adding a new module next to it.
- Prefer removing code to adding it: if deleting or inlining something reaches the goal, do that instead of writing new code. Count concepts, not lines ([readability.md](readability.md)).

## See Also

- [refactoring.md](refactoring.md): merge duplicates and delete what reuse makes redundant.
- [alternatives.md](alternatives.md): reusing existing code is always one of the options.
- [readability.md](readability.md): match the names and shapes of the code you reuse.
