---
name: principle-separate-before-serializing-shared-state
description: "当并发的参与者可能写同一个文件、分支、键或状态对象时适用。先消除共享；只有当'一个共享的写入者'是真正的不变式时，才在结构上做串行化。"
disable-model-invocation: true
---

# 先分离，再串行化共享状态（Separate Before Serializing Shared State）

当并发的参与者可能写同一个文件、分支、键或对象时，先问他们是需要一个共享对象，还是在发布各自独立的事实。默认给每个参与者自己的文件、键、分支或状态目录，只在读取状态的地方合并。两个 worker 各自往同一个 `state.json` 里写自己的字段，仍然是共享修改。

只有当一个共享的写入目标确实是真正的不变式时，才在结构上串行化访问（锁文件、单一写入者、顺序阶段、compare-and-swap）。指令不是并发控制，而"我们需要一把锁"是一个应当先核查的坏味道。
