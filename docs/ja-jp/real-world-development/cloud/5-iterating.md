---
title: "演習 5 - GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは GitHub Copilot と一緒に、コードへのドキュメント追加、関連ゲーム機能の実装、ハイ コントラストとライト モードの追加に取り組みました。生成されたコードをレビューし、必要に応じて Copilot にフィードバックを送ります。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って進めます。チームのレビューを有効にする前に、ドキュメント、関連ゲーム、アクセシビリティに関する変更を確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期に、監視なしで作業するため、安全性を保つための制約があります。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みは作業用ブランチに限られます。
- Cloud agent は GitHub Actions 内に一時的な環境を作成して実行されます。
- GitHub Actions workflow の実行には、人間による承認が必要です。
- MCP server を含め、[外部リソースへのアクセスは既定で制限されています][agent-firewall]。

## 生成されたドキュメントをレビューする

GitHub Copilot cloud agent が作成した最初の PR、つまりコードへのドキュメント追加から確認します。

> [!NOTE]
> PR に Copilot のファイアウォールに関する警告が表示される場合があります。MCP server などの外部リソースへのアクセスは既定で制限されているため、これは想定された動作です。必要であれば、[cloud agent の firewall を構成または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻り、**Pull Requests** を選択します。
2. **Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が含まれます。作業が終わるまで待ちます。数分かかる場合があります。

3. **Files changed** タブを選び、変更を確認します。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)
4. 追加された TSDoc doc comment やドキュメントを確認します。変更内容は異なる場合があります。
5. Exercise 2 で確認した custom instruction file 由来の TSDoc、TypeScript 規約、コメント ヘッダーを確認します。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の実行承認が求められている場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows ボタン](../../../_images/shared-approve-workflows.png)

8. PR の checks で workflow が実行されることを確認します。単一 Astro app のチェックが成功するまで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR のコメントやコードの inline comment で **@copilot** をメンションすると、Copilot はコメントを確認して修正用のセッションを開始します。結果は非決定的なため、必ず同じ依頼文になるわけではありません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に役割を説明するコメントを追加する。
- TypeScript と Astro file に TSDoc doc comment を追加する。
- Astro app の構造を説明する README を作成する。

1. **@copilot** をメンションし、ドキュメントの変更を依頼するコメントを追加します。
2. **View Session** を選択し、Copilot が作業する様子を確認します。
3. **Back to pull request** を選択して PR に戻ります。

   ![プルリクエストに戻るためのボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業後、新しい commit が PR に追加されたことを確認します。
5. **Files changed** タブで変更をレビューします。

納得できるまで反復します。完了したら、draft PR をレビュー可能な状態にして `main` にマージできます。

![Draft PR をレビュー可能な状態にする操作](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue を解決するため、Copilot が作成した PR を確認します。

1. github.com のリポジトリで **Pull Requests** を開きます。
2. **Show related games on the game details page** に似たタイトルの PR を選択します。
3. **Files changed** タブで生成コードをレビューします。
4. **Conversation** タブに戻り、workflow の承認が求められている場合は **Approve and run workflows** を選択します。

   ![ワークフローの承認と実行を行うボタン](../../../_images/shared-approve-workflows.png)

5. チェックが成功するまで確認します。
6. **Optional:** Codespace で Copilot が作成したブランチに切り替えて手動テストします。`<branch-name>` をブランチ名に置き換えます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

コメント ヘッダーや TSDoc doc comment が不足している場合は、PR の **Conversation** タブで Copilot に追加変更を依頼できます。

## アクセシビリティ機能をレビューする

最後に、custom accessibility agent が実装した機能をレビューします。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 で追加したライト モードの両方が含まれます。

1. リポジトリで **Pull Requests** を開き、**Add high contrast mode to website** のようなタイトルの PR を選択します。
2. Copilot がまだ作業中で **[WIP]** が付いている場合は、完了を待ちます。
3. **Files changed** タブを選択し、次の点を確認します。
   - モード切り替え用の UI component
   - 設定を保存する local storage
   - ハイ コントラストとライト モードの CSS / style
   - ARIA label やキーボード操作などのアクセシビリティ属性
   - モード切り替えを管理する JavaScript/TypeScript
4. **Conversation** タブに戻り、workflow の承認が求められている場合は **Approve and run workflows** を選択します。
5. **Optional:** Codespace で Copilot が作成したブランチをチェックアウトし、アプリを起動して両方の切り替えを試します。ページを再読み込みしても設定が維持されることも確認します。

問題や改善点がある場合は、これまでと同様にコメントで **@copilot** に更新を依頼します。

## オプション演習 - さらに作業を委任する

実際のバックログを Copilot cloud agent に任せて、別の作業に取り組む方法を試します。たとえば次の Issue を作成して割り当てます。

- ゲーム詳細ページに支援者向けフォームを作る。
- ゲーム一覧ページにページネーションを実装する。
- data-access helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。次のことを行いました。

- リポジトリの custom instruction file を確認し、cloud agent の出力に与える影響を確認しました。
- Copilot cloud agent に Issue を割り当て、非同期に環境を準備し、計画して実行する様子を確認しました。
- アクセシビリティ用 custom agent を作成して使い、ハイ コントラストとライト モードを追加しました。
- Copilot agents ページを Mission control として使い、作業中のセッションを監視して誘導しました。
- Copilot の PR をレビューし、`@copilot` に変更を依頼して、workflow を承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。ほかのハーネスでは、ここで学んだ内容を別の環境で試せます。

- [VS Code ハーネス](../../vscode/): IDE 内で Copilot Chat の agent mode と MCP 統合を確認します。
- [CLI ハーネス](../../cli/): Plan と Autopilot、agent skill、QA agent、Playwright MCP、Agent Merge、任意の `/delegate` を使ってターミナルから変更をリリースします。

自分のリポジトリでは、次の作業も試せます。

- cloud agent にリファクタリングやテスト範囲の拡張を依頼する。
- 別の分野の custom agent を作成する。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow のベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent firewall の構成][agent-firewall]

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
