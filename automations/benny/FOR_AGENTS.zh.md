# benny 自动化意图

## 我想自动化什么

我想要两个在同一个 Slack issue 频道里协同工作的 Cursor 自动化。

### 自动化 1：分诊 issue 报告

- 触发：当我配置的源 Slack 频道里有人发出一条新的顶层报告时，我希望这个自动化从那条报告开始运行，并保留它原始的线程坐标。
- 行为：我希望它读取线程和附件，把报告分类为 bug 或性能问题、功能请求、疑问或反馈，或者转派，并在路由之前追查可能的责任层。
- 追踪器：我希望它在我配置的追踪器中搜索重复项、更新有把握的重复项，并且只为明确的全新 bug 创建工单。
- 工具：我想要 Slack 线程读取与回复权限、我配置的追踪器集成，以及我可选的路由映射。
- 结果：我希望在源线程里恰好有一条回复，包含简短结论和 `[benny:bug]`、`[benny:performance]` 或 `[benny:other]`。bug 或性能标记可以带上追踪器 URL。
- 边界：我绝不希望这个自动化在源频道里发顶层消息。

### 自动化 2：复现并修复已确认的 bug

- 触发：我希望这个自动化从同一条新的顶层报告开始，或者从安装时选择的另一种受支持的触发方式开始，然后等待原始线程中可信的分诊标记。
- 闸门：我希望它在有人明确负责修复时停下。如果已有的 PR 或已合并的提交可能修复了该报告，我希望它做验证，而不是做一个竞争性的改动。
- 行为：我希望它使用我配置的控制适配器和功能映射，通过真实 UI 两次复现完全相同的症状，并捕获截图、视频和一次只读的状态交叉核对。
- 修复：我希望它在不覆盖已有 PR 的前提下验证它们。在复现被确认之后，它可以尝试一次有界的根因修复，在测试成本低时使用 tdd，对影响面做冒烟测试，并且只有在前后对照证据通过时才开出一个草稿 PR。
- 工具：我想要 Slack 线程读取与回复权限、仓库与历史访问权限、草稿 PR 创建、我配置的追踪器，以及我的控制适配器。
- 结果：我希望在源线程或可选的运维线程里得到证据和经过验证的结果，外加一个可选的草稿 PR。更新应当简洁。
- 边界：我绝不希望这个自动化在源频道里发顶层消息。

### 共享规则

- 我希望源频道和根线程坐标在整个运行期间保持不变。
- 我把工具类机器人和调试机器人当作证据，而不是委派对象或修复责任方。
- 我允许子智能体帮忙，但它们不能向 Slack 发帖，也不能接收 Slack 凭据。
- 我希望这整个包提交在目标仓库的 `.cursor/automations/benny/`。它的 `SKILL.md` 文件是直接的自动化指令，不是已注册的插件技能。
- 我希望仅为了 `why`、`tdd`、`unslop` 和必需的原则技能这类共享依赖，通过目标仓库已提交的 `.cursor/settings.json` 启用 pstack。
- 我希望每个线上自动化提示词直接读取它已提交的操作文件。我不希望出现插件缓存路径、复制的摘录或斜杠技能发现。
- 我把用户自有的配置、功能映射、路由映射和密钥放在 `.cursor/automations/benny/` 之外，这样刷新包时不会覆盖它们。
- 我希望两个自动化在频道坐标、追踪器访问、控制适配器或功能映射缺失或不确定时失败关闭。
- 我只要草稿 PR。不要合并或部署。

### 我的配置

- 源 Slack 频道：`<channel>`
- 可选的运维频道：`<channel or none>`
- 仓库和默认分支：`<repo>`, `<branch>`
- 追踪器：`<type, team, project, labels, intake status>`
- 路由映射：`<path or none>`
- 分诊身份：`<slack identity>`
- 控制技能：`<configured skill or adapter>`
- 功能映射：`<committed same-repo path outside the copied pack, or behavior to paraphrase>`
- 模型：`<triage, reproduce, code, media review>`
- 状态 emoji 字符串：`<seen, reproducing, reproduced, blocked, fixing, failed, pull request opened>`
- 预算：`<polling, verdict wait, follow-up, repro, rejection, fix>`
- 可选的 bot token 能力：`<none, file download, or editable operations status>`

从 [`configuration.example.yaml`](./templates/configuration.example.yaml) 和 [`feature-map.example.md`](./skills/reproduce-and-fix-issues/references/feature-map.example.zh.md) 入手。把它们复制到本包之外并填写，例如放在 `.cursor/benny/` 下。把密钥值放在密钥管理器或环境变量里。

## 给智能体

人类通过让 Cursor 指向本文件进入安装流程。不要寻找或调用发现的 benny 斜杠技能。

1. 询问哪个仓库将运行这些自动化。
2. 把包含本 `FOR_AGENTS.md` 的目录当作源包。
3. 把整个源包合并进 `<target-repository>/.cursor/automations/benny/`。
4. 保留目标端独有的每个文件。绝不删除无关文件，也绝不覆盖用户自有的配置、功能映射或路由映射。
5. 当源管理的路径上已存在的目标文件与源不一致时，审阅 diff 并在不舍弃本地修改的前提下合并。如果归属不明确，先停下并询问，再替换它。
6. 验证复制后的 `FOR_AGENTS.md` 和 `skills/setup-benny/SKILL.md` 存在于目标仓库中。
7. 直接从目标仓库读取并遵循 `.cursor/automations/benny/skills/setup-benny/SKILL.md`。

我要你把下面这段条目合并进目标仓库的 `.cursor/settings.json`：

```json
{
	"plugins": {
		"pstack": { "enabled": true }
	}
}
```

保留每一个无关的设置和插件。当现有文件使用 jsonc 时，保留注释和合法的 jsonc 语法。

我要由一个以目标仓库为根的全新智能体来做验证。确认 pstack 的 `why`、`tdd`、`unslop` 以及 benny 用到的原则技能在项目作用域内可解析。不要把当前会话加载的技能或用户作用域的安装算在内。

如果项目作用域的插件不可用，或者任何共享依赖无法解析，停下来并说明哪里失败了。不要把 `.cursor/automations/benny/skills/` 加进插件清单，也不要指望它的文件出现在斜杠技能列表里。

告诉我：`.cursor/settings.json`、`.cursor/automations/benny/` 以及任何被引用的不含密钥的配置，必须在启用任一自动化之前提交。在我明确要求之前，不要创建或更新自动化。

首次创建时，对分诊和复现修复各使用一次内置的 `/automate`。在开始第二个自动化之前，先完成第一个自动化的草稿审阅、批准、就绪检查和 Automations 编辑器交接。

把这份意图和最终配置转述进每个草稿。分诊提示词必须读取并遵循 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md`。复现提示词必须读取并遵循 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`。只有在 `/automate` 确认这些路径已提交在自动化将要运行的仓库中之后，才使用这些仓库相对路径。

对于已有的自动化，不要用 `/automate` 去检查或更新它们。先验证配置，然后使用复制过来的安装文件里那份简洁的字段清单，这样我就可以在各自的编辑器里直接编辑每个自动化。不要创建重复项。
