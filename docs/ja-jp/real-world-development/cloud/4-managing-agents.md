---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、ユーザー エクスペリエンスの改善と機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの進行状況を監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。たとえば、GitHub.com の [agents ページ][agents-page]を使うと、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに指示を出して作業の方向を調整したりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加の機能を依頼します。

## シナリオ

ハイコントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加するよい機会だと気付きました。サイトのスタイルと切り替え機能を更新する作業がすでに進んでいるため、ライト モードも含めるのが自然です。エージェントの作業に指示を加え、ハイコントラストだけでなくライト モードも実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインの両方に表示されるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイコントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。リポジトリのコードをチェックアウトする、Copilot 用の環境を作成する、MCP server をセットアップする、割り当てられたタスクを完了するための各種手順を実行する、といった内容が含まれます。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に PR ペインも表示されます。ここから PR と変更されたファイルを確認し、進行状況をさらに監視できます。

## cloud agent に追加の指示を出す

実行中のタスクを確認したので、ハイコントラスト モードの作業中にライト モードも追加するよう Copilot に依頼します。

1. ハイコントラスト モードの追加に関するセッションを選択します。Copilot が付けた名前や作業状況によって、タイトルは異なります。

   ![mission control に表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが終わり、作業が始まるまで数分間セッションを確認します。下に示すようなメッセージが表示されたら、作業が始まったことが分かります。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents ページで、作業中の cloud agent に追加指示を出すダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業計画に追加したことを確認します。

## Copilot に作業を任せる

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を完了した後、新しい依頼をワークフローに反映します。

前と同様、この処理には数分かかります。ここで少し休憩して、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページを使って、GitHub Copilot cloud agent のタスクを監視し、指示する方法を学びました。この mission control では、実行中と完了済みのすべてのタスクを追跡し、作業内容を確認し、進行中のタスクの範囲を調整したり追加の指示を出したりできます。

この演習では、次のことを行いました。

- mission control と agents ページを使って cloud agent のタスクを監視しました。
- 実行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を完成させる間に、次は Copilot が作成したプルリクエストを[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
