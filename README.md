# ltop

**AI Coding Agent 的 DevTools**——本地优先、跨 harness、span 级、可回放的运行时观测系统。

> `abtop` 回答“现在谁在消耗 token”；
> `ltop` 回答“token 消耗在哪一次调用、为什么慢、下次会不会再犯”。

## 架构概览

- **运行时与工具链**：TypeScript（Node >= 22.19，兼容 Bun）、Vite+ (`vp`)、pnpm workspace
- **Schema 与契约**：Zod v4 + `@orpc/contract` 单一事实源（TS 类型、运行期校验、JSON Schema manifest、OpenAPI 3.1），底座对齐 OpenTelemetry GenAI semantic conventions
- **存储引擎**：Kysely + `#sqlite` 条件导出（Node `node:sqlite` / Bun `bun:sqlite`，零 `node-gyp`）、WAL 模式、热冷分表（`spans` vs 压缩 `span_payloads` 7 天 TTL）、`worker_threads` 读写隔离
- **本地 Server**：Fastify（默认单端口 `127.0.0.1:4728`，三态端口恢复）+ oRPC（`RPCHandler`、`OpenAPIHandler`、`eventIterator` SSE、CLI 进程内 `createRouterClient`）
- **采集通道**：OTLP/HTTP（JSON + Protobuf + gzip）、轻量 NDJSON（`/v1/ingest`）、各 harness 插件/Hook、L4 透明 ACP stdio 代理（`ltop proxy`）
- **界面形态**：先做 `localhost:4728` Web Dashboard（React 19、Tailwind v4、`@orpc/tanstack-query`、Canvas/虚拟列表瀑布图、`vite-plugin-singlefile` 离线导出），再挂 Ink TUI

## 文档与规范索引

- [Agent运行时观测系统技术栈选型.md](./Agent运行时观测系统技术栈选型.md) — 技术栈选型与架构演进决策记录
- [AGENTS.md](./AGENTS.md) — 贡献者与编码 Agent 入口指南
- [docs/specs/00-overview.md](./docs/specs/00-overview.md) — 系统总纲、包边界、Server 契约与明确不做清单
- [docs/specs/01-references.md](./docs/specs/01-references.md) — `../fork` 参考仓库查阅地图
- [docs/specs/02-coding-style.md](./docs/specs/02-coding-style.md) — TypeScript Monorepo 编码与审查规范

## 当前状态

架构与工程规范已定稿，下一步将完成 `packages/schema` 与 `packages/storage` 数据模型设计，随后进入 M0 脚手架与竖切实现。
