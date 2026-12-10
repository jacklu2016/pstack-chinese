---
name: no-comments
description: "生成 Comment Sicko，修复被接受的发现项，并为被声称的约束提供编码方案。"
disable-model-invocation: true
---

# 不要注释（No comments）

生成 Comment Sicko。对被接受的发现项采取行动。

尊重 Comment Sicko 的全新视角。

## 范围

用调用方给的文件或 diff。否则就用当前相对基线分支的 diff，基线分支默认 `main`，并包含工作树。

## 步骤

1. 用 `subagent_type: "comment-sicko"` 生成 `Task`。把范围传过去。按 **poteto-mode** 技能的 Subagents 一节，为这项工作给每个子智能体选推理强度。不要重复它的规则。如果你的宿主环境没有把 comment-sicko 注册为子智能体（除了装了 pstack 插件的 Cursor 之外的任何宿主环境），就改生成一个通用子智能体：Claude Code 里用 `Agent`（`subagent_type: general-purpose`），OpenCode 里用 `task`（`subagent_type: general`），Codex 里用 `spawn_agent`。它的提示词是 [`references/comment-sicko.md`](references/comment-sicko.zh.md) 原文，一字不改，然后接上范围。如果你的宿主环境没有子智能体工具，比如没装扩展的 Pi，就自己把那份提示词对着范围重新跑一遍。
2. 检查它的报告和 diff。拒绝改应用代码的编辑、越出范围的改动、受例外保护的删除、说错理由的 `MUST KILL`，以及把有意保留的代码当成有罪的标记。针对我们自己代码里意外之处的重塑标记仍然要落实。不要恢复那些注释。一个 keep 只有在能证明它说的是我们改不了的东西时才保留。审查漏掉的、带范围限定的 lint 与 TypeScript 抑制。涉及正确性或安全的抑制仍然是可执行的 `MUST KILL`。恢复删除时必须有确切的例外和限定范围的证据。在接受理由单薄的 `IMPORTANT` 或 `do not remove` 删除或保留之前，先追踪它的符号，或对它跑 `/why`。如果一个删除含糊不清，就不要恢复。如果一个 keep 被推翻或仍然含糊，就删掉它；例外是关于外部规则的 `REVIEW` keep，它要留到有人核对过那条规则为止。把它作为未决项报告。回退并重跑一份被拒绝的报告，同时点名那次失败。如果你连重跑也拒绝，就只回退其中被拒绝的发现，把它们作为未决项报告，然后继续处理被接受的那些。
3. 直接修掉那些琐碎的被接受标记：删掉一条死路径、去掉一个参数，或者改用真正的 API。如果任何修复需要确定形状，就为被接受的那批标记和周边代码跑一次 `/architect`。停在草图这一步。形状由 architect 定。第 4 步负责实现。
4. 在范围内实现最小的根因修复。移除每一个被点名的绕行方案。如果根因在范围之外，就落地范围内最小的修复，其余的作为未决项报告。**principle-fix-root-causes** 和 **principle-redesign-from-first-principles** 技能只用来指引意图。它们都不授权你扩大围栏，也不授权你去修围栏之外的实例。绝不要往上钉症状级的守卫。
5. 约束性注释会说 `do not remove`、`do not change wording`，或 `talk to X before changing`。关于我们改不了的东西的 keep 就留着。给出范围内最便宜的那一种：类型、运行时、测试或 CI lint。等交互式批准。无人值守和 eval 场景需要调用方事先批准。批准了就先编码再删除。否则就删除，把这条约束作为未决项报告，并给范围之外的工作画个草图。
6. 报告删除数量、恢复的注释、`REVIEW` keep、重跑次数、architect 草图、修复、编码提议、已做的编码、未被强制执行的约束，以及其他未决工作。
