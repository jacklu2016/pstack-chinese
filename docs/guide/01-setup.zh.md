# 安装 pstack

在这一页里，你会装好插件，选定 pstack 使用哪些模型，并跑完你的第一个任务。安装只需要一条命令加一段简短的对话。

## 安装插件

在 Cursor 聊天里运行：

```text
/add-plugin pstack
```

Cursor 会确认插件已安装。

在 Claude Code 里，运行 `/plugin marketplace add cursor/plugins`，然后运行 `/plugin install pstack@cursor-plugins`。Claude Code 会给插件命令加前缀，所以本指南里的每条命令在那里都要加 `pstack:` 前缀，例如 `/pstack:setup-pstack`，它会把模型规则写到 `~/.claude/rules/pstack-models.md`。[Claude Code 适配器](../harness/claude-code.zh.md) 讲了其他差异。

## 选择你的模型

运行：

```text
/setup-pstack
```

[`/setup-pstack`](../../skills/setup-pstack/SKILL.zh.md) 会探测你能访问到的模型，询问你的推理预算，向你展示每个角色（代码委派、判断、评审面板），并询问你想要什么。回答这些问题。它会写出 `~/.cursor/rules/pstack-models.mdc`，这是一条每个 pstack 技能都会读的小规则。

默认值与 `large` 预算相同。代码、文案和判断跑在 Opus 5.5 上，推理强度为 `xhigh`，评审面板和 swarm workers 跑在 `high`。没有任何角色会高于 `xhigh`。在评审面板之外，Fable 5.2 只在你为某个任务点名指定它时运行，或者在同一份任务简报的两次 Opus 5.5 运行都没通过检查之后才运行。`medium` 把每个角色降一级，`small` 降两级，两者花掉的 token 都更少。

你只需要覆盖你关心的部分。规则里没有对应行的角色会沿用技能的默认值。要恢复默认值，删掉那个角色的那一行即可。重新运行 `/setup-pstack` 会保留任何模型与默认值不同的角色。当某个默认值变了，在那次变更之前写下的规则仍然钉在旧默认值上，直到你再跑一次 `/setup-pstack`。那次运行会替换掉它认得出的旧默认值，告诉你替换了哪些，并保留你的其他选择。要去掉一个它认不出的钉选，先删掉那个角色的那一行，或者先删掉整个文件。

你可能想知道如果用 Auto 会怎样。把某个角色设成 `inherit-parent` 或 `auto`，pstack 就会省略子智能体的 `model` 字段，于是子智能体继承你父级聊天的模型。这两个值含义相同，都不是模型 slug。对面板角色来说，这个值是一个列表，列表里每一项跑一个子智能体，所以列表长度决定了面板大小。安装过程还会配置 `swarm workers`，也就是每个 `/swarm` worker 的默认模型，除非某次竞速为每条赛道指定了模型。

## 接受验证相关的提议，或者不接受

安装到末尾时，`/setup-pstack` 会在你的项目里寻找一种能证明应用行为的办法，要么是一个 `verify-*` 技能，要么是已有的宿主环境。如果两者都找不到，它会提议用 [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.zh.md) 生成一个，只提议一次。

答应它，它就会写出 `.cursor/skills/verify-<app>/`，这是一个项目本地的技能，教智能体像用户那样驱动你的应用。它会先把技能验证能用一次，再交到你手上。拒绝它，安装就继续往下走。你随时可以自己运行 `/create-verification-skill`。[验证并交付](./06-verify-and-ship.zh.md#create-a-project-verification-skill) 有深入说明。

如果你是 pstack 新手，就答应它。能够检查自己工作的智能体会一直干到检查通过为止。做不到的智能体则会把每个结果交回给你手工检查。在本指南的所有内容里，验证技能的回报最高。

接着安装会提议用 [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.zh.md) 生成一个形式化验证技能，同样只提议一次，除非项目里已经有一个了。测试只能检查有人想到要写的那些情况。形式化验证技能则会在一个声明的范围内，对你代码的某个关键性质在每一种情况下都做检查，比如"一个任务绝不会同时跑两次"。当你的代码里有并发、重试、状态机或解析器——也就是出了 bug 代价高昂、而测试很少触及那个会出问题的情况——就答应它。否则就拒绝，等情况变了再跑。[验证并交付](./06-verify-and-ship.zh.md#prove-a-property-with-a-formal-verification-skill) 讲了这件事。

安装完成后，新开一个聊天。模型规则对新会话生效。

## 把成本控制住

pstack 会在子智能体和评审面板上多花 token。这是严谨的代价。要少花一些：

- 重新运行 `/setup-pstack`，选一个更小的推理预算或更便宜的模型。主聊天用强模型、代码角色用更便宜更快的模型，是个不错的搭配。
- 把某个角色设成 `auto` 或 `inherit-parent`，这样它就跑在聊天自己的模型上。
- 缩短面板列表。列表里每一项都会跑一个子智能体。
- 把 `/poteto-mode` 留给需要严谨的工作。一处小而显然的修改并不需要。

## 跑你的第一个任务

挑一件真实但很小的事，像跟同事描述那样把它描述出来：

```text
/poteto-mode add a --json flag to this command. text output stays byte-identical. verify both.
```

盯着待办列表看。它最前面的几项就是匹配到的剧本抄进来的步骤，对这条提示词来说是 Feature 剧本。

从这里开始你可以输入普通的后续追问。要让 `/poteto-mode` 在整个聊天里保持开启，在 `/` 菜单里用 Option+Enter（Mac）或 Alt+Enter（Windows）选中它，而不是按 Enter。这会让它变成一个 [Custom Mode](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，在你退出之前，它会在每一轮都留在上下文里。Custom Modes 在 Agents Window 和 CLI 中可用。直接按 Enter 只把技能附到一条消息上，随着聊天继续它就淡出了。

下一步：[通过 `/poteto-mode` 分派工作](./02-poteto-mode.zh.md)。
