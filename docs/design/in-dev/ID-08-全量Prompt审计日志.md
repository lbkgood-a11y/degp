# ID-08 全量 Prompt 审计日志

## 目标

**全量记录**每条 Prompt 指令、引用的上下文资料、注入的规则内容及规则执行结果，形成完整的审计链条，满足国企合规审计要求。

## 审计日志范围

| 记录项 | 内容 | 保留期限 |
|--------|------|:--:|
| 原始 Prompt | 开发者输入（脱敏后） | 3年 |
| 静默注入规则 | 被注入的系统规则列表 + 具体文本 | 3年 |
| RAG 检索结果 | 引用的知识文档 ID + chunk 文本 | 3年 |
| 上下文片段 | 代码片段的文件路径 + 内容摘要 | 1年 |
| AI 生成代码 | 完整生成内容 | 3年 |
| 采纳结果 | 采纳/拒绝/修改 + 最终提交的代码 | 3年 |
| 规则执行结果 | PASS / FLAGGED / BLOCKED | 3年 |
| 例外审批记录 | 审批链 + 例外原因 | 永久 |

## 技术方案

```
┌────────────────────────────────────────────┐
│         ID-08 全量 Prompt 审计日志           │
├────────────────────────────────────────────┤
│                                            │
│  ┌───────────────────────────┐             │
│  │    日志记录切面 (AOP)       │             │
│  │    无侵入式拦截所有AI请求    │             │
│  └─────────────┬─────────────┘             │
│                │                             │
│                ▼                             │
│  ┌───────────────────────────┐             │
│  │   审计事件构建器            │             │
│  │   · 关联所有上下文          │             │
│  │   · 生成唯一事件 ID         │             │
│  │   · 打时间戳 & 签名         │             │
│  └─────────────┬─────────────┘             │
│                │                             │
│                ▼                             │
│  ┌───────────────────────────┐             │
│  │   脱敏处理器               │             │
│  │   · 敏感数据自动识别        │             │
│  │   · 密钥/密码自动替换为***  │             │
│  │   · 个人隐私信息脱敏        │             │
│  └─────────────┬─────────────┘             │
│                │                             │
│                ▼                             │
│  ┌───────────────────────────┐             │
│  │   不可篡改存储              │             │
│  │   · 对象存储 (MinIO/OSS)   │             │
│  │   · 区块链哈希链 (可选)     │             │
│  │   · WORM (Write Once Read  │             │
│  │     Many) 合规存储          │             │
│  └─────────────┬─────────────┘             │
│                │                             │
│                ▼                             │
│  ┌───────────────────────────┐             │
│  │   审计检索服务              │             │
│  │   · 全文检索 (ES)          │             │
│  │   · 时间范围查询            │             │
│  │   · 关联跳转                │             │
│  │   · 导出审计报告            │             │
│  └───────────────────────────┘             │
│                                            │
└────────────────────────────────────────────┘
```

### 审计事件结构

```json
{
  "event_id": "AUDIT-20260519-0001-A7B3",
  "event_chain_id": "CHAIN-P2026-001-00001",
  "timestamp": "2026-05-19T14:32:01.123Z",
  "user_id": "U-0123",
  "project_id": "P2026-001",
  "team_id": "T-005",
  "session_id": "IDE-SESSION-XYZ",
  
  "input": {
    "user_prompt_hash": "SHA256:abc123...",
    "user_prompt_sanitized": "帮我写一个用户登录接口...(已脱敏)",
    "cursor_file": "UserController.java",
    "cursor_line": 45
  },
  
  "rules_injected": [
    {
      "rule_code": "RULE-DB-001",
      "rule_version": "1.3.0",
      "rule_text": "必须使用国产数据库达梦DM8",
      "enforcement_level": "L3",
      "execution_result": "PASS"
    }
  ],
  
  "rag_context": [
    {
      "doc_id": "DOC-0052",
      "doc_version": "v3.2",
      "chunk_ids": ["CHK-0123", "CHK-0456"],
      "relevance_scores": [0.87, 0.72]
    }
  ],
  
  "code_context": {
    "files": ["PaymentService.java", "Payment.java"],
    "total_tokens": 3500
  },
  
  "output": {
    "generated_code_hash": "SHA256:def456...",
    "lines_generated": 45,
    "final_prompt_tokens": 5200,
    "response_tokens": 680,
    "latency_ms": 1250,
    "model": "deepseek-v4"
  },
  
  "adoption": {
    "status": "PARTIALLY_ADOPTED",
    "lines_adopted": 38,
    "adoption_ratio": 0.84,
    "commit_hash": null,
    "commit_timestamp": null
  },
  
  "integrity": {
    "event_hash": "SHA256:ghi789...",
    "prev_event_hash": "SHA256:jkl012..."
  }
}
```

## 数据模型

```sql
-- 审计日志主表（时序分区）
CREATE TABLE audit_logs (
    id                  BIGSERIAL,
    event_id            VARCHAR(64) UNIQUE NOT NULL,
    event_chain_id      VARCHAR(64) NOT NULL,     -- 关联同一 Prompt 生命周期
    event_time          TIMESTAMP NOT NULL,
    user_id             BIGINT,
    project_id          BIGINT,
    team_id             BIGINT,
    
    -- JSON 字段存储完整审计内容
    input_data          JSONB,
    rules_injected      JSONB,
    rag_context         JSONB,
    code_context        JSONB,
    output_data         JSONB,
    adoption_data       JSONB,
    integrity_data      JSONB,
    
    -- 全文检索
    searchable_text     TEXT,                      -- 可检索文本摘要
    
    created_at          TIMESTAMP DEFAULT NOW()
) PARTITION BY RANGE (event_time);

-- 全文索引
CREATE INDEX idx_audit_search ON audit_logs USING GIN (to_tsvector('simple', searchable_text));

-- 审计链完整性校验
CREATE TABLE audit_chains (
    chain_id            VARCHAR(64) PRIMARY KEY,
    event_count         INTEGER,
    first_event_hash    VARCHAR(64),
    last_event_hash     VARCHAR(64),
    chain_status        VARCHAR(16),               -- OPEN / CLOSED
    closed_at           TIMESTAMP
);
```

## 接口设计

```
# 查询审计日志
GET /api/v1/audit/search?project_id=P2026-001&user_id=U-0123&from=2026-05-01&to=2026-05-19&keyword=登录

Response:
{
  "total": 142,
  "events": [
    {
      "event_id": "AUDIT-20260519-0001-A7B3",
      "timestamp": "2026-05-19T14:32:01Z",
      "user_name": "张三",
      "prompt_summary": "帮我写一个用户登录接口...",
      "adoption_status": "PARTIALLY_ADOPTED",
      "rule_violations": 0
    }
  ]
}

# 导出审计报告
POST /api/v1/audit/export
{
  "project_id": "P2026-001",
  "from": "2026-03-01",
  "to": "2026-06-01",
  "format": "pdf",
  "include_sections": ["prompts", "rules", "adoption", "compliance"]
}
```

## 依赖

- 对象存储 (MinIO / 阿里云 OSS)
- Elasticsearch (全文检索)
- 区块链/哈希链（可选防篡改）

## 验收标准

1. 每条 AI 交互 100% 记录，无遗漏
2. 日志不可篡改（修改即哈希链断裂可检测）
3. 单条审计事件可 3 秒内检索到
4. 审计报告导出包含合规审查所需全部字段
