---
title: "演習 4 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

[GitHub Copilot の custom agent][custom-agents-concept] を使うと、開発ワークフロー内の特定のタスクや分野に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown file を作成し、特定の作業を効果的に進めるための instruction、ベスト プラクティス、コード パターン、専門知識を指定します。たとえば、[WCAG][wcag] に沿ってアクセシビリティを確認する agent、安全なコーディング規約に従う agent、テスト パターンを維持する agent を作成できます。

Custom agent はプロジェクト内の `.github/agents` または個人用の `~/.copilot/agents` にある Markdown file で定義します。各 file には少なくとも `name` と `description` を含む YAML frontmatter を記述し、その後に agent の動作、専門知識、instruction を Markdown で記述します。

### Custom agent と agent skill の違い

Custom agent と [agent skill][agent-skills-concept] はどちらも主に Markdown file で定義し、AI に作業方法を指示します。分かりやすく言うと、**custom agent は作業者、skill はツール**です。

Custom agent は専用のコンテキストを持ち、skill やほかの agent を調整して作業できます。この演習では、アクセシビリティ用の custom agent がガイドラインに沿ってサイトをレビューし、更新します。その際、pull request のワークフローやテスト実行を支援する skill を呼び出すこともできます。

> [!NOTE]
> Custom agent の作り方に唯一の正解はありません。ほかの AI 活用と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング サイトを使えるようにしたいと考えています。ユーザーから、テキストと背景色のコントラストが十分でないため、現在のダーク テーマが読みにくいとの意見がありました。デザイン チームは、ユーザーが切り替えられるハイ コントラスト モードを求めています。

アクセシビリティの問題にすばやく対応するため、custom agent に機能を実装させます。

この演習では、次のことを行います。

- 既存のアクセシビリティ用 custom agent を確認します。
- Copilot Chat でその agent を使って、ハイ コントラスト モードを実装します。

## アクセシビリティ用 custom agent を確認する

アクセシビリティ用 custom agent はすでに作成されています。内容を確認して、Copilot に与えるガイダンスを把握しましょう。

まず Codespace に戻り、`main` からアクセシビリティ作業用のブランチを作成します。演習 3 の絞り込み PR とは分けて作業します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には `name` と `description` の frontmatter が必要です。

3. 続くセクションを読み、アクセシブルな Web サイトのコード生成に関する責任、ベスト プラクティス、HTML/CSS/JavaScript のコード例、よくある問題を確認します。

## Copilot Chat で custom agent を使う

VS Code の Copilot Chat ビュー下部にある agent 選択欄には、`.github/agents` で定義された custom agent が表示されます。選択すると、その agent の instruction とツールを使う会話を開始できます。

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。

1. Chat ビューの agent 選択欄で **Agent** を選びます。

   ![Chat ビューで agent を選択する画面](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部の agent 選択欄を開きます。既定では **default** が選択されています。
3. 一覧から **Accessibility agent** を選びます。

   ![Copilot の割り当て画面で Accessibility custom agent を選択するスクリーンショット](../../../_images/ex5-select-custom-agent.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調べ、変更を提案してプロジェクト ファイルを編集します。変更はファイル パスと差分とともに Chat に表示されます。
6. エージェントが変更したファイル数に応じて **Files changed** の表示が更新されます。

> [!NOTE]
> 処理には数分かかることがあります。Copilot は Astro component、CSS、関連テストなどのファイルを実際に更新します。次の演習では作業をレビューし、追加の指示を出します。

## まとめと次のステップ

Custom agent は特定のタスクや分野に特化した AI アシスタントです。チームの知識や標準を再利用できる agent にまとめる方法を学びました。

- Custom agent の定義を確認しました。
- Copilot Chat の agent mode で custom agent を使いました。

次は[エージェントの作業を監視して誘導し][next-lesson]、変更を確認しながら同じセッションにライト モードを追加します。

## リソース

- [Custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [Custom agent の構成][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントを監視して管理する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
