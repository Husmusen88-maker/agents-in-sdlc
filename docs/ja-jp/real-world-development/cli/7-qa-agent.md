---
title: "レッスン 7 - QA agent を作成して使う"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill を使って自動チェックを実行し、Playwright MCP でブラウザー上の絞り込み機能を確認しました。次は、この機能を custom agent にまとめ、明確な QA プロセスを定義します。

このレッスンでは、次のことを行います。

- custom agent が instruction、skill、MCP ツールとどのように連携するかを確認します。
- 再利用可能な品質保証 profile を作成して確認します。
- QA agent を選択し、絞り込みの Issue に照らして指摘事項をレビューします。

## シナリオ

Tailspin Toys では、PR を開く前に、要件、コード品質、自動チェック、テスト範囲、ブラウザー上の動作を一貫した方法で確認したいと考えています。custom agent を使うと、QA の手順を調整し、再利用可能なレポートを作成できます。

## Custom agent とは

Custom agent は、Markdown profile で定義する Copilot の専門的な役割です。profile には、エージェントの目的、指示、利用できるツールを記述します。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

ここまでに使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの instruction はチームの標準を示し、`quality-checks` skill は繰り返し実行できるチェックをまとめ、Playwright MCP はブラウザー ツールを提供します。QA profile は、それらを使って要件を評価し、結果を報告するよう Copilot に指示します。既存の機能を置き換えるものではなく、別の会話も必要ありません。

## QA profile を作成する

機能の PR を開く前に、再利用できる QA profile の作成を Copilot に依頼します。profile では、確認項目と守るべき境界の両方を定義します。

1. Codespace に戻り、絞り込みの会話が Interactive モードであることを確認します。
2. 既定のエージェントに、次の custom agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Profile を確認する

新しいエージェントを使う前に、profile を確認して、Copilot が想定する QA の手順と境界を反映していることを確認します。これにより、検証だけを依頼したのに、エージェントが変更範囲を広げる事態を防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は任意ですが、含めるとエージェントの表示名が明確になります。
3. profile の指示を読み、QA が要件を起点とし、リポジトリの instruction に従い、`quality-checks` skill と Playwright MCP を使うことを確認します。
4. QA が根拠を示して報告し、実装コードを変更する前に確認を求め、変更を commit したり PR を開いたりしないことを確認します。
5. 必要な責任や境界が欠けている場合は、続ける前に既定のエージェントに修正を依頼します。

## Issue を基に QA を実行する

Copilot CLI は会話の開始時にプロジェクトの agent を読み込みます。profile を作成した後、同じ絞り込みの会話を再開し、QA を選択して、Issue と計画の内容を使えるようにします。

1. 次のプロンプトを入力してエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成直後のエージェントは、使用可能なエージェントの一覧に表示されない場合があります。その場合でも、上記のコマンドで有効にできます。

2. 次のプロンプトで QA agent に機能をレビューするよう依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を開始します。
4. 完了したら、レポートを確認します。

## まとめと次のステップ

再利用可能な専門的な役割を作成し、その結果を確認しました。このレッスンでは、次のことを行いました。

- custom agent が instruction、skill、MCP ツールとどう連携するかを確認しました。
- 再利用可能な品質保証 profile を作成して確認しました。
- QA agent を選択し、絞り込みの Issue に照らして指摘事項をレビューしました。

実装、skill の更新、QA profile、テスト、検証結果がそろいました。次は、[変更を機能 PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用 custom agent を作成する][create-agents]
- [Custom agent の構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
