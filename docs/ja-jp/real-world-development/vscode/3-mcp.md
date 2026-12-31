---
title: "演習 3 - Playwright MCP サーバーでフィルター機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：エージェント モード][previous-lesson] · [次のレッスン：カスタム エージェント →][next-lesson]

エージェント モードでフィルター機能を作成しました。PR を作成する前に、ブラウザーで実際に動作することを確認します。**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーを操作させてテストします。

この演習では、次の操作を行います。

- Model Context Protocol（MCP）の概要と、MCP サーバーによる Copilot の拡張方法を学習します。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能を手動テストさせます。
- ブランチを公開してフィルターリング用 PR を作成します。

## Model Context Protocol（MCP）とは

エージェント モードは、エディターの外部にアクセスできることで強力になります。[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、Copilot が外部ツールやサービスと対話するための標準的な方法です。

![エージェント モードとコンテキスト、LLM、MCP サーバーや VS Code 拡張機能から提供されるツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

MCP は、AI エージェントが外部ツールやサービスとリアルタイム通信する方法を提供します。リソースとして最新情報にアクセスし、ツールとしてユーザーに代わって操作できます。

代表的な MCP サーバーは次のとおりです。

- **[GitHub MCP サーバー](https://github.com/github/github-mcp-server)**：リポジトリ、Issue、プル リクエストを管理する API にアクセスできます。
- **[Playwright MCP サーバー][playwright-mcp-server]**：Playwright を使ってブラウザーを自動操作できます。

> [!CAUTION]
> MCP サーバーはほかの依存関係と同じように扱ってください。使用前にソースコードを確認し、発行元を検証し、セキュリティ影響を検討してください。

## MCP 構成を確認する

`.vscode/mcp.json` は、VS Code ワークスペースで利用可能な MCP サーバーを構成します。

1. `.vscode/mcp.json` を開きます。
2. 次の `github` サーバーが設定済みであることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

## Playwright MCP サーバーを追加する

1. `.vscode/mcp.json` に次の `playwright` エントリを追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

`playwright` はローカル サーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は Codespace 内でブラウザー ウィンドウを表示せずに実行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを必要なタイミングで起動します。初回は信頼確認を求められる場合があります。

1. `.vscode/mcp.json` の `playwright` エントリ上の **Start** を選択します。
2. VS Code が信頼確認を求めたら構成を確認し、信頼を選択します。

## フィルター機能をテストする

Playwright MCP サーバーは、Copilot に実ブラウザーを提供します。ページを開き、フィルターを適用し、結果を確認できます。

次のプロンプトを Copilot に送信します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

テストは `http://localhost:4321` のアプリが起動している必要があります。ブラウザーがない場合は、Copilot に `npx playwright install chromium` の実行を依頼します。

## ブランチを公開して PR を作成する

機能が動作することを確認したら、`filtering-vscode` ブランチを公開して PR を作成します。

1. **Source Control** パネルで変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミット メッセージを生成します。
4. **Publish** を選択してブランチをリポジトリへプッシュします。

Copilot Chat を開き、**Agent** を選択して次のプロンプトを送信します。

```plaintext
Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
```

最初に GitHub ツールを使用する場合は認証を求められるため、案内に従います。生成されたリンクで PR を確認します。まだマージしないでください。

## まとめと次のステップ

この演習では、次の操作を行いました。

- MCP の概要と MCP サーバーによる Copilot の拡張方法を学習しました。
- Playwright MCP サーバーをワークスペースに追加しました。
- ブラウザーでフィルター機能を手動テストしました。
- ブランチを公開して PR を作成しました。

次は、[カスタムエージェントを作成][next-lesson]し、アクセシビリティ レビューなどの特定タスクを効率化します。

## リソース

- [MCP の概要][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [GitHub MCP サーバー][github-mcp-server]
- [GitHub MCP レジストリ][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
