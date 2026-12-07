---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]是专门面向特定任务或领域的 AI 助手。可在 `.github/agents` 目录中通过 Markdown 文件定义智能体，为 Copilot 提供聚焦说明、最佳实践、编码模式和领域知识。团队可将专业知识编入可复用智能体，例如强制执行 [WCAG][wcag] 合规性的可访问性智能体、遵循安全编码实践的安全智能体或维持一致测试模式的测试智能体。

自定义智能体拥有自己的上下文窗口，可编排技能及其他智能体。本实验中的可访问性智能体会根据可访问性准则审查并更新站点。

## 场景

Tailspin Toys 致力于让所有用户都能访问其众筹平台。由于文本与背景对比度不足，设计团队希望添加可切换的高对比度模式。

在本练习中，你将：

- 审查现有可访问性自定义智能体；
- 在 Copilot Chat 中使用该智能体实现高对比度模式。

## 审查可访问性自定义智能体

打开终端并从 `main`创建新分支：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 查看包含 `name` 和 `description` 的 YAML 前置元数据。

> [!CAUTION]
> 自定义智能体的 `name`和 `description`为必需字段。

3. 阅读核心职责、可访问性最佳实践、HTML/CSS/JavaScript 示例，以及常见陷阱和错误列表。

## 在 Copilot Chat 中使用自定义智能体

VS Code 会在 Copilot Chat 底部的智能体下拉菜单中展示 `.github/agents` 中的每个自定义智能体。

1. 在聊天视图中选择 **Agent**。
2. 在聊天底部的智能体下拉菜单中选择 **Accessibility agent**。
3.发送：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. 审查智能体提出的更改、文件路径和差异。

> [!NOTE]
> 此过程可能需要几分钟。智能体会修改 Astro 组件、CSS 和相关测试。

## 总结与后续步骤

接下来，[监控并引导智能体工作][next-lesson]，审查变更并添加浅色模式切换。

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
