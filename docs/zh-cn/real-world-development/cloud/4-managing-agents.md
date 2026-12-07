---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几个练习中，你要求 Copilot 云智能体处理三个独立任务，以改善用户体验并添加功能。云智能体虽会异步自主运行，但监控这些任务仍然重要。

GitHub.com 上的[智能体页面][agents-page]等工具可用于管理分配给云智能体的任务。在这个 Mission Control 中，可查看所有具有打开拉取请求（PR）的智能体任务、探索已执行的操作，甚至引导进行中的会话。

在本课中，你将：

- 浏览智能体页面以监控云智能体任务；
- 引导进行中的会话并请求更多功能。

## 场景

分配智能体创建高对比度模式后，团队认为可以同时添加浅色模式。既然工作已涉及更新站点样式和添加切换功能，因此在工作流中加入该功能很合理。你希望引导智能体同时添加浅色模式。

## 查看 Copilot 云智能体任务

查看分配给 Copilot 云智能体的所有任务当前状态：

1. 导航到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表，其中应包括：
   - 更新代码库文档；
   - 生成用于修改游戏的 API；
   - 为网站添加高对比度模式。
3. 选择一个运行中的任务，并查看 Copilot 已执行的操作，包括检出代码、创建环境、设置 MCP 服务器和完成任务所需的其他步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 的工作状态和采用的方案而异。

4. 右侧还会出现拉取请求（PR）窗格，可查看 PR 及更改的文件。

## 引导云智能体

既然已经看到活动任务，现在请求 Copilot 在实现高对比度模式时同时添加浅色模式。

1. 选择与添加高对比度模式相关的会话。

   ![Mission Control 中的可访问性会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示已完成设置并开始工作。
3. 在 **Steer active session while Copilot is working**对话框中输入：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. 按 <kbd>Enter</kbd>发送提示。
5. Copilot 确认提示后，会将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会处理更新后的任务，并在发送消息时正在执行的步骤完成后纳入新请求。

## 总结与后续步骤

本课探索了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云智能体任务的中心。可在此跟踪全部活动和已完成任务、审查工作，甚至在任务进行中调整范围或提供指导。

接下来，[在 Copilot 创建的拉取请求上迭代][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
