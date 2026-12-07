---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]允许你创建专门的 AI 助手，以适配开发工作流中的特定任务或领域。在仓库的 `.github/agents` 目录中通过 Markdown 文件定义智能体后，可为 Copilot 提供聚焦说明、最佳实践、编码模式及领域知识，使其更有效地完成特定类型的工作。团队可将专业知识编入可复用智能体，例如强制执行 [WCAG][wcag] 合规性的可访问性智能体、遵循安全编码实践的安全智能体，或维持一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents` 目录中的 Markdown 文件或 `~/.copilot/agents` 中的全局文件定义。每个文件具有至少包含 `name` 和 `description` 的 YAML 前置元数据，随后是定义智能体行为、专业能力和说明的 Markdown 提示。

### 自定义智能体与智能体技能的区别

自定义智能体和[智能体技能][agent-skills-concept]在逻辑上有一定重叠：两者主要通过 Markdown 文件定义，并告诉 AI 如何执行操作。最清晰的区分是：**自定义智能体是执行者，技能是工具**。

自定义智能体拥有自己的上下文窗口，可在工作过程中编排技能（甚至其他智能体）。本实验中的可访问性自定义智能体会根据可访问性准则审查并更新站点；工作过程中可调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 没有唯一的“正确”方式编写自定义智能体。与其他 AI 功能一样，应进行测试和迭代，以找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

本课将探索：

- 如何定义自定义智能体。
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于让所有用户——无论视觉能力或偏好如何——都能访问众筹平台。近期反馈指出，由于文本与背景对比度不足，部分用户觉得当前深色主题难以阅读。为解决可访问性问题，设计团队要求实现可切换的高对比度模式。

因可访问性至关重要，你将使用自定义智能体生成此功能。

## 审查可访问性自定义智能体

仓库已为你创建可访问性自定义智能体。阅读其内容以了解智能体如何指导 Copilot。

1. 返回 Codespace 并打开 `.github/agents/accessibility.md`。
2. 注意包含 `name` 和 `description` 字段的 YAML 前置元数据。

> [!CAUTION]
> 自定义智能体的前置元数据中的 `name`和 `description`为必需字段。

3. 阅读后续章节，其中包括：
   - 为可访问网站生成代码时的核心职责；
   - 可访问性最佳实践；
   - HTML、CSS 和 JavaScript 代码示例；
   - 常见陷阱和错误列表。

## 创建并分配议题

Mission Control 是处理环境中所有智能体任务的中心位置。你可将任务分配给 Copilot 云智能体、监控任务，并提供新指导。

1. 导航到你的仓库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**创建议题。
4. 标题设为 `Add high contrast mode to website`。
5. 描述设为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. 创建议题。
7. 在右侧选择 **Assign to Copilot**，再从自定义智能体列表选择 **Accessibility agent**。
8. 选择 **Assign**。Copilot 随后将在后台处理任务。

## 总结与后续步骤

本课探索了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是专门面向特定任务和领域的 AI 助手，可将团队专业知识和标准编入可复用智能体。

接下来，[从 Mission Control 监控并引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在组织中准备使用自定义智能体][org-custom-agents]
- [在企业中准备使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
