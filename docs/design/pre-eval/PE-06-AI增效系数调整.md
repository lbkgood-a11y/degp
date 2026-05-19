# PE-06 AI增效系数调整

## 目标

基于 PE-03 资产复用评估结果和 PE-05 历史基准，对原子任务的估算工时进行**双向动态调整**：

- **正向增效**：命中高匹配度黄金资产 → 调减估算工时
- **风险补偿**：触及技术盲区 → 自动调增 15%-20% 预警工时

## 输入/输出

```
输入：PE-04 原子任务列表 + PE-03 复用评估 + PE-05 历史基准
  ↓
输出：调整后的工时预估表（含增效/风险因子）
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `task_id` | string | 原子任务 ID |
| `base_man_days` | float | PE-05 基准人天 |
| `efficiency_factor` | float | 增效系数 (-0.3 ~ +0.2) |
| `adjusted_man_days` | float | 调整后人天 |
| `adjustment_reasons` | object[] | 调整原因列表 |
| `confidence` | float | 置信度 (0-1) |

## 技术方案

```
┌──────────────────────────────────────────────────────┐
│               PE-06 AI 增效系数调整                     │
├──────────────────────────────────────────────────────┤
│                                                      │
│  PE-04 原子任务 ─────────┐                           │
│                          │                           │
│  PE-03 复用评估 ─────────┤                           │
│                          ├──▶ ┌───────────────────┐ │
│  PE-05 历史基准 ─────────┘    │   增效计算引擎      │ │
│                               ├───────────────────┤ │
│  ┌──────────────┐             │                    │ │
│  │ 企业技术能力   │───────────▶│ 1. 匹配度评估      │ │
│  │ 矩阵         │             │    · 资产命中率    │ │
│  └──────────────┘             │    · 团队熟悉度    │ │
│                               │                    │ │
│  ┌──────────────┐             │ 2. 风险识别        │ │
│  │ 技术盲区清单   │───────────▶│    · 技术盲区检测  │ │
│  └──────────────┘             │    · 接口复杂度    │ │
│                               │    · 无历史参考    │ │
│                               │                    │ │
│                               │ 3. 系数计算        │ │
│                               │    · 正向增效叠加  │ │
│                               │    · 风险补偿叠加  │ │
│                               │    · 置信度评估    │ │
│                               └─────────┬─────────┘ │
│                                         │           │
│                                         ▼           │
│                               ┌───────────────────┐ │
│                               │  调整后工时预估表    │ │
│                               └───────────────────┘ │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### 增效系数规则引擎

```yaml
rules:
  # 正向增效规则
  - id: EFF-01
    condition: asset.reuse_type == "DIRECT_IMPORT"
    effect: -0.30              # 减 30%
    description: "可直接引入依赖"
    
  - id: EFF-02
    condition: asset.reuse_type == "CONFIG_ADAPT"
    effect: -0.15              # 减 15%
    description: "配置化适配即可"
    
  - id: EFF-03
    condition: team_experience >= 3  # 团队有 ≥3 次类似经验
    effect: -0.10
    description: "团队熟悉该技术栈"
    
  # 风险补偿规则
  - id: RISK-01
    condition: tech_in_blind_zone
    effect: +0.20              # 加 20%
    description: "技术平台组未触及过的技术"
    
  - id: RISK-02
    condition: external_api_count >= 5
    effect: +0.15
    description: "涉及 ≥5 个外部系统接口"

  - id: RISK-03
    condition: no_similar_history  # 无类似历史项目
    effect: +0.15
    description: "缺乏历史参考基准"

  # 系数范围约束
  - total_factor_range: [-0.30, +0.20]   # 总调整不超过此区间
```

### 调整公式

```
adjusted_man_days = base_man_days × (1 + Σ efficiency_factors)
confidence = max(0.3, 1.0 - 0.1 × blind_zone_count - 0.05 × missing_reference_count)
```

## 数据模型

```sql
-- 企业技术能力矩阵
CREATE TABLE tech_capability_matrix (
    id              BIGSERIAL PRIMARY KEY,
    tech_name       VARCHAR(128) NOT NULL,      -- 技术名称
    team_id         BIGINT,                     -- 负责团队
    proficiency     INTEGER CHECK (1-5),         -- 熟练度 1-5
    project_count   INTEGER DEFAULT 0,           -- 历史项目数
    blind_zone      BOOLEAN DEFAULT FALSE,       -- 是否为技术盲区
    last_used_date  DATE,
    updated_at      TIMESTAMP DEFAULT NOW()
);

-- 增效调整记录
CREATE TABLE efficiency_adjustments (
    id              BIGSERIAL PRIMARY KEY,
    project_id      BIGINT NOT NULL,
    task_id         BIGINT NOT NULL,            -- PE-04 原子任务
    base_man_days   FLOAT NOT NULL,
    adjustments     JSONB NOT NULL,             -- [{rule_id, factor, reason}]
    total_factor    FLOAT NOT NULL,
    adjusted_man_days FLOAT NOT NULL,
    confidence      FLOAT,
    evidence        JSONB,                      -- 证据链
    created_at      TIMESTAMP DEFAULT NOW()
);
```

## 接口设计

```
POST /api/v1/pre-eval/adjust-effort
Request:
{
  "project_id": "P2026-001",
  "tasks": [
    {
      "task_id": "T-001",
      "base_man_days": 5.0,
      "reuse_evaluations": [{"asset_id": "AST-0052", "reuse_type": "DIRECT_IMPORT"}],
      "tech_stack": ["Java", "Redis"]
    }
  ]
}

Response:
{
  "adjusted_tasks": [
    {
      "task_id": "T-001",
      "base_man_days": 5.0,
      "efficiency_factor": -0.20,
      "adjusted_man_days": 4.0,
      "adjustment_reasons": [
        {"rule": "EFF-01", "reason": "可直接引入《通用校验组件》", "factor": -0.30},
        {"rule": "RISK-02", "reason": "涉及 Redis 集群配置盲区", "factor": +0.10}
      ],
      "confidence": 0.85
    }
  ],
  "summary": {
    "total_base_days": 45,
    "total_adjusted_days": 38,
    "overall_efficiency": 0.16,
    "risk_flagged_tasks": 2
  }
}
```

## 依赖

- PE-03 复用评估结果
- PE-04 原子任务列表
- PE-05 历史基准数据
- 企业技术能力矩阵
- 技术盲区清单（管理员维护）

## 验收标准

1. 正向增效带来的工时调减不超过 30%
2. 风险补偿带来的工时调增不超过 20%
3. 调整后的工时与实际偏差 < 20%（以项目结项数据反向验证）
