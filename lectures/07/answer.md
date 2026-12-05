# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：# aws_lambda_function.chat will be created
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E100UAF6N5IBU"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：2026-12-05T13:20:28.229000+00:00 2026/12/05/[$LATEST]f00351e5f0884b8aa5b6935334368fec Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:20:31.057000+00:00 2026/12/05/[$LATEST]f00351e5f0884b8aa5b6935334368fec Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！今日はどんなことをお話ししましょうか？映画や本の感想、最近の出来事など何でも構いませんよ。何かお気に入りの話題があれば教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 50, "totalTokens": 56, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:20:31.069000+00:00 2026/12/05/[$LATEST]f00351e5f0884b8aa5b6935334368fec REPORT RequestId: 14d88272-9bc6-4ba2-8b6d-69ad9b9026b2 Duration: 4698.49 ms    Billed Duration: 5051 ms     Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 352.38 ms

```text

```

- 気づき・疑問：チャットボットのデプロイ自体はproblem.mdの記載に従いスムーズにできたと思うが、AWSの使用の際に、トークン数や費用による制限がかなり厳しく、個人で作成するよりも（単なるチャットボット程度であれば）既存のサービスで十分なようにも感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：初回デプロイを完了し、動作を確かめる。
- 基礎の記録（動作・公開範囲・構成・月額試算）：動作については、STEP 5でチャットボットに質問を送信し、CloudWatch Logsで実行ログを確認した。2026年12月5日22時20分28秒（日本時間）の実行では、Amazon Nova Lite（us.amazon.nova-lite-v1:0）が使用され、入力6トークン、出力50トークン、合計56トークンであった。Lambdaの実行時間は約4.70秒であり、日本語の応答が正常に返されたことを確認した。
構成については、フロントエンドをAmazon S3に配置し、Amazon CloudFrontを通じて配信する構成となっている。認証にはAmazon Cognito User Poolを利用し、チャット画面へのログインを行う。チャットのリクエストはAmazon API Gatewayを経由してAWS Lambda（simplechat-chat）に送信され、LambdaからAmazon BedrockのAmazon Nova Lite（us.amazon.nova-lite-v1:0）を呼び出して応答を生成する。LambdaにはBedrockを利用するためのIAMロール・ポリシーが設定されている。また、Lambdaの実行状況やモデルの応答はAmazon CloudWatch Logsで確認できる。
公開範囲については、Cognito認証としており、自分のメールアドレスとパスワードが必要となるため、基本的に自分の認証情報を持つユーザーに利用が制限される。
月額試算については、利用者100人が1日10回、月20日利用すると仮定し、月間質問数を20,000回とした。STEP 5で確認したログを基に、1回当たりの入力トークン数を6、出力トークン数を50と仮定した。使用モデルは us.amazon.nova-lite-v1:0 であり、入力単価を100万トークン当たり0.06米ドル、出力単価を100万トークン当たり0.24米ドルとして計算した。その結果、推論料金は月額約0.25米ドルとなった。他方で、今回の試算は、入力トークン数が６という非常に少ない設定であり、実際の額はより大きくなることが見込まれる。
- AI ツールを使った箇所と、自分で確かめた範囲：月額試算についてはAIツールを利用して求めた。また動作等については自分で実際に実行して確認したものの、文章校正等にAIツールを利用した。
- 気づき・疑問：実際に自分で作成したアプリをデプロイする際には、既存のサービス（例えばチャットボットで言えば、他にchatGPTやクロード等）が多種多様なタスクに対応できることを踏まえ、自前のサービスを用意することで、コスト面やセキュリティ面も含め、どのようなメリットがあるのかを考慮する必要がある。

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
