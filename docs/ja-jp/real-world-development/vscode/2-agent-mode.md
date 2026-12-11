---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、複数ファイルの編集やテスト実行が必要になることがあります。必要なファイルを探し、変更し、テストを実行し、問題を調査して修正する作業を繰り返します。

Copilot Agent Mode は、IDE 内でより自律的に作業するための機能です。既存のプロジェクト構造を調べ、必要なファイルを更新し、テストなどのタスクを実行して、見つかった問題を修正します。ここでは Agent Mode を使ってサイトに機能を追加します。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けです。Agent mode は IDE 内で動作し、すばやいフィードバックと対話を可能にします。Cloud agent は Issue とプルリクエストを通じてチームの一員のように非同期で作業します。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定して変更を調整する方法。
- UI とデータ レイヤーをまたいで新機能を実装する方法。
- マージ前に Copilot が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと発行元による絞り込みを追加します。前の演習では publishers helper を作成しました。ここでは Copilot Agent Mode を使い、残りのデータ レイヤー、UI、テストを完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。Tailspin Toys は、開発者をテーマにしたボードゲームのクラウドファンディング サイトです。ゲームの一覧と詳細を表示します。サイトは Astro アプリケーション 1 つで構成され、ビルド時に静的 HTML を生成します。ページは frontmatter から Drizzle ORM を使ってローカル SQLite データベースを直接参照します。別の backend API や client-side UI framework はありません。再利用可能な data-access helper は `src/lib/` に置き、操作性は標準 DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

`npm run dev` タスクで Astro の開発サーバーを起動できます。

1. Codespace に戻ります。前の演習後、`main` に戻っているはずです。
2. Codespace 内でターミナルを開きます。<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. 絞り込み作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro のサーバーが起動すると、`http://localhost:4321` のような URL が表示されます。
5. ターミナルで Astro サーバーの URL `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。これは Web サーバーをホストする Codespace へのプライベート トンネルです。

### Web サイトを確認する

- **ホーム ページ**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。

テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に作成されます。Copilot に Issue を表示するよう依頼します。

1. Chat ビューの agent 選択欄で **Agent** を選びます。

   ![Chat ビューで agent を選択する画面](../../../_images/shared-chat-mode-selector.png)
2. 利用可能なモデルから **Claude Sonnet 4.5** を選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して Issue 一覧のコマンドを実行します。
5. Copilot が作成した一覧と優先順位を確認します。

## Instruction file を確認する

コード生成を依頼する前に、作業のコンテキストを Copilot に伝える [UI instruction][ui-instructions] を確認します。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加のアーキテクチャ、component 設計、テスト容易性、アクセシビリティの原則を確認します。
3. Astro、Tailwind CSS、Drizzle などのファイル種別に固有の instruction へのリンクを確認します。

> [!TIP]
> Instruction file からほかの instruction file やプロジェクト ファイルを参照できます。パスは instruction file の場所からの相対パスです。複雑なガイダンスを再利用しやすい単位に分け、例やテンプレートを示すのに役立ちます。

## 絞り込み機能を実装する

絞り込みを完成するには、データ レイヤーの処理、テスト、ゲーム一覧ページの UI を更新し、すべてのテストを通す必要があります。Copilot Agent Mode に依頼します。

1. Copilot の現在の会話を続けるか、**New Chat** を選択します。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI instruction file を選択する画面](../../../_images/ex3-select-instructions-file.png)
3. Chat ビューで **Agent** が選択されていることを確認します。
4. **Claude Sonnet 4.5** が選択されていることを確認し、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Copilot がプロジェクトを調べ、データ レイヤー、UI、テストを更新してテストを実行する様子を確認します。

   ![Copilot がプロジェクト ファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)
6. Copilot から求められたら **Continue** を選択してテストを実行します。処理の途中で一時的にテストが失敗する場合があります。Copilot は問題が見つからなくなるまで、コード生成とテストを繰り返します。

   ![Copilot Chat でテスト実行の許可を求めるダイアログ](../../../_images/ex3-agent-mode-run-tests.png)
7. 生成されたコードに問題がないか確認します。

   ![Copilot Agent Mode の変更提案を含む Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> Copilot を含む AI ツールが生成したコードは、必ずレビューしてください。

8. Web サイトを開いたブラウザーに戻り、新機能を試します。
9. コードをレビューして問題がないことを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

Agent Mode を使って Tailspin Toys の UI とデータ レイヤーに機能を追加しました。プロジェクトを調べて関連ファイルを特定し、変更とテストを行う方法を学びました。次は [Playwright MCP サーバーで機能をテストし、プルリクエストを作成します][next-lesson]。

### ボーナス演習 - ページネーションを実装する

ゲーム一覧が増えた場合に備え、ページネーションを追加するよう Copilot に依頼します。既存の instruction file を使い、ページ サイズをユーザーが選べるようにするか固定するかなど、希望する動作を具体的に伝えます。必要に応じて Copilot に追加の変更を依頼し、コンテキストを補足してください。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの用途][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
