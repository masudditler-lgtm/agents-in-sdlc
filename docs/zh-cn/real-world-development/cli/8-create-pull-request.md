---
title: "课程 8 - 创建并合并功能 PR"
description: "一起审查筛选功能、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能实现、说明更新、技能更新、质量保证（QA）配置和测试都保存在同一分支上。现在一起审查这些内容并创建拉取请求。之前你亲自合并了星级评分拉取请求（PR）；这次将使用 **Agent Merge** 管理合并流程。

> [!NOTE]
> 通常会将功能、说明更新、技能更新和 QA 代理拆分到几个独立 PR 中。为了简化本工作坊，筛选功能和完整的质量流程都放在同一对话和分支中，最终一并提交到此 PR。

在本课中，你将：

- 了解 Agent Merge 及其如何自动化合并流程。
- 检查完整的功能修改和验证证据。
- 创建筛选功能 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选功能的整个流程中，你使用 Copilot 规划、实现和验证了功能。Tailspin Toys 现在希望自动处理剩余 PR 工作，同时由开发者掌控合并授权。

## 了解 Agent Merge

**Agent Merge** 会自动处理 PR 合并所需的剩余工作。启用后，Copilot 会解决阻碍 PR 合并的问题，包括修复失败的持续集成（CI）检查、回复审查意见，以及在需要时进行变基；随后，在存储库允许的情况下启用 GitHub 自动合并。

此前一直由你亲自选择 **合并拉取请求**。现在可以将这项工作交给 Agent Merge。启用之前，请先审查工作并确认已准备就绪。

## 使用 Agent Merge 管理 PR

代码已全部完成。现在一起审查并创建 PR，然后让 Agent Merge 处理后续流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开代理对话框。
3. 在选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用命令 `/pr create` 创建 PR。
5. 使用 `/pr agentmerge` 激活 Agent Merge。
6. Copilot 会监视 PR 上的持续集成流程。所有检查成功后，它将执行合并。
7. 确认看到 Copilot 显示类似“PR #14 was squash-merged successfully.”的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需的批准、分支保护、合并队列、存储库设置或权限要求。如果合并受阻，请查看报告的原因，并在存储库允许时手动完成审查后的合并。

## 总结和后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及处理拉取请求。你：

- 了解了 Agent Merge 及其如何自动化合并流程。
- 检查了完整的功能修改和验证证据。
- 创建了筛选功能 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

接下来，你将[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，了解上下文、模型、会话共享和可选的云端委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
