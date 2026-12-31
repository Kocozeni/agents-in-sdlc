---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "Issue の要件、quality-checks スキル、Playwright MCP を組み合わせる QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCP でブラウザー上のフィルター機能を確認しました。ここでは、明確に定義された QA プロセスを持つカスタムエージェントにこれらの機能を統合します。

このレッスンでは、次の操作を行います。

- カスタムエージェントが instructions、スキル、MCP ツールと連携する仕組みを確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QA エージェントを選択し、フィルターリング Issue に照らして結果を確認します。

## シナリオ

Tailspin Toys は、プル リクエスト（PR）を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザーでの動作を一貫してレビューしたいと考えています。カスタムエージェントは、QA プロセスを調整し、再利用可能なレポートを提供できます。

## カスタムエージェントとは

カスタムエージェントは、Markdown プロファイルで定義する Copilot の専門化されたバージョンです。プロファイルには、エージェントの目的、instructions、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA ロールを定義し、Copilot CLI で選択します。

これまで使用したカスタマイズには、それぞれ異なる役割があります。リポジトリ instructions はチームの標準を示します。`quality-checks` スキルは繰り返し実行可能なチェックをまとめます。Playwright MCP はブラウザー ツールを提供します。QA プロファイルは、これらの機能を使って要件を評価し、結果を報告する方法を Copilot に指示します。既存の機能を置き換えたり、別の会話を開始したりするものではありません。

## QA プロファイルを作成する

機能の PR を作成する前に、再利用可能な QA プロファイルを作成します。プロファイルでは、QA が実行するチェックと、守るべき境界を定義します。

1. Codespace に戻り、フィルターリング会話が Interactive モードになっていることを確認します。
2. デフォルト エージェントに新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前に、プロファイルを確認し、想定した QA ワークフローと境界を反映していることを確認します。検証だけを依頼している場合に、不完全または範囲が広すぎるエージェントが機能を変更することを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は省略可能ですが、含めるとエージェントに明確な表示名を付けられます。
3. プロファイルの instructions を読み、QA が要件から開始し、リポジトリ instructions に従い、`quality-checks` スキルを実行し、Playwright MCP を使用することを確認します。
4. QA が裏付けとなる証拠を報告し、実装コードを変更する前に確認し、変更をコミットしたり PR を作成したりしないことを確認します。
5. 生成されたプロファイルに責任や境界が不足している場合は、続行前にデフォルト エージェントに修正を依頼します。

## Issue に照らして QA を実行する

プロファイルを作成したら、Copilot CLI は会話の開始時にプロジェクト エージェントを読み込みます。同じフィルターリング会話を再開し、QA を選択します。Issue と計画時の判断がコンテキストに残っています。

1. 次のプロンプトを使用してエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりなので、利用可能なエージェント一覧に表示されない場合があります。エージェントは存在し、上記のコマンドで有効化できます。

2. 次のプロンプトを使い、QA エージェントに機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了後に提供されたレポートを確認します。

## まとめと次のステップ

再利用可能な専門ロールをワークフローに追加し、作業結果をレビューしました。このレッスンでは、次の操作を行いました。

- カスタムエージェントが instructions、スキル、MCP ツールと連携する仕組みを確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA エージェントを選択し、フィルターリング Issue に照らして結果を確認しました。

実装、スキル更新、QA プロファイル、テスト、検証レポートの確認準備が整いました。次は、[機能 PR にまとめて Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI 用のカスタムエージェントを作成する][create-agents]
- [カスタムエージェントの構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
