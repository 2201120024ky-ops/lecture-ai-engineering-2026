# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'}) 
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'}),
[tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning', 'topics': ['general', 'reference_documentation']})
- 気づき・疑問：外部MCPサーバーへの接続では複数のツールが呼び出されている。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：MCPサーバーにget_lecture_summaryツールを公開し、一覧にツールが増えること、追加したツールが呼ばれること、テストが全て通ることを確認した。
- 結果：公開したツールが一覧に追加され、正しく呼ばれた。
- 気づき・疑問：1行書き足すだけで関数がツールとして公開されるのは非常に便利であると感じた。
