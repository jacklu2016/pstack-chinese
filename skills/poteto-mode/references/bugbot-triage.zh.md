# Bugbot 分诊

当 Babysit 剧本（`../playbooks/babysit.md`）处理 Bugbot 或评审自动化评论时，使用本参考。目标不是默认无视 Bugbot。目标是不要再把每条评论都当成必须做的代码改动。

## 决策准则

动手之前，先给每个 Bugbot 讨论串分类：

- `fix`：该评论指出了一个可能的正确性、安全、隐私、数据丢失、认证、计费、迁移、幂等、竞态或已发布行为问题。在拥有它的最低层 PR 里修掉，然后回复提交 SHA 并解决该讨论串。
- `dismiss`：该评论符合某个有文档记录的低风险噪声模式，且当前代码/上下文证明这个顾虑不需要改代码。回复一句简短理由并解决该讨论串。
- `ask`：该评论是新颖的、高严重度的、涉及安全/隐私/数据，或含糊不清。问用户，不要猜。

拿不准就问。跳过一条噪声代码质量评论代价很低；跳过一个真实的数据或安全 bug 代价不低。

## 经验模式格式

以后新增模式时用这个形状：

```markdown
### <short pattern name>

- Confidence: candidate | recurring | strong
- Skip when: <conditions that must be true>
- Do not skip when: <risk boundaries>
- Example signal: <phrases or code context that identify the pattern>
- Source: <PR/comment URL or short historical note>
```

一两个例子用 `candidate`。多次真实驳回之后用 `recurring`。只有当模式狭窄、经反复验证且低风险时，才用 `strong`。

## 反复出现的可跳过候选

### 有意的 UI 或设计系统视觉改动

- 置信度：candidate
- 跳过条件：PR 描述、截图、设计评审或附近的代码明确表明这个视觉改动是有意的，而 Bugbot 的评论只是在复述某个共享视觉默认值变了。
- 不跳过条件：评论指向无障碍、焦点可见性、键盘导航、色彩对比度，或某个 PR 并非有意改动的组件 API 契约。
- 典型信号：关于焦点轮廓、按钮尺寸、间距或共享组件视觉默认值的评论，而 owner 回复 "intentional" 或 "intended"。

### Bugbot 看不到的上层或栈内局部用法

- 置信度：candidate
- 跳过条件：Bugbot 标记某个导出、组件、辅助函数或文件未被使用，而当前 forge 的 PR 列表与 diff、上层栈的 diff 或 PR 上下文显示它被栈里靠后的 PR 用到了。
- 不跳过条件：当前 PR 不属于某个栈、该符号是公共 API，或所谓的上层用法无法核实。
- 典型信号："Exported component is never used"，而人类的回复类似 "used upstack"。

### 并行实现期间的临时重复

- 置信度：candidate
- 跳过条件：PR 有意重复少量代码，以让新路径与正在被删除、替换或验证的旧路径保持并行。
- 不跳过条件：被重复的代码改变了安全、计费、数据访问、API 行为，或某个长期存在的共享抽象显然能降低风险。
- 典型信号："Significant duplication" 或 "duplicated validation logic"，而 owner 解释旧路径将被删除，或这份重复逻辑有意是局部的。

### 现有框架或组件不变式已覆盖该警告

- 置信度：candidate
- 跳过条件：该顾虑已经由当前 diff 或附近代码中可见的共享组件、框架契约、类型不变式或单一事实来源所保证。
- 不跳过条件：该不变式只是被假定而未被强制、依赖时序，或跨越了值可能分叉的异步/状态边界。
- 典型信号：关于内层 popover 缺少 max-height 的评论，而共享 popover 已经强制了视口边界；或是关于可空值的评论，而本地被检查的值与被传入的值同源。

### owner 已声明的后续项或延后清理

- 置信度：candidate
- 跳过条件：PR owner 明确说该问题是已知的后续项、当前 PR 没有让该行为变得更糟，且该评论不涉及高风险区域。
- 不跳过条件：智能体在没有 owner 输入的情况下行动、该问题是中高严重度的产品行为，或延后会合并进一个新的回归。
- 典型信号："I'll worry about that later" 或 "we'll delete this eventually"。

### 自我撤回或明确标为误报的规则类评论

- 置信度：recurring
- 跳过条件：评论正文或之后 Bugbot 的回复明确说该发现已被撤回、已合规或是误报，且智能体能在本地核实相关规则。
- 不跳过条件：唯一的证据是人类在高风险问题上说了一句 "false positive" 而没有解释。
- 典型信号：一条文件命名规则的评论，其正文说该文件已经合规。

## 默认要问

不要自动跳过下面这些类别，即使之前的 PR 驳回过类似的东西：

- 安全、隐私、认证、计费、数据留存、训练数据以及权限边界方面的发现。
- 高严重度的发现。
- 迁移、schema、幂等、并发以及跨系统行为方面的发现。
- 建议的修法很小、明显降低风险且不改变产品意图的评论。

历史数据显示人类有时会驳回安全/数据流评论。把那些当成 owner 的个别判断，而不是全团队的跳过规则。

## 最近 babysit 中得到的候选经验

在 babysit 期间或之后，把看起来对全团队有用但尚未成熟的候选经验追加到这里。一旦几个 PR 证实了某个模式，优先把反复出现的候选提升到上面那一节。

### 手写重实现原生浏览器行为

- 置信度：candidate
- 跳过条件：几乎从不。当一个 diff 用手工等价物替换原生浏览器行为（原生 sticky → JS 定位的克隆、原生滚动定位 → 转发的 wheel/touch 事件、绘制顺序遮挡 → mask/clip-path）时，Bugbot 针对这段代码的逻辑 bug 发现一直是成立的。
- 不跳过条件：该发现涉及事件转发的缺口（wheel deltaMode、touch 平移、边缘处的滚动链、tap slop）、mask/clip 命中测试的分歧，或这类代码中 observer 与 React 状态的时序竞态。默认要修。
- 典型信号："masks do not affect hit-testing"、"overlay blocks wheel scroll"、"ignores deltaMode"、"runs in the IntersectionObserver callback before React applies state"。
- 来源：一个 sticky 遮挡 PR：六轮 Bugbot，约十八条发现，每一条都修了而不是驳回。

### 契约测试漂移的说法验证成本很低——先跑测试

- 置信度：candidate
- 跳过条件：绝不跳过验证本身；它只花一条命令。当一个 PR
  交付了固定协议或文档措辞的契约测试（对 SKILL.md 的正则、文档措辞的快照），
  而 Bugbot 声称"the test no longer
  matches the doc"（或反过来）时，先在 PR tip 上跑那个测试再分类。跑红
  就以实证确认了该说法；跑绿就是驳回回复里一条具体的反证。
- 不跳过条件：n/a —— 这是验证捷径，不是驳回模式。注意，重复通过之后
  倾向驳回的启发式在这里会误判：固定措辞的测试之所以漂移，正是因为
  更早的修复轮改写了措辞。
- 典型信号："Contract test omits the pre-fix wait"，出现在一个其早期
  修复提交改写过被固定段落的 PR 上；在 tip 上跑测试，失败的正是被
  引用的那条断言。
- 来源：一个固定措辞的 PR，八轮 Bugbot；该说法在第 7 轮是真实的，尽管
  之前每一轮都已修复并解决。

### 已过时的安全评审发现，同一 PR 里后面已经修掉

- 置信度：candidate
- 跳过条件：一次智能体安全评审（或类似的东西）声称缺少某个 authz/校验调用，而当前 PR tip 明确包含那个一模一样的关卡（带测试），通常是在评审跑完之后的一个加固提交里加上的。
- 不跳过条件：被引用的辅助函数对所讨论的主体是空操作、该检查跑在它所守护的副作用之后，或对被声称的主体缺少覆盖。
- 典型信号：一条 HIGH 级的 "missing authorization check" 发现，而 tip 上那个关卡已经在副作用之前被调用。
- 来源：一个 webhook 端点 PR，其加固提交晚于评审运行。

### 放宽刻意收窄的错误条件会掩盖真正的错误

- 置信度：candidate
- 跳过条件：该发现要求把一个收窄的错误条件（某个具体的 `errno`、错误码
  或状态类）放宽成兜底捕获，而这份收窄编码着一个真实的区分。典型形状是
  以 `ENOENT` 为条件的依赖回退："binary is not installed" 与 "the command
  ran and failed" 是两种不同的情况。对任何非零退出都重试，会把一个真实
  的失败（未找到、认证过期、网络）对着回退路径重新跑一遍，然后报出回退
  路径的错误，把真正的那个藏起来。
- 不跳过条件：收窄条件漏掉了同一类别里的情况（另一个"binary 不可用"的
  errno，比如 `EACCES`，或另一个传输层失败）、未处理的路径会丢数据或留下
  部分状态，或重试是幂等的且原始错误仍会被呈现。
- 典型信号："only retries when X fails with ENOENT … never tries the
  fallback even when a working Y exists"，指向的代码其回退是为缺失依赖
  而存在，而不是为失败的操作。
- 来源：一个 CLI 改名 PR，其回退是为缺失的二进制文件而存在，而不是为
  失败的命令。
