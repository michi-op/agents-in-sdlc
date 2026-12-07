---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用的简单更新通常涉及多个文件，并需要运行测试。开发人员通常需要定位文件、修改、运行测试、调试、修正漏掉的文件，然后再次更新。

Copilot 智能体模式可自主探索项目结构、协调文件改动、运行测试并修正发现的问题。

> [!NOTE]
> 智能体模式和云智能体面向不同体验。智能体模式在 IDE 中运行并提供快速反馈；云智能体则异步充当团队成员，通过议题和拉取请求协作。

在本练习中，你将了解 Copilot 智能体模式如何探索项目、定位相关文件、协调更改，以及实现跨 UI 和数据层的新功能。

## 场景

随着游戏数量增加，希望允许用户按类别和发行商筛选。上一练习已添加发布商辅助函数，现在使用智能体模式完成剩余的数据层、UI 和测试工作。

## 启动 Tailspin Toys 网站

1. 返回 Codespace，并确认已回到 `main`。
2. 创建筛选分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. 启动网站：

   ```bash
   npm run dev
   ```

4. 当终端显示 `http://localhost:4321` 时，在浏览器中打开该地址。在 Codespace 中，该链接可能重定向到类似 `https://<codespace-name>-4321.app.github.dev/`的私有隧道。

## 使用 Copilot 探索待办事项

在 Copilot Chat 中选择 **Agent** 并选择可用模型（本研讨会以 Claude Sonnet 4.5为例）。发送：

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

审查 Copilot 列出的议题及其优先级。

## 实现筛选功能

需完成至少三类更新：

- 在数据层（`src/lib/`）添加或完善筛选逻辑；
- 添加或更新筛选行为测试；
- 更新游戏列表页并加入筛选 UI。

在 Copilot Chat 中选择 **New Chat**，添加 UI 说明文件，并确保选择 **Agent** 和合适模型。发送：

```plaintext
Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
```

Copilot 会探索项目、定位数据层和 UI 文件、修改代码并运行测试。审查生成的代码，并在浏览器中验证筛选功能。满意后选择 **Keep**。

> [!CAUTION]
> 应始终审查 Copilot 或任何 AI 工具生成的代码。

## 可选：实现分页

可提示 Copilot 实现游戏列表分页。指定是否允许用户选择页面大小，以及是否应使用固定大小，并遵循现有说明文件。

## 总结与后续步骤

恭喜，你已使用 Copilot 智能体模式跨 UI 和数据层添加功能，并审查了代码和测试。

接下来，[使用 Playwright MCP 服务器测试功能][next-lesson]并创建拉取请求。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
