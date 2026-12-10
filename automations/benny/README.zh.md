# benny

benny 为你提供两个用于 Slack issue 报告的 Cursor 自动化。一个对每条报告做分诊，另一个复现已确认的 bug，并可能准备一份小的修复草稿。

本目录中的文件是休眠状态的安装与自动化源文件。它们不会作为斜杠技能出现。

## 完成安装

1. 让 Cursor 指向 [`FOR_AGENTS.md`](./FOR_AGENTS.zh.md)，并指明目标仓库。
2. 让安装流程把整个目录合并到目标仓库的 `.cursor/automations/benny/`。它必须保留目标端独有的文件，并审阅冲突，而不是覆盖本地修改。
3. 让安装流程在目标仓库的 `.cursor/settings.json` 中启用 pstack，以获得共享依赖：

```json
{
	"plugins": {
		"pstack": { "enabled": true }
	}
}
```

4. 把用户自有的配置放在复制过来的包之外，例如放在 `.cursor/benny/`。调整 [`configuration.example.yaml`](./templates/configuration.example.yaml) 和 [`feature-map.example.md`](./skills/reproduce-and-fix-issues/references/feature-map.example.zh.md)。
5. 在启用任一自动化之前，提交 `.cursor/settings.json`、`.cursor/automations/benny/` 以及任何不含密钥的配置。
6. 在各自的编辑器中审阅每个新的自动化草稿，或更新已有的自动化。然后发送一条无害的测试报告，验证源频道里的每一条发帖都留在原线程中。
