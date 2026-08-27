# Multica 架构分析文档（完整版）

> 生成日期：2026-07-11  
> 基于 `CLAUDE.md`、`AGENTS.md`、源码目录结构、核心源文件综合分析

---

## 一、项目概览

Multica 是一个 **AI-native 任务管理平台**，面向小团队设计。其核心差异化在于 Agent（AI 代理）作为一等公民：可独立拥有 Issue、发表评论、改变状态，并与人类成员共享 Workspace。

```
技术栈总览
┌─────────────────┐  ┌──────────────────┐  ┌───────────────┐  ┌───────────────┐
│  Web  (Next.js) │  │  Desktop (Electron)│  │  Mobile (iOS) │  │   Docs        │
│  React 19 / App │  │  React + Browser  │  │  Expo SDK 55  │  │  Fumadocs     │
│  Router         │  │  / Renderer       │  │  RN 0.82      │  │               │
└────────┬────────┘  └────────┬───────────┘  └──────┬────────┘  └────────┬──────┘
         │                    │                     │                    │
         └────────────────────┴─────────────────────┴────────────────────┘
                                          │
                              ┌───────────▼────────────┐
                              │    Shared Packages      │
                              │  core · ui · views     │
                              └───────────┬────────────┘
                                          │
                              ┌───────────▼────────────┐
                              │   Go Server (Chi)      │
                              │  Postgres 17 · Redis    │
                              └────────────────────────┘
```

---

## 二、Monorepo 完整包结构

### 2.1 server/ — Go 后端（40+ 内部子包）

```
server/
├── cmd/server/main.go           # 启动入口 (785行)
│   ├── 初始化：DB 连接池、Redis 客户端、日志、指标
│   ├── 三模式 Realtime Relay：sharded / dual / legacy
│   ├── 启动 HTTP Server + WebSocket 端点
│   ├── 注册 Autopilot 监听器 (autopilot_listeners.go)
│   └── Graceful shutdown (signal handling + hold-before-shutdown)
│
├── internal/                    # 核心业务逻辑
│   ├── agentconfig/             # Agent 配置管理
│   ├── analytics/               # 埋点与指标采集
│   ├── attribution/             # 任务归属追踪
│   ├── auth/                    # JWT/PAT 认证中间件
│   ├── channelmedia/            # 消息渠道媒体处理
│   ├── chatoriginbackfill/      # 聊天来源回填
│   ├── chattitle/               # 聊天标题生成
│   ├── cli/                     # CLI 相关
│   ├── cloudruntime/            # 云端运行时管理
│   ├── daemon/                  # Daemon 生命周期与 IPC
│   ├── daemonws/                # Daemon WebSocket Hub
│   │   ├── hub.go               # Hub（与 realtime/hub.go 平行）
│   │   ├── notifier.go          # 通知投递
│   │   └── pending_work.go      # 待处理工作队列
│   ├── dbstartup/               # DB 连接启动检查
│   ├── dispatch/                # 任务分发器
│   ├── ent bailment/             # 权限与授权
│   ├── events/                  # 进程内事件总线 (bus.go)
│   │   ├── Event struct         # Type + WorkspaceID + ActorType/ID + Payload
│   │   ├── Bus struct           # 同步 pub/sub，panic-safe
│   │   └── Subscribe/SubscribeAll # 类型专属 + 全局监听
│   ├── featureflags/            # 功能开关
│   ├── handler/                 # HTTP Handlers（300+ Go 文件）
│   │   ├── issue.go             # Issue CRUD + 批量操作 + 排序
│   │   ├── comment.go           # 评论 CRUD + 线程折叠 + 内容消毒
│   │   ├── chat.go              # 聊天会话 + 消息 + 草稿
│   │   ├── agent.go             # Agent 生命周期 + 权限 + 并发控制
│   │   ├── autopilot.go         # Autopilot 触发 + 配额 + 审计
│   │   ├── daemon.go            # Daemon 握手 + RPC
│   │   ├── workspace.go         # Workspace 管理 + 删除 Fence
│   │   ├── inbox.go             # Inbox 聚合 + dedupe
│   │   ├── runtime.go           # Runtime 配置 + 模型目录
│   │   ├── plugin.go            # Plugin 包 + Hook + MCP
│   │   ├── skill.go             # Skill 管理
│   │   ├── squad.go             # Squad 协作组
│   │   ├── search.go            # 全文搜索
│   │   ├── webhook.go           # 外部 Webhook 投递
│   │   ├── vcs.go               # GitHub/Lark/Slack/DingTalk/Telegram/Wecom
│   │   ├── dashboard.go         # 仪表盘
│   │   ├── project.go           # 项目管理
│   │   ├── label.go             # 标签管理
│   │   ├── task_lifecycle.go    # Task 状态流转
│   │   └── heartbeat_scheduler.go # 心跳调度
│   ├── integrations/            # 第三方集成（Composio 等）
│   ├── issueactivitybackfill/   # 活动记录回填
│   ├── issueguard/              # Issue 创建防护
│   ├── issueposition/           # Issue 排序位置管理
│   ├── issuestatus/             # 状态目录服务
│   ├── logger/                  # 结构化日志
│   ├── metrics/                 # Prometheus 指标
│   ├── middleware/              # Chi 中间件栈
│   ├── migrations/              # DB 迁移（含 lint 测试）
│   ├── profiling/               # PProf 性能分析
│   ├── realtime/                # Workspace WebSocket Hub（1071行）
│   │   ├── hub.go               # Hub 核心：rooms/clients/broadcast
│   │   ├── redis_relay.go       # Redis Stream 多实例广播
│   │   ├── sharded_stream_relay.go # 分片 Stream 模式
│   │   ├── broadcaster.go       # DualWrite 双写抽象
│   │   ├── relay_lifecycle.go   # 订阅生命周期回调
│   │   ├── stream_retention.go  # Stream TTL 管理
│   │   └── metrics.go           # Hub/Relay 指标
│   ├── runtimeapps/             # 运行时应用目录
│   ├── scheduler/               # 后台调度（cron/autopilot/task usage）
│   │   ├── jobs_autopilot.go    # Autopilot 调度
│   │   ├── jobs_plugin_hook.go  # Plugin Hook 调度
│   │   ├── jobs_task_usage.go   # 任务用量统计
│   │   ├── manager.go           # 调度器核心
│   │   └── spec.go              # 调度规格定义
│   ├── seatcapacity/            # 席位容量管理
│   ├── selfexec/                # 自执行工具
│   ├── service/                 # 业务服务层（100+ Go 文件）
│   │   ├── autopilot.go         # Autopilot 编排（1941行）
│   │   ├── task.go              # 任务服务
│   │   ├── issue.go             # Issue 服务
│   │   ├── plugin.go            # Plugin 服务
│   │   ├── chat_quick_actions.go # 聊天快捷动作
│   │   └── ... (共 ~80 个 service 文件)
│   ├── skill/                   # Skill 内置技能
│   ├── storage/                 # 存储抽象层
│   ├── testutil/                # 测试工具（dbfx, Call, Want）
│   └── util/                    # 通用工具（UUID 解析等）
│
├── pkg/                         # 公共 Go 包
│   ├── db/generated/            # sqlc 生成代码
│   ├── protocol/                # 协议常量（Event 类型等）
│   ├── llm/                     # LLM SDK 封装（重试/超时/预算）
│   ├── dbid/                    # 人类可读 ID 编码
│   └── featureflag/             # 特性标志
│
└── migrations/                  # 迁移 SQL 文件（单语句，CONCURRENTLY）
```

### 2.2 packages/core/ — 无头业务逻辑（~52 域模块）

```
packages/core/
├── api/
│   ├── schema.ts                # Zod schemas + parseWithFallback（API 兼容性）
│   └── ws-client.ts             # WebSocket 客户端（指数退避 + 三态生命周期）
├── types/                       # TypeScript 类型定义（~50 个模块）
├── hooks/                       # React Query hooks 工厂
├── realtime/
│   └── use-realtime-sync.ts     # 实时同步核心（1778行）
│       ├── onAny 前缀去抖（100ms）刷新 Map
│       ├── 30+ 具体事件处理器
│       ├── Chat 消息批处理（100ms flush window）
│       └── 重连时全量 invalidate
├── issues/                      # Issue 领域
│   ├── queries.ts               # queryKeys 工厂（3段式 wsId 前缀）
│   ├── mutations.ts             # 创建/更新/删除 mutation
│   └── ws-updaters.ts           # WS 事件 → Query Cache patch
├── inbox/                       # Inbox 聚合
│   ├── queries.ts               # deduplicateInboxItems 预处理
│   └── ws-updaters.ts
├── chat/
│   ├── queries.ts               # session/messages/pending-task keys
│   └── message-cache.ts         # 消息缓存 upsert
├── agents/                      # Agent 领域
│   ├── queries.ts               # snapshot/activity/run-counts keys
│   └── ws-updaters.ts
├── autopilots/                  # 自动化编排
│   ├── queries.ts               # all(wsId) key factory
│   └── mutations.ts
├── workspace/                   # Workspace 领域
├── projects/                    # 项目领域
├── labels/                      # 标签领域
├── properties/                  # 自定义字段
├── issue-statuses/              # 状态目录
├── notifications/               # 系统通知
├── auth/                        # 认证 stores
├── platform/                    # 平台适配层
│   ├── storage.ts               # localStorage adapter
│   ├── workspace-storage.ts     # workspace slug/id 持久化
│   └── system-notification.ts   # 系统通知桥接
├── github/lark/slack/...        # 各集成域
├── billing/                     # 计费
├── plugins/                     # Plugin SDK
├── skills/                      # Skill 管理
├── runtimes/                    # 运行时管理
├── squad/                       # Squad 协作组
└── search/                      # 搜索
```

### 2.3 packages/ui/ — 原子 UI 组件

```
packages/ui/
├── components/ui/               # shadcn/Base UI 原子组件
│   ├── button.tsx
│   ├── input.tsx
│   ├── dialog.tsx
│   ├── select.tsx
│   └── ...（全部 shadcn 生态）
└── styles/
    ├── tokens.css               # --text-* 角色化字体刻度
    └── globals.css              # 语义 token 类名
```

### 2.4 packages/views/ — 共享业务视图（50+ 域模块）

```
packages/views/
├── issues/                      # Issue 列表/详情/表格视图
├── inbox/                       # Inbox 页面
├── agents/                      # Agent 管理页面
├── autopilots/                  # Autopilot 编排页面
├── chat/                        # 聊天页面
├── dashboard/                   # 仪表盘
├── layout/                      # 布局组件
│   ├── DashboardGuard.tsx       # 权限守卫
│   └── NavigationProvider.tsx   # 导航上下文
├── platform/                    # 平台适配
│   └── NavigationAdapter.tsx    # 统一导航接口
├── projects/                    # 项目管理页面
├── members/                     # 成员管理
├── settings/                    # 设置页面
├── onboarding/                  # 注册引导
├── search/                      # 搜索页面
└── locales/                     # i18n 翻译
```

### 2.5 apps/ — 平台实现

| 目录 | 技术栈 | 职责 |
|------|--------|------|
| `apps/web/` | Next.js App Router, React 19 | 主 Web 应用，共享 views/core/ui |
| `apps/desktop/` | Electron 30+ | 原生窗口、拖拽、IPC、后台 Daemon |
| `apps/mobile/` | Expo SDK 55 / RN 0.82 | 独立 iOS 应用，共享 core types |
| `apps/docs/` | Fumadocs | 文档站 |

---

## 三、依赖方向图（核心架构约束）

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                            依赖方向：严格单向                                  │
│                                                                                │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                    │
│   │  Web/Next.js │    │  Desktop     │    │ Mobile (独立)│                    │
│   │  apps/web/   │    │  apps/       │    │ apps/mobile/ │                    │
│   └──────┬───────┘    └──────┬───────┘    └──────┬───────┘                    │
│          │                   │                    │ (仅 import type)            │
│          └─────────┬─────────┘                    │                             │
│                    ▼                              ▼                             │
│          ┌─────────────────┐         ┌─────────────────────┐                    │
│          │  packages/views │         │  packages/core/     │                    │
│          │  (共享业务视图)  │────────>│  • API Client       │                    │
│          │                 │  deps   │  • React Query hooks│                    │
│          │  仅依赖 core+ui │         │  • Zustand stores   │                    │
│          └────────┬────────┘         │  • Realtime sync    │                    │
│                   │                  │  • Types + utils    │                    │
│                   └────────┬─────────┘                    │                    │
│                            ▼                              │                    │
│                  ┌─────────────────┐                       │                    │
│                  │  packages/ui    │◄──────────────────────┘                    │
│                  │  (原子组件)      │   views/UI 共享，core 不 import ui         │
│                  │                 │                                            │
│                  │  无业务逻辑      │                                            │
│                  └────────┬────────┘                                            │
│                           │                                                     │
│                           ▼                                                     │
│                  ┌─────────────────┐                                            │
│                  │   server/ (Go)  │  Chi Router · sqlc · gorilla/websocket     │
│                  │  Postgres 17    │  Redis 6+ · pgvector                       │
│                  └─────────────────┘                                            │
└────────────────────────────────────────────────────────────────────────────────┘

硬性边界（代码审查阻断）：
  packages/core/     ❌ react-dom · localStorage(用 StorageAdapter) · process.env
  packages/ui/       ❌ @multica/core 导入 · 任何业务逻辑
  packages/views/    ❌ next/* · react-router-dom · Zustand stores
  apps/web/platform/ ✅ 唯一允许 Next.js API 的地方
  apps/desktop/src/renderer/src/platform/ ✅ 唯一允许 react-router-dom 的地方
```

---

## 四、状态管理架构

### 4.1 双层状态模型

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         状态分层                                             │
├─────────────────────────────┬──────────────────────────────────────────────┤
│  Server State               │  Client / View State                         │
│  (TanStack Query Cache)     │  (Zustand Stores)                            │
├─────────────────────────────┼──────────────────────────────────────────────┤
│  Owner: React Query          │  Owner: Zustand (packages/core/stores/)     │
│  Scope: wsId 限定            │  Scope: 全局（单用户级别）                   │
│  Key 格式: [prefix, wsId, …] │  Key: 无 wsId（client-local）               │
│  staleTime: Infinity (默认)  │  生命周期: session 内持续存在                │
├─────────────────────────────┼──────────────────────────────────────────────┤
│  Issues (all/my/table)      │  Filters (status/priority/assignee)          │
│  Agents                     │  Drafts (issue form state)                   │
│  Workspaces                 │  Modals / Dialogs                            │
│  Inbox                      │  Tab Layout (desktop)                        │
│  Members                    │  Navigation History                          │
│  Projects                   │  Active Session Pointer                      │
│  Chats                      │  Current Workspace (mirrored for headers)    │
│  Labels / Properties        │                                              │
└─────────────────────────────┴──────────────────────────────────────────────┘
```

### 4.2 状态操作策略矩阵

```
┌──────────────────────┬───────────────────────┬──────────────────────────────┐
│  操作类型             │  策略                  │  触发条件                      │
├──────────────────────┼───────────────────────┼──────────────────────────────┤
│ 字段 patch            │ 乐观更新               │  ① 结果可预测  ② 同屏操作     │
│ (status/assignee/etc) │  (patch cache first)   │  ③ 失败率低      ④ 回滚简单   │
│                      │  rollback on fail      │  → invalidate uncertain caches│
│                      │  invalidate on settle  │     on settle                 │
├──────────────────────┼────────────────────────┼──────────────────────────────┤
│ 创建 / 删除 / 离开    │ 等待服务器              │  导航或清理必须在响应后执行    │
│                      │  await → navigate      │  不可乐观删除实体             │
├──────────────────────┼────────────────────────┼──────────────────────────────┤
│ 聊天消息发送          │ pending message 模式   │  立即渲染 + 可见 pending 态   │
│                      │                        │  失败时重试（非静默乐观）      │
├──────────────────────┼────────────────────────┼──────────────────────────────┤
│ WebSocket 事件        │ patch / invalidate     │  禁止 mirror 到 Zustand       │
│                      │ Query Cache            │  仅允许清除 client-owned ptr  │
│                      │                        │  (单一响应者 + self-guard)    │
├──────────────────────┼────────────────────────┼──────────────────────────────┤
│ 重连恢复              │ 全量 invalidate        │  清除所有 wsId 相关缓存        │
│                      │ invalidateWorkspace    │  触发重新加载完整工作空间状态  │
│                      │ ScopedQueries          │                              │
└──────────────────────┴───────────────────────┴──────────────────────────────┘
```

---

## 五、请求生命周期（完整时序）

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  HTTP/Mutation 请求生命周期                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Client                                    Go Server                        │
│   │                                           │                              │
│   │  1. fetch('/api/issues/:id', PATCH {status})                          │
│   │─────────────────────────────────────────>│                              │
│   │                                           │  2. Chi 中间件栈:              │
│   │                                           │     a. auth middleware        │
│   │                                           │     b. workspace scope         │
│   │                                           │        (X-Workspace-ID header) │
│   │                                           │     c. rate limit              │
│   │                                           │     d. CORS/origin check       │
│   │                                           │                              │
│   │                                           │  3. Handler 路由解析           │
│   │                                           │     (handler/issue.go →       │
│   │                                           │      updateIssue())           │
│   │                                           │                              │
│   │                                           │  4. Service 层业务逻辑         │
│   │                                           │     - validate inputs         │
│   │                                           │     - permission check        │
│   │                                           │     - transaction             │
│   │                                           │                              │
│   │                                           │  5. sqlc → Postgres           │
│   │                                           │     UPDATE issues SET …       │
│   │                                           │     RETURNING *               │
│   │                                           │                              │
│   │  6. HTTP 200 + response JSON              │                              │
│   │<─────────────────────────────────────────│                              │
│   │                                                                           │
│   │  7. (若乐观更新) patch React Query Cache  │                              │
│   │     展示预期结果                            │                              │
│   │                                                                           │
│   │                                           │  8. Publish Event to Bus    │
│   │                                           │     events.Bus.Publish({     │
│   │                                           │       type: "issue:updated", │
│   │                                           │       workspace_id,           │
│   │                                           │       payload                │
│   │                                           │     })                       │
│   │                                           │                              │
│   │                                           │  9. Event Bus → Subscribers │
│   │                                           │     - autopilot_listeners   │
│   │                                           │     - broadcast to Hub      │
│   │                                           │                              │
│   │  10. WebSocket 推送事件                   │                              │
│   │<───────────────────────────────────────────────────────────────────┐     │
│   │                                                                  │     │
│   │              ┌──────────────┐       ┌──────────────┐              │     │
│   │              │ Local Hub    │       │ Redis Relay  │              │     │
│   │              │ (fast path)  │──────>│ (multi-node) │              │     │
│   │              └──────────────┘       └──────┬───────┘              │     │
│   │                                             │                      │     │
│   │                    ┌────────────────────────┼──────────────┐      │     │
│   │                    │                        │              │      │     │
│   │                    ▼                        ▼              ▼      │     │
│   │              Client A (same            Client B (other    Client C
│   │              node)                     node)               (mobile)
│   │                    │                        │              │
│   │                    └─────────► update Cache ◄──────────────┘      │
│   │                                                                         │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 六、实时同步架构（深度解析）

### 6.1 服务端 Hub（realtime/hub.go，1071行）

```
┌────────────────────────────────────────────────────────────────────────────┐
│                     Workspace WebSocket Hub                                │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  连接建立流程:                                                               │
│  ┌─────────────┐    ┌──────────────┐    ┌──────────────┐                  │
│  │ HTTP Upgrade │───>│ First Msg    │───>│ Auth         │                  │
│  │ :/ws         │    │ (auth)       │    │ (JWT/PAT)    │                  │
│  └─────────────┘    └──────────────┘    └──────┬───────┘                  │
│                                                 │                           │
│                                                 ▼                           │
│                                         ┌───────────────┐                  │
│                                         │ IsMember?     │                  │
│                                         │ (workspace)   │                  │
│                                         └───────┬───────┘                  │
│                                                 │                             │
│                                                 ▼                             │
│                                         ┌───────────────┐                  │
│                                         │ Create Client │                  │
│                                         │ + Auto-sub    │                  │
│                                         │ workspace:id  │                  │
│                                         │ + user:id     │                  │
│                                         └───────────────┘                  │
│                                                                            │
│  消息帧协议:                                                                │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │  subscribe  { scope: "workspace", id: "ws-uuid" }            │          │
│  │  subscribe  { scope: "task",       id: "task-uuid" }         │          │
│  │  subscribe  { scope: "chat",       id: "session-uuid" }      │          │
│  │  unsubscribe { ... }                                         │          │
│  │  ping / pong                                                     │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                                                                            │
│  广播策略:                                                                  │
│  • BroadcastToScope(type, id, msg) → 精准房间广播                          │
│  • fanoutAll(msg)                      → 全连接广播 (daemon 事件)           │
│  • fanoutUser(userID, excludeWs)       → 按用户广播                         │
│  • slow client eviction (send full)    → 优雅踢出                           │
│                                                                            │
│  Dedup 机制:                                                                │
│  • Client.seenIDs: LRU(128) 记录已投递 event_id                             │
│  • DualWriteBroadcaster: 本地快路径先投递 + Redis 再投递时去重               │
│                                                                            │
│  安全:                                                                      │
│  • Origin 白名单 (ALLOWED_ORIGINS / CORS_ALLOWED_ORIGINS)                   │
│  • X-Forwarded-Host 仅信任受信代理                                          │
│  • inboundReadLimit = 64KB (防 OOM)                                       │
│  • writeWait=10s, pongWait=60s, pingPeriod=54s                              │
└────────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Redis Relay（redis_relay.go，699行）

```
┌────────────────────────────────────────────────────────────────────────────┐
│                  Redis Stream 多实例广播                                     │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  模式选择 (REALTIME_RELAY_MODE):                                           │
│  ┌──────────┬─────────────────────────────────────────────────────────┐    │
│  │ sharded  │ 默认模式。每个 scope 一个 Redis Stream，分片消费          │    │
│  │ dual     │ 本地 Hub 快路径 + Redis 交叉节点广播                      │    │
│  │ legacy   │ 纯 Redis Stream（无本地 fast path）                      │    │
│  └──────────┴─────────────────────────────────────────────────────────┘    │
│                                                                            │
│  Stream 命名:                                                               │
│  ws:scope:{scopeType}:{scopeID}:stream                                      │
│                                                                            │
│  消息 Envelope:                                                             │
│  { event_id, event_type, scope, scope_id, workspace_id,                    │
│    actor_id, created_at, node_id, payload_json }                           │
│                                                                            │
│  消费者生命周期:                                                            │
│  • onFirstSubscriber → startConsumer() (XREADGROUP BLOCK 5s)               │
│  • onLastSubscriber  → stopConsumer()                                      │
│  • Heartbeat 每 30s，TTL 90s                                              │
│  • 失败恢复：NOGROUP → 自动重建 consumer group                              │
│                                                                            │
│  流保留:                                                                    │
│  • StreamMaxLen + Approx trim                                             │
│  • TTL (StreamTTL) 防止长期泄漏                                             │
│  • consumerSweeper 扫描残留流                                              │
└────────────────────────────────────────────────────────────────────────────┘
```

### 6.3 客户端 Sync（use-realtime-sync.ts，1778行）

```
┌────────────────────────────────────────────────────────────────────────────┐
│                  Web/Desktop 实时同步核心                                    │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  两层订阅架构:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐       │
│  │ Layer 1: ws.onAny() + refreshMap                                │       │
│  │  • 按 event 前缀去抖 (100ms)                                     │       │
│  │  • 30+ 前缀映射到 query invalidation                             │       │
│  │  • 例: "task:" → invalidate agentTaskSnapshot + workingAgents    │       │
│  │        "label:" → invalidate labels + issues + agents + skills   │       │
│  └─────────────────────────────────────────────────────────────────┘       │
│  ┌─────────────────────────────────────────────────────────────────┐       │
│  │ Layer 2: ws.on(event, handler) 精确处理器                       │       │
│  │  • issue:updated → onIssueUpdated(qc, wsId, issue, flags)       │       │
│  │  • comment:created → invalidateTimeline + update issue lists    │       │
│  │  • chat:message → batch 100ms flush window                      │       │
│  │  • inbox:new → handleInboxNew (native OS banner + mute check)   │       │
│  └─────────────────────────────────────────────────────────────────┘       │
│                                                                            │
│  关键设计决策:                                                              │
│  • refetchType: "none" 防止活跃 IssueDetail 在每次评论事件时全量拉取       │
│  • task:message 不在 onAny 路径（高频流式），仅特定事件处理                  │
│  • chat:quick_actions 先发 cancelQueries 再 setQueryData 避免竞态            │
│  • inbox:new 源 wsId ≠ 当前 wsId → 必须用 item.workspace_id 而非 getCurrent│
└────────────────────────────────────────────────────────────────────────────┘
```

### 6.4 Mobile 实时差异

| 维度 | Web/Desktop | Mobile |
|------|-------------|--------|
| Sync hook | 中心化 `use-realtime-sync` | 无，每个 feature 独立 |
| 挂载粒度 | 全局一套 | 两级: Listing-level + Per-record |
| 策略 | 可大范围 invalidate | Patch > Invalidate（蜂窝成本） |
| updaters | `packages/core/issues/ws-updaters.ts` | `apps/mobile/data/realtime/`（镜像，不 import） |
| 重连 | `invalidateWorkspaceScopedQueries` 全量 | 每个 hook 独立 `ws.onReconnect()` |

---

## 七、Autopilot 编排系统（深度）

### 7.1 触发链

```
┌────────────────────────────────────────────────────────────────────────────┐
│  Trigger Ingress                                                           │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  manual/API dispatch                                                       │
│  └─ POST /api/autopilots/:id/run                                           │
│                                                                            │
│  webhook dispatch                                                          │
│  └─ POST /api/autopilots/:id/webhook (含 IP 白名单)                         │
│                                                                            │
│  schedule trigger                                                          │
│  └─ cron expression + timezone                                             │
│     → scheduler/jobs_autopilot.go 计算 planned_at                          │
│     → sys_cron_executions 表 lease 记账                                     │
│     → 唯一键 (trigger_id, planned_at) 防重复                                 │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────────────────┐
│  Admission (service/autopilot.go: DispatchAutopilot)                        │
├────────────────────────────────────────────────────────────────────────────┤
│  1. shouldSkipDispatch()  — 检查 paused/archived/skip conditions           │
│  2. quota check         — 检查月度/日度配额                                │
│  3. readiness check     — daemon runtime 是否可用                          │
│                                                                            │
│  任一检查失败 → status=skipped，记录原因，不创建下游工作                     │
└────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────────────────┐
│  Persist Run                                                               │
├────────────────────────────────────────────────────────────────────────────┤
│  INSERT INTO autopilot_runs (id, autopilot_id, status, ...)               │
│  幂等性: occurrence_id UNIQUE KEY 防止重入                                   │
│                                                                            │
│  关键: run 记录先于下游 enqueue，确保崩溃后可恢复                             │
└────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────────────────┐
│  Branch Execution                                                          │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  execution_mode = create_issue                                             │
│  ├─ BEGIN TRANSACTION                                                      │
│  │   INSERT INTO issues (workspace_id, origin_type='autopilot', ...)       │
│  │   UPDATE autopilot_runs SET issue_id = ?                                │
│  │   COMMIT                                                                │
│  │   → event: issue:created                                               │
│  │   → task enqueue (AgentTask)                                            │
│  └─ Daemon Claim (异步)                                                    │
│                                                                            │
│  execution_mode = run_only                                                 │
│  ├─ INSERT INTO agent_tasks (workspace_id, autopilot_run_id, ...)         │
│  │   UPDATE autopilot_runs SET task_id = ?                                │
│  │   → daemon wakeup (WebSocket event)                                     │
│  └─ Daemon Claim (异步)                                                    │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────────────────┐
│  Run Finalization (cmd/server/autopilot_listeners.go)                       │
├────────────────────────────────────────────────────────────────────────────┤
│  监听以下事件并调用 SyncRunFromIssue / SyncRunFromTask:                      │
│  • issue:updated (status=done/in_review/cancelled/blocked)                  │
│  • task:completed / task:failed / task:cancelled                            │
│  • linked-issue recovery (create_issue 失败时)                              │
│                                                                            │
│  状态机:                                                                    │
│  skipped → issue_created → running → completed / failed                    │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 八、Daemon 执行平面

```
┌────────────────────────────────────────────────────────────────────────────┐
│                    Daemon 任务生命周期                                       │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐                 │
│  │ Queued  │───>│ Claimed │───>│ Running │───>│Reported │                 │
│  │         │    │         │    │         │    │         │                 │
│  │ 服务端   │    │ Daemon  │    │ CLI     │    │ 状态    │                 │
│  │ 写入     │    │ 领用    │    │ 进程执行 │    │ 同步    │                 │
│  └─────────┘    └─────────┘    └─────────┘    └────┬────┘                 │
│                                                    │                        │
│  Task 字段:                                        │                        │
│  • status: queued/claimed/running/completed/failed │                        │
│  • workspace_id, agent_id, issue_id (可选)         │                        │
│  • command, args, env vars                         │                        │
│  • work_dir (隔离的工作目录)                         │                        │
│                                                    │                        │
│  关键分离:                                          │                        │
│  任务完成 ≠ Issue 完成                               │                        │
│  (Issue 可进入 review、保持 open、重试)              │                        │
│                                                                            │
│  Batch Claim 优化:                                                            │
│  • task_batch_claim.go 支持批量领用以减少竞争     │
│  • 并发限制: agent concurrency per-runtime       │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 九、事件系统架构

### 9.1 进程内事件总线（events/bus.go）

```go
// Event struct
type Event struct {
    Type        string  // e.g. "issue:created", "inbox:new"
    WorkspaceID string  // 路由到正确 Hub room
    ActorType   string  // "member" | "agent" | "system"
    ActorID     string
    Payload     any     // JSON-serializable
    // 可选作用域 hint（phase 1 MUL-1138）
    TaskID        string
    ChatSessionID string
}

// Bus struct
type Bus struct {
    mu             sync.RWMutex
    listeners      map[string][]Handler  // 按类型注册
    globalHandlers []Handler             // SubscribeAll 全局监听
}

// 特性:
// • 同步调用，注册顺序执行
// • 单个 handler panic 被 recover，不影响其他 handler
// • 类型专属 handler 先于全局 handler 执行
```

### 9.2 已注册的监听器

| 监听器 | 文件 | 监听事件 |
|--------|------|---------|
| AutopilotSync | `cmd/server/autopilot_listeners.go` | `issue:updated`, `task:completed/failed/cancelled` |
| ScheduleJobs | `internal/scheduler/` | 定时触发 autopilot/plugin hook |
| TaskFinalize | `internal/service/task.go` | `task:completed/failed/cancelled` → 更新关联 Issue |
| ChannelMedia | `internal/service/channel_media_reconciler.go` | 多媒体内容合并 |
| Notification | `internal/service/` | `inbox:new` → 推送通知 |

---

## 十、数据库设计规则

### 10.1 硬性约束

```
┌────────────────────────────────────────────────────────────────────────────┐
│  约束 #1: 无数据库外键                                                       │
├────────────────────────────────────────────────────────────────────────────┤
│  • 禁止 FOREIGN KEY / REFERENCES / ON DELETE CASCADE                        │
│  • 关系在应用层显式维护                                                       │
│  • 事务内原子执行: INSERT parent → DELETE children → INSERT child           │
│  • 原因: 迁移 runner 在非事务模式下运行（支持 CONCURRENTLY）                  │
└────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────┐
│  约束 #2: 并发索引创建                                                        │
├────────────────────────────────────────────────────────────────────────────┤
│  • 每个索引单独迁移文件                                                       │
│  • CREATE [UNIQUE] INDEX CONCURRENTLY                                       │
│  • 禁止在事务内或多语句字符串中执行                                             │
│  • PostgreSQL 拒绝事务内 CONCURRENTLY，会报错                                  │
└────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────┐
│  约束 #3: 条件迁移幂等性                                                      │
├────────────────────────────────────────────────────────────────────────────┤
│  • IF NOT EXISTS / IF EXISTS 用于条件对象                                     │
│  • 跳过的迁移仍记录在 schema_migrations                                       │
│  • 后续迁移必须容忍对象缺失                                                    │
└────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────┐
│  约束 #4: UUID 分类处理                                                       │
├────────────────────────────────────────────────────────────────────────────┤
│  • 可能为用户输入 (path param): parseUUIDOrBadRequest(w, s, name)            │
│  • 可信 round-trip (sqlc result): parseUUID(s) → panic on invalid           │
│  • 外部代码: util.ParseUUID(s) → (pgtype.UUID, error)                       │
│  • 人类可读 ID: dbid package                                                  │
└────────────────────────────────────────────────────────────────────────────┘
```

### 10.2 核心数据模型关系（应用层维护）

```
Workspace ──(1:N)──> Issue
Workspace ──(1:N)──> Agent
Workspace ──(1:N)──> Member
Workspace ──(1:N)──> Project
Workspace ──(1:N)──> Autopilot
Workspace ──(1:N)──> ChatSession

Issue ──(N:1)──> Assignee (polymorphic: assignee_type + assignee_id)
                → member 或 agent

Issue ──(1:N)──> Comment
Issue ──(1:N)──> Task
Issue ──(1:N)──> ActivityLog
Issue ──(N:M)──> Label (via join table)
Issue ──(N:M)──> Subscriber (via join table)

AgentTask ──(N:1)──> Agent
                  ──(N:1)──> AutopilotRun (optional)
                  ──(N:1)──> Issue (optional)

AutopilotRun ──(1:N)──> AgentTask
                ──(1:1)──> Issue (create_issue mode)
```

---

## 十一、平台路由体系

### 11.1 Web (Next.js App Router)

```
/app
├── (auth)/               # 认证前置路由 (/login, /signup)
├── auth/                 # 认证 API routes
├── billing/              # 计费管理
├── [workspaceSlug]/      # Workspace 作用域路由
│   ├── issues/           # 问题列表/详情
│   ├── chat/             # 聊天
│   ├── agents/           # Agent 管理
│   ├── settings/         # 设置
│   └── ...
└── platform/             # 平台专属 API (唯一允许 next/* 的地方)
```

### 11.2 Desktop (Electron)

```
/src/
├── main/                 # Main Process
│   ├── bootstrap.ts      # 启动、窗口管理、IPC 注册
│   └── daemon.ts         # Daemon 生命周期
├── preload/              # Preload 脚本 (contextBridge)
└── renderer/
    └── src/
        ├── pages/        # 页面组件
        ├── components/   # 桌面专属组件
        ├── hooks/        # 桌面专属 hooks
        ├── stores/       # Zustand stores (window-overlay)
        └── platform/     # 路由适配 (唯一允许 react-router-dom 的地方)
            ├── routes.tsx         # 路由表
            └── navigation.tsx     # useNavigation 实现
```

Desktop 路由三分类:
- **Session routes**: `/:slug/issues` 等 workspace-scoped tab 目标
- **Transition flows**: pre-workspace 一次性操作（create workspace, accept invite）→ `WindowOverlay` 状态
- **Error/stale states**: stale tab 自动丢弃 stale tab group，不渲染错误页

### 11.3 Mobile (Expo/RN)

```
/app/
├── (app)/
│   └── [workspace]/
│       ├── _layout.tsx     # RealtimeSubscriptions 挂载点
│       ├── issues/         # 问题列表
│       ├── issue/
│       │   └── [id]/       # Issue 详情
│       │       └── picker/ # FormSheet 路由 (RNR migration)
│       └── chat/           # 聊天
├── _layout.tsx             # Auth provider + RealtimeProvider
└── data/
    ├── api.ts              # ApiClient + fetchValidated/fetchValidatedWith
    ├── queries/            # queryKeys 工厂
    ├── mutations/          # mutations
    └── realtime/           # 独立 ws-updaters
```

---

## 十二、API 兼容性防御层

```
网络响应 JSON
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│  Zod Schema Validation (packages/core/api/schema.ts)    │
│  parseWithFallback(response, schema, fallback)          │
├─────────────────────────────────────────────────────────┤
│  • 未知字段: 被 zod .passthrough() 保留但不报错          │
│  • 缺失字段: fallback 对象提供默认值                     │
│  • 类型漂移: enum switch 带 default branch               │
└─────────────────────────────────────────────────────────┘
    │
    ▼
结构化 TypeScript 对象 T
    │
    ▼
React 组件 (optional chaining, explicit boolean checks)
```

**设计原则**: 安装的 Desktop 客户端可能连接更新的后端，响应解析必须容忍漂移。禁止直接 `as T` 强制类型转换。

---

## 十三、Engineering Invariants（设计铁律）

```
┌────┬─────────────────────────────────────────────────────────────────────┐
│ #  │ 原则                                                                 │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 1  │ Postgres owns facts                                                  │
│    │ Redis/Hub/Query cache/stores 只是分发或展示层，不是新权威               │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 2  │ Admission precedes side effects                                      │
│    │ 状态/触发器/配额/权限/就绪性检查 → 再创建下游工作                       │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 3  │ Every workspace query carries wsId                                   │
│    │ 路由 slug 选上下文，member check 做权限，query key 防跨空间碰撞        │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 4  │ Compatibility belongs at API edges                                   │
│    │ Zod schema + parseWithFallback 处理响应漂移；UI enum 带 default      │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 5  │ Client state is not server state                                     │
│    │ Zustand 只存 filters/drafts/modals/navigation；不 mirror server 实体 │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 6  │ Relationships are explicit                                           │
│    │ 无 FK/CASCADE；服务层显式验证和清理；事务保原子性                     │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 7  │ Workspace identity is route-driven                                   │
│    │ Platform stores 只 mirror slug/id 用于 header/storage namespace     │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 8  │ Mutation semantics follow user movement                              │
│    │ 可预测同屏变更→乐观；创建/删除/导航→等服务器响应                      │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 9  │ High-frequency events batch                                         │
│    │ task:message 100ms flush window；避免每帧一个 cache 写入             │
├────┼─────────────────────────────────────────────────────────────────────┤
│10  │ Test helpers own DB row construction                                │
│    │ server/internal/testutil/dbfx.Issue/Task/Insert 替代手写 SQL       │
└────┴─────────────────────────────────────────────────────────────────────┘
```

---

## 十四、开发与验证流程

```
开发环境:
  make up C=api,web,daemon,desktop   # 分配端口 + DB + 验证健康
  make dev                            # auto-setup + 前台启动全部
  pnpm dev:web                        # 仅 web (Turbo filter)
  pnpm dev:desktop                    # 仅 desktop
  pnpm dev:mobile                     # 仅 mobile (Expo)

验证管道:
  pnpm typecheck  →  TypeScript 全量检查
  pnpm test       →  Turborepo TS 单元测试 (Vitest)
  make test       →  Go 单元测试
  pnpm exec playwright test  →  E2E (Playwright)
  make check      →  全量验证 (typecheck + test + lint + knip)

发布:
  pnpm build              # 构建 (排除 mobile)
  git tag v0.x.x && push  → release.yml 自动发布二进制 + Homebrew tap
  mobile-v*.*.* tag       → EAS build + submit (独立 cadence)
```

---

## 十五、核心路径速查

### 服务端
| 关注点 | 路径 |
|--------|------|
| 启动入口 | `server/cmd/server/main.go` |
| HTTP 路由注册 | `server/internal/handler/*.go`（按域分文件）|
| 业务服务层 | `server/internal/service/*.go` |
| 事件总线 | `server/internal/events/bus.go` |
| Workspace WS Hub | `server/internal/realtime/hub.go` |
| Redis Relay | `server/internal/realtime/redis_relay.go` |
| Daemon WS Hub | `server/internal/daemonws/hub.go` |
| Autopilot 调度 | `server/internal/scheduler/jobs_autopilot.go` |
| Autopilot 监听 | `server/cmd/server/autopilot_listeners.go` |
| 迁移 runner | `server/internal/migrations/migrations.go` |

### 前端共享层
| 关注点 | 路径 |
|--------|------|
| 实时同步核心 | `packages/core/realtime/use-realtime-sync.ts` |
| WS 客户端 | `packages/core/api/ws-client.ts` |
| API Schema | `packages/core/api/schema.ts` |
| Issue 查询 | `packages/core/issues/queries.ts` |
| Issue WS 更新器 | `packages/core/issues/ws-updaters.ts` |
| Inbox 去重 | `packages/core/inbox/queries.ts` (`deduplicateInboxItems`) |
| 导航适配 | `packages/views/platform/NavigationAdapter.tsx` |
| 布局守卫 | `packages/views/layout/DashboardGuard.tsx` |

### 客户端专属
| 关注点 | Web | Desktop | Mobile |
|--------|-----|---------|--------|
| 路由入口 | `apps/web/app/` | `apps/desktop/src/renderer/src/platform/routes.tsx` | `apps/mobile/app/` (Expo Router) |
| 平台 API | `apps/web/platform/` | `apps/desktop/src/renderer/src/platform/` | `apps/mobile/data/api.ts` |
| WS Provider | `packages/core/` (共享) | 同 Web | 独立 `RealtimeProvider` |
| 状态 store | `packages/core/` (共享) | 同 Web | `apps/mobile/data/stores/` |
| Mobile 预飞规范 | — | — | `apps/mobile/CLAUDE.md` |