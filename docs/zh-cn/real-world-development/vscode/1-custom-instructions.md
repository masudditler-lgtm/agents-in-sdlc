---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：准备工作][previous-lesson] · [下一课：代理模式 →][next-lesson]

上下文是使用生成式 AI 的关键。如果任务需要以特定方式完成，或者 Copilot 需要了解某些背景信息，你就要确保它能够获取这些内容。可以通过多种方式向 Copilot 提供特定上下文，其中重要的一种就是[说明文件][instruction-files]，它们可为代码生成提供指南。

在本练习中，你将：

- 了解如何通过存储库自定义说明和路径范围说明文件，将项目上下文、编码指南和文档标准传递给 Copilot。
- 使用当前说明为筛选功能生成第一个数据切片（发行商帮助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同提示，观察生成的代码如何采用新标准。
- 将说明更新和筛选功能切片提交到 `main`，以便 Copilot 在下一课中使用更新后的指南。

> [!CAUTION]
> 生成的代码可能不完全符合某些标准。Copilot 的行为具有概率性。本练习的重点是观察更新说明后行为的总体变化，而不是让输出与某个固定版本完全一致。

## 说明文件

### 场景

Tailspin Toys 像其他优秀的软件团队一样，有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式，并具有现代感。
- 应使用 TSDoc 文档注释记录代码。
- 每个文件开头都应添加一段注释，说明文件用途。

通过说明文件可以确保 Copilot 获得适当信息，按照上述实践完成任务。

### 自定义说明

自定义说明为 Copilot 提供上下文和偏好设置，帮助它更好地理解你的编码风格和要求。你可以通过这些功能引导 Copilot 提供更符合需求的建议和代码片段，例如指定编码约定、库，以及希望添加哪类注释。你可以为整个存储库创建说明，也可以针对特定文件类型创建说明。

说明文件有两种：

- `.github/copilot-instructions.md` 是一个说明文件，会应用于 Copilot 对该存储库的**每个**请求。文件应包含与大多数请求相关的项目级信息，例如所用技术栈、项目概述、最佳实践和全局指南。
- `.github/instructions/*.instructions.md` 文件可以针对特定任务或文件类型创建，用于说明特定语言（如 TypeScript 或 Astro）的约定，或创建 UI 组件、新单元测试等任务的指南。

> [!NOTE]
> 在 IDE 中工作时，说明文件只用于 Copilot Chat 生成代码，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云端代理在生成代码时都会使用存储库级说明文件和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot [还支持其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

全面讨论如何创建说明文件超出了本工作坊的范围。不过，示例项目展示了一种常见做法。概括来说：

- 将 `copilot-instructions.md` 中的说明限定为项目级指南，例如项目描述、结构和全局编码标准。
- 使用 `*.instructions.md` 文件针对文件类型（单元测试、Astro 组件、数据层）或特定任务提供说明。
- 使用自然语言。说明应清晰明了，并提供代码应如何编写或避免如何编写的示例。

说明文件没有唯一的编写方式，正如 AI 也没有唯一的使用方式。通过尝试，你会逐渐找到最适合自己项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护完善的说明文件集合。浏览本项目的说明时，你可能会发现许多不同任务都有对应文件，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。不同界面的操作方式不同（例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`）；本课程会在相关位置介绍当前界面的操作方法。
>
> 想寻找模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中包含大量说明文件、自定义代理和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义说明文件

花些时间阅读此存储库自带的说明文件：一个核心 `copilot-instructions.md` 文件，以及一组针对不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 下，还要留意嵌套的 **GitHub Actions Workflows** 指南。这些内容适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览，其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它会设置一个相对于存储库根目录的 glob 模式，以确定说明适用于哪些文件。此处，任何 TypeScript 测试文件（例如匹配 `**/*.test.ts` 的文件）都符合条件。
5. 留意该文件中有关为项目创建单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。留意指向其他说明文件（如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将大型说明集拆分成较小的可复用文件，并提供示例供 Copilot 参考。（这些路径相对于说明文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求在代码中添加文档。接下来，你将添加 TSDoc 文档注释和文件注释标题的规则。

## 为修改创建分支

遵循最佳实践，为本次修改创建分支。

1. 返回上一练习中使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明之前，先在 Copilot Chat 中操作

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始一个全新对话。模式和模型因练习而异；每个步骤会在适用时注明。

要观察自定义说明的影响，先在当前说明文件生效时发送提示。稍后更新说明后，再次发送相同提示并比较结果。

1. 关闭之前练习中仍打开的编辑器标签页，让 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道帮助函数应放在哪里。
3. 在 Chat 视图的代理下拉列表中选择 **Agent**，以便 Copilot 应用文件修改。

   ![显示 Chat 视图代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   创建或更新 src/lib/publishers.ts，添加数据访问帮助函数，返回所有发行商的名称和 ID。应用文件修改。
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改帮助函数文件和相应测试。
6. 留意生成的帮助函数是一个有类型的函数，以 `db` 客户端作为第一个参数，并返回有类型的发行商数组——这是 `.github/instructions/drizzle.instructions.md` 中数据层约定的要求（该文件适用于 `src/lib/*.ts`）。
7. 留意生成的代码**缺少** TSDoc 文档注释和文件级注释标题。

> [!CAUTION]
> Copilot 的行为具有概率性，因此它也可能在没有明确要求的情况下添加文档注释。如果发生这种情况也没关系；重点仍然是观察更新说明后输出的一致性变化。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在将编码标准记录到该文件中，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，大约在第 27 行。留意其中记录的项目编码标准——目前还没有代码文档规则，这就是生成的帮助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，可以在存储库级别的 `.github/copilot-instructions.md` 中创建全局说明，也可以使用 `*.instructions.md` 文件针对特定语言、文件类型或任务提供说明。存储库级文件适合放置项目级标准，例如刚刚添加的文档注释规则。

## 再次运行提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat** 清空上下文。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦于正确文件。
3. 发送和之前**相同的提示**：

   ```plaintext
   创建或更新 src/lib/publishers.ts，添加数据访问帮助函数，返回所有发行商的名称和 ID。应用文件修改。
   ```

4. 留意现在生成的文件开头会出现类似以下的注释：

   ```typescript
   /**
    * Tailspin Toys 众筹平台的发行商数据访问帮助函数。
    * 提供从数据库中检索发行商信息的函数。
    */
   ```

5. 留意生成的函数现在会包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * 返回所有发行商的 ID 和名称列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 解析为发行商对象数组的 Promise。
    */
   ```

你已经引导 Copilot 遵循新的项目标准，并将其应用于实际代码。下一课会在此基础上继续构建。

## 提交说明并推送分支

说明文件和存储库中的其他内容一样，应该使用相同的源代码管理流程管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认说明更新和帮助函数修改均已包含：

   ```bash
   git status
   ```

3. 在终端中暂存并提交说明更新以及 Copilot 为帮助函数基础所修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示有其他辅助修改（例如测试），也请暂存这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 在终端中将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送完成后，创建拉取请求并关联待办列表中用于更新说明文件的问题。你可以手动完成，也可以让 Copilot 使用已连接到项目的 GitHub 工具代劳。我们将让 Copilot 查找问题、创建并关闭该问题的 PR，然后合并 PR。

> [!NOTE]
> 这是本工作坊中第一次让 Copilot 代表你操作 GitHub。项目模板已经为工作区配置了 GitHub 工具，因此无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub；按照提示授权即可。后续练习会介绍此连接如何通过 Model Context Protocol 工作。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确保在代理选择器中选中 **Agent**。
3. 让 Copilot 查找与更新说明文件相关的问题，并根据当前分支创建 PR，在说明中同时提及说明更新和新建的发行商帮助函数：

   ```
   查找与更新说明文件相关的问题。从当前分支创建新的 PR，说明该 PR 会关闭这个问题，并注明我们还为接下来的筛选工作添加了发行商帮助函数基础。
   ```

4. Copilot 将开始查找问题并创建 PR。
5. 系统提示 **Allow** Copilot 代表你执行 GitHub 操作时，先检查命令，再酌情选择 **Allow**。
6. 创建 PR 后，使用以下提示让 Copilot 合并 PR 并将本地分支切回 main：

   ```
   将 PR 合并到 main。然后在本地切回 main，并拉取最新代码，确保代码已更新。
   ```

7. 系统提示 **Allow** Copilot 代表你执行 GitHub 操作和运行 shell 命令时，先检查命令，再酌情选择 **Allow**。

现在你已经借助 GitHub Copilot 创建并合并了拉取请求！

## 总结和后续步骤

你了解了 Copilot 如何获取此项目中的说明文件上下文，并使用 VS Code 中的 Copilot Chat：

- 发送代码生成提示，并观察 Copilot 在**现有**说明下生成什么内容。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同提示，观察生成的代码如何采用新标准。
- 将说明更新和帮助函数基础提交到 `main`，以便下一课继续使用。

接下来，你将使用[代理模式][next-lesson]让 Copilot 在整个代码库中添加新功能。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义说明][personal-instructions]
- [Awesome Copilot — 说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
