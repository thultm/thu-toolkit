---
description: Generate a diagram from codebase analysis (use /diagram-architecture, /diagram-sequence, /diagram-class, /diagram-flowchart for shortcuts)
allowed-tools: Read, Grep, Glob, Bash(find:*), Write
argument-hint: [type] [scope]
---

Generate a diagram based on the arguments provided.

**Arguments:**
- `$1` = diagram type. One of: `architecture`, `sequence`, `class`, `flowchart`. Default: `architecture`
- `$2` = scope. A directory path relative to project root (e.g., `src/core`, `admin_ui`) or `full` for the entire project. Default: current project root.

**Instructions:**
1. Use the diagram-generation skill to analyze the codebase at the specified scope.
2. Produce the diagram in both Mermaid and draw.io XML formats.
3. Save Mermaid output to `docs/diagrams/<scope>-<type>.md`
4. Save draw.io output to `docs/diagrams/<scope>-<type>.drawio`
5. Create the `docs/diagrams/` directory if it does not exist.
6. Display the Mermaid diagram inline in chat.

**Examples:**
- `/diagram` — architecture diagram of full project
- `/diagram architecture src/core` — architecture of the core engine
- `/diagram sequence src/providers` — sequence diagram of provider call flow
- `/diagram class admin_ui/backend` — class diagram of admin UI backend
- `/diagram flowchart src/pipelines` — flowchart of pipeline processing

**Shortcuts:** Use `/diagram-architecture`, `/diagram-sequence`, `/diagram-class`, `/diagram-flowchart` for quick access.
