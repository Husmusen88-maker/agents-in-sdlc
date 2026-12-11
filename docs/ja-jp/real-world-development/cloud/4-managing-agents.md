---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習では、Copilot cloud agent にユーザー エクスペリエンスの改善と機能追加を依頼しました。Cloud agent は非同期かつ自律的に作業しますが、タスクの進捗を監視することも重要です。

GitHub.com の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理する方法はいくつかあります。この Mission control では、オープンなプルリクエストがあるエージェント タスクを確認できます。作業内容を調べ、進行中のセッションに追加の指示を送ることもできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

ハイ コントラスト モードの作業が始まった後、チームはライト モードも追加するとよいと気付きました。サイトのスタイルと切り替え機能を更新しているため、同じ作業に含められます。エージェントに追加の指示を送り、両方のモードを実装するよう誘導します。

## Copilot cloud agent のタスクを確認する

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインのタスク一覧を確認します。コードのドキュメント追加、ゲームを変更する API の生成、Web サイトのハイ コントラスト モード追加などのタスクが表示されます。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。リポジトリのチェックアウト、環境の作成、MCP server の設定、タスク完了に向けた作業などが表示されます。

> [!NOTE]
> 表示される手順は、Copilot の進捗や作業方法によって異なります。

4. 右側のプルリクエスト ペインで PR と変更ファイルも確認できます。

## Cloud agent に追加の指示を送る

ハイ コントラスト モードの作業中にライト モードも追加するよう依頼します。

1. ハイ コントラスト モードのセッションを選択します。タイトルは Copilot が付けた名前や進捗によって異なる場合があります。

   ![Mission control に表示されたアクセシビリティのセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが終わり、作業が始まるまでセッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次の prompt を入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. <kbd>Enter</kbd> を押して prompt を送信します。
5. Copilot が指示を受け取り、作業計画に反映したことを確認します。

   ![エージェント ページで、作業中の Copilot cloud agent セッションに追加指示を送るダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

## Copilot に作業を任せる

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で進めていた手順が終わると、新しい依頼を作業に取り込みます。完了まで数分かかる場合があります。その間に、ここまでに学んだことを振り返ってください。

## まとめと次のステップ

Copilot agents ページを使って、cloud agent の作業を監視し、追加機能を依頼しました。Mission control では進行中と完了済みのタスクを追跡し、作業内容を確認し、実行中のタスクに追加の指示を送れます。

- Mission control とエージェント ページを使って cloud agent のタスクを監視しました。
- 進行中のセッションに追加機能を依頼しました。

次は、Copilot が作成したプルリクエストを[反復的に改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [Custom agent について][custom-agents]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
