---
description: Generate a sequence diagram from codebase analysis
allowed-tools: Read, Grep, Glob, Bash(find:*), Write
argument-hint: [scope]
---

Generate a **sequence** diagram.

- `$1` = scope (e.g., `src/core`, `src/providers`). Default: current project root.

Use the diagram-generation skill with type `sequence`. Produce both Mermaid (`sequenceDiagram` with descriptive service names) and draw.io XML. Save to `docs/diagrams/` and display inline.
