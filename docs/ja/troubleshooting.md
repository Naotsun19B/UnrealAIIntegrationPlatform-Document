**[English](../en/troubleshooting.md)** | [概要に戻る](overview.md)

# トラブルシューティング

UAIP のコマンドが失敗すると、レスポンスに `ErrorCode` と `ErrorMessage` が含まれます。本ページではエラーコードごとの対処方法と、環境周りでよく遭遇する問題への対処をまとめています。

> 本ページで参照する記号の意味：**🆓** = デモバイナリで利用可能 / **🧩** = オプションプラグイン必須（[コマンドリファレンス](commands.md#凡例) と同じ凡例）。

---

## エラーコード一覧

| ErrorCode | 何が起きているか | 主な対処 |
|---|---|---|
| `CommandNotFound` | 完全修飾コマンド名が登録されていない | `uaip_list_commands(ProviderPrefix="UAIP.Core")` で正しい名前を確認してください。🧩 マーク付きのコマンドの場合、`ErrorMessage` に統合名と対処が示されます — 多くの場合はプラグインを有効化してエディタを再起動するだけです。`UAIP.Core.ListIntegrations` ですべての統合の状態を一度に確認できます |
| `CapabilityNotAvailable` | セッションに必要な Capability がない | `ErrorMessage` に不足している Capability 名が含まれます。`Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy] +AllowedCapabilities=<名前>` に追加し、エディタを再起動するか `UAIP.Core.ReloadCapabilities` を呼び出してください |
| `PolicyViolation` | 3 つの異なる原因がある。(a) SafetyPolicy ゲートまたはルート opt-in 不足で拒否された、(b) このコマンドの `IsAvailable()` が、既定で無効な SafetyPolicy フラグがこのプロセスで無効であることを理由に `false`（`UnavailableDetail: SafetyPolicyDisabled`）、(c) `IsAvailable()` が `false` だがそれ以上具体的な detail が報告されていない（`UnavailableDetail: Unspecified`、まれ） | `"is denied by SafetyPolicy"` の場合は ini フラグがオフ、`"is not enabled"` の場合は CLI の opt-in フラグ（`-uaip-enable-scenario`・`-uaip-http-enable` など）が起動時に指定されていません。(b) の場合は `ErrorMessage` に名指しされたフラグを `Config/DefaultUAIP.ini` で有効にしてから再起動するか `UAIP.Core.ReloadCapabilities` を呼んでください。(c) の場合は `UAIP.Core.DescribeCommand` を呼んで再試行してください |
| `AbilityUnavailable` | このコマンドの `IsAvailable()` が、環境またはビルドに起因する理由で `false` になっている：必要な Optional モジュール／プラグインが読み込まれていない、必要な構成でこのプロセスがビルドされていない、稼働中のエンジンバージョンがこのコマンドに対応していない、またはそもそも到達できる実装経路が無い | `uaip_describe_command(CommandName="...")` を呼んで `UnavailableDetail`（`ExecutionEnvironment` / `OptionalPluginDisabled` / `BuildConfiguration` / `EngineVersion` / `EngineApiNotExported` / `DelegationTargetMissing`）を確認してください — 最後の 2 つは設定変更では解決しないので、Toolset ブリッジまたはネイティブの代替コマンドを探してください。[API リファレンス → コマンド可用性フィールド](api.md#65-コマンド可用性フィールド) も参照してください |
| `InvalidParams` | パラメータの誤りや欠落。シナリオでは `${...}` テンプレート参照が解決できなかった場合も含む | `{"Command": "UAIP.Core.DescribeCommand", "Params": {"Name": "<コマンド名>"}}`（HTTP / WebSocket / CLI）または `uaip_describe_command(CommandName="<コマンド名>")`（MCP）（引数名は前者が `Name`、後者が `CommandName` で異なります） でスキーマを再確認してください。パラメータの欠落や不正を示す `ErrorMessage` には、多くの場合 `UAIP.Core.DescribeCommand` と `ParameterSchema` を確かめるよう案内が付いています。テンプレートの失敗については [シナリオ実行 → テンプレート解決の失敗](scenario.md#テンプレート解決の失敗) を参照してください — `RetryCount` によるリトライ対象**外**です |
| `NotFound` | 対象のアセット・アクター・オブジェクトが存在しない | パスや名前を確認し、`SearchAssets` や `ListLevelActors` で実在を確かめてください |
| `ExecutionFailed` | コマンド内部の Runtime 処理で失敗 | `ErrorMessage` の詳細を確認してください。シナリオの中で起きた場合は該当ステップに `RetryCount` を設定するのが有効です |
| `NotAllowed` | 禁止パス（`/Engine/` など）や禁止タイミング（PIE 中の Editor 編集） | 別のパスを選ぶか、PIE を停止してから再試行してください |
| `Timeout` | 壁時計の上限を超えた | シナリオステップの `TimeoutSeconds` を増やすか、シナリオ自体を分割してください |
| `TooManyRequests` | 並行性制限に達した（シナリオは同時 1 つまで） | 先行する送信の完了を待ってください |
| `InternalError` | プロセス障害レベルの問題 | まずは `UAIP.Editor.Workspace.RestartEditor` を試してください。それでも続く場合は `Saved/Crashes/` のクラッシュログを添えて Issue を起票してください |

---

## よくあるケース

### コマンドを呼んでもエディタが起動しない

MCP Bridge は最初の呼び出しでエディタを立ち上げます。立ち上がらない場合は以下を確認してください：

1. Bridge の設定を確認する：`Plugins/UAIPMCPBridge/config.json` の `editor_path` と `uproject_path` が絶対パスで正しく設定されているか。一般的には MCP クライアントの `env` ブロック（`UAIP_UE_EDITOR_PATH` / `UAIP_UPROJECT_PATH`）が優先されるのでそちらも確認。`install` が `.uproject` の `EngineAssociation` からエディタを見つけたときは `editor_path` を自動で書きます。見つけられなかったと表示されたときは自分で設定してください
2. 同じ `uproject` を手動でエディタから開けるか確認する：開けない場合は UE 側の問題で、UAIP の問題ではありません
3. 配置先で `uaip-mcp-bridge.exe version` を実行する。起動しないときは、下の「Bridge の実行ファイルが起動しない」を参照する
4. `"Editor restart limit exceeded"` と出る場合は、60 秒に 3 回までの再起動ガードに引っかかっています。60 秒待ってから再試行してください

### 初回呼び出しはタイムアウトするが、それ以降は動く

初回のエディタ起動には 30〜90 秒かかります（シェーダーの再コンパイルとプラグインのロードのため）。デフォルトの MCP タイムアウトは初回向けに余裕を持たせていますが、非常に重いプロジェクトでは超過することがあります。最初の AI 呼び出し前にエディタを手動で起動して暖機しておくか、Bridge はタイムアウト後もエディタを生かしたままなので、もう一度同じコマンドを呼んでみてください。

### スクリーンショットが真っ黒になる

主な原因は次の 3 つです：

- キャプチャ対象のウィンドウがフォーカスされていない → タブベースのキャプチャでは先に `FocusEditorTab` を呼んでください
- エディタが `-nullrhi` / `-RenderOffscreen` で起動されている → キャプチャコマンドは実 RHI が必要です
- PIE キャプチャ（`CaptureViewportImage`）を呼んだが、実際には PIE が動いていない → `DumpEditorState` で確認してください

### アセット編集を依頼したのに `PolicyViolation: Capability '...' is denied by SafetyPolicy` が返る

その Capability が `[UAIP.SafetyPolicy] DeniedCapabilities=...` に含まれており、`AllowedCapabilities` よりも deny-wins で優先されています。`DeniedCapabilities` から削除してエディタを再起動してください。

### シナリオが常に `PolicyViolation: Scenario execution is not enabled in this environment` で拒否される

シナリオルートは **安全のためデフォルトで無効** になっています。`-uaip-enable-scenario` を付けてエディタを再起動するか、MCP Bridge 経由なら `Plugins/UAIPMCPBridge/config.json` に `"enable_scenario": true` を追加して Bridge を再起動してください。

### キャプチャ / ダンプが理由不明の `ExecutionFailed` で返る

`Saved/UAIP/<session>/Logs/` に該当コマンドの最新ログがあり、UE 側の正確な失敗理由が記録されています。よくある原因は次のとおりです：

- デモ版のキャプチャで透かしの合成に失敗（フォントキャッシュ破損、`Saved/UAIP/` への書き込み不可など）→ フェイルクローズします
- Slate ツリーダンプの `RootWidgetPath` フィルタが何にもマッチしていない → `RootWidgetPath` なしで試してください
- 非同期ロード中のワールドダンプ：ワールドがまだ準備できていない → シナリオで `LoadMap` の完了を待ってから実行してください

### AI の編集がファイルに反映されているのか分からない

UAIP の編集は `MarkPackageDirty`（または同等の処理）を呼んでいますが、ディスク上のファイルが実際に変わるのは保存時です。対処は以下のとおりです：

- シナリオの最後に `UAIP.Editor.Workspace.SaveAllPackages` のステップを追加する
- 操作後に `git status` で確認する（バージョン管理下にあるプロジェクトの場合）
- `DumpEditorState` を使う — `OpenAssets` フィールドに Dirty フラグが含まれています

### Live Coding のリビルドがブロックされる

Live Coding がビルド中でエディタが他のコマンドを受け付けないときは、まず AI に `UAIP.Editor.Workspace.GetLiveCodingStatus` を呼ばせて、ビルド中なら待たせるようにしてください。Live Coding のビルド中に他の操作を強引に実行すると未定義の動作になります。フルリビルドのために一度シャットダウンしたい場合は、`taskkill` ではなく `UAIP.Editor.Workspace.ShutdownEditor` を使ってください — `taskkill` は依然として同一ホストの UE エディタを全インスタンス（他プロジェクト分も含む）落としてしまうため、その点では今も避けるべきです。ただし `mcp_proxy.lock` が残ることはもうありません。ブリッジはエディタがポートから消えたことを検知すると自分でロックを手放しますし（自分が要求した再起動の後継を待っている場合を除く）、仮にブリッジプロセス自体が強制終了された場合も、OS がそのプロセス終了と同時にロックを解放します。手作業での後始末は不要です。

### ドキュメントに載っているコマンドが `CommandNotFound` になる

考えられる原因は次のとおりです：

- そのコマンドのオプションプラグイン（[コマンドリファレンス](commands.md) の 🧩 マークを参照）が無効になっている。エディタビルドでは `.uproject` への追加もリビルドも不要です — プラグインを有効にしてエディタを再起動するだけです。`ErrorMessage` に有効化すべきプラグイン名が示され、`UAIP.Core.ListIntegrations` を呼べばすべてのオプション統合の状態（`Loaded` / `PluginDisabled` / `PluginNotInstalled` など）を一度に確認できます
- そのプラグインがこのエンジン版にそもそも存在しない（`ErrorMessage` にその旨が示されます）— **「有効化して再起動する」と案内しないでください。それでは何も解決しません。** 対処は、そのプラグインを含むエンジン版向けの UAIP ビルドを使うことです（ソースビルドの場合は、そのエンジンにプラグインを追加してリビルドする）
- デモ版で製品版限定のコマンドを呼んでいる（🆓 マークが付いていないもの）
- Toolset ブリッジコマンド（例：`Toolset.Editor.UMG.GetWidgets`）は UE 5.8+ と対応する Toolset プラグインが必要

`uaip_describe_command(CommandName="...")` で確認すると、`Available: false` だった場合に前提条件が欠けていることが分かります。（登録すらされていない場合は `Available: false` にはなりません）そのコマンドはまだ読み込まれていないオプション統合に属しているので、`UAIP.Core.ListIntegrations` で理由を確認してください。

### UE 5.7 で、複製した Groom・Geometry Collection・Cloth アセットを削除した後にエディタがクラッシュした

UE 5.7 のエンジンの欠陥で、UE 5.8 では修正されています。Dataflow インスタンスを内部に持つアセット（Groom・Geometry Collection・Chaos Cloth アセット・Dataflow アタッチメント）を複製すると、プロパティ変更のリスナーが登録されたまま残ります。その複製を削除またはアンロードすると、エディタのどこかで次にプロパティが変更されたとき（マテリアルの再コンパイルなど、無関係な操作のことも多い）に `FDataflowInstance::OnOwnerPostEditChangeProperty` の中でクラッシュします。

- UAIP 経由の複製（`DuplicateAsset`、`CopyAsset`、`BakeGroomRBFDeformation`）は影響を受けません。UAIP が複製の直後にリスナーを外します。
- エンジン自身の機能（コンテンツブラウザの「複製」など）で作った複製は影響を受けます。こうしたアセットを複製したら、保存してエディタを再起動してから、複製を削除・アンロードしてください。新しいエディタのセッションで読み込み直したアセットにはリスナーが残っていません。
- UE 5.8 は影響を受けません。

### C++ プロジェクトのビルドで、UnrealAIIntegrationPlatform について `does not list plugin ... as a dependency` の警告が大量に出る

この警告は無害です。次のような形で出ます。

```
Warning: Plugin 'UnrealAIIntegrationPlatform' does not list plugin 'StateTree' as a dependency, but module 'UAIPRuntimeStateTree' depends on module 'StateTreeModule'.
```

UAIP は多くのエンジンのプラグインと任意で連携します。ソースの記述子では、それらをすべて「無効・任意」の依存として列挙しています。UAIP があなたのプロジェクトでそれらのプラグインを勝手に有効にしないためで、連携はあなたがそのプラグインを有効にしたときだけ読み込まれます。配布用にパッケージ化するとき、エンジンが記述子を書き直し、無効の依存から「任意」の印を外します。そのため UnrealBuildTool が、それらのプラグインへのモジュールの依存を 1 件ずつ報告します。

- ビルドは成功します。どのプラグインが有効になるか、何が読み込まれ・リンクされるかは変わりません。警告に出てくるプラグインを有効にする必要はありません。
- エディタターゲットで出ます（100 行前後）。ゲームターゲットでも、一部の Runtime モジュールの分だけ出ます。UE 5.8 では、差分ビルドを含め、ビルドのたびに同じ警告が再表示されます。
- 警告を消すために、UAIP の `.uplugin` でそれらの依存を `"Enabled": true` に書き換えないでください。それらのプラグインがすべて、あなたのプロジェクトで強制的に有効になります。

### エディタがダイアログを表示している間、応答がまったく返らない

コマンドはエディタのティッカーコールバック内で実行されており、モーダルダイアログはそのティッカーごとゲームスレッドを止めます。したがって**ダイアログが開いている間は UAIP がいっさい応答しません**。ダイアログが背面に隠れていて気づかない場合もあり、AI 側からは「エディタが固まった」ようにしか見えません。

まずエディタの画面を確認し、ダイアログが出ていれば閉じてください。応答が再開します。

これを緩和する機能（`[UAIP.CommandPump]`）があり、有効にするとダイアログ表示中でも `HealthCheck` などの状態を読むコマンドに応答が返るようになります。エディタを変更するコマンドは失敗せず順番待ちに入り、ダイアログを閉じた後に実行されます。**既定では無効**です — 設定方法は [設定リファレンス](config.md) を参照してください。

なお、進捗バー（スロータスク）が出ている場合は、この機能を有効にしていても応答は返りません。他の処理の途中に割り込むと状態が壊れるため、意図的にそうしています。

### MCP が固まったように見える — エディタを kill するべき？

**`taskkill` は避けてください。** また、呼び出しが返ってこないからといって即座に再起動が必要と判断しないでください。`taskkill` は依然として同一ホストの UE エディタを全インスタンス（他プロジェクト分も含む）落としてしまうため、その一点だけでも避けるべきですが、`mcp_proxy.lock` が残ることはもうありません。ブリッジはエディタがポートから消えたことを検知すると自分でロックを手放すため（自分が要求した再起動の後継を待っている場合を除く）、ロックファイルの手作業での掃除は不要になりました。正しい順序は次のとおりです：

1. **まず `uaip_get_editor_status()` を呼ぶ** — 自動起動をトリガーせずに接続状態をプローブし、`State` と `RecommendedAction` を返します。[接続方法 → エディタ状態の確認](connections.md#エディタ状態の確認uaip_get_editor_status) を参照。
2. `State` が `UNRESPONSIVE`（ポートは開いているがゲームスレッドが応答しない）で `RecommendedAction` が `WAIT:` から始まる場合は、**再起動もプロセス終了も行わないでください。** 長時間コマンド（[長時間コマンドと 120 秒の非同期タイムアウト](connections.md#長時間コマンドと-120-秒の非同期タイムアウト) を参照）がまだ実行中である可能性が最も高いです。時間をおいて再確認してください。
3. `RecommendedAction` が実際に復旧を促している場合 — 例えば `State` が `CRASHED`（`RETRY:`）や `PORT_OCCUPIED`（`CHECK CONFIGURATION:`）の場合 — にのみ対応してください。`uaip_execute(CommandName="UAIP.Editor.Workspace.RestartEditor")` を呼べば Bridge がきれいに再起動処理を行います。
4. MCP 自体（エディタではなく）が応答しない場合は、Bridge プロセスだけを再起動してください（エディタは生かしたままで OK）。
5. 最終手段として、`uaip_get_editor_status` で `UNRESPONSIVE` ではないことを確認した上でのみ、AI クライアントを閉じてから対象エディタの PID を狙って `Stop-Process` を呼んでください。

### Bridge の実行ファイルが起動しない（Windows に止められた）

`uaip-mcp-bridge.exe` は **コード署名されていない** ため、Windows が拒否したり警告したりすることがあります。症状：AI クライアントが MCP サーバーの起動失敗を報告する、SmartScreen が確認を求める、`install` / `repair` が自己確認で止まる（終了コード 5。同じ案内を表示します）。

| 原因 | 対処 |
|---|---|
| **Mark of the Web（MotW）** — ブラウザでダウンロードしたファイルには「インターネットから取得した」印が付き、zip を展開すると実行ファイルに引き継がれる | 先にダウンロードを確認する（[ダウンロードの確認](connections.md#ダウンロードの確認)：リリースページの sha256 と `gh attestation verify`）。そのうえで、展開する前に zip のプロパティで **許可する** を選ぶか、`Unblock-File -LiteralPath "<path>\uaip-mcp-bridge.exe"` を実行する。Bridge が自分で印を外すことはありません |
| **Smart App Control** — オンの PC では、署名がない・Microsoft に知られていない実行ファイルが起動ごと拒否されることがある。1 ファイルだけ無効にはできない | タグ付きのソースから自分でビルドする（`cargo build --release --locked`。自分でビルドしたファイルにはダウンロードの印が付きません）か、Windows セキュリティの「アプリとブラウザー コントロール」→「Smart App Control の設定」でオフにする。オフにすると Windows を再インストールしない限り戻せないので、ご自身で判断してください。「評価」モードは後でオンになることがあります |
| **sha256 や attestation が一致しない** | そのファイルを実行しない。リリースページから取り直し、それでも一致しなければ報告する |

### `install` / `repair` が終了コードを返して止まった

報告に書いてある場合を除き、何も変わっていません。理由は終了の前に表示されています。

| 終了コード | 意味 | 対処 |
|---|---|---|
| 0 | 成功（`--dry-run` で計画を表示しただけの場合も） | — |
| 1 | 予期しない失敗 | メッセージを読む。分からなければ報告する |
| 2 | 引数・前提の不足：`.uproject` が決まらない（複数ある）、UAIP プラグインが見つからない（同じ階層に複数ある）、`repair` する配置先が無い、配置先が安全でない（リンク・プラグイン／`Plugins`／プロジェクトのフォルダと重なる・Bridge でない）、書き込めない | `--project` / `--dest` を指定する。リンクなら、リンクだけを外す。書き込めない（`Program Files` の下のエンジンなど）なら、管理者で実行するか書き込める `--dest` を指定する |
| 3 | 確認が得られない：入力が端末でなく `--yes` も無い、または N と答えた | 端末で実行するか、`--yes` を付ける |
| 4 | 配置先の Bridge が起動中、または Bridge かもしれないプロセスを調べられない（PID を表示） | AI クライアント（とメッセージが挙げたもの）を閉じてから再実行する |
| 5 | 途中で失敗：実行ファイルを置けない・起動しない（古いものを戻す）、または片付けの途中で止まった | 消したものと残ったものの一覧を読む。実行ファイルが起動しなかったなら、上の節を参照する |

オプションは [接続方法 → MCP Bridge](connections.md#mcp-bridge) を参照してください。

---

## パフォーマンスとリソース

### Artifact がディスクを圧迫する

`Saved/UAIP/` は時間とともに肥大化していきます。手動で削除しても問題ありません — セッション終了後の Artifact は参照されないためです。セッション単位での保持を確実にしたい場合は `UAIP.Core.EndSession` を明示的に呼んでください。

### コマンドを大量に呼ぶとエディタのメモリ使用量が増えていく

AI セッションを長時間続けると、Widget の観測登録やキャッシュされた Slate ツリーが蓄積していくことがあります。定期的に `UAIP.Core.EndSession` を呼んで Artifact を GC し、Widget の参照を解放しましょう。大きなタスクごとに新しい `SessionId` を割り当てるのも有効です。

### コマンドが遅い

「遅い」と感じるケースの大半は、実際にはエディタ自体の処理コストです（シェーダーコンパイル・アセットロード・PIE 起動など）。`uaip_describe_command` で確認できますが、読み取り専用のコマンドは通常 100ms 未満、キャプチャはフレーム予算依存、PIE 起動は秒単位かかります。

---

## それでも解決しない場合

1. 該当する `ErrorCode` と `ErrorMessage` を控える
2. `Saved/UAIP/<session>/Logs/` で該当コマンドのログを確認する
3. UE バージョン・プラグインバージョン（`UAIP.Core.GetSystemInfo`）・デモ版か製品版かを確認する
4. これらの情報を添えて [Issue](../../issues) を起票してください。エディタがクラッシュした場合は `Saved/Crashes/` のダンプも添付してください
