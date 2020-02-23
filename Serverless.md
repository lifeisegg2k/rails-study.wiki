# はじめに
* 最近サーバーレスという用語は、より多くの会話で登場しています。サーバーレスコンピューティングおよびサーバーレスプラットフォームのような概念と関連する概念を明確にしてみましょう。

* サーバーレスは、多くの場合FaaS(Functions-as-a-Service)という用語と相互交換的に使用されます。ただし、サーバーレスは、サーバーがないことを意味しません。パブリッククラウドプロバイダーが、アプリケーションを配布、実行、および管理するためのサーバーを提供するため、実際にサーバー型サーバーがたくさんあります。

* サーバーレスコンピューティングは、開発者がソフトウェアシステムを構築して提供する方法の変化を示す新しいカテゴリです。コードでアプリケーション・インフラストラクチャーを抽象化すると、開発プロセスを大幅に簡素化しながら、新しいコストと効率の利点を得ることができます。サーバーレスコンピューティングとFaaSは、クラウドネイティブサービスとハイブリッドクラウドと一緒に次世代のエンタープライズIT時代を定義するために重要な役割をすると考えています。

* サーバーレスプラットフォームは、ユーザーがコード関数（actionと呼ばれる）を実行し、各関数の結果を返すことができるAPIを提供します。サーバーレスプラットフォームは、開発者が機能の結果を検索することができるようにHTTPSエンドポイントを提供しています。このエンドポイントは、他の機能への入力として使用することができますので、関連する機能のシーケンス（またはチェーン）を提供しています。

* ほとんどのサーバーレスプラットフォームでは、ユーザーは機能を実行する前に、配布（または生成）します。次に、サーバーレスプラットフォームには、機能を指示されるときに必要なすべてのコードがあります。サーバーレス機能の実行は、ユーザーがコマンドを使用して手動で起動したり、cronジョブ、ファイルのアップロード、またはイベントに応答して機能を有効にするように構成されたイベントソースによってトリガーされることがあります。

# サーバーレス

サーバーに煩わされることなく、アプリケーションを構築、実行
> Reference : [AWS Serverless](https://aws.amazon.com/jp/serverless/?nc1=h_ls)

## サーバーレスについて
サーバーレスコンピューティング（またはサーバーレス）は、クラウドプロバイダー（AWS、AzureやGoogle Cloud）がリソースを動的に割り当てて、コードを実行する実行モデルです。このコードは、一般的にhttpリクエスト、データベースのイベントは、キューサービス、警告の監視、ファイルのアップロード、スケジュールされたイベント（cronジョブ）など、さまざまなイベントによってトリガすることができるステートレスコンテナ内で実行されます。クラウドに送信されるコードが実行さプロバイダは、一般的に、関数型です。したがって、サーバーレスは時々「サービス機能」または「FaaS」と呼ばれます。主なクラウドプロバイダのFaaS製品は次のとおりです。

* AWS：[AWS Lambda](https://aws.amazon.com/lambda/)
* Microsoft Azure：[Azure Functions](https://azure.microsoft.com/en-us/services/functions/)
* Google Cloud：[Cloud Functions](https://cloud.google.com/functions/)

### マイクロサービス
サーバーレス環境に移行する際に直面した最大の変化は、アプリケーションを機能としてアーキテクチャが必要ということです。マイクロサービスベースのアーキテクチャを採用する必要があります。単一の機能の中で、単一のアプリケーション内でアプリケーション全体を実行し、ルーティングを直接処理することによって、問題を解決することができます。

### ステートレス(stateless)関数
関数は、一般的に安全な（ほぼ）ステートレスコンテナ内で実行されます。毎回新しいコンテナ内の関数が呼び出されると、効果的に想定する必要があります。

### コールドスタート(Cold Starts)
イベントに応答するために、要求に応じて提供されているコンテナ内で関数が実行されるため、これと関連の待機時間があります。これコールドスタートと呼びます。関数の実行が完了した後、コンテナが、しばらくの間維持されることがあります。この時間の間に、他のイベントがトリガされると、はるかに迅速に対応し、一般的にウォームスタートと呼ばれます。

コールドスタート期間は、特定のクラウドプロバイダーの実装に依存します。 AWS Lambdaは数百ミリ秒から数秒の間に、これをすることができます。使用されたランタイム（または言語）、関数のサイズ（パッケージ）と、もちろん、クラウドプロバイダによって異なる場合があります。クラウドプロバイダが待機時間を短縮するために、はるかに上達しながらコールドスタートは、長年に渡って大幅に改善されました。

## サーバーレスを使う理由

サーバーレスにより、俊敏性が強化され、総所有コストを抑えたモダンアプリケーションを構築できます。サーバーレスアプリケーションを構築することで、開発者は、クラウドでもオンプレミスでも、サーバーやランタイムの管理や操作に煩わされることなく、主力製品に集中できます。このようなオーバーヘッドの削減によって、開発者は、拡張性と信頼性の高い優れた製品の開発に費やす時間とエネルギーを取り戻すことができます。

## サーバーレスの利点

### サーバーの管理が不要

サーバーのプロビジョニングやメンテナンスは、必要ありません。保守および管理が必要なソフトウェアあるいはランタイムを、インストールする必要がありません。 

### 柔軟なスケーリング

アプリケーションは、自動的にスケーリングすることも、個々のサーバー単位ではなく消費単位 (スループットやメモリなど) で切り替えて容量を調整し、スケーリングすることもできます。
### 価値に対する支払い

サーバー単位ではなく、安定したスループットや実行時間に対して支払います。
### 自動化された高可用性

サーバーレスには、可用性と耐障害性機能が組み込まれています。これらの機能は、アプリケーションを実行しているサービスがデフォルトで提供するため、設計する必要はありません。

### 利用可能なサービス
* REST API
* ユーザー認証・認可
* Single Page Application (SPA)
* AB テスト
* モバイルバックエンド
> Reference :[目的別、サーバーレスアーキテクチャの教科書！これのときはこう！【アーキテクチャ20連発】](https://dev.classmethod.jp/cloud/lean-serverless-architecture-pettern/)

## AWS Lambdaはなに？
AWS Lambda（またはLambda）はAWSが提供するサーバーレスコンピューティングサービスです。

### Lambda Specs
* Node.js 12.13.0, 10.16.3, and 8.10
* Java 11 and 8
* Python 3.8, 3.7, 3.6, and 2.7
* .NET Core 2.1
* Go 1.x
* Ruby 2.5
* Rust

### Runtime Environment
* Memory: 128MB - 3008MB, in 64 MB increments
* Ephemeral disk space: 512MB
* Max execution duration: 900 seconds
* Compressed package size: 50MB
* Uncompressed package size: 250MB

### Packaging Functions
Lambda関数をパッケージ化して、AWSに送信する必要があります。これは通常、関数とそのすべての依存関係を圧縮し、S3バケットにアップロードするプロセスです。また、特定のイベントが発生したときにこのパッケージを使用することをAWSに知らせます。このプロセスを支援するために、サーバーレスフレームワークを使用します。

### Execution Model
機能を実行するコンテナ（およびコンテナで使用されるリソース）は、AWSによって完全に管理されます。イベントが発生すると起動し、使用されていない場合はオフになります。元のイベントの処理中に追加の要求が行われた場合、要求を処理するために新しいコンテナーが起動されます。

### Stateless Functions
上記の実行モデルにより、Lambda関数は事実上ステートレスになります。これは、Lambda関数がイベントによってトリガーされるたびに、まったく新しい環境で呼び出されることを意味します。前のイベントの実行コンテキストにアクセスできません。

### サーバーレスアプリの構築
> Reference : [Learn to build full-stack Serverless apps](https://serverless-stack.com/#download-pdf)を参考にサーバーレスアプリの構築してみましょう！

## はじめに
[チュートリアル](https://aws.amazon.com/jp/blogs/compute/announcing-ruby-support-for-aws-lambda/)をやってみましょう

AWSアカウントが無ければ無料枠のアカウントを作成可能です。
[AWS アカウント作成の流れ](https://aws.amazon.com/jp/register-flow/)を参考して、AWSのアカウントを作りましょ

## サインイン
<img src="https://user-images.githubusercontent.com/18433640/74214772-2678eb00-4ce2-11ea-9603-2f168216ea8d.png" width="230">
<img src="https://user-images.githubusercontent.com/18433640/74214817-4dcfb800-4ce2-11ea-92ea-496d7086e21a.png" width="200">

## IAM User作成
1. AWS マネジメントコンソールから「IAM」選択<br>
    <img width="430" src="https://user-images.githubusercontent.com/18433640/75109215-ae58e080-5664-11ea-8266-479b2edd3046.png">
1. ユーザー選択<br><br>
    <img width="287" alt="Screen Shot 2020-02-23 at 17 49 33" src="https://user-images.githubusercontent.com/18433640/75109507-5ec7e400-5667-11ea-8de1-41b5b68ad45c.png"><br>
1. ユーザーを追加<br>
    <img width="641" alt="Screen Shot 2020-02-23 at 17 50 31" src="https://user-images.githubusercontent.com/18433640/75109509-61c2d480-5667-11ea-85c2-a7101c898f89.png"><br>
1. ユーザー名とプラグラムによるアクセスをチェックし、次のステップ<br>
    <img width="910" alt="Screen Shot 2020-02-23 at 17 51 27" src="https://user-images.githubusercontent.com/18433640/75109516-7737fe80-5667-11ea-97f7-f615e728e3e5.png"><br>
1. 既存のポリシーを直接アタッチを選択、「AdministratorAccess」を選択し、次のステップ<br>
    <img width="881" alt="Screen Shot 2020-02-23 at 17 52 13" src="https://user-images.githubusercontent.com/18433640/75109520-7f903980-5667-11ea-8143-3d3ba38b294f.png"><br>
1. 次のステップ<br>
    <img width="873" alt="Screen Shot 2020-02-23 at 17 52 38" src="https://user-images.githubusercontent.com/18433640/75109521-81f29380-5667-11ea-9271-43c6ab0b061d.png"><br>
1. 確認画面で、ユーザーの作成<br>
    <img width="879" alt="Screen Shot 2020-02-23 at 17 52 57" src="https://user-images.githubusercontent.com/18433640/75109523-8323c080-5667-11ea-9658-7fb2b4975088.png"><br>
1. 作成された、ユーザー「Admin」のアクセスキーIDとシークレットアクセスキーを別途にコピーして置いて、閉じる<br>
    <img width="877" alt="Screen Shot 2020-02-23 at 17 53 22" src="https://user-images.githubusercontent.com/18433640/75109825-93896a80-566a-11ea-8791-293fe503f848.png"><br>
1. 作成された、ユーザー一覧<br>
<img width="942" alt="Screen Shot 2020-02-23 at 17 53 50" src="https://user-images.githubusercontent.com/18433640/75109525-861eb100-5667-11ea-91e1-c9ca6e9b3f33.png"><br>

## AWS コマンドラインインターフェイス設置
AWS コマンドラインインターフェース (CLI) は、AWS サービスを管理するための統合ツールです。ダウンロードおよび設定用の単一のツールのみを使用して、コマンドラインから複数の AWS サービスを制御し、スクリプトを使用してこれらを自動化することができます。
[AWS Cli インストールガイド](https://docs.aws.amazon.com/ja_jp/streams/latest/dev/kinesis-tutorial-cli-installation.html)を見ながら、自分の環境に合った方法でインストールする

設置後、AWS CLI の設定を行う。
`aws configure`を実行して、先コビーして置いたキーをあわせて入力する
```shell
$ aws configure
AWS Access Key ID : A****************
AWS Secret Access Key : 8Y******************************E
Default region name [None]:
Default output format [None]:
```

## DynamoDB 作成
1. AWS マネジメントコンソールからデータベースにある「DynamoDB」を選択<br>
    <img width="774" alt="Screen Shot 2020-02-23 at 18 38 49" src="https://user-images.githubusercontent.com/18433640/75110080-d77d6f00-566c-11ea-9a84-dd5be21213b8.png">
1. テーブル作成を選択<br>
    <img width="907" alt="Screen Shot 2020-02-23 at 18 39 30" src="https://user-images.githubusercontent.com/18433640/75110086-ec5a0280-566c-11ea-9c4b-6864d73f56a1.png">
1. テーブル名に「notes」プライマリキーに「userId」ソートキー選択して、「noteId」入力<br>
    <img width="633" alt="Screen Shot 2020-02-23 at 18 42 43" src="https://user-images.githubusercontent.com/18433640/75110105-1c090a80-566d-11ea-8e48-5335ecc2cd69.png"><br>
1. テーブル設定で、「デフォルト設定」を使用の選択を外すて、読み込み/書き込みキャパシティーモードで、「オンデマンド」選択<br>
    <img width="699" alt="Screen Shot 2020-02-23 at 18 43 25" src="https://user-images.githubusercontent.com/18433640/75110109-2c20ea00-566d-11ea-956f-5f8bf87f8422.png"><br>
1. 保管時の暗号化を「デフォルト」を選択して、作成<br>
    <img width="603" alt="Screen Shot 2020-02-23 at 18 43 58" src="https://user-images.githubusercontent.com/18433640/75110119-45299b00-566d-11ea-853f-1be4177f2136.png"><br>
1. DynamoDBのテーブル作成が完了<br>
    <img width="894" alt="Screen Shot 2020-02-23 at 18 46 01" src="https://user-images.githubusercontent.com/18433640/75110131-6094a600-566d-11ea-878c-0b15baeb6f3d.png"><br>

## S3 Bucket生成

Amazon S3（Simple Storage Service）は、RESTなどのWebサービスインターフェースを介してストレージサービスを提供しています。画像、ビデオ、ファイルなどを含むすべてのオブジェクトをS3に保存することができます。オブジェクトは、バケットで構成され、独自のカスタムキー各バケット内で識別されます。

1. AWS マネジメントコンソールから「S3」選択<br>
    <img width="852" alt="Screen Shot 2020-02-23 at 19 23 03" src="https://user-images.githubusercontent.com/18433640/75110743-55de0f00-5675-11ea-8ac1-87be4b408fae.png"><br>
1. パケット作成を選択<br>
    <img width="909" alt="Screen Shot 2020-02-23 at 19 26 57" src="https://user-images.githubusercontent.com/18433640/75110742-52e31e80-5675-11ea-8864-9d3ec079b700.png"><br>
1. パケット名「test-upload-app」を入力して、リージョンを選択した後、次へ<br>
    <img width="961" alt="Screen Shot 2020-02-23 at 19 33 07" src="https://user-images.githubusercontent.com/18433640/75110705-c3d60680-5674-11ea-91ec-ceabd57accbb.png"><br>
1. そのまま、次へ<br>
    <img width="960" alt="Screen Shot 2020-02-23 at 19 33 38" src="https://user-images.githubusercontent.com/18433640/75110706-c7698d80-5674-11ea-8b8c-4d497c81f13c.png"><br>
1. そのまま、次へ<br>
    <img width="949" alt="Screen Shot 2020-02-23 at 19 35 19" src="https://user-images.githubusercontent.com/18433640/75110707-c89aba80-5674-11ea-8d36-f3dfa0417578.png"><br>
1. そのまま、パケットを作成<br>
    <img width="955" alt="Screen Shot 2020-02-23 at 19 35 54" src="https://user-images.githubusercontent.com/18433640/75110708-ca647e00-5674-11ea-9e5e-fc1492270be7.png"><br>
1. 作成した、パケットリストから「test-upload-app」を選択<br>
    <img width="778" alt="Screen Shot 2020-02-23 at 19 36 22" src="https://user-images.githubusercontent.com/18433640/75110709-cafd1480-5674-11ea-86f3-e78473776c22.png"><br>
1. アクセス権限のCORSの設定を順次選択＊<br>
    <img width="932" alt="Screen Shot 2020-02-23 at 19 37 26" src="https://user-images.githubusercontent.com/18433640/75110711-cb95ab00-5674-11ea-9f5f-e4ac6697f3b5.png"><br>
1. 以下のコードを入力後、「保存」<br>
    ```
    <CORSConfiguration>
	<CORSRule>
	    <AllowedOrigin>*</AllowedOrigin>
            <AllowedMethod>GET</AllowedMethod>
	    <AllowedMethod>PUT</AllowedMethod>
	    <AllowedMethod>POST</AllowedMethod>
	    <AllowedMethod>HEAD</AllowedMethod>
	    <AllowedMethod>DELETE</AllowedMethod>
	    <MaxAgeSeconds>3000</MaxAgeSeconds>
	    <AllowedHeader>*</AllowedHeader>
	</CORSRule>
    </CORSConfiguration>
    ```
    <img width="907" alt="Screen Shot 2020-02-23 at 19 38 10" src="https://user-images.githubusercontent.com/18433640/75110715-de0fe480-5674-11ea-8660-ad83c66a4284.png"><br>
    
* CORS(Cross-Origin Resource Sharing)
> 別オリジンのリソースへアクセス(＝ クロスサイトHTTPリクエスト)できるようにするためのルール、手法。
> 作成するノートアプリでは、ユーザーが作成したバケットにファイルをアップロードします。 また、アプリはカスタムドメインを介して提供されるため、アップロード中にドメイン間で通信します。 デフォルトでは、S3は別のドメインからのリソースへのアクセスを許可しません。 ただし、クロスオリジンリソース共有（CORS）は、1つのドメインにロードされたクライアントWebアプリケーションが別のドメインのリソースと対話する方法を定義します。 S3バケットのCORSを有効にしましょう。

## Cognito User Pool作成
Amazon Cognitoユーザーのプールを使用して、開発者は、Webやモバイルアプリケーションの登録とログイン機能を簡単に追加することができます。ユーザーディレクトリを維持するための固有のIDプロバイダーの役割をします。ログインしているユーザーのための識別トークンのプロビジョニングは、もちろん、ユーザー登録とログインをサポートします。

1. AWS マネジメントコンソールから「Cognito」選択<br>
    <img width="751" alt="Screen Shot 2020-02-23 at 20 02 10" src="https://user-images.githubusercontent.com/18433640/75111096-8c1d8d80-5679-11ea-952b-23cbf4da70db.png"><br>
1. ユーザープールの作成<br>
    <img width="899" alt="Screen Shot 2020-02-23 at 20 02 26" src="https://user-images.githubusercontent.com/18433640/75111098-8d4eba80-5679-11ea-8b80-38ee13301ad5.png">
<br>
1. ユーザープールの作成する<br>
    <img width="914" alt="Screen Shot 2020-02-23 at 20 02 44" src="https://user-images.githubusercontent.com/18433640/75111100-8f187e00-5679-11ea-8749-885da972deed.png"><br>
1. プール名「test-upload-app」を入力し、デフォルトを確認するを選択<br>
    <img width="919" alt="Screen Shot 2020-02-23 at 20 04 04" src="https://user-images.githubusercontent.com/18433640/75111146-ea4a7080-5679-11ea-8db9-18795384e68f.png"><br>
1. ユーザー名属性を選択<br>
    <img width="916" alt="Screen Shot 2020-02-23 at 20 04 56" src="https://user-images.githubusercontent.com/18433640/75111148-ec143400-5679-11ea-9cb1-88752908fefc.png"><br>
1. Eメールアドレスおよび電話番号を選択、Eメールアドレスを許可を選択<br>
    <img width="912" alt="Screen Shot 2020-02-23 at 20 05 38" src="https://user-images.githubusercontent.com/18433640/75111149-ed456100-5679-11ea-9859-79af48bc303b.png"><br>
1. 次のステップを選択<br>
    <img width="906" alt="Screen Shot 2020-02-23 at 20 05 49" src="https://user-images.githubusercontent.com/18433640/75111264-44980100-567b-11ea-8f7c-e2990b8d47b1.png"><br>
1. そのまま、左メニューの「確認」を選択<br>
    <img width="923" alt="Screen Shot 2020-02-23 at 20 06 38" src="https://user-images.githubusercontent.com/18433640/75111269-4792f180-567b-11ea-8f2c-459cff35e3f7.png"><br>
1. そのまま、下のプール作成を選択<br>
    <img width="905" alt="Screen Shot 2020-02-23 at 20 07 09" src="https://user-images.githubusercontent.com/18433640/75111270-48c41e80-567b-11ea-83cf-e588eff16ef7.png"><br>
1. プール作成され、プールID、プールARNが表示される<br>
    <img width="919" alt="Screen Shot 2020-02-23 at 20 07 33" src="https://user-images.githubusercontent.com/18433640/75111271-49f54b80-567b-11ea-8b2d-a94307771486.png"><br>
1. 左メニューのアプリクライアントを選択し、「アプリクライアントの追加」選択<br>
    <img width="917" alt="Screen Shot 2020-02-23 at 20 08 34" src="https://user-images.githubusercontent.com/18433640/75111272-4b267880-567b-11ea-8766-26733d41409e.png"><br>
1. アプリクライアント名「note-app」、クライアントシークレットを生成を外し、画面のように選択<br>
    <img width="890" alt="Screen Shot 2020-02-23 at 20 11 18" src="https://user-images.githubusercontent.com/18433640/75111273-4d88d280-567b-11ea-9efe-3ca8e0b42a4a.png"><br>
1. アプリクライアントを生成を選択<br>
    <img width="891" alt="Screen Shot 2020-02-23 at 20 11 38" src="https://user-images.githubusercontent.com/18433640/75111275-4eb9ff80-567b-11ea-9ca2-1367c4b6df08.png"><br>
1. アプリクライアントIDが生成される<br>
    <img width="899" alt="Screen Shot 2020-02-23 at 20 13 31" src="https://user-images.githubusercontent.com/18433640/75111276-5083c300-567b-11ea-8e16-f3d0a2817561.png"><br>
1. 左メニューのドメイン名を選択し、ドメインのプレプレフィックス「notes-app」、使用可能かチェックを押して、更新更新の保存を選択<br>
    <img width="892" alt="Screen Shot 2020-02-23 at 20 14 32" src="https://user-images.githubusercontent.com/18433640/75111277-511c5980-567b-11ea-9390-5f585f977c41.png"><br>
1. 設定完了<br>
    <img width="887" alt="Screen Shot 2020-02-23 at 20 15 27" src="https://user-images.githubusercontent.com/18433640/75111278-524d8680-567b-11ea-9609-e222bd96da4f.png"><br>

## Lambda作成
1. AWS マネジメントコンソールから「Lambda」選択<br>
    <img src="https://user-images.githubusercontent.com/18433640/74215128-5c6a9f00-4ce3-11ea-8ea2-9c2c7c0a4d04.png" width="430">
1. 関数の作成<br>
    <img src="https://user-images.githubusercontent.com/18433640/74215201-a2276780-4ce3-11ea-929d-d069404d3912.png" width="430">
1. 基本情報を入力<br>
    <img src="https://user-images.githubusercontent.com/18433640/74215496-a1430580-4ce4-11ea-8cc9-d5d80a926aeb.png" width="430">
    > 適度うな`関数名`と`ランタイム`<br>
    > サポート原語
    ```
    * .Net Core 2.1(C#/PowerShell)
    * Go 1.x
    * Java 8, 11
    * Node.js 10.x, 12.x
    * Python 2,7, 3.6, 3.7, 3.8
    * Ruby 2.5
    ```
1. 下の`関数の作成`ボタン押す
1. <br>
    <img src="https://user-images.githubusercontent.com/18433640/74216893-22040080-4ce9-11ea-91ad-061017315573.png" width="430">

<img src="" width="430">
<img src="" width="430">
<img src="" width="430">
<img src="" width="430">
<img src="" width="430">
## サポート言語





