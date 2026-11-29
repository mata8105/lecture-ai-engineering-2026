# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  - `[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})`
  - `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning Amazon S3 developer guide'})`
- 気づき・疑問：同じエージェントで、Codespaces 内で起動する fetch と、URL で接続する AWS の両方を使えた。AWS の検索は1つの質問に対して2回呼ばれ、検索語も変わっていた。


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に1行追加し、`get_lecture_summary` を MCP ツールとして公開した。
- 結果：ツール一覧に `glossary_get_lecture_summary` が追加された。「第2回では何を学びますか？」と質問すると、`glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回「ファインチューニングとLoRA」の概要が返った。テストは21件すべて通った。
- 気づき・疑問：サーバー側に1行追加するだけで、エージェントのコードや設定を変えずに、新しいツールを使えることが分かった。
