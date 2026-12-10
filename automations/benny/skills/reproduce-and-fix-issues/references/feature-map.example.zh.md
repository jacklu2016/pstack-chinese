# 功能映射示例

映射 Benny 可能复现的每一个面向用户的功能。在驱动应用之前读取相关小节。让这份映射保持在用户视角。在运行时发现内部实现和当前代码路径，而不是在这里把它们固化。

把本文件复制到 `.cursor/automations/benny/` 之外，例如复制到 `.cursor/benny/feature-map.md`，并把 `control.feature_map_path` 设为该副本。包刷新不得覆盖它。

## 每个功能的模板

### `<feature name>`

`<one-line user-visible purpose>`

#### 用户如何到达

- 点击路径：`<screen> -> <menu, tab, or panel> -> <control>`
- 键盘快捷键：`<shortcut or none>`

#### 控制适配器如何驱动它

- `<adapter action>` 配 `<inputs>` 应该 `<visible result>`。
- 重置：`<how the adapter returns to a fresh state>`。

#### 稳定选择器

- `<role and accessible name>`
- `<ARIA relationship>`
- `<data-component or purpose-named data attribute>`

绝不使用生成的 CSS 或 StyleX 类、动态哈希、子元素索引或脆弱的 DOM 位置。

#### 需要演练的状态

- 默认、悬停、focus-visible、激活、禁用
- 加载、空、错误
- 选中、打开、展开
- `<relevant feature-specific variants>`

标记不适用的状态。

#### 前提条件与准备

- 认证：`<account state>`
- 数据：`<fixture>`
- 权限：`<role>`
- 标志：`<flag or none>`
- 服务：`<required availability>`

#### 证据与交叉核对

- 截图：`<app identity, feature, and discriminating state>`
- 视频：`<entry path, interaction, and final state>`
- 交叉核对：`<read-only state or value that confirms the UI>`

#### 坑

- `<known dead end or wrong surface>`
- `<safe environment translation>`

## 虚构示例

这些功能属于一个虚构的任务应用。它们是示例，不是 Benny 必需的功能。

### 登录

让用户进入该任务应用。

#### 用户如何到达

- 打开应用并选择 `Sign in`。无快捷键。

#### 控制适配器如何驱动它

- `open_app`、`click Sign in`、`fill credentials` 和 `click Continue` 应该打开条目列表。
- 通过登出并清除一次性会话来重置。

#### 稳定选择器

- 按钮 `Sign in`、文本框 `Email` 和 `Password`、`data-component="sign-in-form"`

#### 需要演练的状态

- 默认、focus-visible、提交中、禁用、加载、错误

#### 前提条件与准备

- 一次性账号和可用的认证服务

#### 证据与交叉核对

- 记录从落地页到条目列表的过程。检查只读的会话状态。

#### 坑

- 营销页面是错误的界面。认证服务缺失是受阻。

### 条目列表与详情

让用户浏览条目并打开其中一个。

#### 用户如何到达

- 打开 `Items` 标签页，然后选择一行。

#### 控制适配器如何驱动它

- `select_tab Items` 和 `click <fixture item>` 应该打开它的详情。
- 通过关闭详情并清除选择来重置。

#### 稳定选择器

- 名为 `Items` 的标签页和列表、以 fixture 命名的行、`data-component="item-detail"`

#### 需要演练的状态

- 加载、空、错误、选中、打开、展开

#### 前提条件与准备

- 已命名的 fixture 条目、读权限、可用的条目服务

#### 证据与交叉核对

- 展示选择和匹配的详情标题。检查选中条目的 ID。

#### 坑

- 搜索结果可能看起来相似，但走的是不同路径。

### 条目编辑器

让用户创建或编辑条目。

#### 用户如何到达

- 从详情中选择 `Edit`，或从列表中选择 `New item`。

#### 控制适配器如何驱动它

- `click Edit`、`fill <field>` 和 `click Save` 应该更新详情。
- 通过恢复 fixture 来重置。

#### 稳定选择器

- 按钮 `Edit`、`New item`、`Save`，表单 `Item editor`，带标签关联的字段

#### 需要演练的状态

- 默认、focus-visible、已修改、校验中、禁用、保存中、错误、成功

#### 前提条件与准备

- 可编辑的 fixture、写权限、可用的保存服务

#### 证据与交叉核对

- 通过更新后的详情展示字段变化。只读检查存储的条目值。

#### 坑

- 不要注入表单状态。只读的详情字段不是编辑器。

### 设置

让用户更改个人偏好。

#### 用户如何到达

- 打开个人资料菜单，然后选择 `Settings`。

#### 控制适配器如何驱动它

- `open_menu Profile`、`click Settings` 和 `toggle <preference>` 应该更新该控件。
- 通过恢复起始偏好来重置。

#### 稳定选择器

- 按钮 `Profile`、菜单项 `Settings`、区域 `Settings`、以用途命名的偏好属性

#### 需要演练的状态

- 关闭、打开、选中、focus-visible、禁用、加载、错误

#### 前提条件与准备

- 已登录的测试账号、已知偏好、可用的偏好服务

#### 证据与交叉核对

- 展示菜单路径和最终控件状态。只读检查偏好值。

#### 坑

- 操作系统设置是不同的界面。

## 完整性检查清单

- 每个可复现的面向用户的功能都有一个小节。
- 每个小节都指明用户路径、适配器动作和重置方式。
- 选择器使用角色、名称、ARIA、稳定的组件标记或以用途命名的属性。
- 没有选择器使用生成的类或 DOM 位置。
- 相关的交互、加载、空、错误、选中和展开状态都已覆盖。
- 认证、fixture、权限、标志和服务都是明确的。
- 截图、视频和底层交叉核对要求都是明确的。
- 错误的界面、死路和安全的环境转换都已列出。
- 实现细节仍然留待运行时发现。
