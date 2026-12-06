# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3E0I2J4KL4MA6`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T13:45:42.713000+00:00 2026/12/06/[$LATEST]79d3145a1f78464cb1a3350ee9ffc37f Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:45:45.677000+00:00 2026/12/06/[$LATEST]79d3145a1f78464cb1a3350ee9ffc37f Bedrock response: {"output": {"message": {"content": [{"text": "Terraformの`plan`と`apply`は、インフラストラクチャを管理する際によく使用されるコマンドです。それぞれの違いは以下の通りです：\n\n1. **terraform plan**:\n   - **概要**: このコマンドは、Terraformの設定に基づいて変更をシミュレートします。\n   - **目的**: 変更をプレビューし、何が変更されるかを確認します。\n   - **出力**: 変更の詳細を表示します。例えば、追加・変更・削除されるリソースのリストなど。\n   - **確認**: 変更内容を確認し、実際の変更を適用する前に何が起こるかを把握します。\n\n2. **terraform apply**:\n   - **概要**: このコマンドは、Terraformの設定に基づいて実際の変更を適用します。\n   - **目的**: 変更を実行して、インフラストラクチャを望む状態に更新します。\n   - **出力**: 変更の実行結果を表示します。変更が成功したかどうか、エラーがあったかどうかなど。\n   - **注意**: `apply` は変更を実際に実行するため、慎重に使用する必要があります。\n\n**簡単な例**:\n1. 変更をプレビューするために:\n   ```sh\n   terraform plan\n   ```\n   - 出力: 変更内容のプレビューが表示されます。\n\n2. 変更を適用するために:\n   ```sh\n   terraform apply\n   ```\n   - 出力: 変更の適用結果が表示されます。\n\n**まとめ**:\n- `terraform plan`は変更内容をプレビューするためのコマンドです。\n- `terraform apply`は変更内容を実行し、インフラストラクチャを更新するためのコマンドです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 21, "outputTokens": 376, "totalTokens": 397, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:45:45.694000+00:00 2026/12/06/[$LATEST]79d3145a1f78464cb1a3350ee9ffc37f REPORT RequestId: a68f0841-27dc-4a14-9553-f435b650fa38   Duration: 4740.79 ms    Billed Duration: 5077 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 336.00 ms
```

- 気づき・疑問：plan で36件の作成と削除0件を確認してから apply した。チャット画面ではログイン後に回答が返り、ログイン情報を付けずにAPIを呼ぶと 401 が返ったため、認証の有無による動作の違いを確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformの変更計画で作成36件・変更0件・削除0件を確認し、チャットアプリをAWSへデプロイした。ブラウザからのログイン、質問への回答、認証情報なしでのAPI呼び出し、Lambdaのログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算）：
  - 動作：2026年12月6日22:45ごろ（日本時間）、ログイン後に質問し、Amazon Nova Liteの回答が返ることを確認した。Lambdaログでは入力21トークン、出力376トークン、実行時間4,740.79ミリ秒だった。
  - 公開範囲：URLを知っていればログイン画面を開ける。チャットを使えるのは、設定ファイルの `allowed_emails` に登録された利用者に限られる。画面に新規登録の入口はなく、認証情報を付けずにチャットAPIを呼ぶと `HTTP/2 401` が返った。
  - 構成：S3に置いた画面ファイルをCloudFrontが配信し、Cognitoがログインを管理する。質問はAPI GatewayからLambdaに渡り、LambdaがAmazon BedrockのNova Liteを呼び出す。実行ログはCloudWatch Logsで確認した。
  - 月額試算：100人 × 1日10回 × 月20日で、月20,000件と仮定した。1件あたり入力21・出力376トークン、100万トークンあたり入力0.06・出力0.24米ドルとして、20,000 × (21 × 0.06 + 376 × 0.24) ÷ 1,000,000 = 月1.83米ドル。Bedrockの推論費用のみを無料枠適用前で試算した。単価の出典は [AWS公式ブログ](https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/)（2026年12月6日参照）。

- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを操作手順の確認、ログの読み取り、費用の計算、提出文の下書きに使った。コマンドは自分で実行し、変更計画、デプロイ結果、画面での回答、HTTP 401、Lambdaログを確認した。

- 気づき・疑問：画面から質問したときのログを見ると、回答内容に加えて、使ったモデルやトークン数も確認できた。今回の試算では出力トークンの費用が大半を占めたので、実装では出力の上限を変えると回答がどう変わるか確かめたい。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
