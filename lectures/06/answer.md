# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：MCPを利用することで，エージェントに外部のツールを追加できることが分かった。MCPサーバーごとに異なる機能が提供されており，用語検索やWebページの取得，AWSのドキュメント検索など，目的に応じて利用できる点が便利だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に get_lecture_summary を公開する処理を追加した。
- 結果：ツール一覧に glossary_get_lecture_summary が追加されたことを確認した。また，質問を実行し，追加したツールが呼び出されることを確認した。
- 気づき・疑問：MCPサーバー側にツールを追加することで，エージェント側のコードを変更せずに新しい機能を利用できる点が便利だと感じた。