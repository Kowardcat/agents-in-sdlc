---
title: "演習 1 - カスタム instructions (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進めたい場合や、Copilot が知っておくべき背景情報がある場合は、そのコンテキストを参照できるようにします。[instruction file][instruction-files] を使うと、Copilot に何をしてほしいかだけでなく、どのように進めてほしいかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム instructions とパスを対象にした instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント規約が Copilot に届く仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加します。

> [!NOTE]
> VS Code と CLI のハーネスとは異なり、この演習では変更前後のプロンプトを使いません。Copilot cloud agent は GitHub issue に対して非同期で作業するため、効果をリアルタイムで並べて示すのが困難です。後の演習で cloud agent が作成したプルリクエストをレビューするときに、この instruction file の影響を確認します。

## instruction file

### シナリオ

Tailspin Toys には、開発方法に関するガイドラインと要件があります。たとえば、データレイヤーには必ずユニット テストを用意すること、UI をダーク モードにしてモダンな印象にすること、コードに TSDoc のドキュメント コメントを追加すること、各ファイルの先頭にファイルの役割を説明するコメント ブロックを追加することです。

instruction file を使って、Copilot がこれらの開発プラクティスに沿って作業できるようにします。

### カスタム instructions

カスタム instructions は、Copilot がコーディング スタイルや要件を理解するためのコンテキストと希望を提供します。コーディング規約、ライブラリ、コードに含めるコメントの形式などを指定して、Copilot の提案を調整できます。リポジトリ全体に適用する instructions と、特定のファイルを対象にした instructions を作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリに関する**すべての**リクエストで Copilot に送信される単一の instruction file です。使用する技術スタック、開発中の内容、ベスト プラクティスなど、ほとんどのチャットまたは CLI リクエストに関係するプロジェクト全体の情報を記載します。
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

このリポジトリには、コアの `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルが含まれています。エディターまたは GitHub の Web UI で開き、内容を確認してください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** のガイダンスもあります。これらは、Copilot を使ったすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの instructions を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob はリポジトリのルートからの相対パスで、対象ファイルを指定します。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルに適用されます。
5. このプロジェクトでユニット テストを作成するための instructions を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾にある他の instruction file (`unit-tests.instructions.md` など) やプロジェクト内のファイルへのリンクを確認します。こうすることで、大きな instruction のセットを小さく再利用可能なファイルに分け、コード生成の参考例を Copilot に示せます。ここで示すパスはリポジトリのルートではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc コメントとファイル コメント ヘッダーの規則を追加します。

## リポジトリ全体の新しい規約を追加する

ここで編集するのは、コード内に TSDoc コメントとファイル単位のコメント ヘッダーを記載するという、プロジェクト全体のルールです。後の演習で cloud agent に issue を割り当てると、このルールが適用されます。

編集の前に作業ブランチを作成します。cloud agent は issue の対象ブランチから instructions を読み込みますが、変更を整理してコミットするため、ここでは新しいブランチを使います。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前のレッスンで説明したように、`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に提供します。コードの提案を改善するため、リポジトリのコーディング規約を記載しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトの規約が記載されていますが、コード内のドキュメントに関するルールがないため、生成された helper に doc comment がありません。
3. 既存の規約のすぐ下に、次の Markdown を追加します。ファイル コメント ヘッダーと TSDoc doc comment を Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file はリポジトリ全体のガイダンスを記述する `.github/copilot-instructions.md`、または言語、ファイル形式、タスク別の `*.instructions.md` として作成できます。追加した doc comment の規則のような、プロジェクト全体の規約にはリポジトリ レベルのファイルが適しています。

## instructions の更新をコミット、プッシュ、マージする

cloud agent は issue の対象ブランチから instruction file を読み込みます。次の演習で Copilot に issue を割り当てると、cloud agent は `main` からブランチを作成します。そのため、cloud agent が instructions を使えるように、変更を `main` に取り込む必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で issue を割り当てる際、cloud agent がこの instructions を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業する場合は、ブランチ作成を省略して `main` にコミットしてもかまいません。ここでは、実際のプロジェクトと同じように作業するため、ブランチを使っています。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加しました。このハーネスの後半で cloud agent が作成するプルリクエストに、その規約が適用されます。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う instruction file][instruction-files]
- [効果的なカスタム instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム instructions を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
