# 架构细节：Post-Audit 事件驱动异步架构

---

## 概述

Post-Audit 需要分析全量代码（中大型项目 5-10 分钟），必须异步执行。采用 **Kafka 事件驱动 + 任务状态机** 实现。

## 事件流全景

```
┌──────────────────────────────────────────────────────────────────┐
│                  Post-Audit 事件驱动流程                          │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  触发源                     Kafka                    消费者       │
│  ──────                   ────────                  ──────       │
│                                                                  │
│  ┌─────────┐              ┌──────────┐            ┌───────────┐ │
│  │MR Hook  │──POST──────▶│ Topic:   │──消费──▶  │Post-Audit │ │
│  └─────────┘              │ audit.   │            │ Service   │ │
│                           │ trigger  │            └─────┬─────┘ │
│  ┌─────────┐              └──────────┘                  │       │
│  │管理台手动│──POST──────▶                              │       │
│  └─────────┘                                           │       │
│                                                        │       │
│  ┌─────────┐              ┌──────────┐                 │       │
│  │定时任务  │──POST──────▶│ Topic:   │                 │       │
│  │(全量审计)│              │ audit.   │                 │       │
│  └─────────┘              │ batch    │                 │       │
│                           └──────────┘                 │       │
│                                                        │       │
│                                          执行完成后      │       │
│                                              │          │       │
│                              ┌───────────────┼──────────┘       │
│                              │               │                  │
│                              ▼               ▼                  │
│                         ┌──────────┐   ┌──────────┐            │
│                         │ Topic:   │   │ Topic:   │            │
│                         │ audit.   │   │ audit.   │            │
│                         │ completed│   │ failed   │            │
│                         └────┬─────┘   └────┬─────┘            │
│                              │               │                  │
│                              ▼               ▼                  │
│                         ┌─────────┐    ┌─────────┐             │
│                         │通知消费者│    │重试消费者│             │
│                         └────┬────┘    └─────────┘             │
│                              │                                  │
│              ┌───────────────┼───────────────┐                  │
│              ▼               ▼               ▼                  │
│        ┌──────────┐  ┌──────────┐  ┌──────────────┐            │
│        │GitLab MR │  │Dashboard │  │管理台通知     │            │
│        │Comment   │  │数据刷新   │  │(WebSocket)   │            │
│        └──────────┘  └──────────┘  └──────────────┘            │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## Kafka Topic 设计

### Topic 1: `audit.trigger` (普通优先级)

```yaml
用途: MR Hook、管理台手动触发的单项审计
分区数: 3
副本数: 2
保留: 7 天
消息格式:
  key: project_id (保证同项目消息有序)
  value: AuditTriggerEvent
```

### Topic 2: `audit.batch` (低优先级)

```yaml
用途: 定时全量审计、批量重审
分区数: 1
副本数: 2
保留: 3 天
消息格式:
  key: batch_id
  value: BatchAuditEvent
```

### Topic 3: `audit.completed`

```yaml
用途: 审计完成通知
分区数: 3
保留: 30 天
```

### Topic 4: `audit.failed`

```yaml
用途: 审计失败 → 重试决策 → 死信
分区数: 1
保留: 7 天
```

### Topic 5: `audit.status` (compacted)

```yaml
用途: 审计任务状态快照 (compact log，保留每个key最新值)
分区数: 3
保留: 永久 (compacted)
key: project_id:version
value: AuditStatusSnapshot
```

## 事件 Schema

### AuditTriggerEvent

```json
{
  "event_id": "evt-20260519-001",
  "event_type": "AuditTriggered",
  "timestamp": "2026-05-19T15:30:00Z",
  "trace_id": "trace-abc123",
  "source": "MR_HOOK",           // MR_HOOK | MANUAL | SCHEDULED
  "source_detail": {
    "mr_id": "MR-1234",
    "gitlab_project_id": 567
  },
  "audit_request": {
    "project_id": "P2026-001",
    "branch": "main",
    "commit_hash": "abc123def456",
    "audit_scopes": ["REQUIREMENT_REGRESSION", "LOGIC_VERIFY", "COMPLIANCE_SCAN"],
    "priority": "NORMAL"         // HIGH | NORMAL | LOW
  }
}
```

### AuditStatusEvent (写入 compacted topic)

```json
{
  "project_id": "P2026-001",
  "version": 1,
  "status": "RUNNING",          // PENDING → RUNNING → COMPLETED / FAILED
  "progress": {
    "phase": "LOGIC_VERIFY",    // 当前执行阶段
    "percent": 65,
    "files_processed": 120,
    "files_total": 185
  },
  "started_at": "2026-05-19T15:30:01Z",
  "estimated_completion": "2026-05-19T15:35:00Z",
  "updated_at": "2026-05-19T15:33:00Z"
}
```

### AuditCompletedEvent

```json
{
  "event_id": "evt-20260519-002",
  "event_type": "AuditCompleted",
  "timestamp": "2026-05-19T15:34:52Z",
  "trace_id": "trace-abc123",
  "project_id": "P2026-001",
  "commit_hash": "abc123def456",
  "result": {
    "composite_score": 87,
    "grade": "B+",
    "critical_count": 2,
    "high_count": 5,
    "report_url": "/api/v1/reports/RPT-P2026-001-001"
  },
  "callback": {
    "type": "MR_COMMENT",
    "mr_id": "MR-1234",
    "gitlab_project_id": 567
  }
}
```

## Post-Audit 消费者设计

### 消费者组划分

```
audit.trigger  → consumer-group: "post-audit-worker"  (最多3个实例，对应3分区)
audit.batch    → consumer-group: "post-audit-batch"    (1个实例)
```

### 消费者处理流程

```java
@KafkaListener(topics = "audit.trigger", groupId = "post-audit-worker")
public void onAuditTriggered(AuditTriggerEvent event) {
    String projectId = event.getAuditRequest().getProjectId();
    
    try {
        // 1. 更新状态为 RUNNING
        publishStatus(projectId, AuditStatus.RUNNING, 0);
        
        // 2. 拉取代码 (Git Clone)
        Path repoPath = gitService.cloneProject(projectId, event.getCommitHash());
        publishStatus(projectId, "CLONING_DONE", 10);
        
        // 3. 按 scope 顺序执行审计
        List<AuditScope> scopes = event.getAuditScopes();
        
        if (scopes.contains("REQUIREMENT_REGRESSION")) {
            publishStatus(projectId, "REQ_REGRESSION", 20);
            var reqResult = requirementRegression.audit(projectId, repoPath);  // PA-01
        }
        
        if (scopes.contains("LOGIC_VERIFY")) {
            publishStatus(projectId, "LOGIC_VERIFY", 40);
            var logicResult = logicVerifier.verify(repoPath);                  // PA-02
        }
        
        if (scopes.contains("COMPLIANCE_SCAN")) {
            publishStatus(projectId, "COMPLIANCE", 70);
            var complianceResult = complianceScanner.scan(repoPath);           // PA-07
        }
        
        // 4. 生成审计报告
        publishStatus(projectId, "GENERATING_REPORT", 85);
        var report = reportGenerator.generate(projectId, allResults);          // PA-12
        
        // 5. 标记缺失逻辑
        var markers = missingLogicMarker.mark(report.getFindings());           // PA-03
        
        // 6. 扫描黄金代码
        var goldenCandidates = goldenCodeScanner.scan(repoPath);               // PA-08
        
        // 7. 发布完成事件
        publishStatus(projectId, AuditStatus.COMPLETED, 100);
        kafkaTemplate.send("audit.completed", buildCompletedEvent(event, report));
        
        // 8. 清理
        gitService.cleanup(projectId);
        
    } catch (Exception e) {
        log.error("Audit failed for project {}", projectId, e);
        publishStatus(projectId, AuditStatus.FAILED, -1);
        kafkaTemplate.send("audit.failed", buildFailedEvent(event, e));
    }
}
```

## 失败处理与重试

### 重试策略

```java
@Component
public class AuditFailureHandler {
    
    private static final int MAX_RETRIES = 3;
    private static final int[] RETRY_DELAYS_MINUTES = {5, 30, 120};  // 递增退避
    
    @KafkaListener(topics = "audit.failed", groupId = "post-audit-retry")
    public void onAuditFailed(AuditFailedEvent event) {
        int retryCount = event.getRetryCount();
        
        if (retryCount >= MAX_RETRIES) {
            // 进入死信队列
            kafkaTemplate.send("audit.dead-letter", event);
            
            // 通知管理台
            notificationService.notify(
                event.getProjectId(),
                "审计失败已达最大重试次数，需人工介入",
                Severity.HIGH
            );
            return;
        }
        
        // 判断是否可重试
        if (!isRetryable(event.getErrorType())) {
            // 不可恢复错误（如项目不存在、权限不足）→ 直接死信
            kafkaTemplate.send("audit.dead-letter", event);
            return;
        }
        
        // 延迟重试
        int delayMinutes = RETRY_DELAYS_MINUTES[retryCount];
        AuditTriggerEvent retryEvent = event.toRetryEvent(retryCount + 1);
        
        // 使用 Kafka 延迟消费（或定时任务轮询）
        scheduleRetry(retryEvent, delayMinutes);
    }
    
    private boolean isRetryable(String errorType) {
        return List.of("NETWORK_TIMEOUT", "LLM_RATE_LIMIT", "GIT_CLONE_FAILED")
            .contains(errorType);
    }
}
```

### 死信队列

```
audit.dead-letter topic (保留 90 天)
  → 消费者写入 dead_letter 数据库表
  → 管理台展示"审计失败"列表
  → 支持手动重试
```

## 消费者扩展策略

```
                    ┌─────────────────────────────────┐
                    │     Post-Audit Worker Pool       │
                    ├─────────────────────────────────┤
                    │                                 │
                    │  audit.trigger (3 partitions)    │
                    │      │          │          │     │
                    │      ▼          ▼          ▼     │
                    │  ┌──────┐ ┌──────┐ ┌──────┐     │
                    │  │Worker│ │Worker│ │Worker│     │
                    │  │  1   │ │  2   │ │  3   │     │
                    │  └──────┘ └──────┘ └──────┘     │
                    │                                 │
                    │  每增加 1 分区 → 增加 1 Worker    │
                    │  最大并发: 分区数                 │
                    │  单个项目审计约 5-10 分钟         │
                    │                                 │
                    │  日均 MR 量估算:                 │
                    │  50人团队 × 2 MR/人/天 = 100     │
                    │  3 Worker × 6 次/小时 = 18 MR/h  │
                    │  100 / 8h = 12.5 MR/h < 18 ✓    │
                    │                                 │
                    └─────────────────────────────────┘
```

## 审计任务状态追踪

### 管理台查询当前审计状态

```
GET /api/v1/post-audit/status/{project_id}

Response:
{
  "project_id": "P2026-001",
  "latest_version": 1,
  "status": "RUNNING",
  "progress": {
    "phase": "LOGIC_VERIFY",
    "phase_description": "正在进行逻辑正确性核验",
    "percent": 65,
    "files_processed": 120,
    "files_total": 185
  },
  "started_at": "2026-05-19T15:30:01Z",
  "estimated_completion": "2026-05-19T15:35:00Z",
  "history": [
    {"version": 1, "status": "COMPLETED", "score": 87, "completed_at": "2026-05-15T10:22:00Z"}
  ]
}
```

### WebSocket 实时进度推送

```java
// 管理台订阅项目审计进度
@EventListener
public void onAuditProgress(AuditStatusEvent event) {
    simpMessagingTemplate.convertAndSend(
        "/topic/audit/" + event.getProjectId(),
        event
    );
}
```

## 与 MR 的集成回调

```java
@Component
public class MrCallbackHandler {
    
    @KafkaListener(topics = "audit.completed", groupId = "mr-callback")
    public void onAuditCompleted(AuditCompletedEvent event) {
        if (event.getCallback().getType() != "MR_COMMENT") return;
        
        String mrId = event.getCallback().getMrId();
        
        // 构建 MR Comment
        String comment = buildMrComment(event);
        
        // 回写 GitLab MR
        gitLabClient.addMrComment(mrId, comment);
        
        // 可选: 根据审计结果决定是否阻断合并
        if (event.getResult().getCriticalCount() > 0) {
            gitLabClient.blockMrMerge(mrId, "存在 CRITICAL 级审计问题");
        }
    }
    
    private String buildMrComment(AuditCompletedEvent event) {
        var r = event.getResult();
        return String.format("""
            ## 🤖 DEGP 审计报告
            
            | 指标 | 结果 |
            |------|------|
            | 综合评分 | %d/100 (%s) |
            | 需求覆盖率 | %.0f%% |
            | 逻辑核验通过率 | %.0f%% |
            | 安全合规 | %s |
            
            ### 关键发现
            - 🔴 CRITICAL: %d 项
            - 🟠 HIGH: %d 项
            
            [查看完整报告](%s)
            """,
            r.getCompositeScore(), r.getGrade(),
            r.getCoverage(), r.getLogicPassRate(),
            r.isSecurityPassed() ? "✅ 通过" : "⚠️ 未通过",
            r.getCriticalCount(), r.getHighCount(),
            r.getReportUrl()
        );
    }
}
```

## 监控指标

| 指标 | 含义 | 告警阈值 |
|------|------|:--:|
| `audit_trigger_lag` | 触发队列堆积 | > 50 |
| `audit_duration_p95` | 审计耗时 P95 | > 15min |
| `audit_failure_rate` | 审计失败率 | > 5% |
| `dead_letter_queue_size` | 死信队列大小 | > 10 |
| `worker_idle_ratio` | Worker 空闲率 | < 20% |

---

## 大仓库降级策略

### 问题

单体仓库（5000+ 文件）或 MR 涉及大量文件（500+ changed files）时，全量 AST 解析和 LLM 审计可能超时或 OOM。

### 分级处理策略

```
┌──────────────────────────────────────────────────────────────────┐
│                    仓库规模分级                                     │
├──────────────────┬──────────────┬─────────────────────────────────┤
│  规模            │  条件         │  审计策略                         │
├──────────────────┼──────────────┼─────────────────────────────────┤
│  小型            │  changed ≤ 50 │  全量审计                         │
│                  │  总文件 ≤ 500 │  · 全量 AST 解析                  │
│                  │              │  · 所有文件参与 LLM 审计            │
├──────────────────┼──────────────┼─────────────────────────────────┤
│  中型 (标准)      │  changed ≤ 200│  标准审计                         │
│                  │  总文件 ≤ 2000│  · 全量 AST 解析                  │
│                  │              │  · changed 文件 + 关联文件 LLM 审计 │
├──────────────────┼──────────────┼─────────────────────────────────┤
│  大型            │  changed ≤ 500│  智能降级                         │
│                  │  总文件 ≤ 5000│  · 仅解析 changed 文件 AST         │
│                  │              │  · 仅审计 HIGH 优先级规则           │
│                  │              │  · LLM 审计仅覆盖核心变更文件       │
├──────────────────┼──────────────┼─────────────────────────────────┤
│  超大型           │  changed > 500│  采样审计                         │
│                  │  总文件 > 5000│  · 按文件类型分层采样              │
│                  │              │  · 仅 CRITICAL 规则               │
│                  │              │  · 跳过 AST 全量解析               │
│                  │              │  · 仅 regex 模式 + 依赖检查        │
└──────────────────┴──────────────┴─────────────────────────────────┘
```

### 超时与部分结果

```java
/**
 * 审计执行器：支持超时后返回部分结果。
 */
@Component
public class AuditExecutor {

    private static final Duration MAX_AUDIT_DURATION = Duration.ofMinutes(20);
    private static final Duration PER_FILE_TIMEOUT = Duration.ofSeconds(30);

    public AuditResult execute(AuditJob job) {
        List<AuditPhase> phases = resolvePhases(job);  // 根据仓库规模确定执行阶段
        AuditResultBuilder result = AuditResultBuilder.create(job);

        for (AuditPhase phase : phases) {
            try {
                CompletableFuture<PhaseResult> future = CompletableFuture
                    .supplyAsync(() -> executePhase(phase, job))
                    .orTimeout(MAX_AUDIT_DURATION.toMillis(), TimeUnit.MILLISECONDS);

                PhaseResult pr = future.get();
                result.addPhaseResult(pr);

            } catch (TimeoutException e) {
                // 超时不代表全失败——返回已完成的部分结果
                log.warn("审计超时: project={}, phase={}, duration={}",
                    job.getProjectId(), phase.name(), MAX_AUDIT_DURATION);

                result.markTimeout();
                result.addPhaseResult(PhaseResult.partial(
                    phase, "超时未完成，已返回部分结果"
                ));
                break;  // 超时后跳过剩余阶段
            }
        }

        AuditResult finalResult = result.build();
        if (finalResult.isTimeout()) {
            finalResult.setRecommendation(
                "本次审计因仓库规模较大超时。建议缩小 MR 范围，或联系管理员调整审计策略。"
            );
        }
        return finalResult;
    }

    /**
     * 单文件审计超时保护。
     * 某个文件卡住不影响整体进度。
     */
    private FileAuditResult auditFileWithTimeout(String filePath, AuditContext ctx) {
        try {
            return CompletableFuture
                .supplyAsync(() -> auditSingleFile(filePath, ctx))
                .orTimeout(PER_FILE_TIMEOUT.toMillis(), TimeUnit.MILLISECONDS)
                .get();
        } catch (TimeoutException e) {
            return FileAuditResult.skipped(filePath, "单文件审计超时");
        }
    }
}
```

### OOM 防护

```java
/**
 * AST 解析器内存保护。
 */
public class SafeAstParser {

    // 单文件最大行数限制
    private static final int MAX_FILE_LINES = 10_000;
    // AST 解析堆内存上限 (估算)
    private static final long MAX_PARSE_MEMORY_BYTES = 256 * 1024 * 1024; // 256MB

    public AstNode parse(String filePath, String content) {
        // 超大文件跳过 AST，仅用 regex 模式匹配
        if (content.lines().count() > MAX_FILE_LINES) {
            log.info("文件过大，跳过 AST 解析: {}, lines={}", filePath, content.lines().count());
            return AstNode.surfaceOnly(filePath); // 仅表层信息
        }

        // AST 解析使用独立的线程，便于监控内存
        try {
            return CompletableFuture
                .supplyAsync(() -> doParse(filePath, content))
                .get(10, TimeUnit.SECONDS);
        } catch (Exception e) {
            log.warn("AST 解析失败: {}, reason={}", filePath, e.getMessage());
            return AstNode.surfaceOnly(filePath);
        }
    }

    /**
     * Worker 每隔 100 个文件检查堆内存使用率。
     * > 85% 时主动触发 GC + 降级（剩余文件仅 regex）。
     */
    private void checkMemoryPressure(int processedFiles) {
        if (processedFiles % 100 == 0) {
            long usedMemory = Runtime.getRuntime().totalMemory() - Runtime.getRuntime().freeMemory();
            long maxMemory = Runtime.getRuntime().maxMemory();
            double usageRatio = (double) usedMemory / maxMemory;

            if (usageRatio > 0.85) {
                log.warn("堆内存使用率 {}%，触发降级", String.format("%.1f", usageRatio * 100));
                System.gc(); // 建议 GC
                throw new MemoryPressureException("内存不足，切换至降级模式");
            }
        }
    }
}
```

### 大仓重试策略

```
大仓库审计失败重试 (与标准重试不同的策略):
  1. 首次失败（超时/OOM） → 自动降级到下一规模级别重试
     例: 大型 → 降级为超大型策略
  2. 降级仍失败 → 进入死信，标记原因: "LARGE_REPO_TIMEOUT"
  3. 死信中的大仓 MR → 管理台提示管理员:
     "该仓库 (5000+ 文件) 超过平台审计能力。建议:
      a. 拆分仓库
      b. 缩小 MR 范围
      c. 手动审计 + 上传结果"
  4. 不再自动重试 (避免浪费 LLM Token)
```

