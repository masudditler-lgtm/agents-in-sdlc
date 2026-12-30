---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連のワークフローに取り組みました。具体的には、次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトと用意されたフィルター機能の Issue を確認した。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初の pull request (PR) を手動でマージした。
- フィルター機能の Issue から開始し、Plan モードでアプローチを定義し、Autopilot モードで実装し、Interactive モードでレビューした。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行した。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルター機能を調べた。
- 要件、テストカバレッジ、スキルの結果、ブラウザーでの証拠を評価する品質保証 (QA) カスタムエージェントを作成して選択した。
- フィルター機能の変更全体をレビューし、フィルター機能の PR に Agent Merge を許可した。
- コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュコマンドを確認した。

## リリースしたもの

このワークショップには2つの PR マイルストーンがあり、それぞれ更新済みの `main` から作成した専用のブランチを使用します。

1. **星評価:** ゲームカードに既存の `starRating` と、未評価であることを明示する状態を表示します。
2. **フィルター機能と品質ワークフロー:** フィルター機能を実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズして、QA プロファイルと関連するテストを含めます。

フィルター機能の計画から PR の作成まで、同じ会話とブランチを使用しました。ワークショップを円滑に進めるため、この作業を1つの PR にまとめました。

## 検証方法の違い

自動テスト、自分でのブラウザー確認、MCP を使った Copilot によるブラウザー調査など、複数の方法でコードを検証しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA では、PR の前にこれらの結果を要件とテストカバレッジのレビューと組み合わせました。

追加するテストは実際の不足を補うものにします。QA の実行で新しいテストが不要という結果になることもあります。コードと証拠をレビューしてからマージを許可し、変更後は影響を受ける証拠を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、その作業を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズして、QA プロファイルを作成し、MCP server を設定しました。セッション間でこれらのカスタマイズを再利用し、チームのニーズに合わせて調整してください。指示は標準を定め、スキルは繰り返し行うタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP server は外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果をレビューしてください。

タスクに合わせて**モードとモデル**を選択します。構築前にアプローチを検討するには **Plan**、対象を絞った変更で作業に関与し続けるには **Interactive**、範囲が明確なタスクには **Autopilot** を使用します。定型的な編集には高速なモデルを選び、複雑な作業には推論能力の高いモデルを選びます。

基盤と同じくらい、コンテキストも重要です。何を、なぜ、どのように構築するかを明確に説明すると、出力は大きく変わります。

## さらに確認する機能

中心的なワークフローを学習しました。ほかにも確認する価値がある CLI 機能があります。

- `/review` を使い、コードレビューエージェントに変更の分析を依頼する。
- `/rubber-duck` を使い、問題について話し合って別の視点を得る。
- `/fleet` を使い、独立したサブタスクを並行して進める。
- `/worktree` を使い、別のタスクを分離する。
- `/delegate` を使い、タスクを Copilot cloud agent に送信する。

## 次のステップ

ツールを使いこなす最良の方法は、使い続けることです。実稼働コード、趣味のコード、長年構想していながら構築できていなかった小さなアプリなどに活用してください。学んだことをチームと共有し、チームからも学びましょう。そして、引き続きドキュメントを確認してください。

ターミナルから Tailspin Toys をさらに拡張するには、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
