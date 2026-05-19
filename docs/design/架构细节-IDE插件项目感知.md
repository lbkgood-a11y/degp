# 架构细节：IDE 插件项目上下文感知

## 设计目标

IDE 插件作为 DEGP 的"眼睛"，需要在不影响开发者体验的前提下，精准感知项目结构、代码变更和开发者意图，将结构化上下文上报至服务端，支撑规则注入、RAG 检索和上下文瘦身。

## 感知层次模型

```
┌──────────────────────────────────────────────────────────────────┐
│                  IDE 感知五层模型                                    │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Layer 5: 意图感知 ─ 开发者当前在做什么？                            │
│  · 光标位置、选中代码、最近编辑序列、对话历史                          │
│  · → 用于上下文瘦身优先级判断                                       │
│                                                                  │
│  Layer 4: 语义感知 ─ 代码的结构和含义是什么？                         │
│  · AST 节点类型、符号表、类型推断、调用图                             │
│  · → 用于规则DSL的 call_pattern / annotation_pattern 匹配           │
│                                                                  │
│  Layer 3: 引用感知 ─ 代码之间的依赖关系？                             │
│  · import 图、继承链、接口实现、注解使用                              │
│  · → 用于上下文瘦身的 import 关联查找                                │
│                                                                  │
│  Layer 2: 文件感知 ─ 项目里有哪些文件？                              │
│  · 文件树、文件类型、修改状态、Git 状态                               │
│  · → 用于规则匹配的 file 条件判断                                    │
│                                                                  │
│  Layer 1: 项目感知 ─ 这是什么类型的项目？                             │
│  · 构建系统、语言、框架、项目元数据                                   │
│  · → 用于决定注入哪些规则类别                                        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Layer 1: 项目感知

### 项目元数据采集

IDE 插件启动时自动扫描项目根目录，识别项目类型和元数据：

```typescript
// TypeScript (VS Code Extension)
interface ProjectMetadata {
  projectId: string;              // 项目 UUID（服务端分配）
  projectName: string;            // 项目名称
  rootPath: string;               // 项目根目录绝对路径

  // 构建系统
  buildSystem: BuildSystem;
  buildFiles: string[];           // 构建文件列表

  // 语言与框架
  languages: Language[];          // 检测到的语言
  frameworks: Framework[];        // 检测到的框架

  // 模块结构
  modules: ProjectModule[];       // 多模块项目结构

  // 元数据文件
  degpConfigPath?: string;        // .degp/config.yml 路径
  gitRemote?: string;             // Git remote URL

  // 采集时间
  scannedAt: number;              // 最后扫描时间戳
}

interface ProjectModule {
  name: string;
  path: string;                   // 相对于项目根目录
  type: 'main' | 'test' | 'resource' | 'config';
  language: Language;
  sourceRoots: string[];          // 源码根目录
  resourceRoots: string[];        // 资源根目录
  classpath?: string[];           // Java 特有
}
```

### 项目识别规则

```
┌─────────────────────────────────────────────────────────────────┐
│                    项目类型识别矩阵                                │
├──────────────────┬──────────────────────┬───────────────────────┤
│  构建文件          │  推断                 │  采集内容              │
├──────────────────┼──────────────────────┼───────────────────────┤
│  pom.xml         │  Maven / Java        │  groupId, artifactId  │
│                  │                      │  dependencies,        │
│                  │                      │  modules, Java version │
├──────────────────┼──────────────────────┼───────────────────────┤
│  build.gradle    │  Gradle / Java/Kotlin│  dependencies,        │
│  build.gradle.kts│                      │  plugins, sourceSets  │
├──────────────────┼──────────────────────┼───────────────────────┤
│  package.json    │  Node.js / TS/JS     │  dependencies,        │
│                  │                      │  scripts, engines     │
├──────────────────┼──────────────────────┼───────────────────────┤
│  go.mod          │  Go                  │  module path,         │
│                  │                      │  dependencies         │
├──────────────────┼──────────────────────┼───────────────────────┤
│  Cargo.toml      │  Rust                │  package info, deps   │
├──────────────────┼──────────────────────┼───────────────────────┤
│  requirements.txt│  Python              │  dependencies         │
│  pyproject.toml  │                      │                       │
├──────────────────┼──────────────────────┼───────────────────────┤
│  CMakeLists.txt  │  C/C++               │  project name,        │
│                  │                      │  targets              │
└──────────────────┴──────────────────────┴───────────────────────┘
```

### 框架检测

```typescript
// 框架检测规则（基于依赖/注解/配置文件）
const FRAMEWORK_DETECTORS: FrameworkDetector[] = [
  {
    name: 'Spring Boot',
    detectors: [
      { type: 'dependency', groupId: 'org.springframework.boot' },
      { type: 'annotation', value: '@SpringBootApplication' },
      { type: 'file', pattern: '**/application*.yml' }
    ]
  },
  {
    name: 'MyBatis',
    detectors: [
      { type: 'dependency', groupId: 'org.mybatis' },
      { type: 'annotation', value: '@Mapper' },
      { type: 'file', pattern: '**/*Mapper.xml' }
    ]
  },
  {
    name: 'Vue.js',
    detectors: [
      { type: 'dependency', name: 'vue' },
      { type: 'file', pattern: '**/*.vue' }
    ]
  }
  // ... 更多框架
];
```

---

## Layer 2: 文件感知

### 文件索引结构

```typescript
interface FileIndex {
  projectId: string;
  version: number;                  // 单调递增，每次全量扫描 +1
  updatedAt: number;

  // 核心：文件列表
  files: Map<string, FileInfo>;     // path → info
}

interface FileInfo {
  relativePath: string;             // 相对于项目根目录
  absolutePath: string;

  // 基本属性
  fileType: FileType;               // SOURCE | TEST | RESOURCE | CONFIG | BUILD | GENERATED
  language: Language;
  extension: string;

  // 大小
  sizeBytes: number;
  lineCount: number;                // 异步计算

  // 状态
  gitStatus: GitStatus;             // MODIFIED | ADDED | DELETED | UNTRACKED | CLEAN

  // 符号摘要（从 Layer 4 摘取）
  topLevelSymbols: TopLevelSymbol[];// 顶层类/函数/接口
  imports: string[];                // 导入列表

  // 校验
  checksum: string;                 // SHA256 前 16 字符
  lastModified: number;
}
```

### 增量更新策略

```
┌──────────────────────────────────────────────────────────────────┐
│                    文件索引增量更新                                 │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  启动阶段:                                                        │
│    1. 检查本地 SQLite 缓存的 index_version                         │
│    2. 快速遍历项目文件树 (忽略 node_modules / target / .git)       │
│    3. 与缓存对比:                                                  │
│       · 新增文件 → 加入待分析队列                                  │
│       · 删除文件 → 标记删除                                       │
│       · 修改文件 → 比对 checksum，变化时加入待分析队列              │
│       · 未变文件 → 复用缓存                                       │
│    4. index_version += 1                                         │
│                                                                  │
│  运行时 (FileSystemWatcher):                                     │
│    · 监听文件增删改事件                                           │
│    · 500ms 防抖后增量更新索引                                     │
│    · 仅更新变化的文件，不重扫全项目                                │
│                                                                  │
│  上报策略:                                                        │
│    · 全量索引: 首次连接 / 服务端请求时上报                         │
│    · 增量: 每 30s 批量上报变化文件列表                             │
│    · 紧急: 文件保存时立即上报引用关系变更 (用于上下文构建)          │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 过滤规则

```typescript
// 默认排除目录和文件
const DEFAULT_EXCLUDES = [
  // 依赖目录
  '**/node_modules/**',
  '**/target/**',
  '**/build/**',
  '**/dist/**',
  '**/__pycache__/**',
  '**/vendor/**',

  // VCS
  '**/.git/**',
  '**/.svn/**',

  // IDE
  '**/.idea/**',
  '**/.vscode/**',
  '**/*.iml',

  // 生成代码
  '**/generated/**',
  '**/gen/**',
  '**/*.generated.*',

  // 二进制/资源
  '**/*.{jar,war,ear,class,so,dll,dylib,wasm}',
  '**/*.{png,jpg,jpeg,gif,svg,ico,mp4,mp3,wav}',
  '**/*.{pdf,doc,docx,xls,xlsx,ppt,pptx}',

  // 锁文件
  '**/package-lock.json',
  '**/yarn.lock',
  '**/pnpm-lock.yaml',
  '**/Cargo.lock',
];

// 项目级自定义（.degp/config.yml 中配置）
interface DegpConfig {
  excludes: string[];
  includes: string[];              // 白名单（默认全包含）
  maxFileSizeKb: number;           // 默认 500KB
  scanDepth: number;               // 默认 20 层
}
```

---

## Layer 3: 引用感知

### 引用图构建

```
┌──────────────────────────────────────────────────────────────────┐
│                    引用图构建流程                                   │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  触发时机: 文件保存 / 首次打开                                      │
│                                                                  │
│  ┌──────────────────────┐                                        │
│  │  解析文件 AST         │  ← LSP / PSI / tree-sitter             │
│  │  提取 import 语句     │                                        │
│  └──────────┬───────────┘                                        │
│             │                                                     │
│             ▼                                                     │
│  ┌──────────────────────┐                                        │
│  │  解析 import 目标     │                                        │
│  │  · 项目内引用 → 文件路径 │                                      │
│  │  · 第三方库 → group:artifact                                   │
│  │  · JDK/标准库 → 标记          │                                │
│  └──────────┬───────────┘                                        │
│             │                                                     │
│             ▼                                                     │
│  ┌──────────────────────┐                                        │
│  │  写入本地引用图        │  ← SQLite                             │
│  │  边: source → target  │                                        │
│  │  标签: IMPORT / EXTENDS / IMPLEMENTS / ANNOTATION              │
│  └──────────┬───────────┘                                        │
│             │                                                     │
│             ▼                                                     │
│  ┌──────────────────────┐                                        │
│  │  上报服务端            │  ← REST PATCH 接口                    │
│  │  (增量，仅变化边)       │                                        │
│  └──────────────────────┘                                        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 引用图数据模型

```typescript
interface ReferenceGraph {
  projectId: string;
  version: number;
  nodes: Map<string, FileNode>;     // filePath → node
  edges: ReferenceEdge[];
}

interface FileNode {
  path: string;
  package: string;                  // Java/Kotlin package 或 TS namespace
  exports: ExportedSymbol[];        // 对外暴露的符号
}

interface ExportedSymbol {
  name: string;                     // 类名/函数名/接口名
  kind: SymbolKind;                 // CLASS | INTERFACE | ENUM | FUNCTION | CONSTANT
  visibility: 'public' | 'protected' | 'package';
  annotations: string[];            // @Service, @Component, etc.
  extendsTypes: string[];           // 继承/实现的类型
}

interface ReferenceEdge {
  sourceFile: string;
  targetFile: string;
  refType: RefType;                 // IMPORT | EXTENDS | IMPLEMENTS | ANNOTATION | CALLS
  sourceSymbol?: string;            // 发起引用的具体符号
  targetSymbol?: string;            // 被引用的具体符号
  lineNumber?: number;              // 引用发生的行
  isThirdParty: boolean;            // 是否为第三方库引用
  thirdPartyId?: string;            // groupId:artifactId (if third party)
}
```

### LSP 集成方案

```
┌──────────────────────────────────────────────────────────────────┐
│              VS Code 插件 → LSP 集成                               │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  VS Code Extension API 提供的能力:                                │
│                                                                  │
│  vscode.languages.                                               │
│    getSymbols(document)         → DocumentSymbol[]               │
│    getDefinitions(position)     → Location[]                     │
│    getReferences(position)      → Location[]                     │
│    getImplementations(position) → Location[]                     │
│    getTypeDefinition(position)  → Location[]                     │
│    getHover(position)           → Hover (类型信息)                 │
│    getDocumentHighlights(pos)   → DocumentHighlight[]            │
│                                                                  │
│  DEGP 插件利用这些 API:                                          │
│  · 不重新解析 AST（复用 LSP Server 结果）                         │
│  · 仅在 LSP 不可用时 fallback 到 tree-sitter                      │
│  · 解析操作异步执行，不阻塞主线程                                  │
│                                                                  │
│  IntelliJ:                                                       │
│  · PSI (Program Structure Interface) API                         │
│  · PsiManager → PsiFile → PsiClass/PsiMethod/PsiField            │
│  · 比 LSP 能力更强（类型推断、数据流分析）                          │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Layer 4: 语义感知

### 语义信息采集

```typescript
// 从 IDE 语言服务采集的语义信息
interface SemanticContext {
  // 当前文件的语义快照
  currentFile: {
    path: string;
    package: string;
    symbols: DocumentSymbol[];        // IDE 原生符号表
    diagnostics: Diagnostic[];        // IDE 诊断信息（错误/警告）
  };

  // 光标位置的语义信息
  cursor: {
    line: number;
    column: number;
    enclosingSymbol?: string;         // 光标所在的方法/类名
    enclosingSymbolKind?: SymbolKind;
    symbolAtCursor?: string;          // 光标下的符号名
    typeAtCursor?: string;            // 光标下的类型（Hover 信息）
  };

  // 选中代码
  selection?: {
    startLine: number;
    endLine: number;
    selectedText: string;             // 选中的代码文本（截断至 2000 字符）
    selectedSymbols: string[];        // 选中范围内引用的符号
  };
}

// VS Code DocumentSymbol
interface DocumentSymbol {
  name: string;
  detail: string;                     // 类型/返回值
  kind: SymbolKind;
  range: Range;
  children: DocumentSymbol[];         // 嵌套（方法在类内）
}
```

### IDE 诊断信息采集

```
┌──────────────────────────────────────────────────────────────────┐
│                    诊断信息用途                                     │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  采集类型          │  用途                                        │
│  ─────────────────┼─────────────────────────────────────────────│
│  编译错误          │  上下文瘦身时标记受损代码，降低其引用权重       │
│  编译警告          │  效能指标：开发者代码质量趋势                   │
│  Lint 警告         │  规则引擎反馈：哪些规则经常被违反               │
│  TODO/FIXME       │  效能指标：技术债务标记密度                     │
│                                                                  │
│  注意: IDE 诊断仅采集统计信息和聚合数据，不采集完整问题文本           │
│  （避免泄漏敏感信息到服务端）                                       │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Layer 5: 意图感知

### 意图推断模型

```typescript
interface DeveloperIntent {
  // 当前活动
  activity: ActivityType;
  // CODING | REVIEWING | DEBUGGING | REFACTORING | WRITING_TESTS
  // | WRITING_DOCS | CONFIGURING | EXPLORING

  // 推断依据
  signals: IntentSignal[];

  // 置信度
  confidence: number;               // 0.0 ~ 1.0
}

interface IntentSignal {
  type: SignalType;
  value: string;
  weight: number;
}

enum SignalType {
  // 文件信号
  CURRENT_FILE_EXTENSION = 'current_file_extension',
  CURRENT_FILE_NAME = 'current_file_name',
  CURRENT_FILE_PATH = 'current_file_path',

  // 编辑信号
  RECENT_EDITS_PATTERN = 'recent_edits_pattern',
  // 连续写新增代码 → CODING
  // 小范围修改多文件 → REFACTORING
  // 修改测试文件 → WRITING_TESTS

  // 选择信号
  SELECTED_CODE_SIZE = 'selected_code_size',
  // 选中大段代码 → 可能 code review 或重构

  // 对话信号
  LAST_AI_PROMPT = 'last_ai_prompt',
  // 上一个 AI 请求的内容

  // Git 信号
  GIT_BRANCH = 'git_branch',
  GIT_OPERATION = 'git_operation',
}
```

### 意图推断规则

```typescript
const INTENT_INFERENCE_RULES: InferenceRule[] = [
  {
    activity: 'WRITING_TESTS',
    conditions: [
      { signal: 'CURRENT_FILE_PATH', pattern: '**/test/**|**/Test*|**/*Test.*|**/*Spec.*' },
      { signal: 'CURRENT_FILE_EXTENSION', values: ['.test.ts', '.spec.ts'] }
    ],
    confidence: 0.85
  },
  {
    activity: 'REFACTORING',
    conditions: [
      { signal: 'RECENT_EDITS_PATTERN', pattern: 'small_changes_multi_files' },
      { signal: 'LAST_AI_PROMPT', pattern: '(?i)(refactor|重构|rename|extract)' }
    ],
    confidence: 0.7
  },
  {
    activity: 'DEBUGGING',
    conditions: [
      { signal: 'CURRENT_FILE_PATH', pattern: '**/log/**|**/debug/**' },
      { signal: 'CURRENT_FILE_PATH', pattern: '**/*.log' }
    ],
    confidence: 0.6
  },
  {
    activity: 'CODING',
    conditions: [
      { signal: 'RECENT_EDITS_PATTERN', pattern: 'adding_new_code' },
      { signal: 'CURRENT_FILE_EXTENSION', values: ['.java', '.ts', '.go', '.py', '.kt'] }
    ],
    confidence: 0.8
  }
];
```

---

## 上下文快照

### 上报数据包

当开发者触发 AI 辅助时，IDE 插件组装以下上下文上报服务端：

```typescript
interface ContextSnapshot {
  // 请求元数据
  traceId: string;
  timestamp: number;
  pluginVersion: string;
  ideType: 'vscode' | 'intellij';

  // 项目上下文 (Layer 1)
  project: {
    projectId: string;
    buildSystem: BuildSystem;
    language: Language;
    frameworks: Framework[];
  };

  // 文件上下文 (Layer 2)
  files: {
    currentFile: string;              // 当前文件路径
    currentFileLanguage: Language;
    openFiles: string[];              // 其他已打开文件（最多 10 个）
  };

  // 引用上下文 (Layer 3)
  references: {
    imports: ImportInfo[];            // 当前文件的 import 列表
    importedSymbols: string[];        // 当前文件中实际使用的导入符号
  };

  // 语义上下文 (Layer 4)
  semantics: SemanticContext;

  // 意图上下文 (Layer 5)
  intent: {
    activity: ActivityType;
    confidence: number;
  };

  // 用户输入
  userInput: {
    prompt: string;                   // 用户原始输入
    selectedCode?: string;            // 选中代码（如果有）
    selectionRange?: Range;
  };

  // 本地规则版本
  rules: {
    rulesetVersion: string;           // 本地缓存的规则集版本
    ruleHash: string;                 // SHA256 校验
  };
}

interface ImportInfo {
  importPath: string;                 // import 的完整路径
  isProjectInternal: boolean;         // 是否为项目内引用
  resolvedFile?: string;              // 解析到的项目内文件路径
  isUsed: boolean;                    // 当前文件中是否实际使用
}
```

### 上报时机

```
┌──────────────────────────────────────────────────────────────────┐
│                    上下文上报时机                                   │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  触发条件                  │  上报内容         │  用途              │
│  ────────────────────────┼─────────────────┼──────────────────│
│  用户发送 AI 对话请求      │  完整 ContextSnapshot│  Prompt 组装    │
│  用户保存文件              │  当前文件的 import 图 │  引用图更新      │
│  用户切换文件              │  新打开文件信息      │  上下文预热       │
│  启动 / 每 5 分钟         │  项目元数据 + 规则版本│  健康检查/同步   │
│  每 30 秒                 │  编辑状态（文件数、    │  活跃度监测      │
│                           │  改动行数、光标活动）  │                 │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 本地存储设计

### SQLite 本地缓存

```sql
-- IDE 插件本地 SQLite 数据库

-- 项目元数据缓存
CREATE TABLE project_cache (
    project_id      TEXT PRIMARY KEY,
    root_path       TEXT NOT NULL,
    metadata        TEXT NOT NULL,        -- JSON: ProjectMetadata
    cached_at       INTEGER NOT NULL
);

-- 文件索引缓存
CREATE TABLE file_index (
    relative_path   TEXT PRIMARY KEY,
    absolute_path   TEXT NOT NULL,
    file_type       TEXT NOT NULL,
    language        TEXT,
    checksum        TEXT NOT NULL,
    line_count      INTEGER,
    top_level_symbols TEXT,               -- JSON
    imports         TEXT,                 -- JSON
    last_scanned    INTEGER NOT NULL
);

-- 引用图缓存
CREATE TABLE ref_graph (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    source_file     TEXT NOT NULL,
    target_file     TEXT NOT NULL,
    ref_type        TEXT NOT NULL,        -- IMPORT | EXTENDS | IMPLEMENTS | ANNOTATION
    source_symbol   TEXT,
    target_symbol   TEXT,
    is_third_party  INTEGER DEFAULT 0,
    UNIQUE(source_file, target_file, ref_type, source_symbol, target_symbol)
);

-- 规则缓存
CREATE TABLE rules_cache (
    ruleset_version TEXT PRIMARY KEY,
    rules_json      TEXT NOT NULL,         -- 完整的规则集 JSON
    compiled_at     INTEGER NOT NULL
);

-- 埋点缓冲（离线时暂存）
CREATE TABLE analytics_buffer (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    event_type      TEXT NOT NULL,
    payload         TEXT NOT NULL,
    created_at      INTEGER NOT NULL,
    synced          INTEGER DEFAULT 0
);

-- 索引
CREATE INDEX idx_file_index_language ON file_index(language);
CREATE INDEX idx_file_index_checksum ON file_index(checksum);
CREATE INDEX idx_ref_graph_source ON ref_graph(source_file);
CREATE INDEX idx_ref_graph_target ON ref_graph(target_file);
CREATE INDEX idx_analytics_synced ON analytics_buffer(synced);
```

---

## 性能约束

```
┌──────────────────────────────────────────────────────────────────┐
│                    性能预算                                         │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  操作                       │  时间预算    │  备注                 │
│  ──────────────────────────┼────────────┼─────────────────────│
│  项目首次扫描 (1000 文件)    │  < 3s       │  后台异步，不阻塞 UI  │
│  增量扫描（1 文件变更）      │  < 50ms     │  保存时触发           │
│  引用图解析（1 文件）        │  < 100ms    │  LSP/PSI 调用         │
│  ContextSnapshot 组装       │  < 50ms     │  不含网络传输         │
│  SQLite 写入                │  < 10ms     │  单条记录             │
│  插件内存占用               │  < 100MB    │  含索引和缓存          │
│  插件磁盘占用               │  < 50MB     │  SQLite + 规则缓存     │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 隐私与安全

```
数据分级:
  · 不上报: 完整文件内容、敏感配置值、密钥
  · 上报摘要: 符号名、import 列表、文件路径（相对路径）
  · 上报聚合: 诊断数量、编辑行数、活跃时间
  · 用户确认后上报: 选中代码片段、AI 对话内容

脱敏规则（插件端执行）:
  · 文件路径脱敏: 移除用户 home 目录前缀 → ~/project/src/...
  · 密钥检测: 匹配 regex 模式，命中则替换为 [REDACTED]
  · 环境变量: 不采集 .env 文件内容
  · IP 地址: 替换为 0.0.0.0
```

---

## 与服务端的协作协议

```
┌──────────────────────────────────────────────────────────────────┐
│               IDE ↔ 服务端 上下文协作时序                          │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  IDE Plugin                            Gateway / In-Dev          │
│  ──────────                            ─────────────────         │
│     │                                       │                    │
│     │ ① 连接建立: WebSocket 握手              │                    │
│     │    Authorization: Bearer <token>       │                    │
│     │──────────────────────────────────────▶│                    │
│     │                                       │                    │
│     │ ② 注册: POST /api/v1/ide/register      │                    │
│     │    { project, buildSystem, languages } │                    │
│     │──────────────────────────────────────▶│                    │
│     │                                       │                    │
│     │ ③ 拉取规则: GET .../rules/sync         │                    │
│     │◀──────────────────────────────────────│                    │
│     │                                       │                    │
│     │ ④ 上报文件索引: PATCH .../files/sync   │                    │
│     │    { added: [...], modified: [...],    │                    │
│     │      removed: [...] }                 │                    │
│     │──────────────────────────────────────▶│                    │
│     │                                       │                    │
│     │ ⑤ 开发者输入 Prompt                     │                    │
│     │                                       │                    │
│     │ ⑥ 发送上下文: POST .../context/build   │                    │
│     │    ContextSnapshot (导入了哪些类，       │                    │
│     │    当前文件路径，选中代码...)              │                    │
│     │──────────────────────────────────────▶│                    │
│     │                                       │                    │
│     │           服务端执行:                    │                    │
│     │           ① ID-04 上下文瘦身             │                    │
│     │           ② ID-02 静默指令注入           │                    │
│     │           ③ ID-03 RAG 知识检索           │                    │
│     │           ④ 组装 Final Prompt          │                    │
│     │                                       │                    │
│     │ ⑦ 返回增强上下文                        │                    │
│     │    { finalPrompt, injectedRules,       │                    │
│     │      knowledgeChunks, contextTokens }  │                    │
│     │◀──────────────────────────────────────│                    │
│     │                                       │                    │
│     │ ⑧ 发送至 LLM + 返回结果给开发者           │                    │
│     │                                       │                    │
│     │ ⑨ 上报采纳数据: POST .../analytics/event │                    │
│     │    { accepted, modified, rejected }    │                    │
│     │──────────────────────────────────────▶│                    │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 接口定义

```
# IDE 注册/心跳
POST   /api/v1/ide/register          # 首次连接注册
PUT    /api/v1/ide/heartbeat          # 心跳（每 30s）

# 文件索引同步
PATCH  /api/v1/ide/files/sync         # 增量同步文件变更
POST   /api/v1/ide/files/scan         # 全量扫描结果上报（首次）

# 上下文构建
POST   /api/v1/context/build          # 提交 ContextSnapshot，获取增强 Prompt

# 规则同步
GET    /api/v1/policy-hub/rules/sync?since_version=1.3.0

# 埋点上报
POST   /api/v1/analytics/event        # 单条事件
POST   /api/v1/analytics/batch        # 批量上报（离线缓冲）
```

---

## 依赖

- LSP (Language Server Protocol) — 各语言 LSP Server
- tree-sitter — LSP 不可用时的 fallback 解析
- SQLite — 本地缓存
- ID-02 静默指令增强
- ID-03 领域知识挂载
- ID-04 智能上下文瘦身
- 认证鉴权链路（IDE 设备码 + OAuth PKCE）

---

## 离线模式与重连协议

### 离线模式运作

```
┌──────────────────────────────────────────────────────────────────┐
│                    离线模式                                        │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  触发条件:                                                       │
│  · WebSocket 心跳连续 3 次失败 (90s)                              │
│  · HTTP 请求返回 5xx 或连接超时                                   │
│                                                                  │
│  离线行为:                                                        │
│  ┌──────────────────────────────────────────────┐                │
│  │  可用功能 (离线)                               │                │
│  │  · 规则注入: ✓ (使用本地 SQLite 缓存规则)       │                │
│  │  · Prompt 拦截: ✓ (规则在本地执行)             │                │
│  │  · RAG 检索:    ✗ (需要服务端向量检索)         │                │
│  │  · 上下文瘦身:   △ (本地 AST 粗筛, 无历史PR数据)│                │
│  │  · 冲突预警:    ✗ (需要多用户协作状态)         │                │
│  │  · 埋点上报:    缓存到 analytics_buffer        │                │
│  │  · 规则更新:    ✗ (重连后增量拉取)             │                │
│  └──────────────────────────────────────────────┘                │
│                                                                  │
│  IDE 状态栏显示: "DEGP: 离线模式 (规则 v1.3.0, 上次同步 15 分钟前)"   │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 重连握手协议

```typescript
// 重连时 IDE 插件与服务端的版本协商
interface ReconnectHandshake {
  // 插件 → 服务端
  request: {
    lastKnownRulesVersion: string;     // "1.3.0"
    lastEventId: string;               // 最后接收到的 Kafka 事件 ID
    offlineDurationSec: number;        // 离线时长
    bufferedEventsCount: number;       // 缓冲区中的事件数
    lastContextSnapshotTime: number;   // 最后的上下文快照时间
  };

  // 服务端 → 插件
  response: {
    status: ReconnectStatus;
    rulesUpdateRequired: boolean;      // 是否需要更新规则
    rulesDiff?: RuleDiff;              // 增量 diff (如果有)
    missedEvents: MissedEvent[];       // 离线期间错过的事件
    actions: ReconnectAction[];        // 要求插件执行的操作
  };
}

enum ReconnectStatus {
  FULL_SYNC,         // 离线太久，规则/上下文已大变，需全量重新同步
  INCREMENTAL_SYNC,  // 仅增量更新规则和事件
  OK                 // 离线很短，无需额外操作
}

interface ReconnectAction {
  type: 'RELOAD_RULES' | 'RESEND_BUFFER' | 'REFRESH_CONTEXT' | 'WARN_USER';
  priority: 'MANDATORY' | 'RECOMMENDED';
  message: string;
}

// 离线期间错过的关键事件
interface MissedEvent {
  eventType: 'RULE_PUBLISHED' | 'RULE_ROLLBACK' | 'ENFORCEMENT_LEVEL_CHANGED';
  timestamp: number;
  summary: string;                    // "规则 RULE-SEC-005 从 L1 升级至 L2"
}
```

### 冲突解决

```
离线期间可能产生的冲突场景:

  场景 1: 离线时 LLM 生成的代码在重连后违反新规则
    处理:
    1. 重连后 IDE 拉取最新规则
    2. 在 IDE 中对已生成但未提交的代码运行规则检查
    3. 如有违规 → 在 IDE 中黄线标注违规代码
    4. 通知用户: "离线期间生成的代码有 2 处违反新规则 RULE-SEC-005"
    5. 用户自行修复，不强制阻断

  场景 2: 离线期间规则被回滚，本地规则比服务端新
    处理:
    1. 重连握手时服务端发现插件版本 > 服务端当前版本
    2. 服务端返回 actions: [RELOAD_RULES]
    3. 插件下载服务端当前规则版本，覆盖本地缓存
    4. 用户在离线期间基于旧规则生成的代码不受影响

  场景 3: 离线期间埋点缓冲区积压过多
    处理:
    1. 缓冲区 ≤ 1000 条 → 批量上传: POST /api/v1/analytics/batch
    2. 缓冲区 > 1000 条 → 采样上传 (每 10 条取 1 条)，避免服务端压力
    3. 丢弃的埋点数据标记为 SAMPLED_DISCARDED
```

---

## 验收标准

1. 项目首次扫描完成时间 < 3s（1000 源文件规模）
2. 文件保存到 ContextSnapshot 就绪延迟 < 50ms
3. 上下文构建请求完整链路延迟 < 500ms（含网络）
4. 离线状态下插件正常工作（使用缓存规则 + 禁用 RAG）
5. 内存占用 < 100MB（含所有索引和缓存）
6. 引用图解析准确率 ≥ 95%（以 IDE 原生符号导航为基准）
