# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 Versioning overview'})
- 気づき・疑問：MCP サーバーは名前と説明文、引数をモデルに渡す形でツールを公開し、エージェントから同じように呼び出せました。コマンド起動の glossary/fetch と URL 接続の AWS では設定方法とサーバーの実行場所が違いました。外部サーバーの結果やツール説明がモデルに渡るため、提供元とリスクを確認する必要があると分かりました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：発展。自分が使っているソフトウェアとして VS Code の GitHub Copilot（Copilot harness）を選び、VS Code公式ドキュメントで MCP サーバーの設定方法を調べました。演習で使った `app/mcp_servers.json` と、設定場所・stdio（コマンド起動）・HTTP（URL接続）・有効になる範囲を比較しました。
- 結果：
  - 調べた日付：2026年11月30日
  - 設定を書く場所：
    - VS Code の Copilot Agent Customizations から MCP サーバーを追加できます。個人設定では `Copilot Global` を選び、`$COPILOT_HOME/mcp-config.json`（`COPILOT_HOME` 未設定時は `~/.copilot/mcp-config.json`）に保存されます。
    - チームやリポジトリ内で共有する場合は、ワークスペースのルートにある `.mcp.json` を使います。
  - コマンドで起動する書き方：ポータブル形式ではサーバーごとに `type: "stdio"`、`command`、`args` を書きます。演習では `app/mcp_servers.json` の `mcpServers.glossary` に `command: "uv"`、`args: ["run", "python", "-m", "app.mcp_server"]` としており、概念は同じです。VS Code形式では先に `type: "stdio"` を明示し、必要に応じて `cwd` や `tools` を追加できます。
  - URLで接続する書き方：VS Codeではリモートサーバーに `type: "http"` と `url` を指定します。例えば公式ドキュメントでは `https://mcp.context7.com/mcp` のように記述します。演習の設定には `"url"` のサーバーがなく、STEP 4で外部サーバーを追加した場合は同じくサーバーエントリ内に `"url"` を指定する形式でした。
  - 有効になる範囲：VS Codeでは個人の `Copilot Global` はホスト上のワークスペースや互換 Copilot 利用先で共有されます。一方、ワークスペースの `.mcp.json` はそのリポジトリ内で共有します。演習の `app/mcp_servers.json` はリポジトリ内の演習用ファイルで、エージェントの `app/mcp_agent.py` がこのファイルを明示的に読み込むため、この演習の実行範囲に限定されています。
  - 比較した主な違い：演習とVS Codeのポータブル形式はトップレベルの `mcpServers` を共通して使っていますが、演習の設定は最小構成で `command` と `args` が中心です。VS Code/Copilotのポータブル形式は `type` を明示し、stdioなら `cwd`・`env`、HTTPなら `url`・`headers`、ツールの利用範囲なら `tools` を指定できます。また、演習の設定はファイルを直接指定して読むプロジェクト内設定である点、VS Codeは個人用の管理ファイルまたはワークスペースの `.mcp.json` で管理できる点が違います。
  - 参照した公式ドキュメント：
    - https://code.visualstudio.com/docs/agent-customization/mcp-servers
    - https://code.visualstudio.com/docs/agents/reference/mcp-configuration
- 気づき・疑問：設定ファイル名や場所だけでなく、プロジェクト共有と個人設定の使い分け、セキュリティ上のトラストやツール承認が重要だと分かりました。演習の `mcpServers` とVS Codeのポータブル形式は似ていますが、型の明示や認証ヘッダーなどの項目があるので、そのままではなく対象クライアントの正式な形式を確認して移行する必要があります。
