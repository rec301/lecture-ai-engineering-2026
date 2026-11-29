# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning Amazon Simple Storage Service', 'topics': ['general']})
- 気づき・疑問：接続先を設定することで、外部のMCPサーバーに接続されることがわかりました。外部ツールを使う際は、ツールの注意事項を読んだり、信頼できるツールかを確認したりすることを意識したいです。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：get_lecture_summaryをMCPサーバーに公開する
- 結果：コマンドは正常に実行でき、テストもパスした。
- 気づき・疑問：mcp_server.pyにツールを追加することで、公開するツールの追加ができることがわかった。
