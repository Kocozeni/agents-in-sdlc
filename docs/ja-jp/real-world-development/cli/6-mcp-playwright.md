---
title: "レッスン 6 - Playwright MCP を使って機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルター機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを作成するだけでなく、データや外部サービスを扱い、Copilot に追加の自動化機能を提供する必要があります。そこで MCP サーバーが役立ちます。MCP サーバーを使用すると、Copilot CLI に組み込まれた機能を超えて、さまざまなツールやサービスを利用できます。

このレッスンでは、次の操作を行います。

- Model Context Protocol（MCP）の概要と、Copilot CLI での使用方法を理解します。
- Playwright MCP サーバーが未設定の場合は追加します。
- エージェントにブラウザーを操作させ、フィルター機能を確認します。

## シナリオ

単体テストとエンドツーエンドテストは重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。Copilot が変更対象の Web サイトをユーザーと同じように操作できるようにし、更新が期待どおりに動作することを確認します。

## Model Context Protocol（MCP）とは

[Model Context Protocol（MCP）][mcp-blog-post] は、AI エージェントが外部ツールやサービスと通信するための仕組みです。MCP を使うと、AI エージェントは外部ツールやサービスとリアルタイムに通信できます。これにより、最新情報へのアクセスや、ユーザーに代わる操作が可能になります。

ツールやリソースには MCP サーバー経由でアクセスします。MCP サーバーは、AI エージェントと外部ツールやサービスの橋渡しをします。各 MCP サーバーは、AI エージェントが利用できるツールとリソースを表します。

代表的な MCP サーバーには、次のものがあります。

- **[GitHub MCP サーバー][github-mcp]**：GitHub リポジトリ、Issue、プル リクエストを管理する API にアクセスできます。
- **[Playwright MCP サーバー][playwright-mcp-server]**：Playwright を使ってブラウザーを自動操作できます。

ほかにも多数の MCP サーバーがあります。GitHub はエコシステム内での発見と貢献を促進するため、[MCP registry][mcp-registry] を提供しています。

> [!CAUTION]
> MCP サーバーは、プロジェクトのほかの依存関係と同じように扱ってください。使用前にソースコードを確認し、発行元を検証し、セキュリティ上の影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーが利用可能になっていない場合は、Copilot がユーザーと同じ方法で Web サイトを操作できるように追加します。

> [!NOTE]
> Playwright MCP が Copilot CLI にすでに設定されている場合は、このセットアップ手順を省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバー タイプが **STDIO** であることを確認し、<kbd>Enter</kbd> を押してから <kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次のコマンドを貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）を押して、新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright を使って機能を確認する

以前は手動で機能を確認しました。ここでは、Copilot で利用可能な Playwright MCP サーバーを使って同じ確認を行います。

1. 次のプロンプトを使用し、Playwright MCP サーバーで機能を検証するよう Copilot に依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常、必要な MCP サーバーを自動的に判断しますが、使用するサーバーを明示しても問題ありません。一貫性を高め、不要なトークンを節約できます。

2. Copilot がブラウザーで実行する確認手順を確認します。
3. レポートを読み、すべてが期待どおり動作することを確認します。

Copilot はサーバーを起動し、Playwright を使って Web サイトを操作してからサーバーを停止し、レポートを提供します。

## まとめと次のステップ

Copilot CLI から Playwright MCP サーバーを使い、実際のブラウザーで機能を確認しました。まとめると、次の操作を行いました。

- Model Context Protocol（MCP）の概要と、Copilot CLI での使用方法を理解しました。
- 未設定の場合は Playwright MCP サーバーを追加しました。
- エージェントにブラウザーを操作させ、フィルター機能を確認しました。

次は、スキルとブラウザー ツールを専門ロールに統合する [QA カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCP の概要と注目される理由][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
