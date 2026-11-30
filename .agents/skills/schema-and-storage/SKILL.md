---
name: schema-and-storage
description: "设计或修改 packages/schema（Zod v4 单一事实源）与 packages/storage（Kysely + #sqlite + 热冷分表 + worker_threads 隔离）。在新增或调整 Span、Event、Session、Payload、Pricing 或 SQLite DDL/migrations 时使用。"
---

# ltop Schema 与存储设计技能

`packages/schema` 是 `ltop` 唯一的长期核心资产，`packages/storage` 负责在零 native 编译前提下支撑高吞吐本地读写。修改这两层时必须遵守以下清单。

## 1. Schema 变更铁律（`packages/schema`）

1. **单一事实源**：所有边界数据结构与 API 契约使用 **Zod v4 + `@orpc/contract`** 定义，TS 类型通过 `z.infer<>` 导出，JSON Schema 通过 `z.toJSONSchema()` 生成，OpenAPI 由 oRPC 派生；不得并行手写第二套重复 `interface`。
2. **对齐外部标准**：
   - 优先沿用 OpenTelemetry GenAI semantic conventions（`gen_ai.*`）。
   - 保留 ACP 语义字段：`channel`（`discover`/`stream`/`hook`/`plugin`/`acp`/`otlp`）、`tool_kind`、`tool_locations`、`human_approval`、session fork（`parent_session_id` / `forked_from_span_id`）。
   - 保留四维计费字段：`inputTokens`、`outputTokens`、`cacheReadTokens`、`cacheWriteTokens`、`costUsd` 与 `costUnpriced`（区分真免费与未定价）。
3. **字段治理元数据**：参照 `pi-telemetry`，对可能包含用户内容/凭据的属性显式声明 `sensitive: true`，对高基数字段标注 `cardinality: 'high'`，确保脱敏器与索引策略可由 Schema 驱动。
4. **精度与单位**：所有时间、大小、费用字段名必须带明确单位（如 `startTimeNs` / `durationMs` / `ttftMs` / `sizeBytes` / `costUsd`）；64-bit 纳秒时间戳明确约定 `bigint` 或字符串序列化规则，避免 JS `number` 丢精度。
5. **向后兼容**：新增字段默认可选或带默认值；若调整 `query --json` 或 `/v1/ingest` 契约，必须同步更新 schema 版本号与 round-trip 测试。

## 2. Storage 变更铁律（`packages/storage`）

1. **零 native addon**：通过 `package.json` `#sqlite` 条件导出分别对接 Node 内置 `node:sqlite` 与 Bun 内置 `bun:sqlite`，严禁引入 `better-sqlite3`。
2. **热冷分表原则**：
   - `spans` 热表严禁存放大体积 prompt、completion、tool 参数/返回值或 raw HTTP body（单行目标控制约 300B 以内）。
   - 大内容统一存入 `span_payloads` 冷表，附带 `expires_at_ms` 支撑默认 7 天 TTL 分片清理（`DELETE ... LIMIT 500`），超阈值使用 `node:zlib` 压缩为 `BLOB`。
3. **非阻塞与单写原则**：
   - 保持 Kysely 全异步 `Driver` 边界，确保底层可在主线程 Dialect（M0）与 `worker_threads` 读写分离 Dialect（M1：1 Writer + N Reader）之间无缝切换。
   - WAL 模式 + `synchronous=NORMAL` + `wal_autocheckpoint=0`，由 Writer 在空闲窗口受控执行 `PRAGMA wal_checkpoint(PASSIVE)`。
   - `query --json` 在无活跃 Server 时必须以 `readonly: true` 打开 DB，禁止多进程并发写。
4. **Migration 与测试**：
   - 所有 DDL 变更通过 Kysely 幂等 migration 管理，附带清晰索引设计说明（匹配常见查询：按 `session_id` 查树、按 `started_at_ms` 倒序分页、按 `model`/`harness` 聚合、按 `expires_at_ms` 清理 payload）。
   - 每次变更必须补充 Vitest 测试覆盖：空库迁移、热冷分表写入与还原、TTL 分片删除、敏感字段脱敏落盘与只读查询。
