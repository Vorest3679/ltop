# 00 Foundation 蓝图

> 状态：`F0` 进行中；其余节点等待 Manager 逐个调研与分发。
> 本文件是机器/AI 可读的事实源，人类可读的系统架构版本见 [blueprint.html](./blueprint.html)。
> HTML 由 [blueprint.archify.json](./blueprint.archify.json) 经 Archify 生成；更新拓扑时先改本文件，再同步候选 JSON 并重新 finalize。

## 1. 系统模块单向依赖

```mermaid
flowchart LR
  subgraph contract["契约层"]
    schema["packages/schema<br/>Zod v4 + oRPC contract"]
  end

  subgraph domain["领域与存储"]
    core["packages/core<br/>脱敏 / 计费 / Span 树 / 导出"]
    storage["packages/storage<br/>Kysely + #sqlite + Worker"]
  end

  subgraph runtime["宿主与采集"]
    server["packages/server<br/>Fastify + oRPC + SseHub"]
    adapterCore["packages/adapter-core<br/>有界队列 / 微批上报"]
    adapterAcp["packages/adapter-acp<br/>ACP 状态机 / stdio proxy"]
    adapterHarness["packages/adapter-*<br/>harness 事件映射"]
  end

  subgraph surfaces["用户界面"]
    web["apps/web<br/>React 19 + Canvas 瀑布图"]
    cli["packages/cli<br/>citty / Ink TUI / proxy"]
  end

  harness["Harness Agent"] --> adapterHarness
  harness --> adapterAcp
  adapterHarness --> adapterCore
  adapterAcp --> adapterCore
  adapterCore -->|"POST /v1/ingest"| server
  otlp["OTLP / NDJSON 输入"] --> server

  server --> core
  server --> storage
  server --> schema
  core --> schema
  storage --> schema
  adapterCore --> schema
  adapterAcp --> schema
  adapterHarness --> schema
  web -->|"contract"| schema
  web -->|"oRPC / SSE"| server
  cli --> server
  cli --> schema
  cli --> adapterAcp
```

依赖方向只允许指向下方或同层契约；`schema` 不依赖任何内部包，`adapter-core` 不引入 `kysely` / `fastify` / `@orpc/server`。

## 2. 任务 DAG（纵向切片）

> 旧版 `T1–T10` 以 package/层为单位，单节点必然超过 15 文件，已废弃。
> 新节点按“可独立验收的纵向切片”或“可独立构建/测试的基础设施切片”拆分；每个节点都必须能单独验收。

```mermaid
flowchart TD
  subgraph foundation["Foundation：可构建 / 可测试的最小骨架"]
    F0["F0 规范与协作基线<br/>AGENTS / coding-style / graph"]
    F1["F1 Workspace 与工具链<br/>pnpm + vp + tsconfig + lint/format"]
    F2["F2 schema 骨架与核心契约<br/>Span / Session / Event / JSON Schema"]
    F3["F3 storage 骨架<br/>Kysely + #sqlite + migrations"]
    F4["F4 server 骨架<br/>Fastify + 生命周期 + 安全头"]
    F5["F5 web 骨架<br/>React + DataSource + App Shell"]
    F6["F6 adapter-core 骨架<br/>有界队列 + 微批"]
    F7["F7 cli 骨架<br/>citty + serve/doctor"]
  end

  subgraph data["数据进入与查询"]
    C1["C1 Ingest → 持久化<br/>OTLP/NDJSON + spans 写入"]
    C2["C2 Query API + CLI query --json<br/>repository + oRPC + 版本化 JSON"]
    C6["C6 脱敏 + 四维计费<br/>ingest 边界 + 成本展示"]
  end

  subgraph ui["Web / TUI 纵向切片"]
    C3["C3 Session 列表 + Span 树"]
    C4["C4 Waterfall Canvas + SSE 实时流"]
    C5["C5 Span 详情 + 跨 Run Diff"]
    C9["C9 单文件 HTML 离线导出"]
    C10["C10 Ink TUI<br/>live list + detail"]
  end

  subgraph adapters["Adapter 与运维"]
    C7["C7 ACP Proxy<br/>状态机 + stdio"]
    C8["C8 首个 Harness Adapter"]
    C11["C11 端口三态恢复 + 优雅停机"]
  end

  C12["C12 端到端验收<br/>契约 / 安全 / 性能 / Lighthouse"]

  F0 --> F1
  F1 --> F2
  F2 --> F3
  F2 --> F4
  F2 --> F5
  F2 --> F6
  F4 --> F7

  F2 --> C1
  F3 --> C1
  F4 --> C1
  F2 --> C2
  F3 --> C2
  F4 --> C2
  F7 --> C2
  C1 --> C6
  F2 --> C6

  C2 --> C3
  F5 --> C3
  C3 --> C4
  F4 --> C4
  C2 --> C5
  F5 --> C5
  C3 --> C9
  C5 --> C9
  F5 --> C9
  C2 --> C10
  F7 --> C10

  F6 --> C7
  F7 --> C7
  F6 --> C8
  F2 --> C8
  F4 --> C11

  C1 --> C12
  C2 --> C12
  C4 --> C12
  C5 --> C12
  C7 --> C12
  C8 --> C12
  C9 --> C12
  C10 --> C12
  C11 --> C12

  classDef done fill:#123d2b,stroke:#34d399,color:#ecfdf5
  classDef active fill:#3b2f0b,stroke:#fbbf24,color:#fffbeb
  classDef pending fill:#1f2937,stroke:#64748b,color:#e5e7eb

  class F0 active
  class F1,F2,F3,F4,F5,F6,F7,C1,C2,C3,C4,C5,C6,C7,C8,C9,C10,C11,C12 pending
```

## 3. 节点元数据

| id | 切片 | 文件预算 | 依赖 | 并行 / 竞态 | 验收标准 |
| --- | --- | --- | --- | --- | --- |
| F0 | 规范与协作基线 | 8 | — | — | AGENTS、coding-style、graph/issue、`.gitattributes` 可用；`git diff --check` 通过 |
| F1 | Workspace 与工具链 | 8–10 | F0 | — | `pnpm install`、`vp check`、`vp test`、`vp run build` 在空骨架可跑通 |
| F2 | schema 骨架与核心契约 | 8–12 | F1 | 与 F5/F6 可并行 | Zod v4 解析、JSON Schema 导出、核心契约测试通过 |
| F3 | storage 骨架 | 8–12 | F2 | 与 F4/F5/F6 可并行 | 内存库 migration、热冷分表、`#sqlite` 条件导出可测 |
| F4 | server 骨架 | 8–10 | F2 | 与 F3/F5/F6 可并行 | Fastify 启动、loopback、Host/Origin/Action 头校验通过 |
| F5 | web 骨架 | 8–12 | F2 | 与 F3/F4/F6 可并行 | 构建通过；App Shell 与 DataSource mock 可渲染 |
| F6 | adapter-core 骨架 | 6–8 | F2 | 与 F3/F4/F5 可并行 | 有界队列、微批、溢出计数；失败不抛宿主 |
| F7 | cli 骨架 | 6–8 | F4 | 等 F4 | `serve` / `doctor` 可运行；`stdout` 纯净 |
| C1 | Ingest → 持久化 | 12–15 | F2, F3, F4 | 与 C2 可并行；先于 C6 | OTLP JSON/Protobuf/gzip 与 NDJSON 可落库，查询可见 |
| C2 | Query API + CLI `query --json` | 10–14 | F2, F3, F4, F7 | 与 C1 可并行 | 版本化 JSON 契约、只读查询、2xx 响应 |
| C3 | Session 列表 + Span 树 | 10–14 | C2, F5 | 与 C5 可并行 | Playwright 可见会话列表；Span 树虚拟滚动正常 |
| C4 | Waterfall Canvas + SSE | 12–15 | C3, F4 | 等 C3 | >3000 span 仍可交互；SSE 心跳/断连恢复 |
| C5 | Span 详情 + 跨 Run Diff | 10–14 | C2, F5 | 与 C3 可并行 | prompt/completion diff、工具入参出参、成本拆分可见 |
| C6 | 脱敏 + 四维计费 | 10–14 | C1, F2 | 等 C1，避免与 ingest 同时改 | 敏感字段落盘前脱敏；四维 token/cost 与 `cost_unpriced` 区分 |
| C7 | ACP Proxy | 10–14 | F6, F7 | 与 C8 可并行 | ACP JSON-RPC 帧透传；状态机配对与 span 记录正确 |
| C8 | 首个 Harness Adapter | 6–10 | F6, F2 | 与 C7 可并行 | harness 事件映射为统一 Span；观测器故障不影响宿主 |
| C9 | 单文件 HTML 离线导出 | 12–15 | C3, C5, F5, F7 | 等 C3/C5 | 导出的单文件可离线回放，与 Web 渲染一致 |
| C10 | Ink TUI | 10–14 | C2, F7 | 与 C3–C5 可并行 | Alternate Screen、100–200ms 节流、`stdout` 纯净 |
| C11 | 端口三态恢复 + 优雅停机 | 8–12 | F4 | 与 C1–C10 可并行 | 同版本复用/旧版本接管/陌生端口回退；SIGTERM flush + checkpoint |
| C12 | 端到端验收 | 6–10 | C1–C11 | 最后执行 | E2E、安全清单、性能报告、Lighthouse 证据归档 |

## 4. 拆分规则

- **禁止把整个 package、整个 layer 或整个 feature 区域作为一个 task 节点。** 节点必须是可独立验收的纵向切片，或“能构建 / 能测试 / 能启动”的基础设施切片。
- 基础设施节点（F1–F7）只做最小骨架，不提前实现业务逻辑；业务能力全部进入 C 系列切片。
- 文件预算按最坏情况估算，目标 ≤15；超过即拆分，并在 `docs/issue/` 说明原因。
- 纵向切片至少覆盖“输入 → 处理 → 可见结果”中的一段可验收链路，不能只交付无法单独测试的半层代码。
- 切片之间共享契约时，契约变更必须先回写 F2，并通知并行节点；禁止两个节点同时改同一契约文件。

## 5. 并行与竞态

- F3 / F4 / F5 / F6 在 F2 完成后可并行；F7 等 F4。
- C1 与 C2 在 Foundation 完成后可并行；C6 必须等 C1，避免同时改 ingest 路径。
- C3 与 C5 在 C2 完成后可并行；C4 等 C3；C9 等 C3/C5。
- C7 与 C8 可并行；C11 可与 C1–C10 并行；C10 与 C3–C5 可并行。
- C12 必须等所有 C 节点完成。

## 6. 更新记录

| 日期 | 变更 |
| --- | --- |
| 2026-12-07 | 建立 Foundation DAG；F0 认领规范与协作基线 |
| 2026-12-07 | 废弃 T1–T10 大节点，改为 F0–F7 + C1–C12 纵向切片；单节点预算 ≤15 文件 |
