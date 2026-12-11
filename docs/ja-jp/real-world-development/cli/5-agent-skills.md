---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズして、絞り込み機能の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。ここまで、手動でコードを確認し、instruction file を使って標準に沿うようにしてきました。テスト、lint、そのほか継続的インテグレーション (CI) の作業には、**agent skill** が適しています。Skill は、こうした操作を正しく実行する方法を Copilot に伝えます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果のレポート形式をカスタマイズします。
- Skill を再読み込みして実行します。

## シナリオ

Tailspin Toys はユニット テスト、lint、型チェックに `quality-checks` skill を使っています。チームでは結果を読みやすくするため、レポートの形式を改善したいと考えています。

## Instruction、script、resource

Agent skill は、再利用できるタスクの instruction、実行可能な script、補助 resource をまとめ、agent が必要に応じて読み込むものです。Skill は、名前の付いたフォルダーと、その中の `SKILL.md` file で構成されます。Markdown には、skill の名前と説明を定義する frontmatter、skill の概要、呼び出すべきタイミングのガイダンスを記載します。必要に応じて、script やほかの resource 用のサブフォルダーを追加できます。

> [!NOTE]
> Skill に追加のフォルダーやファイルが必須なわけではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにあるコマンドを使うため、`SKILL.md` だけで構成されています。

Skill は、チームで共有して再利用するためにプロジェクトの `.github/skills` に配置するか、ユーザーの `~/.copilot/skills` に配置できます。

## Skill を確認する

Tailspin Toys チームがユニット テスト、lint、型チェックに使う `quality-checks` skill を確認します。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 冒頭の `name` と `description` を読みます。説明により Copilot は skill を呼び出すタイミングを判断します。
3. instruction を読み、テストと lint の手順を確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更前に Skill を実行する

Skill は Copilot CLI から直接呼び出すことも、自然言語で実行を依頼することもできます。3 種類のチェックを実行してもらいます。

1. Interactive モードの絞り込み会話に戻ります。
2. 次の prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行したチェック、成功したかどうか、ツールが報告した内容を明確にするため、skill にレポートの形式を追加します。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションをファイルの末尾に追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルを保存します。

## 更新した Skill を実行する

会話を再起動せずに、Copilot CLI で編集済みの skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどと同じ prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。このレッスンでは、次のことを行いました。

- ユニット テスト、lint、型チェックを実行する `quality-checks` skill を確認しました。
- 結果のレポート形式をカスタマイズしました。
- Skill を再読み込みして実行しました。

この変更は絞り込み機能の PR に含めます。次は、[Playwright MCP server を使って Copilot に Web サイトを操作させます][next-lesson]。

## Skill の例

次のコミュニティ資料は参考例であり、このレッスンで追加作業を依頼するものではありません。

- [Agent Skills specification][skill-spec]
- [Contribution workflow: `make-repo-contribution`][contribution-example]
- [Requirements documents: `prd`][prd-example]
- [Diagrams and a bundled export script: `drawio`][drawio-example]
- [Browser testing: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
