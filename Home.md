### 採用担当の方へ。お忙しい中ポートフォリオを閲覧して頂きありがとうございます。

***

* ###  成果物-記事投稿サービス
https://frozen-reef-18648.herokuapp.com/



* ログイン名[user]
* パスワード[node]


> ご自由に書き込みや削除をして動作確認してみてください。
 
ソースコードリポジトリ

https://github.com/seri1234/product

### 動作確認環境

PC chromeバージョン: 71.0.3578.80　　スマホ iOS版 chromeバージョン47.02526.107

> 注...閲覧者様にログイン機能を使っていただくためbasic認証で実装してあります。ログアウト機能はステータスコード401を返すことで実現してありますが、chrome以外だとログアウト機能が上手く機能しない可能性があるため（basic認証の仕様）、ブラウザにはchromeの使用を推奨します）。


***

## 作品の説明
### 記事投稿サービス
・記事を自由に閲覧、投稿、削除できるサービスです。投稿と削除機能については認証機能を使い、パスワードをかけています

### 製作期間
5日間

### なぜ記事投稿サービスを作ろうと思ったのか

メディア系のサービスは多くのweb系の会社で使われ、技術的にもweb系において広く使われる基本的な要素が多いため、開発で得た知見は仕事に活かせる可能性が高く、潰しが利きやすいと判断しました。
また、将来的に自分で技術ブログを書きたいと思っているので、その際自作できたら良いかなと。

****
### 設計
・要件定義
以下の機能要件を実装したい

* 記事一覧表示機能
* 記事投稿機能
* 記事削除機能
* 管理ユーザログイン機能
* 管理ユーザログアウト機能

ページURL設計一覧


|メソッド| 画面 | URL  | 説明 |
|:---|:---|:---|:---|
| GET |トップ |/ |トップページ。過去の記事を一覧表示。誰でも閲覧可能 |
| GET |記事投稿画面 |/posts|ログイン後、記事を新規投稿できる。|
| GET |記事削除画面|/delete|ログイン後、過去の記事を削除できる |
| GET |ログアウト|/logout|ログアウト|

Web API　URL設計の一覧

| メソッド | URL | 説明 |
|:---|:---|---:|
|POST|/posts/new |記事投稿機能 |
|POST|/delete/delete |記事削除機能 |



***


### 使用した言語、技術要素
* 開発,仮想環境   vagrant VirtualBox ubuntu, VisualStudioCode, Rlogin
* 言語,FW	    node.js/Express,JavaScript(ES6),HTML/CSS(pug/旧jade,Bootstrapレスポンシブデザインへの対応)
* DB		    PostgreSQL,O/RマッパーSequelize
* ホスティングサービス  　Heroku
* コード/バージョン管理サービス   Git/GitHub
* セキュリティの強化 helmetモジュール(X-Powered-Byヘッダ情報の除去)
* 単体/統合テスト　　　　mocha/supertest





### 技術の選定理由

* 言語...

 成果物として一つのサービスをデプロイする必要があるので、フロントエンドとサーバサイドを学ぶ必要がある。
 その際、JavaScript一種類で両方作れるnode.jsが最初に学ぶ言語/プラットフォームとして効率的と判断しました。node.jsは求人も一定の需要があり、またC10K問題 解決のために比較的高速で動き、多数のアクセスを捌くのに向く特性に興味を持ちました。



* ホスティングサービス...

 個人利用なら無料無料で使える上、node.jsに対応しているHerokuに決定しました。
 オートスケール機能もあり、HTTPS の提供でセキュアなのもいいです。



* データベース...

 HerokuデフォルトSQLのためPostgreSQLにしました。


***

### 今回の学習に使った書籍、webサイト、オンラインプログラミング学習サービス
 書籍
 * サーバサイドJavaScript Node.js入門
 * イラスト図解式 この一冊で全部わかるWeb技術の基本
 * Webを支える技術 ―― HTTP，URI，HTML，そしてREST

webサイト
 * N予備校　プログラミング入門 Webアプリコース　　https://www.nnn.ed.nico/pages/programming/
 * Qiita    https://qiita.com/
 *  Stack Overflow  https://ja.stackoverflow.com/
 * node.js公式ドキュメント　　https://nodejs.org/en/docs/
 * Express公式ドキュメント　　https://expressjs.com/en/4x/api.html
 * pug公式ドキュメント　　　　https://pugjs.org/api/getting-started.html
 * Sequelize公式ドキュメント　 http://docs.sequelizejs.com/

***

### 今後勉強したい興味のある言語、技術要素
Go,Scala,Ruby,Kotlin,CI/CD,docker,CDN,AWS,GCP,GAE,機械学習

### 勉強中の言語、技術、付け足したい機能

Ruby on Rails,python

より高度な単体/統合テスト、より複雑なデータベース設計、セキュリティ、ページネーション機能






* 機械学習　

また業務では使うことは無いかもしれませんが機械学習,AIにも興味があり、まだほんの触り程度ではありますが以下のUdemyの学習サービスを参考にpython、機械学習ライブラリを試してみました。



* Udemy みんなのAI講座 ゼロからPythonで学ぶ人工知能と機械学習 

 pythonの基礎、scikit-learnによる文字認識,NNを利用したデータ分類


* Udemy【YOLOとSSDを使った】実践物体検出　　　　　

python,googlecolab、AWS EC2を使ったYOLO法とSSD法による物体検出

### その他使ったことのある言語
C,アセンブリ言語,JAVA,VHDL

### 

***

### 閲覧して頂きありがとうございました