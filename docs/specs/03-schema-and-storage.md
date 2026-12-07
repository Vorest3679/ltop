# Spec 03: 数据模型（Zod v4）与 SQLite 存储设计（Kysely）

> 本文档为 `ltop` v3 定稿的数据模型与存储规范，已结合 `../fork` 下 `magpie`、`oh-my-pi`（OTel GenAI + `omp-stats`）、`pi-telemetry`、`ACP`、`opencode`、`abtop` 源码核实字段边界，作为后续实现 `packages/schema` 与 `packages/storage` 的唯一依据。

---

## 1. 核心设计原则

1. **7 张核心表（5 热 + 1 冷 + 1 额度时序）**：
   - 追踪链路 6 表：`sessions` → `runs` → `spans`（核心热表 ~350B/行）→ `span_events` / `span_links` / `span_payloads`（独立冷表，zstd 压缩，7 天 TTL）。
   - 账号额度 1 表：`quota_snapshots`（独立时序表，统一承接 API 钱包余额、订阅滑动窗口 5h/7d、套餐点数）。
   - 小时/天预聚合 Rollup 表延后至 M1/M2 看板阶段按需引入。
2. **内部唯一 Token 口径（防跨来源重复算缓存）**：
   - `input_tokens` = **未命中缓存的新增输入（uncached）**
   - `cache_read_tokens` = 缓存读命中；`cache_write_tokens` = 缓存写创建
   - `output_tokens` = 总输出（含 reasoning）；`reasoning_tokens` = 推理子集（**绝不重复计入 total**）
   - `total_tokens = input_tokens + cache_read_tokens + cache_write_tokens + output_tokens`
   - OTLP 解码器在边界归一化（例如 `magpie` 导出的 `gen_ai.usage.input_tokens` 含缓存，解码时自动减去 `cache_read + cache_write`）。
3. **时间戳拆列策略（免全栈 `BigInt` 且保纳秒排序）**：
   - 热表存 `started_at_ms`（Unix 毫秒整数，JS 安全整数）+ `start_offset_ns`（`0..999_999` 毫秒内纳秒尾数）。
   - 排序、时间轴、图表聚合直接用安全整数；OTLP 回吐无损还原 `BigInt(started_at_ms) * 1_000_000n + BigInt(start_offset_ns)`。
4. **累计曲线读时计算（零落盘脏写）**：
   - `cumInputTokens`、`cumOutputTokens`、`cumCacheReadTokens`、`cumCacheWriteTokens`、`stepCacheHitRate`、`cumCacheHitRate` **不落库**，在读路径通过 SQL 窗口函数或内存 `O(N)` 扫描实时生成（3000 点 <0.3ms），天然抗乱序到达且随 UI 筛选实时重算。
5. **DevTools 有限枚举着色与 Phase 双轨阶段追踪**：
   - `spans.category` 固定 8 枚举（`llm | tool_read | tool_write | tool_exec | tool_net | subagent | human | system`），高吞吐 Canvas Overview Minimap 仅读 `[started_at_ms, ended_at_ms, category, status]`，绝不在概览图渲染自由文本。
   - `spans.phase` 固定 6 枚举（`investigate | plan | execute | verify | note | unknown`）+ `phase_source`（`harness | rule | async`）+ `plan_step_id`：M0 同步零开销规则初判，M2 后台低优先级异步精修。
6. **四级计费链与中转站倍率**：
   - 解析顺序：`reported`（上游实报）→ `override`（本地 `~/.ltop/pricing.toml` 按 provider/base_url 配倍率或单价）→ `catalog`（内置定期同步的 `const` 基准价表）→ `free` / `unpriced`（绝不把未命中价格表混成 `$0` 免费，保留四维 token 供补填后一键回填重算）。
   - 记录 `cost_source` 与 `price_multiplier`（防改倍率后对不上历史账），同时记录 `cost_no_cache_input_usd` 核算真实 Cache Savings。

---

## 2. 已拍板的 3 项边界策略

1. **无显式 `run_id` 的自动归并**：深通道（插件 / ACP）按显式 Turn 精确切 Run；无显式 Turn 的浅通道（如 `magpie` 网关 OTLP）按共享 `trace_id` 或同一 `session_id` 间隔 `<= 30s` 自动归入同一 Run。
2. **Session Fork 去重**：`sessions` 仅存 `parent_session_id` + `forked_from_span_id`，不复制父 session 历史 span（杜绝重复计费）；前端按需拼接父链展示。
3. **多渠道同调用并存**：M0 允许不同 `channel`（如同时开 `magpie` OTLP 与 harness 插件）并存并按渠道筛选；`spans.dedupe_key` 预留供 M1 自动折叠合并。

---

## 3. 核心表结构与索引 DDL（SQLite / Kysely）

### 3.1 `sessions`（会话目录、共享上下文与汇总缓存）

```sql
CREATE TABLE sessions (
  id                  TEXT PRIMARY KEY,
  harness             TEXT NOT NULL,
  channel             TEXT NOT NULL,
  launch_surface      TEXT,
  title               TEXT,
  cwd                 TEXT,
  project_name        TEXT,
  git_branch          TEXT,
  parent_session_id   TEXT,
  forked_from_span_id TEXT,
  status              TEXT NOT NULL DEFAULT 'active',
  current_phase       TEXT NOT NULL DEFAULT 'unknown',
  started_at_ms       INTEGER NOT NULL,
  ended_at_ms         INTEGER,
  last_activity_ms    INTEGER NOT NULL,
  run_count           INTEGER NOT NULL DEFAULT 0,
  span_count          INTEGER NOT NULL DEFAULT 0,
  total_tokens        INTEGER NOT NULL DEFAULT 0,
  cost_total_usd      REAL NOT NULL DEFAULT 0,
  unpriced_count      INTEGER NOT NULL DEFAULT 0,
  attrs_json          TEXT
);

CREATE INDEX idx_sessions_last_activity ON sessions(last_activity_ms DESC);
CREATE INDEX idx_sessions_project_time  ON sessions(project_name, last_activity_ms DESC);
CREATE INDEX idx_sessions_harness_time  ON sessions(harness, last_activity_ms DESC);
```

### 3.2 `runs`（单轮执行与跨 Run 对比）

```sql
CREATE TABLE runs (
  id                  TEXT PRIMARY KEY,
  session_id          TEXT NOT NULL,
  run_index           INTEGER NOT NULL,
  root_trace_id       TEXT,
  root_span_id        TEXT,
  title               TEXT,
  status              TEXT NOT NULL DEFAULT 'running',
  started_at_ms       INTEGER NOT NULL,
  ended_at_ms         INTEGER,
  wall_ms             INTEGER,
  model_ms            INTEGER NOT NULL DEFAULT 0,
  tool_ms             INTEGER NOT NULL DEFAULT 0,
  human_wait_ms       INTEGER NOT NULL DEFAULT 0,
  llm_calls           INTEGER NOT NULL DEFAULT 0,
  tool_calls          INTEGER NOT NULL DEFAULT 0,
  input_tokens        INTEGER NOT NULL DEFAULT 0,
  output_tokens       INTEGER NOT NULL DEFAULT 0,
  cache_read_tokens   INTEGER NOT NULL DEFAULT 0,
  cache_write_tokens  INTEGER NOT NULL DEFAULT 0,
  cost_total_usd      REAL NOT NULL DEFAULT 0,
  cost_unpriced_count INTEGER NOT NULL DEFAULT 0,
  UNIQUE(session_id, run_index)
);

CREATE INDEX idx_runs_session_time ON runs(session_id, started_at_ms);
CREATE INDEX idx_runs_trace        ON runs(root_trace_id);
```

### 3.3 `spans`（核心热表，~350B/行，严禁存大文本）

```sql
CREATE TABLE spans (
  span_id                 TEXT PRIMARY KEY,
  trace_id                TEXT NOT NULL,
  parent_span_id          TEXT,
  session_id              TEXT NOT NULL,
  run_id                  TEXT,
  dedupe_key              TEXT,
  category                TEXT NOT NULL DEFAULT 'system',
  phase                   TEXT NOT NULL DEFAULT 'unknown',
  phase_source            TEXT,
  plan_step_id            TEXT,
  kind                    TEXT NOT NULL,
  channel                 TEXT NOT NULL,
  harness                 TEXT NOT NULL,
  name                    TEXT NOT NULL,
  summary                 TEXT,
  purpose                 TEXT,
  agent_name              TEXT,
  agent_type              TEXT NOT NULL DEFAULT 'main',
  started_at_ms           INTEGER NOT NULL,
  start_offset_ns         INTEGER NOT NULL DEFAULT 0,
  ended_at_ms             INTEGER,
  duration_ms             INTEGER,
  ttft_ms                 INTEGER,
  first_reasoning_ms      INTEGER,
  timing_source           TEXT NOT NULL DEFAULT 'recorded',
  provider                TEXT,
  account_key             TEXT,
  request_model           TEXT,
  response_model          TEXT,
  service_tier            TEXT,
  reasoning_effort        TEXT,
  http_status             INTEGER,
  tool_name               TEXT,
  tool_call_id            TEXT,
  tool_kind               TEXT,
  tool_locations_json     TEXT,
  input_tokens            INTEGER NOT NULL DEFAULT 0,
  output_tokens           INTEGER NOT NULL DEFAULT 0,
  cache_read_tokens       INTEGER NOT NULL DEFAULT 0,
  cache_write_tokens      INTEGER NOT NULL DEFAULT 0,
  reasoning_tokens        INTEGER NOT NULL DEFAULT 0,
  cost_input_usd          REAL NOT NULL DEFAULT 0,
  cost_output_usd         REAL NOT NULL DEFAULT 0,
  cost_cache_read_usd     REAL NOT NULL DEFAULT 0,
  cost_cache_write_usd    REAL NOT NULL DEFAULT 0,
  cost_total_usd          REAL NOT NULL DEFAULT 0,
  cost_no_cache_input_usd REAL,
  cost_source             TEXT NOT NULL DEFAULT 'unpriced',
  price_multiplier        REAL NOT NULL DEFAULT 1.0,
  status                  TEXT NOT NULL DEFAULT 'ok',
  stop_reason             TEXT,
  error_type              TEXT,
  error_message           TEXT,
  has_payloads            INTEGER NOT NULL DEFAULT 0,
  attrs_json              TEXT
);

CREATE INDEX idx_spans_session_time ON spans(session_id, started_at_ms, start_offset_ns);
CREATE INDEX idx_spans_session_cat  ON spans(session_id, category, started_at_ms);
CREATE INDEX idx_spans_run_time     ON spans(run_id, started_at_ms, start_offset_ns);
CREATE INDEX idx_spans_trace_parent ON spans(trace_id, parent_span_id);
CREATE INDEX idx_spans_time_model   ON spans(started_at_ms, request_model, provider);
CREATE INDEX idx_spans_tool_time    ON spans(tool_name, started_at_ms);
```

### 3.4 `span_events`（时间轴竖线标尺事件）

```sql
CREATE TABLE span_events (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  span_id         TEXT NOT NULL,
  session_id      TEXT NOT NULL,
  time_ms         INTEGER NOT NULL,
  time_offset_ns  INTEGER NOT NULL DEFAULT 0,
  kind            TEXT NOT NULL,
  name            TEXT NOT NULL,
  label           TEXT NOT NULL,
  tokens_before   INTEGER,
  tokens_after    INTEGER,
  attrs_json      TEXT
);

CREATE INDEX idx_span_events_session_time ON span_events(session_id, time_ms);
CREATE INDEX idx_span_events_span         ON span_events(span_id, time_ms);
```

### 3.5 `span_links`（重试 / Fallback / 跨 Trace 因果关联）

```sql
CREATE TABLE span_links (
  span_id          TEXT NOT NULL,
  linked_trace_id  TEXT NOT NULL,
  linked_span_id   TEXT NOT NULL,
  relation         TEXT NOT NULL,
  attrs_json       TEXT,
  PRIMARY KEY (span_id, linked_span_id, relation)
) WITHOUT ROWID;

CREATE INDEX idx_span_links_target ON span_links(linked_span_id);
```

### 3.6 `span_payloads`（独立冷表：按 `kind` 拆行、zstd 压缩、7 天 TTL）

```sql
CREATE TABLE span_payloads (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  span_id         TEXT NOT NULL,
  session_id      TEXT NOT NULL,
  kind            TEXT NOT NULL,
  encoding        TEXT NOT NULL DEFAULT 'utf8',
  content         BLOB NOT NULL,
  size_bytes      INTEGER NOT NULL,
  original_bytes  INTEGER NOT NULL,
  truncated       INTEGER NOT NULL DEFAULT 0,
  redacted        INTEGER NOT NULL DEFAULT 0,
  created_at_ms   INTEGER NOT NULL,
  expires_at_ms   INTEGER,
  UNIQUE(span_id, kind)
);

CREATE INDEX idx_span_payloads_expires ON span_payloads(expires_at_ms) WHERE expires_at_ms IS NOT NULL;
CREATE INDEX idx_span_payloads_session ON span_payloads(session_id);
```

> `kind` 枚举：`prompt` | `completion` | `system_instructions` | `tool_args` | `tool_result` | `plan_snapshot` | `http_request` | `http_response` | `error_detail`。单块 `> 4096B` 使用 Node 内置 `node:zlib` `zstd` 压缩为 `BLOB`；单块超过截断上限（默认 `256 KiB`）截断并置 `truncated = 1`。

### 3.7 `quota_snapshots`（账号余额与订阅窗口时序）

```sql
CREATE TABLE quota_snapshots (
  id               INTEGER PRIMARY KEY AUTOINCREMENT,
  provider         TEXT NOT NULL,
  account_key      TEXT NOT NULL,
  account_label    TEXT,
  quota_kind       TEXT NOT NULL,
  window_key       TEXT NOT NULL,
  window_label     TEXT,
  source           TEXT NOT NULL,
  captured_at_ms   INTEGER NOT NULL,
  used_fraction    REAL,
  used_amount      REAL,
  remaining_amount REAL,
  limit_amount     REAL,
  unit             TEXT NOT NULL DEFAULT 'fraction',
  exhausted        INTEGER NOT NULL DEFAULT 0,
  unlimited        INTEGER NOT NULL DEFAULT 0,
  resets_at_ms     INTEGER,
  error_message    TEXT,
  attrs_json       TEXT
);

CREATE INDEX idx_quota_series   ON quota_snapshots(provider, account_key, window_key, captured_at_ms DESC);
CREATE INDEX idx_quota_captured ON quota_snapshots(captured_at_ms);
```

> **安全红线**：`account_key` 仅存用户昵称、脱敏邮箱或哈希前 8 位，严禁把 API Key 或 OAuth Token 写入数据库或日志。

---

## 4. SQLite 运行期 PRAGMA 与读写治理

连接打开后**第一条语句**必须先安装 `busy_timeout`（参考 `omp-stats`）：

```sql
PRAGMA busy_timeout = 5000;
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA temp_store = MEMORY;
PRAGMA cache_size = -65536;      -- 64 MiB page cache
PRAGMA wal_autocheckpoint = 0;   -- 由 Writer 在空闲窗口定时 PRAGMA wal_checkpoint(PASSIVE)
PRAGMA foreign_keys = OFF;       -- 热表写入允许乱序到达（子 span 先于父 span 到达），树关系在查询层组装
```

- 仅读连接（Reader Worker 与离线 `ltop query --json`）必须设置 `PRAGMA query_only = ON;`（并尽量以 `readOnly: true` 打开）。
- 7 天 TTL 清理仅在 Writer 线程按 `DELETE FROM span_payloads WHERE id IN (SELECT id FROM span_payloads WHERE expires_at_ms <= ? LIMIT 500)` 分片慢速执行。
