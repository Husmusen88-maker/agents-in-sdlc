---
title: "演習 3 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

[GitHub Copilot の custom agent][custom-agents-concept] を使うと、開発ワークフロー内の特定のタスクや分野に適した AI アシスタントを作成できます。リポジトリの `.github/agents` に Markdown file を作成し、作業を効果的に進めるための instruction、ベスト プラクティス、コード パターン、専門知識を指定します。たとえば、[WCAG][wcag] に沿って確認するアクセシビリティ agent、安全なコーディングを確認するセキュリティ agent、テスト パターンを守るテスト agent を作成できます。

Custom agent はプロジェクト内の `.github/agents` または個人用の `~/.copilot/agents` にある Markdown file で定義します。各 file には `name` と `description` を含む YAML frontmatter と、agent の動作や指示を記述する Markdown prompt が含まれます。

### Custom agent と agent skill の違い

Custom agent と [agent skill][agent-skills-concept] はどちらも Markdown file で定義し、AI に作業方法を指示します。分かりやすく言うと、**custom agent は作業者、skill はツール**です。

Custom agent は専用のコンテキストを持ち、skill やほかの agent を調整して作業します。このラボのアクセシビリティ agent は、アクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その際、pull request のワークフローやテスト実行を支援する skill を利用できます。

> [!NOTE]
> Custom agent の作り方に唯一の正解はありません。環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング サイトを使えるようにしたいと考えています。ユーザーから、テキストと背景色のコントラストが十分でないため、現在のダーク テーマが読みにくいとの意見がありました。デザイン チームは、ユーザーが切り替えられるハイ コントラスト モードを求めています。

アクセシビリティは重要なため、専用の custom agent を使って機能をすばやく作成します。

## アクセシビリティ用 custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Codespace に戻り、内容を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には `name` と `description` の frontmatter が必要です。

3. アクセシブルな Web サイトのコード生成に関する責任、ベスト プラクティス、HTML/CSS/JavaScript のコード例、よくある問題を確認します。

## Issue を作成して割り当てる

Mission control は、環境内のエージェントを操作する場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、追加の指示を出せます。まず、ハイ コントラスト モードの作成を依頼します。

1. リポジトリを開きます。
2. **Issues**、**New issue**、**Blank issue** の順に選択します。
3. **Title** に `Add high contrast mode to website` と入力します。
4. **Description** に次を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. **Create** を選択して Issue を作成します。
6. 右側の **Assign to Copilot** を選択します。
7. 一覧から **Accessibility agent** を選び、**Assign** を選択します。

   ![Cloud agent の割り当て画面で、custom agent の一覧から Accessibility を選択しているスクリーンショット](../../../_images/ex5-select-custom-agent.png)

Copilot はバックグラウンドで作業を始めます。

## まとめと次のステップ

[Custom agent][custom-agents] は特定のタスクや分野に適した AI アシスタントです。チームの専門知識や標準を再利用できる agent にまとめる方法を学びました。

- Custom agent の定義を確認しました。
- Issue を custom agent に割り当てました。

Copilot がハイ コントラスト モードを実装する間に、次は [Mission control でセッションを監視して誘導します][next-lesson]。

## リソース

- [Custom agent について][custom-agents]
- [組織で custom agent を使う準備をする][org-custom-agents]
- [Enterprise で custom agent を使う準備をする][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントを監視して管理する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
