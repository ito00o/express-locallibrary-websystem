# express-locallibrary-tutorial

Node/Expressで書かれたチュートリアル「ローカルライブラリ」Webサイト。

---

このWebアプリケーションは、小さな地域図書館のオンラインカタログを作成し、利用者が利用可能な本を閲覧したり、アカウントを管理したりできるようにします。

![A UML diagram showing the relation of database entities in this example repository](https://raw.githubusercontent.com/mdn/express-locallibrary-tutorial/main/public/images/Library%20Website%20-%20Mongoose_Express.png)

詳細は関連する[MDNチュートリアルのホームページ](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Tutorial_local_library_website)をご覧ください。

> **注意** このリポジトリの[authブランチ](/../../tree/auth)は、ユーザー認証と認可を備えたサポート対象外かつドキュメント化されていないライブラリのバージョンを実装しています。これは一部のユーザーにとって有用な出発点になるかもしれません。

## クイックスタート

このプロジェクトをローカルで起動するには、次の手順を実行してください。

1. [Node.js](https://wiki.developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/development_environment) の開発環境をセットアップします。
2. Nodeがセットアップできたら、このリポジトリをクローンしたルートでプロジェクトをインストールします。

   ```bash
   npm install
   ```

3. 環境に応じたコマンドラインシェルでチュートリアルサーバーを起動します。

   ```bash
   # Linux terminal
   DEBUG=express-locallibrary-tutorial:* npm run devstart

   # Windows Powershell
   $ENV:DEBUG = "express-locallibrary-tutorial:*"; npm start
   ```

4. ブラウザで <http://localhost:3000/> を開き、ライブラリサイトにアクセスします。

> [!NOTE]
> このライブラリは、[MongoDB Atlas](https://www.mongodb.com/cloud/atlas) 上のデフォルトMongoDBデータベースを使用します。
> 自分でコードを試す場合は、別のデータベースを使用してください。

## 貢献について

このプロジェクトは、[MDNのチュートリアル](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Tutorial_local_library_website)のすべての手順を丁寧に実行した結果です。
MDNまたはこのプロジェクトへの変更は同期される必要があります。
一般的に、MDNに送信する前にここで変更を実装する方がよいでしょう。

PRを送信する前に、テストが通ることを確認してください。

```bash
npm test
```
