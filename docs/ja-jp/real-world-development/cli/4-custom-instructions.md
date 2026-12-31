---
title: "レッスン 4 - カスタム インストラクションで Copilot を誘導する"
description: "リポジトリ instructions を確認し、ドキュメント標準を追加してフィルターリングコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使用する場合、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合は、そのガイダンスを Copilot が利用できるようにします。[instruction ファイル][instruction-files]には、必要なコードだけでなく、コードの構造方法も記述します。フィルターリングを実装したため、ここでは Copilot が使用した instructions を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリ instructions とパス指定の instruction ファイルがエージェントに届く仕組みを確認します。
- instructions ファイルを更新し、コーディング標準に従わせます。
- instruction ファイルの影響を確認します。

## シナリオ

優れた開発チームである Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば次のとおりです。

- コメントはコードの言い換えではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポートされた関数は、目的、パラメーター、戻り値を TSDoc/JSDoc で文書化し、該当する場合は注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントは `Props` の契約を文書化し、関連コードの変更時にはコメントを最新に保ちます。
- 既存のフォーマットと lint ガイダンスを維持します。

instruction ファイルを使用することで、Copilot に示されたプラクティスに沿った作業に必要な情報を提供できます。

## Instruction ファイル

カスタム インストラクションを使うと、Copilot にコーディング スタイルや要件に関するコンテキストと設定を提供できます。これにより、より適切な提案やコード スニペットを得られます。リポジトリ全体、または特定のファイル タイプ向けの instructions を作成できます。

instruction ファイルには主に 2 種類あります。

- `.github/copilot-instructions.md`：リポジトリ全体のリクエストで常に Copilot に送信される単一ファイル。プロジェクト全体に関係する情報を記述します。
- `.github/instructions/*.instructions.md`：特定の言語、ファイル タイプ、タスク向けのガイドラインを提供します。

> [!NOTE]
> その他の instruction 形式とサポート状況は環境によって異なります。特定の形式を利用する前に、[カスタム インストラクションのサポート リファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム instructions を確認する

スターター プロジェクトには instruction ファイルがあらかじめ含まれています。変更前に内容を確認し、その影響を確認しましょう。

1. Codespace に戻ります。
2. Codespaces エディター（ターミナルではなく）で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。これらの instructions は、このリポジトリ内のすべての Copilot 操作に適用されます。
4. `.github/instructions` フォルダーを開いてファイルを確認します。Astro ファイル、Drizzle データ層、テストなどの instructions があることを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、instructions を適用するファイルを決定する glob を設定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction ファイルや既存のプロジェクト ファイルへのリンクを確認します。これにより、大きな instruction セットを再利用可能な小さなファイルに分割し、Copilot が参照するサンプルを指定できます。

## チームのガイダンスに合わせて instruction ファイルを更新する

既存のファイルは良い開始点ですが、不足している点があります。新しく生成する TypeScript に TSDoc コメントを追加するため、中心となる `copilot-instructions.md` を変更します。

1. `.github/copilot-instructions.md` で、約 35 行目付近にある **Code formatting guidance** セクションを見つけます。
2. 次の項目を最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使用する

Copilot CLI は会話の開始時にリポジトリ instructions を読み込みます。instructions を保存したら、フィルターリング会話を終了して再開し、機能のコンテキストを失わずに新しいガイダンスを読み込ませます。

1. フィルターリング会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートから、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルターリング会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新されたガイダンスの適用を依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントに注目し、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction ファイルからコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。具体的には、次の操作を行いました。

- リポジトリ instructions とパス指定の instruction ファイルがエージェントに届く仕組みを確認しました。
- instructions ファイルを更新し、コーディング標準に従わせました。
- instruction ファイルの影響を確認しました。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行][next-lesson]し、lint とテストが一貫して実行されることを確認します。

## リソース

- [Copilot CLI にカスタム インストラクションを追加する][instruction-files]
- [カスタム インストラクションのサポート][custom-instructions-support]
- [カスタム インストラクション作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction ファイルのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
