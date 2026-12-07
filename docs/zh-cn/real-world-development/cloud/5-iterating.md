---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你与 GitHub Copilot 一起处理了若干改善用户体验和添加功能的任务，包括添加文档、构建相关游戏功能，以及实现高对比度和浅色模式切换等可访问性功能。现在一起探索代码改动，并在必要时向 Copilot 提供反馈以改进成果。

## 安全与 GitHub Copilot 云智能体

由于云智能体会异步且无监督地执行任务，系统设有若干安全约束：

- Copilot 对仓库只有读取权限，只能向其使用的代码分支写入。
- 云智能体在 GitHub Actions 中运行，并创建独立的临时环境。
- 所有 GitHub Actions 工作流都需要人工批准后才能运行。
- 默认限制对外部资源的访问，包括 MCP 服务器。

## 审查生成的文档

先探索 Copilot 云智能体生成的第一个拉取请求，即为代码添加文档。

1. 返回 GitHub.com 中的仓库。
2. 选择 **Pull Requests**。
3. 打开标题类似 **Add missing documentation**的 PR。
4. 选择 **Files changed**标签页并审查改动。
5. 查看新生成的 TSDoc 注释和其他文档；具体改动可能有所不同。
6. 确认注释遵循 TypeScript 约定并包含文件标题。
7. 返回 **Conversation**标签页；如工作流等待批准，选择 **Approve and run workflows**。
8. 等待项目检查完成并确认通过。

> [!NOTE]
> 可能会看到 Copilot 被防火墙阻止的警告；这是预期行为。可根据需要[配置或禁用云智能体防火墙][agent-firewall]。

## 请 GitHub Copilot 修改

在 PR 中可像与团队成员协作一样，标记 Copilot 并请求修改。

示例包括：

- 在每个代码文件顶部添加简要说明用途的注释标题。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README 说明 Astro 应用结构。

使用 `@copilot` 标记智能体并请求更改，选择 **View Session**观察更新过程，完成后审查新提交。满意后，可将草稿 PR 转换为可审查状态并合并到 `main`。

## 审查相关游戏功能

1. 返回仓库的 **Pull Requests**标签页。
2. 打开标题类似 **Show related games on the game details page**的 PR。
3. 在 **Files changed**中审查生成的代码。
4. 在 **Conversation**中批准必要的工作流，并等待检查通过。
5. 可选择切换到 Copilot 创建的分支，在 Codespace 中手动测试：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

如需调整相关游戏数量或补充注释，仍可在会话中继续迭代。

## 审查可访问性功能

最后审查可访问性自定义智能体实现的功能。该 PR 应包含高对比度模式以及 Mission Control 中请求的浅色模式。

1. 打开相应的拉取请求。
2. 审查以下内容：
   - 用于切换模式的 UI 组件；
   - 使用 local storage 保存用户偏好；
   - 高对比度和浅色模式的 CSS 或样式改动；
   - ARIA 标签、键盘导航等可访问性属性；
   - 管理模式切换的 JavaScript 或 TypeScript 代码。
3. 批准工作流并确认项目检查通过。
4. 可切换到分支，在浏览器中测试高对比度和浅色模式，并确认刷新页面后偏好仍然保留。

如发现可访问性问题，可在评论中标记 `@copilot`并请求更新。

## 可选练习：继续委派

可继续向仓库添加真实议题并分配给 Copilot，例如：

- 在游戏详情页创建支持者意向表单；
- 在游戏列表页实现分页；
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体研讨会。整个过程中，你：

- **检查了仓库附带的自定义说明**，并观察其对云智能体输出的影响；
- **将议题分配给 Copilot 云智能体**并观看它配置环境、规划和异步执行；
- **创建并使用可访问性自定义智能体**，添加高对比度和浅色模式；
- **使用 Copilot 智能体页面作为 Mission Control**监控并引导会话；
- **审查并迭代云智能体的拉取请求**，标记 `@copilot`请求修改并批准工作流。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体防火墙配置][agent-firewall]

[github-copilot]: https://github.com/features/copilot
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
