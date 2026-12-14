---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多学习资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在 Tailspin Toys 的连续工作流中使用了 GitHub Copilot CLI。你：

- 准备 Codespace、安装 Copilot CLI、探索项目，并找到预置的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中确定方案、在 Autopilot 模式中实现，并在 Interactive 模式中审查。
- 使用自定义指令引导智能体，定制现有 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并使用它在真实浏览器中探索筛选功能。
- 创建并选择质量保障 (QA) 自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选更改，并授权 Agent Merge 合并筛选 PR。
- 探索用于管理上下文、模型、共享和可选云委托的斜杠命令。

## 已交付的内容

本研讨会有两个 PR 阶段，每个阶段都基于更新后的 `main` 分支，并使用独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流**：实现筛选、更新指令并将其应用到功能，定制 `quality-checks` 报告，创建 QA 配置，并添加相关测试。

从规划筛选功能到创建 PR，你一直使用同一对话和分支。为简化本研讨会，这些工作合并为一个 PR。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及使用 MCP 让 Copilot 在浏览器中探索。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新的格式报告结果。QA 会将这些结果与需求和测试覆盖率审查结合起来，再交给 PR 审查。

新增测试应解决实际缺口；QA 运行无需添加测试也可能是正确的。授权合并前，请审查代码和证据；更改后应更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了指令、定制技能、创建 QA 配置并设置 MCP 服务器。可以在多个会话中复用这些自定义项，并根据团队需求调整。指令设定标准，技能描述可重复的任务，自定义智能体定义专用角色，MCP 服务器连接外部工具。要审查实际更改和工具结果，而不仅是智能体的摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前确定方案，使用 **Interactive** 对专注的小型更改保持控制，使用 **Autopilot** 处理范围明确的任务。常规编辑可选择较快的模型，复杂任务则选择能力更强的模型。

基础设施之外，上下文同样重要。清晰说明要构建**什么**、**为什么**以及**如何**构建，会显著影响输出。

## 继续探索

你已完成核心工作流。还可以了解一些 Copilot CLI 功能：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获取另一种观点。
- `/fleet`：并行协调相互独立的子任务。
- `/worktree`：隔离另一项任务。
- `/delegate`：将任务委托给 Copilot 云智能体。

## 后续步骤

提升工具使用能力的最佳方法就是继续使用它！可以用它处理生产代码、个人项目，或多年来一直想构建的小应用。与团队分享经验，也向团队学习，并随时探索文档。

如果想通过终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若想比较其他工作环境，可探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
