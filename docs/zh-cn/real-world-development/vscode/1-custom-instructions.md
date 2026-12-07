---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。[说明文件][instruction-files]可向 Copilot 提供代码生成的项目准则和任务上下文。

在本练习中，你将：

- 探索仓库自定义说明及按路径限定的说明文件如何传递项目上下文；
- 在现有说明下生成筛选所需的发布商辅助函数；
- 添加新的全仓库标准；
- 再次运行相同提示并观察生成代码采用新标准；
- 提交说明更新和筛选代码切片。

> [!CAUTION]
> 生成代码可能不完全符合新标准。Copilot 具有概率性，重点是观察更新说明后行为趋势，而不是逐字符匹配输出。

## 说明文件

Tailspin Toys 为开发实践制定了准则，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代外观。
- 应使用 TSDoc 注释添加代码文档。
- 应在每个文件顶部添加说明用途的注释块。

`.github/copilot-instructions.md` 是发送给仓库中每个请求的说明文件；`.github/instructions/*.instructions.md` 可为特定语言、文件类型或任务提供指导。Copilot Chat、Copilot CLI 和云智能体都会使用这两类说明。

## 探索项目中的说明文件

1. 打开 `.github/copilot-instructions.md`并查看 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等章节。
2. 打开 `.github/instructions`文件夹，查看 Astro、Drizzle 数据层、测试等说明。
3. 打开 `.github/instructions/unit-tests.instructions.md`，注意 `applyTo: **/*.test.ts`会限定说明适用范围。
4. 打开 `.github/instructions/drizzle.instructions.md`并查看指向其他说明文件及项目示例的链接。

> [!NOTE]
> **Code formatting requirements**章节记录了编码标准，但尚未要求代码内文档。下一步将添加 TSDoc 注释和文件注释标题规则。

## 创建更改分支

1. 返回前一练习使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开终端。
3. 创建并切换分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明前使用 Copilot Chat

打开 Copilot Chat 并选择 **New Chat**，开始干净的会话。

1. 关闭不必要的编辑器标签页。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数位置。
3. 在聊天视图的智能体下拉菜单中选择 **Agent**。
4. 发送：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. 审查 Copilot 生成的类型函数、数据库参数、数组返回值及测试更改。注意代码可能缺少 TSDoc 注释和文件级注释标题。

## 添加全仓库标准

在 `.github/copilot-instructions.md`的 **Code formatting requirements**下方添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存文件。

## 再次运行提示并观察变化

在 Copilot Chat 中选择 **New Chat**，重新打开 `src/lib/publishers.ts`并发送相同提示。注意新代码是否包含文件注释块和 TSDoc 注释。

## 提交说明并推送分支

1. 查看状态：

   ```bash
   git status
   ```

2. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

3. 创建并合并拉取请求，将说明更新和发布商辅助函数合并到 `main`。

## 总结与后续步骤

你已观察 Copilot 如何从说明文件获取上下文，并将更新后的标准应用到代码中。接下来，在[智能体模式][next-lesson]中让 Copilot 跨代码库添加新功能。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
