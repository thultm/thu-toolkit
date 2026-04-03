---
description: Generate a flowchart from codebase analysis
allowed-tools: Read, Grep, Glob, Bash(find:*), Write
argument-hint: [scope]
---

Generate a **flowchart** diagram.

- `$1` = scope (e.g., `src/pipelines`, `src/core`). Default: current project root.

Use the diagram-generation skill with type `flowchart`. Produce both Mermaid (`flowchart TD` with AWS color classes) and draw.io XML. Save to `docs/diagrams/` and display inline.
