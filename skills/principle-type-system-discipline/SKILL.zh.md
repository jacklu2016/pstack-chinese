---
name: principle-type-system-discipline
description: "在设计类型、评审函数签名，或在任何静态类型语言里写代码时适用。让非法状态无法表示，给语义化的基本类型打品牌，在边界处解析外部数据，穷尽所有变体，从权威 schema 派生类型。"
disable-model-invocation: true
---

# 类型系统纪律（Type System Discipline）

让编译器拒绝不可能的状态、不匹配的基本类型，以及未处理的变体。

- **给语义化的基本类型打品牌。** 如果两个参数共用同一种基本类型但含义不同，就给它们各自一个类型。在创建时校验一次。
- **外部数据在被解析之前是无类型的。** JSON、RPC 载荷、CLI 参数、配置、环境变量和数据库行，都要在边界处经过一个解析函数，返回带类型的模型。
- **从权威 schema 派生类型。** 当一个 schema 文件拥有某种形状时，从它派生类型，而不是手工再造一份平行的类型。

关于 TypeScript 语法，参见 **typescript-best-practices** 技能。
