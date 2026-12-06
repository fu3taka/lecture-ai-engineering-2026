# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

`  # aws_lambda_function.chat will be created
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
- STEP 4 の `cloudfront_distribution_id`：E3M0JYUOKHI5XD
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T15:55:44.952000+00:00 2026/12/06/[$LATEST]cb3819f21ac549b09a035bd5fdba7c24 Using model: us.amazon.nova-lite-v1:0
2026-12-06T15:55:47.217000+00:00 2026/12/06/[$LATEST]cb3819f21ac549b09a035bd5fdba7c24 Bedrock response: {"output": {"message": {"content": [{"text": "このチャットボットではさまざまなことができます。以下に主な機能をいくつか紹介します：\n\n1. **情報提供**: 一般的な質問やトピックに関する情報を提供します。例えば、科学、技術、歴史、文化など幅広い分野について質問できます。\n\n2. **アドバイス**: 特定の状況や問題に対するアドバイスを提供します。例えば、学習方法、キャリアの選択、健康管理などに関するアドバイスを求めることができます。\n\n3. **クリエイティブなサポート**: ストーリーのアイデア、詩や曲の歌詞、アイデアのブレインストーミングなど、クリエイティブな作業をサポートします。\n\n4. **学習支援**: 数学、物理、言語学習など、さまざまな科目の質問に答え、説明します。\n\n5. **プログラミングの質問**: プログラミング言語（Python、JavaScript、C++など）に関する質問に答え、コードの例を提供します。\n\n6. **翻訳**: 簡単な文章やフレーズの翻訳をサポートします。\n\n7. **エンターテイメント**: ジョーク、トリビア、映画や本のレコメンデーションなど、エンターテイメントに関する情報を提供します。\n\n8. **スケジュール管理**: 基本的なスケジュール管理やタスクリストの作成をサポートします。\n\n9. **ニュースの概要**: 最近のニュースやトレンドについて簡単な概要を提供します。\n\n10. **心理的サポート**: 基本的な心理的サポートやメンタルヘルスに関するアドバイスを提供しますが、専門的な診断やカウンセリングには適していません。\n\n質問やリクエストがあれば、どうぞお気軽にお尋ねください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 370, "totalTokens": 379, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
```

- 気づき・疑問：
state を Codespace のローカルではなく S3 バケットに保存することで、開発環境を作り直してもインフラの状態を維持・削除できる点や、terraform.tfvars や backend.hcl を .gitignore で除外してアカウントIDやメールアドレスをリポジトリに残さない設計が重要である。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：simplechatをデプロイして動作確認を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作: 「このChatbotでどんなことでできますか？」に対するQ&Aの結果
    - 使ったモデル: us.amazon.nova-lite-v1:0
    - Input tokens: 9
    - Output tokens: 370
    - Total tokens: 379
    - 実行時間: 4089.71 ms
  - 公開範囲: 
    - 画面のURL: 誰でもアクセスできる
    - API: Cognitoで発行された認証トークンを持つユーザーのみ利用できる
    - サインアップ: 画面上でのサインアップはできない (Terraformのallowed_emails に登録する必要がある)
    - ログインしないとできないこと: チャット画面へのアクセスおよびLLMへの質問送信/回答取得
  - 構成
    - 画面の配信: aws_cloudfront_distribution.website
    - 画面ファイルの保存: aws_s3_bucket.website
    - 利用者の認証: aws_cognito_user_pool.main
    - APIの入口: aws_api_gateway_rest_api.chat
    - アプリの処理: aws_lambda_function.chat
    - 回答の生成: aws_iam_role_policy.chat_lambda_bedrock
    - ログ: aws_cloudwatch_log_group.chat_lambda
  - 月額試算
    - 仮定
      - 1ヶ月の質問数: 利用者 100 人 × 10回/日 × 20日/月 ＝ 20,000回/月
      - 1回あたりのトークン数: 入力: 100トークン, 出力: 300トークン
      - Amazon Nova Liteの単価: 入力: $0.06/1Mトークン, 出力: $0.24/1Mトークン
    - 月額の試算
      - 総入力トークン数: 20,000回 × 100トークン = 2,000,000トークン
      - 総入力料金: 2,000,000 × ($0.06 / 1,000,000) = $0.12
      - 総出力トークン数: 20,000回 × 300トークン = 6,000,000トークン
      - 総出力料金: 6,000,000 × ($0.24 / 1,000,000) = $1.44
      - 月額料金: $0.12 + $1.44 = $1.56
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AIツールを使った箇所: なし
  - 自分で確かめた範囲: 全て
- 気づき・疑問：
  - AIモデルの料金は、1トークンあたりではなく、100万トークンあたりの料金が規定されている。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<アカウントID>-us-east-1 を削除しました。
