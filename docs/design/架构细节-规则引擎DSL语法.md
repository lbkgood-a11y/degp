# 架构细节：规则引擎 DSL 完整语法

## 设计目标

将 [ID-01 企业规则中台](in-dev/ID-01-企业规则中台.md) 中的自由文本 `constraint` 字段升级为**结构化 DSL**，使规则可被机器解析、校验和自动执行，同时保持人类可读。

## 三层语法体系

```
┌──────────────────────────────────────────────────────────────────┐
│                    规则 DSL 三层体系                                │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Layer 1: 规则定义语法 (Rule Definition Language)                 │
│   · 规则的元数据、分类、优先级、适用范围                              │
│   · 对应 YAML 格式，管理员通过 Web 表单/编辑器编写                   │
│                                                                  │
│   Layer 2: 约束表达式 (Constraint Expression Language, CEL)       │
│   · 具体约束条件的结构化表达                                        │
│   · 可被规则引擎编译、优化、执行                                     │
│                                                                  │
│   Layer 3: 模式匹配语法 (Pattern Matching Language)               │
│   · 代码结构模式匹配（AST 模式 / 正则）                              │
│   · 文件路径模式、依赖图模式                                        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Layer 1: 规则定义语法 (RDL)

### EBNF 语法

```ebnf
(* 顶层 *)
RuleSet          := { Rule }
Rule             := "rule" RuleIdentifier RuleBody
RuleIdentifier   := STRING_LITERAL          (* e.g., "RULE-DB-001" *)

(* 规则体 *)
RuleBody         := "{" RuleMeta RuleCondition RuleAction "}"
RuleMeta         := MetaBlock
MetaBlock        := "meta" "{" { MetaField } "}"
MetaField        := NameField | CategoryField | PriorityField | TagField
                  | ScopeField | DescriptionField | VersionField
NameField        := "name" ":" STRING_LITERAL
CategoryField    := "category" ":" CategoryValue
CategoryValue    := "SECURITY" | "CODE_STYLE" | "ARCHITECTURE"
                  | "DATABASE" | "DEPENDENCY" | "CONFIG"
                  | "DEPLOYMENT" | "DOMESTIC_ADAPT" | "PERFORMANCE"
                  | "TESTING" | "DOCUMENTATION"
PriorityField    := "priority" ":" PriorityValue
PriorityValue    := "BLOCKER" | "WARNING" | "SUGGESTION"
TagField         := "tags" ":" "[" { STRING_LITERAL "," } "]"
ScopeField       := "scope" ":" "[" { ScopeValue "," } "]"
ScopeValue       := "CODE_GENERATION" | "SQL_GENERATION" | "ORM_CONFIG"
                  | "CONFIG_GENERATION" | "TEST_GENERATION"
                  | "DOC_GENERATION" | "ALL"
DescriptionField := "description" ":" STRING_LITERAL
VersionField     := "since" ":" VERSION_STRING

(* 匹配条件 *)
RuleCondition    := "when" ":" ConditionExpr
ConditionExpr    := OrExpr
OrExpr           := AndExpr { "||" AndExpr }
AndExpr          := UnaryExpr { "&&" UnaryExpr }
UnaryExpr        := "!" UnaryExpr | PrimaryExpr
PrimaryExpr      := FileMatch | LangMatch | ProjectMatch
                  | ContextMatch | "(" ConditionExpr ")"
FileMatch        := "file" MatchOp GLOB_PATTERN
LangMatch        := "language" MatchOp STRING_LITERAL  (* java, sql, yaml, ... *)
ProjectMatch     := "project" MatchOp STRING_LITERAL
ContextMatch     := "context" "." IDENTIFIER MatchOp Value

MatchOp          := "==" | "!=" | "matches" | "in" | "contains"

(* 约束动作 *)
RuleAction       := ConstraintBlock
ConstraintBlock  := "constraint" "{" ConstraintBody "}"
ConstraintBody   := MustBlock | MustNotBlock | ShouldBlock
                  | CompositeConstraint

MustBlock        := "must" ":" { ConstraintItem }
MustNotBlock     := "must_not" ":" { ConstraintItem }
ShouldBlock      := "should" ":" { ConstraintItem }

CompositeConstraint := "all" ":" "[" { ConstraintRef "," } "]"
                     | "any" ":" "[" { ConstraintRef "," } "]"

ConstraintItem   := PatternConstraint | DependencyConstraint
                  | ApiConstraint | DataFlowConstraint
                  | NamingConstraint | InlineConstraint

ConstraintRef    := IDENTIFIER   (* 引用其他约束 *)
```

### 完整示例

```yaml
# 规则集中定义
rule RULE-ARCH-001 {
  meta {
    name: "分层架构约束"
    category: ARCHITECTURE
    priority: BLOCKER
    tags: ["layering", "dependencies"]
    scope: [CODE_GENERATION]
    description: "Controller 禁止直接调用 Repository"
    since: "1.0.0"
  }

  when: language == "java"

  constraint {
    must_not {
      call_pattern {
        caller: { annotation: "Controller" | "RestController" }
        callee: { annotation: "Repository" }
        description: "Controller 不能直接调用 Repository，必须通过 Service"
      }
    }
  }
}

rule RULE-DB-001 {
  meta {
    name: "国产数据库强制"
    category: DATABASE
    priority: BLOCKER
    tags: ["domestic", "compliance"]
    scope: [SQL_GENERATION, ORM_CONFIG]
    description: "数据持久化层只能使用国产数据库"
    since: "1.0.0"
  }

  when: file matches "**/application*.yml"
     || file matches "**/pom.xml"
     || language == "sql"

  constraint {
    must {
      dependency_allowlist {
        group_ids: ["com.dameng", "com.kingbase", "com.huawei.gaussdb"]
        deny_group_ids: ["mysql", "org.postgresql", "com.oracle", "com.microsoft.sqlserver"]
        description: "仅允许国产数据库驱动"
      }
      connection_string_pattern {
        pattern: "^jdbc:(dm|kingbase8|gaussdb)://.*"
        deny_pattern: "^jdbc:(mysql|postgresql|oracle|sqlserver)://.*"
      }
    }
  }
}

rule RULE-SEC-001 {
  meta {
    name: "禁止硬编码密钥"
    category: SECURITY
    priority: BLOCKER
    tags: ["secret", "compliance"]
    scope: [ALL]
    description: "密钥/密码/Token 必须从配置中心获取"
    since: "1.0.0"
  }

  when: language in ["java", "python", "javascript", "go", "yaml"]

  constraint {
    must_not {
      regex_pattern {
        patterns: [
          "(?i)(password|secret|token|apikey|api_key)\\s*=\\s*\"[^\"]+\"",
          "(?i)(password|secret|token|apikey|api_key)\\s*=\\s*'[^']+'"
        ]
        exclude: [
          "System.getenv",
          "@Value",
          "configService",
          "secretManager"
        ]
        description: "禁止将密钥以硬编码字符串赋值"
      }
    }
  }
}

rule RULE-STYLE-001 {
  meta {
    name: "命名规范"
    category: CODE_STYLE
    priority: WARNING
    tags: ["naming", "java"]
    scope: [CODE_GENERATION]
    description: "Java 类名必须遵循 PascalCase，方法名 camelCase"
    since: "1.0.0"
  }

  when: language == "java"

  constraint {
    must {
      naming_convention {
        class: { pattern: "^[A-Z][a-zA-Z0-9]*$" }
        method: { pattern: "^[a-z][a-zA-Z0-9]*$" }
        constant: { pattern: "^[A-Z][A-Z0-9_]*$" }
        package: { pattern: "^[a-z][a-z0-9.]*$" }
      }
    }
  }
}
```

---

## Layer 2: 约束表达式语言 (CEL)

### 设计原则

约束表达式是对 `constraint` 块内各检查项的形式化定义。每种约束类型有明确的评估语义。

### 约束类型一览

```
┌──────────────────────────────────────────────────────────────────┐
│                      约束类型体系                                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐                                             │
│  │ 1. 模式约束      │  基于代码结构模式匹配                         │
│  │ Pattern         │  · call_pattern     调用链模式               │
│  │ Constraint      │  · import_pattern   导入模式                 │
│  │                 │  · annotation_pattern 注解模式               │
│  │                 │  · extends_pattern  继承模式                 │
│  └─────────────────┘                                             │
│                                                                  │
│  ┌─────────────────┐                                             │
│  │ 2. 正则约束      │  基于文本/正则匹配                            │
│  │ Regex           │  · regex_pattern   正则表达式匹配             │
│  │ Constraint      │  · regex_replace   正则替换（修正建议）        │
│  │                 │  · regex_exclude   排除模式                  │
│  └─────────────────┘                                             │
│                                                                  │
│  ┌─────────────────┐                                             │
│  │ 3. 依赖约束      │  基于依赖关系检查                             │
│  │ Dependency      │  · dependency_allowlist  白名单              │
│  │ Constraint      │  · dependency_blocklist  黑名单              │
│  │                 │  · dependency_version    版本约束             │
│  │                 │  · dependency_graph      依赖图约束           │
│  └─────────────────┘                                             │
│                                                                  │
│  ┌─────────────────┐                                             │
│  │ 4. 数据流约束    │  基于数据流分析                               │
│  │ DataFlow        │  · taint_source     污点源标记               │
│  │ Constraint      │  · taint_sink       污点汇聚点               │
│  │                 │  · data_sanitizer   净化函数                 │
│  │                 │  · encryption_path  加密路径                 │
│  └─────────────────┘                                             │
│                                                                  │
│  ┌─────────────────┐                                             │
│  │ 5. 命名约束      │  基于命名规范                                 │
│  │ Naming          │  · naming_convention  命名风格               │
│  │ Constraint      │  · forbidden_name     禁用名称               │
│  │                 │  · required_affix     必需前后缀              │
│  └─────────────────┘                                             │
│                                                                  │
│  ┌─────────────────┐                                             │
│  │ 6. API 约束      │  基于 API 契约                                │
│  │ API             │  · rest_method      HTTP 方法约束            │
│  │ Constraint      │  · return_type      返回类型约束             │
│  │                 │  · param_validation 参数校验约束             │
│  │                 │  · exception_spec   异常规范约束             │
│  └─────────────────┘                                             │
│                                                                  │
│  ┌─────────────────┐                                             │
│  │ 7. 组合约束      │  约束的逻辑组合                               │
│  │ Composite       │  · all     全部满足                          │
│  │                 │  · any     任一满足                          │
│  │                 │  · not     取反                             │
│  │                 │  · if_then 条件约束                         │
│  └─────────────────┘                                             │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 约束类型详细语法

#### 1. 模式约束 (call_pattern)

```
call_pattern {
  caller: TypeMatcher          # 调用方类型
  callee: TypeMatcher          # 被调用方类型
  through: [TypeMatcher]       # 可选：必须经过的中间层
  min_distance: INTEGER        # 可选：最小调用距离（层数）
  max_distance: INTEGER        # 可选：最大调用距离
  description: STRING
}

TypeMatcher := AnnotationMatch | PackageMatch | NameMatch
             | TypeMatchComposite

AnnotationMatch := { annotation: STRING [ "|" STRING ] }
PackageMatch    := { package: GLOB_PATTERN }
NameMatch       := { name: REGEX }
TypeMatchComposite := { annotation: STRING, package: GLOB_PATTERN }
```

#### 2. 正则约束 (regex_pattern)

```
regex_pattern {
  patterns: [REGEX]            # 匹配模式列表
  exclude: [STRING]            # 排除上下文（如配置读取代码）
  file_types: [STRING]         # 可选：限定文件类型
  severity: SEVERITY           # 匹配到的严重等级
  suggestion: STRING           # 修正建议（可选）
  description: STRING
}
```

#### 3. 依赖约束 (dependency_allowlist / dependency_blocklist)

```
dependency_allowlist {
  group_ids: [STRING]          # 允许的 Maven groupId / npm scope
  artifact_ids: [STRING]       # 可选：允许的 artifact
  deny_group_ids: [STRING]     # 明确禁止的 groupId
  deny_artifact_ids: [STRING]  # 明确禁止的 artifact
  versions: {                   # 可选：版本范围约束
    STRING: ">=" | "<=" | "==" | "!=" VERSION
  }
  description: STRING
}

dependency_blocklist {
  group_ids: [STRING]
  artifact_ids: [STRING]
  reason: STRING               # CVE 编号 / 合规原因
  cve_refs: [STRING]           # 可选：CVE 引用
  description: STRING
}
```

#### 4. 数据流约束 (taint_source / taint_sink)

```
taint_source {
  methods: [METHOD_SIGNATURE]           # 污点源方法
  return_types: [STRING]                # 返回类型标记为污点
}

taint_sink {
  methods: [METHOD_SIGNATURE]           # 汇聚点方法
  require_sanitizer: BOOL               # 是否要求净化
}

data_sanitizer {
  methods: [METHOD_SIGNATURE]           # 净化方法列表
  cleanses: [STRING]                    # 清除的污点类型
}

METHOD_SIGNATURE := "fully.qualified.ClassName.methodName(paramTypes)"
```

#### 5. 命名约束 (naming_convention)

```
naming_convention {
  class:    { pattern: REGEX, example: STRING }
  method:   { pattern: REGEX, example: STRING }
  variable: { pattern: REGEX, example: STRING }
  constant: { pattern: REGEX, example: STRING }
  package:  { pattern: REGEX, example: STRING }
  enum:     { pattern: REGEX, example: STRING }
  interface: { pattern: REGEX, example: STRING }
}

forbidden_name {
  names: [STRING]              # 禁止使用的标识符
  scope: "CLASS" | "METHOD" | "VARIABLE" | "ALL"
  case_sensitive: BOOL
  reason: STRING
}
```

#### 6. 组合约束

```
all {
  constraints: [ConstraintItem]
  description: STRING
}

any {
  constraints: [ConstraintItem]
  at_least: INTEGER            # 至少满足 N 个
  description: STRING
}

if_then {
  condition: ConditionExpr
  then: ConstraintBlock
  else: ConstraintBlock        # 可选
}
```

---

## Layer 3: 模式匹配语法

### 3.1 文件路径模式

```
GLOB 语法扩展:

**                  匹配任意多级目录
*                   匹配单级目录内任意字符
?                   匹配单个字符
[abc]               匹配字符集
{a,b}              匹配 a 或 b

示例:
  "**/controller/**/*.java"   → 所有 controller 包下的 Java 文件
  "**/{test,Test}/**"         → 所有测试目录下的文件
  "**/resources/**/*.{yml,yaml,properties}" → 配置文件
  "!**/generated/**"          → 排除生成代码
```

### 3.2 AST 节点模式

用于匹配代码结构，在 IDE 端通过 LSP / PSI 解析后匹配：

```
AST 节点模式语法 (类 CSS 选择器):

  ClassDeclaration[name=/Controller$/]    → 类名以 Controller 结尾
  MethodDeclaration[visibility=public]    → 所有 public 方法
  Annotation[name=Autowired]              → 所有 @Autowired 注解
  FieldDeclaration[type=String]           → String 类型字段
  ImportDeclaration[package=java.sql.*]   → 来自 java.sql 的导入

组合选择器:
  ClassDeclaration[name=/Service$/] > MethodDeclaration[visibility=public]
    → Service 类下的所有 public 方法

  MethodDeclaration > Annotation[name=Transactional]
    → 带 @Transactional 注解的方法
```

### 3.3 语义模式

用于匹配代码语义，在服务端通过编译分析执行：

```
语义模式语法:

  "class:A implements B"      → 类 A 实现了接口 B
  "class:A extends B"          → 类 A 继承了类 B
  "method:A calls B"           → 方法 A 调用了方法 B
  "class:A depends-on B"       → 类 A 依赖（导入）了类 B
  "package:A → package:B"     → 包 A 到包 B 的依赖
  "class:A has-field type:B"   → 类 A 有类型为 B 的字段

量词:
  "all classes in package:A"   → 包 A 中所有类
  "any method in class:A"      → 类 A 中任一方法
  "no class in package:A"      → 包 A 中没有类

模式组合:
  "no class in package:controller calls class in package:repository"
    → 等价于 call_pattern 的 Controller→Repository 禁止调用
```

---

## 规则编译与执行

### 编译流水线

```
┌──────────────────────────────────────────────────────────────┐
│                    规则编译流水线                               │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  YAML/DSL 源文件                                             │
│       │                                                      │
│       ▼                                                      │
│  ┌──────────────┐                                            │
│  │ 1. Lexer     │  词法分析：Token 流                        │
│  │   (ANTLR4)   │                                            │
│  └──────┬───────┘                                            │
│         ▼                                                    │
│  ┌──────────────┐                                            │
│  │ 2. Parser    │  语法分析：CST (具体语法树)                  │
│  │   (ANTLR4)   │                                            │
│  └──────┬───────┘                                            │
│         ▼                                                    │
│  ┌──────────────┐                                            │
│  │ 3. Validator │  语义验证：引用检查、类型检查、冲突检测        │
│  └──────┬───────┘                                            │
│         ▼                                                    │
│  ┌──────────────┐                                            │
│  │ 4. Optimizer │  优化：规则合并、重复条件消除、索引选择        │
│  └──────┬───────┘                                            │
│         ▼                                                    │
│  ┌──────────────┐                                            │
│  │ 5. Compiler  │  编译为可执行规则对象 (RuleObject)           │
│  │              │  · 约束条件 → Predicate                     │
│  │              │  · 模式 → ASTRule / RegexRule / DepRule    │
│  └──────┬───────┘                                            │
│         ▼                                                    │
│  ┌──────────────┐                                            │
│  │ 6. Cache     │  缓存编译结果 (Caffeine L1)                 │
│  │              │  规则集 version → CompiledRuleSet           │
│  └──────────────┘                                            │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 执行模型

```java
// 规则引擎核心执行接口
public interface RuleEngine {

    /**
     * 评估给定上下文下哪些规则被触发
     * @param context 项目/文件/语言上下文
     * @return 触发的规则列表（按优先级排序）
     */
    List<TriggeredRule> evaluate(ProjectContext context);

    /**
     * 对代码执行约束检查
     * @param ruleSet 编译后的规则集
     * @param sourceCode 源代码（含 AST 信息）
     * @return 违规列表
     */
    List<Violation> check(CompiledRuleSet ruleSet, SourceCode sourceCode);

    /**
     * 将触发的规则编译为 Prompt 注入文本
     * @param triggeredRules 已触发规则
     * @param format 输出格式 (LLM_PROMPT | HUMAN_READABLE | JSON)
     */
    String renderPrompt(List<TriggeredRule> triggeredRules, RenderFormat format);
}
```

### 规则执行优先级

```
触发规则排序:
  1. priority: BLOCKER > WARNING > SUGGESTION
  2. same priority → specificity: 条件越具体越靠前
  3. same specificity → 按 rule_id 字典序

执行策略:
  · BLOCKER 规则: 短路求值 —— 任一触发立即返回
  · WARNING/SUGGESTION: 全量评估后汇总返回
```

---

## Prompt 模板渲染

### 规则 → LLM Prompt 映射

DSL 规则通过下述模板映射为 LLM 可理解的指令：

```java
// 每类约束有对应的 Prompt 渲染器
public interface ConstraintRenderer {
    String renderToPrompt(Constraint constraint, EnforcementLevel level);
}

// 示例：call_pattern → Prompt
public class CallPatternRenderer implements ConstraintRenderer {

    @Override
    public String renderToPrompt(Constraint constraint, EnforcementLevel level) {
        CallPattern cp = (CallPattern) constraint;

        return switch (level) {
            case L1 -> String.format(
                "建议：%s 应通过 Service 层调用 %s。%s",
                cp.getCaller(), cp.getCallee(), cp.getDescription()
            );
            case L2 -> String.format(
                "注意：%s 不应直接调用 %s。请通过 %s 中转。%s",
                cp.getCaller(), cp.getCallee(), cp.getThrough(), cp.getDescription()
            );
            case L3 -> String.format(
                "【强制】%s 绝对不允许直接调用 %s。必须经过 %s。%s",
                cp.getCaller(), cp.getCallee(), cp.getThrough(), cp.getDescription()
            );
        };
    }
}
```

### 渲染效果对比

```
L1 (建议) 渲染:
  "建议：Controller 类应通过 Service 层调用 Repository 类。
   Controller 不能直接调用 Repository，必须通过 Service"

L2 (警告) 渲染:
  "注意：Controller 类不应直接调用 Repository 类。
   请通过 Service 层中转。Controller 不能直接调用 Repository，必须通过 Service"

L3 (阻断) 渲染:
  "【强制】Controller 类绝对不允许直接调用 Repository 类。
   必须经过 Service 层。Controller 不能直接调用 Repository，必须通过 Service"
```

---

## 规则模板与参数化

### 场景：快速复制常见规则

```yaml
# 规则模板定义
template domestic_db_check(db_name: string, drivers: [string]) {
  rule "RULE-DB-DOMESTIC-{db_name}" {
    meta {
      name: "{db_name} 国产替代要求"
      category: DATABASE
      priority: BLOCKER
      scope: [SQL_GENERATION, ORM_CONFIG]
      description: "必须使用 {db_name} 替代对应的国外数据库"
    }

    when: file matches "**/application*.yml" || file matches "**/pom.xml"

    constraint {
      must {
        dependency_allowlist {
          group_ids: {drivers}
          description: "仅允许 {db_name} 驱动"
        }
      }
    }
  }
}

# 实例化
use domestic_db_check(
  db_name: "达梦 DM8",
  drivers: ["com.dameng"]
)

use domestic_db_check(
  db_name: "人大金仓 KingbaseES",
  drivers: ["com.kingbase"]
)
```

---

## 规则冲突检测

规则提交时自动检测以下冲突类型：

```
┌─────────────────────────────────────────────────────────────┐
│                   冲突检测矩阵                                 │
├──────────────────┬──────────────────┬───────────────────────┤
│  类型            │  检测逻辑         │  处理方式              │
├──────────────────┼──────────────────┼───────────────────────┤
│ 直接矛盾          │ 规则A: must X   │  提示管理员，          │
│                  │ 规则B: must_not X│  必须解决后才能发布      │
├──────────────────┼──────────────────┼───────────────────────┤
│ 范围覆盖          │ 规则A scope ⊇ B │  提示存在冗余，        │
│                  │ 且约束相同        │  建议合并               │
├──────────────────┼──────────────────┼───────────────────────┤
│ 优先级冲突        │ 规则A priority < │  提示：低优先级规则     │
│                  │ 规则B 但约束矛盾  │  会被高优先级覆盖       │
├──────────────────┼──────────────────┼───────────────────────┤
│ 语义等价          │ 规则A 约束语义   │  提示重复，建议删除     │
│                  │ 等价于规则B      │  其中一条               │
└──────────────────┴──────────────────┴───────────────────────┘
```
  
---

## 规则回滚与版本补偿

### 回滚事件流

规则回滚不同于发布——已消费的 `rule.published` 事件无法撤回，需要单独的补偿机制：

```
┌──────────────────────────────────────────────────────────────────┐
│                    回滚补偿事件流                                   │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Web 管理台执行回滚: v2.1 → v2.0                                 │
│       │                                                          │
│       ▼                                                          │
│  Policy Hub:                                                      │
│    1. 校验回滚目标版本存在且未损坏                                  │
│    2. 检查 v2.0 与当前生效规则的冲突                               │
│       (回滚不会引入冲突，因为 v2.0 之前已验证无冲突)                 │
│    3. 将 v2.0 标记为 ACTIVE，v2.1 标记为 SUPERSEDED               │
│    4. 发送 Kafka → rule.rollback (专用事件)                       │
│       {                                                           │
│         "from_version": "v2.1",                                  │
│         "to_version": "v2.0",                                    │
│         "rollback_reason": "...",                                │
│         "diff": { "removed_rules": [...], "reverted_rules": [...]}│
│       }                                                           │
│                                                                  │
│  ┌─────────────────── 消费者 ───────────────────┐                 │
│  │                                               │                 │
│  │  In-Dev Service:                              │                 │
│  │    1. 接收 rule.rollback 事件                  │                 │
│  │    2. 立即失效 Caffeine L1 缓存                │                 │
│  │       cache.invalidateAll()                   │                 │
│  │    3. 重新加载 v2.0 编译后规则 → 写入 Redis L2  │                 │
│  │    4. Redis Pub/Sub → 通知所有 In-Dev Pod 刷新 │                 │
│  │                                               │                 │
│  │  IDE Plugin (WebSocket Push):                │                 │
│  │    1. 接收推送: event_type=RULES_ROLLBACK     │                 │
│  │    2. 插件拉取 v2.0 增量 diff                  │                 │
│  │    3. 更新本地 SQLite 规则缓存                  │                 │
│  │    4. 更新 UI: "规则已回滚至 v2.0"             │                 │
│  │                                               │                 │
│  │  Post-Audit:                                  │                 │
│  │    1. 接收 rule.rollback 事件                  │                 │
│  │    2. 刷新本地规则缓存                          │                 │
│  │    3. 正在进行的审计任务: 使用旧规则继续完成      │                 │
│  │       (审计执行中不中断，避免结果不一致)          │                 │
│  │    4. 新触发的审计任务: 使用 v2.0 规则           │                 │
│  │                                               │                 │
│  └───────────────────────────────────────────────┘                 │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Kafka 事件定义

```java
/**
 * 规则回滚事件 —— 与 RulePublished 事件独立，专用事件类型。
 */
@Data
@Builder
public class RuleRollbackEvent {
    private String eventId;
    private String eventType;           // "RULE_ROLLBACK"

    private String fromVersion;         // 回滚前版本 v2.1
    private String toVersion;           // 回滚目标版本 v2.0
    private String rulesetCode;         // 规则集标识
    private Long projectId;             // 受影响的单个项目（或 null = 全局）

    private RollbackDiff diff;          // 变更差异
    private String rollbackReason;      // 回滚原因
    private String operatorId;          // 操作人
    private Instant timestamp;
}

@Data
public class RollbackDiff {
    private List<String> removedRuleIds;        // v2.1 新增的规则，需要移除
    private List<RuleChange> revertedRules;     // v2.1 修改的规则，需要还原
}

@Data
public class RuleChange {
    private String ruleId;
    private String v21Text;             // v2.1 中的文本（被废弃）
    private String v20Text;             // v2.0 中的文本（还原为）
}
```

### 缓存失效机制

```java
/**
 * 多层缓存协同失效。
 * 回滚时必须同时失效 Caffeine L1、Redis L2 和 IDE 本地缓存。
 */
@Component
public class CacheInvalidationCoordinator {

    private final CacheManager caffeineCacheManager;
    private final RedisTemplate<String, Object> redisTemplate;
    private final SimpMessagingTemplate wsTemplate;

    @KafkaListener(topics = "rule.rollback", groupId = "cache-invalidator")
    public void onRuleRollback(RuleRollbackEvent event) {

        // Step 1: 失效服务端 L1 缓存 (所有 Pod)
        caffeineCacheManager.getCache("compiled-rules").clear();
        caffeineCacheManager.getCache("rule-index").clear();
        log.info("Caffeine L1 cache cleared for rollback: {} -> {}",
            event.getFromVersion(), event.getToVersion());

        // Step 2: 更新 Redis L2 缓存 (所有 Pod 共享)
        // 重新加载 v2.0 规则写入 Redis，同时失效旧 key
        String cacheKey = "rules:compiled:" + event.getRulesetCode();
        CompiledRuleSet v20Rules = ruleCompiler.compile(
            ruleRepository.loadVersion(event.getToVersion())
        );
        redisTemplate.opsForValue().set(cacheKey, v20Rules, Duration.ofHours(24));
        log.info("Redis L2 cache updated for rollback: key={}", cacheKey);

        // Step 3: 推送 IDE 插件 → 刷新本地 SQLite
        wsTemplate.convertAndSend("/topic/rules/rollback",
            new RuleRollbackPush(
                event.getToVersion(),
                event.getDiff()
            )
        );
    }
}
```

### ID-07 等级调度的回滚保护

```
回滚与等级调度 (L1→L2→L3) 的交互:

  场景1: v2.0 处于 L1 等级，v2.1 已升至 L2 → 回滚到 v2.0
    → v2.0 应继承 v2.1 的 L2 等级（不随版本回滚而降低管控）
    → 原因: 管控等级是团队成熟度的指标，不应因规则版本回退而放松

  场景2: v2.1 新增了规则 RULE-X，等级为 L3 → 回滚到 v2.0 (无 RULE-X)
    → RULE-X 从所有缓存和 Prompt 注入中消失
    → 正在执行中的 Pre-commit Hook 如已缓存 v2.1，在回滚消息到达后失效

  实现:
    · 等级数据 (enforcement_policies) 与规则版本 (ruleset_versions) 解耦
    · 回滚时查询: 当前各 rule_id 的等级 → 应用到目标版本
    · 已删除的 rule_id → 其等级记录自动失效
```


### 渐进式升级路径

```
阶段 1 (MVP): YAML + 自由文本 constraint
  · 管理员通过 Web 表单编辑 YAML
  · constraint 仍为自然语言文本
  · 仅用于 Prompt 注入（ID-02 静默指令）
  · 不执行自动化检查

阶段 2 (增强): YAML + 结构化 constraint
  · constraint 升级为 DSL 语法
  · IDE 端可执行 code_pattern / regex_pattern
  · Pre-commit Hook 执行 L2/L3 规则检查
  · 冲突检测上线

阶段 3 (完备): 全语法 + 编译期检查
  · 完整 DSL 语法支持
  · CI 管道中执行规则检查
  · 依赖图分析（dependency_graph）
  · 数据流分析（taint_source/sink）
  · 规则模板库
```

### 兼容性保证

```java
// 规则编译器同时接受旧格式和新格式
public class RuleCompiler {

    public CompiledRule compile(RuleSource source) {
        if (source.isStructured()) {
            return compileDsl(source);   // 新 DSL 格式
        } else {
            return compileFreeText(source); // 旧自由文本（降级为纯 Prompt）
        }
    }

    // 自由文本规则：包装为不执行检查、仅渲染 Prompt 的 CompiledRule
    private CompiledRule compileFreeText(RuleSource source) {
        return CompiledRule.promptOnly(source.getConstraintText());
    }
}
```

---

## 数据模型扩展

```sql
-- 在现有 rule_entries 表基础上新增字段
ALTER TABLE rule_entries ADD COLUMN IF NOT EXISTS
    constraint_type VARCHAR(32) DEFAULT 'FREETEXT';
    -- FREETEXT | CALL_PATTERN | REGEX_PATTERN | DEP_ALLOWLIST
    -- | DEP_BLOCKLIST | TAINT_SOURCE | TAINT_SINK | NAMING
    -- | COMPOSITE_ALL | COMPOSITE_ANY | IF_THEN

ALTER TABLE rule_entries ADD COLUMN IF NOT EXISTS
    constraint_dsl JSONB;
    -- 结构化约束的 JSON 表示（后端解析/编译用）

ALTER TABLE rule_entries ADD COLUMN IF NOT EXISTS
    condition_expr VARCHAR(512);
    -- when 条件表达式 (e.g., "language == 'java' && file matches '**/controller/**'")

-- 规则模板
CREATE TABLE rule_templates (
    id              BIGSERIAL PRIMARY KEY,
    template_code   VARCHAR(64) UNIQUE NOT NULL,
    template_name   VARCHAR(256),
    category        VARCHAR(32),
    dsl_body        TEXT NOT NULL,              -- 模板 DSL 源码
    parameters      JSONB NOT NULL,             -- 参数定义 [{"name":"db_name","type":"string"}]
    usage_count     INTEGER DEFAULT 0,
    created_at      TIMESTAMP DEFAULT NOW()
);

-- 规则冲突记录
CREATE TABLE rule_conflicts (
    id              BIGSERIAL PRIMARY KEY,
    rule_a_id       BIGINT NOT NULL,
    rule_b_id       BIGINT NOT NULL,
    conflict_type   VARCHAR(32) NOT NULL,       -- CONTRADICTION | OVERLAP | EQUIVALENT | PRIORITY
    description     TEXT,
    resolved        BOOLEAN DEFAULT FALSE,
    detected_at     TIMESTAMP DEFAULT NOW()
);
```

---

## DSL 编辑器（Web 管理台）

```
┌──────────────────────────────────────────────────────────┐
│  Web 管理台 → Policy Hub → 规则编辑                        │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌─────────────────────┐  ┌────────────────────────────┐ │
│  │  可视化表单编辑器     │  │  DSL 源码编辑器             │ │
│  │                     │  │                            │ │
│  │  Category: [下拉]   │  │  1  rule RULE-ARCH-001 {   │ │
│  │  Priority: [下拉]   │  │  2    meta { ... }         │ │
│  │  Scope: [多选]      │  │  3    when: language==java │ │
│  │  Condition: [构建器] │  │  4    constraint {         │ │
│  │  Constraint: [构建器]│  │  5      must_not {         │ │
│  │                     │  │  6        call_pattern {    │ │
│  │  自动同步 ⟷          │  │  ...                      │ │
│  │                     │  │                            │ │
│  └─────────────────────┘  └────────────────────────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  实时校验: ✓ 语法正确   ✓ 无冲突   ⚠ 与 RULE-SEC-005 │  │
│  │  存在语义重叠                                        │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 与 ID-02 / ID-07 的集成

```
规则生命周期完整链路:

  Web 管理台编辑 DSL 规则
        │
        ▼
  Policy Hub 编译验证 ──▶ 冲突检测 ──▶ 发布版本
        │
        ├──▶ Kafka[rule.published]
        │         │
        │         ├──▶ IDE Push ──▶ 拉取编译后规则 ──▶ Silent Prompt 注入
        │         │                                        │
        │         │                               ID-02: Prompt 组装引擎
        │         │                               根据 enforcement_level 选择
        │         │                               ConstraintRenderer 渲染
        │         │
        │         └──▶ Post-Audit ──▶ MR 代码检查时执行 constraint
        │
        └──▶ ID-07: 等级调度器 ──▶ 按时间表自动切换 L1→L2→L3
```

---

## 验收标准

1. DSL 语法文件通过 ANTLR4 编译生成 Parser，无歧义
2. 6 种约束类型均可在 IDE 端离线执行（不依赖服务端）
3. 规则冲突检测覆盖率 ≥ 95%（已知冲突类型）
4. 自由文本规则可直接导入，无需手动改写（兼容旧格式）
5. Web 端编辑时实时语法校验（< 200ms 反馈）
6. 规则模板实例化后与手写规则语义等价
