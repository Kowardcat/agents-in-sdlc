---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都面临技术债务，例如尚未解决的安全问题、需要更新的旧代码，或长期留在待办事项中的功能请求。GitHub Copilot 云智能体可以自主更新代码和添加功能。完成工作后，它会创建草稿 PR，供开发人员审查。这样可以将繁琐任务交给智能体处理，让开发人员专注于更重要的工作。

本课将使用 Copilot 云智能体探索以下内容：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初承包网站的团队没有留下足够的文档。首先，他们希望为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现功能。他们想在每个游戏详情页显示同一类别的其他游戏，让用户继续浏览。暂时不需要完善的实现，只需要可用于 UX 验收测试的版本。虽然目前这项工作受阻，但其他议题优先级更高。

这类任务很容易被推迟，因此适合分配给 Copilot 云智能体。它可以异步处理任务，开发人员则可以继续其他工作，之后再审查结果。

## 了解 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可在后台执行任务，方式类似人工开发人员。可以通过多种方式启动任务，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求以跟踪进度、设置工作环境并开始处理。任务执行期间或完成后都可以查看会话。准备好审查建议的解决方案时，Copilot 会在拉取请求中提及你。

## 明确界定指令范围的重要性

GitHub Copilot 并非魔法，使用它并不能省去思考。即使看似简单的操作，也可能包含复杂细节，因此要谨慎界定云智能体任务范围，并遵循[云智能体最佳实践][cloud-agent-best-practices]。将它视作 AI 结对程序员：分阶段工作、学习、实验并逐步调整。生成式 AI 不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令及其如何指导 Copilot。如果已完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的作用；否则，可以在分配任务前先只读查看本存储库的指令文件，以便之后观察其影响。

在 GitHub Web 界面中打开以下文件；如果已有 Codespace，也可以在那里打开：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将指令限定在 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` 议题分配给云智能体时，留意拉取请求中的 TSDoc 注释、TypeScript 约定和文件注释头，这些要求来自上述指令文件。后续练习审查 PR 时还会再次介绍。

## 为 Copilot 云智能体设置开发环境

无论由谁编写代码，通常都需要特定环境和初始化脚本。将任务分配给以类似软件工程师方式工作的 Copilot 时也是如此。

云智能体使用 [GitHub Actions][github-actions] 执行任务。可通过特殊的[设置工作流][setup-workflow]自定义环境，将其配置在 `.github/workflows/copilot-setup-steps.yml` 中，并在 Copilot 开始工作前运行，以便提供所需开发工具和依赖项。实验已预先配置此工作流，为学习流程提供便利。它会为单体 Astro 应用安装 Node.js、项目依赖项、端到端测试所需的浏览器，以及迁移和填充 SQLite 数据库所需的内容：

```yaml
name: "Copilot Setup Steps"

# 允许从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为*你的步骤*设置尽可能低的所需权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果希望在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果未在设置步骤中克隆，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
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

该文件与其他 GitHub 工作流相似，但有几个要点：

- 它包含名为 `copilot-setup-steps` 的单个作业。Copilot 开始处理 PR 前，GitHub Actions 会运行此作业。
- 留意 `workflow_dispatch` 触发器。它允许你从存储库的 **Actions** 选项卡手动运行工作流，以便测试，而无需等待 Copilot 启动。

## 添加文档

多数项目都存在信息过时或缺少文档的问题，这类技术债务会降低效率、增加维护难度，并使新开发人员更难加入项目。Copilot 擅长生成文档，因此适合将这类议题分配给云智能体。它会在后台生成文档，稍后可审查其结果。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue**。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的 PR。标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办任务列表。

> [!NOTE]
> Copilot 的待办列表可能需要几分钟才会显示在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看任务列表及 Copilot 将要完成的工作。
14. 向下滚动 PR 时间线，查看 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到更新后的状态。

16. 查看实时会话，了解 Copilot 如何探索代码、理解当前状态、暂停思考并确定计划，以及创建代码。

此过程可能需要几分钟。云智能体的主要目标之一是异步执行任务，让你能专注于其他工作。接下来利用这一点：再分配一个任务给云智能体，同时编写应用的新功能。

## 在游戏详情页添加相关游戏

云智能体的优势之一是可以分工：你处理一组任务，智能体同时处理另一组。即使为设计团队添加相关游戏并不需要太多时间，也可以将时间用于其他事务。现在将任务分配给云智能体。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡，再选择 **New issue**。
3. 选择 **Blank issue**。
4. 将 **Title** 设置为 `Show related games on the game details page`。
5. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

6. 选择 **Create** 创建议题。
7. 在右侧选择 **Assign to Copilot**，然后选择 **Assign**。

不久后，议题的第一条评论中会出现 👀，表示 Copilot 已开始处理。

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求。它的工作方式类似软件工程师，因此无需一直监控，完成后再审查即可。接下来学习创建和使用自定义智能体。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。可以将议题分配给 Copilot，让它异步处理技术债务、创建新功能，或协助将代码迁移到其他框架。

本课探索了以下内容：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

云智能体在后台工作时，现在可以继续[创建并使用自定义智能体][next-lesson]。云智能体也可以使用 [MCP 服务器][cloud-agent-mcp]，并可使用前面模块介绍的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
