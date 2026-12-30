---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が完了すると、人間の開発者がレビューできる draft PR を作成します。これにより、面倒な作業を委任して開発を加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent では、次の内容を確認します。

- コード生成環境のカスタマイズ。
- 操作を安全に実行する方法。
- Issue の範囲を明確に定めることの重要性。
- Copilot への Issue の割り当て。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した請負業者は、ドキュメントを適切に整備しませんでした。実際、ドキュメントがほとんどありません。まず、アプリケーションのすべてのエクスポートされた関数に TSDoc のドキュメントコメントを追加します。

さらに、デザインチームはゲームを見つけやすくしたいと考えています。各ゲーム詳細ページに、同じカテゴリーに属するほかのタイトルを関連ゲームとして表示し、ユーザーがさらに閲覧できるようにします。まだ洗練された実装は必要なく、UX の受け入れテストに使えるものが必要です。この作業は現在ブロックされていますが、より優先度の高い Issue があります。

どちらも優先順位が下がりやすいタスクの例であり、Copilot cloud agent に任せるのに適しています。cloud agent が非同期で作業している間、開発者は別の作業に集中できます。完了したら戻って、Copilot の成果が期待どおりかをレビューできます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じように、バックグラウンドでタスクを実行できます。たとえば、[GitHub Issue を Copilot に割り当てる][assign-issue]方法があります。割り当て後、Copilot は進捗管理用の draft pull request を作成し、環境を設定してタスクに取りかかります。進行中でも完了後でも、Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## 範囲を適切に定めた指示の重要性

GitHub Copilot は、考える手間を省く魔法ではありません。一見簡単な操作でも、詳細を調べると複雑さが分かります。[Copilot cloud agent に依頼するタスクの範囲を慎重に定めてください][cloud-agent-best-practices]。AI ペアプログラマーとして、段階的に作業し、学び、試し、必要に応じて調整しましょう。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と、Copilot をガイドする仕組みを確認しました。カスタム指示の演習を完了している場合は `.github/copilot-instructions.md` の効果を確認済みです。まだの場合は、この機会に確認しましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認し、後でその効果を見つけられるようにします。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメントコメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` フロントマターを確認します。この指示は `**/*.test.ts` ファイルに適用されます。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てます。その PR に TSDoc コメント、TypeScript の規約、ファイルコメントヘッダーが反映されていることを確認してください。後の演習で PR をレビューするときにも、この点を取り上げます。

## Copilot cloud agent の開発環境をセットアップする

誰がコードを書く場合でも、通常は特定の環境と、正常な状態にするためのセットアップスクリプトが必要です。SWE と同様に作業する Copilot にタスクを割り当てる場合も同じです。

cloud agent は作業環境に [GitHub Actions][github-actions] を使います。作業を始める前に実行する[専用のセットアップワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に作成して、環境をカスタマイズできます。これにより、必要な開発ツールや依存関係を利用できます。ラボを円滑に進め、この機会に学習できるよう、事前に設定されています。単一の Astro アプリに必要な Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、マイグレーションと初期データ投入済みの SQLite データベースを Copilot が利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot は操作用に独自のトークンを取得します。セットアップ手順に必要な最小限の権限を設定してください。
    permissions:
      # セットアップ手順内でリポジトリをクローンする場合 (依存関係のインストールなど) は、`contents: read` 権限が必要です。クローンしない場合は、手順完了後に Copilot が自動で行います。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリは Astro + Drizzle/libSQL に統合済み)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用にローカル SQLite データベースをマイグレーションし、初期データを投入します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同じですが、いくつか重要な点があります。

- `copilot-setup-steps` というジョブが1つあります。このジョブは Copilot が pull request に取りかかる前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot が実行するまで待たずに、ワークフローの動作をテストできます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古かったり、ドキュメント自体がなかったりします。この種の技術的負債は放置されやすく、生産性が落ち、コードベースの保守や新しい開発者の参加が難しくなります。Copilot はドキュメント作成を得意とするため、cloud agent に任せるのに適した Issue です。バックグラウンドで必要なドキュメントを作成します。後の演習で成果を確認します。

1. 新しいブラウザータブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

    ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの、新しく作成された pull request (PR) を開きます。一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成したことを確認します。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかる場合があります。Copilot は環境を作成し、先ほど説明したワークフローを実行してから、プロジェクトを分析し、タスクの進め方を判断します。

13. リストと、実行予定のタスクを確認します。
14. pull request のタイムラインを下へスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

    ![Copilot セッションを表示する画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された状態が表示されるまで、ページの再読み込みが必要な場合があります。

16. ライブセッションをスクロールし、Copilot が問題を解決する様子を確認します。コードを調査して状態を把握し、計画を検討して判断した後、コードを作成します。

この作業には数分かかることがあります。Copilot cloud agent の主な目的は、タスクを非同期で実行し、その間に別の作業ができるようにすることです。この機能を活用するため、もう1つのタスクを cloud agent に割り当ててから、アプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の大きな利点は、作業を分担できることです。デザインチームのために関連ゲームを追加する作業は長時間かからないとしても、その時間を別のタスクに使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

    ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、最初の Issue のコメントに 👀 が表示され、Copilot が作業中であることが分かります。

![目の絵文字で作業中を示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼にも取りかかりました。Copilot cloud agent は SWE と同じように作業するため、常に監視する必要はありません。完了してからレビューできます。次は、カスタムエージェントの作成と使用方法を確認しましょう。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]について学習しました。cloud agent に Issue を割り当てると、非同期で作業を実行できます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに活用できます。

このレッスンでは、次の内容を確認しました。

- コード生成環境のカスタマイズ。
- 操作を安全に実行する方法。
- Issue の範囲を明確に定めることの重要性。
- Copilot への Issue の割り当て。

Copilot がバックグラウンドで作業している間に、カスタムエージェントの作成と使用に進みます。[Copilot cloud agent は MCP server も使用できます][cloud-agent-mcp]。また、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
