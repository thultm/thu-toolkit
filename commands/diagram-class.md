---
description: Generate a class/module diagram from codebase analysis
allowed-tools: Read, Grep, Glob, Bash(find:*), Write
argument-hint: [scope]
---

Generate a **class/module** diagram.

- `$1` = scope (e.g., `src/providers`, `admin_ui/backend`). Default: current project root.

Use the diagram-generation skill with type `class`. Produce both Mermaid (`classDiagram` with AWS color styling) and draw.io XML. Save to `docs/diagrams/` and display inline.
