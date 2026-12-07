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
- Vibe 模式任务拓扑与协作蓝图：[docs/graph/](./docs/graph/)（AI 读 Mermaid，人读 HTML）
- 任务交接与公开汇报：[docs/issue/](./docs/issue/)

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
8. **规模红线**：单文件 600 行、同目录直属文件 12 个、单个内联几何/SVG 常量 2 KB 为硬上限；详见 [docs/specs/02-coding-style.md](./docs/specs/02-coding-style.md)。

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

## 8. 开发、排障与验证

### 8.1 测试与验证

- 从仓库根目录统一走 Vite+：`vp test`、`vp test <path>`、`vp check`、`vp run build`；提交前必须跑 `git diff --check`。Dev Agent 在交付实现前必须自行运行 `vp check`（Oxlint + Oxfmt + 类型检查）并修复所有格式、lint 与类型错误，不得依赖 Reviewer 代跑或把未格式化代码交给下游。
- 聚焦单测：`vp test packages/<pkg>/path/to/file.test.ts`。静态检查与格式化：`vp check`（Oxlint + Oxfmt + 类型检查）。全量测试与构建：`vp test` / `vp run build`。
- 按改动范围运行必要测试：`schema`/`storage` 改动跑对应 Vitest 与迁移测试；`server`/`core` 改动跑接口与集成测试；`adapter-*` 改动覆盖失败降级与背压；`apps/web` 改动至少跑构建与相关 Playwright 用例。接口或跨层改动必须同时验证两端。
- 报告验证结果时必须如实区分“已执行且通过”“未执行”“因依赖不可用而跳过”，不得用构建通过代替行为验证。
- 测试不得依赖真实 API key、真实宿主机数据或外网请求；SQLite 测试使用内存库或独立临时目录并在 `afterEach` 清理。

### 8.2 前端行为与性能验证

- 前端行为、布局、路由、请求/响应、SSE 或瀑布图交互有改动时，使用 Playwright 或可用的浏览器操控能力（优先 Chrome DevTools MCP）做端到端验证，从用户操作一路检查到界面结果与相关网络行为；不能只凭构建通过判断正确。
- E2E 配置位于 `apps/web/playwright.config.ts`（就位后），失败时保留 trace。若真实 harness、模型或第三方服务凭据不可用，必须明确记录替代验证范围，不得伪称完成了真实服务验证。
- 持续跟踪问题直至相关请求状态码均为 2xx，且不存在长时间由前端造成的堵塞。
- 涉及大型功能 `feat`（非纯样式调整）、非 bug 的 `fix` 优化类改动，以及样式问题时，在所有计划的 Phase 结束后运行 Lighthouse；证据保存在 `data/report/`，并附 Markdown 报告方便用户审阅。

### 8.3 后端编码与性能验证

- 后端实现与审查参照 [code-review skill](./.agents/skills/code-review/SKILL.md) 与 [docs/specs/02-coding-style.md](./docs/specs/02-coding-style.md)（分层边界、类型契约、异常处理、并发、安全、日志与测试）。
- 性能与稳定性测试关注 QPS、RPS、p99 延迟与资源占用，范围覆盖 `packages/server`、`packages/storage`、`packages/core` 等非 Agent 查询部分。
- 有实际功能变化的大型 `feat` / `refactor`，或性能 `fix`，在发起 PR 或合入主分支前执行负载测试、压力测试与性能测试；稳定性测试耗时较长，频次可更低，作为建议项。
- 压测环境建议：双核 CPU，型号参照 Intel(R) Xeon(R)；CPU 负载不超过该型号的 40%，内存控制在 1 GB 以内。若本地环境不同，报告必须注明实际环境。
- 性能测试中的数据库查询 p99 不得超过 2s；压测工具优先使用 `autocannon`（Node 生态）或 `oha`（Rust 单二进制），命令与版本写入报告。
- 报告应包含环境、命令、QPS/RPS/p99 与资源占用；报告与原始结果归档到 `data/report/`，方便审阅。

### 8.4 排障纪律

- 同一问题连续尝试修复三次仍未解决时，暂停盲目改动，检查调用链、状态转换、输入输出和复现条件。
- 在最接近故障边界的位置加入临时日志作为断点，日志只记录诊断所需且已脱敏的信息；定位并修复后立即删除临时日志，再运行回归验证并检查 diff，确保没有调试输出残留。
- 重要 debug、工程或技术结论要及时记录到合适的文档位置（`docs/specs/`、`docs/issue/` 或对应任务节点）。记录应能帮助后来者复现诊断思路和理解模块边界；不得记录秘密值或不必要的用户数据。

## 9. 不可逆操作

删除分支/文件、数据库迁移、远程写、部署、发布包、修改 CI secrets 或密钥前：

1. 先列出操作对象、影响范围与回滚方式；
2. 能 dry-run 必须 dry-run；
3. 等待用户明确确认后再执行；
4. 执行后报告实际结果与验证命令。

## 10. 分支、提交与审查流程

1. 在与工作类型对应的分支开发，例如 `feat/<简述>`、`debug/<简述>` 或 `fix/<简述>`；不要直接在 `main` 上开发；不要使用 `codex/<...>` 这样的新建分支，只允许在上述三个分支内提交。
2. 完成代码和相关测试后，先运行 `vp check`（格式化 + lint + 类型检查）与受影响范围的 `vp test`，再提供改动摘要、验证结果与 diff，交由用户审查。用户确认代码无问题且测试正常后，再将开发内容提交到对应分支。
3. 按非文档/测试代码的改动行数选择审查路径（文档、测试与 `.gitattributes` 标记的 Archify/Artideck 生成产物不计入行数）：
   - **200 行以内**：用户确认无误后可直接合入主分支，无需二次审查；
   - **超过 200 行且不超过 2000 行**：保留二次审查（一般由另一个 AI 模型审阅），根据审查意见修正并重新验证，通过后合入主分支；
   - **超过 2000 行**：提交前先确立多次 commit 的拆分方案，按阶段或模块分割提交，确保每次提交可独立审查与回滚。
4. PR 仅在有计划证据时发起。计划证据应能说明阶段划分、验收标准与完成情况（例如 `docs/graph/`、`docs/plans/` 或 `docs/issue/` 中的任务节点与交接记录），用于解释同一分支上的多次提交；没有计划证据的改动按第 3 条审查通过后直接合入主分支。
5. 不跳过审查门槛、不把未验证改动合入主分支。提交信息应说明改动目的；PR 描述包含计划证据、行为变化、测试证据及已知限制。

## 11. Vibe 模式协作协议（实验性，所有 Agent 必须遵守）

本项目实验采用 **Vibe 模式**：以任务图驱动、多角色并行、开发与测试对抗、双轴审查后返工的协作方式。以下规则优先于个人习惯；与第 10 节冲突时，以本节更严格的审查要求为准。

### 11.1 Graph 是任务单一事实源

- 任务拓扑保存在 `docs/graph/`，采用**单向 DAG**，禁止循环依赖。每个任务区域至少维护两份文件：
  - `*.md`：以 Mermaid 为主的机器/AI 可读图与节点元数据；
  - `*.html`：基于 Archify（或后续 Artideck）生成、面向用户阅读的简洁蓝图，需与 Markdown 语义一致。
- `docs/graph/` 内允许开三级子文件夹按领域/阶段归档，防止同级目录爆仓；同级目录密度仍受“12 个文件”红线约束。
- 每个节点至少记录：`id`、标题、负责人角色、状态（`pending` / `in_progress` / `review` / `done`）、依赖节点、竞态/并行关系、涉及包与文件范围、分支、变更预算、验收标准、交接文档链接。
- 节点状态变化必须同步更新 Mermaid 与 HTML；AI 以 Markdown 为事实源，HTML 只做展示，不允许只改其一。
- 没有对应节点的任务，先创建节点再开工；完成节点后在图中显式标记 `done`。

### 11.2 任务粒度与变更预算

- 节点定义以**可独立验收的纵向切片**或“能构建 / 能测试 / 能启动”的基础设施切片为单位；禁止把整个 package、整个 layer 或整个 feature 区域作为一个 task 节点。
- 每个节点必须在 graph 中写明交付物、文件预算与验收标准；预算按最坏情况估算。
- 单个 task 节点的改动量以 **15 个文件**为界限（不含纯生成文件、快照与 Archify/Artideck 产物）。
- 超过 15 个文件时，必须在 `docs/issue/` 公开汇报 issue，并通知相关 Agent 回应讨论；仅改变导入关系等轻量改动可豁免。
- 无法在预算内完成时，协商一个**活动二级主分支**（例如 `feat/<epic>`），所有相关 task 完成后统一以 PR 形式提交，禁止多个 Agent 直接在同一主分支上并行落地。
- 拆分节点时按可独立验收的纵向切片切分，不要为了凑文件数把一个功能拆成无法单独测试的碎片。

### 11.3 角色、模型与通信

| 角色 | 职责 | 模型/运行时 |
| --- | --- | --- |
| Admin Agent | 直接向用户汇报；经用户允许启动 Manager；维护总体 graph 与项目完成概况 | Antigravity + Gemini 4 Neon |
| Manager Agent | 调研任务、拆分并行轴、分发开发/测试任务、撰写交接文档、推进下一个节点 | Antigravity + Gemini 4 Neon |
| Dev Agent | 在独立分支实现功能并自测，响应 Spec/Standard 审查返工 | DimCode + DeepSeek v4.1 Flash |
| Test Agent | 在独立分支构建对抗性测试与验证，不参与实现 | DimCode + DeepSeek v4.1 Flash |
| Spec Reviewer | 审查是否达成需求与验收标准，可归并 Dev/Test 分支做集成验证 | DimCode + Kimi K3.1 Pro |
| Standard Reviewer | 审查是否符合编码规范、边界与红线 | DimCode + Kimi K3.1 Pro |

- 审查 Agent（Spec / Standard）统一使用 **DimCode + Kimi K3.1 Pro**；Dev/Test 使用 **DimCode + DeepSeek v4.1 Flash**。
- Agent 间通信可使用 ACP 或 Lody 自带通信协议；消息必须自包含任务上下文、分支、节点 id 与期望动作。
- Admin 只向用户汇报，不直接改业务代码；Manager 负责调度，不替代 Dev/Test 的独立实现与验证。

### 11.4 开发阶段：Dev 与 Test 对抗

- 一个 task 可包含多个平行轴/流程，由 Manager Agent 拆分并分发。
- Dev Agent 完成实现后必须自行运行 `vp check`（Oxlint + Oxfmt + 类型检查）与受影响范围的 `vp test`，格式化代码并修复全部 lint/type 错误；未通过格式化的分支不得交给 Test Agent 或 Reviewer。
- 开发阶段 Dev Agent 与 Test Agent 在**不同分支**构建，二者**不得交流通信**，以保证测试的对抗性与独立性。
- Test Agent 只依据需求、验收标准与外部契约设计测试，不读取 Dev 的实现细节来“对答案”；发现实现问题通过 Manager 或审查阶段反馈。

### 11.5 审查、返工与收尾

1. 审查阶段新开两个独立 Agent：
   - **Spec 轴审查**：确认需求与验收标准是否达成；可归并此前 Dev/Test 双线程分支做集成测试。
   - **Standard 轴审查**：确认是否符合 `docs/specs/02-coding-style.md`、包边界与安全红线。
2. 审查完毕后，由执行该 task 的 Dev 线程返工；返工后必须重新运行 `vp check` 与受影响范围的 `vp test`。Test 线程若确认存在测试遗漏也允许返工，但需谨慎调用，避免用改测试掩盖实现问题。
3. 返工后向两个审查会话发送增量复审请求，直到 Spec 与 Standard 给出一致 **PASS**；任何一轴未过都不得收尾。
4. 一致 PASS 后，执行会话关闭两个 Reviewer，提交并推送分支，标记该 task 完成。
5. Manager 随即初步调研下一个 task 的主要内容，撰写交接文档放入 `docs/issue/`，通过启动提示词启动新会话；启动提示词必须包含“阅读并理解当前任务后，关闭发送给你的消息的会话”。
6. 在 graph 中将当前节点标记为 `done`；若调研内容没有对应节点，先创建节点再启动。

### 11.6 交接文档模板

`docs/issue/<task-id>-handoff.md` 至少包含：

```markdown
# <task-id> <标题>

- 状态：pending / in_progress / review / done
- 分支：
- Graph 节点：
- 依赖 / 竞态：
- 涉及包与文件范围：
- 验收标准：
- 已完成：
- 未完成 / 风险：
- 关键决策与依据：
- 启动提示词：
  阅读并理解当前任务后，关闭发送给你的消息的会话。
```

## 12. 文档与记录习惯

- 保持改动聚焦，不顺手重构无关代码；不保留无 issue 的 TODO 或死代码。
- 仓库内所有 Markdown 文档（含 `README.md`、`AGENTS.md`、`docs/` 与 `.agents/skills/`）统一使用中文编写。
- 重要结论优先写入 `docs/specs/`（稳定规范）、`docs/graph/`（任务拓扑）或 `docs/issue/`（过程与交接），不要只留在会话里。
