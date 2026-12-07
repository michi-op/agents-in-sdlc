---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云端委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与任何优秀的 CLI 工具一样，GitHub Copilot CLI 包含许多用于交互的斜杠命令。这些命令提供高级功能、幕后信息和更多配置选项。你已经使用了 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。下面再探索几个实用命令。

在本课中，你将：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理会话上下文。
- 使用 `/model` 查看可用模型。
- 了解 `/share` 如何导出或共享会话。
- 探索用于并行工作、worktree 和委派给云智能体的可选命令。

## 场景

核心 CLI 工作流已完成。下面查看几项附加能力：管理上下文、切换模型、共享会话，以及可选地委派工作给 [Copilot 云智能体][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理更大型或更复杂的任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩会话，你也可以使用斜杠命令自行检查或压缩会话。

1. 返回 Codespace。如果尚未打开 Copilot CLI，请在仓库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前令牌用量，以及上下文如何划分为系统说明、工具、消息和剩余空间。
4. 压缩会话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果会话本来很小，变化可能不明显。

> [!NOTE]
> 上下文窗口接近上限时，Copilot CLI 会自动压缩上下文。希望自行选择压缩时机时使用 `/compact`。切换到无关任务并希望从新会话开始时，使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有优势，开发人员也有不同偏好。Copilot CLI 允许你列出并选择所需模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型和用量信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验有助于每个人改进 AI 工具的使用。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。

1. 输入 `/help` 并查看已安装版本中的 `/share`选项。
2. 如果要共享此会话，请选择适合的目标，例如使用 `/share file`导出本地 Markdown 文件。
3. 将内容发送给他人或发布前，先审查导出的内容。会话导出可能包含提示、响应和项目详情。

发布链接或 gist 是可选操作。不要发布团队无意共享的仓库或会话内容。

## 可选：扩展规模或委派

核心研讨会已完成。Copilot CLI 还提供用于大型任务的命令：

- `/fleet` 可在子智能体之间划分独立子任务并并行运行。
- `/worktree` 可为单独任务创建隔离的 Git worktree。
- `/delegate` 可将任务发送给 Copilot 云智能体；该智能体异步工作，并可能创建拉取请求。

这些命令是可选的，因为它们可能创建额外的 worktree 或远程工作。尝试前，请先启动全新且范围明确的任务，并通过常规工作流审查结果。如果希望深入了解异步智能体工作，可继续阅读[云智能体研讨会][cloud-workshop]。

## 总结与后续步骤

在 Copilot CLI 中使用斜杠命令，可配置工具、共享会话并查看幕后过程。本课中，你：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理会话上下文。
- 使用 `/model` 查看可用模型。
- 了解了 `/share` 如何导出或共享会话。
- 探索了用于并行工作、worktree 和委派给云智能体的可选命令。

Copilot CLI 中还有更多斜杠命令值得探索！通过[回顾所学内容][next-lesson]并了解可继续学习的后续步骤，来结束本次旅程。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
