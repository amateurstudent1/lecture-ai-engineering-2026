# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

### 宿題
- **取り組んだレベル**: 基礎
- **やったこと**: `app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` の1行を書き足し、エージェント側のコードや設定を変更せずに `git status`、`--list-tools`、`--trace` 付き質問、`uv run pytest -q` を順に実行して動作確認を行った。
- **結果**:
  - `git status` で変更ファイルが `app/mcp_server.py` のみであることを確認した。
  - `--list-tools` で公開ツールが2個に増え、`glossary_get_lecture_summary` が一覧に追加されたことを確認した。
  - 「第2回では何を学びますか?」の質問に対し、`[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれて第2回の講義要点が回答された。
  - `uv run pytest -q` で `21 passed` となり、全テストが通過した。
- **気づき・疑問**: エージェントが起動時に `tools/list` でサーバーから最新の公開ツール一覧を取得する仕組みのため、サーバー側の公開設定を1行追加するだけでエージェント側を一切修正せずに新ツールを利用できることを確認できた。