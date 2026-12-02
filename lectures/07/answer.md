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
- STEP 4 の `cloudfront_distribution_id`：E2GQ7QZRJMAPV0
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "私は、多岐にわたる質問に対して回答したり、情報を提供したりすることができます。具体的には以下のようなことができます：\n\n1. **情報提供**：科学、技術、歴史、文化、芸術など様々なトピックに関する情報を提供します。\n2. **質問への回答**：具体的な質問に対して答えを提供します。\n3. **アドバイス**：一般的なアドバイスやヒント（例：勉強法、健康管理、プログラミングなど）を提供します。\n4. **言語翻訳**：複数の言語間での翻訳を行います。\n5. **テキスト生成**：物語、エッセイ、詩、マーケティングコピーなどを作成します。\n6. **学習支援**：数学、物理、化学、言語学習などに関する質問に答え、理解を深めます。\n7. **技術サポート**：プログラミング言語（Python、JavaScript、C++など）、Web開発、データ分析などの技術的な質問に対応します。\n8. **レシピの提供**：料理や飲み物のレシピを提案します。\n9. **エンターテイメント**：ジョーク、トリビア、映画や本の推薦などを提供します。\n\n何か特定のニーズや質問があれば、お知らせください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 287, "totalTokens": 294, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: 497b07af-6bd0-4b0b-a9ec-ffd1416416cb    Duration: 4712.05 ms    Billed Duration: 5080 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 367.31 ms
```

- 気づき・疑問：今回は入力7トークン、出力287トークンで回答が生成された。実際の運用では、利用回数や入出力トークン数によって料金が変わるため、コスト管理も重要だと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習で使用したログの確認
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：ログで確かめたこと（時刻：2026-12-02T01:43:45.325000+00:00、使ったモデル：us.amazon.nova-lite-v1:0、トークン数："inputTokens": 7, "outputTokens": 287, "totalTokens": 294、実行時間：Duration: 4712.05 ms ）
公開範囲：CloudFrontのURLは誰でもアクセスできるがallowed_emailsに登録したメールアドレスしかログインできない。API Gatewayのエンドポイントが公開されているが、Cognitoによる認証が必要で未ログインではHTTP 401になる。画面から新規サインアップはできない。ログインしないとチャットアプリが使用できない。
構成：
     - 画面の配信（CDN）：Amazon CloudFront（`aws_cloudfront_distribution.website`）
     - 画面ファイルの保存：Amazon S3（`aws_s3_bucket.website`）
     - 利用者の認証：Amazon Cognito（`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`）
     - API の入口：Amazon API Gateway（`aws_api_gateway_rest_api.chatbot`）
     - アプリの処理：AWS Lambda（Python）（`aws_lambda_function.chat`）
     - 回答の生成：Amazon Bedrock（Amazon Nova Lite）
     - ログ：Amazon CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）
月額試算：
     - 使用モデル：Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）
     - 料金単価：入力 $0.06／100万トークン、出力 $0.24／100万トークン
     - 1回あたりのトークン数：入力7、出力287（Lambdaログの実測値）
     - 月間質問回数：20,000回（100人 × 1日10回 × 月20日と仮定）
     - 計算式：
     - 1回あたり： (7 × 0.06 + 287 × 0.24) ÷ 1,000,000 ＝ $0.0000693
     - 月額：$0.0000693 × 20,000回 ＝ **約$1.39**
     - 前提・注意点：1回あたりのトークン数は今回のログの実測値を使用した概算。Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：月額試算の計算方法と結果。計算式を確認し検算した。
- 気づき・疑問：同じ利用者が複数回質問する場合、過去の会話履歴も入力トークンに含まれるため、1回あたりの入力トークン数が増加し、今回の試算額より実際の料金が高くなる可能性があると考えた。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-xxxxxxxxxxxx-us-east-1 を削除しました。
