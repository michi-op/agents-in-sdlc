---
title: "第 2 课 - 添加星级评分：快速取得成果"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发的浏览器中审查，并将其合并为第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI 并尝试过一次对话，是时候对项目进行第一次更改了。保持改动小而明确：游戏数据中已有星级评分，但首页的游戏卡片尚未显示。你将请智能体展示评分，审查更改，并合并第一个拉取请求。

在本课中，你将：

- 在功能分支上启动一次聚焦的 Copilot 对话。
- 请智能体对项目进行小幅修改。
- 使用 `/diff` 审查更改。
-运行应用，在转发的浏览器中确认改动。
- 打开并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，游戏详情页也会显示。首页的游戏卡片目前只显示标题、类别、发行商和描述。作为热身练习，你将请智能体在每张卡片上显示现有评分——这是首次会话中理想的、小型独立改动。

## 会话结构

**会话**是你与 Copilot CLI 就任务进行协作的地方。与 Copilot app 不同，普通 CLI 会话使用终端中当前检出的仓库和 Git 分支，不会创建专用 worktree。保存的会话可让你稍后继续之前的讨论，而文件和分支仍是磁盘上的普通 Git 状态。

在会话中可看到三类内容：你的提示和智能体的回复、智能体探索和编辑文件时的工具活动，以及可使用 `/diff` 棩查的改动。

## 开始会话并请求更改

让我们开始一次新会话，实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未启动 Copilot，请运行：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 启动新会话，并按 <kbd>Enter</kbd>。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件，并创建所需代码。现在你已使用 Copilot CLI 添加了新功能！

## 审查差异

即使是小改动，合并前也应审查所有 AI 生成的更改。现在直接在 Copilot CLI 中探索改动。

1. 输入 `/diff`并检查每个更改的文件。
2. 确认游戏卡片在评分存在时显示数值，而 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖这两种状态。
4. 审查 Copilot 运行的检查结果，并请它修复任何失败项。
5. 完成审查后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> Copilot 与所有生成式 AI 工具一样具有概率性，实际代码可能有所不同。应审查行为，而不是期望完全一致的实现。

## 检查更改

不能只阅读代码并假定其有效。请 Copilot 启动网站，在 Codespaces 转发的浏览器中查看更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示了满分五分制的评分。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 打开并合并第一个拉取请求

现在功能已创建！接下来创建拉取请求（PR）以合并新代码。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 创建 PR 时会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），并选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查更改的文件和检查。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜！你已使用 GitHub Copilot CLI 发布第一个更改，具体包括：

- 在功能分支上启动了聚焦的 Copilot 会话。
- 指示智能体对游戏卡片进行小幅修改。
- 使用 `/diff`审查更改。
- 在转发的浏览器中运行并审查星级评分。
- 打开并合并了第一个拉取请求。

接下来，[从筛选议题出发，使用 Plan 和 Autopilot 模式][next-lesson]构建更大型功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
