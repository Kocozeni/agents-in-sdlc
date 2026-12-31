---
title: "レッスン 3 - エージェント モード：Plan と Autopilot"
description: "Plan モードで方針を合意し、Autopilot モードで Issue に基づくフィルター機能を実装し、Interactive モードで結果を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

最初にプロジェクトへ小さな機能を追加しました。しかし、大きな変更にはより堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存フローと連携するよう設計されており、適切なものを適切な方法で作成できます。ここからのいくつかのレッスンでは、Issue を使って新機能を生成し、コードが有効で機能が意図どおりに動作することを確認し、最終的にプロジェクトへマージするという、一般的なエージェント駆動開発プロセスを追います。

> [!NOTE]
> 機能ワークフローを進める間は、同じ会話とブランチを使用します。通常は、作業対象のファイルの種類ごとに異なるブランチや PR を使用しますが、ここでは中心となる概念に集中できるよう作業を簡略化します。

このレッスンでは、次の操作を行います。

- GitHub Issue から新しい Copilot 会話を開始します。
- Plan モードで要件を定義します。
- Autopilot モードで新しい機能を実装します。
- コードをレビューします。
- 転送されたブラウザーで機能を手動検証します。

この機能を続けながら、リポジトリ instructions を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP による検証を追加し、QA エージェントを作成して機能 PR を作成します。

## シナリオ

Tailspin Toys のカタログは拡大しており、訪問者はカテゴリと発行元でゲームを絞り込む必要があります。バックログ Issue に機能の概要がありますが、カテゴリの組み合わせなどの詳細は、コーディング前に合意が必要です。Plan モードで判断を確定し、Autopilot モードで範囲を限定した実装を承認します。

## 会話モード

**会話モード**は、エージェントに与える自律性の度合いを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押してモードを切り替えます。

- **Interactive**：エージェントと協力して作業します。エージェントは変更案を提示し、続行前に入力を待ちます。
- **Plan**：エージェントは最初に計画を作成し、プロジェクト ファイルの編集は行えません。
- **Autopilot**：エージェントはコードの作成、テストの実行、タスク完了までの反復を自律的に行います。

最初に Plan モードで計画を確認し、続いて Autopilot モードで実装します。

## Issue から開始する

フィルターリングの作業を開始する前に、Codespace に戻ってリポジトリとターミナルの準備を確認します。

1. Codespace に戻ります。停止している場合は、続行前に再起動します。
2. 星評価 PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
4. `main` を更新し、フィルターリング用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーを使い、**Allow users to filter games by category and publisher** というタイトルの Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7`（または類似の番号）が表示されます。`#` を使うと、GitHub の Issue またはプル リクエスト（PR）をコンテキストに追加できます。

## フィルターリング機能を計画する

計画を作成すると、Copilot に実装を任せる前に、機能の実装方針やタスクの進め方を定義できます。複雑な作業では、計画に少し時間を使うことをお勧めします。plan モードに切り替え、Copilot に計画を作成させましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプトの下にあるモード表示が **Plan** になっていることを確認します。
2. 前の手順で追加した Issue の参照に続けて、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot が計画の作成を開始します。最初にプロジェクトを調査し、最適な方法を判断します。

3. フィルターリングの仕組みについて Copilot が質問する場合があります。自分の方針に基づいて回答してください。正解は 1つではありません。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）を押して計画を展開します。
5. 上下にスクロールして計画を確認します。
6. 設定した方針と一致しない部分があれば、修正を依頼します。

## Autopilot を承認する

計画を作成して確認したら、実装します。Autopilot を使って Copilot に作業させましょう。

1. **Accept plan and build on autopilot (recommended)** または、インストールしたバージョンで類似したラベルのオプションを選択します。
2. プロンプトの下にあるモード表示が **Autopilot** になっていることを確認します。
3. Copilot が計画に沿って反復し、コードを生成してテストを実行する様子を確認します。

> [!NOTE]
> 承認すると実装がすぐに開始されるため、最初に計画を確認してください。依存関係の不足やポート競合が報告された場合は、チェックが完了したものとして扱う前にセットアップの問題を解決します。

## 実装をレビューして検証する

コードが生成されたら、ほかのコードと同様にマージ前にレビューします。コードを確認し、Web サイトを実行して表示を検証しましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。モード表示に **Plan** または **Autopilot** が表示されていないことを確認します。
2. `/diff` を入力し、フィルターリングの実装とテストを確認します。
3. 結果を Issue と計画中に決定した方針と比較します。
4. コードをレビューしたら、<kbd>Esc</kbd> を押して差分表示を終了します。
5. プロジェクトのチェック出力を確認し、失敗があれば Copilot に解決を依頼します。

## 新しい機能を確認する

コードは問題ないように見えますが、実行できますか。前回と同じようにアプリを起動し、Codespaces の転送ポート経由でサイトを開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能になったことを報告したら、**ブラウザーで開く** を選択します。
3. カテゴリフィルター、発行元フィルター、計画で決定した組み合わせを試します。
4. リセットと結果なしの動作が Issue と決定した方針に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## まとめと次のステップ

異なる会話モードを使って機能を作成・レビューしました。このレッスンでは、次の操作を行いました。

- GitHub Issue から新しい Copilot 会話を開始しました。
- Plan モードで要件を定義しました。
- Autopilot モードで新しい機能を実装しました。
- コードをレビューしました。
- 転送されたブラウザーで機能を手動検証しました。

次は、[カスタム インストラクションを使用][next-lesson]して、コードの生成方法をさらに詳しく確認し、文書化された実践に従うことを確認します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
