---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルターリング、instructions、スキル更新、QA プロファイル、テストをまとめて確認し、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルターリングの実装、instruction の更新、スキル更新、品質保証（QA）プロファイル、テストは1つのブランチに保存されています。これらをまとめて確認し、プル リクエストを作成します。星評価のプル リクエスト（PR）は自分でマージしましたが、今回は **Agent Merge** にプロセスの管理を任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、スキル更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔に進めるため、フィルターリングと品質に関するワークフロー全体を1つの会話とブランチで進め、その作業をこの PR にまとめます。

このレッスンでは、次の操作を行います。

- Agent Merge の概要と、マージ ライフサイクルの自動化方法を理解します。
- 機能の完全な変更と検証の証拠を確認します。
- フィルターリング PR を作成します。
- 確認後にのみ Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルターリング ワークフロー全体を通して、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys は、マージ承認を開発者の管理下に置きながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は、プル リクエストをマージするまでの残りの作業を自動化します。有効にすると、Copilot は失敗した継続的インテグレーション（CI）チェックの修正、レビューコメントへの対応、必要に応じたリベースなど、PR をブロックする問題を処理し、リポジトリの設定が許可する場合は GitHub の自動マージを有効にします。

ここまで、**Merge pull request** は手動で選択してきました。Agent Merge にその作業を任せることができます。Agent Merge を有効にする前に、作業内容を確認して準備ができていることを判断してください。

## Agent Merge を使って PR を管理する

コードを作成したので、まとめて確認し、PR を作成してから Agent Merge に残りのプロセスを任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. オプション一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドを使って新しい PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべて成功したらマージを実行します。
7. 「PR #14 was squash-merged successfully」のような Copilot のメッセージが表示されることを確認します。

> [!IMPORTANT]
> Agent Merge は、必要な承認、ブランチ保護、マージ キュー、リポジトリ設定、不足している権限を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合は、レビュー済みのマージを手動で完了してください。

## まとめと次のステップ

コード生成、テストと検証、プル リクエスト プロセスなど、開発工程の複数の部分を自動化しました。具体的には、次の操作を行いました。

- Agent Merge の概要と、マージ ライフサイクルの自動化方法を理解しました。
- 機能の完全な変更と検証の証拠を確認しました。
- フィルターリング PR を作成しました。
- 確認後にのみ Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、セッション共有、オプションのクラウド委任に使用できる、[さらに便利な Copilot CLI スラッシュ コマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI でプル リクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
