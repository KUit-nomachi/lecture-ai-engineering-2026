# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：mcp_servers.jsonを書き換えることでエージェントが認識できるツールが増えた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 
- やったこと：
基礎:app/mcp_server.pyにget_lecture_summaryを公開.server.tool()(tools.get_lecture_summary)を追記した.
実装:make_quiz関数をtools.pyに実装し,mcp_server.pyに登録した.
- 結果：
基礎:uv run python -m app.mcp_agent --trace \"第2回では何を学びますか？ "に対して[tool call]glossary_get_lecture_summary({'lecture': 2})となった.
実装:uv run python -m app.mcp_agent --trace \ "第99回のクイズを作って"に対して,
　　 返答:申し訳ありませんが、現在のところ「第99回」の講義は予定されていないか、またはデータが存在しません。講座の各回の内容については、第1回から最新の回までの範囲で対応しておりますので、どの回の内容について知りたいか、またはどのようなテーマのクイズを作成したいか教えていただければ、喜んでヒントや問題作成のお手伝いをいたします！
 　 [tool call]glossary_make_quiz({'lecture': 99})
 となった.
- 気づき・疑問：
共通:今回であれば,tools.pyに関数を用意してmcp_server.pyに登録するだけであったが,mcp_server.jsonに記述を行って登録したtoolもあったように,自身でtoolを作るかどうかという点において,どのようなtoolが既に存在しているかの把握は非常に重要なことだと感じた。
基礎:toolを登録する際に,server.tool()(tools.get_lecture_summary)\server.tool()(tools.make_quiz)のように複数に分けて記述したが,これらを纏めて登録することはできないのだろうか疑問に思った.
実装:複数回uv run python -m app.mcp_agent --trace \ "第99回のクイズを作って"という指示を行ったところ,関数に記述したように第99回講義の存在を否定したものの,その後に続く文章において用意していないツールを用いないとできないような提案を行うことがあった.これを防止する手法としてハーネスが存在するのだろうが,ツールとハーネスを連携させる方法はないのだろうか.
