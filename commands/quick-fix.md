---
description: Fast lightweight fix without full debugging pipeline
allowed-tools: Read, Edit, Write, Grep, Glob, Bash(git:*, pytest:*, make:*)
argument-hint: [description-of-issue]
---

Perform a quick, targeted fix for a minor issue.

**Arguments:**
- `$ARGUMENTS` = description of what needs fixing

**Scope guard:** This command is for TRIVIAL fixes only:
- Typos in code or documentation
- Missing imports
- Off-by-one errors in obvious locations
- Small config changes (single value)
- Fixing a linting warning

If the fix requires ANY of the following, STOP immediately and recommend `/systematic-debugging` instead:
- Understanding complex business logic
- Touching more than 2 files
- Modifying core architecture or data flow
- Debugging a test failure with unclear cause
- Investigating why something broke (root cause unknown)

**Steps:**
1. Use Grep and Glob to locate the relevant code based on the description.
2. Read the file(s) to understand the immediate context.
3. Make the minimal fix using Edit. Change only what is necessary.
4. If the change touches code (not just docs/comments), run related tests:
   - Look for test files that import or reference the modified file
   - Run them with `pytest <test_file> -v --tb=short` (Python) or equivalent
5. Show the diff: `git diff` to display exactly what changed.
6. Explain the change in one sentence.
