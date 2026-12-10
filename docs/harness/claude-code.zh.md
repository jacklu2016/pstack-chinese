# Claude Code 中的 pstack

pstack 技能用的是 Cursor 的名字。在 Claude Code 里，每个会话读一次这个文件，然后用下面的表把技能里的每个 Cursor 名字映射过去。`<pstack>` 指的是存放 `skills/` 和 `docs/` 的那个文件夹。如果某个 Cursor 字段没有对应的行，就丢掉它并说明。绝不要传入工具 schema 会拒绝的字段或值。

## 工具

| Cursor | Claude Code |
| --- | --- |
| `Task` | `Agent` |
| `AskQuestion` | `AskUserQuestion`。在 `-p` 模式下它不存在，所以用纯文本问。 |
| 打开一个 todolist，或者把步骤复制进 todolist 工具 | 会话提供 `TodoWrite` 就用它。否则把列表留在你的回复里，并在每个阶段更新它。 |
| 运行另一个 pstack 技能（`/name` 或“**name** 技能”） | `Read` `<pstack>/skills/<name>/SKILL.md` 并照着做。`Skill` 工具会拒绝大多数 pstack 技能。当你要让用户输入它时，写 `/pstack:<name>`。 |
| `Grep`, `Glob` | 会话没有 `Grep` 或 `Glob` 时，用 `Bash` 配 `rg`。 |

## 子智能体字段

| Cursor | Claude Code |
| --- | --- |
| `subagent_type: generalPurpose` | `subagent_type: "general-purpose"` |
| `poteto-agent`, `comment-sicko` | `pstack:poteto-agent`, `pstack:comment-sicko` |
| `poteto-agent` 文件里的 `model:` 行 | 它存的是一个 Cursor slug。每次调用 `Agent` 生成 `pstack:poteto-agent` 时都传 `model` 和 `effort`，按“模型”表映射，这样那个 slug 绝不会到达 API。 |
| `readonly: true` | `subagent_type: "Explore"`。它保留 `Bash`，所以任务简报里还要写“do not edit files”，事后你检查 `git status`。 |
| `readonly: false` | `general-purpose`。它保留会话的 MCP 服务器。 |
| `environment: "cloud"` | `isolation: "worktree"`。点名 worker 要检出的分支或提交。 |
| `environment: "local"` | 省略。 |
| `cloud_base_branch: <b>` | 告诉 worker 先检出 `<b>`。 |
| `run_in_background: true` | 省略。子智能体默认在后台运行，结束时通知你。 |
| `resume` | 起一个新的智能体，把之前的结果粘进它的任务简报。 |
| `file_attachments` | 在任务简报里列出路径。 |

## 模型

| Cursor | Claude Code |
| --- | --- |
| `claude-<family>-<version>-<effort>[-fast]`，比如 `claude-opus-5-5-xhigh` | `model: "opus"` 和 `effort: "xhigh"`。`model` 只接受 `opus`、`sonnet`、`haiku`、`fable`。丢掉 `-fast`。 |
| 一个 `gemini-*` 或其他非 Claude 的 slug | 省略 `model`，让智能体跑在会话模型上，并说明这一点。 |
| `auto` 或 `inherit-parent` | 省略 `model`。 |
| `pstack-models.mdc` 规则，`~/.cursor/rules/pstack-models.mdc` | `~/.claude/rules/pstack-models.md`。Claude Code 会把它加载进每个新会话，所以它的角色行已经在上下文里了。如果不在，就读这个文件。如果文件或该角色的那一行缺失，就用技能默认的 slug。 |
| 一个角色值 `<model> <effort>`，比如 `opus high` | `model: "opus"` 和 `effort: "high"`。 |

## setup-pstack

Claude Code 会把 `~/.claude/rules/` 里的每个 `.md` 文件都加载进每个新会话，所以 `setup-pstack` 把它的规则写在那里。按这些改动执行它的步骤：

- 检测。检测到的模型是 `Agent` 工具 schema 里列出的 `model` 取值，每个都配一个来自它 `effort` 取值的推理强度。把真实模型写成 `<model> <effort>`，比如 `opus xhigh`。推理强度是最后一个 token，所以 budget 那一步照原样就能用。
- 默认值。用上面各行映射每个默认 slug：`claude-opus-5-5-xhigh-fast` 是 `opus xhigh`，`claude-opus-5-5-high-fast` 是 `opus high`，`claude-fable-5-2-high` 是 `fable high`，`gemini-4-neon-xhigh` 是 `inherit-parent`。
- 写入。写 `~/.claude/rules/pstack-models.md`，不带 frontmatter，然后是注释行、`# budget` 行，以及第 5 步里每个角色一行。覆盖整个文件。绝不要把角色行放进 `CLAUDE.md` 或 `AGENTS.md`。

## 路径

| Cursor | Claude Code |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.claude/skills/`, `~/.claude/skills/` |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `~/.claude/plugins/`, `.claude-plugin/plugin.json` |
| `.cursor/rules/*.mdc`，始终生效的规则 | `CLAUDE.md`，或者在没有 `CLAUDE.md` 时用 `AGENTS.md`。Claude Code 从不读 `.mdc` 文件。模型规则是例外。见“模型”。 |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | 该文件存在时用 `<pstack>/<path>`。插件附带技能、`docs/guide/` 和 `README.md`。读本地副本，绝不要去抓取。用户需要链接时把 URL 给他们。 |
| `~/.cursor/projects/<slug>/agent-transcripts/` 里的转录 | `~/.claude/projects/<slug>/<session>.jsonl`。slug 是工作区路径把其中每个 `/` 和 `.` 换成 `-`，所以 `/Users/you/proj` 是 `-Users-you-proj`。直接放在那个文件夹里的最新 `.jsonl` 就是当前会话。它的 `<session>/subagents/` 文件夹放着子智能体的转录。只读这个工作区的文件夹。 |

## 仅 Cursor 独有的功能

Claude Code 没有 Cursor Automations、Bugbot、Cursor 云端智能体，也没有内置的 PR 工具。当某一步需要其中一个时，在回复里写一行 `Skipped in Claude Code: <step>. <reason>.`，然后继续下一步。不要停下、不要问、不要重试。当后面某一步需要被跳过的那一步产出的东西（比如一个 URL 或一个 key）时，留一个占位符，并在那一行里点明它。

| Cursor | Claude Code |
| --- | --- |
| Cursor Automations：routine、`update_state` routine 调用、`api2.cursor.sh/automations` webhook、routine 唤醒，以及 `SendToUser` 密钥请求 | 用那一行跳过。 |
| Bugbot | Bugbot 在 GitHub PR 上的评论就是普通的评审线程，所以用那一步给出的 forge 命令给它们做分诊。当这个 PR 上没有 Bugbot 的检查或评论时，跳过那些启动、等待或配置 Bugbot 的步骤。 |
| Cursor 云端智能体 | `environment: "cloud"` 映射到一个工作树，见“子智能体字段”。跳过那些需要云端智能体本身的步骤，比如它的面板状态或它自己的机器。 |
| 内置的 PR 工具 | 用那一步给出的 forge 命令，比如 `gh pr create`。这不算跳过，所以不要写那一行。 |
