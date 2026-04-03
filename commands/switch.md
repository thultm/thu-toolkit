---
description: Switch project context and load full environment
allowed-tools: Read, Grep, Glob, Bash(git:*, make:*, pytest:*, ls:*)
argument-hint: [project-path-or-shortcut]
---

Switch to a different project and load its full context.

**Arguments:**
- `$1` = project path or shortcut. Can be:
  - An absolute path: `~/other-project` or `/home/thu/work/repo`
  - A shortcut defined in the Global CLAUDE.md "Project Shortcuts" section (e.g., `AVA`)

**Instructions:**
1. If `$1` is a shortcut name (not a path), resolve it by reading `~/.claude/CLAUDE.md` and finding the matching entry in the "Project Shortcuts" section.
2. Verify the resolved path exists and is a directory.
3. Use the project-context skill to perform the full 4-step context restoration:
   - Load project summary (CLAUDE.md, tech stack, directory structure)
   - Restore project-specific memories
   - Show recent git activity (commits, branches, changes)
   - Check project health (tests, CI, dependencies)
4. Present the results in the structured format defined by the project-context skill.

**Examples:**
- `/switch AVA` — switch to the AVA voice agent project using the shortcut
- `/switch ~/work/ml-pipeline` — switch to a specific project by path
