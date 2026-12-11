---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

使用 GitHub Copilot 智能体模式时，它会自主探索代码库、提出更改、编辑文件并运行命令。由于 Copilot Chat 在 VS Code 中实时执行这些工作，因此会持续显示每次工具调用和文件编辑。你可以内联审查差异、接受或拒绝单项更改，并通过后续提示引导对话、完善或扩展工作，全程无需离开编辑器。

本练习将完成以下任务：

- 实时监控无障碍访问智能体的工作。
- 审查并接受建议的文件编辑。
- 在会话进行时引导智能体，添加浅色模式切换开关。

## 场景

[练习 4][previous-lesson]中的无障碍访问自定义智能体正在实现高对比度模式。工作进行期间，设计团队又提出了一项需求：还希望为觉得默认主题太暗的用户添加浅色模式切换开关。无需从头开始新对话，可以引导现有会话扩展工作。

## 监控 Copilot 进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会以内联差异的形式显示，并提供 **保留** 和 **撤销** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天内容，查看每次工具调用。你会看到文件读取、文件编辑，以及它请求运行的终端命令。
3. 智能体提出文件编辑时，差异会以内联方式显示：
   - 选择 **保留** 接受更改。
   - 选择 **撤销** 回退更改，让智能体重新尝试。
4. 也可以打开聊天顶部的 **已更改的文件** 指示器，查看智能体在此会话中修改的完整工作集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **允许** 提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式。完成后应会显示更改摘要。

## 引导智能体添加浅色模式

高对比度模式完成后，可以在同一对话中继续添加浅色模式切换开关。由于仍在同一个聊天会话中，智能体会保留之前工作的上下文，包括修改的组件、样式方案和本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会继续工作，探索已作出的更改，并提出浅色模式相关修改。
3. 按照高对比度模式的审查方式检查每项新编辑，并使用 **保留** 或 **撤销**。
4. 如果智能体的实现方向不符合预期，例如想以不喜欢的方式重构开关 UI，可以选择聊天输入框旁的 **停止** 按钮，然后发送澄清提示。

> [!TIP]
> 在进行中的会话中引导智能体，比重新开始更快。可以使用后续提示要求调整（“简化 CSS，改用 CSS 变量，避免重复选择器”）、纠正方向（“不要添加第三个开关，将浅色模式整合到现有设置面板”）或扩展范围（“为两个开关添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查智能体修改的所有内容。

1. 在 VS Code 中打开 **源代码管理** 视图。
2. 检查更改文件列表。应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开部分已更改文件并查看差异。确认自定义智能体要求的无障碍实践已落实，包括 ARIA 属性、键盘导航、语义化 HTML 和本地存储持久化。
4. 确认满意后，在源代码管理面板中暂存并提交更改。下一课会发布这些更改。

## 总结和后续步骤

你使用 Copilot Chat 智能体模式监控并引导了进行中的会话，审查每项文件编辑、接受或拒绝更改，并使用后续提示扩展工作，同时保留现有上下文。

本练习中，你了解了：

- 如何实时监控智能体工作。
- 如何接受或拒绝单项文件编辑。
- 如何使用后续提示引导进行中的会话。

下一课将把无障碍改进发布为拉取请求，并审查本实验中本地自定义智能体所做的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代完善 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
