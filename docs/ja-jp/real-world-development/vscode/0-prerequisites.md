---
title: "演習 0：前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、環境を準備します。Tailspin Toys リポジトリのコピーを作成し、作業用の [Codespace][codespaces] を起動して、エディターで GitHub Copilot Chat が動作することを確認します。

## ラボ用リポジトリをセットアップする

[テンプレート][template-repository]からリポジトリのインスタンスを作成し、自分用のコピーを作成します。

1. 新しいブラウザー ウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボ用リポジトリ ページで **Use this template** を選択し、**Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの場合はメンターの手順に従います。それ以外の場合は、GitHub Copilot にアクセスできる Organization にリポジトリを作成します。

    ![リポジトリ テンプレートの設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリ パス（**organization-or-user-name/repository-name**）をメモします。

> [!NOTE]
> **バックログは準備済みです**
>
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログも自動作成されます。ワークショップではこの Issue を使用します。

## Codespace を作成する

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブを選択し、**+** を選択して新しい Codespace を作成します。

    ![新しい Codespace を作成する](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかります。

> [!CAUTION]
> 今後の演習でこの Codespace を使用します。ブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev コンテナー][dev-containers]で実行できます。ローカルで実行する場合は、リポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat とエージェント モードを使用する

GitHub Copilot Chat エージェント モードを使用するには、GitHub Copilot Chat 拡張機能が必要です。Codespace では通常、インストール済みです。

> [!TIP]
> 拡張機能がない場合は、[Visual Studio Code Marketplace][copilot-chat-extension]からインストールするか、拡張機能ビューで **GitHub Copilot Chat** を検索して **Install** を選択します。

1. Codespace に戻ります。
2. Copilot Chat がエディターの右側に表示されない場合は、Codespace 上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウに「Hello world」などを入力し、Enter を押します。
4. 認証が必要な場合は、GitHub アカウントへのサインイン手順に従います。

    ![Copilot Chat 認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

## まとめ

ラボ用リポジトリのコピーと Codespace を作成し、コード作成で使用できる状態にしました。

## 次のステップ

[演習 1 - カスタム インストラクション][next-lesson]で、プロジェクトの規約を Copilot に教えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使ってみる][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
