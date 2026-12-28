# Issue tracker：GitHub

这个仓库的 issue 与 spec 以 GitHub issue 的形式存在。**所有操作用 `gh` CLI。**

## 约定

- **创建 issue**：`gh issue create --title "..." --body "..."`。多行正文用 heredoc。
- **读 issue**：`gh issue view <number> --json number,title,body,labels,comments`。
- **列 issue**：
  `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，
  按需加 `--label` 与 `--state` 过滤。
- **设为某个父 issue 的子 issue**：`gh issue create --parent <parent> ...`，或事后
  `gh issue edit <parent> --add-sub-issue <child>`（`gh` 2.94+）。旧版 `gh`：
  `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`
  （数据库 id，取法同下方**阻塞**）。不支持 sub-issues 时，在子 issue 正文顶部写 `Part of #<parent>`。
- **阻塞**：用 GitHub 的**原生 issue dependencies**，那是**权威的、UI 里看得见**的表示。
  加一条边：`gh issue create --blocked-by <n>,<n> ...` 或 `gh issue edit <child> --add-blocked-by <blocker>`
  （`gh` 2.94+）。旧版 `gh`：
  `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`，
  其中 `<blocker-db-id>` 是阻塞者的数字**数据库 id**
  （`gh api repos/<owner>/<repo>/issues/<n> --jq .id`，**不是** `#number`，也不是 `node_id`）。
  没有 dependencies 可用时，退回到子工单正文顶部的一行 `Blocked by: #<n>, #<n>`。
  **所有阻塞者都关闭了，这张工单才算未被阻塞。**
- **统计打开着的阻塞者**：`gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`
  （只算打开着的，0 表示可以开工）。`gh issue view <n> --json blockedBy` 会连已关闭的阻塞者一起列出，
  要过滤：`--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`。
- **评论**：`gh issue comment <number> --body "..."`
- **加 / 去 label**：`gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **关闭**：先用 `gh issue comment <number> --body "..."` 写说明，再 `gh issue close <number>`。
  对已关闭的 issue，`gh issue close --comment` 会丢掉评论，退出码仍是 0。

通过 `git remote -v` 确认仓库；在克隆目录中运行时，`gh` 会使用当前仓库上下文。

只往用户自己的仓库建 issue。在 fork 里，`gh` 可能默认指向上游父仓库，所以每次会话第一次
`gh issue create` 之前，先用 `gh repo view --json nameWithOwner` 确认目标是 `RollRollRoll/agent-toolkit`，
不是的话先跟用户确认。

## PR 作为 triage 入口

**PR 作为需求入口：否。** *（这个仓库要是把外部 PR 当作需求提报，就改成「是」；`triage` 读这个 flag。）*

改成「是」之后，PR 走**和 issue 一样的标签与状态**，用 `gh pr` 那套对应命令：

- **读 PR**：先 `gh pr view <number>`，再 `gh pr view <number> --comments`
  （不在终端里运行时，`--comments` 只输出评论、不输出正文），看 diff 用 `gh pr diff <number>`。
- **列出待 triage 的外部 PR**：
  `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
  `gh pr list --json` 不提供作者关系字段，所以走 REST 端点。
- **评论 / 打标签 / 关闭**：`gh pr comment`、`gh pr edit --add-label`/`--remove-label`、`gh pr close`。

**GitHub 的 issue 和 PR 共用一个编号空间**，所以光一个 `#42` 可能是两者之一：
先 `gh pr view 42`，不行再退回 `gh issue view 42`。

## 当某个 skill 说"发布到 issue tracker"时

建一个 GitHub issue。

## 当某个 skill 说"取回相关工单"时

按上面**读 issue** 的方式读取。

## Wayfinding operations

供 `wayfinder` 使用。**地图**是单个 issue，**工单是它的子 issue**。

- **地图**：一个打了 `wayfinder:map` 标签的 issue，正文放 Notes / Decisions so far / 迷雾。
  `gh issue create --label wayfinder:map`。
- **子工单**：一个作为 GitHub sub-issue 链到地图上的 issue（见**设为某个父 issue 的子 issue**）。
  没启用 sub-issues 时，把子工单加进地图正文的任务清单，并在子工单正文顶部写 `Part of #<map>`。
  标签：`wayfinder:<type>`（`research`/`prototype`/`grilling`/`task`）。
  **一旦被认领，这张工单就指派给驱动它的那位开发者。**
- **阻塞**：见「约定」里的**阻塞**。
- **前沿查询**：按地图顺序列出打开着、没有 assignee、也没有打开着的阻塞者的 sub-issue，**排第一的胜出**：
  `gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`。
  没有 sub-issues 时，改从地图的任务清单读子工单，去掉有 assignee 的，
  以及 `Blocked by` 那行里还有打开着的 issue 的。
- **认领**：`gh issue edit <n> --add-assignee @me`，**本次会话的第一个写操作**。
- **解开**：`gh issue comment <n> --body "<答案>"`，然后 `gh issue close <n>`，
  再在地图的 `## Decisions so far` 标题下加一个上下文指针（要点 + 链接）。
