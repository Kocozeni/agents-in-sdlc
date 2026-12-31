---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app を使って Pages ワークフローを構成し、プル リクエストを確認して公開された Space Quiz を検証します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開します。Copilot がワークフローの準備とデプロイを支援しますが、変更の確認と公開サイトの動作確認は利用者が行います。

このレッスンでは、次の操作を行います。

- Copilot に GitHub Pages デプロイの構成を依頼します。
- マージ前にワークフローとプル リクエストを確認します。
- デプロイを追跡し、公開されたサイトを確認します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、簡単に試せる公開方法が必要です。GitHub Pages を使って単一ファイルのサイトを公開すると、サーバーやランタイム依存関係を追加せずに公開 URL で利用できます。

## デプロイを準備するよう Copilot に依頼する

> [!WARNING]
> プル リクエストの作成はコードのコミットとプッシュを伴う場合があります。承認設定と対象リポジトリを確認してからプロンプトを送信してください。**すべて承認**を設定している場合、別の確認プロンプトは表示されない可能性があります。

`space-quiz` の Copilot app セッションで次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプル リクエストを確認する

1. README はリポジトリに存在しない場合だけ追加されることを確認します。
2. ビルド、デプロイ手順、トリガー、権限を含む PR の変更を確認します。
3. ワークフローがマージされていない PR ではなく、既定ブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新された差分を確認します。マージを承認する前に必要な PR チェックが成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済み PR のマージ、リポジトリの Pages 設定変更、サイト公開をエージェントに承認します。確認とレビューを完了し、リポジトリと PR を確認してから送信してください。

`<PR_NUMBER>` をレビューした PR 番号に置き換えて、別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三段階の図：マージされた space-quiz PR、Build website、Upload artifact、Deploy to Pages のステップを含む成功した GitHub Actions Deploy website 実行、ライブの Space Quiz（yourname.github.io/space-quiz/）](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化や PR のマージを実行できない場合は、提供された手順に従ってください。デプロイが成功し、ライブサイトが読み込まれるまでタスクは完了したものとして扱わないでください。

## まとめと次のステップ

Space Quiz をライブサイトとして公開し、エージェントの報告だけでなく実際にデプロイを確認しました。[レッスン 13：振り返りと次のステップ][next-lesson]に進んでください。

[next-lesson]: ../13-review/
