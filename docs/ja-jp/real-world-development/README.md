---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成されたアプリケーション、共有バックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を確認します。変更の計画、コード作成、動作テスト、プル リクエストのレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

あなたは、開発者向けテーマのボードゲームをクラウドファンディングで提供する架空の企業 Tailspin Toys の新しい開発者です。チームのバックログは GitHub Issue として登録済みで、フィルターリングやページネーションなどの機能追加に加えて、アクセシビリティやコーディング標準などの品質改善に取り組めます。

## 環境を選択する

GitHub Copilot は作業環境に合わせて利用できます。作り方に合う環境を選択してください。各ワークショップは独自のセットアップから始まり、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント アシスタントを使用します。Plan モード、Autopilot モード、instructions、スキル、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュ コマンドを使用します。

### [GitHub Copilot app][app]

並列エージェント セッションを実行し、セッション モードを切り替え、キャンバスで共同作業し、デスクトップ アプリで GitHub Issue とプル リクエストを管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、作業を誘導し、進捗を監視して、作成されたプル リクエストを確認します。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れることなく、Copilot Chat エージェント モード、MCP サーバー、カスタムエージェントを使います。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
