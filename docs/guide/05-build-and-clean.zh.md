# 构建改动并清理 diff

各个构建剧本共用一条纪律。说出你观察到了什么，让剧本去索要证据。这一页讲每种常见构建任务该在提示词里放什么，然后讲让 diff 保持可评审的清理习惯。

## 用你已知的信息提示各个构建剧本

一条 bug 提示词要说出症状，并先要一次复现：

```text
/poteto-mode this command emits two records after a retry. repro first, then fix and verify.
```

一条功能提示词要说出行为，以及什么绝不能变：

```text
/poteto-mode add a --json flag. text output stays byte-identical. verify both forms.
```

一条重构提示词要在结构挪动之前先钉住行为：

```text
/poteto-mode move parsing into one module, zero behavior change. record the current output first and prove it's unchanged after.
```

一条性能提示词要说出测量值，而不是印象：

```text
/poteto-mode startup takes 1.8s on this fixture. trace it, fix the measured cause, show me before and after.
```

这些各自路由到自己的剧本（[Bug fix](../../skills/poteto-mode/playbooks/bug-fix.zh.md)、[Feature](../../skills/poteto-mode/playbooks/feature.zh.md)、[Refactoring](../../skills/poteto-mode/playbooks/refactoring.zh.md)、[Perf issue](../../skills/poteto-mode/playbooks/perf-issue.zh.md)），而剧本会补上你没打出来的那些步骤：修复前先复现、实现前先说清数据形状、重构前先钉住行为、优化前先做剖析。

要持续改善某一个数字，有 [Hillclimb 剧本](../../skills/poteto-mode/playbooks/hillclimb.zh.md)。给它指标、目标，以及尝试次数的下限，它会在一个冻结的测量宿主环境上，每次循环验证一个假设。它保留赢的改动，其余一律回滚。

两个性能剧本都会对它们的数字跑 [`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.zh.md)。Perf issue 会核验它的基线以及之后的每一个数字，Hillclimb 会在冻结之前核验它的宿主环境。[验证并交付](./06-verify-and-ship.zh.md#vet-a-measured-number-with-benchmark-checklist) 讲了什么时候该自己输入它。

有时候你在任何修复之前想先拿到原因。对一个活着的症状，比如内存泄漏、空闲时 CPU 空转，或一个视觉上的小毛病，[Runtime forensics 剧本](../../skills/poteto-mode/playbooks/runtime-forensics.zh.md) 会给正在运行的进程装上探针。对你已经抓到的剖析结果，[Trace forensics 剧本](../../skills/poteto-mode/playbooks/trace-forensics.zh.md) 会读那份产物，并把热点帧映射回源码。两者返回的都是诊断，不是修复：

```text
/poteto-mode here's a cpuprofile from the slow startup. tell me where the time goes and which source lines own it. no fix yet.
```

## 用 `/tdd` 先写会失败的测试

当一个 bug 有一条便宜的本地测试路径时，整条提示词可以只有两个词：

```text
/tdd implement
```

在上下文里，这就够了。[`/tdd`](../../skills/tdd/SKILL.zh.md) 会先写出那个因为预期中的原因而失败的最小测试，然后写修复，然后重跑测试。如果一个测试需要大动干戈地搭宿主环境，或者需要脆弱的 mock，这个技能会直说，并改用最接近的可执行检查。别在一条真实命令是更强证据的地方硬凑一个测试。

## 按名字加载 TypeScript 规则

[`typescript-best-practices`](../../skills/typescript-best-practices/SKILL.zh.md) 把类型系统的各项原则变成具体的规则：可辨识联合、边界上的 `unknown`、穷尽的变体、从 schema 派生的类型。它不会自己加载，所以当任务碰到 `.ts` 或 `.tsx` 文件时，输入 `/typescript-best-practices`。

## 提交前先清理

[Opening a PR 剧本](../../skills/poteto-mode/playbooks/opening-a-pr.zh.md) 会在每次提交之前对 diff 跑 `/deslop`，而 poteto-mode 会把 [`/unslop`](../../skills/unslop/SKILL.zh.md) 用到 PR 描述和提交正文上。`/deslop` 随 `cursor-team-kit` 插件提供，不在 pstack 里。如果你没有它，就用平实的话要求同样的结果：去掉解说性的注释、站不住脚的守卫、已经死掉的兼容路径，以及不相干的改动。

对文案，`/unslop` 接受一个目标和你有的任何额外规则：

```text
/unslop the readme changes, no emdashes
```

你会养成自己的简写。像 `unslop that, tighten it` 这样惜字如金的提示词，这个技能照样能读懂意图。

## 用 `/no-comments` 去掉注释

注释需要单独过一遍，而且不能由写下它们的智能体来过。作者会像你护着自己的注释那样护着它的注释。所以在评审之前，把它们交给一双新鲜的眼睛：

```text
/no-comments the diff
```

[`/no-comments`](../../skills/no-comments/SKILL.zh.md) 会唤起 [Comment Sicko](../../agents/comment-sicko.zh.md)，一个只读评审，它手里有一份很短的保留清单：许可证头、公共 API 上的文档注释、那些解释代码本身解释不了什么的链接、被你无法重塑的外部依赖逼出来的行为。剩下的一律删掉。你自己代码里的意外可没有这种待遇。注释会作为一条重构标记回来，`/no-comments` 会把它接受的那些标记从根因上修掉。当一条注释声称了一条约束，比如 "do not remove"，这个技能会提议把这条声称编码成类型、测试或 lint。不管哪种方式，注释都会被拿掉。

分工值得理清。`/deslop` 清理代码里的 AI 腔，`/unslop` 清理文案里的 AI 腔，而 `/no-comments` 把注释交给一个没写过它们的评审。

**陷阱：** 清理不是可选的润色。一份带着解说性注释和防御性死重量的 diff，在评审眼里就是没做完，而多出来的代码正是下一个 bug 藏身的地方。如果 diff 显得臃肿，在提交之前说一声 `deslop it`，别等评审指出来。

下一步：[验证并交付](./06-verify-and-ship.zh.md)。
