---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instruction][previous-lesson] |
|:--|

多くの組織では、未解決のセキュリティ問題、更新が必要なレガシ コード、時間がなくバックログに残った機能など、技術的負債に悩んでいます。GitHub Copilot cloud agent は、コードの更新や機能追加といった作業を自律的に実行できます。作業が終わると、人間がレビューできるドラフト PR を作成します。時間のかかる作業を任せることで、開発者はより大きな課題に集中できます。

この演習では、次のことを行います。

- コード生成の環境をカスタマイズします。
- 安全に操作する方法を確認します。
- Issue の範囲を明確にする重要性を学びます。
- Issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には、対処したい技術的負債があります。最初のサイトを作成した委託先がドキュメントを残しておらず、最初の作業としてアプリケーションのすべてのエクスポート関数に TSDoc doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに同じカテゴリの関連ゲームを表示し、受け入れテストで UX を確認したいと考えています。どちらも後回しにされやすいタスクですが、Copilot cloud agent に任せれば、別の作業に取り組みながら非同期で進められます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent][copilot-agents] は、人間の開発者と同様にバックグラウンドでタスクを進めます。[GitHub Issue を Copilot に割り当てる][assign-issue]と、Copilot は進捗を記録するドラフトのプルリクエストを作成し、環境を準備して作業を始めます。進行中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 適切な範囲の instruction の重要性

GitHub Copilot は魔法ではありません。タスクを適切に定義する必要があります。一見簡単な作業でも複雑な面があるため、[cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を明確にします。AI ペア プログラマーとして扱い、段階的に進めて学び、試し、改善してください。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリの custom instruction

これまでの演習で custom instruction を確認しました。cloud agent に作業を依頼する前に、リポジトリに用意された次のファイルを github.com または Codespace で読み、後で効果を確認できるようにします。

- `.github/copilot-instructions.md`: **Code standards** セクションで TypeScript と TSDoc doc comment の規約を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が `**/*.test.ts` file に instruction を適用することを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てたら、生成された PR に TSDoc doc comment、TypeScript 規約、コメント ヘッダーが反映されているか確認します。

## Cloud agent の開発環境を準備する

コードを作成するには、通常ツールや依存関係をインストールする環境が必要です。Copilot にタスクを割り当てる場合も同様です。

Cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` の[セットアップ ワークフロー][setup-workflow]を作成すると、作業前に必要なツールと依存関係を準備できます。このラボ用の設定では、Node.js、プロジェクトの依存関係、エンドツーエンド テスト用ブラウザー、移行と seed 済み SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *この手順*に必要な最小限の権限を設定します。Copilot の操作には専用のトークンが使われます。
    permissions:
      # 依存関係のインストールなどでセットアップ手順中にリポジトリを clone する場合は、`contents: read` 権限が必要です。clone しない場合は、手順の完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (現在、アプリ全体は Astro + Drizzle/libSQL で構成されています)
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

      # ビルドとテストでデータを利用できるよう、ローカル SQLite データベースを migrate して seed します。
      - name: Set up the database
        run: npm run db:setup
```

このファイルは一般的な GitHub Actions workflow と似ていますが、重要な点があります。

- `copilot-setup-steps` という 1 つの job があり、Copilot が PR 作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` を使うと、Copilot の実行を待たずにリポジトリの **Actions** タブから workflow を手動でテストできます。

## ドキュメントを追加する

多くのプロジェクトではドキュメントが古いか、まったくありません。こうした技術的負債は生産性を下げ、コードベースの保守や新しいメンバーの受け入れを難しくします。Copilot はドキュメント作成にも役立つため、Issue を cloud agent に割り当てます。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブ、**New issue**、**Blank issue** の順に選択します。
3. **Title** に `Code lacks documentation` と入力します。
4. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. **Create** を選択して Issue を作成します。
6. 右側の **Assign to Copilot** を選択します。

   ![Issue から Copilot を割り当てる操作](../../../_images/shared-assign-copilot.png)

7. **Assign** を選択します。

   ![Copilot の Issue 割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

8. **Pull Requests** タブを開き、`[WIP]: Code lacks documentation` のようなタイトルの PR を探します。見つからない場合は少し待ってからブラウザーを更新します。
9. 数分後に Copilot が作成した todo list を確認します。

> [!NOTE]
> Todo list の表示には数分かかる場合があります。Copilot は環境を作成し、プロジェクトを分析して、作業方法を検討しています。

10. todo list と、Copilot が実行する予定のタスクを確認します。
11. PR のタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
12. **View session** を選択します。

   ![Copilot のセッションを表示する操作](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するため、ブラウザーを再読み込みする必要がある場合があります。

13. ライブ セッションを確認します。Copilot がコードを調べ、状態を理解し、方針を検討して実装する過程が表示されます。

この作業には数分かかる場合があります。Copilot cloud agent の利点は非同期にタスクを実行し、その間に別の作業ができることです。2 つ目のタスクを割り当てたら、サイトに機能を追加する別の作業に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

Cloud agent が別の作業を進めている間に、自分のタスクを続けます。関連ゲームの表示も cloud agent に依頼します。

1. github.com のリポジトリに戻り、**Issues** タブを選択します。
2. **New issue**、**Blank issue** の順に選択します。
3. **Title** に `Show related games on the game details page` と入力します。
4. **Description** に次の要件を記載します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. **Create** を選択して Issue を作成します。
6. 右側の **Assign to Copilot** を選択します。

   ![Issue から Copilot を割り当てる操作](../../../_images/shared-assign-copilot.png)

7. **Assign** を選択します。

   ![Copilot の Issue 割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

Copilot が Issue に 👀 を表示したら、作業を開始したことを示しています。

![Copilot が Issue の作業を開始したことを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

完了後に確認できるため、常時監視する必要はありません。次は custom agent を確認して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] に Issue を割り当て、非同期で作業させる方法を学びました。技術的負債への対処、新機能の作成、framework 間のコード移行などに使えます。

- コード生成の環境をカスタマイズしました。
- 安全な操作について確認しました。
- Issue の範囲を明確にする重要性を学びました。
- Issue を Copilot に割り当てました。

次は、[custom agent を作成して使います][next-lesson]。Copilot cloud agent は MCP server も使用できます。また、前のモジュールで確認した custom instruction を利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow のベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: Custom agent →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
