---
title: "演習 5 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

GitHub Copilot を agent mode で使うと、コードベースの調査、変更の提案、ファイル編集、コマンド実行を自律的に行います。VS Code の Copilot Chat では、自分のマシンでリアルタイムに実行されるツール操作とファイル編集を確認できます。差分を確認して変更を個別に採用または取り消し、追加プロンプトでエージェントの作業を調整できます。

この演習では、次のことを行います。

- アクセシビリティ agent の作業をリアルタイムで監視します。
- 提案されたファイル編集を確認して採用します。
- セッション中にエージェントへ指示し、ハイ コントラストに加えてライト モードを追加します。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ用 custom agent が、ハイ コントラスト モードを実装しています。作業中にデザイン チームから、既定のテーマが暗すぎると感じるユーザー向けにライト モードも追加してほしいと依頼がありました。新しい会話を始めずに、既存のセッションに追加の作業を依頼します。

## Copilot の進捗を監視する

Copilot Chat ビューには、エージェントが調べたファイル、実行したコマンド、提案した編集が表示されます。各ファイルの編集には差分と **Keep** / **Undo** の操作が表示されます。

1. 演習 4 で使った Copilot Chat ビューに戻ります。
2. エージェントの作業中に会話を確認します。ファイルの読み取り、編集、実行許可を求めるターミナル コマンドが表示されます。
3. ファイル編集の差分で、変更を採用するには **Keep**、元に戻して再試行させるには **Undo** を選びます。
4. Chat 上部の **Files changed** を開くと、セッション中に変更されたファイル全体を確認できます。

> [!NOTE]
> ターミナル コマンドの実行などで許可が必要な場合、エージェントは **Allow** を表示して一時停止します。内容を確認し、許可してもよいコマンドだけを承認してください。

5. エージェントがハイ コントラスト モードの実装を終えるまで待ちます。最後に変更の概要が表示されます。

## エージェントにライト モードを追加するよう依頼する

ハイ コントラスト モードができたら、同じ会話でライト モードの切り替えを追加します。会話を続けることで、エージェントは前の作業で変更した component、スタイル、local storage の使い方を引き継げます。

1. Copilot Chat に次の追加プロンプトを送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. エージェントは既存の変更を確認し、ライト モードの追加を提案します。
3. 変更ごとに差分をレビューし、**Keep** または **Undo** を選びます。
4. 希望と異なる方向に進んだ場合は、Chat 入力欄の横にある **Stop** で停止し、明確な追加指示を送ります。

> [!TIP]
> 作業中のセッションに追加指示を送ると、最初からやり直すより速く調整できます。たとえば、CSS の重複を避けて変数を使う、既存の設定パネルにライト モードを追加する、両方の切り替えにキーボード ショートカットを追加する、といった指示を送れます。

## 作業対象をレビューする

commit する前に、エージェントが変更したすべてのファイルを確認します。

1. VS Code で **Source Control** ビューを開きます。
2. 変更されたファイルの一覧を確認します。Astro component、スタイル、関連テストが含まれる場合があります。
3. 変更されたファイルを開き、差分を確認します。custom agent のアクセシビリティ パターン、ARIA 属性、キーボード操作、セマンティック HTML、local storage による設定の保存を確認します。
4. 問題がなければ Source Control パネルから変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat の agent mode で作業中のセッションを監視し、各ファイルの編集をレビューして採用または取り消し、会話のコンテキストを保ったまま追加プロンプトで範囲を広げました。

この演習では、次のことを行いました。

- エージェントの作業をリアルタイムで監視しました。
- ファイル編集を個別に採用または取り消しました。
- 追加プロンプトでセッション中の作業を誘導しました。

次のレッスンでは、アクセシビリティの変更をプルリクエストとして公開し、このラボで custom agent が生成した変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode の使用][agent-mode]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
