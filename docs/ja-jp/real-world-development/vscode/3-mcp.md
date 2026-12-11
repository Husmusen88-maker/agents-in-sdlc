---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agent →][next-lesson]

agent mode で絞り込み機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動くことを確認します。**Playwright MCP server** を接続し、Copilot にブラウザーを操作させて機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と MCP server が Copilot のツールを拡張する方法を学びます。
- Playwright MCP server を workspace に追加します。
- Copilot にブラウザーで絞り込み機能をテストさせます。
- ブランチを公開し、絞り込みのプルリクエストを作成します。

## Model Context Protocol (MCP) とは

MCP は、Copilot がエディターの外にあるツールやサービスと通信するための標準的な方法です。MCP server を使うと、AI agent はリソースを通じて最新情報にアクセスし、ツールを使ってユーザーに代わる操作を実行できます。

MCP server は agent と外部ツールの橋渡しをします。GitHub MCP server は GitHub リポジトリ、Issue、プルリクエストの API を提供し、Playwright MCP server は Web ページの移動、フォームの入力、ボタン選択などのブラウザー操作を提供します。GitHub の [MCP registry][mcp-registry] で、ほかの server も確認できます。

> [!CAUTION]
> MCP server はほかの依存関係と同様に扱ってください。利用前にソース コードと発行元を確認し、セキュリティへの影響を検討します。信頼できる MCP server のみを使い、機密リソースや操作へのアクセスには注意してください。

![agent mode とコンテキスト、LLM、ツール (MCP server と VS Code 拡張機能が提供するツールを含む) の連携を示す図](../../../_images/ex1-mcp-diagram.png)

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code workspace で利用する MCP server を構成します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` server がすでに設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

テンプレートに含まれるこの設定により、前の演習で Copilot が Issue のバックログを読み取れました。[リモート GitHub MCP server][remote-github-mcp-server]を使うため、ローカルへのインストールは不要です。VS Code が HTTP で接続し、初回利用時に GitHub で認証します。

## Playwright MCP server を追加する

[Playwright MCP server][playwright-mcp-server] を使うと、Copilot が操作できるブラウザーを利用できます。

1. `.vscode/mcp.json` の `github` と同じ階層に `playwright` entry を追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

`github` server はリモートですが、`playwright` はローカル server です。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを実行する指定です。デスクトップ画面がない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys ではエンドツーエンド テストに Playwright を使っているため、必要なブラウザーはすでにインストールされていることが多いです。ブラウザーが見つからないと Copilot が報告した場合は、`npx playwright install chromium` を実行して再試行します。

## Server を起動して信頼する

VS Code は必要に応じて MCP server を起動します。初めて server のツールを使うときに、VS Code が起動して信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` entry の上にある **Start** を選択し、server を起動して設定を確認します。
2. 信頼の確認が表示されたら、設定を確認して server を信頼します。

手動で起動するのは任意です。スキップした場合は、次の手順で Copilot がツールを使う際に VS Code が起動と信頼確認を行います。

## 絞り込み機能をテストする

Playwright MCP server を使うと、エージェントにブラウザーでページを開き、移動し、フィルターを適用させて、結果を報告させられます。ページの [accessibility tree][playwright-mcp-server] を使うため、エージェントはスクリーンショットではなく、ラベル付きのボタン、リンク、リスト項目などを確認します。機能確認とともに、アクセシビリティの基本的な確認にもなります。

アプリを起動して server を接続したら、次のプロンプトで機能を確認します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server でブラウザーを起動し、手順を実行して結果を報告します。Issue の受け入れ条件に照らして確認します。問題があれば、プルリクエストを開く前に追加の質問をするか、コードの修正を依頼します。

> [!NOTE]
> テスト時にはアプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送信する前に再起動します。Playwright MCP server の初回利用時にブラウザーのダウンロードが必要な場合があります。見つからないと報告されたら、`npx playwright install chromium` を実行して再試行します。

## ブランチを公開してプルリクエストを作成する

機能の動作を確認したら、チームのレビューに向けて `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot の変更を確認します。

   ![Copilot が変更したファイルを表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンを使って commit message を生成します。
4. **Publish** を選択してブランチをリポジトリに push します。

## プルリクエストを作成する

github.com や GitHub CLI から PR を作成することもできます。ここでは GitHub ツールを使って、Copilot に関連 Issue を探し、PR を作成してもらいます。

1. Copilot Chat パネルで **New Chat** を選択します。
2. GitHub ツールを使えるよう、agent 選択欄で **Agent** を選びます。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. **Continue** を選択して Copilot に必要な操作を許可します。GitHub ツールを初めて使うときは認証が求められることがあります。
5. Copilot が Issue を検索し、適切な Issue と関連付けて PR を作成したことを確認します。
6. Copilot が生成したリンクで PR をレビューします。まだマージしないでください。

## まとめと次のステップ

MCP server が Copilot のツールを拡張する仕組みを学び、Playwright MCP でブラウザー上の機能をテストして、ブランチを公開し PR を作成しました。次は、アクセシビリティのような作業に取り組む [custom agent を作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
