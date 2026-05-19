# DEGP 数字化效能治理中台 — 项目文档

## 架构概览

```
项目评估(Pre-Eval) → 项目建设(In-Dev) → 项目验收(Post-Audit)
        │                   │                    │
   需求资产对齐         规则强制注入           AI 代码评审
   效能预估模型         动态上下文管控         交付物自动生成
   可视化决策          过程透明化看板          资产回流机制
        │                   │                    │
        └───────────────────┴────────────────────┘
                            │
              三位一体管理驾驶舱 (决策/治理/效能)
```

## 技术要素

- **部署**：完全私有化 (On-Premise) / 政务云 VPC
- **接入层**：VS Code、IntelliJ IDEA 插件，私有代理网关
- **核心层**：向量数据库 + 企业私有知识中枢
- **合规层**：敏感词过滤、国产协议检测、代码版权追踪水印
- **技术栈**：Spring Boot 3 / Java 17 + Vue 3 + PostgreSQL/pgvector + Elasticsearch + Redis + Kafka + Kubernetes

---

## 文档索引

### 产品方案

| 文档 | 路径 | 说明 |
|------|------|------|
| 产品总览 | [overview/DEGP-产品总览.md](overview/DEGP-产品总览.md) | 产品定位、痛点、三阶段架构、技术部署 |
| DEGP 架构总览 | [design/DEGP-架构总览.md](design/DEGP-架构总览.md) | **入口文档**：业务架构 + 技术架构 + ADR索引 |
| 系统架构设计 | [design/系统架构设计.md](design/系统架构设计.md) | 四端架构、ADR决策记录、端与功能映射 |
| 架构细节：服务通信 | [design/架构细节-服务通信与数据流.md](design/架构细节-服务通信与数据流.md) | 通信模式(A+B混合)、Pre-Eval并行化、三层缓存策略、资产服务拆分 |
| 架构细节：事件驱动 | [design/架构细节-PostAudit事件驱动.md](design/架构细节-PostAudit事件驱动.md) | Post-Audit异步架构、Kafka主题设计、重试策略、MR回调 |
| 架构细节：认证鉴权 | [design/架构细节-认证鉴权链路.md](design/架构细节-认证鉴权链路.md) | 四端认证方案、JWT/Session/OAuth/API Key、RBAC模型 |
| 架构细节：LLM接入层 | [design/架构细节-LLM接入层.md](design/架构细节-LLM接入层.md) | Model Router、Provider抽象、降级策略、费用计量 |
| 架构细节：规则引擎DSL | [design/架构细节-规则引擎DSL语法.md](design/架构细节-规则引擎DSL语法.md) | 三层DSL体系、约束表达式、模式匹配、编译执行 |
| 架构细节：IDE项目感知 | [design/架构细节-IDE插件项目感知.md](design/架构细节-IDE插件项目感知.md) | 五层感知模型、引用图构建、LSP/PSI集成 |
| 架构细节：知识文档入库 | [design/架构细节-知识文档入库流程.md](design/架构细节-知识文档入库流程.md) | 解析流水线、语义分块、版本管理、Git同步 |
| 架构细节：多团队隔离 | [design/架构细节-多团队多项目隔离.md](design/架构细节-多团队多项目隔离.md) | 四层隔离、RLS、规则范围、配额管理、跨项目共享 |
| 架构细节：灾难恢复 | [design/架构细节-灾难恢复与备份策略.md](design/架构细节-灾难恢复与备份策略.md) | RPO/RTO定义、多组件备份、PITR恢复、异地灾备 |
| 架构细节：密钥管理 | [design/架构细节-密钥管理与安全策略.md](design/架构细节-密钥管理与安全策略.md) | Vault集成、密钥轮换、CI Key安全、审计追溯 |
| 架构细节：部署发布 | [design/架构细节-部署发布与回滚策略.md](design/架构细节-部署发布与回滚策略.md) | 蓝绿/金丝雀部署、Expand-Contract迁移、回滚Runbook |
| AI-Pre-Eval 落地方案 | [pre-eval/智能需求工程落地方案.md](pre-eval/智能需求工程落地方案.md) | 项目评估阶段：需求资产对齐、效能预估、可视化决策 |
| AI-In-Dev 落地方案 | [in-dev/过程治理引擎可落地方案.md](in-dev/过程治理引擎可落地方案.md) | 项目建设阶段：规则注入、RAG管控、透明化看板 |
| AI-Post-Audit 落地方案 | [post-audit/自动化审计中枢落地方案.md](post-audit/自动化审计中枢落地方案.md) | 项目验收阶段：AI评审、交付物生成、资产回流 |
| 功能清单 | [功能清单.md](功能清单.md) | 三阶段 + 基础设施共 46 项功能清单 |

### 详细设计（按阶段）

#### AI-Pre-Eval — 项目评估阶段（12 项）

| 编号 | 功能 | 设计文档 |
|------|------|---------|
| PE-01 | 语义特征提取 | [设计文档](design/pre-eval/PE-01-语义特征提取.md) |
| PE-02 | 知识图谱向量检索 | [设计文档](design/pre-eval/PE-02-知识图谱向量检索.md) |
| PE-03 | 复用可行性评估 | [设计文档](design/pre-eval/PE-03-复用可行性评估.md) |
| PE-04 | 任务复杂度多维建模 | [设计文档](design/pre-eval/PE-04-任务复杂度多维建模.md) |
| PE-05 | 历史数据回归 | [设计文档](design/pre-eval/PE-05-历史数据回归.md) |
| PE-06 | AI增效系数调整 | [设计文档](design/pre-eval/PE-06-AI增效系数调整.md) |
| PE-07 | AI辅助工时预估表 | [设计文档](design/pre-eval/PE-07-AI辅助工时预估表.md) |
| PE-08 | 人力投入热力图 | [设计文档](design/pre-eval/PE-08-人力投入热力图.md) |
| PE-09 | 资源冲突预警 | [设计文档](design/pre-eval/PE-09-资源冲突预警.md) |
| PE-10 | 安全红线自动比对 | [设计文档](design/pre-eval/PE-10-安全红线自动比对.md) |
| PE-11 | 复用率绩效指标 | [设计文档](design/pre-eval/PE-11-复用率绩效指标.md) |
| PE-12 | 决策证据链追踪 | [设计文档](design/pre-eval/PE-12-决策证据链追踪.md) |

#### AI-In-Dev — 项目建设阶段（8 项）

| 编号 | 功能 | 设计文档 |
|------|------|---------|
| ID-01 | 企业规则中台 | [设计文档](design/in-dev/ID-01-企业规则中台.md) |
| ID-02 | 静默指令增强 | [设计文档](design/in-dev/ID-02-静默指令增强.md) |
| ID-03 | 领域知识挂载 | [设计文档](design/in-dev/ID-03-领域知识挂载.md) |
| ID-04 | 智能上下文瘦身 | [设计文档](design/in-dev/ID-04-智能上下文瘦身.md) |
| ID-05 | AI效能实时监测 | [设计文档](design/in-dev/ID-05-AI效能实时监测.md) |
| ID-06 | 协作冲突预警 | [设计文档](design/in-dev/ID-06-协作冲突预警.md) |
| ID-07 | 规则分阶段管控 | [设计文档](design/in-dev/ID-07-规则分阶段管控.md) |
| ID-08 | 全量Prompt审计日志 | [设计文档](design/in-dev/ID-08-全量Prompt审计日志.md) |

#### AI-Post-Audit — 项目验收阶段（13 项）

| 编号 | 功能 | 设计文档 |
|------|------|---------|
| PA-01 | 需求驱动回归审计 | [设计文档](design/post-audit/PA-01-需求驱动回归审计.md) |
| PA-02 | 逻辑正确性核验 | [设计文档](design/post-audit/PA-02-逻辑正确性核验.md) |
| PA-03 | 缺失逻辑自动标记 | [设计文档](design/post-audit/PA-03-缺失逻辑自动标记.md) |
| PA-04~07 | 交付物自动生成 | [设计文档](design/post-audit/PA-04-反向工程文档化.md) |
| PA-08~10 | 资产回流机制 | [设计文档](design/post-audit/PA-08-黄金代码识别器.md) |
| PA-11 | 审计证据溯源 | [设计文档](design/post-audit/PA-11-审计证据溯源.md) |
| PA-12 | 项目全量审计报告 | [设计文档](design/post-audit/PA-12-全量审计报告.md) |
| PA-13 | 项目结项看板 | [设计文档](design/post-audit/PA-13-项目结项看板.md) |

#### 管理驾驶舱（4 项）

| 编号 | 功能 | 设计文档 |
|------|------|---------|
| MC-01~04 | 三位一体管理驾驶舱 | [设计文档](design/dashboard/MC-01-04-管理驾驶舱.md) |

#### 技术基础设施（9 项）

| 编号 | 功能 | 设计文档 |
|------|------|---------|
| IN-01~09 | 技术基础设施 | [设计文档](design/infrastructure/IN-01-09-技术基础设施.md) |

---

## 目录结构

```
docs/
├── README.md                                  # 索引导航
├── 功能清单.md                                 # 46 项功能清单
├── overview/
│   └── DEGP-产品总览.md
├── pre-eval/
│   └── 智能需求工程落地方案.md
├── in-dev/
│   └── 过程治理引擎可落地方案.md
├── post-audit/
│   └── 自动化审计中枢落地方案.md
└── design/
    ├── pre-eval/       (12 个设计文档)
    ├── in-dev/         (8 个设计文档)
    ├── post-audit/     (8 个设计文档，PA-04~07 合并、PA-08~10 合并)
    ├── dashboard/      (1 个设计文档)
    ├── infrastructure/ (1 个设计文档)
    │
    ├── DEGP-架构总览.md                 # 业务+技术架构总览入口
    ├── 系统架构设计.md                   # 四端架构 + ADR 001~005
    ├── 架构细节-服务通信与数据流.md
    ├── 架构细节-PostAudit事件驱动.md
    ├── 架构细节-认证鉴权链路.md           # 四端认证 + RBAC
    ├── 架构细节-LLM接入层.md             # Model Router + 降级
    ├── 架构细节-规则引擎DSL语法.md        # DSL 三层语法
    ├── 架构细节-IDE插件项目感知.md        # IDE 五层感知
    ├── 架构细节-知识文档入库流程.md        # 文档入库流水线
    ├── 架构细节-多团队多项目隔离.md        # 多租户隔离策略
    ├── 架构细节-灾难恢复与备份策略.md        # 灾备与恢复
    ├── 架构细节-密钥管理与安全策略.md        # 密钥管理
    └── 架构细节-部署发布与回滚策略.md        # 部署与回滚
```

### 统计

| 阶段 | 方案文档 | 设计文档 | 功能数 |
|------|:--:|:--:|:--:|
| AI-Pre-Eval | 1 | 12 | 12 |
| AI-In-Dev | 1 | 8 | 8 |
| AI-Post-Audit | 1 | 8 | 13 |
| 管理驾驶舱 | - | 1 | 4 |
| 技术基础设施 | - | 1 | 9 |
| 架构总览 + 架构细节 | - | 13 | - |
| **合计** | **4** | **43** | **46** |
