# noodle-soup

A collection of plain Agent Skills and recipes. Each skill lives in its own folder as `skills/<name>/SKILL.md`, so any agent that reads Agent Skills can use it.

## Install

```bash
npx skills add <owner>/noodle-soup
```

The CLI lists every skill in this repo. Pick the skills you want, then pick your agents (Claude Code, Cursor, Codex, ...). Install one skill directly with:

```bash
npx skills add <owner>/noodle-soup --skill embedded-architect
```

## Skills

| Skill | Use it when | Depends on |
|---|---|---|
| [bug-verifier](skills/bug-verifier/SKILL.md) | Hunting bugs: verify each before reporting, with a hardware test plan the human runs when only the target can prove it | — |
| [code-reviewer](skills/code-reviewer/SKILL.md) | Reviewing readability, complexity, possible breakage, and whether each commit leaves the repository a little better | — |
| [code-writer](skills/code-writer/SKILL.md) | Writing or refactoring code: reuses existing code, reorganizes what it touches, no comments unless truly necessary | — |
| [embedded-architect](skills/embedded-architect/SKILL.md) | Designing, implementing, refactoring or auditing firmware architecture, HALs, drivers, service APIs and concurrency in C/C++/RTOS | — |
| [embedded-formal-verify](skills/embedded-formal-verify/SKILL.md) | Formally verifying a critical firmware property (ISR/task races, state machines, parsers, power-loss recovery) with TLA+ or CBMC, and leaving a project-local recheck skill | bug-verifier (hardware test plans) |
| [git-commit](skills/git-commit/SKILL.md) | Creating commits that each leave the repository working | — |
| [unit-tester](skills/unit-tester/SKILL.md) | Writing or fixing unit tests: prove the bug with a failing test, find the root cause, cover each use case, skip unnecessary tests | — |

## Adding a skill

1. Create `skills/<name>/SKILL.md`.
2. Start it with frontmatter:
   ```yaml
   ---
   name: <name>            # must match the folder name
   description: "<what it does and when to use it, plus what to use instead>"
   disable-model-invocation: false   # true = only runs when the user types /<name>
   ---
   ```
3. Body: `# Title`, a one-line purpose, then numbered `##` steps.
4. Put supporting files (playbooks, templates, scripts) in the same folder and link them from `SKILL.md`.
5. Add a row to the table above.

## Layout

```
skills/<name>/SKILL.md      one skill per folder
docs/                       longer guides
```

## License

MIT
