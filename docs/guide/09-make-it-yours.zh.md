# 让它成为你的

poteto-mode 是一个人的风格。它底下的剧本、路由和模型角色，换成你的风格一样好用。本页讲：生成一个个人模式、从一次会话里沉淀经验、改造仓库让智能体不再重复犯错、精简给智能体看的文字、编写一个聚焦的技能，以及在信任一次技能改动之前先测试它。

起步要比你想的更小。第一天你不需要很多技能，甚至不需要这整个插件。平平常常地写提示词，观察智能体在哪里失败，等同一个失败出现两次时再加一个技能或一个检查。

## 用 `/automate-me` 生成你自己的模式

```text
/automate-me
```

你不用描述自己的风格，因为 [`/automate-me`](../../skills/automate-me/SKILL.zh.md) 会从你的历史里把它读出来。它会挖掘当前工作区里你最近的转录，找出重复出现的偏好——在回复、委派、验证、代码、文字和流程上你都喜欢怎么来——然后问你哪些模式确实是你自己的。它通过 Cursor 内置的 `create-skill` 流程起草 `.cursor/skills/<your-name>-mode/SKILL.md`，把草稿过一遍 [`/unslop`](../../skills/unslop/SKILL.zh.md)，再从一个工作树开出 PR，让你像审任何其他改动一样审它。

习惯漂移了就再跑一次：

```text
/automate-me update my mode skill with everything since its last edit
```

更新模式只挖掘技能上次改动之后的历史。它保留你没反驳过的规则，按新证据修订那些有变化的规则，只为新出现的模式新增小节。

## 用 `/reflect` 沉淀一次会话的经验

刚做完一个让你学到东西的任务，就运行：

```text
/reflect that took way too long. capture what we learned so the next run doesn't repeat it.
```

[`/reflect`](../../skills/reflect/SKILL.zh.md) 读转录，只保留会改变未来智能体工作的经验，并把提议分到 `Accepted`、`Rejected` 和 `Backlog` 三类。任何技能改动之前它都会等你批准。只有当一条提议会改变未来的某个决定时才批准它。一次奇怪的会话只是轶事，不是规则。

## 用 `/correct` 改造环境

当你一遍又一遍为同一个错误纠正智能体时，修复应该落在仓库里，而不是你下一条提示词里。按牢靠程度给这些选项排序：

1. 用架构或更好的数据结构让这个错误不可能发生。
2. 用类型挡住它，或者用一条 lint 或 CI 检查，其报错直接点名修法。
3. 用一个测试抓住它。
4. 把它写成文档或智能体规则。智能体跳过一条规则时什么也不会失败，所以这一条排在最后。

人工评审不在这个列表里。一个评审人必须在每个 PR 上都抓到同一个错误，这本身就是这里要解决的问题。[`/correct`](../../skills/correct/SKILL.zh.md) 来干这件事：

```text
/correct agents keep calling the database client directly instead of going through the repository layer
```

它读最近的提交、回滚、评审意见，以及那些解释绕行做法的评论，然后把错误归成几类。一类错误出现过两次才算数。它按一个提交一类的方式修掉最常出现的几类，用能生效的最高层级，并证明每个新检查在一个真实的过往错误上会失败。它还会在智能体指令文件里维护一张表，把每条规则和执行它的东西配对，这样没人执行的规则就会作为重复项暴露出来。回复会列出每一类及其证据、所选的层级，以及为什么更高一层行不通。

不带参数运行它，它会自己从历史里找出这些类。`/reflect` 和 `/correct` 分工。`/reflect` 从一次会话里改进技能。`/correct` 改造仓库，让一类错误回不来。当修复是一个新的边界时，把它和 `/architect` 配对用。[并行跑多个项目](./07-overnight.zh.md#run-many-projects-in-parallel) 里有一条提示词，能在整个仓库上同时做这两件事。

## 用 `/no-prose` 精简给智能体看的文字

```text
/no-prose
```

[`/no-prose`](../../skills/no-prose/SKILL.zh.md) 审计范围内结构松散的、给智能体看的 markdown（`AGENTS.md`、`CLAUDE.md`、`.cursor/rules/**`、`.cursor/skills/**`，以及架构文档），把机器可强制执行的说法编码成代码、类型、lint 或测试，并删掉代码或已有检查已经在执行的说法。如果还有文字留下来，它会照着 [Eval 剧本](../../skills/poteto-mode/playbooks/eval.zh.md) 跑一次 3 臂盲测消融，删掉任何达不到预先登记的精简门槛的文字。

`/correct` 和 `/no-prose` 分工。`/correct` 从反复出现的智能体错误出发，把修复编码下来。`/no-prose` 自上而下审计已有的文档、规则和技能，删掉过不了盲测消融的文字。

## 编写一个聚焦的技能

当你已经知道自己想沉淀的工作流时：

```text
/poteto-mode write a skill for verifying database migrations in this repo
```

写技能要走 [Authoring or modifying a skill 剧本](../../skills/poteto-mode/playbooks/authoring-a-skill.zh.md)，它经由 Cursor 内置的 `create-skill`，校验 frontmatter 和链接，并通过 Opening a PR 剧本把结果交付出去。给智能体看的文字比给人看的文字门槛更高，因为一句没用的话会变成未来某个智能体照做的指令。让剧本去守住这个门槛，而不是徒手写一份 `SKILL.md`。

有两种特殊情况各有自己的生成器。一个必须驱动你的应用并证明行为的技能是验证技能，所以改用 [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.zh.md) 和 [`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.zh.md)。一个用模型检验器、证明或其他验证器来检查你代码某个性质的技能是形式化验证技能，所以改用 [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.zh.md) 和 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.zh.md)。[验证并交付](./06-verify-and-ship.zh.md#prove-a-property-with-a-formal-verification-skill) 讲的就是这两类。

## 用 `/technical-writing` 按标准写文档

你交付的文字不只是技能。文档、RFC、readme、PR 描述和提交信息也是：

```text
/technical-writing review the readme changes
```

[`/technical-writing`](../../skills/technical-writing/SKILL.zh.md) 应用一套分层标准。它的目标是让一个疲惫的工程师第一遍就能读懂。它先选文档的模式（教程、操作指南、参考或说明），然后逐句打磨：谁做了什么，一句话一个意思，没有一句话能读出两种意思。用它来审你或智能体刚写的东西，或者在你要求写文档时一开始就点名它。

## 盲测一次技能改动

一次技能编辑会影响未来的每一次会话，所以要像对待它本来的那个实验那样去测它。采用别人的技能也一样。在留下它之前，先确认它让你的工作上智能体表现得更好。

```text
/poteto-mode run the eval playbook on this skill change. same task for both variants, candidates stay blind.
```

当一个技能老是做不到位，而你清楚它应该怎么做时，在同一个任务里改掉并测它：

```text
/poteto-mode update the review skill so it flags missing migrations, and eval the change.
```

一开始就要求做评测，能让这次编辑保持诚实。根据一次糟糕的会话写出来的修复，往往过拟合那一次会话，编辑次数多了技能就会漂移。评测会在它交付之前抓住这种漂移。

[Eval 剧本](../../skills/poteto-mode/playbooks/eval.zh.md) 围绕一种失败模式来设计：观察者效应。一个知道自己在被评测的智能体，表现会不一样。所以候选智能体拿到的是一个看起来自然的任务，放在清洗过的目录里，绝不出现“eval”或“candidate”这两个词，也绝不让它们知道彼此的存在。一个评判者用中性的标签给所有产出打分，是否按链条执行，则按每个候选实际读了哪些文件来评分，而不是按它自己声称的。

在接受结论之前，自己把每份产出都读一遍。如果你不同意评判者，先怀疑评分标准，再怀疑自己的判断。

## 用 `/make-bot-ui` 搭一个 bot UI

有一个情境型技能是给 Grok Bot 用户用的。[`/make-bot-ui`](../../skills/make-bot-ui/SKILL.zh.md) 会搭一个小页面，上面的按钮通过一个 webhook routine 唤醒一个 bot。比如你可以滑动浏览一个评审队列，每滑一下就让 bot 对那一条采取行动。你机器上的一个服务器保管着这个 webhook 的发送方密钥，所以密钥绝不会到达浏览器或对话里。这个技能也讲了怎么把页面暴露在 Tailscale 上。

**陷阱：**不要因为技能表现不对就在任务中途去编辑它。在它自己的 PR 里修，让任务继续走。一次技能编辑如果和功能工作缠在一起交付，评审时看不见，也无法评测。

下一节：[配方与陷阱](./10-recipes-and-pitfalls.zh.md)。
