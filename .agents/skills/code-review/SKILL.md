---
name: code-review
description: "对照架构边界、本地安全红线、非阻塞存储规则及 docs/specs/02-coding-style.md，对 ltop 的 TypeScript 代码变更进行审查或合并前自检。"
---

# ltop 代码审查技能

在审查或提交 `ltop` 代码前，严格对照 [docs/specs/00-overview.md](../../../docs/specs/00-overview.md) 与 [docs/specs/02-coding-style.md](../../../docs/specs/02-coding-style.md) 逐项核查。

## 审查流程

1. **确认范围**：先看 `git diff --stat` 与实际改动文件，判断涉及哪些包（`schema` / `storage` / `core` / `server` / `adapter-*` / `cli` / `web`）。
2. **检查硬边界（P0，任何违反直接打回）**：
   - 包依赖方向是否违规？（例如 `adapter-core` 引入 `kysely`/`fastify`/`@orpc/server`，或 `web` 运行时引入 `server` 实现）
   - Fastify 子插件隔离是否完好？（oRPC 的 `addContentTypeParser('*', ...)` 是否被限制在 `/rpc`、`/api` 子插件内，未污染 `/v1/traces` 与 `/v1/ingest`）
   - 是否引入了被明确否决的依赖？（`hono`、`better-sqlite3`、重型 `@opentelemetry/sdk-node` 进 adapter）
   - 是否在 Fastify/oRPC 主线程中引入重型同步 SQLite 查询、全表删除或阻塞 I/O？
   - 业务代码是否出现 `console.log` 或向 `stdout` 写入运行期日志（会破坏 `query --json` 和 ACP `proxy`）？
   - 是否在领域层/DTO/Schema 中新增 `any`，或跳过边界 Zod 校验？
   - 是否破坏本地安全红线（误绑 `0.0.0.0`、缺失 `Host`/`Origin` 或 `X-Ltop-Action: 1` 校验、日志/错误响应泄漏密钥或原始 prompt、SQL 字符串拼接）？
   - `adapter-core` / Ingest 路径是否可能因观测器故障向宿主 Agent 抛未捕获异常？
3. **检查工程质量（P1）**：
   - **简洁与去重**：是否为仅有一处调用的逻辑过早抽象？是否有死代码、无 issue TODO 或无关重构？
   - **命名与单位**：时间/大小/费用字段是否带明确单位（`Ms` / `Ns` / `Bytes` / `Seconds` / `Usd`）？跨层是否保持同名？
   - **生命周期与取消**：定时器、SSE 订阅、文件 watch、子进程是否都有确定性的 cleanup 与 `AbortSignal` 处理？耗时是否用单调时钟？
   - **错误处理**：是否存在空 `catch {}`、假成功、或仅用于旧调试的防御性 `try/catch`？
   - **规模与前端可读性**：单文件是否少于 600 行、同目录直属文件是否不超过 12 个？是否避免超过 2 KB 的内联多边形/SVG/几何 `const`？TSX 标签是否默认多行？
   - **Vibe 预算**：单个 task 节点改动是否不超过 15 个文件？节点是否为可独立验收的纵向切片，而不是整个 package/layer？超限是否有 `docs/issue/` 公开记录、相关 Agent 回应与活动二级主分支方案？Archify/Artideck 生成产物是否已由 `.gitattributes` 的 `linguist-generated` 排除，审阅是否以 Markdown 与源 JSON 为准？
4. **检查测试有效性（P1）**：
   - 每条新增测试是否能守护真实回归，而不是锁定私有实现细节？
   - 异步/并发/节流测试是否确定性（无脆弱固定 `sleep`）？是否隔绝真实网络与宿主机数据？
5. **执行并如实报告验证**：
   - 确认 Dev 已先运行 `vp check`（Oxfmt 格式化 + Oxlint + 类型检查），再运行受影响范围的 `vp test <path>` 与 `git diff --check`。
   - 报告时明确区分「已执行且通过」「未执行」「跳过及原因」。

## 输出格式

按严重级别输出具体审查问题清单（附 `文件路径:行号`、违反了哪条约束、为什么危险、最小修复建议）；若无阻塞问题，明确列出已核验的边界项与残余风险。
