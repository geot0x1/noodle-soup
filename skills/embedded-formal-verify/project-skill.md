# The Project-Local Skill

Leave a skill in the user's repo so the next agent can check a change against the property. Write it for an agent who reads it cold, mid-change, and has never seen your work. Put it in the repo's own skills folder, for example `.claude/skills/verify-<area>/SKILL.md`, and keep the model or harness files beside it.

Use the repo's real commands, paths, and nouns. Leave no placeholders.

## Required frontmatter

```yaml
---
name: verify-<area>
description: "Recheck <property in one sentence> after changes to <files or module>. Use when editing <functions or files>."
---
```

Without frontmatter the skill never registers.

## Required sections

1. **Property and harm.** One plain sentence each.
2. **Coverage.** The files and functions each check covers, one line per check, with the model or harness file that corresponds.
3. **Sync commit.** The commit at which you last confirmed the verification describes the code. Tell the next agent to move it forward only after confirming the model or harness still matches the code at the new commit. When covered files changed after that commit, the verification needs another look.
4. **Run.** The single command, the pinned tool version, and the expected runtime and result (for example: "passes with 0 failed properties in about 40 s").
5. **Bounds and assumptions.** Loop and state bounds, and every assumption from the model, with those only hardware can confirm marked.
6. **Read a failure.** How to tell a real bug from a modeling error: replay the counterexample on the real code first. If it does not fail there, fix the model, not the property.
7. **Intended change.** How to update the model or harness when a change is deliberate, and the rule that a property is never weakened to make a check pass.
8. **What it does not cover.** The explicit gaps.

## Keep it honest

- Include the broken variants you used to prove each check can fail, as a short list of edits, so the next agent can repeat them.
- Do not copy the commands or options of other skills into it. Refer to them by name.
- Keep it short. If the next agent needs more than a page to run it, the check is too expensive.
