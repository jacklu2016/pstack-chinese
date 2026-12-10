# 先理解代码，再动手改

改你不理解的代码，正是细微回归溜进发布的方式，这对智能体和对你一样成立。智能体通常以两种方式之一失败。它们误解你想要什么，或者它们没有把活干对的上下文。[提示词里该写什么](./02-poteto-mode.zh.md#what-goes-in-a-prompt) 解决的是第一种。这一页解决的是第二种。

pstack 给你四个入口。`/how` 解释代码现在做了什么。`/why` 挖出它为什么是这个形状。`/teach` 把两者揉成一份解释。`/recall` 重建你自己近期在某个话题上的上下文。每一个还会让智能体用你能核对的语言解释自己。这就是你监督一个可能比你更懂代码的智能体的方式。

![一位侦探用放大镜研究一张机器蓝图，机器人在一旁取来案卷；她身后的线索板上，线索被连到 /how 和 /why 之下。](./images/understanding.jpg)

## 从只读调查开始

当原因不明时，要的是发现，不是修复：

```text
/poteto-mode investigate why background jobs time out every few hours. give me what we know, what data you used, and your best hypotheses. don't change any code yet.
```

"don't change any code yet" 会把它路由到 [Investigation 剧本](../../skills/poteto-mode/playbooks/investigation.zh.md)。它会追踪代码，对动机类的问题加上 `/why`，并返回一份带引证的解释。要在几个选项之间做选择时，它会返回一条建议加一张权衡表。问一句 "what data you used" 会让智能体把它的证据和它的猜测分开。当发现指向某个修复时，把那个修复作为新任务开始。

## 用 `/how` 追踪行为

```text
/how do we dedupe notifications? is there an n+1 when we look up subscribers?
```

就问你真正想问的问题。[`/how`](../../skills/how/SKILL.zh.md) 会读代码，并以一位资深工程师带你熟悉这个子系统的层级来回答，包含运行时流程、关键类型，以及那些不显然的部分。它会启动一个只读子智能体去探索代码并写出解释。

## 用 `/why` 挖出历史

```text
/why was the retry limit set to five? does the reason still hold?
```

[`/why`](../../skills/why/SKILL.zh.md) 从记录里回答，而不是从代码里。它会读引入这段代码以及之后每次改动的提交和 PR 讨论，并在这条线索太单薄时去看别的来源。答案会引用作者写下的话，把智能体自己的推断标成推断，并说明记录回答不了什么，因为"没人把原因写下来"本身就是一个答案。

两者天然可以组合。当你怀疑是历史解释了这堆乱局时，`do why first then how` 是一条好提示词。

## 用 `/teach` 真正理解

```text
/teach me how this PR changes retries. convince me it fixes the cause and not the symptom.
```

[`/teach`](../../skills/teach/SKILL.zh.md) 是给摘要不够用的时候用的。它会跑 `/how` 和 `/why`，对一个小改动也许只跑其中一个，然后把这些发现编织成一份平实的解释，一幅图一幅图地搭起来。"convince me" 这种问法值得复用。它把解释变成一个你能检验的论证，而不是一趟导览。

它对智能体自己的选择同样管用：

```text
/teach me why you implemented it this way and not with a queue. what did you trade off, and why?
```

讲解对智能体的帮助不亚于对你的帮助。一个必须解释自己工作的智能体，得去读代码，并给每一条主张配上证据，而不是自信地说完就走。

## 用 `/recall` 重建你自己的上下文

```text
/recall catch me up on the export work from last week
```

[`/recall`](../../skills/recall/SKILL.zh.md) 会挖掘你自己近期的聊天以及共享记录（issue、之前的修复、还在报的错误），交回一份任务简报，说明事情现在处在哪一步、下一步是什么。你的旧聊天里装着一个新开的智能体所没有的上下文，所以要在一个老话题上开始新工作时，先把它加载进来，再交给它新的输入：

```text
/recall my work on the virtualized list from yesterday, then read this bug report.
```

如果你想恢复的是某一场特定的聊天，那属于下面的 Session pickup 剧本，不是 `/recall`。

## 用 Session pickup 接手之前的工作

当另一个智能体（或者是上周的你）把一个分支丢在半空中时：

```text
/poteto-mode take over this branch. read the decision log, figure out what's done, and continue from there. don't redo finished work.
```

[Session pickup 剧本](../../skills/poteto-mode/playbooks/session-pickup.zh.md) 把之前留下的痕迹当作权威。它会重建分支状态和各项决策，指出该从哪里接着干，并把继承来的说法对照原始目标核实，而不是从头把所有东西重新推导一遍。

**陷阱：** 别因为"智能体反正会读代码"就跳过这一页的技能。一个没有追踪过的模型就动手改的智能体，往往会在第一个看起来说得通的地方去治症状。先用 `/how` 比第二个 bug 便宜。

下一步：[设计改动](./04-design.zh.md)。
