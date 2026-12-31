---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン：カスタム エージェント][previous-lesson] |
|:--|

Copilot をエージェント モードで実行すると、コードベースを調査し、変更案を提示し、ファイルを編集し、コマンドを実行します。VS Code の Copilot Chat では、ツール呼び出しとファイル編集をリアルタイムで確認できます。各差分を確認し、変更を個別に受け入れたり却下したり、フォローアップ プロンプトで作業を誘導できます。

この演習では、次の操作を行います。

- アクセシビリティ エージェントの作業をリアルタイムで監視します。
- 提案されたファイル編集を確認して受け入れます。
- セッション中にライト モード切り替えの追加を依頼します。

## シナリオ

[演習 4][previous-lesson]で使用したアクセシビリティ カスタムエージェントはハイ コントラスト モードを実装しています。作業中にデザイン チームが、既定テーマが暗すぎるユーザー向けにライト モード切り替えも欲しいという追加依頼を出しました。新しい会話ではなく、既存セッションを使って作業を拡張します。

## Copilot の進捗を監視する

Copilot Chat ビューには、エージェントが調査したファイル、実行したコマンド、提案した編集が表示されます。

1. 演習 4 の Copilot Chat ビューに戻ります。
2. エージェントが作業する間、チャットをスクロールしてツール呼び出しを確認します。
3. ファイル編集が提案されたら差分を確認します。
    - **Keep** を選択して変更を受け入れます。
    - **Undo** を選択して変更を取り消し、エージェントに再試行させます。
4. **Files changed** インジケーターでセッション中に変更されたファイル一覧を確認します。

> [!NOTE]
> ターミナル コマンドなどのツールで許可が必要な場合、エージェントは **Allow** プロンプトを表示します。問題がないコマンドだけ承認してください。

5. ハイ コントラスト モードの実装が完了するまで待ちます。

## エージェントにライト モードの追加を依頼する

ハイ コントラスト モードを実装したら、同じ会話を続けてライト モード切り替えを追加します。

1. Copilot Chat 入力欄に次のフォローアップ プロンプトを送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. エージェントは既存のコンテキストを維持し、変更を調査してライト モードの追加を提案します。
3. 新しい編集を確認し、**Keep** または **Undo** を選択します。
4. 方針が合わない場合は、チャット入力欄の **Stop** ボタンで停止し、修正内容を明確にしたフォローアップ メッセージを送信します。

## 作業セットを確認する

コミット前に、エージェントが変更したファイルを確認します。

1. VS Code の **Source Control** ビューを開きます。
2. 変更された Astro コンポーネント、スタイル、関連テストを確認します。
3. ARIA 属性、キーボード ナビゲーション、セマンティック HTML、ローカルストレージによる設定保持を確認します。
4. 問題がなければ、Source Control パネルからステージしてコミットします。

## まとめと次のステップ

Copilot Chat エージェント モードを使って進行中のセッションを監視・誘導し、各ファイル編集を確認し、フォローアップ プロンプトで作業を拡張しました。

このレッスンでは、次の内容を確認しました。

- エージェントの作業をリアルタイムで監視する方法。
- 個別のファイル編集を受け入れたり却下したりする方法。
- フォローアップ プロンプトでセッションを誘導する方法。

[次のレッスン][next-lesson]では、アクセシビリティ作業を PR として公開し、変更を確認します。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [エージェント モードの使用][agent-mode]

---

| [← 前のレッスン：カスタム エージェント][previous-lesson] | [次のレッスン：Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
