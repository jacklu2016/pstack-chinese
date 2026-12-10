### Authoring or modifying a skill

**你负责这个技能的语气。**

1. 使用你的技能编写技能：Cursor 里用 **create-skill**（内置），别处用 Anthropic 的 `skill-creator`。两者都没有时，遵循 agentskills.io 上的 Agent Skills 格式。
2. 校验技能：frontmatter 里有 `name` 和 `description`，被引用的文件存在，跨技能链接能解析。
3. 结构性的话写测试用例。主观性的就跳过。
4. 运行 **Opening a PR**。

拿不准就删。只保留能改变决策的文字。直接告诉它去做那件事，把理由省掉。只有在缺了解释规则会让人困惑时才解释。语气与范围相称。按 **encode-lessons-in-structure** 原则技能，指向结构化的来源（类型、README、配置）。通过路径委派给其他技能。不要复述。你反复撞上、却没被沉淀下来的工作流 → 提议一个新技能。

**回复：** 技能摘要、关键设计决策、校验说明。
