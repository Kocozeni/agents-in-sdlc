---
title: "演習 0：前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、環境を準備する必要があります。Tailspin Toys リポジトリのコピーを作成し、instruction ファイルの編集と cloud agent が作成した成果の確認に使用できる [Codespace][codespaces] を起動します。

## ラボ用リポジトリをセットアップする

作成するコードを配置するリポジトリのコピーを作成するには、[テンプレート][template-repository] からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれており、演習を進める際に使用します。

1. 新しいブラウザー ウィンドウで、[Tailspin Toys テンプレート][tailspin-template] に移動します。
2. ラボ用リポジトリ ページで **このテンプレートを使う** ボタンを選択し、自分用のリポジトリのコピーを作成します。続いて **新しいリポジトリを作成** を選択します。

    ![このテンプレートを使うボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一部としてワークショップを受講している場合は、メンターが提供する手順に従ってください。それ以外の場合は、GitHub Copilot にアクセスできる Organization 内にリポジトリを作成してください。

    ![リポジトリ テンプレートの設定を入力する](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリ パス（**organization-or-user-name/repository-name**）をメモします。ラボで後ほど参照します。

## Codespace を作成する

次に、ラボの演習を完了するための Codespace を使用します。

[GitHub Codespaces][codespaces] は、ブラウザー上でコードの作成、実行、デバッグを行えるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする本格的な IDE を提供します。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい Codespace を作成する](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかります。ただし、すべてのサービスを手動でインストールする場合と比べると、はるかに迅速です。この間、次の演習で取り上げる GitHub Copilot の他の機能を確認できます。

> [!CAUTION]
> 今後の演習でこの Codespace を使用します。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは、Codespace またはローカルの [dev コンテナー][dev-containers] 内で実行できます。どちらでも、スムーズに進めるために必要な前提条件が環境に揃っています。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択します。VS Code が Codespace と同じ dev コンテナーをビルドします。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボ用リポジトリのコピーを作成しました。また、Copilot cloud agent と連携する際に使用する Codespace の作成プロセスを開始しました。

## 次のステップ

cloud agent が従うカスタム インストラクションを追加します。[演習 1：カスタム インストラクション][next-lesson] に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使ってみる][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
