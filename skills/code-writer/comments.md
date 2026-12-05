# Comments: Only When Absolutely Necessary

The default is no comment. Before writing one, try to remove the need for it by renaming, extracting a well-named function, or introducing a named constant.

## Allowed

A comment is allowed only when it records something the code cannot say:

- **Why** a non-obvious choice was made (a hardware erratum, a protocol quirk, a measured performance constraint).
- A workaround, with a reference to the bug or issue it works around.
- Required public API documentation when the project already uses it (e.g. `///` in C#, Doxygen headers).

## Forbidden

- Comments that restate the code or narrate steps.
- Section markers and banners.
- Commented-out code.
- History logs (`// changed by`, `// fixed X`). Version control holds history.

Removing forbidden comments is part of the deslop pass ([deslop.md](deslop.md)).

## See Also

- [deslop.md](deslop.md): redundant comments are one kind of slop.

- [readability.md](readability.md): the naming and extraction that make most comments unnecessary.
