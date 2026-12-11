---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用できるカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連の開発ワークフローに取り組みました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、絞り込みの Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- 絞り込みの Issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- custom instruction でエージェントを導き、既存の `quality-checks` skill をカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーで絞り込みを確認しました。
- 品質保証 (QA) custom agent を作成して選択し、要件、テスト範囲、skill の結果、ブラウザーでの検証結果を評価しました。
- 絞り込みの変更全体をレビューし、Agent Merge を有効にしました。
- コンテキスト、モデル、共有、任意のクラウド委任に使う slash command を確認しました。

## 作成したもの

このワークショップでは、更新済みの `main` からそれぞれブランチを作成し、2 つの PR を作成します。

1. **星評価:** 既存の `starRating` と未評価状態の表示をゲームカードに追加します。
2. **絞り込みと品質ワークフロー:** 絞り込み機能を実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA profile と関連テストを追加します。

絞り込みの計画から PR 作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、作業を 1 つの PR にまとめています。

## 検証方法の違い

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー操作という、複数の方法でコードを確認しました。`quality-checks` skill は、新しい形式でユニット テスト、lint、型チェックを実行して結果を報告しました。QA agent は、要件とテスト範囲のレビューをこれらの結果とまとめ、PR 作成前の確認を支援しました。

追加するテストは、実際に不足している範囲を補う必要があります。QA の実行時に新しいテストが不要と判断される場合もあります。マージを承認する前に、コードと検証結果を確認してください。変更を加えた場合は、影響を受ける検証を再実行します。

## ベスト プラクティス

Copilot に与えるコンテキストとツールは、生成結果に影響します。このワークショップでは、instruction を更新し、skill をカスタマイズし、QA profile を作成し、MCP サーバーを構成しました。これらのカスタマイズを会話間で再利用し、チームの要件に合わせて調整できます。instruction は標準を定め、skill は繰り返し可能なタスクを記述し、custom agent は専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選びます。実装前に方針を検討するには **Plan**、範囲を絞った変更に対話しながら取り組むには **Interactive**、明確なタスクを任せるには **Autopilot** を使います。定型的な編集には応答の速いモデル、複雑な作業にはより高性能なモデルを選択できます。

ツールや環境と同様に、コンテキストも重要です。何を、なぜ、どのように作りたいかを明確に伝えると、結果が大きく変わります。

## さらに確認する

基本的なワークフローは完了しました。次の CLI 機能も確認してみてください。

- `/review` でコード レビュー エージェントに変更を分析させます。
- `/rubber-duck` で問題を整理し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` でタスクを Copilot cloud agent に送信します。

## 次のステップ

ツールを上達させるには、実際に使い続けることが一番です。製品コード、趣味のコード、ずっと作りたかった小さなアプリなどで活用してください。チームと学びを共有し、ほかの人からも学びましょう。必要に応じてドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張するには、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境での作業に興味があれば、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
