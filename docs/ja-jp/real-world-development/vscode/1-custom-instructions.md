---
title: "演習 1 - カスタム instructions (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進めたい場合や、Copilot が知っておくべき背景情報がある場合は、そのコンテキストを参照できるようにします。Copilot に具体的なコンテキストを共有する方法はいくつかあります。特に重要なのが、コード生成の指針を与える [instruction file][instruction-files] です。

この演習では、次のことを行います。

- リポジトリのカスタム instructions とパスを対象にした instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント規約が Copilot に届く仕組みを確認します。
- 現在の instructions を使ってフィルタリング用データ スライス (publishers helper) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加します。
- 同じプロンプトを再実行して、新しい規約がコードに反映される様子を確認します。
- instructions の変更とフィルタリング用スライスを `main` にコミットし、次の演習で Copilot が更新されたガイダンスを使えるようにします。

> [!CAUTION]
> 生成コードが設定した規約の一部に従わないことがあります。Copilot は確率的に動作します。この演習の目的は、instructions を更新した後の動作の**傾向**を確認することであり、生成結果を文字単位で一致させることではありません。

## instruction file

### シナリオ

Tailspin Toys には、開発方法に関するガイドラインと要件があります。たとえば、次のような内容です。

- データレイヤーには必ずユニット テストを用意します。
- UI はダーク モードにして、モダンな印象にします。
- TSDoc doc comment を使ってコードにドキュメントを追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

instruction file を使って、Copilot がこれらの開発プラクティスに沿って作業できるようにします。

### カスタム instructions

カスタム instructions は、Copilot がコーディング スタイルや要件を理解するためのコンテキストと希望を提供します。コーディング規約、ライブラリ、コードに含めるコメントの形式などを指定して、Copilot の提案を調整できます。リポジトリ全体に適用する instructions と、特定のファイルを対象にした instructions を作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリに関する**すべての**リクエストで Copilot に送信される単一の instruction file です。使用する技術スタック、開発中の内容、ベスト プラクティス、全体的なガイダンスなど、ほとんどのチャットまたは CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル形式に作成できる instructions です。TypeScript や Astro などの言語、UI コンポーネントやユニット テストの作成などのタスクにガイドラインを設定できます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成にのみ使用されます。コード補完や次の編集候補には適用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instructions と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準形式の instruction file][custom-instructions-support]もサポートしています。

### instruction file を管理するためのベスト プラクティス

instruction file の作成に関する詳しい説明は、このワークショップの範囲外です。サンプル プロジェクトの例から、一般的な方法を確認できます。

- `copilot-instructions.md` には、開発中の内容、プロジェクトの構造、全体的なコーディング規約など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データレイヤーなどのファイル形式、または特定のタスクに関する instructions を記載します。
- 自然な言葉で、明確に記述します。コードをどのように書くべきか、また書くべきでないかの例を含めてください。

instruction file の作成方法も AI の使い方も、唯一の正解はありません。プロジェクトで試しながら、最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、充実した instruction file を用意しましょう。このプロジェクトのファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの instructions が見つかります。
>
> Copilot に instruction file を生成してもらうこともできます。各環境で方法は異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。利用中の環境に対応するレッスンで、該当する方法を説明します。
>
> テンプレートや出発点を探している場合は、instruction file、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instructions を確認する

このリポジトリにあるコアの `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルを確認します。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** のガイダンスもあります。これらは、Copilot を使ったすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどの instructions があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob はリポジトリのルートからの相対パスで対象ファイルを指定します。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルに適用されます。
5. このプロジェクトでユニット テストを作成するための instructions を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾にある他の instruction file (`unit-tests.instructions.md` など) やプロジェクト内のファイルへのリンクを確認します。これにより大きな instruction のセットを小さく再利用可能なファイルに分け、コード生成の参考例を Copilot に示せます。ここで示すパスはリポジトリのルートではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトの規約が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc doc comment とファイル コメント ヘッダーの規則を追加します。

## 変更用のブランチを作成する

ベスト プラクティスに従って、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instructions を更新する**前**に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めてください。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

カスタム instructions の効果を確認するため、まず現在の instruction file を使ってプロンプトを送信します。その後、instruction file を更新して同じプロンプトを再実行し、違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot に必要なコンテキストだけを与えます。
2. helper の作成場所を Copilot に示すため、`src/lib/publishers.ts` を開きます。
3. Chat ビューの agent ドロップダウンから **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューで agent picker を表示した画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを確認してコードを更新します。helper とテストなど、複数のファイルに変更が及ぶ場合もあります。
6. 提案された helper が、最初の引数に `db` client を受け取り、発行元の型付き配列を返す型付き関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 提案されたコードに TSDoc doc comment とファイル単位のコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。instructions の更新後に動作の一貫性が向上することが、この演習の目的です。

## リポジトリ全体の新しい規約を追加する

`.github/copilot-instructions.md` は、Copilot にプロジェクト全体の情報を提供します。コードの提案を改善するため、リポジトリの規約を記載しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトの規約が記載されていますが、コード内のドキュメントに関するルールがありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の規約のすぐ下に次の Markdown を追加し、ファイル コメント ヘッダーと TSDoc doc comment を Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file はリポジトリ全体のガイダンスを記述する `.github/copilot-instructions.md`、または言語、ファイル形式、タスク別の `*.instructions.md` として作成できます。追加した doc comment の規則のような、プロジェクト全体の規約にはリポジトリ レベルのファイルが適しています。

## プロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` をもう一度開き、Copilot の対象ファイルを指定します。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディング プラットフォームの publisher データアクセス helper。
    * データベースから publisher 情報を取得する関数を提供します。
    */
   ```

5. 関数に、次のような TSDoc コメントが追加されていることを確認します。

   ```typescript
   /**
    * すべての publisher の ID と名前を含む一覧を返します。
    *
    * @param db - Drizzle データベース クライアント。
    * @returns publisher オブジェクトの配列に解決される Promise。
    */
   ```

これで、プロジェクトの新しい規約に従うよう Copilot を導き、次の演習で使うコードに適用できました。

## instructions をコミットしてブランチをプッシュする

instruction file もリポジトリ内のほかのファイルと同じように、ソース管理で管理します。変更をコミットしてブランチをリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、instructions と helper の変更を確認します。

   ```bash
   git status
   ```

3. ターミナルで次のコマンドを実行し、instructions と helper の基盤として Copilot が変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント規約の issue に関連付けてプルリクエストを作成します。手動で行う代わりに、すでにプロジェクトに接続されている GitHub tool を使って Copilot に依頼できます。issue を見つけ、issue をクローズする PR を作成して、マージを依頼します。

> [!NOTE]
> この演習では、Copilot が初めて GitHub 上の操作を行います。プロジェクト テンプレートには GitHub tool がすでに設定されています。Copilot が初めてツールを使うときに、VS Code で GitHub へのサインインを求められる場合があります。プロンプトに従って許可してください。後の演習で、この接続の仕組み (Model Context Protocol) を学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instructions file の更新に関する issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。instructions の更新と、新しい publishers helper の基盤の両方を説明に含めます。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. Copilot が GitHub 操作の実行を **Allow** するよう求めたら、コマンドを確認し、適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージを依頼し、ローカル ブランチを `main` に戻します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 操作と shell command の実行を **Allow** するよう求めたら、コマンドを確認し、適切な場合に **Allow** を選択します。

これで GitHub Copilot を使ってプルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存の instructions を使ってコード生成プロンプトを送り、Copilot の提案を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加しました。
- 同じプロンプトを再実行し、提案コードに新しい規約が反映される様子を確認しました。
- instructions の更新と helper の基盤を `main` にコミットし、次の演習で引き続き作業できるようにしました。

次は Copilot がコードベース全体に機能を追加するときに、[agent mode で instructions を使います][next-lesson]。

## リソース

- [GitHub Copilot をカスタマイズするための instruction file][instruction-files]
- [効果的なカスタム instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム instructions を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム instructions][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
