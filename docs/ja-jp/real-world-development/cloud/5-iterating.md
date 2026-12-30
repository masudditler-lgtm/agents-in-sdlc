---
title: "演習 5: GitHub Copilot の成果を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の向上と機能追加を目的とする複数のタスクで GitHub Copilot を利用しました。コードへのドキュメント追加、デザインチームが改善を重ねるための関連ゲーム機能の作成、ハイコントラストとライトモードの切り替えを含むアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送り、チームによるレビューを有効にする前に成果を改善しましょう。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業する必要があります。GitHub Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能の提案をレビューしてから、チーム全体にレビューを依頼します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期で監視なしにタスクを実行するため、安全性を確保する制約があります。

- Copilot はリポジトリへの読み取りアクセスのみを持ち、コードを変更するブランチに対してのみ書き込みアクセスを持ちます。
- cloud agent は GitHub Actions 内で実行され、作業用の一時的な環境を作成します。
- GitHub Actions のワークフローは、人間が承認するまで実行できません。
- MCP server を含む[外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が最初に作成した pull request (PR)、つまりコードへのドキュメント追加を確認します。GitHub.com の標準的な PR インターフェイスを使います。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。MCP server への外部呼び出しなど、Copilot の外部リソースへのアクセスは既定で制限されているため、これは想定された動作です。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化できます][agent-firewall]。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、pull request の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれています。その場合は Copilot が完了するまで待ちます。数分かかることがあるので、休憩したり、ここまでに学んだことを振り返ったりできます。

4. PR の準備ができたら **Files changed** タブを選び、変更をレビューします。

    ![pull request の Files changed タブを表示する画面](../../../_images/shared-pr-files-changed.png)

5. 新たに追加された TSDoc のドキュメントコメントなど、コードの変更を確認します。具体的な変更内容は異なります。

    変更を確認する際は、Exercise 2 の最初に確認したカスタム指示ファイルに由来する TSDoc コメント、TypeScript の規約、コメントヘッダーに注目します。

6. 変更をレビューして問題がなければ、**Conversation** タブに戻り、下へスクロールします。
7. ワークフローの承認待ちを示す表示があることを確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する Approve and run workflows ボタン](../../../_images/shared-approve-workflows.png)

9. pull request のチェック欄にワークフローが追加されることを確認します。すべて順調なら、単一の Astro アプリに対するプロジェクトのチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot との PR でのやり取りは一方通行ではありません。チームメンバーに依頼するのと同じように、pull request のコメントやコードのインラインコメントで Copilot にメンションできます。Copilot はコメントを確認し、対応する新しいセッションを開始します。出力は決定論的ではないため、依頼文をひとつに限定する必要はありません。たとえば、次のような変更を依頼できます。

- 各コードファイルの先頭に、ファイルの役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc のドキュメントコメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. **@copilot** をメンションし、生成されたドキュメントの変更を依頼するコメントを追加します。上記の例や、コードベースのドキュメントに関する別の提案を使います。
2. **View Session** を選択し、Copilot が作業を進める様子を確認します。Copilot は更新を行うために新しいセッションを開始します。
3. **Back to pull request** を選択すると PR に戻れます。

    ![pull request に戻る Back to pull request ボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了すると、pull request に新しいコミットが追加されています。
5. **Files changed** タブを選び、変更をレビューします。

納得できるまで反復してもかまいません。問題がなければ、PR をドラフトからレビュー可能な状態に変更し、`main` ブランチにマージできます。

![PR をレビュー可能な状態に変更する画面](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブを選び、生成されたコードを確認します。
5. 変更をレビューして問題がなければ、**Conversation** タブに戻り、下へスクロールします。
6. ワークフローの承認待ちを示す表示があることを確認します。
7. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する Approve and run workflows ボタン](../../../_images/shared-approve-workflows.png)

8. pull request のチェック欄にワークフローが追加されることを確認します。すべて順調なら、単一の Astro アプリに対するプロジェクトのチェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace でターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) に合わせて `<branch-name>` を置き換え、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

関連ゲーム機能が作成されました。前と同じように、Copilot cloud agent に更新を依頼できます。たとえば、表示する関連ゲームの数の調整や、コメントヘッダーと TSDoc コメントの追加などを依頼できます。この作業はカスタム指示を更新する前に割り当てたため、追加が必要な場合があります。前と同じく **Conversation** タブでコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティのカスタムエージェントで実装した機能を確認します。この PR には、Exercise 3 で依頼したハイコントラストモードと、Exercise 4 で Mission control から追加依頼したライトモードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、pull request のタイトルに **[WIP]** が含まれています。その場合は Copilot が完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選び、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注目します。
   - モードを切り替える UI コンポーネント。
   - ユーザー設定の保存に使うローカルストレージ。
   - ハイコントラストモードとライトモードの CSS またはスタイル変更。
   - ARIA ラベルやキーボード操作などのアクセシビリティ属性。
   - モード切り替えを管理する JavaScript/TypeScript コード。
6. 変更をレビューして問題がなければ、**Conversation** タブに戻り、下へスクロールします。
7. ワークフローの承認待ちを示す表示があることを確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する Approve and run workflows ボタン](../../../_images/shared-approve-workflows.png)

9. pull request のチェック欄にワークフローが追加されることを確認します。すべて順調なら、単一の Astro アプリに対するプロジェクトのチェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。Copilot が作成したブランチ名に合わせて `<branch-name>` を置き換え、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリを起動し、ブラウザーでハイコントラストとライトモードの切り替えをテストします。ページを再読み込みした後も設定が保持されることを確認してください。

アクセシビリティのカスタムエージェントが、アクセシビリティのベストプラクティスに沿って Copilot をガイドしたことを確認できます。懸念や改善点があれば、前の PR と同じように、コメントで **@copilot** をメンションして更新を依頼できます。

## 任意の演習 — 委任を続ける

cloud agent には、実際のバックログ項目を割り当てて別の作業に集中する方法が適しています。この習慣を身につけるため、リポジトリに Issue をいくつか登録して Copilot に割り当ててみましょう。たとえば次のようなタスクがあります。

- ゲーム詳細ページにバッカーの関心登録フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンを通じて、次の作業を行いました。

- **このリポジトリに含まれるカスタム指示ファイルを確認**し、後で cloud agent の出力への影響を確認できるようにした。
- **Copilot cloud agent に Issue を割り当て**、環境のセットアップ、計画、非同期の実行を確認した。
- **アクセシビリティのカスタムエージェントを作成して使用**し、ハイコントラストとライトモードの切り替えを追加した。
- **Copilot agents ページを Mission control として使用**し、アクセシビリティセッションを監視して途中でガイドした。
- **cloud agent の pull request をレビューして反復改善**し、`@copilot` をメンションして更新を依頼し、ワークフローを承認した。

## 振り返りと次のステップ

Cloud agent ハーネスを完了しました。ほかのハーネスでは、ここで学んだ内容を別の方法で実践できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat のエージェントモードと MCP 連携を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent 連携を使って、ターミナルからレビュー済みの変更を2つリリースします。

自分のリポジトリでは、次のような作業を試してみてください。

- リファクタリングやテストカバレッジに関する Issue を cloud agent に割り当てる。
- 別の領域のカスタムエージェントを作成する。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を構成する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
