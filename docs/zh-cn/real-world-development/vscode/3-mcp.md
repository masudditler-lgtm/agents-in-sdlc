---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：代理模式][previous-lesson] · [下一课：自定义代理 →][next-lesson]

你刚刚使用代理模式构建了筛选功能。创建拉取请求之前，应确认它能在浏览器中正常工作。你无需亲自操作应用，而是可以连接 **Playwright MCP 服务器**，让 Copilot 使用真实浏览器测试该功能，然后发布分支并创建 PR。

在本练习中，你将：

- 了解 Model Context Protocol (MCP) 是什么，以及 MCP 服务器如何使用新工具扩展 Copilot。
- 将 Playwright MCP 服务器添加到工作区。
- 让 Copilot 使用该服务器在浏览器中手动测试筛选功能。
- 发布分支并为筛选修改创建拉取请求。

## 什么是 Model Context Protocol (MCP)？

代理模式如果能使用编辑器以外的工具，功能就会更强大。Copilot 通过 Model Context Protocol (MCP) 实现这一点——这是代理与外部工具和服务通信的标准方式。

![显示代理模式如何与上下文、LLM 和工具交互的示意图，包括 MCP 服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) 为 AI 代理提供了与外部工具和服务通信的方式。借助 MCP，AI 代理可以实时与外部工具和服务通信，访问最新信息（使用资源）并代表你执行操作（使用工具）。

代理通过 MCP 服务器访问这些工具和资源。MCP 服务器充当 AI 代理与外部工具和服务之间的桥梁，并负责管理 AI 代理与外部工具（例如现有 API 或 NPM 包等本地工具）之间的通信。每个 MCP 服务器都代表一组 AI 代理可以使用的工具和资源。

一些常见的 MCP 服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供一组用于管理 GitHub 存储库的 API，让 AI 代理可以创建新存储库、更新现有存储库，以及管理问题和拉取请求。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化功能，让 AI 代理可以访问网页、填写表单和选择按钮。

还有许多其他 MCP 服务器，可提供不同的工具和资源。GitHub 提供了 [MCP 注册表](https://github.com/mcp)，便于发现资源并为生态系统做出贡献。

> [!CAUTION]
> 出于安全考虑，应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前请仔细检查源代码、验证发布者并考虑安全影响。只使用你信任的 MCP 服务器，并谨慎授予其访问敏感资源或执行敏感操作的权限。

## 检查 MCP 配置

`.vscode/mcp.json` 文件用于配置此 VS Code 工作区可用的 MCP 服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 你应该会看到已配置好的 `github` 服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

此 `github` 条目由项目模板提供，因此 Copilot 能够在上一练习中读取待办问题。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，无需在本地安装任何内容——VS Code 会通过 HTTP 连接到服务器，并在 Copilot 首次使用其工具时要求你使用 GitHub 身份验证。

## 添加 Playwright MCP 服务器

现在添加第二个服务器。[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可控的浏览器，正好能用来测试功能。

1. 在 `.vscode/mcp.json` 中添加 `playwright` 条目，与 `github` 条目并列，使文件如下所示：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github` 服务器不同，`playwright` 是**本地**服务器：VS Code 会在你的计算机上运行 `npx @playwright/mcp@latest` 来启动它。`--headless` 标记会让 Playwright 在没有可见窗口的情况下运行浏览器；在没有桌面可显示浏览器的 Codespace 环境中，这是必需的。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright 运行端到端测试，因此通常已经安装了 Playwright 浏览器。如果 Copilot 之后报告缺少浏览器，让它运行 `npx playwright install chromium` 并重试。

## 启动并信任服务器

VS Code 会按需启动 MCP 服务器——Copilot 首次需要某个服务器的工具时，VS Code 会启动服务器并要求你确认是否信任它。

1. 在 `.vscode/mcp.json` 中，`playwright` 条目上方会出现 **Start** 操作。选择它以立即启动服务器，并确认配置正确。
2. 如果 VS Code 询问是否信任服务器，请先检查配置，再选择信任并启动服务器。

手动启动服务器是可选步骤；如果跳过，VS Code 会在下一步 Copilot 首次需要其工具时启动服务器，并提示你确认是否信任它。

## 测试筛选功能

[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供真实浏览器。你无需亲自操作应用，代理就能打开页面、跳转、应用筛选并读取结果，然后向你总结观察到的内容。这是在不离开对话的情况下，快速确认功能是否符合预期的方式。

Playwright MCP 服务器在底层使用页面的[无障碍树][playwright-mcp-server]，而不是截图。这意味着代理会依据结构化且带标签的元素（按钮、链接、列表项）进行判断，方式与辅助技术类似。因此，快速功能检查也可以顺带验证一些基本的无障碍行为。

服务器已连接且应用正在运行后，发送以下提示，让 Copilot 试用刚刚实现的筛选功能：

```text
使用 Playwright MCP 服务器打开运行中的应用 http://localhost:4321，并验证新游戏筛选功能：

1. 前往游戏页面并记录列表中的游戏数量。
2. 应用类别筛选，确认列表仅显示该类别中的游戏。
3. 清除筛选，然后应用发行商筛选，确认列表仅显示该发行商的游戏。
4. 同时应用类别和发行商筛选，确认结果同时符合这两个条件。

报告每个步骤的观察结果，并指出任何不符合预期的行为。
```

Copilot 会通过 Playwright MCP 服务器启动浏览器、逐步完成各项操作并报告结果。根据问题中的验收标准检查其总结——如果发现问题，可以提出后续问题，或让它先修复代码再创建拉取请求。

> [!NOTE]
> 此测试需要应用运行在 `http://localhost:4321`。如果开发服务器已停止，请先重新启动再发送提示。Copilot 首次使用 Playwright MCP 服务器时可能需要下载浏览器；如果它报告缺少浏览器，让它运行 `npx playwright install chromium` 并重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，就可以创建拉取请求（PR）供团队审查。首先发布 `filtering-vscode` 分支。

1. 在 Codespace 中打开 **Source Control** 面板，并检查 Copilot 所做的修改。
2. 选择 **+** 图标暂存修改。
3. 使用 **Sparkle** 按钮生成提交消息。

   ![显示修改内容的 Source Control 面板截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**，将分支推送到存储库。

## 创建拉取请求

可以通过多种方式创建拉取请求，包括 github.com 和 GitHub 命令行界面（CLI）。既然已经在使用 GitHub Copilot，不妨让它帮你创建 PR！它可以找到相关问题并创建与该问题关联的 PR。

1. 打开 Copilot Chat 面板，选择 **New Chat** 开始新会话。
2. 在代理下拉列表中确认选中 **Agent**，以便 Copilot 使用 GitHub 工具。
3. 让 Copilot 创建 PR：

   ```plaintext
   在存储库中查找与按类别和发行商筛选相关的问题。为当前分支创建新的拉取请求，并将其关联到正确的问题。
   ```

4. 按提示选择 **Continue**，允许 Copilot 收集信息并执行操作。首次使用 GitHub 工具时，系统可能会提示你进行 GitHub 身份验证；按照提示授权即可。
5. 留意 Copilot 如何搜索问题、找到合适的问题并创建 PR。
6. 选择 Copilot 生成的链接，查看拉取请求，但**暂时不要合并**。

## 总结和后续步骤

恭喜！在本练习中，你：

- 了解了 Model Context Protocol (MCP) 是什么，以及 MCP 服务器如何使用新工具扩展 Copilot。
- 将 Playwright MCP 服务器添加到了工作区。
- 使用该服务器在浏览器中手动测试筛选功能，然后才将其交付。
- 发布了分支，并为筛选修改创建了拉取请求。

你使用 MCP 服务器测试了功能，但 MCP 只是扩展 Copilot 的一种方式。接下来，我们将[创建自定义代理][next-lesson]，简化无障碍审查等专注于特定领域的任务。

## 资源

- [什么是 MCP？为什么大家都在谈论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
