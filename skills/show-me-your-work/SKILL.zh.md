---
name: show-me-your-work
description: "为长时间运行或无人值守的工作保留一条可审阅的决策轨迹：一个 TSV 日志，每个决策一行（做了什么、为什么、证据、结果）。默认放在本地；当审阅者需要这条轨迹才能信任结果时再提交。用于 /show-me-your-work、自主运行或多阶段运行，或人在离开之后回头审阅的工作。"
disable-model-invocation: true
---

# Show me your work

保持一份唯一的权威日志。

## 格式

一个 TSV 文件，每个决策一行。单元格保持单行。证据是一个指针，不是文字叙述。

复制 `references/decision-log-template.tsv`（表头行）来开始一份干净的日志。列：

- **ts.** ISO8601 时间戳。
- **phase.** 阶段或工作流。
- **decision.** 选了什么或做了什么，一行。
- **why.** 用平实的话说明理由。如果是某条原则驱动的，就直白地说出来，不要写成行话标签。
- **evidence.** 证明它的链接或路径：提交 SHA、PR 编号、`file:line`，或某个产物、trace、截图的路径。绝不写成一段话。
- **result.** 结果或谓词状态：`tests green`、`reverted`、`pixel-diff 0`、`INCONCLUSIVE`、`open`。

一个示例，用平实的说法写，让审阅者一眼就能读懂。

```
ts	phase	decision	why	evidence	result
2026-05-24T09:02:00Z	frame	counted the work first, about 100 components and roughly 75 hours	wanted to know the size before starting a long run	commit 3a9f1c2	found 5 things to sort out before starting
2026-05-24T09:40:00Z	harness	took screenshots of the old version before changing anything	so we can compare old against new and catch any visual change	scripts/snapshot.sh, baseline/	saved 120 reference screenshots
2026-05-24T11:15:00Z	widget	moved the widget styles over without changing how it looks	keep the change small and the result identical	commit 7c21e0a, pixel-diff 0	looks identical, tests pass
2026-05-24T12:30:00Z	widget	threw out a helper's work because its screenshots were blank	checked the real files instead of trusting its summary	worktree reset	reverted, tightened the instructions for next time
```

## 记录一行

每一行都按你会怎么告诉同事你做了什么来写。平实的词、具体的动作，不要 AI 腔，也不要抽象的行话（**unslop** 技能同样适用于日志文本）。

使用辅助脚本 `scripts/log.sh <logfile> <phase> <decision> <why> <evidence> <result>`。它会打上 `ts`、首次使用时写表头、去掉多余的制表符/换行，并给任何以 `=`、`+`、`-` 或 `@` 开头的单元格前面加一个单引号。用一个裸 `printf` 追加一行也可以，但如果单元格内容来自生成文本或用户提供的文本，要留意那些同样的字节。

记录决策点和检查点，而不是每一个动作：选定了一条岔路、一个单元连同它的验证结果完成了、带着触发原因的转向或回滚、浮现出的阻塞、某个关卡修好了。对循环运行，每轮迭代一行。跳过琐碎和不言自明的事。

一次运行是一段智能体对话，包括它之后的回合和它的任何摘要。一次接续、一个接替的智能体，或一个新对话，都开始一次新的运行。当一次运行往一份已经有行的日志里追加时，它的第一行 phase 是 `start`，在另一个运行的 `start` 行之后它的第一行也是。所以，一个在更后面的回合里回到这份日志的运行，要先读日志最后几行，看看这期间是否有别的运行写过。`start` 行要写出它之前那些不是本次运行写下的行的 `ts` 区间，它的 evidence 要指明本次运行，比如它的 agent id。phase `start` 不作他用。

## 它放在哪

默认情况下日志是工作产物，不提交。把它放在工作目录的 `decisions.tsv`，或者在同时有多项努力并行时放在 `.audit/<task-slug>.tsv`，并且不要放进 git。

只有当工作足够庞大、审阅者需要这条轨迹才能信任结果时，才提交它。

## 规则

- 只追加。错误的判断用一行新的记录来取代它。绝不修改或删除历史。
- 优先使用由已提交脚本产出的证据，而不是手工做的一次性产物（**encode-lessons-in-structure** 原则技能）。

## 用转录记录审计日志

在运行结束、交付之前，检查日志说的是否属实。从当前工作区的会话目录读本次运行的转录记录：在 Cursor 里，是系统提示词点名的 `agent-transcripts/` 目录。在 Claude Code 里，是 `~/.claude/projects/<slug>/`（工作区路径里每个不是字母或数字的字符都换成 "-"）。在 Pi 里，是 `~/.pi/agent/sessions/--<slug>--/`。在 Codex 里，是 `~/.codex/sessions/` 下第一行 `payload.cwd` 等于工作区路径的那个文件。不要在每个项目的目录上做通配。那会读到无关的私人对话。把本次运行的各行与实际发生的事逐一对照。这些行的每一段都从本次运行的某个 `start` 行开始（如果这份日志是本次运行创建的，就从第一行开始），到另一个运行的下一个 `start` 行结束：

- 检查每一行都对应一个真实的决策或动作。
- 检查每一行的证据都能解析出来，并且确实展示了该行所声称的内容。
- 影响了工作但没被记录的岔路、转向或被放弃的方案，是一处缺口。把它补上。

纠正日志，而不是纠正说法。这项审计绝不修改或删除任何一行，哪怕是编出来的。当某一行既没记录真实的决策也没记录真实的动作，或者它的声称或证据有误时，就新增一行，用实际发生的事和一个能解析的指针取代它。这项审计不检查本次运行各段之外的行。如果本次运行自己的工作显示其中某一行有误，就像对待任何错误判断一样取代它。

## 轨迹的跨模型审阅

在交付之前，用另一个厂商的模型（不是做这项工作的那个）启动一个子智能体。自我审阅不能替代它。子智能体读审计轨迹和本次运行的转录记录，然后标出用户应该留意的地方。不是把工作重做一遍，而是扫一遍哪里不够理想或有风险。按 **poteto-mode** 技能的 Subagents 一节，为每个子智能体挑选适合这项工作的推理强度。

- 记录时证据薄弱或缺失的决策。
- 被跳过的验证步骤，或在转录记录里没有证据却声称做过的验证。
- 事后看来有风险的选择（操之过急、范围蔓延、掩盖症状）。
- 用户随便扫一眼会漏掉的缺口。

凡是产出了轨迹的运行，它的每条回复都以一个"Attention"小节结尾。先单独一行写审阅者的模型（`reviewed by <model>`），然后逐条列出标记，指向具体的行或时刻。"No flags"是有效取值。模型名不是。

## 审阅这条轨迹

从上到下读，跟着证据指针走，抽查。GitHub 会把已提交的 TSV 渲染成表格。`column -s$'\t' -t decisions.tsv` 会在终端里把它渲染出来。

## 组合使用这个技能

其他技能把它们的审计轨迹路由到这里，而不是自己发明一套。按名字引用它，让它拥有格式。不要重述这些列。
