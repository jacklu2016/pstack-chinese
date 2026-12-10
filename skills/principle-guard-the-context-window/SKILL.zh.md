---
name: principle-guard-the-context-window
description: "在上下文快被填满时适用：大输出、长文件、反复读取、扇出规划。把大批量内容路由给子智能体；在主线程里只留摘要，而不是原始载荷。"
disable-model-invocation: true
---

# 守护上下文窗口（Guard the Context Window）

**为什么：** 上下文溢出会让推理质量下降，产生压缩伪影，并让进展停滞。

**模式：**
- **给每个阶段定规模并给范围设上限。** 限制每个阶段的文件数，设定回合预算，把机制成本算进去。
