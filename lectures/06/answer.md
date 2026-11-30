# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展

- やったこと：
  Claude CodeのMCPサーバーの設定方法について公式ドキュメントを調べ、演習で使用したapp/mcp_servers.jsonと比較した。

  調査日：2026年11月30日
  参照URL：https://code.claude.com/docs/en/mcp

- 結果：

  | 比較項目 | 演習 | Claude Code |
  |---|---|---|
  | 設定ファイル | app/mcp_servers.json | プロジェクト直下の.mcp.json、またはホームディレクトリの~/.claude.json |
  | ローカル接続 | command、args | command、args（stdio） |
  | リモート接続 | url | type: http、url |
  | 適用範囲 | 演習用エージェント | local、project、user |
  | 設定方法 | JSONファイルの編集 | JSONファイルの編集またはCLI |

  演習の用語集MCPサーバーをClaude Codeに登録する場合のコマンド例：

  ```bash
  claude mcp add --transport stdio --scope project glossary -- uv run python -m app.mcp_server
  ```

  外部のAWS Knowledge MCPサーバーを登録する場合のコマンド例：

  ```bash
  claude mcp add --transport http --scope project aws https://knowledge-mcp.global.api.aws
  ```

  Claude Codeでは、localは現在のプロジェクトでの個人利用、projectは現在のプロジェクトでの設定共有、userは全プロジェクトでの個人利用に対応する。

  演習の設定と基本構造は共通しているが、Claude Codeではリモート接続時の通信方式や設定の適用範囲を明示できる点が異なる。

  なお、今回は公式ドキュメントに基づく比較調査を行い、実際の接続試験は行っていない。

- 気づき・疑問：
  MCPを利用することで、特定のLLMやエージェントに依存せず、同じツールやデータベースを利用できる点が興味深かった。現在取り組んでいる医学文献からの情報抽出や臨床オントロジーの構築についても、検索や階層関係の取得などの機能をMCPサーバーとして実装することで、研究資源の再利用性を高められると考えた。また、医療情報を扱う場合には、読み取り権限と書き込み権限の分離や、外部への情報送信の制御も重要になると感じた。