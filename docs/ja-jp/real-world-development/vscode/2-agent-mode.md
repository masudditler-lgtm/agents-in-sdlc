---
title: "演習 2 - Copilot Agent Mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの簡単な更新でも、複数のファイルを変更し、テストなどの作業を行う必要があります。開発者は通常、必要なファイルを探し、変更を加え、テストを実行し、問題をデバッグし、変更漏れがあったファイルを特定して、さらに更新します。こうした作業は次々と続きます。

こうした場面で役立つのが Copilot Agent Mode です。

Copilot Agent Mode は、IDE 内でより自律的に作業するよう設計されています。開発者と同じように、まず既存のプロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行して、見つかった問題を自動的に修正します。Agent Mode を使ってサイトに新機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる種類の作業向けに設計されています。エージェントモードは IDE 内で作業し、すばやくフィードバックを得ながらやり取りできます。cloud agent はチームメンバーのように非同期で作業し、Issue と pull request を通じてやり取りします。

この演習では、次の内容を学習します。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して、連携した変更を加える方法。
- GitHub Copilot Agent Mode が UI とデータレイヤーをまたいで新機能を実装する方法。
- Copilot Agent Mode が生成した変更とテストを、コードベースにマージする前にレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、ユーザーがカテゴリーとパブリッシャーで絞り込めるようにします。前の演習でパブリッシャーヘルパーを追加したので、残りのデータレイヤー、UI、テストの作業を Copilot Agent Mode で仕上げます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを確認し、現在の機能を把握します。

この Web サイトは、開発者向けテーマのボードゲーム・クラウドファンディングプラットフォームです。ゲームの一覧と詳細を表示します。単一の Astro アプリであり、ページはビルド時に静的 HTML としてレンダリングされます。ページから Drizzle ORM を使って frontmatter 内でローカル SQLite データベースを直接検索します。独立したバックエンド API やクライアントサイド UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、インタラクティブな機能は標準 DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトを簡単に起動できるよう、単一の Astro 開発サーバーを開始する `npm run dev` タスクが用意されています。次の手順で GitHub Codespace から実行します。

1. Codespace に戻ります。前の演習の後であれば、`main` ブランチにいるはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押し、Codespace 内で新しいターミナルを開きます。
3. フィルター機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL を示すメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くかどうか確認するダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの Astro サーバーアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Codespace 上の Web サーバーへのプライベートトンネルです。

### Web サイトを確認する

Web サイトが起動したら、その機能を確認します。主な機能は次のとおりです。

- **ホームページ**: ボードゲームの一覧と、タイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの情報を含む詳細ページが開きます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

Web サイトの初期実装は機能しますが、さらに機能を追加します。まずバックログを確認しましょう。テンプレートからプロジェクトを設定すると、Issue のバックログが自動的に作成されています。GitHub Copilot に項目を一覧表示するよう依頼します。

1. Chat ビューのエージェントドロップダウンで **Agent** を選択します。**Agent** は自律的に計画し、複数のファイルを変更し、ターミナルコマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

2. 使用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者は、特定のモデルを推奨しているわけではありません。このワークショップを作成する際に Claude Sonnet 4.5 を使ったため、体験の一貫性を高める目的で手順に記載しています。ただし、LLM の出力は確率的なため、ここに記載したものと異なる提案が表示される場合があります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な動作により、Copilot は異なる MCP コマンドを使う場合がありますが、タスクは同じように完了できます。

3. 次のプロンプトを Copilot に送信し、GitHub リポジトリのバックログを表示します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot はユーザーにとって有用だと判断した順に、項目を優先付けします。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、Copilot に作業のコンテキストを渡す指示ファイルを確認します。Web サイトに機能を追加する方法が記載された [user interface (UI)][ui-instructions] 指示ファイルを使用します。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加に関する全体的なガイダンスを確認します。内容は次のとおりです。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト容易性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle などのファイル種類に固有の指示へのリンク。

> [!TIP]
> 指示ファイルでは、ほかの指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所を基準とします。指示を再利用したり、複雑な指示を小さく分割したり、Copilot に参考となる例やテンプレートを示したりできます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の3つの更新が必要です。

- データレイヤー (`src/lib/`) の残りのフィルターロジックを追加または調整する。
- フィルター動作のテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加する。

さらに、コードベースにマージする前にテストを実行して成功させる必要があります。Copilot Agent Mode にこれらの作業を依頼しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択し、指示ファイルを追加します。

   ![UI 指示ファイルを選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. 次のプロンプトを使い、バックログにある関連 Issue に基づいて機能を実装するよう Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、機能に関連するファイルを探す様子を確認します。データレイヤーのヘルパーと UI、テストを見つけ、ファイルを変更してテストを実行します。

   ![プロジェクトファイルを調べる Copilot の画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調査し、ファイルを変更し、テストを実行します。タスクやコードベースの複雑さによって数分かかる場合があります。作業中に、エディターに **Keep** と **Undo** のボタンが表示される場合があります。Copilot の作業が完了すると、すべての変更に対して **Keep** または **Undo** を選べるため、作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![テストの実行を確認する Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理が一時停止したり、途中でテストが失敗したりする場合があります。問題ありません。Copilot はコードの生成とテストを繰り返し、エラーが検出されなくなるまで作業します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やその他の AI ツールが生成したコードをレビューすることは、常に重要です。

10. Web サイトを起動したブラウザーに戻り、新機能を試します。
11. すべてが動作することを確認し、コードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys に機能を追加する方法を確認しました。この演習では、次の内容を学びました。

- GitHub Copilot Agent Mode が UI とデータレイヤーをまたいで新機能を実装する方法。
- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して、連携した変更を加える方法。
- Copilot Agent Mode が生成した変更とテストを、コードベースにマージする前にレビューする方法。

次は、[Playwright MCP server で機能をテストし][next-lesson]、pull request を作成します。

### 追加の演習 — ページネーションを実装する

ゲーム一覧が増えると、ページネーションが必要になります。この演習で学んだことを使って、Copilot にサイトのページネーション実装を依頼してみましょう。次の点を検討してください。

- 既存の指示ファイルを使うなど、現在のベストプラクティスに従う。
- ユーザーがページサイズを選べるようにするか、固定するかを検討する。
- 希望する実装に必要なガイダンスを Copilot に提供するプロンプトを作成する。
- GitHub Copilot に変更を依頼し、コンテキストを提供しながら反復する。これは Copilot と作業するときの通常の流れです。

## リソース

- [Copilot の Ask、Edit、Agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
