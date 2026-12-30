---
title: "课程 4 - 使用自定义说明引导 Copilot"
description: "了解存储库说明，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

上下文对于生成式 AI 至关重要。如果任务有特定做法，你需要让 Copilot 能够获取相应指导。[说明文件][instruction-files]不仅描述你希望编写什么代码，还会说明代码应如何组织。现在筛选功能已实现，你将了解 Copilot 使用的说明、添加文档标准，并将其应用于代码。

在本课中，你将：

- 了解存储库说明和路径范围说明文件如何传递给代理。
- 更新说明文件，确保遵循编码标准。
- 了解说明文件对代码的影响。

## 场景

Tailspin Toys 像其他优秀的软件团队一样，有一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；如果存在可注入的 `db` 参数，也要记录。
- 可复用的 Astro 组件应说明其 `Props` 约定；相关代码更改时，注释也应保持最新。
- 应保留现有格式和 lint 指南。

使用说明文件可以确保 Copilot 获得适当信息，按照上述实践完成任务。

## 说明文件

自定义说明为 Copilot 提供上下文和偏好设置，帮助它更好地理解你的编码风格和要求。你可以通过这些功能引导 Copilot 提供更符合需求的建议和代码片段，例如指定编码约定、库，以及希望添加哪类注释。你可以为整个存储库创建说明，也可以针对特定文件类型创建说明。

说明文件有两种：

- `.github/copilot-instructions.md` 是一个说明文件，会应用于 Copilot 对该存储库的**每个**请求。文件应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md` 文件会为特定语言、文件类型或任务提供指南。

> [!NOTE]
> 其他说明格式及其支持情况因环境而异。依赖特定格式前，请查阅[自定义说明支持参考][custom-instructions-support]。

## 查看项目中的自定义说明文件

入门项目中已包含一组说明文件。先查看现有文件，再进行修改，以便观察效果。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，留意项目简介和编码指南。这些说明适用于 Copilot 在此存储库中的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览文件，其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它会设置一个 glob 模式，以决定说明适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，留意它指向其他说明文件和现有项目文件的链接。这样可以将较大的说明集拆分成较小的可复用文件，并提供示例供 Copilot 参考。

## 更新说明文件以匹配团队指南

现有文件是不错的起点，但仍有遗漏。修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含文档注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，大约在第 35 行。
2. 在该部分的最后添加以下条目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指南

Copilot CLI 会在对话开始时加载存储库说明。保存说明后，退出并恢复筛选对话，以便 Copilot 在不丢失功能上下文的情况下使用新指南。

1. 如果筛选对话仍在运行，请输入 `/exit` 关闭对话。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 让 Copilot 应用更新后的指南：

   ```plaintext
   我们刚刚更新了说明和代码指南。请更新你生成的代码，使其符合这些指南。
   ```

4. 输入 `/diff` 并检查已更改的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认它们准确说明了代码。

## 总结和后续步骤

你了解了 Copilot CLI 如何获取说明文件上下文，并将新标准应用到功能中。具体来说，你：

- 了解了存储库说明和路径范围说明文件如何传递给代理。
- 更新了说明文件，确保遵循编码标准。
- 观察了说明文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保 lint 和测试始终得到运行。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建有效自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot — 说明文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
