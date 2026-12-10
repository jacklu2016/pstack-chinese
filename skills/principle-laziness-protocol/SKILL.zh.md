---
name: principle-laziness-protocol
description: "在重构、评估 diff 规模，或想加抽象、加层、串接信号时适用。偏向删除，偏向能解决问题的最小改动。"
disable-model-invocation: true
---

# 懒惰协议（Laziness Protocol）

- **把决策集中起来。** 不要在好几个地方重复同一个选择。把它放到唯一的真实来源后面，并把结果作为一个简单的标志传下去。
- **把 diff 压到最小。** 做能解决问题的最小改动。行数更少胜过"优雅"的样板代码。
