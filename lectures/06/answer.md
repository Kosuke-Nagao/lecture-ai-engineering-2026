# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
  - 通常版：`search_materials`
  - MCP版：`glossary_search_glossary`

- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})

- 気づき・疑問：
  - 通常版の関数ツールもMCP経由のツールも、モデルには名前・説明・引数が提示された。`--list-tools` で使えるツールを確認し、`--trace` で実際に呼ばれたツールを確認できた
  - STEP 4ではAWS Knowledge MCPサーバーを追加すると、利用可能なツールが2個から7個に増えた。実際の質問ではドキュメント検索が2回呼ばれた
    - 1回目の検索結果の先頭はS3関連のSkillで、英語の検索語で再検索すると、S3 Versioningの説明を含むAWSドキュメントが返った（疑問点：日本語でのプロンプトでも英語で検索してくれるのは、LLMのデフォルトで英語でも検索するようになっているのだろうか）

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
