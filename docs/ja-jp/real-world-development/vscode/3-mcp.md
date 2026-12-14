---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

agent mode を使ってフィルタリング機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動作することを確認しましょう。自分でアプリを操作する代わりに、**Playwright MCP server** を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP server が新しいツールで Copilot を拡張する方法を学びます。
- Playwright MCP server をワークスペースに追加します。
- Copilot にブラウザーでフィルタリング機能を手動テストするよう依頼します。
- ブランチを公開し、フィルタリングのプルリクエストを作成します。

## Model Context Protocol (MCP) とは

agent mode はエディターの外部にアクセスできると、さらに強力になります。Copilot は Model Context Protocol (MCP) を使って外部ツールにアクセスします。MCP は、エージェントが外部のツールやサービスと通信するための標準的な方法です。

![agent mode の仕組みと、コンテキスト、LLM、MCP server や VS Code 拡張機能が提供する tool との連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信するための仕組みです。MCP を使うと、AI エージェントはリソースを使って最新情報にアクセスしたり、tool を使ってユーザーに代わって操作したりできます。

これらのツールやリソースには、AI エージェントと外部サービスの橋渡しをする MCP server を介してアクセスします。MCP server は、既存の API や NPM package などのローカル ツールと、AI エージェントとの通信を管理します。各 MCP server は、エージェントが利用できるツールとリソースのセットを提供します。

よく使われる MCP server の例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。AI エージェントはリポジトリの作成や更新、issue やプルリクエストの管理などを実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザーの自動操作ができます。Web ページへの移動、フォームへの入力、ボタンの選択などを実行できます。

ほかにも多くの MCP server があり、さまざまなツールやリソースを利用できます。GitHub は、エコシステムの発見や貢献を促進する [MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP server もプロジェクト内のほかの依存関係と同様に扱ってください。使用する前にソースコードをよく確認し、公開元を検証し、セキュリティへの影響を検討してください。信頼できる MCP server のみを使い、機密リソースや操作へのアクセスを許可する際は注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースで使用できる MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` server がすでに設定されています。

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

`github` の設定はプロジェクト テンプレートに含まれているため、前の演習で Copilot がバックログの issue を読み取れました。[リモート GitHub MCP server][remote-github-mcp-server]を使用するため、ローカルへのインストールは不要です。VS Code は HTTP 経由で接続し、Copilot が初めて tool を使うときに GitHub で認証します。

## Playwright MCP server を追加する

次に 2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できるブラウザーを提供します。今回の機能をテストするのに役立ちます。

1. `.vscode/mcp.json` の `github` と同じ階層に `playwright` エントリを追加し、ファイルを次のようにします。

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

2. ファイルを保存します。

リモートの `github` server とは異なり、`playwright` は**ローカル** server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag は Playwright を画面のないブラウザーで実行します。デスクトップ画面がない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトではエンドツーエンド テストに Playwright を使うため、必要なブラウザーはすでにインストールされていることがほとんどです。Copilot がブラウザーの不足を報告した場合は、`npx playwright install chromium` を実行してから再試行してください。

## server を起動して信頼する

VS Code は MCP server を**必要に応じて**起動します。Copilot が server の tool を初めて使うときに server を起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に **Start** 操作が表示されます。選択して server を起動し、設定が正しいことを確認します。
2. VS Code で server を信頼するか確認されたら、設定を確認し、server を起動できるよう信頼する選択肢を選びます。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot が初めて tool を使うときに VS Code が server を起動し、信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できる実際のブラウザーを提供します。自分でアプリを操作する代わりに、エージェントにページを開かせ、移動し、フィルターを適用し、結果を確認してもらえます。その後、観察した結果を要約します。会話を離れずに機能を確認する手軽な方法です。

Playwright MCP server は、スクリーンショットではなくページの[アクセシビリティ ツリー][playwright-mcp-server]を使います。エージェントはボタン、リンク、リスト項目など、ラベル付きの構造化要素を読み取ります。これは支援技術と同じように動作するため、簡単な機能確認がアクセシビリティの簡易チェックにもなります。

server が接続され、アプリが実行中であることを確認したら、次のプロンプトを Copilot に送り、フィルタリング機能を試してもらいます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server を使ってブラウザーを起動し、各手順を実行して結果を報告します。報告内容を issue の受け入れ条件と照らし合わせます。問題があれば、プルリクエストを作成する前に追加の質問をするか、コードを修正するよう依頼してください。

> [!NOTE]
> テストするには、アプリが `http://localhost:4321` で実行中である必要があります。開発サーバーを停止した場合は、プロンプトを送る前にもう一度起動してください。Copilot が初めて Playwright MCP server を使うときに、ブラウザーをダウンロードする場合があります。ブラウザーがないと報告されたら、`npx playwright install chromium` を実行して再試行してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したら、チームでレビューするためにプルリクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace で **Source Control** パネルを開き、Copilot が行った変更をレビューします。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使ってコミット メッセージを生成します。

   ![変更内容が表示された Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub コマンド ライン インターフェイス (CLI) など、PR を作成する方法はいくつかあります。GitHub Copilot を使っているので、PR の作成も依頼しましょう。Copilot は関連 issue を見つけ、issue に関連付けた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. GitHub tool を使えるよう、agent ドロップダウンで **Agent** が選択されていることを確認します。
3. 次のように Copilot に PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を集めたり操作したりするため、必要に応じて **Continue** を選択します。GitHub tool を初めて使うときは、GitHub で認証するよう求められることがあります。プロンプトに従って許可してください。
5. Copilot が issue を検索し、該当するものを見つけて PR を作成します。
6. Copilot が作成したリンクを選択して PR をレビューします。ただし、**まだマージしないでください**。

## まとめと次のステップ

おめでとうございます。この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP server が新しいツールで Copilot を拡張する方法を学びました。
- Playwright MCP server をワークスペースに追加しました。
- ブラウザーでフィルタリング機能を手動テストしました。
- ブランチを公開し、フィルタリングの PR を作成しました。

機能を**テスト**するために MCP server を使いましたが、MCP は Copilot を拡張する方法の 1 つにすぎません。次は、アクセシビリティ レビューなどの目的を絞ったタスクを効率化する[カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
