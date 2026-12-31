---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI ワークフロー、2つの PR マイルストーン、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys に関する一連のワークフローを実行しました。具体的には、次の操作を行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、フィルターリング Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果をレビューし、最初の PR を手動でマージしました。
- フィルターリング Issue から開始し、Plan モードで方針を定義し、Autopilot モードで構築し、Interactive モードでレビューしました。
- カスタム インストラクションでエージェントを誘導し、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol（MCP）サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- 要件、カバレッジ、スキル結果、ブラウザーでの証拠を評価する品質保証（QA）カスタムエージェントを作成して選択しました。
- フィルターリングの完全な変更を確認し、フィルターリング PR で Agent Merge を承認しました。
- コンテキスト、モデル、共有、オプションのクラウド委任に関するスラッシュ コマンドを確認しました。

## リリースした内容

ワークショップには2つの PR マイルストーンがあります。どちらも更新済みの `main` から作成した個別のブランチを使用します。

1. **星評価:** ゲームカードに既存の `starRating` と明示的な未評価状態を表示します。
2. **フィルターリングと品質ワークフロー:** フィルターリングを実装し、instructions を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルと関連テストを作成します。

フィルターリングの計画から PR 作成まで、同じ会話とブランチを使用しました。ワークショップを簡潔にするため、この作業を1つの PR にまとめました。

## 検証方法の違い

自動テスト、ブラウザーでの手動確認、MCP を介した Copilot のブラウザー調査など、複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は、PR 作成前にこれらの結果を要件とテスト カバレッジの確認に統合しました。

追加するテストは、実際に不足している部分を補う必要があります。新しいテストが不要な QA 実行でも、正しい結論になる場合があります。マージを承認する前にコードと証拠を確認し、変更後は影響を受ける証拠を更新してください。

## ベスト プラクティス

Copilot に提供するコンテキストとツールによって、その作業内容が決まります。このワークショップでは、instructions を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整してください。instructions は標準を定め、スキルは繰り返し実行するタスクを記述し、カスタムエージェントは専門ロールを定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選択します。構築前に方針を検討する場合は **Plan**、対象を絞った変更に継続的に関与する場合は **Interactive**、スコープが明確なタスクには **Autopilot** を使用します。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選択します。

インフラストラクチャと同じくらいコンテキストも重要です。何を、なぜ、どのように構築するかを明確に説明すると、出力に大きな違いが生じます。

## さらに確認する機能

中心的なワークフローは完了しました。ほかにも確認できる CLI 機能があります。

- `/review`：コードレビュー エージェントに変更の分析を依頼します。
- `/rubber-duck`：問題を話し合い、別の視点を得ます。
- `/fleet`：独立したサブタスクを並列に調整します。
- `/worktree`：別のタスクを隔離します。
- `/delegate`：タスクを Copilot cloud agent に送信します。

## 次のステップ

ツールを使いこなすには、継続して使用することが最も効果的です。本番コード、趣味のコード、長い間構想している小さなアプリに活用してください。学んだことをチームと共有し、チームから学びましょう。ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進んでください。他の環境との比較には、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
