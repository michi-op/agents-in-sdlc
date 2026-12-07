---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或 Copilot 需要了解背景信息，就应确保这些上下文可被获取。[说明文件][instruction-files]正是用于提供指导，使 Copilot 不仅理解要做什么，也理解应如何做。

在本练习中，你将：

- 掌握项目特定上下文、编码准则和文档标准如何通过仓库自定义说明及按路径限定的说明文件传递给 Copilot；
- 在 `.github/copilot-instructions.md` 中添加一项全仓库标准。

> [!NOTE]
> 与 VS Code 和 CLI 研讨会不同，此处不执行 before/after 提示对比：Copilot 云智能体在 GitHub 议题上异步工作，实时并排展示影响较困难。稍后审查云智能体创建的拉取请求时，你会看到说明文件的影响。

## 说明文件

### 场景

作为优秀开发团队，Tailspin Toys 为开发实践制定了一套准则，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代外观。
- 应使用 TSDoc 文档注释在代码中添加文档。
- 应在每个文件顶部添加说明文件用途的注释块。

通过说明文件，可确保 Copilot 按照突出显示的实践要求获取正确信息并执行任务。

### 自定义说明

自定义说明允许你向 Copilot 提供上下文和偏好，使其更好地理解编码风格和需求。可指定首选编码约定、库以及希望包含的注释类型。可以为整个仓库创建说明，也可为特定类型的文件提供任务级上下文。

说明文件有两种：

- `.github/copilot-instructions.md`：单个仓库级说明文件，Copilot 处理仓库中的**每个**请求时都会接收。它应包含项目级信息，如技术栈、构建内容概览、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型创建说明，用于提供语言（如 TypeScript 或 Astro）或任务（如创建 UI 组件或单元测试）的指导。

> [!NOTE]
> 在 IDE 中工作时，说明文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用仓库级说明和带 `applyTo`前置元数据的 `*.instructions.md`文件。
>
> 此外，Copilot 还支持使用其他标准的说明文件，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

- 将 `copilot-instructions.md`集中在项目级指导，如构建内容说明、项目结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体说明。
- 使用自然语言；让指导清晰，并提供代码应有与不应有内容的示例。

## 探索项目中的自定义说明文件

花一点时间阅读此仓库附带的说明文件：一个核心 `copilot-instructions.md`，以及面向不同任务的 `*.instructions.md`集合。

1. 打开 `.github/copilot-instructions.md`。
2. 阅读项目简述以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等章节。注意 **Code standards**下的嵌套 **GitHub Actions Workflows**指导。
3. 打开 `.github/instructions` 文件夹。注意其中包含 Astro 文件、Drizzle 数据层、测试等说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。顶部的 `applyTo` 字段确定说明适用范围，此处会匹配所有 TypeScript 测试文件（例如 `**/*.test.ts`）。
5. 查看为本项目创建单元测试所采用的说明。
6. 打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意指向其他说明文件（如 `unit-tests.instructions.md`）及项目现有文件的链接。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements**记录了项目编码标准，但尚未要求代码内文档。在后续步骤中，你将添加 TSDoc 文档注释和文件注释标题规则。

## 添加新的仓库标准

此处唯一需要编辑的内容是添加全仓库规则：文档应以 TSDoc 文档注释和文件级注释标题形式放入代码。稍后分配议题时，云智能体会读取此规则。

1. 从 Codespace 终端创建并切换新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. 打开 `.github/copilot-instructions.md`。
3. 找到 **Code formatting requirements**章节（约在第 27行），并在现有标准下方添加：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存文件。

> [!TIP]
> 仓库级说明适合项目范围标准；特定语言、文件类型或任务可使用 `*.instructions.md`。

## 提交、推送并合并说明更新

云智能体会读取议题目标分支中的说明文件。分配议题时，Copilot 会从 `main` 创建分支，因此说明更改必须合并到 `main`。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 GitHub 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一练习分配议题时，云智能体将读取这些说明。

> [!TIP]
> 本研讨会中如希望直接在 `main`工作，可跳过分支并直接提交。分支步骤用于模拟真实项目中的处理方式。

## 总结与后续步骤

你已了解 Copilot 如何从说明文件获取上下文，并向 `.github/copilot-instructions.md` 添加了新的全仓库标准。后续云智能体创建的拉取请求中会体现此标准。

接下来，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于 GitHub Copilot 自定义的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更佳 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件、自定义智能体等资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
