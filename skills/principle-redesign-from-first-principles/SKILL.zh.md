---
name: principle-redesign-from-first-principles
description: "在把一项新需求集成进现有设计时适用。"
disable-model-invocation: true
---

# 从第一性原理重新设计（Redesign From First Principles）

集成一项改动时，不要把它硬接到现有设计上。要重新设计，就好像这个需求从一开始就是一个基础假设。

- 读完所有受影响的文件，并理解当前设计
- 问："如果带着这个新需求从零写起，我们会做出什么？"
- 把改动传播到每一处引用：类型、文档、示例、理由说明部分
- 先想清楚整个重新设计，再增量交付

这是在把改动集成进现有设计时保留选择价值的方法。
