---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot 置于智能体模式后，它会自主探索代码库、提出更改、编辑文件并运行命令。Copilot Chat 会实时展示工具调用和文件编辑，你可逐项审查差异并接受或拒绝更改。

在本练习中，你将：

- 实时监控可访问性智能体的工作；
- 审查并接受建议的文件编辑；
- 在会话进行中添加浅色模式切换。

## 场景

[练习 4][previous-lesson]中的可访问性智能体正在实现高对比度模式。设计团队又提出了添加浅色模式切换的需求。无需从头开始，可直接引导现有会话扩展工作。

## 监控 Copilot 进度

Copilot Chat 会显示智能体执行的每一步，包括读取、编辑和终端命令。

1. 返回练习 4中的 Copilot Chat。
2. 滚动聊天内容查看工具调用、文件读取和编辑。
3. 对每个差异，选择 **Keep**接受或选择 **Undo**撤销并让智能体再尝试一次。
4. 可打开顶部的 **Files changed**查看本次会话修改的完整工作集。

等待智能体完成高对比度模式实现，并查看最终摘要。

> [!NOTE]
> 工具调用需要权限时（例如运行终端命令），智能体会暂停并显示 **Allow**提示。仅批准你认可的命令。

## 引导智能体添加浅色模式

发送后续提示：

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

智能体会继续探索已有更改并为浅色模式提出编辑。逐项审查差异，可使用 **Keep**或 **Undo**。

如方向不符合预期，可选择聊天输入旁的 **Stop**按钮停止，并发送澄清提示。

> [!TIP]
> 引导进行中的会话比重新开始更快。可使用后续提示调整实现，例如简化 CSS、整合现有设置面板或添加键盘快捷键。

## 审查工作集

提交前快速检查智能体修改的全部内容：

1. 打开 VS Code 中的 **Source Control**。
2. 审查全部更改文件，包括 Astro 组件、样式和相关测试。
3. 打开若干文件并逐项检查差异，确认包含 ARIA 属性、键盘导航、语义化 HTML 和 local storage 持久化。
4. 满意后暂存并提交更改。

## 总结与后续步骤

你已使用智能体模式监控并引导进行中的会话，逐项审查、接受或拒绝文件编辑，并通过后续提示扩展工作而不丢失上下文。

接下来将在[下一课][next-lesson]中发布可访问性工作并审查结果。

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
