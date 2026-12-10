---
name: swarm
description: "扇出 N 个并行 worker，排空它们，然后返回一份报告。用于 /swarm、“swarm this”，或并行覆盖、竞速、闯关和探索。"
disable-model-invocation: true
---

# Swarm

## 开始

在启动任何东西之前，先开一个 todolist，每个阶段一条。

1. 框定
2. 扇出
3. 汇总
4. 报告

## 阶段 A：框定

1. 写明完成的判定条件，以及这批 worker 必须返回的产物或报告。
2. 选择形态。切成切片、让 N 个 worker 用完全相同的任务简报竞速，或者两者混合。对竞速或混合形态，在启动之前先声明用 `first pass`、`rank all` 还是 `best-of`。
3. 从 pstack 设置文件的 `swarm workers` 行里挑选 worker 模型（Cursor 里是 `~/.cursor/rules/pstack-models.mdc`，Claude Code 里是 `~/.claude/rules/pstack-models.md`，其他宿主环境里是 `~/.agents/pstack-models.md`）。如果文件或那一行不存在，就用 `claude-opus-5-5-high-fast`。对 `auto` 或 `inherit-parent`，省略 `model`，让 worker 跑在父模型上。如果你的子智能体工具拒绝某个 slug，就用默认的并说明。如果它连默认的也拒绝，就根据它的报错信息或你宿主环境的模型列表，用同一家族里最接近的有效 slug。对模型竞速，事先点名每一路的模型。按 **poteto-mode** 技能的 Subagents 一节，为每个子智能体挑选适合这项工作的推理强度。
4. 当 worker 要写东西时，给每个 worker 自己可写的输出。当 worker 验证或度量提交时，每份任务简报要点名确切的 SHA。度量类的任务简报还要点名方法（样本数量、一个样本是什么、顺序）。worker 把这两者都记进它的结果里。

## 阶段 B：扇出

在一条消息里启动全部 N 个 worker，带上 `subagent_type: generalPurpose`、`environment: "cloud"`、`run_in_background: true`，以及第 3 步选定的模型；对 `auto` 或 `inherit-parent` 则不设模型。只有当 worker 需要访问用户电脑上的东西时，才用 `environment: "local"`。

当某个 worker 必须从一个非默认的已推送分支开始时，传入 `cloud_base_branch`。

**其他宿主环境。** 这些参数属于 Cursor 的 `Task` 工具，`environment: "cloud"` 运行的是 Cursor 云端智能体。在别的宿主环境里，用它自己的子智能体工具：Claude Code 里的 `Agent`（`subagent_type: general-purpose`）、OpenCode 里的 `task`（`subagent_type: general`）、Codex 里的 `spawn_agent`。在那里 worker 在本地运行，所以给每个 worker 自己的工作树或输出路径。任务简报和模型保持不变。你的工具没有的参数就丢掉。如果你的宿主环境没有子智能体工具（比如没装扩展的 Pi），就自己一个接一个地跑这些 worker。

每份任务简报都要能独立成立。包含目标、范围、确切的切片或竞速分路、如何验证，以及要报告什么。报告用 `PASS`、`ISSUES` 或 `BLOCKED`，并附证据。能证明存在缺陷的 worker 报告 `ISSUES`，并列出它能证明的每一个问题，而不只是第一个。

如果某个 worker 掉线，就按 N-1 继续，并注明。

## 阶段 C：汇总

读最终结果。丢掉没有记录其任务简报所点名的 SHA 和方法的结果，并重新启动那个 worker 一次。第二次仍缺失，就记为一处缺口。缺口不算通过。对覆盖型任务，每个必需的切片都要有结果。对竞速型任务，套用事先声明的挑选规则。用 first pass、rank all 或 best-of。不要粘贴 worker 的原始输出堆。

## 阶段 D：报告

返回一份整合好的对话内报告，包含结果表、问题的一句话清单、缺口或掉线情况，以及用到了竞速规则时的规则说明。
