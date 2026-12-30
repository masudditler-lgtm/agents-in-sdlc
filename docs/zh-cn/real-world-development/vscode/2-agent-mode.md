---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行一系列操作，例如运行测试。开发者通常需要找出所有相关文件、进行修改、运行测试、调试、找出漏改的文件并再次更新……事情往往不止于此。

Copilot 代理模式正适用于这种情况。

Copilot 代理模式可以在 IDE 中更自主地工作。它的行为类似开发者：先探索现有项目结构，再进行所需修改、运行测试等任务，并自动修复发现的问题。接下来了解如何使用代理模式为网站添加新功能。

> [!NOTE]
> 尽管名称相似，代理模式和云端代理针对的是两种不同体验。代理模式在 IDE 中执行任务，便于快速反馈和互动。云端代理则像团队成员一样异步工作，通过问题和拉取请求与你协作。

在本练习中，你将了解：

- Copilot 代理模式如何探索项目、识别相关文件并协调修改。
- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能。
- 合并到代码库之前，如何审查 Copilot 代理模式生成的修改和测试。

## 场景

游戏列表不断扩大，你希望用户能够按类别和发行商筛选。上一练习中，你已经添加了发行商帮助函数；现在将使用 Copilot 代理模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

开始修改之前，先探索 Tailspin Toys 网站，了解当前功能。

该网站是一个带有开发者主题的棋盘游戏众筹平台。用户可以查看游戏列表和游戏详情。这是一个单独的 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 frontmatter 使用 Drizzle ORM 直接查询本地 SQLite 数据库；没有单独的后端 API 或客户端 UI 框架。可复用的数据访问帮助函数位于 `src/lib/` 中，交互功能则通过使用标准 DOM API 的小型 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，可启动单个 Astro 开发服务器，简化网站运行方式。按照以下步骤在 GitHub Codespace 中运行：

1. 返回 Codespace。上一练习结束后应处于 `main` 分支。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端。
3. 创建并切换到筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器启动后，应该会显示类似以下内容的横幅，指明服务器 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现提示框，询问是否要打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中从终端选择 localhost URL 时，它会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向 Codespace 的私有隧道，网站服务器现在就在其中运行！

### 探索网站

网站启动后，你可以探索它的功能。主要功能包括：

- **主页**：显示棋盘游戏列表，包括标题、图片和说明。
- **游戏详情页**：选择游戏后，会打开详情页，显示标题、说明、发行商和类别等更多信息。

## 使用 Copilot 探索待办列表

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始一个全新对话。模式和模型因练习而异；每个步骤会在适用时注明。

网站的初始实现已经可以正常工作，但我们希望添加新功能。先查看待办列表。根据模板设置项目时，系统已自动创建了一些问题；让 GitHub Copilot 为你列出这些事项。

1. 在 Chat 视图的代理下拉列表中选择 **Agent**。**Agent** 代理可以自主规划并跨文件实现修改、运行终端命令和调用工具。

   ![显示 Chat 视图代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并不偏好任何特定模型。构建本工作坊时使用的是 Claude Sonnet 4.5，因此将它列入说明，希望让你获得相对一致的代码建议。不过，LLM 的输出具有概率性，你看到的建议可能与本工作坊不同。这是正常且预期的情况。

> [!NOTE]
> 由于 LLM 的概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能够完成任务。

3. 向 Copilot 发送以下提示，询问待办列表：

   ```plaintext
   请列出我的 GitHub 存储库中的待办事项。根据对用户最有帮助的程度，帮我确定优先级。
   ```

4. 选择 **Continue** 运行列出所有问题的命令。
5. 查看生成的问题列表。

Copilot 甚至根据它认为对用户最有帮助的程度，为事项排定了优先级。

## 查看说明文件

让代理开始生成代码前，先查看用于向 Copilot 提供工作上下文的说明文件。我们将使用[用户界面（UI）说明文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 留意文件中有关添加功能的整体指南，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向特定文件类型说明的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件可以引用其他说明文件和项目中的文件。路径相对于说明文件所在位置。这样可以复用内容、将复杂说明拆分成较易管理的部分，并提供示例和模板。

## 实现筛选功能

要完成筛选功能，至少需要对应用进行三处修改：

- 在数据层（`src/lib/`）中添加或完善剩余的筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页，加入筛选 UI。

此外，合并前还要运行测试并确保通过。Copilot 代理模式可以代劳！现在开始添加功能。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 说明文件。

   ![选择 UI 说明文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图代理下拉列表中仍然选中 **Agent**。

   ![显示 Chat 视图代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确认仍然选中了 **Claude Sonnet 4.5** 模型。
5. 使用以下提示，让 Copilot 根据待办列表中的相关问题实现功能：

   ```plaintext
   请根据待办列表中相关 GitHub 问题的要求，更新网站，添加按发行商和类别筛选的功能。上一个练习已创建发行商帮助函数，请保留并根据需要完善相关工作，同时完成剩余的数据层、UI 和测试。完成前确保所有测试都通过。服务器已经运行，无需重新启动。
   ```

6. 观察 Copilot 如何先探索项目，找到相关文件。它应该会找到数据层帮助函数、UI 和测试，然后开始修改文件并运行测试。

   ![显示 Copilot 探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。具体时间取决于任务和代码库的复杂度，可能需要几分钟。过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有修改旁边都会显示 **Keep** 或 **Undo**，因此工作进行时无需选择这些按钮。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 面板中的对话框截图，提示用户确认是否运行测试](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，也可能看到一些测试失败，这都没问题！Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务并且不再发现错误。

   ![完整 Copilot 代理模式会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找可能的问题。

> [!CAUTION]
> 请记住，始终要检查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，探索新功能！
11. 确认一切正常并检查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习中，你使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加了新功能。你了解了：

- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能。
- Copilot 代理模式如何探索项目、识别相关文件并协调修改。
- 合并到代码库之前，如何审查 Copilot 代理模式生成的修改和测试。

接下来，我们将使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 额外探索练习 – 实现分页

随着游戏列表不断扩大，我们需要支持分页。使用本练习中学到的技能，让 Copilot 更新网站以实现分页。代码方面可以考虑：

- 遵循现有最佳实践，包括使用已有说明文件。
- 考虑分页方式：允许用户选择每页条目数，还是将条目数固定。
- 编写提示时，应提供 Copilot 所需的指导，确保实现符合你的预期。
- 你可能需要与 GitHub Copilot 迭代，提出修改要求并补充上下文。这是使用 Copilot 的正常流程！

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
