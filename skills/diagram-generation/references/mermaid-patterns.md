# Diagram Generation Reference Guide (Professional / AWS Style)

Comprehensive guide for generating professional infrastructure and software diagrams using Mermaid and draw.io with real service icons and AWS-inspired styling.

---

## 1. Diagram Selection Workflow

```
1. What is being diagrammed?
   ├── Infrastructure / deployment → Architecture (architecture-beta)
   ├── Request flow / API interaction → Sequence diagram
   ├── Code structure / class relationships → Class diagram
   └── Process / decision logic → Flowchart

2. Scope?
   ├── Full project → Read CLAUDE.md + top-level structure
   ├── Specific module → Read source files in target directory
   └── Single workflow → Trace from entry point

3. Node count?  ≤ 20 single diagram, > 20 split

4. Output?  Mermaid + draw.io (both by default)
```

### Analysis Steps

1. Read `CLAUDE.md` + Glob top-level dirs + Grep imports
2. List modules, external deps, communication patterns
3. Map which components call which, data flow, protocols
4. Choose detail level: overview (5-8 nodes) vs developer ref (10-20)

---

## 2. Architecture Diagrams

### `architecture-beta` with Built-in Icons

```mermaid
architecture-beta
    group api(cloud)[Public API]
    service gateway(internet)[API Gateway] in api
    service app(server)[App Server] in api
    service db(database)[Database] in api
    service files(disk)[File Storage] in api
    gateway:R --> L:app
    app:R --> L:db
    app:B --> T:files
```

Built-in: `cloud`, `database`, `disk`, `internet`, `server`

### With Iconify Icons (`logos` pack)

```mermaid
architecture-beta
    group vpc(cloud)[Production VPC]
    group compute(cloud)[Compute] in vpc
    group data(cloud)[Data] in vpc
    service alb(logos:aws-elastic-load-balancing)[ALB] in vpc
    service ecs(logos:aws-ecs)[ECS] in compute
    service lambda(logos:aws-lambda)[Lambda] in compute
    service rds(logos:aws-rds)[PostgreSQL] in data
    service redis(logos:redis)[ElastiCache] in data
    service s3(logos:aws-s3)[S3] in data
    alb:R --> L:ecs
    ecs:R --> L:rds
    ecs:B --> T:redis
    lambda:R --> L:s3
    ecs:B --> T:lambda
```

### Syntax

| Element | Syntax |
|---------|--------|
| Group | `group {id}({icon})[{label}]` |
| Nested group | `group {id}({icon})[{label}] in {parent}` |
| Service | `service {id}({icon})[{label}] in {parent}` |
| Bidirectional | `{id}:{pos} -- {pos}:{id}` |
| Directional | `{id}:{pos} --> {pos}:{id}` |
| Junction | `junction {id} in {parent}` |

Positions: `T` `B` `L` `R`

### Fallback: `graph TD` with AWS Colors

```mermaid
graph TD
    classDef primary fill:#FF9900,stroke:#232F3E,color:#232F3E,stroke-width:2px
    classDef compute fill:#ED7100,stroke:#232F3E,color:#fff,stroke-width:2px
    classDef storage fill:#3B48CC,stroke:#232F3E,color:#fff,stroke-width:2px
    classDef network fill:#8C4FFF,stroke:#232F3E,color:#fff,stroke-width:2px
    classDef external fill:#E7157B,stroke:#232F3E,color:#fff,stroke-width:2px
    subgraph VPC["Production VPC"]
        ALB["Load Balancer"]:::network
        ECS["ECS Cluster"]:::compute
        RDS["PostgreSQL"]:::storage
    end
    User["User"]:::external -->|HTTPS| ALB
    ALB -->|HTTP| ECS
    ECS -->|SQL| RDS
```

---

## 3. Sequence Diagrams

No icon support. Use descriptive service names.

```mermaid
sequenceDiagram
    actor User
    participant API Gateway
    participant Auth Service
    participant PostgreSQL
    participant Redis Cache
    User->>API Gateway: POST /login
    API Gateway->>Redis Cache: Check rate limit
    Redis Cache-->>API Gateway: OK
    API Gateway->>Auth Service: validate(credentials)
    Auth Service->>PostgreSQL: SELECT user WHERE email = ?
    PostgreSQL-->>Auth Service: user record
    Auth Service-->>API Gateway: JWT token
    API Gateway-->>User: 200 OK + token
```

| Instead of... | Use... |
|--------------|--------|
| `Database` | `PostgreSQL` or `DynamoDB` |
| `Cache` | `Redis` or `Memcached` |
| `Queue` | `SQS Queue` or `RabbitMQ` |
| `Server` | `FastAPI Server` or `Express API` |

Syntax: `->>` sync, `-->>` response, `-)` async, `alt/else/end`, `loop/end`, `Note over`

---

## 4. Class Diagrams

```mermaid
classDiagram
    class BaseProvider {
        +name: str
        +config: dict
        +process(input) Result
    }
    class STTProvider { +transcribe(audio) str }
    class TTSProvider { +synthesize(text) bytes }
    BaseProvider <|-- STTProvider
    BaseProvider <|-- TTSProvider
    style BaseProvider fill:#FF9900,stroke:#232F3E,color:#232F3E
    style STTProvider fill:#ED7100,stroke:#232F3E,color:#fff
    style TTSProvider fill:#ED7100,stroke:#232F3E,color:#fff
```

Relationships: `<|--` inheritance, `*--` composition, `o--` aggregation, `-->` dependency

---

## 5. Flowcharts

```mermaid
flowchart TD
    classDef primary fill:#FF9900,stroke:#232F3E,color:#232F3E,stroke-width:2px
    classDef compute fill:#ED7100,stroke:#232F3E,color:#fff,stroke-width:2px
    classDef storage fill:#3B48CC,stroke:#232F3E,color:#fff,stroke-width:2px
    classDef error fill:#E7157B,stroke:#232F3E,color:#fff,stroke-width:2px
    classDef success fill:#1B660F,stroke:#232F3E,color:#fff,stroke-width:2px
    Start(["Start"]):::primary --> Input[/"Receive Input"/]:::storage
    Input --> Validate{"Valid?"}:::primary
    Validate -->|Yes| Process["Process"]:::compute
    Validate -->|No| Error["Error"]:::error
    Process --> Output[/"Output"/]:::success --> End(["End"]):::primary
    Error --> End
```

### Copy-paste classDef block

```
classDef primary fill:#FF9900,stroke:#232F3E,color:#232F3E,stroke-width:2px
classDef compute fill:#ED7100,stroke:#232F3E,color:#fff,stroke-width:2px
classDef storage fill:#3B48CC,stroke:#232F3E,color:#fff,stroke-width:2px
classDef network fill:#8C4FFF,stroke:#232F3E,color:#fff,stroke-width:2px
classDef security fill:#DD3522,stroke:#232F3E,color:#fff,stroke-width:2px
classDef external fill:#E7157B,stroke:#232F3E,color:#fff,stroke-width:2px
classDef success fill:#1B660F,stroke:#232F3E,color:#fff,stroke-width:2px
classDef dark fill:#232F3E,stroke:#FF9900,color:#fff,stroke-width:2px
```

---

## 6. draw.io XML Generation with AWS Icons

### Critical: Required Style Properties

Every AWS icon needs ALL of these to render properly (not just colored boxes):

- `shape=mxgraph.aws4.resourceIcon` + `resIcon=mxgraph.aws4.<service>`
- `strokeColor=#ffffff` (icon glyph is white — invisible without this)
- `fillColor` + `gradientColor` + `gradientDirection=north`
- `aspect=fixed`, `sketch=0`, `outlineConnect=0`
- Full `points=[[...]]` array for connectors

### .drawio File Template

This renders actual AWS service icons when opened in diagrams.net:

```xml
<mxfile host="app.diagrams.net" agent="Claude" version="22.1.18" type="device">
  <diagram name="AWS Architecture" id="aws-arch">
    <mxGraphModel dx="1222" dy="705" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="850" pageHeight="1100" background="#ffffff" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <!-- AWS Cloud Container -->
        <mxCell id="cloud" value="AWS Cloud" style="sketch=0;outlineConnect=0;html=1;whiteSpace=wrap;fontSize=12;fontStyle=0;shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_aws_cloud;verticalAlign=top;align=left;spacingLeft=30;dashed=0;" vertex="1" parent="1">
          <mxGeometry x="50" y="30" width="750" height="450" as="geometry" />
        </mxCell>
        <!-- VPC Container -->
        <mxCell id="vpc" value="VPC (10.0.0.0/16)" style="points=[[0,0],[0.25,0],[0.5,0],[0.75,0],[1,0],[1,0.25],[1,0.5],[1,0.75],[1,1],[0.75,1],[0.5,1],[0.25,1],[0,1],[0,0.75],[0,0.5],[0,0.25]];outlineConnect=0;gradientColor=none;html=1;whiteSpace=wrap;fontSize=12;fontStyle=0;container=1;pointerEvents=0;collapsible=0;recursiveResize=0;shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_vpc;strokeColor=#8C4FFF;fillColor=none;verticalAlign=top;align=left;spacingLeft=30;fontColor=#AAB7B8;dashed=0;" vertex="1" parent="cloud">
          <mxGeometry x="20" y="40" width="710" height="390" as="geometry" />
        </mxCell>
        <!-- API Gateway (App Integration — pink) -->
        <mxCell id="apigw" value="API Gateway" style="sketch=0;points=[[0,0,0],[0.25,0,0],[0.5,0,0],[0.75,0,0],[1,0,0],[0,1,0],[0.25,1,0],[0.5,1,0],[0.75,1,0],[1,1,0],[0,0.25,0],[0,0.5,0],[0,0.75,0],[1,0.25,0],[1,0.5,0],[1,0.75,0]];outlineConnect=0;fontColor=#232F3E;gradientColor=#FF4F8B;gradientDirection=north;fillColor=#BC1356;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.api_gateway;" vertex="1" parent="vpc">
          <mxGeometry x="40" y="150" width="78" height="78" as="geometry" />
        </mxCell>
        <!-- Lambda (Compute — orange) -->
        <mxCell id="lambda" value="Lambda" style="sketch=0;points=[[0,0,0],[0.25,0,0],[0.5,0,0],[0.75,0,0],[1,0,0],[0,1,0],[0.25,1,0],[0.5,1,0],[0.75,1,0],[1,1,0],[0,0.25,0],[0,0.5,0],[0,0.75,0],[1,0.25,0],[1,0.5,0],[1,0.75,0]];outlineConnect=0;fontColor=#232F3E;gradientColor=#F78E04;gradientDirection=north;fillColor=#D05C17;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.lambda;" vertex="1" parent="vpc">
          <mxGeometry x="240" y="150" width="78" height="78" as="geometry" />
        </mxCell>
        <!-- DynamoDB (Database — blue) -->
        <mxCell id="dynamodb" value="DynamoDB" style="sketch=0;points=[[0,0,0],[0.25,0,0],[0.5,0,0],[0.75,0,0],[1,0,0],[0,1,0],[0.25,1,0],[0.5,1,0],[0.75,1,0],[1,1,0],[0,0.25,0],[0,0.5,0],[0,0.75,0],[1,0.25,0],[1,0.5,0],[1,0.75,0]];outlineConnect=0;fontColor=#232F3E;gradientColor=#4D72F3;gradientDirection=north;fillColor=#3334B9;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.dynamodb;" vertex="1" parent="vpc">
          <mxGeometry x="440" y="80" width="78" height="78" as="geometry" />
        </mxCell>
        <!-- S3 (Storage — green) -->
        <mxCell id="s3" value="S3 Bucket" style="sketch=0;points=[[0,0,0],[0.25,0,0],[0.5,0,0],[0.75,0,0],[1,0,0],[0,1,0],[0.25,1,0],[0.5,1,0],[0.75,1,0],[1,1,0],[0,0.25,0],[0,0.5,0],[0,0.75,0],[1,0.25,0],[1,0.5,0],[1,0.75,0]];outlineConnect=0;fontColor=#232F3E;gradientColor=#60A337;gradientDirection=north;fillColor=#277116;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.s3;" vertex="1" parent="vpc">
          <mxGeometry x="440" y="240" width="78" height="78" as="geometry" />
        </mxCell>
        <!-- Connections -->
        <mxCell id="e1" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;" edge="1" parent="vpc" source="apigw" target="lambda">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e2" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;" edge="1" parent="vpc" source="lambda" target="dynamodb">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e3" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;" edge="1" parent="vpc" source="lambda" target="s3">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

### Service Style Template

To add a new service, substitute `{SERVICE}`, `{FILL}`, `{GRADIENT}` from the table:

```
sketch=0;points=[[0,0,0],[0.25,0,0],[0.5,0,0],[0.75,0,0],[1,0,0],[0,1,0],[0.25,1,0],[0.5,1,0],[0.75,1,0],[1,1,0],[0,0.25,0],[0,0.5,0],[0,0.75,0],[1,0.25,0],[1,0.5,0],[1,0.75,0]];outlineConnect=0;fontColor=#232F3E;gradientColor={GRADIENT};gradientDirection=north;fillColor={FILL};strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.{SERVICE}
```

### resIcon + Color Reference

| Service | resIcon | fillColor | gradientColor |
|---------|---------|-----------|---------------|
| Lambda | `lambda` | `#D05C17` | `#F78E04` |
| EC2 | `ec2` | `#D05C17` | `#F78E04` |
| ECS | `ecs` | `#D05C17` | `#F78E04` |
| EKS | `eks` | `#D05C17` | `#F78E04` |
| Fargate | `fargate` | `#D05C17` | `#F78E04` |
| S3 | `s3` | `#277116` | `#60A337` |
| EFS | `efs` | `#277116` | `#60A337` |
| RDS | `rds` | `#3334B9` | `#4D72F3` |
| Aurora | `aurora` | `#3334B9` | `#4D72F3` |
| DynamoDB | `dynamodb` | `#3334B9` | `#4D72F3` |
| ElastiCache | `elasticache` | `#3334B9` | `#4D72F3` |
| API Gateway | `api_gateway` | `#BC1356` | `#FF4F8B` |
| SQS | `sqs` | `#BC1356` | `#FF4F8B` |
| SNS | `sns` | `#BC1356` | `#FF4F8B` |
| Step Functions | `step_functions` | `#BC1356` | `#FF4F8B` |
| CloudFront | `cloudfront` | `#5A30B5` | `#945DF2` |
| Route 53 | `route_53` | `#5A30B5` | `#945DF2` |
| ALB | `application_load_balancer` | `#5A30B5` | `#945DF2` |
| CloudWatch | `cloudwatch_2` | `#BC1356` | `#F34482` |
| IAM | `identity_and_access_management` | `#C7131F` | `#F54749` |
| Cognito | `cognito` | `#C7131F` | `#F54749` |

### Group Containers

| Group | grIcon | strokeColor |
|-------|--------|-------------|
| AWS Cloud | `mxgraph.aws4.group_aws_cloud` | default |
| Region | `mxgraph.aws4.group_region` | `#147EBA` |
| VPC | `mxgraph.aws4.group_vpc` | `#8C4FFF` |
| Public Subnet | `mxgraph.aws4.group_security_group` | `#248814` |
| Private Subnet | `mxgraph.aws4.group_security_group` | `#147EBA` |

### Layout: 78x78px icons, 80-120px spacing, 40px group padding
### Edge: `edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1`

---

## 7. AWS Color Palette

### Mermaid classDef

| Category | Hex |
|----------|-----|
| Primary | `#FF9900` |
| Dark | `#232F3E` |
| Compute | `#ED7100` |
| Database | `#3B48CC` |
| Storage | `#277116` |
| Networking | `#8C4FFF` |
| Security | `#DD3522` |
| App Integration | `#E7157B` |

### draw.io (fillColor + gradientColor)

| Category | fillColor | gradientColor |
|----------|-----------|---------------|
| Compute | `#D05C17` | `#F78E04` |
| Database | `#3334B9` | `#4D72F3` |
| Storage | `#277116` | `#60A337` |
| Networking | `#5A30B5` | `#945DF2` |
| App Integration | `#BC1356` | `#FF4F8B` |
| Security | `#C7131F` | `#F54749` |

---

## 8. Iconify Service Icons

For `architecture-beta`. Browse: https://icones.js.org

**AWS:** `logos:aws-lambda`, `logos:aws-ec2`, `logos:aws-s3`, `logos:aws-rds`, `logos:aws-dynamodb`, `logos:aws-api-gateway`, `logos:aws-sqs`, `logos:aws-sns`, `logos:aws-ecs`, `logos:aws-eks`, `logos:aws-cloudfront`, `logos:aws-elastic-load-balancing`, `logos:aws-aurora`

**Infra:** `logos:docker-icon`, `logos:kubernetes`, `logos:terraform-icon`, `logos:nginx`, `logos:github-actions`, `logos:gitlab`, `logos:grafana`, `logos:prometheus`

**DBs:** `logos:postgresql`, `logos:mysql`, `logos:mongodb-icon`, `logos:redis`, `logos:elasticsearch`

**Languages:** `logos:python`, `logos:javascript`, `logos:typescript-icon`, `logos:go`, `logos:rust`, `logos:react`, `logos:nodejs-icon`, `logos:fastapi-icon`

**AI/ML:** `logos:openai-icon`, `logos:tensorflow`, `logos:pytorch-icon`, `logos:hugging-face-icon`

Register: `mermaid.registerIconPacks([{name:'logos', loader:()=>fetch('https://unpkg.com/@iconify-json/logos/icons.json').then(r=>r.json())}])`

---

## 9. Quality Checklist

- [ ] All major components represented, no orphan nodes
- [ ] Labels use actual service names
- [ ] AWS color palette (no defaults)
- [ ] Node count ≤ 20, consistent flow direction
- [ ] Mermaid saved to `docs/diagrams/<name>.md`
- [ ] draw.io saved to `docs/diagrams/<name>.drawio`
- [ ] Both shown inline in chat
