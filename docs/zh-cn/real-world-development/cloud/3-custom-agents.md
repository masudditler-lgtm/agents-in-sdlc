---
title: "练习 3 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

GitHub Copilot 中的[自定义代理][custom-agents-concept]让你能够创建专门的 AI 助手，以适应开发流程中特定的任务或领域。在存储库的 `.github/agents` 文件夹中用 Markdown 文件定义代理，可以为 Copilot 提供专门的说明、最佳实践、编码模式和领域知识，帮助它更高效地完成特定类型的工作。团队可以将专业知识整理成可复用的代理，例如执行 [WCAG][wcag] 合规检查的无障碍代理、遵循安全编码实践的安全代理，或维护一致测试模式的测试代理。

自定义代理通过项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可以在全局路径 `~/.copilot/agents` 中定义。每个文件至少要包含 `name` 和 `description` YAML frontmatter，后面接一段用于定义代理行为、专业知识和说明的 Markdown 提示。

### 比较自定义代理和代理技能

自定义代理和[代理技能][agent-skills-concept]有一些相似之处。两者主要通过 Markdown 文件定义，并告诉 AI 如何执行操作。最简单的区分方法是：**自定义代理**是工作者，**技能**是工具。

自定义代理拥有独立的上下文窗口，并且能够协调技能（甚至其他代理）来完成工作。在本实验中，无障碍自定义代理会根据无障碍指南审查并更新网站；执行过程中，它可以调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义代理没有唯一的“正确”方式。与 AI 的其他应用一样，应通过测试和迭代找到适合你环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将通过自定义代理了解以下内容：

- 如何定义自定义代理。
- 如何将任务分配给自定义代理。

## 场景

Tailspin Toys 致力于让所有用户都能使用其众筹平台，不受视觉能力或偏好影响。近期用户反馈指出，一些用户觉得当前深色主题难以阅读，因为文字与背景颜色对比度不足。为解决这一无障碍问题，设计团队要求实现一种可由用户开关的高对比度模式。

无障碍支持至关重要，因此你希望尽快实现此功能。你将使用自定义代理生成所需功能。

## 查看无障碍自定义代理

我们已经为你创建了无障碍自定义代理。先查看其内容，了解它会如何引导 Copilot。

返回 codespace，然后查看无障碍自定义代理文件：

1. 打开 `.github/agents/accessibility.md`。
2. 留意包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义代理必须包含 `name` 和 `description` frontmatter。

3. 继续浏览后续部分，了解其中介绍的内容：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 代码示例。
   - 常见问题和错误列表。

## 创建并分配问题

任务控制中心是管理环境中所有代理的中心位置。你可以将任务分配给 Copilot 云端代理、监视任务，甚至重新引导代理并提供额外指导。现在，我们将分配任务，让 Copilot 创建高对比度模式。

1. 打开存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 创建空白问题。
5. 将 **Title** 设置为 `Add high contrast mode to website`。
6. 将 **Description** 设置为：

    ```plaintext
    我们需要为网站添加高对比度模式。应提供一个高对比度开关，供用户设置。浏览器应将该设置存储在本地存储中。
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。
9. 从自定义代理列表中选择 **Accessibility agent**。

    ![云端代理分配界面截图，其中突出显示了自定义代理和无障碍代理](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 将在后台开始处理任务！

## 总结和后续步骤

本课介绍了 GitHub Copilot 中的[自定义代理][custom-agents]，即针对特定任务和领域定制的 AI 助手。借助自定义代理，你可以将团队专业知识和标准整理成可复用的代理，引导 Copilot 更有效地完成特定类型的工作。

你了解了以下内容：

- 如何定义自定义代理。
- 如何将任务分配给自定义代理。

Copilot 正在实现高对比度模式；接下来我们会回到任务控制中心，[监视并引导代理会话][next-lesson]。

## 资源

- [关于自定义代理][custom-agents]
- [准备在组织中使用自定义代理][org-custom-agents]
- [准备在企业中使用自定义代理][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云端代理][previous-lesson] | [下一课：监视和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
