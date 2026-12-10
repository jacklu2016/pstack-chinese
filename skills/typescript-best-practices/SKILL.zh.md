---
name: typescript-best-practices
description: TypeScript 最佳实践。读或编辑任何 .ts 或 .tsx 文件时使用。
paths: ["**/*.ts", "**/*.tsx"]
disable-model-invocation: true
---

# TypeScript 最佳实践（TypeScript best practices）

先应用 **type-system-discipline** 原则技能。

| 规则 | 摘要 |
|------|---------|
| 可辨识联合 | 用 `kind` 字面量判别式给各个变体建模，让不可能的状态无法被表示出来。不要用一堆可选字段凑成的袋子。 |
| 品牌类型 | 用 `& { readonly __brand: "X" }` 给原始类型打上品牌，让它们不会被混用。在边界处验证一次。品牌来自会验证的类型守卫（`input is AgentId`），绝不来自 `as`。 |
| 构造式建模 | 把形状构造成非法值根本没法被构造出来。用 `[T, ...T[]]` 表示非空，`[T, T][]` 表示偶数长度，用 `start` 加 `duration` 表示一个区间。不是运行时守卫，也不是对精化类型的奢望。 |
| 最简单的全函数类型 | 只要对它的每个操作都保持全函数，就保持 `T[]`。只有当宽松类型逼出 `!`、一次断言或一句"这不该发生"的抛出时，才强化成 `NonEmpty<T>`。 |
| 用 `unknown` 而不是 `any` | 外部数据是 `unknown`。 |
| 先用 schema，再写守卫 | 在手写逐属性的类型守卫之前，先用仓库的运行时 schema 库，并从 schema 推断出类型，比如 `z.infer`。 |
| 不用 `as` 断言 | 每一个 `as` 都是一次等着发生的运行时崩溃。只在验证之后再断言。 |
| 收窄层级 | 判别式 switch > `in` 运算符 > `typeof`/`instanceof` > 自定义类型守卫 > `as`。 |
| 类型守卫 | 必须验证它声称的东西。说谎的守卫比 `as` 更糟，因为 bug 藏在一个声称安全的名字背后。命名成 `isX` 或 `hasX`。 |
| 穷尽性 | 在 default 分支里内联 `const _exhaustive: never = x;`，这样新增一个变体时编译器会报错。 |
| 用 `satisfies` 而不是 `as` | 校验值，同时不把字面量类型放宽。 |
| 边界校验 | 在数据跨进来的地方解析成具名的领域类型。`Record<string, unknown>`（不管怎么拼写）止步于那次解析。内部信任类型。参见 **boundary-discipline** 原则技能。 |
| 从 schema 派生类型 | 在声明新接口之前，先用 `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof`。 |
| 对象参数 | 传对象而不是按位置传参，让参数顺序自解释。热路径上跳过（逐帧渲染、tokenizer、解析器）。 |
| 真实测试 | 能跑的东西不要 mock。优先用框架真实的测试原语并带上泄漏/可释放检查，并在跑起来的构建里验证 UI。只 mock 本地跑不起来的东西。 |
| 结构化遥测 | 优先用结构化日志器的诊断信息，带够上下文，能从一个 id 追查下去。发布的代码里不要有 `console.log`。 |

示例：`references/patterns.md`。
