### Worktree and simulator cleanup

1. 先快照再审计。记下 `df -h /`，然后跑 `scripts/worktree-audit.sh [-b <pr-base-ref>] [repo-path]`（principle-build-the-lever）。不带 `-b` 时它拿 `MERGED` 去对 `origin/HEAD`，所以当 PR 指向另一个分支时要传 `-b origin/<branch>`。它从 `git worktree list` 读路径，绝不手打，因为手打的 `myrepo-worktrees/x` 会漏掉住在 `.cursor/worktrees/myrepo/x` 的那个（principle-encode-lessons-in-structure）。它按大小、存在时间、合并状态、未提交的工作、PR 状态、以及最近碰过它的那个对话给每个工作树分类，然后建议一个桶。transcript 扫描很慢，所以放到后台跑。
2. 桶是建议，不是许可。被钉住和活跃的对话才是真实产物（principle-prove-it-works）。从用户或侧边栏拿到那一组，并逐一交叉核对每个候选。这个杠杆曾把用户钉住的工作树标成 `safe`，所以钉住的那一组优先。
3. 删除前先核实是否在用。对每一行 `verify-recent-chat`，或任何你存疑的，扇出子智能体去读 transcript，报告那个对话是否被钉住或仍在进行，以及它碰了哪些工作树（principle-guard-the-context-window，transcript 体积很大）。一个被钉住的对话会通过后台子智能体把 arena 和复现用的树派生到兄弟工作树里，即使它们的名字从没出现在侧边栏，那些也在用。按子智能体一节，为每个子智能体挑选适合该工作的推理强度。
4. 遇到不可逆的损失就停下。`wip:N` 是 N 处已跟踪的未提交编辑。先把 diff 摆出来并拿到决定，因为删掉一个干净的工作树还能从它的分支恢复，而未提交的工作就没了。`scratch:N` 是未跟踪的用完即弃的东西，可以放心丢，但要点名那些文件。按自主，干净、已合并且不在用的继续。`wip` 和在用的暂停。
5. 清理已确认的那一组。对每个路径，`git worktree remove --force <path>`。如果目录因为被忽略的构建产物而残留，`rm -rf` 掉它，然后 `git worktree prune`。分支 ref 还在，所以不会丢提交。用 `df -h /` 确认并重新列一遍。
6. 模拟器和其他回收项。模拟器通常是第二大收益。`xcrun simctl --set testing delete all`（XCTestDevices 克隆）、`xcrun simctl delete unavailable`，以及 `xcrun simctl runtime list` 然后用 `runtime delete <id>` 删旧 runtime。需要时还有更多：Xcode 的 `DerivedData` 和 `iOS DeviceSupport`、`~/Library/Application Support/Cursor`（`state.vscdb.backup`，以及 `snapshots/roots/<root>`，其中以你当作工作区打开过的文件夹命名的 `<root>` 会膨胀）、包缓存（pnpm、uv、brew、yarn）。只清用户没说要保留的缓存。

这是唯一一份会删除用户状态、且没有代码评审来兜住失误的剧本，所以上面这些闸门就是评审。

**回复：** `df -h /` 的前后对比和回收的空间、清理掉的工作树，以及每个被留下的工作树的一行理由（被哪个对话在用，或有未提交的工作）。
