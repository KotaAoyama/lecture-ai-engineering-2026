# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
- 気づき・疑問：
- STEP 1〜3 の判定：STEP 1 は合格、STEP 2 は不合格、STEP 3 は合格
- STEP 2 で不合格になった原因：STEP2では instructions_sha が変更になった。STEP２以外ではページ番号を取得していたので。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：AIE_MODEL=gemini-3.1-flash-lite uv run --with mlflow==3.18.0 python -m app.gate --repeat 3 --name backup-model　を実行して結果を確認した
- 結果　→　切り替え先として使えない（レイテンシとトークン数が悪化している）：
    - 退行ケースの合格率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
    - 出典付与率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
    - latency_sec: 4.423333333333333 (ベースライン 2.453333333333333)
    - latency_sec_median: 3.26 (ベースライン 2.76)
    - latency_sec_max: 8.61 (ベースライン 2.86)
    - requests_per_question: 2 (ベースライン 2.3333333333333335)
    - input_tokens: 21967 (ベースライン 10565)
    - output_tokens: 2284 (ベースライン 652)
    - model_version: gemini-3.1-flash-lite (ベースライン gemini-3.5-flash-lite)
- 気づき・疑問：バージョンが変わるだけで性能がかなり違うことがわかった。
