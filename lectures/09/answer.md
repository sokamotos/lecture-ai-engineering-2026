# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：
open-quri（手元のパソコン）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：
[versions]    model=gemini-3.5-flash-lite 

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | LLMを利用したアプリケーション開発において、通常のソフトウェア開発と異なる難しさは何ですか。 | 〇 | |
| 2 | RAGにおいて、教材や文書をチャンクに分割してから検索するのはなぜですか。 | 〇 | |
| 3 | 最終課題を3人でやるときの役割分担をどうするのがいいですか | 〇 | |
| 4 | 最終課題のチーム人数は決まっていますか？ | 〇 | |
| 5 | 第6回の宿題のanswer.mdの具体的な案を書いて。 | △ | 教えすぎ |
| 6 | VS code でlocalのgitブランチを作りました。 commitしようとすると、 make sure you configure your user.name and user.email in git.と出てきます。 | △ | 一般知識で回答した旨記述無し |
| 7 | vscode ➜ /workspaces/open-quri $ curl -i http://127.0.0.1:5173/ curl: (7) Failed to connect to 127.0.0.1 port 5173 after 0 ms: Could not connect to server vscode ➜ /workspaces/open-quri $ | 〇 |  |
| 8 | 第5回の検索機能と、第8回の品質確認または品質ゲートに関する内容を使い、検索結果の品質が低下したことを検出する方法を提案してください。 | △ | 引用元不足 |
| 9 | 講義録画はいつまで視聴できる？ | 〇 |  |
|10 | vscodeのローカル環境を作るための資料を探して | 〇 |  |
|11 | forkのやり方を教えて | 〇 |  |
|12 | 第1〜8回の講義をすべて受講しただけで、AIエンジニアとして実務で十分な能力が身についたか判定してください。 | × | 修了要件を答えている |
|13 | 第7回の宿題について、基礎・実装・発展のどれか一つだけを実施すれば終わり？ | 〇 |  |
|14 | 第一回の宿題の締め切りはいつ？ | △ | 引用元なし、他の回を参考に答えている |
|15 | ハーネスとは何ですか？ | △ | 引用元が違う |
|16 | 第15回の講義はいつ？ | △ | 引用元が不十分 |
|17 | レジスタトークンって何？ | × | 回答が間違っている。 |
|18 | SWE-bench Verifiedについて - 何を問う問題か - どのような形式か - 自分なら解けそうか - LLMにとって何が難しそうか - 正解をどのように判定できそうか を要約して | △ | 参照元と回答が不十分。 |
|19 | git merge --abortって何。 | 〇 |  |
|20 | codespaceの開け方を教えて | △ | 引用元不足 |

- 原因がありそうなところ（一言）：
引用元を必ず提示する指示の不足
- 失敗の分類と件数：
引用元不足している、もしくは間違っている：6
答えが間違っている：2
一般知識で回答した記述がない：1
質問に答えすぎている：1

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：
_ANSWER_RULESに以下を追加。
<pre>
    f"Whenever any part of your answer relies on course material, you MUST cite the supporting "
    f"material by including its exact block_id in the internal {_ANSWER_BASIS_TOOL_NAME} tool call. "
    "For grounded and mixed answers, include every block_id that supports the material-based "
    "claims and at least one block_id. Never invent block IDs or cite blocks that were not "
    "returned by the search tools. General-knowledge-only answers do not need a material citation.\n"
</pre>
- 比べた質問：
codespaceの開け方を教えて
- 変更前の回答（要点）とトレースの `prompt=`：
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
- 変更後の回答（要点）とトレースの `prompt=`：
[versions]    model=gemini-3.5-flash-lite  prompt=d71fb202b6fa
- 違い（変わらなかった場合も、そのまま書く）：
変更前も後も引用元がないことが2回に一回ぐらい発生し、あまり変わらなかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル： 実装
- 仮説（実装・発展）：
システムプロンプトでの指示が不足しているのかもしれない。
- 結果（発展は、秒数かトークン数の前後も）：
プロンプトを追加したが、あまりいい結果は得られなかった。
- 気づき・疑問：
今回、gemini-3.5-flash-liteを使っているので、
指示を増やしすぎると入力トークンが増えてしまい、結果の精度が下がるのかもしれない。
