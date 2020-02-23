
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
