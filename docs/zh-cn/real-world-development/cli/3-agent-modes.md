---
title: "课程 3 - 代理模式：Plan 和 Autopilot"
description: "使用 Plan 协商实现方案，使用 Autopilot 根据问题实现筛选功能，再用 Interactive 模式检查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们先为项目添加了一项小功能。但较大的修改需要更完善的流程。GitHub Copilot CLI 可以配合组织现有流程工作，帮助我们以正确方式构建正确的功能。本课是多个课程中的第一课，你将遵循典型的代理驱动开发流程：从问题着手实现新功能，确保代码有效、功能符合预期，最终成功合并到项目中。

> [!NOTE]
> 后续功能工作将继续使用同一对话和分支。通常，不同类型的文件会分别使用不同分支或 PR；本课程为了聚焦核心概念而简化了流程。

在本课中，你将：

- 从 GitHub 问题开始新的 Copilot 对话。
- 在 Plan 模式中确定需求。
- 使用 Autopilot 模式实现新功能。
- 检查代码。
- 在转发的浏览器中手动验证功能。

继续开发此功能时，你还将更新存储库说明、自定义现有 `quality-checks` 技能、添加 MCP 验证、创建 QA 代理，并打开功能 PR。

## 场景

Tailspin Toys 的游戏目录不断扩大，访客需要按类别和发行商筛选游戏。待办问题描述了这项功能，但组合类别等细节需要在编码前达成一致。你将先使用 Plan 模式解决这些决策，再授权 Autopilot 在限定范围内实现功能。

## 背景

在开发流程中引入 AI 编码代理，并不会改变软件开发的基本原则。事实上，这些原则变得更加重要！大多数开发者的工作流程大致如下：

1. 从描述待办事项的问题开始。
2. 制定实现方案。
3. 编写并检查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码通过审查且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但大多数流程都与上述步骤类似。

遵循这一标准流程，可以确保 AI 生成的代码符合需求，并经过与手动编写代码相同的审查流程。

## 对话模式

**对话模式**决定代理具有多大自主权。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式之间切换：

- **Interactive**：你与代理协作。代理提出修改建议，并等待你的意见再继续。
- **Plan**：代理先制定计划，在此模式下不能编辑项目文件。
- **Autopilot**：代理自主工作，编写代码、运行测试并不断迭代，直到认为任务完成。

先使用 Plan 模式，检查计划后再使用 Autopilot 实现。

## 从问题开始

开始筛选功能的工作前，返回 Codespace 并确认存储库和终端已就绪。

1. 返回 Codespace。如果它已停止，请重新启动后再继续。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选功能创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有问题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的问题。
9. 按 <kbd>C</kbd> 将问题添加到提示中，并返回 **Session** 选项卡。

此时可以看到提示以 `#7`（或类似编号）开头。使用 `#` 可以将 GitHub 上的问题或拉取请求（PR）加入上下文。

## 规划筛选功能

规划让你有机会在交给 Copilot 实现功能或执行任务前，先确定方案。处理复杂任务时，花些时间规划总是有益的。现在切换到 Plan 模式，让 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的问题引用之后，输入以下提示：

   ```plaintext
   为实现此功能制定一份计划。
   ```

Copilot 会开始制定计划！它会先探索项目，再确定最佳方案。

3. Copilot 可能会询问筛选功能应如何工作。根据你的偏好回答即可，没有唯一正确答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 浏览计划内容。
6. 如果计划的任何部分与你的决定不符，请让 Copilot 修改。

## 批准 Autopilot

计划已经编写并审查完毕，现在可以开始实现了！使用 Autopilot 让 Copilot 开始工作。

Autopilot 会让 Copilot 持续迭代，直到它认为问题已解决。

1. 选择 **Accept plan and build on autopilot (recommended)**，或所用版本中含义相近的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按照既定计划持续迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能会立即开始实现，因此请先检查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再确认检查已完成。

## 检查并验证实现

代码生成后，应像检查其他代码一样在合并前进行审查。现在检查代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff` 并检查筛选功能实现和测试。
3. 对照问题和规划时做出的决定检查结果。
4. 检查代码后，按 <kbd>Esc</kbd> 退出差异视图。
5. 检查项目的验证结果，并让 Copilot 修复失败项。

## 试用新功能

代码看起来没问题了，但实际运行如何？像之前一样启动应用，通过 Codespaces 转发端口打开网站。

1. 请求 Copilot 启动应用：

   ```plaintext
   启动应用，以便我在浏览器中试用筛选功能。告诉我 URL，并让服务器保持运行。
   ```

2. Codespaces 显示端口 `4321` 可用时，选择 **Open in Browser**。
3. 试用按类别、按发行商筛选，以及计划中确定的筛选组合。
4. 确认重置和无结果时的行为符合问题描述和你的决定。
5. 返回 Codespace，让 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你使用不同的对话模式构建并检查了一项功能。在本课中，你：

- 从 GitHub 问题开始新的 Copilot 对话。
- 在 Plan 模式中确定需求。
- 使用 Autopilot 模式实现新功能。
- 检查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，我们将深入了解代码生成过程，确保它遵循文档化的实践，并[使用自定义说明][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
