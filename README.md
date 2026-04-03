# thu-toolkit

AI Engineer toolkit for Claude Code — diagram generation, project context switching, and workflow shortcuts.

## Features

### Skills (auto-trigger on natural language)

| Skill | Triggers on |
|-------|------------|
| **diagram-generation** | "generate a diagram", "visualize architecture", "draw a flowchart", "diagram this" |
| **project-context** | "switch project", "load context for", "what's the status of" |

### Commands (slash commands)

| Command | Description |
|---------|-------------|
| `/diagram [type] [scope]` | Generate a diagram (architecture, sequence, class, flowchart) |
| `/diagram-architecture [scope]` | Architecture diagram shortcut |
| `/diagram-sequence [scope]` | Sequence diagram shortcut |
| `/diagram-class [scope]` | Class/module diagram shortcut |
| `/diagram-flowchart [scope]` | Flowchart shortcut |
| `/switch [path-or-shortcut]` | Switch project context with full 4-step restoration |
| `/quick-fix [description]` | Lightweight fix for trivial issues (escalates complex ones) |
| `/standup [days]` | Daily standup summary from git activity |

## Diagram Style

Diagrams use professional AWS-inspired styling:

- **Mermaid `architecture-beta`** with Iconify service icons (`logos:aws-lambda`, `logos:docker-icon`, etc.)
- **draw.io** with native `mxgraph.aws4.*` AWS service icons
- AWS color palette (orange compute, blue database, green storage, purple networking)
- No emoji icons — real service icons only

## Installation

### As a plugin (from GitHub)

1. Add the marketplace:
   ```
   # In Claude Code settings.json, add to extraKnownMarketplaces:
   "thu-toolkit": {
     "source": {
       "source": "github",
       "repo": "<your-username>/thu-toolkit"
     }
   }
   ```

2. Install:
   ```
   /plugin install thu-toolkit
   /reload-plugins
   ```

### As personal commands (manual copy)

Copy files directly:

```bash
# Commands
cp commands/*.md ~/.claude/commands/

# Skills
cp -r skills/* ~/.claude/skills/
```

Restart Claude Code to pick up the new files.

## Requirements

- Claude Code with plugin support
- For Mermaid Iconify icons: Mermaid v11.1.0+ with `@iconify-json/logos` registered
- For draw.io diagrams: diagrams.net or draw.io desktop app

## License

MIT
