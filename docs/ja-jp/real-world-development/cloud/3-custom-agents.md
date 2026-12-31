---
title: "演習 3 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルでエージェントを定義すると、Copilot に特定の instructions、ベスト プラクティス、コーディング パターン、ドメイン固有の知識を与えられます。チームは専門知識を再利用可能なエージェントとして定義できます。たとえば、[WCAG][wcag]への準拠を強制するアクセシビリティ エージェント、セキュリティ コーディングを実施するセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントです。

カスタム エージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門知識、instructions を定義する Markdown プロンプトがあります。

### カスタム エージェントとエージェント スキルの比較

カスタム エージェントと[エージェント スキル][agent-skills-concept]は、どちらも主に Markdown ファイルで定義し、AI に操作方法を指示します。役割を分けるなら、**カスタム エージェント**は作業者、**スキル**はツールです。

カスタム エージェントには独自のコンテキスト ウィンドウがあり、作業の一環としてスキルやほかのエージェントを調整できます。このラボでは、アクセシビリティ カスタム エージェントがアクセシビリティ ガイドラインに照らしてサイトを確認・更新します。その作業で、PR ワークフロー スキルやテストを実行・管理するスキルを呼び出すことがあります。

> [!NOTE]
> カスタム エージェントの作成方法に唯一の正解はありません。AI と同様、環境とシナリオに合うものをテストと反復で見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタム エージェントでは、次の内容を確認します。

- カスタム エージェントの定義方法。
- カスタム エージェントへのタスク割り当て。

## シナリオ

Tailspin Toys は、視覚的能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにすることに取り組んでいます。最近のユーザー フィードバックによると、テキストと背景のコントラストが不十分なため、現在のダーク テーマを読みづらいと感じるユーザーがいます。このアクセシビリティ上の懸念に対処するため、デザイン チームはユーザーがオン・オフを切り替えられるハイ コントラスト モードの実装を依頼しました。

アクセシビリティは重要な要件なので、できるだけ迅速に実装する必要があります。カスタム エージェントを使用して機能を生成します。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ用のカスタム エージェントがすでに作成されています。内容を確認し、Copilot の誘導方法を理解しましょう。

1. Codespace に戻り、アクセシビリティ カスタムエージェント ファイルを確認します。
2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` フィールドを含む YAML frontmatter に注目します。

> [!CAUTION]
> カスタム エージェントでは、`name` と `description` を含む frontmatter が必須です。

4. 次のセクションを確認します。
   - アクセシブルな Web サイトのコード生成時に守る責任。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と誤り。

## Issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントを操作するための中心的な場所です。Copilot cloud agent にタスクを割り当て、タスクを監視し、作業をリダイレクトして追加のガイダンスを提供できます。まず、ハイ コントラスト モードの作成タスクを Copilot に割り当てます。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Add high contrast mode to website` に設定します。
6. **Description** を次のように設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選択します。
9. カスタム エージェント一覧から **Accessibility agent** を選択します。

    ![カスタム エージェントとアクセシビリティが強調表示された cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを実行します。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた専門 AI アシスタントである GitHub Copilot の[カスタム エージェント][custom-agents]を確認しました。カスタム エージェントを使用すると、チームの専門知識と標準を再利用可能なエージェントとして定義し、特定の作業をより効果的に実行させられます。

確認した内容は次のとおりです。

- カスタム エージェントの定義方法。
- カスタム エージェントへのタスク割り当て。

Copilot がハイ コントラスト モードの実装を進めている間、mission control から[エージェント セッションの監視と誘導][next-lesson]に進みます。

## リソース

- [カスタム エージェントについて][custom-agents]
- [Organization でカスタム エージェントを使用する準備][org-custom-agents]
- [Enterprise でカスタム エージェントを使用する準備][enterprise-custom-agents]

---

| [← 前のレッスン：GitHub Copilot cloud agent][previous-lesson] | [次のレッスン：エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
