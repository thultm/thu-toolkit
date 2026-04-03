---
name: project-context
description: >
  Use when the user asks to "switch project", "load context for", "open project",
  "what's the status of", or navigates to a different working directory.
  Also triggers when user says "switch" followed by a project name or path.
version: 1.0.0
---

# Project Context Switching

Load full context when switching between projects. Performs a 4-step context restoration to eliminate context-switch overhead.

## Process

### Step 1: Load Project Summary

1. Read `CLAUDE.md` from the project root. If it does not exist, note that the project has no CLAUDE.md.
2. Detect tech stack by reading one of these files (in order of preference):
   - `pyproject.toml` — Python project
   - `requirements.txt` — Python project
   - `package.json` — Node.js/TypeScript project
   - `go.mod` — Go project
   - `Cargo.toml` — Rust project
3. List top-level directory structure using Glob (`*` at project root).
4. Display: project name, primary language, framework, and key directories.

### Step 2: Restore Memory

1. Determine the project memory path. Claude Code stores project memories at:
   `~/.claude/projects/<project-hash>/memory/MEMORY.md`
   where `<project-hash>` is the project path with `/` replaced by `-` and leading `-`.
2. If `MEMORY.md` exists, read it and summarize each memory entry (one line per entry).
3. If `MEMORY.md` does not exist, report: "No memories found — this appears to be a first session for this project."

### Step 3: Show Recent Activity

Run these git commands in the project directory:

1. **Recent commits:** `git log --oneline --no-decorate -5` — last 5 commits
2. **Current branch:** `git branch --show-current` — active branch name
3. **Working tree status:** `git status --short` — uncommitted changes (empty = clean)
4. **Recent branches:** `git branch --sort=-committerdate --format='%(refname:short) (%(committerdate:relative))' | head -5` — 5 most recent branches
5. **Recently modified files:** `git diff --stat HEAD~5..HEAD --name-only | head -5` — files changed in last 5 commits

Format each section clearly with the output data.

### Step 4: Check Project Health

1. **CI config:** Check for `.github/workflows/`, `.gitlab-ci.yml`, or `Makefile` using Glob.
2. **Test command:** Look in CLAUDE.md for a testing section. If a test command is documented (e.g., `make test`, `pytest`), run it and report pass/fail.
   - If no test command is documented, skip and report: "No test command found in CLAUDE.md"
   - If tests fail, show the failure summary (not the full output)
3. **Dependency staleness:** Check the last-modified date of dependency lockfiles (`requirements.txt`, `package-lock.json`, `poetry.lock`, `go.sum`). If older than 30 days, flag as potentially stale.

## Output Format

Present the results in this structured format:

```
## Project: [Name from CLAUDE.md or directory name]
**Stack:** [Language] | [Framework] | [Build Tool]
**Branch:** [branch name] ([clean|dirty — based on git status])

### Recent Activity
- [short hash] — [commit message] ([relative time])
- [short hash] — [commit message] ([relative time])
...

### Memories Restored
- [memory type] [one-line summary]
...
(or "No memories found — first session for this project")

### Health
- Tests: [PASS count passed / FAIL count failed] ([coverage if available]%)
- CI: [config found at path | no CI config found]
- Dependencies: [OK | lockfile last updated X days ago]
```
