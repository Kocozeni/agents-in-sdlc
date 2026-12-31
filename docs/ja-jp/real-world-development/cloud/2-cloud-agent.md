---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン：カスタム インストラクション][previous-lesson] |
|:--|

組織には、解決されていないセキュリティ問題、更新が必要なレガシーコード、実装する時間がないため滞っている機能要求など、技術的負債が存在します。GitHub Copilot の cloud agent は、コード更新や機能追加などのタスクを自律的に実行できます。完了すると、人間の開発者がレビューするドラフト PR を作成します。

Copilot cloud agent では、次の内容を確認します。

- コード生成用環境のカスタマイズ。
- 操作を安全に実行すること。
- 明確にスコープを定義した Issue の重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には解決すべき技術的負債があります。最初のバージョンを作成したコントラクターがドキュメントを適切な状態にしておらず、ドキュメントがほぼ存在しません。まず、すべてのエクスポート関数に TSDoc コメントを追加します。

また、デザイン チームはゲームの発見体験を改善したいと考えています。各ゲームの詳細ページに、同じカテゴリの関連ゲームを表示し、ユーザーがほかのゲームを確認できるようにします。現時点では、ポリッシュされた実装ではなく、UX の受け入れテストに使える状態を目指します。

これらは優先度が低くなりがちなタスクなので、Copilot cloud agent に割り当てる適切な例です。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)と、Copilot は進捗を追跡するドラフト PR を作成し、環境をセットアップして作業を開始します。セッションは実行中でも完了後でも確認できます。提案された解決策をレビューする準備ができると、PR で通知されます。

## タスクを適切にスコープすることの重要性

GitHub Copilot に魔法はありません。思考を省略できるわけではありません。複雑な操作もレイヤーを分解すると複雑です。[cloud agent のタスク スコープのベスト プラクティス][cloud-agent-best-practices]に従ってください。AI ペア プログラマーとして扱い、段階的に作業し、学習、試行、調整を行います。

## このリポジトリのカスタム インストラクション

前の演習でカスタム インストラクションの概要を確認しました。まだ取り組んでいない場合は、リポジトリに含まれる instruction ファイルを読み取り専用で確認し、その影響を後で確認できるようにします。

- `.github/copilot-instructions.md`：**Code standards** セクションで、TypeScript の規約と TSDoc コメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md`：テストファイルへ適用する `applyTo` frontmatter を確認します。

`Code lacks documentation` Issue を次のセクションで cloud agent に割り当てたら、生成された PR に TSDoc コメント、TypeScript の規約、コメントヘッダーが含まれるか確認します。

## Copilot cloud agent 用の開発環境をセットアップする

コード作成には、特定の環境とセットアップ スクリプトが必要です。Copilot にタスクを割り当てる場合も同じです。

Cloud agent は作業環境に [GitHub Actions][github-actions] を使用します。[特別なセットアップ ワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に設定し、作業開始前に実行できます。Node.js、プロジェクト依存関係、エンドツーエンド テスト用ブラウザー バイナリ、移行済みの SQLite データベースを利用できる環境を構成します。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

このワークフローは、Copilot が PR の作業を開始する前に GitHub Actions で実行されます。`workflow_dispatch` により、**Actions** タブから手動実行してテストできます。

## ドキュメントを追加する

ドキュメントの重要性は理解されていますが、プロジェクトでは古い情報しかない場合やドキュメント自体が存在しない場合があります。これは未解決になりがちな技術的負債で、生産性を下げ、保守や開発者の参加を難しくします。Copilot はドキュメント作成に適しているため、この Issue を cloud agent に割り当てます。

1. 新しいブラウザー タブで GitHub.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** を `Code lacks documentation` に設定します。
6. **Description** を次のように設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択します。
8. 右側の **Assign to Copilot** を選択します。

  ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot 割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを開き、生成された PR を確認します。
11. 数分待ち、Copilot が作成した todo リストを確認します。
12. **View session** を選択し、Copilot がリポジトリを調査し、計画を決定し、コードを作成する様子を確認します。

> [!CAUTION]
> セッション表示を確認するにはページを更新する必要がある場合があります。

## ゲーム詳細ページに関連ゲーム セクションを追加する

Cloud agent の利点は、作業を分割できることです。デザイン チーム向けの関連ゲーム セクションは、Copilot cloud agent に依頼します。

1. リポジトリに戻ります。
2. **Issues** タブを開き、**New issue** を選択します。
3. **Blank issue** を選択します。
4. **Title** を `Show related games on the game details page` に設定します。
5. **Description** を次のように設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

6. **Create** を選択し、右側の **Assign to Copilot** で割り当てます。

  ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

Copilot が作業を開始します。完了後にレビューします。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]を確認しました。cloud agent を使うと、非同期で Issue を処理させられます。技術的負債の解消、新機能の作成、フレームワーク移行の支援に利用できます。

- コード生成用環境のカスタマイズ。
- 操作の安全性。
- 明確な Issue スコープ。
- Issue の割り当て。

次は、カスタムエージェントの作成と使用に進みます。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前の演習で確認したカスタム instructions を利用できます。

## リソース

- [Copilot cloud agentについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン：カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
