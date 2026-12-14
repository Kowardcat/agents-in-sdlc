---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、関連リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連の開発ワークフローに取り組みました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、用意されていたフィルタリング issue を見つけました。
- 星評価を追加してポート転送されたブラウザーで確認し、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリング issue を起点に、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム instructions でエージェントを導き、既存の `quality-checks` skill をカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) server を追加して、実際のブラウザーでフィルタリング機能を確認しました。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、カバレッジ、skill の結果、ブラウザーでの根拠を評価しました。
- フィルタリングの変更全体をレビューし、Agent Merge に PR の処理を許可しました。
- コンテキスト、モデル、共有、任意のクラウドへの委任に使うスラッシュ コマンドを確認しました。

## リリースした機能

このワークショップでは、更新済みの `main` からそれぞれ作成したブランチで、2 つの PR を行いました。

1. **星評価**: 既存の `starRating` と未評価状態をゲーム カードに表示しました。
2. **フィルタリングと品質ワークフロー**: フィルタリングを実装し、instructions を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成して関連テストを追加しました。

フィルタリングを計画してから PR を作成するまで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を介した Copilot のブラウザー操作という、複数の方法でコードを確認しました。`quality-checks` skill はユニット テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA はこれらの結果に要件とテスト カバレッジのレビューを加えて、PR の確認を支援しました。

追加するテストは、実際に不足しているカバレッジを補うものである必要があります。QA の実行で新しいテストが不要と判断されることもあります。マージを許可する前に、コードと検証の根拠を確認し、変更後は影響を受ける根拠を再確認してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業結果を左右します。このワークショップでは、instructions を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP server を設定しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。instructions は規約を定め、skills は繰り返し実行するタスクを説明し、カスタム エージェントは専門的な役割を定義し、MCP server は外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。実装前に方針を検討するときは **Plan**、範囲を絞った変更に参加しながら進めるときは **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

開発環境と同様に、コンテキストも重要です。何を作りたいのか、なぜ必要なのか、どう進めたいのかを明確に伝えることで、出力は大きく変わります。

## さらに試す

基本的なワークフローは完了しました。Copilot CLI には、ほかにも試す価値のある機能があります。

- `/review` で code review agent に変更を分析してもらいます。
- `/rubber-duck` で問題を整理し、別の視点から検討します。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送信します。

## 次のステップ

どのツールでも、上達する一番の方法は使い続けることです。本番コード、趣味のコード、何年も考えていてまだ作っていない小さなアプリなど、さまざまな場面で活用してください。学んだことをチームと共有し、チームからも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張したい場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進んでください。別の環境も試すには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
