# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
  + website_bucket_name        = (known after apply)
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

- STEP 4 の apply の最後の行：
website_bucket_name = "simplechat-web-59c2cab9edf8ced08ca3b090c7"
- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E1M3XAAG6J4KQ1"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T12:11:58.135000+00:00 2026/11/30/[$LATEST]e87e91849cb547a3ab0d4de92151a6c2 Bedrock response: {"output": {"message": {"content": [{"text": "It looks like you've typed \"aaa.\" How can I assist you today? If you have any questions or need information on a specific topic, feel free to let me know! Whether it's about a particular subject, a problem you're facing, or something else entirely, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 66, "totalTokens": 68, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T12:11:58.143000+00:00 2026/11/30/[$LATEST]e87e91849cb547a3ab0d4de92151a6c2 REPORT RequestId: 224e0e1b-041a-40ad-8435-9e62d671a1bf    Duration: 6038.12 ms    Billed Duration: 6410 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 371.49 ms
# ここから先はコピペしそびれました...
```

- 気づき・疑問：
AWSでの実装までが滅茶苦茶早かった。
今回は設定したメールアドレスでしか使えないように設定したが、このようなセキュリティ対策が開発環境では大事だと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
model_id = "us.amazon.nova-micro-v1:0"に変更。
同時にチャットボットのheaderを<h1>Bedrock LLM チャットボット (nova-micro-v1:0)</h1>に変更。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
terraform plan -out=day7.tfplanで変更箇所の確認。
Reactをビルドしなおしたので、1 to add, 1 to destroyとなり、index.htmlの内容が変わったので2 to changeとなった。
- STEP 5 の Lambda のログの確認
```text
(aie2026-exercises) @sokamotos ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-11-30T14:38:18.590000+00:00 2026/11/30/[$LATEST]8edf1a1abd7944ac9b18a4c8b5545b8a Using model: us.amazon.nova-micro-v1:0
2026-11-30T14:38:22.262000+00:00 2026/11/30/[$LATEST]8edf1a1abd7944ac9b18a4c8b5545b8a Bedrock response: {"output": {"message": {"content": [{"text": "It looks like you might have entered \"aaa\" by accident or didn't provide a clear question. How can I assist you today? If you have any specific questions or need information on a particular topic, just let me know!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 48, "totalTokens": 50, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T14:38:22.265000+00:00 2026/11/30/[$LATEST]8edf1a1abd7944ac9b18a4c8b5545b8a REPORT RequestId: bb062896-237b-4e2d-a912-c89df6e3bafa    Duration: 5649.32 ms    Billed Duration: 6051 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 401.62 ms
2026-11-30T14:38:27.148000+00:00 2026/11/30/[$LATEST]8edf1a1abd7944ac9b18a4c8b5545b8a Using model: us.amazon.nova-micro-v1:0
2026-11-30T14:38:27.890000+00:00 2026/11/30/[$LATEST]8edf1a1abd7944ac9b18a4c8b5545b8a Bedrock response: {"output": {"message": {"content": [{"text": "To provide you with the current time, I'd need to know your time zone or location. However, without that information, I can't give you an exact time. You can check the current time on your device or through an online world clock. If you provide your time zone, I can offer a more precise answer."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 58, "outputTokens": 68, "totalTokens": 126, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T14:38:27.891000+00:00 2026/11/30/[$LATEST]8edf1a1abd7944ac9b18a4c8b5545b8a REPORT RequestId: 2aa0aa7c-f029-40f8-a0a1-5fee6c7182c7    Duration: 742.48 ms     Billed Duration: 743 ms Memory Size: 128 MB     Max Memory Used: 92 MB
```
今回だと、平均して1往復当たり入力が30トークン、出力が58トークンとかなり少ない。
amazon nova microは1M input tokensでUSD 0.035, 1M output tokensでUSD 0.14なので、
仮に1日100往復を100日間使っても入力でUSD 0.035*0.3=0.0105、出力でUSD 0.14*0.58=0.0812となる。
もともとnova microは安いが、少し見積もりが甘いかもしれない。
- AI ツールを使った箇所と、自分で確かめた範囲：
AIツールは今回は使っていない。変更箇所を全て自身で確かめた。
- 気づき・疑問：
terraformのログの見方が少しわかった気がするが、
terraformとgitの違いが分かりにくいと感じた。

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
