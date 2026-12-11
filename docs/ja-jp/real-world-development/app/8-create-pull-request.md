---
title: "レッスン 8 - 機能 PR の作成とマージ"
description: "絞り込み、指示とスキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

絞り込み機能の実装、指示とスキルの更新、品質保証 (QA) プロファイル、テストはすべて1つのブランチに保存されています。まとめてレビューし、pull request を作成しましょう。星評価の pull request (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを管理させます。

> [!NOTE]
> 通常は機能、指示とスキルの更新、QA エージェントを複数の PR に分けます。ワークショップを効率よく進めるため、絞り込み機能と品質確認の作業全体を1つのセッションとブランチで進め、すべてをこの PR に含めています。

このレッスンでは、次のことを行います。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学びます。
- 機能の PR 全体と検証結果を確認します。
- レビュー後にのみ Agent Merge を承認し、PR がマージされたことを確認します。

## シナリオ

絞り込み機能の一連の作業では、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys は、マージの承認を開発者の管理下に置きながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、GitHub Copilot app で pull request をマージするために残っている作業を自動化します。有効にすると、app のセッションが pull request を読み、マージを妨げているものに対処します。たとえば、失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要に応じたリベースを行い、GitHub で許可され次第マージします。バックグラウンドで実行され、app を再起動しても継続し、pull request がマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択していました。Agent Merge に任せることもできますが、コードの編集とマージには、引き続き明示的な承認が必要です。マージ権限を与える前に、許可される操作と作業内容を確認してください。

## Agent Merge で PR を管理する

コードの作成とレビューが終わったので、Agent Merge に PR の処理を任せます。

1. エージェント ピッカーで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウンの項目を選ぶだけでは開始されません。

Agent Merge の処理が始まります。次の作業を行います。

- タイトルと説明を付けて pull request を作成します。
- Issue からセッションを開始した場合は、説明文で関連する Issue を参照します。
- 対象ブランチに対してリベースを行うか、マージ競合に対処します。
- CI を監視して、すべてのチェックが成功するようにします。
- 他の開発者や Copilot code review からのフィードバックがないか PR を監視し、コメントを解決するために変更を加えます。
- すべての条件が満たされた後に、PR を自動的にマージすることもできます。

すべてのチェックが成功したら、Agent Merge に PR もマージさせましょう。

5. マージ権限を与える前に、PR の diff と検証結果をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** にチェックが付いていることを確認します。
8. 次のように依頼して、エージェントにマージを明示的に指示します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 処理の進行状況を確認し、報告されたブロッカーに対処します。次に進む前に PR の状態が **Merged** であることを確認してください。マージ権限が有効になっていることやエージェントが処理中であることだけでは、マージ完了の確認になりません。

> [!IMPORTANT]
> Agent Merge はリポジトリの保護や権限不足を回避しません。続行する前にブロッカーを解消してください。

## まとめと次のステップ

コードの生成、テストと検証、pull request の処理など、開発プロセスの一部を自動化しました。次のことを行いました。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学びました。
- 機能の PR 全体と検証結果を確認しました。
- レビュー後にのみ Agent Merge を承認し、PR がマージされたことを確認しました。

次は、[既存のキャンバスを使ってトリアージ用キャンバスを作成し][next-lesson]、エージェントと作業の確認、計画、可視化を行う方法を学びます。

## リソース

- [GitHub Copilot app で Issue と pull request を管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
