---
title: "演習 1 - Custom instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う際はコンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景がある場合は、その情報を利用できるようにします。[Instruction file][instruction-files] では、必要な作業だけでなく、その進め方も伝えられます。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位の instruction file が、Copilot にプロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を伝える方法を確認します。
- `.github/copilot-instructions.md` に新しいリポジトリ標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスと異なり、この演習では instruction 更新前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期で作業するため、リアルタイムの比較が難しいためです。後の演習で cloud agent が作成した PR をレビューするときに、instruction の影響を確認します。

## Instruction file

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインがあります。

- データ レイヤーには必ずユニット テストを用意します。
- UI はダーク モードで、モダンな見た目にします。
- コードのドキュメントには TSDoc doc comment を使います。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加します。

Instruction file を使うと、Copilot がこれらのプラクティスに沿って作業できます。

### Custom instruction

Custom instruction では、コーディング規約、ライブラリ、コメントの形式など、Copilot にコンテキストや好みを伝えます。リポジトリ全体にも、特定のファイル種別にも instruction を作成できます。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送信される単一の instruction file です。技術スタック、プロジェクトの概要、ベスト プラクティスなど、ほとんどのリクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、TypeScript や Astro などの言語、UI component やユニット テストなどのタスク向けのガイドラインを記載します。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成に使われます。コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの instruction と、`applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準に基づく instruction file][custom-instructions-support]もサポートしています。

### Instruction file を管理するためのベスト プラクティス

- `copilot-instructions.md` には、プロジェクトの説明、構成、全体に適用する標準を記載します。
- `*.instructions.md` は、ユニット テスト、Astro component、データ レイヤーなどのファイル種別や、特定のタスクに使います。
- 自然な言葉で明確に記述し、望ましいコードと望ましくないコードの例を示します。

> [!TIP]
> VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、Copilot に instruction file を生成させる方法は環境によって異なります。instruction file のテンプレートを探す場合は、[awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

1. `.github/copilot-instructions.md` を開き、プロジェクトの概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** のガイダンスも確認してください。
2. `.github/instructions` を開き、Astro、Drizzle データ レイヤー、テストなどの instruction を見ます。
3. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は、repo root からの相対 glob を使って適用対象を指定します。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象です。
4. `.github/instructions/drizzle.instructions.md` の末尾で、`unit-tests.instructions.md` などの instruction file やプロジェクト内のファイルへのリンクを確認します。パスは repo root ではなく、この instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次に TSDoc doc comment とファイル コメントのルールを追加します。

## 新しいリポジトリ標準を追加する

ここでは `.github/copilot-instructions.md` に、コード内の TSDoc doc comment とファイル レベルのコメント ヘッダーを追加するルールを設定します。cloud agent は、このハーネスの後半で割り当てる Issue に取り組む際、このルールを読み取ります。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開きます。
3. 27 行目付近の **Code formatting requirements** セクションを探します。現在はコード内ドキュメントのルールがありません。
4. 次の Markdown を既存の標準の直後に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. `copilot-instructions.md` を保存します。

> [!TIP]
> Instruction file は、全体的なガイダンス用の `.github/copilot-instructions.md` と、特定の言語、ファイル種別、タスク向けの `*.instructions.md` として作成できます。ここで追加した doc comment のようなプロジェクト全体の標準は、リポジトリ レベルのファイルに記載します。

## Instruction の更新を commit、push、マージする

Cloud agent は、Issue が対象とするブランチの instruction file を読み込みます。次の演習で Issue を割り当てると cloud agent は `main` からブランチを作るため、更新した instruction を `main` にマージしておく必要があります。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成してマージします。

> [!TIP]
> このワークショップでは実際の作業方法に近づけるためにブランチを使います。直接 `main` で作業する場合は、ブランチ手順を省略して `main` に commit してもかまいません。

## まとめと次のステップ

Instruction file から Copilot がコンテキストを取得する仕組みを確認し、リポジトリ全体に適用する標準を追加しました。残りのハーネスで cloud agent が作成する PR をレビューすると、この標準の効果を確認できます。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [Custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けの custom instruction をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
