# 实施计划：zh-CN i18n 缺失页面补全

## 概述

按页面逐步为 7 个缺失页面补全 i18n 翻译。每个页面的实施步骤为：在 `en.ts` 和 `zh-CN.ts` 中添加翻译键，然后在对应的 view 文件中将硬编码字符串替换为 `t()` 调用。最后编写属性测试验证翻译键的结构一致性和正确性。

## Tasks

- [x] 1. Agents 页面 i18n
  - [x] 1.1 在 `en.ts` 中添加 `agents` 命名空间的所有翻译键
    - 按设计文档中的 `agents` 数据模型结构，添加 sidebar、detail、tabs、overview、context、channels、cron、files 子命名空间
    - _Requirements: 1.10_
  - [x] 1.2 在 `zh-CN.ts` 中添加 `agents` 命名空间的所有中文翻译
    - 键结构与 `en.ts` 完全对应，所有值为中文
    - _Requirements: 1.11_
  - [x] 1.3 替换 `ui/src/ui/views/agents.ts` 中的硬编码字符串为 `t()` 调用
    - 导入 `t` 函数，替换侧边栏标题、副标题、按钮文本、选项卡标签、概览面板字段标签、空状态提示等
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.8, 1.9, 8.4, 8.5_
  - [x] 1.4 替换 `ui/src/ui/views/agents-panels-status-files.ts` 中的硬编码字符串为 `t()` 调用
    - 导入 `t` 函数，替换文件面板标题、副标题、按钮文本、提示文本
    - _Requirements: 1.7, 8.4, 8.5_

- [x] 2. Channels 页面 i18n
  - [x] 2.1 在 `en.ts` 中添加 `channels` 命名空间的所有翻译键
    - 添加 status、health、values 子命名空间
    - _Requirements: 2.4_
  - [x] 2.2 在 `zh-CN.ts` 中添加 `channels` 命名空间的所有中文翻译
    - _Requirements: 2.5_
  - [x] 2.3 替换 `ui/src/ui/views/channels.ts` 中的硬编码字符串为 `t()` 调用
    - 导入 `t` 函数，替换频道卡片状态标签、健康面板文本、账户列表状态值
    - _Requirements: 2.1, 2.2, 2.3, 8.4, 8.5_

- [x] 3. Instances 页面 i18n
  - [x] 3.1 在 `en.ts` 中添加 `instances` 命名空间的所有翻译键
    - _Requirements: 3.4_
  - [x] 3.2 在 `zh-CN.ts` 中添加 `instances` 命名空间的所有中文翻译
    - _Requirements: 3.5_
  - [x] 3.3 替换 `ui/src/ui/views/instances.ts` 中的硬编码字符串为 `t()` 调用
    - 导入 `t` 函数，替换标题、副标题、按钮文本、空状态文本、实例条目标签
    - _Requirements: 3.1, 3.2, 3.3, 8.4, 8.5_

- [x] 4. Sessions 页面 i18n
  - [x] 4.1 在 `en.ts` 中添加 `sessions` 命名空间的所有翻译键
    - 添加 filters、table 子命名空间
    - _Requirements: 4.6_
  - [x] 4.2 在 `zh-CN.ts` 中添加 `sessions` 命名空间的所有中文翻译
    - _Requirements: 4.7_
  - [x] 4.3 替换 `ui/src/ui/views/sessions.ts` 中的硬编码字符串为 `t()` 调用
    - 导入 `t` 函数，替换标题、副标题、过滤器标签、表格表头、按钮文本、空状态文本
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 8.4, 8.5_

- [x] 5. Checkpoint - 确认前 4 个页面翻译正确
  - Ensure all tests pass, ask the user if questions arise.

- [x] 6. Skills 页面 i18n
  - [x] 6.1 在 `en.ts` 中添加 `skills` 命名空间的所有翻译键
    - _Requirements: 5.5_
  - [x] 6.2 在 `zh-CN.ts` 中添加 `skills` 命名空间的所有中文翻译
    - _Requirements: 5.6_
  - [x] 6.3 替换 `ui/src/ui/views/skills.ts` 中的硬编码字符串为 `t()` 调用
    - 导入 `t` 函数，替换标题、副标题、过滤器标签、技能条目按钮文本、空状态文本
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 8.4, 8.5_

- [x] 7. Nodes 页面 i18n
  - [x] 7.1 在 `en.ts` 中添加 `nodes` 命名空间的所有翻译键
    - 添加 devices、bindings 子命名空间
    - _Requirements: 6.7_
  - [x] 7.2 在 `zh-CN.ts` 中添加 `nodes` 命名空间的所有中文翻译
    - _Requirements: 6.8_
  - [x] 7.3 替换 `ui/src/ui/views/nodes.ts` 中的硬编码字符串为 `t()` 调用
    - 导入 `t` 函数，替换标题、副标题、设备面板文本、绑定面板文本、空状态文本
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 8.4, 8.5_

- [x] 8. Usage 页面 i18n
  - [x] 8.1 在 `en.ts` 中添加 `usage` 命名空间的所有翻译键
    - 添加 filters、query、filterSelect、chart、presets、exportMenu、warnings 子命名空间
    - _Requirements: 7.9_
  - [x] 8.2 在 `zh-CN.ts` 中添加 `usage` 命名空间的所有中文翻译
    - _Requirements: 7.10_
  - [x] 8.3 替换 `ui/src/ui/views/usage.ts` 和 `ui/src/ui/views/usage-render-overview.ts` 中的硬编码字符串为 `t()` 调用
    - 导入 `t` 函数，替换标题、副标题、过滤器面板、查询栏、图表模式、日期预设、导出菜单、警告提示等
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7, 7.8, 8.4, 8.5_

- [x] 9. Checkpoint - 确认所有 7 个页面翻译正确
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 10. 属性测试与单元测试
  - [ ]\* 10.1 编写 Property 1 属性测试：Locale 键结构对等性
    - **Property 1: Locale 键结构对等性**
    - 在 `ui/src/i18n/locales/i18n-missing-pages.test.ts` 中，从 `en.ts` 提取 7 个新增命名空间的所有叶子键路径，使用 `fc.constantFrom()` 随机选取，验证 `zh-CN.ts` 中对应路径存在且值为非空字符串
    - **Validates: Requirements 1.10, 1.11, 2.4, 2.5, 3.4, 3.5, 4.6, 4.7, 5.5, 5.6, 6.7, 6.8, 7.9, 7.10, 8.1, 8.2**
  - [ ]\* 10.2 编写 Property 2 属性测试：参数占位符替换
    - **Property 2: 参数占位符替换**
    - 收集所有包含 `{param}` 占位符的翻译值，使用 `fc.dictionary()` 生成随机参数，验证 `t(key, params)` 返回值中不包含未替换的占位符
    - **Validates: Requirements 8.3**
  - [ ]\* 10.3 编写 Property 3 属性测试：缺失键回退到英文
    - **Property 3: 缺失键回退到英文**
    - 模拟缺少新增键的 locale，验证 `t()` 返回英文值而非键路径
    - **Validates: Requirements 9.1, 9.2**
  - [ ]\* 10.4 编写 Property 4 属性测试：现有翻译不变性
    - **Property 4: 现有翻译不变性**
    - 快照变更前已有键的值，验证变更后这些值未被修改
    - **Validates: Requirements 9.2**
  - [ ]\* 10.5 编写单元测试：翻译键存在性和翻译值正确性
    - 验证每个新增命名空间在 `en.ts` 中存在
    - 验证 `zh-CN.ts` 中关键翻译值正确
    - 验证带参数的翻译键返回正确的中文字符串
    - 验证空参数对象不会导致崩溃
    - _Requirements: 1.1-1.11, 2.1-2.5, 3.1-3.5, 4.1-4.7, 5.1-5.6, 6.1-6.8, 7.1-7.10, 8.3_

- [x] 11. Final checkpoint - 确认所有测试通过
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- 标记 `*` 的任务为可选任务，可跳过以加快 MVP 进度
- 每个任务引用了具体的需求编号以确保可追溯性
- Checkpoint 任务确保增量验证
- 属性测试验证翻译系统的通用正确性属性
- 单元测试验证具体的翻译值和边界情况
