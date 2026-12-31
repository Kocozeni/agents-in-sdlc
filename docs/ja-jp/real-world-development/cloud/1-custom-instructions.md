---
title: "演習 1 - カスタム インストラクション（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：前提条件][previous-lesson] · [次のレッスン：Copilot cloud agent →][next-lesson]

生成 AI を使う場合、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が知るべき背景情報がある場合は、そのコンテキストを利用可能にする必要があります。[Instruction ファイル][instruction-files]は、そのガイダンスを提供します。Copilot は、単に求める内容だけでなく、どのように実行するかも理解できます。

この演習では、次の操作を行います。

- リポジトリ カスタム インストラクションとパス指定の instruction ファイルを通して、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に届く仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code ワークショップや CLI ワークショップと異なり、ここでは *before/after* プロンプトを実行しません。Copilot cloud agent は GitHub Issue 上で非同期に動作するため、リアルタイムの比較表示は難しいためです。このワークショップの後半で、cloud agent が生成する PR を確認し、instruction ファイルの影響を確認します。

## Instruction ファイル

### シナリオ

優れた開発チームである Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば次のとおりです。

- データ層には常に単体テストが必要です。
- UI はダーク モードであり、モダンな外観にします。
- コードには TSDoc コメントとしてドキュメントを追加します。
- 各ファイルの先頭に、ファイルの目的を説明するコメント ブロックを追加します。

instruction ファイルを使用すると、これらのプラクティスに沿ってタスクを実行するために必要な情報を Copilot に提供できます。

### カスタム インストラクション

カスタム インストラクションは、Copilot にコーディング スタイルや要件に関するコンテキストと設定を提供する機能です。ライブラリ、コーディング規約、好みのコメント形式を指定できます。リポジトリ全体または特定のファイル タイプ向けに instruction を作成できます。

instruction ファイルには2種類あります。

- `.github/copilot-instructions.md`：リポジトリ全体のリクエストで常に Copilot に送信される単一ファイル。プロジェクトレベルの情報、技術スタック、構築対象、ベスト プラクティス、グローバル ガイダンスを記述します。
- `.github/instructions/*.instructions.md`：特定の言語やタスク向けのガイドラインを提供します。たとえば TypeScript、Astro、UI コンポーネント、単体テストなどです。

> [!NOTE]
> IDE では、instruction ファイルは Copilot Chat のコード生成に使用されます。コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルのファイルと `applyTo` frontmatter を持つ `*.instructions.md` の両方をコード生成時に使用します。
>
> また、Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準を使う instruction ファイル][custom-instructions-support]もサポートします。

### Instruction ファイル管理のベスト プラクティス

instruction ファイルに関するすべての説明はワークショップの範囲外です。サンプル プロジェクトの例は代表的なアプローチです。

- `copilot-instructions.md` には、構築対象の概要、プロジェクト構造、グローバルなコーディング標準など、プロジェクト レベルのガイダンスを記述します。
- `*.instructions.md` には、ファイル タイプ（単体テスト、Astro コンポーネント、データ層）やタスク固有の instructions を記述します。
- 自然言語を使用し、明確にガイダンスを示します。コードがどのような場合に適切で、不適切かを例示します。

instruction ファイルを使用する方法は 1つではありません。試行錯誤でプロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトでは、充実した instruction ファイルのセットを用意することをお勧めします。このプロジェクトで確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けファイルがあることに気付くでしょう。
>
> Copilot は instruction ファイルの生成も支援できます。Copilot の各サーフェスで操作方法は異なります（VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など）。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム instructions を確認する

リポジトリにある instruction ファイルを確認します。中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。

1. エディターまたは GitHub の Web UI で `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどの instructions を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドで、TypeScript テストファイル（例：`**/*.test.ts`）へ適用範囲が決まることを確認します。
5. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction ファイルや既存ファイルへのリンクを確認します。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** はコーディング標準を記述していますが、まだインライン ドキュメントを要求していません。次の手順で TSDoc コメントとファイルコメントヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

ドキュメントを TSDoc コメントとファイルレベルのコメントヘッダーとしてコード内に記述する、プロジェクト全体のルールを追加します。

1. 新しいブランチを作成します。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` の **Code formatting requirements** セクション付近に、次の Markdown を既存の標準の直下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. `copilot-instructions.md` を保存します。

## Instruction の更新をコミット、プッシュ、マージする

Cloud agent は Issue の対象ブランチから instruction ファイルを読み込みます。次の演習で Issue を割り当てる前に、変更を `main` に反映する必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. GitHub.com で `custom-instructions-cloud` から `main` へのプル リクエストを作成してマージします。

> [!TIP]
> ワークショップでこのブランチ手順を省略する場合は、直接 `main` にコミットしても構いません。ブランチ手順は、実際のプロジェクトと同じ進め方を再現するためのものです。

## まとめと次のステップ

instruction ファイルから Copilot がコンテキストを取得する仕組みを確認し、リポジトリ全体の新しい標準を `.github/copilot-instructions.md` に追加しました。この標準は、以降の cloud agent が生成する PR で確認できます。

次に、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
