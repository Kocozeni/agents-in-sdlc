---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使うと、GitHub Copilot がクラウド上で非同期に作業できます。GitHub 上で作業を割り当てると、cloud agent がバックグラウンドでリポジトリを調査して変更を加え、プル リクエストを作成します。その間、別の作業に集中できます。

この演習では、cloud agent が従うカスタム インストラクションを追加し、GitHub Issue を割り当てて実装させます。カスタム エージェントで作業方針を調整し、エージェント ダッシュボードでセッションを監視・操作して、最後に生成されたプル リクエストをレビューし、結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム インストラクション][ex1] | コンテキスト | cloud agent が従うカスタム インストラクションを追加します |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当てます |
| [3. カスタム エージェント][ex3] | 専門エージェント | カスタム エージェントを確認して使用します |
| [4. エージェントの管理][ex4] | 監視 | エージェント セッションを監視して操作します |
| [5.反復改善][ex5] | レビュー | PR をレビューし、Copilot の作業を反復改善して次のステップを選びます |

## 前提条件

このワークショップに参加する前に、次の準備ができていることを確認してください。

- [ ] GitHub アカウントで、有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを利用している
- [ ] 自分のアカウントまたは Organization で Copilot cloud agent が有効になっている

> [!TIP]
> 有料プランを利用していませんか。認証済みの学生は、[GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれます。そのため、このワークショップのすべてを完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agent は、**Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free を除くすべてのプランで利用できます。Copilot Business または Enterprise の場合、Organization の管理者が有効化する必要があります。

> [!NOTE]
> このワークショップでは MCP を取り上げません。Copilot で MCP サーバーを使用する方法については、[CLI ワークショップ](../cli/) または [VS Code ワークショップ](../vscode/) を参照してください。

## はじめに

**[演習 0：前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
