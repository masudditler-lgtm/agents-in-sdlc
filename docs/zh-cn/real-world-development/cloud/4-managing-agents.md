---
title: "练习 4 - 监视和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云端代理分别处理了三个任务，用于改进用户体验和添加功能。虽然云端代理异步且自主地工作，但监视这些任务仍然很重要。

你可以通过多种工具管理分配给云端代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个任务控制中心，你可以查看所有具有未关闭拉取请求（PR）的代理任务、探索已执行的操作，甚至在会话进行中引导代理。

在本课中，你将：

- 浏览代理页面，监视云端代理任务。
- 引导正在进行的会话，请求添加额外功能。

## 场景

将高对比度模式任务分配给代理后，团队意识到现在也可以添加浅色模式。既然已经在更新网站样式并添加开关功能，顺便实现浅色模式很合理。你希望引导代理，确保它除了高对比度模式之外，也能添加浅色模式。

## 查看 Copilot 云端代理任务

查看当前分配给 Copilot 云端代理的所有任务状态。

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 留意主面板和左侧面板中的任务列表。你应该会看到自己分配给 Copilot 的任务，包括：
    - 更新代码库文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 工作状态和采用的方案而有所不同。

4. 还可以留意右侧显示的拉取请求（PR）面板，查看 PR 和已更改的文件，以便进一步监视。

## 引导云端代理

现在已经了解活动任务，接下来在代理处理高对比度模式时，让 Copilot 同时添加浅色模式开关。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，等它完成设置并开始处理任务。开始看到类似下方的消息时，说明它已经进入工作阶段。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    在实现高对比度模式的同时，也添加浅色模式。该模式也应提供一个开关，让用户可以选择自己想要的显示模式。
    ```

    ![代理页面中的云端代理任务截图，其中突出显示了引导活动会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！收到消息时，它会先完成当前步骤，然后将新请求纳入工作流程。

和之前一样，这需要几分钟。你可以利用这段时间稍作休息，回顾目前为止所学和体验的内容。

## 总结和后续步骤

本课介绍了 Copilot 代理页面，即监视和引导 GitHub Copilot 云端代理任务的中心位置。在这个任务控制中心中，你可以跟踪所有进行中和已完成的任务、审查正在执行的工作，甚至重新引导进行中的任务以调整范围或提供更多指导。

你了解了以下内容：

- 使用任务控制中心和代理页面监视云端代理任务。
- 重新引导进行中的会话，请求添加额外功能。

Copilot 正在完成无障碍功能的实现，接下来我们将[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
