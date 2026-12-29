**[English](../en/config.md)** | [概要に戻る](overview.md)

# 設定リファレンス

このページは SafetyPolicy / Capability 以外の UAIP 設定項目を列挙します。
SafetyPolicy と Capability については [Safety & Capabilities](safety.md) を参照してください。

---

## 設定の読み込み元

UAIP は以下 4 つの場所から設定を読み込み、優先度順にマージします（後勝ち）：

| 優先度 | 読み込み元 | スコープ | 反映 |
|---|---|---|---|
| 1 | `Plugins/UnrealAIIntegrationPlatform/Config/DefaultUAIP.ini` | プラグイン同梱のデフォルト | エディタ再起動 |
| 2 | `<Project>/Config/DefaultUAIP.ini` | プロジェクト単位のオーバーライド（バージョン管理対象） | エディタ再起動 |
| 3 | `<Project>/Saved/UAIP/UAIPOverride.ini` | **パッケージビルド専用** — 初回起動時に自動生成されるユーザー編集可能オーバーライド | エディタ再起動 |
| 4 | CLI 起動フラグ（`-uaip-*`） | プロセス単位の一時設定 | エディタ再起動 |

Shipping 以外のビルドでは、エンジン標準の `-ini:UAIP:[<セクション>]:<キー>=<値>` 起動引数で、上記の ini のどのキーも、そのプロセスに限って上書きできます。専用の CLI フラグが無いキーも同じです。これはエディタを起動する人が選ぶ手段です。MCP Bridge は、エージェントが渡す起動引数（`EditorExtraArgs`）の `-ini:UAIP:` を拒否するので、エージェントがこれで設定を変えることはできません（`allow_reload_uaip_ini_override` を `true` にして Bridge を起動した場合を除く）。

`AllowedCapabilities` / `DeniedCapabilities` は `UAIP.Core.ReloadCapabilities` コマンドで再起動なしに反映できます（[Safety & Capabilities](safety.md#defaultdenied-capability-を有効にする) を参照）。それ以外のキーはエディタ再起動が必要です。ただし `[UAIP.SaveGame]` はコマンドの実行のたびに読まれ（[`[UAIP.SaveGame]`](#uaipsavegame--セーブスロットのコマンド) を参照）、`[UAIP.Build]` はビルド設定で、反映には再ビルドが要り、読まれるのはプロジェクトの `Config/DefaultUAIP.ini` だけです（[`[UAIP.Build]`](#uaipbuild--テスト専用の型をビルドに含めるか) を参照）。`[UAIP.TestSupport]` は UAIP の自動テストの開始のたびに読まれ、ini を読み直すと次のテストから変更が効きます（[`[UAIP.TestSupport]`](#uaiptestsupport--テストが残した一時-blueprint-を片付ける) を参照）。

> MCP Bridge（インストール後は `Plugins/UAIPMCPBridge/`）には独自の設定レイヤー（`config.json` + 環境変数）があります。Bridge はプラグイン本体とは別配布です — 下の [MCP Bridge `config.json`](#mcp-bridge-configjson) を参照。

---

## ini セクション（SafetyPolicy 以外）

すべて `Config/DefaultUAIP.ini` の `[UAIP.*]` ヘッダ配下に置きます。各キーは opt-in 形式で、コメントアウトされたキーは下表の組み込みデフォルト値が使われます。

### `[UAIP.CommandNotification]` — エディタのトースト通知

コマンド実行ごとに Slate のトースト通知を表示します。開発・ライブデモ用途を想定しており、**CI / 自動化では無効化** してください（トーストがスクリーンショットや録画に映り込みます）。

| キー | 型 | デフォルト | 範囲 | 説明 |
|---|---|---|---|---|
| `Enabled` | bool | `False` | — | トースト通知のマスタースイッチ |
| `DurationSeconds` | float | `4.0` | `[1.0, 30.0]` | 各トーストの表示秒数。失敗トーストは +2.0 秒追加 |
| `MaxConcurrentNotifications` | int32 | `5` | `[1, 20]` | 同時表示数の上限 |
| `ThrottleWindowSeconds` | float | `2.0` | `[0.1, 60.0]` | 同一コマンドの集約ウィンドウ |

専用の CLI フラグはありません。Shipping 以外のビルドでは、エンジン標準の `-ini:` 引数で上書きできます（[設定の読み込み元](#設定の読み込み元) 参照）。

### `[UAIP.CommandPump]` — モーダル表示中のコマンド実行（既定で無効）

エディタがモーダルダイアログを表示している間、UAIP は通常いっさい応答できません。コマンドはティッカーのコールバック内で実行されており、モーダルはそのティッカーごとゲームスレッドを止めてしまうためです。AI 側からは「エディタが固まった」ようにしか見えません。

この機能を有効にすると、コマンドの実行を受付とは別のタイミング（フレーム終端）へ移し、モーダル表示中でも **状態を読むだけの安全なコマンド** に応答を返せるようになります。エディタを変更するコマンドは失敗せずに順番待ちへ入り、モーダルが閉じた後に実行されます。

> **既定は無効です。** 有効化するとすべてのコマンドの実行タイミングが変わるため、段階的に確認したうえで判断してください。コマンドライン実行（commandlet）では、フレーム終端が回らない構成があるため自動的に無効になります。

| キー | 型 | デフォルト | 説明 |
|---|---|---|---|
| `StarvedTickAllowList` | string | `UAIP.Core.HealthCheck,UAIP.Core.QueryCapabilities` | モーダル表示中に実行してよいコマンドの完全修飾名（カンマ区切り）。コマンドポンプの有効・無効によらず読まれます。ポンプが無効（既定）のとき、ここに無い状態を変えるコマンドは**その場で `NotAllowed` で断られ**、モーダルが閉じてから送り直す必要があります（`HandleDialogsOpenedByWrites` が既定の `false` のとき、書き込みが開いたダイアログにはこの扱いは当たりません。他のセッションの要求は、そのダイアログが閉じるまで待ちます）。読み取り専用のコマンドは、ここに無くても実行されます。ポンプが有効のときは、ここに無いコマンドは**拒否されず、モーダルが閉じるまで順番待ちのまま**になります |

`StarvedTickAllowList` を既定の 2 件に絞っているのは、モーダルが開いている最中は「他の処理の途中」だからです。`ListCommands` / `DescribeCommand` は読み取り専用ですが、登録済みの全ハンドラへ問い合わせるため、あらゆるドメインのコードをこの状況で動かすことになります。そのため既定には含めていません。これはコマンドポンプが有効なときの話です。ポンプが無効なとき、このリストが止めるのは状態を変えるコマンドだけなので、この 2 つのような読み取り専用のコマンドはモーダル表示中でも実行されます。

対応する CLI フラグ：`-uaip-command-pump-starved-tick-allow-list=...`

書き込みが開いたダイアログに AI が答えられるようにするには（[書き込みが開いたモーダルダイアログ](commands.md#書き込みが開いたモーダルダイアログ)を参照）、`UAIP.Editor.UIAutomation.AcceptDialog`、`UAIP.Editor.UIAutomation.CancelDialog`、またはその両方をこの一覧に足します（例：`StarvedTickAllowList=UAIP.Core.HealthCheck,UAIP.Core.QueryCapabilities,UAIP.Editor.UIAutomation.AcceptDialog,UAIP.Editor.UIAutomation.CancelDialog`）。既定の項目は残し、エディタを再起動し、起動ログの 1 行で確かめてください。これは `[UAIP.ModalDialog] HandleDialogsOpenedByWrites` を `true` にしたときのための設定です。既定の `false` では、ダイアログを開いた書き込みに早期の応答が返らないので、その呼び出し側はダイアログのことを知らされません。答えるのは人か、`EditorCrossSessionDialogControl` を持つ別のセッションです（[Safety & Capabilities](safety.md#別のセッションのモーダルダイアログへの回答)を参照）。このとき他のセッションの要求は、上の説明のように断られるのではなく、ダイアログが閉じるまで待ちます。注意が 3 つあります。

- **`ShutdownEditor` と `RestartEditor` は一覧に載せないでください。** エディタは要求を受け付けますが、ダイアログが閉じるまで終了せず、ブリッジも回復できなくなります。
- **`CancelDialog` だけでは、中止のみを許せません。** 一覧はコマンド単位で、`ButtonLabel` を指定すれば `Continue` を含む任意のボタンを押せます。
- `GetActiveDialog` と `HealthCheck` は、ダイアログが開いている間は常に通り、一覧への記載は要りません。[`[UAIP.ModalDialog]`](#uaipmodaldialog--応答のないダイアログの打ち切り既定で無効) の `HandleDialogsOpenedByWrites` が `true` のとき、`AcceptDialog` も `CancelDialog` も一覧に無いと、Material の Apply と `Undo` / `Redo` の確認は、表示されず中止を選んだ扱いになります。既定の `false` では、一覧はこれに影響しません。Material の Apply の確認は常に表示せずに中止され、`Undo` / `Redo` の確認は常に表示されます。

答えるには付与も必要です。`AcceptDialog` と `CancelDialog` は `EditorUIAutomationControl` に加えて `EditorUIAutomationExecute`（DefaultDenied）が必要なので、`[UAIP.SafetyPolicy]` に `+AllowedCapabilities=EditorUIAutomationExecute` も追加してください。付与すると任意の処理の実行を許可することになり、ロールで外していないすべてのセッションに届きます（[Safety & Capabilities](safety.md#エディタ操作) を参照）。付与が無いと、答えるコマンドは一覧に載っていても答えられず、エディタは起動時にそのコマンドの名前を挙げた警告をログに出します。ダイアログを人に任せるなら、2 つのコマンドをこの一覧から外してください。2 つのコマンドを一覧に載せたまま 1.3.1 へ更新し、答えさせ続けるなら、付与の行はプラグインを差し替えた後、最初にエディタを起動する前に追加してください。付与の無いまま開いたダイアログには答えられず、開いた後に ini を直しても `ReloadCapabilities` を呼んでも間に合いません。

モーダルダイアログの中から開いたメニューを閉じるには、このリストに `UAIP.Editor.UIAutomation.DismissMenus` を足し（例：`StarvedTickAllowList=UAIP.Core.HealthCheck,UAIP.Core.QueryCapabilities,UAIP.Editor.UIAutomation.DismissMenus`。このキーは既定値を置き換えるので、既定のエントリも値に残してください）、エディタを再起動します。コマンドポンプの有効化は不要です。足さないと、`DismissMenus` はダイアログが開いている間は断られます（ポンプが有効なら、ダイアログが閉じるまでキューで待ちます）。足すことを想定しているのはこの UI コマンドだけです。変えるのは Slate のメニュースタックの状態だけだからです。

実効値は起動時に解決され、Output Log に 1 行だけ記録されます（`Starved tick allowlist: ...`）。ini に書いたのに効いていない場合や、書式を誤って無視されたエントリがある場合は、**起動直後のログで確認できます**。CVar `uaip.Command.StarvedTickAllowList` は実効値ではない点に注意してください — ini とコマンドラインは CVar を書き換えず、CVar に設定した値は無視されます（下の表を参照）。

#### コンソール変数

| CVar | デフォルト | 実行中の変更 | 説明 |
|---|---|---|---|
| `uaip.Command.PumpedExecution` | `0` | 可能 | この機能のマスタースイッチ。`1` で有効 |
| `uaip.Command.MaxQueuedCommands` | `32` | 可能 | 順番待ちできるコマンド数の上限。超過分は `TooManyRequests` で断られます（実行されていないので再送は安全）。1 セッションあたりの上限はこの値から導出されます |
| `uaip.Command.MaxCommandsPerDrain` | `8` | 可能 | 1 フレームで実行する最大コマンド数 |
| `uaip.Command.StarvedTickAllowList` | 上表のとおり | **不可** | リストを設定する手段ではありません。ini またはコマンドラインから設定します |

⚠️ CVar `uaip.Command.StarvedTickAllowList` は、どの経路（コンソール、デバイスプロファイル、cvars の ini、ini の上書き）からも、リストを設定しなくなりました。リストは、組み込みの既定値、`[UAIP.CommandPump] StarvedTickAllowList`、`-uaip-command-pump-starved-tick-allow-list=` からだけ決まります。起動時にリストを解決する前にこの変数が設定されていたときは、正しい場所を案内する Warning を 1 回ログに出します。その後に設定した値には Warning は出ませんが、効果もありません。この変数を読むと、設定された値が返りますが、それは実効のリストではありません。`allow_reload_uaip_ini_override` を `true` にして起動した Bridge は、リロードが UAIP 自身の ini を書けるので、`-ini:UAIP:` からリストを変えることは引き続きできます。

コンソールからリストを設定できないのは、コンソールがまさにこの制限で守ろうとしている経路から到達できるためです。実行中に広げられる防御は防御になりません。

### `[UAIP.EditorLayout]` — 描画しないエディタで保存済みのレイアウトを守る（既定で無効）

UE 5.8 未満の描画しないエディタ（`-NullRHI` などで起動し、`-RenderOffScreen` を付けていないもの）では、`OpenAsset` と `FocusEditorTab` は、アセットエディタの保存済みのレイアウトが別ウィンドウに置いたパネルを閉じて、エディタを開きます（[別ウィンドウが理由で断られるとき](commands.md#別ウィンドウが理由で断られるとき)を参照）。閉じたパネルは、その種類のアセットエディタの保存済みのレイアウトから消えます。保存済みのレイアウトは、全プロジェクト・全エンジンバージョンで共有する利用者のファイルなので、CI で動かすエディタが、人が描画するエディタで使うレイアウトを変えることがあります。この設定はそれを守ります。

| キー | 型 | デフォルト | 説明 |
|---|---|---|---|
| `SuppressLayoutSaveWhenHeadless` | bool | `False` | `True` にすると、UE 5.8 未満で描画せずに動いている間、エディタはレイアウトを保存しません。`OpenAsset` と `FocusEditorTab` は、パネルを閉じる代わりに `NotAllowed`（`Reason: Headless`）で断るので、保存済みのレイアウトがパネルを別ウィンドウに置いているアセットは開けなくなります。UE 5.8 以降、描画するエディタ、`-RenderOffScreen` 付きでは効果がありません |

- 値は起動時に 1 回だけ読まれるので、変更にはエディタの再起動が必要です。値を変えるコマンドはありません。`True` / `False` として読めない値（綴りの誤りなど）は `False` として扱い、起動時のログに警告を出します。
- 該当するエディタで `True` のときは、起動時のログに、レイアウトを保存しない旨が 1 行出ます。設定が効いていることはこれで確かめられます。
- エンジンは、レイアウトの保存を自分で有効に戻すことがあります（終了を取り消したときなど）。UAIP は、別ウィンドウを確かめるコマンドの始めと、`RestartEditor` が取り消されたときに、止め直します。それ以外の経路で戻った直後は、次にそのようなコマンドを呼ぶまでの間に保存されることがあります。
- 専用の起動フラグはありませんが、Shipping 以外のビルドではエンジン標準の `-ini:` 引数で上書きできます（例: `-ini:UAIP:[UAIP.EditorLayout]:SuppressLayoutSaveWhenHeadless=True`）。

```ini
[UAIP.EditorLayout]
SuppressLayoutSaveWhenHeadless=True
```

### `[UAIP.ModalDialog]` — 応答のないダイアログの打ち切り（既定で無効）

モーダルダイアログが開いたまま誰も答えないと、それを開いたコマンドは止まったままになります。この設定は、そのようなダイアログを、一定時間後にエディタ自身が閉じるようにします。無人の環境向けです。書き込みが開いたダイアログが開いている間に呼び出し側へどう答えるかは、同じセクションの `HandleDialogsOpenedByWrites` で決まります。

| キー | 型 | デフォルト | 説明 |
|---|---|---|---|
| `HandleDialogsOpenedByWrites` | boolean | `false` | 書き込みコマンドが、自分で開いたモーダルダイアログ（確認や保存の問い合わせなど）で待っているときの扱い。**`false` は 1.2.0 の扱いのままです。** どの経路（HTTP・MCP・WebSocket・CLI・シナリオ）でも、ダイアログは表示されたままになり、呼び出し側は最終結果を待ちます。他のセッションの要求は、ダイアログが閉じるまで待ってから実行されます。ただし `HealthCheck`、`GetActiveDialog`、`ShutdownEditor`、ダイアログに答えるコマンドは、開いている間も応答します。Material の書き込みの中で Material エディタの Apply が出す確認は、1.2.0 では出なかったもので、どの経路でも表示せずに中止されます。書き込みは成功し、`Result.EditorSync` は `Applied: false` と `ApplyDeferredReason: ApplyCanceled` を返します。`Undo` / `Redo` の後に出る確認は、1.2.0 と同じく表示され、答えが来るまで開いたままです。**`true` は 1.3.0 で加わった扱いを有効にします。** HTTP と MCP は最終結果を待たずに `ModalDialogPending` を即座に返し、最終結果は後で `GetActiveDialog` で読みます。ダイアログに答えられない経路では、ダイアログは中止されます。開いている間、他のセッションの要求は断られます（[書き込みが開いたモーダルダイアログ](commands.md#書き込みが開いたモーダルダイアログ)を参照）。**`true` は、AI がこれらのダイアログにコマンド（`AcceptDialog` / `CancelDialog`）で答えることを前提にした設定です。** どちらも下の一覧に無いと `CanAnswer` は `false` のままなので、Material の Apply と `Undo` / `Redo` の確認は表示せずに中止され、それ以外のダイアログは人の答えを待ちます。エディタの外から答えるには、どちらの値でも、答えるコマンドを [`[UAIP.CommandPump]`](#uaipcommandpump--モーダル表示中のコマンド実行既定で無効) の `StarvedTickAllowList` に載せる必要があります。起動時に 1 回だけ読まれるので、変更後はエディタを再起動してください |
| `UnansweredTimeoutSeconds` | number | 未設定（無効） | モーダルダイアログが入力無しのまま過ごせる秒数。過ぎるとエディタがダイアログを閉じます。指定できるのは **5〜3600** です。範囲外の値は警告をログに出し、無効のままになります。**無効にするならキーを書かないでください。** `UnansweredTimeoutSeconds=0` も範囲外なので、警告が出るだけです。起動時に 1 回だけ読まれるので、変更後はエディタを再起動してください |

- `UnansweredTimeoutSeconds` は `HandleDialogsOpenedByWrites` とは独立しています。同じセクションから読まれ、どちらの値でも効きます。
- **書き込みが待っている間のエディタの応答の時間切れ（`HandleDialogsOpenedByWrites` が `false` のとき）。** HTTP と MCP では、書き込みが自分のダイアログで待っている間、その要求に対するエディタ自身の時間切れ（120 秒、または呼び出しの `TimeoutSeconds`）は止まります。そのダイアログの後ろで待っている他のセッションの要求の時間切れも止まります。ダイアログが閉じると、時間切れは残りの時間ではなく、元の長さで数え直されます。進捗バーの表示中に開いたダイアログは、こうして追われません。時間切れは進み続け、ダイアログが開いたまま書き込みも続いているのに、要求が `Timeout` で終わることがあります。
- **ダイアログに誰も答えない環境では。** `HandleDialogsOpenedByWrites` が `false` のとき、呼び出し側にはダイアログが閉じるまで何も返らず、エディタの外での待ち時間は止まりません。エディタの中で書き込みが待ち続けていても、MCP ブリッジは `command_timeout_seconds`（既定 180 秒、または呼び出しの `TimeoutSeconds`。[MCP Bridge `config.json`](#mcp-bridge-configjson) を参照）で待つのをやめます。誰もダイアログに答えない環境では、`HandleDialogsOpenedByWrites` を有効にして AI にコマンドで答えさせるか、`UnansweredTimeoutSeconds` をその待ち時間より短く設定して、書き込みの最終結果が呼び出し側に届くようにしてください。
- 時間は、ダイアログが開いた時刻と最後の入力の遅い方から数えます。マウスやキーの入力、UAIP が注入する入力（クリックなど）で数え直されます。AI の読み取りコマンドでは数え直されません。そのため、人が操作せずに読んでいるだけでも打ち切られます。
- コマンドの実行中に開いたダイアログと、`ClickWidget` が開いたダイアログが対象です。経路と `CanAnswer` は問いません。
- エディタはダイアログを自分で閉じ、ボタンは押しません。**閉じた後の結果はダイアログの種類で決まるので、書き込みが中止になることも続行することもあります。** ボタンに結び付いた処理は走りません。書き込みの結果に `DialogAutoClosed` が加わり、`GetActiveDialog` の `PendingCommand.Response.Result` で読めます。`ClickWidget` が開いたダイアログには結果を載せる応答が無いので、ログに残るだけで、`DialogOpen` が偽になります。
- 閉じるボタンの無いダイアログは閉じずに残り、`GetActiveDialog` の `Dialog.AutoCloseFailed` とログに出ます。試すのは 1 つのダイアログにつき 1 回だけです。
- コマンドに結び付かないダイアログ（コマンドの実行の外や、非同期の処理の途中で開いたもの）は対象外です。

### `[UAIP.UIAutomation]` — 書き込み系コマンドのガード（既定で無効）

`UAIP.Editor.UIAutomation` のクリック・ホバー・キー入力のコマンドは、ドラッグ中や、対象が開いているモーダルウィンドウ・メニューの外にあるときに拒否されます。`InputText`・`FillForm`・`SetCheckboxState`・`SetComboSelection` は、ここで有効にしない限り、その判定を通りません。

| キー | 型 | デフォルト | 説明 |
|---|---|---|---|
| `GuardWriteCommands` | bool | `False` | `True` にすると、この 4 つのコマンドも、要求を受け付けるときに 1 回、クリックと同じ判定を受けます。ドラッグ中や、対象が開いているモーダルウィンドウ・メニューの外にあるときは、`PolicyViolation`（と `Result.GuardDiagnostics`）で拒否されます。`FillForm` は全か無かで、どれか 1 つの欄の対象が拒否されたら何も書き込まず、`Result.RejectedFieldName` に最初に拒否された欄の `WidgetRef` が入ります。`SetComboSelection` は 1 回だけ判定し、項目のクリックでは判定し直しません |

値は起動時に一度だけ読まれるため、変更にはエディタの再起動が必要です。読まれるのは `DefaultUAIP.ini` だけで、真偽値として読めない値は無視されて既定のままになります。専用の起動フラグはありませんが、Shipping 以外のビルドではエンジン標準の `-ini:` 引数で上書きできます（例: `-ini:UAIP:[UAIP.UIAutomation]:GuardWriteCommands=True`）。[UAIP.Editor.UIAutomation](commands.md#uaipeditoruiautomation) を参照してください。


### `[UAIP.Jobs]` — ジョブ型コマンドの 1 フレームあたりの予算

`UAIP.Editor.Assets.StartAssetAudit` はジョブを登録した時点で応答を返し、実際の走査は監査が終わるまでゲームスレッドを占有せず、エディタのフレームの合間で進みます。このキーは、その走査が 1 フレームあたりに使ってよい時間を決めます。

| キー | 型 | デフォルト | 範囲 | 説明 |
|---|---|---|---|---|
| `AuditStepBudgetMs` | float | `10.0` | `[1.0, 100.0]` | 監査ジョブが 1 フレームあたり走査に使ってよいミリ秒数。大きくすると監査は早く終わりますが実行中のエディタは重くなり、小さくするとその逆になります。範囲外の値や数値として読めない値は、起動時に Warning を出したうえで無視され、既定値のまま動作します |

値はモジュール起動時に一度だけ読まれるため、変更はエディタの次回起動時から反映されます。

これは努力目標であり保証ではありません。分割できない処理は予算を超過します — `Preparing` が発行するアセット一覧の取得と、アセット 1 件あたりのディスクサイズ取得がこれに当たります。

専用の CLI フラグはありません。Shipping 以外のビルドでは、エンジン標準の `-ini:` 引数で上書きできます（[設定の読み込み元](#設定の読み込み元) 参照）。

### `[UAIP.Session]` — セッション永続化

セッションメタデータ（ID・コマンドログ・キーバリューのコンテキスト）をディスクに永続化し、エディタ再起動を跨いでセッションを復元する機能の設定。セッションの Capability セットはこの対象に含まれません — そもそもセッション側に保存されるものではなく、プロセス全体の Capability セットと（該当すれば）セッションが束縛された役割から都度計算されます（詳細は [Safety & Capabilities → 役割](safety.md#役割layer-15)）。役割の束縛も再起動を跨いでは残りません — 復元されたセッションは未束縛の状態に戻り、有効な役割の資格情報を運ぶ次のリクエストによって改めて束縛される必要があります。そのため、古いセッションがかつて持っていた役割のまま復活することはありません。

| キー | 型 | デフォルト | 範囲 | 説明 |
|---|---|---|---|---|
| `Enabled` | bool | `True` | — | セッション永続化のマスタースイッチ |
| `SubDirectory` | string | `Sessions` | — | Artifact ルート配下のセッション格納サブディレクトリ |
| `MaxCommandLogEntries` | int32 | `100` | `[1, 10000]` | セッションファイルあたりの最大コマンドログ件数 |
| `SessionLifetimeHours` | float | `24.0` | `[1.0, 8760.0]` | アイドル状態とみなされるまでの時間 |
| `MaxAllowedLifetimeHours` | float | `168.0` | `[1.0, 87600.0]` | 更新を含めたセッション総寿命の上限 |
| `MaxScanFiles` | int32 | `1000` | `[1, 100000]` | 起動時にセッションを復元する際にスキャンする最大ファイル数 |

CLI フラグ：`-uaip-session-enabled=True` / `-uaip-session-sub-directory=...` / `-uaip-session-max-command-log-entries=N` / `-uaip-session-lifetime-hours=N` / `-uaip-session-max-allowed-lifetime-hours=N` / `-uaip-session-max-scan-files=N`

### `[UAIP.Roles]` — 役割による Capability の降格

意図的にここでは詳細を扱いません — 役割は Capability をゲートする仕組み（Layer 1.5）であり安全性に関わる事項のため、完全なリファレンス（ini 書式・セッションが役割へ束縛される仕組み・役割を運べない Transport 向けの opt-in フラグ）は、他の認可レイヤーと合わせて [Safety & Capabilities → 役割](safety.md#役割layer-15) にまとめています。概要だけ述べると、`+Role=(Name="...", DeniedCapabilities=(...))` の行で役割を定義し、`AllowRoleBlindTransports`（ini で設定、専用の CLI フラグなし、既定 `False`）で、役割が 1 つでも定義された後に WS・CLI・FullHTTP を明示的に併用できるようにします。

### `[UAIP.ArtifactGC]` — Artifact 自動 GC

Artifact ルート配下の古い Artifact ファイルを定期的に削除する仕組み。長時間運用で `Saved/UAIP/` が無制限に肥大化するのを防ぎます。

| キー | 型 | デフォルト | 範囲 | 説明 |
|---|---|---|---|---|
| `Enabled` | bool | `True` | — | 定期 GC のマスタースイッチ |
| `MaxAgeHours` | int32 | `24` | `[1, 8760]` | この時間を超えた Artifact が GC 対象 |
| `MaxSessionCount` | int32 | `50` | `[1, 100000]` | セッション数がこれを超えると古い順に削除 |
| `CleanupIntervalSeconds` | float | `3600.0` | `[60.0, 86400.0]` | GC 実行間隔 |

CLI フラグ：`-uaip-gc-enabled=True` / `-uaip-gc-max-age-hours=N` / `-uaip-gc-max-session-count=N` / `-uaip-gc-cleanup-interval-seconds=N`

### `[UAIP.PythonExtension]` — Python コマンド拡張（🧩 `PythonScriptPlugin`）

`@uaip_command` デコレータ付き Python ファイルをスキャンする場所を指定します。このプロバイダは `PythonScriptPlugin` が有効な場合のみ登録されます — エディタがこのディレクトリを起動時に自動スキャンするのは、`PythonExtensionLoad` Capability（既定拒否）が**すでに許可されている場合だけ**です。許可されていなければ、`UAIP.Editor.PythonExtension.ReloadPythonCommands` を呼ぶまで Python コマンドは 1 つも登録されません。[Safety & Capabilities → スクリプト実行](safety.md#スクリプト実行) を参照。

| キー | 型 | デフォルト | 説明 |
|---|---|---|---|
| `CommandsDir` | string | `<Project>/Scripts/UAIPCommands` | Python コマンド定義ファイルを探すディレクトリ。相対パスはプロジェクトルートを基点に解決 |

このキーはまず `Config/DefaultUAIP.ini` から読まれます。そこに無い場合にだけ、移行用のフォールバックとして `Config/DefaultGame.ini` が読まれ、そちらだけにある値は使われますが、`DefaultUAIP.ini` へ移すよう促す Warning が出ます。両方のファイルに値があって食い違う場合は `DefaultUAIP.ini` が優先され、Warning が出ます。実効のディレクトリと読み込み元のファイルは起動時に Output Log へ出力されるので、スキャナが期待した場所を見ていないときはログを確認してください。

専用の CLI フラグはありません。Shipping 以外のビルドでは、エンジン標準の `-ini:` 引数で上書きできます（[設定の読み込み元](#設定の読み込み元) 参照）。

### `[UAIP.Python]` — `RunEditorPythonScript` の既定の打ち切り期限

`RunEditorPythonScript` は、実行が長引いたスクリプトの内部で例外を発生させて中断できます（`AbortAfterSeconds`。[コマンドリファレンス](commands.md) を参照）。このセクションは、呼び出しがこの引数を**省略した**（または `null` を渡した）ときに使われる値を決めます。

| キー | 型 | 既定 | 範囲 | 説明 |
|---|---|---|---|---|
| `DefaultAbortAfterSeconds` | int32 | `0` | `[0, 1800]` | `AbortAfterSeconds` を省略した呼び出しのスクリプトを中断するまでの秒数。`0` で打ち切りなし（このキーが無かったころと同じ挙動）。呼び出し側が呼び出しごとに上書きでき、打ち切りなしで走らせたいときは明示的に `0` を渡します |

値は**モジュール起動時に 1 回だけ**読まれるため、ini を編集したら次回のエディタ起動から反映されます。実効値は起動時に Output Log へ出力されます。範囲外の値や整数として読めない値は、起動時に Warning を出したうえで無視され、キーは既定の `0` のままになります。

**専用の CLI フラグはありません。** 呼び出しごとに引数で上書きできる既定値です。Shipping 以外のビルドでは、エンジン標準の `-ini:` 引数でこの既定値を上書きできます（例: `-ini:UAIP:[UAIP.Python]:DefaultAbortAfterSeconds=60`）。

**打ち切りを付けられないビルド。** 打ち切りはプラグインが対応する Python のバージョン（3.11）でのみ動作します。組み込まれている Python が別のバージョンでこのキーに `1` 以上を設定すると、起動時に Warning が出て、**`AbortAfterSeconds` を省略した呼び出しはすべて `AbilityUnavailable` で断られ**、スクリプトは実行されません。キーを消すか、`AbortAfterSeconds: 0` を明示的に渡せば、打ち切りなしで実行できます。Python 自体が使えない場合は、従来どおり先に `CapabilityNotAvailable` が返り、この Warning は出ません。

### `[UAIP.EditorRestart]` — `RestartEditor` の閉じる期限

`RestartEditor` が要求を受け付けた後（[Commands](commands.md) を参照）、エディタが閉じ始めるまでに使える時間を決めます。

| キー | 型 | デフォルト | 範囲 | 説明 |
|---|---|---|---|---|
| `CloseDeadlineSeconds` | float | `60.0` | `[10.0, 600.0]` | 要求を受け付けてから、エディタが閉じるまでに許す秒数。この時間内に閉じられないと、試行は見送り（`Declined`、理由は `CloseTimedOut`）になり、エディタはそのまま動き続けます |

- 範囲外の値や、数値として読めない値は、Output Log に Warning を出して無視し、既定の `60.0` を使います。
- 人が操作する通常起動では、モーダルダイアログが開いている間は見送らず、閉じた後に期限を判定し直します。再起動そのものは保存確認を出さないので、これが効くのは、エディタが閉じるのを待っている間に他の処理がダイアログを開いた場合だけです。
- 重い保存やシェーダーのコンパイルの直後に再起動することが多く、エディタが閉じ終わる前に見送られる場合は延ばしてください。
- 値はエディタの起動時に読まれるので、変更は次の起動から効きます。

```ini
[UAIP.EditorRestart]
CloseDeadlineSeconds=120.0
```

**専用の CLI フラグはありません。** Shipping 以外のビルドでは、エンジン標準の `-ini:` 引数で上書きできます（例: `-ini:UAIP:[UAIP.EditorRestart]:CloseDeadlineSeconds=120.0`）。

### `[UAIP.SaveGame]` — セーブスロットのコマンド

セーブスロットのコマンド（[`UAIP.Runtime.SaveGame`](commands.md#uaipruntimesavegame)）に関する 2 つの設定です。これらのコマンドに必要な Capability と、それぞれが守るものは [Safety & Capabilities](safety.md#runtime-savegame-スロット) にあります。

| キー | 型 | デフォルト | 範囲 | 説明 |
|---|---|---|---|---|
| `bAllowWritesDuringPIE` | bool | `False` | — | エディタの PIE 中に、スロットを書き換えるコマンドの実行を許すか。PIE 外と、`-game`・パッケージ版では、この設定は影響しません |
| `MaxSaveFileBytes` | int | `67108864`（64 MiB） | `[1048576, 1073741824]`（1 MiB〜1 GiB） | コマンドが読み込む・保存するセーブファイルの最大サイズ（バイト） |

- 範囲外の `MaxSaveFileBytes` や、数値として読めない値は無視され、既定の 64 MiB が使われます。
- **コマンドのたびに反映されます。** どちらのキーも、コマンドを実行するたびに、読み込み済みの設定から読み直すので、エディタの再起動は要りません。ini を編集したら `UAIP.Core.ReloadCapabilities` を呼ぶと読み直されます（ini ファイルをディスクから読み込み直します）。再起動でも反映されます。
- どちらのキーにも専用の CLI フラグはありません。Shipping 以外のビルドでは、エンジン標準の `-ini:` 引数でどちらも上書きできます（例: `-ini:UAIP:[UAIP.SaveGame]:bAllowWritesDuringPIE=True`）。

```ini
[UAIP.SaveGame]
bAllowWritesDuringPIE=False
MaxSaveFileBytes=67108864
```

### `[UAIP.Fab]` — Fab の無料素材の導入

[`InstallFreeListing`](commands.md#uaipeditorfab) の設定と、[下の節](#公式の-fab-ツールのログ設定)の公式の Fab ツールとサインインの設定です。UAIP のコマンドからは変えられません。

| キー | 型 | デフォルト | 範囲 | 説明 |
|---|---|---|---|---|
| `+AcceptedAgreements` | string（1 件 1 行） | なし | — | 規約に事前に同意します。`"<規約の URL>\|<改定日 YYYY-MM-DD>"` の形式で書きます。その規約の無料素材は、改定日確認ダイアログも Windows Hello も表示せずに取り込みます |
| `AgreementConsentDays` | int | `90` | `[0, 3650]` | ユーザーが「Always allow」のいずれかを選んだ後に許可が維持される日数。`0` は無期限。`AcceptedAgreements` には影響しません |
| `+AdditionalDownloadHosts` | string（1 件 1 行） | なし | — | Fab ファイルのダウンロードを許可するホストを追加します。`epicgames.com` と `epicgamescdn.com` の配下は設定不要で許可されています |

- **`AcceptedAgreements` の引用符は外さないでください。** 外すとエンジンが `//` 以降をコメントとして切り捨てるため、Warning を出力して無視されます。
- 追記する前に必ず規約を確認してください。追記した時点で、その文面に同意したものとみなされます。共有 ini に記載するとチーム全員に適用され、エディタに接続したどのエージェントも、その規約の無料素材を確認なしで取り込めるようになります。
- 対応する規約は `https://www.fab.com/eula` と `https://www.unrealengine.com/eula/content` です。それ以外の URL、形式不正または未来の日付、同一規約に対する異なる日付は Warning を出力して無視されます。記載されていない規約では、通常どおり確認ダイアログが表示されます。
- `AgreementConsentDays` を短くすると許可済みの規約の有効期限も短縮されますが、長くしても許可済みの規約の期限は延長されません。
- `AdditionalDownloadHosts` には、小文字の完全なホスト名を書きます。サブドメインは含まれず、ワイルドカード、ポート、パス、IP アドレスは Warning を出力して無視されます。導入が `downloadUrl refused, host <名前>` で失敗し、そのホストを信頼できる場合に追加してください。
- 値はエディタの起動時に読み込まれます。専用の CLI フラグはありません。Shipping 以外のビルドでは、エンジン標準の `-ini:` 引数で上書きできます。

```ini
[UAIP.Fab]
+AcceptedAgreements="https://www.fab.com/eula|2024-10-01"
AgreementConsentDays=30
+AdditionalDownloadHosts=cdn.example.com
```

#### 公式の Fab ツールのログ設定

エンジンの Fab ツールは自分でエディタのログへ書き込み、UAIP はその行を除けません。そのため、機密になりうる文字列がログに残る[公式の Fab ツール](commands.md#公式の-fab-ツール)は、対応するキーを有効にするまで `PolicyViolation` で拒否します。`AllowSignInCodeLogging` は [`UAIP.Editor.Fab.StartSignIn`](commands.md#uaipeditorfab) にも効きます。

| キー | 型 | 既定 | 許可するツールとコマンド | ログに残りうるもの |
|---|---|---|---|---|
| `AllowToolsetRequestLogging` | bool | `False` | `SearchFabListings`、`SearchFabSellers`、`GetFabListingDetails`、`SearchFabMyLibrary` | 検索語と商品の ID |
| `AllowToolsetSignedUrlLogging` | bool | `False` | `InstallFabListing` | ダウンロードが失敗した場合の、数分間有効な署名付きダウンロード URL。商品の ID も残りえます |
| `AllowSignInCodeLogging` | bool | `False` | `FabSignIn`、`UAIP.Editor.Fab.StartSignIn` | サインインの確認用コード |

- Fab のタブからサインインした場合にコードがログに残ることは、`AllowSignInCodeLogging` では防げません。保存済みサインインの復元には、この設定は要りません。
- これらの行は、エージェントが実行できるログ取得コマンドの応答にも含まれます。許容できるかを判断してください。
- 認識できない値は `False` として扱います。変更後はエディタを再起動してください。
- 導入には、既定で拒否される権限も必要です。[公式の Fab ツールでの導入](safety.md#公式の-fab-ツールでの導入)を参照してください。

```ini
[UAIP.Fab]
AllowToolsetRequestLogging=True
AllowToolsetSignedUrlLogging=True
AllowSignInCodeLogging=True
```

### `[UAIP.RuntimeObservation]` — ウィンドウサイズメッセージの記録と HUD 描画統計

`RecordWindowMessages` は、OS が送るウィンドウサイズのメッセージ（`WM_SIZE` / `WM_WINDOWPOSCHANGED` / `WM_NCCALCSIZE`）の短い記録を取るかどうかを決めます。記録するだけでメッセージは消費せず、Slate の通常のウィンドウ（メインウィンドウ、別ウィンドウになったフローティングタブやアセットエディタ、モーダルダイアログ。最大 8 ウィンドウ）はウィンドウごとに直近 64 件、通知トーストやメニューなどそれ以外のウィンドウは全体で直近 64 件を保持し、`DumpEditorState` の `WindowMessageRecording` に出ます（[キャプチャが断られるとき](commands.md#キャプチャが断られるとき) も参照）。最小化から復元したあとにウィンドウが古い大きさで描かれ続ける原因を調べるためのものです。何かを許可するものではなく、どのコマンドの権限も変えません。`False` にするとハンドラーは登録されず、`RecordingStatus` は `Disabled` になります。

`DumpHUDState`（[`UAIP.Runtime.Observation`](commands.md#uaipruntimeobservation)）がゲームビューポートの Canvas の描画バッチ統計を添えるのは、`EnableHUDCanvasStats` をオンにしたときだけです。何かを許可するものではなく、どのコマンドの権限も変えません。オフの間は、結果が有効にする方法を示します。[安全性と Capability](safety.md#runtime-ゲームビューポートの-ui) も参照してください。

| キー | 型 | 既定 | 説明 |
|---|---|---|---|
| `RecordWindowMessages` | bool | `True` | ウィンドウサイズメッセージの記録を取るかどうか |
| `EnableHUDCanvasStats` | bool | `False` | HUD の Canvas 統計を記録し、`DumpHUDState` の結果へ添えるかどうか |

- どちらの値も起動時に 1 回だけ読まれるので、変更はエディタまたはゲームの再起動後に効きます。
- 起動引数はありません。

```ini
[UAIP.RuntimeObservation]
RecordWindowMessages=False
EnableHUDCanvasStats=True
```

**専用の CLI フラグはありません。** Shipping 以外のビルドではエンジン標準の `-ini:` 引数で上書きできます（例: `-ini:UAIP:[UAIP.RuntimeObservation]:RecordWindowMessages=False`）。

### `[UAIP.Sequencer]` — 再コンパイルの後も Sequencer の Control Rig のバインドを保つ

旧形式（Blueprint 形式）の Control Rig Blueprint を再コンパイルすると、エンジンは rig のインスタンスをすべて新しいものに置き換えます。Sequencer の Control Rig トラックが使っている rig の新しいインスタンスには、動かすメッシュへのバインドが引き継がれないので、その後にシーケンスを閉じるとエディタが落ちます。再コンパイルが UAIP のコマンド（`AddVariable` や `CompileControlRig` など rig を編集するもの）から始まっても、エディタの Compile ボタンから始まっても同じです。`CarryControlRigBindingOnRecompile` がオンのとき、UAIP は置き換えられた rig のバインドを新しい rig へ渡します。対象は Control Rig トラックが持つ rig のうち、自分のバインドを持たないものだけです。ランタイムアセット形式の rig は再コンパイルで置き換わらないので、影響を受けません。何かを許可するものではなく、どのコマンドの権限も変えません。

| キー | 型 | 既定 | 説明 |
|---|---|---|---|
| `CarryControlRigBindingOnRecompile` | bool | `True` | 再コンパイルで置き換わった Sequencer トラックの Control Rig のバインドを、新しいインスタンスへ渡すかどうか |

- 値は起動時に 1 回だけ読まれるので、変更はエディタの再起動後に効きます。
- `False` にするのは、エンジンの振る舞いのままにしたいとき（たとえば、エンジンのバージョンがこの問題を自分で直したとき）だけにしてください。

```ini
[UAIP.Sequencer]
CarryControlRigBindingOnRecompile=False
```

**専用の CLI フラグはありません。** Shipping 以外のビルドではエンジン標準の `-ini:` 引数で上書きできます（例: `-ini:UAIP:[UAIP.Sequencer]:CarryControlRigBindingOnRecompile=False`）。

### `[UAIP.Build]` — テスト専用の型をビルドに含めるか

UAIP の自動テストは、テストのためだけに存在するリフレクション型を使います。この型は既定でプラグインに組み込まれるため、それらに依存するテストはお使いの環境でも登録されて走ります。それらを使うテストの実行中を除いて、エディタの型選択メニューやクラス一覧、UAIP の型一覧コマンドの結果には出ません。このセクションで、それらをビルドから除けます。

| キー | 型 | 既定 | 説明 |
|---|---|---|---|
| `bCompileTestFixtures` | bool | `True` | テスト専用の型をビルドに含めるか。`False` で除きます。これらに依存するテストは登録されなくなり、ほかのテストは従来どおり走ります |

これは**ビルド設定**です。変更の反映にはエディタの再起動ではなく**再ビルド**が要ります。ビルドログには、型を含めるかどうかと、その値をどこから読んだか（組み込みの既定値かプロジェクトのファイルか）が 1 行出ます。

- **読まれるのは `<Project>/Config/DefaultUAIP.ini` だけです。** プラグイン側の `DefaultUAIP.ini` や `DefaultEngine.ini` は読まれません。行が無ければ `[UAIP.Build]` の下に書き足し、セクションも無ければセクションごと書き足します。以前のバージョンから更新したファイルには、セクションもコメント行もありません。
- **効くのは、プラグインをプロジェクトの `Plugins/` に置き、ソースからビルドする場合だけです。** ビルド済みのプラグイン（たとえばエンジンに入れたもの）では型を除けず、この設定は無視されます。
- `True` / `False` として読めない値（たとえば `Flase`）は、ファイル・セクション・キー・値を示すエラーでビルドを止めます。ビルドが走らない場合（ビルド済みのプラグイン）は、エディタの起動時に警告を出し、ビルドの中身はそのまま使います。

エディタの起動時に、設定とビルドの中身が食い違っていれば警告がログに出ます。警告には、ファイルの値、バイナリのビルド内容、対処が示されます。ビルド済みのプラグインでは、設定は効かないので、プロジェクトの `Plugins/` に置いてソースからビルドするよう案内します。それ以外では再ビルドを案内します。ファイルをエディタの外でたった今作った場合は、ビルドがそのファイルに気付いていないことがあるため、ビルドが設定を読み直すように、更新日時を変えるビルドのスタンプファイル（または削除する `Intermediate/Build` 配下のターゲットの makefile）も示します。

```ini
[UAIP.Build]
bCompileTestFixtures=False
```

CLI での上書きはできません。

### `[UAIP.TestSupport]` — テストが残した一時 Blueprint を片付ける

UAIP の自動テストは、一時的な Blueprint（transient パッケージか `/Temp` の下）を作ります。それがメモリに残ると、Play In Editor を始めるたびに再コンパイルされ、壊れたものが残っていると後のテストが失敗します。このセクションで、UAIP 自身のテストが残したものを UAIP がどう扱うかを決めます。

| キー | 型 | 既定 | 説明 |
|---|---|---|---|
| `BlueprintLeftoverCleanup` | `Off` / `Observe` / `Collect` | `Collect` | `Collect`: UAIP のテストが終わるたびに、残った一時 Blueprint を手放してガベージコレクションを走らせます。`Observe`: 数えて名前をログに出すだけで、何も変えません。`Off`: 何もしません |
| `TraceLeftoverReferenceChains` | bool | `False` | `True` にすると、回収できなかった一時 Blueprint を今も参照しているものをログに出します（1 テストにつき 5 件まで）。遅いので診断専用です。Undo 履歴が一時 Blueprint をまだ参照しているかの判定も、`True` のときだけ行います。既定では、回収できなかったそのような Blueprint は「未判定」に数えます |

- **`Collect` が働くのは、テストを走らせるためだけに起動したエディタだけです。** `-unattended` で起動し、テストを起動引数で指定し（`-ExecCmds="Automation RunTests ..."`、`RunTest` / `RunFilter` / `RunAll`、または `-TestExit=`）、`-uaip-` で始まる引数が無い場合です。それ以外のエディタ（人や MCP ブリッジが起動したものなど）は、値が `Collect` でも `Observe` として動きます。
- **読まれるタイミング:** UAIP のテストの開始のたびに読まれます。ini を読み直す（たとえば `UAIP.Core.ReloadCapabilities`。`[UAIP.SafetyPolicy] AllowCapabilityReload=True` のときだけ使えます）と、その次のテストから変更が効きます。ファイルを編集しただけでは、起動中のエディタは変わりません。専用の起動フラグはありませんが、Shipping 以外のビルドでは、どちらのキーもエンジン標準の `-ini:` 引数で上書きできます（このセクションの末尾を参照）。
- **要約が出るタイミング:** 残ったものの要約は、すべてのテストが終わったときに出ます。UAIP のテスト実行コマンド（たとえば `UAIP.Editor.Execution.RunAutomationTest`）で流した場合は、オートメーションフレームワークの「全テスト終了」の通知を通らないため、要約は全テストの終わりではなく、エディタの終了時にまとめて 1 回出ます。
- **不正な値:** 空の値は未設定として扱い、既定の `Collect` にします。`Off` / `Observe` / `Collect` 以外の値も `Collect` にし、同じ値につき 1 回だけ警告をログに出します。

```ini
[UAIP.TestSupport]
BlueprintLeftoverCleanup=Observe
TraceLeftoverReferenceChains=False
```

専用の起動フラグはありませんが、Shipping 以外のビルドではエンジン標準の `-ini:` 引数で上書きできます（例: `-ini:UAIP:[UAIP.TestSupport]:BlueprintLeftoverCleanup=Observe`）。

### `[UAIP.Transport]` — 通常起動のエディタで MCP transport を自動起動する

通常の手順で起動したエディタ（Epic Games Launcher・`.uproject` のダブルクリック・IDE のデバッグ実行など、`-uaip-mcp-enable` / `-uaip-http-enable` を指定していない起動）が、自ら MCP 接続を受け付ける状態になれるようにします。これにより、ゲストモードで設定した Bridge が後から接続できる相手が用意されます。一連の流れは [MCP Bridge → ゲストモード接続](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/usage.md#ゲストモード接続) を参照してください。

| キー | 型 | デフォルト | 範囲 | 説明 |
|---|---|---|---|---|
| `AutoStartMCP` | bool | `False` | — | マスタースイッチ。`True` のとき、エディタは `OnPostEngineInit` で **MCPOnly モード**として transport を起動します。この方法で FullHTTP を自動起動する ini キーはありません |
| `AutoStartPort` | int32 | `0` | `[0, 65535]` | 最初に試すポート。`0` は transport の組み込み既定ポート（`8765`）を意味します |
| `AutoStartPortScanCount` | int32 | `8` | `[1, 64]` | `AutoStartPort` から何個連続したポートを試すか |

CLI フラグ（ini を編集せずに 1 回だけ試すための alias）：`-uaip-auto-start-mcp=True` / `-uaip-auto-start-port=N` / `-uaip-auto-start-port-scan-count=N`

範囲外の値は**丸められません** — 起動時に Warning を出したうえで既定値のまま動作します（UAIP が読む他の範囲付き ini キーと同じ「警告して変更しない」挙動です）。コマンドラインに `-uaip-mcp-enable` または `-uaip-http-enable` が指定されている場合、このセクションはそもそも読まれません — 明示フラグは常に自動起動より優先されます。

デモビルドはこのセクションを読みません。通常のエディタ起動時には MCPOnly で自動起動します。Commandlet と DedicatedServer では起動しません。

> **セキュリティ上の注意**: `Config/DefaultUAIP.ini` はバージョン管理対象で、エディタには per-user のオーバーライド層がありません。`AutoStartMCP=True` をそこで有効化すると、そのプロジェクトを開く全開発者が通常起動のたびに接続を受け付ける MCP エンドポイントを持つことになり、個人単位で打ち消す方法もありません — [Security → 運用上のセキュリティ注意点](security.md#運用上のセキュリティ注意点) を参照。

#### 接続情報の記述子ファイル

HTTP transport が実際に起動すると（`AutoStartMCP` 経由でも、`-uaip-mcp-enable` / `-uaip-http-enable` 経由でも）、`<Project>/Saved/UAIP/EditorEndpoint.json` を書き出します：

```json
{
  "Port": 8765,
  "Mode": "MCPOnly",
  "ProjectFilePath": "F:/MyProjects/MyGame/MyGame.uproject"
}
```

- リスナーが実際に bind された時点で原子的に（一時ファイル + リネームで）書き出され、正常終了時に削除されます
- 読み取り時は 1024 バイトの上限があり、超えるものは解析せず無視されます
- **権限判断の入力には一切なりません。** ゲスト接続候補にどのポートを試すかを伝えるだけのヒントであり、役割名・認証トークン・プロセス ID は含みません。読み手は、そのポートを目的のエディタとして扱う前に、既存の `HealthCheck` によるプロジェクト同一性検証を必ず通す必要があります
- エディタが異常終了すると、古い記述子が残ることがあります。読み手はそれを見つけても信用する前にポートへ probe し、待ち受けていなければ設定に書かれたポートへフォールバックします

#### HTTP の接続範囲と本文上限

Win64 の FullHTTP と MCPOnly は、**信頼できる同一端末からの利用を推奨します**。UE の標準 HTTP サーバーが本文を受信し終えてから、UAIP は認証、接続元や Origin、実行枠、本文サイズを検査します。これらの検査では受信中のメモリ消費を制限できません。同じ端末のプロセスや、外部のページを開いたブラウザーからの通信は前段を経由せずに届く場合があります。信頼できない場合は環境を隔離するまで直結を避けてください。

**起動ごとの確認**

1. 初回や自動起動を含め、待受範囲が不明なら起動前にファイアウォールなどで外部から UE への直結を遮断します。遮断を保ったまま、ポート探索後の実際のポートと待受アドレスを Windows の待受一覧で確認します。
2. UE でそのポートを共有するサービスと登録状況を調べます。アドレスの手掛かりは既定の `localhost`、`[HTTPServer.Listeners]` の `DefaultBindAddress`、`ListenerOverrides` でそのポートに最初に一致する行の `BindAddress` の順です。`any` は全インターフェイスを指します。UE 5.9 で新しく作るリスナーでは `SetListenerBindAddress` の指定が優先されることもあります。
3. 別の端末から UE に直接接続できないことを確認します。設定値や UAIP のルート解除だけでは、共有リスナーへの到達可否は分かりません。確認できるまで外部経路を遮断してください。

**POST 本文の受付上限**

各経路でサイズ検査まで進んだ場合、比較対象は本文全体のバイト数です。上限と同じならそのサイズ検査を通ります。認証やほかの入力検査も通る必要があります。

| モードと経路 | 検査順 |
|---|---|
| FullHTTP `/uaip/commands` | `Content-Length` があれば先頭の値、次に本文の実長をそれぞれ 64 KiB（65,536 バイト）と比較 |
| FullHTTP `/uaip/scenarios` | `Content-Length` があれば先頭の値、次に本文の実長をそれぞれ 1 MiB（1,048,576 バイト）と比較 |
| MCPOnly `/mcp` | 実長 1 MiB を検査 → JSON を読み取る → `tools/call` で `uaip_run_scenario` を呼ぶ場合を除き実長 64 KiB を検査 → `id` などを検査 |

UAIP がサイズ超過で拒否した場合は HTTP 413（`InvalidParams`）を返し、要求を実行しません。413 から受信中のメモリ使用量の上限は分かりません。たとえば `/uaip/commands` の本文が 80 KiB なら、引数を含む JSON 全体を 64 KiB 以下に減らしてください。`/mcp` で 64 KiB 超、1 MiB 以下の本文の JSON 読み取りに失敗すると、64 KiB の検査より先に JSON-RPC エラー（`id` は `null`）が返ります。

**外部から FullHTTP を使う条件**

UE への外部直結を遮断し、端末内の通信も引き続き管理してください。以下の条件は運用者が用意する前段で満たす必要があります。UAIP は前段を提供せず、条件を自動で強制しません。**一つでも満たせない場合は公開しないでください。**

1. 外部通信を暗号化し、前段で利用者を認証します。Bearer 認証が有効な FullHTTP の必要なパスとメソッドの組だけを許可します。認証無効のサービス、MCPOnly、`/mcp`、同じポートのほかのサービスは公開しません。
2. 全パス・全メソッドで宣言長と実際に読み取る量を制限します。受信時も転送時も本文は 1 要求あたり最大 1 MiB です。本文全体を確認し、転送する長さを一意に確定するまで UE に一部も送りません。上限超過、長さの矛盾、境界が不明な要求は拒否します。ヘッダー、同時接続数、滞留時間、総メモリには別途制限を設けます。
3. 認証情報や利用者の本文を送る前に、前段自身が対象プロジェクトの信頼できる照合用秘密値と毎回新しい challenge を使い、[Instance proof](security.md#instance-proof) の手順で `GET /uaip/instance-proof` の応答を検証します。`Proof`、方式と版、実接続ポート、`Mode=FullHTTP`、`AuthRequired=true` を確認し、照合した接続だけで転送します。
4. 不一致、確認不能、再起動、接続エラー、再接続、HTTP 401 のいずれかで照合結果と送信用の認証情報を外し、転送を止めます。起動したプロジェクトと認証設定を確認し、再照合が成功してから転送を再開します。UE、ポート、構成、本文上限を変更したときも転送を止め、待受範囲を含む接続条件と経路別の本文上限を、この案内と前段の設定に照らして確認してから再開します。

前段の拒否や UE の切断では UAIP 形式の応答が届くとは限りません。秘密値、認証情報、本文をログに残さず、拒否理由と長さを確認してください。直結での再試行や、実行結果が不明な要求の自動再送は避けてください。

### `[UAIP.Transport]` — 受動的待機の同時実行（既定オフ）

HTTP / MCP transport は、プロセス全体で**同時に in-flight 1 件まで**しかコマンドを受け付けません。人間の操作待ち・シェーダーコンパイル待ち・ウィジェット出現待ちのように「ただ待つだけ」のコマンドも、待っている間ずっとこの唯一の枠を占有し続けるため、その間は他の全セッションが締め出されます。このセクションは、受動的に待つだけのコマンドをこの枠の勘定から切り離すための設定です。

| キー | 型 | デフォルト | 範囲 | 説明 |
|---|---|---|---|---|
| `AllowConcurrentPassiveWaits` | bool | `False` | — | `True` にすると、受動的待機だと自ら宣言しているコマンドが通常の同時コマンド枠を消費しなくなります。**HTTP / MCP のみ**が対象で、WebSocket は対象外です（理由は後述） |
| `MaxConcurrentPassiveWaits` | int32 | `16` | `[1, 64]` | 上のフラグが `True` のときに意味を持つ、受動的待機を同時に何本まで通すかの全体上限。フラグが `False` の間は無意味 |

- **1 セッションあたりの上限は個別に設定できません** — 全体上限から `max(1, MaxConcurrentPassiveWaits / 4)`（既定値では 4 本）として導出されます。これは意図的な仕様です。セッションごとの上限を個別に設定できてしまうと、1 セッションが全体の枠を独占できる構成を作れてしまいます。
- **範囲外の値は丸められず、無視されます。** 起動時に Warning を出したうえで、直前の値（多くの場合は既定値）のまま動作します。これは上の `[UAIP.Transport].AutoStartPort` と同じ「警告して変更しない」挙動で、`MaxConcurrentPassiveWaits=100` は `64` ではなく `16` になります。
- 対応する CLI フラグ：`-uaip-allow-concurrent-passive-waits` / `-uaip-max-concurrent-passive-waits=N`
- **どちらのキーにもコンソール変数は用意されていません**（他の多くの Transport 設定と違う点です）— コンソールへ到達できる AI セッションが、自分を縛る制約を自分で広げられてはならないためです。どちらも ini / CLI 専用で、起動時に一度だけ読まれます。変更にはエディタの再起動が必要です。
- 現時点で受動的待機を自己宣言しているコマンド：`UAIP.Core.WaitForPendingInteraction` / `UAIP.Editor.Workspace.WaitForShaderCompilation` / `UAIP.Runtime.Assertion.WaitForCondition` / `UAIP.Runtime.Assertion.WaitSeconds` / `UAIP.Editor.UIAutomation.WaitForWidget` / `UAIP.Editor.Observation.ObserveWidget`。どのコマンドが対象かはコマンド自身の性質であり、この ini セクションで選べる allowlist ではありません。
- 全体上限・セッション上限のいずれを超えても `TooManyRequests` で断られます。通常の単一コマンド枠を超えたときと同じ扱いです。どちらの上限に当たったかは応答からは分かりません。
- 受動枠に入ったコマンドは、実際に終わるまで枠を保持し続けます — HTTP / MCP の 120 秒応答タイムアウトでは**解放されません**。これは意図的な設計です。応答タイムアウトで解放してしまうと、`WaitForPendingInteraction`（最大 600 秒）のような自身の上限より長く裏で生き続け、再投入によって上限を迂回できてしまいます。自力で終了しない待機は、次のエディタ再起動まで枠を占有し続けます。
- この設定は状態を変更するコマンドの同時実行数（既定 1）には影響しません。また、シナリオが実行中かどうかとも独立ではなく、**シナリオ実行中は本設定に関わらず単発コマンドは弾かれます**。ただし受動的待機だけは例外で、このフラグが有効な限りシナリオ実行中でも通ります（[シナリオ実行 → 単発コマンドとの排他](scenario.md#単発コマンドとの排他) を参照）。
- 実効設定は起動時に一度だけ Output Log へ 1 行出力されます。`[UAIP.CommandPump]` の allowlist ログと同じ形式です：`Transport concurrency: MaxConcurrentCommands=1, ConcurrentPassiveWaits=enabled(total=16, per-session=4)`（無効時は `disabled`）。ini を編集したのに効いていないように見える場合 — セクション名やキー名の誤り、再起動していない、値が範囲外で捨てられた、`AllowConcurrentPassiveWaits` を立てずに `MaxConcurrentPassiveWaits` だけ書いた等 — このログ行を確認してください。

> **なぜ WebSocket は対象外か**: WS の 1 接続は内部的に in-flight リクエストを 1 件分しか保持できません。同じ接続上で複数の受動的待機を通すと、片方の待機が完了したときに別の待機の枠まで誤って解放してしまいます。ただし WS には既に別の回避手段があります — 長い待機で行き詰まったクライアントは、同じ接続で待つ代わりに別の接続をもう 1 本開けます（1 エディタあたり最大 4 接続まで同時に張れます）。

> `[UAIP.SafetyPolicy]` セクションは意図的にこのページから除外しています — `AllowedCapabilities` / `DeniedCapabilities` / `DeniedCommands` / `AllowCapabilityReload` を含む完全なリファレンスは [Safety & Capabilities](safety.md) を参照。

### `AllowedArtifactDirectory` オーバーライド

`[UAIP.SafetyPolicy]` 配下に置かれているキー（サンドボックス境界は安全性の懸案事項のため）ですが、すべての Artifact 生成コマンドが参照する基本パスです：

```ini
[UAIP.SafetyPolicy]
AllowedArtifactDirectory=Saved/MyCustomUAIPStorage
```

- デフォルト：`<Project>/Saved/UAIP/`
- ini で設定（専用の CLI フラグはなし。Shipping 以外のビルドではエンジン標準の `-ini:` 引数で上書きできる。サンドボックスルートはプロセス起動時に確定）
- 絶対パスでなければプロジェクトルートからの相対パスとして解決

### `AllowedPIELaunchArguments` / `AllowedPIEURLOptions` — PIE の子プロセスの起動引数の許可リスト

これも `[UAIP.SafetyPolicy]` 配下のキーです。PIE が子プロセスを起動するとき、そのコマンドラインに入る設定（起動パラメーター、URL のオプション）を 2 つの許可リストで確かめ、リストの外のものには DefaultDenied の Capability が要ります。このキーでリストを広げます。1 行に 1 つ書きます：

```ini
[UAIP.SafetyPolicy]
; フラグ名: "-" の後に英数字・"_"・"."。値を取るフラグは末尾に "=" を付ける（-ResX=）
+AllowedPIELaunchArguments=-MyFlag
; URL のオプションのキー: 英数字と "_"
+AllowedPIEURLOptions=MyOption
```

- ini に書かなくても入っているもの：フラグ `-log`・`-windowed`・`-fullscreen`・`-ResX=`・`-ResY=`・`-WinX=`・`-WinY=`・`-ForceRes`・`-nosound` と、URL のオプション `Listen`。名前の大文字小文字は区別しない
- エディタの起動時に 1 回だけ読む。`UAIP.Core.ReloadCapabilities` では変わらない。CLI フラグは無い
- 形の正しくない行と、別のファイルを読ませるスイッチや、エンジンにコマンドの実行やコードの読み込みをさせる引数を書いた行は、起動時に Warning を出して捨てる。行ごとに判定する
- `Config/DefaultUAIP.ini` は通常バージョン管理に入っているので、残した行はこのファイルを読むすべての環境のすべてのセッションに効く。必要な実行のときだけ足し、終わったら消す
- 各設定が満たすべき形と、確認を外す Capability（`RuntimePIELaunchArgumentExecute`・`RuntimePIEUnattributedLaunchArgumentExecute`）は [Safety & Capabilities → Runtime PIE の起動引数](safety.md#runtime-pie-の起動引数) を参照

---

## CLI 起動フラグ

CLI フラグはエディタプロセスのコマンドライン（`UnrealEditor.exe MyProject.uproject <flags>`）から読み込まれます。ini 由来の値より優先され、プロセス起動中のみ有効です。

下の表のオン・オフのスイッチ（`-uaip-http-enable`・`-uaip-ws-no-auth`・`-uaip-ws-no-output-log` など `=` を付けずに書いたもの）は、**値を付けない形**で読みます。`-uaip-http-enable=True` や `-uaip-http-no-auth=True` のように値を付けて書いたスイッチは、値の無い形を示す警告をログに出して無視されます（サーバーは起動せず、認証は有効のままです）。例外は、付けるとエージェントにできることを減らすだけの 2 本（`-uaip-ws-no-output-log` と `-uaip-require-artifact-session-id`）で、`=True` を付けても効きます。`=False` やほかの値は、警告を出して無視されます。同じスイッチを値付きと値なしの両方で書いたときは、値の無い形が決め、もう一方には警告が出ます。`=True` / `=False` で書くフラグ（[SafetyPolicy 系 CLI フラグ](#safetypolicy-系-cli-フラグ)など）の規則は逆で、そのセクションに書いてあります。

### Transport opt-in

各 Transport はデフォルト無効。起動時の opt-in が必要です。

| フラグ | 説明 |
|---|---|
| `-uaip-http-enable` | HTTP API モード（FullHTTP）を有効化。ループバック（`127.0.0.1:<port>`）にバインドし `/uaip/*` + `/mcp` を公開。`-uaip-http-no-auth` がない限り Bearer Token 必須 — [Security → ネットワーク面](security.md#ネットワーク面) を参照 |
| `-uaip-mcp-enable` | MCP 専用モードを有効化。`-uaip-http-enable` を暗黙的に有効化するが `/mcp` と `/uaip/artifacts/*` のみ公開。5 段階の localhost チェック（PeerAddress / Host / Origin）を強制。認証不要 |
| `-uaip-ws-enable` | WebSocket Transport を有効化。`127.0.0.1:<port>` にバインド（ハードコード）。`-uaip-ws-no-auth` がない限り初回フレームに Bearer Token 必須 |
| `-uaip-enable-scenario` | `uaip_run_scenario` ルートを有効化。これがないと scenario 送信時に `PolicyViolation: Scenario execution is not enabled` |

`-uaip-http-enable` と `-uaip-mcp-enable` を両方指定した場合は **MCP モードが優先** され、HTTP API モードは起動しません。

### ポート上書き

| フラグ | デフォルト | 説明 |
|---|---|---|
| `-uaip-http-port=N` | `8765` | HTTP / MCP Transport の TCP ポート |
| `-uaip-ws-port=N` | `8766` | WebSocket Transport の TCP ポート |

### 認証バイパス（CI / サンドボックス専用）

| フラグ | 説明 |
|---|---|
| `-uaip-http-no-auth` | HTTP API の Bearer Token 検証を無効化。**隔離された CI 環境でのみ** 使用 — [Security](security.md) を参照 |
| `-uaip-ws-no-auth` | WebSocket の Bearer Token 検証を無効化。同じ注意事項。指定時は OutputLog 転送チャネルも無効化される |

### WebSocket ログ

| フラグ | 説明 |
|---|---|
| `-uaip-ws-log-verbose` | OutputLog 転送の閾値を `Display` → `Verbose` に下げる |
| `-uaip-ws-no-output-log` | OutputLog 転送を完全に無効化（`-uaip-ws-no-auth` 指定時も自動で無効） |

### CLI Transport（一発実行）

エディタコマンドラインから単一コマンド（または scenario）を実行し、JSON レスポンスを書き出して終了します。シェルスクリプトや CI フックでの利用を想定。

| フラグ | 説明 |
|---|---|
| `-uaip-request=<json>` | インラインのリクエスト JSON。`{"Command": "...", "Params": {...}}` の形（シェルに応じてクォートをエスケープ）。キーは `Command` で、MCP の引数名 `CommandName` ではない |
| `-uaip-request-file=<path>` | `Saved/UAIP/Requests/` の下のファイルからリクエスト JSON を読み込み（相対パスでも絶対パスでもよい） |
| `-uaip-scenario=<json>` | インライン `uaip_run_scenario` ペイロード |
| `-uaip-scenario-file=<path>` | `Saved/UAIP/Requests/` の下のファイルから scenario JSON を読み込み（相対パスでも絶対パスでもよい） |
| `-uaip-response-file=<path>` | レスポンス書き出し先。`Saved/UAIP/Responses/` の下（相対パスでも絶対パスでもよい）。省略時は stdout |
| `-uaip-stdin` | リクエスト JSON を標準入力から読み込み |

例：

```bash
# HealthCheck を 1 回実行し、JSON レスポンスを Saved/UAIP/Responses/result.json に書き出し
UnrealEditor-Cmd.exe MyProject.uproject \
  -uaip-request='{"Command":"UAIP.Core.HealthCheck","Params":{}}' \
  -uaip-response-file=Saved/UAIP/Responses/result.json

# 保存済み scenario を実行
UnrealEditor-Cmd.exe MyProject.uproject \
  -uaip-scenario-file=Saved/UAIP/Requests/pie-smoke.json \
  -uaip-response-file=Saved/UAIP/Responses/pie-smoke.result.json
```

一発実行は、エディタの起動と、アセットレジストリの最初の走査が終わってから動くので、以前より時間がかかり、応答は待った後に返ります。無人の実行には `UnrealEditor-Cmd.exe` と `-unattended` を使ってください。走査の待ち・制限時間・そのほかの挙動は[一発実行が動く時点](connections.md#一発実行が動く時点)にあります。待ちの 120 秒（進捗が動かない時間）と 10 秒（進捗のログの間隔）には、ini キーもフラグもありません。

### SafetyPolicy 系 CLI フラグ

`[UAIP.SafetyPolicy]` の各 bool フラグには対応する `-uaip-policy-*` CLI フラグがあり、ini の値より優先されます（ini キー側の説明は [Safety & Capabilities](safety.md#safetypolicy-設定一覧) を参照）：

| ini キー | CLI フラグ |
|---|---|
| `ReadOnly` | `-uaip-policy-read-only=True` |
| `DisableSave` | `-uaip-policy-disable-save=True` |
| `AllowLogDump` | `-uaip-policy-allow-log-dump=True` |
| `AllowContextMenuMutation` | `-uaip-policy-allow-context-menu-mutation=True` |
| `AllowKeyboardInput` | `-uaip-policy-allow-keyboard-input=True` |
| `AllowKeyboardModifierInput` | `-uaip-policy-allow-keyboard-modifier-input=True` |
| `AllowPasswordFieldWrite` | `-uaip-policy-allow-password-field-write=True` |
| `AllowRuntimePasswordFieldWrite` | `-uaip-policy-allow-runtime-password-field-write=True` |
| `AllowPasswordFieldRead` | `-uaip-policy-allow-password-field-read=True` |
| `AllowRuntimePasswordFieldRead` | `-uaip-policy-allow-runtime-password-field-read=True` |
| `AllowInputModeBypass` | `-uaip-policy-allow-input-mode-bypass=True` |
| `AllowProjectNetDriverNetModeQuery` | `-uaip-policy-allow-project-net-driver-net-mode-query=True` |
| `DisablePIEStart` | `-uaip-policy-disable-pie-start=True` |
| `AllowCheatCVarWrite` | `-uaip-policy-allow-cheat-cvar-write=True` |
| `AllowExternalTraceAnalysis` | `-uaip-policy-allow-external-trace-analysis=True` |
| `AllowDisclosingTraceAttachment` | `-uaip-policy-allow-disclosing-trace-attachment=True` |
| `AllowUserInteractionPrompt` | `-uaip-policy-allow-user-interaction-prompt=True` |

**どのフラグも値が必要です。** 設定をオンにするには `-uaip-policy-read-only=True`、ini でオンにした設定をオフにするには `=False` と書きます。値は `True` / `False`、`Yes` / `No`、`On` / `Off`、`1` / `0` のいずれかで、大文字小文字は区別しません。これら以外の値は、ログに警告を出して無視されます。`-uaip-policy-allow-log-dump` のように値を付けずに書いたフラグは、`=True` の形を示す警告をログに出して**無視され**、ini の値のままになります。例外は、`True` がエージェントにできることを減らすだけの 3 本（`-uaip-policy-read-only`・`-uaip-policy-disable-save`・`-uaip-policy-disable-pie-start`）で、値を付けずに書くと `=True` として効きます。同じフラグを値付きと値なしの両方で書いたときは、値付きの形が決め、もう一方には警告が出ます。`/flag=True` の形や、値の無い `--flag` の形は認識されず、警告なしに無視されます。

`AllowCapabilityReload` / `AllowToolsetErrorText` / `AllowedCapabilities` / `DeniedCapabilities` / `DeniedCommands` / `AllowedArtifactDirectory` / `ExternalTraceDirectory` / `AdditionalReadDirectories` / `AdditionalWriteDirectories` / `AdditionalPythonScriptDirectories` は **ini で設定し、専用の CLI フラグはありません**。Capability の昇格やサンドボックス境界に関わるため、クライアントが実行中に送る値では変えられない設計です。エディタを起動する人は、Shipping 以外のビルドでエンジン標準の `-ini:UAIP:[UAIP.SafetyPolicy]:<キー>=<値>` 引数（例: `-ini:UAIP:[UAIP.SafetyPolicy]:+AllowedCapabilities=GameFeatureCreate`）で上書きできます。MCP Bridge は、エージェントが渡す起動引数（`EditorExtraArgs`）の `-ini:UAIP:` を拒否するので、エージェントがこれで自分の権限を広げることはできません（`allow_reload_uaip_ini_override` を `true` にして Bridge を起動した場合を除く。[ブリッジの起動時にだけ読まれる設定](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/configuration.md#ブリッジの起動時にだけ読まれる設定) を参照）。

---

## ランタイムオーバーライド機構（パッケージビルド）

パッケージビルド（`!WITH_EDITOR`）では UAIP が初回起動時に `<Project>/Saved/UAIP/UAIPOverride.ini` を自動生成・読み込みします：

```ini
; UAIP Runtime Configuration Override
; Settings placed here override the defaults packaged in Config/DefaultUAIP.ini.
; Call UAIP.Core.ReloadCapabilities to apply AllowedCapabilities changes without restarting.
;
; Example:
;   [UAIP.SafetyPolicy]
;   +AllowedCapabilities=RuntimeConsoleCommandExecute
```

- ファイルがない場合はコメント付きテンプレートが生成される
- ここに置いたキーは pak 内 `DefaultUAIP.ini` の値の上にマージされる
- ゲームをリビルドせずに実行時挙動を調整するために自由に編集してよい
- `AllowedCapabilities` / `DeniedCapabilities` の変更は `UAIP.Core.ReloadCapabilities` で再起動なしに適用可能（その他のキーは再起動が必要）

このファイルはエディタビルドには存在しません — エディタでは `Config/DefaultUAIP.ini` を直接編集してください。

---

## MCP Bridge `config.json`

MCP Bridge には、`config.json` という専用の JSON 設定ファイルがあります。場所はデプロイ先のフォルダ（通常は `<Project>/Plugins/UAIPMCPBridge/`）です。エディタではなく Bridge が読むものなので、説明は Bridge のドキュメントにあります。

| 内容 | 参照先 |
|---|---|
| すべてのキーと、その既定値・環境変数 | [`config.json`](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/configuration.md#configjson) |
| リロードでは変わらないキー | [ブリッジの起動時にだけ読まれる設定](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/configuration.md#ブリッジの起動時にだけ読まれる設定) |
| `uaip_reload_config` | [実行時の config リロード](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/configuration.md#実行時の-config-リロードuaip_reload_config) |
| リロードが断るもの | [reload が既定では変えないもの](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/configuration.md#reload-が既定では変えないもの) |

---

## 設定ミスのトラブルシューティング早見表

| 症状 | 最初に確認する設定 |
|---|---|
| `PolicyViolation: Scenario execution is not enabled` | `-uaip-enable-scenario` フラグ（または Bridge の `config.json` の `enable_scenario: true`） |
| HTTP / MCP / WS サーバが起動しない | 対応する `-uaip-<transport>-enable` フラグ未指定 |
| Artifact がディスクに溜まり続ける | `[UAIP.ArtifactGC]` の `Enabled` / `MaxAgeHours` / `MaxSessionCount` |
| 再起動でセッションが消える | `[UAIP.Session].Enabled=True` および `MaxScanFiles` が十分大きいか |
| `"Could not process image"` API エラー | Bridge `config.json` の `inline_artifacts.image` が `true` — `false` に変更 |
| 録画時にエディタのトーストが映り込む | `[UAIP.CommandNotification].Enabled=False` |
| Bearer Token が拒否される | `Saved/UAIP/Auth/http_token.txt`（HTTP）または `ws_token.txt`（WS）と Token 値が一致しているか確認。[Security](security.md) を参照 |
| `CapabilityNotAvailable: <name>` | `[UAIP.SafetyPolicy]` に `+AllowedCapabilities=<name>` を追記して `UAIP.Core.ReloadCapabilities` を実行（または再起動） |
| `AllowConcurrentPassiveWaits=True` にしたのに待機コマンドが他セッションを止めたまま | 起動時ログの `Transport concurrency: ...` を確認 — 反映には再起動が必要で、対象は HTTP / MCP のみ（WebSocket は対象外） |

それ以外のケースは [Troubleshooting](troubleshooting.md) を参照。
