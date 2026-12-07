---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在贯穿 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace，安装 Copilot CLI，探索项目，并找到了预置的筛选议题。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选议题出发，在 Plan 模式中确定方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义说明指导智能体，自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol（MCP）服务器，并用它在真实浏览器中探索筛选功能。
- 创建并选择了质量保障（QA）自定义智能体，用于评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选改动，并为筛选 PR 授权 Agent Merge。
- 探索了用于上下文、模型、共享和可选云端委派的斜杠命令。

## 交付成果

研讨会包含两个 PR 里程碑，每个里程碑都位于从更新后的 `main` 创建的独立分支上：

1. **星级评分**：在游戏卡片上显示现有 `starRating`及明确的未评分状态。
2. **筛选与质量工作流**：实现筛选、更新并应用说明，自定义 `quality-checks` 报告，创建 QA 配置，并包含相关测试。

从规划筛选到创建 PR，你始终使用相同的会话和分支。为简化研讨会，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你以多种方式检查了代码：自动测试、自行检查浏览器，以及通过 MCP 由 Copilot 探索浏览器。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按照新格式报告结果。QA 将这些结果与需求审查和测试覆盖率以及浏览器证据整合在一起，然后再创建 PR。

添加测试应弥补真实缺口；无需新测试即可完成的 QA 运行也可能是正确的。授权合并前，请审查代码和证据，并在发生更改后刷新受影响的证据。

## 最佳实践

你提供给 Copilot 的上下文和工具会影响其工作。在本研讨会中，你更新了说明，自定义了技能，创建了 QA 配置，并配置了 MCP 服务器。可在不同会话中复用这些自定义项，并根据团队需求调整。说明用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专门角色，MCP 服务器用于连接外部工具。应审查实际改动和工具结果，而不只看智能体摘要。

让**模式和模型**与任务相匹配。构建前用 **Plan** 思考方案；通过 **Interactive** 对聚焦改动保持参与；对范围明确的任务使用 **Autopilot**。日常编辑选择速度较快的模型，复杂工作选择能力更强的模型。

上下文的重要性不亚于基础设施。清楚说明要构建**什么**、**为什么**以及**如何实现**，会显著改变输出。

## 更多可探索内容

你已掌握核心工作流。以下是一些值得了解的其他 CLI 功能：

- 使用 `/review` 请代码审查智能体分析改动。
- 使用 `/rubber-duck`讨论问题并获得另一种视角。
- 使用 `/fleet`并行协调独立子任务。
- 使用 `/worktree`隔离不同任务。
- 使用 `/delegate`将任务委派给 Copilot 云智能体。

## 后续步骤

提高任何工具的使用能力，最好的方法就是持续使用！将它用于生产代码、个人项目，也用于你构思多年但一直没有开始的小应用。与团队分享经验，并向他人学习。和往常一样，继续探索文档。

如果想从终端扩展 Tailspin Toys，请继续可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app] 或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
