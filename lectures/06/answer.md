# 第6回 解答

## 演習

<<<<<<< HEAD
- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
ツール名：search_glossary
第３回との違い：MCPサーバを経由して関するを呼び出している。
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：
[tool call]   glossary_search_glossary({'query': '3レベル'})
[tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
[usage] RunUsage(cost=Decimal('0.0006742'), details={'text_prompt_tokens': 689}, input_text_tokens=689, input_tokens=689, output_tokens=187, requests=2, tool_calls=1)
- MCP サーバーに公開したツールと、その説明文：
server = MCPServer(
    "aie2026-glossary",
    instructions="AIE2026（AIエンジニアリング実践講座）の用語集と各回の要点を提供する。",
)
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
[tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
> ## Documentation Index
> Fetch the complete documentation index at: http…
[tool call]   glossary_search_glossary({'query': 'MCP'})
[tool return] glossary_search_glossary -> [{"term": "MCP（Model Context Protocol）", "lecture": 3, "definition": "AIアプリと外部のツールやデータソースをつなぐためのオープンな標準プロトコル。MCPサーバーとして公…
[usage] RunUsage(cost=Decimal('0.0019322'), details={'text_prompt_tokens': 4199}, input_text_tokens=4199, input_tokens=4199, output_tokens=269, requests=3, tool_calls=2)

## 宿題

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyにtools.get_lecture_summary を MCP サーバのツールとして公開した。
- 結果：一覧にツールが増え、質問で呼ばれていた。
- 気づき・疑問：今回の演習は自分が行っている操作の意義などが分かりにくかった。
=======
<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
>>>>>>> upstream/main
