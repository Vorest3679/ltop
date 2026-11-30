# Agent 运行时观测系统：技术栈选型与架构定稿
## 结论

**TypeScript 单体全栈**：Node >= 22.19（兼容 Bun）+ **Fastify**（极薄底层宿主）+ **oRPC**（`@orpc/*`：`RPCHandler` + `OpenAPIHandler` + `eventIterator` SSE + CLI 进程内 `createRouterClient`）+ **Kysely + `#sqlite`**（`node:sqlite` / `bun:sqlite`，WAL + `worker_threads` 读写分离 + 热冷分表）+ **Zod v4** + **React 19 / Vite+** + **Ink（TUI）**，由 **Vite+ (`vp`) + pnpm workspace** 统一组织，npm（`npx`）为主分发入口。

数据模型建立在 **OpenTelemetry GenAI semantic conventions** 之上，吸纳 `pi-telemetry`（`sensitive` / `cardinality`）、`omp-stats`（四维 Cache 计费 + `cost_unpriced`）与 **ACP**（`tool_kind` / `locations` / `human_approval` / session fork）的运行时语义。Go 不进入第一版，仅保留为 ingest 横向扩展时的可替换件。

一句话定位：**agent 的 DevTools**——不是又一个 LLM tracing，而是跨 harness、span 级、可回放的运行时观测器。

---

## 1. 技术栈定稿

| 层 | 选型 | 理由 |
|---|---|---|
| 运行时 | Node >= 22.19（兼容 Bun） | 对齐 pi / dsh 底线，目标用户环境必然有 Node；核心代码不绑定 Bun 专有 API |
| 工程工具链 | **Vite+ (`vp`) + pnpm workspace** | 统一覆盖 Vite 8/Rolldown（Web 构建）、`tsdown`（库/CLI/adapter 打包 + `.d.ts`）、Vitest、Oxlint/Oxfmt、Vite Task 缓存，与 `dsh` 工具链同源 |
| HTTP 宿主 | **Fastify**（原生 `node:http`） | 极薄协议层：默认 `127.0.0.1:4728`，原生掌控 OTLP `gzip` + `protobuf` + `ndjson` 流式解析、`bodyLimit`、优雅停机、Unix Socket 与 `@fastify/websocket` |
| 应用 API / 实时流 | **oRPC (`@orpc/*`)** | 一套定义同时输出强类型 `RPCHandler`（Web/TUI）与标准 REST `OpenAPIHandler`（`/api/*` + `/openapi.json`）；`@orpc/tanstack-query` 原生整合；`eventIterator` 标准 SSE；原生支持 `BigInt`/`Date`/`Uint8Array`（免 `superjson`）；CLI 无服务时可 `createRouterClient` 进程内直调 |
| 存储引擎 | **Kysely + `#sqlite` 条件导出** | Node 走内置 `node:sqlite`，Bun 走 `bun:sqlite`，**零 `better-sqlite3` / `node-gyp` 编译风险**；Kysely 异步 `Driver` 接口天然支持 `worker_threads` 读写分离与未来平滑迁 Postgres |
| 高吞吐隔离 | **`worker_threads`（1 Writer + N Reader）+ 热冷分表** | 彻底规避同步 SQLite 阻塞主线程：Writer 单线程微批事务 + 受控 `wal_checkpoint(PASSIVE)` + 分片 TTL 清理；`spans` 瘦身热表与 `span_payloads` 压缩冷表分离 |
| Schema | **Zod v4 → JSON Schema** | 单一事实源：产出 TS 类型、runtime 校验、`z.toJSONSchema()` manifest、ingest 校验器 |
| Web UI | React 19 + Tailwind v4 + Vite+ | 产品价值主体，先于 TUI 落地；同一套代码支持 `vite-plugin-singlefile` 导出离线 HTML |
| TUI | **Ink**（React for CLI） | 与 Web 共享 React/TS/Zustand；M0 先出纯文本 `watch`，随后挂 Ink TUI（Alternate Screen Buffer + 100–200ms 节流 + `string-width`） |
| CLI | `citty` + `pino`（仅输出到 `stderr`/文件） | 严格隔离 `stdout`，保障 `query --json` 与 ACP `proxy` stdio 帧不被污染 |
| 分发 | `npx` 主入口；单二进制 / `install.sh` 可选 | 目标用户跑 agent CLI，npm 一定存在 |
| 协议 | **OTLP/HTTP（JSON + Protobuf + gzip）** + NDJSON + **ACP（L4 Proxy）** | M0 零改造吃进 `magpie` 与 `omp` 原生 OTLP 流量，未来通过透明 ACP proxy 通吃全部 ACP Agent |

### 升级阈值（提前定好，不提前优化）

- **Worker 读写分离**：M0 主线程直连 `node:sqlite` + 内存微批先跑通竖切；M1 接入聚合看板 / 高频流时仅替换 `packages/storage` 内的 `Dialect` 为 `WorkerSqliteDialect`，上层业务零改动。
- **Postgres**：单表 span 超过 5000 万行，或按 agent/模型聚合成本查询超过 2s。
- **ClickHouse**：Postgres 上述指标仍不达标时。
- **Go collector**：单机 span 写入持续 > 5k/s、需要团队共享中央 collector、或需作为 sidecar 部署进 K8s。届时只替换 ingest 进程，schema 仍由 TS 生成，UI 与 adapter 不动。

---

## 2. 架构演进与关键反转记录

记录过程中三次明确的技术选型反转，避免后续重复讨论：

| 议题 | 早期倾向 | 最终定稿 | 决定性依据 |
|---|---|---|---|
| **后端语言** | Go 单体（embed SPA + bubbletea） | **TS 单体全栈** | 六家 harness 的深度接入点全为 TS 模块；单语言用 Zod v4 守护唯一的长期资产（Schema），避免双语言撕裂 |
| **Server 框架** | Hono（单层全包）→ Fastify + tRPC v11 | **Fastify 薄宿主 + oRPC** | 调研 `../fork` 后放弃 Hono（`dsh` 用 `node:http`、`magpie` 用 Go `net/http`、`omp-stats` 用 `Bun.serve`、**OpenCode v2 已迁离 Hono**），因为本地工具依赖底层 OTLP protobuf+gzip、SSE 断连、优雅停机、Unix Socket、WS Upgrade 能力，由 Fastify 兜底；应用层从 tRPC 切到 **oRPC**，在保留 TanStack Query / SSE / 进程内直调的同时，原生获得 REST + OpenAPI 3.1、免 `superjson`（原生 `BigInt`）以及 `@orpc/contract` 彻底解耦前后端 |
| **SQLite 驱动** | `better-sqlite3` | **Kysely + `#sqlite`（`node:sqlite` / `bun:sqlite`）+ Worker 隔离** | `better-sqlite3` 在 `npx` 跨 Node 版本安装时易触发 `node-gyp` 翻车；参考 OpenCode v2 的 `#sqlite` 条件导出彻底消除 native 编译；针对同步驱动阻塞风险，利用 Kysely 全异步 `Driver` 边界在 M1 无痛下沉到 `worker_threads`（1 Writer + N Reader） |

---

## 3. 本地 Server 工程规范（端口、安全与生命周期）

吸收 `dsh-host-webserver`、`opencode` v2 与 `omp-stats` 的实战经验，定死以下基线：

1. **单端口复用，默认 `127.0.0.1:4728`**（支持 `--port` / `LTOP_PORT` 覆盖）
   - 同端口承载：Web UI 静态资源、`/rpc/*`（oRPC `RPCHandler` 查询 + `eventIterator` SSE）、`/api/*` 与 `/openapi.json`（oRPC `OpenAPIHandler` 标准 REST）、`POST /v1/traces`（OTLP JSON/Protobuf + gzip）、`POST /v1/ingest`（NDJSON）、`GET /llms.txt`、`GET /manifest.json`、`GET /export/:id.html`。
   - **Fastify 作用域隔离约束**：oRPC 必须挂在独立的 `fastify.register(...)` 子插件作用域中，其 raw body `addContentTypeParser('*', ...)` 严禁污染 `/v1/traces` 与 `/v1/ingest`。
2. **端口冲突三态恢复（参考 `omp-stats`）+ 本地发现文件**
   - 维护 `~/.ltop/server.json`（`{ pid, port, version, startedAt }`）；
   - 启动时按自定义 Identity Header 探测 `4728`：同版本自己 → `reuse`；旧版本自己 → 优雅替换；陌生进程占用 → 不干扰对方，回退到 OS 临时端口（port `0`）并写入发现文件。
3. **本地安全红线（参考 `dsh` & `omp-stats`）**
   - 默认拒绝绑定 `0.0.0.0` / `::`（必须显式参数并打印警告）；
   - 严格校验 `Origin` / `Host` 头防 DNS Rebinding 与跨站窃取本地 prompt；
   - 所有变更/高开销写操作接口强制校验自定义头（`X-Ltop-Action: 1`），且不放行跨站 CORS preflight。
4. **优雅停机与懒加载采集**
   - `SIGINT`/`SIGTERM` 时：拒收新连接 → 强清活跃 SSE（`closeAllConnections`）→ flush 内存微批队列 → 执行 SQLite WAL checkpoint → 退出。
   - 后台轮询型采集（如文件 watch / L0 探测）按活跃订阅懒启停；SSE 每 15s 发 `: keep-alive\n\n` 心跳。

---

## 4. 数据模型与存储原则

不自造孤立 trace schema，以 **OTel GenAI semantic conventions（`gen_ai.*`）** 为底座，结合多端真实需求扩展 agent 语义：

| agent 概念 | 表达方式 |
|---|---|
| session / thread 跨 run | resource 属性 `session.id`，不用 root span 覆盖全程；预留 `parent_session_id` / `forked_from_span_id` 兼容 session fork |
| 子代理树 | 嵌套 span + `gen_ai.agent.name`，完全由 `parent_span_id` 推导，不强制 harness 主动上报 subagent |
| 工具语义分类（ACP 对齐） | `tool.kind`（`read`/`edit`/`execute`/`search`/`fetch`/`other`）+ `tool.locations`（绝对路径数组），瀑布图按语义自动配色 |
| 上下文压缩 | 独立 `context.compaction` event，记录压缩前后 token |
| 人工审批中断 | 独立 `human_approval` span（或 `waiting_human` 区间），总耗时与纯 Agent 耗时分开统计 |
| 重试 / fallback | `link` 指向原 span，不覆盖 |
| 流式输出 | 同时记 TTFT（首字延迟）、thinking 时长与总时长 |
| 四维成本与未定价标记 | 拆分为 `input` / `output` / `cache_read` / `cache_write` 四维计费，并记录 `cost_unpriced` 区分“真免费（$0）”与“未命中价格表” |
| 字段治理元数据（`pi-telemetry`） | Schema 属性声明 `sensitive?: boolean` 与 `cardinality?: "low" \| "high"`，结构化驱动脱敏与索引 |

### 保真度分档与来源渠道

同一个 UI 支持多档数据源，用 `channel` badge 标注来源：
`discover` (L0) | `stream` (L1) | `hook` (L2) | `plugin` (L3) | `acp` (L4) | `otlp`（如 magpie / omp 原生导出）

### 存储热冷分离与数据安全（第一版必须有）

- **热冷分表**：`spans` 仅存定长/短元数据（~300B/行）；prompt、completion、tool 入参出参等大内容单独进 `span_payloads`（超阈值用 `node:zlib` 压缩存 BLOB）。
- **内容 TTL**：元数据长期保留，内容默认 7 天 TTL（Writer Worker 按 `LIMIT 500` 分片清理，不卡主线程）。
- **自动脱敏**：`sensitive: true` 结构化脱敏 + 正则规则（API key、JWT、token、邮箱、手机号），在 ingest 边界执行。
- **控制开关**：`--no-content` 模式、`purge` 命令；采样做在内容层而非 span 层（span 全记，极端背压时先丢 payload 保 span 骨架）。

---

## 5. 产品形态与推进顺序

一套数据与本地 Server，五个命令入口：

```text
ltop serve                  # 启动本地 Server (127.0.0.1:4728) + Web UI（先做主体）
ltop proxy -- <cmd...>      # L4 透明 ACP stdio 代理（未来通吃所有 ACP Agent）
ltop watch / ltop tui       # 实时盯盘（M0 先做纯文本 watch，随后挂 Ink TUI）
ltop query --json           # agent 自读，≤200 token 版本化契约（无 Server 时只读 createRouterClient 直调）
ltop export                 # 单文件 HTML（复用 Web UI singlefile 构建）/ OTLP / Markdown
ltop doctor                 # 安装诊断、端口状态、脱敏与队列丢弃检查
```

### 应用形态推进策略

1. **先搭「Local Server + CLI 骨架」+ `localhost:4728` Web Dashboard**：
   - Web UI 承载核心差异化价值：① Span 树 + 时间轴瀑布图（>3000 span 走 Canvas 2D）、② 单 Span 详情（prompt/completion diff、token 拆分、工具入参出参、错误链）、③ **同一 Session 跨 Run 对比**、④ 子代理 DAG、⑤ 聚合看板。
   - Web UI 数据层抽象 `DataSource`（支持 Live oRPC 与离线内联 JSON Snapshot），通过 `vite-plugin-singlefile` 直接复用为 `ltop export --html` 单文件回放页，同时为嵌入 `dim` Webview/MCP App 铺路。
2. **随后挂上 `Ink` TUI**：作为本地 Server 的另一个客户端订阅 oRPC `eventIterator` SSE，强制使用 Alternate Screen Buffer、100–200ms 批量节流、`string-width` + `slice-ansi` 宽字符对齐。

---

## 6. 多家 Harness 对接面与 ACP 协议

| harness | 语言/运行时 | 第一方深通道 | 浅通道 / 协议 | 关键源码发现（`../fork`） |
|---|---|---|---|---|
| **magpie** | Go | `plugins/otel`（现成） / `usage.Observe` | **标准 OTLP/HTTP** | M0 零改造直连 `127.0.0.1:4728/v1/traces`，立刻覆盖六家 LLM 层 |
| **dim** | TS（桌面） | plugin（hooks + skills + MCP）、MCP App widget | `dim --json` | 可改源码，自用驱动 |
| **claude code** | TS | hooks（Pre/PostToolUse、Stop、SubagentStop、PreCompact） | `--output-format stream-json` / OTel / `claude-agent-acp` | 用户基数最大、hook 最成熟 |
| **pi** | TS / Node >=22.19 | extension（`pi.on()`）+ **`@earendil-works/pi-telemetry`** | `--mode json` / RPC | 已自带厂商中立 `TelemetryContext`/`TelemetrySpan` 契约 |
| **omp** | TS + Rust / Bun | extension（同 pi 体系）+ **原生 OTLP Protobuf 导出** + **ACP** | ACP / OTLP / `omp-stats` | 内置 `@opentelemetry/exporter-trace-otlp-proto`，可直接推送到我们的 `/v1/traces` |
| **opencode** | TS / Bun+Node | plugin + **ACP** + SQLite DB | ACP / `opencode.db` | 使用 `@agentclientprotocol/sdk`，支持 ACP 与本地 SQLite 读取 |
| **dsh** | TS / Node >=22.19 / cordis | plugin（"Everything is a Plugin"） | `dsh-hooks-claude-code` / `dsh-hooks-codex` | 工程栈与我们完全同源（pnpm + Vite 8 + tsdown + oxlint + vitest + zod v4） |
| **codex** | Rust | MCP / `notify` 回调 | `exec --json` / `codex-acp` | 进程外或经 `codex-acp` 接入 |

### 安装安全分级（写入 README 与 AGENTS.md）

| 级别 | 动作 | 授权 |
|---|---|---|
| L0 | 写 skill 文件、读 manifest | 全自动，agent 可自决 |
| L1 | 写 harness 配置（注册 hook、加 plugin） | human 确认一次 |
| L2 | 全局系统级（PATH、launchd/systemd、开机启动） | 永远显式确认 |

**绝不自动向其他 harness 扩散。** `llms.txt` 只能指导写文件与改配置，禁止包含 `curl | sh` 式任意代码执行。

---

## 7. Monorepo 包结构与依赖方向（硬边界）

```text
packages/
  schema/          # Zod v4 + @orpc/contract 单一事实源：Span / Event / Session / OTLP / API Contract
  storage/         # Kysely + #sqlite (node:sqlite/bun:sqlite) + migrations + Worker Dialect
  core/            # Redactor脱敏、4维模型计费表、Span树重建、跨Run Diff、OTLP解码、HTML导出
  server/          # Fastify 薄宿主 + oRPC Router (RPCHandler / OpenAPIHandler) + 端口三态恢复 + 安全中间件
  adapter-core/    # 极轻无重依赖：异步有界队列、微批 POST /v1/ingest、溢出丢弃计数
  adapter-acp/     # L4 透明 ACP 状态机 AcpWireObserver + stdio proxy（依赖 @agentclientprotocol/sdk）
  adapter-*/       # 各 harness 适配（仅做事件映射到 schema）
  cli/             # citty 入口：serve / proxy / watch / tui(ink) / query --json / export / doctor
apps/
  web/             # React 19 + Tailwind v4 + @orpc/tanstack-query + Zustand + Canvas 瀑布图 (+ singlefile target)
```

**依赖单向约束**：
- `schema` → 不依赖任何内部包（仅 `zod`、`@orpc/contract` 等极轻契约包）
- `storage` / `core` → 仅依赖 `schema`（`core` 可通过接口/端口定义消费存储，不绑具体驱动）
- `server` → 组合 `schema` + `storage` + `core`
- `adapter-core` → **仅依赖 `schema`**（绝不引入 `storage`、`server`、`kysely`、`fastify`、`@orpc/server`）
- `apps/web` 与 `cli(tui)` → 通过 `packages/schema` 导出的 oRPC Contract 消费接口，**彻底不依赖 `packages/server` 运行时**

---

## 8. 明确不做

- ❌ 套 Jaeger/Tempo 当后端——不理解 session、成本、prompt，UI 改不动
- ❌ Elasticsearch 存 span——查询模式不匹配
- ❌ 默认全量长期存 prompt/completion
- ❌ 默认 100% 内容采样——span 全记，内容按需与 TTL 治理
- ❌ 真正丢掉 HTTP 层数据——数据层保留，呈现层默认折叠
- ❌ 让 config 窗口干预 agent 运行时决策——只做声明、校验、预览
- ❌ 自动向其他 harness 扩散安装

---

## 9. 推进节奏

| 阶段 | 内容 |
|---|---|
| **M0（1 周）** | 仓库脚手架 + `packages/schema` + `packages/storage`（主线程微批）+ `packages/server`（OTLP JSON/Proto + NDJSON + oRPC）+ 单页 Canvas/虚拟列表瀑布图；先靠 `magpie` / `omp` OTLP 与一条 TS deep adapter 竖切跑通 |
| **M1（1–2 周）** | Storage 下沉 `worker_threads` 读写分离 + SSE 实时流 + 四维成本计费 + Session 列表 + 单文件 HTML 导出 + `query --json` |
| **M2** | `Ink` TUI + `adapter-acp` 透明 proxy + 跨 Run Diff + 上下文压缩分析 + 子代理 DAG + 聚合看板 |
| **M3（按需）** | Postgres dialect 迁移 + Go collector + ClickHouse |

---

## 10. 当前待定与下一步

- [ ] **下一步优先**：敲定 `packages/schema` 的 Span/Session/Payload 详细 Zod 定义与 `Kysely` SQLite 建表 DDL
- [ ] 确认项目最终正式命名与 npm scope（当前目录 `ltop`）
- [ ] 核对 `dim` 的 hook 事件完整清单（决定 M0 deep adapter 映射细节）
- [ ] 核对 `dsh` 的 cordis 事件名与 `magpie` 插件是否允许注册 HTTP 路由
- [x] 评估 oRPC 1.17 替代 tRPC v11（见 §11）→ **已拍板切换为 Fastify + oRPC 1.17**（锁定 `1.17.x`，高频 span 流走独立 `SseHub`，M0 脚手架阶段按 §11 清单逐项验证）

---
