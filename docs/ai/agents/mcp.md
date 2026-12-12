# MCP（Model Context Protocol）

## 何か

LLMアプリケーションと外部ツール・データソースを接続するための標準プロトコル。
Anthropicが2024年11月に公開したオープン標準。現在は Linux Foundation 傘下の Agentic AI Foundation（AAIF）が運営に関わり、OpenAI・Google など他社のクライアントにも広く採用されている。

仕様は日付でバージョン管理される。2026年12月時点の最新は **2026-07-28 版**で、初公開以来最大の変更が入った（[仕様の変更点](#仕様の変遷)参照）。

```mermaid
flowchart LR
    App["LLMアプリ\n（Claude, Cursor など）"] <-->|MCP| Server["MCPサーバー\n（DB・ファイルシステム・API）"]
```

## なぜ重要か

MCP以前は、ツール連携を各アプリが独自に実装していた。
MCPが標準化することで：

- 一度MCPサーバーを作れば、対応する全クライアントで使える
- クライアント側はMCPを実装するだけで全サーバーに接続できる
- エコシステムが共有される（コミュニティ製サーバーを流用できる）

USB-Cのようなもの：デバイス（クライアント）とケーブル（サーバー）の規格を統一。

## アーキテクチャ

```mermaid
flowchart TB
    subgraph host["MCP Host（Claude Desktop / IDE など）"]
        subgraph app["LLM Application"]
            C1["MCP Client"]
            C2["MCP Client"]
        end
    end

    C1 <-->|stdio/Streamable HTTP| S1["MCPサーバーA\n（ファイルDB）"]
    C2 <-->|stdio/Streamable HTTP| S2["MCPサーバーB\n（GitHub API）"]
```

## MCPサーバーが提供できるもの

### Tools（ツール）

LLMが呼び出せる関数。ファイル操作・API実行・DB検索など。

```ts
server.tool('search_database', {
  query: z.string().describe('検索クエリ'),
  limit: z.number().optional().default(10),
}, async ({ query, limit }) => {
  const results = await db.search(query, limit);
  return { content: [{ type: 'text', text: JSON.stringify(results) }] };
});
```

### Resources（リソース）

LLMがコンテキストとして読み込めるデータ。ファイル内容・DBレコードなど。

```ts
server.resource('config://app', async () => ({
  contents: [{
    uri: 'config://app',
    mimeType: 'application/json',
    text: JSON.stringify(appConfig),
  }],
}));
```

### Prompts（プロンプトテンプレート）

再利用可能なプロンプトをサーバーが提供する。

## MCPサーバーの実装例（TypeScript）

```ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import { z } from 'zod';

const server = new McpServer({ name: 'my-server', version: '1.0.0' });

server.tool('get_weather', {
  city: z.string().describe('都市名'),
}, async ({ city }) => {
  const weather = await fetchWeather(city);
  return {
    content: [{ type: 'text', text: `${city}の天気: ${weather.description}` }],
  };
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

## トランスポート

### stdio（標準入出力）

ローカルプロセス間通信。最もシンプル。Claude DesktopやCLIツールで使われる。

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["/path/to/server.js"]
    }
  }
}
```

### Streamable HTTP

HTTP経由のリモート通信。Webサービスとして提供する場合に使う。リモートMCPサーバーの標準のトランスポート。

:::note[旧 HTTP+SSE は非推奨]
以前のリモート接続は HTTP+SSE だったが、2026-07-28 版で非推奨に分類された。新規に作るリモートサーバーは Streamable HTTP を使う。
:::

## 仕様の変遷

| 版 | 主な変更 |
|---|---|
| 2024-11-05 | 初版。stdio と HTTP+SSE |
| 2025-03-26 〜 2025-11-25 | Streamable HTTP の導入、OAuth による認可の整備 |
| 2026-07-28 | ステートレス化。セッションを廃止し、各リクエストにプロトコル版とクライアント能力を載せる。`server/discover` で対応版・能力を公開。Roots・Sampling・Logging が非推奨。OAuth のミックスアップ攻撃対策として認可レスポンスの issuer 検証を追加。機能の非推奨化に最低12か月の猶予を置くポリシーを導入 |

ステートレスになったことで、サーバーを水平スケールしやすくなった（セッション固定が不要）。2027年以降は3月・9月の年2回リリースの予定。

:::note[SDK と仕様の版]
上のコード例の API は SDK の版によって異なる。実装時は使う SDK の公式ドキュメントと、対応している仕様の版を確認する。
:::

## セキュリティ考慮点

- MCPサーバーはLLMの代わりにツールを実行するため、Prompt Injectionの経路になりうる
- サーバーに渡す権限は最小限にする
- 外部から取得したデータをそのままツール引数に使わない
- 出所の不明なコミュニティ製サーバーはコードを確認してから使う（ツール説明にも指示を仕込める）
- リモートサーバーは OAuth による認可を使い、トークンの権限スコープを絞る

## 主要なサーバー

- `@modelcontextprotocol/server-filesystem` - ファイル操作（公式の参照実装）
- GitHub・Slack・DB・ブラウザ操作などは、参照実装の多くがアーカイブされ、各サービス提供元の公式MCPサーバーに移っている。利用時は各サービスの公式ドキュメントを確認する

## Claude Codeとの関係

Claude Codeは MCP クライアントとして動作する。
`claude mcp add` コマンド、またはプロジェクト直下の `.mcp.json` でMCPサーバーを設定すると、Claude Codeがそのツールを使えるようになる。
