---
title: "练习 0：前置条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，需要先完成准备。你将创建 Tailspin Toys 仓库的副本，并启动可用于编辑说明文件、审查云智能体成果的 [Codespace][codespaces]。

## 设置实验仓库

要创建用于编写代码的仓库副本，请从[模板][template-repository]创建实例。新实例将包含实验所需的全部文件，后续练习都会使用它。

1. 在新浏览器窗口中导航到 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template**，创建仓库副本，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果研讨会由 GitHub 或 Microsoft 主办，请遵循导师提供的说明；否则，请在有权使用 GitHub Copilot 的组织中创建新仓库。

    ![仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录所创建的仓库路径（**组织或用户名/仓库名**），后续实验会使用它。

## 创建 Codespace

接下来使用 Codespace 完成实验练习。

[GitHub Codespaces][codespaces]是一种基于云的开发环境，可直接在浏览器中编写、运行和调试代码，并提供支持多种编程语言、扩展和工具的完整 IDE。

1. 导航到新创建的仓库。
2. 选择绿色的 **Code**按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**标签页，再选择 **+**按钮创建新的 Codespace。

    ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

Codespace 的创建需要几分钟；与手动安装所有服务相比仍快得多。此时可继续探索 GitHub Copilot 的其他功能。

> [!CAUTION]
> 你将在后续练习中返回此 Codespace。暂时请保持浏览器标签页打开。

> [!NOTE]
> 本研讨会可在 Codespace 或本地 [开发容器][dev-containers]中运行。两者都能确保环境具备顺利完成所需的前置条件。如果希望在本地运行，请在 VS Code 中打开克隆的仓库，并在提示时选择 **Reopen in Container**；VS Code 会构建 Codespace 使用的相同开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验仓库副本，并开始创建将用于与 Copilot 云智能体协作的 Codespace。

## 下一步

接下来添加云智能体遵循的自定义说明。继续阅读[练习 1：自定义说明][next-lesson]。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建仓库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
