### Shipping

**你负责落地什么。独立验证每个 PR，只从根上落地那段已验证的连续区间，然后就别再碰这个栈。**

1. **先解析 forge，再在每个 PR 落地前独立验证它。** 默认用 GitHub CLI（`gh`）。如果 `command -v origin` 成功且 Origin 能解析该仓库，所有 PR 操作都用 `origin pr`。否则继续用 `gh` 并记录这次降级。绝不要求 Graphite（`gt`）。每个 PR 一个验证器，每个都是一个 Cursor cloud agent，用匹配的 control 技能（例如 `cursor-team-kit` 的 `control-ui` 或 `control-cli`）以用户的方式跑这个改动，对比父版本与 head，并在那个 PR 上贴出 `PASS`、`PASS+NOTES` 或 `FAIL`。只有来自没写过这段代码的智能体的裁决才算数，因为作者验的是它本来想造的东西。CI 全绿和 bot 的批准评审都不是裁决，因为两者都没以用户的方式跑过这个改动。
2. **只落地从底部根起的那段连续已验证区间。** 从最低的未合并 PR 往上走，停在第一个没有 `PASS` 或 `PASS+NOTES` 的地方。它下面的那些 PR 就是这段区间，最上面那个是天花板。已验证的 PR 若在未验证的 PR 之上，就得等，因为它没法在没有下面那段代码的情况下落地。分支既不持有也不需要那段代码的 PR，可以挪到 trunk 上自己落地。它需要先有一份新裁决，因为旧裁决是在那段代码垫在它下面时跑的，而 trunk 没有那段代码。
3. **重新核对裁决是否仍然描述的是这份代码。** 一条裁决覆盖一个 patch，而链式 rebase 会把它上面每个 PR 挪到一个新 SHA，且不会让任何检查失败。在信任一条旧裁决之前，把裁决 SHA 上的 `git patch-id` 与当前 head 比对。当两份 patch 只在测试、文档或 lint 配置上有差异时，如果那条 lane 跑的东西在两个 SHA 上除噪声外构建一致，它的结论就站得住。噪声是指在裁决 SHA 的两次构建之间也会出现的差异，或者一个内嵌的提交 SHA。把每一种噪声连同它的文件一起报出来，让读者能核对这个判断。改动本身仍然要重新跑检查和评审，因为旧裁决从没见过它。没有构建产物的 lane（比如开发服务器）证明不了这一点，所以重跑它，并把其他漂移了的东西重新验证一遍。
4. **自底向上落地，一次一个 PR。** 永远合并这段区间里最低的未合并 PR，用 `origin pr merge <pr>` 或 `gh pr merge <pr> --squash`。在 Origin 上，这条普通命令还会把你点名的那个 PR 下面的每个 PR 一并合并；在 GitHub 上，基线仍是父分支的 PR 会合并进那个分支，而不是 trunk。回头读一下 PR 确认结果（`origin pr view <pr>` 或 `gh pr view <pr> --json state,mergedAt,baseRefName`），因为合并命令可能在合并队列只是排了队时就报告成功，而请求的自动合并不等于合并。落地的 PR 读出来是 merged 且基线是 trunk，而不是它父分支。只在裁决覆盖了当前 head 的 PR 上装 `--auto`（Origin 的 merge-when-ready 或 GitHub 的 auto-merge），因为它落地的是任何处于 ready 状态的 head。合并落地之后，把基线是那个已合并分支的 PR 改指 trunk（`origin pr edit <pr> --base <trunk>` 或 `gh pr edit <pr> --base <trunk>`），把它的 patch 挪到合并结果上，并用 `--force-with-lease` 推送。裁决覆盖的是 patch，不是它的提交，所以第 3 步的 patch-id 规则决定裁决是否存活。它的检查通过且裁决存活时，合并它。
5. **它落地期间别动这个栈。** 第 4 步挪动下一个 PR 是对分支或基线的唯一改动，因为合并落地的是那一刻它的分支和基线所持有的东西，不管有没有裁决。在 GitHub 上，用 `scripts/watch-pr/watch-pr --queued-stack` 在 `/loop` 下盯着这段区间，直到它在天花板处报 `COMPLETE`。把这段区间的 PR 编号自底向上传进 `--stack-prs`，每次重启 watcher 都传同一份列表。在 Origin 上，每次 `origin pr checks <pr> --watch` 返回时用 `origin pr view <pr> --checks` 重读当前 PR，直到天花板读出来是 merged。父 PR 合并时基线移到 trunk 是预期行为，不是需要修的损坏。如果合并停滞，先弄清原因再动任何东西。
6. **停在天花板。** 延长这段区间需要新的裁决，所以那是重新走一遍第 1 步。

**回复：** 已验证的区间及其天花板、每个 PR 的裁决和出自谁、落地了什么以及你怎么确认的、以及下一个缺口需要什么。
