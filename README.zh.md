<!-- mirror:start — this top section is specific to the mirror. Everything after mirror:end is the upstream README from cursor/plugins/pstack, unchanged. To sync with upstream, follow MIRROR.md. -->
<h1 align="center">pstack — 独立镜像</h1>

<p align="center">
  <a href="https://github.com/cursor/plugins/tree/main/pstack">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="mirror-assets/header-dark.svg">
      <img src="mirror-assets/header-light.svg" width="100%" alt="cursor/plugins/pstack 与本镜像 backnotprop/pstack 保持同步。npx skills add backnotprop/pstack 会把它安装进 Claude Code、Codex、Pi、Cursor、OpenCode、Antigravity 和其他智能体。">
    </picture>
  </a>
</p>

<p align="center">
  <b>镜像</b>：Poteto 的 cursor/plugins/pstack —— 为独立使用而保持同步。由 Plannotator 赞助。
</p>

<p align="center">
  <a href="https://github.com/backnotprop/plannotator"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="mirror-assets/sponsor-plannotator-dark.svg">
    <img src="mirror-assets/sponsor-plannotator-light.svg" width="48%" alt="由 Plannotator 赞助">
  </picture></a>
  <a href="https://plannotator.ai/inbox/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="mirror-assets/sponsor-inbox-dark.svg">
    <img src="mirror-assets/sponsor-inbox-light.svg" width="48%" alt="今天就试试 Plannotator Inbox">
  </picture></a>
</p>

<p align="center">
  Poteto 的 Bro 技能由我创作，<a href="https://github.com/backnotprop/bro">backnotprop/bro</a>
</p>

## 安装

pstack 是一个纯 [Agent Skills](https://agentskills.io) 文件夹（`skills/<name>/SKILL.md`）。你不需要 [Cursor](https://github.com/cursor/plugins/tree/main/pstack)。[`skills` CLI](https://skills.sh) 会把它们安装进 Claude Code、Codex、Pi、Cursor、OpenCode、Antigravity 和其他智能体：

```bash
npx skills add backnotprop/pstack
```

CLI 会把每个技能列成一张可搜索的清单。选你想要的技能，然后选你的智能体。

在 Antigravity 中，你也可以把 pstack 作为插件安装。之后你就用 `/pstack:<name>` 的形式输入技能：

```bash
agy plugin install https://github.com/backnotprop/pstack
```

[Antigravity 适配器](./docs/harness/antigravity.zh.md) 把 pstack 的 Cursor 名称映射到 Antigravity 的工具、模型和路径。

## 技能

Cursor 的原始 README 在[本页更下方](#pstack)。

这些技能不调用其他 pstack 技能，所以每一个都能独立工作：

`unslop`, `bro`, `how`, `why`, `tdd`, `typescript-best-practices`, `arena`, `swarm`, `interrogate`, `reflect`, `show-me-your-work`, `figure-it-out`, `automate-me`, `correct`, `benchmark-checklist`, `in-your-own-words`, `sharpen`, `reframe`, `statechart`

有些技能会调用其他技能。这些要一起安装：

| 技能 | 还要安装 |
|---|---|
| `teach` | `how`, `why` |
| `technical-writing` | `unslop` |
| `architect` | `arena` |
| `blast-radius` | `arena`, `how`, `why`, `unslop` |
| `create-verification-skill` | `maintain-verification-skill` |
| `create-formal-verification-skill` | `maintain-formal-verification-skill`, `statechart` |
| `no-prose` | `poteto-mode`, `principle-encode-lessons-in-structure` |
| `ketchup` | `bro` |
| `ketchup-video` | `ketchup`, `bro` |
| `poteto-mode` | 所有 `principle-*` 技能，以及大多数其他技能 |
| `poteto-help` | 你想要得到帮助的那些技能 |

会派生子智能体的技能会指向 `poteto-mode` 的 Subagents 一节，来为每个子智能体挑选推理强度。没有 `poteto-mode` 时，它们使用默认推理强度。

## 本镜像改了什么

许多技能原本是 Cursor 专属的。它们已被改写，能在任何宿主环境中工作。

Codex 忽略 `disable-model-invocation: true` 这个标记，而它本来让大多数 pstack 技能在你调用之前不会运行。所以每个带标记的技能还会得到一个 `agents/openai.yaml`，向 Codex 传达同样的意思。该技能不会进入 Codex 的启动提示词，而 `$skill` 仍然能运行它。([#26](https://github.com/backnotprop/pstack/issues/26))

镜像还带有两个上游尚未合入的社区修复：

- `no-comments` 在无法核实某条外部规则（依赖、平台或协议）时，会保留声称该规则的注释，并把它标记为待复查，而不是删掉。被否决的复查不再中断整次运行。([#14](https://github.com/backnotprop/pstack/issues/14))
- `watch-pr` 不再把来自 fork 的 PR 加进被关注的堆叠，所以 fork 的评审评论不会进入智能体的上下文，并且在打印前会从评审路径、作者和评论文本中剥除控制字符。补丁来自 [cursor/plugins#1194](https://github.com/cursor/plugins/pull/1194)。([cursor/plugins#1193](https://github.com/cursor/plugins/issues/1193))
<!-- mirror:end -->

---

# pstack

[查看 Pstack 博客](https://x.com/poteto/article/2094457600259842065?lang=en)

我是 [poteto](https://x.com/poteto)。我不是总裁也不是 CEO，但我在 Meta、Netflix 和 Cursor 写过数百万行代码。我也在 react 核心团队，帮着构建和维护 react compiler。

越来越多人觉得 AI 写了太多 AI 腔代码。我同意。我不想像一支二十人的 AI 腔艺术家团队那样交付。没有质量的吞吐量不是我所追求的目标。如果你想快，先深入。

**pstack 就是我的答案。** 这些就是我每天在 Cursor 用来交付高质量代码的同一批技能。它把 cursor 变成一支真正的工程团队。目标不是把代码行数最大化，事实上恰恰相反。pstack 帮你写更少、但质量更高的代码。

**pstack 给你无所畏惧的并行能力。** 当你能在一个智能体上深入，并相信它会写出优秀、可验证的代码时，你才能真正放心地并行。用 `poteto-mode` 启动多个智能体，相信它们会把严谨的工程原则应用到各自的工作中。

**cursor 给你两全其美。** 每个前沿模型都有长处和短处。用任何模型配合 pstack。事实上，我的许多技能都用多模型工作流来发挥每个模型独有的长处。

fork 它。改进它。把它变成你自己的。欢迎提 PR！

## 安装

```bash
/add-plugin pstack
```

在 claude code 中：

```bash
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

claude code 对第三方市场默认关闭自动更新，所以 pstack 会停在你安装的那个版本上。要打开它，运行 `/plugin`，打开 **marketplaces** 标签页，选中 `cursor-plugins`，然后选 **enable auto-update**。要手动更新一次，运行 `claude plugin update pstack@cursor-plugins`。

claude code 会给插件命令和智能体加前缀，所以 `/poteto-mode` 就是 `/pstack:poteto-mode`。[claude code 适配器](./docs/harness/claude-code.zh.md) 映射其余每一个 cursor 名称。在 claude code 中，`/pstack:setup-pstack` 会把你的模型选择写到 `~/.claude/rules/pstack-models.md`，而需要 cursor 专属功能（例如 bugbot 或 automations）的步骤会被跳过，并附一行说明。

claude code 会从仓库根目录的 [`harness/pstack/`](https://github.com/cursor/plugins/tree/main/harness/pstack) 安装一份生成出来的 pstack 副本，包括这份 readme 和指南。你改动 pstack 之后，在仓库根目录运行 `node scripts/generate-pstack-harness-trees.mjs` 并提交结果。生成的副本过期时 ci 会失败。

## 开始上手

两步：

1. 运行 [`/setup-pstack`](./skills/setup-pstack/SKILL.zh.md)，挑一个推理预算，并选择你想要的模型。
2. 每当你在做任何需要严谨的事时，就用 [`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md)。

刚来？[pstack 指南](./docs/guide/README.zh.md) 会带你走完第一个真实任务，从配置和写提示词，到验证和通宵运行。卡住了，或者不确定哪个技能合适？问 [`/poteto-help`](./skills/poteto-help/SKILL.zh.md)。

就这样。其他技能是按情境用的，模式技能会按需替你调用它们。开箱即用时，代码委派（feature、refactoring、bug fix、perf、hillclimb）、文字和判断都交给 xhigh 档的 opus 5.5，且没有哪个角色跑在 xhigh 之上。在评审小组之外，fable 5.2 只在你点名它，或同一份任务简报两次 opus 5.5 运行都失败之后才会运行。默认小组是 fable 5.2 / opus 5.5 / gemini 4 neon。[`/setup-pstack`](./skills/setup-pstack/SKILL.zh.md) 可以改动其中任何一项。

## 用法

在任务开始时使用 [`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md)。它会读你的请求，从一组剧本里挑一个，并在各步骤需要时运行其他技能。

在输入任务之前先从 `/` 菜单里选 `/poteto-mode`，这样 cursor 会把该技能附到这条消息上。

### 直接用 [`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md)

这个技能是主要捷径。每当我需要智能体做严谨的工程工作时我就用它。它自带二十二个剧本：

```
/poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even when idle. repro
first, then fix and verify.
```

```
/poteto-mode i'm going to bed. land the stack even if ci flakes. i want everything merged by
morning.
```

<details>
<summary>二十二个剧本</summary>

| 剧本 | 适用 |
|---|---|
| [investigation](./skills/poteto-mode/playbooks/investigation.zh.md) | 一个只读的问题。x 是怎么工作的，y 为什么这样建，我们确定吗。 |
| [bug fix](./skills/poteto-mode/playbooks/bug-fix.zh.md) | 复现缺陷，定位根因，并用运行时证据修复。 |
| [perf](./skills/poteto-mode/playbooks/perf-issue.zh.md) | 追踪一处实测的变慢，并对照基线改进它。 |
| [hillclimb](./skills/poteto-mode/playbooks/hillclimb.zh.md) | 针对一个目标，对单一指标做持续的、科学式的改进，用前后测量循环检验假设，每拿下一个被接受的提升就提交一次。 |
| [runtime forensics](./skills/poteto-mode/playbooks/runtime-forensics.zh.md) | 从埋点数据诊断一个线上症状（泄漏、空闲时 CPU 空转、故障）。 |
| [trace forensics](./skills/poteto-mode/playbooks/trace-forensics.zh.md) | 诊断一份抓取下来的性能分析产物（cpuprofile、trace、spindump、heap snapshot）。 |
| [feature](./skills/poteto-mode/playbooks/feature.zh.md) | 新行为或行为变更，从一个点名的数据形态构建。 |
| [refactoring](./skills/poteto-mode/playbooks/refactoring.zh.md) | 不改变行为的结构或形态调整。 |
| [prototype](./skills/poteto-mode/playbooks/prototype.zh.md) | 一次性的草稿，用来低成本做出设计或行为决策，或者通过观察定下一个只能靠经验判定的岔路。 |
| [visual parity](./skills/poteto-mode/playbooks/visual-parity.zh.md) | 两份实现之间像素级一致的 ui 等价。 |
| [authoring a skill](./skills/poteto-mode/playbooks/authoring-a-skill.zh.md) | 编写或编辑 SKILL.md。 |
| [eval](./skills/poteto-mode/playbooks/eval.zh.md) | 盲测一次技能或提示词改动如何影响智能体行为。 |
| [babysit](./skills/poteto-mode/playbooks/babysit.zh.md) | 把一个 pr 或一个堆叠推进到可合并：冲突、评审线程、ci。 |
| [shipping](./skills/poteto-mode/playbooks/shipping.zh.md) | 独立验证一个全绿的堆叠，然后默认通过 github（可用时用 origin）自底向上落地那段连续已验证的运行。 |
| [autonomous run](./skills/poteto-mode/playbooks/autonomous-run.zh.md) | 不停歇地把一个长任务推进到完成。 |
| [autopilot-full](./skills/poteto-mode/playbooks/autopilot-full.zh.md) | 把互相独立的 pr 跑到合并，每个 pr 一个负责人。一个 swarm 验证每个代码就绪的头部，之后对补丁的每一次改动都会重新检查。 |
| [autopilot-stack](./skills/poteto-mode/playbooks/autopilot-stack.zh.md) | 不合并的 autopilot-full。为操作者构建并验证 pr 供其评审和落地，只把 pr 叠在它所依赖的 pr 之上。 |
| [session pickup](./skills/poteto-mode/playbooks/session-pickup.zh.md) | 恢复或接手之前某个智能体在途的工作。 |
| [pause safely](./skills/poteto-mode/playbooks/pause-safely.zh.md) | 干净地挂起在途工作，以便之后恢复。 |
| [multi-phase plan](./skills/poteto-mode/playbooks/multi-phase-plan.zh.md) | 跨多个阶段或多个堆叠 PR 的工作。 |
| [worktree cleanup](./skills/poteto-mode/playbooks/worktree-cleanup.zh.md) | 通过清理已合并或已放弃的工作树和过期的 ios 模拟器来回收磁盘，带安全闸门。 |
| [opening a pr](./skills/poteto-mode/playbooks/opening-a-pr.zh.md) | 用小的、有序的提交开出一个就绪的 pr，标题用 conventional commits 格式，正文是任务简报式的。在其他每个剧本结束时调用。 |

</details>



被调用时它会：

1. 把你的任务匹配到一个[剧本](./skills/poteto-mode/playbooks/)，并开一份待办清单，其中前几项就是它的步骤，逐字照抄。
2. 在各步骤触发时路由到其他技能。
3. 写出去了 AI 腔的回复，面向使用者和维护者组织。

完整规则和剧本在 [`skills/poteto-mode/SKILL.md`](./skills/poteto-mode/SKILL.zh.md)。

要让 [`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md) 跨多轮保持开启，从 `/` 菜单里选它，然后按 option+enter（mac）或 alt+enter（windows），而不是 enter。那会把它变成一个[自定义模式](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，cursor 在智能体窗口和 cli 里都提供这个功能。它会在每一轮都留在上下文里，直到你退出该模式。只按 enter 只会把它附到一条消息上。

[`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md) 与 cursor 的 `/loop` 命令配合得极好。你可以让 cursor 连续工作很多小时而不牺牲严谨。

## 技能

当某一步需要时，[`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md) 会替你运行其中大部分（`why`、`architect`、`arena`、`swarm`、`interrogate`、`unslop`、`no-comments`、`technical-writing`、`tdd` 以及各条原则）。下面的表是给那些想直接用某一个技能的时候看的：

```
/how do we cancel runs? do we have an n+1 when we look up every run to cancel?
```

```
/interrogate review this pr.
```

<details>
<summary>全部技能</summary>

| 技能 | 什么时候用 |
|---|---|
| [`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md) | 任何非琐碎任务的默认入口。 |
| [`/poteto-help`](./skills/poteto-help/SKILL.zh.md) | 你刚接触 pstack，或者不确定哪个技能、剧本或原则合适。它会弄清你想做什么，回答那一部分，并递给你一段可以输入的提示词。只在你输入 `/poteto-help` 时运行。 |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.zh.md) | 你希望智能体在开始前先复述你的目标和问题。只在你输入 `/in-your-own-words` 时运行。 |
| [`/sharpen`](./skills/sharpen/SKILL.zh.md) | 你想在发出之前把一段提示词磨得更深而不是更大：一位顶尖专业人士会做哪些你没要求的事，他们会从什么原始材料入手，他们的方法和工具，以及对结果是否正确的一次外部核查。它把重写后的提示词交还给你，其中要求智能体对任何能用实验定夺的选择做原型验证，并把产品和偏好上的选择留给你。它不做任务本身。只在你输入 `/sharpen` 时运行。 |
| [`/reframe`](./skills/reframe/SKILL.zh.md) | 你叫不出自己在建什么，所以没法清楚地让智能体去做。它从你的文件和你自己的话出发。如果它们能描述不止一个问题，它会列出可能是的那两三个，附上区分各自的迹象，并挑出最可能的那个。然后它给出 8 到 12 个专家术语，按它们对你所建之物的影响程度排序，每个都对应你描述中它所指的那一部分，并对应一个它核查过链接的真实项目。它还从 2 或 3 个相邻领域借用术语——那些领域用别的名字解决过同一个问题——并说明每个类比在哪里失效，然后用这些新词重写你的描述。只在你输入 `/reframe` 时运行。 |
| [`/how`](./skills/how/SKILL.zh.md) | 你想要一份某个子系统如何工作的讲解。 |
| [`/why`](./skills/why/SKILL.zh.md) | 你想知道某样东西为什么这样建。它从记录而不是代码里找答案：引入它以及之后每次改动的提交和 pr 讨论，那条线索太稀薄时还会用其他来源。它引用作者写过的话，标明自己的推断，并说明记录没有回答什么。 |
| [`/recall`](./skills/recall/SKILL.zh.md) | 你要开始或恢复工作，希望从你自己的聊天记录和共享记录里重建你最近在某个话题上的上下文，并以一份紧凑的当前状态任务简报交还给你。 |
| [`/ketchup`](./skills/ketchup/SKILL.zh.md) | 你想用平实的话和小图示了解自你上一条消息以来这个对话里变了什么，其中每一项等你决定的事都被列出，而且只看这条回复就能决定，哪怕这会让回复变长。 |
| [`/ketchup-video`](./skills/ketchup-video/SKILL.zh.md) | 你想把 `/ketchup` 的追述做成一段带字幕的短幻灯片视频，等你决定的那些事以文字形式放在视频下方。 |
| [`/blast-radius`](./skills/blast-radius/SKILL.zh.md) | 你有一个看起来很小的改动，想知道它还可能弄坏什么，并且要让“它之所以安全所依赖的那一个事实”由跑起来的代码证明，而不是靠断言。 |
| [`/architect`](./skills/architect/SKILL.zh.md) | 你马上要写跨越函数边界的代码，想先把调用方的用法、类型和模块形态定下来。 |
| [`/arena`](./skills/arena/SKILL.zh.md) | 你想对同一件事做 N 次并行尝试，然后摘取每一次里最好的部分。 |
| [`/swarm`](./skills/swarm/SKILL.zh.md) | 你想在不同切片或赛道上放 N 个并行 worker，然后拿到一份汇总报告。 |
| [`/interrogate`](./skills/interrogate/SKILL.zh.md) | 你有一份 diff，想让不同模型试着攻破它，只保留跑出来能证明的发现。 |
| [`/automate-me`](./skills/automate-me/SKILL.zh.md) | 你想要一个自己的 `-mode` 技能，从你实际的工作方式起草出来。 |
| [`/make-bot-ui`](./skills/make-bot-ui/SKILL.zh.md) | 你想要一个页面或仪表盘，上面的按钮通过 webhook 唤醒一个 Grok Bot，包括 sender-key 交接和 Tailscale。 |
| [`/setup-pstack`](./skills/setup-pstack/SKILL.zh.md) | 你想为每个角色挑选 pstack 用哪些模型。它会探测你的模型并写出一条配置规则。 |
| [`/reflect`](./skills/reflect/SKILL.zh.md) | 一个长任务落地了，你想把做法固化成一次技能编辑。 |
| [`/correct`](./skills/correct/SKILL.zh.md) | 你总在纠正智能体同样的错误。它从历史里挖掘错误类别，在能生效的最高层级上逐一修复（先是架构，再是类型、lint 和 ci，然后是测试，文档放最后），并维护一张表，把每条规则和强制它的东西配对。 |
| [`/no-prose`](./skills/no-prose/SKILL.zh.md) | 你想砍掉面向智能体的 markdown 臃肿。它清点文档、规则和技能，把可强制的说法换成代码、类型、lint 或测试，删掉死文字，并丢弃那些通不过盲测消融的幸存文本。 |
| [`/teach`](./skills/teach/SKILL.zh.md) | 你想真正理解一次改动或一个子系统，而不只是拿到一份摘要。它运行 how + why，编织出一份平实的讲解，一图一图地搭起来。 |
| [`/tdd`](./skills/tdd/SKILL.zh.md) | 你在修一个 bug，并且有一条便宜的本地测试路径。先写失败的测试，再写修复。 |
| [`/benchmark-checklist`](./skills/benchmark-checklist/SKILL.zh.md) | 你跑了一次基准测试，或测出了加速或回退。在你报告或据此行动之前，它会核查这个数字（限流器、调优、错误、重复运行、端到端相关性）。 |
| [`/no-comments`](./skills/no-comments/SKILL.zh.md) | 评审前剥掉注释；派生 Comment Sicko，修掉被接受的发现，并为被声称的约束提供编码方式。 |
| [`/typescript-best-practices`](./skills/typescript-best-practices/SKILL.zh.md) | 你在读或改 typescript。它把 type-system-discipline 原则落到语法上。 |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.zh.md) | 没有自带的剧本合适。它为这个任务设计一份严谨、可审计的剧本。 |
| [`/show-me-your-work`](./skills/show-me-your-work/SKILL.zh.md) | 你想要一条可复查的决策轨迹。它把决策记到一份你可以提交的 tsv 里。 |
| [`/create-verification-skill`](./skills/create-verification-skill/SKILL.zh.md) | 你的项目没有脚本化的办法来证明应用行为。它生成一个带功能地图的项目本地 verify 技能，适用于任何语言或平台。 |
| [`/maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.zh.md) | 你的 verify 技能的功能地图已经和应用脱节。一轮源码波次加一次实跑，最多一个含已证明修正的 PR。 |
| [`/create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.zh.md) | 测试够不到那些会破坏竞态、重试、状态机、解析器或不安全代码的情形。它用合适的工具验证一条性质，并生成一个项目本地技能，在每次改动时重新检查它。 |
| [`/maintain-formal-verification-skill`](./skills/maintain-formal-verification-skill/SKILL.zh.md) | 你的形式化验证所覆盖的代码自上次检查以来已经变了。它更新模型、宿主环境或性质以匹配代码，重跑，并说明每个失败是验证本身的漂移还是代码里的 bug。 |
| [`/statechart`](./skills/statechart/SKILL.zh.md) | 拥有该行为或证明的人需要看到它，而不是读一份规格。它检查一个 tla+ 模型或一个 lean 4 证明，把它画成 mermaid，标出每一处规则破坏或未证明的缺口，并给出到每一处的最短路径。 |
| [`/unslop`](./skills/unslop/SKILL.zh.md) | 你在清理文字。它去掉 AI 痕迹。 |
| [`/bro`](./skills/bro/SKILL.zh.md) | 你想让上一条消息用平实的人类语言重说一遍，不要行话。 |
| [`/technical-writing`](./skills/technical-writing/SKILL.zh.md) | 用于文档、RFC、readme、PR 描述、提交信息的分层文档标准（Diátaxis + Google developer style + STE + Global English）。 |

</details>



### 示例

大多数时候我在任务开始时输入 [`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md)，让它路由到一个剧本。其他技能在各步骤需要时触发。有少数几个我会直接伸手去拿。


<details>
<summary>全部示例</summary>

```
bug fix:           /poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even
                   when idle. repro first, then fix and verify.
perf:              /poteto-mode a big list takes a second or two to load even though we virtualize.
                   run a cpu trace and tell me why.
feature:           /poteto-mode build a small feature behind a feature flag. verify it really works.
prototype:         /poteto-mode build two prototypes of the markdown renderer so we can compare.
                   spawn an agent for each.
multi-phase:       /poteto-mode open source these skills as a plugin. nothing internal leaks, work
                   in a temp dir, show me the dependency graph first.
overnight run:     /poteto-mode i'm going to bed. land the stack even if ci flakes. i want
                   everything merged by morning.
babysit:           /poteto-mode check on pr 123. anything outstanding?
visual parity:     /poteto-mode the row spacing is too tall when this flag is on. the second image
                   is correct. repro and fix until it matches.
figure it out:     /poteto-mode i'm stepping away. migrate every caller from the synchronous store
                   to the new async one, keeping behavior identical. i want to trust it was done
                   right when i'm back.
how:               /how do we cancel runs? do we have an n+1 when we look up every run to cancel?
why:               /why is this feature flag not on yet?
architect:         design this instrumentation to be high signal with no false positives. /architect
                   this first.
arena:             /arena take my prompt to the arena verbatim. i want to compare their proposals
                   with yours.
swarm:             /swarm check every package under packages/ against its check.sh. one worker per
                   package. one report.
interrogate:       /interrogate review this pr.
tdd:               /tdd implement
unslop:            can we unslop and tighten the new changes?
reflect:           /reflect that took too long. capture what we learned so the next run doesn't
                   repeat it.
correct:           /correct
no-prose:          /no-prose
show-me-your-work: /show-me-your-work keep a decision trail i can review when i'm back.
automate-me:       /automate-me
help:              /poteto-help which skill should i use to review this branch?
```

</details>

## `poteto-agent` 与 Comment Sicko 子智能体

[`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md) 在收到它的那个对话里运行。那个对话拥有剧本、待办清单和每一次子智能体派生。

pstack 还附带 [`subagent_type: "poteto-agent"`](./agents/poteto-agent.zh.md)，作为一次运行中派生的委派的包装器。它在做任何工作之前会完整阅读 `poteto-mode`，包括其中内联的原则索引。换成 `generalPurpose` 会跳过那次阅读并跑偏。不要派生 `poteto-agent` 去跑剧本本身。

[`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md) 和 [`subagent_type: "poteto-agent"`](./agents/poteto-agent.zh.md) 走的是同一个包装器。

pstack 还附带 [Comment Sicko](./agents/comment-sicko.zh.md)，一个只读的注释评审者，可用 `subagent_type: "comment-sicko"` 调用。通常通过 [`/no-comments`](./skills/no-comments/SKILL.zh.md) 调用它，而不是直接调用。

## 原则

二十四个短技能，每个一条原则。`poteto-mode` 把它们内联成索引，并在任务开始时读那份索引。独立的文件存在，是为了让其他技能能按名字引用某条原则，也让索引能指向每条原则的完整规则。

<details>
<summary>全部二十四条原则</summary>

| 原则 | 分组 | 规则 |
|---|---|---|
| [laziness-protocol](./skills/principle-laziness-protocol/SKILL.zh.md) | core | 偏向删除，以及能解决问题的最小改动。 |
| [foundational-thinking](./skills/principle-foundational-thinking/SKILL.zh.md) | core | 在写逻辑之前应用：选择核心类型和数据结构，安排脚手架与功能工作的先后，问并发参与者共享什么。把数据结构搞对，下游代码自然就显而易见。 |
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.zh.md) | core | 重新设计时把该需求当作从第一天起就存在的基础假设，而不是事后往上钉。 |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.zh.md) | core | 当两个或更多共用同一个前提的修复都栽在同一道关卡上时应用。在再写一个假定它成立的修复之前，先把前提写下来并直接检验它。 |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.zh.md) | core | 先去掉死重、冗余的校验器和残留的引用，再在更简单的基座上构建。 |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.zh.md) | core | 数一数问题与答案之间隔了几层，以及读者脑子里藏了多少隐藏状态；折叠只有一个调用方的包装层，缩小可变作用域。 |
| [outcome-oriented-execution](./skills/principle-outcome-oriented-execution/SKILL.zh.md) | core | 在有明确阶段边界的计划性重写和迁移中应用。收敛到目标架构；不要用一次性的兼容代码去维持平滑的中间状态。 |
| [experience-first](./skills/principle-experience-first/SKILL.zh.md) | core | 选用户愉悦而不是实现上的方便；宁可交付更少但打磨过的功能，也不要更多粗糙的。 |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.zh.md) | core | 在定案之前，做 2-3 个互相竞争的原型并排比较。 |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.zh.md) | core | 应用于任何非琐碎的工作，不只是大批量工作：编辑、迁移、分析、检查。造出能完成它或证明它的工具（codemod、脚本、生成器，或你的子智能体遵循的一个技能），而不是手工干。这个工具就是评审者能重跑的产物。 |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.zh.md) | architecture | 把领域编码进一个结构里，而不是散落的条件判断。 |
| [boundary-discipline](./skills/principle-boundary-discipline/SKILL.zh.md) | architecture | 把防护集中在系统边界上（CLI、配置、网络、外部 API）；信任内部类型，把业务逻辑放在纯函数里。 |
| [type-system-discipline](./skills/principle-type-system-discipline/SKILL.zh.md) | architecture | 让非法状态无法表示，给语义基元打品牌，在边界处解析外部数据，穷尽变体，从权威 schema 派生。 |
| [make-operations-idempotent](./skills/principle-make-operations-idempotent/SKILL.zh.md) | architecture | 无论之前是否部分运行过，都收敛到同一个最终状态。 |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.zh.md) | architecture | 在同一波次里迁移调用方并删除旧 API，而不是保留兼容层。 |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.zh.md) | architecture | 先消除共享；只有当“只有一个共享写入者”是真正的不变式时，才在结构上串行化。 |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.zh.md) | verification | 在完成任务之后、宣布完成之前应用。对着真实产物验证（运行该功能、读取实际值、检查 diff），而不是对着替身、自我报告或“能编译”。 |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.zh.md) | verification | 把每个症状追回到系统最先出错的地方，并在那里修。只有当防护所处理的状态是合法的时候，防护才算修复。 |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.zh.md) | verification | 应用于多步骤工作（横扫、迁移、一批同类编辑），也应用于你如何堆叠提交和 PR。把工作拆成小单元，每个都以可验证的状态收尾，在下一个之前检查每一个，并安排交付顺序，让这个序列自己向评审者证明自己。 |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.zh.md) | verification | 当你编写、修改或保留一个测试时应用。断言代码的使用者能观察到的东西，这样当该行为被破坏时测试会失败，而只有内部实现变化时测试仍然通过。 |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.zh.md) | verification | 在你信任、报告或依据一个你测出来的数字行动之前应用：一次加速、一次回退、一个吞吐量、一个延迟或一次 eval 结果。找出是什么限制了它，并排除它测到的其实不是你以为的那项工作。 |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.zh.md) | delegation | 把大批量内容路由给子智能体；主线程里留摘要，而不是原始负载。 |
| [never-block-on-the-human](./skills/principle-never-block-on-the-human/SKILL.zh.md) | delegation | 继续推进，呈现结果，让人事后纠正方向；只对不可逆的操作保留确认。 |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.zh.md) | meta | 把规则编码成一条 lint、一个元数据标记、一次运行时检查或一个脚本，而不是更多文字。 |

</details>

## 这里没有附带的东西

几样 `poteto-mode` 引用了但没有打包的东西：

- `/deslop` 和 `deslop` 技能随 `cursor-team-kit` 插件一起发布。
- `control-cli`（用于 CLI 和 TUI）和 `control-ui`（用于浏览器、Electron、web）也随 `cursor-team-kit` 发布。
- `/create-skill` 是 cursor 的内置命令。cursor 还有一个内置的 `/autopilot`，用来盯着一个 pr。在 `poteto-mode` 内部，pr 状态请求改走 [babysit 剧本](./skills/poteto-mode/playbooks/babysit.zh.md)。

如果你想要完整的一套，把 `cursor-team-kit` 和 pstack 一起装上。

## 为什么没有规划类技能？

cursor 已经有一个很棒的 plan 模式，和 pstack 配合得很好。但就我个人而言，我不相信规划。最好的规格就是代码。如果你确实想做一份计划，[`/poteto-mode`](./skills/poteto-mode/SKILL.zh.md) 覆盖了这个场景，但它不是默认项。

## 把它变成你自己的

`poteto-mode` 是我的风格。你可能并不想要一模一样的东西。

输入 [`/automate-me`](./skills/automate-me/SKILL.zh.md)。它会挖掘你最近的 transcript，从你实际的工作方式起草一个 `<your-name>-mode` 技能，底层仍然走 pstack。你把 pstack 留作基础，最后得到一个你自己的路由技能，与 `poteto-mode` 并存。

模型也是可配置的。输入 [`/setup-pstack`](./skills/setup-pstack/SKILL.zh.md)。它会探测你能访问的模型，并写出一条始终生效的小规则，把每个角色（代码、判断、评审小组）映射到一个模型。每个技能都会读它，规则不存在时回退到合理的默认值，所以你只需要覆盖你想改的部分。

当某个默认值变了，在那次变化之前写下的规则会一直钉住旧默认值，直到你再跑一次 `/setup-pstack`。那次运行会替换掉它认得出的旧默认值，并保留其他任何模型与默认值不同的角色。要丢掉它认不出的钉子，先删掉那个角色的那一行或整个文件。

## 自动化

pstack 还附带一个休眠的 [benny 自动化包](./automations/benny/README.zh.md)。benny 会给 slack 上的 issue 报告做分诊，然后用真实的 ui 证据复现并修复确认的 bug。它的文件没有注册成斜杠技能。

要配置它，把 cursor 指向 [`FOR_AGENTS.md`](./automations/benny/FOR_AGENTS.zh.md)。配置流程会把整个包拷到目标仓库的 `.cursor/automations/benny/`，在那里启用 pstack 以共享技能，并把用户配置放在被拷贝的包之外。benny 跑在 cursor automations 上，所以它只支持 cursor。

## 许可证

MIT
