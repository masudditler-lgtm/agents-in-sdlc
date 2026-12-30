---
title: "课程 9 - GitHub Copilot CLI 斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话以及可选委派任务到云端的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

和其他优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多斜杠命令。它们可以访问高级功能、幕后信息和其他配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。现在来看看其他几个实用命令。

在本课中，你将：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解如何通过 `/share` 导出或共享会话。
- 探索用于并行工作、工作树和委派任务到云端代理的可选命令。

## 场景

CLI 核心流程已完成。现在来看看一些其他功能——管理上下文、切换模型、共享会话，以及可选择将工作委派给 [Copilot 云端代理][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理较大或较复杂的任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话；你也可以使用斜杠命令自行查看或压缩上下文。

1. 返回 Codespace。如果 Copilot CLI 尚未运行，请从存储库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 记下模型、当前令牌用量，以及上下文如何分配给系统说明、工具、消息和剩余空间。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果对话本来就很短，变化可能不大。

> [!NOTE]
> Copilot CLI 会在上下文窗口快满时自动压缩。想自行选择压缩时机时，可以使用 `/compact`。切换到无关任务并希望开始全新对话时，可以使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有优势，开发者也有各自的偏好。Copilot CLI 可以列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型和用量信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队协作和分享经验有助于所有人更好地使用 AI 工具。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享的链接，或发布 GitHub gist。

1. 输入 `/help`，查看你所用版本中的 `/share` 选项。
2. 如果要共享会话，请选择合适的目标，例如使用 `/share file` 导出本地 Markdown 文件。
3. 发送或发布导出内容之前先进行检查。会话导出可能包含提示、回复和项目详细信息。

发布链接或 gist 是可选操作。不要发布团队不打算公开的存储库或对话内容。

## 可选：扩展或委派工作

核心工作坊已经完成。Copilot CLI 还提供了处理大型任务的命令：

- `/fleet` 可将相互独立的子任务分配给子代理，并行运行。
- `/worktree` 可为单独任务创建隔离的 Git 工作树。
- `/delegate` 可将任务发送给 Copilot 云端代理，由其异步工作并可能创建拉取请求。

这些命令是可选的，因为它们可能创建额外的工作树，或在远程环境中执行工作。尝试前，请先开始一个范围明确的新任务，并通过常规流程检查结果。如果想深入了解异步代理工作，请继续学习[云端代理工作坊][cloud-workshop]。

## 总结和后续步骤

在 Copilot CLI 中使用斜杠命令可以配置工具、共享会话并查看幕后运行情况。在本课中，你：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解了如何通过 `/share` 导出或共享会话。
- 探索了用于并行工作、工作树和委派任务到云端代理的可选命令。

Copilot CLI 还有更多斜杠命令和功能等你探索！接下来，[回顾所学内容][next-lesson]并了解继续学习的后续步骤。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [在 Copilot CLI 中管理上下文][context-management]
- [关于 Copilot 云端代理][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
