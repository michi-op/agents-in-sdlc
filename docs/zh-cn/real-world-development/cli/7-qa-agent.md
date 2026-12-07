---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建一个 QA 自定义智能体，将议题需求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在将这些能力整合到一个具有明确 QA 流程的自定义智能体中。

在本课中，你将：

- 了解自定义智能体如何使用说明、技能和 MCP 工具。
- 创建并检查可复用的质量保障配置。
- 选择 QA 智能体，并将其发现与筛选议题进行比对。

## 场景

Tailspin Toys 希望在创建拉取请求（PR）前，对需求、代码质量、自动检查、测试覆盖率和浏览器行为进行一致的审查。自定义智能体可以协调这一 QA 流程，并提供可复用的报告。

## 什么是自定义智能体？

自定义智能体是用 Markdown 配置定义的 Copilot 专门版本。配置描述智能体的用途、说明和可用工具。本研讨会将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用过的自定义功能承担不同任务：仓库说明描述团队标准；`quality-checks` 技能封装可重复检查；Playwright MCP 提供浏览器工具；QA 配置告诉 Copilot 如何使用这些能力评估需求并报告发现。它不会取代这些能力，也不需要另一个会话。

## 创建 QA 配置

在创建功能 PR 前，请 Copilot 创建可复用的 QA 配置。该配置将定义 QA 执行的检查及必须遵守的边界。

1. 返回 Codespace，并确认筛选会话处于 Interactive 模式。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新智能体前，请审查其配置，以确认 Copilot 捕获了预期的 QA 工作流和边界。这样可防止不完整或范围过大的智能体在你只想验证功能时修改实现。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读前置元数据。`description` 是必需字段；`name` 为可选字段，但添加后会为智能体提供清晰的显示名称。
3. 阅读配置说明，并确认 QA 从需求出发，遵循仓库说明，运行 `quality-checks` 技能，并使用 Playwright MCP。
4. 确认 QA 会报告支持证据、修改实现代码前询问，并且不会提交更改或创建拉取请求。
5. 如果生成的配置遗漏了这些职责或边界，请在继续前要求默认智能体修订。

## 针对议题运行 QA

Copilot CLI 会在会话启动时加载项目智能体。创建配置后恢复相同的筛选会话，然后选择 QA，使其能够使用议题和已在上下文中的规划决定。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建智能体时，它可能不会立即出现在可用智能体列表中。但它确实存在，上述命令会激活它。

2. 使用以下提示要求 QA 智能体审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体开始工作！
4. 完成后阅读它提供的报告！

## 总结与后续步骤

你已向工作流添加可复用的专门角色，并审查了它的工作。本课中，你：

- 了解了自定义智能体如何使用说明、技能和 MCP 工具。
- 创建并检查了可复用的质量保障配置。
- 选择了 QA 智能体，并将其发现与筛选议题进行比对。

现在，实施、技能更新、QA 配置、测试和验证报告均已准备好接受审查。接下来，你将[在功能 PR 中整合这些成果并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
