**[English](../en/api.md)** | [概要に戻る](overview.md)

# API リファレンス

本ページは UAIP の **機械向けリファレンス** です — リクエスト / レスポンス形式、エラーコード、Artifact 契約、シナリオプリミティブ、コマンド毎の JSON スキーマダンプ。独自ツール（LLM エージェント、CI スクリプト、コードジェネレータ）から UAIP を統合する場合、本ページをブックマークしてください。

人間向けにコマンド一覧を眺める場合は [コマンドリファレンス](commands.md) を参照。

---

## 目次

1. [Transport エンドポイント](#1-transport-エンドポイント)
2. [リクエスト形式](#2-リクエスト形式)
3. [レスポンス形式](#3-レスポンス形式)
4. [エラーコード](#4-エラーコード)
5. [Artifact 契約](#5-artifact-契約)
6. [セッション API](#6-セッション-api)
7. [シナリオ API](#7-シナリオ-api)
8. [型マッピング（UE → JSON）](#8-型マッピングue--json)
9. [コマンド完全スキーマダンプ](#9-コマンド完全スキーマダンプ)
10. [クライアント実装例](#10-クライアント実装例)
11. [バージョニング規約](#11-バージョニング規約)

---

## 1. Transport エンドポイント

どのトランスポートを使ってもリクエストは最終的に同じ `CommandDispatcher` にたどり着くため、Capability・Policy・ErrorCode のセマンティクスは transport に関係なく同一です。

| Transport | 形式 | エディタポート | パッケージポート | bind 層 | 認証 |
|---|---|---|---|---|---|
| HTTP（製品版） | REST + JSON | 8765 | 8767 | FullHTTP・MCPOnly ともループバック（`127.0.0.1`）。MCPOnly はさらにアプリ層で localhost を強制 — [Security → ネットワーク面](security.md#ネットワーク面) を参照 | `Authorization: Bearer <token>` |
| WebSocket（製品版） | JSON フレーム | 8766 | 8768 | `127.0.0.1` 固定 | 最初に送る `Auth` フレームの `Token` |
| CLI（製品版） | stdin/stdout + CLI フラグ | — | — | — | なし（プロセス内） |
| MCP | AI クライアントの stdio 子プロセス | — | — | — | なし（子プロセス） |

トークンファイル（エディタ起動時に自動生成）：

```
<プロジェクト>/Saved/UAIP/EditorHttpAuthToken.txt
<プロジェクト>/Saved/UAIP/EditorWsAuthToken.txt
```

bind 層と認証層の関係の詳細は [セキュリティ → ネットワーク面](security.md#ネットワーク面) を参照してください。

---

## 2. リクエスト形式

### 2.1 `CommandRequest`（HTTP `POST /uaip/commands`）

```json
{
  "Command":     "UAIP.Editor.Observation.CaptureActiveWindowImage",
  "Params":      { ... },
  "SessionId":   "my-task-001",
  "TimeoutSeconds": 300
}
```

| フィールド | 型 | 必須 | 備考 |
|---|---|---|---|
| `Command` | string | はい | 完全修飾名（例：`UAIP.Core.HealthCheck`） |
| `Params` | object | いいえ | コマンド固有パラメータ（デフォルト `{}`）。コマンドの `ParameterSchema` で検証 |
| `SessionId` | string | いいえ | `[A-Za-z0-9_-]{1,128}`。省略時は匿名セッション |
| `TimeoutSeconds` | number | いいえ | トップレベルフィールド（`Params` の中ではない）。エディタが応答を待つ秒数の上限：1〜1800（既定 120。[接続方法 → 制限値](connections.md#制限値) 参照）。範囲外・型違い・数値の文字列（`"300"`）はコマンドの実行前に 400・`InvalidParams` で拒否される。`Params` にはコピーされないため、コマンドのハンドラからは一切見えない。`uaip_execute`（MCP）も、引数 `CommandName` と同じ階層で同じフィールドを受け付ける — §2.4 参照 |

> **`Command` と `CommandName` の違い**：HTTP・WebSocket・CLI のリクエスト（stdin ストリームの各行も含む）では、コマンド名のキーは `Command` です。`CommandName` を使うのは MCP ツールの引数（`uaip_execute`・`uaip_describe_command`）と、シナリオのステップ（§7.1）だけです。トランスポートのリクエストに `CommandName` で送ると、`Missing or non-string 'command' field.` で拒否されます。

### 2.2 `CommandRequest`（WebSocket フレーム）

```json
{
  "Type":      "CommandRequest",
  "RequestId": "req-001",
  "Command":   "UAIP.Core.HealthCheck",
  "Params":    {}
}
```

- 先に認証が必要 — 接続の最初のフレームは `Auth` フレームにし、コマンドは `Welcome` が届いてから送る。認証後は、接続の寿命中は信頼される。[接続方法 → WebSocket](connections.md#websocket製品版) を参照
- `RequestId` は対応する `CommandResponse` にエコーバックされ、クライアント側で対応付け可能
- `SessionId` は省略するか、`Welcome` で受け取った値を渡す

`Auth` フレーム：

```json
{
  "Type":                  "Auth",
  "ClientProtocolVersion": "1.0",
  "Token":                 "<32文字 Bearer>"
}
```

`ClientProtocolVersion` は省略できます。指定する場合は、メジャーバージョンがサーバーと一致している必要があります。

### 2.3 `CommandRequest`（CLI インライン）

```
UnrealEditor.exe MyProject.uproject -uaip-request="{\"Command\":\"UAIP.Core.HealthCheck\",\"Params\":{}}"
```

または繰り返し利用：

```
UnrealEditor.exe MyProject.uproject -uaip-request-file=Saved/UAIP/Requests/cmd.json
```

CLI 単発コマンドで `SessionId` を省略すると匿名 ID を発行します。応答を書き出した後にエディタの終了を要求します。

リクエストファイルとシナリオファイルは `Saved/UAIP/Requests/` の下からしか読み込めず、`-uaip-response-file` は `Saved/UAIP/Responses/` の下にしか書き出せません。その下にあれば、相対パスでも絶対パスでも渡せます。

### 2.4 `CommandRequest`（MCP）

MCP Bridge が同じ `CommandRequest` 形状をツール呼び出しでラップ。ここではコマンド名を引数 `CommandName` で渡す：

```python
uaip_execute(
    CommandName="UAIP.Editor.Observation.CaptureActiveWindowImage",
    Params={"TabId": "/Game/Maps/Main"},
    SessionId="my-task-001",
    TimeoutSeconds=300
)
```

`SessionId` を省略するとブリッジが通常名 `MCP-<16 進>` を補います。サーバーに ID が届かなかった場合に限り、MCP が匿名 ID を発行します（§6.1）。

**UAIP 1.2.0 以降**、`TimeoutSeconds` もここで受け付ける — §2.1 と同じフィールド・同じ規則（1〜1800、既定 120、`Params` の中ではなくトップレベル、範囲外・型違いはコマンドの実行前に拒否）。ただし拒否は HTTP 400 ではなく JSON-RPC の invalid-params エラーになる。Bridge は自分自身の待ち時間と、健全性ポーリングを抑止する時間の両方を、この値に合わせて延長する — [MCP Bridge → 長時間コマンドと 120 秒の非同期タイムアウト](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/usage.md#長時間コマンドと-120-秒の非同期タイムアウト) を参照。

### 2.5 リクエストテキストの検査（全 transport 共通）

どの入口（HTTP・WebSocket・CLI・MCP・シナリオのエンドポイント）も、各フィールドを解釈する前に同じ方法でリクエストテキストを検証します。最初に見つかった 1 件のエラーだけを返します。

| 検査 | 規則 | 拒否コード |
|---|---|---|
| エンコーディング | 有効な UTF-8 であること（先頭の BOM は無視）。冗長な符号化・サロゲート・U+10FFFF を超えるコードポイント・途中で途切れたバイト列は置換せず拒否します | `InvalidParams`（MCP は JSON-RPC の `-32602`） |
| 入れ子 | オブジェクトと配列を最大 64 段まで（最も外側を 1 段目と数える）。文字列の中の括弧は数えません | `InvalidParams`（MCP は `-32602`） |
| `\u0000` | `\u0000` エスケープを含む文字列を拒否します。通信経路を通して NUL 文字を渡すことはできません | `InvalidParams`（MCP は `-32602`） |
| 空・JSON でない | 空のテキスト、または JSON オブジェクトとして解釈できない入力。テキスト内の生の NUL バイトは `\u0000` ではなくこの規則に該当します | `InvalidParams`（MCP は `-32700`、`Parse error`） |

- UTF-16（BOM 付き）の CLI リクエストファイルはテキストとして受け付けます。ANSI や CP932 など他のエンコーディングのファイルは拒否します。
- 入れ子の上限 64 は、リクエストテキスト全体で数えます。そのため、外側のオブジェクトが `Params` を包む要求（MCP の呼び出し・WebSocket のフレーム・シナリオのステップ）では、`Params` に使える段数がその分少なくなります。シナリオでは、`${...}` の展開後のステップの `Params` にも効きます。ステップの `Params` に深い入れ子を直接書いた場合は、従来どおり既存のテンプレート解決の上限 32 段（オブジェクトで約 16 段）に先に達し、その時点で前のステップは実行済みになっています。
- ステップの `Params` はオブジェクトでなければなりません。`null`・配列・その他の値は `InvalidParams` で拒否します。ステップの `CommandName` がコマンド名として不正な場合も同じです。
- `SessionId` は §2.1 の形式の文字列でなければなりません。`null`・オブジェクト・配列は拒否します（WebSocket の `ScenarioRequest` の `SessionId` も同じ）。HTTP と CLI のシナリオエンドポイントは、本文の `SessionId` を読みません。

**`RequestId`（WebSocket）。** 128 文字以下で、不可視文字（制御文字・幅ゼロ文字など）を含まない JSON 文字列。UUID である必要はなく、`"req-001"` も受け付けます。認証後にテキストを解釈できないフレーム（上の表）や `RequestId` 自体を拒否したフレームには、`RequestId` が**空**で `InvalidParams` の `CommandResponse` を返し、接続は閉じません。`RequestId` が通った後の拒否（たとえば `Command`・`SessionId`・`Params`）は、その `RequestId` をそのまま応答に含めて返します。認証前に解釈できなかったフレームには何も返さず、接続を[切り離します](connections.md#切り離された接続)。別のコマンドの実行中に届いた不正なリクエストは、`TooManyRequests` ではなく `InvalidParams` を返すようになりました。

**`id`（MCP）。** JSON-RPC の `id` は、128 文字以下で不可視文字を含まない文字列、または ±(2^53−1) 以内の整数。それ以外の `id`（小数・範囲外の数値・オブジェクト・`true`）は、`-32602` と `id: null` で拒否します。MCP ブリッジは、エディタへ送る前に `-32600` と `id: null` で拒否します。応答の `id` は常に正規化して返します（整数に小数点は付かず、`1.0` は `1` として返ります）。

**`arguments`（MCP）。** `tools/call` の `arguments` はオブジェクトでなければなりません（省略・`null` は空として扱います）。文字列・数値・配列・真偽値は `-32602` で拒否します。単発コマンドのサイズ上限を超えるリクエスト本文は、内容にかかわらず HTTP 413 で拒否します（`uaip_run_scenario` には、より大きい専用の上限があります）。

---

## 3. レスポンス形式

### 3.1 `CommandResponse`（全 transport 統一）

```json
{
  "Success":      true,
  "Result":       { ... },
  "Artifacts":    [ { "ArtifactId": "...", "FilePath": "...", "Type": "Image", "SizeBytes": 123456 } ],
  "ErrorCode":    "Success",
  "ErrorMessage": "",
  "SessionId":    "HTTP-Anonymous-7b8e"
}
```

| フィールド | 型 | 備考 |
|---|---|---|
| `Success` | bool | `ErrorCode == "Success"` なら true |
| `Result` | object | コマンド固有の結果データ（各コマンドが形状を定義）。常に含まれ、コマンドが何も返さなかったときは `{}`。この文書の他の箇所では、このオブジェクトをレスポンスの `Data` と呼ぶことが多く、シナリオのテンプレートでは `${StepName.Data...}` で読みます。どちらもこのフィールドを指します。例外はブリッジ自身の MCP ツール（`uaip_get_editor_status` / `uaip_reload_config`）で、こちらは独自の `Data` フィールドで応答します |
| `Artifacts` | array | 生成された Artifact 毎に 1 エントリ。詳細は [§5](#5-artifact-契約) |
| `ErrorCode` | string | [§4](#4-エラーコード) のコードのいずれか、または `"Success"` |
| `ErrorMessage` | string | 人間可読の詳細。成功時は空 |
| `SessionId` | string | この要求が実際に解決されたセッション。呼び出し側がリクエストで `SessionId` を省略した場合、サーバが割り当てた匿名セッションの値が入る。**値が空のときはフィールド自体が応答に出ない**。また全ての応答に含まれるわけではない — セッションが解決された時点でしか埋まらないため、そこまで到達しなかった応答（一部の失敗応答など）には無いことがある。以降の要求（[`GET /uaip/artifacts/{artifactId}`](#5-artifact-契約) を含む）でセッションを名乗る際にこの値を使う |

### 3.2 WebSocket エンベロープ

```json
{
  "Event":        "CommandResponse",
  "RequestId":    "req-001",
  "Success":      true,
  "Result":       { ... },
  "Artifacts":    [],
  "ErrorCode":    "Success",
  "ErrorMessage": "",
  "SessionId":    "<Welcome の SessionId>"
}
```

[`CommandResponse`](#31-commandresponse全-transport-統一) の各フィールドは、入れ子にならず、`Event`・`RequestId` と同じ階層に並びます。

サーバが要求なしでイベントをプッシュすることもあります：

| `Event` | 方向 | 用途 |
|---|---|---|
| `AuthChallenge` | サーバ → クライアント | 新規接続での認証要求 |
| `Welcome` | サーバ → クライアント | 認証成功後送信、`SessionId` + `Capabilities` を含む |
| `AuthFailed` | サーバ → クライアント | 認証失敗（`Reason: unauthorized`）。接続は[切り離される](connections.md#切り離された接続) |
| `ConnectionRejected` | サーバ → クライアント | 接続またはフレームの拒否。`Reason` ごとの意味は [接続方法 → WebSocket](connections.md#websocket製品版) を参照 |
| `CommandProgress` | サーバ → クライアント | 実行中のコマンドの進捗 |
| `CommandResponse` | サーバ → クライアント | `CommandRequest` への返信、またはフレームの拒否 |
| `ScenarioResponse` | サーバ → クライアント | `ScenarioRequest` への返信 |
| `OutputLogSubscribed` / `OutputLogUnsubscribed` | サーバ → クライアント | ログの購読を開始した／停止した |
| `OutputLogEntry` | サーバ → クライアント | 購読後の UE ログストリーミング（`-uaip-ws-no-output-log` で抑止可能） |
| `OutputLogDropped` | サーバ → クライアント | 出力が速すぎて省いたログの行数（`Count`） |

**ログのストリームの購読。** クライアントは `Type` が `SubscribeOutputLog` のフレームを送ります（止めるときは `UnsubscribeOutputLog`）。購読の成否は、次に届くフレームで見分けます。

| 結果 | 届くもの |
|---|---|
| 購読された | `Event` が `OutputLogSubscribed` のフレーム。その後に `OutputLogEntry` のフレーム |
| SafetyPolicy で断られた（`AllowLogDump=False`。既定） | `RequestId` が**空**で `ErrorCode` が `PolicyViolation` の `CommandResponse`。購読は立たず、ログは 1 行も届きません。文言は `AllowLogDump` と起動引数 `-uaip-policy-allow-log-dump=True` を案内し、起動時に読むことを伝えます |
| サーバーがログの取り込み無しで動いている（`-uaip-ws-no-output-log`、または認証の無い接続にログを流さないための `-uaip-ws-no-auth`） | `RequestId` が空で `ErrorCode` が `NotAllowed` の `CommandResponse`。文言は起動引数を案内します |

判定は、安全設定、ログの取り込みの有無の順です。断られた後も接続はそのまま使えます。`UnsubscribeOutputLog` は設定に関係なく常に成功します。ストリームを止めるのは `AllowLogDump` だけで、`+DeniedCommands=UAIP.Editor.Observation.DumpOutputLog` では止まりません。⚠️ 以前は `AllowLogDump` に関係なく購読を受け付け、ログの取り込み無しで起動したサーバーも受け付けたうえで 1 行も届けませんでした。

### 3.3 CLI レスポンス

`-uaip-response-file=<path>` 指定時は JSON をそのパスに書き出します。指定なしの場合、レスポンスは stdout マーカーで囲まれます：

```
__UAIP_RESPONSE_BEGIN__
{ "Success": true, ... }
__UAIP_RESPONSE_END__
```

stdin-stream モードでも同じマーカーがリクエスト毎に出ます。

CLI transport が何かを実行する前にリクエストを拒否した場合も、レスポンスは `Success: false` の通常の `CommandResponse` で、コマンドもシナリオの手順も実行されません。失敗の種類は `ErrorCode` で見分けます。

| 拒否の理由 | ErrorCode |
|---|---|
| リクエストの誤り：リクエストの指定元が複数ある、リクエスト / シナリオ / レスポンスファイルのパスが許可ディレクトリの外にある・許可されない拡張子である、読めないファイル、サイズ上限を超えたファイルや入力、壊れた JSON、不正な `Command` / `SessionId` / `Params` | `InvalidParams` |
| CLI 単発コマンドで指定した通常名がエディタに存在しない | `NotFound` |
| `[UAIP.Roles]` にロールが定義されていて `AllowRoleBlindTransports` が有効でないため、この transport は許可されない | `PolicyViolation` |
| コマンドはディスパッチされたが 120 秒以内に完了しなかった | `Timeout` |
| シナリオモジュールが利用できない | `InternalError` |

拒否されるレスポンスファイルのパスは、何かを実行する前に検査され、`InvalidParams` のレスポンスは stdout に出ます（拒否されたパスには何も書き込みません）。パスは許可されているが書き込めないレスポンスファイルは別のケースです。これはコマンド（またはシナリオ）を実行した**後**の失敗なので、コマンドの効果はすでに反映されています。このときのレスポンスは `InternalError` で stdout に出ます。

プロセスの終了コードは、成功が `0`、コマンドを実行して失敗した場合（120 秒の `Timeout` を含む）は `1`、何も実行する前に transport が拒否した場合と、コマンドの実行後にレスポンスファイルを書き込めなかった場合は `2` です（呼び出し側が結果を受け取れていないため、コマンド自体が成功していても `2` になります）。

---

## 4. エラーコード

| ErrorCode | HTTP ステータス | 発生時 | 復旧方法 |
|---|---|---|---|
| `Success` | 200 | コマンド完了 | — |
| `CommandNotFound` | 404 | 指定したコマンドが未登録 | `UAIP.Core.ListCommands` で確認。オプションプラグインコマンドはプラグインロードが必要 |
| `InvalidParams` | 400 | 必須欠落 / 型不一致 / `AdditionalProperties:false` での未知フィールド。名前や ID が複数の要素に当たる（応答の `Matched*` の欄が候補を示す）。シナリオでは `${...}` テンプレート参照が解決できなかった場合も含む | `UAIP.Core.DescribeCommand` でスキーマ再取得。名前や ID が曖昧なときは、応答が示す候補の 1 つを指定して呼び直す。テンプレートの失敗は `RetryCount` によるリトライ対象**外**です — [シナリオ API](scenario.md#テンプレート解決の失敗) を参照 |
| `CapabilityNotAvailable` | 403 | セッションに必要 Capability 不足 | `ErrorMessage` に不足 Capability 名。`Config/DefaultUAIP.ini` で有効化して再起動、または `UAIP.Core.ReloadCapabilities` |
| `AbilityUnavailable` | 501 | このコマンドの `IsAvailable()` が、環境またはビルドに起因する理由で `false` になっている：必要な Optional モジュール／プラグイン（例：Sequencer、LevelSequenceEditor）が読み込まれていない、必要な構成でこのプロセスがビルドされていない、稼働中のエンジンバージョンがこのコマンドに対応していない、またはこのコマンド（ネイティブ・Toolset ブリッジ転送のいずれも）にそもそも到達できる実装経路が無い、または汎用の Toolset コマンドが対応する公式ツールが実行中のエディタに登録されていない、**あるいは引数で求めたコマンドの一部の機能が、このビルド・環境では使えない**（例：打ち切りに対応しない Python のバージョンで `AbortAfterSeconds` を付けた `RunEditorPythonScript`） | `ErrorMessage` に何が欠けているかが載る。`UAIP.Core.DescribeCommand` を呼んで `UnavailableDetail`（`ExecutionEnvironment` / `OptionalPluginDisabled` / `BuildConfiguration` / `EngineVersion` / `EngineApiNotExported` / `DelegationTargetMissing`）を読み、値ごとの対処に従う — `EngineApiNotExported` と、Toolset ブリッジコマンドの `DelegationTargetMissing` は設定変更では解決しないので、Toolset ブリッジまたはネイティブの代替コマンドを探す。汎用コマンドの `DelegationTargetMissing` は、ツールが必要とする任意コンテンツとプラグインを確かめる。引数で求めた一部の機能だけが使えない場合は `IsAvailable()` が `true` なので `UnavailableDetail` は手掛かりにならない — `ErrorMessage` を読み、その機能を外して呼び直す（`AbortAfterSeconds` なら `0` を渡す） |
| `UnsupportedOperation` | 501 | 要求された操作の実装が、このプラットフォーム／ビルド構成に**構造的に**存在しない。バージョンに依存しない恒久的な非対応（例：ControlRig の ModularRig 編集） | 設定変更では解決しない。このドメインでは別の手段を使う |
| `PolicyViolation` | 403 | このコードは 3 つの異なる原因を表す。(a) SafetyPolicy による拒否またはルート opt-in 不足、(b) このコマンドの `IsAvailable()` が、既定で無効な SafetyPolicy フラグがこのプロセスで無効であることを理由に `false`（`UnavailableDetail: SafetyPolicyDisabled`）、(c) `IsAvailable()` が `false` だがそれ以上具体的な detail が報告されていない（`UnavailableDetail: Unspecified`）— まれなケースで、多くは可用性チェックと detail 取得の間の競合。再試行だけで解決することが多い | (a) の場合：`ErrorMessage` は「SafetyPolicy による拒否」と「環境で未有効」を区別する。`Config/DefaultUAIP.ini` または起動フラグを調整する。(b) の場合：`Config/DefaultUAIP.ini` で該当フラグを有効にしてエディタを再起動するか、`AllowCapabilityReload` が既に有効なら `UAIP.Core.ReloadCapabilities` を呼ぶ。(c) の場合：`UAIP.Core.DescribeCommand` を呼んで再試行する。解消しない場合は `AbilityUnavailable` と同様に扱う |
| `PreconditionFailed` | 503 | ハンドラが走る**前**の前提が成立していない（エディタがまだ使えない、再生ワールドが無いときに呼ばれた `UAIP.Runtime.Niagara` のネイティブ 4 コマンド〔ほかの Runtime コマンドはこの場合 `NotAllowed` を返す〕、サブシステムが未登録、Python の初期化前や終了処理中に `AbortAfterSeconds` を付けて `RunEditorPythonScript` を呼んだ、キャプチャのコマンドの対象ウィンドウがまだ無い・描画先がまだ無い（`Reason` は `NoWindow` / `NotRenderable`）、など） | 待ってから再試行する。`PolicyViolation` と異なり一時的なランタイム状態であって設定の問題ではない。シナリオでは `RetryCount` により自動で再試行される |
| `NotFound` | 404 | パラメータ参照のアセット / アクター / オブジェクトが存在しない。**存在するリソースの中の要素**（グラフ上に無いノードやピンなど）が見つからない場合も含む | `Search*` / `List*` コマンドでパス / GUID 確認 |
| `NotAllowed` | 409 | 禁止パス（例：`/Engine/`）、禁止タイミング（PIE 中の Editor 編集）、または現在の状態がこの操作そのものを禁じている（モーダル表示中、対象が他者の所有下にある、キャプチャのコマンドの対象ウィンドウが最小化・非表示・モーダルの背後にある〔`Reason` は `Minimized` / `Hidden` / `BlockedByModal` など。[キャプチャが断られるとき](commands.md#キャプチャが断られるとき)〕等）。また、アセットを読み込むコマンドで、対象が、保存されたまま循環しているマテリアルインスタンス・マテリアル関数インスタンス・マテリアル関数であるか、親の鎖や関数呼び出しをたどるとそれに届く場合は、読み込む前に断られる（[保存済みのマテリアルの循環](commands.md#saved-material-loops)を参照） | 別パスを選ぶ、PIE 停止まで待つ、または再試行前に状態を変える。循環したマテリアルのアセットは、先に循環を直す。シナリオの `RetryCount` は再試行しない |
| `Conflict` | 409 | 呼び出し側が前提としていた状態が、コマンドの現在の状態と食い違っている（例：最後に読んでから構造フィンガープリントが変わった） | 最新の状態を読み直し、その前提で再試行する。機械的な再試行では解決しない — タイミングではなく状態そのものが原因のため |
| `ExecutionFailed` | 500 | ハンドラ内の Runtime 失敗 | `ErrorMessage` に詳細。シナリオでは `RetryCount` 活用 |
| `Timeout` | 504 | コマンド自身の期限、待ち行列での期限、応答待ちの期限のいずれかに達した。ステップやシナリオの期限でもタイムアウトが起こる。 | 必要なら再送できるのは `ErrorCode: Timeout` と `Result.WorkAfterTimeout: NotStarted` の両方を確認した場合だけです。`Stopped` でも変更が残ることがあります。`StillRunning` は未着手・実行中のどちらもあり得ます。いずれも再送を控え、対象や成果物を確認してください。旧 408、旧 MCP の -32000、旧 WebSocket の `CommandTimeout`、本文なしの 504、状態不明や切断でも同様です。番号だけでは実行の有無は分かりません。`Result.SuggestedCommands` に状態を読むコマンドの完全名（`UAIP.…`）が載ることがある。Capability で断られることもある。同じ操作でも native と Toolset で値が異なることがある。詳細は [タイムアウト](commands.md#タイムアウト--timeoutworkaftertimeoutパラメーターの範囲) |
| `TooManyRequests` | 429 | 並行性制限ヒット — 単一コマンド枠、シナリオの同時実行（1 件まで）、シナリオ実行中の単発コマンド（逆方向も含む）、有効化時の受動的待機プールのいずれか — [設定リファレンス → `[UAIP.Transport]` 受動的待機の同時実行](config.md#uaiptransport--受動的待機の同時実行既定オフ) と [シナリオ実行 → 単発コマンドとの排他](scenario.md#単発コマンドとの排他) を参照。エディタの起動後の最初のアセットの走査が終わるまでも返る: ディスクからアセットを読み込むコマンドは、保存されたマテリアルの循環をまだ確かめられないので、読み込む前に断られる（[保存済みのマテリアルの循環](commands.md#saved-material-loops)を参照） | 進行中リクエスト終了待ち。HTTP レスポンスには `Retry-After: 1` が付く。アセットの走査による拒否は、少し待って同じ要求を送り直す（大きなプロジェクトでは数分続くことがある）。この HTTP 429 には `Retry-After` が付かず、この拒否を受けたシナリオのステップは再試行されないので、走査が終わってからシナリオを流し直す |

| `ModalDialogPending` | 202（REST）、MCP は 200 | 書き込みがモーダルダイアログを開き、**まだ実行中**。`[UAIP.ModalDialog]` の `HandleDialogsOpenedByWrites` が `true` のときだけ返る（既定は `false`。[設定](config.md#uaipmodaldialog--応答のないダイアログの打ち切り既定で無効)を参照）。結果ではなく早期の報告。`Success` は `false`（MCP は `isError` が立つ）だが、コマンドは失敗していない。成否は状態ではなく `ErrorCode` で判断する | コマンドを送り直さない。`Result.Dialog` と `Result.CanAnswer` を読み、`AcceptDialog` / `CancelDialog`（`EditorUIAutomationExecute` の付与も要ります。`ExpectedDialogId` と応答の `SessionId` を付ける）で答え、`GetActiveDialog` で最終結果を読む — [書き込みが開いたモーダルダイアログ](commands.md#書き込みが開いたモーダルダイアログ)を参照 |
| `InternalError` | 500 | プロセス障害レベル（ハンドラ例外、ディスパッチャ不変条件違反）。CLI transport では、レスポンスファイルを書き出せない場合とシナリオモジュールが利用できない場合にも返る。それ以外の CLI の拒否は `InvalidParams` / `NotFound` / `PolicyViolation` / `Timeout`（[CLI レスポンス](#33-cli-レスポンス) を参照） | `RestartEditor`、継続なら `Saved/Crashes/` 添付で Issue 起票 |

HTTP ステータスは参考値 — 分岐は常に `ErrorCode` で。WebSocket と CLI は HTTP ステータスを持ちません。
`NotAllowed` と `Conflict` はどちらも 409 になるため、HTTP ステータスだけでは区別できません。これも
ステータスではなく `ErrorCode` で分岐すべき理由の一つです。`PreconditionFailed` の 503 はサーバ自体が
落ちていることを意味しません。回復時刻を約束できないため `Retry-After` ヘッダーは付与されません。

**Capability 不足と `IsAvailable() == false` が同時に成立するとき。** Capability は `IsAvailable()` より先に評価されるため、レスポンスは `AbilityUnavailable` でも `PolicyViolation` でもなく `CapabilityNotAvailable` になる——呼び出し側は 2 つ目のチェックにそもそも到達しません。`ErrorMessage` には「もう一つ独立した理由がある」旨が引き続き含まれますが、その内容は `UnavailableDetail` の値名だけです（例：`"... also unavailable: ExecutionEnvironment"`）。`UnavailableDetailMessage` の全文はもう繰り返されません。後で Capability を付与された呼び出し側が全文の説明を必要とする場合は、その時点で `UAIP.Core.DescribeCommand` を呼びます。

### 接続方法ごとのコマンド応答

成功、通常失敗、期限切れには共通の `Success`（真偽値）、`ErrorCode` と `ErrorMessage`（文字列）、`Result`（オブジェクト）、`Artifacts`（配列）があり、セッションが決まっていれば `SessionId` も含まれます。

HTTP のコマンドで `Timeout` が返るときは 408 から 504 に変わります。直結 MCP は HTTP 200 で元の JSON-RPC の `id` を返します。`result.content[0].text` を JSON として読みます。すべてのコマンドで `result.isError` は成功時 false、失敗時 true です。流量制限は引き続き JSON-RPC エラーです。Rust ブリッジでは外側の `isError` を確認し、外側の `content[0].text` を JSON として読むと元の `result` が得られます。さらにその `content[0].text` を JSON として読むとコマンド応答が得られます。ブリッジは期限切れで再送しません。WebSocket は `CommandTimeout` に代わり、元の `RequestId` で `Event: CommandResponse` を送ります。応答待ちは引き続き 12 秒です。

応答待ちの期限が先に来ると `ErrorCode: Timeout` と `Result.WorkAfterTimeout: StillRunning` が返ります。期限が切れてもコマンドは中断されません。期限切れ、完了、ダイアログの中間応答のいずれかを受け取った後、同じ要求に二度目の返信はありません。

`exec.py` は通常実行とシナリオの両方で、旧 HTTP 408（本文を問わず）または 504 と本文の `ErrorCode: Timeout` の組み合わせを受け取ると、終了コード 4 を返します。本文なしの 504 は一般エラーです。

---

## 5. Artifact 契約

### 5.1 `Artifact` オブジェクト

```json
{
  "ArtifactId":   "8D1403DB4896B4742E423CBD9F535F19",
  "FilePath":     "MCP-Anonymous-7b8e/Screenshots/CaptureActiveWindowImage-8D14....png",
  "Type":         "Image",
  "ContentType":  "image/png",
  "SizeBytes":    524288,
  "CreatedAt":    "2026-06-17T05:34:12Z"
}
```

| フィールド | 型 | 備考 |
|---|---|---|
| `ArtifactId` | string | 32 文字 hex。取得の主キー |
| `FilePath` | string | サーバ内部の **相対** パス（`Saved/UAIP/` 配下）。クライアント側で組み立てない — `ArtifactId` を使う |
| `Type` | enum | `Image` / `Json` / `Log` / `Report` / `Bundle` |
| `ContentType` | string | 取得時の MIME タイプ |
| `SizeBytes` | int | ストリーミング予算判断に使用 |
| `CreatedAt` | string | ISO 8601、UTC |

### 5.2 Artifact バイト取得

```http
GET /uaip/artifacts/{artifactId}
Authorization: Bearer <token>
```

| クエリパラメータ | 型 | 必須 | 備考 |
|---|---|---|---|
| `SessionId` | string | 移行期間中は省略可 | 対象をそのセッションの Artifact に絞り込む。**現在は省略しても受け付けられる**が、省略した呼び出しは、このエディタプロセスが**今回の起動中**に作った Artifact しか解決できない — 前回のセッションから見つけ直された Artifact には到達できない（[Artifacts](artifacts.md) 参照）。省略した呼び出しが**成功した**場合の応答には `Deprecation` レスポンスヘッダ（RFC 9745）と、移行手順を指す `Link; rel="deprecation"` ヘッダが付く。`SessionId` を明示した呼び出しにはどちらのヘッダも付かない。**`SessionId` は 2.0.0 でこのルートにおいて必須になります**。省略した要求は 400 と `ErrorCode: InvalidParams` で拒否されます。エディタを `-uaip-require-artifact-session-id`（値を取らないコマンドラインスイッチ。1.x の間だけ提供し、2.0.0 で削除）付きで起動すると、この拒否を今から試せます。移行方法は [Changelog](changelog.md#uaip-plugin-120--2026-09-29) を参照してください |

レスポンス: 生バイト列、Artifact メタの `Content-Type`。GC 済み（セッション終了または TTL 切れ）の場合、または存在しない・呼び出し側から見えない場合は、404 で `ErrorCode: NotFound`。

セッション単位の一覧取得：

```http
GET /uaip/sessions/{sessionId}/artifacts
Authorization: Bearer <token>
```

一覧は、セッションが存在しない場合、呼び出し側のロールを解決できない場合、セッションがロールに紐付いていない場合、セッションが呼び出し側と別のロールに紐付いている場合に、404・`ErrorCode: NotFound`・メッセージ `Session not found.` で拒否されます。どの場合も同じ応答なので、セッションの存在は外から分かりません。

### 5.3 インライン埋め込み（MCP Bridge のみ）

MCP Bridge は小さな Artifact をレスポンスに base64 でインライン埋め込み可能：

```json
{
  "Success": true,
  "Artifacts": [ { "ArtifactId": "...", "Type": "Json", ... } ],
  "_inlined_artifacts": [
    {
      "artifact_id":   "...",
      "content_type":  "application/json",
      "data_base64":   "eyJTdGF0dXMiOiJIZWFsdGh5In0="
    }
  ]
}
```

インラインポリシーは [Artifacts → インライン vs フェッチの判定](artifacts.md#インライン-vs-フェッチの判定) を参照。HTTP / WebSocket / CLI はインラインせず、常にフェッチが必要。

---

## 6. セッション API

### 6.1 セッション作成・利用

HTTP コマンドと MCP では、最初の要求に通常名（例 `build-review`）を指定するとセッションを作成し、次の要求で同じ名前を使えます。後日成果物を取り出す場合は、最初から通常名を使ってください。

明示作成（HTTP、オプション）：

```http
POST /uaip/sessions
Authorization: Bearer <token>
Content-Type: application/json

{ "Hint": "my-task" }
```

レスポンス：

```json
{ "SessionId": "my-task-1718601234" }
```

#### 匿名 ID の再利用

`anonymous-` は予約済みです。`HTTP-Anonymous-`、`MCP-Anonymous-`、`CLI-Anonymous-`、`WS-Anonymous-` はサーバーの発行専用です。接頭辞の判定は大文字と小文字を区別しません。再利用できるのは、**同じプロセスが発行し、まだ終了処理を始めていない ID と完全に一致する値**だけです。再起動で失効します。

たとえば HTTP コマンドで `SessionId` を省略し、ダイアログ待ちの応答を受け取ったら、ダイアログを閉じた後の結果照会に応答の `SessionId` をそのまま渡します。発行元を問わず、HTTP コマンド、MCP のコマンドとシナリオ、CLI 単発コマンドとストリームで再利用できます。認証、ロール、権限、安全設定は引き続き適用されます。匿名利用を断るコマンドは HTTP・MCP・CLI 発行の匿名 ID を拒否します。WS 発行の ID はこの制限を受けません。

- **WebSocket** のコマンドとシナリオでは `SessionId` を省略するか、自接続の `Welcome` にある ID を使います。別接続の有効な ID や通常名は接続不一致になります。接続の ID が失効したら再接続し、新しい `Welcome` を確認します。切断だけではセッションは終了しません。たとえば切断後も、同じプロセスの HTTP コマンドに元の ID とジョブの識別子を渡してジョブを照会できます。
- **CLI ストリーム**では、形式とセッションの検査を最初に通った行の ID を A として固定します（省略時は `mcp-stream-<PID>`）。その後に権限不足で拒否されても固定は続きます。後続行の別の ID（B）も検査しますが、実行、匿名利用の判定、応答、成果物は A に属し、B は終了対象になりません。B だけが失効したら次の行で ID を省略できます。A が失効した場合や別作業を始める場合はストリームを開始し直します。
- **CLI 単発とストリーム**は発行済みの匿名 ID を借りた場合、借用先を終了せず、その成果物も削除しません。通常名と自ら発行した ID は従来どおり後始末します。プロセスの終了は引き続き要求します。
- **シナリオ**の各ステップは親の ID を使い、終了後は次のステップに進みません。HTTP と CLI 単発では本文の `SessionId` を無視し、親の ID を発行します。

予約名、未発行・失効済みの匿名 ID は `InvalidParams`（MCP 受付時は JSON-RPC `-32602`）で拒否されます。MCP コマンドの受付後、実行待ちの間に失効すると `result.isError=true` となり、`content` に `InvalidParams` と案内が入ります。新しく始めるには ID を省略するか、通常名を作成できる入口を使ってください。発行自体が内部エラーになった場合はサーバーの状態を確認して再試行します。

再起動前の匿名 ID を指定して `GetArtifact` を実行することはできません。成果物が残っており、既存の照会条件を満たせば `GET /uaip/artifacts/{artifactId}` で取得できます。

### 6.2 セッション照会

```http
GET /uaip/sessions/{sessionId}
Authorization: Bearer <token>
```

セッションの Capability・OperationalConstraints（SafetyPolicy スナップショット）・Artifact 数を返却。

### 6.3 セッション終了

```
uaip_execute(CommandName="UAIP.Core.EndSession", Params={"SessionId":"my-task"})
```

または HTTP：

```http
DELETE /uaip/sessions/{sessionId}
Authorization: Bearer <token>
```

セッション終了で観測 Widget キャッシュ解放、Artifact が GC マーク。存在しない `sessionId` は 404 で `ErrorCode: NotFound` を返します。

### 6.4 Capability 発見

```
uaip_execute(CommandName="UAIP.Core.QueryCapabilities")
```

レスポンス `Data`：

```json
{
  "Capabilities": ["EditorInspect", "RuntimeCapture", "RuntimePIEControl", "..."],
  "RegisteredCapabilityCount": 163,
  "UngrantedCapabilityCount": 41,
  "DeprecatedCapabilityNames": [],
  "OperationalConstraints": { "...": "下記参照" }
}
```

`DeprecatedCapabilityNames` は、設定に残っている Capability の旧名の一覧で、該当がなければ空の配列です。[安全性 → 2.0.0 で改名した Capability](safety.md#200-で改名した-capability) を参照。

ロード済みモジュールが宣言したすべての Capability を保有の有無に関わらず列挙する `RegisteredCapabilities` カタログは、この応答には**含まれません**。通常のエディタでは 100 件を優に超えるため、`uaip_list_commands` が既定で利用不可のコマンドを隠すのと同じくオプトインです。2 つの件数は常に返るので、一度もオプトインしていない呼び出し側でも、カタログの存在と「このセッションが使えない件数」は分かります。

受け取るには次のようにします。

```
uaip_execute(CommandName="UAIP.Core.QueryCapabilities",
             Params={"IncludeUnavailable": true})
```

レスポンス `Data`（同じフィールドにカタログが加わります）：

```json
{
  "Capabilities": ["EditorInspect", "RuntimeCapture", "RuntimePIEControl", "..."],
  "RegisteredCapabilityCount": 163,
  "UngrantedCapabilityCount": 41,
  "DeprecatedCapabilityNames": [],
  "RegisteredCapabilities": [
    { "Name": "EditorInspect",         "DefaultPolicy": "Allowed", "IsGranted": true  },
    { "Name": "PropertyReferenceEdit", "DefaultPolicy": "Denied",  "IsGranted": false },
    { "Name": "PropertyStructuredEdit","DefaultPolicy": "Denied",  "IsGranted": false }
  ],
  "OperationalConstraints": {
    "IsReadOnly":                              false,
    "IsSaveDisabled":                          false,
    "IsLogDumpAllowed":                        false,
    "IsContextMenuMutationAllowed":            false,
    "IsPIEStartDisabled":                      false,
    "HasDeniedCommands":                       false,
    "IsKeyboardInputAllowed":                  false,
    "IsKeyboardModifierInputAllowed":          false,
    "IsPasswordFieldWriteAllowed":             false,
    "IsRuntimePasswordFieldWriteAllowed":      false,
    "IsPasswordFieldReadAllowed":              false,
    "IsRuntimePasswordFieldReadAllowed":       false,
    "IsSecretValueReadAllowed":                false,
    "IsToolsetErrorTextAllowed":               false,
    "IsSecretValueInFingerprintAllowed":       false
  }
}
```

`Capabilities` と `RegisteredCapabilities` は別の問いに答えます。`Capabilities` は**実効セット**で、このセッションが今使えるものです。`RegisteredCapabilities` は**カタログ**で、ロード済みモジュールが宣言したすべての Capability を保有の有無に関わらず列挙します。したがって、ある名前が `IsGranted: false` でカタログに現れ、同時に `Capabilities` には現れない、という状態が普通に起こります。上記の 3 件は抜粋で、実際の件数は `RegisteredCapabilityCount` が示します（この値は `IncludeUnavailable` によって変わりません）。

既定で拒否される Capability の一覧を返す専用フィールドはありません。導出できるからです — **運用者が有効化しなければならないものは、カタログのうち `DefaultPolicy` が `Denied` の要素**です。[安全性 → どんな Capability が存在するかを調べる](safety.md#どんな-capability-が存在するかを調べる) を参照。

`OperationalConstraints` を先読みゲートとして利用：`IsReadOnly:true` なら変更系コマンドを試行しない。

### 6.5 コマンド可用性フィールド

`UAIP.Core.DescribeCommand` は、指定した 1 コマンドが今呼び出せるかどうか（`Available: true`/`false`）を返します。呼び出せない場合、レスポンスには `UnavailableReason` と `UnavailableDetail` という 2 つの別フィールドも含まれます。それぞれ別の問いに答えるフィールドです。

```json
{
  "Name": "UAIP.Editor.Sequencer.KeyControlsAtFrames",
  "Available": false,
  "UnavailableReason": "HandlerUnavailable",
  "UnavailableDetail": "EngineVersion",
  "UnavailableDetailMessage": "KeyControlsAtFrames is not available in UE 5.7."
}
```

`UnavailableReason` は**そもそもなぜこのコマンドが discovery から除外されたか**に答えます。これは `UAIP.Core.ListCommands` の `HiddenReasons` オブジェクトが既に数えている 5 値と同じです（[コマンドリファレンス](commands.md#uaipcore) 参照）。

| `UnavailableReason` | 意味 |
|---|---|
| `DeniedCommand` | `SafetyPolicy::DeniedCommands` に列挙されている |
| `MissingCapability` | 必要な Capability の少なくとも 1 つがプロセス全体の Capability セットに無い |
| `RoleRestricted` | セッションの role が、プロセスとしては保有している必要 Capability の少なくとも 1 つを拒否している |
| `ReadOnlyPolicy` | `SafetyPolicy::bReadOnly` が設定されており、このコマンドは状態を変更する |
| `HandlerUnavailable` | ハンドラ自身が `IsAvailable() == false` を返している |

**複数の理由が当てはまるとき。** `UnavailableReason` が示すのは、上の表の順で最初に当てはまった理由だけです。`AdditionalUnavailableReasons` は、それ以外に当てはまるすべての理由を列挙します。1 つも無ければ空配列で、キーを省略せずに返すことで「このコマンドを妨げているものはほかに無い」ことを、キーの欠落から推測させるのではなく明示します。`DescribeCommand` は `Available` が `false` のとき常にこれを返し、`UAIP.Core.ListCommands` は `IncludeUnavailable: true` を付けたときに利用不可な各行へこれを付けます。これが効いてくるのは、最初の理由が解消できそうに見えるときです。`MissingCapability` と報告され、`AdditionalUnavailableReasons` に `HandlerUnavailable` を含むコマンドは、その Capability を許可しても利用不可のままです。

`ListCommands` は同じ区別を集計でも示します。`HiddenReasons` は除外した各コマンドをちょうど 1 つの理由 — その `UnavailableReason` — に割り当てるため、5 つの値の合計は `HiddenCount` に一致します。同じ 5 キーを持ち、同じくすべてのレスポンスに含まれる `HiddenAdditionalReasons` は、その理由に*加えて*別の理由が当てはまった除外コマンドを数えます。1 つのコマンドが複数のキーに数えられることも、どのキーにも数えられないこともあるため、値の合計は `HiddenCount` と一致せず、その内訳として読んではいけません。これは「`HiddenCapabilities` の Capability を許可すればこれらのコマンドが現れる」のか「許可しても利用できないままか」を区別するためのものです。

`UnavailableDetail` は、`HandlerUnavailable` のときだけ意味のある答えを持つ、より狭い第 2 の問い——「『ハンドラが利用不可』のうち、どの種類か」——に答えます。他の 4 つの理由はその名前自体で説明が完結しているため、当てはまる理由の中に `HandlerUnavailable` が無い限り — `UnavailableReason` と `AdditionalUnavailableReasons` のどちらにも無い限り — `UnavailableDetail` は `Unspecified` を返します。より詳細な detail を報告する実装になっていない `HandlerUnavailable` ハンドラでも同様に `Unspecified` です。

| `UnavailableDetail` | 意味 | 解消する方法 |
|---|---|---|
| `Unspecified` | `HandlerUnavailable` 自体を超える、ハンドラ側から報告された detail が無い | — |
| `EngineVersion` | 現在動作しているものとは異なるエンジンバージョンを要求している（特定リリースで追加された、または削除された API） | エンジンバージョンを上げる／下げる |
| `BuildConfiguration` | このプロセスがビルドされていないビルド構成を要求している（例：Developer Tools、Editor ターゲット） | 必要な構成で再ビルドする |
| `ExecutionEnvironment` | この実行環境が提供していないインフラを要求している（例：レンダーハードウェアインタフェース、対話的セッション） | 別の実行環境で実行する |
| `EngineApiNotExported` | サポート対象のどのエンジンバージョンでもプラグインへエクスポートされないエンジン側 API に依存している | **エンジン側では何をしても解決しない** — たいていは Toolset bridge に代替手段がある。ただし断定する前に両方を確認する |
| `DelegationTargetMissing` | コマンドの委譲先である Toolset の関数を呼び出せない。**Toolset ブリッジコマンド:** 委譲先の Toolset が、サポート対象のどのエンジンバージョンでもこのコマンド名に一致する関数を宣言していない——転送された呼び出しの行き先が無い。**汎用コマンド**（[公式 Toolset を名前で実行する](commands.md#公式-toolset-を名前で実行する)）: ツールは定義表にあるが、実行中のエディタに登録されていない。原因は区別しない（例: エンジンの任意コンテンツを入れていない） | ブリッジコマンド: **エンジン側では何をしても解決しない** — 同名のネイティブコマンドを探す。そちらも利用不可なら、このプラグインにはこの操作の動く経路が無い。汎用コマンド: ツールが必要とする任意コンテンツとプラグインが導入・有効化されているかを確かめ、エディタを再起動する |
| `OptionalPluginDisabled` | 依存先の Optional プラグインを使えない。**汎用コマンド以外:** そのプラグインへの対応が、このバイナリには**一切コンパイルされていない** — この UAIP バイナリがビルドされた時点のエンジンに、そのプラグインが存在しなかったことを意味する。**汎用コマンド**（[公式 Toolset を名前で実行する](commands.md#公式-toolset-を名前で実行する)）: ツールが必要とするプラグインが無効か、導入されていない。`UnavailableDetailMessage` は `Required plugin is disabled: <プラグイン名>.` | 汎用コマンド以外: **「プラグインを有効化して再起動する」という案内はここでは何も解決しません。** エディタビルドでは、そのプラグインを含むエンジンバージョン向けの UAIP ビルドが対処です（ソースビルドの場合は、そのエンジンにプラグインを追加してリビルドする）。パッケージ化ゲームでは、`.uproject` でプラグインを有効化し、再度パッケージ化します。Shipping のゲームには `.uproject` で有効にした統合だけが入ります。テストには Development のパッケージを使うか、UAIP をプロジェクトの `Plugins` フォルダーに置いてそこでプラグインを有効にしてください。UAIP をエンジンにインストールしていて（Fab 配布版など）Shipping 以外のゲームでこの値が出るのは、UAIP をビルドしたエンジンにそのプラグインが無かったためです。UAIP をプロジェクトの `Plugins` フォルダーへ移し、プロジェクトと一緒にコンパイルしてください。プラグインが単に**無効**なだけで存在はしている場合、この値にはなりません — その場合は代わりに（対処付きの）`CommandNotFound`、または Toolset ブリッジなら `ExecutionEnvironment` として現れます。[`UAIP.Core.ListIntegrations`](commands.md#uaipcore) を参照。汎用コマンド: メッセージが示すプラグインを有効化して（導入されていなければ導入して）、エディタを再起動する |
| `SafetyPolicyDisabled` | 既定で無効な SafetyPolicy フラグがこのプロセスで無効になっていることが原因。上記の他の値と異なり、環境やビルドで実際に欠けているものは無い | `Config/DefaultUAIP.ini` で該当フラグを設定してエディタを再起動する（`AllowCapabilityReload` が既に有効なら `UAIP.Core.ReloadCapabilities` を呼ぶ） |

`OptionalPluginDisabled` と `EngineApiNotExported` は似て見えますが対処の方向が逆です。`OptionalPluginDisabled` はプラグインの側の問題で、上の表の方法（汎用コマンド以外は、そのプラグインへの対応を含むビルドを使う。汎用コマンドは、プラグインを有効化する）で解決できることを意味し、`EngineApiNotExported` はエンジン自身がその API をどのプラグインへも渡さないため、プラグインの状態を変えても何も解決しないことを意味します。Toolset ブリッジコマンドの `DelegationTargetMissing` は `EngineApiNotExported` と、何が欠けているかが異なります。`EngineApiNotExported` は**エンジン自身**がそのコマンドに必要な API をどのプラグインへも export しないことを意味し、`DelegationTargetMissing` は、あるブリッジコマンドが委譲する先の **Toolset** がそもそも一致する関数を宣言していない——つまりそのコマンドが最初から何にも結び付いていない——ことを意味します。どちらも ini フラグや Capability 付与では解決しない点は共通で、違いが意味を持つのは「どこに代替手段を探しに行くか」を判断するときだけです。まれに、ブリッジコマンドとその対応ネイティブコマンドの**両方**がこのどちらかの値を返すことがあり、その場合はこのプラグインにその操作の動く経路が 1 つも無いことを意味します（実例は [コマンド — UAIP.Editor.Niagara](commands.md#uaipeditorniagara-) を参照）。

`SafetyPolicyDisabled` はこの表の中で唯一 `ErrorCode` が他と異なる値です — [§4 エラーコード](#4-エラーコード) の `PolicyViolation` の行を参照してください。この表の他の値はすべて `AbilityUnavailable` にマッピングされます。他の原因はすべて環境またはビルドに起因し、ini フラグでは触れられないためです。

`UnavailableDetail` が `Unspecified` 以外のとき、レスポンスには通常 `UnavailableDetailMessage` も含まれます。これはハンドラ自身による自由記述の補足説明です（上記例では `"KeyControlsAtFrames is not available in UE 5.7."`）。ハンドラに追加で伝えることが無い場合、このフィールドは空文字列ではなく**省略**されます。

**`UAIP.Core.ListCommands` も `UnavailableDetail` を返すようになりましたが、コマンド単位かつ明示的に要求したときだけです。** `IncludeUnavailable: true` を付けて呼び出すと、現在隠れている各コマンドの行に、その コマンドについて `DescribeCommand` が返すのと同じ `UnavailableDetail` 文字列が付きます（`"Unspecified"` も省略されず出力されます）。既定のレスポンス（`IncludeUnavailable` を省略、または `false`）ではこのフィールドは一切出ません。利用不可な行はその応答そのものから除外されるためです（[コマンドリファレンス](commands.md#uaipcore) 参照）。このフィールドが現れるのは、隠れた行を見ることに呼び出し側が明示的にオプトインしたときだけです。変わっていないことも 2 点あります。`ListCommands` は `UnavailableDetailMessage` を一切返しません——自由記述の補足説明は引き続き `DescribeCommand` だけが持つフィールドで、これは一覧レスポンスのサイズを抑えるためです。また `HiddenReasons` は引き続き `UnavailableReason` と同じ 5 キーのままで、隠れたコマンド全体を集計した detail 別の内訳は今回も追加されていません。特定の 1 コマンドについてメッセージ本文が必要な呼び出し側は、そのコマンド名を指定して引き続き `DescribeCommand` を呼び出します。

---

## 7. シナリオ API

シナリオは順序付きコマンドリストを 1 リクエストで実行します。概念ガイドは [シナリオ実行](scenario.md) を参照。

### 7.1 `ScenarioRequest`

```json
{
  "ScenarioName": "MyScenario",
  "SessionId":    "scenario-001",
  "Variables":    { "TargetHp": 100 },
  "Steps": [
    {
      "StepName":       "Load",
      "CommandName":    "UAIP.Runtime.PIE.LoadMap",
      "Params":         { "MapPath": "/Game/Maps/Foo" },
      "AbortOnFailure": true,
      "RetryCount":     0,
      "TimeoutSeconds": 60
    }
  ]
}
```

| ステップフィールド | 型 | デフォルト | 備考 |
|---|---|---|---|
| `StepName` | string | — | `[A-Za-z0-9_]{1,64}`、シナリオ内で一意 |
| `CommandName` | string | — | `uaip_execute` と同じ |
| `Params` | object | `{}` | テンプレート解決後 |
| `AbortOnFailure` | bool | `true` | **このステップが失敗したとき** に評価される。`true` なら以降のステップをすべてスキップ、`false` ならシナリオを継続。**前のステップ** が失敗した際にこのステップへ到達するかどうかは制御しない — [シナリオ実行](scenario.md#失敗時の挙動とクリーンアップ) を参照 |
| `RetryCount` | int | `0` | `ExecutionFailed` / `PreconditionFailed` のみリトライ — `CapabilityNotAvailable` / `PolicyViolation` はしない。再生ワールドの開始を待つ再試行が効くのは `UAIP.Runtime.Niagara` のネイティブ 4 コマンドだけで、ほかの Runtime コマンドは `NotAllowed` を返し、再試行されない |
| `TimeoutSeconds` | int | `60` | ステップ単位のウォールクロック上限 |

### 7.2 テンプレート式

| 式 | 解決値 |
|---|---|
| `${StepName.Success}` | bool |
| `${StepName.ErrorCode}` | string |
| `${StepName.Data.<pointer>}` | そのステップの `Data` 内のポインタ位置の任意 JSON 値。本体が `/` で始まる場合は strict（RFC 6901 の JSON Pointer としてそのまま読む）、それ以外は lenient（`.` と `/` の両方を区切り文字とする）として扱われます。記法の詳細・エスケープ・制約は [シナリオ実行](scenario.md#json-pointer-の記法) を参照 |
| `${StepName.Data}` | `Data` オブジェクト全体 |
| `${StepName.Artifacts[<index>]}` | Artifact id 文字列 |
| `${StepName.Artifacts.<ArtifactId>}` | Artifact id 文字列 |
| `${Variables.<key>}` | リクエストの `Variables` マップの値 |

**型保持**：文字列フィールドがちょうど 1 つの `${...}` 式の場合、解決された JSON 値がそのまま置き換わります。混在文字列は文字列化されて連結。オブジェクト・配列は単一フィールドとしてのみ埋め込め、より大きな文字列の中に埋め込むとステップが失敗します。

**単一パス不変条件**：テンプレート結果は再評価されません。`Variables` に格納された `${...}` は後続ステップにリテラル文字列として渡ります。

**解決失敗**：不正な `${...}` 参照は `ErrorCode: InvalidParams` でステップを失敗させ、`RetryCount` によるリトライ対象外です。解決時に適用されるバイト上限は [シナリオ実行 → テンプレートのサイズ制限](scenario.md#テンプレートのサイズ制限) を参照してください。

### 7.3 `ScenarioResponse`

```json
{
  "ScenarioId":         "fc2a1c2e-...-7e9c",
  "ScenarioName":       "MyScenario",
  "Status":             "Completed",
  "StartedAt":          "2026-06-17T05:34:10Z",
  "CompletedAt":        "2026-06-17T05:34:18Z",
  "AllStepsSucceeded":  true,
  "StepResults": [
    {
      "StepName":     "Load",
      "Success":      true,
      "ErrorCode":    "Success",
      "ErrorMessage": "",
      "ArtifactIds":  ["8D14..."]
    }
  ],
  "ArtifactIds": ["8D14...", "F521..."],
  "SessionId":   "scenario-001"
}
```

ステップ結果に含まれるのは上の 5 フィールドだけです。ステップの結果データは応答に含まれず、シナリオの実行中に後続のステップが `${StepName.Data...}` テンプレートで読みます。

`SessionId` の意味は `CommandResponse`（§3.1）と同じです — このシナリオ要求が実際に解決されたセッション。要求で `SessionId` を省略した場合はサーバが割り当てた匿名セッションの値が入ります。値が空のときはフィールド自体が応答に出ません。

| `Status` | 意味 |
|---|---|
| `Completed` | すべてのステップが成功 |
| `Failed` | 1 つ以上のステップが `Success:false` を返した |
| `TimedOut` | 実行が終わる前にシナリオ全体の 1800 秒のウォールクロック上限が発火した |

`TimedOut` の応答は追加で `AllStepsSucceeded: false` と、上の例には出ていない最上位フィールド 2 つ — `ErrorCode: "Timeout"` と固定の `ErrorMessage` — をこの場合に限り持ちます。HTTP ステータスは他のシナリオ応答と同じく **200** のままです。この文書の中で advisory な HTTP ステータスの規則（§4）が最も効いてくるのがこのケースで、2xx 以外のステータスだけを見る呼び出し元はこれを一切検出できません。`StepResults` は実際にステップが実行されていても空になることがあります — ランナーは実行中のステップ結果を watchdog に安全に渡す手段を持たないためで、空配列は「何も実行されなかった」ことの証拠ではありません。

### 7.4 ハード上限

| 上限 | 値 |
|---|---|
| 最大ステップ数 | 100 |
| シナリオ単位ウォールクロック上限 | 1800 秒 |
| 同時実行シナリオ | 1（それ以外は `TooManyRequests`） |
| シナリオ実行中の単発コマンド | HTTP / MCP / WS すべてで `TooManyRequests`（許可済みの受動的待機を除く）— [シナリオ実行 → 単発コマンドとの排他](scenario.md#単発コマンドとの排他) を参照 |
| ステップ単位 `Params` 文字列 | 8 KiB |
| 合計 `Params` ペイロード | 256 KiB |
| `ScenarioRequest` 合計サイズ | 1 MiB |

---

## 8. 型マッピング（UE → JSON）

クライアント生成や LLM プロンプトを書く際、UE C++ 型が JSON ワイヤ形式でどう現れるかを知る必要があります。

| UE C++ 型 | JSON | 例 |
|---|---|---|
| `bool` | bool | `true` |
| `int32` / `int64` | number（整数） | `42` |
| `float` / `double` | number | `3.14` |
| `FString` / `FName` / `FText` | string | `"PlayerCharacter"` |
| `FGuid` | string（32 文字 hex、ブレース / ハイフンなし） | `"8D1403DB4896B4742E423CBD9F535F19"` |
| `FVector` | object `{X,Y,Z}` | `{"X":0,"Y":0,"Z":100}` |
| `FRotator` | object `{Pitch,Yaw,Roll}` | `{"Pitch":0,"Yaw":90,"Roll":0}` |
| `FTransform` | object `{Location,Rotation,Scale}` | ネスト |
| `FLinearColor` | object `{R,G,B,A}`（0.0–1.0） | `{"R":1,"G":0,"B":0,"A":1}` |
| `FColor` | object `{R,G,B,A}`（0–255 int） | `{"R":255,"G":0,"B":0,"A":255}` |
| `TArray<T>` | `T` の配列 | `[1,2,3]` |
| `TMap<FString,T>` | object | `{"k":v}` |
| `UObject*` 参照 | string（アセットパス / アクター識別子） | `"/Game/Blueprints/BP_Foo"` |
| `TSubclassOf<T>` | string（クラスパス） | `"/Script/Engine.StaticMeshActor"` |
| `enum class` | string（enum 値名） | `"Default"` |
| `FInstancedStruct` | object `{StructType, Value:{...}}` | `{"StructType":"/Script/Foo.FBar","Value":{...}}` |

NaN / Inf は `Number` フィールドで拒否 — ディスパッチャが `InvalidParams` を返します。

---

## 9. コマンド完全スキーマダンプ

プログラム的用途（ツール作成・コード生成・LLM 側バリデーション）には、全コマンドの完全スキーマを単一 JSON で取得します。

### 9.1 2 つの入手先

| 入手元 | 使い所 | 注意 |
|---|---|---|
| Runtime に `UAIP.Core.DescribeCommand` | 1 コマンドずつ、起動中エディタの実状反映 | 起動中エディタが必要 |
| `docs/scripts/generate_command_schema.py`（本ドキュメントのリポジトリにあります）で `commands-schema.json` を自分で生成 | ビルド時ツール、オフラインコード生成。`ICommandProvider` で登録したプロジェクト固有コマンドも含む。実行したエディタのスナップショットになる | 起動中エディタ + HTTP transport が必要で、設定が `UAIP.Core.ListCommands` / `UAIP.Core.DescribeCommand` を拒否していないこと。このファイルはリリースのパッケージには含まれません。使っている UAIP のバージョンとエンジンで生成してください |

### 9.2 ローカル生成

```powershell
$Token = Get-Content "<プロジェクト>/Saved/UAIP/EditorHttpAuthToken.txt"
$env:UAIP_HTTP_TOKEN = $Token

python docs/scripts/generate_command_schema.py `
    --host http://127.0.0.1:8765 `
    --out  commands-schema.json
```

`-uaip-http-no-auth` 起動時は `--no-auth` を追加。Provider 毎の JSON も欲しい場合は `--split-by-provider` を追加（`by-provider/` 配下に出力）。

実行時間は登録済みコマンド数に比例する。オプションプラグインをすべて有効にした場合で最大約 1760 コマンド、無効な構成ではそれより少ない。

### 9.3 出力形状

```json
{
  "generatedAt":     "2026-06-17T05:34:12Z",
  "uaipVersion":     "1.0.0",
  "engineVersion":   "5.8.0",
  "commandCount":    735,
  "commands": [
    {
      "Name":                 "UAIP.Editor.Blueprint.AddBlueprintVariable",
      "ProviderName":         "UAIP.Editor.Blueprint",
      "Description":          "Blueprint にメンバー変数を追加（型・デフォルト・Tooltip）",
      "RequiredCapabilities": ["BlueprintEdit", "BlueprintVariableEdit"],
      "IsReadOnly":           false,
      "Available":            true,
      "Stability":            "Stable",
      "DeprecationMessage":   null,
      "MigrationTarget":      null,
      "ParameterSchema": {
        "Type":                 "Object",
        "AdditionalProperties": false,
        "Properties": {
          "BlueprintPath":   { "Type": "String",  "Description": "Blueprint アセットのパス（例：/Game/Blueprints/BP_Foo）" },
          "VariableName":    { "Type": "String",  "Description": "変数名。有効な識別子であること" },
          "PinCategory":     { "Type": "String",  "Description": "ピンカテゴリ（bool / int / real / object / struct / …）" },
          "PinSubCategory":  { "Type": "String",  "Description": "サブカテゴリ（例：real の double）" },
          "DefaultValue":    { "Type": "String",  "Description": "ImportText 形式のデフォルト値" }
        },
        "Required": ["BlueprintPath", "VariableName", "PinCategory"]
      }
    }
  ]
}
```

### 9.4 代表的なスキーマ 3 例

#### シンプル、パラメータなし

```json
{
  "Name": "UAIP.Core.HealthCheck",
  "RequiredCapabilities": [],
  "IsReadOnly": true,
  "ParameterSchema": {
    "Type": "Object", "AdditionalProperties": false,
    "Properties": {}, "Required": []
  }
}
```

#### ネストオブジェクト

```json
{
  "Name": "UAIP.Editor.Level.SetActorTransform",
  "RequiredCapabilities": ["ActorEdit"],
  "IsReadOnly": false,
  "ParameterSchema": {
    "Type": "Object", "AdditionalProperties": false,
    "Properties": {
      "ActorIdentifier": { "Type": "String" },
      "Location": { "Type": "Object", "Properties": {
        "X": {"Type":"Number"}, "Y": {"Type":"Number"}, "Z": {"Type":"Number"}
      } },
      "Rotation": { "Type": "Object", "Properties": {
        "Pitch": {"Type":"Number"}, "Yaw": {"Type":"Number"}, "Roll": {"Type":"Number"}
      } },
      "Scale":    { "Type": "Object", "Properties": {
        "X": {"Type":"Number"}, "Y": {"Type":"Number"}, "Z": {"Type":"Number"}
      } }
    },
    "Required": ["ActorIdentifier"]
  }
}
```

#### 配列 + enum 文字列

```json
{
  "Name": "UAIP.Editor.Assets.SearchAssets",
  "RequiredCapabilities": ["EditorInspect"],
  "IsReadOnly": true,
  "ParameterSchema": {
    "Type": "Object", "AdditionalProperties": false,
    "Properties": {
      "Path":       { "Type": "String", "Description": "コンテンツパス接頭辞（例：/Game/Characters）" },
      "ClassNames": { "Type": "Array",  "Description": "アセットクラス名（Blueprint / Material / DataAsset 等）" },
      "Recursive":  { "Type": "Boolean" }
    },
    "Required": ["Path"]
  }
}
```

---

## 10. クライアント実装例

### 10.1 HTTP — curl

```bash
TOKEN=$(cat /path/to/Saved/UAIP/EditorHttpAuthToken.txt)

curl -s -X POST http://127.0.0.1:8765/uaip/commands \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Command": "UAIP.Core.HealthCheck",
    "Params": {},
    "SessionId": "smoke-test"
  }' | jq .
```

Artifact 取得（取得元の `SessionId` を明示する）：

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://127.0.0.1:8765/uaip/artifacts/8D1403DB4896B4742E423CBD9F535F19?SessionId=smoke-test" \
  -o capture.png
```

> `SessionId` は現時点では省略可能です——省略すると、このエディタプロセス自身が生成した成果物のみを対象に解決され、警告が記録に残ります。*前回の*エディタセッションから見つけ直された成果物へ到達する唯一の方法でもあり（[Artifacts](artifacts.md) を参照）、**2.0.0 でこのルートにおいて必須になります**——上記のように常に指定してください。

### 10.2 HTTP — Python

```python
import requests

class UAIPClient:
    def __init__(self, host="http://127.0.0.1:8765", token=None):
        self.host = host
        self.session = requests.Session()
        if token:
            self.session.headers["Authorization"] = f"Bearer {token}"
        self.session.headers["Content-Type"] = "application/json"

    def execute(self, command, params=None, session_id=None):
        body = {"Command": command, "Params": params or {}}
        if session_id:
            body["SessionId"] = session_id
        r = self.session.post(f"{self.host}/uaip/commands", json=body, timeout=120)
        r.raise_for_status()
        data = r.json()
        if not data["Success"]:
            raise RuntimeError(f'{data["ErrorCode"]}: {data["ErrorMessage"]}')
        return data

    def fetch_artifact(self, artifact_id, session_id=None):
        # SessionId は現時点では省略可能（省略時はこのエディタプロセス自身の成果物のみを
        # 対象に解決される）だが、2.0.0 で必須になり、
        # 前回のエディタセッションから見つけ直された成果物へ到達する唯一の方法でもある。
        # 取得元の SessionId は常に渡すこと。
        params = {"SessionId": session_id} if session_id else None
        r = self.session.get(f"{self.host}/uaip/artifacts/{artifact_id}", params=params, timeout=60)
        r.raise_for_status()
        return r.content

client = UAIPClient(token=open("...EditorHttpAuthToken.txt").read().strip())
print(client.execute("UAIP.Core.HealthCheck")["Result"])
```

### 10.3 WebSocket — JavaScript

```javascript
import WebSocket from "ws";
import { readFileSync } from "fs";

const token = readFileSync(".../EditorWsAuthToken.txt", "utf-8").trim();
const ws = new WebSocket("ws://127.0.0.1:8766/");

const pending = new Map();
let nextId = 1;

ws.on("open", () => {
  ws.send(JSON.stringify({
    Type: "Auth",
    ClientProtocolVersion: "1.0",
    Token: token
  }));
});

ws.on("message", (raw) => {
  const msg = JSON.parse(raw);
  if (msg.Event === "Welcome") {
    execute("UAIP.Core.HealthCheck", {}).then((response) => console.log(response));
  } else if (msg.Event === "AuthFailed" ||
             (msg.Event === "ConnectionRejected" && msg.Reason !== "MissingTypeField")) {
    console.error(msg.Event, msg.Reason);
    ws.close();  // サーバーの側からはソケットを閉じられない
  } else if (msg.Event === "CommandResponse") {
    const cb = pending.get(msg.RequestId);
    if (cb) { pending.delete(msg.RequestId); cb(msg); }
    else    { console.error(msg.ErrorCode, msg.ErrorMessage); }
  }
});

function execute(command, params) {
  return new Promise((resolve) => {
    const id = `req-${nextId++}`;
    pending.set(id, resolve);
    ws.send(JSON.stringify({
      Type: "CommandRequest",
      RequestId: id,
      Command: command,
      Params: params
    }));
  });
}
```

### 10.4 CLI — PowerShell ワンショット

プロジェクトのルートで実行します。

```powershell
New-Item -ItemType Directory -Force Saved/UAIP/Requests, Saved/UAIP/Responses | Out-Null
@'
{
  "Command": "UAIP.Editor.Execution.RunAutomationTest",
  "Params":  { "TestName": "MyGame.Smoke.MainMenu" }
}
'@ | Set-Content Saved/UAIP/Requests/cmd.json

# UnrealEditor.exe は GUI アプリなので、`&` では終了を待たずに戻る。Start-Process -Wait で待つ。
Start-Process -Wait -FilePath "C:/Program Files/Epic Games/UE_5.8/Engine/Binaries/Win64/UnrealEditor.exe" -ArgumentList @(
    "`"$pwd/MyGame.uproject`"",
    "-uaip-request-file=Saved/UAIP/Requests/cmd.json",
    "-uaip-response-file=Saved/UAIP/Responses/result.json"
)

$result = Get-Content Saved/UAIP/Responses/result.json | ConvertFrom-Json
if (-not $result.Success) {
    Write-Error "$($result.ErrorCode): $($result.ErrorMessage)"
    exit 1
}
```

### 10.5 CLI — stdin-stream ラッパー（Python）

```python
import subprocess, json, threading

proc = subprocess.Popen(
    ["UnrealEditor.exe", "MyGame.uproject", "-uaip-stdin-stream"],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE,
    text=True, bufsize=1
)

def read_responses():
    buffer, capturing = [], False
    for line in proc.stdout:
        if "__UAIP_STREAM_READY__" in line:
            print("editor ready")
        elif "__UAIP_RESPONSE_BEGIN__" in line:
            capturing, buffer = True, []
        elif "__UAIP_RESPONSE_END__" in line:
            capturing = False
            yield json.loads("".join(buffer))
        elif capturing:
            buffer.append(line)

threading.Thread(target=lambda: list(read_responses()), daemon=True).start()

proc.stdin.write(json.dumps({"Command":"UAIP.Core.HealthCheck","Params":{}}) + "\n")
proc.stdin.flush()
```

---

## 11. バージョニング規約

UAIP はコマンドレベルで **セマンティックバージョニング** を採用します：

- **メジャー（1.x → 2.x）**: 破壊的変更可 — コマンドリネーム、パラメータ形状変更、Capability リネーム
- **マイナー（1.0 → 1.1）**: 追加のみ — 新規コマンド、新規オプションパラメータ、`Data` に新規フィールド。既存フィールドは維持
- **パッチ（1.0.0 → 1.0.1）**: バグ修正のみ、スキーマ変更なし

### コマンド毎の Stability ティア

| `Stability` | 契約 |
|---|---|
| `Stable` | スキーマはマイナーバージョン間で固定。リネーム / 削除はメジャー昇格時のみ |
| `Experimental` | 任意のリリースでスキーマ変更可能。スキーマダンプはスナップショット扱い、契約ではない |
| `Deprecated` | 引き続き動作し、原則として削除しません。例外は、依存するエンジンの API を Epic が削除したときの MAJOR バンプだけです。`DeprecationMessage` + `MigrationTarget` が設定される |

`Stable` のコマンドが返す内容にも同じ契約が当てはまりますが、例外が 1 つあります。値を伏せる変更や、安全のために呼び出しを拒否する変更は、応答に印があり、同じバージョンに同じ結果を得る経路（Capability、ini の設定、秘密の値の 3 層の解禁、changelog の ⚠️ に手順を書いたエディタの外の手作業、または別のコマンドや引数）があり、changelog に ⚠️ があるときは、マイナーバージョンでリリースすることがあります。詳しくは[安全の強化の例外](changelog.md#安全の強化の例外)を参照してください。

### Capability リネーム

`RequiredCapabilities` エントリのリネーム時、旧名は 1 マイナーバージョンサイクル分は deny-default エイリアスとして残ります（例：1.2 でリネーム、旧エイリアスは 1.2・1.3 で認識、2.0 で削除）。

### バージョン取得

```
uaip_execute(CommandName="UAIP.Core.GetSystemInfo")
```

`UAIPVersion`・`EngineVersion`・`BuildConfig`・起動中エディタの `commandCount` を返却。

---

## 関連リンク

- [コマンドリファレンス](commands.md) — 1 行/コマンドのブラウズ用インデックス
- [Safety & Capabilities](safety.md) — Capability と SafetyPolicy のリファレンス
- [アーキテクチャ](architecture.md) — 内部ディスパッチパス
- [接続方法](connections.md) — transport 毎のセットアップ
- [シナリオ実行](scenario.md) — シナリオルートの概念ガイド
- [Artifacts](artifacts.md) — Artifact ライフサイクルとインラインポリシー
