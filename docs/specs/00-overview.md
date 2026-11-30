# Spec 00: 系统总纲与架构边界

> 本文档定义 `ltop` 的核心定位、包依赖硬边界、本地 Server 运行契约与明确不做清单。所有架构变更与新功能设计不得突破本边界。

## 1. 产品定位

- **一句话定位**：**AI Coding Agent 的 DevTools**——本地优先、跨 harness、span 级、可回放的运行时观测系统。
- **核心切入点**：针对“没有代码可改、只是在使用别人开发的 CLI/Desktop Agent”的场景，提供零集成成本（OTLP / L0 探测 / ACP Proxy）+ 深度插件（TS adapter）双通道观测。
- **产品价值排序**：
  1. Span 树 + 时间轴瀑布图（大 trace >3000 span 走 Canvas 2D）
  2. 单 Span 详情（prompt/completion diff、四维 token/cost 拆分、工具入参出参、错误链）
  3. 同一 Session 跨 Run 对比（性能退化与根因定位）
  4. 单文件 HTML 离线导出（复用 Web UI 同一套渲染器，支持贴进 Issue/PR 复现）
  5. `query --json`（Agent 自读，≤200 token 版本化契约，只给观测不给建议）
  6. 实时监控 TUI（Ink）与聚合看板 / 子代理 DAG

## 2. 技术栈基线

| 维度 | 定稿选型 | 不可妥协的约束 |
|---|---|---|
| 语言与运行时 | TypeScript，Node `>=22.19.0`（兼容 Bun） | 核心代码不绑定 Bun 专有 API，确保 `npx` 可在 Node 环境无缝运行 |
| 工程工具链 | **Vite+ (`vp`) + pnpm workspace** | Vite 8/Rolldown 构建 Web，`tsdown` 打包库/CLI/adapter，Vitest 测试，Oxlint/Oxfmt 检查 |
| HTTP 宿主 | **Fastify**（原生 `node:http`） | 仅做极薄协议壳（OTLP / NDJSON / 静态资源 / 安全中间件 / WS Upgrade）；oRPC 必须挂在独立子插件作用域内 |
| 应用 API / 实时流 | **oRPC 1.17 (`@orpc/*`) + 独立 `SseHub`** | 锁定 `1.17.x` 稳定版（禁混 v2 beta）；同一套定义输出强类型 `RPCHandler`（`/rpc/*`）与标准 REST `OpenAPIHandler`（`/api/*` + `/openapi.json`）；高频 span 流走独立 `SseHub`（`/events`），低频状态流走 oRPC `eventIterator`；CLI 进程内直调 `createRouterClient` |
| 存储层 | **Kysely + `#sqlite`** | 通过 `package.json` `#sqlite` 条件导出路由到 `node:sqlite` / `bun:sqlite`，**禁止引入 `better-sqlite3`** |
| 并发与隔离 | **`worker_threads`（1 Writer + N Reader）** | M0 主线程微批跑通，M1 将 Dialect 下沉至 Worker 线程，主线程绝不执行重型同步 SQLite I/O |
| Schema | **Zod v4 + `@orpc/contract`** | 单一事实源，同时产出 TS 类型、运行期校验器、`z.toJSONSchema()` manifest 与 OpenAPI 3.1 契约 |
| Web UI | React 19 + Tailwind v4 + `@orpc/tanstack-query` + Zustand + `@tanstack/react-virtual` | 先于 TUI 落地；数据层抽象 `DataSource` 以复用于 `vite-plugin-singlefile` 离线导出 |
| TUI | **Ink** | 作为 Server 客户端订阅 oRPC `eventIterator` SSE；强制 Alternate Screen Buffer + 100–200ms 节流 + `string-width` |
| CLI | `citty` + `pino` | 所有运行期日志强制写 `stderr` 或日志文件，严禁污染 `stdout` |

## 3. Monorepo 包结构与单向依赖边界（硬约束）

```text
packages/
  schema/          # Zod v4 + @orpc/contract 契约：Span / Event / Session / Payload / OTLP / API Contract
  storage/         # Kysely DB 定义、migrations、#sqlite dialect、Worker 读写分离封装
  core/            # 纯领域逻辑：脱敏器、四维计费表、Span 树组装、跨 Run Diff、OTLP 解码、HTML 导出器
  server/          # Fastify 薄宿主 + oRPC Router (RPCHandler / OpenAPIHandler) + 端口恢复 + 本地安全中间件
  adapter-core/    # 极轻采集基座：有界内存队列、微批 POST /v1/ingest、溢出丢弃计数
  adapter-acp/     # L4 透明 ACP 状态机 AcpWireObserver + stdio proxy
  adapter-*/       # 各 harness 适配包（adapter-dim / adapter-pi / adapter-omp / adapter-claude ...）
  cli/             # citty 命令入口：serve / proxy / watch / tui / query / export / doctor
apps/
  web/             # React 19 Web Dashboard + singlefile 导出构建目标
```

### 依赖方向铁律

1. `packages/schema`：**零内部包依赖**，仅依赖 `zod`、`@orpc/contract` 等极轻契约包。
2. `packages/storage`：仅可依赖 `packages/schema`。
3. `packages/core`：仅可依赖 `packages/schema`（通过接口消费存储，不直接绑定 SQLite 驱动细节）。
4. `packages/server`：组合 `schema`、`storage`、`core`，向外导出可嵌入的 server 工厂与 oRPC Router。
5. `packages/adapter-core`：**仅可依赖 `packages/schema`**。严禁引入 `kysely`、`fastify`、`@orpc/server`、`storage` 或 `server`。
6. `packages/adapter-acp` / `packages/adapter-*`：仅可依赖 `schema` 与 `adapter-core`（及对应 harness 的最小 SDK/类型）。
7. `apps/web` 与 `cli` 的 TUI 视图层：通过 `packages/schema` 导出的 oRPC Contract 与 `@orpc/client` 消费接口，**彻底不依赖 `packages/server` 运行时**。

## 4. 本地 Server 契约（端口、安全与生命周期）

1. **单端口复用，默认 `127.0.0.1:4728`**（支持 `--port` 与 `LTOP_PORT` 覆盖）：
   - `GET /*`：Web UI 静态资源与 SPA fallback
   - `ALL /rpc/*`：oRPC `RPCHandler`（Web/TUI 强类型查询、变更与低频 `eventIterator`）
   - `ALL /api/*` & `GET /openapi.json`：oRPC `OpenAPIHandler`（标准 REST 与 OpenAPI 3.1 规范，供外部脚本与 Agent 直接调用）
   - `GET /events`：独立 `SseHub`（承载高吞吐 span/token 实时流，支持 15s 心跳、慢客户端保护与 `preClose` 优先关闭）
   - `POST /v1/traces`：标准 OTLP/HTTP（必须支持 `application/json`、`application/x-protobuf` 与 `Content-Encoding: gzip`）
   - `POST /v1/ingest`：轻量 NDJSON 流式批量写入（返回 `202 Accepted`）
   - `GET /llms.txt`、`GET /manifest.json`：Agent 自发现与 Schema manifest
   - `GET /export/:sessionId.html`：单文件离线回放 HTML 下载
   - **Fastify 插件隔离要求**：`/rpc/*` 与 `/api/*` 的 oRPC handler 必须注册在独立的 `fastify.register(...)` 子插件作用域中，不得在全局根实例上注册 `addContentTypeParser('*', ...)` 污染 `/v1/traces` 与 `/v1/ingest`。
2. **三态端口恢复与实例发现**：
   - 本地实例状态写入 `~/.ltop/server.json`（`{ pid, port, version, startedAt }`）。
   - 启动时通过自定义 Identity Header 探测目标端口：
     - 同版本 `ltop` → `reuse`
     - 旧版本 `ltop` → 优雅替换接管
     - 陌生进程占用 → 不干扰对方，自动绑定 OS 临时端口（port `0`）并更新发现文件
3. **本地安全红线**：
   - 默认仅绑定 loopback（`127.0.0.1` / `::1`），禁止静默绑定 `0.0.0.0` 或 `::`。
   - 严格校验 `Host` 与 `Origin` 头，防御 DNS Rebinding 与跨站窃取本地 prompt。
   - 所有变更与高开销写操作接口强制要求自定义头 `X-Ltop-Action: 1`，且永不放行跨站 CORS preflight。
   - Ingest 端点必须配置严格 `bodyLimit`（防止单次超大 payload 拖垮本地内存）。
4. **优雅停机**：
   - 收到 `SIGINT` / `SIGTERM`：停止接收新请求 → 关闭活跃 SSE 连接（`closeAllConnections`）→ flush 内存写入微批队列 → 执行 `PRAGMA wal_checkpoint(PASSIVE)` → 退出。
5. **`stdout` 纯净纪律**：
   - 任何库模块与 CLI 运行期日志不得写入 `stdout`，确保 `ltop query --json` 与 `ltop proxy`（ACP JSON-RPC stdio）帧结构不被破坏。

## 5. 存储与高吞吐契约

- **单写多读**：整个系统同一时刻仅允许 **1 个 Writer** 写 SQLite；`ltop query --json` 在 Server 未启动时必须以 `readonly: true` 打开 DB 并经 oRPC `createRouterClient` 只读查询。
- **热冷分表**：
  - `spans` 热表仅存定长/短字段（~300B/行），支撑毫秒级树构建与聚合；
  - 大体积 prompt、completion、tool 参数/返回值全部进入 `span_payloads` 冷表（超阈值用 `node:zlib` 压缩为 BLOB，默认 7 天 TTL 分片清理）。
- **受控 Checkpoint 与背压**：
  - WAL 模式 + `synchronous=NORMAL` + `wal_autocheckpoint=0`，由 Writer 在空闲窗口定时 `PRAGMA wal_checkpoint(PASSIVE)`。
  - 主线程 ingest 使用有界队列（例如 `10,000 spans` / `64MB` 上限）；过载时先降级丢弃 `span_payloads` 保全 `spans` 骨架，仍超限则丢弃并累加 `dropped_count` 暴露到状态栏与 `doctor`，**绝不阻塞 Agent 主进程**。

## 6. 安装安全分级

| 级别 | 动作 | 授权要求 |
|---|---|---|
| L0 | 写 skill 文件、读 manifest | 全自动，Agent 可自决 |
| L1 | 改 harness 配置（注册 hook、加 plugin） | 必须经过人类显式确认一次 |
| L2 | 全局系统级变更（PATH、launchd/systemd） | 永远显式确认 |

禁止自动向其他 harness 扩散安装；`llms.txt` 禁止包含 `curl | sh` 等任意代码执行指令。

## 7. 明确不做（Non-Goals）

- 不套用 Jaeger / Tempo / Elasticsearch 作为主后端。
- 不默认永久全量存储原始 prompt/completion（必须支持 TTL、脱敏、`--no-content` 与 `purge`）。
- 不在 span 层做随机丢弃采样（采样/降级只发生在内容 payload 层）。
- 不在数据层丢弃 HTTP 层信息（数据层保留，UI 默认折叠）。
- 不让观测配置面板反向干预 Agent 的运行时决策。
