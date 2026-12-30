---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を作成しました。pull request を開く前に、ブラウザー上で実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCP server** を接続して、Copilot に実際のブラウザーを操作させ、機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次の内容を学習します。

- Model Context Protocol (MCP) の概要と、MCP server が Copilot のツールを拡張する仕組み。
- Playwright MCP server をワークスペースに追加する方法。
- Copilot に Playwright MCP server を使わせ、ブラウザーでフィルター機能を手動テストする方法。
- ブランチを公開し、フィルター機能の pull request を作成する方法。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外にあるツールを利用すると、さらに強力になります。Model Context Protocol (MCP) は、Copilot が外部のツールやサービスと通信するための標準的な方法です。

![コンテキスト、LLM、MCP server や VS Code 拡張機能のツールと連携するエージェントモードの仕組みを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信するための仕組みを提供します。MCP を使うと、AI エージェントはリアルタイムで外部のツールやサービスと通信できます。これにより、リソースを使って最新情報にアクセスしたり、ツールを使ってユーザーに代わる操作を実行したりできます。

これらのツールやリソースには、AI エージェントと外部のツールやサービスをつなぐ MCP server を通じてアクセスします。MCP server は、AI エージェントと外部ツール (既存の API や NPM パッケージなどのローカルツール) 間の通信を管理します。各 MCP server は、AI エージェントがアクセスできる異なるツールとリソースのセットを提供します。

よく使われる MCP server には、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリの管理 API を提供します。AI エージェントは、新しいリポジトリの作成、既存のリポジトリの更新、Issue や pull request の管理などを行えます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。AI エージェントは、Web ページへの移動、フォームへの入力、ボタンの選択などを行えます。

異なるツールやリソースにアクセスできる MCP server がほかにも多数あります。GitHub はエコシステム内での発見と貢献を促進するために [MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP server はプロジェクト内のほかの依存関係と同様に扱ってください。使用する前にソースコードを慎重に確認し、発行元を検証して、セキュリティ上の影響を考慮します。信頼できる MCP server だけを使い、機密性の高いリソースや操作へのアクセスを許可するときは注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースから利用できる MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` server がすでに設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクトテンプレートに含まれているため、前の演習で Copilot はバックログの Issue を読み取れました。[リモート GitHub MCP server][remote-github-mcp-server]を使っており、VS Code は HTTP で接続します。Copilot が初めてツールを使う際に GitHub で認証するため、ローカルへのインストールは不要です。

## Playwright MCP server を追加する

次に2つ目のサーバーを追加します。[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できるブラウザーを提供します。今回の機能をテストするのに最適です。

1. `.vscode/mcp.json` に `github` と並べて `playwright` エントリを追加し、ファイルが次のようになるようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` server とは異なり、`playwright` はローカルサーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグを指定すると、Playwright は画面に表示しないブラウザーで実行されます。Codespace にはデスクトップ画面がないため、この設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトではエンドツーエンドテストに Playwright をすでに使っているため、通常は必要なブラウザーもインストールされています。Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行して再度試すよう依頼してください。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP server を起動します。Copilot がサーバーのツールを初めて必要としたときに VS Code がサーバーを起動し、信頼を確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に **Start** アクションが表示されます。選択してサーバーを起動し、構成が正しいことを確認します。
2. VS Code からサーバーを信頼するよう求められたら、構成を確認して信頼を選択し、サーバーの起動を許可します。

手動での起動は任意です。スキップした場合は、次の手順で Copilot がツールを初めて必要としたときに VS Code がサーバーを起動し、信頼を確認します。

## フィルター機能をテストする

[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できる実際のブラウザーを提供します。自分でアプリを操作して変更を確認する代わりに、エージェントがページを開き、移動し、フィルターを適用して結果を読み取り、その内容を報告します。会話を離れずに、機能が期待どおりに動くことをすばやく確認できます。

内部では、Playwright MCP server はスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を参照します。エージェントは、支援技術と同じように、ボタン、リンク、リスト項目などのラベル付き要素を使って判断します。そのため、簡単な機能確認はアクセシビリティの基本的な確認にもなります。

サーバーが接続され、アプリが実行中であることを確認してから、Copilot にフィルター機能を試させます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server を通じてブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ条件に照らして内容を確認します。問題があれば、pull request を開く前に追加で質問するか、コードの修正を依頼します。

> [!NOTE]
> テストするには、アプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止していた場合は、プロンプトを送信する前に起動してください。Copilot が Playwright MCP server を初めて使う際にブラウザーをダウンロードする場合があります。ブラウザーが見つからないと報告されたら、`npx playwright install chromium` を実行して再試行するよう依頼してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能が動作することを確認できたので、チームがレビューできる pull request (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルを開き、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを選択してコミットメッセージを生成します。

   ![変更内容を示す Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリに push します。

## pull request を作成する

github.com や GitHub command-line interface (CLI) など、pull request の作成方法はいくつかあります。ここでは GitHub Copilot に PR を作成してもらいます。関連する Issue を検索し、その Issue に関連付けた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. GitHub ツールを使えるよう、エージェントドロップダウンで **Agent** が選択されていることを確認します。
3. 次のプロンプトで PR を作成するよう Copilot に依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot が情報を取得して操作を実行できるようにします。GitHub ツールの初回使用時に GitHub への認証を求められる場合があります。画面の手順に従ってください。
5. Copilot が Issue を検索して関連するものを見つけ、PR を作成する様子を確認します。
6. Copilot が表示したリンクから pull request を開いてレビューします。ただし、まだ**マージしないでください**。

## まとめと次のステップ

この演習では、次の作業を行いました。

- Model Context Protocol (MCP) の概要と、MCP server が Copilot のツールを拡張する仕組みを学んだ。
- Playwright MCP server をワークスペースに追加した。
- 機能をリリースする前に、ブラウザーで手動テストするために Playwright MCP server を使用した。
- ブランチを公開し、フィルター機能の pull request を作成した。

MCP server を使って機能をテストしましたが、Copilot を拡張する方法はほかにもあります。次は、アクセシビリティレビューなどの作業を効率化する[カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code で MCP server を使う][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
