---
title: "演習 1 - カスタム インストラクション（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：前提条件][previous-lesson] · [次のレッスン：エージェント モード →][next-lesson]

生成 AI を使う場合、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が知るべき背景情報がある場合は、そのコンテキストを利用可能にする必要があります。[Instruction ファイル][instruction-files]は、コード生成に関するガイダンスを提供します。

この演習では、次の操作を行います。

- リポジトリ カスタム インストラクションとパス指定 instruction ファイルを通して、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に届く仕組みを確認します。
- 現在の instructions を使ってフィルターリング用の最初のデータ スライス（発行元ヘルパー）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。
- 同じプロンプトを再実行し、新しい標準を反映する生成コードを確認します。
- instructions の更新とフィルターリングのスライスを `main` にコミットし、次の演習で更新されたガイダンスを使用できるようにします。

> [!CAUTION]
> 生成コードは設定した標準と完全には一致しない場合があります。Copilot は確率的です。この演習の目的は、instructions 更新後に動作がどの程度変化するかを確認し、出力を文字単位で一致させることではありません。

## Instruction ファイル

優れた開発チームである Tailspin Toys には、次のような開発ガイドラインがあります。

- データ層には常に単体テストが必要です。
- UI はダーク モードでモダンな外観にします。
- コードには TSDoc コメント形式のドキュメントを追加します。
- 各ファイルの先頭に目的を説明するコメント ブロックを追加します。

instruction ファイルを使うと、Copilot にこれらのプラクティスに沿った作業に必要な情報を提供できます。

instruction ファイルには2種類あります。

- `.github/copilot-instructions.md`：リポジトリ全体のリクエストで常に Copilot に送信される単一ファイル。プロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md`：特定の言語、ファイル タイプ、タスク向けのガイドラインを提供します。

## プロジェクトのカスタム instructions を確認する

1. `.github/copilot-instructions.md` を開き、プロジェクトの概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** を確認します。
2. `.github/instructions` フォルダーで Astro、Drizzle データ層、テストなどの instructions を確認します。
3. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` で TypeScript テストファイルへの適用範囲が決まることを確認します。
4. `.github/instructions/drizzle.instructions.md` を確認し、ほかの instruction ファイルやプロジェクト ファイルへのリンクを確認します。

## Instructions 更新前に Copilot Chat を使用する

> [!TIP]
> Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を開始します。

1. 前の演習で開いていたエディター タブを閉じます。
2. `src/lib/publishers.ts` を開き、Copilot にヘルパーの配置場所を伝えます。
3. Chat のエージェント ドロップダウンで **Agent** を選択します。

    ![Chat のエージェント ピッカー](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査し、ヘルパー ファイルとテストを含めて変更を適用します。
6. 提案されたヘルパーは `db` クライアントを受け取る型付き関数ですが、TSDoc コメントとファイルレベルのコメントヘッダーがないことを確認します。

## 新しいリポジトリ標準を追加する

1. `.github/copilot-instructions.md` を開きます。
2. 約 27 行目付近の **Code formatting requirements** セクションを確認します。
3. 次の Markdown を既存の標準の直下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. ファイルを保存します。

## プロンプトを再実行して変更を確認する

1. Copilot Chat で **New Chat** を選択します。
2. `src/lib/publishers.ts` を開きます。
3. 前と同じプロンプトを送信します。
4. ファイルがコメント ブロックと TSDoc コメントを含む形で提案されることを確認します。

## Instructions とヘルパーをコミットする

1. 新しいターミナルで次を実行し、変更を確認します。

   ```bash
   git status
   ```

2. instructions と生成されたファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## PR を作成してマージする

1. Copilot Chat を開き、<kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）を押します。
2. **Agent** を選択し、instructions 更新と publishers ヘルパーに関する PR を作成するよう依頼します。
3. Copilot に GitHub 操作の許可が求められたら、コマンドを確認して **Allow** を選択します。
4. PR を作成したら、次の依頼でマージし、ローカルの `main` を更新します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

GitHub Copilot を使って PR を作成・マージできました。

## まとめと次のステップ

Copilot が instruction ファイルからコンテキストを取得する仕組みを確認し、新しいリポジトリ標準を追加して、生成コードへの影響を確認しました。

次は、[エージェント モード][next-lesson]で instructions を使い、コードベース全体に新しい機能を追加します。

## リソース

- [GitHub Copilot カスタマイズの instruction ファイル][instruction-files]
- [カスタム インストラクション作成のベスト プラクティス][instructions-best-practices]
- [Personal custom instructions][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
