# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E37XVQLBC4DIIJ"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T15:42:31.338000+00:00 2026/12/06/[$LATEST]d2fe6a7b62104f099201eceec8461fb7 Using model: us.amazon.nova-lite-v1:0
2026-12-06T15:42:32.296000+00:00 2026/12/06/[$LATEST]d2fe6a7b62104f099201eceec8461fb7 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いができますか？何か質問があれば、どうぞお気軽にお尋ねください。元気に過ごせていますか？😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 38, "totalTokens": 40, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T15:42:32.298000+00:00 2026/12/06/[$LATEST]d2fe6a7b62104f099201eceec8461fb7 REPORT RequestId: 197a4c6f-335d-4e5a-b3b3-63460d7a45e1    Duration: 2716.08 ms    Billed Duration: 3040 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 323.46 ms
2026-12-06T15:42:39.840000+00:00 2026/12/06/[$LATEST]d2fe6a7b62104f099201eceec8461fb7 Using model: us.amazon.nova-lite-v1:0
2026-12-06T15:42:41.330000+00:00 2026/12/06/[$LATEST]d2fe6a7b62104f099201eceec8461fb7 Bedrock response: {"output": {"message": {"content": [{"text": "眠いのは辛いですよね。睡眠不足は体によくありません。ここはちょっとした気分転換をしてみてはいかがでしょうか？\n\n- **軽いストレッチ**：体を動かすと目が覚めやすくなります。\n- **水を飲む**：脱水も眠気の原因になることがあります。\n- **深呼吸**：深呼吸を何回かすることで、リフレッシュできます。\n- **音楽を聴く**：リラックスできる音楽を軽く聴くのも効果的です。\n\nもしどうしても眠くて仕方がない場合は、少しだけ仮眠を取ってみてもいいかもしれません。ただし、長時間の仮眠は夜の睡眠を妨げることがあるので、20〜30分程度にしましょう。\n\nどうぞお身体に気をつけて、お休みくださいね！😊🌙"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 47, "outputTokens": 189, "totalTokens": 236, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T15:42:41.337000+00:00 2026/12/06/[$LATEST]d2fe6a7b62104f099201eceec8461fb7 REPORT RequestId: 015dfe7f-ca7b-4833-91b4-601d4583764f    Duration: 1498.08 ms    Billed Duration: 1499 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：アプリをデプロイし、公開したアプリについて調べた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

- [動作]
  | 概要 | 時刻（UTC） | 使用モデル | 入力トークン | 出力トークン | 合計トークン | 実行時間 |
  |---|---|---|---:|---:|---:|---:|
  | あいさつへの応答 | 2026-12-06 15:42:31.338 | `us.amazon.nova-lite-v1:0` | 2 | 38 | 40 | 2716.08 ms |
  | 眠気への対処法の相談 | 2026-12-06 15:42:39.840 | `us.amazon.nova-lite-v1:0` | 47 | 189 | 236 | 1498.08 ms |

- [公開範囲]
  | 項目 | 公開範囲・利用条件 |
  |---|---|
  | 画面のURL | URLを知っていれば誰でも画面を開ける。HTTPSで配信されるが、画面を開くだけではチャット機能は使えない。 |
  | API | 未ログインで `POST /chat` を直接呼び出しても、Cognito認証が必要なため利用できない。 |
  | サインアップ・ログイン | 利用者自身のサインアップは不可。`allowed_emails` に設定したメールアドレスのアカウントだけが作成され、そのアカウントでログインした人がチャットを利用できる。 |

- [構成]
- `data.*` は情報の参照やポリシー文書の生成で、通常は AWS リソースを新規作成しません。

### データソース・ポリシー文書

| アドレス | 役割 |
|---|---|
| `data.archive_file.chat_lambda` | Lambda のソースを ZIP にまとめ、デプロイ用ファイルを作る。 |
| `data.aws_caller_identity.current` | 実行中の AWS アカウント情報を取得する。 |
| `data.aws_region.current` | Terraform の実行リージョンを取得する。画面設定にも使う。 |
| `data.aws_cloudfront_cache_policy.caching_optimized` | AWS 管理の静的ファイル向けキャッシュポリシーを参照する。 |
| `data.aws_cloudfront_response_headers_policy.security_headers` | AWS 管理のセキュリティヘッダーポリシーを参照する。 |
| `data.aws_iam_policy_document.chat_lambda_bedrock` | Lambda に Bedrock 呼び出しなどを許可する IAM ポリシー文書を生成する。 |
| `data.aws_iam_policy_document.lambda_assume_role` | Lambda サービスが実行ロールを引き受けるための信頼ポリシー文書を生成する。 |
| `data.aws_iam_policy_document.website_bucket` | CloudFront から S3 オブジェクトを読むためのバケットポリシー文書を生成する。 |

### API Gateway

| アドレス | 役割 |
|---|---|
| `aws_api_gateway_rest_api.chatbot` | チャット API 全体（REST API）を作る。 |
| `aws_api_gateway_resource.chat` | `/chat` のパスを作る。 |
| `aws_api_gateway_authorizer.cognito` | Cognito のユーザープールを使ってリクエストの認証トークンを検証する。 |
| `aws_api_gateway_method.chat_post` | `/chat` の `POST` メソッドを定義する。Cognito 認証を要求する。 |
| `aws_api_gateway_integration.chat_post` | `POST /chat` のリクエストを Lambda に渡す。 |
| `aws_api_gateway_deployment.chatbot` | API の定義をデプロイする。定義変更時には再デプロイされる。 |
| `aws_api_gateway_stage.prod` | デプロイした API を `prod` ステージとして公開する。 |
| `aws_api_gateway_method.options["root"]` | API ルートの CORS プリフライト用 `OPTIONS` メソッドを定義する。 |
| `aws_api_gateway_method.options["chat"]` | `/chat` の CORS プリフライト用 `OPTIONS` メソッドを定義する。 |
| `aws_api_gateway_integration.options["root"]` | API ルートの `OPTIONS` に、バックエンドを呼ばない MOCK 応答を設定する。 |
| `aws_api_gateway_integration.options["chat"]` | `/chat` の `OPTIONS` に、バックエンドを呼ばない MOCK 応答を設定する。 |
| `aws_api_gateway_method_response.options["root"]` | ルートの `OPTIONS` 応答（204）と CORS ヘッダー項目を定義する。 |
| `aws_api_gateway_method_response.options["chat"]` | `/chat` の `OPTIONS` 応答（204）と CORS ヘッダー項目を定義する。 |
| `aws_api_gateway_integration_response.options["root"]` | ルートのプリフライト応答に CORS ヘッダー値を設定する。 |
| `aws_api_gateway_integration_response.options["chat"]` | `/chat` のプリフライト応答に CORS ヘッダー値を設定する。 |
| `aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]` | API Gateway の 4xx エラーにも CORS ヘッダーを付ける。 |
| `aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]` | API Gateway の 5xx エラーにも CORS ヘッダーを付ける。 |

### Cognito 認証

| アドレス | 役割 |
|---|---|
| `aws_cognito_user_pool.chatbot` | メールアドレスを使うユーザー認証基盤。利用者自身の登録は許可しない。 |
| `aws_cognito_user_pool_client.chatbot` | ブラウザーアプリがユーザープールでログインするためのクライアント設定。 |
| `aws_cognito_user.allowed[0]` | 設定された許可メールアドレスのユーザーを作成する。`[0]` はリストの先頭のユーザー。 |

### Lambda・IAM・ログ

| アドレス | 役割 |
|---|---|
| `aws_lambda_function.chat` | チャット処理を実行する関数。リクエストを処理し、Bedrock に回答を問い合わせる。 |
| `aws_iam_role.chat_lambda` | Lambda が AWS サービスを呼び出すときに使う実行ロール。 |
| `aws_iam_role_policy.chat_lambda_bedrock` | 実行ロールに Bedrock 呼び出しなどの権限を付与する。 |
| `aws_iam_role_policy_attachment.chat_lambda_basic` | 実行ロールに CloudWatch Logs 出力用の AWS 管理ポリシーを付ける。 |
| `aws_lambda_permission.api_gateway` | API Gateway からこの Lambda を呼び出すことを許可する。 |
| `aws_cloudwatch_log_group.chat_lambda` | Lambda のログ保存先を作り、ログの保持期間を設定する。 |

### フロントエンドの保存・配信

| アドレス | 役割 |
|---|---|
| `aws_s3_bucket.website` | Web 画面のファイルを保存する S3 バケット。 |
| `aws_s3_bucket_public_access_block.website` | S3 バケットへの一般公開を禁止する。 |
| `aws_s3_bucket_cors_configuration.website` | Web 画面からの S3 リクエストに関する CORS 設定。 |
| `aws_cloudfront_origin_access_control.website` | CloudFront が署名付きで S3 にアクセスするための設定。 |
| `aws_s3_bucket_policy.website` | 指定した CloudFront ディストリビューションからの読み取りだけを許可する。 |
| `aws_cloudfront_distribution.website` | S3 の画面ファイルを HTTPS で配信する CDN。SPA 用に不明なパスも `index.html` に返す。 |
| `aws_s3_object.index_html` | ビルドした `index.html` を S3 に置く。画面で `config.js` を読み込むようにする。 |
| `aws_s3_object.config_js` | API の URL や Cognito の ID など、画面が使う設定を S3 に置く。 |
| `aws_s3_object.frontend["assets/index-CcxwEGk7.css"]` | ビルド済み CSS ファイルを S3 に置く。 |
| `aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]` | ビルド済み JavaScript ファイルを S3 に置く。 |

-- 概要
画面を CloudFront／S3 から配信し、Cognito でログインした利用者の `POST /chat` を API Gateway 経由で Lambda に渡します。Lambda が Bedrock を呼び出して回答を返し、実行ログは CloudWatch Logs に保存されます。

[月額試算]
1か月の質問回数⇒利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
| サービス | 試算した前提 | 月額目安 |
|---|---|---:|
| Lambda | 月20,000回、128MB、平均実行時間1秒 | 無料枠内なら **$0**（対象外の場合：約$0.046） |
| API Gateway | REST APIを月40,000回（POST 20,000回＋OPTIONS 20,000回）、応答約4KB/回 | 無料枠内なら **$0**（対象外の場合：約$0.147） |
| CloudFront | 日本向け、月20,000回表示、転送量1MB/回、HTTPSリクエスト10回/表示 | 無料枠内なら **$0** |
| S3 | 保存量5MB、GETリクエスト約10,000回/月 | 無料枠・クレジット内なら **$0**（対象外の場合：約$0.004） |
| CloudWatch Logs | 1回あたり約5KB、月約100MB、7日間保持 | 無料枠・クレジット内なら **$0**（対象外の場合：約$0.051） |
| Amazon Bedrock（Nova Lite） | 月20,000回、入力47トークン・出力189トークン/回。入力$0.06・出力$0.24／100万トークン | **$0.9636**（モデル固有の無料枠なし） |
| **合計** | インフラ各サービスの無料枠が適用される場合 | **約$0.96／月**※ インフラの無料枠が一部適用されない場合、合計は最大で約 $1.16／月 |

- AI ツールを使った箇所と、自分で確かめた範囲：
AIツールを使った箇所⇒ログの表づくり、公開範囲のソースの解説、リソースの役割調査、月額試算のモデルごとの料金調査
自分で確認した所⇒ログの確認、公開範囲を確認するための動作確認、リソースの一覧の確認、質問1回あたりの入出力トークンの設定
- 気づき・疑問：デプロイの方法がわかった。その際、セキュリティの範囲確認、利用料や使用量予測、どのモデルや既存のサービスを使うかということを考える必要があることがわかった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
