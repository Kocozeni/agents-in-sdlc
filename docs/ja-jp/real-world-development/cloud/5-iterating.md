---
title: "演習 5：GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン：エージェントの管理][previous-lesson] |
|:--|

## 作業を確認する

このラボでは、ユーザー エクスペリエンスの改善と機能追加に関する複数のタスクで GitHub Copilot を使用しました。Copilot にコードへのドキュメント追加、デザイン チームが反復できる関連ゲーム機能の構築、ハイ コントラスト モードとライト モード切り替えを含むアクセシビリティ機能の実装を依頼しました。チームへのレビューを有効にする前に、コード変更を確認し、必要に応じてフィードバックを Copilot に提供して改善します。

### シナリオ

生成 AI が加わっても、ソフトウェア設計と DevOps の基礎は変わりません。生成されたコードは常に確認し、通常の DevOps プロセスを実行する必要があります。ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全性を確保するための制約があります。

- Copilot にリポジトリへの読み取り権限が与えられ、コードに使用するブランチへの書き込み権限だけが与えられます。
- cloud agent は GitHub Actions 内で実行され、作業用の独立した一時環境が作成されます。
- GitHub Actions ワークフローは実行前に人間の承認が必要です。
- [外部リソースへのアクセスは既定で制限][agent-firewall]され、MCP サーバーも対象になります。

## 生成されたドキュメントを確認する

最初に、GitHub Copilot cloud agent が生成したドキュメント追加のプル リクエスト（PR）を確認します。

> [!NOTE]
> PR を確認すると、Copilot がファイアウォールでブロックされたという警告が表示される場合があります。これは既定で外部リソースへのアクセスが制限されるため想定される動作です。必要に応じて[cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** を選択します。
3. **Add missing documentation** または類似のタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** が付いています。完了するまで数分待ちます。

4. **Files changed** タブを選択し、変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成された TSDoc コメントやその他のドキュメントを含む更新コードを確認します。
6. 更新内容を確認したら、**Conversation** タブに戻り、下までスクロールします。
7. ワークフローが承認待ちになっている場合があります。
8. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. チェック セクションでワークフローがキューに入ります。問題がなければ、単一の Astro アプリのプロジェクト チェックが成功します。

## GitHub Copilot に変更を依頼する

Copilot と PR 上でやり取りし、コメントを通じて変更を依頼できます。チーム メンバーと同じように、PR またはコードの行にコメントで **@copilot** をタグ付けできます。Copilot はコメントを検出し、新しいセッションを開始します。

- 各コード ファイルの先頭に目的を簡潔に説明するコメントヘッダーを追加する。
- TypeScript ファイルと Astro ファイルに TSDoc コメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. 上記のアイデアまたはほかの提案を使い、生成されたドキュメントへの変更を依頼します。
2. **View Session** を選択し、Copilot の作業を確認します。
3. 更新後の新しいコミットを確認し、**Files changed** タブで変更を確認します。

満足するまで反復できます。満足したら、PR を Draft から Ready に変換し、`main` ブランチへマージします。

![PR をレビュー準備完了に変換する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能を確認する

ゲーム詳細ページに関連ゲームを表示する Issue を解決するため、Copilot が生成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** または類似タイトルの PR を開きます。
4. **Files changed** タブで生成されたコードを確認します。
5. 問題がなければ、**Conversation** タブに戻り、承認待ちのワークフローがあるか確認します。
6. 必要に応じて **Approve and run workflows** を選択します。
7. Codespace を使う場合は、Copilot が作成したブランチをチェックアウトし、関連ゲーム機能を手動でテストできます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

## アクセシビリティ機能を確認する

アクセシビリティ カスタムエージェントを使って実装された機能を確認します。この PR には、演習 3 のハイ コントラスト モードと、演習 4 でリクエストしたライト モードの両方が含まれるはずです。

1. リポジトリに戻り、**Pull Requests** タブを開きます。
2. **Add high contrast mode to website** または類似タイトルの PR を選択します。
3. **Files changed** タブで生成されたコードを確認し、次の点に注目します。
   - モード切り替えの UI コンポーネント。
   - ユーザー設定を保持するローカルストレージ。
   - ハイ コントラスト モードとライト モードの CSS/スタイル変更。
   - アクセシビリティ属性（ARIA ラベル、キーボード ナビゲーションなど）。
   - モード切り替えを管理する JavaScript/TypeScript コード。
4. 問題がなければワークフローを承認し、チェックが成功することを確認します。
5. Codespace のブランチでハイ コントラスト モードとライト モードを手動テストし、ページ再読み込み後も設定が保持されることを確認します。

アクセシビリティ上の懸念がある場合は、前の PR と同様にコメントで **@copilot** をタグ付けして更新を依頼できます。

## オプション演習：委任を続ける

cloud agent は、実際のバックログ項目を委任して別の作業に集中できる場合に最も効果的です。リポジトリに Issue をいくつか作成し、Copilot に割り当ててみてください。

- ゲーム詳細ページに支援者向けの関心登録フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ワークショップを完了しました。これらのレッスンで次の操作を行いました。

- リポジトリのカスタム instruction ファイルを確認し、cloud agent の出力への影響を確認しました。
- Issue を Copilot cloud agent に割り当て、環境セットアップ、計画、非同期実行を確認しました。
- アクセシビリティ用カスタムエージェントを作成して使用し、ハイ コントラスト モードとライト モード切り替えを追加しました。
- Copilot エージェント ページを Mission control として使用し、アクセシビリティ セッションを監視・誘導しました。
- cloud agent の PR を確認・反復し、**@copilot** をタグ付けして変更を依頼し、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent ワークショップを完了しました。ほかのワークショップと組み合わせると、この演習で学んだ内容を発展させられます。

- 🖥️ **[VS Code ワークショップ](../../vscode/)** — IDE から Copilot Chat のエージェント モードと MCP 統合を確認します。
- 💻 **[CLI ワークショップ](../../cli/)** — Plan モード、Autopilot モード、エージェント スキル、QA エージェント、Playwright MCP、Agent Merge を使って変更を実行します。

自分のリポジトリで次のアイデアを試してください。

- リファクタリングやテスト カバレッジの Issue を cloud agent に割り当てる。
- 別の領域用のカスタムエージェントを作成する。
- 異なるスタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent ファイアウォールの構成][agent-firewall]

---

| [← 前のレッスン：エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
