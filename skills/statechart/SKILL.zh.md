---
name: statechart
description: "用 TLC 检查 TLA+ 模型或用 Lean 4 证明，并把它画成 Mermaid。对 TLA+ 报告最短 bug 路径；对 Lean 4 报告通俗英文的引理图、证明树、缺口、失败步骤、原生代码和自定义公理。用于 /statechart。"
disable-model-invocation: true
---

# Statechart

用操作者的话，画出 TLA+ 系统如何在状态之间迁移，或 Lean 4 证明如何运作。

## 运行

`scripts/statechart` 用 Node 22.18 到 22.x、Node 23.6 或更高版本、Bun 1.1.5 或更高版本、或 Deno 2.0 或更高版本运行 `scripts/statechart.ts`。在原生 Windows 上，用 Node 22.18 到 22.x 或 Node 23.6 或更高版本运行 `node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts`。第一个位置参数选择 TLA+ 或 Lean 4 模式。两种模式下 `--out DIR` 都必须是新建的或为空的。

### TLA+ 模型

在仓库之外的临时文件夹里工作，写一个 TLA+ spec 及其配置，然后运行：

```sh
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

第一次 TLA+ 运行会用 mise 安装 TLC 和 Java，需要联网。`--tactics` 只适用于 `.lean` 文件，对 `.tla` 输入会以 2 退出。

### Lean 4 证明

针对固定在 Lean `v4.34.1` 的 `.lean` 文件运行，或针对没有 `lean-toolchain` 的独立 `.lean` 文件运行：

```sh
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM` 接受完整的声明名，或 `FILE.lean` 中唯一的点号后缀。不安全的声明和非定理定义会以 2 退出。
- 把 `--out` 指向仓库之外的临时文件夹，让图表不落在你的检出目录里。不带 `--out` 时，输出写到 `FILE.lean` 旁边的 `<short-theorem>-proof`。
- `--view FILE` 把一个通俗英文视图模块应用到 `lemmas.mmd` 和 `proof.mmd`。
- `--tactics` 在 `proof.mmd` 的方框里显示原始 Lean 策略行。
- `--config` 只适用于 TLA+ spec，对 `.lean` 输入会以 2 退出。
- 工具链查找依次检查 `LEAN_SYSROOT`，然后是包根目录下 `PATH` 上的 `lean` 和 `lake`，然后是固定在 `v4.34.1` 的 `mise` `http:lean` 安装。解析出的每个二进制都必须报告 `v4.34.1`。任何其他固定版本或版本号都以 2 退出。
- 在 Lake 包上运行会就地调用 `lake setup-file`。`lake setup-file` 会写入已被 gitignore 的 `.lake/` 文件夹，并且当包没有 `lake-manifest.json` 时可能会创建它。先把 Lake 包复制到临时文件夹，这样 `.lake/` 就不会落在你的检出目录里。

## TLA+ 工作流

### 写 spec

- 把操作者认可的每条规则写成一个 `INVARIANT`。规则可以检查一个界面、一个结果、一个存储的值或一条消息。规则需要什么变量就加什么变量，绝不要为了让规则成立而削弱它。
- 把 `Next` 写成动作的析取，例如 `YouPressPlay \/ YouPressStop`。否则 TLC 会把每一步都命名为 `Next`。
- 没有出边的状态会破坏 `NoDeadlock`，即使它是一个合法的终止状态。如果某个 `INVARIANT` 或 `PROPERTY` 已经用了 `NoDeadlock`，规则名就是 `CHECK_DEADLOCK`。给 `Next` 加一个空的终止状态动作，例如 `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`，并在 `step()` 里给它加标签。

### 选择 TLA+ 图表

把操作者的状态标签、箭头标签、阶段、颜色和标题放进一个 `--view FILE` 模块。它的 `state(vars)` 导出决定图表形状：

- 字符串画扁平图表：`export const state = (v) => (v.paid ? "Paid" : "Paying");`
- 数组画父状态：`export const state = (v) => v.main.split(".");`
- 对象为每个键画一个并行区域：`export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

用操作者看到或关心的东西给状态加标签，例如 "Paying" 或 "Lease held, write pending"，不要用变量名。在 `vars` 里，TLA+ 序列是从 1 开始编键的对象，所以 `v.pc[1]` 就是 `pc[1]`。集合是数组。

导出 `step(action, from, to)`，根据 TLC 动作名以及前后的 `vars` 给箭头加标签。写操作者看到发生了什么，例如 "you press play" 或 "the connect fails"，不要写代码或 TLA+ 动作名。当两个动作产生相同的图表迁移时，给它们相同的标签，让它们共用一条箭头。

当一步需要条件时，用操作者的话把条件追加在方括号里，例如 `you press play [while the file loads]`。在区域图里，其他区域的条件不要写方括号。命令会自动补上其他区域的条件，例如 `[when Offline]`，自定义的方括号会覆盖它们。当一个没有标签的值决定目标状态时，在标签里点名这个结果，例如 "the roster read fails"。

视图还可以导出三个可选属性：

- `group(vars)` 返回一个阶段名。当一个图表状态背后的模型状态属于不同分组时，它不上色。
- `colors` 把每个分组名映射到 `blue`、`orange`、`purple`、`yellow`、`teal`、`tan` 或 `pink`。
- `title` 设置图表标题。

让 `state()`、`group()` 和 `step()` 只依赖它们的参数。命令对每个模型状态最多调用一次 `state()` 和 `group()`，对每一步最多调用一次 `step()`，并且把这些结果同时复用于图表和 `report.md`。

图表会省略停留在同一个状态标签内的步骤。当操作者必须看到这样一步时，就拆分标签。

目标是 20 条箭头以内。先粗化 `state()` 的标签。合并行为相似的值，去掉操作者不需要的细节，例如一次返回后不改变任何东西的在途调用。保留每一个 bug 路径状态和每一个标记。绝不要把 `breaks` 状态变成 `mayBreak`，也绝不要合并破坏不同规则的状态。如果图表仍然太拥挤，就在不需要的步骤上让 `step()` 返回 `null`，例如一个全局重置或一条重复箭头。隐藏步骤时，遵守四条规则：

- 让每个图表状态都能从某个起始状态沿箭头到达。
- 让模型中能走的每个图表状态至少保留一条出箭头。
- 一条箭头背后的步骤要么全隐藏，要么全不隐藏，这样你才不会收窄它的条件。
- 在交接时列出被隐藏的步骤。

### 读 TLA+ 报告

- 当一个状态背后的每个模型状态都破坏某条规则时，它得到 `breaks`；只有部分破坏时得到 `mayBreak`。Legend 按标记列出被破坏的规则，并把多条规则合并到一个标记上，所以要在交接里说明哪个状态破坏了哪条规则。在区域图里，当包含某个状态的所有区域状态组合都可能破坏某条规则时，该状态得到一个标记。当某个组合可能破坏一条规则而其中没有任何状态带标记时，该组合里的每个状态都得到标记。
- TLC 会越过被破坏的状态继续探索，所以图表包含 bug 之后的状态，无界模型可能永远跑下去。把常量保持得小一些，或者加一个 `CONSTRAINT`。
- 使用 `VIEW` 或 `SYMMETRY` 时，TLC 会把等价状态折叠成一个代表。箭头可能指向那个代表，而不是这一步实际到达的状态，`report.md` 会在发生这种情况时注明。
- TLC 会检查越过 `CONSTRAINT` 或 `ACTION_CONSTRAINT` 之后的状态上的规则，但不会探索它们，也不会检查它们的死锁。只有当最短 bug 路径终止于越界状态时，图表才画这个状态，`report.md` 会给出那条路径。TLC 也会在 `ACTION_CONSTRAINT` 排除的步骤之后检查规则，即使另一条路径能到达下一个状态。只有当最短 bug 路径以被排除的步骤结尾时，图表才画这一步。
- 命令按写好的配置用一个 worker 运行 TLC。当一条规则被破坏时，它去掉那条规则并重跑 TLC，直到没有规则被破坏。第一次破坏之后的重跑在 100,000 个不同状态处停止。如果重跑撞到这个上限或因错误停止，`report.md` 会在 "Rules not checked" 下列出被跳过的规则，图表则不给它们打标记。这些规则可能成立也可能被破坏。把被破坏的规则从配置里去掉，或者缩小模型来检查它们。因为上限模块会改变 TLC 的变量顺序，`PROPERTY` 重跑可能返回不同的反例。
- `tlc.out` 保存 TLC 在写好的配置上的输出。当图表省略了某条被破坏规则的 bug 路径时，`tlc-RULE.out` 保存找到它的那次运行的输出。当 Java 带 `-XX:+UseParallelGC` 运行且 TLC 重复它的第一条警告时，`tlc.out` 只记录一次那条警告，因为 TLC 会从 `-tool` 输出里省掉重复的那条。

## Lean 4 工作流

一次运行会把 `FILE.lean` 展开一次，并向 `--out` 写入最多四个文件：

- `lemmas.mmd` 画定理依赖的 `flowchart TD`，上限 60 个节点。每个引理先给出它的文档字符串摘要（在词或分句边界处截断），位于它的短名上方，图例注明 `Arrows mean uses`。实线边只跨越编译器辅助定义。虚线 `via def` 边跨越用户定义、opaque 或归纳类型。粗边追踪最短的未证明路径。
- 当定理有策略步骤时，`proof.mmd` 画证明树 `flowchart TD`，上限 40 个块。方框省略类型和绑定变量前导，并从嵌套拆分里去掉像 `mp.` 这样的重复父前缀。它们把标准 Lean 情况标签 `mp`、`mpr`、`inl`、`inr`、`zero`、`succ`、`nil`、`cons`、`true` 和 `false` 译成通俗英文。不带 `--tactics` 时，方框省略原始策略脚本，只显示断言、新增的局部假设、被调用的引理和结果：`Proven`、`Unproven gap (sorry)`、`Failing step`、`Open goal` 或 `Depends on unproven gap`。
- `report.md` 列出审计结论、最短未证明路径、完整公理列表、每个块未截断的假设、目标和策略脚本、引理陈述，以及限定到目标定理的 Lean 诊断。
- `facts.json` 保存来自 `scripts/lean/Extract.lean` 的 `format: 1` JSON。

### 写 Lean 4 视图

把通俗英文的标题、断言摘要、分组名和分支描述放进一个 `--view FILE` 模块：

- `title` 是一个字符串，或 `{ lemmas?: string, proof?: string }`。
- `lemma(info)` 返回一个通俗英文字符串、`{ label, group?, hide? }`、用于隐藏一个干净的辅助引理的 `null`，或 `undefined`。
- `group(info)` 返回一个通俗英文的子图标题以替换原始模块名、`null`，或 `undefined`。
- `branch(info)` 为证明树节点返回一个通俗英文字符串，或 `{ label, detail? }`。`info` 带有稳定的 `id` 值，例如 `"root"` 和 `"root.0"`，以及 `goal`、`newHyps`、`tactics`、`lemmas`、`status`、`caseTag`、`rawCaseTag`、`depth`、`isRoot`、`isLeaf` 和 `times`。当 `times > 1` 折叠了目标不同的分支时，`info.goal` 是 `""`，`info.newHyps` 为空。
- `caseLabel(tag, info)` 为一个拆分分支返回通俗英文的边标签，或 `undefined`。

编译器强制三条健全性规则：

- 视图绝不能隐藏目标定理、任何带 `sorry` 或失败步骤的节点、任何自定义公理、任何原生计算节点，或任何依赖未证明缺口或公理的引理。如果视图试图隐藏其中之一，命令会以 2 退出。
- 视图绝不能改变信任类别，也绝不能把未证明的分支变成绿色。状态类别、红色或琥珀色形状、粗边和信任徽章始终来自 Lean 事实。
- 当视图隐藏一个干净的辅助引理时，编译器会跨过它搭接传递依赖边，保留全部公理以便 `checkAxioms` 仍与 `Lean.collectAxioms` 一致，并在图表图例和 `report.md` 里记录被隐藏的数量。

### 退出码与信任边界

- 退出 `0` 表示一个闭合证明，最多用到 `propext`、`Classical.choice` 和 `Quot.sound`。
- 退出 `1` 表示一项审计发现：`sorry`、目标定理里的失败步骤、开放目标、未检查的原生代码（例如 `native_decide` 或 `Lean.ofReduceBool`），或自定义公理。
- 退出 `2` 表示参数无效、`--view` 导出有问题或违反健全性、不支持的 Lean 固定版本、带 `module` 头的文件、定理缺失或有歧义，或 `checkAxioms` 或 `checkTree` 不变式失败。
- 退出 `130` 或 `143` 表示 `SIGINT` 或 `SIGTERM` 中止了运行，杀掉了 worker 进程组，并且什么都没写。

策略提取会展开包代码，所以 Lean 图表是解释证明，不能替代独立的构建或公理验证关卡。

## 展示图表

对 TLA+ 展示 `chart.mmd`；对 Lean 4 先展示 `lemmas.mmd`，把 `proof.mmd` 作为可选的下钻；都以 `mermaid` 代码块的形式展示。

对 TLA+，图表预算是在写好的配置上由 TLC 统计的 500 个状态。超过 500 个状态时，命令只画 bug 路径，并且在没有规则被破坏时不写 `chart.mmd`。它仍然检查每条规则，`report.md` 会给出状态数和每条 bug 路径。缩小模型以画出整张图。

当操作者要求图片，或图表大到无法以文本阅读时，按 `references/render.md` 用 Pele 渲染图表。除非操作者要求，否则不要用其他渲染器。

## 交接

把每张图表、它的 Mermaid 文本，以及把这些文件重新生成到一个新的 `--out` 文件夹的命令交给操作者。

- 对 TLA+，每个 bug 加一行，写明规则、操作者对那条规则的表述，以及来自 `report.md` 的编号路径。说明模型省略了什么，以及被 `--view` 隐藏的任何步骤。
- 对 Lean 4，先给出通俗英文的引理图 `lemmas.mmd`，并把 `proof.mmd` 作为可选的下钻附上。列出每条未证明路径和来自 `report.md` 的退出结论，并注明被 `--view` 隐藏的任何辅助引理。

当 TLA+ 模型描述的是代码时，把每条 bug 路径对照真实代码重放成一个测试或现场复现，每个动作一步。如果某个 bug 没有出现，就把这个模型当作错的，直到你证明它没错。
