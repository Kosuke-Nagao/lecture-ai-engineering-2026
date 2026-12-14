# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： `Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行： `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`： `E2L8BKV50BQ370`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： `HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
     2026-12-06T07:12:40.496000+00:00 2026/12/06/[$LATEST]2f642f495fd34d81a69b71fe8d74ed6d Using model: us.amazon.nova-lite-v1:0
     2026-12-06T07:12:41.300000+00:00 2026/12/06/[$LATEST]2f642f495fd34d81a69b71fe8d74ed6d Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！今日はどんなことをして過ごしていますか？何かお手伝いできることがありましたら、遠慮なく教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 35, "totalTokens": 41, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
     2026-12-06T07:12:41.317000+00:00 2026/12/06/[$LATEST]2f642f495fd34d81a69b71fe8d74ed6d REPORT RequestId: a4c139e3-02d2-48b2-b4c8-4223d35c8236        Duration: 2742.70 ms    Billed Duration: 3087 ms        Memory Size: 128 MB     Max Memory Used: 90 MB      Init Duration: 343.45 ms
     2026-12-06T07:14:24.548000+00:00 2026/12/06/[$LATEST]3786484117504a7fa09bc871316d9083 Using model: us.amazon.nova-lite-v1:0
     2026-12-06T07:14:25.337000+00:00 2026/12/06/[$LATEST]3786484117504a7fa09bc871316d9083 Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！いかがお過ごしですか？何かお手伝いできることはありますか？今日は何か特別な予定がありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 35, "totalTokens": 41, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
     2026-12-06T07:14:25.347000+00:00 2026/12/06/[$LATEST]3786484117504a7fa09bc871316d9083 REPORT RequestId: 47616c46-00a7-4d21-98a2-2555e0b037fb        Duration: 2597.09 ms    Billed Duration: 2928 ms        Memory Size: 128 MB     Max Memory Used: 90 MB      Init Duration: 330.54 ms
```

- 気づき・疑問：
     - plan では36件が作成予定で、既存リソースの変更や削除は0件だった
     - 保存した plan を適用すると、予定どおり36件が作成された
     - ログインせずに API を呼ぶと `HTTP/2 401` が返り、未認証のリクエストが拒否されることを確認できた
     - ログイン後に質問すると `Amazon Nova Lite` から回答が返り、`CloudWatch Logs`で2回とも入力6トークン・出力35トークンだったことを確認できた

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか（基礎 / 実装 / 発展1 / 発展2）：
  - **基礎**
- やったこと：
  - Terraformでチャットアプリを初回デプロイした。未ログイン時の API の応答と、ログイン後のチャットの動作を確認した。CloudWatch Logs の実測値を使って、Amazon Bedrock の月額推論費用を試算した
  - （演習ではGoogle Chromeでチャットの動作を確認し）宿題では別ブラウザの Microsoft Edgeでも、ログイン後に回答が返ることを確認した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：Microsoft Edgeで公開画面を開き、ログイン後に「こんにちは」と送ると、日本語の回答が返った。演習時の CloudWatch Logs では、2026年12月6日16:12と16:14（日本時間）の2回に Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）が使われた。2回とも入力6・出力35トークンで、Lambda の実行時間（`Duration`）はそれぞれ2,742.70 msと2,597.09 msだった
  - **公開範囲**：
    - 事前登録したアカウントでサインインすると、チャットを利用できた。未ログインでチャット API を呼ぶと `HTTP/2 401` が返った
    - 教材の構成では、利用者の自己サインアップは無効で、事前登録された利用者がサインインできる
    - Edgeでログイン前に公開画面を開くと、サインイン画面が表示され、自己サインアップの入口はなかった
  - **構成**：
    - 以下のとおり（演習でデプロイしたチャットアプリの構成と同じ）
      - CloudFront が画面を配信し、S3 が画面ファイルを保存する。Cognito が利用者を認証し、API Gateway がチャット API の入口となる
      - Lambda がリクエストを処理して Amazon Bedrock を呼び出し、CloudWatch Logs に実行ログが残る
      - Terraform が管理するリソースの状態（state）は、画面ファイルとは別の S3 バケットに保存した
  - **月額試算**：
    - 月間質問数は、100人が1日10回、月20日利用すると仮定し、`100人 × 10回 × 20日 = 20,000回／月` とした。
    - 1回あたりの実測値は入力6・出力35トークンだった。
      - 月間入力：`20,000回 × 6トークン = 120,000トークン`
      - 月間出力：`20,000回 × 35トークン = 700,000トークン`
    - Amazon Nova Lite の単価は100万トークンあたり入力 $0.06、出力 $0.24。月額は `{(120,000 × 0.06) + (700,000 × 0.24)} ÷ 1,000,000 = 0.1752 USD` となる ※この試算では無料枠による割引を考慮していない（ほかのAWSサービスの料金は別途かかる）
- AI ツールを使った箇所と、自分で確かめた範囲：
  - `AIツールを使った箇所`：Codexを使って確認手順、ログの読み方を整理した
  - `自分で確かめた範囲`：Terraformによるデプロイ、Microsoft Edgeを使ったCloudFront「Bedrock LLM チャットボット」画面動作、未ログイン時の `401`、CloudWatch Logsの出力
- 気づき・疑問：
  - 月額試算には短い質問の実測値を使った。会話を続けて履歴も入力に含まれると、1回あたりの入力トークン数と推論費用がどの程度増えるか気になった

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - `simplechat/frontend/src/App.jsx` の画面見出しに `（lec07「実装」）` を追記した（画面見出しを`Bedrock LLM チャットボット（lec07「実装」）`にした）。 チャットボット再デプロイの結果を公開画面で確認しやすくするため
- plan の差分（最後の行と、変わるリソース）：
  - `Plan: 1 to add, 1 to change, 1 to destroy.` S3に新しいJavaScriptファイルを追加し、`index.html` を更新して、古いJavaScriptファイルを削除する計画だった
- 変更の前後の結果（同じ質問での違い）：
  - 同じ公開URLで、変更後に見出しの末尾へ `（lec07「実装」）` が表示された。変更前後とも、同じ質問「こんにちは」に日本語の応答が返った
  - 画面見出しに `（lec07「実装」）` を追記しただけだったので変更前後の動作に大きな違いはなかった
- 戻し方と、戻した結果：
  - 見出しを元の文言に戻し、`npm run build` で再ビルドした。`terraform plan -out=lec07-restore.tfplan` で差分を確認し、`terraform apply lec07-restore.tfplan` を実行した。適用結果は `1 added, 1 changed, 1 destroyed` だった。同じ公開URLで元の見出しに戻り、「こんにちは」に日本語の応答が返ることを確認した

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
