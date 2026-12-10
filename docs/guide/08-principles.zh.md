# 用原则名来掌舵

pstack 以独立技能的形式提供 24 条原则。`/poteto-mode` 在每个多步任务开始时读一遍它们的索引，应用任务触发的那些，并在回复里点名每一条被应用的原则，以及它改变了哪个决定。

你不调用原则。你用它们的名字来掌舵。每个名字都指向一条智能体已经读过的完整规则，所以一个短语比一整段指令更能精确地扭转工作方向。

## 掌舵实践

假设智能体正要把一个新的适配器硬接到三个已有的适配器上：

```text
use subtract before you add. delete the obsolete adapters first, then design what's left.
```

假设它因为构建通过就宣称成功：

```text
apply prove it works. run the real import flow and show me the written records.
```

假设两个并行尝试正要写同一个分支：

```text
separate before serializing shared state. give each attempt its own worktree, no locks.
```

每个短语之所以奏效，是因为它背后的规则足够具体。智能体仍然必须在回复里说明这条规则改变了哪个决定。引用了原则却没有对应的决定，说明智能体只是点名了规则，并没有应用它。

## 24 条速览

核心原则决定要造多少，以及何时重新思考设计：

- [Laziness Protocol](../../skills/principle-laziness-protocol/SKILL.zh.md) 偏好删除，以及能解决问题的最小改动。
- [Foundational Thinking](../../skills/principle-foundational-thinking/SKILL.zh.md) 在写逻辑之前先选好核心数据结构。
- [Redesign from First Principles](../../skills/principle-redesign-from-first-principles/SKILL.zh.md) 把新需求整合进来，就好像它从第一天就在那儿。
- [Attack the Premise](../../skills/principle-attack-the-premise/SKILL.zh.md) 把两次或更多次失败的修复共同依赖的那个前提写下来，并在下一次修复之前直接检验它。
- [Subtract Before You Add](../../skills/principle-subtract-before-you-add/SKILL.zh.md) 先清掉无用的负重，再在它上面盖东西。
- [Minimize Reader Load](../../skills/principle-minimize-reader-load/SKILL.zh.md) 压掉读者必须记在脑子里的层和隐藏状态。
- [Outcome-Oriented Execution](../../skills/principle-outcome-oriented-execution/SKILL.zh.md) 让重写收敛到目标设计，而不是保留用完即弃的兼容状态。
- [Experience First](../../skills/principle-experience-first/SKILL.zh.md) 选用户拿到的结果，而不是实现上的方便。
- [Exhaust the Design Space](../../skills/principle-exhaust-the-design-space/SKILL.zh.md) 在没有先例时，做两三个互相竞争的原型。
- [Build the Lever](../../skills/principle-build-the-lever/SKILL.zh.md) 把做这项工作、或证明这项工作的脚本造出来，好让评审人能重跑它。当智能体一遍遍手工做同一件事时，让它写出它希望自己有的那个工具或技能。如果一个脚本能每次都以同样方式完成某一步，那就用脚本，把智能体留给需要判断的场合。

架构原则决定状态、校验和兼容性该住在哪里：

- [Model the Domain](../../skills/principle-model-the-domain/SKILL.zh.md) 把重复出现的规则编码进一个结构，而不是散落的条件分支。
- [Boundary Discipline](../../skills/principle-boundary-discipline/SKILL.zh.md) 在边界上做校验，信任内部类型。
- [Type System Discipline](../../skills/principle-type-system-discipline/SKILL.zh.md) 让非法状态无法被表示。
- [Make Operations Idempotent](../../skills/principle-make-operations-idempotent/SKILL.zh.md) 让重试收敛到同一个终态。
- [Migrate Callers Then Delete Legacy APIs](../../skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.zh.md) 一波做完迁移和删除。
- [Separate Before Serializing Shared State](../../skills/principle-separate-before-serializing-shared-state/SKILL.zh.md) 先去掉共享，再加协调。

验证原则定义什么算证据：

- [Prove It Works](../../skills/principle-prove-it-works/SKILL.zh.md) 验证真实产物，而不是替代物。
- [Fix Root Causes](../../skills/principle-fix-root-causes/SKILL.zh.md) 在改代码之前先复现并追到根因。
- [Sequence Work into Verifiable Units](../../skills/principle-sequence-verifiable-units/SKILL.zh.md) 每个小单元都以一个检查收尾，然后再开始下一个。
- [Test Behavior, Not Implementation](../../skills/principle-test-behavior-not-implementation/SKILL.zh.md) 断言代码使用者能观察到的东西，所以当那个行为坏掉时测试会失败，而内部实现的改动不会让它失败。
- [Explain the Number](../../skills/principle-explain-the-number/SKILL.zh.md) 在任何人相信或报告一个实测数字之前，先点名是什么限制了它，并排除它测的其实是别的东西。[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.zh.md) 把它变成七个问题，由你从真实运行里回答。

委派原则让并行工作保持清醒：

- [Guard the Context Window](../../skills/principle-guard-the-context-window/SKILL.zh.md) 把大量阅读派给子智能体，把发现留在主对话里。
- [Never Block on the Human](../../skills/principle-never-block-on-the-human/SKILL.zh.md) 在可逆的工作上继续推进，然后把结果摆出来。

还有一条元原则：

- [Encode Lessons in Structure](../../skills/principle-encode-lessons-in-structure/SKILL.zh.md) 把你重复过两次的忠告变成一条 lint、一个检查或一个脚本。[`/correct`](../../skills/correct/SKILL.zh.md) 把它应用到整个仓库，见[让它成为你的](./09-make-it-yours.zh.md#fix-the-environment-with-correct)。

别去背这个列表。现在扫一眼，等你抓到智能体做了某件这里某个名字本可以防止的事时，再回来查。词汇就是这么记牢的。

下一节：[让它成为你的](./09-make-it-yours.zh.md)。
