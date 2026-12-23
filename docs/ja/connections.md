**[English](../en/connections.md)** | [概要に戻る](overview.md)

# 接続方法

UAIP には 4 つのトランスポートが用意されています。用途に合ったものを選んでください。

| トランスポート | ポート（Editor） | ポート（Packaged） | 主な用途 |
|---|---|---|---|
| **MCP Bridge** | — | — | AI クライアント（Claude Code・Cursor・Windsurf・Copilot など） |
| **HTTP API** | 8765 | 8767 | 独自ツール連携・REST クライアント・CI/CD パイプライン |
| **WebSocket** | 8766 | 8768 | リアルタイムストリーミングと永続接続 |
| **CLI** | — | — | 単発の自動化やシェルスクリプト |

> **デモ版の制限**：デモバイナリは **MCP トランスポートのみ** に対応しています。HTTP・WebSocket・CLI を使うには製品版が必要です。

> **Claude Code を使っていて MCP サーバーを立てたくない場合**: [Claude Code Plugin](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-AgentPlugins/blob/main/docs/ja/claude-code-plugin.md) は、MCP を使わずに Claude Code から UAIP へ到達する別の方法です。少数の事前承認済みスクリプトを通じて、下記の HTTP API へ直接アクセスします。この後に続く MCP Bridge のセクションの代替であり、同じエディタセッションに対して両方を同時に使うものではありません。

---

## トランスポート比較

```mermaid
flowchart LR
    AI["AI クライアント<br/>Claude / Cursor / …"] -->|stdio| MCP[MCP Bridge]
    MCP -->|"HTTP /mcp"| Ed[(UE Editor)]
    Tool[CI / スクリプト] -->|"HTTP POST"| Ed
    WSC[WebSocket クライアント] -->|"WS フレーム"| Ed
    Shell[シェル / バッチ] -->|"-uaip-request / stdin-stream"| Ed
    Ed -->|書き込み| Artifacts[(Saved/UAIP/&lt;Session&gt;)]

    style MCP fill:#dfe
    style Ed fill:#eef
```

4 つのトランスポートはエディタ内の同じディスパッチコアに終端するので（[アーキテクチャ](architecture.md) を参照）、どれを使っても Capability と Policy の挙動は同じです。

---

## MCP Bridge

AI クライアントと連携するなら MCP Bridge がおすすめです。単一の Windows 実行ファイル（`uaip-mcp-bridge.exe`）が AI クライアントと UE Editor の間に立ち、MCP のツール呼び出しを内部で UAIP の HTTP リクエストに変換します。AI クライアント ↔ Bridge は MCP の stdio、Bridge ↔ UE Editor はループバック HTTP で通信します。Python などのランタイムは不要です。必要なときはエディタの起動も行います。

5 分で動かす最短ルートは [クイックスタート](quickstart.md) を参照してください。

**Bridge 本体とそのドキュメントは、専用のリポジトリ** [UnrealAIIntegrationPlatform-MCPBridge](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/overview.md) にあります。Fab のパッケージング規約によりプラグインには同梱しないので、そのリポジトリの [Releases](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases) から zip をダウンロードしてください。1 つの zip を対応するすべての UE バージョンで使えます。

| 内容 | 参照先 |
|---|---|
| 前提条件・ダウンロードと確認・`install` / `repair`・1.x の Bridge からの移行・MCP サーバーキー・登録 | [インストール](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/installation.md) |
| クライアントごとの設定と動作確認 | [Claude Code](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/clients/claude-code.md) / [Codex CLI](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/clients/codex.md) / [Claude Desktop](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/clients/claude-desktop.md) / [Cursor](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/clients/cursor.md) / [Windsurf](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/clients/windsurf.md) / [Copilot](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/clients/copilot.md) |
| ツール・シナリオ実行・ゲストモード・エディタの状態・長時間コマンド・進捗通知・リロード | [使い方](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/usage.md) |
| `config.json` の全キー | [設定](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/configuration.md) |
| 起動・インストール・接続の問題 | [トラブルシューティング](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/troubleshooting.md) |
| どの Bridge がどの UAIP で使えるか | [対応バージョン](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/compatibility.md) |

> **UAIP 1.2.0 以降**: Bridge は、ロールトークンの資格情報をリクエストに付ける前に、[instance proof](security.md#instance-proof) 経由でエディタの身元を照合します。新規接続の最初のリクエスト、および再接続・再起動・config reload の後に毎回行われます。これ自体に追加の設定は不要ですが、`config.json` の `uproject_path`（元々どのモードでも無条件で必須。[設定](config.md#mcp-bridge-configjson) 参照）は、Bridge がこの照合用の起動ごとの秘密値ファイルを読む起点でもあります。`role_token` / `role_name` でロールを設定する場合、`uproject_path` は単に存在するだけでなく正しい値である必要があります。

---

## HTTP API（製品版）

HTTP API は REST インターフェースを公開します。AI クライアントを介さない独自スクリプト・CI/CD・独自ツール連携に向いています。FullHTTP モードでも socket 層はループバック（`127.0.0.1`）にバインドされ、別 PC から到達するにはエンジン設定層での bind アドレス上書きを運用者が明示的に行う必要があります（UAIP 側にはそのための設定項目はありません）。詳細は [セキュリティ → ネットワーク面](security.md#ネットワーク面) を参照。

### 有効化

エディタを `-uaip-http-enable` フラグ付きで起動します：

```
UnrealEditor.exe MyProject.uproject -uaip-http-enable
```

ポートを変更する場合（デフォルト：Editor `8765`・Packaged `8767`）：

```
UnrealEditor.exe MyProject.uproject -uaip-http-enable -uaip-http-port=9000
```

### 認証

起動時に UAIP がランダムな 32 文字の Bearer トークンを以下に書き込みます：

```
Saved/UAIP/EditorHttpAuthToken.txt
```

すべてのリクエストにこのトークンを含めてください：

```http
Authorization: Bearer <token>
```

開発環境・CI 環境で認証を無効にする場合（本番環境では使用しないこと）：

```
-uaip-http-no-auth
```

**UAIP 1.2.0 以降**、きちんとした振る舞いのクライアントは、このトークンをリクエストに付ける**前に**、新設の未認証ルート `GET /uaip/instance-proof`（下表参照）で、自分が本当にこのプロジェクトのエディタと話しているか（再起動後に同じポートに居座った別プロジェクトのエディタや無関係なプログラムではないか）を確かめます。MCP Bridge・[Claude Code Plugin](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-AgentPlugins/blob/main/docs/ja/claude-code-plugin.md) はどちらもこれを自動で行います。プロトコルの詳細は [セキュリティ → Instance proof](security.md#instance-proof) を参照してください。

### エンドポイント

| メソッド | パス | 説明 |
|---|---|---|
| GET | `/uaip/health` | ヘルスチェック — `{"status":"ok"}` を返す |
| GET | `/uaip/instance-proof?challenge=<64桁の小文字16進>` | 資格情報を送る**前に**、このポートがこのプロジェクトのエディタかを確認する — 認証不要。[セキュリティ → Instance proof](security.md#instance-proof) 参照 |
| GET | `/uaip/capabilities` | 現在のセッションで利用可能な Capability 一覧 |
| POST | `/uaip/sessions` | セッション作成 — `{"SessionId":"..."}` を返す |
| DELETE | `/uaip/sessions/:sessionId` | セッション終了 |
| POST | `/uaip/commands` | コマンド実行 |
| POST | `/uaip/scenarios` | シナリオ実行（完了まで待機） |
| GET | `/uaip/artifacts/:artifactId` | Artifact のダウンロード |
| GET | `/uaip/sessions/:sessionId/artifacts` | セッションの Artifact 一覧 |

### コマンド実行例

```http
POST /uaip/commands
Content-Type: application/json
Authorization: Bearer <token>

{
  "Command": "UAIP.Core.HealthCheck",
  "Params": {},
  "SessionId": "my-session",
  "TimeoutSeconds": 300
}
```

`TimeoutSeconds` は任意のトップレベルフィールド（`Params` の中ではない）です。1〜1800 の JSON 数値を指定すると、このリクエストに限り下記の既定 120 秒を上書きします。長時間かかる Automation Test の実行など、コマンドがまだ正当に処理を続けているのに打ち切られてしまう事態を避けられます。省略すれば既定の 120 秒のままです。範囲外の値・型違い・数値の文字列（`"300"` のような）を指定すると、コマンドの実行前に HTTP 400・`ErrorCode: "InvalidParams"` で拒否されます。全フィールドの一覧は [API リファレンス → リクエスト形式](api.md#2-リクエスト形式)（§2.1）を参照してください。

レスポンス：

```json
{
  "Success": true,
  "Result": { ... },
  "Artifacts": [...],
  "ErrorCode": "Success",
  "ErrorMessage": ""
}
```

### 制限値

| 項目 | 上限 |
|---|---|
| 最大リクエストボディ（単発のコマンド） | 64 KiB — `POST /uaip/commands` と、`uaip_run_scenario` 以外の `POST /mcp` の要求。超えると 413 |
| 最大リクエストボディ（シナリオ） | 1 MiB — `POST /uaip/scenarios` と、`POST /mcp` の `uaip_run_scenario`。シナリオそのものの上限、WebSocket・CLI の上限と同じ。超えると 413 |
| 最大 Artifact レスポンス | 100 MiB |
| 最大同時コマンド数 | 1（既定。ini で受動的待機コマンドを除外可能 — HTTP / MCP のみ。[設定リファレンス → `[UAIP.Transport]` 受動的待機の同時実行](config.md#uaiptransport--受動的待機の同時実行既定オフ) 参照） |
| コマンドタイムアウト | 120 秒（既定。任意のトップレベルフィールド `TimeoutSeconds`（1〜1800 秒）でリクエストごとに上書き可 — 上記 [コマンド実行例](#コマンド実行例) 参照） |

---

## WebSocket（製品版）

WebSocket トランスポートはリアルタイムログストリーミングに対応した永続的な双方向接続を提供します。

### 有効化

```
UnrealEditor.exe MyProject.uproject -uaip-ws-enable
```

Shipping 以外のパッケージしたゲームでは、`-uaip-ws-enable` だけでサーバーが起動します。プロジェクトで WebSocketNetworking プラグインを有効にする必要はありません（パッケージにリンクされているモジュールを UAIP が読み込み、そのことをログに出します）。Shipping のゲームには、プロジェクトの `.uproject` で WebSocketNetworking を有効にしたときだけ WebSocket トランスポートが入ります。[セキュリティ](security.md#ネットワーク面) を参照してください。

ポートを変更する場合（デフォルト：Editor `8766`・Packaged `8768`）：

```
UnrealEditor.exe MyProject.uproject -uaip-ws-enable -uaip-ws-port=9001
```

### 接続 URL

```
ws://127.0.0.1:8766/
```

接続はローカルホスト（`127.0.0.1` および `::1`）に限定されます。

### 認証

起動時に UAIP がトークンを以下に書き込みます：

```
Saved/UAIP/EditorWsAuthToken.txt
```

接続の最初のフレームとして、トークンを入れた `Auth` フレームを送ってください：

```json
{
  "Type": "Auth",
  "ClientProtocolVersion": "1.0",
  "Token": "<token>"
}
```

`ClientProtocolVersion` は省略できます。指定する場合は、メジャーバージョンがサーバーと一致している必要があります。サーバーは `Welcome` を返し、接続が閉じるまで認証済みとして扱います。コマンドはその後に送ります：

```json
{
  "Type": "CommandRequest",
  "RequestId": "req-001",
  "Command": "UAIP.Core.HealthCheck",
  "Params": {}
}
```

`SessionId` は省略するか、`Welcome` で受け取った値を渡してください。この接続では、それ以外の値は受け付けません。

トークンが無い・間違っている場合と、メジャーバージョンが一致しない場合、サーバーは `AuthFailed`（`Reason: unauthorized`）を返して[接続を切り離します](#切り離された接続)。最初のフレームが `Auth` でない場合は、何も返さずに切り離します。

認証を無効にする場合（開発・CI 環境のみ）：

```
-uaip-ws-no-auth
```

この場合も、最初のフレームは `Auth` にする必要があります。`Token` を検査しなくなるだけです。

### ハンドシェイクとメッセージフロー

```mermaid
sequenceDiagram
    autonumber
    participant C as WS クライアント
    participant S as Editor WS サーバ

    C->>S: WebSocket upgrade（ws://127.0.0.1:8766/）
    S-->>C: AuthChallenge
    C->>S: 最初のフレーム { Type: "Auth", Token }
    alt 認証成功
        S-->>C: Welcome { SessionId, Capabilities }
        loop 接続中
            C->>S: CommandRequest / ScenarioRequest
            S-->>C: CommandProgress（コマンドの実行中）
            S-->>C: CommandResponse / ScenarioResponse
            S-->>C: OutputLogEntry（SubscribeOutputLog の後）
        end
    else 認証失敗
        S-->>C: AuthFailed { Reason: "unauthorized" }
        Note over C,S: サーバーが接続を切り離す
        C->>S: ソケットを閉じる
    end
```

### メッセージタイプ

**Inbound（クライアント → サーバー）：**

| `Type` | 用途 |
|---|---|
| `Auth` | 認証 — 最初に送るフレーム |
| `CommandRequest` | コマンド実行 |
| `ScenarioRequest` | シナリオ実行 |
| `SubscribeOutputLog` | `OutputLogEntry` の受信を始める |
| `UnsubscribeOutputLog` | `OutputLogEntry` の受信を止める |

**Outbound（サーバー → クライアント）：**

| `Event` | 用途 |
|---|---|
| `AuthChallenge` | 認証要求 |
| `Welcome` | 認証成功 — `SessionId` と `Capabilities` を含む |
| `AuthFailed` | 認証失敗（`Reason: unauthorized`） — 接続は切り離される |
| `ConnectionRejected` | 下の `Reason` の表を参照 |
| `CommandProgress` | 実行中のコマンドの進捗 |
| `CommandResponse` | コマンド結果、またはフレームの拒否 |
| `ScenarioResponse` | シナリオ結果 |
| `OutputLogSubscribed` / `OutputLogUnsubscribed` | ログの購読を開始した／停止した |
| `OutputLogEntry` | ストリーミングログ行（リアルタイム） |
| `OutputLogDropped` | 出力が速すぎて省いたログの行数（`Count`） |

`ConnectionRejected` の `Reason`：

| `Reason` | 意味 | 接続 |
|---|---|---|
| `TooManyConnections` | 使用中の接続がすでに 4 本ある | 受け付けていない。ソケットを閉じる |
| `HandshakeTimeout` | 5 秒以内に `Auth` が成功しなかった | 切り離される |
| `MissingTypeField` | 認証後のフレームに `Type` が無い | そのまま使える |

### 出力ログのストリーミング

クライアントが `{"Type": "SubscribeOutputLog"}` を送ると、サーバーは UE のログ出力をリアルタイムで `OutputLogEntry` イベントとして送信します。`AllowLogDump` が `True` でない限り（既定は `False`）、購読は拒否されます。拒否の返し方は [API → WebSocket エンベロープ](api.md#32-websocket-エンベロープ) を参照してください。`Display` より詳細なレベルの行と、`LogHttp` など一部のカテゴリは送信しません。ログの取り込み自体を無効にする場合：

```
-uaip-ws-no-output-log
```

### 切り離された接続

サーバーの側から WebSocket を閉じることはできません。サーバーは接続の相手をやめるとき、その接続を**切り離します**。以後、その接続で届いたフレームは無視され、サーバーからも何も送りませんが、ソケットはクライアントが閉じるまで開いたままです。切り離すのは、認証に失敗したか時間内に終わらなかったときと、フレームが下の大きさの上限を超えたときです。

`AuthFailed` を受け取ったとき、`ConnectionRejected`（`TooManyConnections` か `HandshakeTimeout`）を受け取ったとき、接続から応答が無くなったときは、**クライアントの側でソケットを閉じてください**。開いたままのソケットは、切り離されたものと拒否されたものも含めて、開いているソケットの上限 16 本に数えられます。16 本が開いている間、サーバーは新しい接続を WebSocket のハンドシェイクで断るので、クライアントには接続の失敗として見え、`ConnectionRejected` は届きません。どれかを閉じれば、また接続できます。ソケットを持っているクライアントが閉じられない場合は、そのクライアントを終了するか、エディタを再起動してください。

### 制限値

| 項目 | 上限 |
|---|---|
| 認証前の最大メッセージサイズ | 4 KiB — 超えるフレームはパースせずに[接続を切り離す](#切り離された接続)（`Auth` フレームは 100 バイト程度） |
| 最大受信メッセージサイズ（`CommandRequest`） | 64 KiB — 超えると接続を切り離す |
| 最大シナリオペイロード（`ScenarioRequest`） | 1 MiB — 超えると接続を切り離す |
| 最大同時接続数 | 使用中の接続 4 本 — 5 本目には `ConnectionRejected`（`TooManyConnections`）を返す。切り離された接続は数えない |
| 開いているソケットの最大数 | 切り離されたものと拒否されたものも含めて 16 本 — それ以上の接続はハンドシェイクで失敗する |
| ハンドシェイクタイムアウト | 5 秒 — `ConnectionRejected`（`HandshakeTimeout`）を送って接続を切り離す |
| コマンドタイムアウト | 12 秒 |

---

## CLI（製品版）

CLI トランスポートはエディタを特定の引数付きで起動することでコマンドを実行します。永続サーバーを必要としない単発自動化やシェルスクリプト・CI パイプラインに適しています。

### 単発実行（One-shot）

コマンドを実行し、結果を出力してエディタが終了します。

**インライン JSON：**

```
UnrealEditor.exe MyProject.uproject -uaip-request="{\"Command\":\"UAIP.Core.HealthCheck\",\"Params\":{}}"
```

**JSON ファイルから：**

```
UnrealEditor.exe MyProject.uproject -uaip-request-file="Saved/UAIP/Requests/cmd.json"
```

**結果をファイルに書き出す：**

```
UnrealEditor.exe MyProject.uproject -uaip-request-file="..." -uaip-response-file="Saved/UAIP/Responses/result.json"
```

**シナリオをファイルから実行：**

```
UnrealEditor.exe MyProject.uproject -uaip-scenario-file="Saved/UAIP/Requests/scenario.json"
```

リクエストファイルとシナリオファイルは `Saved/UAIP/Requests/` の下からしか読み込めず、レスポンスファイルは `Saved/UAIP/Responses/` の下にしか書き出せません。パスはプロジェクトのルートからの相対パスでも絶対パスでもかまいませんが、いずれもそのディレクトリの下にある必要があります。コマンド名のキーは `Command` です（MCP ツールの引数名 `CommandName` はここでは受け付けません）。

**大きなリクエスト。** コマンドライン全体にはオペレーティングシステムの上限（16,383 文字）があるため、`-uaip-request=` や `-uaip-scenario=` でインライン渡しするリクエストはその範囲に収める必要があります。大きなリクエストは `-uaip-request-file=` や `-uaip-scenario-file=` でファイルとして渡してください。リクエストの大きさにはすべての経路（インライン・ファイル・stdin・ストリーム）で上限があり、1 MiB（1,048,576 バイト）です。数えるのは文字数ではなく UTF-8 のバイト数です。日本語などの非 ASCII 文字は 1 文字が 3 バイトになるため、文字数から想像するより早く上限に達します。

CLI は、何も実行する前にリクエストを拒否した場合、失敗レスポンスを返して終了コード 2 で終了します。`ErrorCode` は誤りの種類を表します。`InvalidParams` はリクエストの誤り（レスポンスファイルのパスを含む許可ディレクトリの外のパス、壊れた JSON、読めないファイルやサイズ超過のファイル、併用できないフラグ）、`NotFound` は存在しない `SessionId`、`PolicyViolation` はロールのゲートがこの transport を止めた場合です。拒否されたレスポンスファイルのパスは、コマンドやシナリオを実行する前に拒否され、レスポンスは stdout に出ます。一発実行のコマンドが 120 秒以内に終わらなかった場合は、終了コード 1 で `Timeout` を返します。`InternalError` は、サーバー側の障害のために残してあります。その 1 つはコマンドの実行後に起きます。レスポンスファイルのパスは許可されているがファイルを書き込めない場合は、レスポンスを `InternalError` で stdout に出し、コマンド自体が成功していても終了コードは 2 になります。

### 一発実行が動く時点

一発実行は、エディタの起動が終わり、アセットレジストリの最初の走査が終わってから動きます。起動が終わったエディタへ HTTP や MCP でコマンドを送ったときと同じ状態で実行されるので、ディスクからアセットを読み込むコマンドは、走査中に `TooManyRequests` で断られず成功します（[保存済みのマテリアルの循環](commands.md#saved-material-loops)を参照）。リクエスト自体の誤り（壊れた JSON、併用できないフラグ、拒否されるパス、この transport を止めるロール、存在しない `SessionId`、シナリオのステップの書き方の誤り）は、これまでどおり、エディタの起動が終わる前の早い段階ですぐに返ります。ロールの設定はこの時点で判定します。Capability は実行の時点で判定するので、待っている間に足した Capability は効きます。

- **走査の待ち。** 最初の走査の間、エディタは 10 秒ごとに進捗（処理済みの数、総数、待った秒数）をログへ出します（`UnrealEditor-Cmd.exe` ではコンソールにも出ます）。待ち終えたときには、走査が終わったのか待つのをやめたのかと、かかった秒数を 1 行出します。走査の進捗が 120 秒間まったく動かなければ、警告をログに出して、そのままコマンドを実行します。走査が必要なコマンドは `TooManyRequests` で断られることがあります。シェーダーのコンパイルなどでエディタが一時的に止まっただけでは、待つのをやめません。2 つの数値は、設定でもフラグでも変えられません。進捗が動いている限り、待ちに**全体の上限はありません**。走査が終わらないまま進捗の値だけが動き続けると、応答は返りません。アセットレジストリが無いエディタでは、警告をログに出し、待たずに実行します。
- **総時間が延びます。** エディタの起動から応答までの時間に、走査の待ちが加わります。プロセス全体に付けている外側のタイムアウトは見直してください。起動・走査・コマンドを含められる値にし、呼び出しが戻らないときの最後の止め役になります。出力が途絶えたプロセスを打ち切る型のタイムアウトには、ログの進捗の行が効きます。
- **コマンドの制限時間。** 完了を待つ上限（単発 120 秒、シナリオ 1800 秒）は、コマンドを実行し始めてからの実際の時間で数えます。以前より厳密なので、以前は通っていた長いコマンドが `Timeout`（終了コード 1）になることがあります。
- **無人の実行には `UnrealEditor-Cmd.exe` と `-unattended` を使います。** `-unattended` が無いと、エディタの起動中に出るダイアログ（自動保存の復元の提案など）で起動が止まり、コマンドは始まりません（起動には上限がありません）。バックグラウンドではエディタの動きも落ちるので、コマンドの完了に少し遅れて気づくことがあります。`-unattended` を付けると、そのような提案は出ません。また、一発実行自身がエディタを終えるとき（コマンドの完了、タイムアウト、セッションの消失）は、通常の終了と同じく、エディタが自動保存した編集の復元の記録を片付けます。`-unattended` が無いときは、人が編集した未保存の変更を次の起動で戻せるように、その記録を残します。人がウィンドウを閉じた、またはほかの接続がエディタの終了を求めた（`ShutdownEditor` など）ときは、`-unattended` の有無にかかわらず、通常の終了と同じく記録を片付けます。そのため、`-unattended` なしで一発実行した後の次の回は、起動中にその提案で止まることがあります。GUI のエディタで流した後に無人で流すときは、`-unattended` を付けてください。
- **GUI のエディタではウィンドウが出ます。** ウィンドウの出る起動（`UnrealEditor-Cmd.exe` 以外）では、コマンドが完了するまでウィンドウが表示されて動きます。その間に人が操作すると、結果に混ざることがあります。一発実行が終わるとき、エディタは保存の確認を出さずに閉じます。人が編集して保存していない変更は保存されず、戻せるのは自動保存された分だけです。
- **ほかの transport は動き続けます。** ini で自動起動した transport（MCP・HTTP・WebSocket）は、一発実行の間も動き、一発実行がエディタを終えると切れます。エディタの終了を求めた接続自身にも、その応答が届かないことがあります。エディタは ini の設定どおりに HTTP のポートを開くので、同じポートを使う対話用のエディタと衝突することがあります。ほかの接続が開いたまま残しているダイアログがあると、一発実行の書き込みはその後ろで待ちます（HTTP・MCP の書き込みと同じ）。ただし、その待ち時間を制限時間に数えるのは一発実行だけなので、長く待つと `Timeout` になることがあります。
- **再起動では新しいエディタは起動しません。** 一発実行の間は、どの接続からエディタの再起動を求めても、新しいエディタを起動しません（同じ一発実行が繰り返されるのを防ぐためです）。結果が出ていなければ、`InternalError` と終了コード 2 で終わります。一発実行として `RestartEditor` を流した場合は、再起動を予約した旨の結果を書き、再起動が始まる前に終わります。次の一発実行は、起動し直したエディタに対して流してください。`RestartEditor` による再起動は必ず止まります。ほかの経路の再起動は、ほかのプラグインがエディタの再起動のやり方を差し替えていると止まらないことがあります（エディタは警告をログに出します）。
- **書き込みは HTTP と同じように実行されます。** 単発のコマンドの書き込みは、HTTP・MCP で送ったときと同じ順序・同じ文脈で実行されます。違いは、書き込みがダイアログを開いたとき、HTTP が返す途中経過の応答 `ModalDialogPending` が返らないことだけです（一発実行の応答は 1 つだけのためです）。ダイアログが閉じられないまま残ると、フレームが進まず、上限も働かないので、応答も終了コードも返りません。プロセスの外側のタイムアウトで打ち切ってください。
- **コマンドの完了の前にエディタが終了したとき。** コマンドを始める前や完了の前にエディタが終了に入った（ウィンドウを閉じた、ほかの接続が終了を求めた）ときは、`InternalError`（完了の前にエディタが終了した旨。単発のコマンドでは `SessionId` 付き。シナリオではシナリオのエラーの形で、`ErrorCode` と `ErrorMessage` だけ）を書き、終了コード 2 で終わります。結果が既に出ているときは、その結果を書き、普段どおり終了コード 0 / 1 で終わります。エディタを閉じずに、もう一度流してください。
- **待っている間にセッションが無くなったとき。** 一発実行が使うセッション（渡した `SessionId`、または一発実行が作ったもの）を、起動と走査を待っている間にほかの接続が終えた、または同じ ID で作り直したときは、コマンドを実行せず、`NotFound` を書いて終了コード 2 で終わります。作り直されたセッションは、ほかの接続のものとして扱い、使わず、終えもしません。
- **一発実行のフラグと `-uaip-stdin-stream` を一緒に付けたとき。** 両方は指定できません。`InvalidParams`（ロールの設定でこの transport を止めているときは `PolicyViolation`）を書き、終了コード 2 で終わります。以前は、ログに出すだけで応答を書きませんでした。

### ストリームモード

エディタが stdin から JSON リクエストを読み取り、stdout にレスポンスを書き込む永続モードです。シェルスクリプトや CI ラッパーから常駐プロセスとして使う用途を想定しています（現在の MCP Bridge はループバック HTTP 経由でエディタと通信するため、このモードは使用していません）。

```
UnrealEditor.exe MyProject.uproject -uaip-stdin-stream
```

```mermaid
sequenceDiagram
    autonumber
    participant Br as Bridge / ラッパー
    participant Ed as UnrealEditor.exe

    Br->>Ed: 起動（-uaip-stdin-stream）
    Ed-->>Br: stdout: __UAIP_STREAM_READY__
    loop エディタ生存中
        Br->>Ed: stdin: { "Command": "...", ... }\n
        Ed-->>Br: stdout: __UAIP_RESPONSE_BEGIN__
        Ed-->>Br: stdout: { "Success": true, ... }
        Ed-->>Br: stdout: __UAIP_RESPONSE_END__
    end
    Br->>Ed: stdin EOF（または kill）
    Ed-->>Br: プロセス終了
```

マーカー（`__UAIP_*__`）により、通常の UE ログ出力と request/response を同じ stdout で混在させられます。

リクエストは 1 行が 1 件です。1 行が 1 MiB（1,048,576 バイト、UTF-8 で数えます）を超えた場合、その行は `InvalidParams`（`Request line exceeds maximum size of 1048576 bytes.`）で拒否されます。この拒否のレスポンスには `SessionId` が付きません。その行はセッションの割り当てに到達していないためです。ストリームは続き、次の行は通常どおり読み込まれます。

**stdout マーカー：**

| マーカー | 意味 |
|---|---|
| `__UAIP_STREAM_READY__` | エディタがリクエストを受け付ける準備完了 |
| `__UAIP_RESPONSE_BEGIN__` | JSON レスポンスの開始 |
| `__UAIP_RESPONSE_END__` | JSON レスポンスの終了 |

### CLI フラグ一覧

| フラグ | 説明 |
|---|---|
| `-uaip-request=<json>` | インライン JSON からコマンドを実行 |
| `-uaip-stdin` | stdin から単一リクエストを読み取る |
| `-uaip-request-file=<path>` | JSON ファイルからコマンドを読み取る |
| `-uaip-response-file=<path>` | レスポンスをファイルに書き出す |
| `-uaip-scenario=<json>` | インライン JSON からシナリオを実行 |
| `-uaip-scenario-file=<path>` | JSON ファイルからシナリオを読み取る |
| `-uaip-stdin-stream` | 永続ストリームモードを有効化 |

### 制限値

| 項目 | 上限 |
|---|---|
| 最大リクエストサイズ | 1 MiB（1,048,576 バイト、UTF-8 で数える） |
| コマンドラインの最大長（`-uaip-request=` / `-uaip-scenario=`） | 16,383 文字（OS の上限） |
| コマンドタイムアウト | 120 秒（コマンドを実行し始めてから数える） |
| 最初のアセットの走査の待ち | 進捗が動いている限り全体の上限なし。進捗が 120 秒間まったく動かなければ待つのをやめる（設定では変えられない） |
