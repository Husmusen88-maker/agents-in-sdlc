---
title: "练习 3 - 智能体模式：计划与自动驾驶"
description: "使用计划模式商定方案，使用自动驾驶模式根据议题构建筛选功能，再通过交互模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们刚刚为项目添加了一项小功能。较大的更改则需要更稳健的流程。GitHub Copilot CLI 可以配合组织现有的工作流，帮助团队以合适的方式构建正确的功能。本练习将开启一系列智能体驱动开发流程：从议题出发生成新功能，确认代码有效、行为符合预期，最终成功合并到项目中。

> [!NOTE]
> 后续功能工作将沿用同一对话和分支。实际工作中，不同文件类型的更改通常会使用不同分支或 PR；本研讨会为了聚焦核心概念会简化流程。

本练习将完成以下任务：

- 从 GitHub 议题启动新的 Copilot 对话。
- 在计划模式中确定需求。
- 使用自动驾驶模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续实现此功能时，还会更新存储库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并创建功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，访客需要按类别和发行商筛选游戏。待办事项中的议题描述了该功能，但组合类别等细节需要在编码前确定。使用计划模式敲定这些决定，然后授权自动驾驶模式在明确的范围内实现功能。

## 背景

将 AI 编码智能体引入开发流程，并不会改变基本原则。事实上，这些原则变得更加重要！大多数开发者的流程大致如下：

1. 从描述待办事项的已创建议题开始。
2. 制定要构建内容的计划。
3. 编写并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码通过审查且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体流程因团队和组织而异，但大多数流程都与上述步骤类似。

遵循这一标准流程，可以确保 AI 生成的代码符合需求，并经过与手动编写的代码相同的审核流程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式间切换：

- **交互模式**：你与智能体协作。智能体提出更改建议，并等待你的输入后再继续。
- **计划模式**：智能体先制定计划，但不能编辑项目文件。
- **自动驾驶模式**：智能体自主工作，编写代码、运行测试并不断迭代，直至任务完成。

先在计划模式中审查计划，再使用自动驾驶模式实现。

## 从议题开始

开始筛选功能工作前，返回 Codespace，确认存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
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

6. 按两次 <kbd>Tab</kbd> 打开 **议题** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将议题添加到提示中，并返回 **会话** 选项卡。

请注意，提示现在以 `#7`（或类似编号）开头。`#` 可将 GitHub 议题或拉取请求（PR）加入上下文。

## 规划筛选功能

规划可以先确定功能实现或任务执行方案，再交给 Copilot。对于复杂任务，花些时间规划通常很有帮助。切换到计划模式，让 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到计划模式。确认提示下方的模式指示器显示 **计划**。
2. 在上一步添加的议题引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 将开始探索项目并确定合适的实现方案。

3. 过程中 Copilot 可能会询问筛选功能的具体行为。根据自己的偏好回答，没有唯一正确答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动检查计划。
6. 如果计划中的任何内容与你的决定不符，请要求 Copilot 修改。

## 批准自动驾驶模式

计划编写并审查完毕后，就可以开始实现了。使用自动驾驶模式让 Copilot 执行计划。

自动驾驶模式会让 Copilot 迭代处理问题，直至它认为任务已经完成。

1. 选择 **接受计划并使用自动驾驶模式构建（推荐）**，或当前版本中含义相同的选项。
2. 确认提示下方的模式指示器显示 **自动驾驶**。
3. 观察 Copilot 如何根据计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能会立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将验证视为完成。

## 审查并验证实现

与其他代码一样，生成的代码在合并前需要审查。检查代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入交互模式。确认模式指示器不再显示 **计划** 或 **自动驾驶**。
2. 输入 `/diff`，检查筛选功能实现和测试。
3. 将结果与议题及规划时作出的决定进行比较。
4. 审查完代码后，按 <kbd>Esc</kbd> 退出差异视图。
5. 检查项目验证结果，并要求 Copilot 修复任何失败项。

## 试用新功能

代码看起来没问题，但运行是否正常？像之前一样启动应用，通过 Codespaces 转发端口打开网站。

1. 请求 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **在浏览器中打开**。
3. 尝试按类别筛选、按发行商筛选，以及计划中确定的组合方式。
4. 确认重置和无结果时的行为符合议题及你的决定。
5. 返回 Codespace，要求 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你已使用不同的对话模式构建并审查功能。本练习中，你：

- 从 GitHub 议题启动了新的 Copilot 对话。
- 在计划模式中明确了需求。
- 使用自动驾驶模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，[使用自定义说明][next-lesson]深入了解代码生成，确保代码遵循已记录的实践。

## 资源

- [GitHub Copilot CLI 中的自动驾驶模式][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
