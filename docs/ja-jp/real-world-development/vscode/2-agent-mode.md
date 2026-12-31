---
title: "演習 2 - Copilot エージェント モードで新しい機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの小さな更新でも、複数ファイルの変更、テスト実行、デバッグ、見落としたファイルの修正などが必要になります。Copilot エージェント モードは、IDE 内で自律的に作業できます。プロジェクト構造を調査し、必要な更新を行い、テストを実行し、発見した問題を修正します。

> [!NOTE]
> エージェント モードは IDE 内で実行され、迅速なフィードバックと対話を提供します。cloud agent は Issue と PR を通じて非同期に作業するチーム メンバーとして動作します。

この演習では、次の内容を学習します。

- Copilot エージェント モードがプロジェクトを調査し、関連ファイルを特定して連携変更を行う仕組み。
- UI とデータ層にわたる新機能の実装。
- マージ前の変更とテストのレビュー。

## シナリオ

ゲーム数が増えるため、ユーザーがカテゴリと発行元でフィルターできるようにします。前の演習で発行元ヘルパーを追加したため、Copilot エージェント モードで残りのデータ層、UI、テスト作業を完了します。

## Tailspin Toys Web サイトを実行する

変更前に、現在のサイトを確認します。サイトは Board Game のクラウドファンディング プラットフォームです。Astro はビルド時に静的 HTML を生成し、ページの frontmatter から Drizzle ORM を使ってローカル SQLite データベースを直接照会します。

1. Codespace に戻り、`main` にいることを確認します。
2. 新しいターミナルを開き、フィルターリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. 開発サーバーを起動します。

   ```bash
   npm run dev
   ```

4. ターミナルの `http://localhost:4321` を選択して Web サイトを開きます。Codespace では HTTPS の転送 URL にリダイレクトされます。

## Copilot のバックログを確認する

> [!TIP]
> Copilot Chat パネルを開き、**New Chat** を選択します。

1. Chat のエージェント ドロップダウンで **Agent** を選択します。
2. モデル一覧から **Claude Sonnet 4.5** を選択します。

> [!NOTE]
> LLM は確率的なので、提案はワークショップの例と異なる場合があります。

3. 次のプロンプトを送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. コマンド実行の確認を求められたら **Continue** を選択します。
5. 生成された Issue 一覧と優先順位を確認します。

## instructions ファイルを確認する

エージェントにコード生成を依頼する前に、UI instruction ファイルを確認します。このファイルには、サイトへの機能追加方法に関するコンテキストがあります。

1. `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャ、コンポーネント設計、テスト、アクセシビリティに関するガイダンスを確認します。
3. Astro、Tailwind CSS、Drizzle 用の instruction ファイルへのリンクを確認します。

## フィルターリング機能を実装する

フィルターリングの完了には、少なくとも次の3つの更新が必要です。

- データ層のフィルターリングロジックを追加または改善する。
- フィルターリング動作のテストを追加または更新する。
- ゲーム一覧ページにフィルターリング UI を追加する。

すべてのテストが成功する必要があります。

1. Chat ビューで **Add Context**、**Instructions**、**ui** を選択します。
2. **Agent** と **Claude Sonnet 4.5** が選択されていることを確認します。
3. 次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Copilot がプロジェクトを調査し、データ層、UI、テストを特定して変更を加え、テストを実行します。
5. テスト実行の確認で **Continue** を選択します。
6. テストの失敗があれば Copilot は修正を反復します。
7. ブラウザーでフィルターリング機能を確認します。
8. 問題がなければ、Copilot Chat の **Keep** を選択します。

> [!CAUTION]
> AI が生成したコードは必ずレビューしてください。

## まとめと次のステップ

GitHub Copilot エージェント モードを使って、Tailspin Toys に新しい機能を追加しました。

- UI とデータ層にわたる機能を実装できました。
- プロジェクトを調査し、関連ファイルを特定して連携変更を行いました。
- マージ前に変更とテストを確認しました。

次は、[Playwright MCP サーバーでフィルター機能をテスト][next-lesson]し、PR を作成します。

## リソース

- [Ask、Edit、Agent モードの違い][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
