---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可让 GitHub Copilot 在云端异步工作。你在 GitHub 上分配工作，云智能体将在后台接手：探索仓库、修改内容并创建拉取请求，让你可以专注于其他事项。

在这些练习中，你将添加云智能体遵循的自定义说明，然后分配一个 GitHub 议题，让它实施工作。你还会审查并使用自定义智能体塑造其工作方式，通过智能体仪表板监控和引导会话，最后审查拉取请求并迭代结果。

## 练习

| 练习 | 主题 | 描述 |
|----------|-------|-------------|
| [0. 前置条件][ex0] | 设置 | 创建仓库和 Codespace |
| [1. 自定义说明][ex1] | 上下文 | 添加云智能体遵循的自定义说明 |
| [2. 云智能体][ex2] | 异步智能体 | 将议题分配给 Copilot 云智能体 |
| [3. 自定义智能体][ex3] | 专门智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控并引导智能体会话 |
| [5. 迭代][ex5] | 审查 | 审查 PR、迭代 Copilot 的工作并选择后续步骤 |

## 前置条件

参加本研讨会前，请确保：

- [ ] 拥有已启用的 GitHub 账户，并订阅 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 已为账户或组织启用 Copilot 云智能体

> [!TIP]
> 没有付费计划？经验证的学生可通过 [GitHub Education][callout-student-plan-education]免费获得 GitHub Copilot。**Copilot Student**计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能，因此可据此完成所有环节。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 云智能体适用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**，Copilot Free 除外。在 Copilot Business 或 Enterprise 中，管理员必须为组织启用。

> [!NOTE]
> 本研讨会不涵盖 MCP。如需探索 Copilot 与 MCP 服务器的结合，请参阅 [CLI 研讨会](../cli/)或 [VS Code 研讨会](../vscode/)。

## 开始

**[从练习 0：前置条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
