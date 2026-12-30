---
title: "课程 10 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流程、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在 Tailspin Toys 的连续工作流程中使用了 GitHub Copilot CLI。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目，并找到了预置的筛选问题。
- 添加星级评分，在转发的浏览器中检查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选问题开始，在 Plan 模式中确定方案，在 Autopilot 模式中实现功能，并在 Interactive 模式中审查结果。
- 使用自定义说明引导代理，随后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并通过真实浏览器探索筛选功能。
- 创建并选择质量保证（QA）自定义代理，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选修改，并授权 Agent Merge 处理筛选 PR。
- 探索了用于管理上下文、模型、会话共享和可选云端委派的斜杠命令。

## 你交付的内容

本工作坊包含两个 PR 里程碑，每个里程碑都从更新后的 `main` 分支创建自己的分支：

1. **星级评分：**在游戏卡片上显示现有的 `starRating`，并明确显示未评分状态。
2. **筛选和质量工作流：**实现筛选、更新说明并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置，并添加相关测试。

从规划筛选功能到创建其 PR，你一直使用同一对话和分支。为了简化工作坊，我们将相关工作合并到一个 PR 中。

## 多种验证方式

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及通过 MCP 让 Copilot 探索浏览器。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。QA 在 PR 创建前，将这些结果与需求和测试覆盖率审查汇总到一起。

新增测试应弥补真实缺口；如果 QA 检查后确认无需新增测试，也可能是正确的结果。授权合并前应检查代码和证据；修改后应刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了说明、自定义技能、创建 QA 配置并配置 MCP 服务器。可以在不同对话中重复使用这些自定义项，并根据团队需求调整。说明用于制定标准，技能用于描述可重复执行的任务，自定义代理用于定义专用角色，MCP 服务器则用于连接外部工具。检查实际修改和工具结果，而不只是代理的摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 在开发前思考方案，使用 **Interactive** 协作完成范围明确的修改，并使用 **Autopilot** 处理范围明确的任务。日常编辑可选择速度更快的模型，复杂工作则可选择能力更强的模型。

上下文和基础设施同样重要。清楚描述要构建的**内容**、**原因**和**方式**，会显著影响输出。

## 继续探索

核心工作流程已经完成。还可以了解一些 CLI 功能：

- `/review`：请求代码审查代理分析修改。
- `/rubber-duck`：讨论问题并获得不同视角。
- `/fleet`：协调相互独立的子任务并行执行。
- `/worktree`：隔离单独的任务。
- `/delegate`：将任务发送给 Copilot 云端代理。

## 后续步骤

提升工具使用能力的最佳方式就是持续使用它！将它用于生产代码、个人项目，或多年想做却一直没动手的小应用。与团队分享经验，也学习其他人的做法。别忘了继续查阅文档。

如果想在终端中继续扩展 Tailspin Toys，可以选修 [Foundry Backer Concierge 系列][foundry]。如需了解其他开发环境，可以探索 [VS Code 工作坊][vscode]、[GitHub Copilot 应用工作坊][app]或 [Copilot 云端代理工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
