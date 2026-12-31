---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使用すると、特定タスクや領域に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルで定義し、Copilot に instructions、ベスト プラクティス、コーディング パターン、ドメイン知識を与えられます。チームはアクセシビリティ、セキュリティ、テストなどの専門知識を再利用可能なエージェントとして定義できます。

カスタム エージェントは `.github/agents` またはグローバルな `~/.copilot/agents` の Markdown ファイルで定義します。各ファイルには `name` と `description` を含む YAML frontmatter と、動作を定義する Markdown プロンプトがあります。

> [!NOTE]
> カスタム エージェントの作成方法に唯一の正解はありません。環境とシナリオに合う方法をテストと反復で見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的能力や好みにかかわらず、すべてのユーザーがサイトを利用できるようにします。ユーザー フィードバックによると、テキストと背景のコントラストが不十分なため、ダーク テーマを読みづらいという声がありました。デザイン チームは、ユーザーがオン・オフできるハイ コントラスト モードの実装を依頼しました。

この演習では、次の操作を行います。

- 既存のアクセシビリティ カスタムエージェントを確認します。
- Copilot Chat のアクセシビリティ エージェントでハイ コントラスト モードを実装します。

## アクセシビリティ カスタム エージェントを確認する

1. `main` から新しいアクセシビリティ用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには `name` と `description` が必須です。

4. コード生成時の責任、ベスト プラクティス、HTML/CSS/JavaScript の例、よくある誤りを確認します。

## Copilot Chat でカスタム エージェントを使用する

VS Code のエージェント ドロップダウンには、`.github/agents` に定義されたカスタム エージェントが表示されます。

1. Chat のエージェント ドロップダウンで **Agent** を選択します。
2. ドロップダウンを開き、**Accessibility agent** を選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot がコードベースを調査し、変更案を提示してファイルを編集します。
5. **Files changed** インジケーターで変更されたファイルを確認します。

> [!NOTE]
> 作業には数分かかる場合があります。Astro コンポーネント、CSS、関連テストを編集します。

次の演習で、この進行中の作業を確認・誘導します。

## まとめと次のステップ

このレッスンでは、特定タスクや領域に特化した [カスタム エージェント][custom-agents]を確認しました。

- カスタム エージェントの定義方法。
- Copilot Chat エージェント モードでカスタム エージェントを使用する方法。

次は、[エージェントの作業を監視・誘導][next-lesson]し、ライト モード切り替えを追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE にカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェント構成][custom-agents-config]

---

| [← 前のレッスン：Playwright MCP サーバーでフィルター機能をテストする][previous-lesson] | [次のレッスン：エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
