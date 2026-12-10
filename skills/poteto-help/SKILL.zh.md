---
name: poteto-help
description: 引导用户完成 pstack 的安装配置、/poteto-mode 的用法，以及为任务挑选技能、剧本或原则。输入 /poteto-help 加一个问题。
disable-model-invocation: true
---

# Poteto help

回答用户关于 pstack 的问题，递给他们一条可以直接发送的提示词，并链接答案出自的那个文件。对帮助类问题，不要开始干活。用户问的是怎么做，而一次 pstack 运行要花实打实的 token，所以让他们自己发那条提示词。

要求干活的消息（比如 "use pstack to fix this bug"）不是帮助类问题。读 [`poteto-mode`](../poteto-mode/SKILL.zh.md)，在它之下把活干完，并提一句 Custom Mode 能让它一直开着。

本文件把问题映射到存放答案的技能和指南页面。细节归那些文件管。在引用之前先读你路由到的文件；当它与这张地图不一致时，信它。这里的链接指向已安装的插件，用户可能打不开，所以给用户该文件的公开副本：`https://github.com/cursor/plugins/blob/main/pstack/` 加上它的路径。

## 弄清他们需要什么

从消息和对话里推断需求。明确点出的场景（比如 "which skill reviews a PR?"）直接进对应小节。如果需求仍不清楚，用下面这些选项问一个多选题，然后只回答他们选中的那一节：

- 安装配置
- 用 `/poteto-mode` 开始一个任务
- 为某个场景挑一个技能
- 修一次跑歪的运行
- 把 pstack 改成我自己的

检查那些会改变答案的状态，只在它确实改变答案时才提：

- 没有 pstack 设置文件（Cursor 里是 `~/.cursor/rules/pstack-models.mdc`，Claude Code 里是 `~/.claude/rules/pstack-models.md`，其他宿主环境里是 `~/.agents/pstack-models.md`）意味着这位用户还没跑过 `/setup-pstack`，所以每个角色都用它的默认模型。
- 项目里没有 `verify-*` 技能或其他应用宿主环境，意味着智能体没有脚本化的办法来驱动应用。当问题涉及证明一个改动有效时，提 `/create-verification-skill`。
- 项目里没有形式化验证技能，意味着测试触及范围之外没有任何性质被检查。当问题涉及竞态、不变式或其他测试很少命中的情况时，提 `/create-formal-verification-skill`。当项目里已有这样一个技能，而它覆盖的代码在它记录的“上次同步”提交之后又变过时，如果问题触及那段代码，提 `/maintain-formal-verification-skill`。

当模型规则缺失且这件事有影响时，问用户现在要不要给每个角色挑模型和推理预算。用户是新用户、问题涉及安装配置或成本，或答案取决于跑哪些模型时，这件事有影响。每次对话最多问一次。如果需求也不清楚，就把两个问题一起问。给两个选择：

- 现在：给他们 `/setup-pstack` 去输入，同时也回答他们的问题。
- 以后：回答他们的问题，并加一行说明在跑 `/setup-pstack` 之前每个角色都保持默认模型。

## 安装配置

1. 在聊天里用 `/add-plugin pstack` 安装，或从侧边栏的 Customize 安装。在 Cursor 之外，运行 `npx skills add backnotprop/pstack` 并挑选技能。
2. 运行 [`/setup-pstack`](../setup-pstack/SKILL.zh.md)。它会问推理预算，给每个角色映射一个模型，并写一条规则。这条规则对新对话生效。然后它会各提供一次，为项目生成验证技能和形式化验证技能，除非项目已经有了。
3. 用 `/poteto-mode`、一个目标，和一个能通过也能失败的检查，开始一个真实任务。

在用户调用技能之前，安装什么都不改变。只有 `/setup-pstack` 会从用户的话里加载。细节见 [README](../../README.zh.md) 和[指南第 1 页](../../docs/guide/01-setup.zh.md)。按 [`references/prompting.md`](references/prompting.zh.md)，主动提出帮他们措辞第一条提示词。

如果担心成本，就说明 token 花在哪、以及怎么少花。pstack 在子智能体和评审小组上多花 token。重跑 `/setup-pstack`，挑更小的预算或更便宜的模型。设成 `auto` 或 `inherit-parent` 的角色跑在对话的模型上，当对话跑在 Auto 或更便宜的模型上时这能省 token。小组名单越短，跑的子智能体越少，每个条目一个。把 `/poteto-mode` 留给需要严谨的工作。

pstack 是为 Cursor 打造的，它也能装进 Claude Code：先 `/plugin marketplace add cursor/plugins`，再 `/plugin install pstack@cursor-plugins`。在那里，每条命令都带 `pstack:` 前缀，比如 `/pstack:poteto-mode`。[Claude Code 适配器](../../docs/harness/claude-code.zh.md) 映射了 Cursor 的那些名字，而需要 Cursor 独有功能（如 Bugbot 或 Automations）的步骤会被跳过，并附一行说明。

这个镜像的技能通过 `npx skills add backnotprop/pstack` 也能在其他宿主环境（Claude Code、Codex、Pi、OpenCode 等）里工作。[`poteto-mode`](../poteto-mode/SKILL.zh.md) 的宿主环境一节把 Cursor 的子智能体、提问、会话记录和设置路径映射到宿主环境自己的对应物。Custom Modes 和 `/loop` 是 Cursor 的功能。

## 用 `/poteto-mode` 开始一个任务

`/poteto-mode` 把任务匹配到一个剧本，把剧本的步骤抄进 todo 列表，并按步骤的需要运行其他技能。一条好提示词说明目标和怎么判断做完了。它不列技能，因为手写的顺序往往会丢掉或打乱剧本本来会保留的步骤。在帮别人措辞一条提示词之前，先读 [`references/prompting.md`](references/prompting.zh.md)。[指南第 2 页](../../docs/guide/02-poteto-mode.zh.md) 有示例。

`/poteto-mode` 会不会一直开着，取决于用户怎么启动它：

- 在 `/poteto-mode` 上按 Enter 会把技能附着到一条消息上。随着对话继续，它会淡出。
- Mac 上 Option+Enter 或 Windows 上 Alt+Enter，或从技能条目里选 Use as Mode，会把它变成 Custom Mode。它每一轮都留在上下文里，直到用户退出该模式，并且不进入闲聊轮次。
- Cursor 的文档把 Custom Modes 列在 Agents Window 和 CLI 里。在别处，每个新任务都用 `/poteto-mode` 开头。

说到这件事时，链接 [Cursor 的技能文档](https://cursor.com/docs/skills)。对话中途说 "new task" 会让该模式去匹配一个新的剧本。`/poteto-mode` 的剧本步骤派生子智能体时已经用了 `poteto-agent`。想让你自己的子智能体也有同样的风格，就用 `subagent_type: "poteto-agent"` 派生它。

## 挑一个技能

默认答案是 `/poteto-mode`，它会在步骤需要时运行其他大部分技能。当用户想要比剧本给的更多或更少时，直接点名某个技能。推荐之前先读那个技能，并给一条示例提示词。

| 用户想要 | 技能 |
|---|---|
| 严谨地做任何非平凡的任务 | [`/poteto-mode`](../poteto-mode/SKILL.zh.md) |
| 在开始之前确认智能体理解了他们的目标和问题 | [`/in-your-own-words`](../in-your-own-words/SKILL.zh.md) |
| 在发送前把提示词改写得更深而不是更大：顶尖专业人士会补什么、他们的原始材料与方法，以及一次外部检查。它返回提示词，不做任务 | [`/sharpen`](../sharpen/SKILL.zh.md) |
| 学到他们正在做的东西的行话，包括从相邻领域借来的词，每条引用来源都经过核查，并用这些词重写他们的描述 | [`/reframe`](../reframe/SKILL.zh.md) |
| 了解代码现在怎么运作，或新代码该放在哪 | [`/how`](../how/SKILL.zh.md) |
| 了解代码为什么是这个形状，或某个数字从哪来 | [`/why`](../why/SKILL.zh.md) |
| 理解一个改动或子系统，用平白的话讲清楚 | [`/teach`](../teach/SKILL.zh.md) |
| 补上自己最近在某个主题上的工作 | [`/recall`](../recall/SKILL.zh.md) |
| 补上这个对话里自他们上一条消息以来的变化，用平白的话和小图示，并列出每一项在等他们的事，光看回复就能决定 | [`/ketchup`](../ketchup/SKILL.zh.md) |
| 像 `/ketchup` 那样补进度，但做成一段带字幕的幻灯片短视频，待决事项以文字形式放在下面 | [`/ketchup-video`](../ketchup-video/SKILL.zh.md) |
| 了解一个小 diff 会在它自身之外弄坏什么 | [`/blast-radius`](../blast-radius/SKILL.zh.md) |
| 在写跨越函数边界的代码之前，先定下类型和模块形状 | [`/architect`](../architect/SKILL.zh.md) |
| 对同一份任务简报拿到多份尝试，合并成最好的一份 | [`/arena`](../arena/SKILL.zh.md) |
| 以云端智能体的形式，对各个切片并行跑检查，或让 worker 竞速 | [`/swarm`](../swarm/SKILL.zh.md) |
| 让不同模型评审一个 diff 并试着攻破它 | [`/interrogate`](../interrogate/SKILL.zh.md) |
| 在存在便宜的本地测试时，用测试先行修一个 bug | [`/tdd`](../tdd/SKILL.zh.md) |
| 把 TypeScript 规则应用到 `.ts` 或 `.tsx` 的工作上 | [`/typescript-best-practices`](../typescript-best-practices/SKILL.zh.md) |
| 评审之前剥掉注释，用一个没写过这些注释的评审者 | [`/no-comments`](../no-comments/SKILL.zh.md) |
| 清掉文字里的 AI 痕迹 | [`/unslop`](../unslop/SKILL.zh.md) |
| 按标准写文档、RFC、README、PR 描述或提交信息 | [`/technical-writing`](../technical-writing/SKILL.zh.md) |
| 用平白的话再听一遍上一条回复 | [`/bro`](../bro/SKILL.zh.md) |
| 给智能体一个脚本化的办法来驱动应用并证明行为 | [`/create-verification-skill`](../create-verification-skill/SKILL.zh.md) |
| 让验证技能及其功能地图重新与应用对齐 | [`/maintain-verification-skill`](../maintain-verification-skill/SKILL.zh.md) |
| 形式化验证竞态、不变式或其他测试很少触及的性质 | [`/create-formal-verification-skill`](../create-formal-verification-skill/SKILL.zh.md) |
| 在它覆盖的代码变化后让形式化验证重新对齐，并弄清失败是漂移还是 bug | [`/maintain-formal-verification-skill`](../maintain-formal-verification-skill/SKILL.zh.md) |
| 把 TLA+ 模型或 Lean 4 证明显示成 Mermaid 图，并给出通往每处规则破坏或未证明缺口的最短路径 | [`/statechart`](../statechart/SKILL.zh.md) |
| 在汇报或依据一个性能数字行动之前先审它 | [`/benchmark-checklist`](../benchmark-checklist/SKILL.zh.md) |
| 跑一次大型或跨切面的改动，或一次离开后回来要审的改动 | [`/figure-it-out`](../figure-it-out/SKILL.zh.md) |
| 在运行期间保留决策日志，之后再审 | [`/show-me-your-work`](../show-me-your-work/SKILL.zh.md) |
| 为每个角色挑模型和推理预算 | [`/setup-pstack`](../setup-pstack/SKILL.zh.md) |
| 把他们自己的工作习惯变成一个个人模式技能 | [`/automate-me`](../automate-me/SKILL.zh.md) |
| 把一次完成的任务学到的东西变成技能修改 | [`/reflect`](../reflect/SKILL.zh.md) |
| 阻止智能体在这个仓库里重复同样的错误 | [`/correct`](../correct/SKILL.zh.md) |
| 审计面向智能体的文字，把可强制的规则换成代码和检查，并用盲测消融剪掉其余部分 | [`/no-prose`](../no-prose/SKILL.zh.md) |
| 做一个页面，其按钮通过 webhook 唤醒一个 Grok Bot | [`/make-bot-ui`](../make-bot-ui/SKILL.zh.md) |
| 在 pstack 里找到方向 | `/poteto-help` |

如果与本技能相邻的某个技能目录不在表里，读它的 frontmatter 并按它的 description 路由。`principle-*` 目录归到下面的原则里讲。

难以区分时：

- `/how` 解释代码做了什么。`/why` 解释原因。`/teach` 跑其中一个或两个，并把结果讲得平白。
- `/arena` 给每个 worker 同一份任务简报，并合并最好的部分。`/swarm` 把工作切成切片或一场竞速，返回一份报告。
- `/interrogate` 评审 diff。`/blast-radius` 找 diff 之外的破坏，并证明让这个改动安全的那一个事实。
- `/recall` 跨最近的多个对话重建上下文。`/ketchup` 只覆盖这个对话里自用户上一条消息以来的部分。恢复某一个特定对话或分支是 Session pickup 剧本的事。
- `/figure-it-out` 设计一次严谨的运行。Autonomous run 剧本把一个任务推到完成条件。
- `/correct` 从反复出现的智能体错误出发并把修复编码下来。`/no-prose` 自上而下审计已有的文档、规则和技能，删掉通不过盲测消融的文字。

不在 pstack 里：

- `/deslop`、`control-cli` 和 `control-ui` 随 `cursor-team-kit` 插件提供。
- `/loop` 和 `/create-skill` 是 Cursor 内置的。
- pstack 没有 `/orchestrate` 技能。如果斜杠菜单里出现 `/orchestrate`，那是别的插件提供的。

## 剧本与原则

剧本是 `/poteto-mode` 内部的步骤列表，不是技能，所以没有斜杠命令。在 `/poteto-mode` 里，描述任务会选中一个剧本，而下面这些短语直接点名：

- "babysit this pr" 或 "check on pr 123" 会跑 Babysit。它把 PR 推到可合并状态就停。除非用户要求 merge、land 或 ship，否则它不合并。
- "land the stack" 会跑 Shipping。
- "take over this branch" 会跑 Session pickup。
- "pause safely" 会跑 Pause safely。
- "full autopilot on this queue" 会跑 Autopilot-full。"autopilot, don't merge" 会跑 Autopilot-stack。
- "run the eval playbook" 会跑 Eval。

没有 `/poteto-mode` 时，像 "babysit this pr" 这样的短语可能改为启动 Cursor 自己的同类技能。[`poteto-mode`](../poteto-mode/SKILL.zh.md) 的剧本一节列出了每个剧本。[指南第 6 页](../../docs/guide/06-verify-and-ship.zh.md) 讲的是开 PR、babysit PR 和落地 PR。

pstack 没有规划技能。Cursor 的 Plan Mode 可以和它一起用。对于跨阶段或跨堆叠 PR 的工作，让 `/poteto-mode` 出计划会跑 [Multi-phase plan 剧本](../poteto-mode/playbooks/multi-phase-plan.zh.md)，它只写计划，不实现它。对设计问题，先用 Prototype 剧本或 `/architect` 在代码里把它定下来。

原则是只含一条规则的技能，`/poteto-mode` 会读它们并在回复里引用。用户很少直接调用某一条。他们改用名字来引导，比如 "apply prove it works. show me the real output."。输入 `/principle-<name>` 仍然可以按需加载其中一条。[指南第 8 页](../../docs/guide/08-principles.zh.md) 列出了它们。

## 修一次跑歪的运行

| 症状 | 修法 |
|---|---|
| 该模式几轮之后不再生效 | 它是用 Enter 启动的。把它启动成 Custom Mode，或每个任务都用 `/poteto-mode` 开头。 |
| 一个问题被当成了上一个任务的下一步 | 说 "new task"，或说明这一轮不需要该模式。 |
| 新的模型选择没有生效 | `/setup-pstack` 写出的规则对新对话生效。开一个新对话。 |
| 运行比预期更贵 | 见“安装配置”下面关于成本的那段。 |
| 某个技能没有自己加载 | 只有 `/setup-pstack` 会从用户的话里加载。其他的在用户输入它们时，或 `/poteto-mode` 运行它们时才加载，而它并不运行每一个技能。 |
| 并行的智能体互相覆盖了 | 给每个智能体自己的工作树，或把它们跑成云端智能体，每个都有自己的一台机器。 |
| 一次通宵运行有进展但什么都没完成 | `/loop` 需要一个能通过也能失败的检查，而不是一段时长。见[指南第 7 页](../../docs/guide/07-overnight.zh.md)。 |
| 回复凭一次绿色构建就宣称成功 | 要求看真实的命令、流程、存储的值或 profile。那就是 prove-it-works 原则。 |

对跑偏的运行，[`references/prompting.md`](references/prompting.zh.md) 里有一句话的纠偏话术。[指南第 10 页](../../docs/guide/10-recipes-and-pitfalls.zh.md) 有更多坑和值得照抄的配方。

## 把 pstack 改成我自己的

- [`/automate-me`](../automate-me/SKILL.zh.md) 根据用户自己的历史起草一个个人模式技能，与 `/poteto-mode` 一起用。
- 一次会话之后的 [`/reflect`](../reflect/SKILL.zh.md) 会把这次会话的经验变成用户批准的技能修改。
- `/poteto-mode write a skill for <workflow>` 会跑编写剧本。Eval 剧本会盲测一次技能改动。
- 修一个行为异常的技能要单独开一个 PR，不要放在它出问题的那个功能工作里。

[指南第 9 页](../../docs/guide/09-make-it-yours.zh.md) 讲了上面每一条。

## 回复

先给答案。最多给一条代码块里的示例提示词，有合适的就改编自 [`references/recipes.md`](references/recipes.zh.md)，然后给那个文件的链接。保持简短，除非用户要整张地图。
