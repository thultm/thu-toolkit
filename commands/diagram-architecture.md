---
description: Generate an architecture diagram from codebase analysis
allowed-tools: Read, Grep, Glob, Bash(find:*), Write
argument-hint: [scope]
---

Generate an **architecture** diagram.

- `$1` = scope (e.g., `src/core`, `admin_ui`, `full`). Default: current project root.

Use the diagram-generation skill with type `architecture`. Produce both Mermaid (`architecture-beta` with service icons) and draw.io XML (with `mxgraph.aws4` icons). Save to `docs/diagrams/` and display inline.
