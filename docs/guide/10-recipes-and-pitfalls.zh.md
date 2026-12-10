# 配方与陷阱

先是值得照抄的提示词，然后是每个人都会犯一次的错误。换成你自己的路径和完成条件。这些配方故意写得很随意。实际输入时就是这么打的，而技能读得懂意图。

![她尝着一道做好的菜，机器人照着配方盒做饭，台面上方钉着写有 /how、/tdd 和 /loop 的卡片。](./images/recipes.jpg)

## 理解一个不熟悉的子系统

```text
use /how first to understand how this initialization works. then use /why to figure out why it broke recently.
```

先机制，后历史。每个技能的报告都会告诉你它搜了哪些来源，所以你知道这个答案是基于什么得出的。

## 动代码之前先重述一份嘈杂的报告

```text
/poteto-mode read this thread. restate the underlying issue in your own words, in plain english. don't change any code yet.
```

误读会暴露在重述里，纠正它只需要一条消息。在智能体说出它自己的理解之前，把你自己的理论留在心里。`/in-your-own-words` 只要重述，不走剧本。

## 发送之前先磨一磨提示词

```text
/sharpen write the onboarding doc for the new billing service.
```

智能体会点名一位专家会做而你没要求的事、他们会从什么原始材料入手、他们的方法和工具，以及一个外部的检查来确认结果是对的。它会把你的提示词改写成去要求这些东西，返给你，而不做那个任务。当改写读起来对了，就把它发出去。

## 先做原型再挑

```text
/poteto-mode prototype a few options for the settings layout. put them behind a switcher and send me screenshots of each.
```

你从能跑的东西里挑，而不是从描述里挑。一路上智能体会自己回答自己关于布局和时序的问题。

## 把定下来的设计变成计划

```text
/poteto-mode turn this design into a plan. small verifiable PRs, each with its own proof.
```

只在设计定下来之后再问。计划就是交付物，它会点名将执行它的剧本。

## 给一个设计要第二意见

```text
ask /arena for a second opinion on this thread and our approach
```

你当前的设计变成若干候选之一，综合结论会告诉你评审团是找到了更好的东西，还是确认了你原有的设计。相比一个代价高昂、难以回退的设计，这点成本不算什么。

## 并行检查互相独立的切片

```text
/swarm check every package under packages/ against its check.sh. one worker per package. one report.
```

每个 worker 负责一个包。父智能体等所有切片都回来，然后返回一份 `PASS`、`ISSUES` 或 `BLOCKED` 报告，而不是一堆 worker 的原始输出。

## 带着怀疑审一个分支

```text
/interrogate the whole branch, but skeptically. don't change anything yet. no nitpicks unless it's an actual bug or regression in behavior.
```

这些限定词是真的在干活。“don't change anything yet”让它保持只读，挑剔规则则预先滤掉噪音，让验证过的发现值得你花时间。

## 通过一个失败的测试来修 bug

```text
/poteto-mode repro the duplicate write first. if there's a cheap test path, /tdd it. then fix and rerun.
```

“if there's a cheap test path”这句很关键。硬把测试塞过脆弱的 mock，证明的东西比直接跑真实命令还少，而剧本有权这么说。

## 复现一份报告并带证据修掉它

```text
/poteto-mode repro this with /verify-<app>. if it repros on main, fix it and show me a video as proof.
```

“if it repros on main”让运行在 bug 已经不存在时提前停下。视频让你在读 diff 之前先确认修复。

## 证明一个测试很少触及的性质

```text
/create-formal-verification-skill the retry queue. a message must never be delivered twice.
```

你会得到：在声明的范围内，这个性质在每种情况下都被检查过；如果代码已经破坏了它，会有一个用你代码的语言写的反例；以及一个项目技能，下一个智能体在对那段代码做任何改动时都会跑它。

## 把一个数字发出去之前先审它

```text
/benchmark-checklist vet this 40% speedup before it goes in the pr description
```

你会得到：更快、更慢、测不出差别，或无法判定，外加运行次数、区间，以及是什么限制了这个数字。

## 别再一遍遍纠正同一个错误

```text
/correct agents keep adding new config flags without registering them in the schema
```

修复会作为架构、一个类型、一条 lint 或一个测试落进仓库，这样下一个智能体就犯不了这个错。

## 只问怎么做，不启动工作

```text
/poteto-help how do i get poteto-mode to stay on every turn?
```

你会得到一个答案、一条可以发的提示词，以及一个指向源码的链接。在你发出那条提示词之前，什么都不会跑。

## 你不在时让一次运行保持诚实

```text
im going to bed, keep going autonomously until every fixture passes. do not stop. keep a decision log i can audit in the morning.
```

完整的契约在[通宵那一页](./07-overnight.zh.md)。当任务和完成条件已经在对话里时，这个短版本就够了。

## 把一次跑偏的运行扭回来

掌舵的提示词一行就够：

```text
i said the goal is to repro. i did not ask for a fix yet.
```

```text
apply prove it works. show me the real output, not the build log.
```

```text
/unslop that, no emdashes
```

你很少需要更多的话。你需要的是正确的名字，而[原则那一页](./08-principles.zh.md) 就是这份词汇表。

## 让回复说人话

```text
/bro
```

整条提示词就这一句。[`/bro`](../../skills/bro/SKILL.zh.md) 会把上一条消息重述一遍，像一个人对另一个人说话，没有行话，更短。当一条回复在技术上很完备、你却还是不知道它在说什么时，用它。

## 追上你放着没管的那个对话

```text
/ketchup
```

[`/ketchup`](../../skills/ketchup/SKILL.zh.md) 用大白话告诉你自你上一条消息以来变了什么，然后列出每一件在等你拍板的事，连同它的选择、证据和风险。它报告的时候什么都不改。

如果你想用看的方式追上，运行 [`/ketchup-video`](../../skills/ketchup-video/SKILL.zh.md)。它会用一个带字幕的短幻灯片视频展示发生了什么，并在视频下方以文字列出在等你拍板的事。

## 陷阱

- **在提示词里枚举技能。**“use /architect then /arena then /interrogate”会打乱剧本已经排好序的步骤。说出目标和约束。只在要覆盖默认做法时才点名技能。
- **模糊的完成条件。**“make it better”什么也没给 `/loop` 检查。给一个能通过也能失败的命令或产物。
- **一上来就抛出你对原因的猜测。**智能体只会去你指的地方搜。先让它重述问题，然后再分享你的直觉。
- **接受第一个设计。**一次尝试就把模型最先想到的形状定死了。要几个原型，或者用 `/architect`，然后从证据里挑。
- **打磨一份抽象的计划。**对一份背后没有代码的计划做对抗性评审，会凭空造出永远不会发生的风险。先用原型把悬而未决的问题定下来，再评审真正造出来的东西。
- **多个并行智能体挤在一个工作树里。**它们会互相覆盖，没人分得清哪个改动是哪个智能体做的。把它们跑成云端智能体，或者说明“own worktree per attempt”。
- **在信任循环之前就开始循环。**一个无法验证自己工作的循环，只会让没人检查的工作来得更快。先把验证技能跑通。
- **相信一个没审过的数字。**热缓存或被跳过的代码路径能伪造出一个加速。在这个数字去任何地方之前，先跑 `/benchmark-checklist`。
- **手工纠正同一个错误。**对话里的一次纠正只帮得了这一次运行。`/correct` 改造仓库，让之后的任何一次运行都不再重复它。
- **拿 `/arena` 当覆盖面用。**`/arena` 重复同一份设计或代码任务简报，然后选一个基础，把最好的部分嫁接上去。`/swarm` 划分切片或声明好的竞赛臂，并汇总成一份报告。
- **接受每一条评审意见。**机器人和人都会把真正的发现和噪音放进同一个列表。`/interrogate` 只保留重跑能证明的发现，并列出它丢掉了什么、为什么，两种做法你都可以推翻。
- **把 `auto` 当成模型 slug。**`auto` 和 `inherit-parent` 的意思是“省略 model 字段，让子智能体继承父对话的模型”。[安装](./01-setup.zh.md) 讲了这些角色。
- **凭一次全绿的构建就报告成功。**构建只证明它能编译。要真实的命令、流程、存下来的值或 profile，并期待回复里带着证据。
- **徒手写 `SKILL.md`。**让它走 [Authoring or modifying a skill 剧本](../../skills/poteto-mode/playbooks/authoring-a-skill.zh.md)，这样校验和评审才会发生。

这份指南到此结束。如果你跳着看了，回到[安装](./01-setup.zh.md) 去跑一个真实任务。这些习惯是靠用记住的，不是靠读。

返回[指南索引](./README.zh.md)。
