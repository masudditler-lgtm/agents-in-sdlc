---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

直前の2つの演習では、ユーザー体験の向上と機能追加に関する3つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理するためのツールはいくつかあります。たとえば GitHub.com の[エージェントページ][agents-page]では、開いている pull request (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに指示を与えたりできます。

このレッスンでは、次の内容を学習します。

- エージェントページで cloud agent のタスクを監視する。
- 進行中のセッションに追加機能を依頼する。

## シナリオ

ハイコントラストモードを作成するタスクを割り当てた後、チームはライトモードも追加することにしました。サイトのスタイルを更新し、切り替え機能を追加しているところなので、ライトモードも含めるのが自然です。ハイコントラストとライトモードの両方を追加するよう、エージェントの作業をガイドします。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインにタスクの一覧が表示されます。割り当てた次のようなタスクがあることを確認します。
   - コードベースのドキュメントを更新する。
   - ゲーム変更用の API を生成する。
   - Web サイトにハイコントラストモードを追加する。
3. 実行中のタスクを1つ選択します。Copilot が実行した操作を確認します。次のような操作が含まれる場合があります。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP server をセットアップする。
   - 割り当てられたタスクを完了するための各種手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。ここで PR と変更されたファイルを確認し、進捗を監視できます。

## cloud agent の作業をガイドする

アクティブなタスクを確認したので、ハイコントラストモードの作業中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. ハイコントラストモードの追加に関するセッションを選択します。正確なタイトルは、Copilot が付けた名前や作業状況によって異なります。

    ![Mission control に表示されたアクセシビリティのセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業を開始するまで、数分間セッションを確認します。次のようなメッセージが表示されたら開始しています。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中のセッションをガイドするダイアログが強調表示された agents ページ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加したことを確認します。

## Copilot に作業を任せる

Copilot は更新されたタスクに取りかかります。メッセージを送信した時点で実行中の手順が完了すると、追加の依頼をワークフローに組み込みます。

前と同じく、完了まで数分かかります。その間に、これまで学習した内容を振り返りましょう。

## まとめと次のステップ

GitHub Copilot cloud agent のタスクを監視し、ガイドする中心的な場所である Copilot agents ページについて学習しました。Mission control では、進行中および完了済みのタスクを追跡し、作業内容をレビューし、進行中のタスクの範囲を変更したり、ガイダンスを追加したりできます。

このレッスンでは、次の内容を確認しました。

- Mission control と agents ページを使って cloud agent のタスクを監視した。
- 進行中のセッションに追加機能を依頼した。

Copilot がアクセシビリティ機能の作業を続けている間に、Copilot が作成した pull request を[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の成果を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
