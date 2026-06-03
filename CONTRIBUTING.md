# 貢献ガイド

![github-profile](https://user-images.githubusercontent.com/10350960/166113119-629295f6-c282-42c9-9379-af2de5ad4338.png)

- [Ways to contribute](#ways-to-contribute)
- [Finding an issue](#finding-an-issue)
- [Asking for help](#asking-for-help)
- [Pull request process](#pull-request-process)
- [Setting up the development environment](#setting-up-the-development-environment)
  - [Forking and cloning the project](#forking-and-cloning-the-project)
  - [Prerequisites](#prerequisites)
- [Signing commits](#signing-commits)

ようこそ 👋 MDN Web Docsへの貢献にご関心をお寄せいただきありがとうございます。参加を歓迎します！ 💖

始めるにあたって、私たちが見落としたり、うまく機能していると想定したりしているプロジェクト領域についてフィードバックをいただける最適な立場にあります。
以下を含みますが、これらに限定されません。

- 新しい開発環境のセットアップ中に見つかった問題
- ドキュメントの不足
- 自動化スクリプトのバグ

何か意味がわからない、または期待どおりに動作しない場合は、Issueを作成してお知らせください。

## 貢献の方法

次のようなさまざまな貢献を歓迎します。

- 新機能やコンテンツ提案。
- 問題の発見と報告。
- 既存のIssueへのフィードバック。
- コミュニティへの参加と質問への回答。
- ドキュメントやコードへの貢献。
- 個人のネットワークやソーシャルメディアでのプロジェクトの紹介。

## Issueを見つける

新しい貢献者向けに`good first issue`ラベルを付けたIssue、どの貢献者にも適した`help wanted`ラベルのIssueがあります。
Good first issueには、最初の貢献を成功させるための追加情報が含まれています。
Help wantedラベルのIssueは、プロジェクトの詳細に少し慣れてきたときに最適です。

これらのラベルが付いたIssueがない場合もありますが、それでも取り組める何かがある可能性があります。
どこから始めればよいかわからない、または適切なIssueが見つからない場合は、[Matrix](https://matrix.to/#/#mdn:mozilla.org)でお問い合わせください。喜んでお手伝いします。

取り組みたいIssueが見つかったら、「これに取り組みたいです」とコメントしてください。
「これに取り組みたいです」のようなコメントで問題ありません。
また、`@mdn/community`ハンドルを使ってコミュニティチームに言及すると、誰かが返信します。

## ヘルプを求める

貢献中に質問がある場合、優先順位の高い順に次のチャネルを使うのが最適です。

- [ディスカッションを開始](https://github.com/orgs/mdn/discussions)
- [Matrix](https://matrix.to/#/#mdn:mozilla.org)で質問したり、ディスカッションを宣伝したりしてください。
- Issueを作成し、`@mdn/community`ハンドルでコミュニティチームにタグ付けしてください。

## プルリクエストの手順

MDN Web Docsプロジェクトは、[プルリクエストガイドライン](https://developer.mozilla.org/en-US/docs/MDN/Community/Pull_requests)に文書化された明確なプルリクエスト手順を持っています。
プルリクエストに取り組む前に、この手順を読んで理解していることを確認してください。

## 開発環境のセットアップ

このプロジェクトをローカルマシンで実行するには、[Node.js](https://nodejs.org/en/)がインストールされている必要があります。
さらに、gitとGitHubへのアクセスが必要です。

### プロジェクトのフォークとクローン

開発環境をセットアップする最初の手順は、リポジトリを[フォーク](https://docs.github.com/en/get-started/quickstart/fork-a-repo)し、ローカルマシンに[クローン](https://docs.github.com/en/get-started/quickstart/fork-a-repo#cloning-your-forked-repository)することです。

### 前提条件

開始するには、次のものが必要です。

- [NVM](https://github.com/nvm-sh/nvm) または [Windows向けNVM](https://github.com/coreybutler/nvm-windows)
- [Node.js](https://nodejs.org/en/)（最新の安定版または2つ前までのバージョン）

### プロジェクトのビルド

上記をインストールし、リポジトリをクローンしたら、プロジェクトの依存関係をインストールします。

```bash
npm i
```

依存関係のインストール後、次のコマンドでプロジェクトを起動できます。

```bash
npm run devstart
```

## コミットの署名

すべてのコミットに署名して、作者の本人確認を行う必要があります。
GitHubには[署名付きコミットの設定](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)に関する詳細なガイドがあります。
行き詰まった場合は、[ヘルプを求める](#asking-for-help)を参照してください。
