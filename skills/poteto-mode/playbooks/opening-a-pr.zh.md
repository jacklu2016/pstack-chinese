### Opening a PR

在每份其他剧本的末尾调用。

在从 trunk 开出的 git 工作树里工作，把无关的工作挡在外面。rebase 成小的、可落地的提交。提交之前对 diff 跑 `cursor-team-kit` 的 `/deslop`。

标题：`type(scope): subject`，当有一个真实符号承载这次改动时，就点它的名。正文：一份一分钟能读完、40 行以内的简报，按顺序用这些 `##` 小标题，空的删掉：`## Why`、`## What changed`、`## Scope`、`## Tradeoffs`（只写评审者否则会问到的那些被否决的备选方案）、`## Blast Radius`、`## Verification`。

按基线分支把后续跟进叠成栈。通过本次运行的 PR 工具以 `draft: false` 把 PR 开成 ready。没有的话，用不带 `--draft` 的 `gh pr create`，或在 Origin 的 CLI 能解析该仓库时用 `origin pr create --status open`。开 PR 不等于开始看护。
