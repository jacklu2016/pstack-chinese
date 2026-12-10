# Antigravity 中的 pstack

pstack 技能用的是 Cursor 的名字。这份参考覆盖 Google Antigravity，包括 Antigravity CLI（`agy`）、Antigravity App 和 Antigravity IDE。每个会话读一次这个文件，然后用下面的表把技能里的每个 Cursor 名字映射过去。`<pstack>` 指的是存放 `skills/` 和 `docs/` 的那个文件夹。如果某个 Cursor 字段没有对应的行，就丢掉它并说明。绝不要传入工具 schema 会拒绝的字段或值。

把 pstack 装成插件，或者装成独立的技能：

- 插件安装。运行 `agy plugin install https://github.com/backnotprop/pstack`，或者把仓库放到 `.agents/plugins/`（工作区）或 `~/.gemini/config/plugins/`（全局安装）。Antigravity 直接加载根目录的 `plugin.json`。它会注册附带的技能和 `comment-sicko` 智能体，并跳过 `agents/poteto-agent.md`，因为它的 Cursor 模型 slug 不是合法的 Antigravity 档位。插件技能输入为 `/pstack:<name>`。
- 独立技能安装。运行 `npx skills add backnotprop/pstack`，把技能装进 `.agents/skills/` 或 `~/.gemini/config/skills/`。独立技能输入为 `/<name>`。Antigravity 有一个内置的 `/swarm` 命令。插件安装用 `/pstack:swarm` 避开了这个冲突。在独立安装下，如果内置的 `/swarm` 优先，就直接读 `<pstack>/skills/swarm/SKILL.md`。

## 工具

| Cursor | Antigravity |
| --- | --- |
| `Task` | `invoke_subagent`，带 `TypeName`、`Role`、`Prompt`，以及可选的 `Model` 和 `Workspace`。用 `send_message` 给一个活跃或空闲的子智能体发消息，用 `manage_subagents` 列出或终止子智能体，用 `define_subagent` 创建一个临时子智能体。 |
| `AskQuestion` | `ask_question`。在无头的 `agy -p` 模式下它不存在，所以用纯文本问，或者遵循自主运行的规则。 |
| 打开一个 todolist，或者把步骤复制进 todolist 工具 | 3 到 12 条祈使步骤的列表用 `update_steps`。如果清单少于 3 条或多于 12 条，就把列表留在你的回复里，并在每个阶段更新它。 |
| 运行另一个 pstack 技能（`/name` 或“**name** 技能”） | 对 `<pstack>/skills/<name>/SKILL.md` 用 `read_file` 并照着做。当你要让用户输入某个技能时，插件安装写 `/pstack:<name>`，独立技能安装写 `/<name>`。 |
| `/loop` | 用 `schedule` 配 `DurationSeconds` 做一次性定时器，或配 `CronExpression` 做循环 cron，或者用 `/schedule` 斜杠命令。 |
| `control-ui` | 内置的 `browser` 子智能体（`/browser`），用于 Web UI 检查、截图，以及控制台或网络检查。需要时用 Playwright 或 CDP。 |
| `control-cli` | `run_command`。交互式 TUI 用 tmux 或 PTY。 |
| `create-skill` | 内置的 `agy-customizations` 技能（`/agy-customizations`），或者照 agentskills.io 上的 Agent Skills 格式来。 |
| `Grep`, `Glob` | 会话提供内置搜索工具时用它们，否则用 `run_command` 配 `rg`。 |

## 子智能体字段

| Cursor | Antigravity |
| --- | --- |
| `subagent_type: generalPurpose` | `TypeName: "self"`。它继承父智能体的工具集和系统提示词。 |
| `poteto-agent` | Antigravity 的插件加载器会跳过 `agents/poteto-agent.md`，因为 `model: claude-opus-5-5-xhigh-fast` 不是合法的 Antigravity 模型档位（`inherit`、`flash_lite`、`flash`、`pro`）。用 `TypeName: "self"` 启动 `invoke_subagent`。`Prompt` 以 `"Read <pstack>/skills/poteto-mode/worker.md before anything else."` 开头，然后是 `"Read <pstack>/skills/poteto-mode/SKILL.md in full, including its Principles section, before any work."` |
| `comment-sicko` | 在插件安装下，`comment-sicko` 会作为附带智能体加载（`TypeName: "comment-sicko"`）。否则用 `TypeName: "self"` 启动，并原样带上 `<pstack>/skills/no-comments/references/comment-sicko.md`，然后再给范围。 |
| `readonly: true` | `TypeName: "research"`。它跑在一个只读沙箱里，没有网络访问。当任务需要 MCP 工具或网络访问但不需要改文件时，用 `TypeName: "self"`，告诉它不要编辑文件，事后检查 `git status`。 |
| `readonly: false` | `TypeName: "self"`。它保留写工具、shell 访问和 MCP 服务器。 |
| `environment: "cloud"` | `Workspace: "branch"` 做一个隔离的克隆，或 `Workspace: "share"` 做一个共享仓库存储的隔离工作副本。点名 worker 要检出的分支或提交。 |
| `environment: "local"` | `Workspace: "inherit"`（默认）。 |
| `cloud_base_branch: <b>` | 把 `Workspace` 设为 `"branch"` 或 `"share"`，并告诉子智能体先检出 `<b>`。 |
| `run_in_background: true` | 省略。`invoke_subagent` 总是在后台运行，结束时通知你。不要轮询。 |
| `resume` | 遵循 poteto-mode 的全新子智能体默认做法。当任务必须复用一个活跃或空闲的子智能体时，用 `send_message` 给它的 `conversationId` 发消息，而不是调用 `invoke_subagent`。 |
| `file_attachments` | 在 `Prompt` 里列出文件路径。 |

## 模型

`invoke_subagent` 只接受四个 `Model` 档位：`"inherit"`、`"flash_lite"`、`"flash"` 和 `"pro"`。绝不要把 Cursor slug 或 `agy models` 的 slug 传给 `invoke_subagent`。

| Cursor | Antigravity |
| --- | --- |
| `auto` 或 `inherit-parent` | `Model: "inherit"`，或省略 `Model`。 |
| 前沿的代码、判断和文字工作（`claude-opus-*`、`claude-fable-*`、`gemini-4-neon-xhigh`） | 父对话跑的是前沿模型时用 `Model: "inherit"`，否则用 `Model: "pro"`。 |
| 快速或轻量的扫查，比如切分转录 | `Model: "flash"` 或 `Model: "flash_lite"`。 |
| `pstack-models.mdc` 规则，`~/.cursor/rules/pstack-models.mdc` | `~/.agents/pstack-models.md`。任务开始时如果它存在就读它。用上面各行把列出的每个模型映射到一个 Antigravity 档位。 |

对于评审团（`arena` 和 `interrogate`），`invoke_subagent` 选的是档位，而不是具体厂商的 slug。评审团运行会给出独立的视角，但不保证是不同的模型厂商，也不保证有跨厂商的评判者。说明这个局限，并且除非确实跑了不同的模型，否则跳过依赖厂商的交叉评判。运行 `agy models` 列出账号下精确的模型 slug。在无头 CLI 运行里，用 `agy -p --model <slug> --effort <level>` 传一个 slug。一个显式的 `/swarm` 会话支持通过 `swarm` 工具给每个 worker 固定 `model`。只有当用户调用了 `/swarm` 或已有一个 swarm 在活跃时，才调用 `swarm`。

## setup-pstack

`invoke_subagent` 选的是一个档位（`inherit`、`flash_lite`、`flash` 或 `pro`），而不是 `agy models` 的 slug。按这些改动来执行 `setup-pstack`：

- 检测。`invoke_subagent` 检测到的取值是那四个档位（`inherit`、`flash_lite`、`flash`、`pro`），外加 `inherit-parent` 和 `auto`。绝不要把 Cursor slug 或 `agy models` 的 slug 写进设置文件。
- 默认值。让角色保持 `inherit-parent`，这样子智能体继承会话模型；当用户想要档位覆盖时，把角色映射到档位。绝不要声称 `~/.agents/pstack-models.md` 在 `invoke_subagent` 上固定了具体厂商。
- 写入。写 `~/.agents/pstack-models.md`，不带 frontmatter，然后是注释行、`# defaults: 3` 行、`# budget` 行，以及第 5 步里每个角色一行。覆盖整个文件。

## 路径

| Cursor | Antigravity |
| --- | --- |
| `.cursor/skills/` | 工作区根目录以及直到仓库根目录的各级上层目录下的 `.agents/skills/`（`.agent/skills/` 是遗留写法）。 |
| `~/.cursor/skills/` | `~/.gemini/config/skills/`，Antigravity App 和 Antigravity CLI 共用。Antigravity CLI 还会读 `~/.gemini/antigravity-cli/skills/` 和 `~/.gemini/skills/`。 |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | 全局安装用 `~/.gemini/config/plugins/`，工作区安装用 `.agents/plugins/`。插件清单用 `plugin.json` 或 `.antigravity-plugin/plugin.json`。 |
| `.cursor/rules/*.mdc`，始终生效的规则 | 不带 frontmatter 的常驻规则用 `AGENTS.md` 或 `GEMINI.md`，全局用 `~/.gemini/AGENTS.md` 和 `~/.gemini/config/AGENTS.md`。规则文件也可以放在 `.agents/rules/*.md`（工作区）和 `~/.gemini/config/rules/*.md`（全局），带 YAML frontmatter（`trigger` 设为 `always_on`、`model_decision`、`glob` 或 `manual`）。Antigravity 会忽略 `.mdc` 文件。 |
| 自定义子智能体（`agents/*.md`） | 工作区智能体用 `.agents/agents/<name>.md`，全局智能体用 `~/.gemini/config/agents/<name>.md`，插件智能体用 `<plugin>/agents/<name>.md`。 |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | 本地存在该文件时用 `<pstack>/<path>`。读本地副本，绝不要去抓取。用户需要链接时把 URL 给他们。 |
| `~/.cursor/projects/<slug>/agent-transcripts/` 里的转录 | `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`（精简）和 `transcript_full.jsonl`（完整）。对 Antigravity CLI，`<appDataDir>` 是 `~/.gemini/antigravity-cli`；对 Antigravity App 和 Antigravity IDE，是 `~/.gemini/antigravity`。运行 `agy conversations list` 列出保存的对话。只读当前活跃工作区的会话。 |

## 仅 Cursor 独有的功能

Antigravity 没有 Cursor Automations、Bugbot、Cursor 云端智能体，也没有内置的 PR 工具。当某一步需要其中一个时，在回复里写一行 `Skipped in Antigravity: <step>. <reason>.`，然后继续下一步。不要停下、不要问、不要重试。当后面某一步需要被跳过的那一步产出的东西（比如一个 URL 或一个 key）时，留一个占位符，并在那一行里点明它。

| Cursor | Antigravity |
| --- | --- |
| Cursor Automations：routine、`update_state` routine 调用、`api2.cursor.sh/automations` webhook、routine 唤醒，以及 `SendToUser` 密钥请求 | 用那一行跳过。 |
| Bugbot | Bugbot 在 GitHub PR 上的评论就是普通的评审线程，所以用 `gh` 给它们做分诊。跳过那些启动、等待或配置 Bugbot 的步骤。 |
| Cursor 云端智能体 | `environment: "cloud"` 映射到 `Workspace: "branch"` 或 `"share"`，见“子智能体字段”。跳过那些需要 Cursor 云端面板或机器的步骤。 |
| 内置的 PR 工具 | 用那一步给出的 forge 命令，比如 `gh pr create`。这不算跳过，所以不要写那一行。 |
