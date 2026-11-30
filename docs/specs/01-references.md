# Spec 01: `../fork` 参考仓库查阅地图

> 本地目录 `../fork`（`/Users/vorest/coding/fork`）存放了与本项目强相关的标杆源码与待对接 harness。
> 在设计 Schema、Ingest 协议、Adapter、Server 生命周期和 UI 细节前，应优先查证对应仓库的**真实源码**，不要凭记忆猜测外部协议字段。

## 快速索引表

| 仓库目录 | 语言/定位 | 重点查阅路径 | 应该借鉴什么 | 明确不抄什么 |
|---|---|---|---|---|
| `../fork/magpie` | Go 本地 LLM 网关 | `plugins/otel/otel.go`<br>`internal/usage/observe.go`<br>`internal/otlp/` | 1. 标准 OTLP 导出字段（M0 零改造直连数据源）<br>2. `Observer` 异步有界队列与背压原则（`telemetry must never wait`）<br>3. `CapturedBodies` 256KiB 截断与 `BodyCut` 标记 | 不 fork magpie；第一版不引入 Go 后端 |
| `../fork/pi` | TS / Node >=22.19 Agent | `packages/telemetry/src/index.ts`<br>`packages/coding-agent/src/core/export-html/`<br>`packages/coding-agent/package.json` | 1. `pi-telemetry` 的 `sensitive?: boolean` 与 `cardinality?: "low" \| "high"` 字段元数据<br>2. Extension 钩子与 `--mode json` 事件形态<br>3. 单文件 HTML 导出打包思路 | 不引入 `typebox`（我们统一用 Zod v4） |
| `../fork/oh-my-pi` | TS + Rust / Bun Agent（pi fork） | `packages/stats/src/server.ts`<br>`packages/stats/src/port-conflict.ts`<br>`packages/stats/src/db.ts`<br>`packages/coding-agent/src/modes/acp/` | 1. **端口三态恢复**（`reuse` / `replace` / 临时端口）<br>2. 自定义 Action Header 防本地 CSRF<br>3. SSE 懒启动 + 15s `: keep-alive` 心跳<br>4. 四维 Cache 计费（`input`/`output`/`cacheRead`/`cacheWrite`）与 `cost_unpriced` 标记<br>5. OTLP Protobuf 导出格式与 ACP `isolateProtocolStdout()` | 不绑定 `Bun.serve` / `bun:sqlite`-only；不抄其无框架手搓全部路由 |
| `../fork/opencode` | TS / Bun+Node Agent | `packages/core/package.json` (`#sqlite`)<br>`packages/core/src/database/sqlite.node.ts`<br>`packages/server/src/process.ts`<br>`packages/cli/src/server-process.ts` | 1. **`package.json` `#sqlite` 条件导出**（Node 走 `node:sqlite`，Bun 走 `bun:sqlite`）<br>2. `Service.incumbent` 实例复用与 `closeAllConnections()` 优雅关机<br>3. `@agentclientprotocol/sdk` ACP 接入方式<br>4. `@pierre/diffs` 等前端 diff 组件参考 | 不引入全仓 Effect 体系；不迁 SolidJS / OpenTUI |
| `../fork/deepseek-harness` | TS / Node >=22.19 / Cordis | `package.json`<br>`packages/host/webserver/src/index.ts`<br>`packages/experimental/inspector/`<br>`packages/hooks/`（claude-code / codex） | 1. **Vite 8 + tsdown + oxlint + vitest + zod v4** 工程治理与包边界校验脚本<br>2. 严格 IPv4/IPv6 loopback 字面量校验（拒绝 `0.0.0.0` / `::`）<br>3. `dsh` Cordis 插件机制与 Claude Code / Codex hook 事件形状 | 不照搬其超大型 Cordis 插件内核与重量级 gate 脚本集合 |
| `../fork/abtop` | Rust Agent 监控 TUI | `src/`（collectors、process/session 探测）<br>`README.md` | 1. Claude Code / Codex / OpenCode 本地进程、目录、SQLite 会话探测逻辑（L0 discover）<br>2. 子进程与孤儿端口检测、只读隐私红线<br>3. `--json` 快照结构与 TUI 信息密度取舍 | 不做纯快照无时间维度的监控；不依赖外部 `sqlite3` CLI |
| `../fork/opentelemetry-collector` | Go OTel Collector | OTLP/HTTP receiver 协议定义 | 1. `/v1/traces` 的 JSON / Protobuf 解码规范、gzip 解压与标准响应码<br>2. OTel GenAI semantic conventions 字段对齐 | 不做通用分布式 APM collector 全套 pipeline |
| `../fork/nearcade` | TS 全栈 Web 应用 | `package.json`、`scripts/generate-openapi.ts` 及 `@orpc/*` 路由/契约定义 | 1. `@orpc/contract`、`@orpc/openapi`、`@orpc/zod` 与 Zod v4 的配合方式<br>2. OpenAPI 契约生成与校验脚本思路 | 不引入 Elysia、SvelteKit、MongoDB、Redis 等公网 SaaS 栈组件 |

## 查阅约定

1. **严禁反向污染**：`../fork` 是只读参考仓，**禁止在未获用户明确许可时修改 `../fork` 下的任何文件或提交代码**。
2. **禁止泄露私有/内部来源**：借鉴设计思路和公开协议规范即可，不得在源码注释中写入内部仓库路径或私有实现引用。
3. **只抄最小交集**：各参考仓的依赖树极重（如 OpenCode 的 Effect、OMP 的 Rust native/OTel 全家桶），我们只抽取协议字段、事件形状和工程模式，**严禁把重型运行时依赖带入 `ltop`**。
