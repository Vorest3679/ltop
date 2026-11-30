---
name: harness-research
description: "在设计 ltop adapter 或 schema 之前，查阅 ../fork 下的参考仓库（magpie、pi、oh-my-pi、opencode、deepseek-harness、abtop、opentelemetry-collector），核实真实线协议、遥测 schema、hook 事件与本地 Server 模式。"
---

# ltop Harness 与参考仓库调研技能

当需要查证某个 harness 的事件字段、OTLP/ACP 线协议或本地 Server 工程模式时，按此流程查阅 `../fork`，**绝不凭记忆猜测外部契约**。

## 1. 先查地图定位目标文件

先阅读 [docs/specs/01-references.md](../../../docs/specs/01-references.md) 确定对应仓库与入口目录：

- **OTLP JSON / Protobuf & 背压**：`../fork/magpie`（`plugins/otel/`, `internal/usage/observe.go`, `internal/otlp/`）、`../fork/oh-my-pi`（`packages/coding-agent/package.json` 中的 OTLP proto 导出器）、`../fork/opentelemetry-collector`
- **Telemetry 契约与元数据**：`../fork/pi/packages/telemetry/src/index.ts`
- **本地观测 Server 模式**：`../fork/oh-my-pi/packages/stats/src/`（`server.ts`, `port-conflict.ts`, `db.ts`, `rollup.ts`）
- **跨运行时 `#sqlite` 与 Daemon 生命周期**：`../fork/opencode/packages/core/package.json`、`packages/server/src/process.ts`、`packages/cli/src/server-process.ts`
- **ACP 协议与事件映射**：`../fork/oh-my-pi/packages/coding-agent/src/modes/acp/`、`../fork/opencode`（`@agentclientprotocol/sdk` 用法）
- **本地安全与 Hook 形状**：`../fork/deepseek-harness/packages/host/webserver/`、`packages/hooks/`
- **L0 进程/会话文件探测**：`../fork/abtop/src/`

## 2. 调研纪律

1. **只读原则**：`../fork` 下的仓库仅供只读查阅；除非用户明确指示 `git clone` 新参考仓或更新，不得修改其中任何文件。
2. **提取最小字段映射**：调研结论应输出一张「外部原始事件/字段 → `ltop` 统一 Schema 字段 → 缺失时降级策略」映射表，明确标注哪些信息在该通道下拿不到。
3. **隔离重型依赖**：记录参考仓用了哪些重型库（如 Effect、Rust native、OTel SDK），并给出我们在 `ltop` 中的轻量替代方案。
4. **沉淀到 Spec**：如果调研解开了未决问题（如 `dsh` 事件名、`magpie` 路由能力、某 harness 字段边界），同步更新 `docs/specs/` 对应文档或 `Agent运行时观测系统技术栈选型.md`，不在源码注释里残留私有路径。
