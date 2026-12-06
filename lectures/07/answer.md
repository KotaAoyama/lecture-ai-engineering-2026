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
- STEP 4 の `cloudfront_distribution_id`：E2GXPZ0F5DTJG5
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T15:15:36.542000+00:00 2026/12/06/[$LATEST]bfe6e967c655447787af30c9e7435428 Using model: us.amazon.nova-lite-v1:0
2026-12-06T15:15:37.376000+00:00 2026/12/06/[$LATEST]bfe6e967c655447787af30c9e7435428 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need help with something, feel free to let me know. Whether it's about a specific topic, a problem you're facing, or something else, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 55, "totalTokens": 56, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T15:15:37.383000+00:00 2026/12/06/[$LATEST]bfe6e967c655447787af30c9e7435428 REPORT RequestId: 0ac17422-af4d-4ca8-855d-a7c89e5e21e0       Duration: 2650.92 ms    Billed Duration: 3011 ms        Memory Size: 128 MB     Max Memory Used: 90 MB     Init Duration: 359.26 ms
```

- 気づき・疑問：Lambdaに許可される操作が必要なものに絞られていた

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 動作：
          - 時刻：2026-12-06T15:15:37.376000+00:00
          - モデル：us.amazon.nova-lite-v1:0
          - 総トークン数: 56
          - 実行時間：2650.92ms
     - 公開範囲：
          - 指定のアカウントIDで認証されたユーザーが画面のURL・APIを使える
          - ログインしないとモデルに対してchatができない
     - 構成：
          - 画面の配信（CDN）： 
               - aws_cloudfront_distribution.website
               - aws_cloudfront_origin_access_control.website
          - 画面ファイルの保存：
               - aws_s3_bucket.website
               - aws_s3_bucket_cors_configuration.website
               - aws_s3_bucket_policy.website
               - aws_s3_bucket_public_access_block.website
               - aws_s3_object.config_js
               - aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
               - aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
               - aws_s3_object.index_html          
          - 利用者の認証：
               - aws_cognito_user.allowed[0]
               - aws_cognito_user_pool.chatbot
               - aws_cognito_user_pool_client.chatbot
          - APIの入り口：
               - aws_api_gateway_authorizer.cognito
               - aws_api_gateway_deployment.chatbot
               - aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
               - aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
               - aws_api_gateway_integration.chat_post
               - aws_api_gateway_integration.options["chat"]
               - aws_api_gateway_integration.options["root"]
               - aws_api_gateway_integration_response.options["chat"]
               - aws_api_gateway_integration_response.options["root"]
               - aws_api_gateway_method.chat_post
               - aws_api_gateway_method.options["chat"]
               - aws_api_gateway_method.options["root"]
               - aws_api_gateway_method_response.options["chat"]
               - aws_api_gateway_method_response.options["root"]
               - aws_api_gateway_resource.chat
               - aws_api_gateway_rest_api.chatbot
               - aws_api_gateway_stage.prod
          - アプリの処理：
               - data.aws_iam_policy_document.lambda_assume_role
               - aws_lambda_function.chat
               - aws_lambda_permission.api_gateway
          - 回答の生成：
               - data.aws_iam_policy_document.chat_lambda_bedrock
          - ログ：
               - aws_cloudwatch_log_group.chat_lambda
     - 月額試算：
          - 仮定：利用者100人 × 1日5回 × 20日
          - 演習では入力トークン数：1、出力トークン数：55だったので
          - 一人当たり1日にかかる入力トークンは、1 + ((1 + 55) + 1) + ((1 + 55) × 2 + 1) + ((1 + 55) × 3 + 1) + ((1 + 55) × 4 + 1)  = 565
          - 一人当たり1日にかかる出力トークンは、55 × 5 = 275
          - 1ヶ月あたりの入力トークンは、565 × 20 × 100 = 1130000
          - 1ヶ月あたりの出力トークンは、275 × 20 × 100 = 550000
          - us-east-1のAmazon Nova Liteは入力1Mあたり$0.06、出力1Mあたり$0.24なので、 1130000 ÷ 1000000 × 0.06 + 550000 ÷ 1000000 × 0.24 = $0.2
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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

- 片付けの状況：後で行う（予定の時期：　1月4日までに行う）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
