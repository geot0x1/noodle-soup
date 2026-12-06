---
name: code-reviewer
description: "Review code, commits, or merge requests without changing them. Assess readability, function complexity, possible breakage, and whether each commit leaves the repository better. To change code, use code-writer."
---

# Code Reviewer

Review code for the next human who has to read it. Code that loads the reader, or takes too long to understand, is bad code, even if it works. Do not change the code; report findings.

## 1. Scope the Review

- Identify what is under review: a file, a diff, a branch, or a merge request.
- For a diff or merge request, read the changed code **and** the code it touches: callers, callees, tests, config, and docs.
- Read the commit messages and MR description to learn the stated intent.

## 2. Reader Load

Follow [reader-load.md](reader-load.md): mark code that is unstructured or costly to understand as bad code.

## 3. Complexity

Follow [complexity.md](complexity.md): score each changed function and propose a split for those over the limits.

## 4. Human Audit

Follow [human-audit.md](human-audit.md): mark anything that breaks behavior or removes a feature the human may not know about. This is mandatory for merge requests.

## 5. Net Improvement

Use [improvement.md](improvement.md) to identify what the commit improves, what it costs, and what evidence supports that judgment.

## 6. Report

Follow [report.md](report.md): one report, most severe findings first, every finding with an exact `file:line`.
