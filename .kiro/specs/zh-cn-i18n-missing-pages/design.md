# 设计文档：zh-CN i18n 缺失页面补全

## 概述

本设计为 OpenClaw Control UI 仪表板中 7 个尚未接入 i18n 系统的页面（Agents、Channels、Instances、Sessions、Skills、Nodes、Usage）补全 zh-CN 翻译。

当前 i18n 系统已在 Overview、Chat、Cron Jobs 页面中成功运行，使用 `t()` 函数从 locale 文件中读取翻译字符串，并在 locale 缺少某个键时自动回退到英文。本设计遵循已有模式，将硬编码英文字符串替换为 `t()` 调用，并在 `en.ts` 和 `zh-CN.ts` 中添加对应的翻译键。

### 设计决策

1. **命名空间策略**：每个页面使用独立的顶层命名空间（`agents`、`channels`、`instances`、`sessions`、`skills`、`nodes`、`usage`），与已有的 `overview`、`chat`、`cron` 命名空间保持一致。
2. **复用 `common` 命名空间**：跨页面共享的通用文本（如 "Refresh"、"Loading…"、"n/a"）已存在于 `common` 命名空间中，直接复用，不重复定义。
3. **参数化翻译**：动态文本使用 `{param}` 占位符语法，与现有 `t()` 函数的 `params` 参数机制一致。
4. **不翻译技术标识符**：CSS 类名、HTML 属性值、变量名、agent ID 等技术标识符保持原样。
5. **其他 locale 文件不修改**：新增键仅添加到 `en.ts` 和 `zh-CN.ts`，其他 locale 文件（de、es、pt-BR、zh-TW）通过现有回退机制自动显示英文。

## 架构

本特性不引入新的架构组件，完全在现有 i18n 架构内工作：

```mermaid
graph LR
    A[View 文件] -->|t 调用| B[I18nManager]
    B -->|查找当前 locale| C{locale 文件}
    C -->|zh-CN| D[zh-CN.ts]
    C -->|en| E[en.ts]
    C -->|缺失键| E
    D -->|返回中文| B
    E -->|返回英文| B
    B -->|返回翻译文本| A
```

### 变更范围

修改的文件分为两类：

**Locale 文件（新增翻译键）：**

- `ui/src/i18n/locales/en.ts` — 新增 7 个顶层命名空间
- `ui/src/i18n/locales/zh-CN.ts` — 新增对应的中文翻译

**View 文件（替换硬编码字符串为 `t()` 调用）：**

- `ui/src/ui/views/agents.ts`
- `ui/src/ui/views/agents-panels-status-files.ts`
- `ui/src/ui/views/channels.ts`
- `ui/src/ui/views/instances.ts`
- `ui/src/ui/views/sessions.ts`
- `ui/src/ui/views/skills.ts`
- `ui/src/ui/views/nodes.ts`
- `ui/src/ui/views/usage.ts`
- `ui/src/ui/views/usage-render-overview.ts`（如包含硬编码字符串）

## 组件与接口

### 现有 i18n 接口（无需修改）

```typescript
// ui/src/i18n/lib/translate.ts
export const t = (key: string, params?: Record<string, string>) => i18n.t(key, params);
```

### TranslationMap 类型（无需修改）

```typescript
// ui/src/i18n/lib/types.ts
export type TranslationMap = { [key: string]: string | TranslationMap };
```

### View 文件导入模式

每个需要翻译的 view 文件需添加 `t` 函数导入：

```typescript
import { t } from "../../i18n/index.ts";
```

### 翻译键调用模式

```typescript
// 简单文本
t("agents.sidebar.title"); // → "代理" (zh-CN) 或 "Agents" (en)

// 带参数的动态文本
t("agents.sidebar.configured", { count: String(agents.length) }); // → "3 个已配置。"
```

## 数据模型

### 翻译键结构

每个页面的翻译键组织为嵌套对象，按 UI 区域分组。以下是各页面的键结构设计：

#### agents 命名空间

```typescript
agents: {
  sidebar: {
    title: string,           // "Agents"
    configured: string,      // "{count} configured."
    noAgents: string,        // "No agents found."
  },
  detail: {
    selectTitle: string,     // "Select an agent"
    selectSub: string,       // "Pick an agent to inspect its workspace and tools."
    defaultSubtitle: string, // "Agent workspace and routing."
  },
  tabs: {
    overview: string,        // "Overview"
    files: string,           // "Files"
    tools: string,           // "Tools"
    skills: string,          // "Skills"
    channels: string,        // "Channels"
    cronJobs: string,        // "Cron Jobs"
  },
  overview: {
    title: string,           // "Overview"
    subtitle: string,        // "Workspace paths and identity metadata."
    workspace: string,       // "Workspace"
    primaryModel: string,    // "Primary Model"
    identityName: string,    // "Identity Name"
    identityEmoji: string,   // "Identity Emoji"
    default: string,         // "Default"
    skillsFilter: string,    // "Skills Filter"
    selected: string,        // "{count} selected"
    allSkills: string,       // "all skills"
    modelSelection: string,  // "Model Selection"
    primaryModelLabel: string, // "Primary model"
    primaryModelDefault: string, // "Primary model (default)"
    inheritDefault: string,  // "Inherit default"
    inheritDefaultWith: string, // "Inherit default ({model})"
    fallbacks: string,       // "Fallbacks (comma-separated)"
    reloadConfig: string,    // "Reload Config"
    saving: string,          // "Saving…"
    save: string,            // "Save"
  },
  context: {
    title: string,           // "Agent Context"
  },
  channels: {
    title: string,           // "Channels"
    subtitle: string,        // "Gateway-wide channel status snapshot."
    lastRefresh: string,     // "Last refresh: {time}"
    noChannels: string,      // "No channels found."
    loadHint: string,        // "Load channels to see live status."
    connected: string,       // "{count}/{total} connected"
    noAccounts: string,      // "no accounts"
    configured: string,      // "{count} configured"
    notConfigured: string,   // "not configured"
    enabled: string,         // "{count} enabled"
    disabled: string,        // "disabled"
  },
  cron: {
    schedulerTitle: string,  // "Scheduler"
    schedulerSub: string,    // "Gateway cron status."
    enabled: string,         // "Enabled"
    jobs: string,            // "Jobs"
    nextWake: string,        // "Next wake"
    agentJobsTitle: string,  // "Agent Cron Jobs"
    agentJobsSub: string,    // "Scheduled jobs targeting this agent."
    noJobs: string,          // "No jobs assigned."
    workspaceSub: string,    // "Workspace and scheduling targets."
    contextSub: string,      // "Workspace, identity, and model configuration."
  },
  files: {
    title: string,           // "Core Files"
    subtitle: string,        // "Bootstrap persona, identity, and tool guidance."
    workspace: string,       // "Workspace: {path}"
    loadHint: string,        // "Load the agent workspace files to edit core instructions."
    noFiles: string,         // "No files found."
    selectFile: string,      // "Select a file to edit."
    missingHint: string,     // "This file is missing. Saving will create it in the agent workspace."
    content: string,         // "Content"
    reset: string,           // "Reset"
  },
}
```

#### channels 命名空间

```typescript
channels: {
  status: {
    subtitle: string,        // "Channel status and configuration."
    running: string,         // "Running"
    configured: string,      // "Configured"
    connected: string,       // "Connected"
    lastInbound: string,     // "Last inbound"
  },
  health: {
    title: string,           // "Channel health"
    subtitle: string,        // "Channel status snapshots from the gateway."
    noSnapshot: string,      // "No snapshot yet."
  },
  values: {
    yes: string,             // "Yes"
    no: string,              // "No"
    na: string,              // "n/a"
    active: string,          // "Active"
  },
}
```

#### instances 命名空间

```typescript
instances: {
  title: string,             // "Connected Instances"
  subtitle: string,          // "Presence beacons from the gateway and clients."
  noInstances: string,       // "No instances reported yet."
  lastInput: string,         // "Last input"
  reason: string,            // "Reason"
  unknownHost: string,       // "unknown host"
  scopes: string,            // "{count} scopes"
  scopesList: string,        // "scopes: {list}"
}
```

#### sessions 命名空间

```typescript
sessions: {
  title: string,             // "Sessions"
  subtitle: string,          // "Active session keys and per-session overrides."
  filters: {
    activeMinutes: string,   // "Active within (minutes)"
    limit: string,           // "Limit"
    includeGlobal: string,   // "Include global"
    includeUnknown: string,  // "Include unknown"
  },
  table: {
    key: string,             // "Key"
    label: string,           // "Label"
    kind: string,            // "Kind"
    updated: string,         // "Updated"
    tokens: string,          // "Tokens"
    thinking: string,        // "Thinking"
    verbose: string,         // "Verbose"
    reasoning: string,       // "Reasoning"
    actions: string,         // "Actions"
    inherit: string,         // "inherit"
    delete: string,          // "Delete"
  },
  noSessions: string,        // "No sessions found."
}
```

#### skills 命名空间

```typescript
skills: {
  title: string,             // "Skills"
  subtitle: string,          // "Bundled, managed, and workspace skills."
  filter: string,            // "Filter"
  searchPlaceholder: string, // "Search skills"
  shown: string,             // "{count} shown"
  noSkills: string,          // "No skills found."
  enable: string,            // "Enable"
  disable: string,           // "Disable"
  installing: string,        // "Installing…"
  missing: string,           // "Missing: {items}"
  reason: string,            // "Reason: {items}"
  apiKey: string,            // "API key"
  saveKey: string,           // "Save key"
}
```

#### nodes 命名空间

```typescript
nodes: {
  title: string,             // "Nodes"
  subtitle: string,          // "Paired devices and live links."
  noNodes: string,           // "No nodes found."
  devices: {
    title: string,           // "Devices"
    subtitle: string,        // "Pairing requests + role tokens."
    pending: string,         // "Pending"
    paired: string,          // "Paired"
    noPaired: string,        // "No paired devices."
    approve: string,         // "Approve"
    reject: string,          // "Reject"
    role: string,            // "role: {role}"
    requested: string,       // "requested {time}"
    roles: string,           // "roles: {list}"
    scopes: string,          // "scopes: {list}"
    tokens: string,          // "Tokens"
    tokensNone: string,      // "Tokens: none"
    rotate: string,          // "Rotate"
    revoke: string,          // "Revoke"
  },
  bindings: {
    title: string,           // "Exec node binding"
    subtitle: string,        // "Pin agents to a specific node when using exec host=node."
    loadHint: string,        // "Load config to edit bindings."
    loadConfig: string,      // "Load config"
    defaultTitle: string,    // "Default binding"
    defaultSub: string,      // "Used when agents do not override a node binding."
    node: string,            // "Node"
    anyNode: string,         // "Any node"
    useDefault: string,      // "Use default"
    binding: string,         // "Binding"
    noRunNodes: string,      // "No nodes with system.run available."
    noAgents: string,        // "No agents found."
    rawModeHint: string,     // "Switch the Config tab to Form mode to edit bindings here."
  },
}
```

#### usage 命名空间

```typescript
usage: {
  title: string,             // "Usage"
  subtitle: string,          // "See where tokens go, when sessions spike, and what drives cost."
  filters: {
    title: string,           // "Filters"
    loading: string,         // "Loading"
    refresh: string,         // "Refresh"
    pin: string,             // "Pin"
    pinned: string,          // "Pinned"
    export: string,          // "Export ▾"
    emptyHint: string,       // "Select a date range and click Refresh to load usage."
  },
  query: {
    placeholder: string,     // "Filter sessions (e.g. key:agent:main:cron* ...)"
    filterButton: string,    // "Filter (client-side)"
    clear: string,           // "Clear"
    matchCount: string,      // "{count} of {total} sessions match"
    totalCount: string,      // "{count} sessions in range"
    tip: string,             // "Tip: use filters or click bars to filter days."
  },
  filterSelect: {
    agent: string,           // "Agent"
    channel: string,         // "Channel"
    provider: string,        // "Provider"
    model: string,           // "Model"
    tool: string,            // "Tool"
    selectAll: string,       // "Select All"
    clear: string,           // "Clear"
    all: string,             // "All"
  },
  chart: {
    tokens: string,          // "Tokens"
    cost: string,            // "Cost"
    local: string,           // "Local"
    utc: string,             // "UTC"
  },
  presets: {
    today: string,           // "Today"
    sevenDays: string,       // "7d"
    thirtyDays: string,      // "30d"
  },
  exportMenu: {
    sessionsCsv: string,     // "Sessions CSV"
    dailyCsv: string,        // "Daily CSV"
    json: string,            // "JSON"
  },
  warnings: {
    sessionsLimit: string,   // "Showing first 1,000 sessions. Narrow date range for complete results."
  },
}
```

## 正确性属性

_属性是在系统所有有效执行中都应成立的特征或行为——本质上是关于系统应该做什么的形式化陈述。属性是人类可读规范与机器可验证正确性保证之间的桥梁。_

通过对需求文档中所有验收标准的分析，我们识别出以下可测试属性。需求 1-7 中的各页面翻译键存在性和 zh-CN 对应性具有高度冗余性，可合并为统一的结构性属性。需求 8 中的代码结构要求（硬编码字符串替换、导入路径）属于静态分析范畴，不适合属性测试。

### Property 1: Locale 键结构对等性

_For any_ 翻译键路径（key path）存在于 `en.ts` 的新增命名空间（`agents`、`channels`、`instances`、`sessions`、`skills`、`nodes`、`usage`）中，`zh-CN.ts` 中应存在相同路径的键，且其值为非空字符串。

**Validates: Requirements 1.10, 1.11, 2.4, 2.5, 3.4, 3.5, 4.6, 4.7, 5.5, 5.6, 6.7, 6.8, 7.9, 7.10, 8.1, 8.2**

### Property 2: 参数占位符替换

_For any_ 包含 `{param}` 占位符的翻译值，调用 `t(key, params)` 时传入对应的参数对象，返回的字符串中所有占位符应被替换为实际参数值，且不包含未替换的 `{param}` 模式。

**Validates: Requirements 8.3**

### Property 3: 缺失键回退到英文

_For any_ 存在于 `en.ts` 中但不存在于某个非英文 locale 文件中的翻译键，当使用该 locale 调用 `t(key)` 时，应返回 `en.ts` 中的英文值，而非键路径本身。

**Validates: Requirements 9.1, 9.2**

### Property 4: 现有翻译不变性

_For any_ 在变更前已存在于 `en.ts` 和 `zh-CN.ts` 中的翻译键，变更后其翻译值应保持不变。

**Validates: Requirements 9.2**

## 错误处理

本特性的错误处理完全依赖现有 i18n 系统的机制：

1. **键不存在**：`I18nManager.t()` 在当前 locale 和英文 locale 中均找不到键时，返回键路径字符串本身（如 `"agents.sidebar.title"`）。这是现有行为，无需修改。
2. **参数缺失**：当 `t()` 调用中缺少某个占位符对应的参数时，保留原始占位符文本（如 `{count}`）。这是现有行为。
3. **Locale 加载失败**：`I18nManager.setLocale()` 在加载 locale 文件失败时会 `console.error` 并保持当前 locale 不变。这是现有行为。

无需新增错误处理逻辑。

## 测试策略

### 属性测试（Property-Based Testing）

使用 `fast-check` 库配合 Vitest 进行属性测试，每个属性测试至少运行 100 次迭代。

**测试文件**：`ui/src/i18n/locales/i18n-missing-pages.test.ts`

每个属性测试需通过注释引用设计文档中的属性编号：

```typescript
// Feature: zh-cn-i18n-missing-pages, Property 1: Locale 键结构对等性
```

**Property 1 实现思路**：

- 从 `en.ts` 导出对象中提取所有新增命名空间的叶子键路径
- 使用 `fc.constantFrom()` 从这些键路径中随机选取
- 验证 `zh-CN.ts` 中对应路径存在且值为非空字符串

**Property 2 实现思路**：

- 收集所有包含 `{param}` 占位符的翻译值
- 使用 `fc.dictionary()` 生成随机参数对象
- 调用 `t(key, params)` 并验证返回值中不包含 `{paramName}` 模式

**Property 3 实现思路**：

- 从 `en.ts` 中选取新增命名空间的键
- 模拟一个缺少这些键的 locale
- 验证 `t()` 返回英文值而非键路径

**Property 4 实现思路**：

- 快照变更前 `en.ts` 和 `zh-CN.ts` 中已有键的值
- 验证变更后这些值未被修改

### 单元测试

**测试文件**：与属性测试同文件

单元测试覆盖以下场景：

- 每个新增命名空间在 `en.ts` 中存在（示例测试）
- `zh-CN.ts` 中 `agents` 命名空间的几个关键翻译值正确（示例测试）
- 带参数的翻译键（如 `agents.sidebar.configured`）在传入 `{count: "3"}` 时返回正确的中文字符串（边界情况）
- 空参数对象不会导致崩溃（边界情况）
