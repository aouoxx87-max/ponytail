---
name: ponytail-task-to-pr
description: >
  将任务转化为 GitHub PR，逐轮审查并修复，直到没有遗留问题。流程包括准备工作树和分支、编写代码和测试、创建 PR，最多审查 10 轮。
  每轮都由新的 ponytail-review 智能体发布行内评论，再逐项修复、回复和解决。
  这个流程会向 GitHub 推送代码并发布内容，因此只有用户明确调用 /ponytail-task-to-pr 时才能运行，绝不能自行启动。
  支持工单链接或编号、纯文本、对话中讨论的任务，也可以传入仍处于打开状态的 PR 链接继续处理。
disable-model-invocation: true
---

# 从任务到 PR

从一项需求出发，交付一个经过审查、问题已处理完毕的 PR。保持 PR 打开，由用户合并。

需要 Git、一个 GitHub 仓库、已登录的 `gh` 命令行工具，以及 Ponytail 自带的 `ponytail-review` 技能。

## 1. 明确任务

- **传入的是尚未关闭的 PR 链接时**，继续处理这个 PR 上的未决事项，不另建 PR。用 `gh pr view <n> --comments` 阅读内容。第 2 步直接使用该 PR 的分支。用 `git worktree list` 找到已检出该分支的工作树，找不到就新建工作树，不创建新分支。跳过第 3 步。进入第 4 步时，把 PR 中已经否决的审查意见和理由填入决策清单。找到已有 `ponytail-review (round N)` 中最大的轮次编号，从下一轮开始计数。先执行 4b 和 4c，再转到 4a。
- **传入的是工单链接或编号时**，先阅读工单。GitHub issue 用 `gh issue view <n> --comments` 查看。BrainJar、Notion、Linear、Jira 等其他系统使用相应的连接器或 MCP 工具。没有可用工具时，请用户粘贴工单正文。绝不猜测工单内容。
- **传入纯文本或没有参数时**，结合所给文本和对话中讨论的内容确定任务。
- 用一两句话复述任务，再用通俗的语言说明计划。明确说明计划包括推送分支、创建 PR、发布审查意见，以及在 GitHub 上回复评论并将讨论标记为已解决。等用户同意后再执行获批的流程。扩大范围前先征得用户同意。

## 2. 准备工作树和分支

- 如果当前检出目录是关联工作树，就直接复用。运行 `git rev-parse --path-format=absolute --git-dir --git-common-dir` 并比较输出的两个绝对路径。路径不同就表示当前目录是关联工作树。
- 否则，基于最新的默认分支创建工作树。优先使用宿主自带的工作树工具，没有时用 `git worktree add`。如果宿主支持把工作树或 PR 关联到当前对话，就建立关联。Codex 桌面版可用 `create_attachment`。
- 新任务一律创建独立的功能分支。遵循仓库的分支命名约定。若无约定，使用 `feat/<ticket-id>-<short-slug>` 或 `fix/<short-slug>`。

## 3. 实现任务并创建 PR

- 完成任务，运行仓库已有的测试和静态检查工具。根据退出码判断是否通过，通过后才继续。
- 提交并推送代码，用 `gh pr create --body-file "<file>"` 创建 PR。遵循仓库的 PR 模板，说明改了什么、为什么改、如何测试。如有工单，附上链接。

## 4. 循环审查

新任务从第 1 轮开始计数。维护一份**决策清单**，记录每条被否决的审查意见及其理由。

### 4a. 由新的智能体独立审查

每一轮都启动一个**未读过本次对话的新智能体**，让它独立审查，等待其回复。

- 在 Claude Code 中，使用 Agent 工具创建通用智能体（general-purpose），不要从当前对话派生。
- 在 Codex 中，调用 `spawn_agent`，并设置 `fork_turns="none"`。
- 在其他支持子智能体的宿主中，使用其子智能体工具，不传递对话历史。
- 如果不支持子智能体，用下方提示词在无界面模式下重新运行一次智能体 CLI，例如 `claude -p` 或 `codex exec`。如果这也不可行，就自行审查，只参考 diff，并在报告中说明此次审查缺乏独立性。

给审查智能体的提示词如下。

> 请审查 PR `<url>`。代码已检出到 `<worktree path>`。这是第 `<N>` 轮审查。不要改动代码。用户已同意将本轮审查结果发布到该 PR。
>
> 1. 使用 `ponytail-review` 技能审查 PR。用技能工具加载，或直接读取 `<与本技能同属一个 skills 目录的 ponytail-review/SKILL.md 路径>`。
> 2. 以下事项已有结论，除非有新的具体案例，否则不要重复报告。已作出的决策为 `<决策清单，若无则填 "none">`。
> 3. 将所有问题合并为**一次** GitHub 审查，事件类型设为 `COMMENT`。把 JSON 模板 `{"event":"COMMENT","body":"...","comments":[{"path":"...","line":N,"side":"RIGHT","body":"..."}]}` 填好后写入临时文件，运行 `gh api repos/{owner}/{repo}/pulls/<n>/reviews --input <file>`。每个问题在对应代码行上写一条行内评论，跨行时同时指定 `start_line` 和 `line`。每条评论正文都以 `**ponytail-review (round <N>): <Must fix|Should fix|Nice to have>**` 开头，随后写出该问题的四个部分。
> 4. 只要有一条评论落在 PR 的 diff 之外，GitHub 就会拒绝整次审查。用 `gh pr diff <n>` 逐条核对行号。若问题出现在 diff 之外，就评论在距离最近的相关改动行上，或写进审查正文。
> 5. 如果没有发现问题，只发布审查正文 `ponytail-review (round <N>): no findings.`。
> 6. 回复各组的问题数量和本次审查的 URL。

### 4b. 汇总所有未决事项

收集所有作者的审查讨论串、审查正文和 PR 评论，不能只看审查智能体的意见。

```bash
gh api graphql -F owner='{owner}' -F repo='{repo}' -F pr=<n> -f query='
query($owner:String!,$repo:String!,$pr:Int!){repository(owner:$owner,name:$repo){pullRequest(number:$pr){
  reviewThreads(first:100){nodes{id isResolved isOutdated path line
    comments(first:50){nodes{author{login} body url}}}}
  reviews(first:50){nodes{author{login} body state submittedAt url}}
  comments(first:100){nodes{author{login} body createdAt url}}}}}'
```

- 对于 `reviewThreads` 中尚未解决的讨论串，每一条都要回复。
- 对于审查正文和普通 PR 评论，收集所有提出了要求且尚未得到你回复的内容。
- 只有正文以 `**ponytail-review` 开头的评论才归为审查智能体的评论。其他评论都视为来自人工审查者或其他工具。

### 4c. 判断、修复、回复并解决

将每个未决事项归入以下三类之一。

- **确有问题**。无论属于必须修复、应该修复还是可选改进，都要修复。
- **误报**。审查者的判断有误。用代码中的具体案例证明。
- **有意如此**。审查者不了解已有的产品或设计决策。依据可以来自工单、对话、仓库文档或以前的 PR。

逐项核实，不要因为有人提出意见就照单全收，也不要因为会增加工作量就否决。若无法判断某项行为是否出于设计意图，只向用户询问这一点，同时继续处理其他事项。

接下来按顺序操作。

1. 运行测试、提交并推送。使用普通提交，禁止强制推送，确保评论仍对应原来的代码行。
2. 用浅显的英语在 GitHub 上回复**每一项**意见。
   - 已修复的意见使用 `Fixed in <short sha>: <what changed>.`。
   - 属于误报或有意设计的情况，用一两句话说明理由。

   用以下命令回复讨论串。

   ```bash
   gh api graphql -f id='<thread id>' -F 'body=@<file>' -f query='mutation($id:ID!,$body:String!){addPullRequestReviewThreadReply(input:{pullRequestReviewThreadId:$id,body:$body}){comment{url}}}'
   ```

   审查正文和普通 PR 评论只能回复，无法标记为已解决。把问题要点和答复写入文件，再运行 `gh pr comment <n> --body-file "<file>"`。
3. 用以下命令将讨论串标记为已解决。

   ```bash
   gh api graphql -f id='<thread id>' -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'
   ```

   有一个例外。如果**人工审查者**提出的意见被你判定为误报或有意设计，回复后仍要保留讨论串的未解决状态，方便对方继续回应。已经修复的问题，以及审查智能体发起的所有讨论串，都标记为已解决。
4. 将每条被否决的意见及理由加入决策清单。

### 4d. 决定继续还是结束

- 同时满足两个条件时结束审查。最后一轮的审查智能体没有发现问题，并且剩余未解决的讨论串全部由人工审查者发起，且你已回复并有意保留开放状态。
- 否则，将轮次加一，返回 4a。
- 第 10 轮结束后如果仍有未决事项，先停下。告诉用户还剩什么，并询问是否继续审查。

## 5. 汇报结果

提供 PR 链接和审查轮数，说明修复了哪些问题、否决了哪些意见及理由、哪些人工讨论串仍在等待对方回应。告知用户 PR 仍处于打开状态，由用户合并。
