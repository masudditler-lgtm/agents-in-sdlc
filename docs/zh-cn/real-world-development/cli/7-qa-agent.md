---
title: "课程 7 - 创建并使用 QA 代理"
description: "创建 QA 自定义代理，将问题需求、质量检查技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已经使用 `quality-checks` 技能运行自动化检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在，你将把这些功能组合到一个自定义代理中，并为其定义清晰的 QA 流程。

在本课中，你将：

- 了解自定义代理如何使用说明、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 代理，并根据筛选问题检查其结果。

## 场景

Tailspin Toys 希望在创建拉取请求（PR）前，以一致的方式检查需求、代码质量、自动化检查、测试覆盖率和浏览器行为。自定义代理可以协调 QA 流程，并生成可复用的报告。

## 什么是自定义代理？

自定义代理是在 Markdown 配置文件中定义的 Copilot 专用版本。配置文件描述代理的用途、说明和可用工具。本工作坊将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用的自定义功能各有用途：存储库说明用于描述团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置则告诉 Copilot 如何使用这些功能评估需求并报告结果。QA 配置不会取代这些功能，也不需要另开对话。

## 创建 QA 配置

在打开功能 PR 前，让 Copilot 创建可复用的 QA 配置。配置会定义 QA 要执行的检查及其必须遵守的边界。

1. 返回 Codespace，确认筛选对话处于 Interactive 模式。
2. 让默认代理创建新的自定义代理：

   ```plaintext
   在 .github/agents/qa.agent.md 中创建名为 QA 的自定义代理。它应根据问题和已达成一致的需求检查功能，遵循存储库说明，运行 quality-checks 技能，使用 Playwright MCP 验证行为，并在测试覆盖不足时添加测试。

   对每项需求，都要提供通过、失败或受阻的结论及支持证据。修改实现代码前必须先询问我；不得提交修改或创建拉取请求。

   目前只创建配置文件，供我审查。
   ```

## 检查配置文件

使用新代理前，先检查其配置，确认 Copilot 设置了预期的 QA 流程和边界。这样可以避免配置不完整或范围过宽，导致它在你只想验证功能时修改了功能本身。

1. 输入 `/diff`，然后打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 是必填项；`name` 可选，但填写后会有清晰的显示名称。
3. 阅读代理说明，确认 QA 从需求开始，遵循存储库说明，运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据、修改实现代码前会询问，并且不会提交修改或创建拉取请求。
5. 如果生成的配置缺少上述职责或边界，请让默认代理修改后再继续。

## 根据问题运行 QA

Copilot CLI 会在对话开始时加载项目代理。创建配置后，恢复同一个筛选对话，再选择 QA，这样它就能使用已有的问题和规划决定。

1. 使用以下命令启用代理：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于你刚创建代理，它可能暂时不会显示在可用代理列表中。它仍然存在，上面的命令会启用它。

2. 使用以下提示让 QA 代理检查功能：

   ```plaintext
   请根据问题和计划中的决定审查筛选功能。现在可以创建 PR 了吗？
   ```

3. QA 代理将开始工作！
4. 完成后，仔细阅读它提供的报告。

## 总结和后续步骤

你添加了一个可复用的专用角色，并检查了它的工作。在本课中，你：

- 了解了自定义代理如何使用说明、技能和 MCP 工具。
- 创建并检查了可复用的质量保证配置。
- 选择了 QA 代理，并根据筛选问题检查了它的结果。

现在，功能实现、技能更新、QA 配置、测试和验证报告都已准备好供审查。接下来，你将[汇总这些内容并创建功能 PR，使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义代理][create-agents]
- [自定义代理配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
