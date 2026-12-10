### Autopilot-stack

跑 Autopilot-full 剧本，但不要合并。

1. **用"停在已验证"替代第 5 步。** 当每个 PR 在当前 head 上都已验证且全绿时停下，然后把这些 PR 交给操作者。交接之后，没有操作者放行，谁都不许推送。每一拍循环的提示都要点名这个文件，这样每一拍都能看到不合并这条规则。
2. **只有当一个 PR 建立在另一个 PR 之上时才叠放它。** 这是第 3 步唯一的例外。按 `playbooks/opening-a-pr.md`，把这个 PR 的基线设为另一个 PR 的分支，而不是 trunk。用"各自 rebase 到父 PR 的分支、栈根 rebase 到 trunk"替代第 2 步里 rebase 到 trunk 的做法。下层 PR 上出现新的 head，就要重新叠放它上面的 PR；重新叠放后 `git patch-id` 没变的 PR 保留它的裁决。

**回复：** 列出每个 PR 及其裁决，用来替代"合并了什么"。
