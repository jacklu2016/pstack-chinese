# 同步本镜像

本仓库镜像 [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack)，并加上它自己的编辑：`README.en.md` 的顶部，以及部分技能中与宿主环境无关的改写。

两个分支保护这些编辑：

- `upstream` 原样保存 Cursor 的文件，没有任何本地编辑。
- `main` 是 `upstream` 加上本镜像的编辑。

绝不要把 Cursor 的文件直接拷到 `main` 上。那会抹掉这些编辑。

## 步骤

1. 把 Cursor 最新的 `pstack/` 文件夹拷到 `upstream` 分支上：

   ```bash
   git clone --depth 1 --filter=blob:none --sparse https://github.com/cursor/plugins.git /tmp/cursor-plugins
   git -C /tmp/cursor-plugins sparse-checkout set pstack
   git switch upstream
   rsync -a --delete --exclude .git --exclude MIRROR.md /tmp/cursor-plugins/pstack/ ./
   git add -A
   git commit -m "upstream: cursor/plugins/pstack @ $(git -C /tmp/cursor-plugins rev-parse --short HEAD)"
   ```

2. 把它合并进 `main`。Git 只应用上游改动的内容，并保留镜像的编辑：

   ```bash
   git switch main
   git merge upstream
   ```

   冲突意味着 Cursor 改了本镜像也改过的一行。保留 Cursor 的新含义，并重新套用与宿主环境无关的措辞。

   同时保留 `README.en.md` 中“本镜像改了什么”下列出的社区修复，除非 Cursor 已经发布了同样的修复。那种情况下采用 Cursor 的版本，并把该修复从那个列表里去掉。

   只带 bug 修复。改变技能对智能体所说内容的 PR（比如一条新的风格规则）属于上游 cursor/plugins。在这里拒绝它。

3. 刷新随包附带的 Comment Sicko 提示词，然后检查有没有新的仅限 Cursor 的指令混进来：

   ```bash
   cp agents/comment-sicko.md skills/no-comments/references/comment-sicko.md
   git diff upstream@{1} upstream -- skills | grep -nE '\.cursor/|agent-transcripts|cursor-team-kit|create-skill|Task'
   ```

   按现有编辑的同样方式改写任何新命中的内容。`skills/poteto-mode/SKILL.md` 的 Harness 一节列出了这些映射。

   然后给 Codex 打上仅显式调用的标记。Codex 忽略 `disable-model-invocation: true`，转而读取 `agents/openai.yaml`，所以这个脚本为每个带标记的技能写出该文件，并删除它为那些已失去标记的技能写出的文件：

   ```bash
   python3 mirror-assets/codex-policy.py
   ```

4. 在 `SYNC-LOG.md` 顶部加一行，写上日期、上游版本和结果。即使上游没有任何改动也要加一行。

5. 推送两个分支：

   ```bash
   git push origin main upstream
   ```
