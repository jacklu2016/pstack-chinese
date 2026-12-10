# 先设计，再写代码

对一项困难的设计只试一次，就会把模型第一个想到的形状定死。`/architect` 在实现之前敲定类型和边界。`/arena` 对同一份任务简报跑好几次尝试，并合并其中最好的部分。`/interrogate` 让其他模型试着攻破结果。当活儿要的是覆盖而不是设计综合时，`/swarm` 会扇出切片或竞速，并把它们的结果汇总起来。

最常见的两个设计错误，是直接采用智能体的第一个设计，以及去打磨一份从没被代码检验过的计划。这一页两个都修。你要通过代码来做计划。原型回答悬而未决的问题，README 或教程立起目标，写下来的计划放在最后。

![三个机器人在各自的桌前起草互相竞争的桥梁模型，头顶是 /architect、/arena 和 /interrogate 三块面板，一位拿着写字板的评委机器人正怀疑地检查。](./images/design.jpg)

## 用 `/architect` 定下形态

```text
/architect design the import pipeline before writing any code. i care most about how callers use it.
```

[`/architect`](../../skills/architect/SKILL.zh.md) 会先追踪这次改动触及的每一个系统。然后它勾勒出两种不同的形态，每一种都带类型、签名和模块边界，并选出那一形态：其中每一份状态只有一个所有者，每一件事只有一种做法，调用方需要知道的最少。对一个庞大或有争议的设计，它会跑 `/arena`，而不是独自勾勒。如果你想在写任何代码之前先看到设计，就在提示词里明说。

代码一旦开动，设计就不再神圣。如果同一个绕法一再回来，`/architect` 会重新设计，而不是围着它打补丁。

## 用 `/arena` 扇出多个尝试

```text
/arena take my prompt to the arena verbatim. i want to compare their proposals with yours.
```

[`/arena`](../../skills/arena/SKILL.zh.md) 是底下那个通用工具。N 个子智能体并行尝试同一份设计或代码任务简报，各自写进自己的工作树或目录。一位来自不同模型厂商的只读评审会按一份评分标准给每个候选打分。当没有其他厂商的模型可跑时，协调者会跳过评审，自己挑基底。协调者会把每个候选从头读到尾，挑一个基底，把输家中最好的想法嫁接进来，并验证结果。

```mermaid
flowchart LR
    A[One task] --> B[Configured panel]
    B --> C[Candidate 1]
    B --> D[Candidate 2]
    B --> E[Candidate N]
    C --> F[Cross-judge]
    D --> F
    E --> F
    F --> G[Pick a base]
    G --> H[Graft the best parts]
    H --> I[Verify]
```

面板来自你的 [`/setup-pstack`](../../skills/setup-pstack/SKILL.zh.md) 配置，你可以按任务调整它。决策重要时多要几个候选，不重要时少要几个：

```text
/arena this, 5 candidates. the cache key format is expensive to change later.
```

## 用 `/swarm` 覆盖切片与竞速

```text
/swarm check every package under packages/ against its check.sh. one worker per package. one report.
```

[`/swarm`](../../skills/swarm/SKILL.zh.md) 把 N 个 worker 扇出到互相独立的切片、覆盖矩阵、闯关赛道、探索分区，或声明好的竞速赛道上。每个 worker 拿到自己的范围和检查方式，然后报告 `PASS`、`ISSUES` 或 `BLOCKED`。父级等所有 worker 跑完，返回一份紧凑的报告，列出任何缺口或掉队的部分。

当并行能换来覆盖、或者能让互相独立的检查去竞速时，就用它。`/arena` 给每个 worker 同一份设计或代码任务简报，然后挑一个基底并嫁接最好的部分。`/swarm` 覆盖的是切片，或者按事先声明的选择规则跑一场竞速。它不走挑基底和嫁接那套仪式。

## 用 `/interrogate` 攻破它

```text
/interrogate the whole branch, but skeptically. no nitpicks unless it's an actual bug or regression.
```

[`/interrogate`](../../skills/interrogate/SKILL.zh.md) 把这次改动及其意图交给配置好的那些模型上的对手，每个对手都试着靠对真实代码跑一次来攻破它。不同的对手会找到不同的失败。只有当重跑它的命令能重现一个违背意图的失败时，一条发现才算成立。报告会列出每一条被验证的发现以及找到它的对手，然后列出每个对手丢掉了什么、为什么丢掉，并且什么都不改。

Dropped 列表也要读。你可以推翻结论。

## 用原型代替争论

绝不要采用第一个设计。要几个，然后从你看得见的证据里挑：

```text
/poteto-mode prototype a few options for the new dropdown menu. take screenshots or videos for me to compare.
```

[Prototype 剧本](../../skills/poteto-mode/playbooks/prototype.zh.md) 会在一个临时目录里搭起用完即弃的草图，把各个变体放到同一个切换开关后面，逐一驱动，并抓下截图或耗时。它对行为和算法同样管用，不只是 UI。原型就是用代码做计划。它们让智能体靠跑点什么来回答自己悬而未决的问题，而不是来问你，并且给了一个你想不到的选项留出空间。

同样的思路可以放大到一项真正的设计。把 `/architect` 和原型配在一起，并保留一道评审闸门：

```text
/poteto-mode we need rate limiting for external webhooks. /architect it first, and answer open questions with prototypes. let me review before proceeding.
```

别把对手浪费在抽象的计划上。`/interrogate` 会丢掉每一条跑不出来的发现，所以一份背后没有代码的计划没什么可让它们攻破的。让原型把问题定下来，再评审做出来的东西。

## 共享代码先写 README

对一个别的代码会用到的包或 API，先从使用者会读的那份文档开始：

```text
/poteto-mode write a tutorial for how i would use the new config package first. then /teach me why it beats the current one.
```

先写教程会强迫你站到调用方的视角。你向一个假想的用户描述这套 API，再倒推回实现。这份文档也成了一个具体的目标，智能体可以拿它来检查自己的工作。当文档本身重要时，点名 [`/technical-writing`](../../skills/technical-writing/SKILL.zh.md)，这样教程就还是教程，不会同时漂成参考手册和解释。

## 设计定型后再做计划

pstack 故意没有规划技能。当你确实想要一份写下来的计划时，等设计定型了再要：

```text
/poteto-mode turn this design into a plan. small verifiable PRs, each with its own verification steps.
```

[Multi-phase plan 剧本](../../skills/poteto-mode/playbooks/multi-phase-plan.zh.md) 会用原型把剩下悬而未决的问题定下来，然后每个 PR 写一节，每一节都以证明改动有效收尾。仅仅测试套件通过不算这种证明。计划就是交付物。剧本不会去实现它，只有你说开工，执行才开始。

对一次迁移，在提示词里把标准说清楚：

```text
/poteto-mode plan the migration of our ui library to the new styling system. small verifiable PRs, each with visual regression checks. the result must match the original exactly, bugs included.
```

"bugs included" 能防止迁移顺手悄悄修掉一些东西，那会让新旧输出无法比较。对一个要跨很多天的项目，你可以把计划提交进仓库放一阵子，好让别的智能体看到工作进展。等工作落地了再删掉它。

## 一个任务值得做多少设计工作？

你可能在想是不是每次改动都要来这一套。不是。大多数改动一样都不需要。一个大致的阶梯：

- 一个已经做完、但你心里没底的小改动，只要 `/interrogate`。
- 一个跨越函数边界或转移所有权的改动，够得上 `/architect`；当设计庞大或有争议时，它会自带 `/arena`。
- 一个独立决策，如果多几次独立尝试会有帮助——比如命名、格式或算法——直接上 `/arena`。
- 一张覆盖矩阵、一组并行检查，或一场赛道已声明的竞速，用 `/swarm`。
- 一个你跑点什么就能回答的开放问题——比如布局、耗时或某种做法——要的是原型，不是争论。
- 一个有争议且回退代价高昂的设计，先 `/architect`，发布前再 `/interrogate`。
- 跨好几个 PR 的工作要一份计划，在设计定型之后写。

`/poteto-mode` 已经在套用这个阶梯。跨越边界的工作会自行触发 `/architect`，所以你直接伸手用这些技能，主要是在你想要比默认更多或更少的审查时。

下一步：[构建改动并清理](./05-build-and-clean.zh.md)。
