---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 审查工作

在本实验中，你与 GitHub Copilot 协作完成了多个任务，以改进用户体验并添加功能。你让 Copilot 为代码添加文档、构建相关游戏功能供设计团队迭代，并实现包含高对比度和浅色模式开关的无障碍功能。现在来检查代码修改；如有必要，可以向 Copilot 提供反馈，让它改进工作，然后再为团队其他成员启用审查。

### 场景

如前所述，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循常规 DevOps 流程。基于这一点，在为团队其他成员启用审查之前，先检查 GitHub Copilot 对文档、相关游戏功能和无障碍功能提出的修改。

## 安全与 GitHub Copilot 云端代理

Copilot 云端代理以异步且无需监督的方式执行任务，因此设置了一些安全限制以确保操作安全，包括：

- Copilot 对存储库只有读取权限，对其用于编写代码的分支才有写入权限。
- 云端代理在 GitHub Actions 中运行，并会创建独立的临时工作环境。
- GitHub Actions 工作流必须由人工批准后才能运行。
- [默认情况下，外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 审查生成的文档

先查看 GitHub Copilot 云端代理创建的第一个拉取请求（PR）——为代码添加文档。你将通过 GitHub.com 上的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器调用。你也可以[自定义或禁用 Copilot 云端代理防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests** 打开拉取请求列表。
3. 打开标题类似 **Add missing documentation** 或更完整描述的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。如果是这样，请等待 Copilot 完成。可能需要几分钟；你可以稍作休息或回顾目前为止学到的内容。

4. 拉取请求准备就绪后，选择 **Files changed** 选项卡并检查修改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 浏览更新后的代码，其中包含新添加的 TSDoc 文档注释和其他文档。具体修改内容可能会有所不同。

    浏览时，留意 TSDoc 文档注释、TypeScript 约定和注释标题。这些要求来自你在练习 2 开始时查看的自定义说明文件。

6. 检查完毕并确认内容无误后，返回 **Conversation** 选项卡并向下滚动。
7. 你应该会看到有工作流等待批准的提示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应该会显示在拉取请求的检查部分并进入队列。如果一切正常，单个 Astro 应用的项目检查应全部通过。完成可能需要几分钟。

## 向 GitHub Copilot 请求修改

与 Copilot 协作处理拉取请求并非单向过程。你可以像提及团队其他成员一样，在 PR 评论或代码行内评论中提及 Copilot。Copilot 会读取这些评论，并启动另一个会话来处理请求。由于结果不是确定性的，我们无法给出必须照抄的提示文本。以下是一些可以让 Copilot 修改的示例：

- 在每个代码文件顶部添加简短说明文件用途的注释标题。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用的结构。

1. 发表评论，请求修改生成的文档，并像提及其他用户一样标记 **@copilot**。可以采用上述任一建议，也可以提出其他你希望 Copilot 添加到代码库中的文档要求。
2. 选择 **View Session**，查看 Copilot 如何执行任务。留意 Copilot 会启动新会话来进行更新。
3. 选择 **Back to pull request** 返回拉取请求。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成修改后，拉取请求中应该会出现新的提交。
5. 选择 **Files changed** 选项卡，检查修改。

如果还不满意，可以继续迭代。满意后，可以将 PR 从草稿状态改为准备审查，然后合并到 main 分支。

![将 PR 标记为准备审查](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot 为解决游戏详情页显示相关游戏问题所创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 或更完整描述的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 检查完毕并确认内容无误后，返回 **Conversation** 选项卡并向下滚动。
6. 你应该会看到有工作流等待批准的提示。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流应该会显示在拉取请求的检查部分并进入队列。如果一切正常，单个 Astro 应用的项目检查应全部通过。完成可能需要几分钟。
9. **可选：**你还可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 中的终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已经构建了相关游戏功能！和之前一样，你可以通过迭代与 Copilot 云端代理协作并请求更新。例如，可以要求 Copilot 调整显示的相关游戏数量，或确保添加注释标题和 TSDoc 文档注释（请记住，这项任务是在更新自定义说明**之前**分配的！）。和之前一样，可以在 **Conversation** 选项卡中发表评论来提出要求，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍自定义代理实现的无障碍功能。此 PR 应包含你在练习 3 中分配的高对比度模式，以及在练习 4 任务控制中心中提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 或更完整描述的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。如果是这样，请等待 Copilot 完成，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 检查实现，重点关注：
   - 用于切换模式的开关 UI 组件。
   - 使用本地存储持久化用户偏好。
   - 高对比度和浅色模式的 CSS 或样式修改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 检查完毕并确认内容无误后，返回 **Conversation** 选项卡并向下滚动。
7. 你应该会看到有工作流等待批准的提示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应该会显示在拉取请求的检查部分并进入队列。如果一切正常，单个 Astro 应用的项目检查应全部通过。完成可能需要几分钟。
10. **可选：**你可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开 Codespace 中的终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式开关，确认它们正常工作，并且在页面重新加载后仍然保留设置。

留意无障碍自定义代理如何引导 Copilot 按照无障碍最佳实践实现这些功能。如果发现无障碍问题或改进机会，可以像处理之前的 PR 一样，在评论中标记 **@copilot** 请求更新。

## 可选练习 — 继续委派任务

云端代理最适合处理待办列表中的真实任务，让你可以先去做其他工作。不妨多练习这一方式：在存储库中创建几个问题并分配给 Copilot。以下是一些建议：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表页添加分页。
- 为数据访问帮助函数添加输入验证和错误处理。

## 总结

你完成了云端代理工作流程。在这些课程中，你：

- **检查了此存储库自带的自定义说明文件**，了解它们稍后如何影响云端代理的输出。
- **将问题分配给 Copilot 云端代理**，并观察它如何设置环境、规划任务并异步执行。
- **创建并使用了自定义代理**处理无障碍问题，添加高对比度和浅色模式开关。
- **将 Copilot 代理页面用作任务控制中心**，监视并在会话进行中引导无障碍任务。
- **审查并迭代了云端代理的拉取请求**，通过标记 `@copilot` 请求修改并批准工作流。

## 回顾和后续步骤

你已完成云端代理工作流程。如果想继续探索，其他工作流程可以补充你在这里学到的内容：

- 🖥️ **[VS Code 工作流程](../../vscode/)** — 直接在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 工作流程](../../cli/)** — 在终端中通过 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云端代理桥接，交付两项经过审查的修改。

在自己的存储库中，可以尝试以下后续练习：

- 将重构或测试覆盖率问题分配给云端代理。
- 为其他领域创建自定义代理。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub 问题分配给 Copilot][assign-issue]
- [Copilot 云端代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云端代理防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
