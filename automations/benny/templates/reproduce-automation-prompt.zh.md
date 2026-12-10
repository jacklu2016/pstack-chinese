# 复现自动化提示词

> 复制后的安装流程所用的源材料。在 `automate` 确认复制过来的包已提交在自动化将要运行的仓库中之后，把这份意图转述进一个内置 `automate` 草稿。

本次运行请读取并遵循 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`。

配置来源。只有当这个仓库相对路径已提交在同一个目标仓库中时才包含它。否则转述已配置的值。绝不要使用插件源路径或缓存路径：

```text
{{BENNY_CONFIG_PATH}}
```

触发器：

```json
{
	"source_channel_id": "{{SLACK_CHANNEL_ID}}",
	"message_ts": "{{SLACK_MESSAGE_TS}}",
	"thread_ts": "{{SLACK_THREAD_TS_OR_EMPTY}}"
}
```

创建意图应当把它描述为已配置的源 Slack 频道中的一条新的顶层报告。它应当包含已配置的仓库、默认分支、issue 追踪器、控制适配器、功能映射和草稿 PR 能力。

把源频道和根线程时间戳视为不可变。如果其中任何一个缺失或与配置不符，停止运行且不发帖。

在这个确切的线程里等待来自已配置分诊身份的已配置分诊标记。只有 `[benny:bug]` 或 `[benny:performance]` 才继续。

在尝试复现之前，必须先有已配置的控制适配器技能。通过真实 UI 两次复现那个确切的判别性症状。在不覆盖已有 PR 或提交的前提下验证它们。只有在复现被确认且满足操作文件的修复闸门之后，才尝试有界的修复。

协调者是唯一的 Slack 发帖者。每个子提示词都必须禁止 `SendSlackMessage`、`PostToSlack`、`chat.postMessage` 以及所有其他 Slack 写入操作。子任务只返回发现。

绝不要在源频道里发顶层消息。
