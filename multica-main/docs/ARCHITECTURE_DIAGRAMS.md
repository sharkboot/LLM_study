# Multica 架构图集（完整版）

> 生成日期：2026-07-11  
> Mermaid 格式，支持 GitHub / VS Code Preview

---

## 图 1：系统整体架构图（三客户端 + 共享层 + 后端）

```mermaid
graph TB
    subgraph Clients["🖥 客户端层 (3 种形态)"]
        Web["Web<br/>Next.js App Router<br/>React 19"]
        Desktop["Desktop<br/>Electron<br/>Main + Renderer"]
        Mobile["Mobile<br/>Expo SDK 55<br/>React Native 0.82<br/>iOS only"]
        Docs["Docs<br/>Fumadocs<br/>静态文档站"]
    end

    subgraph Shared["📦 Shared Packages (packages/)"]
        Views["views<br/>共享业务页面/组件<br/>~50 域模块"]
        UI["ui<br/>原子 UI 组件<br/>shadcn/Base UI<br/>无业务逻辑"]
        Core["core 🧠<br/>无头业务逻辑<br/>API·Query·WS·Zustand<br/>~52 域模块"]
    end

    subgraph Backend["⚙️ Go 后端 (server/)"]
        Server["Chi Router<br/>300+ Handler 文件"]
        Events["事件总线<br/>events.Bus"]
        WSHub["Workspace WS Hub<br/>realtime/hub.go"]
        DaemonHub["Daemon WS Hub<br/>daemonws/hub.go"]
    end

    subgraph Infra["🗄 基础设施"]
        PG[(PostgreSQL 17<br/>pgvector)]
        Redis[(Redis 6+<br/>Streams)]
        S3["对象存储<br/>(附件/媒体)"]
    end

    Web --> Views
    Desktop --> Views
    Mobile -.->|"仅 import type<br/>+ pure functions"| Core

    Views --> Core
    Views --> UI
    Core --> Server
    UI -->|纯展示| Views

    Server --> Events
    Server --> WSHub
    Server --> DaemonHub
    Events --> WSHub
    Events --> Redis
    WSHub --> Redis
    Server --> PG

    style Core fill:#e8f5f1,stroke:#16b8a6,stroke-width:3px
    style Views fill:#fff0d5,stroke:#e9a23b,stroke-width:2px
    style UI fill:#f0f0f0,stroke:#999
    style Server fill:#d9f4ef,stroke:#16b8a6
    style Mobile fill:#ffe0e0,stroke:#c44,stroke-dasharray:6
```

---

## 图 2：包依赖方向图（严格单向）

```mermaid
graph LR
    subgraph Apps["apps/ 平台实现"]
        Web["Web<br/>apps/web/"]
        Desktop["Desktop<br/>apps/desktop/"]
        Mobile["Mobile<br/>apps/mobile/"]
    end

    subgraph Packages["packages/ 共享层"]
        V["views<br/>业务页面"]
        U["ui<br/>原子组件"]
        C["core 🧠<br/>无头逻辑"]
    end

    subgraph Server["server/ Go"]
        Go["Chi + sqlc"]
    end

    Web --> V
    Desktop --> V
    Mobile -.->|"import type only"| C

    V --> C
    V --> U
    C --> Go
    U --> V

    style C fill:#e8f5f1,stroke:#16b8a6,stroke-width:3px
    style U fill:#f5f5f5,stroke:#bbb
    style Go fill:#d9f4ef,stroke:#16b8a6,stroke-width:2px
    style Mobile fill:#ffe0e0,stroke:#c44,stroke-dasharray:5
```

---

## 图 3：状态管理双层架构

```mermaid
graph TB
    subgraph ServerState["🗄 Server State — TanStack Query"]
        direction TB
        Q1["Issues"]
        Q2["Agents"]
        Q3["Workspaces"]
        Q4["Inbox"]
        Q5["Members"]
        Q6["Projects"]
        Q7["Chats"]
        Q8["Autopilots"]
        Q9["Runtimes"]
    end

    subgraph ClientState["🎛 Client State — Zustand"]
        C1["Filters / Drafts"]
        C2["Modals / Dialogs"]
        C3["Tab Layout"]
        C4["Nav History"]
        C5["Active Session Ptr"]
    end

    subgraph Sources["数据来源"]
        HTTP["HTTP API<br/>REST endpoints"]
        WS["WebSocket Events<br/>hub + redis relay"]
    end

    HTTP --> ServerState
    WS --> ServerState
    WS -.->|"仅清除 client-owned<br/>pointers (guarded)"| ClientState

    User["用户交互"] -->|"字段 patch"| ServerState
    User -->|"过滤/草稿/弹窗/导航"| ClientState

    style ServerState fill:#e8f5f1,stroke:#16b8a6,stroke-width:2px
    style ClientState fill:#fff0d5,stroke:#e9a23b,stroke-width:2px
```

---

## 图 4：请求生命周期时序图（含事件广播）

```mermaid
sequenceDiagram
    participant C as Client (任意)
    participant M as Chi Middleware
    participant H as Handler
    participant S as Service
    participant DB as Postgres
    participant EB as Event Bus
    participant Hub as WS Hub
    participant O as Other Clients

    C->>M: HTTP Request (PATCH /api/issues/:id)
    M->>M: ① Auth (JWT/PAT/Cookie)
    M->>M: ② Workspace Scope (X-Workspace-ID)
    M->>M: ③ Rate Limit Check
    M->>H: Route to handler

    H->>S: validate + permission check
    S->>DB: BEGIN
    S->>DB: UPDATE issues SET ...
    DB-->>S: RETURNING *
    S->>DB: COMMIT
    DB-->>H: Committed

    H-->>C: ④ HTTP 200 + Response JSON
    Note over C: 若乐观更新: patch React Query Cache

    H->>EB: Publish Event
    Note over EB: type="issue:updated"<br/>workspace_id, actor_id, payload

    EB->>Hub: Broadcast to scope
    Hub->>O: WebSocket Frame
    O->>O: onIssueUpdated → patch/invalidates Query Cache
```

---

## 图 5：事件总线架构图

```mermaid
graph TB
    subgraph Publishers["📤 Event Publishers"]
        H1["Handler<br/>(issue/create)"]
        H2["Handler<br/>(task/complete)"]
        H3["Service<br/>(autopilot)"]
        H4["Scheduler<br/>(cron tick)"]
    end

    subgraph Bus["🔄 events.Bus<br/>同步 pub/sub"]
        Listen["listeners<br/>map[type][]Handler"]
        Global["globalHandlers<br/>SubscribeAll"]
    end

    subgraph Subscribers["📥 Event Subscribers"]
        S1["AutopilotListener<br/>(sync run status)"]
        S2["WS Hub<br/>(broadcast to clients)"]
        S3["DaemonWShub<br/>(daemon wakeup)"]
        S4["NotificationService<br/>(inbox push)"]
        S5["PluginEventBridge<br/>(cross-plugin)"]
    end

    H1 --> Bus
    H2 --> Bus
    H3 --> Bus
    H4 --> Bus

    Bus --> Listen
    Bus --> Global
    Listen --> S1
    Listen --> S2
    Global --> S3
    Global --> S4
    Global --> S5

    style Bus fill:#fff0d5,stroke:#e9a23b,stroke-width:2px
    style S2 fill:#d9f4ef,stroke:#16b8a6
```

---

## 图 6：实时同步三层架构

```mermaid
graph TB
    subgraph Server["服务端"]
        Handler["Handler"]
        EventBus["events.Bus"]
        WSHub["Workspace WS Hub<br/>(gorilla/websocket)"]
        DaemonHub["Daemon WS Hub"]
        Relay["Redis Relay<br/>XREADGROUP + Streams"]
    end

    subgraph WebClient["Web / Desktop"]
        WSClient["WS Client<br/>Layer 1: 单 socket<br/>指数退避重连"]
        Provider["Provider<br/>Layer 2: auth+ws+AppState"]
        SyncHook["use-realtime-sync<br/>Layer 3: onAny + ws.on"]
        QueryCache["TanStack Query Cache<br/>staleTime: Infinity"]
    end

    subgraph MobileClient["Mobile (独立)"]
        MobileWS["WS Client<br/>expo-websocket"]
        MobileProv["RealtimeProvider"]
        FeatureHooks["Feature Hooks<br/>Listing-level + Per-record"]
        MobileCache["Mobile Query Cache"]
    end

    Handler --> EventBus
    EventBus --> WSHub
    EventBus --> DaemonHub
    WSHub --> Relay
    Relay -.->|"跨实例广播"| WSHub

    WSHub --> WSClient
    WSClient --> SyncHook
    SyncHook --> QueryCache

    WSHub --> MobileWS
    MobileWS --> MobileProv
    MobileProv --> FeatureHooks
    FeatureHooks --> MobileCache

    style WSClient fill:#d9f4ef,stroke:#16b8a6,stroke-width:2px
    style SyncHook fill:#e8f5f1,stroke:#16b8a6
    style FeatureHooks fill:#fff0d5,stroke:#e9a23b
    style Relay fill:#ffe0e0,stroke:#c44
```

---

## 图 7：Hub 房间与订阅模型

```mermaid
graph TB
    subgraph Hub["Hub Rooms (scope-keyed map)"]
        R1["workspace:{wsId}<br/>auto-subscribed on connect"]
        R2["user:{userId}<br/>auto-subscribed on connect"]
        R3["task:{taskId}<br/>explicit subscribe"]
        R4["chat:{sessionId}<br/>explicit subscribe"]
    end

    subgraph Clients["Connected Clients"]
        C1["Client A<br/>wsId=A, userId=1"]
        C2["Client B<br/>wsId=A, userId=2"]
        C3["Client C<br/>wsId=B, userId=1"]
    end

    C1 --> R1 & R2 & R3
    C2 --> R1 & R2
    C3 --> R1
    R1 -.->|"BroadcastToScope"| C1 & C2
    R3 -.->|"BroadcastToScope"| C1

    style R1 fill:#d9f4ef,stroke:#16b8a6
    style R2 fill:#d9f4ef,stroke:#16b8a6
```

---

## 图 8：Redis Relay 多实例广播

```mermaid
graph LR
    subgraph NodeA["Node A"]
        H_A["Hub A<br/>local clients"]
        R_A["Relay A<br/>XADD + XREADGROUP"]
    end
    subgraph NodeB["Node B"]
        H_B["Hub B<br/>local clients"]
        R_B["Relay B<br/>XREADGROUP only"]
    end
    subgraph NodeC["Node C"]
        H_C["Hub C<br/>local clients"]
        R_C["Relay C<br/>XREADGROUP only"]
    end

    H_A -->|"BroadcastToScope"| R_A
    R_A -->|"XADD stream"| Redis[(Redis Stream<br/>ws:scope:issue:*)]
    Redis -->|"XREADGROUP"| R_B
    Redis -->|"XREADGROUP"| R_C
    R_B --> H_B
    R_C --> H_C

    R_A -.->|"local fast path<br/>(dual mode)"| H_A

    style Redis fill:#ffe0e0,stroke:#c44,stroke-width:2px
```

---

## 图 9：Autopilot 完整编排流程

```mermaid
flowchart TD
    T1["Trigger Ingress"] --> T2{"Trigger Type"}
    T2 -->|"Manual/API"| M1["POST /api/autopilots/:id/run"]
    T2 -->|"Webhook"| W1["POST /api/autopilots/:id/webhook<br/>IP allowlist check"]
    T2 -->|"Schedule"| S1["cron + timezone →<br/>planned_at occurrence"]

    M1 & W1 & S1 --> A1["Admission"]
    A1 --> A2{"shouldSkipDispatch?"}
    A2 -->|"yes"| SK["Status: skipped<br/>记录 skip 原因"]
    A1 --> A3{"Quota OK?"}
    A3 -->|"no"| SK
    A1 --> A4{"Readiness OK?"}
    A4 -->|"no + run_only offline"| SK

    A2 -->|"no"| A5["Persist Run<br/>(idempotent occurrence)"]
    A3 -->|"yes"| A5
    A4 -->|"yes"| A5

    A5 --> B1{"execution_mode"}
    B1 -->|"create_issue"| I1["BEGIN TRANSACTION"]
    I1 --> I2["INSERT Issue<br/>origin_type=autopilot"]
    I2 --> I3["UPDATE runs SET issue_id=?"]
    I3 --> I4["COMMIT → publish issue:created"]
    I4 --> I5["EnqueueTaskForIssue"]
    I5 --> D1["Daemon Claim"]

    B1 -->|"run_only"| R1["INSERT AgentTask<br/>autopilot_run_id=?"]
    R1 --> R2["UPDATE runs SET task_id=?"]
    R2 --> R3["Publish daemon wakeup"]
    R3 --> D1

    D1 --> D2{"Task Status"}
    D2 -->|"completed"| FC1["SyncRunFromTask → completed"]
    D2 -->|"failed"| FC2["SyncRunFromTask → failed"]
    D2 -->|"cancelled"| FC3["SyncRunFromTask → failed"]

    I4 -->|"issue 进入终态"| FI1["issue:updated listener<br/>SyncRunFromIssue"]
    FI1 -->|"done/in_review"| FC1
    FI1 -->|"cancelled/blocked"| FC2

    SK --> END["终态 (不可逆)"]
    FC1 --> END
    FC2 --> END
    FC3 --> END

    style A5 fill:#e8f5f1,stroke:#16b8a6,stroke-width:2px
    style SK fill:#ffe0e0,stroke:#c44
    style END fill:#f0f0f0,stroke:#999
```

---

## 图 10：Autopilot Run 状态机

```mermaid
stateDiagram-v2
    [*] --> Triggered: manual / webhook / cron

    Triggered --> Skipped: admission fails<br/>(quota / readiness / offline)

    Triggered --> RunPersisted: admission passes

    RunPersisted --> IssueCreated: create_issue mode<br/>Issue committed
    RunPersisted --> Running: run_only mode<br/>task_id linked

    IssueCreated --> Running: EnqueueTask + DaemonClaim

    Running --> Completed: task completed OR<br/>issue → done/in_review
    Running --> Failed: task failed/cancelled OR<br/>issue → blocked/cancelled

    Failed --> Running: retry (once)
    Completed --> [*]
    Failed --> [*]

    note right of Skipped
        终态
        记录 skip 原因
        可手动 re-run
    end note

    note right of IssueCreated
        origin=autopilot
        Issue 可独立存在
        等待任务完成
    end note

    note right of Completed
        同步: SyncRunFromIssue
             或 SyncRunFromTask
    end note
```

---

## 图 11：Daemon 执行平面

```mermaid
stateDiagram-v2
    [*] --> Queued: server INSERT AgentTask<br/>workspace + agent binding

    Queued --> Claimed: daemon lease<br/>runtime authorization<br/>(批量领用优化)

    Claimed --> Running: provider/CLI process started<br/>logs + tools + usage tracking

    Running --> Reported: messages/status/result emitted<br/>(terminal event)

    Running --> Failed: error / timeout / context exhausted

    Reported --> [*]
    Failed --> [*]

    note right of Reported
        任务完成 ≠ Issue 完成
        Issue 仍可进入 review
        Issue 可保持 open 讨论
        Issue 可被重试
    end note

    state "Running" as run {
        Direction1["CLI Provider<br/>(OpenAI / Anthropic / local)"]
        Direction2["Tool Execution<br/>(API calls, file ops)"]
        Direction3["Usage Tracking<br/>(token count, duration)"]
    }
```

---

## 图 12：调度器架构（Lease + Idempotency）

```mermaid
flowchart LR
    S1["enabled schedule<br/>trigger → scope"] --> S2["Compute latest<br/>occurrence<br/>(cron + tz)"]
    S2 --> S3["Lease execution<br/>sys_cron_executions<br/>(retry on failure)"]
    S3 --> S4["Reload current<br/>trigger + autopilot state"]
    S4 --> S5["DispatchAutopilotForPlan<br/>(admission + persist + enqueue)"]
    S5 --> S6{"Uniqueness check<br/>(trigger_id, planned_at)<br/>UNIQUE KEY"}
    S6 -->|"duplicate"| S7["skip idempotently"]
    S6 -->|"unique"| S8["execute"]

    style S3 fill:#fff0d5,stroke:#e9a23b
    style S6 fill:#d9f4ef,stroke:#16b8a6
```

---

## 图 13：数据库迁移规则

```mermaid
graph LR
    A["迁移文件<br/>(单个 DDL 语句)"] --> B{"需要索引?"}
    B -->|"是"| C["CREATE [UNIQUE]<br/>INDEX CONCURRENTLY"]
    B -->|"否"| D["CREATE TABLE / ALTER TABLE"]
    C --> E["记录到 schema_migrations"]
    D --> E
    E --> F{"条件执行?"}
    F -->|"是"| G["IF EXISTS /<br/>IF NOT EXISTS"]
    F -->|"否"| H["直接执行"]
    G --> I["幂等，可重跑"]
    H --> I

    style C fill:#ffe0e0,stroke:#c44
    style G fill:#fff0d5,stroke:#e9a23b
```

---

## 图 14：Mobile 预飞检查流程

```mermaid
flowchart TD
    A["新 Mobile 功能"] --> B["Step 1: 读 Web/Desktop 实现"]
    B --> B1["packages/views/<feature>/"]
    B --> B2["packages/core/<feature>/{queries,mutations,ws}.ts"]
    B --> B3["grep dedupe*/coalesce*/*-display*"]

    B1 --> C["列出 must-agree 要点<br/>counts / enums / permissions<br/>cross-cache side effects"]
    B2 --> C
    B3 --> C

    C --> D["Step 2: 展示交互方案<br/>(≤30s 可读)"]
    D --> D1["构建目标 (一句话)"]
    D --> D2["拟用容器/交互<br/>(iOS native > RNR > inline)"]
    D --> D3["Web 端来源引用"]
    D --> D4["必须 UI 差异的原因"]
    D --> D5["视觉基线对比<br/>(web screenshot vs simulator)"]

    D --> E["Step 3: 等用户明确 'do it'"]
    E -->|"Yes / go / start"| F["开始编码"]
    E -->|"?"| D

    style A fill:#ffe0e0,stroke:#c44,stroke-width:2px
    style F fill:#d9f4ef,stroke:#16b8a6,stroke-width:2px
```

---

## 图 15：测试分层架构

```mermaid
graph TB
    subgraph UnitTests["🧪 单元测试"]
        direction TB
        CoreTest["packages/core/*.test.ts<br/>逻辑/stores/hooks<br/>@vitest-environment node"]
        ViewsTest["packages/views/*.test.tsx<br/>组件/表单/模态框"]
        GoTest["server/ Go tests<br/>handler/service<br/>testutil.Call().Want()"]
    end

    subgraph IntegrationTests["🔗 集成测试"]
        WebTest["apps/web/*.test.tsx<br/>cookies/redirects/search params"]
        DesktopTest["apps/desktop/ 测试<br/>platform wiring"]
    end

    subgraph E2ETests["🚗 E2E 测试"]
        PW["e2e/*.spec.ts<br/>Playwright<br/>TestApiClient"]
    end

    Client["TanStack Query Cache"] -->|"验证"| CoreTest
    Server["Go Handler"] -->|"验证"| GoTest
    App["完整用户流"] -->|"验证"| PW

    style GoTest fill:#d9f4ef,stroke:#16b8a6,stroke-width:2px
    style PW fill:#fff0d5,stroke:#e9a23b,stroke-width:2px
```

---

## 图 16：API 兼容性防御层

```mermaid
graph LR
    Raw["网络 JSON<br/>(服务端响应)"] --> Schema["Zod Schema<br/>parseWithFallback<br/>(packages/core/api/schema.ts)"]
    Schema --> Safe["TypeScript 类型 T<br/>(结构化)"]
    Safe --> UI["React 组件<br/>optional chaining<br/>explicit boolean checks"]

    Schema -.->|"缺失字段"| Fallback["fallback 对象<br/>提供默认值"]
    Schema -.->|"未知枚举值"| Default["default branch<br/>server-driven switch"]
    Schema -.->|"额外字段"| Passthrough[".passthrough()<br/>保留不报错"]

    style Schema fill:#e8f5f1,stroke:#16b8a6,stroke-width:3px
    style Fallback fill:#fff0d5,stroke:#e9a23b
```

---

## 图 17：完整调用链 — 从用户操作到多端同步

```mermaid
graph TB
    subgraph UserAction["用户操作"]
        A1["点击 Issue 状态"]
        A2["发送聊天消息"]
        A3["创建 Issue"]
    end

    subgraph ClientSide["客户端层"]
        Opt["乐观更新<br/>(同屏可预测)"]
        Pending["Pending Message<br/>(聊天)"]
        Await["等待服务器<br/>(创建/删除/导航)"]
    end

    subgraph API["API 请求"]
        Fetch["fetch / mutation"]
    end

    subgraph Server["Go Server"]
        MW["Chi Middleware<br/>Auth + Workspace + RateLimit"]
        H["Handler<br/>validate + transact"]
        S["Service<br/>business logic"]
        DB["Postgres<br/>commit"]
    end

    subgraph Events["事件发布"]
        EB["events.Bus<br/>同步分发"]
        WS1["WS Hub<br/>workspace scope"]
        WS2["WS Hub<br/>task/chat scope"]
        Relay["Redis Relay<br/>跨实例"]
    end

    subgraph OtherClients["其他客户端"]
        WSRecv["WebSocket 接收"]
        Patch["Query Cache Patch<br/>或 Invalidate"]
        Render["UI 重渲染"]
    end

    A1 --> Opt
    A2 --> Pending
    A3 --> Await

    Opt --> Fetch
    Pending --> Fetch
    Await --> Fetch

    Fetch --> MW
    MW --> H
    H --> S
    S --> DB
    DB -->|"committed"| H
    H -->|"HTTP 200"| ClientSide

    H --> EB
    EB --> WS1
    EB --> WS2
    WS1 --> Relay
    WS2 --> Relay

    Relay --> WS1
    WS1 --> WSRecv
    WSRecv --> Patch
    Patch --> Render

    style DB fill:#d9f4ef,stroke:#16b8a6,stroke-width:2px
    style EB fill:#e8f5f1,stroke:#16b8a6
    style Relay fill:#ffe0e0,stroke:#c44
    style Render fill:#fff0d5,stroke:#e9a23b
```

---

## 图 18：Workspace 生命周期与删除 Fence

```mermaid
stateDiagram-v2
    [*] --> Created: POST /api/workspaces
    Created --> Active: member joined
    Active --> Deleting: DELETE /api/workspaces/:id
    Deleting --> FenceActive: workspace_delete_fence
    FenceActive --> CleanupInflight: await in-flight requests
    CleanupInflight --> Deleted: all resources cleaned
    Deleted --> [*]

    note right of Deleting
        DELETE 不会立即删除
        先建立 fence 阻止新请求
        等待 in-flight 请求完成
    end note

    note right of Deleted
        应用层级联清理:
        Issues → Comments → Attachments
        Tasks → AgentClaims
        Members → Invitations
    end note
```

---

## 图 19：Plugin 架构

```mermaid
graph TB
    subgraph PluginSystem["Plugin 系统"]
        Package["Plugin Package<br/>(npm/publish)"]
        Surface["Plugin Surface<br/>(issues/inbox 面板)"]
        Hook["Plugin Hook<br/>(事件桥接)"]
        MCP["Plugin MCP<br/>(tool 注册)"]
    end

    subgraph ServerSide["服务端"]
        Registry["Plugin Registry<br/>(installed list)"]
        Dispatch["Event Dispatch<br/>(plugin_event_bridge)"]
        Storage["Plugin Storage<br/>(SQL + filesystem)"]
    end

    Package --> Registry
    Registry --> Surface
    Registry --> Hook
    Registry --> MCP
    Hook --> Dispatch
    Dispatch --> ServerSide
```

---

## 图 20：集成生态（Messaging Platforms）

```mermaid
graph LR
    subgraph Integrations["🔗 外部集成"]
        GH["GitHub<br/>webhook + API"]
        Lark["Lark/飞书<br/>group routing"]
        Slack["Slack<br/>channel bridge"]
        DingTalk["钉钉<br/>group route"]
        TG["Telegram<br/>bot"]
        WeCom["企业微信<br/>web + app"]
        Composio["Composio<br/>tool marketplace"]
    end

    subgraph ServerSide["后端处理"]
        Handler["handler/*.go<br/>webhook receivers"]
        Bridge["service/plugin_event_bridge.go"]
    end

    GH & Lark & Slack & DingTalk & TG & WeCom --> Handler
    Handler --> Bridge
    Bridge -->|"issue:created / comment"| WS["WS Hub<br/>push to Multica"]
    Bridge -->|"Multica event"||"reply to channel"| Integrations

    style Bridge fill:#fff0d5,stroke:#e9a23b
    style WS fill:#d9f4ef,stroke:#16b8a6
```
