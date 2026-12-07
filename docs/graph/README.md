# Graph 索引与维护约定

本目录保存 Vibe 模式的**任务拓扑单一事实源**。AI 以 Markdown 中的 Mermaid 图为准，人类阅读同目录的 Archify HTML 蓝图。

## 目录约定

- 按领域/阶段开子目录，例如 `00-foundation/`、`10-runtime/`、`20-web/`；最多三级，避免同级爆仓。
- 每个任务区域至少一对文件：
  - `<name>.md`：Mermaid 拓扑 + 节点元数据表；
  - `<name>.html`：Archify/Artideck 生成的交互式蓝图，语义必须与 Markdown 一致。
- 同级目录直属文件不得超过 12 个，超过时继续开子目录。

## 节点状态

| 状态 | 含义 |
| --- | --- |
| `pending` | 已登记，未开工 |
| `in_progress` | 已有 Agent 认领并在开发/测试 |
| `review` | 开发完成，Spec/Standard 双轴审查中 |
| `done` | 双轴一致 PASS，已提交并推送 |

## 维护规则

1. 没有节点先建节点，再开工。
2. 节点以可独立验收的纵向切片或“能构建 / 能测试 / 能启动”的基础设施切片为单位；禁止把整个 package、整个 layer 或整个 feature 区域作为一个节点。
3. 每个节点写明交付物、文件预算（目标 ≤15）与验收标准；超过 15 个文件先拆分，超限时在 `docs/issue/` 公开汇报。
4. 节点状态、依赖、分支、变更预算变化时，同一次改动内更新 Markdown 与 HTML。
5. 单向 DAG，不允许循环依赖；竞态/并行关系用虚线或独立标注表达。
6. 节点完成后，在 `docs/issue/` 留下交接文档，并按 [AGENTS.md](../../AGENTS.md) 第 11 节启动下一个会话。

## 现有拓扑

- [00-foundation/blueprint.md](./00-foundation/blueprint.md) / [blueprint.html](./00-foundation/blueprint.html)
