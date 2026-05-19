# ID-05 AI效能实时监测

## 目标

实时监控团队 **AI 代码采纳率、自动生成占比、Lint 违规率**，为管理者和开发者提供研发态势感知。

## 检测指标

| 指标 | 计算方式 | 刷新频率 |
|------|---------|:--:|
| AI 采纳率 | AI生成且被接受的代码行 / AI生成总代码行 | 每小时 |
| 自动生成占比 | AI生成代码行 / 项目总新增代码行 | 每小时 |
| Lint 违规率 | 含 Lint 违规的提交数 / 总提交数 | 每次提交 |
| AI 响应耗时 | P50/P95 毫秒 | 每次请求 |
| Prompt 字符数 | 平均/最大 Prompt 大小 | 每次请求 |
| 规则命中率 | 触发规则注入的请求数 / 总请求数 | 每小时 |

## 技术方案

```
┌────────────────────────────────────────────┐
│         ID-05 AI 效能实时监测               │
├────────────────────────────────────────────┤
│                                            │
│  IDE 插件埋点 ────────┐                    │
│  (每次 Prompt/响应)    │                    │
│                       ▼                    │
│  ┌──────────────────────────────┐          │
│  │      数据采集网关             │          │
│  │  · 批量写入（减少 IO）        │          │
│  │  · 数据去噪 & 脱敏            │          │
│  │  · 流式写入 Kafka            │          │
│  └──────────────┬───────────────┘          │
│                 │                           │
│                 ▼                           │
│  ┌──────────────────────────────┐          │
│  │     实时计算 (Flink / Spark)  │          │
│  │  · 滑动窗口聚合 (1h/24h/7d)   │          │
│  │  · 多维度统计 (团队/项目/个人) │          │
│  └──────────────┬───────────────┘          │
│                 │                           │
│    ┌────────────┼────────────┐             │
│    ▼            ▼            ▼             │
│ ┌──────┐  ┌──────────┐  ┌──────┐          │
│ │OLAP DB│  │ 时序库    │  │缓存  │          │
│ │ClickH │  │ Victoria │  │Redis │          │
│ └──┬───┘  └────┬─────┘  └──┬───┘          │
│    │           │           │               │
│    └───────────┼───────────┘               │
│                ▼                            │
│  ┌──────────────────────────────┐          │
│  │     API 查询层               │          │
│  │     看板数据接口              │          │
│  └──────────────────────────────┘          │
│                                            │
└────────────────────────────────────────────┘
```

### IDE 埋点事件定义

```typescript
interface PromptEvent {
  event_type: 'PROMPT_SENT';
  timestamp: number;
  user_id: string;
  project_id: string;
  file_path: string;
  prompt_text_hash: string;    // SHA256 (脱敏)
  prompt_length: number;
  context_tokens: number;
  rules_version: string;
}

interface AdoptionEvent {
  event_type: 'CODE_ADOPTED' | 'CODE_REJECTED' | 'CODE_MODIFIED';
  timestamp: number;
  user_id: string;
  project_id: string;
  file_path: string;
  prompt_event_id: string;
  lines_generated: number;
  lines_adopted: number;
  adoption_ratio: number;       // 0.0 - 1.0
}
```

## 数据模型

```sql
-- 原始埋点事件 (时序表)
CREATE TABLE prompt_events (
    id              BIGSERIAL,
    event_time      TIMESTAMP NOT NULL,
    user_id         BIGINT,
    project_id      BIGINT,
    team_id         BIGINT,
    event_type      VARCHAR(32),
    prompt_hash     VARCHAR(64),
    prompt_length   INTEGER,
    context_tokens  INTEGER,
    rules_version   VARCHAR(16)
) PARTITION BY RANGE (event_time);

-- 效能聚合指标 (按小时)
CREATE TABLE efficacy_metrics_hourly (
    id              BIGSERIAL PRIMARY KEY,
    hour_bucket     TIMESTAMP NOT NULL,
    project_id      BIGINT,
    team_id         BIGINT,
    total_prompts   INTEGER DEFAULT 0,
    total_lines_gen INTEGER DEFAULT 0,
    total_lines_adopted INTEGER DEFAULT 0,
    adoption_rate   FLOAT,                  -- 采纳率
    lint_violations INTEGER DEFAULT 0,
    avg_latency_ms  FLOAT,
    p95_latency_ms  FLOAT,
    UNIQUE (hour_bucket, project_id, team_id)
);
```

## 接口设计

```
GET /api/v1/efficacy/overview?team_id=5&period=7d

Response:
{
  "overview": {
    "adoption_rate": 0.72,
    "auto_gen_ratio": 0.45,
    "lint_violation_rate": 0.08,
    "avg_latency_ms": 1200,
    "p95_latency_ms": 3500,
    "total_prompts_7d": 2840
  },
  "trend": [
    {"date": "2026-05-13", "adoption_rate": 0.68},
    {"date": "2026-05-14", "adoption_rate": 0.71},
    ...
  ],
  "top_users": [
    {"user": "张三", "adoption_rate": 0.88, "prompts": 320},
    ...
  ],
  "alerts": [
    {"message": "Lint 违规率较昨日上升 15%", "level": "WARNING"}
  ]
}
```

## 依赖

- IDE 插件埋点 SDK
- Kafka / 消息队列
- ClickHouse / VictoriaMetrics 时序存储
- 看板前端 (ECharts)

## 验收标准

1. 数据采集延迟 < 5 秒
2. 看板支持实时刷新（< 1 秒响应）
3. 支持 50 人团队规模（日埋点量 ~10万条）
