# 验证结果并开 PR

“能编译”不是证据。[Prove It Works 原则](../../skills/principle-prove-it-works/SKILL.zh.md) 让智能体在报告成功之前先检查真实产物，而你的工作是把“真实产物”变成可检查的。本页讲：预先声明完成条件、审查一个实测数字、为你的应用生成验证技能、对测试很少触及的性质做形式化验证、开 PR，以及把它一路推到合并。

验证是大多数智能体工作里最慢的一步，因为这一步通常要等人。让智能体自己能做，你就不再是瓶颈。跳过它，跑更多智能体只会给你更多没人检查过的工作去审。

![一架原型飞机飞过真实的测试航线，她用秒表计时，机器人拍摄并逐项核对这次飞行；终端显示 verify: pass, evidence: captured。](./images/verification.jpg)

## 预先声明完成条件

在第一条提示词里写清什么叫完成，用什么措辞都行：

```text
/poteto-mode add json output to this command. text output stays byte-identical, the json parses, both run against the sample project. show me the evidence.
```

现在智能体有三个能跑的检查，而不是一种要去满足的情绪。回复回来时，应该带着确切的命令和输出。如果某个检查跑不了，好的回复会说“无法判定”。没有证据却语气笃定的回复是个警号。

让检查与改动匹配：

- CLI 改动就跑真实命令。
- UI 改动就在运行中的应用里走一遍改动的流程。当它必须与参考图逐像素一致时，[Visual parity 剧本](../../skills/poteto-mode/playbooks/visual-parity.zh.md) 用截图与冻结的基线做 diff，而不是靠肉眼判断。
- 解析器或迁移就重放一份保存的输入。
- 性能改动就对比改动前后的 profile。
- 存储改动就把写入的值读回来。

把证据要成你自己能检查的产物：先失败的测试和随后通过的测试、一段前后对比视频、trace、截图。如果修复已经合并，就要求在 main 上再跑一次同样的检查。产物胜过听起来合理的解释，因为你可以质疑它，而不用重放整个运行。

对于你不完全放心的小 diff，[`/blast-radius`](../../skills/blast-radius/SKILL.zh.md) 会找出它在别处可能破坏什么。它找到让这个改动安全的那一个事实，并通过跑代码来证明这个事实，而不是靠论证。

## 用 `/benchmark-checklist` 审查实测数字

前后对比的数字是最容易无意中搞错的证据。热缓存、其中一侧用了 debug 构建、或者有工作根本没跑在计时区间内，这每一种都能造出一个看起来很可信的加速。在你报告或依据一个数字行动之前，输入：

```text
/benchmark-checklist vet the export speedup before it goes in the pr
```

[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.zh.md) 会问七个问题，并且每一问都要来自一次真实运行的证据：

1. 是什么限制了这个数字，为什么不是翻倍？
2. 每一侧是否都按生产环境的调优方式跑的？
3. 结果是否突破了物理上限，比如磁盘带宽或核心数？
4. 有没有报错或返回了错误的输出？
5. 交替多次运行能否复现，并给出中位数和区间？
6. 端到端看，在用户等待的那条路径上，它有影响吗？
7. 这些工作是否真的发生在计时区间内？

结论会返回：更快、更慢、测不出差别，或无法判定，并附上运行次数、区间和限制因素。当它说不出限制因素，或者有一侧没调优时，它会说无法判定。`/poteto-mode` 在 Perf issue 和 Hillclimb 剧本里已经会跑这份清单，所以只有当你在它们之外测了某个东西，或者别人的数字好得不像话时，才需要自己输入它。它是 [Explain the Number 原则](../../skills/principle-explain-the-number/SKILL.zh.md) 的可执行形态。

## 创建项目验证技能

上面那条 UI 的要点背后藏着一个真实的要求。智能体需要一个脚本化的方式来驱动你的应用。如果你的项目已经有了，那很好。如果没有，运行：

```text
/create-verification-skill
```

[`/create-verification-skill`](../../skills/create-verification-skill/SKILL.zh.md) 访谈的是仓库，不是你。它会摸清用户会碰什么、应用如何在本地启动、什么能驱动它（优先用已有的宿主环境，否则用浏览器和 CDP、PTY 或纯 HTTP）、什么证据能证明行为，以及两个实例能否并行运行。只有代码回答不了的问题，它才会问你。

它会写出 `.cursor/skills/verify-<app>/`：给智能体看的说明，包含确切的 Launch、Doctor、Drive、Evidence 和 Cleanup 小节，一个 Helpers 小节用来放它附带的任何脚本，外加 `features/` 下的一个功能地图，索引应用做了什么、什么结果能证明每个功能可用。该技能附带一份[功能地图实例](../../skills/create-verification-skill/references/feature-map-example/README.zh.md)，有一个 README 索引，每个功能一个文件，都使用四个必需的 H2。交接之前，生成器会把技能端到端证明一遍：启动、doctor 检查、驱动一个功能、捕获证据、清理，然后确认证据在清理之后还在。如果这次证明失败，就不要使用产出。

从此以后，“在应用里验证它”就是任何智能体都能执行的一步，在这个仓库里，不需要任何环境配置的对话。当你想让证据以特定形式呈现时，在提示词里点名它：

```text
/poteto-mode build the bulk-archive action. use /verify-<app> to verify your changes and show me a video and screenshots as proof.
```

```text
/poteto-mode repro this with /verify-<app>. if it repros on main, fix it and show me a video as proof.
```

验证技能跑通之后，[`/swarm`](../../skills/swarm/SKILL.zh.md) 可以按功能地图条目把一次完整验证拆开，并把结果汇总起来。一群验证者组成的 swarm 还能在足够大的样本上确认性能收益，或者在 PR 发出前对应用做模糊测试找回归。

把验证技能当作基础设施，而不是一次性用品。把它提交，这样团队里每个人、每个智能体都以同样的方式驱动应用。然后[build the lever](../../skills/principle-build-the-lever/SKILL.zh.md)。当智能体不停写一次性脚本来点应用时，改为要一个小的控制 CLI，让技能去调用它。智能体花的 token 更少，每次运行也都能重复。一个智能体用得顺手的 CLI 有这些特征：

- 少量可组合的命令，每条都做实事，而不是一堆单薄的命令。
- 任何破坏性操作都有 `--dry-run` 选项。
- 子命令逐步展开功能，而不是一次全摊开。
- 报错信息直接说该怎么做。
- 详尽的 `--help` 文本。
- 机器可读的输出，比如 JSON。

顺手把开发环境也做成可重复的：带种子的数据、测试用户，以及一条每次都以同样方式拉起环境的命令。

## 让验证技能保持诚实

应用会变，功能地图会过时。每天至少跑一次这个，最好交给一个定时自动化，这样没人需要记着：

```text
/maintain-verification-skill
```

[`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.zh.md) 会审计生成的技能：每个功能一个只读的源码阅读者并行跑，然后一次实跑，驱动地图上的每个功能。它最终只落在三种结果之一。`clean` 表示覆盖完整、没有需要交付的东西。`changed` 表示一个包含已证明修正的 PR，且只限于验证技能自己的目录。`blocked` 会点名阻塞点。它绝不改动产品代码。如果实跑发现产品回归，它会报告这个回归，而不是用改文档把它盖掉。

## 用形式化验证技能证明一个性质

验证技能证明的是你驱动过的路径。有些 bug 活在没人驱动的路径上：两次重试重叠、一把锁在写入中途过期、一个状态变更乱序到达。测试很少触及这些情况。对于这类 bug 代价高的代码，运行：

```text
/create-formal-verification-skill
```

[`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.zh.md) 从代码里挑目标：代码给出的一个承诺，破坏它会伤害用户，而测试很少触及破坏它的那个情况。它挑最强的目标，而不是最容易验证的。你也可以点名一个领域或一个 bug，让它从那里开始：

```text
/create-formal-verification-skill the job lease and retry logic. a job must never run twice at once.
```

问题决定工具。事件是否会以坏的顺序发生，适合在设计的小模型上跑模型检验器，在这方面 TLA+ 是任何语言下的默认选择。代码是否对每一种输入都行为正确，适合直接跑在代码上的验证器。如果没有验证器能跑你的语言，智能体会说明这一点，并用生成的输入去测真实代码，而不是给函数手写一个模型。一个必须在任意规模下都成立的性质，可能需要证明。智能体会告诉你它选了哪个工具以及为什么。

它验证一个性质，并展示这个性质在代码的一个破坏变体上失败，因为你从没见过的检查失败什么也证明不了。当当前代码已经破坏了这个性质时，你会拿到反例，以你代码的语言写成一串简短的步骤。性质保持原样，所以发现仍然是发现。除非你要求，否则产品代码不变。

它会写一个项目本地的技能，告诉下一个智能体某个改动是否触及已验证的代码、如何用一条命令跑这个检查，以及如何区分真 bug 和建模错误。交接之前，生成器会照着那个技能，在一个破坏该性质的临时改动上跑一遍，而检查必须抓到它。交接说明会写清验证了什么、用的哪个工具和界限、检查发现了什么，以及它不覆盖什么。通过只覆盖模型或界限，不覆盖整个系统。

该技能还会记录每个检查覆盖哪些代码，以及检查最后一次与之匹配的提交。绕过这个技能的合并和重构，会让检查在描述一段已经消失的代码上继续通过。这类操作之后，运行 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.zh.md)。它会根据代码更新验证、重跑验证、展示每个更新后的检查仍然能失败，并告诉你每次失败是验证漂移还是代码里的 bug。

## 用状态图展示行为

用模型的语言写的反例能说服你。拥有这个行为的 PM 或设计师需要用他们自己的语言看到它。运行：

```text
/statechart what the user sees when they edit a note offline
```

[`/statechart`](../../skills/statechart/SKILL.zh.md) 会画出用户所见的 Mermaid 状态图，从 TLA+ 模型生成，所以图和被检验的模型不会漂移。读者自己的规则（“离线时你绝不会看到 Synced”）会变成不变式。图会标出每个破坏规则的状态，报告会用读者的语言给出通往它的最短路径。交接之前，智能体会在真实代码里复现每条 bug 路径，这样建模错误就不会作为 bug 传到读者那里。它还会把一个 Lean 4 证明编译成引理依赖流程图和证明树，标出未证明的缺口、失败的步骤、原生代码和自定义公理。

## 开 PR

```text
/poteto-mode open the pr. small ordered commits, evidence in the description.
```

[Opening a PR 剧本](../../skills/poteto-mode/playbooks/opening-a-pr.zh.md) 从一个工作树开工，把工作 rebase 成一个个小的、可落地的提交，清理 diff，写一份一分钟能读完的任务简报作为正文，然后把 PR 开到就绪状态。堆叠的后续 PR 胜过一个越滚越大的分支。

## 用 Babysit 把 PR 推到可合并状态

一个开着的 PR 立刻就开始积攒阻塞项。检查失败、评审人评论、主干在动。把这些折腾交给 [Babysit 剧本](../../skills/poteto-mode/playbooks/babysit.zh.md)：

```text
/poteto-mode babysit this pr. get it green.
```

Babysit 盯着这个 PR，用自带的 watcher 挂在 GitHub 上，或者在可用时用 Origin CLI，并按顺序处理阻塞项：先冲突，再评审线程，最后 CI。它绝不 rebase，也不 force-push。冲突或过期的基线会带着需要 rebase 的分支回到你这里。评论分诊是带着怀疑的，因为人和机器人会把真正的发现和噪音混在同一个列表里。真正的发现会得到修复，噪音会被驳回，并把反证发到线程里。当你只想知道状态时，问小一点，Babysit 会直接回答而不启动循环：

```text
/poteto-mode check on pr 123. anything outstanding?
```

Babysit 停在可合并状态。它绝不合并，即使全绿也不合并，因为合并是另一个决定。

## 用 Shipping 落下整叠 PR

全绿不等于安全。当你准备好落地时，就这么说：

```text
/poteto-mode land the stack.
```

[Shipping 剧本](../../skills/poteto-mode/playbooks/shipping.zh.md) 在动手之前先独立验证每个 PR。每个 PR 一个全新的智能体来实地证明行为，评判一个改动的智能体绝不是写它的那个。然后 Shipping 只从底部落下连续已验证的那一串，一次一个 PR，默认走 GitHub，Origin CLI 可用时走 Origin，并报告第一个断掉这条链的 PR。一个已验证的 PR 如果压在未验证的 PR 上面，就得等着，因为合并它会把下面那个缺口一起拉进来。

下一节：[睡觉时让工作继续跑](./07-overnight.zh.md)。
