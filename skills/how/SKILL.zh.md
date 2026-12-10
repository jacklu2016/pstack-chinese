---
name: how
description: "用于 \"how does X work\"、改动前的代码走读，以及放置 / 归属 / 分层问题（\"where should this live\"、\"which package owns this\"、\"is this the right layer\"）。解释子系统架构、运行时流程、新人上手的心智模型。动机请用 why。"
disable-model-invocation: true
---

# How

探索代码库，回答"X 是怎么工作的？"这类问题。

如果范围有歧义，就说出你的理解并去探索。用户可以纠偏。

## 1. 解释

生成一个只读的通用子智能体，让它一趟探索并解释：Cursor 中用 `Task`，带 `subagent_type: generalPurpose` 和 `readonly: true`；Claude Code 中用 `Agent`（`subagent_type: general-purpose`）；OpenCode 中用 `task`（`subagent_type: general`）；Codex 中用 `spawn_agent`。如果你的宿主环境没有子智能体工具（比如没有扩展的 Pi），就自己探索、自己写。把用户的问题和这份任务简报交给它：

> 你在为一位资深工程师写一份架构说明。探索代码库，写出一份说明，让不熟悉这个领域的资深工程师读完之后能带走一个扎实的心智模型。他们应该把架构理解到足以自信地开始在其中工作的程度。你对代码库只有只读访问权限。

## 2. 呈现

呈现子智能体的产出。为清晰起见或结合对话上下文做轻微编辑是可以的。不要大幅改写。
