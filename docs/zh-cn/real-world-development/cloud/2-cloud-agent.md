---
title: "练习 2 - GitHub Copilot 云端代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而一直搁置的功能请求。GitHub Copilot 云端代理可以自主在后台执行更新代码、添加功能等任务。任务完成后，代理会创建草稿 PR，供开发者审查。这样既能将繁琐任务交给代理、加快开发流程，也能让开发者专注于更重要的工作。

通过 Copilot 云端代理，你将了解：

- 如何自定义代码生成环境。
- 如何确保安全地执行操作。
- 明确限定问题范围的重要性。
- 如何将问题分配给 Copilot。

## 场景

Tailspin Toys 有一些需要处理的技术债务。最初承包网站建设的团队没有妥善编写文档——实际上，项目完全缺少文档。首先，他们希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队已准备好改进游戏发现体验。他们希望在每款游戏的详情页显示同类别的其他游戏，方便用户继续浏览。他们暂时不需要完善的实现，只想要一个可用于用户体验验收测试的版本。目前这项工作会阻碍其他进展，但还有优先级更高的问题需要处理。

这些任务很容易被不断推迟，因此非常适合交给 Copilot 云端代理。云端代理可以异步处理任务，让开发者先专注于其他工作，稍后再回来审查 Copilot 的结果。

## 了解 GitHub Copilot 云端代理

[GitHub Copilot 云端代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发者一样在后台执行任务。与人类开发者协作类似，有多种方式可以启动任务，包括[将 GitHub 问题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求来跟踪进度，设置工作环境，并开始处理任务。你可以在 Copilot 会话运行期间或完成后查看详情。等到解决方案准备好供你审查时，它会在拉取请求中提及你！

## 明确限定任务范围的重要性

GitHub Copilot 并没有魔法；你不能因此跳过思考。即使看似简单的操作，深入分析后也可能很复杂，因此[要谨慎限定交给 Copilot 云端代理的任务范围][cloud-agent-best-practices]。把它当作 AI 结对程序员：分阶段开展工作，不断学习、尝试和调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义说明

前面的练习介绍了自定义说明及其如何引导 Copilot。如果已经完成自定义说明练习，你就见过 `.github/copilot-instructions.md` 的作用；如果还没有，现在可以快速查看。在将任务分配给 Copilot 云端代理之前，先只读浏览存储库中已有的说明文件，以便稍后观察它们产生的影响。

在存储库的 GitHub 网页界面中，或在已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md` - 查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释的要求。
- `.github/instructions/unit-tests.instructions.md` - 留意 `applyTo` frontmatter，它将说明限定为 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` 问题分配给云端代理时，留意生成的拉取请求中的 TSDoc 文档注释、TypeScript 约定和注释标题；这些要求来自上述说明文件。稍后的练习中，我们会再次检查 PR 并指出这些内容。

## 为 Copilot 云端代理设置开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，确保一切就绪。将任务分配给类似软件工程师（SWE）的 Copilot 时也是如此。

云端代理使用 [GitHub Actions][github-actions] 作为工作环境。你可以创建特殊的[设置工作流][setup-workflow]来自定义该环境，并将其配置在 `.github/workflows/copilot-setup-steps.yml` 中，让它在代理开始工作前运行。这使代理能够使用所需的开发工具和依赖项。本实验已预先配置此工作流，确保流程顺利并提供学习机会。它会为单个 Astro 应用准备 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及迁移并填充种子数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你在存储库的“Actions”选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 仅授予这些步骤所需的最低权限。Copilot 将获得用于自身操作的独立令牌。
    permissions:
      # 例如，如果设置步骤需要克隆存储库并安装依赖项，就需要 contents: read 权限。如果设置步骤不克隆存储库，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端 / 应用设置 - Node.js（整个应用现已采用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来和其他 GitHub 工作流文件一样，但有几个要点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 留意 `workflow_dispatch` 触发器，它允许你在存储库的 **Actions** 选项卡中手动运行工作流。这样可以先测试工作流是否成功运行，而不必等待 Copilot 启动它。

## 添加文档

大家都知道文档的重要性，但大多数项目的信息已经过时或完全缺失。这类技术债务常常得不到处理，降低工作效率，也增加维护代码库或帮助新团队成员入门的难度。Copilot 非常擅长创建文档，因此这正是适合分配给云端代理的问题。它会在后台生成所需文档。稍后的练习中，你将回来检查其结果。

1. 在新的浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 创建空白问题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    我们的组织要求在有助于说明行为时，为函数和方法添加 TSDoc 文档注释。遗憾的是，近期更新没有遵循此标准。请更新现有代码，在文档注释有助于理解的地方补充注释。
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配给问题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求（PR），标题类似于 `[WIP]: Code lacks documentation`。如果列表中没有出现新 PR，请等待一两分钟并刷新浏览器窗口。
12. 几分钟后，Copilot 应该会创建待办事项列表。

> [!NOTE]
> Copilot 创建的待办列表可能需要几分钟才会显示在 PR 中。Copilot 正在创建环境（运行前面提到的工作流）、分析项目并确定解决问题的最佳方式。

13. 查看它将要完成的任务列表。
14. 向下滚动拉取请求时间线，你会看到 Copilot 已开始处理该问题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到状态更新。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并确定合适的计划，以及创建代码。

这可能需要几分钟。Copilot 云端代理的主要目标之一是异步执行任务，让我们可以专注于其他工作。我们将利用这一点：先将另一个任务分配给 Copilot 云端代理，然后把注意力转向编写应用功能代码。

## 在游戏详情页添加相关游戏区域

如前所述，GitHub Copilot 云端代理的一大优势是能够拆分工作，让你专注于一组任务，而代理处理另一组。为设计团队添加相关游戏区域可能不会耗费很长时间，但也可以把这段时间用在其他任务上。现在将此任务分配给 Copilot 云端代理！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    我们希望在每款游戏的详情页显示相关游戏，帮助用户发现更多游戏。设计团队想要探索用户体验并进行验收测试。需求如下：

   - 在 `src/lib/` 中添加数据访问帮助函数，返回与指定游戏类别相同的其他游戏，但排除指定游戏本身
   - 在游戏详情页上使用该帮助函数显示“Related games”区域
   - 处理游戏没有相关游戏的情况
   - 为新帮助函数创建单元测试
   - 创建 PR 前，确保所有测试通过
   ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配给问题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，你会在问题的第一条评论中看到一组 👀，表示 Copilot 已经开始处理！

![Copilot 使用眼睛表情符号表示正在处理问题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二项请求！云端代理的工作方式类似软件工程师，因此你无需一直监视它，任务完成后再审查即可。现在可以继续了解如何创建和使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云端代理][copilot-agents]。使用云端代理可以将问题分配给 Copilot，让它异步处理技术债务、创建新功能，或帮助将代码从一个框架迁移到另一个框架。

你了解了以下内容：

- 如何自定义代码生成环境。
- 如何确保安全地执行操作。
- 明确限定问题范围的重要性。
- 如何将问题分配给 Copilot。

云端代理正在后台工作，接下来我们可以了解如何创建和使用自定义代理。[Copilot 云端代理还可以使用 MCP 服务器][cloud-agent-mcp]，也可以使用我们在前面模块中介绍过的自定义说明。

## 资源

- [关于 Copilot 云端代理][copilot-agents]
- [将 GitHub 问题分配给 Copilot][assign-issue]
- [Copilot 云端代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
