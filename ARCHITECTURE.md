# 架构设计文档

**项目：** ontology — .NET 10 原生 CLI 本体验证器  
**版本：** 1.0（首版草稿）  
**状态：** 设计阶段  
**日期：** 2026-04-01  
**语言：** 中文

---

## 目录

1. [概览（目标与背景）](#1-概览目标与背景)
2. [高阶架构图与组件](#2-高阶架构图与组件)
3. [设计决策与已确认约束](#3-设计决策与已确认约束)
4. [数据模型与接口契约](#4-数据模型与接口契约)
5. [验证流水线（阶段与失败策略）](#5-验证流水线阶段与失败策略)
6. [外部本体抓取与缓存策略](#6-外部本体抓取与缓存策略)
7. [可观测性、报告与 CI 集成](#7-可观测性报告与-ci-集成)
8. [安全性与运行时边界](#8-安全性与运行时边界)
9. [发布策略与 AOT 兼容性](#9-发布策略与-aot-兼容性)
10. [后续里程碑与验收标准](#10-后续里程碑与验收标准)

---

## 1. 概览（目标与背景）

### 1.1 项目目标

本项目旨在将现有基于 JavaScript/Bun 的 YAML 本体验证器重写为 **.NET 10 原生 CLI 验证器**，以满足以下企业级需求：

| 需求 | 说明 |
|------|------|
| **高并发处理** | 利用 .NET 并行 I/O、Channel、TPL 并行处理大规模 YAML 文件集合 |
| **企业级可观测性** | 结构化日志（Serilog）、OpenTelemetry 指标、分布式追踪 |
| **SARIF 报告** | 输出符合 SARIF 2.1.0 规范的报告，支持 GitHub/Azure DevOps PR 行内注释 |
| **AOT 兼容发布** | 支持 Native AOT 编译，生成无运行时依赖的单文件可执行文件 |
| **规则预编译** | 规则以预编译 .dll / NuGet 包形式提供，通过插件机制加载，安全可控 |
| **零分配字符串处理** | 优先使用 `ReadOnlySpan<char>` / `ReadOnlyMemory<char>` 减少 GC 压力 |

### 1.2 背景

现有工具链（JavaScript + Bun）在以下场景存在局限：
- 难以生成 SARIF 供 GitHub Code Scanning 使用
- 缺乏图论语义校验（循环继承检测、互斥约束、域/值域验证）
- 无法发布为单一原生可执行文件用于 CI 容器化场景
- 规则扩展机制依赖脚本，安全边界模糊

### 1.3 本文档范围

**本 PR 仅包含架构设计文档，不包含代码 scaffold、示例 YAML 或 JSON Schema。**  
后续将基于本文档分阶段交付：
1. 代码 scaffold（项目结构、接口定义）
2. 核心 PoC（Parser + Validator 管道）
3. 规则宿主（Rules Host + 插件加载）
4. LSP 服务端（IDE 实时验证）
5. AI 集成（语义推理辅助）

---

## 2. 高阶架构图与组件

### 2.1 组件总览

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLI 入口点                                   │
│              (System.CommandLine + Generic Host)                     │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
           ┌───────────────▼───────────────┐
           │         Ingest 模块            │
           │  FileSystemEnumeration +       │
           │  System.Threading.Channels     │
           └───────────────┬───────────────┘
                           │ 文件路径流
           ┌───────────────▼───────────────┐
           │         Parser 模块            │
           │  YamlDotNet IParser            │
           │  → 带位置元数据 AST             │
           └───────────────┬───────────────┘
                           │ YamlAstNode
     ┌─────────────────────▼──────────────────────┐
     │              SchemaBridge 模块              │
     │  AST → JsonNode → JsonSchema.Net 验证       │
     └─────────────────────┬──────────────────────┘
                           │ 验证通过的 JsonNode
     ┌─────────────────────▼──────────────────────┐
     │         LocalSubgraph 生产者（并行）          │
     │  Producer/Consumer via Channels             │
     └─────────────────────┬──────────────────────┘
                           │ LocalSubgraph 集合
     ┌─────────────────────▼──────────────────────┐
     │         Graph 合并器（Two-Phase Commit）      │
     │  阶段 1：收集所有节点/边                       │
     │  阶段 2：原子提交为只读全局图                   │
     └─────────────────────┬──────────────────────┘
                           │ OntologyGraph（只读）
     ┌────────────┬─────────▼────────────┬─────────────────┐
     │            │                       │                 │
     ▼            ▼                       ▼                 ▼
 图论语义      Rules 宿主             FetchCache        Observability
 校验器     （预编译规则加载）      （HTTP + SQLite）   （Serilog + Metrics）
     │            │                       │                 │
     └────────────┴───────────────────────┴─────────────────┘
                           │ ValidationViolation 集合
     ┌─────────────────────▼──────────────────────┐
     │            Reporting 模块                   │
     │  Console / JSON / SARIF（Sarif SDK）        │
     └─────────────────────────────────────────────┘
```

### 2.2 核心模块说明

| 模块 | 职责 | 关键依赖 |
|------|------|----------|
| **Cli** | 解析命令行参数、构建 DI 容器、协调管道执行 | `System.CommandLine`、`Microsoft.Extensions.Hosting` |
| **Parser** | 将 YAML 文件解析为带行列位置的 AST | `YamlDotNet`（IParser 接口） |
| **SchemaBridge** | 将 AST 转为 `JsonNode`，并用 JSON Schema 进行结构校验 | `JsonSchema.Net`（Gregsdennis） |
| **Ingest** | 枚举文件系统路径，通过 Channel 投递给消费者 | `FileSystemEnumeration`、`System.Threading.Channels` |
| **LocalSubgraph** | 从单个验证通过的文档提取本地子图（节点 + 边） | 无外部依赖 |
| **GraphMerger** | 两阶段提交合并所有 LocalSubgraph 为全局只读图 | 无外部依赖 |
| **OntologyGraph** | 全局只读图，支持记忆化祖先/路径查询 | 无外部依赖 |
| **Rules** | 加载并执行预编译规则程序集，收集违规信息 | `System.Runtime.Loader`（AssemblyLoadContext） |
| **FetchCache** | 抓取并缓存外部本体（RDF/Turtle），支持离线模式 | `IHttpClientFactory`、`Polly`、`Microsoft.Data.Sqlite` |
| **Reporting** | 将 ValidationViolation 输出为 Console/JSON/SARIF | `Microsoft.CodeAnalysis.Sarif` |
| **Observability** | 结构化日志与指标 | `Serilog`、`System.Diagnostics.Metrics` |

### 2.3 调用顺序与并行边界

```
串行：CLI 初始化 → Ingest 枚举
并行：Ingest 文件流 → Parser（N 并发任务）
串行：Parser 结果 → SchemaBridge 校验（阶段 1 失败则终止）
并行：SchemaBridge 通过 → LocalSubgraph 生产（M 并发任务）
串行：所有 LocalSubgraph → GraphMerger（两阶段提交）
并行：OntologyGraph 就绪后 → [图论语义校验 ‖ Rules 执行 ‖ FetchCache 补全]
串行：所有违规收集 → Reporting 输出
```

---

## 3. 设计决策与已确认约束

### 3.1 目标运行时

- **运行时：.NET 10**（LTS，2025 年 11 月发布）
- 使用 C# 13 语言特性：`params ReadOnlySpan<T>`、主构造函数、内联数组等
- 最低 OS 目标：Linux x64、Windows x64、macOS arm64

### 3.2 规则机制：仅预编译规则

| 方案 | 决策 | 理由 |
|------|------|------|
| 运行时 .csx 脚本动态编译（Roslyn） | ❌ 放弃 | 与 Native AOT 完全不兼容；引入 Roslyn 运行时依赖增大包体积；安全边界难以管控 |
| 预编译 .dll / NuGet 包 | ✅ 采用 | 完全兼容 AOT 发布；安全可控；版本锁定；IDE 支持良好 |

规则以实现 `IOntologyRule` 接口的预编译程序集形式提供，通过 `AssemblyLoadContext` 在隔离上下文中加载。

### 3.3 规则 I/O 权限

规则允许执行网络/文件 I/O（由用户显式选择），但需遵循以下约束：

- **默认行为：** 规则 I/O 在 CI 环境中**默认禁用**（`--no-rule-io` 标志）
- **显式启用：** 本地开发环境可通过 `--allow-rule-io` 标志启用
- **白名单机制：** 通过 `--rule-io-allowlist <pattern>` 限制允许的域名/路径
- **安全风险声明：** 见[第 8 章](#8-安全性与运行时边界)

### 3.4 核心性能目标

| 目标 | 实现策略 |
|------|----------|
| 零分配字符串处理 | 优先使用 `ReadOnlySpan<char>` / `ReadOnlyMemory<char>`；避免 `string.Split` |
| 并行 Producer/Consumer | `System.Threading.Channels`（无界/有界 Channel）+ `Task.WhenAll` |
| 避免写锁竞争 | 两阶段合并：收集阶段无锁（局部状态）+ 提交阶段单次原子写入 |
| 记忆化查询 | 祖先/路径查询结果存入 `ConcurrentDictionary` 缓存，避免重复图遍历 |

### 3.5 外部依赖版本锁定

| 包 | 最低版本 | 用途 |
|----|---------|------|
| `YamlDotNet` | 16.x | YAML 解析 |
| `JsonSchema.Net` | 7.x | JSON Schema 验证 |
| `Serilog` | 4.x | 结构化日志 |
| `Polly` | 8.x | HTTP 弹性策略 |
| `Microsoft.Data.Sqlite` | 9.x | SQLite 缓存 |
| `Microsoft.CodeAnalysis.Sarif` | 4.x | SARIF 报告 |
| `dotNetRDF` | 3.x | 外部 RDF/Turtle 解析 |
| `System.CommandLine` | 2.x beta | CLI 参数解析 |

---

## 4. 数据模型与接口契约

### 4.1 ValidationOptions Record

```csharp
/// <summary>
/// 验证器全局配置选项（通过 CLI 参数与配置文件填充）
/// </summary>
public sealed record ValidationOptions
{
    /// <summary>输入文件/目录路径列表</summary>
    public required IReadOnlyList<string> InputPaths { get; init; }

    /// <summary>JSON Schema 文件路径（可选，默认使用内嵌 Schema）</summary>
    public string? SchemaPath { get; init; }

    /// <summary>规则程序集目录（包含 IOntologyRule 实现的 .dll 文件）</summary>
    public string? RulesDirectory { get; init; }

    /// <summary>输出格式：Console、Json、Sarif</summary>
    public OutputFormat OutputFormat { get; init; } = OutputFormat.Console;

    /// <summary>SARIF 输出文件路径</summary>
    public string? SarifOutputPath { get; init; }

    /// <summary>是否允许规则执行网络/文件 I/O</summary>
    public bool AllowRuleIo { get; init; } = false;

    /// <summary>规则 I/O 域名/路径白名单（正则表达式列表）</summary>
    public IReadOnlyList<string> RuleIoAllowlist { get; init; } = [];

    /// <summary>是否启用离线模式（强制只读缓存，不发出 HTTP 请求）</summary>
    public bool OfflineMode { get; init; } = false;

    /// <summary>并行度（默认等于逻辑处理器数）</summary>
    public int MaxParallelism { get; init; } = Environment.ProcessorCount;

    /// <summary>SQLite 缓存文件路径</summary>
    public string CachePath { get; init; } = Path.Combine(
        Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
        "ontology", "fetch-cache.db");

    /// <summary>详细日志级别</summary>
    public LogLevel LogLevel { get; init; } = LogLevel.Warning;
}

public enum OutputFormat { Console, Json, Sarif }
```

### 4.2 IOntologyRule 接口契约

```csharp
/// <summary>
/// 预编译本体验证规则接口。
/// 规则程序集通过 AssemblyLoadContext 在隔离上下文中加载。
/// </summary>
public interface IOntologyRule
{
    /// <summary>规则唯一标识符（建议格式：{Namespace}/{RuleName}）</summary>
    string RuleId { get; }

    /// <summary>规则名称（人类可读）</summary>
    string DisplayName { get; }

    /// <summary>规则描述</summary>
    string Description { get; }

    /// <summary>
    /// 规则严重程度：Error（阻断）/ Warning（警告）/ Info（信息）
    /// </summary>
    RuleSeverity Severity { get; }

    /// <summary>
    /// 规则所需的权限声明。
    /// 若规则需要 I/O，必须在此声明，否则运行时将拒绝执行。
    /// </summary>
    RulePermissions RequiredPermissions { get; }

    /// <summary>
    /// 在只读本体图上执行验证。
    /// 规则可访问完整图、原始 AST 节点及外部抓取缓存。
    /// </summary>
    /// <param name="graph">全局只读本体图</param>
    /// <param name="context">规则执行上下文（含配置、I/O 访问控制）</param>
    /// <param name="cancellationToken">取消令牌</param>
    /// <returns>违规列表（空列表表示通过）</returns>
    IAsyncEnumerable<ValidationViolation> ValidateAsync(
        IOntologyGraph graph,
        IRuleExecutionContext context,
        CancellationToken cancellationToken = default);
}

[Flags]
public enum RulePermissions
{
    None       = 0,
    NetworkIo  = 1 << 0,  // 允许发出 HTTP(S) 请求
    FileIo     = 1 << 1,  // 允许读写本地文件
    DatabaseIo = 1 << 2,  // 允许访问数据库
}

public enum RuleSeverity { Info, Warning, Error }
```

### 4.3 ValidationViolation 模型

```csharp
/// <summary>验证违规记录（不可变）</summary>
public sealed record ValidationViolation
{
    /// <summary>来源规则 ID</summary>
    public required string RuleId { get; init; }

    /// <summary>违规消息（人类可读）</summary>
    public required string Message { get; init; }

    /// <summary>严重程度</summary>
    public required RuleSeverity Severity { get; init; }

    /// <summary>源文件位置（可为 null，表示无位置信息）</summary>
    public SourceLocation? Location { get; init; }

    /// <summary>相关联的 JSON Path（用于映射回 AST 节点）</summary>
    public string? JsonPath { get; init; }

    /// <summary>建议修复说明（可选）</summary>
    public string? FixSuggestion { get; init; }
}
```

### 4.4 YamlAstNode 与 SourceLocation 模型

```csharp
/// <summary>
/// 带源位置信息的 YAML AST 节点（包装 YamlDotNet 解析结果）
/// </summary>
public sealed class YamlAstNode
{
    /// <summary>YAML 节点类型：Scalar / Sequence / Mapping</summary>
    public required YamlNodeKind Kind { get; init; }

    /// <summary>标量值（当 Kind == Scalar 时有效）</summary>
    public ReadOnlyMemory<char> ScalarValue { get; init; }

    /// <summary>子节点（Sequence 的元素，或 Mapping 的键值对）</summary>
    public IReadOnlyList<YamlAstNode> Children { get; init; } = [];

    /// <summary>键节点（仅 Mapping 的值节点持有，指向对应的键节点）</summary>
    public YamlAstNode? KeyNode { get; init; }

    /// <summary>源文件位置</summary>
    public required SourceLocation Location { get; init; }
}

/// <summary>源文件精确位置（行列从 1 开始）</summary>
public readonly record struct SourceLocation(
    string FilePath,
    int Line,
    int Column,
    int EndLine,
    int EndColumn);

public enum YamlNodeKind { Scalar, Sequence, Mapping }
```

### 4.5 JsonPath → SourceLocation 映射策略

SchemaBridge 在将 AST 转为 `JsonNode` 时，同步维护一张映射表：

```csharp
/// <summary>
/// JSON Path 到 YAML 源位置的映射表。
/// 在 SchemaBridge 执行 AST → JsonNode 转换时填充。
/// 用于将 JsonSchema.Net 的验证错误（含 JsonPath）映射回 YAML 源行列。
/// </summary>
public interface IJsonPathLocationMap
{
    /// <summary>尝试获取给定 JSON Path 对应的 YAML 源位置</summary>
    bool TryGetLocation(string jsonPath, out SourceLocation location);

    /// <summary>注册映射关系（仅 SchemaBridge 内部使用）</summary>
    void Register(string jsonPath, SourceLocation location);
}
```

---

## 5. 验证流水线（阶段与失败策略）

### 5.1 阶段概览

```
阶段 0 ──► 语法 & AST 构建
阶段 1 ──► Schema 结构验证          ─── 失败 ──► 退出码 2，终止
阶段 2 ──► 并行 LocalSubgraph 生产
阶段 3 ──► 图合并 + 图论语义校验     ─── 失败 ──► 退出码 3，收集后输出
阶段 4 ──► 预编译规则执行            ─── 失败 ──► 退出码 3，收集后输出
输出   ──► Console / JSON / SARIF
```

### 5.2 阶段 0：语法与 AST 构建

- **输入：** YAML 文件路径（来自 Ingest Channel）
- **处理：** 使用 YamlDotNet `IParser` 解析文件，保留每个节点的行/列位置信息
- **输出：** `YamlAstNode`（根节点）+ `IJsonPathLocationMap` 实例
- **错误处理：** YAML 语法错误产生 `ValidationViolation`（Severity = Error），该文件跳过后续阶段，其他文件继续处理
- **并行度：** `MaxParallelism`（默认 `Environment.ProcessorCount`）

### 5.3 阶段 1：AST → JSON Schema 验证

- **输入：** `YamlAstNode` 根节点 + `IJsonPathLocationMap`
- **处理：** SchemaBridge 将 AST 转为 `JsonNode`，调用 `JsonSchema.Net` 验证
- **失败策略：** **任意文件** Schema 验证失败 → 立即终止管道，输出所有已收集的 Schema 错误，以**退出码 2** 退出
- **位置映射：** 利用 `IJsonPathLocationMap` 将 Schema 错误的 JSON Path 映射回 YAML 源行列
- **输出：** 验证通过的 `JsonNode` 列表

### 5.4 阶段 2：并行 LocalSubgraph 生产

- **输入：** 验证通过的 `JsonNode` 列表
- **处理：** 每个文档由独立 Task 解析为 `LocalSubgraph`（包含本地节点与边，不含跨文件引用解析）
- **并行模型：** Producer → `Channel<JsonNode>` → Consumer Pool（`MaxParallelism` 个 Consumer Task）
- **输出：** `IReadOnlyList<LocalSubgraph>`

### 5.5 阶段 3：图合并与图论语义校验

**两阶段提交合并：**

```
收集阶段（无锁）：
  └─ 每个 LocalSubgraph 投入共享队列（ConcurrentQueue）

提交阶段（单次原子写入）：
  └─ 从队列批量读取，构建不可变 OntologyGraph
```

**图论语义校验（在 `OntologyGraph` 上执行）：**

| 检验项 | 算法 | 说明 |
|--------|------|------|
| 循环继承检测 | DFS + 颜色标记 | 检测类继承图中的有向环 |
| 互斥约束检测 | 集合相交检查 | 检测同一实体上互斥属性共存 |
| 域/值域检测 | 关系端点类型校验 | 验证关系的 domain/range 约束 |
| 孤立节点检测 | 度数检查 | 标记无任何关系的孤立实例（Warning 级别） |

**失败策略：** 收集所有语义违规，汇总后输出，以**退出码 3** 退出（若有 Error 级别违规）。

### 5.6 阶段 4：预编译规则执行

- **输入：** `OntologyGraph`（只读）+ `IRuleExecutionContext`
- **规则加载：** 扫描 `RulesDirectory`，通过 `AssemblyLoadContext` 加载各 .dll，反射查找 `IOntologyRule` 实现
- **执行：** 所有规则并行执行（`Task.WhenAll`），各规则通过 `IAsyncEnumerable<ValidationViolation>` 流式返回违规
- **I/O 控制：** `IRuleExecutionContext` 根据 `AllowRuleIo` 标志与白名单决定是否开放网络/文件访问
- **超时：** 每条规则执行有独立超时（默认 30 秒，可通过 `--rule-timeout` 配置）
- **失败策略：** 规则抛出未处理异常 → 记录 Warning 级别违规（不中断其他规则执行）

### 5.7 退出码定义

| 退出码 | 含义 |
|--------|------|
| `0` | 验证通过，无违规 |
| `1` | 基础设施错误（文件未找到、配置错误、运行时异常等） |
| `2` | 语法/Schema 验证失败（阶段 0 或阶段 1 有 Error 级别违规） |
| `3` | 语义验证失败（阶段 3 或阶段 4 有 Error 级别违规） |

> 当同时存在多种错误时，取最高严重退出码（优先级：2 > 3 > 1 > 0，实际上 2 终止管道所以不会与 3 共存）。

---

## 6. 外部本体抓取与缓存策略

### 6.1 FetchCache 设计

FetchCache 模块负责抓取外部 RDF/Turtle/OWL 本体文件，并在本地 SQLite 中缓存，以支持：
- 减少重复 HTTP 请求（利用 ETag / Last-Modified 条件请求）
- 离线模式（CI 环境中强制只读缓存）
- 跨验证运行共享缓存

**SQLite 缓存表结构（概念）：**

```sql
CREATE TABLE fetch_cache (
    uri          TEXT PRIMARY KEY,
    etag         TEXT,
    last_modified TEXT,
    content      BLOB NOT NULL,
    format       TEXT NOT NULL,  -- 'turtle', 'rdf-xml', 'json-ld', etc.
    cached_at    TEXT NOT NULL,
    expires_at   TEXT            -- NULL 表示永不过期（仅离线模式使用）
);
```

### 6.2 HTTP 弹性策略（Polly）

```
重试策略：指数退避 + 抖动
  初始延迟：500ms
  最大重试：3 次
  延迟公式：delay = min(2^attempt × 500ms + jitter, 30s)
  触发条件：HTTP 429、5xx、网络超时

熔断器：
  连续失败 5 次后断路
  半开等待：60 秒
```

### 6.3 离线模式行为

当 `--offline` 标志启用时：
- FetchCache **拒绝** 所有 HTTP 请求（抛出 `OfflineModeException`）
- 强制从 SQLite 缓存读取所有外部本体
- 缓存未命中时产生 `ValidationViolation`（Severity = Warning，提示需联网更新缓存）

### 6.4 dotNetRDF 集成

外部 RDF 本体通过 dotNetRDF 解析，映射为内部 `OntologyEntity` 模型：

```
RDF Triple (Subject, Predicate, Object)
    ↓ dotNetRDF IGraph
    ↓ OWL/RDFS 语义提取
    ↓ OntologyEntity { Id, Types, Properties, Relations }
    ↓ 合并入 LocalSubgraph（作为外部引用节点）
```

---

## 7. 可观测性、报告与 CI 集成

### 7.1 Serilog 日志配置

| 日志级别 | 使用场景 |
|---------|---------|
| `Verbose` | AST 节点级别的调试信息（默认关闭） |
| `Debug` | 规则执行入口/出口、图合并步骤 |
| `Information` | 文件处理进度、各阶段开始/完成 |
| `Warning` | 孤立节点、规则 I/O 受限、缓存未命中 |
| `Error` | Schema 验证失败、语义违规、规则执行异常 |
| `Fatal` | 基础设施错误、无法恢复的异常 |

结构化日志输出支持：
- 控制台（彩色 `AnsiConsoleTheme`，开发环境）
- JSON 文件（CI 环境，支持 ELK/Splunk 接入）
- OpenTelemetry Exporter（`Serilog.Sinks.OpenTelemetry`）

### 7.2 指标（Metrics）

使用 `System.Diagnostics.Metrics`（.NET 内置）暴露以下指标：

| 指标名称 | 类型 | 说明 |
|---------|------|------|
| `ontology.files.processed` | Counter | 已处理文件数 |
| `ontology.violations.total` | Counter | 违规总数（按 Severity 分维度） |
| `ontology.graph.nodes` | Gauge | 全局图节点数 |
| `ontology.graph.edges` | Gauge | 全局图边数 |
| `ontology.rules.execution_time` | Histogram | 规则执行耗时（毫秒） |
| `ontology.fetch.cache_hits` | Counter | FetchCache 命中次数 |

### 7.3 SARIF 输出策略

SARIF 通过 `Microsoft.CodeAnalysis.Sarif` SDK 生成，遵循 SARIF 2.1.0 规范。

**ValidationViolation → SARIF Result 映射：**

```csharp
// 伪代码示意
var result = new Result
{
    RuleId = violation.RuleId,
    Message = new Message { Text = violation.Message },
    Level = violation.Severity switch
    {
        RuleSeverity.Error   => FailureLevel.Error,
        RuleSeverity.Warning => FailureLevel.Warning,
        RuleSeverity.Info    => FailureLevel.Note,
        _ => FailureLevel.None
    },
    Locations =
    [
        new Location
        {
            PhysicalLocation = new PhysicalLocation
            {
                ArtifactLocation = new ArtifactLocation
                {
                    Uri = new Uri(violation.Location!.Value.FilePath, UriKind.Relative)
                },
                Region = new Region
                {
                    StartLine   = violation.Location!.Value.Line,
                    StartColumn = violation.Location!.Value.Column,
                    EndLine     = violation.Location!.Value.EndLine,
                    EndColumn   = violation.Location!.Value.EndColumn,
                }
            }
        }
    ]
};
```

### 7.4 CI 集成（GitHub Actions）

```yaml
# .github/workflows/ontology-validate.yml（示意）
- name: Run ontology validator
  run: |
    ontology validate ./ontology \
      --output sarif \
      --sarif-output results.sarif \
      --no-rule-io

- name: Upload SARIF to GitHub Code Scanning
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: results.sarif
    category: ontology-validation
```

上传 SARIF 后，GitHub 将在 PR 的变更行旁边显示行内注释，实现"diff 内可见的验证错误"体验。

---

## 8. 安全性与运行时边界

### 8.1 规则 I/O 风险分析

允许预编译规则执行 I/O 带来以下风险：

| 风险 | 描述 | 严重程度 |
|------|------|---------|
| **数据泄露** | 规则将本体数据发送至外部服务器 | 高 |
| **供应链攻击** | 恶意 NuGet 包中的规则窃取 CI 机密 | 高 |
| **资源耗尽** | 规则发起大量 HTTP 请求导致速率限制或 IP 封禁 | 中 |
| **时间攻击** | 规则通过 DNS timing 侧信道泄露信息 | 低 |
| **文件系统写入** | 规则修改或删除本地文件 | 高 |

### 8.2 缓解措施

| 措施 | 实现方式 |
|------|---------|
| **默认禁用** | `AllowRuleIo = false`（默认），CI 中推荐使用 `--no-rule-io` |
| **白名单过滤** | `IRuleExecutionContext` 在允许 I/O 时强制验证域名/路径白名单 |
| **权限声明** | 规则必须在 `RequiredPermissions` 中声明所需权限；运行时拒绝执行未声明权限的 I/O |
| **执行超时** | 每条规则有独立超时（默认 30 秒）；超时后强制取消（`CancellationToken`） |
| **资源限制** | 通过 `HttpClient` 的 `MaxResponseContentBufferSize` 和 `Timeout` 限制网络响应体积和时间 |
| **日志审计** | 所有规则 I/O 操作记录到结构化日志（含 URI、响应码、字节数） |
| **CI 沙箱建议** | 在 CI 中以受限网络策略的容器运行验证器（例如：禁用出站网络，仅允许白名单端点） |

### 8.3 规则可信度模型

```
信任级别 1（最低）：仅允许纯图操作，无 I/O
信任级别 2：允许只读文件访问（本地 Schema 文件等）
信任级别 3：允许网络访问（需 --allow-rule-io + 白名单）
信任级别 4（最高，仅内部使用）：完全 I/O 权限
```

建议通过代码签名（Authenticode / NuGet 包签名）验证规则程序集来源，后续里程碑中实现。

---

## 9. 发布策略与 AOT 兼容性

### 9.1 主二进制 AOT 发布

主验证器二进制文件支持 Native AOT 编译：

```xml
<!-- Directory.Build.props -->
<PropertyGroup>
  <PublishAot>true</PublishAot>
  <InvariantGlobalization>true</InvariantGlobalization>
  <TrimmerRootDescriptor>trimmer-roots.xml</TrimmerRootDescriptor>
</PropertyGroup>
```

AOT 兼容性约束：
- 避免 `Type.GetType(string)` 动态类型查找（使用静态引用）
- 避免 `Activator.CreateInstance` 动态实例化（使用工厂模式）
- 反射仅用于规则加载（通过 `[DynamicallyAccessedMembers]` 标注）
- JSON 序列化使用 `System.Text.Json` 源生成（`[JsonSerializable]` 特性）

### 9.2 规则程序集插件机制

规则以 **非 AOT** 的预编译程序集形式分发（.NET IL），通过插件加载机制管理：

```
主二进制（AOT 编译）
    └── AssemblyLoadContext（隔离加载上下文）
            └── 规则程序集 1.dll（.NET IL，非 AOT）
            └── 规则程序集 2.dll（.NET IL，非 AOT）
            └── ...
```

**关键决策：** 主二进制通过 AOT 发布实现"无运行时依赖"的快速启动，而规则程序集作为扩展点保留 JIT 灵活性。二者通过 `IOntologyRule` 接口解耦，版本兼容性通过接口版本化（`[assembly: RuleApiVersion("2.0")]`）管理。

### 9.3 NuGet 包分发策略

| 包名 | 内容 | 分发方式 |
|------|------|---------|
| `Ontology.Cli` | 主验证器二进制 + AOT 可执行 | dotnet tool / GitHub Release |
| `Ontology.Rules.Abstractions` | `IOntologyRule` 等接口定义 | NuGet.org |
| `Ontology.Rules.Core` | 内置核心规则集 | NuGet.org |
| `Ontology.Rules.{Domain}` | 领域特定规则包 | NuGet.org / 私有 Feed |

---

## 10. 后续里程碑与验收标准

### 里程碑 M1：代码 Scaffold（~2 周）

**产出物：**
- [ ] 解决方案结构（`src/Ontology.Cli`、`src/Ontology.Core`、`src/Ontology.Rules.Abstractions`、`tests/`）
- [ ] 接口定义代码文件（`IOntologyRule`、`ValidationOptions`、`ValidationViolation` 等）
- [ ] 项目文件（`.csproj`）配置（.NET 10、AOT、TrimmerRoots）
- [ ] `Directory.Build.props` / `Directory.Packages.props`（集中版本管理）
- [ ] 基础 CI 工作流（`build.yml`：restore → build → test）

**验收标准：**
- `dotnet build` 无错误无警告
- `dotnet test` 骨架测试通过（至少接口可实例化的单元测试）

### 里程碑 M2：核心 PoC（~3 周）

**产出物：**
- [ ] Ingest 模块（FileSystemEnumeration + Channel）
- [ ] Parser 模块（YamlDotNet → YamlAstNode，带位置信息）
- [ ] SchemaBridge（AST → JsonNode → JsonSchema.Net 验证）
- [ ] 验证管道阶段 0–1 端到端集成测试

**验收标准：**
- 能正确解析现有 `docs/ONTOLOGY_RFC.md` 中的示例 YAML
- Schema 验证错误能映射到正确的 YAML 源行列（±1 行精度）
- 退出码 0/2 行为符合规范

### 里程碑 M3：图语义校验（~3 周）

**产出物：**
- [ ] LocalSubgraph 生产者
- [ ] GraphMerger（两阶段提交）
- [ ] OntologyGraph（只读，含记忆化查询）
- [ ] 图论语义校验（循环继承、互斥、域/值域）
- [ ] 验证管道阶段 2–3 集成测试

**验收标准：**
- 循环继承能被正确检测并定位到源文件
- 两阶段合并性能测试：1000 个文件 < 5 秒（8 核机器）

### 里程碑 M4：规则宿主（~2 周）

**产出物：**
- [ ] Rules 宿主（AssemblyLoadContext 加载 + IOntologyRule 执行）
- [ ] IRuleExecutionContext 实现（含 I/O 白名单控制）
- [ ] 内置规则示例（`NamespaceConsistencyRule`、`OrphanNodeRule`）
- [ ] 规则 I/O 沙箱测试

**验收标准：**
- `--no-rule-io` 模式下规则无法发出 HTTP 请求（单元测试验证）
- 规则执行超时后进程正常退出（不挂起）

### 里程碑 M5：SARIF 报告与 CI 集成（~2 周）

**产出物：**
- [ ] Reporting 模块（Console/JSON/SARIF 三种格式）
- [ ] SARIF 输出（含行列信息）集成测试
- [ ] GitHub Actions 示例工作流（`ontology-validate.yml`）
- [ ] SARIF 示例输出文件（用于文档）

**验收标准：**
- SARIF 文件通过 `sarif-tools` 语法校验
- 上传至 GitHub Code Scanning 后能在 PR 中显示行内注释

### 里程碑 M6：FetchCache 与外部本体（~2 周）

**产出物：**
- [ ] FetchCache 实现（IHttpClientFactory + Polly + SQLite）
- [ ] 离线模式实现与测试
- [ ] dotNetRDF 集成（RDF/Turtle → OntologyEntity）
- [ ] ETag/Last-Modified 条件请求测试

**验收标准：**
- 离线模式下无任何 HTTP 请求发出（Mock HttpClient 验证）
- 缓存命中率指标正确暴露

### 里程碑 M7：LSP 服务端（~4 周）

**产出物：**
- [ ] Language Server Protocol 实现（`textDocument/diagnostic`、`textDocument/hover`）
- [ ] VS Code 扩展（基础版，激活 LSP）
- [ ] LSP 与验证管道集成

**验收标准：**
- 在 VS Code 中打开 YAML 文件，Schema 错误实时显示在编辑器中

### 里程碑 M8：AI 集成（~4 周）

**产出物：**
- [ ] OpenAI / Azure OpenAI 接入（用于语义推理辅助）
- [ ] 自然语言查询接口（`ontology search "List SREs supporting Tetris"`）
- [ ] 与 `OntologyGraph` 的集成

**验收标准：**
- 自然语言查询能正确转换为图遍历查询并返回结果
- AI 功能可通过 `--no-ai` 标志完全禁用

---

## 附录 A：项目目录结构（预期 Scaffold）

```
ontology/
├── src/
│   ├── Ontology.Cli/              # CLI 入口点、DI 配置
│   ├── Ontology.Core/             # Parser、SchemaBridge、Graph、Pipeline
│   │   ├── Ingest/
│   │   ├── Parser/
│   │   ├── SchemaBridge/
│   │   ├── Graph/
│   │   └── Reporting/
│   ├── Ontology.Rules.Abstractions/  # IOntologyRule 等接口（无依赖）
│   └── Ontology.Rules.Core/          # 内置规则实现
├── tests/
│   ├── Ontology.Core.Tests/
│   └── Ontology.Rules.Tests/
├── docs/
│   ├── ONTOLOGY_RFC.md
│   └── adr/                       # 架构决策记录（ADR）
├── .github/
│   └── workflows/
│       ├── build.yml
│       └── ontology-validate.yml
├── ARCHITECTURE.md                # 本文档
├── README.md
└── Directory.Build.props
```

---

## 附录 B：关键参考资料

- [SARIF 2.1.0 规范](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html)
- [JsonSchema.Net 文档](https://json-everything.net/json-schema/)
- [YamlDotNet 文档](https://github.com/aaubry/YamlDotNet)
- [System.CommandLine 文档](https://learn.microsoft.com/dotnet/standard/commandline/)
- [.NET Native AOT 文档](https://learn.microsoft.com/dotnet/core/deploying/native-aot/)
- [Polly 文档](https://www.pollydocs.org/)
- [dotNetRDF 文档](https://dotnetrdf.org/)
- [ONTOLOGY_RFC.md](docs/ONTOLOGY_RFC.md)（本项目 YAML 规范）
