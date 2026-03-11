# 需求文档

## 简介

OpenClaw Control UI 仪表板已有 i18n 国际化系统，使用 `t()` 函数从 locale 文件中读取翻译字符串。目前仅 Overview、Chat、Cron Jobs 三个页面完成了 zh-CN 翻译，其余页面（Agents、Channels、Instances、Sessions、Skills、Nodes、Usage）的视图文件中仍存在大量硬编码英文字符串，未接入 i18n 系统。

本需求旨在为所有缺失页面补全 zh-CN 翻译，使中文用户获得完整的本地化体验。

## 术语表

- **Control_UI**: OpenClaw 的 Web 控制面板，基于 Lit Web Components 构建，位于 `ui/` 目录
- **i18n_System**: 国际化系统，包含 `t()` 翻译函数、`TranslationMap` 类型定义、locale 文件和 `I18nManager` 管理器
- **Locale_File**: 位于 `ui/src/i18n/locales/` 的翻译文件（如 `en.ts`、`zh-CN.ts`），导出 `TranslationMap` 对象
- **Translation_Key**: 用于 `t()` 函数的点分隔路径字符串（如 `"agents.sidebar.title"`）
- **View_File**: 位于 `ui/src/ui/views/` 的 Lit 模板渲染文件，包含页面 UI 逻辑
- **Hardcoded_String**: 直接写在 View_File 模板中的英文文本，未通过 `t()` 函数引用

## 需求

### 需求 1：Agents 页面 i18n 覆盖

**用户故事：** 作为中文用户，我希望 Agents 页面的所有界面文本显示为中文，以便我能流畅地管理代理配置。

#### 验收标准

1. WHEN Agents 页面渲染时，THE i18n_System SHALL 通过 Translation_Key 提供所有 UI 文本，包括侧边栏标题（"Agents"）、副标题（"configured."）、按钮文本（"Refresh"、"Loading…"）
2. WHEN Agents 页面的代理详情面板渲染时，THE i18n_System SHALL 通过 Translation_Key 提供所有标签文本，包括 "Overview"、"Files"、"Tools"、"Skills"、"Channels"、"Cron Jobs" 选项卡
3. WHEN Agents 概览面板渲染时，THE i18n_System SHALL 通过 Translation_Key 提供所有字段标签，包括 "Workspace"、"Primary Model"、"Identity Name"、"Identity Emoji"、"Default"、"Skills Filter"、"Model Selection"、"Fallbacks"
4. WHEN Agents 概览面板的配置操作渲染时，THE i18n_System SHALL 通过 Translation_Key 提供按钮文本 "Reload Config"、"Save"、"Saving…"
5. WHEN 未选择代理时，THE i18n_System SHALL 通过 Translation_Key 提供提示文本 "Select an agent" 和 "Pick an agent to inspect its workspace and tools."
6. WHEN 代理列表为空时，THE i18n_System SHALL 通过 Translation_Key 提供空状态文本 "No agents found."
7. WHEN Agents 文件面板渲染时，THE i18n_System SHALL 通过 Translation_Key 提供标题 "Core Files"、副标题、按钮文本（"Reset"、"Save"、"Saving…"）和提示文本
8. WHEN Agents 频道面板渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Agent Context"、"Channels"、"Last refresh" 等标签文本
9. WHEN Agents 定时任务面板渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Scheduler"、"Agent Cron Jobs"、"Enabled"、"Jobs"、"Next wake" 等标签文本
10. THE Locale_File（en.ts）SHALL 包含 `agents` 命名空间下的所有 Translation_Key 定义
11. THE Locale_File（zh-CN.ts）SHALL 包含与 en.ts 中 `agents` 命名空间完全对应的中文翻译

### 需求 2：Channels 页面 i18n 覆盖

**用户故事：** 作为中文用户，我希望 Channels 页面的所有界面文本显示为中文，以便我能方便地管理频道配置和状态。

#### 验收标准

1. WHEN Channels 页面渲染时，THE i18n_System SHALL 通过 Translation_Key 提供频道卡片中的状态标签，包括 "Channel status and configuration."、"Running"、"Configured"、"Connected"、"Last inbound"
2. WHEN Channels 页面底部健康面板渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Channel health"、"Channel status snapshots from the gateway."、"No snapshot yet." 等文本
3. WHEN 通用频道卡片中的账户列表渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Yes"、"No"、"n/a"、"Active" 等状态值文本
4. THE Locale_File（en.ts）SHALL 包含 `channels` 命名空间下的所有 Translation_Key 定义
5. THE Locale_File（zh-CN.ts）SHALL 包含与 en.ts 中 `channels` 命名空间完全对应的中文翻译

### 需求 3：Instances 页面 i18n 覆盖

**用户故事：** 作为中文用户，我希望 Instances 页面的所有界面文本显示为中文，以便我能清晰地查看已连接实例的状态。

#### 验收标准

1. WHEN Instances 页面渲染时，THE i18n_System SHALL 通过 Translation_Key 提供标题 "Connected Instances"、副标题 "Presence beacons from the gateway and clients."、按钮文本 "Refresh"/"Loading…"
2. WHEN 实例列表为空时，THE i18n_System SHALL 通过 Translation_Key 提供空状态文本 "No instances reported yet."
3. WHEN 实例条目渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Last input"、"Reason"、"unknown host" 等标签文本
4. THE Locale_File（en.ts）SHALL 包含 `instances` 命名空间下的所有 Translation_Key 定义
5. THE Locale_File（zh-CN.ts）SHALL 包含与 en.ts 中 `instances` 命名空间完全对应的中文翻译

### 需求 4：Sessions 页面 i18n 覆盖

**用户故事：** 作为中文用户，我希望 Sessions 页面的所有界面文本显示为中文，以便我能高效地管理会话和调整会话参数。

#### 验收标准

1. WHEN Sessions 页面渲染时，THE i18n_System SHALL 通过 Translation_Key 提供标题 "Sessions"、副标题 "Active session keys and per-session overrides."、按钮文本 "Refresh"/"Loading…"
2. WHEN Sessions 过滤器渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Active within (minutes)"、"Limit"、"Include global"、"Include unknown" 等标签文本
3. WHEN Sessions 表格表头渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Key"、"Label"、"Kind"、"Updated"、"Tokens"、"Thinking"、"Verbose"、"Reasoning"、"Actions" 等列标题
4. WHEN Sessions 表格行渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Delete" 按钮文本和 "inherit" 下拉选项文本
5. WHEN 会话列表为空时，THE i18n_System SHALL 通过 Translation_Key 提供空状态文本 "No sessions found."
6. THE Locale_File（en.ts）SHALL 包含 `sessions` 命名空间下的所有 Translation_Key 定义
7. THE Locale_File（zh-CN.ts）SHALL 包含与 en.ts 中 `sessions` 命名空间完全对应的中文翻译

### 需求 5：Skills 页面 i18n 覆盖

**用户故事：** 作为中文用户，我希望 Skills 页面的所有界面文本显示为中文，以便我能方便地管理技能的启用状态和 API 密钥。

#### 验收标准

1. WHEN Skills 页面渲染时，THE i18n_System SHALL 通过 Translation_Key 提供标题 "Skills"、副标题 "Bundled, managed, and workspace skills."、按钮文本 "Refresh"/"Loading…"
2. WHEN Skills 过滤器渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Filter" 标签、"Search skills" 占位符、"{count} shown" 计数文本
3. WHEN 技能条目渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Enable"/"Disable" 按钮文本、"Missing:"、"Reason:" 标签、"API key" 标签、"Save key" 按钮文本
4. WHEN 技能列表为空时，THE i18n_System SHALL 通过 Translation_Key 提供空状态文本 "No skills found."
5. THE Locale_File（en.ts）SHALL 包含 `skills` 命名空间下的所有 Translation_Key 定义
6. THE Locale_File（zh-CN.ts）SHALL 包含与 en.ts 中 `skills` 命名空间完全对应的中文翻译

### 需求 6：Nodes 页面 i18n 覆盖

**用户故事：** 作为中文用户，我希望 Nodes 页面的所有界面文本显示为中文，以便我能清晰地管理配对设备和节点绑定。

#### 验收标准

1. WHEN Nodes 页面渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Nodes" 标题、"Paired devices and live links." 副标题、按钮文本 "Refresh"/"Loading…"
2. WHEN Devices 面板渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Devices"、"Pairing requests + role tokens."、"Pending"、"Paired"、"No paired devices." 等文本
3. WHEN 待审批设备渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Approve"、"Reject" 按钮文本和 "role:"、"requested" 等标签
4. WHEN 已配对设备渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "roles:"、"scopes:"、"Tokens"、"Tokens: none"、"Rotate"、"Revoke" 等文本
5. WHEN Exec node binding 面板渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Exec node binding"、"Default binding"、"Any node"、"Use default"、"Node"、"Binding"、"Save"/"Saving…" 等文本
6. WHEN 节点列表为空时，THE i18n_System SHALL 通过 Translation_Key 提供空状态文本 "No nodes found."
7. THE Locale_File（en.ts）SHALL 包含 `nodes` 命名空间下的所有 Translation_Key 定义
8. THE Locale_File（zh-CN.ts）SHALL 包含与 en.ts 中 `nodes` 命名空间完全对应的中文翻译

### 需求 7：Usage 页面 i18n 覆盖

**用户故事：** 作为中文用户，我希望 Usage 页面的所有界面文本显示为中文，以便我能直观地监控 API 使用量和成本。

#### 验收标准

1. WHEN Usage 页面头部渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Usage" 标题、副标题 "See where tokens go, when sessions spike, and what drives cost."
2. WHEN Usage 过滤器面板渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Filters"、"Loading"、"Refresh"、"Pin"/"Pinned"、"Export ▾" 等文本
3. WHEN Usage 查询栏渲染时，THE i18n_System SHALL 通过 Translation_Key 提供占位符文本、"Filter (client-side)"、"Clear" 按钮文本、"{count} of {total} sessions match" 等提示
4. WHEN Usage 过滤器下拉菜单渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Agent"、"Channel"、"Provider"、"Model"、"Tool"、"Select All"、"Clear"、"All" 等标签
5. WHEN Usage 图表模式切换渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Tokens"、"Cost"、"Local"、"UTC" 等选项文本
6. WHEN Usage 日期预设按钮渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Today"、"7d"、"30d" 等标签
7. WHEN Usage 导出菜单渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Sessions CSV"、"Daily CSV"、"JSON" 等选项
8. WHEN Usage 会话数量限制提示渲染时，THE i18n_System SHALL 通过 Translation_Key 提供 "Showing first 1,000 sessions. Narrow date range for complete results." 等警告文本
9. THE Locale_File（en.ts）SHALL 包含 `usage` 命名空间下的所有 Translation_Key 定义
10. THE Locale_File（zh-CN.ts）SHALL 包含与 en.ts 中 `usage` 命名空间完全对应的中文翻译

### 需求 8：翻译键结构一致性

**用户故事：** 作为开发者，我希望所有新增的翻译键在 en.ts 和 zh-CN.ts 之间保持结构一致，以便维护和扩展。

#### 验收标准

1. THE Locale_File（en.ts）SHALL 为每个新增页面使用独立的顶层命名空间（如 `agents`、`channels`、`instances`、`sessions`、`skills`、`nodes`、`usage`）
2. THE Locale_File（zh-CN.ts）SHALL 包含与 en.ts 完全相同的键结构，每个英文键都有对应的中文翻译值
3. WHEN View_File 中存在带参数的动态文本时，THE i18n_System SHALL 使用 `{param}` 占位符语法（如 `"{count} configured."`），Translation_Key 的中文翻译 SHALL 保留相同的占位符
4. THE View_File SHALL 将所有用户可见的硬编码英文字符串替换为 `t()` 函数调用，仅保留技术标识符（如 CSS 类名、HTML 属性值、变量名）不做翻译
5. IF 某个 View_File 引入了 `t()` 函数，THEN THE View_File SHALL 从 `"../../i18n/index.ts"` 导入 `t` 函数（路径根据文件位置调整）

### 需求 9：其他 locale 文件兼容性

**用户故事：** 作为使用其他语言的用户，我希望新增翻译键不会破坏现有的 i18n 回退机制，以便我仍能正常使用仪表板。

#### 验收标准

1. WHEN 某个 locale 文件（如 de.ts、es.ts、pt-BR.ts、zh-TW.ts）缺少新增的 Translation_Key 时，THE i18n_System SHALL 回退到 en.ts 中的英文文本
2. THE i18n_System 的回退机制 SHALL 保持现有行为不变，新增的 Translation_Key 不影响已有翻译的加载和显示
