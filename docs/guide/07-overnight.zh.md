# 睡觉时让工作继续跑

这是前面一切的回报。一个你能信任它自己验证自己工作的智能体，才是可以放心交给它一件难任务的智能体。让这件事安全的不是希望，而是一个可检查的完成条件、一个隔离的工作树或云端智能体，以及一份你早上能审计的决策日志。

![她在门口挥手道晚安，机器人让工厂继续运转，其中一个在 BUILD LOOP ACTIVE 的牌子下更新墙上的 DECISION LOG 看板。](./images/overnight.jpg)

## 在开循环之前先挣得信任

一个你不信任的循环只会更快地产出没人检查的工作，而烂摊子每迭代一次就滚大一圈。在放手让它跑之前，先确认它挣得了这份信任：

- 你亲手做过一遍这个任务，或者看过智能体做，所以你知道什么叫好。
- 智能体手里有你自己也会用的工具和信号：验证技能、profiler、日志。
- 每个阶段都能证明自己的工作，并且在工作不达标时能停线。
- 你读过几份转录，并把反复出现的失败变成了工具、技能或检查。

只有这四条都成立，才把循环变成自主的。在那之前，你看着它跑。

## 通宵契约

一份好的交接包含目标、完成条件、权限和一个逃生口。不需要很长：

```text
/poteto-mode im going to bed. migrate every caller to the new parser in a fresh worktree off <base>.
done means zero old callers, all parser fixtures pass, old api deleted.
keep a decision log. don't ask me before committing.
/loop until done. if you're truly stuck after a few hours, stop and write up why.
```

逐行看看每一句给你换来了什么：

- “im going to bed”是一次会话级覆盖。智能体不再发问，继续干。
- “done means...”把目标变成每次迭代都能跑的检查。
- “fresh worktree off `<base>`”让这次运行不会和你开着的任何别的东西撞车。
- “don't ask me before committing”预先回答了智能体本会卡住的权限问题。
- `/loop` 是 Cursor 内置的唤醒机制，不是 pstack 技能。[Autonomous run 剧本](../../skills/poteto-mode/playbooks/autonomous-run.zh.md) 用它按事件或心跳重新检查完成条件。
- 逃生口让它在真正的死路上停下来并写清原因，这胜过八个小时的创造性目标重新解读。

因为你会在离开之后才审这份工作，`/poteto-mode` 会把它交给 [`/figure-it-out`](../../skills/figure-it-out/SKILL.zh.md)，后者在写任何代码之前先设计好这次运行的各个阶段，并把决策日志接进去。

想主动停一次运行，就告诉智能体暂停，或者告诉它你即将离线或重启 Cursor。[Pause safely 剧本](../../skills/poteto-mode/playbooks/pause-safely.zh.md) 会做完或回退当前这一步，提交一个进行中的检查点，并写一份恢复说明。一个新开的对话会通过 Session pickup 剧本从那份说明接着干。说“继续”绝不会触发暂停。

## 循环整夜在做什么

```mermaid
flowchart TD
    A[Check the finish condition] --> B[Make the smallest justified change]
    B --> C[Verify against the real artifact]
    C --> D{Progress?}
    D -->|Yes| E[Commit]
    D -->|No| F[Discard]
    E --> G[Log one decision row]
    F --> G
    G --> A
```

每次迭代：一个改动、一个检查、一行日志。没有帮助的改动会被丢弃，而不是留着搭便车。平台期意味着换方向，而不是停下，完成条件也绝不会悄悄放宽来宣布胜利。

## 早间审计

[`/show-me-your-work`](../../skills/show-me-your-work/SKILL.zh.md) 让这次运行变得可审。每一行记录时间、阶段、决定、理由、一个证据指针和结果，写成 TSV，放在 `decisions.tsv`（当多个运行共用一个目录时放在 `.audit/<task-slug>.tsv`）。默认只留在本地。当工作大到评审人需要这条轨迹才敢相信结果时，把它提交。

回来之后，用审阅的形式要这次运行：

```text
/show-me-your-work catch me up on what you did last night
```

在技能交回摘要之前，它会起一个不同模型家族的评审者去读轨迹和转录，回复结尾会带一个 Attention 小节，列出值得你细看的东西。先读那个小节，再读它指向的日志行。你审的是决定，不是把整夜重读一遍。

如果你要的是快速状态而不是审计，就在跑过这份工作的那个对话里运行 [`/ketchup`](../../skills/ketchup/SKILL.zh.md)。它只读不写，用大白话告诉你自你上一条消息以来变了什么，并附上这份工作产出的截图和小图。然后它列出每一件在等你拍板的事，比如一次合并、一次批准，或几个选项之间的取舍，连同它的选择、证据和风险，这样你只看这条回复就能决定。

## 当这一夜装的是一队任务，而不是一个任务

上面的契约驱动一个任务去达成一个完成条件。有些夜晚装得更多：一队互相独立的改动，或者一整个大工程。两个剧本和一个技能把同样的信任放大。

[Autopilot-full](../../skills/poteto-mode/playbooks/autopilot-full.zh.md) 把一队互相独立的 PR 一路跑到合并。每个 PR 有一个 owner 智能体，从构建一路带到合并，但没有任何 owner 能凭自己的判断就合并。一群全新的验证者会检查 owner 那个代码就绪的头部。之后的一次 rebase 或小修只需要一个全新的验证者，只有新行为或一份大的新 diff 才需要再次动用整群验证者。只有当真正要合并的那个补丁拿到干净的结论时，合并才被授权：

```text
/poteto-mode full autopilot on this queue. each item is independent. i want them merged by morning.
```

[Autopilot-stack](../../skills/poteto-mode/playbooks/autopilot-stack.zh.md) 是不带合并的 Autopilot-full。你醒来时看到的是一堆已验证的 PR，每个都带着结论，由你自己审、自己落。一个 PR 只堆在它所依赖的那个 PR 上面。当你想在任何东西合并之前亲眼看一遍工作时，选它而不是 Autopilot-full：

```text
/poteto-mode autopilot these five changes, but don't merge. i'll land them in the morning.
```

一整个大工程，比如跨很多包的迁移，没有自己的剧本。`/poteto-mode` 会把大型或横跨多处的 work 交给 [`/figure-it-out`](../../skills/figure-it-out/SKILL.zh.md)，后者为它设计一次严谨的运行：

```text
/poteto-mode migrate every package to the new store. own it until each one is converted and merged. i'll check in twice a day.
```

## 并行跑多个项目

一个 [Cursor Project](https://cursor.com/blog/projects) 给一个协调者智能体一条持久的线程。协调者不写代码。它指挥子智能体，这些子智能体默认在云端运行，所以你合上笔记本之后工作还在继续。给协调者的提示词用 `/poteto-mode` 开头，它派出的子智能体会照着剧本走。它启动的每个智能体都会先读 [`worker.md`](../../skills/poteto-mode/worker.zh.md)，所以 worker 会守住启动指令的门槛，自己决定可逆的判断而不是来问你，并开出可以直接评审的 PR。

几个习惯很有用：

- 给每一块工作一个自己的 Project，比如一个功能、一次迁移、一轮性能推进，或一次技术债清理。可以几个并行跑。
- 把相关的对话拖进 Project，跑完的也算。它们会成为里面每个智能体的上下文。
- 每个 PR 合并前给一群验证者，让 Autopilot-stack 或 Autopilot-full 带着这队任务走。
- 向协调者要一份有数据支撑的计划，并让它在来问你之前先用原型回答那些悬而未决的问题。

一条提示词就能带着整个 Project 走，从调研到执行：

```text
/poteto-mode refactor this repo so its architecture is more agent friendly. use /correct and /architect on past commits and review comments to find the mistakes agents make most here. use /recall for context from past chats. answer open questions with prototypes instead of asking me. come back with a plan backed by real data. once i approve it, run it with autopilot-stack or autopilot-full, and ask me which.
```

## 让循环自己启动

上面每个循环仍然要等你来启动。一个定时的或事件驱动的自动化把这一步去掉。软件维护可以拆成很适合这种方式的几个阶段：给一份报告做分诊、复现它、修复它、验证修复。两条规则让这样一条流水线值得信任：

- 每个阶段都能停线。分诊可以判定这份报告是预期行为，复现可能复现不出来，修复者可以判断这个改动风险太高。这些结果每一种都有用，因为它阻止坏工作流到下一个阶段，而在下一个阶段撤销它的代价更大。
- 每个阶段都要交接证据。复现会附上损坏状态的截图和视频，修复会附上前后对比的证明。这样人在读任何一行代码之前，就能先确认智能体修的是对的东西。

pstack 把这个做成了一包休眠的[自动化包](../../automations/benny/README.zh.md)，面向 Slack 上的 issue 报告。其中一个自动化给每份报告做分诊。另一个复现已确认的 bug，并可能准备一份小的修复草稿。让一个智能体去读它的 [`FOR_AGENTS.md`](../../automations/benny/FOR_AGENTS.zh.md)，并点名目标仓库，就能把它搭起来。

**陷阱：**时长不是完成条件。“work on this for 4 hours”什么也没给智能体检查，你醒来看到的是四个小时的动静而不是一个结果。给 `/loop` 一个能通过也能失败的谓词。

下一节：[用原则名来掌舵](./08-principles.zh.md)。
