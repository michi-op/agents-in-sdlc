---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

筛选功能已通过智能体模式构建完成。创建拉取请求前，应在浏览器中确认其可正常运行。接下来连接 **Playwright MCP 服务器**，让 Copilot 驱动真实浏览器测试功能并发布分支。

在本练习中，你将：

- 了解 Model Context Protocol（MCP）及 MCP 服务器如何为 Copilot 扩展工具；
- 将 Playwright MCP 服务器添加到工作区；
- 请 Copilot 使用浏览器手动测试筛选功能；
- 发布分支并为筛选工作创建拉取请求。

## 什么是 MCP？

当智能体能够超越编辑器时，智能体模式会更强大。MCP 是 Copilot 与外部工具和服务通信的标准方式。

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)让 AI 智能体能够与外部工具和服务通信，以实时获取最新信息并代你执行操作。工具和资源通过 MCP 服务器访问，服务器充当智能体与外部工具和服务之间的桥梁。

常用服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：管理仓库、议题和拉取请求。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化。

> [!CAUTION]
> 应像对待项目其他依赖一样审查 MCP 服务器。使用前请审查源代码、验证发布者并考虑安全影响。

## 审查 MCP 配置

`.vscode/mcp.json` 配置了工作区可用的 MCP 服务器。

1. 打开 `.vscode/mcp.json`。
2. 确认已包含 `github`服务器：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

此项来自项目模板，因此 Copilot 可以读取议题。它使用远程 GitHub MCP 服务器，无需本地安装，首次使用工具时会提示通过 GitHub 认证。

## 添加 Playwright MCP 服务器

在 `.vscode/mcp.json`中与 `github`并列添加 `playwright`：

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

保存文件。`playwright` 是本地服务器，VS Code 会通过 `npx @playwright/mcp@latest` 启动它；`--headless`适用于没有桌面的 Codespace。

## 启动并信任服务器

VS Code 会按需启动 MCP 服务器。可在 `.vscode/mcp.json`中选择 **Start**手动启动；如 VS Code 询问是否信任服务器，请审查配置并确认。

## 测试筛选功能

应用运行时，请 Copilot 使用 Playwright 测试筛选：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

读取报告并对照议题验收标准。如发现问题，请要求 Copilot 修复后再创建拉取请求。

> [!NOTE]
> 测试需要应用运行在 `http://localhost:4321`。如果浏览器未安装，可运行 `npx playwright install chromium`。

## 发布分支并创建拉取请求

确认功能正常后发布 `filtering-vscode`分支：

1. 在 **Source Control** 面板中审查 Copilot 改动。
2. 选择 **+**暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。
4. 选择 **Publish**推送分支。

在 Copilot Chat 中选择 **New Chat** 和 **Agent**，请它根据议题创建 PR：

```plaintext
Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
```

审查生成的 PR，但暂时不要合并。

## 总结与后续步骤

本练习中，你：

- 了解了 MCP 及 MCP 服务器如何扩展 Copilot；
- 添加了 Playwright MCP 服务器；
- 在浏览器中测试筛选功能；
- 发布分支并创建拉取请求。

接下来，[创建自定义智能体][next-lesson]以简化可访问性审查等专门任务。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
