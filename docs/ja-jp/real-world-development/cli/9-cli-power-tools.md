---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュ コマンド"
description: "コンテキスト管理、モデル選択、セッション共有、オプションのクラウド委任に使うスラッシュ コマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様に、GitHub Copilot CLI には操作用のスラッシュ コマンドが多数用意されています。これらのコマンドは高度な機能、内部情報、追加の設定オプションを公開します。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` を使用しました。ここでは、ほかに便利なコマンドをいくつか確認します。

このレッスンでは、次の操作を行います。

- `/context` と `/compact` を使って、Copilot の会話コンテキスト管理を確認します。
- `/model` を使って利用可能なモデルを確認します。
- `/share` によるセッションのエクスポートまたは共有方法を学習します。
- 並列作業、worktree、cloud agent への委任に使用できるオプションコマンドを確認します。

## シナリオ

CLI ワークフローの中心的な作業を完了しました。ここでは、コンテキスト管理、モデル切り替え、セッション共有、[Copilot cloud agent][about-cloud-agent]へのオプション委任など、追加の機能を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルの最大コンテキスト ウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動圧縮します。スラッシュ コマンドを使って、コンテキストを確認したり、自分で圧縮したりできます。

1. Codespace に戻り、まだ開いていない場合はリポジトリ ルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム instructions、ツール、メッセージ、空き領域によるコンテキストの分割を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を入力して結果を比較します。会話がすでに短い場合は大きな変化がないことがあります。

> [!NOTE]
> Copilot CLI は、コンテキスト ウィンドウがいっぱいになると自動的に圧縮します。タイミングを選びたい場合は `/compact` を使用します。無関係なタスクに切り替えて新しい会話を開始する場合は、`/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野と使用感が異なります。Copilot CLI を使うと、利用可能なモデルを一覧表示し、使用するモデルを選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを保持するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学習内容を共有すると、AI ツールの使い方を改善できます。`/share` コマンドは、セッションを Markdown または HTML ファイルにエクスポートし、共有リンクを作成し、GitHub gist として公開できます。

1. `/help` を入力し、インストール済みバージョンの `/share` オプションを確認します。
2. セッションを共有する場合は、ローカル Markdown エクスポートの `/share file` など、目的に合う保存先を選択します。
3. 誰かに送信または公開する前に、エクスポート内容を確認します。セッション エクスポートには、プロンプト、回答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容は公開しないでください。

## オプション：スケールアウトまたは委任

ワークショップの中心的な内容は完了です。Copilot CLI は、大規模タスク向けのコマンドも提供します。

- `/fleet` は、独立したサブタスクをサブエージェントに分割し、並列実行できます。
- `/worktree` は、別タスク用の隔離された Git worktree を作成できます。
- `/delegate` は、タスクを Copilot cloud agent に送信します。cloud agent は非同期で作業し、プル リクエストを作成する場合があります。

これらのコマンドは追加の worktree またはリモート作業を作成する可能性があるため任意です。試す前に、スコープが明確な新しいタスクを開始し、通常のワークフローで結果を確認してください。非同期エージェント作業をさらに詳しく確認する場合は、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI のスラッシュ コマンドを使うと、設定、セッション共有、内部の動作確認ができます。このレッスンでは、次の操作を行いました。

- `/context` と `/compact` を使って、Copilot の会話コンテキスト管理を確認しました。
- `/model` を使って利用可能なモデルを確認しました。
- `/share` によるセッションのエクスポートまたは共有方法を学習しました。
- 並列作業、worktree、cloud agent への委任に使用できるオプションコマンドを確認しました。

Copilot CLI にはほかにも多くのスラッシュ コマンドがあります。最後に、[学習内容を振り返り][next-lesson]、学習を続けるための次のステップを確認しましょう。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agentについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
