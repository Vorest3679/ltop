# AGENTS.md

本文件面向在 `ltop` 仓库中工作的编码 Agent 与人类贡献者。开始任何设计、编码或审查前，请先阅读对应规范。

## 1. 项目一句话定位

`ltop` 是 **AI Coding Agent 的 DevTools**——本地优先、跨 harness、span 级、可回放的运行时观测系统（独立 GitHub TypeScript Monorepo）。

## 2. 必读规范索引

- 架构决策与背景：[Agent运行时观测系统技术栈选型.md](./Agent运行时观测系统技术栈选型.md)
- 系统总纲、包边界与本地 Server 契约：[docs/specs/00-overview.md](./docs/specs/00-overview.md)
- `../fork` 参考仓库地图：[docs/specs/01-references.md](./docs/specs/01-references.md)
- TypeScript Monorepo 编码与审查规范：[docs/specs/02-coding-style.md](./docs/specs/02-coding-style.md)
- 数据模型（Zod v4）与 SQLite 存储设计：[docs/specs/03-schema-and-storage.md](./docs/specs/03-schema-and-storage.md)

## 3. 技术栈

- **运行时**：TypeScript，Node `>=22.19.0`，保持对 Bun 兼容（核心代码不得绑死 Bun-only API）。
- **工具链**：`Vite+` (`vp`) + `pnpm workspace`（Vite 8 / Rolldown / `tsdown` / Vitest / Oxlint / Oxfmt）。
- **Server**：**Fastify**（薄宿主，默认单端口 `127.0.0.1:4728`）+ **oRPC 1.17**（锁定 `1.17.x` 稳定版，禁混 v2 beta：`RPCHandler` `/rpc/*`、`OpenAPIHandler` `/api/*`、CLI `createRouterClient`；挂在独立 Fastify 子插件作用域内，不干扰 OTLP/NDJSON 解析）+ 独立 **`SseHub`**（`/events` 承载高频 span 实时流，oRPC `eventIterator` 仅承接低频状态事件）。
- **存储**：**Kysely** + `package.json` `#sqlite` 条件导出（Node `node:sqlite` / Bun `bun:sqlite`），WAL 模式 + 热冷分表（`spans` vs `span_payloads`）+ `worker_threads` 读写隔离。
- **Schema**：**Zod v4** + `@orpc/contract` 单一事实源（TS 类型 + 运行期校验 + `z.toJSONSchema()` + OpenAPI 3.1）。
- **Ingest 与协议**：`POST /v1/traces`（原生支持 OTLP JSON + **Protobuf** + **gzip**）、`POST /v1/ingest`（NDJSON）、L4 透明 **ACP** stdio proxy（`ltop proxy`）。
- **前端与终端**：先做 `localhost:4728` Web UI（React 19 + Tailwind v4 + `@orpc/tanstack-query` + Zustand + `@tanstack/react-virtual` + Canvas 2D 瀑布图 + `vite-plugin-singlefile` 离线导出），再挂 `Ink` TUI。

## 4. Monorepo 包结构与硬边界

```text
packages/schema        → 零内部依赖（仅 zod、@orpc/contract 等极轻契约依赖）
packages/storage       → 仅依赖 schema（Kysely + #sqlite + migrations + Worker Dialect）
packages/core          → 仅依赖 schema（脱敏、四维计费、Span树、跨Run Diff、OTLP解码、HTML导出）
packages/server        → 组合 schema + storage + core（Fastify 薄壳 + oRPC Router）
packages/adapter-core  → 仅依赖 schema（零重型依赖，严禁引入 kysely/fastify/@orpc/server）
packages/adapter-acp   → 依赖 schema + adapter-core + @agentclientprotocol/sdk
packages/adapter-*     → 依赖 schema + adapter-core（仅做 harness 事件映射）
packages/cli           → citty 命令入口、实例发现、Ink TUI、ACP proxy
apps/web               → 仅依赖 schema 契约（不引入 server 运行时），通过 DataSource 兼容离线导出
```

## 5. 不可触碰的工程红线

1. **绝不阻塞 Agent 主进程**：`adapter-core` 与 Ingest 必须异步、有界队列、失败降级计数；严禁因观测器不可用导致宿主 Agent 抛错或卡顿。
2. **绝不阻塞 Server 主线程**：禁止在 Fastify/oRPC 主线程跑重型同步 SQLite 聚合、全表删除或大块同步压缩；按规格走微批与 Worker 隔离。
3. **`stdout` 绝对纯净**：运行期日志全部经 `pino` 输出到 `stderr` 或文件，业务代码中禁止 `console.log`，防止破坏 `query --json` 与 ACP stdio JSON-RPC 帧。
4. **严格本地安全与隐私**：默认只绑 loopback（`127.0.0.1`），校验 `Host`/`Origin` 与写操作头 `X-Ltop-Action: 1`；敏感内容在 ingest 边界脱敏；禁止向日志或客户端泄露密钥、原始 prompt 或本机敏感路径。
5. **外部输入零信任**：严禁 `any` 流入领域层；所有 HTTP/OTLP/NDJSON/ACP/文件输入必须在边界以 `unknown` + Zod v4 收窄。
6. **只读对待 `../fork`**：`../fork` 下为参考源码，未经用户明确授权严禁修改其中的任何文件。
7. **安装安全分级**：L0（写 skill/读 manifest）可自动，L1（改 harness 配置）需人工确认，L2（全局系统修改）永远显式确认；绝不自动向其他 harness 扩散安装。

## 6. 参考仓库（`../fork`）速查

涉及协议或工程细节时优先查源码（详见 [docs/specs/01-references.md](./docs/specs/01-references.md)）：
- OTLP 导出与背压：`../fork/magpie`
- `sensitive`/`cardinality` 元数据与 HTML 导出：`../fork/pi`
- 端口三态恢复、Action Header、SSE 心跳、四维计费、OTLP Protobuf、ACP：`../fork/oh-my-pi`
- `#sqlite` 条件导出、实例复用、`closeAllConnections()`、ACP SDK：`../fork/opencode`
- Vite 8/tsdown/oxlint 工程治理、IP literal 校验、hook 映射：`../fork/deepseek-harness`
- L0 进程/会话文件探测与只读边界：`../fork/abtop`

## 7. 项目内置 Skills

位于 `.agents/skills/`，执行对应任务时请按需读取：
- `.agents/skills/code-review/SKILL.md` — 按 `ltop` 编码风格与边界红线执行代码审查与合并前自检
- `.agents/skills/harness-research/SKILL.md` — 查阅 `../fork` 参考仓提取协议字段与事件映射
- `.agents/skills/schema-and-storage/SKILL.md` — 变更 `packages/schema` 与 `packages/storage`（Zod v4、热冷分表、Kysely migrations、Worker 隔离）

## 8. 验证与提交习惯

- 脚手架搭建完成后，验证统一走 Vite+：`vp test <path>`、`vp check`、`vp run build`、`git diff --check`。
- 报告验证结果时，必须如实区分“已执行且通过”“未执行”“跳过原因”。
- 保持改动聚焦，不顺手重构无关代码；不保留无 issue 的 TODO 或死代码。
- 仓库内所有 Markdown 文档（含 `README.md`、`AGENTS.md`、`docs/` 与 `.agents/skills/`）统一使用中文编写。
