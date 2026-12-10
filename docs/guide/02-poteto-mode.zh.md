# 通过 `/poteto-mode` 分派工作

`/poteto-mode` 是正门。你给它一个目标，它匹配上二十二个剧本之一，把那个剧本的步骤抄进待办列表，并在各个步骤需要时调用其他技能。在这一页里你会学到什么样的提示词算好，以及你实际需要的提示词其实有多短。

![一位调度员拉下开关扳手，把轨道手摇车上的机器人分流到亮着灯的闸口，头顶是 /poteto-mode 的发车牌，上面列着 BUG FIX、FEATURE 和 INVESTIGATION。](./images/router.jpg)

## 你的提示词会经历什么

```mermaid
flowchart TD
    A[Your prompt] --> B[poteto-mode]
    B --> C[Read the Principles section]
    C --> D{Match the task}
    D -->|Read-only question| E[Investigation]
    D -->|Defect| F[Bug fix]
    D -->|New behavior| G[Feature]
    D -->|Structure only| H[Refactoring]
    D -->|Measured slowness| I[Perf issue]
    D -->|Large work or no match| J[figure-it-out]
    E --> K[Verify and report]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

这张图展示的是常见路由。此外还有用于爬升某个指标、诊断运行时症状与抓到的 trace、原型、视觉一致性、编写与评测技能、自主运行、开 PR、把一个 PR 或 stack 看护到可合并、交付一个已验证的 stack、在自动驾驶模式下跑 PR 队列或 stack、会话接续、安全暂停、多阶段计划，以及工作树清理的剧本。[剧本目录](../../skills/poteto-mode/playbooks/) 里有完整的一套。

## 说目标，不搞仪式

你不用写规格说明。你只要说出哪里不对、或者你想要什么，再加上任何你已经知道、能帮智能体省时间的信息：

```text
/poteto-mode users get two notifications after a retry. repro first, then fix and verify.
```

这就是一条 Bug fix 提示词。"repro first" 是一条真实的约束，不是客套话，剧本会照办。盯着待办列表，看它被 Bug fix 的步骤填满。

## 提示词里该写什么

一条有用的提示词最多承载五样东西，而且每一样一句话就能说完：

- **目标。** 说出哪里不对，或者你想要什么。
- **完成检查。** 它必须能通过或失败。"让它更好" 和 "干一个小时" 都不算检查。
- **你想看到的证据。** 要求看真实的命令输出、流程的视频、存下来的值，或者前后对比的数字。
- **你已经知道的。** 一个症状、一步复现、一行日志或一个链接，都能替智能体省掉一次搜索。
- **真实的约束。** "repro first"、"don't change any code yet"、"zero behavior change" 和 "let me review before proceeding" 各自都会改变智能体的做法。

下面这条提示词五样都有：

```text
/poteto-mode the csv export drops its last row since yesterday's deploy. failing job id is 4812. repro first, then fix. done means the 60k-row fixture exports every row. show me the row counts before and after.
```

有两样东西值得不写：

- **具体怎么做。** 说出要达成什么，给智能体留出空间去找一条比你会选的路更好的路径。技能清单也一样，下面的陷阱里会讲。
- **你对原因的猜测，至少一开始不要写。** 一个说出口的猜测会把搜索范围收窄到你指的那个地方。在你说出自己的直觉之前，先让智能体复述问题。

对一份嘈杂的报告，比如一长串讨论串或一个含糊的 bug，把复述做成第一步：

```text
/poteto-mode read this thread. restate the underlying issue in your own words, in plain english. don't change any code yet.
```

误读会在复述里暴露出来，那时还一行代码都没有。在那里纠正它，代价是一条消息，而不是一次改错的修复。如果只要复述、不要剧本，就运行 [`/in-your-own-words`](../../skills/in-your-own-words/SKILL.zh.md)。它会复述智能体认为你的目标是什么，以及你在试图解决什么问题。

当你不确定一条提示词瞄得准不准时，发送之前先对它跑 [`/sharpen`](../../skills/sharpen/SKILL.zh.md)：

```text
/sharpen write a migration guide for the v2 config format.
```

智能体会说出一位顶尖专业人士会做而你没要求的事、他们会从最原始的什么材料入手、他们会用什么方法和工具，以及除了你或智能体之外，还有什么能证明结果是对的。然后它会重写你的提示词，恰好去要这些东西，更深但不变大。改写后的提示词会要求智能体对任何能靠实验定夺的选择做原型，并根据观察到的结果推荐一个选项，而把产品和偏好类的选择留给你。它不会去做这个任务。读一遍改写结果，然后发出去，比如用 `/poteto-mode` 发。

当你说不出自己到底想要什么时，先对你自己的描述和文件跑 [`/reframe`](../../skills/reframe/SKILL.zh.md)：

```text
/reframe the settings page saves some fields right away and others only on submit, and people lose edits.
```

智能体会给出 8 到 12 个专业术语，按每个术语会多大程度改变你要做的东西排序。每一个都附上它所命名的那部分描述、一个真正在用它的项目（链接已核对），以及它能让你向智能体要求什么。它还会从 2 到 3 个用别的名字解决过同样问题的相邻领域借术语，并说明每个类比在哪里失效。然后它会用这些新词重写你的描述。把改写结果发出去，或者对它跑 `/sharpen`。

## 后续消息要简短

当对话里已经带着上下文时，提示词可以缩到几乎没有。下面这些都够：

```text
/poteto-mode do it
```

```text
continue
```

```text
keep going until done
```

简短之所以管用，是因为剧本撑住了结构，而 Custom Mode 让 `/poteto-mode` 在每一轮都留在上下文里。[安装 pstack](./01-setup.zh.md#run-your-first-task) 展示了怎么开一个。你的话承载意图，技能承载严谨。

## 用 "new task" 切换任务

一场长聊天会积累上一个任务的上下文。当你换话题时，明说：

```text
/poteto-mode new task. figure out why the cache entry survives logout. don't change any code yet.
```

"new task" 告诉 `/poteto-mode` 重新匹配，而不是继续上一个剧本。"don't change any code yet" 把这次钉在 Investigation 上。没有这两句，一个正处在 Feature 中途的模式往往会把你的问题当成下一个功能步骤。

## 给并行工作各自一台机器

如果你在一台电脑上让好几个智能体对着同一个仓库干活，它们会争抢工作树、端口和构建产物。最干净的隔离方式是一个[云端子智能体](https://cursor.com/docs/subagents#cloud-subagents)。每个都有自己虚拟机和分支，所以它可以装依赖、跑你的应用、录下结果的视频，全程不碰你的机器。在任务前面输入 `/in-cloud`，或者让父级聊天把工作交给云端子智能体。

当工作必须留在本地时，一开始就要一个工作树：

```text
/poteto-mode new task. branch off <base> in a fresh worktree, then port the parser change there.
```

每个任务都有自己的分支和工作树，意味着没有哪个智能体会踩坏另一个的文件。工作树要占磁盘和机器资源，所以一台笔记本一次只能跑少数几个。[Opening a PR 剧本](../../skills/poteto-mode/playbooks/opening-a-pr.zh.md) 对代码改动本来就从工作树出发，所以多数时候，只有当某个特定的基线或位置有讲究时你才需要说这句。

工作树会越积越多。磁盘吃紧时，问一句：

```text
/poteto-mode what's eating my disk? prune the worktrees that are safe to prune.
```

[Worktree cleanup 剧本](../../skills/poteto-mode/playbooks/worktree-cleanup.zh.md) 会按合并状态、未提交的改动，以及哪些聊天还在动它，给每个工作树分类。它只删除证据允许删除的东西，遇到任何还压着未提交改动的就停下来等你拍板。

## 让它继续跑

你要离开时，说清楚什么算完成，然后就走：

```text
/poteto-mode im stepping away. keep going until the migration check reports zero old callers. log your decisions.
```

你事后要审阅的工作会走 [`/figure-it-out`](../../skills/figure-it-out/SKILL.zh.md)，它会设计这次运行的各个阶段，并维护一份 [`/show-me-your-work`](../../skills/show-me-your-work/SKILL.zh.md) 决策日志。[睡觉时让工作继续跑](./07-overnight.zh.md) 讲了完整的过夜契约。

**陷阱：** 不要在提示词里枚举技能（"use /architect, then /arena, then /interrogate..."）。剧本已经把它们的顺序排好了，而手写的顺序通常会打乱或丢掉剧本本来会保留的步骤。只有当你想覆盖某个具体选择时，才点名某个技能。

完整的路由规则请读 [`poteto-mode`](../../skills/poteto-mode/SKILL.zh.md) 本身。

下一步：[理解代码](./03-understand.zh.md)。
