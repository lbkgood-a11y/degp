# PE-07 AI辅助工时预估表

## 目标

聚合 PE-04~PE-06 产出，生成结构化的《AI 辅助开发工时预估表》，作为立项审批附件。

## 输入/输出

```
输入：PE-04 原子任务 + PE-05 历史基准 + PE-06 调整系数
  ↓
输出：《AI 辅助开发工时预估表》
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `功能点` | string | 功能模块名称 |
| `任务数` | int | 该模块包含的原子任务数 |
| `传统预估人天` | float | PE-05 历史基准 |
| `AI赋后人天` | float | PE-06 调整后 |
| `节省率` | float | (传统 - AI赋)/传统 |
| `资源建议` | string[] | 建议人员、技术栈 |
| `风险等级` | enum | `低` / `中` / `高` |
| `证据引用` | object[] | 支撑数据的来源 |

## 技术方案

```
PE-04 任务 ────┐
PE-05 基准 ────┤
PE-06 系数 ────┘
                │
                ▼
┌──────────────────────────────────────┐
│          PE-07 工时预估表生成          │
├──────────────────────────────────────┤
│                                      │
│  ┌──────────────────────────────┐   │
│  │     任务聚合 (Rollup)         │   │
│  │  原子任务 → 功能模块汇总       │   │
│  └──────────────┬───────────────┘   │
│                 │                    │
│                 ▼                    │
│  ┌──────────────────────────────┐   │
│  │     资源匹配引擎              │   │
│  │  技术栈 → 建议人员/团队       │   │
│  └──────────────┬───────────────┘   │
│                 │                    │
│                 ▼                    │
│  ┌──────────────────────────────┐   │
│  │     证据链生成               │   │
│  │  每项预估标注数据来源         │   │
│  └──────────────┬───────────────┘   │
│                 │                    │
│                 ▼                    │
│  ┌──────────────────────────────┐   │
│  │     导出引擎                 │   │
│  │  PDF / Excel / 在线预览       │   │
│  └──────────────────────────────┘   │
│                                      │
└──────────────────────────────────────┘
```

### 表格模板

| 功能点 | 任务数 | 传统人天 | AI赋后人天 | 节省率 | 建议资源 | 风险 |
|--------|:--:|:--:|:--:|:--:|------|:--:|
| 用户认证模块 | 4 | 8.0 | 5.5 | 31% | 基础平台组 / Java | 低 |
| 订单管理模块 | 6 | 14.0 | 11.0 | 21% | 交易组 / Spring Boot | 中 |
| 报表导出模块 | 3 | 10.0 | 12.0 | -20% | 数据组 / ETL | 高 |
| **合计** | **13** | **32.0** | **28.5** | **11%** | - | - |

### 导出格式

- **PDF**：正式立项附件，含签章位、版本号
- **Excel**：可进一步人工调整的数据表
- **在线视图**：Web 端可筛选、排序、下钻到原子任务级

## 数据模型

```sql
CREATE TABLE effort_estimation_sheets (
    id              BIGSERIAL PRIMARY KEY,
    project_id      BIGINT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(16) DEFAULT 'DRAFT',  -- DRAFT / SUBMITTED / APPROVED
    modules         JSONB NOT NULL,               -- 功能模块列表 + 明细
    total_tasks     INTEGER,
    total_traditional_days FLOAT,
    total_ai_days   FLOAT,
    overall_saving  FLOAT,
    evidence_links  JSONB,                        -- 证据引用链接
    exported_pdf    VARCHAR(512),                 -- PDF 文件路径
    exported_excel  VARCHAR(512),                 -- Excel 文件路径
    created_by      BIGINT,
    approved_by     BIGINT,
    approved_at     TIMESTAMP,
    created_at      TIMESTAMP DEFAULT NOW()
);
```

## 接口设计

```
POST /api/v1/pre-eval/generate-sheet
Request:
{
  "project_id": "P2026-001",
  "tasks": [...],      // PE-06 调整后任务
  "format": "pdf"      // pdf / excel / online
}

Response:
{
  "sheet_id": "SHT-001",
  "url": "/api/v1/pre-eval/sheets/SHT-001/download",
  "preview": { ... }
}
```

## 依赖

- PE-04, PE-05, PE-06
- PDF/Excel 生成库 (Apache POI / iText / Puppeteer)
- 企业组织架构（人员/团队信息）

## 验收标准

1. 表格包含完整的五列结构（功能点/传统/赋能/节省/建议）
2. 每项预估可追溯到具体的证据来源
3. 导出 PDF 符合企业公文格式要求
