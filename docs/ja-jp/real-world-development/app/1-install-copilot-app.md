---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップ アプリケーションです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。自分だけで作業するのではなく、複数のエージェントをそれぞれ独立したワークスペースで並行して動かし、繰り返し作業を自動化するワークフロー向けに設計されています。Node.js をインストールし、プロジェクトの準備ができたので、次は app をインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- 作成した GitHub リポジトリからプロジェクトを app に追加します。
- テンプレートが用意したバックログを含め、ワークスペースの使い方を確認します。
- app について知るため、クイックチャットを試します。

## シナリオ

チームでは、増え続けるバックログに対応するため AI エージェントを導入しています。Copilot app では、Issue を選び、エージェントを実行し、変更をレビューして、プルリクエストをマージする作業を一か所から指示できます。このレッスンで app をインストールして接続し、プロジェクトについての会話を始める準備をします。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) を利用してください。Copilot Business または Copilot Enterprise の場合、管理者は **GitHub Copilot app** policy を有効にしておく必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使うには、まずインストールします。Windows、macOS、Linux 向けのバージョンがあります。アプリをインストールして認証し、Tailspin Toys リポジトリを追加します。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用しているプラットフォーム向けの app をダウンロードし、ページに記載された手順でインストールします。
3. インストール後、app を開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインします。データ所在地を使用する GitHub Enterprise Cloud の場合は **GitHub Enterprise Cloud** を選択し、求められたら `*.ghe.com` の hostname を入力します。

   GitHub Enterprise Server を使用する場合は、まずクラウド アカウントで初期設定を完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]にあるとおり、ブラウザーで app を承認します。

5. 初期設定中にリポジトリを選ぶ画面が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選びます。リポジトリの選択をスキップして、初期設定後に追加することもできます。
6. 求められたらテーマを選択し、初期設定を完了します。
7. サイドバーの **Sessions** にリポジトリが表示されているか確認します。表示済みの場合、再度追加する必要はありません。
8. まだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで記録した所有者とリポジトリ名を入力します。
9. サイドバーにリポジトリが表示されたことを確認します。このレイアウトでは `tailspin-toys` のようなリポジトリ フォルダーが **Sessions** の下にまとまり、その下に個々のセッションが表示されます。

## Workspace の使い方を確認する

プロジェクトを接続したら、アプリの使い方を確認します。サイドバーには主に次の領域があります。

- **New** - 新しい Copilot chat セッションを開始します。
- **Pull requests** - app の GitHub 統合でプルリクエストを表示します。app を離れずに一覧の確認や filter、CI status の確認、レビューができます。
- **Issues** - app の GitHub 統合で Issue を表示します。一覧の確認や絞り込み、Issue からのセッション開始ができます。
- **Automations** - スケジュールまたはオンデマンドで実行する保存済みのエージェント タスクです。todo リストや定期的なプロジェクト保守など、手間のかかる作業を任せるのに便利です。まとめでは次の学習先として紹介し、ここで追加の演習は行いません。
- **Customize** - MCP サーバー、プラグイン、スキルなどのコンポーネントを追加し、Copilot app の機能を拡張します。Playwright MCP の設定で使用します。
- **Chats** - 独自のブランチやワークスペースを必要としない、質問やブレインストーミング向けの軽い会話です。最初のチャットを始めると表示されます。表示されていない場合は、**Sessions** の横の **+** から最初のチャットを開始します。
- **Sessions** - リポジトリ フォルダーとエージェント セッションをまとめます。`tailspin-toys` のようなリポジトリ名を選ぶとリポジトリの画面が開き、その下のセッションを選ぶと会話に戻ります。各セッションは独立したワークスペースで実行されるため、変更を競合させずに複数を同時に実行できます。最初のセッションは星評価を追加するときに作成します。

ワークショップを進めながらワークスペースの使い方を確認します。

> [!TIP]
> 迷ったときは Copilot に質問してください。操作方法がわからない場合や、実現可能かどうか知りたい場合に役立ちます。

### 用意されたバックログを確認する

多くのプロジェクトにはバックログがあり、Tailspin Toys も例外ではありません。テンプレートから作成したときに用意されたバックログを確認します。

1. サイドバーの **Sessions** にある Tailspin Toys のリポジトリ フォルダーを選びます。フォルダー内の個別セッションではありません。リポジトリ上部のナビゲーションで **Issues** を選択します。
2. Issue 番号を決めつけず、次のタイトルを探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Issue を選択して内容を読みます。各 Issue からエージェント セッションを開始できます。最初の小さな変更を終えた後、絞り込みの Issue から作業します。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。別のリポジトリの作業項目も確認する場合は、そのリポジトリを app に追加してください。

## クイックチャットを試す

アプリに慣れるには、アプリ自体について質問してみましょう。**クイックチャット**では、ブランチや worktree を作らずに質問やブレインストーミングができます。セッションを必要としない簡単な質問に適しています。

1. サイドバーの **Chats** の横にある **+** を選び、新しいチャットを開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横にある **+** から最初のチャットを開始します。開始後に **Chats** が表示されます。
2. app 自体のセッションの仕組みについて質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各セッションは独立した git worktree で動くため、変更を競合させずに複数のエージェントを並行して実行できます。会話は続けられ、いつでも新しいチャットを開始できます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続してワークスペースを確認しました。次のことを学びました。

- app をインストールして GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- ワークスペースの使い方を確認し、**Issues** で用意されたバックログを見つける。
- クイックチャットでその場の簡単な質問をする。

次は[最初のエージェント セッションを開始し][next-lesson]、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使用を開始する][getting-started]
- [GitHub Copilot app でエージェント セッションを使う][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
