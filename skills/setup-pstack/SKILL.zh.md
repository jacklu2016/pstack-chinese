---
name: setup-pstack
description: 配置 pstack 在每个角色上用哪个模型、给多少推理预算。检测你可用的模型，并写下一条始终生效的规则来覆盖技能默认值。用于 /setup-pstack、"configure pstack models"、"pstack budget"，或改动 pstack 的模型选择。
---

# 配置 pstack（Setup pstack）

写 pstack 的模型设置，每个角色一个模型：

- **Cursor：** `~/.cursor/rules/pstack-models.mdc`，一条始终生效的规则。
- **Claude Code：** `~/.claude/rules/pstack-models.md`。Claude Code 会把 `~/.claude/rules/` 下的每个文件都加载进每个新会话。
- **其他所有宿主环境**（Codex、Pi、OpenCode 及其他）：`~/.agents/pstack-models.md`。这些宿主环境不会自己加载它，所以 pstack 技能在选模型时会读这个文件。

下文的"设置文件"指你所在宿主环境对应的那个文件。在 Claude Code 中，如果该文件不存在，就改读 `~/.agents/pstack-models.md`，旧版这个技能把它写在那里。

## 步骤

### 1. 检测可用模型

枚举在本次会话里你能传给子智能体的模型 slug（Cursor `Task`、Claude Code `Agent`、OpenCode `task`、Codex `spawn_agent`）。这是可靠的来源。如果你的宿主环境还有能列出用户模型的命令，优先用它以保证完整（例如 `opencode models` 或 `pi --list-models`）。如果一个都检测不到，就让用户粘贴他有权限使用的 slug。绝不要写一个你没确认可用的真实 slug。别名 `inherit-parent` 和 `auto` 永远有效，尽管它们不是检测到的 slug。

### 2. 载入当前状态

默认的角色到模型映射，就是下面第 5 步展示的规则形状。如果设置文件已经存在，读它，并把它的 `# budget` 行和各角色的值当作当前选择。否则就从那些默认值开始。角色不在第 5 步里的行——比如 `hardest tasks`、`architect runners`、`reflect tooling` 或 `why investigators`——来自已废弃的角色。删掉它。

更早的默认值在评审团席位上放过另一个 Gemini 模型，后来是 `gemini-4-neon-high`。所以在任何设置文件里，评审团角色（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）中的一个 `gemini-4-neon-high` 条目，或者一个不是 `gemini-4-neon-*` 的 `gemini-4-*` 条目，都是旧默认值。每一个都改成 `gemini-4-neon-xhigh`。其他任何档位上的 Gemini 4 Neon 条目是用户的选择，保持不变。告诉用户你替换了哪些条目。

没有 `# defaults: 3` 行的设置文件来自更早的配置。那种配置给每个角色都写了一行，所以其中有些值是旧默认值，而不是用户的选择。在第 3 步之前，替换下面这些值：

- 一个 `arena cross-judge pool` 列表，如果恰好含一个 `claude-fable-*` 条目、一个 `claude-opus-*` 条目和一个 `gemini-*` 条目（顺序不限），就采用该角色在第 5 步的列表。Fable 和 Opus 属于同一家厂商，所以 Fable 条目能评判的地方，Opus 条目同样能评判。
- 一行 `# budget: unlimited` 改成 `large`，因为没有角色会跑在 `xhigh` 之上。
- 如果设置文件里也没有 `# defaults: 2` 行，那么匹配 `grok-*` 的就是旧 slug。出现在 `feature, refactoring`、`bug-fix`、`perf-issue`、`hillclimb` 或 `swarm workers` 里的旧 slug，采用该角色在第 5 步的默认值。在评审团角色（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）里，一个恰好含一个 `claude-opus-*` 条目和一个旧 slug 的列表（顺序不限），采用该角色在第 5 步的列表。在其他任何列表里，每个旧 slug 都改成 `claude-opus-5-5-high-fast`。

其他所有值都是用户的选择，保持不变，包括其他任何角色里的旧 slug，以及每一个 `inherit-parent` 或 `auto` 值。告诉用户你替换了哪些值。

### 3. 预算、映射与确认

**(a) 询问预算。** 优先用你的结构化提问工具（Cursor 的 `AskQuestion`、Claude Code 的 `AskUserQuestion`、OpenCode 的 `question`），而不是自由文本。给出下面这三个选项，标签一字不差；当规则里记录了当前预算时，把当前预算说出来。如果没有规则，就说明 `large` 与技能默认值一致。

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) 应用它。** 以技能默认值为基础构建工作表；在重跑时，保留你按家族、列表或别名（`inherit-parent`、`auto`）改过的任何角色。家族就是 **arena** 技能阶段 A 定义的那些，所以 Fable 自成一个家族。每个角色有一个目标推理强度，即它的默认强度按预算平移后的结果。`large` 保持不变，`medium` 降一档，`small` 降两档，档位阶梯是 `xhigh` > `high` > `medium` > `low`。没有角色跑在 `xhigh` 之上，已经在阶梯底部的目标就停在底部。大多数默认值在 `xhigh`，每个预算标签都标明了这些默认值会落到哪里。把该角色里每个真实 slug 的强度 token——包括评审团条目——都设成该角色的目标。强度 token 是最后一个 token，或者是结尾 `fast` 之前的那个 token。如果结果不是检测到的 slug，就用同一家族里强度不高于目标的、强度最高的检测 slug，否则把该角色标为需要选择。`inherit-parent` 和 `auto` 不变。所以 `medium` 把 `claude-opus-5-5-xhigh-fast` 变成 `claude-opus-5-5-high-fast`、把 `claude-opus-5-5-high-fast` 变成 `claude-opus-5-5-medium-fast`，`small` 把它们变成 `claude-opus-5-5-medium-fast` 和 `claude-opus-5-5-low-fast`。Opus 5.5 总是跑它的 `-fast` slug，所以每个 Opus 5.5 的值都以 `-fast` 结尾。Fable 5.2 和 Gemini 没有 fast slug，所以绝不要写。Gemini 4 Neon 的 slug 从 `low` 到 `xhigh`，没有 `max` 或 `fast` slug，所以它的席位跑在 `gemini-4-neon-xhigh`，也就是它的最高 slug。评审团角色里的 Gemini 4 Neon 条目用它自己的目标，即 `xhigh` 按预算平移，所以 `large` 保持 `gemini-4-neon-xhigh`，`medium` 写 `gemini-4-neon-high`，`small` 写 `gemini-4-neon-medium`。

**(c) 展示角色并确认。** 展示每个角色及其模型，把不在检测集合里的任何真实 slug 标记为需要选择。同时列出第 2 步删掉的每一行。询问是原样接受还是改某些具体角色，选项给检测到的、不高于 `xhigh` 的模型，加上 `inherit-parent` 和 `auto`（两者含义相同：该角色跑在父对话的模型上，Auto 用户就是这样保持在 Auto 上的）。优先用你的结构化提问工具，而不是自由文本。对评审团角色（arena runners、interrogate reviewers），值是一个列表，每个条目跑一个子智能体，别名条目也算，所以列表长度决定数量。`arena cross-judge pool` 也是列表，但 Arena 只跑一个评判者。它只按列表顺序尝试与父模型不同厂商的值，所以按偏好排序。Fable 和其他 Claude 模型属于同一家厂商。`inherit-parent` 或 `auto` 值永远不参与评判。`swarm workers` 是每个 worker 的默认模型，除非某次竞速或对比给每一路另外指定了模型。

### 4. 校验

写入的每个真实 slug 都必须在检测集合里，且不高于 `xhigh`。`inherit-parent` 和 `auto` 永远通过。如果选中的真实 slug 不可用，就停下再问一次。

### 5. 写规则

写设置文件，包含 `# defaults: 3` 行、一行 `# budget`（写上选中的标签和该标签所指的推理强度），以及每个角色一行，标签与 poteto-mode 使用的完全一致。在 Cursor 中，包含下面的 frontmatter 并设 `alwaysApply: true`。在其他宿主环境里，写设置文件时不带 frontmatter（从第一个 `#` 行开始）。整体覆盖该文件，让重跑保持幂等。形状：

```
---
description: pstack per-role model choices (overrides skill defaults)
alwaysApply: true
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit the subagent `model` and spawn a general-purpose subagent). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: claude-opus-5-5-xhigh-fast
bug-fix: claude-opus-5-5-xhigh-fast
perf-issue: claude-opus-5-5-xhigh-fast
hillclimb: claude-opus-5-5-xhigh-fast
judgment and prose: claude-opus-5-5-xhigh-fast
arena runners: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
arena cross-judge pool: claude-opus-5-5-high-fast, gemini-4-neon-xhigh
swarm workers: claude-opus-5-5-high-fast
interrogate reviewers: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
```

### 6. 确认

告诉用户写的是哪个文件。在 Cursor 和 Claude Code 中，它对新会话生效。在其他宿主环境里，pstack 技能在选模型时会读 `~/.agents/pstack-models.md`。重跑这个技能会更新它。

### 7. 提供一个验证技能（可选）

检查项目是否已有驱动真实 app 来做证明的办法（一个 `verify-*` 技能，或已有的宿主环境）。如果没有，就问一次："想要一个项目本地的验证技能吗？这样智能体就能像用户那样驱动 app，并证明改动确实有效。我可以用 /create-verification-skill 生成一个。" 回答是，就调用 `/create-verification-skill`（在 pstack 安装的任何位置都能解析到：工作区、用户级或插件）。回答否，就继续，不要强推。

### 8. 提供一个形式化验证技能（可选）

检查项目是否已经有形式化验证技能（一个针对代码跑模型检查器、证明或其他验证器的项目技能）。如果没有，就问一次："想要一个形式化验证技能吗？这样智能体就能证明你代码里的某条关键性质在范围内的每一种情况下都成立，而不只是测试触及的那些情况。我可以用 /create-formal-verification-skill 生成一个。" 回答是，就调用 `/create-formal-verification-skill`（在 pstack 安装的任何位置都能解析到：工作区、用户级或插件）。回答否，就继续，不要强推。
