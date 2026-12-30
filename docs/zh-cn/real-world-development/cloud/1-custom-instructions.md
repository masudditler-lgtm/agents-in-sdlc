---
title: "练习 1 - 自定义说明（云端代理）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：准备工作][previous-lesson] · [下一课：Copilot 云端代理 →][next-lesson]

上下文是使用生成式 AI 的关键。如果任务需要以特定方式完成，或者 Copilot 需要了解某些背景信息，你就要确保它能够获取这些内容。[说明文件][instruction-files]可以提供相关指导，帮助 Copilot 理解你不仅希望它完成什么，也希望它如何完成。

在本练习中，你将：

- 了解如何通过存储库自定义说明和路径范围说明文件，将项目上下文、编码指南和文档标准传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作流不同，本练习不会运行修改说明前后的提示进行对比。Copilot 云端代理会在 GitHub 问题上异步工作，因此很难实时并排展示效果。稍后审查云端代理生成的拉取请求时，你会看到说明文件的影响。

## 说明文件

### 场景

Tailspin Toys 像其他优秀的软件团队一样，有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式，并具有现代感。
- 应使用 TSDoc 文档注释记录代码。
- 每个文件开头都应添加一段注释，说明文件用途。

通过说明文件，可以确保 Copilot 获得适当信息，按照上述实践完成任务。

### 自定义说明

自定义说明为 Copilot 提供上下文和偏好设置，帮助它更好地理解你的编码风格和要求。你可以通过这些功能引导 Copilot 提供更符合需求的建议和代码片段，例如指定编码约定、库，以及希望添加哪类注释。你可以为整个存储库创建说明，也可以针对特定文件类型创建说明。

说明文件有两种：

- `.github/copilot-instructions.md` 是一个说明文件，会应用于 Copilot 对该存储库的**每个**请求。文件应包含与大多数聊天或 CLI 请求相关的项目级信息，例如所用技术栈、项目概述、最佳实践和全局指南。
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
> Copilot 也可以帮助生成说明文件。不同界面的操作方式不同（例如 VS Code 中的 **配置 Chat → 生成代理说明**，或 Copilot CLI 中的 `/init`）；本课程会在相关位置介绍对应界面的操作方法。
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
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求代码中添加文档。接下来，你将添加 TSDoc 文档注释和文件注释标题的规则。

## 添加新的存储库标准

接下来需要进行本练习中唯一的编辑：添加一条项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释标题。之后，云端代理处理本工作坊中分配的问题时会采用这项规则。

编辑前先创建分支（云端代理会读取问题目标分支中的说明，但仍应单独提交你的修改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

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

## 提交、推送并合并说明更新

云端代理会读取问题目标分支中的说明。下一课将问题分配给 Copilot 时，它会从 `main` 创建分支，因此必须先将说明修改合并到 `main`，云端代理才能使用这些规则。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。这样，云端代理在下一课处理问题时就会读取这些说明。

> [!TIP]
> 如果本工作坊中想直接在 `main` 上操作，可以跳过分支步骤并直接提交到 `main`。创建分支是为了让工作坊流程更接近真实项目中的做法。

## 总结和后续步骤

你了解了 Copilot 如何获取此项目中的说明文件上下文，并在 `.github/copilot-instructions.md` 中添加了新的存储库级标准。接下来整个工作坊中，云端代理创建的拉取请求都将体现这项标准。

下一步，[将你的第一个问题分配给 Copilot 云端代理][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
