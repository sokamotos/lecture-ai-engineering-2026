# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
step1:合格
step2:不合格
step3:合格

- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
step2とstep1のrunを比較するとindex_shaが変化しているのでプロンプトが変わったことが分かる。
traceの比較を行うとoutputに(第n回、p??)の出力がなくなったことがわかった。

- 気づき・疑問：
MLflowからどこに原因があるかすぐにわかり、とても使いやすいと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：
- 結果：
```bash
@sokamotos ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run python -c "from app.gate import check_answer; print(check_answer('固定します（第2回・PDF p.99）', ['search_materials'], [], 2, {(2, 52)}))"
{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': False}
@sokamotos ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run python -c "from app.gate import check_answer; print(check_answer(' 固定します（第 2回・PDF p.52 ）', ['search_materials'], [], 2, {(2,
52)}))"
{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': True}
```
'cited_pages_retrieved': Falseで足したルールがFalseとなったことを確認した。

```bash
@sokamotos ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット a2c1d99（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  30 passed in 4.90s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・2.9 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・1.8 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 3 回・2.7 秒）
```
合格のままであることを確認した。

- 気づき・疑問：
付け加えたルールで不合格となるケースを作成したかったが、LLMに存在しないページを答えさせることは難しかった。
```bash
@sokamotos ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加_v3
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット a2c1d99（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  30 passed in 5.97s
  ベースラインから変わったもの: 物差し（評価セット）（答えが変わりうるので、段階1で測る必要があります）
[段階1] 退行ケース 4 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・2.5 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・1.9 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 3 回・3.0 秒）
  lec03-loop_test 出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  出典のページ ✗  → 不合格（モデル応答 3 回・2.8 秒）
      回答の冒頭: ご指定の第3回・p.90に関する資料を確認いたしましたが、ご提示いただいたページや「gate」の挙動に関する記述は、提供されている第1〜3回の講義資料には含まれ…
[集計]
  退行ケースの合格率: 0.75（ベースライン 1.00 ± 0.00）
  出典付与率: 0.75（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.50（ベースライン 2.33）
  1回の質問の時間: 平均 2.5 秒・中央値 2.6 秒・最大 3.0 秒（ベースライン 平均 2.6 秒）
[判定] 不合格：退行ケースのうち 1 件が不合格です。この変更はゲートで止まります
[run] MLflow に記録しました（experiment: lec08-gate ／ run: ルールを追加_v3）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 03:26:04 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
```
答えられない質問を加えた場合、「根拠の回 ✗  出典のページ ✗」となるため、LLMが正しく答えていても[段階0]で不合格になってしまうことが分かった。
実装する際にはgateの作り方をさらに工夫する必要がありそうだ。
