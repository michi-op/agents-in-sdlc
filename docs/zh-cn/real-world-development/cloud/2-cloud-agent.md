---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

很少有组织不面临技术债务，例如未解决的安全问题、需要更新的遗留代码，或因没有时间实施而长期停留在待办事项中的功能请求。GitHub Copilot 云智能体可自主更新代码、添加功能等。智能体完成后，会生成供人类开发人员审查的草稿 PR，从而卸载重复性任务、加速开发并让开发人员专注于更宏观的工作。

本练习将探索：

- 自定义生成代码的环境；
- 确保操作安全；
- 清晰界定议题范围的重要性；
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 希望解决部分技术债务：

- 初始网站缺少文档，希望为应用中所有导出的函数添加 TSDoc 文档注释。
- 设计团队希望游戏详情页显示相关游戏，即同类别的其他游戏，以便用户继续浏览；目前不要求完美实现，只需可用于 UX 验收测试。

这些任务很容易长期被推迟，适合分配给 Copilot 云智能体。智能体可以异步处理，让开发人员继续其他工作，之后再审查成果并确认符合预期。

## Copilot 云智能体简介

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可在后台执行任务，方式类似人类开发人员。可通过[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)来使用它。分配后，Copilot 会创建草稿 PR 跟踪进度、配置环境并开始任务。可在会话运行中或完成后查看进度，准备审查时会在 PR 中标记你。

## 清晰界定指令范围的重要性

GitHub Copilot 并不能替代思考。即使看似直接的操作，深入后也可能带来复杂度，因此应[谨慎界定分配给 Copilot 云智能体的任务范围][cloud-agent-best-practices]。将其视为 AI 结对编程伙伴：分阶段工作、学习、试验并根据结果调整。生成式 AI 不会改变软件开发的基本原则。

## 仓库中的自定义说明

前面的练习介绍了自定义说明及其如何指导 Copilot。分配任务前，先只读查看仓库现有说明文件，以便稍后观察其效果：

- `.github/copilot-instructions.md`：审查 **Code standards**章节，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意其 `applyTo`前置元数据将说明限定到 `**/*.test.ts`文件。

分配 **Code lacks documentation**议题时，应观察生成的 PR 是否包含 TSDoc 文档注释、TypeScript 约定和注释标题。

## 为 Copilot 云智能体设置开发环境

创建代码通常需要特定环境和设置脚本，以确保依赖和工具处于良好状态。分配任务给 Copilot 时也会如此。云智能体使用 [GitHub Actions][github-actions] 配置环境，可通过 `.github/workflows/copilot-setup-steps.yml` 中的[设置工作流][setup-workflow]在任务开始前运行依赖安装和初始化。

实验环境已预配置 Node.js、项目依赖、端到端测试所需浏览器，以及迁移并填充数据的 SQLite 数据库。

## 添加文档

文档很重要，但多数项目要么文档过时，要么完全缺失；这是常被忽视的技术债务，会降低生产力并增加维护和交接成本。现在创建议题，由云智能体异步生成文档：

1. 在新浏览器标签页中打开仓库的 GitHub 页面。
2. 选择 **Issues**。
3. 选择 **New issue**。
4. 选择 **Blank issue**。
5. 标题设为 `Code lacks documentation`。
6. 描述设为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create**。
8. 在右侧选择 **Assign to Copilot**。
9. 选择 **Assign**。
10. 打开 [WIP]拉取请求，等待几分钟，让智能体创建环境、分析项目并制定方案。

## 添加相关游戏区域

为设计团队添加游戏详情页中的相关游戏区域是另一个可由云智能体异步处理的任务。

1. 在仓库中选择 **Issues**并创建空白议题。
2. 标题设为 `Show related games on the game details page`。
3. 描述要求：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. 创建议题并在右侧选择 **Assign to Copilot**。

Copilot 现在会异步处理第二项任务；无需持续监控，完成后再审查即可。

## 总结与后续步骤

本课探索了 [GitHub Copilot 云智能体][copilot-agents]：可将议题异步分配给 Copilot 处理技术债务、新功能或框架迁移。

接下来了解[创建并使用自定义智能体][next-lesson]。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体环境设置最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
