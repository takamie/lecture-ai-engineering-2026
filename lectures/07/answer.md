# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：aws_s3_object.config_js: Refreshing state... [id=simplechat-web-08353f128b7898c6fb797ae45e/config.js]
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
aws_lambda_function.chat: Refreshing state... [id=simplechat-chat]
```

- STEP 4 の apply の最後の行：Plan: website_bucket_name = "simplechat-web-08353f128b7898c6fb797ae45e"
- STEP 4 の `cloudfront_distribution_id`："E1LVU02E2ERQDH"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T14:26:52.424000+00:00 2026/12/05/[$LATEST]c1364d792b5341b2a23ed45011511dbc Using model: us.amazon.nova-lite-v1:0
2026-12-05T14:26:53.264000+00:00 2026/12/05/[$LATEST]c1364d792b5341b2a23ed45011511dbc Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをしたいですか？質問があればなんでも聞いてくださいね😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 20, "totalTokens": 23, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T14:26:53.284000+00:00 2026/12/05/[$LATEST]c1364d792b5341b2a23ed45011511dbc REPORT RequestId: 1e7e8312-7f7d-4b2d-92f7-4616093f1e72    Duration: 2649.12 ms    Billed Duration: 2992 ms        Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 342.32 ms
2026-12-05T14:26:59.091000+00:00 2026/12/05/[$LATEST]c1364d792b5341b2a23ed45011511dbc Using model: us.amazon.nova-lite-v1:0
2026-12-05T14:26:59.933000+00:00 2026/12/05/[$LATEST]c1364d792b5341b2a23ed45011511dbc Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、具体的な天気予報を提供することはできません。しかし、お住まいの地域の天気は、お使いのスマートフォンやPC、お手元にある天気予報アプリ、またはお住まいの地域のニュース番組で確認できます。天気予報は定期的に更新されるので、最新の情報を得ることができますよ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 34, "outputTokens": 81, "totalTokens": 115, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T14:26:59.944000+00:00 2026/12/05/[$LATEST]c1364d792b5341b2a23ed45011511dbc REPORT RequestId: 5de08d71-c214-4e3e-a464-9bffb64bae9d    Duration: 852.73 ms     Billed Duration: 853 ms Memory Size: 128 MBMax Memory Used: 90 MB
```

- 気づき・疑問：なんか面白い

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

| 動作 | ログで確かめたこと（時刻、使ったモデル、トークン数、実行時間） |
2026-12-05T14:36:08.196000+00:00
Using model: us.amazon.nova-lite-v1:0
"inputTokens": 288, "outputTokens": 296, "totalTokens": 584, 
Duration: 1699.40 ms    Billed Duration: 1700 ms 

| 公開範囲 | 画面の URL・API・サインアップを、誰が使えるか。ログインしないと何ができないか |
ログインした本人しか使えない。ログインしないと答えてくれない。

| 構成 | 「演習で作るアプリ」の表の役割が、どのリソースにあたるか（`terraform state list` で一覧を表示できます） |
data.archive_file.chat_lambda
data.aws_caller_identity.current
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html

| 月額試算 | 下の手順で計算した、推論の月額と、その前提 |
利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）
　　　　　＝20000 x (300x0.00006+300x0.00024)
         =1800ドル
月額試算は、利用量を仮定して積み上げます。

- AI ツールを使った箇所と、自分で確かめた範囲：天気などの質問に対して答えられうるかどうか
- 気づき・疑問：ちょっとした質問に対してこたえるだけでも、公開すると個人としてみると利用料が高い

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-********-us-east-1 を削除しました。
