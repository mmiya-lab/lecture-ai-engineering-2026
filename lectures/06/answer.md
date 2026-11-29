# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：
[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]：
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
 MCP経由、外部のAWS経由の場合も、エージェントへの質問に対して、回答速度の遅延やエラーなく、スムーズにツールを活用した回答が得られた。
## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - 演習で使った用語集の MCP サーバーに、ツールをもう 1 つ公開した。
  - ツール名：（`get_lecture_summary`）変更はサーバー側の `app/mcp_server.py` のみ行った。
  - `git status` で、変更されたファイルが `app/mcp_server.py` だけであることを確認した。
  - 「第2回では何を学びますか？」と質問し、書き足したツールが呼ばれるか確認した。
  - `uv run pytest -q` を実行し、テストが通るか確認した。
- 結果：エージェント側の変更なく、追加したツールを活用でき、質問で書き足したツールが呼ばれることを[tool call]で確認した。
- 気づき・疑問：
エージェントに手を加えずに、MCPサーバにツールを追加・変更することで、利用目的に応じたエージェントシステムに調整できることがわかった。
