# pstack 指南

当你不再对智能体事无巨细地发号施令时，pstack 的效果最好。你描述你想要什么，以及你凭什么判断它做完了。`/poteto-mode` 负责挑选剧本，在各个步骤需要时调用其他技能，并把证据摆给你看。本指南用贴近真实的提示词来教你养成这个习惯。

你将学到：

1. [安装 pstack](./01-setup.zh.md)。装好插件，选好你的模型。
2. [通过 `/poteto-mode` 分派工作](./02-poteto-mode.zh.md)。给它一个目标，看它挑一个剧本。
3. [理解代码](./03-understand.zh.md)。先做一次只读调查，再在你动手改任何东西之前用 `/how`、`/why`、`/teach` 和 `/recall`。
4. [设计改动](./04-design.zh.md)。在代码定型之前，用 `/architect`、`/arena`、`/swarm`、`/interrogate`，以及原型和计划。
5. [构建改动并清理](./05-build-and-clean.zh.md)。各个构建剧本、`/tdd`、`/unslop` 和 `/no-comments`。
6. [验证并交付](./06-verify-and-ship.zh.md)。在真实应用上证明行为，对测试很少触及的部分做形式化验证，用 `/benchmark-checklist` 核验数字，然后开一个聚焦的 PR 并把它推到合并。
7. [睡觉时让工作继续跑](./07-overnight.zh.md)。循环之前先建立信任、一份过夜契约、一份可审计的决策日志，以及能扩展到单个智能体之外的 Projects 与自动化。
8. [用原则名来掌舵](./08-principles.zh.md)。在任务中途扭转智能体方向的那 24 个名字。
9. [让它成为你的](./09-make-it-yours.zh.md)。你自己的模式、用来纠正重复犯错的 `/correct`，以及如何测试一次技能改动。
10. [配方与陷阱](./10-recipes-and-pitfalls.zh.md)。可以直接抄的提示词，以及可以跳过的错误。

第一次请按顺序读。之后每一页都可以独立阅读。

当你卡住了，或者分不清该用哪个技能时，带着你的问题输入 [`/poteto-help`](../../skills/poteto-help/SKILL.zh.md)：

```text
/poteto-help which skill should i use to review this branch?
```

它会给出答案，递给你一条可以发送的提示词，并附上答案出处的技能或指南页面。它不会直接开工，因为一次 pstack 运行要花真实的 token，所以等你准备好了再发那条提示词。只有你输入它，它才会运行。

## 如果你只记住一件事

用你自己的话，给智能体一个目标和一种检查方式：

```text
/poteto-mode the export writes duplicate rows when a retry lands mid-run. repro first, then fix and verify.
```

你不需要说出剧本名，也不需要列出技能清单。"repro first" 加上一个可检查的结果，就是 `/poteto-mode` 所需的全部路由信号。它会匹配上 Bug fix 剧本，把步骤抄进待办列表，并在每个步骤触发时调用正确的技能。

下一步：[安装 pstack](./01-setup.zh.md)。
