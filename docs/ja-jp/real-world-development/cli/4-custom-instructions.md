---
title: "レッスン 4 - カスタム instructions で Copilot を導く"
description: "リポジトリ instructions を確認し、ドキュメント規約を追加して、フィルタリング機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進めたい場合は、その指針を Copilot が参照できるようにします。[instruction file][instruction-files] では、作りたいコードだけでなく、その構成方法も説明できます。フィルタリング機能を作成したので、Copilot が使った instructions を確認し、ドキュメント規約を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリ instructions と、パスを対象にした instruction file がエージェントにどのように適用されるかを確認します。
- コーディング規約に従うため、instructions file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発方法に関するガイドラインと要件があります。たとえば、次のような内容です。

- コメントでは、コードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で記述します。該当する場合は、注入可能な `db` 引数についても記述します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を文書化し、関連コードが変わったときはコメントも更新します。
- 既存のフォーマットと lint のガイダンスを維持します。

instruction file を使って、Copilot がこれらの開発プラクティスに沿って作業できるようにします。

## instruction file

カスタム instructions は、Copilot がコーディング スタイルや要件を理解するためのコンテキストと希望を提供します。コーディング規約、ライブラリ、コードに含めるコメントの形式などを指定して、Copilot の提案を調整できます。リポジトリ全体に適用する instructions と、特定のファイルを対象にした instructions を作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリに関する**すべての**リクエストで Copilot に送信される単一の instruction file です。ほとんどのリクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル形式、タスクのガイドラインを記載します。

> [!NOTE]
> ほかの instruction 形式やサポート状況は、環境によって異なります。特定の形式に依存する前に、[カスタム instructions のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instruction file を確認する

スターター プロジェクトには、すでに複数の instruction file が含まれています。変更を加える前に内容を確認し、その効果を把握しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。この instructions は、リポジトリ内で Copilot を使うすべての操作に適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する instructions があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob で instructions の適用対象ファイルを指定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file や既存のプロジェクト ファイルへのリンクを確認します。こうすることで、大きな instruction のセットを再利用可能な小さなファイルに分け、参考にするファイルを Copilot に示せます。

## instruction file を更新してチームのガイダンスを反映する

既存のファイルは出発点として十分ですが、まだ改善できます。コアの `copilot-instructions.md` を変更し、新しく生成される TypeScript に TSDoc コメントを追加するよう指示します。

1. `.github/copilot-instructions.md` で、35 行目付近にある **Code formatting guidance** セクションを探します。
2. 最後の箇条書きとして、次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は、会話の開始時にリポジトリ instructions を読み込みます。更新した instructions を保存したら、フィルタリングの会話を終了して再開します。これにより、機能のコンテキストを保ったまま、新しいガイダンスを Copilot に読み込ませられます。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートで `game-filters-cli` ブランチに切り替え、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルタリングの会話を選び、`game-filters-cli` ブランチに切り替わっていることを確認します。

3. 次のように依頼し、更新したガイダンスを適用します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を実行し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを読み込む方法を確認し、新しい規約を機能に適用しました。このレッスンでは、次のことを行いました。

- リポジトリ instructions とパスを対象にした instruction file がエージェントに届く仕組みを確認しました。
- コーディング規約に従うため、instructions file を更新しました。
- instruction file がコードに与える影響を確認しました。

次は、[再利用可能な quality-checks skill をカスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI にカスタム instructions を追加する][instruction-files]
- [カスタム instructions のサポート][custom-instructions-support]
- [効果的なカスタム instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
