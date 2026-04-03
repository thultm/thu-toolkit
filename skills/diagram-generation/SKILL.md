---
name: diagram-generation
description: >
  Use when the user asks to "generate a diagram", "visualize architecture",
  "draw a flowchart", "create a sequence diagram", "show me a class diagram",
  "diagram this", or mentions "mermaid" or "draw.io" in context of visualization.
version: 1.0.0
---

# Diagram Generation

Generate diagrams from codebase analysis in Mermaid and draw.io formats, using AWS-inspired professional styling with real service icons.

## Process

### Step 1: Analyze Scope

Determine what needs diagramming:
- **Full project**: Read CLAUDE.md, list top-level directories, identify major components and their relationships
- **Specific module**: Read source files in the target directory, map imports and function calls
- **Workflow/flow**: Trace execution path from entry point through function calls and returns

Use Glob to find relevant files, Grep to find imports/dependencies, and Read to understand key modules.

### Step 2: Choose Diagram Type and Format

Select based on user request or infer from context:

| Type | When to use | Mermaid format |
|------|------------|----------------|
| Architecture | System overview, components, services, infrastructure | `architecture-beta` with Iconify service icons |
| Sequence | Request flows, API calls, interaction chains | `sequenceDiagram` with descriptive participant names |
| Class/Module | Code structure, dependencies between files | `classDiagram` with AWS color styling |
| Flowchart | Decision trees, pipeline steps, workflow logic | `flowchart TD` with AWS color classes |

### Step 3: Apply Professional Styling

**Architecture diagrams — use `architecture-beta` with real service icons:**

Mermaid `architecture-beta` supports Iconify icon packs. Use the `logos` pack for service icons:

```
architecture-beta
    group vpc(cloud)[VPC]

    service api(logos:aws-api-gateway)[API Gateway] in vpc
    service lambda(logos:aws-lambda)[Lambda] in vpc
    service db(database)[PostgreSQL] in vpc

    api:R --> L:lambda
    lambda:R --> L:db
```

Built-in icons available without registration: `cloud`, `database`, `disk`, `internet`, `server`

Common Iconify `logos` pack icons for services:
- `logos:aws-lambda`, `logos:aws-ec2`, `logos:aws-s3`, `logos:aws-rds`
- `logos:aws-api-gateway`, `logos:aws-sqs`, `logos:aws-cloudfront`
- `logos:docker-icon`, `logos:kubernetes`, `logos:redis`, `logos:postgresql`
- `logos:python`, `logos:react`, `logos:nodejs-icon`, `logos:go`

**Sequence diagrams** — use descriptive participant names with service type:

```
sequenceDiagram
    actor User
    participant API Gateway
    participant Auth Service
    participant PostgreSQL
    participant Redis Cache

    User->>API Gateway: POST /login
    API Gateway->>Auth Service: validate(credentials)
```

Note: Mermaid sequence diagrams do not support icons natively. Use clear, descriptive service names instead.

**Color palette (AWS-inspired) for flowcharts and class diagrams:**
```
classDef primary fill:#FF9900,stroke:#232F3E,color:#232F3E,stroke-width:2px
classDef compute fill:#ED7100,stroke:#232F3E,color:#fff,stroke-width:2px
classDef storage fill:#3B48CC,stroke:#232F3E,color:#fff,stroke-width:2px
classDef network fill:#8C4FFF,stroke:#232F3E,color:#fff,stroke-width:2px
classDef external fill:#E7157B,stroke:#232F3E,color:#fff,stroke-width:2px
```

### Step 4: Generate draw.io Output

Generate draw.io-compatible XML using native AWS icon shapes:

- Use `shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.<service>` for AWS services
- Common shapes: `mxgraph.aws4.lambda`, `mxgraph.aws4.ec2`, `mxgraph.aws4.s3`, `mxgraph.aws4.rds`, `mxgraph.aws4.api_gateway`, `mxgraph.aws4.sqs`, `mxgraph.aws4.cloudfront`
- Group containers: `shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_vpc`
- AWS style attributes: `fontColor=#232F3E;aspect=fixed;verticalLabelPosition=bottom;verticalAlign=top;align=center`
- Icon size: 60x60 or 78x78 pixels with 80px minimum spacing

See `references/mermaid-patterns.md` for complete examples.

### Step 5: Save Files

- Mermaid diagram: Save to `docs/diagrams/<name>.md` with the Mermaid code block
- draw.io diagram: Save to `docs/diagrams/<name>.drawio` with the XML content
- Create the `docs/diagrams/` directory if it does not exist
- Always show the Mermaid diagram inline in chat in addition to saving

### Naming Convention

Use descriptive kebab-case names:
- `architecture-overview.md` / `architecture-overview.drawio`
- `auth-sequence-flow.md` / `auth-sequence-flow.drawio`
- `pipeline-flowchart.md` / `pipeline-flowchart.drawio`
