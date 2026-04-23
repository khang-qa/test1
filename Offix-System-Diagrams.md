# Offix — Mô hình hệ thống (Mermaid)

**Phạm vi:** Toàn bộ hệ thống Offix từ M006 hiện tại đến roadmap M014, vẽ bằng Mermaid standard.

---

## 1. System Context (C4 Level 1)

```mermaid
C4Context
    title Offix — System Context
    Person(ceo, "CEO / Manager / Staff", "User doanh nghiệp sử dụng Offix")
    Person(admin, "Offix Admin", "Cấu hình agent, policy, user")
    Person(compliance, "Compliance Officer", "Audit + governance (M012)")

    System(offix, "Offix AI Office", "NestJS + React + Temporal + Postgres+pgvector")

    System_Ext(bedrock, "AWS Bedrock", "Claude Opus 4.6 / Sonnet 4.6 / Haiku 4.5")
    System_Ext(openai, "OpenAI API", "text-embedding-3-small")
    System_Ext(mcp, "MCP Servers", "External tool integrations")
    System_Ext(vn, "VN Services", "e-Invoice / Misa / Bank APIs (M014)")
    System_Ext(thirdparty, "3rd-party API Consumers", "Public Collection API")

    Rel(ceo, offix, "Chat / workflow / collection", "HTTPS")
    Rel(admin, offix, "Admin UI", "HTTPS")
    Rel(compliance, offix, "Governance dashboard", "HTTPS")
    Rel(offix, bedrock, "LLM calls via LangChain", "HTTPS")
    Rel(offix, openai, "Embeddings", "HTTPS")
    Rel(offix, mcp, "Tool invocation", "MCP protocol")
    Rel(offix, vn, "Business integration", "REST")
    Rel(thirdparty, offix, "Collection REST API", "API Key")
```

---

## 2. Monorepo structure

```mermaid
graph TB
    subgraph Monorepo["offix monorepo"]
        shared["shared/<br/>Shared types & utils"]
        packages["packages/<br/>Design system, UI primitives"]

        subgraph Frontend["frontend/"]
            office_ui["office-ui/<br/>React + Vite + Apollo + Tailwind"]
        end

        subgraph Backend["server/ (NestJS)"]
            auth["auth/"]
            users["users/"]
            agent_mod["agent/<br/>Planner/Executor/Reflector"]
            bpm["bpm/<br/>Workflow engine"]
            collections["collections/"]
            workflows["workflows/"]
            skills["skills/"]
            connectors["connectors/"]
            approvals["approvals/"]
            chat["chat/"]
            webhooks["webhooks/"]
            api_keys["api-keys/"]
            files_mod["files/"]
            pubsub["pubsub/"]
            app_config["app-config/"]
            workflow_runs["workflow-runs/"]
            email_mod["email/"]
            temporal["temporal/<br/>Activities"]
            prisma["prisma/"]
        end

        worker["worker/<br/>Temporal Worker"]
    end

    shared --> Frontend
    shared --> Backend
    packages --> Frontend
    Backend --> worker
    prisma -.->|pgvector+Postgres| Backend
```

---

## 3. Data model ERD (core entities)

```mermaid
erDiagram
    User ||--o{ UserActivity : "produces"
    User ||--o{ ChatSession : "owns"
    User }o--|| Role : "has"
    Role ||--o{ RolePromptConfig : "M007: links to template"
    Role ||--o{ AgentRoleAssignment : "M007U: mapped to agent"

    Agent ||--o{ ChatSession : "handles"
    Agent ||--o{ AgentTool : "exposes"
    AgentDefinition ||--o{ Agent : "M007U: spawns"

    ChatSession ||--o{ ChatMessage : "contains"
    ChatSession ||--o{ AgentPlan : "has"
    AgentPlan ||--o{ PlanStep : "composed of"

    WorkflowDefinition ||--o{ WorkflowRun : "executes"
    WorkflowRun ||--o{ WorkflowStepRun : "steps"
    WorkflowStepRun ||--o| HumanTask : "may require"

    Collection ||--o{ CollectionRecord : "holds"
    CollectionRecord }o--o{ CollectionRecord : "relationships"

    Connector ||--o{ ConnectorCredential : "auth"
    Skill }o--|| SkillRegistry : "registered in"

    ApiKey ||--o{ ApiAuditLog : "logs"
    User ||--o{ ErrorLog : "observes"

    SemanticMemory }o--|| User : "owner"

    RolePromptTemplate ||--o{ RolePromptConfig : "M007"
    InformationBarrierPolicy }o--o{ Role : "M008: applies to"
    Permission ||--o{ RolePermission : "M008"
    AgentCollectionGrant }o--|| Collection : "M008"
    AgentWorkflowGrant }o--|| WorkflowDefinition : "M008"
    RBACChangeLog }o--|| User : "M008: actor"
```

---

## 4. Agent State Machine (M004 hiện tại)

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Classifying: user message
    Classifying --> FastPath: instant/simple
    Classifying --> Planning: moderate/complex

    FastPath --> Responding: direct answer
    Planning --> Planned: JSON schema OK (Zod)
    Planning --> PlanRetry: schema fail
    PlanRetry --> Planning: retry ≤2
    PlanRetry --> Error: exceeded

    Planned --> AwaitingConfirm: requires approval
    Planned --> Executing: auto-approved
    AwaitingConfirm --> Executing: user confirmed
    AwaitingConfirm --> Cancelled: user rejected

    Executing --> StepRun
    StepRun --> StepRun: more steps
    StepRun --> Guardrail: token/rate/SQL-injection check
    Guardrail --> StepRun: pass
    Guardrail --> Error: violation

    StepRun --> Reflecting: all steps done
    Reflecting --> MemoryStore: extract insights
    MemoryStore --> Responding: final answer
    Responding --> Idle

    Error --> Idle: logged
    Cancelled --> Idle
```

---

## 5. BPM Execution Flow (M005 Temporal)

```mermaid
flowchart TD
    Start([Workflow Start]) --> Trigger{Trigger Type}
    Trigger -->|manual| Input[Collect inputs]
    Trigger -->|cron| Timer[Temporal Timer]
    Trigger -->|event| Event[Event Bus]
    Trigger -->|webhook| WH[Webhook receiver]

    Input --> Node{Node Type}
    Timer --> Node
    Event --> Node
    WH --> Node

    Node -->|start| AIStep[AI Skill Node]
    Node -->|logic| LogicStep[Logic Node<br/>JS Expression]
    Node -->|collection| CollStep[Collection CRUD]
    Node -->|human| HumanTask[Human Task Inbox]
    Node -->|parallel| ParGW{Parallel Gateway}
    Node -->|exclusive| ExcGW{Exclusive Gateway}
    Node -->|inclusive| IncGW{Inclusive Gateway}
    Node -->|timer| TimerNode[Wait/Delay]

    ParGW --> Branch1[Branch 1]
    ParGW --> Branch2[Branch 2]
    Branch1 --> Join[Join]
    Branch2 --> Join
    ExcGW -->|cond A| PathA[Path A]
    ExcGW -->|cond B| PathB[Path B]

    AIStep --> NextNode[Next Node]
    LogicStep --> NextNode
    CollStep --> NextNode
    HumanTask --> NextNode
    Join --> NextNode
    PathA --> NextNode
    PathB --> NextNode
    TimerNode --> NextNode

    NextNode --> Done{End?}
    Done -->|no| Node
    Done -->|yes| End([Workflow Complete])

    AIStep -.audit.-> AuditLog[(ApiAuditLog)]
    HumanTask -.notify.-> InboxUI[Inbox UI]
```

---

## 6. Hybrid Virtual Agents Routing (M007 Update)

```mermaid
sequenceDiagram
    participant U as User
    participant AIHub as AI Hub UI
    participant Router as AgentRouterService
    participant DB as AgentDefinition DB
    participant Shared as Shared Engine<br/>(Planner+Executor+Reflector)
    participant Dedicated as Dedicated Engine<br/>(Finance/HR isolated)

    U->>AIHub: "Làm báo cáo doanh thu Q1"
    AIHub->>Router: classify(goal, context)
    Router->>DB: lookup active AgentDefinitions
    DB-->>Router: [Finance, Sales, Executive]

    alt confidence ≥ 0.6
        Router-->>AIHub: route → Finance agent
    else ambiguity gap < 0.15
        Router-->>AIHub: ask user: "Finance or Sales?"
        AIHub->>U: disambiguation
        U-->>AIHub: "Finance"
    end

    AIHub->>Shared: engineType = SHARED?
    alt SHARED
        Shared->>Shared: apply Finance role prompt
        Shared->>Shared: execute plan
        Shared-->>AIHub: result
    else DEDICATED (Finance compliance)
        AIHub->>Dedicated: isolated engine call
        Dedicated->>Dedicated: execute plan
        Dedicated-->>AIHub: result
    end

    AIHub-->>U: render response + sticky agent context (threshold 0.4)
```

---

## 7. RBAC + Information Barrier (M008)

```mermaid
flowchart LR
    subgraph Request["Incoming request"]
        UReq[User Request]
    end

    subgraph Guards["@RbacGuard pipeline"]
        Resolve[Resolve user → roles]
        PermCheck[PermissionService.can<br/>domain:action:instance<br/>p95 &lt;10ms]
        IBPolicy[InformationBarrierPolicy<br/>5 rule types]
    end

    subgraph Agent["Agent execution"]
        ToolSel[Select Tool]
        GrantCheck{AgentCollectionGrant<br/>AgentWorkflowGrant}
        ExecTool[Execute Tool]
    end

    subgraph Logs["Audit"]
        RBACLog[(RBACChangeLog<br/>append-only ≥7y)]
        ApiLog[(ApiAuditLog)]
    end

    UReq --> Resolve
    Resolve --> PermCheck
    PermCheck -->|allowed| IBPolicy
    PermCheck -->|denied| Block1[403 + log]
    IBPolicy -->|pass| ToolSel
    IBPolicy -->|block| ReverseTunnel[Reverse Tunnel UX<br/>notify user]
    ToolSel --> GrantCheck
    GrantCheck -->|granted| ExecTool
    GrantCheck -->|denied| Block2[tool blocked + log]
    ExecTool --> ApiLog
    PermCheck -.policy change.-> RBACLog
    IBPolicy -.policy change.-> RBACLog

    Block1 --> ApiLog
    Block2 --> ApiLog
    ReverseTunnel --> ApiLog
```

---

## 8. Roadmap Dependency (M007 → M014)

```mermaid
flowchart TB
    M006[M006 ✅<br/>Chat UI + Public API]

    subgraph Phase2["Phase 2 — Đã plan"]
        M007[M007 🗂️<br/>Agent Intelligence v2<br/>+ VN Integrations base]
        M007U[M007 Update 🗂️<br/>Virtual Agents + Router]
        M008[M008 🗂️<br/>RBAC + Info Barrier]
    end

    subgraph Phase3["Phase 3 — KB Alignment"]
        M009[M009 💡<br/>Compliance Foundation]
        M010[M010 💡<br/>Eval + Trust Gradient]
        M011[M011 💡<br/>Archetype + Reverse Tunnel]
        M012[M012 💡<br/>AI Governance]
        M013[M013 💡<br/>On-Prem Deployment]
        M014[M014 💡<br/>VN Integrations Expansion]
    end

    M006 --> M007
    M007 --> M007U
    M007U --> M008
    M008 --> M009
    M008 --> M010
    M009 --> M011
    M010 --> M011
    M009 --> M012
    M011 --> M013
    M012 --> M013
    M008 --> M014

    classDef done fill:#22c55e,stroke:#16a34a,color:#fff
    classDef planned fill:#f97316,stroke:#ea580c,color:#fff
    classDef proposed fill:#64748b,stroke:#475569,color:#fff
    class M006 done
    class M007,M007U,M008 planned
    class M009,M010,M011,M012,M013,M014 proposed
```

---

## 9. End-to-End Request Flow (M008 target state)

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant FE as Frontend (React+Apollo)
    participant API as NestJS API
    participant Guard as @RbacGuard
    participant Agent as Agent Service
    participant Router as AgentRouter (M007U)
    participant Engine as Shared/Dedicated Engine
    participant LLM as Claude (Bedrock)
    participant Mem as Semantic Memory (pgvector)
    participant Tool as Tool Registry
    participant DB as Postgres
    participant Temporal as Temporal Worker
    participant Audit as ApiAuditLog

    User->>FE: Input prompt
    FE->>API: POST /chat/message (JWT)
    API->>Guard: check permission
    Guard->>DB: load role + permissions + IB policy
    Guard-->>API: authorized
    API->>Agent: handle(message, userCtx)
    Agent->>Router: classify + route
    Router->>Engine: dispatch with role prompt
    Engine->>LLM: Planner call (structured output Zod)
    LLM-->>Engine: AgentPlan
    Engine->>Mem: recall relevant context
    Mem-->>Engine: top-k semantic results

    loop each step
        Engine->>Tool: select tool
        Tool->>Guard: AgentCollectionGrant check
        Guard-->>Tool: granted
        Tool->>DB: execute (read/write)
        Tool-->>Engine: result
        Engine->>Audit: log step
    end

    Engine->>LLM: Reflector call
    LLM-->>Engine: insights
    Engine->>Mem: store new memories

    alt workflow needed
        Engine->>Temporal: trigger workflow
        Temporal-->>Engine: runId
    end

    Engine-->>Agent: final response
    Agent-->>API: SSE stream
    API-->>FE: stream chunks
    FE-->>User: render
```

---

## 10. Deployment topology (M013 target — On-Prem)

```mermaid
graph TB
    subgraph Internet["Internet (optional)"]
        CDN[CDN static assets]
    end

    subgraph OnPrem["On-Prem K8s Cluster (HDS DC)"]
        subgraph Ingress["Ingress"]
            LB[Load Balancer]
            WAF[WAF]
        end

        subgraph AppTier["Application Tier"]
            FE[Frontend Pods<br/>Nginx+React]
            API[NestJS API Pods<br/>HPA 3-10]
            Worker[Temporal Worker Pods]
        end

        subgraph DataTier["Data Tier"]
            PG[(Postgres 16<br/>+ pgvector)]
            Redis[(Redis cluster)]
            TemporalDB[(Temporal DB)]
            Minio[(MinIO / Ceph<br/>file storage)]
        end

        subgraph AITier["AI Tier (Air-gapped)"]
            Proxy[Bedrock Proxy<br/>or vLLM local]
            ClaudeLocal[Claude on Outposts<br/>or On-Prem Appliance]
            Embed[Embedding Model<br/>local]
        end

        subgraph Observ["Observability"]
            Grafana
            Loki
            Tempo
            Prom[Prometheus]
        end
    end

    CDN -.optional.-> LB
    LB --> WAF --> FE
    FE --> API
    API --> PG
    API --> Redis
    API --> Worker
    Worker --> TemporalDB
    API --> Minio
    API --> Proxy
    Proxy --> ClaudeLocal
    API --> Embed

    API -.metrics.-> Prom
    API -.logs.-> Loki
    Worker -.traces.-> Tempo
    Prom --> Grafana
    Loki --> Grafana
    Tempo --> Grafana
```

---

## Lưu ý khi render

- Sử dụng Mermaid v10+ để có C4 support (diagram #1)
- Diagram #3 ERD dùng notation chuẩn `||--o{` (one-to-many)
- Sticky routing threshold + confidence/ambiguity từ plan M007 Update
- Diagram #7 thể hiện M008 target state — các entity `Permission`, `RolePermission`, `AgentCollectionGrant`, `RBACChangeLog` đều chưa tồn tại ở M006
