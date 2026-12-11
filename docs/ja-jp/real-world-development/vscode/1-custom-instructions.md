---
title: "演習 1 - custom instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使う際はコンテキストが重要です。タスクの進め方や、Copilot が知っておくべき背景を伝える方法はいくつかあります。主な方法の 1 つが [instruction file][instruction-files] です。コード生成の指針を伝えることで、Copilot に必要なコードだけでなく、その作成方法も示せます。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位の instruction file を確認します。
- 既存の instruction を使って、絞り込み用の publishers helper を生成します。
- `.github/copilot-instructions.md` に新しいリポジトリ標準を追加します。
- 同じプロンプトを再実行し、生成コードが新しい標準に従うか確認します。
- 次の演習で Copilot が更新後のガイダンスを使えるよう、instruction と最初のデータ部分を `main` に commit します。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は非決定的に動作します。この演習の目的は、instruction の更新後に動作がどう変化するかを確認することであり、出力を一字一句一致させることではありません。

## Instruction file

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインがあります。データ レイヤーにはユニット テストが必要で、UI はダーク モードでモダンな見た目にし、コードには TSDoc doc comment とファイルの役割を説明するコメントを追加します。Instruction file を使うと、Copilot がこうしたプラクティスに沿って作業できます。

### Custom instruction

Custom instruction では、コーディング規約、ライブラリ、コメントの形式など、Copilot にコンテキストや好みを伝えます。instruction はリポジトリ全体にも、特定のファイル種別にも適用できます。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送信される単一の instruction file です。技術スタック、プロジェクトの概要、ベスト プラクティスなど、プロジェクト全体に関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、TypeScript や Astro などの言語、UI component やユニット テストなどのタスクに固有のガイダンスを記載します。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成に使われます。コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準に基づく instruction file][custom-instructions-support]もサポートしています。

### Instruction file を管理するためのベスト プラクティス

- `copilot-instructions.md` にはプロジェクトの説明、構造、全体に適用する標準を記載します。
- `*.instructions.md` は、ユニット テスト、Astro component、データ レイヤーなどのファイル種別や、特定のタスクに使います。
- 自然な言葉で明確に記述し、望ましいコードと望ましくないコードの例を示します。

唯一の正解はありません。プロジェクトに合った方法を試してください。

> [!TIP]
> VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、各環境で instruction file の生成を Copilot に依頼できます。テンプレートを探す場合は、instruction、custom agent などの資料が集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

1. `.github/copilot-instructions.md` を開き、プロジェクトの概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** を確認します。**Code standards** 内の **GitHub Actions Workflows** のガイダンスも確認してください。
2. `.github/instructions` を開き、Astro、Drizzle データ レイヤー、テストなどの instruction を確認します。
3. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は、instruction の適用対象を決める repo root 相対の glob です。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象です。
4. `.github/instructions/drizzle.instructions.md` の末尾で、ほかの instruction や既存ファイルへのリンクを確認します。リンク先は repo root ではなく、この instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** には標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次に TSDoc doc comment とファイル コメントのルールを追加します。

## 変更用のブランチを作成する

1. Codespace に戻り、新しいターミナルを開きます。<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
2. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction の更新前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は手順で案内します。

現在の instruction の状態でプロンプトを実行し、結果を確認してから instruction を更新し、同じプロンプトを再実行します。

1. 前の演習で開いたエディター タブを閉じます。
2. `src/lib/publishers.ts` を開き、helper の配置場所を Copilot に伝えます。
3. Chat ビューの agent 選択欄で **Agent** を選びます。

   ![Chat ビューで agent を選択する画面](../../../_images/shared-chat-mode-selector.png)
4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを確認し、helper とテストなどのファイルを更新します。
6. helper が型付き関数であり、最初の引数に `db` client を受け取り、型付き publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 生成コードに TSDoc doc comment とファイルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、instruction がなくても doc comment を追加する場合があります。その場合も問題ありません。instruction 更新後に一貫性が高まることが重要です。

## 新しいリポジトリ標準を追加する

1. `.github/copilot-instructions.md` を開きます。
2. 27 行目付近にある **Code formatting requirements** を確認します。生成された helper に doc comment がなかった理由は、この時点でコード内ドキュメントのルールがないためです。
3. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

## プロンプトを再実行して変化を確認する

1. Copilot Chat で **New Chat** を選択し、以前の会話をクリアします。
2. `src/lib/publishers.ts` を開いて Copilot が対象ファイルに注目できるようにします。
3. 同じプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. ファイルの先頭に、次のようなコメントがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に、次のような TSDoc comment があることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

更新後のファイルはそのまま残します。次の演習では、このデータ部分を土台として使います。

## instruction を commit してブランチを push する

1. ターミナルで変更を確認します。

   ```bash
   git status
   ```

2. instruction と helper の変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチを push したら、バックログのドキュメント標準に関する Issue と関連付けたプルリクエストを作成します。接続済みの GitHub ツールを使って、Issue の検索、PR の作成、マージを Copilot に依頼できます。

> [!NOTE]
> この演習では初めて Copilot に GitHub 上の操作を依頼します。テンプレートには GitHub ツールがすでに設定されています。Copilot が初めてツールを使うときに VS Code でサインインが求められた場合は、案内に従ってください。接続の仕組み (Model Context Protocol) は後の演習で学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Chat ビューを開き、agent 選択欄で **Agent** を選びます。
3. 次のプロンプトを使い、instruction 更新と publishers helper の土台を説明して Issue を閉じる PR を作成するよう依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探し、PR を作成します。
5. GitHub 操作の許可を求められた場合は、コマンドを確認して適切に **Allow** を選択します。
6. PR が作成されたら、マージしてローカル ブランチを `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

## まとめと次のステップ

この演習では、プロジェクトの instruction が Copilot にコンテキストを与える方法を確認し、custom instruction と最初のデータ部分を作成しました。次は、[agent mode で絞り込み機能を実装します][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
