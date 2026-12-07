# Spec 02: ltop TypeScript Monorepo 编码与审查规范

本文面向 `ltop` 的人类贡献者和编码 Agent。规则按项目 TS 全栈架构编写，优先解释“为什么这样审查”，而不是只列格式偏好。

> 风格哲学来自 [sglang-omni coding-style](https://github.com/sgl-project/sgl-omni/blob/main/.claude/skills/code-review/coding-style.md) 与 Arcadegent 工程规范，并按 `ltop` 的 TypeScript（Node >= 22.19）、Vite+、Fastify、oRPC、Kysely、Zod v4、Worker Threads、React 19 与 Ink 体系做了全面落地。

---

## 1. 总原则

- 先遵循同文件、同包和相邻测试已经建立的约定；没有约定时再使用本文。
- 默认目标是“在当前边界内用更少的代码正确解决问题”，而不是引入更完整的抽象。
- 保持改动聚焦。不要顺便重命名、重排、格式化或重构无关代码。
- 保留现有外部契约：OTLP/HTTP 字段、`/v1/ingest` NDJSON 契约、oRPC contract / OpenAPI 路径与出入参、CLI `--json` 输出结构、`llms.txt` / `manifest.json`、SQLite 列名和环境变量名。
- 源码面向 Node `>=22.19.0` 现代 ESM TypeScript（兼容 Bun）；跨边界数据统一用 **Zod v4**，数据库查询统一走 **Kysely**。
- **安全、隐私、本地隔离与不阻塞 Agent 主进程**优先于代码简洁。

---

## 2. 分层与包边界

严格遵守 [Spec 00](./00-overview.md) 定义的单向依赖图：

- `packages/schema/`：只放 Zod v4 schema、`@orpc/contract` API 契约、JSON Schema 导出、OTel/ACP 语义常量与纯类型。**不得依赖任何内部包或 IO 库**。
- `packages/storage/`：负责 Kysely 表类型、SQL migrations、`#sqlite` 驱动适配、Worker 读写隔离与批量写入/TTL 清理。不得依赖 `fastify`、`@orpc/server` 或 UI 状态。
- `packages/core/`：放纯领域逻辑（脱敏器、四维模型计费、Span 树组装、跨 Run Diff、OTLP 解码、单文件 HTML 拼装）。通过明确接口消费存储，不绑具体 HTTP 框架或 SQLite 驱动。
- `packages/server/`：Fastify 只负责 HTTP 协议适配、安全头/CORS/bodyLimit 校验、OTLP/NDJSON 解析、静态资源托管与 oRPC 子插件挂载；oRPC handler 只负责权限/状态检查与调用 `core`/`storage`。业务规则不得堆进路由文件；oRPC 的 raw-body `addContentTypeParser('*', ...)` 必须限制在其子插件作用域内。
- `packages/adapter-core/`：极轻异步上报基座（有界队列、微批发送、失败丢弃计数）。**只允许依赖 `packages/schema`**，严禁拖入 `kysely`、`fastify`、`@orpc/server` 或其他重型依赖。
- `packages/adapter-acp/` 与 `packages/adapter-*`：只负责外部协议/harness 事件到统一 Span 的映射，不直接操作 SQLite 或启动 HTTP Server。
- `packages/cli/`：命令解析、实例发现、进程内只读 `createRouterClient` 调用、Ink TUI 视图与 ACP `proxy` stdio 桥接。
- `apps/web/`：React 19 展示与交互层，仅通过 `packages/schema` 的 oRPC Contract 与 `@orpc/tanstack-query` 通信（不依赖 `packages/server` 运行时），数据获取通过 `DataSource` 抽象以兼容实时 API 与离线单文件 HTML 回放。
- 跨层连接优先使用明确 Zod DTO、TypeScript `interface` 和依赖注入，不得跨包直接读写另一模块的内部可变状态。

---

## 3. 简洁与去重

- 只有当前已有**至少两个真实调用点**，并且抽象能明显降低调用方复杂度时，才新增 helper、wrapper 或抽象层。
- 只在单个地方使用的短逻辑优先内联。三层只调用一次的 `stepOne`/`stepTwo`/`stepThree` 通常比一个自上而下的函数更难读。
- 不要重复实现 Node 标准库或已安装依赖已有的能力（例如 `node:crypto`、`node:zlib`、`node:path`、`AbortSignal.timeout`、Zod v4 已有校验、Kysely 已有参数化构造）。
- 在第二个具体实现出现前，不要提前建立 base class、registry、plugin system 或复杂泛型框架。
- 文件接近 400 行是“必须评估拆分”的信号；**600 行是硬红线**，达到或超过 600 行必须在本次改动内拆分。一个只放 30 行单次 helper 的新文件同样可能是过度拆分，相关逻辑应放在一起。
- 删除死代码、不可达分支、注释掉的实现和没有 issue 的 TODO，不要保留“以后可能用”的空壳。

---

## 4. 命名

- 类、接口、类型别名、React/Ink 组件使用 `PascalCase`；函数、变量、方法使用 `camelCase`；模块级真常量使用 `UPPER_SNAKE_CASE`；文件名统一使用 `kebab-case.ts`。
- 名字要表达完整语义和单位。读者不应打开函数体才知道 `durationMs`、`startTimeNs`、`maxBodyBytes`、`ttlSeconds`、`flushIntervalMs`、`cacheReadTokens` 代表什么。
- 优先 `sessionId`、`traceId`、`spanId`、`parentSpanId`、`harnessName`、`toolCallId`、`costUsd`，避免 `ctx`、`req`、`cfg`、`tmp`、`data`、`info`、`item`、`obj` 这类在具体语境中没有信息量的泛指名称。
- 同一个值跨函数/跨层传递时保持同名；不要一会儿 `session`、一会儿 `sid`、一会儿 `threadKey`。
- `OTLP`、`OTel`、`ACP`、`SSE`、`NDJSON`、`TTFT`、`TTL`、`WAL`、`DTO`、`UI`、`TUI` 等属于项目或外部协议术语，可以保留，但不要自创新缩写。
- 单字母只用于循环下标或明确的数学量（如 Canvas 坐标 `x`/`y`）。
- 外部契约名称不要为了“更好看”而重命名。SQLite 列名（`snake_case`）、OTel 属性键（`gen_ai.*`）、ACP 方法名（`session/update`）、HTTP 字段与环境变量名（`LTOP_*`）必须保持原名。

---

## 5. 类型与函数签名

- 开启严格 TypeScript（`strict: true`、`noUncheckedIndexedAccess: true`、`exactOptionalPropertyTypes` 视边界评估）；导出的函数、方法、procedure 和公开属性应有清晰参数与返回值类型。
- 固定取值集合使用字面量联合类型（`as const` 数组 + Zod `z.enum(...)` 推导），不要在多个分支里比较散落的裸字符串。
- **严禁在 `packages/schema`、领域对象、存储契约和 oRPC Router 中新增 `any`**。外部 HTTP body、OTLP/ACP 原始帧、harness 事件等不可信边界必须使用 `unknown`，并在边界内立即通过 Zod v4 `safeParse` / `parse` 收窄，绝不让未校验对象继续流入领域逻辑。
- 不要为了消除 lint/type 警告而随意删参数或写 `as any`。`as` 断言与 `@ts-expect-error` 只能作为局部、带明确原因说明的逃生口，优先用类型守卫或更准确的判别联合（discriminated union）替代。
- 多参数函数（超过 3 个参数，或含多个布尔开关）优先使用具名 options 对象，避免调用点出现 `fn(id, true, false, 500)`。
- 注意 `noUncheckedIndexedAccess` 下的数组/Map 访问，显式处理 `undefined`，不要滥用非空断言 `!`。

---

## 6. 数据结构与单一事实源

- 边界输入/输出、配置、跨进程消息统一用 **Zod v4** 定义，TS 类型通过 `z.infer<typeof Schema>` 派生。不要为同一个概念维护手写 `interface` + Zod schema + 重复运行时 `if` 校验三套逻辑。
- 数据库行类型由 `packages/storage` 的 Kysely `Database` interface 集中定义，并在 repository 边界显式映射为领域 DTO，不让数据库原始列（如压缩 `Uint8Array` blob 或 JSON 字符串列）直接泄漏到 UI 或 oRPC 外部契约。
- 涉及大整数纳秒时间戳时，明确约定精度边界（`bigint` 或整数毫秒 + 纳秒偏移），严禁把 64-bit 纳秒时间戳直接转成会丢精度的 JS `number` 后再拼 ID 或做等值比较。
- **敏感字段治理**：借鉴 `pi-telemetry`，在 Schema 定义中标注敏感属性；敏感字段（原始 API key、未脱敏环境变量、凭据头）不得进入面向客户端的 DTO、事件 payload 或日志对象。

---

## 7. 导入与文件结构

- 导入按 `node:*` 内置模块、第三方包、`@ltop/*` 内部包、相对路径四组排列，组间空行；类型导入显式使用 `import type`。
- 默认在模块顶层导入。不要在函数里用动态 `import()` 隐藏循环依赖；只有确实为了按需加载重型可选模块（如 CLI 启动时按子命令懒加载 Ink TUI 或单文件导出器）时才允许动态导入，并注明原因。
- 避免滥用深层桶文件（barrel `index.ts`）做全量 `export *`，防止循环依赖和破坏 tree-shaking；每个包仅在包入口暴露清晰、收敛的公开 API。
- **库模块导入时必须零副作用**（不得在模块顶层打开 SQLite、启动定时器、绑定端口或读本地配置文件）。副作用仅限应用入口（`cli` 启动、`server` 工厂调用）。

---

## 8. 控制流

- 先校验输入和前置条件，再进入主逻辑。推荐 guard clause 提前返回，避免无意义的 `else` 包裹与深层嵌套。
- 多个互斥分支使用判别联合 + `switch` 穷尽检查（`never`），让新增枚举值时编译器直接报错。
- 复杂布尔条件提取为语义清晰的局部变量（如 `isLoopbackHost`、`shouldCompressPayload`）。
- 不要在同一个函数里混合协议解析、脱敏校验、数据库写入与 SSE 广播；按层拆清职责。

---

## 9. 异常、失败与成熟度

- 禁止空 `catch {}` 或吞掉异常后静默返回假数据。清理/资源释放路径中若捕获异常，必须记录结构化日志或显式重新抛出。
- 区分三类错误并映射到稳定错误码：
  - **输入/协议错误**（`INVALID_PAYLOAD`、`PAYLOAD_TOO_LARGE` → HTTP 400/413 或 oRPC `BAD_REQUEST`）
  - **环境/边界错误**（`PORT_IN_USE`、`DB_LOCKED`、`HARNESS_NOT_FOUND`）
  - **内部不变量错误**（`INTERNAL_ERROR`，不得把堆栈、本机绝对路径、SQL 原文或原始 prompt 内容暴露给客户端）
- 不要用大块 `try/catch` 防御几乎不会发生的推测性失败；也不要添加不可能的 `undefined` 检查掩盖已被破坏的内部契约。
- 审查时对每个 `try/catch` 和防御性 `if` 追问：**删掉它会让什么真实场景失败？** 如果答案只是“以前调试想看”，直接删掉。
- **遥测路径例外铁律（`adapter-core` / Ingest）**：采集侧绝不能因为观测器未启动、端口不可达或队列满而抛异常弄崩用户的 Agent 进程；必须捕获、计数（`droppedCount`）、限频记日志并干净降级。

---

## 10. 异步、并发、Worker 与生命周期

- **主线程非阻塞原则**：Fastify/oRPC 主线程中禁止执行重型同步 SQLite 聚合、大文件同步读写或大块同步压缩；存储写入与重查询按架构下沉至 `worker_threads`。
- 所有外部网络请求、子进程探测、流式读取必须具备明确超时和 `AbortSignal` 取消传播。
- 禁止无人管理的 fire-and-forget 异步任务。后台任务（微批 flush 定时器、WAL checkpoint、文件 watch、SSE 心跳）必须持有句柄，处理 rejection，并在 `shutdown()` 时可确定性地取消并等待收尾。
- 取消（`AbortError` / 客户端断开 SSE）是正常控制流，不是错误告警；必须确保取消后释放订阅监听器、关闭流并维持数据库一致性。
- 耗时统计、节流与冷却使用单调时钟（`performance.now()` / `process.hrtime.bigint()`）或可注入 `Clock`，不要用 `Date.now()` 差值算精确间隔。
- **SSE 与 TUI 节流**：SSE 事件流保证顺序与终止语义并配 15s 心跳；Ink TUI 接收高频 SSE 时必须在 store 层做 100–200ms 批量节流，禁止每个 token 直接触发 React 全屏重渲染。

---

## 11. 安全、隐私与 `stdout` 纪律

- 所有外部输入（OTLP HTTP body、NDJSON 行、ACP JSON-RPC 帧、oRPC input、CLI 参数、本地被探测文件）必须在边界校验大小与结构。
- 默认绑定 `127.0.0.1`，严格校验 `Host` / `Origin` 与写操作自定义头 `X-Ltop-Action: 1`。
- 脱敏（Redaction）在 ingest 落盘前执行；脱敏规则覆盖 `sensitive: true` 标记字段及常见凭据模式（API key、Bearer token、JWT、密钥头、邮箱等）。
- SQL 查询全部走 Kysely 参数化构造，严禁字符串拼接用户输入。
- 文件读取（L0 探测、配置文件、静态资源）必须做路径规范化与根目录边界校验，拒绝 `..` 越界与非法符号链接逃逸。
- **`stdout` 绝对纯净**：运行期日志全部经 `pino` 输出到 `stderr` 或日志文件；**禁止在业务代码中使用 `console.log`**。只有面向用户的 CLI 最终输出（`query --json`、ACP `proxy` 转发帧、明确命令行回显）才能写 `stdout`。

---

## 12. 日志与配置

- 服务端与后台任务统一使用 `pino` 子 logger，输出结构化事件名与低敏上下文字段（例如 `logger.info({ sessionId, spanCount }, 'ingest.flushed')`），禁止手写 `[INFO]`、`[Step 1]` 前缀，禁止把原始 prompt、工具参数或本机密钥拼进日志。
- 配置统一从 `LTOP_*` 环境变量、配置文件与 CLI flag 按单一优先级解析并由 Zod 校验，自上而下注入；不要在深层模块里各自直接读 `process.env`。
- 有业务含义的魔数（如默认端口 `4728`、微批间隔 `50ms`、队列上限 `10_000`、payload 压缩阈值、默认 TTL `7d`）提取为带单位的具名常量并说明经验依据。

---

## 13. 注释与文档

- 注释解释 **Why**（不直观的协议兼容、并发时序、SQLite WAL 语义、安全防线），不复述 **What**。
- 源码注释与 JSDoc 优先使用英文；用户可见中文文案及仓库内所有 Markdown 文档（含 `README.md`、`AGENTS.md`、`docs/` 与 `.agents/skills/`）统一使用中文。
- 禁止在源码中留下 `// P0`、`// [FIX]`、`// === SECTION ===` 等过程标记；`TODO` 必须关联具体 issue 或明确上下文。
- `// oxlint-disable-next-line <rule>` 必须附带具体理由，禁止裸禁用。
- 源码中不得泄露本机私有路径或无关内部仓库名称。

---

## 14. 测试规范

- 每个测试用例必须回答：**未来哪种真实回归会让它变红？** 如果答案只是“改了测试自己”，删掉它。
- 优先覆盖真实契约与边界行为：
  - Zod schema 解析与非法输入拒绝、JSON Schema 生成
  - OTLP JSON / Protobuf + gzip 解码、NDJSON 容错、ACP 状态机配对与 `waiting_human` 计时
  - 脱敏器命中与误伤边界、四维 Cache 计费与 `cost_unpriced` 区分
  - Kysely migrations、热冷分表写入、7 天 TTL 分片清理、并发读写一致性
  - Fastify 安全头/CORS/bodyLimit 拦截、三态端口恢复、SSE 断连清理与优雅停机
- 不测试私有 helper 内部细节；重复场景优先使用 `it.each(...)`（Vitest），且每条用例守护独立边界。
- 并发/节流测试使用可控的 `Clock`、deferred Promise 或显式同步点，不要靠盲目 `setTimeout` 赌时序。
- 测试不得依赖真实 API key、真实宿主机数据或外网请求；SQLite 测试一律使用内存库或独立临时目录并在 `afterEach` 清理。
- 不得为让测试变绿而删断言、放宽容差或篡改被测契约。

---

## 15. 验证命令与合并前检查

### 验证命令（脚手架就位后统一走 Vite+）

- 聚焦单测：`vp test <path/to/file.test.ts>`
- 代码静态检查与格式化：`vp check`（Oxlint + Oxfmt + 类型检查）
- 全量测试与构建：`vp test` / `vp run build`
- 补丁与空白检查：`git diff --check`

报告验证结果时，必须如实区分“已执行且通过”“未执行”“因依赖不可用而跳过”。

### 合并前自检清单

- [ ] 改动是否严格遵守 `schema` / `storage` / `core` / `server` / `adapter-core` / `cli` / `web` 单向依赖边界？
- [ ] `adapter-core` 是否依然零重型依赖，且失败时绝不抛异常影响宿主 Agent？
- [ ] 是否杜绝了 `any` 流入领域层，所有外部输入都在边界经 Zod 收窄？
- [ ] 主线程是否存在新的阻塞型同步 I/O 或无人清理的定时器 / SSE 订阅？
- [ ] 日志、错误响应、DTO 是否可能泄露 API key、原始 prompt 或本机敏感路径？
- [ ] 是否保持了 `stdout` 纯净（无散落 `console.log`）？
- [ ] 单文件是否少于 600 行、同目录直属文件是否不超过 12 个？
- [ ] 是否避免了大块内联多边形/SVG/几何 `const`，且 TSX 标签默认多行？
- [ ] 测试是否真正守护了外部契约与回归风险，且无无关重构或死代码？

---

## 16. 规模红线与前端可读性

### 16.1 文件与目录密度

- **单文件 600 行是硬红线**：不得以“以后再拆”合入；达到或超过 600 行必须在本次改动内按职责拆分。接近 400 行时就应评估。
- **同一目录直属文件 12 个是硬红线**：超过 12 个（不含子目录）必须按领域新建子目录并更新导入，不得继续平铺。
- 拆分按职责、边界或变化原因进行，不按行数机械切割；不得为凑行数制造只有 re-export 或纯转发的空壳文件。
- 自动生成文件、fixtures 与快照不计入上述行数；Archify/Artideck 生成的 HTML/SVG/回执 JSON 由 `.gitattributes` 的 `linguist-generated` 标记排除，审阅以 Markdown 与源 JSON 为准。生成文件必须在文件头或生成命令中注明来源，禁止手改。

### 16.2 禁止大块内联几何结构

- 禁止用大面积 `const` 字面量承载多边形顶点、SVG `path`、图标几何、Canvas 路径或大块静态坐标配置；**单个内联字面量的源码超过 2 KB 即违规**。
- 超限内容必须外置为 `.svg`、`.json` 或独立的 geometry 模块，并注明来源、坐标系与单位。
- 不得把二进制、Base64 大块或压缩数据伪装成源码常量；图表、地图与图标优先使用语义化 SVG 组件或资源导入，而不是在 TS/TSX 中硬编码坐标数组。

### 16.3 TSX 可读性

- JSX/TSX 标签默认**多行**：只要元素带属性或 children，就每个属性单独一行，结束标签不要挤在长行尾。
- 只有无属性、无 children 的极短元素（如 `<br />`、`<Divider />`）允许单行；单属性元素也优先多行。
- 复杂条件渲染先提取具名变量或子组件，禁止在 JSX 属性里堆叠长三元表达式与内联回调。
- 列表渲染必须提供稳定 `key`；除确实静态且不重排的列表外，不要用数组索引作为 `key`。
