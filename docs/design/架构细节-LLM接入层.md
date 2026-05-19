# 架构细节：LLM 接入层

## 设计目标

将"调用 LLM"这一行为抽象为一组统一接口，屏蔽模型差异、私有/云端差异，支持路由、降级、计量。

## 模型职责划分

```
┌──────────────────────────────────────────────────────────────────┐
│                    模型职责矩阵                                   │
├────────────────────┬──────────────┬──────────────┬───────────────┤
│      场景          │   首选模型    │   备选模型    │   关键要求     │
├────────────────────┼──────────────┼──────────────┼───────────────┤
│ 代码生成 (In-Dev)  │ DeepSeek-v4  │ Qwen3-Coder  │ 低成本/高吞吐  │
│ 需求解析 (PE-01)   │ DeepSeek-v4  │ Qwen3        │ 结构化JSON输出 │
│ 复用评估 (PE-03)   │ DeepSeek-v4  │ Qwen3        │ 推理+建议      │
│ 任务拆解 (PE-04)   │ DeepSeek-v4  │ Qwen3        │ 结构化JSON    │
│ 代码审计 (PA-01/02)│ Claude 4.x  │ DeepSeek-v4  │ 深层推理      │
│ 文档生成 (PA-04~07)│ DeepSeek-v4  │ Qwen3        │ 长文本输出    │
│ 文本 Embedding     │ bge-large-zh│ m3e-large    │ 语义精度      │
│ 代码 Embedding     │ CodeBERT    │ bge-large-zh │ 代码语义      │
│ 语义相似度(PA)     │ bge-large-zh│ m3e-large    │ 向量检索      │
└────────────────────┴──────────────┴──────────────┴───────────────┘
```

## 统一抽象层

```
┌──────────────────────────────────────────────────────────────────┐
│                    LLM Gateway (服务内部)                         │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  业务服务 (Pre-Eval / In-Dev / Post-Audit)                       │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────────────────────────────────┐                   │
│  │           LLM Client (统一接口)            │                   │
│  │                                          │                   │
│  │  chat(prompt, config) → Response         │                   │
│  │  chatStream(prompt, config) → Stream     │                   │
│  │  embed(texts, model) → float[][]         │                   │
│  └──────────────────┬───────────────────────┘                   │
│                     │                                            │
│                     ▼                                            │
│  ┌──────────────────────────────────────────┐                   │
│  │           Model Router                    │                   │
│  │                                          │                   │
│  │  1. 查路由表 (scene → model)              │                   │
│  │  2. 检查配额/限流                         │                   │
│  │  3. 选择 Provider (私有/云端)             │                   │
│  │  4. 失败时自动 fallback                   │                   │
│  └──────┬───────────────┬───────────────────┘                   │
│         │               │                                        │
│         ▼               ▼                                        │
│  ┌─────────────┐  ┌─────────────┐                               │
│  │ 私有Provider│  │ 云端Provider │                               │
│  │ (VPC内部)   │  │ (外网/专线)  │                               │
│  │             │  │             │                               │
│  │ DeepSeek-v4 │  │ Claude API  │                               │
│  │ Qwen3       │  │ DeepSeek API│                               │
│  │ bge-large   │  │             │                               │
│  └─────────────┘  └─────────────┘                               │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## 核心接口定义

```java
// LLM 统一客户端接口
public interface LlmClient {
    /**
     * 同步对话 (非流式)
     */
    LlmResponse chat(LlmRequest request);
    
    /**
     * 流式对话
     */
    Flux<String> chatStream(LlmRequest request);
    
    /**
     * 文本向量化
     */
    float[][] embed(List<String> texts, EmbeddingModel model);
}

// 请求模型
@Data @Builder
public class LlmRequest {
    private String scene;               // CODE_GEN / REQ_PARSE / CODE_AUDIT / DOC_GEN
    private List<Message> messages;      // 对话历史 (system + user + assistant)
    private LlmConfig config;            // 模型参数
    private String traceId;              // 全链路追踪 ID
    private Long projectId;              // 用于计量
    private Long userId;                 // 用于计量
}

@Data @Builder
public class LlmConfig {
    private String preferredModel;       // 首选模型
    private Float temperature;           // 0.0 - 1.0
    private Integer maxTokens;           // 最大输出 token
    private List<String> stopSequences;  // 停止序列
    private String responseFormat;       // json_object | text
    private Duration timeout;            // 超时 (默认 30s)
    private Integer maxRetries;          // 最大重试 (默认 2)
}

// 响应模型
@Data
public class LlmResponse {
    private String content;              // 生成的文本
    private String model;                // 实际使用的模型
    private String provider;             // 实际使用的 Provider
    private LlmUsage usage;              // Token 用量
    private long latencyMs;              // 响应延迟
    private boolean fromFallback;        // 是否来自降级
}

@Data
public class LlmUsage {
    private int promptTokens;
    private int completionTokens;
    private int totalTokens;
    private BigDecimal cost;             // 费用(人民币)
}
```

## Model Router 实现

```java
@Component
public class ModelRouter {
    
    // 场景→模型路由表 (可配置，通过 Policy Hub 热更新)
    private final Map<String, List<RouteTarget>> routeTable = new ConcurrentHashMap<>();
    
    public ModelRouter() {
        // 默认路由表
        routeTable.put("CODE_GEN", List.of(
            new RouteTarget("deepseek-v4", "private", 100),    // 权重 100 → 全走私有
            new RouteTarget("qwen3-coder", "private", 0)       // 权重 0 → 备用
        ));
        routeTable.put("CODE_AUDIT", List.of(
            new RouteTarget("claude-sonnet-4-6", "cloud", 70),
            new RouteTarget("deepseek-v4", "private", 30)
        ));
        routeTable.put("CODE_EMBED", List.of(
            new RouteTarget("bge-large-zh-v1.5", "private", 100)
        ));
    }
    
    public RouteTarget route(String scene, LlmConfig config) {
        List<RouteTarget> targets = routeTable.get(scene);
        if (targets == null || targets.isEmpty()) {
            throw new NoRouteException("No route for scene: " + scene);
        }
        
        // 如果业务侧指定了模型，直接使用
        if (config.getPreferredModel() != null) {
            return targets.stream()
                .filter(t -> t.matches(config.getPreferredModel()))
                .findFirst()
                .orElseThrow(() -> new ModelNotFoundException(config.getPreferredModel()));
        }
        
        // 权重路由 + 健康检查
        return weightedSelect(targets);
    }
    
    private RouteTarget weightedSelect(List<RouteTarget> targets) {
        // 过滤掉不健康的 Provider
        List<RouteTarget> healthy = targets.stream()
            .filter(t -> healthChecker.isHealthy(t.getProvider()))
            .toList();
        
        // 加权随机选择
        int totalWeight = healthy.stream().mapToInt(RouteTarget::getWeight).sum();
        int random = ThreadLocalRandom.current().nextInt(totalWeight);
        
        int cumulative = 0;
        for (RouteTarget t : healthy) {
            cumulative += t.getWeight();
            if (random < cumulative) return t;
        }
        
        return healthy.get(0); // fallback
    }
}
```

## Provider 实现

```java
// 私有化 Deployment Provider
@Component
public class PrivateProvider implements LlmProvider {
    
    @Override
    public boolean supports(String modelName) {
        return List.of("deepseek-v4", "qwen3", "qwen3-coder", 
                       "bge-large-zh-v1.5", "m3e-large").contains(modelName);
    }
    
    @Override
    public LlmResponse chat(LlmRequest request) {
        // 调用 K8s 内部 Service
        // http://llm-deepseek-v4.ns-degp.svc.cluster.local:8080/v1/chat/completions
        String endpoint = resolveEndpoint(request.getConfig().getModel());
        return httpClient.post(endpoint, buildOpenAiCompatibleBody(request));
    }
}

// 云端 API Provider
@Component
public class CloudProvider implements LlmProvider {
    
    @Override
    public boolean supports(String modelName) {
        return List.of("claude-sonnet-4-6", "claude-opus-4-7").contains(modelName);
    }
    
    @Override
    public LlmResponse chat(LlmRequest request) {
        // 通过专线或 HTTPS 调用 Anthropic API
        // 密钥从 Vault/配置中心获取，不出现在代码中
        String apiKey = secretManager.get("anthropic-api-key");
        return anthropicClient.messages.create(buildAnthropicBody(request));
    }
}
```

## 降级策略

```
调用 LLM
    │
    ▼
┌───────────┐    失败     ┌───────────┐    失败     ┌───────────┐
│ 首选模型   │──────────▶│ 同 Provider │──────────▶│ 备选模型   │
│           │            │  重试(1次)  │            │           │
└───────────┘            └───────────┘            └───────────┘
                                                       │
                                                失败    │
                                                       ▼
                                                ┌───────────┐
                                                │ 返回错误   │
                                                │ (含降级信息)│
                                                └───────────┘

特殊处理:
  · 代码生成失败 → 错误信息 + 建议重试 (用户可立即重试)
  · 审计分析失败 → 标记审计任务失败，加入重试队列 (PA 异步可容错)
  · Embedding 失败 → 使用缓存中的历史向量 (如果存在)
```

## 全 Provider 宕机降级

当所有 LLM Provider（私有 + 云端）同时不可用时，系统进入**安全降级模式**：

```
┌──────────────────────────────────────────────────────────────────┐
│                    安全降级模式                                    │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  进入条件:                                                       │
│  · 所有 Provider 健康检查连续 3 次失败 (90s)                      │
│  · 由 HealthChecker 自动触发                                     │
│                                                                  │
│  各服务降级行为:                                                   │
│                                                                  │
│  IDE 插件 (开发者端):                                             │
│  ┌──────────────────────────────────────────────┐                │
│  │  · 状态栏显示: "DEGP: AI 服务不可用"           │                │
│  │  · Prompt 拦截继续: 规则注入正常 (纯文本拼接)   │                │
│  │  · 规则检查正常: AST/regex 本地执行            │                │
│  │  · AI 代码生成: 停止，返回友好提示              │                │
│  │  · RAG 检索: 停止，提示用户                    │                │
│  │  · 开发者仍可使用外部 AI 工具手动编码           │                │
│  └──────────────────────────────────────────────┘                │
│                                                                  │
│  Pre-Eval (评估服务):                                             │
│  ┌──────────────────────────────────────────────┐                │
│  │  · 新建评估请求: 返回 "评估服务暂时不可用"      │                │
│  │  · 已有评估结果: 正常查询                     │                │
│  │  · 向量检索: 使用 pgvector 精确查询降级        │                │
│  │    (无 LLM 语义扩展，仅关键词+标签过滤)         │                │
│  └──────────────────────────────────────────────┘                │
│                                                                  │
│  Post-Audit (审计服务):                                           │
│  ┌──────────────────────────────────────────────┐                │
│  │  · 新 MR 审计触发: 进入队列等待 (不拒绝)       │                │
│  │  · 队列中的任务: 保持 PENDING                  │                │
│  │  · LLM 恢复后自动消费积压任务                  │                │
│  │  · 积压数量超 100 → 告警通知管理员             │                │
│  └──────────────────────────────────────────────┘                │
│                                                                  │
│  恢复流程:                                                        │
│  · HealthChecker 检测任一 Provider 恢复 → 通知各服务              │
│  · Kafka 事件 → llm.provider.recovered                           │
│  · 各服务订阅 → 自动恢复                                   │
│  · Post-Audit: 优先处理 PENDING 队列 (FIFO)                      │
│  · 恢复过程对开发者透明，IDE 状态栏自动更新                        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 配额耗尽降级

```java
/**
 * 配额耗尽时提供降级建议而非直接拒绝。
 */
@Component
public class GracefulQuotaDegradation {

    public LlmResponse handleQuotaExhausted(LlmRequest request, QuotaCheckResult quotaResult) {
        String suggestion = switch (request.getScene()) {
            case "CODE_GEN" ->
                "今日项目 LLM 配额已用完，你仍可以：" +
                "1) 使用 IDE 本地规则检查继续编码（规则引擎不消耗配额）" +
                "2) 联系 PM 申请临时配额" +
                "3) 明日 00:00 配额自动重置";

            case "CODE_AUDIT" ->
                "审计配额已用完，当前 MR 将在配额恢复后自动继续。" +
                "预计恢复时间: " + quotaResult.getResetTime();

            default -> "配额已用完，预计 " + quotaResult.getResetTime() + " 后恢复";
        };

        return LlmResponse.degraded(suggestion, quotaResult);
    }
}
```

---

## Token 计量与费用

```java
// 每次 LLM 调用后记录
@EventListener
public void onLlmCalled(LlmResponse response, LlmRequest request) {
    TokenUsageRecord record = TokenUsageRecord.builder()
        .traceId(request.getTraceId())
        .projectId(request.getProjectId())
        .userId(request.getUserId())
        .scene(request.getScene())
        .model(response.getModel())
        .provider(response.getProvider())
        .promptTokens(response.getUsage().getPromptTokens())
        .completionTokens(response.getUsage().getCompletionTokens())
        .cost(calculateCost(response))
        .latencyMs(response.getLatencyMs())
        .fromFallback(response.isFromFallback())
        .timestamp(Instant.now())
        .build();
    
    // 写入时序DB供 Dashboard 展示
    tokenUsageRepository.save(record);
    
    // 实时检查项目配额
    quotaChecker.checkAndDeduct(request.getProjectId(), response.getUsage());
}

private BigDecimal calculateCost(LlmResponse response) {
    // 私有模型: 按 GPU 时折算
    // 云端模型: 按 API 定价
    return pricingTable.get(response.getModel())
        .calculate(response.getUsage());
}
```

### 费用模型

```
私有化部署 (一次性投入):
  DeepSeek-v4: 2×A100 80G, 约 ¥8000/月 (按 3 年折旧)
  Qwen3: 1×A100 80G, 约 ¥4000/月
  bge-large: 1×T4 16G, 约 ¥1000/月
  → 固定成本: ~¥13,000/月，无边际成本

云端 API (按量):
  Claude: 输入 $3/M → 输出 $15/M tokens
  → 仅审计场景使用，月均 < ¥2000 (200 次 MR × 10K tokens)
```

## Embedding 专用设计

```java
// Embedding 有独立优化逻辑
@Component
public class EmbeddingService {
    
    // 本地缓存 —— Embedding 向量不经常变
    private final Cache<String, float[]> embeddingCache = Caffeine.newBuilder()
        .maximumSize(100_000)     // 10万条
        .expireAfterWrite(7, TimeUnit.DAYS)
        .build();
    
    public float[] embed(String text) {
        String cacheKey = md5(text);
        float[] cached = embeddingCache.getIfPresent(cacheKey);
        if (cached != null) return cached;
        
        float[] vector = llmClient.embed(List.of(text), EmbeddingModel.BGE_LARGE).get(0);
        embeddingCache.put(cacheKey, vector);
        return vector;
    }
    
    // 批量嵌入 (知识文档入库时使用)
    public List<float[]> embedBatch(List<String> texts) {
        // 先去重（文本哈希）
        // 再批量调 Embedding API (GPU 批处理效率高)
        // 回写缓存
        return batchProcess(texts);
    }
}
```

## 配置管理（热更新）

```yaml
# llm-routing.yaml (通过 Policy Hub 下发到各服务)
routes:
  - scene: CODE_GEN
    primary:
      model: deepseek-v4
      provider: private
      weight: 100
      config:
        temperature: 0.3
        max_tokens: 4096
        timeout: 30s
    fallback:
      - model: qwen3-coder
        provider: private
        weight: 0
        config:
          temperature: 0.3
          max_tokens: 4096

  - scene: CODE_AUDIT
    primary:
      model: claude-sonnet-4-6
      provider: cloud
      weight: 70
      config:
        temperature: 0.1         # 审计需要确定性
        max_tokens: 8192
        timeout: 60s
    fallback:
      - model: deepseek-v4
        provider: private
        weight: 30

  - scene: REQ_PARSE
    primary:
      model: deepseek-v4
      provider: private
      config:
        temperature: 0.2
        response_format: json_object  # 要求 JSON 输出
        max_tokens: 2048

quotas:
  per_project_per_day: 500000     # 每项目每日最多 50万 token
  per_user_per_hour: 50000        # 每人每小时最多 5万 token
  alert_threshold: 0.8            # 用量达 80% 通知管理员
```

## 与三阶段服务的集成点

```
Pre-Eval:
  PE-01 → chat(REQ_PARSE) → 结构化需求
  PE-03 → chat(REUSE_EVAL) → 复用建议
  PE-04 → chat(TASK_DECOMPOSE) → 任务拆解
  PE-02/05 → embed × N → 向量检索

In-Dev:
  ID-02/03/04 → chatStream(CODE_GEN) → 流式返回给 IDE
  ID-03 → embed(RAG_QUERY) → 知识检索

Post-Audit:
  PA-01 → chat(AUDIT_REGRESSION) → 需求覆盖率
  PA-02 → chat(LOGIC_VERIFY) → 逻辑缺陷
  PA-04 → chat(DOC_GEN) → 设计文档
  PA-08 → embed(CODE_SNIPPET) → 相似度评分
```
