**[English](../en/security.md)** | [概要に戻る](overview.md)

# セキュリティモデル

UAIP は UE エディタと Runtime を AI エージェントや外部ツールに公開します。本ページでは、そのセキュリティ境界を解説します — UAIP がデフォルトで許可している範囲、どこにゲートがあるか、運用者がデプロイ環境を強化するためにできる設定、といった内容です。

---

## 脅威モデル

UAIP は **開発者マシンと、信頼できる社内 CI** での利用を想定して設計されています。公開インターネット向けのサービスとして使うことは想定していません。UAIP が対処している脅威は次のとおりです：

| 脅威 | 対処方法 |
|---|---|
| ネットワーク越しの攻撃者によるスキャン | すべての transport が既定でループバック（`127.0.0.1`）にバインドされます。HTTP MCPOnly モードはさらにアプリ層で localhost を強制します。別 PC から UAIP へ到達するには、UAIP 自身の設定範囲外にある、エンジン設定層での bind アドレス上書きを運用者が明示的に行う必要があります（[ネットワーク面](#ネットワーク面) を参照） |
| 同一マシン上の UAIP 以外のプロセスからのコマンド呼び出し | HTTP / WebSocket での Bearer トークン認証 |
| AI が破壊的なコマンドを誤って呼び出してしまう | Capability ゲート（編集系はデフォルトで拒否）と、コマンドごとの `IsReadOnly` フラグ |
| AI が誘導されて広範囲な変更を実行してしまう | SafetyPolicy でプロセス全体を Read-Only モードに切り替え可能 |
| レスポンス経由のファイルパスインジェクション | Artifact は ID で参照する設計で、生パスをサーバの外に出さない |

一方、UAIP が **対処しない** 脅威は次のとおりです：

- ホストにシェルアクセスできる攻撃者は `Saved/UAIP/EditorHttpAuthToken.txt` を読めるため、AI クライアントを偽装できます。ホストそのものを信頼境界として扱ってください
- 同じマシン上で UAIP をロードしている悪意あるプロジェクトは、任意のコマンドを登録できます。信頼できない UAIP 入りプロジェクトはロードしないでください
- AI クライアントへのプロンプトインジェクションは UAIP のスコープ外です。AI クライアント側で対処してください
- UE 5.9 に入っている MCP サーバーは、UAIP の Capability と Safety Policy の外にあります。[UE 5.9 の公式の MCP サーバー](#ue-59-の公式の-mcp-サーバー) を参照してください

---

## UE 5.9 の公式の MCP サーバー

UE 5.9 には、エンジン自身の MCP サーバー（公式の MCP サーバー）が入っています。UAIP の一部ではありません。

**UAIP の Safety が守るのは、UAIP を通した操作だけです。** 公式の MCP サーバーとそのツール（`Toolset.*` のコマンドの元になっている公式のツールを直接呼ぶ経路）は、UAIP の Capability と Safety Policy の外にあり、UAIP は止められません。

**UE 5.9 では、何もしなくても待ち受けます。** エディタを起動すると始まります。`ModelContextProtocol` プラグインは `EnabledByDefault: true`、エンジンの `Config/BaseEditorPerProjectUserSettings.ini` の 1025 行目が `bAutoStartServer=True` で、既定の接続先は `localhost:8000/mcp`、認証はありません。

**シェルのコマンドに届きます。** 既定で有効な `AllToolsets` が、Win64 のエディタで `ShellToolset` を有効にします。このため UE 5.9 の既定の状態では、同じ端末の別のクライアントが、公式の MCP サーバーから `RunShellCommand`（PowerShell を `-ExecutionPolicy Bypass` で実行する）を呼べます。このツール群が隠れるのは、権限の提供者が制限中と答えたときだけです。UAIP が既定で禁じている任意のコードの実行に、UAIP を通らずに届きます。UE 5.8 の初期状態では、公式のプラグインは無効です。

**止め方**

- エディタに通知が出ます。「Turn Off」を押すと、今止まり、次回から起動しない設定にもなります。
- 手で止めるには、コンソールコマンド `ModelContextProtocol.StopServer` と、設定 `bAutoStartServer`（`UModelContextProtocolSettings`。保存先は `EditorPerProjectUserSettings`。セクションは UE 5.8 が `/Script/ModelContextProtocolEngine`、UE 5.9 が `/Script/ModelContextProtocol`）を使います。
- 起動の引数 `-ModelContextProtocolStartServer`（旧名 `-StartModelContextProtocolServer`）は設定より優先されます。起動の引数か、Unreal Canvas の連携のプラグインで始めている場合は、引数を外すかプラグインを無効にするまで、次回も始まります。

**通知が出ないとき** 人が見ていない起動（コマンドラインだけ・画面を描かない・専用サーバー・ゲームとしての起動）では、通知を出しません。**UE 5.9 では、`-game` で起動しても公式の MCP サーバーは動きますが、誰にも知らせません。**

**AI による押下制限の限界** UAIP を通した AI は、人に向けた通知のボタンを押せません。ただし、次のものは人の押下と見分けられず、通ります。

- UAIP を通らない AI（公式の MCP サーバーにつながった AI など）の押下
- UAIP から実行した Python などが、後の tick に仕込んだ押下（スクリプトの実行は既定で禁止です）
- AI が `PressKey` でボタンにフォーカスだけを置いた後に、人が別の目的で押した Space や Enter

人が AI の処理中（AI が開いたダイアログや、長い処理の表示が出ている間）にこれらのボタンを押すと断られます。処理が終わってから押し直してください。設定の ini を書ける AI が通知の出方を変えられるかは、設定の書き込みの Capability に任せています。

公式の MCP サーバーのために、新しい DefaultDenied の Capability は足していません。

---

## ネットワーク面

| コンポーネント | bind 層 | アプリ層フィルタ | 認証 | 別 PC からの到達 |
|---|---|---|---|---|
| HTTP transport — FullHTTP モード（`-uaip-http-enable`） | ループバック（`127.0.0.1`） | なし | Bearer トークン | 不可 — 下の補足を参照 |
| HTTP transport — MCPOnly モード（`-uaip-mcp-enable`） | ループバック（`127.0.0.1`） | PeerAddress / Host / Origin を 5 段検査して localhost 強制 | なし（localhost 前提） | 不可 |
| HTTP transport — `-uaip-http-no-auth` | ループバック（`127.0.0.1`） | なし | なし | 不可 |
| WebSocket transport（`-uaip-ws-enable`） | `127.0.0.1` 固定 | ClientIP を二重チェック | Bearer トークン（最初のフレーム） | 不可 |
| MCP Bridge | AI クライアントと Bridge プロセス間の stdio | — | なし — ホスト信頼に依存 | — |
| CLI transport | なし（プロセス内） | — | なし | — |

WebSocket だけでなく、HTTP のどのモードもループバックにバインドされます。UAIP は `FHttpServerModule::GetHttpRouter()` を呼ぶ際に bind アドレスを一切指定していません。エンジン側の `FHttpServerListenerConfig::BindAddress` の既定値は `"localhost"` であり、本プロジェクトの `Config/DefaultUAIP.ini` にも `DefaultEngine.ini` にも `[HTTPServer.Listeners]` の上書きはありません。これは MCPOnly だけでなく FullHTTP にも当てはまります — FullHTTP の Bearer トークン認証はリモートエージェントからの接続を想定して設計されましたが、実装としては socket 自体がマシンの外へは出ません。`-uaip-http-no-auth` もトークン検証を外すだけで、bind アドレスは変わりません。

**パッケージしたゲームの WebSocket は、防御の層が 1 段減ります。** Shipping 以外のパッケージしたゲームでは、`-uaip-ws-enable` だけで WebSocket サーバーが起動します。以前は、このフラグに加えて、プロジェクトの `.uproject` で WebSocketNetworking プラグインを有効にする必要がありました。フラグは引き続き明示が必要なので、フラグが無ければ何も待ち受けず、ループバックへの bind・クライアントアドレスの確認・Bearer トークンも変わりません。Shipping のゲームは従来どおりで、プロジェクトで WebSocketNetworking を有効にしたときだけ WebSocket トランスポートが入ります。

FullHTTP を本当に別 PC から到達可能にしたい運用者は、エンジン設定層の `[HTTPServer.Listeners]` で該当ポートの `BindAddress` を自分で上書きする必要があります（UAIP 側にはこのための設定項目はありません）。そうした場合、開いたポートとネットワークの間にあるのは Bearer トークンとファイアウォールだけになります。`-uaip-http-enable` を付けて起動するだけとは別の、明示的な判断として扱ってください。

---

## 認証

### HTTP / WebSocket Bearer トークン

起動時に UAIP が 32 文字のランダムトークンを生成し、以下に書き出します：

```
Saved/UAIP/EditorHttpAuthToken.txt
Saved/UAIP/EditorWsAuthToken.txt
```

ファイルは OS のデフォルト権限で書き出されます。`Saved/UAIP/` を読めるユーザーは誰でもクライアントを偽装できるため、エディタを起動しているユーザー自身を信頼プリンシパルと見なしてください。

トークンはエディタを再起動するたびに自動でローテーションされます。起動中に強制的にローテーションしたい場合は、ファイルを削除してから再起動してください。

### 認証無効化（開発時のみ）

```
UnrealEditor.exe MyProject.uproject -uaip-http-enable -uaip-http-no-auth
UnrealEditor.exe MyProject.uproject -uaip-ws-enable -uaip-ws-no-auth
```

**信頼できないプロセスが存在しない**、隔離された開発マシンや CI ランナーでのみ使用してください。HTTP の `-uaip-http-no-auth` は Bearer トークン検証を外すだけで、socket 自体はループバックのままなので、このフラグを付けただけで別 PC から到達できるようになるわけではありません。WebSocket の `-uaip-ws-no-auth` も socket 層はループバック限定です。ただしどちらの場合も、同じマシン上の他プロセスは認証なしでコマンドを発行できるようになります。

### MCP Bridge

MCP は AI クライアントの stdio 子プロセスとして動くため、認証は AI クライアント側の MCP トランスポートが使う仕組み（通常はなし — そもそも子プロセスのため）に依存します。Bridge はエディタを自身の子プロセスとして起動するので、コマンドの流れは最初から最後までローカルで完結します。

### Instance proof

Bearer トークンやロールトークンが証明するのは、リクエストに「何らかの」資格情報が付いているという事実だけで、そのポートで応答しているプログラムが本当に**このプロジェクトの**エディタであることは証明しません。同じポートに再起動後の別プロジェクトの UAIP エディタが居座る、無関係なプログラムが待ち受ける、ポートフォワード／中継経由で接続する — いずれの場合も、そのポートへ資格情報を送れば実際に待ち受けている相手にそれを渡してしまいます。**UAIP 1.2.0** 以降、MCP Bridge と [Claude Code Plugin](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-AgentPlugins/blob/main/docs/ja/claude-code-plugin.md) はどちらも、リクエストに資格情報を付ける前に新設の未認証ルートでエディタの身元を照合します。

```
GET /uaip/instance-proof?challenge=<64桁の小文字16進>
```

呼び出し側は照合のたびに新しいランダムな 32 バイトの challenge（小文字16進64桁）を生成します — 使い回すと、このチェックが本来持つはずの鮮度の保証が失われます。エディタは以下を返します。

```json
{
  "Algorithm":    "HMAC-SHA1",
  "Version":      1,
  "Port":         8765,
  "Mode":         "FullHTTP",
  "AuthRequired": true,
  "Proof":        "<40桁の小文字16進>"
}
```

`Proof` は `"uaip-instance-proof-v1\n" + challenge + "\n" + Port + "\n" + Mode + "\n" + AuthRequired`（最後の2つはリテラルの `true`/`false`）に対する HMAC-SHA1 で、鍵はエディタが起動のたびに以下へ書き出す 64 桁の大文字16進の秘密値です。

```
Saved/UAIP/InstanceSecrets/<port>.txt
```

— このファイルはこのプロジェクト専用（`Saved/` 配下。`EditorHttpAuthToken.txt` と同じ）であり、かつこの起動専用です。起動のたびに再生成され、正常な停止で削除されます。このファイルを読める呼び出し側は、同じ HMAC をローカルで計算し `Proof` と比較します。一致すれば、`Port` で応答しているプログラムは**このプロジェクト自身の `Saved/` ディレクトリから起動された**ことを意味します — 秘密値を読めるのはそれ以外に存在しないため、他の何かがこの値を作ることはできません。不一致・秘密値ファイルが読めない・このルートが応答しない、のいずれの場合も「このポートに資格情報を渡してはいけない」ことを意味し、この照合を実装しているどの呼び出し側も、それでも送ってしまうフォールバックは持ちません。

`AuthRequired` は、そのポートに到達するのに実際に資格情報が要るかを伝え、意味は `Mode` によって変わります。**FullHTTP** ではエディタが `-uaip-http-no-auth`付きで起動されたかどうかを反映し、**MCPOnly** では `Config/DefaultUAIP.ini` の `[UAIP.Roles]` に何か定義されているかを反映します — MCPOnly 自体のリクエスト単位の認証はロールベースであり `-uaip-http-no-auth` フラグではないため、ここでそのフラグの値を流用すると、このモードでは実態と逆の値を報告してしまいます。どちらのモードの呼び出し側も、このフィールドの使い方は同じです — `AuthRequired` が `true` のときだけ資格情報を付ける。

**なぜ HMAC-SHA1 であって新しいハッシュではないか。** SHA1 の衝突攻撃（SHAttered 等）が破るのは、攻撃者が両方の入力を選べる場合の単純なダイジェストとしての利用であり、HMAC-SHA1 には引き継がれません。HMAC の安全性は、衝突発見攻撃が与えない別の性質（PRF/MAC 偽造への耐性）に帰着し、ここでの challenge は応答する側ではなく検証する呼び出し側が生成します。SHA1 は、この用途でエンジン自身の `FSHA1`（`Misc/SecureHash.h`）が公開している唯一のハッシュでもあります — 新しい依存関係を追加せずに使えるより新しいハッシュのエンジン実装は存在しませんでした。

このルートは、上記の「他の全ての HTTP ルートが Bearer トークンを要求する」原則の**唯一の例外**です。これは意図的なもので、呼び出し側がポートに資格情報を渡すかどうかを決める**前に**その正当性を確かめられるようにするのが目的だからです。秘密値そのものは決して返さず、そこから計算した値のみを返します。他の GET・POST のいずれも、サブパスも受け付けません — `/uaip/instance-proof/anything` へのリクエストや、この完全一致パスへの `POST` は、この除外に届く前に拒否されます。

---

## 認可

UAIP は各コマンドに対して 3 つの独立した認可層を実行します：

```mermaid
flowchart TB
    Req([CommandRequest])
    L1[Layer 1:<br/>DeniedCommands に含まれる?]
    L2[Layer 2:<br/>セッションが必要 Capability を持つ?]
    L3[Layer 3:<br/>SafetyPolicy フラグが許可?]
    OK([実行])

    Req --> L1
    L1 -- ブロック --> X1([PolicyViolation])
    L1 -- pass --> L2
    L2 -- 不足 --> X2([CapabilityNotAvailable])
    L2 -- あり --> L3
    L3 -- 拒否 --> X3([PolicyViolation])
    L3 -- 許可 --> OK
```

### Layer 1 — Capability セット

各コマンドは必要な Capability を宣言しています（`BlueprintEdit`・`RuntimePIEControl` など）。何を呼べるかは、セッションが持つ Capability セットで決まります。DefaultAllow の Capability は自動で付与されますが、DefaultDenied の Capability を使うには `Config/DefaultUAIP.ini` に `+AllowedCapabilities=<名前>` を明示的に追加する必要があります。

### Layer 2 — SafetyPolicy 真偽フラグ

プロセス全体のキルスイッチ：

| フラグ | 効果 |
|---|---|
| `ReadOnly=True` | 変更コマンドを拒否（`IsReadOnly=false` ハンドラ）。`ShutdownEditor` / `RestartEditor` のみ例外 — [Safety & Capabilities](safety.md#readonly-とエディタライフサイクルコマンド) を参照 |
| `DisableSave=True` | プロジェクトのファイルをディスクに書く UAIP のコマンドを拒否します。対象外の書き込みもあります（[詳細](safety.md#disablesave-と削除移動リネームのコマンド)） |
| `AllowLogDump=False` | `DumpOutputLog` / `DumpMessageLog` を拒否 |
| `AllowContextMenuMutation=False` | `InvokeContextMenuAction` を拒否 |
| `AllowKeyboardInput=False` | `PressKey` を拒否 |
| `AllowKeyboardModifierInput=False` | `PressKey` 内の修飾キーを拒否 |
| `AllowPasswordFieldWrite=False` | `FillForm` のパスワードフィールド書き込みを拒否 |
| `AllowInputModeBypass=False` | 入力注入の `BypassInputMode=true` を拒否 |
| `DisablePIEStart=True` | PIE 起動を拒否 |

これらは意図的にプロセス全体に適用されるスコープで、AI が Runtime で変更することはできません。変更できるのはオペレーターだけです（ini を編集してエディタを再起動するか、`AllowCapabilityReload=True` を設定している場合は `UAIP.Core.ReloadCapabilities` を呼ぶ）。

### Layer 3 — ルート opt-in

一部の機能はエディタ起動時の CLI フラグが必要：

| 機能 | フラグ |
|---|---|
| HTTP transport | `-uaip-http-enable` |
| WebSocket transport | `-uaip-ws-enable` |
| MCP transport | `-uaip-mcp-enable` |
| シナリオルート | `-uaip-enable-scenario` |

フラグを指定しない場合、対応するコードパス自体が登録されません（「登録されているが拒否される」のではなく、そもそも存在しない状態になります）。デモバイナリでは HTTP / WS / CLI のフラグはサイレントに無視されます。

完全なリファレンスや ini の例は [Safety & Capabilities](safety.md) を参照してください。

---

## 運用上のセキュリティ注意点

不具合と誤解されやすい挙動、あるいは影響範囲に気付かないまま選んでしまいがちな設定をまとめます。特に「既に起動しているエディタへ後から接続する」ワークフローで重要です — [MCP Bridge → ゲストモード接続](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/usage.md#ゲストモード接続) を参照してください。

### 自動起動の設定はチーム共有であり、個人単位ではない

`[UAIP.Transport].AutoStartMCP`（[設定リファレンス](config.md#uaiptransport--通常起動のエディタで-mcp-transport-を自動起動する) を参照）は `Config/DefaultUAIP.ini` に置かれ、バージョン管理対象です。エディタにはこれに対する per-user のオーバーライド層がありません — ランタイムオーバーライド機構はパッケージビルド（エディタではないビルド）にしか適用されません（[設定リファレンス → ランタイムオーバーライド機構](config.md#ランタイムオーバーライド機構パッケージビルド) を参照）。`AutoStartMCP=True` がコミットされると、**そのプロジェクトを開く全開発者が、通常の起動のたびに接続を受け付ける MCP エンドポイントを持つ**ことになります。個人単位で打ち消す仕組みはなく、ローカルで ini を編集してコミットしないという運用でしか回避できません。共有 ini でこれを有効化することは、個人の利便設定ではなくチーム全体の判断として扱ってください。

### モーダルダイアログの裏でコマンドが順番待ちになることがある

`-unattended` を付けずに起動したエディタ（人間が普段どおり操作する、通常起動のエディタ。MCP Bridge が自分で起動するエディタとは異なる）でも、UAIP コマンドはゲームスレッド上で実行されます。モーダルダイアログが表示されている間（「保存しますか？」やアセット検証の警告など）は、`[UAIP.CommandPump]` で設定された小さな allowlist（既定では `UAIP.Core.HealthCheck` と `UAIP.Core.QueryCapabilities` のみ）だけが応答します。それ以外は**拒否されるのではなく、ダイアログが閉じるまで順番待ちのまま保留**されます。これは意図した動作です — 人間が判断の途中にあるとき、UAIP はエディタの状態を変更しません。ただし呼び出し側からは、これはハングと見分けがつきません。人間が操作しているエディタに対する呼び出しが予想外に遅い場合は、故障を疑う前にダイアログが開いていないか確認してください。また、十分長く保留されると、エディタ自体は正常でも呼び出し側でタイムアウトになることがあります。

### ゲスト接続には制限付きの役割を割り当てる

「ゲスト」接続 — 自分でエディタを起動する代わりに、既に起動しているエディタへアタッチするよう設定された接続（`attach_only`。[MCP Bridge → ゲストモード接続](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/usage.md#ゲストモード接続) を参照） — は、そのセッションが本来持つはずの Capability をそのまま引き継ぎます。プロジェクトに [`[UAIP.Roles]`](safety.md#役割layer-15) が 1 つも定義されていない場合、人間のエディタへアタッチしたゲストは、DefaultAllow の Capability を含め、一次接続と同じことを何でも実行できます — このページの他の箇所で説明している「同じマシンは信頼する」という前提が、そのままそのエディタが開いている間ずっと延長される形です。少なくとも 1 つの制限付き役割（読み取り専用のレビュー用役割などが妥当な出発点です）を定義し、他人が起動しているエディタへ向ける前に、ゲスト側の Bridge をその役割で認証するよう設定してください。役割を割り当てていない場合、エディタ側からは、ある接続がゲストかどうかを見分ける手段がありません。

---

## 推奨セキュリティプロファイル

### 「Read-only レビュー」 — 信頼できない PR の AI レビュー用

```ini
[UAIP.SafetyPolicy]
ReadOnly=True
DisableSave=True
AllowLogDump=True
DisablePIEStart=False
```

AI は観測やキャプチャはできますが、何も編集できない構成です。新しくチェックアウトしたブランチを LLM に PR レビューさせたいときに有用です。なおエディタの終了・再起動は依然として可能です。これも塞ぎたい場合は `UAIP.Editor.Workspace.ShutdownEditor` と `UAIP.Editor.Workspace.RestartEditor` を `+DeniedCommands` に追加してください。

### 「サンドボックスプレイテスト」 — AI 駆動テスト自動化（エディタ編集なし）

```ini
[UAIP.SafetyPolicy]
ReadOnly=False
DisableSave=True
AllowLogDump=True

+AllowedCapabilities=RuntimePIEControl
+AllowedCapabilities=RuntimeActorEdit
+AllowedCapabilities=RuntimeConsoleCommandExecute
+AllowedCapabilities=RuntimeInputInject
```

PIE 制御・Runtime 入力・アサートは使えますが、エディタの編集とディスク書き込みは禁止される構成です。

### 「フル編集」 — エディタ編集を含む AI ペアプロ用

```ini
[UAIP.SafetyPolicy]
ReadOnly=False
AllowLogDump=True
AllowContextMenuMutation=True
AllowKeyboardInput=True
AllowKeyboardModifierInput=True
AllowCapabilityReload=True

; 実際に必要な編集 Capability のみ列挙すること
+AllowedCapabilities=BlueprintEdit
+AllowedCapabilities=BlueprintGraphEdit
+AllowedCapabilities=BlueprintVariableEdit
+AllowedCapabilities=PropertyEdit
+AllowedCapabilities=AssetDelete
+AllowedCapabilities=ActorEdit
; エディタの UI を操作するコマンド（ClickWidget・InputText・FillForm など）に必要。任意の処理の実行を許す
+AllowedCapabilities=EditorUIAutomationExecute
; …ワークフローに応じて追加
```

`+AllowedCapabilities` の付与は慎重に行ってください。1 つ追加するごとに、AI が確認なしで実行できる操作カテゴリが 1 つ増えることになります。

---

## Artifact のストレージ

Artifact は `<プロジェクト>/Saved/UAIP/<SessionId>/` 配下に書き出されます。デフォルトではパスの制約はなく、ハンドラは `Saved/UAIP/` 配下のどこにでも書き込めます。サンドボックスのルートを強制したい場合は次のように設定します：

```ini
[UAIP.SafetyPolicy]
AllowedArtifactDirectory=Saved/UAIP/
```

このルートからはずれるパスは `NotAllowed` として拒否されます。デフォルト値はすでに `Saved/UAIP/` になっているので、明示的な設定が必要になるのは、より厳しいサブパス（例：CI ジョブごと）を指定したいときです。

Artifact はディスク上では暗号化されません。`DumpWorldState` などでダンプされた機密データは、ファイルシステムにアクセスできるユーザーなら誰でも読めてしまいます。問題になる環境では、`Saved/UAIP/` の OS レベルの権限を制限してください。

---

## 監査ログ

各コマンドは UE の出力ログに構造化されたログ行を書き出します。`DumpOutputLog` と組み合わせると、次のような事後監査用のトレイルが得られます：

- コマンド名と SessionId
- ErrorCode（失敗時）
- 生成された ArtifactId
- 実行にかかったウォールクロック時間

CI で使う場合は、UE の出力をファイルにリダイレクトし、テスト Artifact と一緒にアーカイブしておくことをおすすめします。

v1.0 時点ではコマンド専用の監査ログファイルは用意していません。必要であれば機能リクエストをお寄せください。

---

## 脆弱性報告

セキュリティ問題については、**公開 GitHub Issue を立てないでください**。代わりに `naotsunworks@gmail.com` 宛にメールで、次の情報を添えてご連絡ください：

- UE バージョンと UAIP バージョン（`UAIP.Core.GetSystemInfo`）
- 脆弱性の内容と再現手順
- ループバック以外のオリジンから悪用できるか（最優先）／ローカルでのコード実行が前提か（優先度は下がりますがトラッキングします）

本リポジトリは個人開発のため対応時間は確約できませんが、受領後、可能な範囲で随時開示の段取りをご相談します。
