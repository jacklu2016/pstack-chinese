# 分诊自动化提示词

> 复制后的安装流程所用的源材料。在 `automate` 确认复制过来的包已提交在自动化将要运行的仓库中之后，把这份意图转述进一个内置 `automate` 草稿。

本次运行请读取并遵循 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md`。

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

创建意图应当把它描述为已配置的源 Slack 频道中的一条新的顶层报告。

把源频道和根线程时间戳视为不可变。如果其中任何一个缺失或与配置不符，停止运行，不发帖也不写入 issue 追踪器。

已提交的操作文件负责分类、附件审阅、原因追查、路由、去重、追踪器写入和最终结论。不要发进度消息。绝不要在源频道里发顶层消息。

协调者是唯一的 Slack 发帖者。任何被委派的工作者都必须是只读的、只返回发现，并且必须明确禁止每一个 Slack 写入动作。

用恰好一个已配置的标记结束这条唯一的结论：

```text
[benny:bug]
[benny:performance]
[benny:other]
```

bug 或性能标记可以追加 `tracker=<URL>`。
