---
description: Generate daily standup summary from recent git activity
allowed-tools: Read, Bash(git:*, ls:*)
argument-hint: [days=1]
---

Generate a standup-style summary of recent work.

**Arguments:**
- `$1` = number of days to look back. Default: `1`

**Instructions:**

1. **Gather git activity** in the current project directory:
   - Run: `git log --since="$1 days ago" --oneline --no-decorate --author="$(git config user.name)"` to get recent commits by the user.
   - Run: `git log --since="$1 days ago" --format="%h %s (%ar)" --author="$(git config user.name)"` for detailed commit list with relative dates.
   - If no commits found, report "No commits in the last $1 day(s)."

2. **Summarize the work done:**
   - Group commits by theme or area of code (not just list commit messages).
   - Provide a human-readable summary of what was accomplished. Example: "Implemented Russian speech backends with Sherpa STT and Silero TTS" rather than just listing 3 commit hashes.

3. **Flag in-progress work:**
   - Run: `git status --short` to check for uncommitted changes.
   - Run: `git branch --sort=-committerdate --format='%(refname:short) (%(committerdate:relative))' | head -3` to show recent branches.
   - If there are uncommitted changes, list the modified files.
   - If on a feature branch (not main/staging/develop), note it as in-progress work.

4. **Suggest focus areas:**
   - Based on recent commit patterns, suggest what to focus on next.
   - If there are uncommitted changes, suggest committing or continuing that work.
   - If a feature branch has many commits, suggest preparing a PR.

**Output format:**

```
## Standup — [today's date]

### Done (last [N] day(s))
- [summary of work area]: [what was accomplished]
- [summary of work area]: [what was accomplished]

### In Progress
- [branch name]: [uncommitted changes or active feature work]
- (or "Working tree clean, no in-progress work")

### Today's Focus
- [suggested priority based on patterns]
- [suggested priority based on patterns]
```

**Examples:**
- `/standup` — yesterday's activity
- `/standup 3` — last 3 days of activity
- `/standup 7` — weekly summary
