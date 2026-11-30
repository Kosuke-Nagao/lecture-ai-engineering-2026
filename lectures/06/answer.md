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
    - 1回目の検索結果の先頭はS3関連のSkill（S3のメタデータを調べるための作業手順書 querying-aws-s3）で、英語の検索語で再検索すると、S3バージョニングの説明を含むAWSドキュメントが返った（疑問点：日本語でのプロンプトでも英語で検索してくれるのは、LLMのデフォルトで英語でも検索するようになっているのだろうか）

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：
  - **実装**

- やったこと：
  - 用語集MCPサーバーに`make_quiz`を追加した。指定された回の用語から確認クイズを1問作り、用語集に登録されていない回が指定された場合は、指定できる回を案内するメッセージを`return`するようにした

- 結果：
  - uv run python -m app.mcp_agent --trace "第2回のクイズを作って" を実行。以下のクイズと正解が作成された。`trace` より上では、正解を表示させず、`trace` より下の[tool return]でツールが返した`正解：事前学習`と表示した
    > uv run python -m app.mcp_agent --trace "第2回のクイズを作って"
    > [server] glossary: コマンドで起動（uv run python -m app.mcp_server）<br>
    > [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）<br>
    > [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）<br>
    > [model] gemini-3.5-flash-lite<br>
    > [tools] MCP サーバー（app/mcp_servers.json）<br>
    > 第2回の確認クイズをお出しします！考えてみてくださいね。<br>

    > ---<br>
    > **【第2回 確認クイズ】**<br>
    > 大量の汎用テキストで、次のトークンを予測するようにモデルを学習させる最初の段階。言語の知識や一般的な常識の多くはここで身につく。<br>
    > この用語は何でしょうか？<br>
    > ---<br>
    > （関連回：第2回）<br>

    > --- trace ---<br>
    > [tool call]   glossary_make_quiz({'lecture': 2})<br>
    > [tool return] glossary_make_quiz -> 問題：大量の汎用テキストで、次のトークンを予測するようにモデルを学習させる最初の段階。言語の知識や一般的な常識の多くはここで身につく。<br>
    > 正解：事前学習…<br>
    > [usage] 入力 5,444 tokens / 出力 98 tokens / モデル応答 2 回<br>

  - （講義回にはない範囲外の例として）第99回を指定すると`[tool return]`にクイズを作れない理由と、指定できる回（第1, 2, 3, 4, 6回）が表示された。モデルは最終回答でその指定できる回の一覧を示し、どの回のクイズをつくるか尋ねた
    > uv run python -m app.mcp_agent --trace "第99回のクイズを作って"<br>
    > [server] glossary: コマンドで起動（uv run python -m app.mcp_server）<br>
    > [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）<br>
    > [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）<br>
    > [model] gemini-3.5-flash-lite<br>
    > [tools] MCP サーバー（app/mcp_servers.json）<br>
    > 第99回の講義は用語集に登録されていないため、クイズを作成することができません。<br>

    > 現在、用語集に登録されているのは以下の回です：<br>
    > - 第1回<br>
    > - 第2回<br>
    > - 第3回<br>
    > - 第4回<br>
    > - 第6回<br>

    > どの回のクイズを作りますか？ご希望の回をお知らせください。<br>

    > --- trace ---<br>
    > [tool call]   glossary_make_quiz({'lecture': 99})<br>
    > [tool return] glossary_make_quiz -> 第99回のクイズは作れません。用語集に登録されている回から選んでください（第1回、第2回、第3回、第4回、第6回）。…<br>
    > [usage] 入力 5,445 tokens / 出力 93 tokens / モデル応答 2 回<br>


- 気づき・疑問：
  - 範囲外の入力でも、ツールが`return`で理由と選択肢を返せば、モデルはその内容を基に、ユーザーが次に取れる行動まで案内できると分かった
