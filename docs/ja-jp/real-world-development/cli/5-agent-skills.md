---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使用する"
description: "既存の quality-checks スキルを確認し、結果形式をカスタマイズしてフィルターリングを検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを作成するだけでなく、動作を検証する必要があります。コードの動作は手動で確認し、instructions を使って標準への準拠を確認してきました。テスト、lint、継続的インテグレーション（CI）のほかの工程はどうすればよいでしょうか。

この種のタスクには、**エージェント スキル**が適しています。スキルを使うと、これらの操作を適切に実行する方法を Copilot に伝えられます。

このレッスンでは、次の操作を行います。

- 既存の `quality-checks` スキルを確認します。
- 結果の形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys は、単体テスト、lint、型チェックに `quality-checks` スキルを使用しています。チームは結果を読みやすくするため、レポートの改善を検討しています。

## Instructions、スクリプト、リソース

エージェント スキルは、再利用可能なタスク instructions、実行可能なスクリプト、関連リソースをパッケージ化し、エージェントが必要なときに読み込みます。基本的には、スキル名をフォルダー名とし、`SKILL.md` という Markdown ファイルを含むフォルダーです。Markdown には、スキルの名前と説明、概要、呼び出すタイミングを定義する frontmatter が含まれます。スキルが使用するスクリプトやその他のリソース用のサブフォルダーを含めることもできます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルは、プロジェクトの既存コマンドを使用するため、`SKILL.md` のみで構成されています。

スキルは、チームで共有・再利用できるリポジトリ資産としてプロジェクトの `.github/skills` フォルダーに配置するか、`~/.copilot/skills` のユーザー スキル フォルダーに配置できます。

## スキルを確認する

単体テスト、lint、型チェックを実行するために Tailspin Toys チームが作成した、`quality-checks` スキルを確認しましょう。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を確認します。`description` は、Copilot がスキルを呼び出すタイミングを判断するために使用されます。
3. instructions を読み、テストと lint の手順を確認します。
4. スキルにはまだ **Results output formatting** セクションがないことに注意します。

## 変更前にスキルを実行する

スキルは Copilot CLI から直接呼び出すか、自然言語で呼び出せます。Copilot にスキルの 3つのチェックを実行させましょう。

1. Interactive モードでフィルターリング会話に戻ります。
2. 次のプロンプトを使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功または失敗、ツールが実際に報告した内容を示す、より適切なレポートが必要です。スキルを更新してレポートを作成しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更を加えたので、実際に動作を確認しましょう。Copilot CLI は、会話を再起動せずに編集済みスキルを再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 前と同じプロンプトを正確に使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェント スキルをカスタマイズして使用しました。このレッスンでは、次の操作を行いました。

- 単体テスト、lint、型チェック用の `quality-checks` スキルを確認しました。
- 結果の形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更はフィルターリング機能の PR に含まれます。次は、[Playwright MCP サーバー経由][next-lesson]で Copilot に直接サイトを操作させます。

## スキルの追加例

これらのコミュニティ例は参考情報であり、追加のタスクではありません。

- [Agent Skills specification][skill-spec]
- [Contribution workflow: `make-repo-contribution`][contribution-example]
- [Requirements documents: `prd`][prd-example]
- [Diagrams and a bundled export script: `drawio`][drawio-example]
- [Browser testing: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
