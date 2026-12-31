---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー エクスペリエンスの改善と機能追加という3つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、これらのタスクを監視できることも重要です。

GitHub.com の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理できるツールが多数用意されています。この Mission control では、オープンなプル リクエスト（PR）があるすべてのエージェント タスクを確認できます。実行された操作を確認し、進行中のセッションを誘導できます。

このレッスンでは、次の操作を行います。

- エージェント ページで cloud agent のタスクを監視します。
- 実行中のセッションを誘導し、追加機能を依頼します。

## シナリオ

ハイ コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加するとよいと判断しました。サイトのスタイル更新と切り替え機能の追加がすでに進行中なので、機能をまとめるのが合理的です。エージェントの作業を誘導し、ハイ コントラストに加えてライト モードも追加させます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てられたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot エージェント ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスク一覧を確認します。割り当てたタスクが表示されます。たとえば次のものです。
    - コードベースのドキュメント更新。
    - ゲーム変更用 API の生成。
    - Web サイトへのハイ コントラスト モードの追加。
3. 実行中のタスクを1つ選択し、Copilot が実行した操作を確認します。次のような内容があります。
    - リポジトリからコードをチェックアウト。
    - Copilot 用の環境を作成。
    - MCP サーバーをセットアップ。
    - 割り当てられたタスクを完了するための各手順を実行。

> [!NOTE]
> 表示される正確な手順は、Copilot の作業状態と実行方法によって異なります。

4. 右側に表示されるプル リクエスト（PR）ペインにも注目します。監視に必要な PR と変更ファイルを確認できます。

## cloud agent を誘導する

アクティブなタスクを確認できたので、ハイ コントラスト モードの作業中にライト モード切り替えの追加を Copilot に依頼しましょう。

1. ハイ コントラスト モードの追加に関するセッションを選択します。タイトルは Copilot が使用する名前と現在の作業状態によって異なります。

    ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業を開始したことが表示されるまで数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Steer active session while Copilot is working ダイアログを示す cloud agent タスク画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業フローに反映する様子を確認します。

## Copilot に作業を任せる

前と同じように、Copilot が更新されたタスクを実行します。メッセージを送信した時点で取り組んでいた手順が完了した後、新しい依頼を作業フローに組み込みます。

数分かかる場合があるため、ここまで学習・確認した内容を振り返る良いタイミングです。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視・誘導するための中心的なハブである Copilot エージェント ページを確認しました。この Mission control を使うと、すべてのアクティブおよび完了済みタスクを追跡し、実行中の作業を確認し、進行中のタスクのスコープ変更や追加ガイダンスを指示できます。

確認した内容は次のとおりです。

- Mission control とエージェント ページで cloud agent のタスクを監視しました。
- 実行中のセッションを誘導し、追加機能を依頼しました。

Copilot がアクセシビリティ機能の作業を完了したら、[Copilot が作成したプル リクエストの反復改善][next-lesson]に進みます。

## リソース

- [Copilot エージェント ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン：カスタム エージェント][previous-lesson] | [次のレッスン：Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
