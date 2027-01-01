**[English](../en/safety.md)** | [概要に戻る](overview.md)

# Safety & Capabilities

UAIP はコマンドごとの認可を 4 つの層で管理します。層を理解することで、エラーの原因を素早く特定し、ワークフローに合った適切な権限を設定できます。

---

## 認可の 4 層構造

| 層 | メカニズム | スコープ | 失敗時のエラー |
|---|---|---|---|
| 1 | `FCapabilitySet` — エディタ起動時に SafetyPolicy から一度だけ確定するプロセス全体の Capability セット | プロセス全体（全セッションが共有） | `CapabilityNotAvailable` |
| 1.5 | `FRoleGate` — セッションに束縛された deny-only の降格。任意の役割トークンから解決される | セッション単位（Layer 1 が許可した範囲を狭めるだけで、Capability を追加することは無い） | `CapabilityNotAvailable` |
| 2 | `FSafetyPolicy` のブールスイッチ / `DeniedCapabilities` | プロセス全体（実行時不変） | `PolicyViolation` |
| 3 | ルート単位のオプトイン（シナリオルートなど） | プロセス全体 | `PolicyViolation` |
| 4 | `ICommandHandler::IsAvailable()` — Layer 1〜3 を通過した後に評価される、ハンドラが「今この場で実際に動けるか」のコマンド単位・プロセス単位の自己申告 | コマンド単位（各ハンドラが自分自身について答える。セッション単位・プロセス単位のスイッチではない） | 環境・ビルド起因の理由なら `AbilityUnavailable`、SafetyPolicy フラグが理由の唯一のケースなら `PolicyViolation`（後述） |

Layer 1 は「セッション単位」**ではありません** — 起動時に確定し（または `ReloadCapabilities` でプロセス全体として再読込され）、すべてのセッションが共有する単一の Capability セットです。セッションごとに変わるのは Layer 1.5 だけです。役割（後述の [役割](#役割layer-15)）が設定されており、あるセッションがその役割に束縛されている場合、そのセッションに限って役割の deny リストが Layer 1 のセットと積を取られます。役割が束縛されていないセッションは、Layer 1 単独と全く同じ挙動をします。

「必要な Capability が無いと `CapabilityNotAvailable`」には例外が 1 つあります。`CreateAsset` による MetaHuman キャラクター（`MetaHumanAssetCreate`）と Control Rig Blueprint（`ControlRigBlueprintCreate`）の作成です。この 2 つは作成を止めるインターセプターが判定するため、Capability が単に許可されていない場合も、`DeniedCapabilities` で拒否されている場合も `PolicyViolation` を返します（後者は、許可を足しても拒否は解けないため、許可を勧める文言は付きません）。`ControlRigBlueprintCreate` を拒否する役割に束縛されたセッションも、後述のとおり `PolicyViolation` で拒否されます。

Layer 4 は Layer 1〜3 とは性質の異なるチェックであり、この区別ははっきりさせておく価値があります。Layer 1〜3 はどれも「このセッション・このプロセスに何が許可されているか」を判定するもので、そこでの拒否はすべて運用者がどこかのスイッチ（Capability、SafetyPolicy フラグ、起動フラグ）を切り替えれば直ります。Layer 4 は権限とは別に「ハンドラが今この場で実際に仕事をこなせるか」を判定するもので、失敗理由の大半（対応していないエンジンバージョン、対象を除外するビルド構成、必要なインフラが無い、エンジンや Toolset の転送先がその API をそもそも公開していない）には**それを直す ini フラグも Capability 付与も存在しません**。内訳の全体は [API リファレンス → `UnavailableDetail`](api.md#65-コマンド可用性フィールド) を参照してください。唯一の例外は、既定で無効な SafetyPolicy フラグでゲートされているハンドラ（`UnavailableDetail: SafetyPolicyDisabled`）です。これは Layer 2 の拒否と同じ形で、`Config/DefaultUAIP.ini` でフラグを設定して再起動すれば直ります。この 1 件だけが `AbilityUnavailable` ではなく `PolicyViolation` にマッピングされる理由もここにあります。

```mermaid
flowchart TB
    Cmd([CommandRequest])
    L1[Layer 1: プロセス Capability セット]
    L15[Layer 1.5: Role Gate<br/>deny-only・セッション単位]
    L2[Layer 2: SafetyPolicy + DeniedCapabilities + DeniedCommands]
    L3[Layer 3: ルート opt-in フラグ]
    L4[Layer 4: ICommandHandler::IsAvailable&#40;&#41;<br/>コマンド単位の自己申告]
    Exec([ゲームスレッドで実行])

    Cmd --> L1
    L1 -- "必要 Capability 不足" --> E1([CapabilityNotAvailable])
    L1 -- ok --> L15
    L15 -- "セッションの役割が Capability を拒否" --> E15([CapabilityNotAvailable])
    L15 -- ok --> L2
    L2 -- "Capability 拒否 / ReadOnly / DisableSave 等" --> E2([PolicyViolation])
    L2 -- ok --> L3
    L3 -- "起動時にルートフラグなし" --> E3([PolicyViolation])
    L3 -- ok --> L4
    L4 -- "環境・ビルド起因（ini フラグでは直らない）" --> E4a([AbilityUnavailable])
    L4 -- "SafetyPolicy フラグが無効（SafetyPolicyDisabled）" --> E4b([PolicyViolation])
    L4 -- ok --> Exec

    style E1 fill:#fdd
    style E15 fill:#fdd
    style E2 fill:#fdd
    style E3 fill:#fdd
    style E4a fill:#fdd
    style E4b fill:#fdd
```

`AllowedCapabilities` と `DeniedCapabilities` は Layer 1 / 2 で **deny-wins** セマンティクスで相互作用します：

```mermaid
flowchart LR
    Reg[モジュール登録の Capability] --> Allow{"AllowedCapabilities<br/>に含まれる?"}
    Allow -- "含む" --> Active(プロセス Capability セットで有効)
    Allow -- "含まない" --> S1{"DefaultAllow か?"}
    S1 -- はい --> Active
    S1 -- いいえ --> X1(無効)
    Active --> Deny{"DeniedCapabilities<br/>に含まれる?"}
    Deny -- "含む" --> Final([Layer 2 で拒否: PolicyViolation])
    Deny -- "含まない" --> OK([Layer 2 通過])
    style Final fill:#fdd
    style OK fill:#dfd
```

---

## 役割（Layer 1.5）

役割（role）は、それに束縛されたセッションについて、プロセス全体の Capability セット（Layer 1）を狭めます。役割は **deny-only** です — プロセスが既に持っている Capability を取り上げることしかできず、プロセスが持たない Capability を追加することは決してできません。これにより、役割定義による権限昇格は「規約で避ける」ものではなく「構造的に不可能」になっています。

役割は、同じエディタに対して信頼レベルの異なる複数の AI エージェントを同時に動かす用途を想定しています。例えば、アセットを編集できる実装役のエージェントと、誤操作であっても変更系コマンドを一切呼ばないレビュー役のエージェントを分けたい場合です。

### 役割の定義

`Config/DefaultUAIP.ini` の `[UAIP.Roles]` に、役割ごとに 1 行 `+Role=` を追加します。

```ini
[UAIP.Roles]
+Role=(Name="reviewer", DeniedCapabilities=("BlueprintEdit","AssetCreate","AssetDelete","ActorEdit"))
+Role=(Name="implementer", DeniedCapabilities=())

; 役割を運べない Transport（後述）も併用する場合のみ必要
; AllowRoleBlindTransports=False
```

- `Name` は `[A-Za-z0-9_-]{1,64}` に一致し、このセクション内で一意である必要があります。不正な形式・重複する名前はエディタ起動時に拒否されます（該当行はスキップされ、エラーとしてログに記録されます。実行時まで持ち越して黙って受理することはありません）。
- `DeniedCapabilities` は何も拒否しない役割のために空（`DeniedCapabilities=()`）にできます。
- `[UAIP.Roles]` に `+Role=` 行が 1 つも無い場合、役割機能は**完全に無効**のままです — 全セッションが、本機能導入前と同じ、プロセス全体の Capability セットをそのまま保持します。

### セッションが役割に束縛される仕組み

役割は `SessionId` から推測されることはありません。この値は MCP / HTTP 経由で呼び出し側が自由に指定できる文字列であり、身元の根拠にはできないためです。代わりに次の仕組みを使います。

- **MCP モード**（`-uaip-mcp-enable`）のリクエストだけが `Authorization: Bearer <role-token>` で役割を運べます。
- エディタは起動時に定義済みの役割ごとに 1 つトークンを生成し、`Saved/UAIP/Roles/<RoleName>.token` へ書き出します（バージョン管理対象外。既存の HTTP/WS 認証トークンと同じ扱いです）。
- MCP Bridge の `config.json` は `role_name` を渡すと（対応するトークンファイルを自動で読み込みます）、あるいはトークンを別の方法で払い出している場合は `role_token` を直接渡すこともできます。どちらも環境変数 `UAIP_ROLE_NAME` / `UAIP_ROLE_TOKEN` で上書きできます。両方とも空のままなら、役割導入前と全く同じリクエストが送られます。
- ある `SessionId` を最初に運んできたリクエストが、そのセッションを解決済みの役割へ束縛します。以降の同じ `SessionId` のリクエストはすべてこの束縛と照合され、不一致の役割は拒否されます — 接続の途中でセッションの役割が変わることはありません。

役割は（リクエストごとではなく）MCP クライアントの接続ごとに、そのクライアント自身の Bridge 設定で構成されるため、「1 つの Bridge プロセスが 1 つの UAIP セッションに対応する」という仕組みと自然に組み合わさります。詳細は Architecture の [セッションライフサイクル](architecture.md#6-セッションライフサイクル) を参照してください。

### 役割を運べない Transport

WebSocket・CLI・HTTP Transport の FullHTTP モードは単一の共有シークレットで認証しており、役割を識別する手段がありません。`[UAIP.Roles]` が 1 つでも役割を定義すると、これらの Transport は**既定で起動を拒否**します — 起動を許すと、これら経由で接続した人が役割の制限をすべて黙って迂回できてしまうためです。`AllowRoleBlindTransports=True` を設定すればそれでも起動しますが、影響を受ける Transport ごとに起動時に警告がログへ出るため、迂回の存在は見える形のままになります。そしてそこ経由で発行されたコマンドは、役割による制限を受けないプロセス全体の Capability セットで実行されます。

### 役割による制限がクライアントにどう見えるか

- `uaip_list_commands` は、役割で拒否されたコマンドを、他の利用不可コマンドと同じ扱いで既定応答から除外し、`HiddenReasons.RoleRestricted` に計上します（詳細は [コマンドリファレンス → discovery フィルタ](commands.md) を参照）。
- `uaip_describe_command` は役割で拒否されたコマンドも隠さず表示し、`UnavailableReason: "RoleRestricted"` を付けます。
- `uaip_query_capabilities` の `Capabilities` フィールドは、プロセス全体のセットではなく **セッションの役割で絞り込んだ後**のセットを返します。したがって役割が拒否している Capability が、その役割のセッションに対して「使える」と表示されることはありません。一方 `RegisteredCapabilities` カタログ（`IncludeUnavailable: true` で要求します）は**絞り込みません** — ロード済みモジュールが宣言したすべての Capability を列挙し、このセッションが使えないものには `IsGranted: false` を付けます。これは意図的な設計です。ある Capability の存在を見られなければ、クライアントは運用者へ有効化を依頼することも、期待したコマンドが無い理由を理解することもできません。カタログに現れるのは名前と既定方針だけで、操作そのものは引き続き役割が拒否します。
- 役割で拒否されたコマンドを呼ぶと、プロセス側の Capability 不足と同じ `CapabilityNotAvailable` エラーコードが返りますが、`ErrorMessage` には役割名と Capability 名の両方が入るため、対処の読み方が変わります。プロセス側の Capability 不足は運用者が有効化することで解消しますが、役割による制限は「その役割ではその操作を行わない」ことが解消であり、有効化すべき設定はありません。

---

## この機能が防ぐもの・防がないもの

Layer 1.5（役割）も、役割を識別するトークン認証も、**事故を防ぐための仕組み**であり、敵対者に対する防御境界ではありません。同一ユーザーアカウント・同一マシンで動く AI エージェントに対して資格情報を秘匿する手段は存在しません。トークンをファイルへ書けば読まれ、環境変数へ書けばプロセス環境から読まれ、設定ファイルへ書けば設定ファイルを読まれます。これは既知の恒久的な制約であり、いずれ修正されるバグではありません。

| 想定行動 | 効果 |
|---|---|
| 別の `SessionId` を指定して再試行する | **防ぐ**。MCP Bridge が自分の接続用に発行した `SessionId` で毎回上書きするため、MCP クライアント経由では別のセッションをそもそも表現できません |
| `SessionId` を省略して匿名セッションへ逃げる | **防ぐ**。Bridge が転送するすべての呼び出しへ自分のセッション ID を注入します |
| 役割を運べない Transport（WS / CLI / FullHTTP）へ接続する | 役割が 1 つでも定義されていれば**既定で防ぐ**（該当 Transport が起動を拒否します。詳細は前述の [役割](#役割layer-15) を参照）。運用者が `AllowRoleBlindTransports=True` で明示的に併用を許可した場合は防げませんが、その場合は迂回の存在が起動ログで可視化されます |
| 別の Bridge インスタンス・別のトークンへ MCP クライアントを向け直す | **技術的には防ぎません**。これが可能かどうかは、AI エージェントが MCP クライアント自身の設定ファイルを編集できるかという **OS のファイル権限に完全に依存**します。エージェントが広いファイルシステムアクセス権を持つ環境では、この前提は自動的には成立しません |
| `curl` や生の HTTP クライアントで `POST /mcp` を直接叩く | **防ぎません**。トークン認証はトークンが無い・間違っているリクエストを拒否しますが、トークンファイルを読めるエージェントであれば正しいリクエストを組み立てられます |
| UAIP を経由しない操作（Python スクリプト、Editor Utility Widget など） | **防ぎません**。定義上 UAIP の認可スタックの管轄外です |

本機能が実際に提供するのは次の2点です。

1. **境界の明示**。迂回はもはや事故ではなく、トークンファイルを読む・Bridge の設定ファイルを書き換える・別の方法でクライアントを起動するといった**意図的な行為**になります。
2. **可観測性**。認証失敗・役割束縛の不一致・役割制限による dispatch 拒否はすべて警告としてログに記録されるため、迂回の試み（偶発的であれ意図的であれ）は事後に確認できます。

---

## Unreal Engine 公式の MCP サーバー

Unreal Engine の `ModelContextProtocol` プラグインは、UAIP の MCP Bridge とは別にサーバーを起動します。**公式サーバーに送った要求には UAIP の Safety Policy が適用されません。** 使わない場合は停止し、次回起動しないように設定、起動引数、外部の起動元を見直してください。

UE 5.9 では、公式サーバーが既定でエディタと一緒に始まり、認証が無く、同じ端末の別のクライアントがそこからシェルのコマンドに届きます。UAIP はこれを止められず、これのために新しい DefaultDenied の Capability は足していません。何が開いているかと止め方は [セキュリティモデル → UE 5.9 の公式の MCP サーバー](security.md#ue-59-の公式の-mcp-サーバー) を参照してください。

### Win64 の起動時警告

この機能を組み込んだビルドでは、起動中に一度だけ同じプロセスの公式サーバーの状態を確認します。対象はゲーム（`-game` を含む）、専用サーバー、コマンドレット、描画できないプロセス（`-nullrhi` など）です。Server / Client でもエンジンの既定設定で公式プラグインが組み込まれることがあります。自動起動、明示的な起動、外部管理のいずれでも、次の条件に該当すると、自動テスト中も含めてプロセスごとに最大 1 件の Warning が `LogUAIPCore` に出ます。

**UE 5.9** では公式サーバーが待受中と報告したときに出ます。このサーバーには認証がありません。

```text
Unreal Engine's official MCP server reports that it is listening. This server has no authentication. UAIP Safety Policy does not apply. If unused, stop the server and disable its launch mechanism.
```

**UE 5.8** では HTTP ルーターが有効なら、待受に失敗していても出ます。待受の成否は別途確認してください。

```text
Unreal Engine's official MCP server has a valid HTTP router. Listening is unverified. UAIP Safety Policy does not apply. If unused, stop the server and disable its launch mechanism.
```

描画できる通常のエディタでは、従来の通知と表示できないときのログを維持します。通知の抑止、一時的な表示不能、`-RenderOffScreen` の指定だけではこの警告は出ません。

**警告がなくても安全とは限りません。** 確認後にサーバーが起動しても再確認しません。警告機能を組み込んでいない場合や、公式プラグインが未導入、無効、未ロードの場合も警告は出ません。ログ設定によっては警告が見えないため、ビルド構成、公式サーバーの起動ログ、現在の待受状態を確認してください。

### ビルド済み Game 部品の再リンク

UE 5.8 / 5.9 では、公式 MCP の組み込み条件が Game 部品の生成時と異なる場合や、`Config/OfficialMcpBuild.json` の記録を確認できない場合、リンク前にビルドが停止します。エラーに表示される対象と理由を確認し、UAIP のソースをプロジェクトの `Plugins` フォルダーに置いて、利用先の設定で再ビルドしてください。エディタの DLL を読み込むだけの場合、この照合は行いません。

## Capability リファレンス

各コマンドは必要な Capability を宣言しています。プロセスが必要な Capability をすべて持っており（Layer 1）、かつセッションが役割に束縛されている場合はその役割がいずれも拒否していないとき（Layer 1.5）だけコマンドを実行できます。Capability には **DefaultAllow**（自動付与）と **DefaultDenied**（`Config/DefaultUAIP.ini` で明示的に有効化が必要）の 2 種類があります。2.0.0 では 102 個の Capability を改名し、旧名も引き続き効きます。[2.0.0 で改名した Capability](#200-で改名した-capability) を参照してください。

🧩 付きの Capability はオプションプラグインへの依存があります。エディタビルド（ソースビルドでも Fab 配布の製品版バイナリでも同じ）では、**利用しているエンジンにそのプラグインが存在する限り** Capability は登録されます — プロジェクトの `.uproject` での明示宣言もリビルドも不要です。問題になるのはそのプラグインが**有効かどうか**だけです。無効なら Capability は登録されず、必要とするコマンドは `CommandNotFound` を返します — プラグインを有効にしてエディタを再起動すれば読み込まれます。プラグイン自体がこのエンジンバージョンに存在しない場合は有効化のしようがなく、`CommandNotFound` はその旨を案内します。`CompiledOut` の統合は、コードがバイナリに組み込まれていない統合です。ビルド時に統合先のプラグインが有効と判定されなかったか、エンジンバージョンが統合の対応バージョンより古い場合で、後者では `MissingPlugins` が空になり、`Remedy` に必要な最小エンジンバージョンが書かれます。パッケージしたゲームでは、組み込まれる統合はビルド構成で変わります。Shipping のゲームは従来どおりで、プロジェクトの `.uproject` で有効にしたプラグインの統合だけが組み込まれます。Shipping 以外（Development・DebugGame・Test）のゲームは、プラグインが存在する統合をすべて組み込むので、UAIP をエンジンにインストールしている場合（Fab 配布版など）でも、プロジェクトで有効にしたプラグインとの統合が使えます。パッケージで使えるのはそれらのプラグインとの統合だけです。プロジェクトで有効にしていないプラグインはパッケージに入らないためです。ビルド済みのバイナリとして UAIP をエンジンにインストールしている場合、`.uproject` にそのプラグインの `"Enabled": false` があっても、Shipping 以外のビルドからその統合は外れず、ビルドが Warning を出します。その記述を効かせるには、UAIP をプロジェクトの `Plugins` フォルダーに置き、プロジェクトと一緒にコンパイルしてください。例外は GameplayAbilities と CommonUI の統合で、Shipping 以外のゲームでも Shipping と同じく、UAIP をプロジェクトの `Plugins` フォルダーに置き、`.uproject` でプラグインを有効にしたときだけ組み込まれます。これらのプラグインは無効でも起動時にネイティブの Gameplay Tag を登録し（CommonUI はさらに自身のコンテンツを探し）、有効にしていないゲームで ensure を起こすためです。ビルド済みのバイナリは、ビルドしたエンジンと同じバージョンのエンジンの標準のプラグインの組を前提にしています。いずれの場合も `UAIP.Core.ListIntegrations` を呼べば、すべてのオプション統合の状態と対処が一度に分かり、該当コマンドの `CommandNotFound` 応答にも統合名と対処が直接付きます。

### どんな Capability が存在するかを調べる

`QueryCapabilities` は 1 つの応答で異なる 2 つの問いに答えます。両者は区別して読んでください。

| フィールド | 答える問い |
|---|---|
| `Capabilities` | **このセッションが今使えるものは何か。** 実効セット — プロセスの Capability セットから `DeniedCapabilities` の分を引き、さらにセッションが束縛されている役割が拒否する分を引いたもの |
| `RegisteredCapabilityCount` / `UngrantedCapabilityCount` | **どれだけ存在し、そのうちこのセッションが使えないものは何件か。** 常に返します（0 件のときも返します）。フィールドが無いことから「未付与は無い」を推測する必要がありません |
| `RegisteredCapabilities` | **そもそも何が存在するか。** ロード済みモジュールが宣言したすべての Capability を、このセッションが保有しているかどうかに関わらず列挙します。各要素は `Name`・`DefaultPolicy`（`Allowed` / `Denied`）・`IsGranted` を持ち、実行中のエディションが提供しない Capability にはさらに `UnavailableReason: "NotInThisEdition"` が付きます（[デモ版が提供しない Capability](#デモ版が提供しない-capability)）。ここに `IsGranted: false` で現れる名前が、運用者へ有効化を依頼すべきものです。ただし `UnavailableReason` が付いているものは、付与しても変わりません。**`IncludeUnavailable: true` を渡したときだけ返ります** |

カタログは**オプトイン**です。`uaip_list_commands` が既定で利用不可のコマンドを隠すのと同じ理由で、通常のエディタでは 100 件を優に超えるうえ、このコマンドは「最初に呼べ」と案内しているものだからです。受け取るには `IncludeUnavailable: true` を渡します。一方で、**カタログの存在自体は隠しません** — 2 つの件数は毎回返るため、一度もオプトインしていないセッションでも「保有していない Capability が何件あるか」を知り、そのうえで一覧を要求できます。

**「運用者が有効化しなければならないものは何か」は `RegisteredCapabilities` だけで分かります** — `DefaultPolicy` が `Denied` の要素がそれにあたります（`UnavailableReason` が付いた要素は、付与しても有効にならないので除きます）。この一覧を別フィールドとして返すことは意図的にしていません。カタログに既にある名前を繰り返すだけで、新しい情報を持たないからです。

このカタログが必要なのは、DefaultDenied な Capability が定義上そもそも実効セットに現れないためです。多くの場合これは問題になりません — いずれかのコマンドの `RequiredCapabilities` に現れるので `uaip_describe_command` で名前が分かります。例外が `PropertyReferenceEdit` と `PropertyStructuredEdit` で、この 2 つは書き込み対象プロパティの型から dispatch のはるか後に判定されるため、どのコマンドも宣言しません。付与される前にこの 2 つを見つけられる場所は、このカタログだけです。

開示されるのは Capability の名前と既定方針だけです。プロジェクトの内容も値も含まれません。

### デモ版が提供しない Capability

無償のデモ版は含まれるコマンドが一部だけですが、含まれないコマンドの Capability も、通常の既定ポリシーのまま**登録**します。そのため、Capability のカタログの形はどちらのエディションでも同じです。デモ版のどのコマンドも要求しない Capability には、**「このエディションでは使えない」の印**が付きます。印の付いた Capability は次のように振る舞います。

- `QueryCapabilities` は、`RegisteredCapabilities` に `UnavailableReason: "NotInThisEdition"` と `IsGranted: false` を付けて列挙し、`UngrantedCapabilityCount` にも数えます。
- 付与される経路が何であっても付与されません。`+AllowedCapabilities` への記載、コマンド Provider の宣言、DefaultAllow のいずれでも同じです（DefaultAllow の `LiveCodingExecute` も、デモ版では付与されません）。`UAIP.Core.ReloadCapabilities` を呼んでも変わりません。
- `[UAIP.SafetyPolicy]` の `AllowedCapabilities` に書くと、起動時にエディタが警告を出します: `Capability '<Name>' is granted in [UAIP.SafetyPolicy] but is not available in this edition of UAIP. The grant has no effect.` `DeniedCapabilities` に書いた場合は実際の状態と一致するので、この警告は出ません。
- 製品版は何にも印を付けません。カタログも実効セットも従来と同じです。

印は Capability の既定ポリシーを変えません。また、**デモ版の利用者が使えない Capability のすべてに印が付くわけではありません**。デモ版がそもそも登録しない Capability（`RuntimeCommonUIProjectCodeExecute` が例）はカタログに現れず、印もありません。ini に書いても効果がない点は同じです。デモ版のコマンドが要求しうる Capability（`RuntimeCVarRead`、`RuntimeBlackboardValueRead` など）には印が付きません。`EditorWindowStateControl` は、`SetEditorWindowState` がデモ版に含まれるので、デモ版にも登録され、印は付きません。

---

### Toolset

UAIP 2.0.0 Pro の UE 5.8・5.9 では、定義表にあるツールに同等の native コマンドがあれば、その制限を引き継ぎます。それ以外は下表のレベルを要求します。レベルによって追加の権限、プレイ中の制限、安全設定、秘密値の保護が緩和されることはありません。コードの実行・読み込みや、任意の場所への任意内容の書き込みには明示的に付与した権限が必要です。

| レベル | Capability | 既定 |
|---|---|---|
| Read | `ToolsetRead` | DefaultAllow |
| Write | `ToolsetEdit` | DefaultAllow |
| Execute | `ToolsetExecute` | DefaultDenied |

定義表にないツールは既定で `PolicyViolation` と `Reason: ToolNotInDefinitionTable` を返します。内容を確認したツールだけを `Config/DefaultUAIP.ini` に追加し、再起動します。たとえば読み取り専用と確認した外部ツールには次のように指定します。

```ini
[UAIP.SafetyPolicy]
+AllowedUnlistedToolsetTools=ExampleServer/Read:Read
```

書式は `<Toolset>/<Tool>[:Read|Write|Execute]` で、省略時は Execute です。重複する指定は警告を出し、Execute・Write・Read の順で最も厳しいレベルを採用します。曖昧な指定は警告を出して無視します。`AllowUnlistedToolsetTools=True` は既定で無効で、組み込みツールのみを Execute として許可し、個別指定があればそちらを優先します。`QueryCapabilities` の `OperationalConstraints.IsUnlistedToolsetAccessAllowed` はこの全体設定のみを示します。どちらの設定でも定義表の要件や `+DeniedCommands=Toolset.ExampleServer.Read` のような禁止を上書きできません。

外部ツールの Tool 名は大文字と小文字を区別します。ホストが `FToolsetSourceVerifier` で現在の接続元を証明する必要があり、UE 5.8・5.9 ともに標準の MCP クライアント単体では証明できません。登録元が変わるか確認できなくなると、再登録しても再起動まで許可が失効します。明示禁止と失効は未登録ツール向けの案内を付けずに `PolicyViolation` を返します。再起動の前に登録元を確認してください。許可を取り消すときは個別指定を削除し、全体設定を確認して再起動します。権限の再読み込みだけでは反映されません。

定義表にないツールの引数と結果は記録上すべてマスクされます。対応する読み取りで明示要求・専用権限・起動設定がすべて揃った場合に限り、平文を `SecretFieldValues` に分けて返します。書き込み時のエコーバック（返却値）はマスクされたままです。

#### UAIP が入力を確かめられないツール

引数の外から取り込む文字列を、UAIP が実行前に確かめられないツールがあります（[コマンド — 引数の外から取り込む文字列](commands.md#引数の外から取り込む文字列)）。そうしたツールは既定で断ります。許すには、`Config/DefaultUAIP.ini` にツールの名前を追加して、エディタを再起動します。

```ini
[UAIP.SafetyPolicy]
+AllowedUncheckedTextToolsetTools=LiveCodingToolset.LiveCodingToolset/CompileLiveCoding
```

- 1 行に `<Toolset>/<Tool>` を 1 つ書きます。すべてのツールをまとめて許す指定と、コマンドラインのフラグはありません。`:` や `*` を含む行など、ほかの形の行は警告を出して無視します。同じ行が重複しても警告を出します。
- この設定は起動時にだけ読みます。権限の再読み込みでは変わりません。
- この設定は、ほかの条件の代わりにはなりません。Capability、レベル（`AllowedUnlistedToolsetTools` を含む）、安全フラグ、プレイ中の制限はそのまま必要で、引数の確認も行います。
- 対象は、UAIP が入力を確かめられないツールだけです。UAIP が確かめた文字列の拒否は、この設定では外れません。

この形で断るのは次のツールです。

- 下の表の公式ツール
- UAIP が調べていないツール（エンジンの更新で増えた公式ツールなど）
- 外部の MCP サーバー、プロジェクト、別のプラグインのすべてのツール

断った呼び出しは `PolicyViolation` と `Result.Reason: ToolTextIntakeUnchecked` を返し、メッセージに追加する行を示します。そのコマンドは通常の `ListCommands` の応答には載らず、`HiddenReasons.DeniedCommand` に数えます。`IncludeUnavailable=true` を指定すると一覧に出ます。`DescribeCommand` は `UnavailableReason: "DeniedCommand"` と `Result.Reason: ToolTextIntakeUnchecked` を返し、メッセージは `UnavailableDetailMessage` に入ります。`Toolset.Editor.PCG.DrawSpline` だけは例外で、呼び出しは成功して `InteractionId` を返し、その対話がすぐに `Failed` になります。追加する行は対話の `Reason` に示します。

次の公式ツールは、`AllowedUnlistedToolsetTools` なしで使えましたが、今後は行の追加が必要です。UE 5.8 で 13 件、UE 5.9 で 27 件です。UE 5.7 には公式ツールがありません。同じ行の 2 つ目の名前は、同じツールの旧ブリッジコマンドです。追加する値は、上の例のように、1 つ目の名前から先頭の `Toolset.` を除き、最後の `.` を `/` に置き換えたものです。右の列の native コマンドにはこの設定は要りません（そのコマンドの要件は適用されます）。

| 呼び出し名 | UE | 代わりの native |
|---|---|---|
| `Toolset.FabToolset.FabToolset.InstallFabListing` | 5.8、5.9 | `UAIP.Editor.Fab.InstallPlugin`（一部のみ） |
| `Toolset.LiveCodingToolset.LiveCodingToolset.CompileLiveCoding`<br>`Toolset.Editor.LiveCoding.CompileLiveCoding` | 5.8、5.9 | `UAIP.Editor.Workspace.CompileLiveCoding` |
| `Toolset.PCGToolset.PCGSpatialToolset.RunPCGInstantGraph`<br>`Toolset.Editor.PCG.RunPCGInstantGraph` | 5.8、5.9 | `UAIP.Editor.PCG.RunPCGInstantGraph`（一部のみ） |
| `Toolset.PCGToolset.PCGToolset.DrawSpline`<br>`Toolset.Editor.PCG.DrawSpline` | 5.8、5.9 | `UAIP.Editor.PCG.DrawPCGSpline` |
| `Toolset.PCGToolset.PCGToolset.ExecuteGraphInstance`<br>`Toolset.Editor.PCG.ExecuteGraphInstance` | 5.8、5.9 | `UAIP.Editor.PCG.ExecutePCGGraph`（一部のみ） |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.Click`<br>`Toolset.Editor.SlateInspector.ClickWidget` | 5.8、5.9 | `UAIP.Editor.UIAutomation.ClickWidget` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.FillForm`<br>`Toolset.Editor.SlateInspector.FillForm` | 5.8、5.9 | `UAIP.Editor.UIAutomation.FillForm` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.Hover`<br>`Toolset.Editor.SlateInspector.HoverWidget` | 5.8、5.9 | `UAIP.Editor.UIAutomation.HoverWidget` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.PressKey`<br>`Toolset.Editor.SlateInspector.PressKey` | 5.8、5.9 | `UAIP.Editor.UIAutomation.PressKey`（一部のみ） |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.SelectOption`<br>`Toolset.Editor.SlateInspector.SetComboSelection` | 5.8、5.9 | `UAIP.Editor.UIAutomation.SetComboSelection` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.Type`<br>`Toolset.Editor.SlateInspector.InputText` | 5.8、5.9 | `UAIP.Editor.UIAutomation.InputText`（一部のみ） |
| `Toolset.SemanticSearchToolset.SemanticSearchToolset.FindSimilar`<br>`Toolset.Editor.SemanticSearch.FindSimilar` | 5.8 | `UAIP.Editor.SemanticSearch.FindSimilar`（一部のみ） |
| `Toolset.SemanticSearchToolset.SemanticSearchToolset.Search`<br>`Toolset.Editor.SemanticSearch.Search` | 5.8 | `UAIP.Editor.SemanticSearch.Search`（一部のみ） |
| `Toolset.CheatsToolset.CheatsToolset.CallCheat` | 5.9 | `UAIP.Editor.Execution.RunNamedEditorCommand`（一部のみ） |
| `Toolset.ModularTestToolset.ModularTestToolset.CreateTest` | 5.9 | なし |
| `Toolset.ModularTestToolset.ModularTestToolset.CreateTestSuite` | 5.9 | なし |
| `Toolset.ModularTestToolset.ModularTestToolset.RefreshTests` | 5.9 | なし |
| `Toolset.NiagaraToolsets.NiagaraToolset_System.SetRendererData`<br>`Toolset.Editor.Niagara.SetRendererData` | 5.9 | `UAIP.Editor.Niagara.SetRendererData` |
| `Toolset.NiagaraToolsets.NiagaraToolset_System.SetStackInputData`<br>`Toolset.Editor.Niagara.SetStackInputData` | 5.9 | `UAIP.Editor.Niagara.SetStackInputData` |
| `Toolset.PCGEditor.PCGEditorSubsystem.ExecuteGraphInstance` | 5.9 | なし |
| `Toolset.PCGToolset.PCGToolset.AddNode`<br>`Toolset.Editor.PCG.AddNode` | 5.9 | `UAIP.Editor.PCG.AddPCGNode`（一部のみ） |
| `Toolset.PCGToolset.PCGToolset.GetNodeDataView`<br>`Toolset.Editor.PCG.GetNodeDataView` | 5.9 | `UAIP.Editor.PCG.GetPCGNodeDataView`（一部のみ） |
| `Toolset.PCGToolset.PCGToolset.SetGraphParams`<br>`Toolset.Editor.PCG.SetGraphParams` | 5.9 | `UAIP.Editor.PCG.SetPCGGraphParams`（一部のみ） |
| `Toolset.PCGToolset.PCGToolset.UpdateNode`<br>`Toolset.Editor.PCG.UpdateNode` | 5.9 | `UAIP.Editor.PCG.SetPCGNodeProperty`（一部のみ） |
| `Toolset.PluginToolset.PluginToolset.CreatePlugin` | 5.9 | なし |
| `Toolset.UnrealConsoleRuntime.UnrealConsoleHostToolset.ExecConsoleCommand` | 5.9 | `UAIP.Editor.Execution.RunNamedEditorCommand`（一部のみ） |
| `Toolset.UnrealConsoleRuntime.UnrealConsoleHostToolset.RunCommandlet` | 5.9 | なし |
| `Toolset.UnrealConsoleRuntime.UnrealConsoleHostToolset.RunPython` | 5.9 | `UAIP.Editor.Execution.RunEditorPythonScript`（一部のみ） |
| `Toolset.editor_toolset.toolsets.python_scripting.PythonScriptingTools.execute_python` | 5.9 | `UAIP.Editor.Execution.RunEditorPythonScript`（一部のみ） |

### 統合が使えない型が関わる書き込み

一部の型は、その分野を受け持つ UAIP の統合が判定します。書き込みに要る Capability は、その統合が決めます。統合が使えない間は、汎用のプロパティ書き込みがそれを確かめられないため、書き込みを断り、何も変えません。次のクラスや構造体、その派生型、Blueprint で作ったクラスが対象の例です。

| 分野 | 型 |
|---|---|
| アニメーション | Anim Graph のノード |
| Behavior Tree | ノード、Blackboard のキーの型 |
| マテリアル | 式 |
| Sequencer | トラック |
| Sound Cue | ノード |
| EQS | Generator、Test |
| Chooser | 列、オブジェクトの Chooser、パラメータ |
| Control Rig | Control Rig のクラス、RigVM のユニット、リグのコンポーネント |
| Conversation | ノード |
| Enhanced Input | Trigger、Modifier |
| Mass | Trait、スポーンデータの Generator |
| Pose Search | 特徴チャンネル |
| StateTree | スキーマ、タスク、評価器、条件（Blueprint で作ったものを含む） |
| UAF | アニメーションのユニットとトレイトの共有データ |
| World Conditions | 条件の構造体 |

- **書けるようにする方法。** 拒否には `Result.Reason` が付きます。値ごとの対処は[コマンド — 使えない統合と専用コマンドによる拒否](commands.md#使えない統合と専用コマンドによる拒否)を参照してください。多くの場合は、`UAIP.Core.ListIntegrations` を呼び、示されたプラグインを有効にしてエディタを再起動します。その後は型の Capability が通常どおり求められるので、プロパティを読み直して確認してください。使えない統合の型を書けるようにする Capability や設定はありません。
- **統合が無くても判定できる型があります**（EQS など）。その書き込みはこの理由では断らず、今までどおり Capability を問います。
- **参照へオブジェクトを入れる**場合も、書き込み先の型に関わらず確かめます。プロパティの名前と値を受け取る、他の分野のコマンドも同じです。参照先の型、ソフト参照のパス、構造体の中の型も確かめます。参照を空にする書き込みは、この理由では断りません。
- **複製。** 既存のオブジェクトを複製する書き込みは、中に含まれるオブジェクトの型と、一緒に写る参照の先の型も確かめます。もう使われていない残り物の型も数えます。統合が使える場合も、その Capability を求めます。避けるには、クラスを指定して新しく作り、要る値だけを書いてください。
- **デリゲート。** デリゲートに関数を束縛するときは、束縛先のオブジェクトの型を確かめます。統合が使える場合は、その Capability を求めます。
- **参照を含むコンテナの書き直し**は、変えていない要素も「入れる」と数えます。変える要素だけを指定して書いてください。

### 値や複製に含まれる型

書き込む値に含まれる型と、編集する構造体の型を確認します。プロパティのパスの途中にある構造体も含みます。Control Rig・コンポーネント・Mass は、既にあるものの編集だけなら、その分野の独自の型に対する権限は要りません。参照に入れる場合は必要になることがあります。信頼するパッケージ名は、大文字と小文字を区別せず、名前全体で照合します。

- **ソフト参照**。対象の型をその分野で判定する必要があり、その型が読み込まれていないときは、権限があっても先に型を読み込んでください。型が分かっていればアセット自体は未ロードでも構いません。まだ存在しない通常のアセットを指すパスも保存できます。後で同じパスに別の型のアセットが作られることがあります。確認できるのは書き込む時点の型だけです。
- **先の無いリダイレクタ**。先の資産が無い、または循環しているリダイレクタへの参照は、先の型が分からないので断ります。ソフト参照だけでなくハード参照も対象です。Control Rig のコンポーネントのメンバーを変えるときは、そのメンバーに前からあるものも対象です。実際の資産を指すように直してください。先の資産があるリダイレクタは、その資産の型で判定します。
- **複製**。複製元のソフト参照の型を確かめられないときは、既定で複製を断ります。後述の `AllowUndeterminedReferencesInCopies` を参照してください。この例外でも、判明した型の権限、統合の有効化、判定に必要な型の読み込みは省けません。
- **読み込み**。型の判定だけのためにアセットを読み込むことはありません。Blueprint のオブジェクトのピンや CSV のハード参照など、書き込みの過程で参照を読み込むコマンドでは、書き込みを断る前に対象を読み込むことがあります。
- Niagara の `AddSetParameterEntry`・`AddSetParametersModule`・`AddUserVariables`・`SetStackInputData`・`SetRendererData`・`SetSystemData`・`SetEmitterData` を `Toolset.*` から直接呼ぶ場合も、委譲前に個別の UAIP コマンドと同じ型判定を行います。
- **限界**。PCG の独自のノード設定の一部、クラスを直接指定する専用コマンド、上記 7 操作以外の公式ツールの直接実行、任意のスクリプト実行は、この判定で網羅できません。MetaSound の名前空間と登録元のモジュール名はどちらも登録者が申告するので、出自の証明には使えません。

### 専用コマンドで書くプロパティ

プロパティや構造体のメンバーは、検証を行う専用コマンドに限定できます。そこへの汎用の書き込みは `InvalidParams`（`Reason: PropertyHasDedicatedCommands`）で断り、`Result.SuggestedCommands` に使うコマンドを挙げます。専用コマンド自身の Capability が求められます。`WriteRequirements` は、該当するメンバーを `MembersWithDedicatedCommands` に並べます。

値を持つ機能の側が管理していて、書くコマンドが無いメンバーもあります。それを含む汎用の書き込みは `InvalidParams`（`Reason: PropertyMaintainedByDomain`）で断り、`Result.SuggestedCommands` は付きません。そのメンバーを値から外して、残りを書いてください。`WriteRequirements` は、`MembersWithDedicatedCommands` に `IsMaintainedByDomain: true` を付けて並べます。

Material Instance では、いくつかの上書きの設定と、カーブアトラスのパラメーターのカーブの選択は、[Material Instance のコマンド](commands.md#material-instance-の上書きとカーブアトラスのパラメーター)（2.0.0 で追加）からだけ書けます。定義表に無い公式ツール（エンジンの汎用のオブジェクトのプロパティ設定など）は、この拒否も案内も通りません。既定では `ToolNotInDefinitionTable` で断られ、運用者が `AllowedUnlistedToolsetTools` か `AllowUnlistedToolsetTools=True` で許したときだけ実行されます（[Toolset](#toolset)）。許した場合は、この限定を迂回できることがあります。

### DefaultAllow（デフォルトで有効）

設定不要で全セッションに付与されます。読み取り専用の観測と、一般的な非破壊操作をカバーします。

| Capability | 有効になる操作 |
|---|---|
| `EditorWidgetInspect` | スクリーンショット（`CaptureActiveWindowImage`、`CaptureEditorTabImage`、`CaptureGraphViewportImage`）および JSON 状態ダンプ（`DumpEditorState`、`DumpSlateTree`、`DumpSelectionState`、`DumpOutputLog`、`DumpMessageLog` など） |
| `EditorInspect` | Editor 状態の読み取り専用検査 — アセット・詳細パネル・ビューポート・グラフ情報。共有インフラコマンドが使用 |
| `EditorUIAutomationControl` | UI 駆動コマンド — `ClickWidget`、`SelectMenuItem`、`InputText`、`SetCheckboxState`、`DragGraphNode`、`AcceptDialog`、`CancelDialog`、`InvokeContextMenuAction`、`WaitForWidget`、`FillForm`、`SnapshotUI`、`DismissMenus` など、およびその `Toolset.Editor.SlateInspector.*` ブリッジ版。ブリッジ版も同じ Capability を要求するようになった（旧リリースでは Capability チェックなしにディスパッチされていた）。1.3.1 から、UI を操作する 15 のコマンド（一覧は [Editor operations](#エディタ操作) の `EditorUIAutomationExecute`）は `EditorUIAutomationExecute`（DefaultDenied）も要ります。見るだけのコマンドは、これまでどおりこの Capability だけで使えます |
| `EditorWorkspaceControl` | タブ・パネル管理 — タブの開閉、グラフエディタのフォーカス、エディタレイアウトの制御 |
| `EditorLifecycleControl` | エディタライフサイクル操作 — `SaveAll`、`ShutdownEditor`、`RestartEditor` |
| `EditorExecute` | エディタからの Automation Test 実行。`RunEditorUtilityBlueprint` は、さらに DefaultDenied の `EditorUtilityBlueprintExecute` も要ります（[Editor operations](#エディタ操作) を参照） |
| `LiveCodingExecute` | ホットリロード・Live Coding コンパイルのトリガー |
| `CrashReportRead` | クラッシュレポート診断情報へのアクセス |
| `AssetCreate` | コンテンツブラウザでの新規アセット作成 |
| `AssetEdit` | 既存アセットのプロパティ変更 |
| `AssetWindowControl` | アセットエディタの開閉 |
| `RuntimePIEControl` | PIE セッション制御 — `StartPIE`、`StopPIE`、`PausePIE`、`ResumePIE`、`LoadMap` |
| `RuntimeInspect` | ランタイムワールド状態の読み取り専用検査 — `DumpWorldState`、`DumpActorState`、`DumpComponentState`、`DumpRuntimeLog`、`CapturePerformanceSnapshot`、`SearchLoadedClasses`、および AI の感知を観測する 6 コマンド `DumpAIPerceptionState`、`GetPerceivedActors`、`GetActorPerceivers`、`DumpAIPerceptionSystemState`、`ExplainSightPerception`、`DumpAIPerceptionSenseConfigs`（最後の 1 つは `RuntimeAIPerceptionConfigRead` も必要。[Runtime AI の感知](#runtime-ai-の感知) を参照）、BehaviorTree・Blackboard・StateTree の 15 コマンド `ListBehaviorTreeAgents`・`GetActiveBehaviorTreeNode`・`DumpBehaviorTreeState`・`GetBlackboardValues`・`DescribeBehaviorTreeWithProjectCode`・`StartBehaviorTreeCapture`・`GetBehaviorTreeEventLog`・`StopBehaviorTreeCapture`・`ListStateTreeComponents`・`GetActiveStateTreeState`・`DumpStateTreeState`・`DumpStateTreeInstanceData`・`StartStateTreeCapture`・`GetStateTreeEventLog`・`StopStateTreeCapture`（`GetBlackboardValues` は `RuntimeBlackboardValueRead` も、`DescribeBehaviorTreeWithProjectCode` は `RuntimeBlackboardValueRead` と `RuntimeAIBehaviorProjectCodeExecute` も、`DumpStateTreeInstanceData` は `RuntimeStateTreeInstanceDataRead` も必要。[Runtime AI のビヘイビアツリーと Blackboard](#runtime-ai-のビヘイビアツリーと-blackboard) と [Runtime StateTree の観測](#runtime-statetree-の観測) を参照）、および Chaos 破壊の 8 コマンド `ListGeometryCollections`、`DumpGeometryCollectionState`、`DumpChaosFieldState`、`StartDestructionCapture`、`GetDestructionEventLog`、`StopDestructionCapture`、`CaptureGeometryCollectionStrain`、`EnableForcedDestructionNotify`（最後の 1 つは `RuntimeChaosDestructionForcedNotifyControl` も必要で、これはデモ版では提供されない。[Runtime Chaos 破壊](#runtime-chaos-破壊) を参照）、および読み取り専用のナビゲーション 7 コマンド `DumpNavigationSystemState`、`FindPath`、`IsLocationReachable`、`DumpNavMeshTiles`、`QueryNavModifiers`、`GetPathFollowingState`、`WaitForNavigationBuild`（`FindPath` と `IsLocationReachable` は、8192 を超える探索ノードでは `RuntimeNavigationExtendedSearchExecute` も必要。[Runtime ナビゲーション](#runtime-ナビゲーション) を参照）、およびアニメーションの 7 コマンド `DumpAnimInstanceState`、`GetAnimStateMachineStates`、`GetAnimBlendWeights`、`GetActiveMontages`、`GetAnimCurveValues`、`DumpAnimInstanceVariables`、`GetMotionMatchingState`（`DumpAnimInstanceVariables` は `RuntimeAnimInstanceVariableRead` も必要。[Runtime アニメーション](#runtime-アニメーション) を参照）、およびネットワークの 5 コマンド `GetNetDriverState`、`ListNetConnections`、`DumpActorReplication`、`DumpReplicatedPropertyValues`、`CompareReplicatedProperties`（後ろの 2 つは `RuntimeNetworkReplicatedPropertyValueRead` も、`IncludeRemoteAddress` を指定した `ListNetConnections` は `RuntimeNetworkConnectionAddressRead` も必要。[Runtime ネットワークとレプリケーション](#runtime-ネットワークとレプリケーション) を参照）、および Subsystem の 2 コマンド `ListSubsystems`、`DumpSubsystemState`（後者は `RuntimeSubsystemStateRead` も必要。[Runtime Subsystem](#runtime-subsystem) を参照）、およびゲームビューポートの UI の 3 コマンド `DumpGameViewportWidgets`、`FindGameViewportWidgets`、`DumpHUDState`（[Runtime ゲームビューポートの UI](#runtime-ゲームビューポートの-ui) を参照）、CommonUI の 4 コマンド `DumpActivatableStacks`、`GetInputState`、`GetActionDisplayNames`、`DescribeActivatableWidgetsWithProjectCode`（`GetActionDisplayNames` は `RuntimeWidgetTextRead` も、`DescribeActivatableWidgetsWithProjectCode` は `RuntimeCommonUIProjectCodeExecute` も必要。[Runtime CommonUI の観測](#runtime-commonui-の観測) を参照）、および `EvaluateInputGateWithProjectCode`（`RuntimeInputProjectCodeExecute` も必要。[Runtime ゲーム入力のゲート](#runtime-ゲーム入力のゲート) を参照） |
| `RuntimeCapture` | ランタイムキャプチャ — `CaptureViewportImage`、`CheckpointCapture`（後者は `RuntimeInspect` も必要） |
| `RuntimeAutomationTestExecute` | PIE または Standalone での機能テスト・Automation Test の実行 |
| `RuntimeGASInspect` 🧩 | PIE 中の GAS 状態読み取り — `GetAttributeValues`、`GetActiveEffects`、`GetGrantedAbilities`、`GetActiveTags`、`FindAttributeSetClasses`（`GameplayAbilities` プラグイン必須） |
| `RuntimeNiagaraInspect` 🧩 | PIE 中の Niagara コンポーネント状態読み取り — `GetUserVariables`、`GetVariable`（`Niagara` プラグイン必須） |
| `SandboxInspect` 🧩 | アクティブな Sandbox の観測 — `GetSandboxStatus`、`GetSandboxChanges`（`FileSandbox` プラグイン必須） |
| `RuntimeInsightsInspect` | Unreal Insights トレースの読み取り専用検査 — `ListTraceChannels`、`GetTraceStatus`、`ListTraceFiles`。トレースの開始・停止・変更は一切できません |
| `RuntimeSaveGameInspect` | セーブスロットとスナップショットの読み取り専用の確認 — `ListSaveGameSlots`、`GetSaveGameInfo`、`ListSaveGameSnapshots`。名前・サイズ・日時・ヘッダのメタ情報・内容のハッシュを返します。スロットに保存された値は返さず、クラスも読み込みません。[Runtime SaveGame スロット](#runtime-savegame-スロット) を参照 |
| `ArtifactContentRead` | セッションが生成した成果物の保存内容を読み出す — `UAIP.Core.Artifacts.GetArtifact`。他のセッションの成果物には届かない |
| `PendingInteractionInspect` | 保留中の対話の状態照会・キャンセル — `GetPendingInteractionStatus`、`WaitForPendingInteraction`、`CancelPendingInteraction`。読み取り専用の照会のみで、対話の開始（`DrawPCGSpline` など）は対話型コマンド自身の Capability と `SafetyPolicy.AllowUserInteractionPrompt` によって別途ゲートされます |

---

### DefaultDenied（デフォルトで無効）

`Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に `+AllowedCapabilities=<名前>` を追加して明示的に有効化する必要があります。破壊的な操作や重大な編集操作をカバーします。

#### Blueprint・AnimBlueprint 編集

| Capability | 有効になる操作 |
|---|---|
| `BlueprintEdit` | Blueprint アセットのコンパイルと構造検査 |
| `BlueprintVariableEdit` | Blueprint 変数の追加・削除・変更 |
| `BlueprintGraphEdit` | Blueprint グラフへのノード追加・削除・接続、親クラスまたはインターフェースの関数をオーバーライドする関数グラフの追加、`ApplyBlueprintGraphEdit` によるグラフの宣言的な編集（Experimental）。⚠️ **エディタで開いているすべてのマップのレベル Blueprint** にも届くようになった — 下の注記を参照 |
| `BlueprintUnrestrictedNodeEdit` | 次の場合に `BlueprintGraphEdit` に**加えて**必要: コードを実行しうる関数（コンソールコマンドの実行、URL やほかのアプリケーションの起動、エディタの終了、呼び出し側が選んだパスへのファイルの書き込み、エディタ専用・開発用・クック対象外のモジュールの関数すべて（Python を含む）、モジュールを判別できない関数）の呼び出しを置くとき、Editor Utility の Blueprint にあらゆる関数の呼び出しを置くとき、そうした呼び出しのピンを書き換える・接続するとき（`SetPinDefaultValue`、`ConnectBlueprintPins`）。`AddGraphNodeByAction` は、何を置くかに関わらず常に要求し、`ApplyBlueprintGraphEdit` も `ActionId` でアクションを置くノード定義には要求する。コマンドの実行中に解決した関数から決まるので、`AddGraphNode`・`ApplyBlueprintGraphEdit`・`SetPinDefaultValue`・`ConnectBlueprintPins` の宣言する `RequiredCapabilities` には現れない。拒否のメッセージが名前を示す。[コマンド — コードを実行しうる関数の呼び出し](commands.md#コードを実行しうる関数の呼び出し) を参照 |
| `BlueprintReferencedGuidEdit` | `RegenerateGraphNodeGuid` と `RegenerateGraphGuid` が、ほかのアセットから参照されうるノードやグラフに新しい ID を振るときに必要: コンポーネントノード、Anim Blueprint のすべてのノードとグラフ、クラスがエンジンの `BlueprintGraph` モジュールで定義されていないノード（プロジェクトやプラグインのモジュールのクラス。エンジンの Event ノードの派生を含む）、折りたたみノードが持つグラフ以外のすべてのグラフ。イベントとカスタムイベントのノードは Capability なしで振り直せ、呼び出し側の Blueprint を保存するまで名前は変わらないという警告が付く。コマンドの実行中に対象から決まるので、どちらのコマンドの宣言する `RequiredCapabilities` にも現れない。無ければ `CapabilityNotAvailable` で断られる（明示的に拒否していれば `PolicyViolation`）。持っているときは、新しい ID で壊れうる参照が `Warnings` に載る。[コマンド — グラフの読み取りと GUID の修復](commands.md#グラフの読み取りと-guid-の修復4) を参照 |
| `BlueprintUnrestrictedVariableTypeEdit` | `AddBlueprintVariable` が、エンジンの変数型の規則が断る型の変数を追加するときに必要: `BlueprintType`（または `BlueprintSpawnableComponent`）が自身にも祖先にも無いクラス、`NotBlueprintType` のクラス、`BlueprintType` の無い構造体、`BlueprintInternalUseOnly` の構造体。既定で拒否。無ければ `CapabilityNotAvailable` と `Result.Reason: DisallowedBlueprintVariableType` で拒否し（運用者が明示的に拒否していれば `PolicyViolation` と `Result.Reason: DisallowedBlueprintVariableTypeDenied`）、Blueprint は変わりません。以前は `InvalidParams` で拒否していました。付与すると、エディタの変数型メニューが出さない型の変数を追加できます。そうした変数はグラフで使えない、または Blueprint がコンパイルできなくなることがあります |
| `BlueprintUnverifiedPinValueRead` | `GetPinDefaultValue` が、定義を解決できなかったピン（`UnverifiedMaskedFields` に載るピン）の平文を返すために、秘密値の設定の 3 層（[秘密値の平文での読み取り](#秘密値の平文での読み取り) を参照）に**加えて**必要。そうしたピンに限り、かつ 3 層がすでに平文を許しているときにだけ問われます。無い、または運用者が拒否しているときは、ピンは伏せられたままで、`Result.SecretValuesWithheldReason` は `SecretValuesWithheldUnverified` になり、`SecretFieldValues` は返りません。ほかの読み取りコマンドには影響しません。付与すると、秘密かどうか UAIP が判別できなかったピンの値が漏れうります |
| `BlueprintComponentEdit` | Blueprint SCS コンポーネントの追加・削除・リネーム・親変更・複製・プロパティ編集 |
| `AnimBlueprintGraphEdit` | AnimGraph へのノード追加・削除・接続、Anim Blueprint のコンパイル |
| `AnimBlueprintCustomTypeEdit` | `AddAnimGraphNode` の `NodeClass` が、このドメインが信頼する 3 モジュール（`AnimGraph` / `AnimGraphRuntime` / `Engine`）以外 — プロジェクトやプラグインが定義した `UAnimGraphNode_Base` 派生クラス — のとき必要。このドメインには対になる「危険なノード」用の Capability はない。8 種のノードは、どの Capability を持っていても無条件で拒否される。[コマンド — UAIP.Editor.AnimBlueprint](commands.md#uaipeditoranimblueprint) を参照 |
| `AnimStateMachineEdit` | Anim ステートマシンへの State・Transition の追加・削除 |
| `AnimBlueprintReferenceEdit` | Anim Blueprint 上でオブジェクト参照を含む（または参照そのものである）プロパティ・実装済みインターフェース参照・埋め込み UAF グラフ参照を書き込むときに必要。`SetAnimGraphNodeProperty` は書き込みが実際に参照へ触れるときだけ動的に確認する。`ImplementAnimLayerInterface` と `AddUAFGraphNodeToAnimBlueprint` は毎回参照を書き込むため静的に宣言する。`AddLinkedAnimLayerNode` は `InterfacePath` 指定時だけ動的に確認する（自己完結型レイヤーノードは参照を書き込まない） |

> ⚠️ **`BlueprintGraphEdit`・`BlueprintVariableEdit`・`BlueprintEdit` がマップのレベル Blueprint にも届くようになりました。** グラフ・変数・コンパイルのコマンドは、エディタで開いているマップ（またはその読み込み済みのサブレベル）のパスを受け付け、そのレベル Blueprint を対象にします — [コマンド — レベル Blueprint](commands.md#レベル-blueprint) を参照。これらの Capability を付与したセッションは、Blueprint アセットだけでなく、開いているマップのロジックも変えられます。レベル Blueprint の編集には、通常の Blueprint には無い副作用があります。
>
> - **コンパイルでレベルスクリプトアクターが作り直されます。** 配置のたびに、`SkipCompile` が `true` でなければコンパイルします。
> - **`AddGraphNode`・`AddBlueprintVariable`・`AddFunctionOverride` は、レベル Blueprint の無いマップにレベル Blueprint を作ります。** マップに未保存の変更ができ、応答がそれを警告します。
> - **保存はマップ全体に及びます。** マップに対する `SaveAsset` は、マップのパッケージ全体を保存します。UAIP の Blueprint 編集によらない未保存の変更がマップにあったかもしれないときは、応答の `Result.Warnings` に警告を載せたうえで保存します。
> - **その警告が区別できないもの。** 警告は UAIP の Blueprint 編集とそれ以外を区別するので、ほかの UAIP のコマンドによる変更（`SetActorTransform` でアクターを動かしたなど）も「Blueprint 編集によらない変更」として警告の対象になります。UAIP の Blueprint 編集の後、保存の前に人が同じマップに加えた変更は区別できないので、警告は出ません。World Partition のマップでは、外部アクタのパッケージにだけある変更は、警告がマップのパッケージを見るため拾えないことがあります。
> - **マップを切り替える前に保存してください。** レベル Blueprint はマップの中にあるので、その未保存の変更はマップと一緒に扱われます。
>
> ⚠️ **`BlueprintUnrestrictedNodeEdit` が塞がないもの。** この Capability が制御するのは、コードを実行しうる関数の呼び出しの配置と、そのピンの書き換え・接続です。次の経路は、通常の Blueprint の Capability だけを持つセッションにも開いたままです。コードを実行させたくないセッションに `BlueprintGraphEdit` / `BlueprintVariableEdit` を付与する前に考慮してください。
>
> - この Capability が判定に使う一覧に無い、コードを実行しうる関数。
> - コードを実行するノードの引数にすでにつながっている変数の既定値を、`SetBlueprintVariableDefault` で変える。
> - 既存の Editor Utility の Blueprint を、ピンを書き換えも接続もせずに実行する。
> - 人が作った、コードを実行する処理を包んでその引数をパラメータとして受け取る Blueprint の関数・マクロを呼び、引数を入れる — Blueprint 自身の関数の普通の `FunctionCall` には追加の Capability は要りません。
> - コードを実行するノードの引数の上流にある Pure なノード（文字列の結合など）のピンを書き換える。判定するのは関数の呼び出しのノードそのものだけです。
> - 非同期タスクのノードのように、関数を参照せずにコードを実行しうるノード。置くには常にこの Capability を要求する `AddGraphNodeByAction` が要りますが、すでにあるノードのピンの書き換え・接続は判定しません。
> - Widget Blueprint の PreConstruct イベント（Designer のプレビューのために実行される）と Construction Script。どちらもエディタが `EditorExecute` 無しに実行します。

#### Level / アクター / プロパティ編集

| Capability | 有効になる操作 |
|---|---|
| `ActorEdit` | Level Editor でのアクターの生成・削除・トランスフォーム変更、`UAIP.Editor.Level.SelectActors` によるアクター選択の変更（`EditorInspect` も必要） |
| `LevelLoad` | エディタビューポートでのレベルオープン・新規作成 |
| `EditorViewportControl` | Level Editor ビューポートカメラの操作 — `FocusOnActors`、`GetCameraTransform`、`SetCameraTransform`。UE 5.8 以前の `FocusOnActors` は `EditorInspect` も必要 |
| `ActorComponentEdit` | **レベルに配置済みのアクター**に対するコンポーネントの追加・削除・付け替えと、そのプロパティの書き込み — `AddActorComponent`、`DeleteActorComponent`、`ReparentActorComponent`、`SetActorComponentProperty`。`ActorEdit` と分けてあるのは、変えるものが違うため — あちらはアクターそのものを動かし・消すもので、こちらはアクターが何でできていて、どう設定されているかを変えるもの。コンポーネントのプロパティの読み取り（`GetActorComponentProperty`）と一覧取得（`ListActorComponents`）には `EditorInspect` だけで足りる。値が参照や複合型である書き込みには、加えて `PropertyReferenceEdit` / `PropertyStructuredEdit` が必要 — どちらが要るかは先に `GetActorComponentProperty` を呼べば分かる |
| `ComponentCustomTypeEdit` | そのクラスのコンポーネントの**インスタンス数が増える**操作で、かつそのクラスが `/Script/Engine` と `/Script/LiveLinkComponents` のいずれでも宣言されていない場合に、コマンド自身の Capability に**加えて**必要になる（プロジェクトの C++ が定義したコンポーネント、他プラグイン（Niagara などエンジン同梱プラグインを含む）が定義したもの、Blueprint 由来のコンポーネントクラスが該当）。該当する 3 コマンドが共有する — `AddActorComponent`（インスタンス側。`ActorComponentEdit` と併用）と `AddBlueprintComponent` / `DuplicateBlueprintComponent`（Blueprint / SCS 側。`BlueprintComponentEdit` と併用）。1 つの名前に統一しているのは、片方の経路にだけ付与しても、もう一方から同じクラスへ到達できてしまわないようにするため。⚠️ **Blueprint 側の 2 コマンドにとっては挙動の変更です** — 下の Note を参照。このようなコンポーネントやクラスを参照に入れる場合にも、複製を含めてこの権限が要ります。既存のコンポーネントの削除・リネーム・付け替え・編集だけなら要りません。 |
| `PropertyEdit` | 詳細パネル経由でのアクター / アセットプロパティの読み書き（`GetActorProperty`、`SetActorProperty`、`GetAssetProperty`、`SetAssetProperty` など）。⚠️ `SetAssetProperty` は、専用のコマンドが扱う Blueprint の中のオブジェクト — ウィジェット、ウィジェットのスロットやアニメーション、Blueprint で追加したコンポーネント、コンポーネントの構成、グラフやノード、クラスの既定値 — を書かなくなった。このため `PropertyEdit` で `WidgetPropertyEdit`・`BlueprintComponentEdit`・`BlueprintGraphEdit` など、それらのコマンドの Capability を迂回することはできない。拒否のメッセージが使うべきコマンドを示す。[コマンド — UAIP.Editor.Property](commands.md#uaipeditorproperty) を参照。シーケンスの中の部品（セクション・トラックなど）を書くには、Sequencer の Capability も必要です — [コマンド — シーケンスの中の部品を書く](commands.md#シーケンスの中の部品を書く) |
| `PropertyReferenceEdit` | 値がオブジェクト / クラス / ソフト / ウィーク / レイジー / インターフェース参照、デリゲート、フィールドパスであるか、それらを（どの深さであれ）内包するプロパティの書き込み。参照を空にする操作にも必要 — 依存関係を付けることと外すことは同じ種類の変更であるため |
| `PropertyStructuredEdit` | 組み込みの値カタログ外の構造体・配列・セット・マップ・オプショナル・固定長配列の書き込みと、値全体を置き換える代わりにコンテナの要素 1 つを操作すること |
| `PropertyDefaultsOnlyEdit` | エディタがその種類の対象では「既定値の側でだけ」見せるプロパティの書き込み（インスタンスへ書く `EditDefaultsOnly`、テンプレートへ書く `EditInstanceOnly`）。エディタ本体の詳細パネルはこれらを実際に編集できる。この指定はパネルのどこに行が出るかを決めるものであって編集できるかを決めるものではなく、ノードを保持するグラフエディタは明示的にその行を出している。一律に拒否すると自動化しようとしているエディタより厳しくなるため、拒否は「壁」ではなく「権限で開く」形にしてある。編集フラグを持たないプロパティ・`EditConst`・非推奨は、どの権限を持っていても拒否される。**残らない書き込みも、どの権限でも開きません。** レベル上のアクターのインスタンスでは、Blueprint から書ける `EditDefaultsOnly` 宣言のプロパティ、Instance Editable でない Blueprint 変数、Blueprint で足した Instanced の配列は、この権限の有無にかかわらず `NotAllowed` で拒否されます。Blueprint で足した子アクターのコンポーネントが作り直す子アクターのプロパティも同じです（コンストラクションスクリプトや親が値を戻すため）。拒否文は代わりの手段を示します。`SetBlueprintDefault` でクラスの既定値を変える、または変数を Instance Editable にします（子アクターではコンソール変数 `cac.ExperimentalAllowPerInstanceChildActorProperties`）。この拒否が先に判定されるので、この権限が無いセッションにも `CapabilityNotAvailable` ではなく `NotAllowed` が返ります。返すのは `SetActorProperty` と `SetWorldSetting` だけです。**この権限はパスの全ての部分で求められます。** 構造体のメンバー（`MyStruct.X`）、配列の要素（`Arr[0]`）、途中の構造体や配列も、最後のセグメントだけでなく数えます。**テンプレート**（クラスの既定値オブジェクト、Blueprint のコンポーネントのテンプレート、子アクターのコンポーネントの archetype）**とその中の構造体**は逆の規則です。`EditInstanceOnly` にこの権限が要り、`EditDefaultsOnly` には要りません。ドメイン固有の権限（例: Mass の `MassAssetEdit`）は、パスが名指すメンバーと、丸ごと書く値の中のメンバーにも求められます。足りないものは 1 回の `CapabilityNotAvailable` で全て挙がり、運用者が明示的に拒否したものがあれば `PolicyViolation` が返ります。`GetActorProperty` などの書き込み要件の報告は、値全体については上限です（型の内側のメンバーを数えます）。JSON で一部のキーだけを書くときに求められるのはそのキーの分だけです。**この権限を求める専用のコマンド**は、[値を書く Chooser の 5 コマンド](commands.md#chooser-value-checks)、[Control Rig のコンポーネントのコマンド](commands.md#control-rig-content-checks)、`SetConversationNodeProperty`（テキストのプロパティを含む）、`SetAnimNotifyProperty`、`SetPoseSearchSchemaChannelProperty`、`SetBehaviorTreeNodeProperty`（Blackboard のキーを含む）、native の Niagara `SetRendererData`、`SetEQSTestProperty` / `SetEQSGeneratorProperty` です。EQS では、[定数かクエリのパラメーターを割り当てるプロパティのほぼすべて](commands.md#eqs-data-provider-capabilities)に要ります。秘密のプロパティでは、Conversation・通知・Pose Search・Behavior Tree・EQS のコマンドの拒否が、権限の名前を含まない固定の文になることがあります。`ErrorCode` は同じです |
| `StateTreeNodeReferenceEdit` | 参照へ到達しうる型を持つ StateTree ノードプロパティの書き込み。汎用の `PropertyReferenceEdit` ではなくこちらを要求するのは、StateTree の参照を開くことが他のすべての参照を開くことにならないようにするため |
| `EQSNodePropertyReferenceEdit` | 参照へ到達しうる型を持つ EQS の生成器・テストのプロパティの書き込み。`FAIDataProvider` のプロパティにも必要で、これは値が定数を表すかバインディングを表すかに関わらず `UAIDataProvider` のポインタを保持するため。エンジンに付属するこの種類のプロパティは、ほぼすべてに `PropertyDefaultsOnlyEdit` も必要（[詳細](commands.md#eqs-data-provider-capabilities)） |
| `BehaviorTreeNodeReferenceEdit` | 参照へ到達しうる型を持つビヘイビアツリーのノードプロパティの書き込み。ブラックボードのキー選択は専用の経路で書かれるため対象外 |
| `WorldConditionsPropertyReferenceEdit` | 参照へ到達しうる型を持つ World Condition のプロパティの書き込み |
| `ConfigProjectFileEdit` | プロジェクト設定の読み書き（`GetProjectSetting`、`SetProjectSetting`） |
| `EditorUndoHistoryControl` | エディタ操作の Undo / Redo。⚠️ Widget Blueprint のコマンドと組み合わせると、パスワード欄の門が弱まる: `SetWidgetProperties` でパスワード欄を普通の欄に変えるには秘密値を読む許可が要るが、同じエディタのセッションで先に行われた `IsPassword` の変更（人によるものなど）を Undo で戻すのには要らない |
| `PropertyDefaultValuePropagationOutsideContentRootsEdit` | `SetBlueprintComponentProperty`・`SetBlueprintDefault`・`SetBlueprintVariableDefault` が書く値が、UAIP が書き込みを届かせる場所の外のインスタンスにも届くときに要る（下の注を参照）。既定では禁止 |

> **`PropertyDefaultValuePropagationOutsideContentRootsEdit`**: Blueprint の既定値や Blueprint のコンポーネントのプロパティを書くと、詳細パネルと同じく、その Blueprint のインスタンスのうち、値を受け継いでいるもの（レベルに置いたアクターと、派生した Blueprint）へ新しい値が届きます。個別の値を持つインスタンスは値を保ちますが、エディタはそれにも手を触れるので、下の判定に数えます。詳細パネルはマウントポイントを区別しませんが、UAIP は書き込みを `/Game/` と、運用者が `AdditionalContentRoots` で足した場所にだけ届かせ、それ以外のマウントポイントは AI から読み取り専用として扱います。そのため、その Blueprint のインスタンス（個別の値を持つものも含む）にこれらのルートの外のパッケージ（プラグインのコンテンツフォルダーのレベルなど）のものがあると、この Capability が無い限り、3 つのコマンドは何も変えずに書き込み全体を断ります。断るときのエラーは `CapabilityNotAvailable`（`Result.MissingCapabilities` を伴う）で、運用者がこの Capability を明示的に禁止している場合は `PolicyViolation`（`Result.DeniedCapabilities` を伴う）です。どちらにも、ルートの外のパッケージの名前を `Result.PackagesOutsideWritableRoots` に載せます。この Capability を付与すると、詳細パネルと同じく値が届きます。
>
> - **値の検証より先に判定します。** そのようなインスタンスがあるあいだは、値の形の誤りや、値が変わらない書き込みも、この理由で断られます。
> - **対象外:** 保存前の新しいレベル（`/Temp/`）と、エディタの Blueprint のプレビュー（Blueprint エディタのビューポート）。
> - デモ版にはありません。

> ⚠️ **破壊的変更 — `ComponentCustomTypeEdit` が `AddBlueprintComponent` と `DuplicateBlueprintComponent` にも適用されるようになりました。** これまでこの種の判定は他ドメインのクラス許可リストだけのもので、Blueprint 上でのコンポーネントクラスの追加・複製はクラスに関わらず `BlueprintComponentEdit` だけで通っていました。これまで `BlueprintComponentEdit` だけでプロジェクト定義のコンポーネントを追加・複製できていたセッションは、`ComponentCustomTypeEdit` を名指しした `CapabilityNotAvailable` で拒否されるようになります。`+AllowedCapabilities=ComponentCustomTypeEdit` を追加すると従来どおりに戻ります。両方の経路を同時に対象にしたのは、新設のインスタンス側コマンドだけをゲートしても Blueprint 側が迂回路として残ってしまうためです。この要件はコマンド実行中にクラスから決まるため、3 コマンドいずれの `RequiredCapabilities` にも現れません。`ListActorComponents` がクラスごとに「追加に何が要るか」を返し（`Admission` / `RequiredCapabilities` / `MissingCapabilities`）、`QueryCapabilities` を `IncludeUnavailable: true` で呼べばカタログにこの名前が載ります。[コマンドリファレンス — コンポーネント — SCS](commands.md#コンポーネント--scs8) を参照。

> **Note**: `PropertyReferenceEdit` と `PropertyStructuredEdit` は `UAIP.Editor.Property` 限定ではありません。Blueprint SCS コンポーネント、Widget Blueprint のウィジェット（`SetWidgetProperties`）、Sequencer セクション、Sound / SoundCue アセット、PCG / 会話ノード、DataTable 行、World / プロジェクト設定など、**プロパティを書き込むすべてのドメイン**で参照・構造体・コンテナの書き込みを制御します。参照を内包する構造体の書き込みには両方が必要なので、構造側だけで参照のゲートを迂回することはできません。
>
> すでに独自の Capability で参照の書き込みを管理しているモジュールは、参照側についてはその名前を使い続けます — `SetAnimNotifyProperty` は `AnimNotifyReferenceEdit`、`SetDataflowNodeProperty` は `DataflowReferenceEdit`、Subsonic のプロパティ setter 群は `SubsonicEventEdit`、`SetSlotProperties` は `WidgetSlotReferenceEdit`（`SetWidgetProperties` が書くウィジェットのプロパティは、代わりに共通の `PropertyReferenceEdit` を使います）、Enhanced Input のマッピング mutator 群は `EnhancedInputReferenceEdit`、`SetStateTreeParameter` は `StateTreeParameterReferenceEdit`、`AddSetParameterEntry` / `AddSetParametersModule` で参照型パラメータの既定値を書く場合は `NiagaraReferenceEdit` です。構造・コンテナ側は常に `PropertyStructuredEdit` です。例外は `SetPoseSearchSchemaChannelProperty` で、参照については付与できる Capability がありません — 参照を内包する型を一律拒否します。チャンネルのサブチャンネル配列へ直接書けると `AddPoseSearchSchemaChannel` のクラス許可リストを迂回できてしまうためです。
>
> どちらも書き込み実行時にプロパティの型から決まるため、**いずれのコマンドの `RequiredCapabilities` にも現れず**、`uaip_describe_command` にも表示されません。ただし書き込みを試さずに見つけることはできます — `QueryCapabilities` を `IncludeUnavailable: true` で呼ぶと `RegisteredCapabilities` カタログがこの 2 つを列挙し、運用者が有効化するまで `DefaultPolicy: "Denied"` / `IsGranted: false` を返します（[どんな Capability が存在するかを調べる](#どんな-capability-が存在するかを調べる) 参照）。**個別のプロパティ**に何が必要かを知るには、先にそのプロパティを読む（`WriteRequirements` オブジェクトが、書き込みに必要なものと、そのうちセッションが既に保有しているものを返します）か、拒否の返答から名前を読み取ってください。[コマンドリファレンス — 参照・構造体・コンテナの書き込み](commands.md#参照構造体コンテナの書き込み) を参照。

#### アセット管理

| Capability | 有効になる操作 |
|---|---|
| `AssetDelete` | アセットの永続削除 |
| `AssetFolderDelete` | コンテンツフォルダの永続削除 |
| `AssetFolderEdit` | アセットとフォルダの移動・リネーム |
| `AssetRedirectorEdit` | 古いアセットリダイレクタの修正 |
| `ShaderBuild` | シェーダーコンパイルの制御とステータス照会 |
| `ContentBrowserControl` | Content Browser のナビゲートとアセット選択 — `SelectAssets`、`SetContentBrowserPath`（native および bridge） |
| `PrimaryAssetTypeRegistrationCreate` | `PrimaryAssetType` を `PrimaryAssetTypesToScan` に追加（`AddPrimaryAssetType`、`DefaultGame.ini` へ永続化） |
| `PrimaryAssetTypeRegistrationDelete` | `PrimaryAssetType` を `PrimaryAssetTypesToScan` から削除（`RemovePrimaryAssetType`、永続化） |
| `PrimaryAssetRuleOverrideEdit` | 指定 `PrimaryAssetId` の Rule をメモリ内で一時的に上書き（`SetPrimaryAssetRules`、非永続） |
| `PrimaryAssetLoad` | `PrimaryAsset` を明示的にメモリへロード（`LoadPrimaryAsset`） |
| `PrimaryAssetUnload` | `PrimaryAsset` を明示的にメモリからアンロード（`UnloadPrimaryAsset`） |

#### マテリアル編集

| Capability | 有効になる操作 |
|---|---|
| `MaterialGraphEdit` | Material グラフへのノード追加・削除・接続、マテリアルのコンパイル |
| `MaterialParameterEdit` | Material パラメータ値とデフォルト値の変更 |
| `MaterialCustomNodeEdit` | `AddMaterialNode` の `ExpressionClass` が `UMaterialExpressionCustom` / `UMaterialExpressionCustomOutput`、またはそのいずれかの派生クラス（任意の HLSL を含められる）のとき、どのモジュール由来かに関わらず必要。この変更以前から登録されていたが、これまでどのコマンドも要求していなかった |
| `MaterialCustomTypeEdit` | `AddMaterialNode` の `ExpressionClass` がエンジン組み込みモジュール（`Engine` / `RenderCore` / `MaterialEditor` / `Landscape`）以外 — プロジェクトやプラグインが定義した `UMaterialExpression` 派生クラス — のとき必要。プロジェクト定義かつカスタム HLSL のクラスは `MaterialCustomNodeEdit` とあわせて両方が必要 |
| `MaterialUnappliedEditorChangeApply` | Material の書き込みのコマンドのうち Apply するもの（`AddMaterialNode`・`DeleteMaterialNode`・`ConnectMaterialPins`・`DisconnectMaterialPins`・`SetMaterialParameterValue`）と `CompileMaterial` が、開いた Material エディタにまだ適用していない変更があっても、作業コピーをアセットへ適用できるようにする。適用は作業コピーを丸ごと写すので、その変更（人の編集、または先の書き込みが作業コピーに残したもの）もコマンドの結果と一緒に確定する。既定で拒否。付与が無くてもコマンドは成功し、結果を作業コピーに残す（`EditorSync.ApplyDeferredReason: UnappliedEditorChanges`、`WorkingCopyOnly: true`）。そのとき `EditorSync.ApplyRequiredCapability` にこの Capability の名前が入る。コンパイルエラーがあれば、付与があっても `CompileErrors` で Apply を止める。`ArrangeMaterialGraph` と `RefreshMaterial` は Apply しないので、効かない。[コマンド — Material](commands.md#uaipeditormaterial) を参照 |

[Material Instance のコマンド](commands.md#material-instance-の上書きとカーブアトラスのパラメーター) は、Material の Capability ではなくプロパティの Capability を使います。`SetMaterialInstanceOverrides` は `PropertyEdit`（参照を変えうる指定では `PropertyReferenceEdit` も）、`SetMaterialInstanceCurveAtlasParameter` は常に両方が必要です。`GetMaterialInstanceOverrides` と `GetMaterialInstanceCurveAtlasParameter` は `EditorInspect` が必要で、PIE の間も使えます。`PropertyEdit` と `PropertyReferenceEdit` は既定で拒否です。

> **Note**: `MaterialCustomNodeEdit` / `MaterialCustomTypeEdit`、（上の [Blueprint・AnimBlueprint 編集](#blueprintanimblueprint-編集) にある）`AnimBlueprintCustomTypeEdit`、（下の [Motion Matching / Pose Search 編集](#motion-matching--pose-search-編集) にある）`MotionMatchingCustomTypeEdit`、（下の [Sequencer 編集](#sequencer-編集) にある）`SequencerCustomTypeEdit`、（下の [ControlRig 編集](#controlrig-編集) にある）`ControlRigCustomTypeEdit`、（下の [AI システム](#ai-システム) にある）`BehaviorTreeCustomTypeEdit` / `BehaviorTreeExternalBehaviorNodeEdit` / `BlackboardReferenceKeyTypeEdit`、（下の [StateTree 編集](#statetree-編集) にある）`StateTreeCustomTypeEdit`、（下の [SoundCue 編集](#soundcue-編集) にある）`SoundCueCustomTypeEdit`、（下の [ゲームプレイシステム](#ゲームプレイシステム) にある）`EnhancedInputCustomTypeEdit`、および（下の [オプショングラフエディタ](#オプショングラフエディタ) にある）`MetaSoundCustomTypeEdit` / `EQSCustomTypeEdit` / `EQSDelegatedGeneratorEdit` / `WorldConditionsCustomTypeEdit` / `ConversationCustomTypeEdit` は、ゲートされた型のノードを追加するときだけでなく、その既存ノードに触るあらゆる操作 — 編集・接続・切断・コンパイル・Reparent・削除 — でも同じ Capability があらためて確認されます。⚠️ この変更以前は、こうしたノードの削除・切断は無条件でゲートされていませんでした。もう追加できない型であることは、それ自体では既存ノードを削除・切断できない理由にはなりません。詳細は [コマンドリファレンス — Capability でゲートされたカスタム型](commands.md#capability-でゲートされたカスタム型) を参照してください。

#### DataTable 編集

| Capability | 有効になる操作 |
|---|---|
| `DataTableRowEdit` | DataTable アセットへの行追加・変更 |
| `DataTableRowDelete` | DataTable アセットからの行削除 |
| `DataTableImport` | DataTable アセットへの CSV/JSON データインポート |

#### 物理アセット編集

| Capability | 有効になる操作 |
|---|---|
| `PhysicsAssetEdit` | Physics Asset のシェイプと制約の追加・削除・変更。`SetBodyPhysicsMode` と `SetBodyMassScale` にも `PhysicsAssetBodyEdit` とあわせて必要 |
| `PhysicsAssetBodyEdit` | Physics Asset ボディの追加・削除およびボディプロパティの変更（PhysicsMode、MassScale、CollisionProfile、Damping、Offset）。`SetBodyPhysicsMode` と `SetBodyMassScale` は `PhysicsAssetEdit` も必要 |

#### Skeleton / SkeletalMesh 編集

| Capability | 有効になる操作 |
|---|---|
| `SkeletonAssetEdit` | Skeleton アセットのソケット・バーチャルボーン・BlendProfile の追加・削除・変更 |
| `SkeletalMeshMaterialEdit` | SkeletalMesh のマテリアルスロットの割り当て・置換 |

#### Unified Animation Framework（UAF）編集 🧩

Engine 本体の `UAF` プラグインが必要で、無効な場合は以下のコマンドは一切登録されません。**この 3 つの Capability でゲートされるコマンドはすべて `Stability: Experimental` です** — UAF プラグイン自体がエンジン側の Experimental 機能であり、将来のエンジンリリースで API が予告なく変わりうるためです。`UAFReferenceEdit` と（上記の）`AnimBlueprintReferenceEdit` は別々にゲートされています — 前者は UAF ピン参照、後者は Anim Blueprint 上の実装済みインターフェース参照・埋め込みグラフ参照と、指す対象が異なるためです。`AddUAFGraphNodeToAnimBlueprint`（UAF グラフを Anim Blueprint に埋め込むコマンド）は上記の Anim Blueprint 系 Capability でゲートされ、この 3 つでは制御されません。

| Capability | 有効になる操作 |
|---|---|
| `UAFGraphEdit` | UAF アセットのグラフ・変数・コンパイル編集（`AddUAFGraphNode` / `RemoveUAFGraphNode` / `ConnectUAFPins` / `DisconnectUAFPins` / `SetUAFPinValue` / `AddUAFVariable` / `RemoveUAFVariable` / `AddUAFEventGraph` / `ArrangeUAFGraph` / `CompileUAFAsset`） |
| `UAFCustomTypeEdit` | 追加・接続・切断・削除操作が対象とする RigVM Unit 構造体またはアニメーション Trait が、フレームワーク自身のパッケージ由来でないとき必要 — オプションの UAF サブプラグイン・プロジェクトモジュール・その他このセット外から提供された型。`GetAvailableUAFUnitStructs` と `GetAvailableUAFTraits` は各エントリに必要な Capability を報告する |
| `UAFReferenceEdit` | `SetUAFPinValue` と `AddUAFVariable` で、オブジェクトやクラスへの参照、ソフト参照のパス、型を選べる構造体を含み得る型に必要です。変数の型の制限は引き続き適用されます。 |

#### Geometry Collection（Chaos Destruction）編集

読み取り専用の観測コマンド（`GetGeometryCollectionInfo`・`GetGeometryCollectionClusterInfo`・`GetGeometryCollectionDestructionSettings`）は DefaultAllow の `EditorInspect` です。読み取り専用の `SelectGeometryCollectionBones` も同じく `EditorInspect` ですが、追加で `Fracture` プラグインが必要です — 詳細は [Commands Reference](commands.md) を参照してください。書き込み系はリスクの性質ごとに 3 つの capability へ分割されています: アセットの作成・マージ、ボーンのフラクチャ・マージ・削除・分割・検証（いずれも破壊的なジオメトリ操作）、それ以外（クラスタ階層・ジオメトリ属性・ダメージ設定）。

| Capability | 有効になる操作 |
|---|---|
| `GeometryCollectionCreate` | Static Mesh から新規 `UGeometryCollection` を作成（`CreateGeometryCollectionFromStaticMesh` 🧩、`GeometryCollectionPlugin` が必要）、および片方のコレクションのジオメトリをもう片方へマージ（`MergeGeometryCollectionAssets`、プラグイン依存なし） |
| `GeometryCollectionTopologyEdit` 🧩 | コレクションをフラクチャ（`FractureGeometryCollectionUniform` / `Voronoi` / `Plane` / `Slice` / `Brick` / `WithMesh` / `WithMeshArray`）、ボーンのマージ・削除（`MergeGeometryCollectionBones`・`DeleteGeometryCollectionBranch`）、微小ジオメトリのマージ（`FixGeometryCollectionTinyGeometry`）、非連結アイランドの分割（`SplitGeometryCollectionIslands`）、構造的不整合のクリーンアップ（`ValidateGeometryCollection`）— 計 12 コマンド、いずれも `Fracture` プラグインが必要 |
| `GeometryCollectionEdit` | ボーンのクラスタ階層編集（`ClusterGeometryCollectionBones`・`UnclusterGeometryCollectionBones`・`RenameGeometryCollectionBone`）、ジオメトリの表示 / 派生データ属性編集（可視性・マテリアル・法線・凸包・分解ビュー・ボーンカラー）、ダメージモデル / クラスタリング設定（`SetGeometryCollectionDestructionSettings`）— 計 11 コマンド。`AutoClusterGeometryCollection` と属性編集系 6 コマンド（🧩 印）は追加で `Fracture` プラグインが必要、残る 4 コマンドにプラグイン依存は無い |

#### Motion Matching / Pose Search 編集

| Capability | 有効になる操作 |
|---|---|
| `MotionMatchingAssetEdit` 🧩 | PoseSearch Schema アセットへのチャンネル・互換 Skeleton の追加・削除・並べ替え・設定、PoseSearch Database アセットへのアニメーション追加・削除、データベーススキーマ・アニメーション設定・Normalization Set 所属の変更、データベースインデックスビルドの開始（`PoseSearch` プラグイン必須）。`SetPoseSearchSchemaChannelProperty` で構造体・コンテナを書き込むにはさらに `PropertyStructuredEdit` が必要。参照を内包する型は一律拒否され、これを解除できる Capability は存在しない |
| `MotionMatchingCustomTypeEdit` 🧩 | チャンネルクラス、または書き込み対象のチャンネルプロパティを宣言するクラスが `/Script/PoseSearch` 以外（プロジェクトモジュール、プラグインモジュール、Blueprint 生成クラス）の場合、`MotionMatchingAssetEdit` に加えて必要。1 つの名前が両方の面をカバーするのは意図的 — プロジェクト自身のチャンネルは自分自身のプロパティを宣言するため、プロパティ面に別の Capability を要求する理由がない。そのようなクラスが指定された場合の `AddPoseSearchSchemaChannel` と、対象のチャンネルまたは書き込み対象プロパティを宣言するクラスがそれに該当する場合の `RemovePoseSearchSchemaChannel` / `MovePoseSearchSchemaChannel` / `SetPoseSearchSchemaChannelProperty` / `StartPoseSearchDatabaseIndexBuild` をゲートする — 削除はそれが持ち去るネストしたサブツリー全体について、移動は移動対象のチャンネル自身のクラスのみについて、インデックスビルドの開始は対象 Schema が保持する全チャンネルクラスについて判定される。Schema に既に置かれているプロパティへの書き込みにも必要 — これは既存の制限の維持ではなく新規の制限であり、この Capability が存在する以前は、プロジェクト定義チャンネルのプロパティは宣言クラスに関する Capability チェックなしに書き込めていた。Blueprint 生成のチャンネルクラスは、何を保有していても拒否される — このドメインが解禁できる種類のカスタム型ではない。リクエストで指定された型（または対象から見つかった型）から判定されるため、いかなるハンドラの宣言済み `RequiredCapabilities` にも現れない。このドメインには「危険な型」用の対になる Capability は存在しない — チャンネルクラスの `Finalize` / `BuildQuery` / `IndexAsset` はそのクラスの作者が書いたコードであり、リクエストが持ち込むものではない。[コマンド — UAIP.Editor.MotionMatching](commands.md#uaipeditormotionmatching-) を参照 |

#### Chooser テーブル編集

chooser テーブルの読み取りは DefaultAllow（`EditorInspect`）であり、`UAIP.Editor.Chooser` の読み取り系 8 コマンドはそれ以外を必要としない。書き込みはすべて `ChooserTableEdit` を必要とする。残り 3 つはリクエストが実際に何を指定したかから呼び出しごとに判定されるため、いかなるハンドラの宣言済み `RequiredCapabilities` にも現れない。

| Capability | 有効になる操作 |
|---|---|
| `ChooserTableEdit` 🧩 | `UAIP.Editor.Chooser` の全書き込み — 行・列の追加/削除/移動、セルの書き込み、行の結果またはテーブルのフォールバック結果の差し替え、列の入力バインディングの設定、行の無効化、テーブルのコンパイル（`Chooser` プラグインが必要）。書き込みはプレイセッション実行中および `/Game/` 外のアセットに対して拒否される |
| `ChooserCustomTypeEdit` 🧩 | 列の型・結果の型・入力バインディングの型が、本ドメインが標準で提供するモジュール群の外から来ている場合、`ChooserTableEdit` に加えて必要。書き込む型だけでなく、すでにテーブルに入っている型についても判定されるため、そのような型を保持しているものを削除・移動する場合にも必要になる。`SetChooserTableCell` は、リクエストがその列の型を変更するかどうかに関わらず列自身の型について判定する。`ListChooserColumnTypes` / `ListChooserResultTypes` / `ListChooserInputTypes` が、型ごとに `Admission` として「その型を指定した呼び出しにこれが必要かどうか」を報告する |
| `ChooserReferenceEdit` 🧩 | オブジェクト参照を保持できる型に対して値を指定する場合、`ChooserTableEdit` に加えて必要 — そのような列のセル、そのような結果型への `ResultValue`、そのようなバインディング型への `InputValue`。値の内側の `_structType` に書いた型も対象で、参照そのものを書かなくても必要。空のオブジェクト（`{}`）には不要だが、`AddChooserTableRow` の `ResultValue` では必要（[詳細](commands.md#chooser-value-checks)） |
| `ChooserFunctionBindingEdit` 🧩 | プロパティチェーンが、プレーンなプロパティではなく評価パスが呼び出す関数へ解決される場合、`ChooserTableEdit` に加えて必要。`CompileChooserTable` は、テーブルが既に保持するバインディングのいずれかがそのように解決される場合に必要となる（コンパイルは全バインディングを同じ解決器に通すため）。chooser エディタが関数を提示しないバインディング経由で関数に到達するチェーンは、Capability では解除できない `NotAllowed` として拒否される |

[コマンド — UAIP.Editor.Chooser](commands.md#uaipeditorchooser-) を参照。

#### AnimNotify 編集

| Capability | 有効になる操作 |
|---|---|
| `AnimNotifyEdit` | 通知トラックの追加・削除、`UAnimSequence` / `UAnimMontage` / `UAnimComposite` 上の AnimNotify・AnimNotifyState エントリの追加・削除・編集、無効な通知 guid の修復。`UAIP.Editor.AnimSequence` の全編集系コマンドで必須 |
| `AnimNotifyReferenceEdit` | `SetAnimNotifyProperty` が、あらゆる種類の参照（オブジェクト / クラス / ソフト / ウィーク / レイジー / インターフェース参照、デリゲート、フィールドパス）であるか、それを内包するプロパティへ書き込む場合に `AnimNotifyEdit` に加えて必要。構造体・コンテナの書き込みにはさらに `PropertyStructuredEdit` が必要 |

#### Fab

複数の権限を必要とする操作は、すべてを許可してください。権限を付与しても、[Fab の利用条件](commands.md#uaipeditorfab)を満たさない操作は実行できません。

下の表までの説明は `UAIP.Editor.Fab` のコマンドのものです。公式ツールには[別の条件](#公式の-fab-ツールでの導入)があります。

`IInstallIdentity` は標準で 1 件登録されます。未登録または複数登録の場合、導入も照会もできません。導入は、Windows で本人を確認できない場合と確認を取り消した場合にも拒否します。利用者・プロジェクト・アカウントが一致しない場合は、導入も照会も拒否します。本人確認としての Windows Hello の承認は、エディタを閉じるまで有効で、照会では確認を出しません。再開前に要求内容、利用者、プロジェクト、匿名の主体または Fab アカウント、セッション、権限を再照合します。一致しなければ承認は無効です。

規約への同意は Capability とは別管理です。既定では、無料素材ごとにユーザーが確認します。ユーザー自身で規約の許可期間を延ばすことも、運用者が ini で事前に同意することもできます（[無料素材の確認](commands.md#uaipeditorfab)）。エージェントは、UAIP のコマンドで同意ダイアログを操作することも、これらの設定を変更することもできません。ただし、ファイルを直接編集できるエージェントが ini や保存済みの同意ファイルを書き換えることは、UAIP では止められません。

隔離されたインポートプロセスに付与される Windows 権限は 3 つ（レジストリの読み取り、COM、エンジンの読み取り）だけです。ネットワークには接続できず、書き込みも専用の作業フォルダ内に限られます。

元の権限が 1 つでも失効すると、結果全体を非開示にします。全権限の回復後に `GetInstallStatus` で再照会してください。照会結果を成果物として保存できるのは、取得時に本人と権限を再確認できる保存先がある場合だけです。

| Capability | 有効になる操作 |
|---|---|
| `FabCatalogRead` | 商品・販売者の検索と商品情報の取得。認証版には `FabLibraryRead` も必要です。 |
| `FabLibraryRead` 🧩 | 所持品の検索、認証版カタログ、認証付き導入へのアカウント利用。 |
| `FabSessionControl` 🧩 | ブラウザーでのログイン開始（[設定](#fab-へのサインイン)も必要）。公式の Fab ツールによる保存済みサインインの復元も許可します。 |
| `FabAssetCreate` | 各導入と状況照会。認証付き導入には `FabLibraryRead` も必要です。照会では本人と元の全権限を再確認します。 |
| `FabPluginExecute` 🧩 | プラグイン導入に伴うコードの実行。`FabAssetCreate` と `FabLibraryRead` も必要です。公式ツールでの導入は、すべてこの権限が必要です。 |
| `FabUnisolatedAssetCreate` 🧩 | 公式の Fab ツールでの**隔離されない**導入。`ToolsetExecute`・`FabAssetCreate`・`FabLibraryRead`・`FabPluginExecute` と、[`AllowedUncheckedTextToolsetTools`](#uaip-が入力を確かめられないツール) の行も必要です。 |

#### Fab へのサインイン

公式の [`FabSignIn`](commands.md#公式の-fab-ツール) と [`UAIP.Editor.Fab.StartSignIn`](commands.md#uaipeditorfab) には、`FabSessionControl` と設定 [`AllowSignInCodeLogging`](config.md#公式の-fab-ツールのログ設定) が必要です。設定の既定は無効で、有効にするまで両方とも `PolicyViolation` を返し、ブラウザーは開きません。

有効にすると、サインインの確認用コードがエディタのログに残ることがあります。ログはエージェントもログ取得コマンドで読めます。承認が済む前にそのコードを読んだ人が自分のアカウントで承認すると、エディタが別の人としてサインインするおそれがあります。Fab のタブから始めたサインインでは、この設定で防ぐことはできません。保存済みサインインの復元には、この設定は要りません。

#### 公式の Fab ツールでの導入

[`InstallFabListing`](commands.md#公式の-fab-ツール) は、出品者のファイルを**開いているプロジェクトへ直接書き込みます**。`ToolsetExecute`・`FabAssetCreate`・`FabLibraryRead`・`FabPluginExecute`・`FabUnisolatedAssetCreate` と、設定 [`AllowToolsetSignedUrlLogging`](config.md#公式の-fab-ツールのログ設定)、行 `+AllowedUncheckedTextToolsetTools=FabToolset.FabToolset/InstallFabListing`（[UAIP が入力を確かめられないツール](#uaip-が入力を確かめられないツール)）が必要です。次を受け入れられる場合だけ許可してください。

- **プロジェクトのフォルダー全体に書き込まれることがあります。** `Config/`（UAIP の安全設定を含む）、`Source/`、`Plugins/`、AI エージェントや IDE の設定も含みます。UE 5.9 では、素材パックだけでもこれらすべてに届きます。
- **素材パックだけでもコードが動くことがあります。** UE 5.8 でも同じです（`Content/Python/` の起動スクリプトなど）。
- **既知の制限: 導入した商品は UAIP の権限を書き換えられ、UAIP はこれを防ぎません。** 書き換わった権限は、`AllowCapabilityReload=True` で `UAIP.Core.ReloadCapabilities` を呼んだとき、エディタを再起動したとき、または同じプロジェクトから起動した別プロセス（別プロセスのプレイなど）で効きます。
- **導入の後は、この 3 つの操作と AI エージェントの再起動の前に、バージョン管理で差分を確認してください。**
- `glb` や `fbx` などの商品は `/Game/Fab/<title>` に入ります（`<title>` は引数 `title`）。**同じ名前のフォルダーにあるアセットは上書きされることがあります。**
- エディタが依頼を受け付けた後は、プレイを始めても `DisableSave` を有効にしても、取り込みは止まりません。
- 導入の途中で別の人が Fab にサインインすると、その人の所有権で進むことがあります。

UAIP は購入や代理同意を行いません。商品の題名と説明文は外部の文です。

#### MetaHuman キャラクター編集

以下の Capability はいずれも `MetaHumanCharacter` プラグインを必要とします。コマンド数ではなくリスクの性質で分割しています — アセットの新規作成、ディスク上のファイル読み込み、数分かかる合成処理の開始、外部サービスへのデータ送信、失敗時にアセットを削除するビルドの実行は、それぞれ個別に判断すべき事項だからです。

| Capability | 有効になる操作 |
|---|---|
| `MetaHumanAssetCreate` 🧩 | MetaHuman キャラクターアセットの新規作成 — ネイティブ `CreateMetaHumanCharacter` とブリッジ `Toolset.Editor.MetaHuman.Create`。汎用の `UAIP.Editor.Assets.CreateAsset` も、この Capability がない限り `UMetaHumanCharacter`（およびその派生クラス）に対しては拒否されるため、DefaultAllow の `AssetCreate` で迂回することはできません |
| `MetaHumanEdit` 🧩 | 既存キャラクターへのローカルな変更すべて — 体型制約・体型、肌・眼・メイク・ヘッドモデル・顔評価設定、顔の造形とランドマーク編集、コンフォーム / フィッティング、ワードローブスロットの割り当て、プレビュービューポート設定、ビルド前提条件の確認と状態ポーリング、`ReleaseEditSession` — に加え、編集セッションを必要とするため読み取り専用を宣言できない読み取り系コマンド。`Create` を除く全ての `Toolset.Editor.MetaHuman.*` ブリッジコマンドもこの Capability でゲートされます |
| `MetaHumanFileImport` 🧩 | OS ファイルシステム上の顔 DNA ファイルの読み込み — `ImportFaceFromDna`・`FitFaceFromBodyWithEyesTeethDna`。読み込むファイルはエンジン側パーサへ渡される信頼できないバイナリであるため、通常の編集とは別にゲートしています |
| `MetaHumanTextureSynthesisExecute` 🧩 | 高解像度フェイステクスチャ合成の開始 — `RequestTextureSources`。数分間実行され結果をディスクへ書き出すため、通常のパラメータ編集とはまとめて付与しません |
| `MetaHumanCloudRigExecute` 🧩 | フェイスリグ生成の開始 — `RequestAutoRigging`。⚠️ 本モジュールで唯一、キャラクターデータを外部サービス（Epic のクラウドリギングサービス）へ送信するコマンドであるため、常に明示的な判断を必要とします |
| `MetaHumanBuild` 🧩 | MetaHuman アセットビルドパイプラインの実行 — `BuildMetaHuman`。ビルド完了までゲームスレッドをブロックし、失敗時には作成したアセットを削除するため、応答性と破壊性の両面を持ちます |

#### UMG / Widget 編集

| Capability | 有効になる操作 |
|---|---|
| `WidgetTreeEdit` | UMG Widget Blueprint のウィジェット追加・削除・親子変更 |
| `WidgetVariableEdit` | ウィジェット変数の追加・削除 |
| `WidgetAnimationEdit` | Widget Animation の作成・アニメーショントラックの追加 |
| `WidgetBindingEdit` | プロパティバインディングの追加・削除 |
| `WidgetPropertyEdit` | `SetWidgetProperties` で Widget Blueprint のウィジェットのプロパティ（TextBlock の Text、SpinBox の範囲など）を書き込む。参照である値・参照を含む値にはさらに `PropertyReferenceEdit`、単純な値の集合に入らない構造体とコンテナには `PropertyStructuredEdit` が必要 — 書き込みの最中に各プロパティの型から決まる。[Level / アクター / プロパティ編集](#level--アクター--プロパティ編集) の Note を参照。パスワード欄を普通の欄に変える（`IsPassword` を true から false にする）には `AllowSecretValueRead` と `SecretValueRead` も必要 — [秘密値の平文での読み取り](#秘密値の平文での読み取り) を参照。プロパティの読み取り（`GetWidgetProperties`）は `EditorInspect` だけでよい |
| `WidgetSlotReferenceEdit` | `SetSlotProperties` が、あらゆる種類の参照（オブジェクト / クラス / ソフト / ウィーク / レイジー / インターフェース参照、デリゲート、フィールドパス）であるか、それを（どの深さであれ）内包するスロットプロパティへ書き込む場合に必要。書き込み実行時にプロパティの型から決まるため `SetSlotProperties` の宣言する `RequiredCapabilities` には現れない — [Level / アクター / プロパティ編集](#level--アクター--プロパティ編集) の Note を参照。構造体・コンテナの書き込みにはさらに `PropertyStructuredEdit` が必要 |

#### Sequencer 編集

| Capability | 有効になる操作 |
|---|---|
| `SequencerStructureEdit` | トラック・セクションの追加・削除、再生範囲の設定。`UAIP.Editor.Assets.CreateAsset` / `OpenAsset` / `CloseAsset` でレベルシーケンスを作成・開閉するときと、シーケンスの中の部品をプロパティのコマンドで書くときにも必要（[コマンド — シーケンスの中の部品を書く](commands.md#シーケンスの中の部品を書く)） |
| `SequencerKeyframeEdit` | Sequencer チャンネルへのキーフレーム追加・削除・値編集。タイムワープや再生速度のカーブ、チャンネルの上書き、キーの代理をプロパティのコマンドで書くときにも必要 |
| `SequencerBindingEdit` | Level Sequence へのアクター Possessable バインドの追加・削除。カスタムバインディングの設定をプロパティのコマンドで書くときにも必要 |
| `SequencerPlaybackControl` | Sequencer 再生状態の制御（Play、Pause、SetPlayheadFrame、SetPlaybackSpeed、SetLoopMode）。ControlRig の選択・視点のコマンド `SelectControl`・`SelectMirroredControls`・`ClearControlSelection`・`FrameControlSelection`（`Toolset.Editor.ControlRig.*` ブリッジ）にも必要。⚠️ この 4 本は以前は `EditorInspect` だけで動いていました。今は ReadOnly モードで断られますが、Play / Simulate セッション中も動きます |
| `SequencerFBXExport` | `ExportFBXFromRig`（ブリッジ `Toolset.Editor.ControlRig.ExportFBXFromRig`）で ControlRig のアニメーションを FBX ファイルに書き出す。⚠️ 許可すると、呼び出し側が指定した任意のパスへの書き込みを許可することになります。ReadOnly モードと Play / Simulate セッション中は断られます。以前は `EditorInspect` だけで動いていました |
| `SequencerPropertyEdit` | `UMovieSceneSection` プロパティの読み書き。書き込みには、`SetSectionProperty` でもほかのプロパティのコマンドでも `SequencerStructureEdit` が併せて必要 |
| `SequencerFunctionBindingEdit` | シーケンスが呼び出す関数を選ぶ設定の書き込み。Director Blueprint の条件のデータ、Director Blueprint で決めるスポーナブルと差し替え可能なバインディング、イベントのリピーターのセクションのイベントが対象。書くオブジェクトの Capability に加えて必要 — [コマンド — シーケンスの中の部品を書く](commands.md#シーケンスの中の部品を書く) |
| `SequencerCustomTypeEdit` | シーケンスの中の独自の型を作る・変える・消すために必要。独自の型は、信頼するモジュールの外のクラスのトラック・セクション・トランジション・Decoration・条件・イージング関数などです（プロジェクトやプラグインのクラス、Blueprint の生成クラス、一覧に無いエンジンのプラグイン）。**Control Rig のトラックとセクションは独自の型**なので、シーケンスへ書き込む Control Rig のコマンドとツールは既定で断られます。専用コマンドとミキサーのツールは呼び出しで変わるもの全部を、Control Rig の Toolset のツールは対象によらず、プロパティの書き込みは書くものを確認します（[コマンド — 専用コマンドと独自の型](commands.md#専用コマンドと独自の型)、[シーケンスの中の部品を書く](commands.md#シーケンスの中の部品を書く)）。`SequencerStructureEdit` や `SequencerKeyframeEdit` など、コマンドのほかの Capability に**追加で**必要です。⚠️ **Capability は 1 つだけです。Control Rig のために付けると、プロジェクト独自の型を含むほかの独自の型もすべて許可されます。** `UMovieSceneSubTrack`・`UMovieSceneCinematicShotTrack`・`UMovieSceneEventTrack` は、何を付けても `AddTrack` から追加できません。信頼するものを削除するときは、中に独自の型が無ければ Capability は要りません。対になる「危険な型」の Capability はありません |

#### ControlRig 編集

| Capability | 有効になる操作 |
|---|---|
| `ControlRigHierarchyEdit` | ControlRig ヒエラルキーの Control 要素・ボーン・Null の追加・削除・トランスフォーム設定 |
| `ControlRigGraphEdit` | RigVM グラフへのノード追加・削除・ピン接続、ControlRig のコンパイル |
| `ControlRigBlueprintCreate` | `CreateAsset` 経由での Control Rig アセット作成（どちらの形式も。[Control Rig アセットの形式](commands.md#control-rig-アセットの形式) を参照）。この判定は、形式とプロジェクト設定の一致の確認や既存アセットの確認より先に行われるため、権限が無い場合はそちらが先に報告されます。この確認はプロセス全体ではなく呼び出し元セッションに対して行われるようになったため、この Capability を拒む role に紐づいたセッションは、従来通っていたところで拒否されます（`PolicyViolation`）。リクエストが `FactoryParams.ParentClass` で名指しする親クラスは別の問題です — 下の `ControlRigCustomTypeEdit` を参照 |
| `ControlRigComponentEdit` | ヒエラルキー要素に付くコンポーネント（`FRigBaseComponent` 派生構造体）の追加・削除・改名・付け替え・内容の書き換え — `UAIP.Editor.ControlRig` の汎用コンポーネントコマンドと、`UAIP.Editor.ControlRig.Dynamics` / `UAIP.Editor.ControlRig.Physics` のすべての書き込みが対象。1 つの capability でまとめているのは意図的で、初期内容付きでコンポーネントを作る経路は既存コンポーネントの内容を置き換える経路と同じインポート処理に到達するため、個別に付与できると一方が他方の検査を迂回する手段になる |
| `ControlRigOffMenuVariableTypeEdit` | Control Rig エディタの変数型メニューには無いが、変数としては動く型（BlueprintType でない構造体・列挙型・クラス、Control Rig のグラフのスキーマが受けない型）を、ネイティブの `AddVariable` と `ChangeVariableType` で使えるようにします。既定で拒否。無いときは `CapabilityNotAvailable`（明示的に禁止していれば `PolicyViolation`）で拒否します。動く変数にならない型（テキスト、64 ビット整数、インターフェース、実行ピン・実行コンテキストの構造体、スケルトンや置き換えられた型、レベルスクリプトのクラス、更新されていないユーザー定義構造体。非推奨のクラスは下の `ControlRigDeprecatedClassVariableTypeEdit` を参照）の拒否は解除しません。Toolset ブリッジはこれを判定せず、拒否を解除しません。UE 5.7 では、クラス型はセッションの Capability に関わらず `UnsupportedOperation` です。この種の型には Get / Set ノードを置けないものもあります — [コマンド — 変数の型](commands.md#変数の型名前とエディタに届く前の検証) を参照 |
| `ControlRigDeprecatedClassVariableTypeEdit` | UE 5.8 以降で、ネイティブの `AddVariable` と `ChangeVariableType` が非推奨のクラスを変数の型に使えるようにします。既定で拒否。無いときは `CapabilityNotAvailable` と `Result.Reason: DeprecatedControlRigVariableClass` で拒否します（運用者が明示的に拒否していれば `PolicyViolation` と `Result.Reason: DeprecatedControlRigVariableClassDenied`）。以前は `InvalidParams` で拒否していました。片方を許してももう片方を許すことにならないよう、`ControlRigOffMenuVariableTypeEdit` とは分けてあります。Toolset ブリッジはこれを判定せず、拒否を解除しません。Control Rig の変数型メニューが出さない基本型（テキスト、64 ビットなどのサイズ付き整数、素のバイト）は、どの Capability でも解除しません。エンジンが動く変数を作れないため、ネイティブのコマンドは `InvalidParams` と `Result.Reason: UnsupportedControlRigVariableBasicType` で拒否します。更新されていない、または新しい版に置き換わったユーザー定義構造体は、セッションの権限にかかわらず `InvalidParams` と `Result.Reason: StaleControlRigVariableStruct` で拒否します。構造体を保存・コンパイルして最新にしてから呼び直してください。UE 5.7 ではこの Capability は効かず、非推奨のクラスは `InvalidParams`（`Result.Reason` なし）のままです — [コマンド — 変数の型](commands.md#変数の型名前とエディタに届く前の検証) を参照 |
| `ControlRigUnverifiedPinValueRead` | `GetPinValue` が、秘密かどうかを判定できなかったピン（`UnverifiedMaskedFields` に載るもの。例: 関数グラフのローカル変数や入力引数を読む変数ノードの値ピン）の平文を `SecretFieldValues` で返せるようにする。秘密の値の設定の 3 層（[秘密値の平文での読み取り](#秘密値の平文での読み取り) を参照）に加えて要る。既定で拒否。無いときは値を伏せたまま、`SecretValuesWithheldReason` に `SecretValuesWithheldUnverified` を付ける。問うのはそのようなピンのときだけで、3 層が平文を許しているときに限る。Toolset ブリッジ `Toolset.Editor.ControlRig.GetPinValue` も同じように判定する |
| `ControlRigCustomTypeEdit` | RigVM unit 構造体または rig ヒエラルキー component 構造体が、このドメインの受け入れる 7 モジュール（`/Script/ControlRig` / `/Script/ControlRigDynamics` / `/Script/ControlRigPhysics` / `/Script/ControlRigSpline` / `/Script/ControlRigModules` / `/Script/AnimationCore` / `/Script/Engine`）の外に由来する場合に必要 — プロジェクトやプラグインが宣言した構造体が該当します。`AddGraphNode` / `AddComponent` だけでなく、そうした構造体の既存ノード・既存コンポーネントに対するその後の操作すべてをゲートします。このドメインには「危険な型」用の別 Capability は存在せず、control type はゲートされません。`Deprecated` / `Hidden` が付いた構造体はどの Capability を持っていても拒否されます。[コマンドリファレンス — UAIP.Editor.ControlRig](commands.md#uaipeditorcontrolrig) を参照。`CreateAsset` の `FactoryParams.ParentClass` で名指しする親クラスもこの Capability の対象です。エンジン同梱の親クラスはすべて上記 7 モジュール内にあるため従来どおり権限不要で、Capability が要るのは、プロジェクトやサードパーティプラグインが宣言するネイティブの `UControlRig` 派生クラスと、プロジェクト内の Control Rig ブループリントの生成クラス（`/Game/….CR_Foo_C`）です。⚠️ この経路だけは、拒否が `CapabilityNotAvailable` ではなく `InvalidParams` で返り、不足している Capability 名はメッセージ本文に入ります — [コマンド — Capability でゲートされたカスタム型](commands.md#capability-でゲートされたカスタム型) を参照 |

#### AI システム

| Capability | 有効になる操作 |
|---|---|
| `BehaviorTreeGraphEdit` | Behavior Tree グラフへのノード追加・削除・プロパティ設定 |
| `BlackboardEdit` | Blackboard キーの追加・削除 |
| `BehaviorTreeCustomTypeEdit` | 型がこのドメインの出荷物の外から来た場合に、`BehaviorTreeGraphEdit` または `BlackboardEdit` に加えて必要です。このドメインが型を受理する 3 か所すべてを対象とし、受け入れモジュールはそれぞれ異なります — `/Script/AIModule` / `/Script/AITestSuite` 以外のノードクラス、`/Script/AIModule` / `/Script/Engine` 以外のクラスが宣言したノードプロパティ、`/Script/AIModule` 以外の Blackboard キー型。プロジェクトのモジュール、プラグインのモジュール（`GameplayBehaviorSmartObjects` などエンジンプラグインを含む）、Blueprint 生成クラスが該当します。そうした型が名指しされたときの 4 つの `Add*` ノードコマンドと `AddBlackboardKey`、対象がそうした型であるときの `RemoveBehaviorTreeNode` / `SetBehaviorTreeNodeProperty` / `RemoveBlackboardKey` をゲートします。コマンドではなくリクエストで名指しされた型（または対象が持つ型）から判定されるため、どのハンドラーの宣言 `RequiredCapabilities` にも現れません |
| `BehaviorTreeExternalBehaviorNodeEdit` | ノードの本体がクラス自身ではない場所にある 5 系統について、`BehaviorTreeGraphEdit` に加えて必要です — 別の Behavior Tree アセットをまるごと実行する `UBTTask_RunBehavior` / `UBTTask_RunBehaviorDynamic` と、サブクラスがエディタで組まれたグラフを持つ `UBTTask_BlueprintBase` / `UBTDecorator_BlueprintBase` / `UBTService_BlueprintBase`。継承で判定し、クラスの出自とは独立に要求されます — これらの系統は `/Script/AIModule` 自身が出荷しているため、クラスを信頼できることは「そのクラスが何を実行するか」について何も語らないからです。⚠️ プロジェクト製の Blueprint ノードは**両方**に該当するため、これと `BehaviorTreeCustomTypeEdit` が同時に必要です。片方だけを付与しても拒否され、もう一方が不足として名指しされます |
| `BlackboardReferenceKeyTypeEdit` | 保持する値が「書き込む側が指す先を選べる参照」である 2 種のキー型について、`BlackboardEdit` に加えて必要です — プロジェクト内の任意の UObject を受け付ける `UBlackboardKeyType_Object` と、クラス名を保持してエンジンに解決させる `UBlackboardKeyType_Class`。これも継承で判定します。`BehaviorTreeExternalBehaviorNodeEdit` とは意図的に別の名前です — 一方は本体が外にあるノード、他方は値の指す先が外にあるキーを守っており、名前を共有すると前者を許可した運用者が知らないうちに後者も許可してしまうためです。`AddBlackboardKey` と `RemoveBlackboardKey` をゲートします。**Blackboard にそうしたキーが宣言されていても、その Blackboard を参照する Behavior Tree 側でこの Capability が要ることにはなりません**ので、通常のツリー編集はこれなしで通ります。[コマンドリファレンス — UAIP.Editor.BehaviorTree](commands.md#uaipeditorbehaviortree) を参照してください |

#### StateTree 編集

| Capability | 有効になる操作 |
|---|---|
| `StateTreeStructureEdit` | StateTree への State 追加・削除、アセットのコンパイル |
| `StateTreeNodeEdit` | Task・Transition の追加・削除、ノードプロパティの編集 |
| `StateTreeCustomTypeEdit` | Task・Evaluator・Enter Condition フィールドが `/Script/StateTreeModule`・`/Script/AIModule`・`/Script/GameplayStateTreeModule` のいずれでもないモジュール由来（プロジェクトのモジュール、プラグインのモジュール、Blueprint 生成クラス）である場合、またはノードプロパティを宣言しているクラス・struct がこの 3 つの外にある場合に、`StateTreeNodeEdit` に加えて必要。そのようなフィールドまたは宣言型が名指しされたときの `AddStateTask` / `AddGlobalTask` / `AddEvaluator` / `AddStateEnterCondition` と 4 つの `Set*Property` コマンド、削除対象がそのようなノードであるときの `RemoveStateTask` / `RemoveGlobalTask` / `RemoveEvaluator` / `RemoveStateEnterCondition` をゲートする。プロパティの書き込みでは、ノード自身のクラスとプロパティの宣言型を 2 つの独立した問いとして確認し、どちらの不足としても名指しされうる。コマンドではなくリクエストで名指しされた型（または削除対象のノードで見つかった型）から決まるため、いずれのハンドラの宣言する `RequiredCapabilities` にも現れない。そのようなフィールドを単に含んでいるだけのアセットのコンパイルには一切要らない — ゲートされるのは、リクエストが名指しした型、またはリクエストが操作対象にした型だけ。[コマンド — UAIP.Editor.StateTree](commands.md#uaipeditorstatetree) を参照。`CreateAsset` の `FactoryParams.SchemaClass` で名指しする Schema クラスもこの Capability の対象です。従来は出自を一切問わずに受け入れていました。⚠️ これにはエンジン同梱の Schema クラスも含まれます。`/Script/MassAIBehavior`・`/Script/GameplayCameras`・`/Script/GameplayInteractionsModule`・`/Script/AvalancheTransition`・`/Script/UAFStateTree` はいずれも上記 3 モジュールの外にあるため、これらの Schema にはこの Capability が必要になります。`/Script/GameplayStateTreeModule` の Schema は従来どおり何も要求しません。⚠️ この経路だけは、拒否が `CapabilityNotAvailable` ではなく `InvalidParams` で返り、不足している Capability 名はメッセージ本文に入ります — [コマンド — Capability でゲートされたカスタム型](commands.md#capability-でゲートされたカスタム型) を参照 |
| `StateTreeParameterReferenceEdit` | `SetStateTreeParameter` が、あらゆる種類の参照であるか、それを内包するルートパラメータ値へ書き込む場合に必要。書き込み実行時にパラメータの `PropertyBag` 値型から決まるため `SetStateTreeParameter` の宣言する `RequiredCapabilities` には現れない — [Level / アクター / プロパティ編集](#level--アクター--プロパティ編集) の Note を参照。構造体・コンテナの書き込みにはさらに `PropertyStructuredEdit` が必要 |

#### SoundCue 編集

| Capability | 有効になる操作 |
|---|---|
| `SoundCueGraphEdit` | SoundCue グラフへのノード追加・削除・接続、プロパティ編集、SoundCue のコンパイル |
| `SoundCueCustomTypeEdit` | mutation が触れる `USoundNode` 派生クラスが `/Script/Engine` の外から来る場合（プロジェクトのモジュール、プラグインのモジュール、Blueprint 生成クラス）に、`SoundCueGraphEdit` に加えて必要。そのようなクラスが名指しされたときの `AddSoundCueNode`、操作対象のノードまたは端点がそのようなクラスであるときの `RemoveSoundCueNode` / `ConnectSoundCuePins` / `DisconnectSoundCuePins` / `SetSoundCueNodeProperty` をゲートする。`CompileSoundCue` はこれを一切要求しない — このコマンド自体はノードクラスを一切名指しせず、cue が既に保持しているクラス群は権限を要求しない別の判定でコンパイルのたびに同じ答えを返すため、プロジェクト製のノードを含む cue でも権限なしでコンパイルし続けられる。グラフのルート出力ノードは `USoundNode` を一切持たないため、どちらの問いによっても判定されない。コマンドではなくリクエストで名指しされた型（または対象で見つかった型）から決まるため、いずれのハンドラの宣言する `RequiredCapabilities` にも現れない。このドメインに「危険な型」に対応する Capability は無い — `USoundNode` 派生クラスは自身のクラス実装に従って音声を処理するだけで、リクエスト自身が持ち込んだコードを実行することは一切ない。[コマンド — UAIP.Editor.SoundCue](commands.md#uaipeditorsoundcue) を参照 |

#### サウンドアセット編集

| Capability | 有効になる操作 |
|---|---|
| `SoundClassEdit` | SoundClass アセットのプロパティ設定・子クラス追加・削除（`SetSoundClassSettings`、`AddSoundClassChild`、`RemoveSoundClassChild`） |
| `SoundAttenuationEdit` | SoundAttenuation の FSoundAttenuationSettings フィールド設定（`SetSoundAttenuationSettings`） |
| `SoundMixEdit` | SoundMix のプロパティ設定・SoundClassAdjuster の追加・更新・削除（`SetSoundMixSettings`、`SetSoundMixAdjuster`、`RemoveSoundMixAdjuster`） |

#### MVVM 編集

| Capability | 有効になる操作 |
|---|---|
| `ViewModelBindingEdit` | WidgetBlueprint への View Binding / View Event の追加・削除・更新、ViewModel プロパティの追加・削除（`AddViewBinding`、`RemoveViewBinding`、`UpdateViewBinding`、`SetViewBindingEnabled`、`SetViewBindingConversionFunction`、`SetViewBindingExecutionMode`、`AddViewEvent`、`RemoveViewEvent`、`AddViewModelProperty`、`RemoveViewModelProperty`）。`SetAssetProperty` で WidgetBlueprint の MVVM のビューと、ビューがウィジェットごとに持つ拡張を書くときにも、`ViewModelSourceEdit` とあわせて要る。`AddViewModelProperty` には `BlueprintVariableEdit` と `BlueprintGraphEdit` も必要 |
| `ViewModelSourceEdit` | WidgetBlueprint への ViewModel 接続管理（`AddViewModelToWidget`、`RemoveViewModelFromWidget`、`RenameViewModelInWidget`、`ReparentViewModelInWidget`、`SetViewModelSource`）。`SetAssetProperty` で WidgetBlueprint の MVVM のビューと、ビューがウィジェットごとに持つ拡張を書くときにも、`ViewModelBindingEdit` とあわせて要る |

#### Curve 編集

| Capability | 有効になる操作 |
|---|---|
| `CurveKeyEdit` | UCurveFloat / UCurveVector / UCurveLinearColor のキー追加・削除・値・補間・接線の編集 |

#### ゲームプレイシステム

| Capability | 有効になる操作 |
|---|---|
| `GameplayTagEdit` | プロジェクトタグテーブルへのタグ追加・削除・リネーム |
| `GameplayTagRestrictedEdit` | Restricted タグの追加・削除・リネーム（`AddRestrictedGameplayTag`、および `RemoveGameplayTag` / `RenameGameplayTag`（ネイティブと Toolset ブリッジの両方）で、対象タグ、または強制削除・子を含むリネームではその子孫のいずれかが Restricted の場合） |
| `GameplayTagExternalSourceEdit` | タグの追加・削除・リネームが、プロジェクト自身の `Config/` の外にある INI 置き場（エンジンのプラグイン、Fab やサードパーティのプラグイン、プロジェクト自身のゲームプラグインや Game Feature プラグイン）へ書き込む場合に、`GameplayTagEdit` / `GameplayTagRestrictedEdit` に加えて必要。`AddGameplayTag`・`AddRestrictedGameplayTag`・`RemoveGameplayTag`・`RenameGameplayTag`、および Toolset の `AddTag` / `RemoveTag` / `RenameTag` をゲートする。プラグインの検索パス経由で見つかる Restricted な置き場で、書き込み先が実際の読み込み元と一致しないものは、この Capability の有無に関係なく `NotAllowed` で拒否される — 書き込み先が読み込み元と異なる場所になってしまうため、付与しても解消しない。[コマンド — UAIP.Editor.GameplayTags](commands.md#uaipeditorgameplaytags) を参照 |
| `GameFeatureCreate` 🧩 | GameFeature Plugin 定義の作成・スキャフォールディング（`GameFeatures` + `GameFeaturesEditor` プラグイン必須）。`DisableSave` が有効なときは拒否 |
| `GameFeatureDelete` 🧩 | プロジェクトの `Plugins/GameFeatures/` にあるコンテンツのみの GameFeature Plugin を削除 — `DeleteGameFeaturePlugin`（`GameFeatures` + `GameFeaturesEditor` プラグイン必須）。`DisableSave` が有効なときは拒否。基本の許可で、別のプラグインやリンクも含むプラグインは、下の Capability も要ります |
| `GameFeatureNestedPluginDelete` | `DeleteGameFeaturePlugin` が、プラグインのフォルダに別のプラグインがある、または別のプラグインの中にあるときに、加えて要る Capability。既定で拒否。⚠️ エンジンに登録されていない内側のプラグインは、**コードのモジュールを持っていても**ふつうのファイルとして消えます（登録が無ければ、コマンドにはそれがプラグインだと分かる手掛かりが無いため）。登録済みで無効な内側のプラグインは外側と一緒にプラグイン一覧から外れ、有効なままのものは削除を止めます（`PreconditionFailed`）。付与すると、別のプラグインの中にあるプラグインを単独で消せるようになります |
| `GameFeatureLinkedPluginDelete` | `DeleteGameFeaturePlugin` が、プラグインのフォルダにリンク（ジャンクション、シンボリックリンク、そのほか reparse point）がある、またはその上のリンクによって実体の場所が `Plugins` フォルダか `Plugins/GameFeatures` フォルダの実パスの外に出る（たとえば `Plugins/GameFeatures` 自身が別の場所を指す）、または `Plugins` フォルダ自身がプロジェクトの外へのリンクで実体の場所がプロジェクトの外にある（リンク先がプロジェクトの中なら何も要りません）ときに、加えて要る Capability。既定で拒否。⚠️ プラグインの**中**のリンクはリンクだけが消え、リンク先の中身は残ります。プラグインの**上**のリンクは違い、リンクが導く先の実体のプラグインが消え、それはプロジェクトの外にあることもあります。この Capability があっても、プラグイン自身のフォルダがリンクのとき、実体の場所が `GameFeatures` フォルダ・`Plugins` フォルダ・プロジェクトのフォルダ・エンジンのフォルダ・それらの親フォルダ・ドライブのルートと同じか、その上にあるとき、`Plugins` フォルダか `GameFeatures` フォルダの外、またはプロジェクトの外にあるのにそこへ導いたリンク（`Plugins` フォルダ自身を含む）を見つけられないときは `NotAllowed` で拒否します |
| `GameFeatureOutsidePluginDelete` | `DeleteGameFeaturePlugin` が、プロジェクトの `Plugins/` の下にあるが `Plugins/GameFeatures/` の外にあるコンテンツのみのプラグイン（エンジンが GameFeature と扱わない一般のプラグイン。古い版が `Plugins/` 直下に作ったものを含む）を削除するときに、加えて要る Capability。既定で拒否。付与が無いときは `CapabilityNotAvailable`（明示的に拒否していれば `PolicyViolation`）で拒否します。何を付与しても `NotAllowed` で断るもの: `Plugins/` の外のプラグイン、`Plugins` フォルダ自身、`Plugins/GameFeatures` フォルダ自身とその上のフォルダ。コードのモジュールを持つプラグインも拒否のままで、この Capability が開くプラグインには GameFeature かどうかの確認は行いません。⚠️ 削除はプラグインを一覧から外してフォルダを消しますが、エンジンのマウントポイントはエディタを再起動するまで残ります。また、有効なプラグインはプラグインマネージャーが一覧から外さないことがあり、そのときは `Warnings` に載ります |
| `GameFeatureUnscannedPluginDelete` | `DeleteGameFeaturePlugin` が、削除の前のプラグインのフォルダの走査を、中のフォルダを一覧にできないために最後までできなかったときに、加えて要る Capability。このときコマンドは、中にあるかもしれないリンクや別のプラグインを見られないので、この Capability に加えて `GameFeatureLinkedPluginDelete` と `GameFeatureNestedPluginDelete` も要求します。既定で拒否。付与が無いときは `CapabilityNotAvailable`（明示的に拒否していれば `PolicyViolation`）で拒否します。プラグイン自身のフォルダを調べられないときは、何を付与しても `NotAllowed` で断ります。⚠️ 一覧にできないフォルダのところで削除が途中で止まり、プラグインを一覧から外した後にファイルの一部がディスクに残ることがあります |
| `GameplayCueEdit` 🧩 | GameplayCue タグの追加・削除、GameplayCueNotify アセットの作成、アクターへの Cue 実行（`GameplayAbilities` プラグイン必須）。`AddCueTag` と `RemoveCueTag`（`Toolset.` で始まる版も含む）は、タグのファイルがプロジェクト自身の `Config/` の外（プラグインのタグのファイルなど）にあるとき、`GameplayTagExternalSourceEdit` も必要。`RemoveCueTag` は Restricted タグの削除に `GameplayTagRestrictedEdit` も必要。`AddCueTag` は Restricted のタグ一覧には追加できない。権限が無いと `CapabilityNotAvailable`、設定で明示的に禁じていると `PolicyViolation` で断られる |
| `EnhancedInputEdit` | Input Action / Input Mapping Context アセットの編集 — マッピング・Modifier・Trigger の追加・削除・変更 |
| `EnhancedInputReferenceEdit` | Trigger または Modifier のプロパティが、あらゆる種類の参照（オブジェクト / クラス / ソフト / ウィーク / レイジー / インターフェース参照、デリゲート、フィールドパス）であるか、それを内包する値へ書き込む場合に `EnhancedInputEdit` に加えて必要。書き込み実行時にプロパティの型から決まるため、マッピング mutator 群の宣言する `RequiredCapabilities` には現れない — [Level / アクター / プロパティ編集](#level--アクター--プロパティ編集) の Note を参照。構造体・コンテナの書き込みにはさらに `PropertyStructuredEdit` が必要 |
| `EnhancedInputCustomTypeEdit` | Trigger / Modifier のクラスが `/Script/EnhancedInput` モジュールの外に由来する場合に `EnhancedInputEdit` に加えて必要 — プロジェクトモジュール、プラグインモジュール、`UInputTrigger` / `UInputModifier` の Blueprint 派生クラスが該当する。そうしたクラスを名指しする `SetInputMappingTrigger` / `SetInputMappingModifier` / `SetInputActionTrigger` / `SetInputActionModifier` に加えて、そのインスタンスを保持する対象に対する `RemoveInputMapping` / `DeleteInputAction` / `DeleteMappingContext` もゲートする。コマンドではなくリクエストが名指しした（あるいは対象が保持していた）クラスから決まるため、どのハンドラの宣言する `RequiredCapabilities` にも現れない。このドメインに「危険な型」用の別 Capability は存在せず、`UInputTriggerChordBlocker`（Chorded Action が内部で生成する Trigger）はどの Capability を持っていても拒否される。`UInputTriggerChordAction` は他の Enhanced Input の Trigger と同じく受け付けられ、その `ChordAction`（Input Action への参照）の書き込みには `EnhancedInputReferenceEdit` が要る。[コマンドリファレンス — UAIP.Editor.EnhancedInput](commands.md#uaipeditorenhancedinput) を参照 |

#### エディタ操作

| Capability | 有効になる操作 |
|---|---|
| `EditorKeyboardInputInject` | Editor UI ウィジェットへのキーボード入力シミュレート — ネイティブ `PressKey` と `Toolset.Editor.SlateInspector.PressKey` ブリッジ（ブリッジ版も `AllowKeyboardInput` / `AllowKeyboardModifierInput` と危険ショートカットのブロックリストを適用するようになった。ネイティブより厳格な唯一の点は [コマンドリファレンス](commands.md#uaipeditoruiautomation) 参照）。1.3.1 から、`Toolset.Editor.SlateInspector.InputText` の `Submit: true` は Enter を押すので、この Capability と `AllowKeyboardInput` も要ります。`EditorUIAutomationExecute` の軽い代わりにはなりません（表の下の注意を参照） |
| `EditorUIAutomationExecute` | エディタの UI を操作する 15 のコマンドが、`EditorUIAutomationControl` に**加えて**要求します。対象は `ClickWidget`・`SelectMenuItem`・`InputText`・`SetCheckboxState`・`SetComboSelection`・`FillForm`・`DragGraphNode`・`ConnectGraphPins`・`AcceptDialog`・`CancelDialog`・`InvokeContextMenuAction` と、`Toolset.Editor.SlateInspector` の `ClickWidget`・`InputText`・`SetComboSelection`・`FillForm` です。DefaultDenied です。**付与することは、任意の処理の実行を許すことと同じです。** エディタでクリック・入力・ボタン操作ができるセッションは、コンソールコマンドや Python など、エディタにできることのすべてに届きます。見るだけのコマンド（`SnapshotUI`・`GetActiveDialog`・`WaitForWidget`・`HoverWidget` など）、`PressKey`、`DismissMenus`、`SelectAnimNotify`、`OpenPasswordTestWindow` は要りません |
| `EditorUtilityBlueprintExecute` | `RunEditorUtilityBlueprint` が、`EditorExecute` に**加えて**要求します。DefaultDenied です。**付与することは、任意の処理の実行を許すことと同じです。** Editor Utility Blueprint のグラフは、エディタにできることを何でも行えます |
| `EditorNamedCommandExecute` | `GUnrealEd->Exec` 経由の低レベル Editor コマンド実行 |
| `RuntimeLogVerbosityEdit` | ログ詳細レベルの変更 — `SetLogVerbosity` native および `Toolset.Editor.Toolset.Logs.SetVerbosity` bridge |
| `EditorViewportAnnotationCapture` | ワールド座標ラベル付きビューポート画像のキャプチャ — `CaptureViewportImageAnnotated` |
| `EditorArbitraryTabControl` | Slate の `FTabId` でエディタタブを開く・閉じる・列挙する — `OpenTabById`、`CloseTabById`、`ListSpawnableTabs`。DefaultAllow の `EditorWorkspaceControl`（`AssetPath` でアセットエディタタブのみに到達する）とは別物です。任意の `TabId` を指定できるということは第三者プラグインが登録したデリゲートを実行しうるということであり、該当するのは開く側の `CanSpawnTab` / `OnSpawnTab`、閉じる側の `OnCanCloseTab` / `OnTabClosed`、読み取り専用の列挙側の表示名・ツールチップ取得（`TAttribute` の bound デリゲート）です。これはメニューに一切表示されない内部タブも対象に含みます。`ListSpawnableTabs` を DefaultAllow にせず同じ Capability を要求するのは、列挙自体が同じデリゲート実行リスクを持つことと、一覧の唯一の用途が開閉の判断であることによります。閉じる操作は**このセッションが開いたタブに限定されません** — 人間が作業のために開いているものを含め、いま開いている任意のタブを閉じられます。また閉じる操作はタブ許可リストを一切通さないため、許可設定を変更した後でも後始末が失敗することはありません |
| `EditorWindowStateControl` | エディタのメインウィンドウの最小化と、最小化からの復元 — `SetEditorWindowState`。`CaptureEditorTabImage` と `CaptureGraphViewportImage` も、別のタブの後ろにあるタブを収めた最小化ウィンドウ（またはその上の最小化ウィンドウ）を復元するときに必要とする（そのタブを前に出すとウィンドウが復元されるため）。持たないときは、タブに触れる前に `NotAllowed`・`Reason: Minimized` で拒否する。それ以外でこの 2 つの実行に capability は要らない。ユーザーが見ているウィンドウを動かすため、DefaultAllow にしない。ユーザーが別のアプリで作業しているときは、Windows がエディタをそのアプリの後ろに置くので、復元してもキーボードフォーカスは奪わない。デモ版にも登録され、コマンドがデモ版に含まれるので「使えない」の印は付かない。デモ版の `DefaultUAIP.ini` は付与しないため、使うには `+AllowedCapabilities=EditorWindowStateControl` を足す |
| `EditorWidgetPasswordTextRead` | `IncludeFieldValues: true` で呼んだ `SnapshotUI` の応答に、パスワード欄（とパスワード欄かどうか判定できない欄）の平文を含めます。安全設定 `AllowPasswordFieldRead` もオンでなければ効きません（下記参照）。値は応答の中だけに入り（最大 16 件・各 256 文字）、保存されるスナップショット・ログ・完了通知には出ません |

> ⚠️ **`EditorUIAutomationExecute` と `EditorUtilityBlueprintExecute` を付与する前に。**
>
> - どちらの行も任意の処理の実行を許すので、それが許される環境にだけ付与してください。UAIP に同梱の `DefaultUAIP.ini` はどちらも付与しておらず、コメントで案内しているだけです。`[UAIP.SafetyPolicy]` に行を足してからエディタを起動するか、足した後に `ReloadCapabilities` を呼んでください。
> - **付与は、ロールで外していないすべてのセッションに届きます。** `[UAIP.Roles]` はロールが失うものだけを書くので、`+AllowedCapabilities` の行は、その Capability を `DeniedCapabilities` に書いていないロールのすべてのセッションに効きます。あるロールに UI の操作を許したくないときは、そのロールの `DeniedCapabilities` に `EditorUIAutomationExecute` を足してください。`EditorUtilityBlueprintExecute` も同じです。
> - **`EditorKeyboardInputInject` は軽い代わりにはなりません。** `PressKey` はウィジェットを指定できるので、ボタンで Enter や Space を押せば、そのボタンが行うことが実行されます。UI の操作**と**キー入力を止めるには、`EditorUIAutomationExecute` と `EditorKeyboardInputInject` の両方を禁止してください。画面を見るだけのコマンドと、付与の要らない例外の 3 本（`DismissMenus`・`SelectAnimNotify`・`OpenPasswordTestWindow`）まで止めるには、さらに `EditorUIAutomationControl` を禁止します。禁止を外すには、`+DeniedCapabilities` の行を消してエディタを起動し直してください。`ReloadCapabilities` では禁止は外れません。
> - **1 つ禁止しても、すべての Editor Utility Blueprint が止まるわけではありません。** `RunEditorUtilityBlueprint` だけが実行の口ではありません。`OpenTabById`（`EditorArbitraryTabControl`）は、開いたことのある Editor Utility Widget のタブを開き直せます。`ValidateAssets`（`AssetValidationExecute`）は、プロジェクトが登録した検証用のもの（Editor Utility Blueprint のこともあります）を実行します。UI の操作・キー入力・コンソールコマンド・Python のどれかを許可しているセッションも、1 つ起動できます。`EditorUtilityBlueprintExecute` を禁止して止まるのは `RunEditorUtilityBlueprint` だけです。
> - `AcceptDialog` と `CancelDialog` も `EditorUIAutomationExecute` が必要なコマンドです。[書き込みが開いたモーダルダイアログ](commands.md#書き込みが開いたモーダルダイアログ)を参照してください。

**エディタでパスワード欄を読む — `AllowPasswordFieldRead` と `EditorWidgetPasswordTextRead`。** `IncludeFieldValues: true` で呼んだ `SnapshotUI` が、パスワード欄と、パスワード欄かどうか判定できない欄（複数行の入力欄はこれに当たります）の平文を返すのは、次の**両方**が成り立つときだけです。安全設定 `AllowPasswordFieldRead` がオンであること、セッションが Capability `EditorWidgetPasswordTextRead` を持つこと。どちらかが欠けていると値は伏せられ、応答が理由を示します（`Result.SecretValuesWithheldReason`）。設定がオフなら Capability の有無によらず `PasswordTextWithheldBySafetyPolicy`、設定がオンで Capability が無ければ `PasswordTextWithheld` です。`SnapshotUI` 自体は `EditorWidgetPasswordTextRead` を要求しないので、コマンドは失敗しません。

- `[UAIP.SafetyPolicy]` の `AllowPasswordFieldRead=True` にするか、エディタを `-uaip-policy-allow-password-field-read=True` で起動します。起動時に読まれ、`ReloadCapabilities` では再読み込みされないので、エディタを再起動してください。Capability は `+AllowedCapabilities=EditorWidgetPasswordTextRead` で付与します。
- `AllowRuntimePasswordFieldRead`（ゲームビューポート用。後述）や、書き込みの `AllowPasswordFieldWrite` とは独立しています。`QueryCapabilities` は状態を `OperationalConstraints.IsPasswordFieldReadAllowed` と `OperationalConstraints.IsRuntimePasswordFieldReadAllowed` として報告します。
- 値は応答（`Result.PasswordFieldValues`）にだけ入り、保存されるスナップショット・ログ・完了通知には出ません。応答を受け取った AI クライアントがそれをどうするかは、UAIP の外の話です。
- ブリッジの `Toolset.Editor.SlateInspector.SnapshotUI` は、何を許可しても入力欄の値の読み取りを解禁しません。代わりにその行を伏せます。この伏せ方は最善の努力なので、パスワード欄にはネイティブの `SnapshotUI` を使ってください（[コマンド](commands.md#uaipeditoruiautomation) を参照）。
- UAIP が守るのは、AI クライアントとエディタの間の境界です。エディタのプロセスの中で動くコード（他のプラグインを含む）は、パスワード欄を含むすべての Slate のウィジェットを読めるので、信頼する側として扱います。そのようなコードが、UAIP がラベルを読む場所に置いた値（秘密を束縛したアクセシビリティ文字列・ヒント文・`Tag`、Slate Inspector の Toolset に登録したラベルの抽出器やウィジェットのロール）は、UAIP の保護の対象外です。

#### 別のセッションのモーダルダイアログへの回答

| Capability | 解禁されるもの |
|---|---|
| `EditorCrossSessionDialogControl` | モーダルダイアログが開いている間に、そのダイアログで書き込みを止められたセッション以外から、答えるために必要な書き込みコマンドを実行する |

既定では、ダイアログが開いている間に書き込みコマンドを実行できるのは、書き込みを止められたセッション（`ClickWidget` が開いたダイアログなら、そのクリックを送ったセッション）だけです。`ClickWidget` などを `StarvedTickAllowList` に載せていても同じです。この Capability を持ち、ロールの適用後も持っているセッションは、**止められたコマンドも実行できるときに限り**（`ClickWidget` が開いたダイアログでは `ClickWidget` も）実行できます。持っているだけで、そのセッションが本来できる以上のことができるようにはなりません。両方を満たさなければ `NotAllowed` で断られ、ボタンは押されません。

- `SessionId` を付けない要求は使えません。`SessionId` の無い REST の要求は呼び出し元を特定できない別のセッションとして扱われ、この Capability を設定しても別のセッションのダイアログには答えられません。
- 結果は移りません。`BlockedCommand` と止まった書き込みの最終結果は、答えたセッションへは返りません。
- `[UAIP.SafetyPolicy]` に `+AllowedCapabilities=EditorCrossSessionDialogControl` を設定して付与します。DefaultDenied です。誰も答えられないダイアログは、代わりに `[UAIP.ModalDialog] UnansweredTimeoutSeconds` で閉じられます（[設定](config.md#uaipmodaldialog--応答のないダイアログの打ち切り既定で無効)を参照）。
- そもそも答えられるコマンドは、先に `StarvedTickAllowList` で決まります。[書き込みが開いたモーダルダイアログ](commands.md#書き込みが開いたモーダルダイアログ)を参照してください。
- `AcceptDialog` と `CancelDialog` は、`EditorUIAutomationExecute`（DefaultDenied。[Editor operations](#エディタ操作) を参照）も要ります。`StarvedTickAllowList` に載せるだけでは、付与が無いと答えられません。

#### 別ウィンドウを閉じる

| Capability | 解禁されるもの |
|---|---|
| `EditorForcedFloatingWindowControl` | `OpenAsset`・`CloseAsset`・`CloseEditorTab`・`OpenTabById`・`CloseTabById`・`SelectAssets`・`SetContentBrowserPath`・`FocusEditorTab`（`GraphName` 付き） が、安全のために既定で断っている場面で、持ち主の後始末を飛ばす方法で別ウィンドウを閉じる |

UE 5.8 未満の、描画しないエディタ（`-RenderOffScreen` を付けていないもの）では、別ウィンドウが残ったままだと次のレイアウトの保存でエディタが終了するため、これらのコマンドは次の 2 つの場面で `NotAllowed`（`Reason: Headless`）で断ります（[別ウィンドウが理由で断られるとき](commands.md#別ウィンドウが理由で断られるとき)を参照）。

- コマンドと関係のない別ウィンドウが開いている。
- `CloseTabById` で、対象のタブの別ウィンドウに、他のタブ・子ウィンドウ・中にタブを抱えるタブ（たとえばアセットエディタ）もある。

この Capability を持つセッションでは、断る代わりにコマンドを実行します。先に別ウィンドウを安全な方法で閉じ（`CloseTabById` ではウィンドウごと）、そのままコマンドを続けます。応答の `Result.ClosedFloatingWindows` に閉じたものが載る（各要素は `WindowTitle` と `TabIds`）ので、呼び出し側は持ち主の後始末が走っていないことが分かります。閉じられないウィンドウがあったときは、`InternalError` と `Result.RemainingFloatingWindows` を返すので、すぐに `ShutdownEditor` で終了してください。

- `[UAIP.SafetyPolicy]` に `+AllowedCapabilities=EditorForcedFloatingWindowControl` を設定して付与します。DefaultDenied です。デモ版にも登録され、「使えない」の印は付きません。UE 5.8 以降、描画するエディタ、`-RenderOffScreen` 付きでは何も断らないので、付与しても効果はありません。
- どのコマンドも必須の Capability には載せていません。コマンドはこの Capability が無くても呼べ、呼び出したセッションについて確認します。`SessionId` を付けない要求は使えません。
- 解禁するのは、安全のために断っている場面だけです。何かを閉じても避けられない拒否は解禁しません。メインウィンドウに置き場所が無く別ウィンドウに出てしまうタブ（`OpenTabById`、または別ウィンドウに開くコンテンツブラウザ）、エディタを入れるレベルエディタのタブが無い `OpenAsset`、新しい別ウィンドウが残る操作です。これらは付与していても `Reason: Headless` で断られます。

付与しても残る危険が 2 つあるので、必要なセッションにだけ付与してください。

1. **壊したアセットエディタの登録が残ることがあります。** アセットエディタ（中にタブを抱えるタブ）をこの方法で閉じると、そのエディタ自身の閉じる処理が走りません。エディタのアセットエディタ管理に壊れたツールキットが登録されたまま残ることがあり、そのエディタに触れる後続の操作が影響を受けることがあります。
2. **他の持ち主のモーダルウィンドウを壊すことがあります。** 別ウィンドウを破棄すると、そこから開いたモーダルウィンドウも一緒に破棄されます。別の持ち主がその中でモーダルループを回していると、その持ち主の処理が想定外の終わり方をすることがあります。

#### Play セッション中の Toolset ブリッジ

| Capability | 有効になる操作 |
|---|---|
| `ToolsetEditDuringPlaySession` | Play / Simulate セッションの最中に、エディタを変更する Toolset ブリッジのコマンドを実行する。`CreateCueNotifyAsset`・`ExecuteCueOnSelectedActor` と、`CreateAsset` によるレベルシーケンス作成の同じ拒否も解禁する。デモ版には含まれません（`NotInThisEdition`） |

書き込みを行う Toolset ブリッジのコマンドは、Play / Simulate セッションの最中は、引数の検査より前に `NotAllowed` で断られます。メッセージは理由を示し、この Capability の名前を挙げます。読み取りだけのブリッジと、セッション中に動くことを意図したもの（Play の開始と停止、Slate Inspector の UI 操作、アセットの選択と開く操作、ログ詳細度の設定、Animation Assistant の再生・表示のコマンド、Niagara の `SetSystem` / `SetVariable`、ControlRig のアニメーションモード設定と選択のコマンド）は対象外です。`ToolsetEditDuringPlaySession` は DefaultDenied です。`+AllowedCapabilities=ToolsetEditDuringPlaySession` で付与します（`ReloadCapabilities` で再起動なしに反映できます）。セッションを伴わない呼び出し（`SessionId` なしの直接の HTTP リクエスト）は、これでは解禁されません。`DeniedCapabilities` にこの名前を書いたセッションは、許可を求める案内なしで断られます。

#### スクリプト実行

| Capability | 有効になる操作 |
|---|---|
| `PythonScriptExecute` 🧩 | エディタでの Python スクリプト実行（`RunEditorPythonScript`；`PythonScriptPlugin` 必須） |
| `PythonCommandExecute` 🧩 | `@uaip_command` で動的登録された Python コマンドの実行（`PythonScriptPlugin` 必須） |
| `PythonExtensionLoad` 🧩 | 登録済み Python コマンドの再スキャン・リロード（`ReloadPythonCommands`；`PythonScriptPlugin` 必須）。エディタ起動時にプロジェクトの `Scripts/UAIPCommands/**/*.py` を自動スキャンするのにもこの Capability が必要です — 許可されていなければ起動時に Python コマンドは 1 つも登録されません。許可してから `ReloadPythonCommands` を呼ぶ（または、既に許可した状態で再起動する）と読み込まれます |

#### シナリオ実行

| Capability | 有効になる操作 |
|---|---|
| `ScenarioUndeclaredParamSensitiveValueInject` | シナリオが機微な値（前のステップの応答のうち、コマンドが機微と宣言した部分。`SnapshotUI` の `PasswordFieldValues` など）を、受け取るコマンドが機微な値の行き先として宣言して**いない**引数へ渡せるようにします。無ければ、そのステップは実行される前に拒否されます（`PolicyViolation`、`Result.Reason: SensitiveValueToUndeclaredParam`）。キーは大文字小文字も含めて完全一致で比べます。宣言されている行き先は [機微な値と伏せる場所](commands.md#機微な値と伏せる場所) を参照してください |

> ⚠️ **この Capability を付与すると、付与されたセッションのシナリオについて、機微な値の保護が完全に解除されます。** 受け取ったコマンドは、値を応答の `Result` や `Data`、artifact、自身のログに書くことができ、後のステップがその応答を読んで値を運び直すこともできます（この連鎖を UAIP は検査しません）。UAIP が引き続き保証するのは、そのステップの `ErrorMessage` が固定の文に置き換わることと、記録された要求が伏せられたままであることだけです。パスワードの平文が通る経路は 1 つだけ、という説明は、そのセッションでは成り立ちません。AI クライアントがその値を見てよい場合に限り、必要なセッションにだけ付与してください。

`[UAIP.SafetyPolicy]` で有効にします。`AllowCapabilityReload=True` の環境では `UAIP.Core.ReloadCapabilities` で反映できます。

```ini
[UAIP.SafetyPolicy]
; +AllowedCapabilities=ScenarioUndeclaredParamSensitiveValueInject
```


#### Runtime — 制限付き操作

| Capability | 有効になる操作 |
|---|---|
| `RuntimeCVarRead` | エンジン全体の CVar 値の読み取り — `UAIP.Runtime.Engine.CVar.GetConsoleVariable`、`SearchConsoleVariables`（`UAIPRuntimeEngineManagement` 所有）。旧い名前の `UAIP.Runtime.World.GetConsoleVariable` と `SearchConsoleVariables` もこれらのコマンドを実行するので、同じ Capability が要ります |
| `RuntimeCVarEdit` | CVar 値の設定・リセット — `UAIP.Runtime.Engine.CVar.SetConsoleVariable`、`ResetConsoleVariable`（機密名・`ECVF_ReadOnly` は拒否、`ECVF_Cheat` 付きはさらに `AllowCheatCVarWrite` SafetyPolicy スイッチが必要、`UAIPRuntimeEngineManagement` 所有） |
| `CVarInspect` | センシティブパターンフィルタリング付き CVar 検索 — `Toolset.Editor.Toolset.EngineManagement.SearchCVars` bridge と、その非推奨の別名 `Toolset.Editor.Toolset.World.SearchCVars`（どちらも同じ Capability で動作。`UAIPEditorEngineManagement` 所有） |
| `RuntimeActorEdit` | PIE 中のアクタースポーン・破棄・テレポート・Possess |
| `RuntimeConsoleCommandExecute` | `UWorld` 経由のランタイムコンソールコマンド実行 |
| `RuntimeDataLayerControl` | 実行中のプレイワールドにおける World Partition Data Layer のランタイム状態変更 — `UAIP.Runtime.World.SetDataLayerRuntimeState` のみが要求します。状態の観測（`ListDataLayerRuntimeStates`、`GetDataLayerRuntimeState`）、ストリーミング完了の待機（`WaitForDataLayerStreaming`）、プレイワールドの列挙（`ListPlayWorlds`）には Capability は一切不要です。レベルアセット側の Data Layer を編集する `WorldPartitionEdit` / `DataLayerEdit` とは別に切り出しています — こちらは実行中セッションのロード状態だけを変更し、ディスクには何も保存しません |
| `RuntimeInputInject` | PIE へのキーボード / Enhanced Input / レガシー入力イベントの注入（`InjectInputKey`、`InjectEnhancedInputAction`、`AddMappingContext`、`SetInputMode`、`FlushInput` など）実行中のゲームの UI を操作するのは別の Capability `RuntimeUIInputInject` です（[Runtime ゲームビューポートの UI](#runtime-ゲームビューポートの-ui) を参照） |
| `RuntimeNiagaraEdit` 🧩 | Runtime での Niagara ユーザー変数設定・Niagara システム差し替え（`SetVariable`、`SetSystem`；`Niagara` プラグイン必須） |
| `RuntimeGASEdit` 🧩 | PIE 中の GAS 状態の変更 — `GrantAbility`、`RemoveAbility`、`ClearGrantedAbilities`、`ApplyEffect`、`RemoveEffect`、`ClearActiveEffects`、`SetAttributeValue`、`ResetAttributesToBase`、`SendGameplayEvent`（`GameplayAbilities` プラグイン必須）。GAS 状態の読み取りは DefaultAllow の `RuntimeGASInspect` |
| `RuntimeGauntletExecute` | Gauntlet 自動テストセッションの起動 |
| `RuntimeGauntletUnrestrictedArgumentExecute` | `RunGauntletTest` で、テストの対象や子プロセスの動作を変える引数を許可します。⚠️ これには、エンジンに何かを実行させる引数（コンソールコマンド、コマンドレット、Python、コンソール変数、`-ini:UAIP:` 以外の `-ini:`、プラグイン、メッセージバス、外部コマンドの入口）が加わりました。現れる場所を問わず調べるので、`commandlet` のような語をたまたま含むだけのテスト名やマップのパスにも必要です。名前が `INI=` で終わるスイッチ（例: `DEFENGINEINI=`）は、何を付与していても拒否されます。そのほかに許可するのは、テスト名に付ける括弧のテストごとのパラメータの構文、危険なキー、テスト名で始まるキー、絶対パス / UNC / URL などの値（`-` と英字で始まる値を含む）が対象です。引用がそのまま運べるものも許可します。空白や `, ; = ( )` などの記号・非 ASCII の文字を含む値、広げた形のテスト名（前後に空白がある名前、`; = +` などの記号や非 ASCII の文字を含む名前、空白や入れ子の括弧を含むテストごとのパラメータ: `Test1, Test2`、`A(p2=foo bar)`、`Ns.Outer+Inner`）、`. - : / +` も使うキーと、数字や `_` で始まるキーです。テスト名の `,` はテストの区切り、`( )` はテストごとのパラメータの括弧なので、`A.Test,B.Test` は Capability なしで通ります。`& \| < > % ^`、`"`、`\`、`..`、制御文字と双方向の制御文字、孤立サロゲート、長さの上限は、この Capability があっても拒否されたままです。**この Capability の届く範囲は広がりました。すでに持っているセッションも上のすべてを渡せ、`profile` キーを通すと Gauntlet のプロファイルファイルが別の AutomationTool コマンドを実行し、環境変数を設定できます。** UAIP はファイルのパスを検査せず（存在するかも、絶対パスかどうかも）、存在しないパスは Gauntlet が黙って無視します。信頼できるセッションにだけ付与してください。広げた文字で書いたキーは成果物の `TestParamKeys` に記録されるので、キーに秘密を入れないでください |
| `RuntimeGauntletUnsafeProjectPathExecute` | `RunGauntletTest` で、`&` を含むプロジェクトのパス（またはレポートのディレクトリの元になるプロジェクトの `Saved` ディレクトリ）を許可します。持っていないと `CapabilityNotAvailable` で失敗します（`DeniedCapabilities` に入っていれば `PolicyViolation`）。**付与すると、テストに加えて、`&` より後ろの文字列を `cmd.exe` が独立したコマンドとして実行します**。信頼できるプロジェクトの場所にだけ付与してください。レポートのディレクトリに `&` があるときは、呼び出し側がそのコマンドに語句を足せないよう、セッション ID を ASCII の英数字と `-` `_` `/` に限り、それ以外の文字は `PolicyViolation` で拒否します。ほかのパスの規則は解きません（プロジェクトのパスの `"` `\|` `<` `>`、`&` `%` `^` を含むエンジンのパスは拒否されたまま）。`RuntimeGauntletUnrestrictedArgumentExecute` でも付与されません |

#### Runtime PIE の起動引数

PIE が子プロセスを起動するとき、エディタは設定からそのコマンドラインを組み立てます。設定とは、エディタの環境設定（追加の起動パラメータ、サーバーの起動パラメータとゲームオプション、サーバーマップの上書き、プレビューの言語とプラットフォーム、ネットワークのエミュレーションのプロファイル、Play Credentials）、URL オプション、開いているマップです。UAIP はこれらの設定を、許可リストと、エンジンが実行するものに照らして調べます。対象は `StartPIE` だけではなく、子プロセスを起動する全ての場合です。Standalone でのプレイ、「Run Under One Process」を切ったときの専用サーバーや追加のクライアント、デバイスへの起動、PIE の実行中に追加したクライアントが含まれます。既定の設定では、許可リストの外にある設定は拒否されるか取り除かれます。下の 2 つの Capability はどちらも DefaultDenied で、これを解除します。1 つは `StartPIE` 用、もう 1 つはそれ以外の全て用です。

| Capability | 有効になる操作 |
|---|---|
| `RuntimePIELaunchArgumentExecute` | `LaunchType` が `NewProcess` の `StartPIE` で、許可リストの外にある設定と、エンジンに何かを実行させる引数（コンソールコマンド、コマンドレット、Python、コンソール変数、`-ini:UAIP:` 以外の `-ini:`、プラグイン、メッセージバス・Remote Control・名前付きパイプの入口）を通します。**`StartPIE` を呼ぶセッション**に求めるので、役割で絞れます。UAIP 自身の制限を外す引数（`-uaip-...`、`-ini:UAIP:`、別のファイルから引数や ini の設定を読ませるスイッチ）は、これでも通しません。この付与は、呼び出したセッションが、呼び出しの時点で設定が持っているものを受け入れるという意味です。同じ設定を別のセッションや人も書けるので、成功した応答は、これに頼った設定を `Result.FieldsAllowedByCapability` に載せます（名前だけ）。呼び出しの後に変わった設定（下記）と、`StartPIE` を経由しない起動には効きません |
| `RuntimePIEUnattributedLaunchArgumentExecute` | `StartPIE` を経由しない起動（人が押した、UI 操作のコマンドが押した、PIE の実行中に追加したクライアント、デバイスへの起動）と、呼び出しの後に変わった `StartPIE` の設定に対して、同じことを通します。そうした設定は誰が書いたかを示せないので、この Capability は**どのセッションにも**求めません。数えるのは `[UAIP.SafetyPolicy]` のプロセス全体への付与だけです。**これを付与すると、役割で制限されたものを含め、エディタの UI を操作できる全てのエージェントと、人に適用されます。** 役割では拒否できず、役割が Capability を削るセッションの Capability 一覧には出ませんが、適用はされます。`+DeniedCapabilities=RuntimePIEUnattributedLaunchArgumentExecute` は有効で、その場合の起動は許可リストだけで調べ、ログには拒否されていると書きます |

どちらも、ほかの DefaultDenied Capability と同じく `[UAIP.SafetyPolicy]` の `+AllowedCapabilities=` で付与します（[DefaultDenied Capability を有効にする](#defaultdenied-capability-を有効にする) を参照）。付与されていない間は、`QueryCapabilities` の `IncludeUnavailable: true` の一覧に出ます。

**許可リスト。** `Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` にある 2 つのキーで、Capability なしに設定を通せます。起動時に 1 回だけ読まれ（Capability の再読み込みでは変わりません）、CLI フラグは無く、`QueryCapabilities` にも出ません。

```ini
[UAIP.SafetyPolicy]
; フラグの名前: "-" の後に英字・数字・"_"・"."。末尾の "=" は値を取ることを表す（-ResX=）
+AllowedPIELaunchArguments=-MyFlag
; URL オプションのキー: 英字・数字・"_"
+AllowedPIEURLOptions=MyOption
```

- ini の行なしで組み込まれているもの: フラグの `-log`、`-windowed`、`-fullscreen`、`-ResX=`、`-ResY=`、`-WinX=`、`-WinY=`、`-ForceRes`、`-nosound` と、URL オプションの `Listen`。`game` は組み込まれていないので、要るときは足します。名前は大文字小文字を区別せずに比べます。`=` で終わるフラグには値が要り、`=` で終わらないフラグは値を取りません。
- 形が正しくない行や、UAIP が決して通さない引数（予約された引数、エンジンに何かを実行させる引数）を挙げる行は、起動時に Warning を出して無視します。
- こうした行は、そのファイルを読むすべての環境が受け入れるものを広げます。共有の ini に誤って残さないでください。

**Capability なしで通る設定の形:**

| 設定 | 規則 |
|---|---|
| 引数の欄（追加の起動パラメータ、サーバーの起動パラメータ） | 各フラグがフラグの許可リストにあり、値は ASCII の英字・数字と `. _ + -` だけ（パス、引用符、空白、カンマ、`=`、`:`、`/`、`\` は不可） |
| URL オプション（オプションの欄、サーバーのゲームオプション） | 欄が空か `?` で始まり、各キーが URL オプションの一覧にあり、各値が同じ文字の規則に従う |
| 開いているマップとサーバーマップの上書き | 先頭が `/` で、`/Game/Maps/Name` のようにパスの区切りが 2 つ以上。各区切りは、どの言語の文字でも英字・数字と `_`・`-` で構成できるので、日本語の名前も通ります。空白、記号、`/` で始まらない名前、最後の区切りが `Commandlet` で終わる名前には Capability が要ります |
| プレビュー言語、プレビューのプラットフォーム、ネットワークのエミュレーションのプロファイル名 | ASCII の英字・数字・`_`・`-` だけ。許可リストはありません |
| Play Credentials | エンジンが子に渡すときだけ調べます。空なら通り、そうでなければ ASCII の英字・数字と `. _ + @ -`（ログインの欄は `:` も可）。記号を含むパスワードには Capability が要ります。UAIP の制限を外す引数に見える値（`ini=` など）は決して通りません |
| 全て | 組み合わせた URL が `commandlet` で終わるものは拒否します。サーバーの欄は、ネットモードを問わず常に調べます |

**`StartPIE`。** `LaunchType` が `NewProcess` のとき、設定は呼び出しが届いた時点で調べ（拒否とそのコードは [コマンド — UAIP.Runtime.PIE](commands.md#uaipruntimepie) にあります）、プロセスを作る直前にもう一度調べます。調べた後に変わっていない設定は、呼び出したセッションの `RuntimePIELaunchArgumentExecute` で判定します。その時点でセッションが終わっていれば、付与されていないものとして扱います。呼び出しの後に変わった設定は、下の起動と同じく `RuntimePIEUnattributedLaunchArgumentExecute` で判定します。付与のおかげで通った設定は、応答の `Result.FieldsAllowedByCapability` に載せます。

**`StartPIE` を経由しない起動。** 誰が Play を押したかは示せないので、許可リストと、付与されていれば `RuntimePIEUnattributedLaunchArgumentExecute` で判定します。確認は子プロセスを作る直前に行います。

- 引数の欄や URL オプションが通らなければ、通る部分から組み直して起動を続けます。
- 組み直せない設定（サーバーマップの上書き、ネットワークのエミュレーションのプロファイル名、開いているマップ、プレビューの言語とプラットフォーム、Play Credentials、Play 要求が運ぶ追加の引数）があると起動は終わります。子プロセスは作った直後に終了させます。組み直しても、組み合わせた URL が `commandlet` で終わるときも同じです。
- PIE の実行中に追加したクライアントは、できてからでないと調べられません。設定が通らないときは、組み直さず終了させます。PIE の開始後に変えた設定は、その時点で調べます。
- デバイスへの起動（Launcher）が読むのは、追加の起動パラメータ、開いているマップ、プレビュー言語だけなので、調べるのもこの 3 つです。追加の起動パラメータは組み直します。`"` を含む要素は、起動ツール自身の引数に届きうるので、Capability の有無にかかわらず取り除きます。組み直した値がなお通らないときは、その起動は値を空にして実行します（環境設定は変えません）。デバイスへの起動は終了させられません。開いているマップかプレビュー言語が通らなければ、エディタのログに Error を書くだけで、ほかは何も起きません。
- 組み直しや終了のたびに、エディタのログへ Warning を書きます。設定の名前、組み直したか終了させたか、通すことになる許可リストの行、解除する Capability を示します。値はログに書きません。送る応答はありません。

人がエディタの環境設定に入力した値にも適用されます。許可リストの外にある値は、運用者が ini の一覧に足すか Capability を付与するまで取り除かれます。

**これが前提にしているもの。** 許可リストと 2 つの付与は ini の設定です。守りになるのは、エージェントが呼べるものが `DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` や `[UAIP.CommandPump]` を書かない間（たとえば、設定を書くコマンドの後でエディタを再起動する場合）と、エージェントがそのファイルを直接書けない間だけです。UAIP 自身の ini を書けることは、これらの Capability を付与するのと同じ強さとして扱ってください。MCP ブリッジを通してエージェントが渡す起動引数は別に扱っています。[MCP Bridge → 設定リファレンス](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/configuration.md#reload-が既定では変えないもの) を参照してください。

#### Runtime Insights トレース採取

Unreal Insights のトレースは 4 つの Capability に分割されています。トレースの状態を読むこと・トレースを操作すること・生の採取ファイルを受け取ること・採取済みトレースを解析することは、それぞれ別の判断だからです。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeInsightsControl` | トレースの開始・停止・一時停止・再開、チャネル集合の変更、ブックマークと区間の書き込み — `StartTrace`、`StopTrace`、`PauseTrace`、`ResumeTrace`、`SetTraceChannels`、`AddTraceBookmark`、`BeginTraceRegion`、`EndTraceRegion` |
| `RuntimeInsightsTraceFileRead` | 採取した `.utrace` ファイル自体を artifact として引き渡す（`StopTrace` の `AttachTraceFile: true`）。`RuntimeInsightsControl` とは別にゲートされ、トレースの**停止**には不要です（本 Capability を持たないセッションでも常に正常に停止でき、ファイルがスキップされるだけです） |
| `RuntimeInsightsTraceAnalysisRead` | 採取済みトレースの解析と抽出結果の読み取り — `AnalyzeTrace`、`GetTraceAnalysisStatus`、`GetTraceAnalysisResult`。トレース解析が有効なビルド構成でのみ登録されます |

> ⚠️ **`.utrace` ファイルの受け取りは、チャネル設定から想像される以上の情報を開示します。**
> プロセスのフルコマンドライン（絶対パス・ユーザー名・すべての起動オプション）は、列挙も無効化もできない常時オンの内部チャネルを通じて書き込まれます。したがって記録したチャネルに関わらず**すべての**トレースファイルに含まれ、`AllowLogDump=False` にしていても防げません。`RuntimeInsightsTraceFileRead` が独立した DefaultDenied Capability として存在するのはこのためです。
> 解析コマンドは等価ではありません。`Diagnostics` セクションはサニタイズ済みのコマンドラインを返すため、**解析結果と生の `.utrace` では開示レベルが異なります**。

**チャネル開示クラスによるゲート。** トレースチャネルは開示しうる内容（ログテキスト・ホスト側パス・画面内容・ネットワークデータ・アセット構造・コード構造・タイミングのみ）で分類されています。実効チャネル集合がログテキストを記録し `AllowLogDump` が false の場合、`StartTrace` は `PolicyViolation` で拒否されます。Insights を `DumpOutputLog` のゲートを迂回する経路として使えないようにするためです。

生ファイルの添付可否は、`RuntimeInsightsTraceFileRead` Capability に加えて、記録したチャネルの開示クラスごとに判定されます。

| 記録したチャネルが開示しうる内容 | 添付に必要な設定 |
|---|---|
| タイミングのみ / アセット構造 / コード構造 | 不要 — これらは解析セクションが無加工で返す内容であり、生ファイルがそれ以上に開示するものはありません |
| ログテキスト（`log` / `bookmark` / `region`） | `AllowLogDump` — これらのチャネルがそもそも記録してよいか、対応する解析セクションを抽出してよいかを決めているのと同じフラグです |
| ホスト側パス（`file` / `cook`）・画面内容（`screenshot`）・ネットワークアドレス（`net`） | `AllowDisclosingTraceAttachment` — 解析セクションはこれらをサニタイズ / マスク / メタデータ化して返しますが、生ファイルはその加工を一切行いません |
| このビルドが分類していないチャネル | 設定に関わらず拒否 — そのチャネルが何を記録するかを知るものが無い以上、どの設定もそれを代弁できません |

上記の設定に関わらず、採取中にチャネル集合が変更された場合・孤児トレースとして回収された場合・ファイルが 64 MB を超える場合は添付が拒否されます。

> ⚠️ **エディタでは通常、両方のフラグが必要です。** エンジンは `-trace` 引数が無くてもエディタ起動時に `cpu` / `gpu` / `frame` / `log` / `bookmark` / `screenshot` / `region` を有効化するため、エディタで採取したトレースはほぼ必ずログテキストと画面内容の両方を含みます。UAIP はこれらのチャネルを勝手に無効化しません（チャネル状態はプロセスグローバルであり、無効化すると他の人が仕掛けた計測を壊すため）。`.utrace` ファイル自体が必要な場合は、**`AllowLogDump=True` と `AllowDisclosingTraceAttachment=True` の両方**を設定してください。
>
> `StartTrace` はこれを事前に通知します。数百 MB を採り終えてから判明するのを避けるため、記録されるチャネルにポリシーが生ファイルを渡さないクラスが含まれる場合、`Data.Warnings[]` に該当チャネル名と設定名を含む `AttachDisabledByPolicy` エントリが入ります。その場合でも `StopTrace` は成功し、ファイルを返す代わりに `AttachSkippedReason: "DisclosureChannelPolicy"` を報告します（cleanup ステップが失敗してトレースが回り続けることが無いようにするためです）。

> ⚠️ **チャネル集合の確認は約 1 秒間隔のポーリングです。** その間隔より短い時間で有効化・無効化されたチャネルの変化は取りこぼしえます。生ファイルの添付が「観測されたチャネル集合」だけでなく専用 Capability でゲートされているのは、まさにこのためです。ポーリングループはセーフティネットであって保証ではありません。

**ネットワーク宛先制限のスコープ。** 本モジュールのどのコマンドもトレースをネットワーク宛先へ送出できません。接続種別は UAIP 専用トレースディレクトリ内のファイルにハードコードされており、それを露出するパラメータも存在しません。加えて `trace.` プレフィックスは `ExecuteConsoleCommand` の deny-list に含まれているため、`Trace.Send` / `Trace.Start` / `Trace.Enable` に**そのコマンド経由では**到達できません。ただしこの deny-list が塞ぐのは 1 経路であってすべてではありません。`PythonScriptPlugin` が有効なエディタでは `RunEditorPythonScript` から同じコンソールコマンドに到達できます（`PythonScriptExecute` が独立した Capability になっているのはこのためです）。「本モジュールのコマンドはネットワークへ送出しない」と読むべきであり、「エディタ内のどこからも到達できない」ではありません。

**UAIP 以外が採取したトレースの解析。** `AnalyzeTrace` は既定では `ListTraceFiles` が報告したファイル名しか受け付けず、UAIP 専用トレースディレクトリの内側に閉じています。パッケージ版ビルド・別マシン・CI が生成した `.utrace` を解析するには、`[UAIP.SafetyPolicy]` に**両方**を設定する必要があります。

```ini
AllowExternalTraceAnalysis=True
ExternalTraceDirectory=D:/TraceDrop
```

どちらか一方だけでは何も開きません。設定後、`ExternalTracePath` に渡すパスはそのディレクトリの内側に解決されることが要求されます。

> ⚠️ **シンボリックリンクとジャンクションは解決されません。** `ExternalTraceDirectory` の中に置かれた、外を指すリンクはそのまま辿られます。`ExternalTraceDirectory` には **UAIP 専用の隔離ディレクトリ**を指定してください（共有のドロップ先・ユーザープロファイル配下・プロジェクトディレクトリを指定しないこと）。

> **これはスコープの限定であり、構造的な保証ではありません。** `RunEditorPythonScript` からはエンジンのトレースシステムへ依然として到達できます。Python 実行は capability 層を迂回する既知の経路であり、本モジュールではなく当該コマンドが要求する Capability（`EditorExecute` と、DefaultDenied の `PythonScriptExecute`）の付与判断で管理されます。`GetTraceStatus` は `TracingToServer` のようなネットワーク宛先を報告しえますが、これは他者のトレースに対する可観測性であって、UAIP 自身が作り出せる状態ではありません。

#### Runtime SaveGame スロット

セーブスロットのコマンド（[`UAIP.Runtime.SaveGame`](commands.md#uaipruntimesavegame)）の Capability は、何を見せるか・何を変えるかで分かれています。スロットとスナップショットの一覧、スロットのメタ情報の取得は DefaultAllow（上記の `RuntimeSaveGameInspect`）です。以下の 3 つは既定で無効です。このモジュールはプラグインに依存しないため、どれにも 🧩 は付きません。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeSaveGameContentRead` | スロットに保存されたプロパティの値の読み出し — `DumpSaveGame` と、`BaseSlotName` を指定した `WriteSaveGame`（一部書き換えは、先に元のスロットを読んで復元するため）。セーブファイルには個人情報が入りうるうえ、ランタイムでの秘密の伏せは判定であって保証ではないため（[秘密値の平文での読み取り](#秘密値の平文での読み取り) の **ランタイムのダンプ**）、既定で無効です。`WriteSaveGame` では `BaseSlotName` の有無で判定するため、そのコマンドの `RequiredCapabilities` には現れません |
| `RuntimeSaveGameEdit` | スロットの削除・複製・書き込み・退避・復元と、スナップショットの削除 — `DeleteSaveGame`、`CopySaveGameSlot`、`WriteSaveGame`、`SnapshotSaveGame`、`RestoreSaveGame`、`DeleteSaveGameSnapshot`。どれもユーザーのデータを置き換える・消す、またはその生のバイト列を UAIP の作業ディレクトリへ複製するため、既定で無効です。削除したスロットは元に戻せません |
| `RuntimeSaveGameUnvalidatedEdit` | 複製・復元で保存しようとするバイト列の、ヘッダの確認を省く — `CopySaveGameSlot` と `RestoreSaveGame` の `SkipValidation: true`。`RuntimeSaveGameEdit` に**加えて**必要です。引数の値で判定するため、どちらのコマンドの `RequiredCapabilities` にも現れません。スナップショットの変わっていないバイト列を退避元のスロットへ戻す場合は、確認が自動的に省かれるため不要です |

> ⚠️ **`RuntimeSaveGameEdit` だけで、セーブの中身を取り出せます。** `SnapshotSaveGame` はスロットの生のバイト列を UAIP 作業ディレクトリの `SaveGameSnapshots` フォルダへ複製し、そのディレクトリを読める人なら誰でも読めます。エンジンの形式のセーブでは、そのバイト列の中にプロパティ名や文字列の値が読める形で入っています。`RuntimeSaveGameContentRead` を与えなければ `DumpSaveGame` でスロットを JSON にすることはできませんが、`RuntimeSaveGameEdit` を持つセッションがスナップショットのファイル経由で同じ中身に届くことは防げません。`RuntimeSaveGameEdit` は、セーブを読まれても構わない環境でだけ与えてください。

> ⚠️ **ランタイムでの秘密の伏せは、判定であって保証ではありません。** `DumpSaveGame` は、秘密と判定した欄（メタデータ・秘密らしい名前・型による）を `***` にして `Result.MaskedFields` に並べますが、そうした手がかりの無い欄は保存されたとおりに返します。対処は、セーブを読まれてよい場合を除いて `RuntimeSaveGameContentRead` を無効のままにしておくことです。`DumpSaveGame` の artifact は Artifact の自動 GC が消すまで artifact ストアに残る（[設定リファレンス](config.md) の `[UAIP.ArtifactGC]`）ため、呼び出しが終わった後も残ります。

> **スナップショットは削除するまで残ります。** スナップショットはスロットの生のバイト列をそのまま持ち、`DeleteSaveGameSnapshot` で削除するまで UAIP の作業ディレクトリに残ります。件数や合計サイズの上限は無く、自動では削除されません。

> ⚠️ **`SkipValidation` を使うと、ゲームを止めるスロットができることがあります。** 確認を省くと、ゲーム独自形式・壊れている・対応していない版・クラスが読み込まれていないスロットでも任意のスロットへ複製・復元でき、それを後で読み込んだゲームが止まることがあります。省けないのはサイズの上限だけです。

**確かめる範囲と、残るリスク。** UAIP が書くスロットは、SaveGame のヘッダ（形式・バージョン・クラス）まで確かめるため、ゲームが読み込んだときにヘッダが原因で止まることはありません。本体の値は確かめません。ヘッダの確認も省くのは 2 つの場合です。スナップショットの変わっていないバイト列を退避元のスロットへ戻す場合（以前そこにあった中身を戻すだけ）と、`SkipValidation` の場合です。UAIP 自身がスロットの本体を読むとき（`DumpSaveGame` と、`BaseSlotName` を指定した `WriteSaveGame`）は、クラス側で型が変わったプロパティによってエンジンが止まる既知の経路を、読む前に拒否します — [コマンドリファレンス — 本体を読む前に拒否するもの](commands.md#本体を読む前に拒否するもの) を参照してください。ただし、独自の方法で直列化する構造体（`InstancedStruct` など）の内側までは**確かめません**。また、壊れた本体による読み込みの停止をすべて防ぐわけではありません。本体の中の範囲外の値（極端な要素数など）は、ゲーム自身が同じファイルを読む場合と同じリスクとして受け入れ、ファイルサイズの上限で緩和します。複製・復元で持ち込んだスロットも、本体が壊れていれば、それを読んだゲームが止まることがあります。

**設定 — `[UAIP.SaveGame]`。** `Config/DefaultUAIP.ini` の 2 つの設定で、セーブスロットのコマンドを調整できます。

```ini
[UAIP.SaveGame]
bAllowWritesDuringPIE=False
MaxSaveFileBytes=67108864
```

| キー | 既定値 | 意味 |
|---|---|---|
| `bAllowWritesDuringPIE` | `False` | エディタでプレイ中（PIE）に `DeleteSaveGame`・`CopySaveGameSlot`・`WriteSaveGame`・`RestoreSaveGame` を実行してよいか。`False` では、実行中のゲームが同じスロットを読んだり上書きしたりしうるため、`NotAllowed` で拒否します。ゲームとこれらのコマンドがスロットを共有することを受け入れる場合に `True` にします。`-game` 起動やパッケージ版には影響しません（この理由で拒否されることはありません） |
| `MaxSaveFileBytes` | `67108864`（64 MiB） | コマンドが読むセーブファイルの最大バイト数。範囲は `1048576`（1 MiB）〜`1073741824`（1 GiB）。超えるファイルは、`ListSaveGameSlots` と `GetSaveGameInfo` では `TooLarge` として報告し、それ以外のコマンドでは `NotAllowed` で拒否します（`SkipValidation` でも省けません）。`ExpectedHash` を渡さずにスロットを置き換える・削除する場合は、スロットを読まないためこの上限はかかりません |

範囲外の値や数値として読めない値は、警告を出して無視し、既定値のままになります。どちらのキーにも専用のコマンドラインフラグはありません。Shipping 以外のビルドではエンジン標準の `-ini:` 引数でどちらも上書きできますが、MCP Bridge はエージェントが渡す起動引数のこれを拒否します。どちらもコマンドを実行するたびに読み込み済みの設定から読むため、設定を読み直した後（`AllowCapabilityReload=True` なら `UAIP.Core.ReloadCapabilities` が `DefaultUAIP.ini` を読み直します）またはエディタを再起動した後の次のコマンドから反映されます。

#### Runtime AI の感知

AI の感知を観測するコマンド（[`UAIP.Runtime.AI`](commands.md#uaipruntimeai)）は読み取るだけで、AI が何を感知するかも、その設定も変えません。6 つのうち 5 つは DefaultAllow の `RuntimeInspect` だけで使えます。センス設定のダンプには、さらに以下の Capability が必要で、これは既定で無効です。このモジュールはプラグインに依存しないため、🧩 は付きません。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeAIPerceptionConfigRead` | AI のセンス設定の全プロパティを、**プロジェクトが定義したセンス設定クラスが宣言したプロパティも含めて**値までダンプする（C++ の派生クラスや、Blueprint 用のセンス設定を元にした Blueprint） — `DumpAIPerceptionSenseConfigs`。`RuntimeInspect` に**加えて**必要です。プロジェクトが定義したセンス設定には任意のプロジェクトのデータを持たせられ、その値が AI クライアントへ渡り artifact にも書かれるため、既定で無効です。この Capability が無くても、`DumpAIPerceptionState` はそれらのプロパティを名前と型で示し、エンジンが宣言したプロパティの値（たとえばプロジェクトが派生させた視覚の設定の視認距離）は返します |

> ⚠️ **何が出るか。** `DumpAIPerceptionSenseConfigs` は、呼び出した時点の値を返します。秘密と判定した値（メタデータ・秘密らしい名前・型による）は `***` で、それを含む構造体は丸ごと `***` です。判定が見分けられないものはそのまま返ります。上限があるのは量であって種類ではありません。構造体は 1 段だけ展開し、コンテナは先頭 32 要素まで、文字列は 1024 文字で切り、参照は参照先のパスだけを書きます（たどることも読み込むこともしません）。1 つのセンス設定が 64 KiB、全体が 256 KiB を超えると、残りを省いてそのことを示します。エディタ専用のプロパティは出しません。プロジェクトがセンス設定に持たせているものを AI クライアントに読まれてよい環境でだけ与えてください。

> ⚠️ **一度作られた artifact は、Capability を外しても残ります。** 成功した呼び出しはどれも、結果の全体を JSON の artifact として保存します。`RuntimeAIPerceptionConfigRead` を外すと新しいダンプは作れなくなりますが、作られたものは消えません。Artifact の自動 GC が消すまで artifact ストアに残り（[設定リファレンス](config.md) の `[UAIP.ArtifactGC]`）、作ったセッションは `UAIP.Core.Artifacts.GetArtifact` で読み直せ、UAIP の作業ディレクトリを読める人なら誰でもファイルを読めます。値を残してはならない場合は、それらのファイルを自分で削除してください。

**有効にする。** `Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に追加します。

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeAIPerceptionConfigRead
```

そのあとエディタを再起動するか、`AllowCapabilityReload=True` なら `UAIP.Core.ReloadCapabilities` を呼びます（再起動なしで反映されます）。行を消してもう一度読み直せば外れます。与えられていない間、`DumpAIPerceptionSenseConfigs` は `RuntimeAIPerceptionConfigRead` の名前を示した `CapabilityNotAvailable` で失敗します。この判定はパラメータやプレイセッションを見るより前に行われ、artifact は作られません。

**明示的に拒否する。** `+DeniedCapabilities=RuntimeAIPerceptionConfigRead` は、同じ Capability が許可されていても、`DumpAIPerceptionSenseConfigs` を `PolicyViolation` で拒否します（拒否が優先）。`+DeniedCapabilities=RuntimeInspect` は、AI の感知を観測する **6 コマンドすべて**を `PolicyViolation` で拒否します — `RuntimeInspect` を要求するほかのコマンドも同様です。どちらの拒否でも artifact は作られません。

#### Runtime AI のビヘイビアツリーと Blackboard

BehaviorTree と Blackboard のコマンド（[`UAIP.Runtime.AI`](commands.md#behaviortree-と-blackboard-の観測)）は、AI が実行している BehaviorTree を観測します。8 つのうち 7 つは読むだけで、🧩 のプラグイン要件はありません。6 つは DefaultAllow の `RuntimeInspect` だけで使えます — `ListBehaviorTreeAgents`・`GetActiveBehaviorTreeNode`・`DumpBehaviorTreeState`・`StartBehaviorTreeCapture`・`GetBehaviorTreeEventLog`・`StopBehaviorTreeCapture`。`GetBlackboardValues` はさらに `RuntimeBlackboardValueRead` が必要で、プロジェクトのコードを実行する `DescribeBehaviorTreeWithProjectCode` は `RuntimeBlackboardValueRead` と `RuntimeAIBehaviorProjectCodeExecute` が必要です。この 2 つの Capability はどちらも既定で無効です。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeBlackboardValueRead` | Blackboard の値を読む — `GetBlackboardValues` と `DescribeBehaviorTreeWithProjectCode`。`RuntimeInspect` に**加えて**必要です。Blackboard の値を表示するエンジンのノードの説明文や、Blackboard キーに結び付けたパラメータを持つノードの説明文もこの Capability の対象です。Blackboard の値はプロジェクトのデータで、AI クライアントに渡され、artifact に書き込まれるため、既定で無効です。これが無くても `DumpBehaviorTreeState` は、Blackboard のキー定義（名前・型・設定済みかどうか — 下記）と、既定の観測が出してよい説明を返し、省いたものとその理由を示します |
| `RuntimeAIBehaviorProjectCodeExecute` | プロジェクトのコードを実行して BehaviorTree を説明する — `DescribeBehaviorTreeWithProjectCode`。`RuntimeInspect` と `RuntimeBlackboardValueRead` に**加えて**必要です。このコマンドは、プロジェクトや Blueprint が定義したノードの説明関数、プロジェクトのコードに届くエンジンの Decorator の判定関数、プロジェクトが派生させた BehaviorTree コンポーネントクラスの説明・判定関数、プロジェクトが定義した Blackboard キー型の値の関数を呼びます。そのコードは UAIP のものではなく、実行中にツリーを変えることを含め、ゲームのコードにできることは何でもできるため、既定で無効です。このドメインの他のコマンドと違い、このコマンドは読み取り専用ではありません |

> ⚠️ **`GetBlackboardValues` で出てくるもの。** 値は呼び出した時点のものが返ります。秘密と判定したキーは `***`（Struct のキーは丸ごと）で、判定が見分けられない値はそのまま返ります。上限があるのは量であって種類ではありません。構造体はフィールドごとに書き出して入れ子の構造体をさらに 1 段だけ展開し、その中のコンテナは先頭 32 要素まで、文字列は 1024 文字で切り、参照は参照先のパスだけを書きます（たどることも読み込むこともしません）。1 つのキーが 64 KiB を超えるか、全体が 256 KiB を超えると、残りは省かれてその旨の印が付きます。AI クライアントがプロジェクトの Blackboard に入れているものを読んでよい場合にだけ、この Capability を付与してください。

> ⚠️ **秘密のキーと、それを参照するノード。** `GetBlackboardValues` と `DescribeBehaviorTreeWithProjectCode` は、Blackboard のキーを名前で判定し（Struct のキーは中身でも判定します）、秘密と判定したキーの値を伏せます。そのようなキーを参照するノード、またはキーの参照を最後まで走査できなかったノードの実行時の説明は、キーの値を表示してしまうため、丸ごと伏せられます。平文は [秘密値の平文での読み取り](#秘密値の平文での読み取り) の 3 つの層（`IncludeSecretValues`、Capability `SecretValueRead`、`AllowSecretValueRead`）が許すときだけ、`Result.SecretFieldValues` に返り、artifact には入りません。`DescribeBehaviorTreeWithProjectCode` は、名前が秘密と判定されるプロジェクト定義のキーの値を、3 つの層が許すまで求めないので、そのためのプロジェクトのコードも走りません。判定が見分けられないもの：パラメータを介さずにキーを名前で読んで表示するプロジェクトのノードと、無害なキー名の下に秘密を持つプロジェクト定義の型です。

> ⚠️ **`DescribeBehaviorTreeWithProjectCode` はプロジェクトのコードを実行します。** UAIP は呼び出しの前にそのつどツリーを確かめ直し、ツリーや Blackboard が変わったら `TreeChangedDuringProjectCode` で打ち切り、確かめていないエンジンのノードは呼びません。しかし、任意のプロジェクトのコードを安全にすることはできません。そのコードはゲーム自身のコードにできることをできます。読み取り専用ではないので、安全ポリシーの読み取り専用モードでは `PolicyViolation` で拒否され、読み取り専用でないコマンドと同様に、モーダルダイアログや長い処理がゲームループを止めている間は `NotAllowed` で拒否されます。運用者の starved tick 許可リストでその間も実行できるようにしていても、何も読まず `NotAtSafePoint` を返します。

> ⚠️ **一度作られた artifact は、Capability を外しても残ります。** 成功した呼び出しはどれも、結果の全体を JSON の artifact として保存します。`RuntimeBlackboardValueRead` や `RuntimeAIBehaviorProjectCodeExecute` を外すと新しい読み取りはできなくなりますが、作られたものは消えません。Artifact の自動 GC が消すまで artifact ストアに残り（[設定リファレンス](config.md) の `[UAIP.ArtifactGC]`）、作ったセッションは `UAIP.Core.Artifacts.GetArtifact` で読み戻せ、UAIP の作業ディレクトリを読める人ならそのファイルを読めます。値を残したくない場合は、そのファイルを自分で削除してください。

**既定で許可されたコマンドが、それでも明かすもの。** これらの Capability を与えないことは、Blackboard の値そのものを読ませないことであって、`RuntimeInspect` だけで使えるコマンドがそれを一切知り得ないようにするものではありません。AI の判断を診断するのに必要な最小限の情報として、次を許容します。

1. **Blackboard キーが設定済みかどうか。** `Vector`・`Rotator`・`Object`・`Class` のキーに限り、`IsSet` が `true`・`false`・`null`（不明）で出ます。`Object` / `Class` では、空の参照も、破棄済みのオブジェクトを指す参照も `false` で、その違いは出ません。
2. **Decorator の判定結果**（`Passed` / `Failed`）。プラグインが既定の経路で評価してよいと分類した Decorator のうち、アクティブノードからルートまでの経路上のものと、有効な補助ノードのものだけです。判定結果と、アセットに書かれた比較条件（Editor のコマンドで読める）を組み合わせると、Blackboard の値について 1 ビットずつ推測できます。
3. **実行経路そのもの** — アクティブなノード、有効な補助ノード、記録の遷移。条件の評価結果を反映しているので、ツリーの構造と合わせれば Blackboard の値を推測できます。これらの観測こそがコマンドの目的であり、塞げません。

**有効にする。** `Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に、必要な Capability を追加します。

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeBlackboardValueRead
+AllowedCapabilities=RuntimeAIBehaviorProjectCodeExecute
```

そのあとエディタを再起動するか、`AllowCapabilityReload=True` なら `UAIP.Core.ReloadCapabilities` を呼びます（再起動なしで反映されます）。行を消してもう一度読み直せば外れます。与えられていない間、それを要するコマンドは、足りない Capability の名前を示した `CapabilityNotAvailable` で失敗します。この判定はパラメータやプレイセッションを見るより前に行われ、artifact は作られません。

**デモ版には含まれません。** `DescribeBehaviorTreeWithProjectCode` はデモバイナリに含まれず、コマンドは存在しません（`CommandNotFound`）。`RuntimeAIBehaviorProjectCodeExecute` はデモ版にも DefaultDenied で登録され、「このエディションでは使えない」の印が付きます（[デモ版が提供しない Capability](#デモ版が提供しない-capability)）。デモ版のどのコマンドも要求しないので、ini に書いても効果はなく、起動時に警告が出ます。`QueryCapabilities` は `UnavailableReason: "NotInThisEdition"` を付けて列挙します。残りの 7 コマンドは含まれます。`RuntimeBlackboardValueRead` はデモにも登録されていますが、デモの ini が付与するのは `RuntimeCVarRead` だけなので、デモ版でも `GetBlackboardValues` には上の `+AllowedCapabilities=RuntimeBlackboardValueRead` の行が要ります。

**明示的に拒否する。** `+DeniedCapabilities=RuntimeBlackboardValueRead` は、同じ Capability が許可されていても、`GetBlackboardValues` と `DescribeBehaviorTreeWithProjectCode` を `PolicyViolation` で拒否します（拒否が優先）。`+DeniedCapabilities=RuntimeAIBehaviorProjectCodeExecute` は `DescribeBehaviorTreeWithProjectCode` だけを拒否します。`+DeniedCapabilities=RuntimeInspect` は、BehaviorTree の **8 コマンドすべて**を `PolicyViolation` で拒否します — `RuntimeInspect` を要求するほかのコマンドも同様です。どの拒否でも artifact は作られません。

#### Runtime StateTree の観測

StateTree のコマンド（[`UAIP.Runtime.StateTree`](commands.md#uaipruntimestatetree-)）🧩 は、AI が実行している StateTree を観測します。`StateTree` と `GameplayStateTree` の両プラグインが必要で、どちらかが無効だとコマンドは登録されず、呼ぶとプラグイン名を添えた `CommandNotFound` を返します（状態は `UAIP.Core.ListIntegrations` で分かります）。デモバイナリには含まれません。7 つすべてが読むだけです。6 つは DefaultAllow の `RuntimeInspect` だけで使えます。`DumpStateTreeInstanceData` には、さらに以下の Capability が必要で、これは既定で無効です。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeStateTreeInstanceDataRead` 🧩 | StateTree が持つ値 — ツリーのパラメータ、各アクティブな状態のパラメータ、各アクティブなノードのインスタンスデータ — を読む — `DumpStateTreeInstanceData`。`RuntimeInspect` に**加えて**必要です。これらの値はプロジェクトのデータで、AI クライアントに渡され、artifact に書き込まれるため、既定で無効です。ツリーの構造（状態・タスク・遷移・実行状態）は対象外です。この Capability は、StateTree のコマンドを含むビルドでだけ登録されます |

> ⚠️ **何が出るか。** `DumpStateTreeInstanceData` は、呼び出した時点の値を返します。秘密と判定した値は `***`（それを含む構造体は丸ごと）で、判定が見分けられないものはそのまま返ります。値はリフレクションで読み、ノードやその他のプロジェクトの型の関数は実行しません。上限があるのは量であって種類ではありません。構造体は 1 段展開し、コンテナは先頭の要素を残し、文字列は切り、参照はパスで書き、バイト予算に収まらないものは切るか省いてその旨の印を付けます。ツリーに送られたイベントの中身は記録にも Dump にも出さず、型名だけを出します。AI クライアントがプロジェクトの StateTree に入れているものを読んでよい場合にだけ、この Capability を付与してください。

> ⚠️ **一度作られた artifact は、Capability を外しても残ります** — [Runtime AI のビヘイビアツリーと Blackboard](#runtime-ai-のビヘイビアツリーと-blackboard) の注意書きを参照してください。

そこに挙げた「既定で許可されたコマンドが、それでも明かすもの」の 3 つは StateTree にも当てはまります。アクティブな状態と記録の遷移は実行経路であり、条件の評価結果を反映しているので、ツリーの構造と合わせれば Capability が守る値を推測できます。同じ理由で許容します。

**有効にする。**

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeStateTreeInstanceDataRead
```

そのあとエディタを再起動するか、`AllowCapabilityReload=True` なら `UAIP.Core.ReloadCapabilities` を呼びます。行を消してもう一度読み直せば外れます。与えられていない間、`DumpStateTreeInstanceData` は `RuntimeStateTreeInstanceDataRead` の名前を示した `CapabilityNotAvailable` で失敗します。この判定はパラメータやプレイセッションを見るより前に行われ、artifact は作られません。

**明示的に拒否する。** `+DeniedCapabilities=RuntimeStateTreeInstanceDataRead` は、同じ Capability が許可されていても、`DumpStateTreeInstanceData` を `PolicyViolation` で拒否します（拒否が優先）。`+DeniedCapabilities=RuntimeInspect` は、StateTree の **7 コマンドすべて**を `PolicyViolation` で拒否します — `RuntimeInspect` を要求するほかのコマンドも同様です。

#### Runtime Chaos 破壊

Chaos 破壊のコマンド（[`UAIP.Runtime.ChaosDestruction`](commands.md#uaipruntimechaosdestruction)）は、実行中のゲームを観測します。8 つのうち 7 つ（`ListGeometryCollections`、`DumpGeometryCollectionState`、`DumpChaosFieldState`、`StartDestructionCapture`、`GetDestructionEventLog`、`StopDestructionCapture`、`CaptureGeometryCollectionStrain`）は読むだけで、DefaultAllow の `RuntimeInspect` 以外は要りません。残りの `EnableForcedDestructionNotify` はゲーム自身の設定を変えるので、既定で拒否される次の Capability も必要です。モジュールにプラグインの依存はないため、🧩 は付きません。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeChaosDestructionForcedNotifyControl` | capture が追跡している Geometry Collection コンポーネントの破壊の通知を有効にする — `EnableForcedDestructionNotify`。`RuntimeInspect` に加えて必要です。実行中のゲームを変え、その変更の一部は以下のとおり元に戻せないため、既定で拒否されます |

> ⚠️ **ゲームへの副作用。** 通知を強制している間は、ゲーム自身の破壊・衝突のリスナーにも、capture だけでなくそのイベントが届きます。また、エンジンは通知を有効にするたび、および元に戻すときに、コンポーネントの Chaos イベントをすべて登録解除して登録し直すので、別の経路で登録したリスナーに影響が出ることがあります。ゲームがそれを許容できる環境にだけ付与してください。

> ⚠️ **一部は元に戻せません。** 通知を有効にすると、ソルバーのイベントフィルターが上がります。エンジンにはこれを下げる手段がありません。capture が止まり、通知そのものが元に戻った後も、プレイセッションが終わるまで、ソルバーはそのイベントデータを作り続けます。

**何が元に戻るか。** 通知を強制した capture が止まる（`StopDestructionCapture`、時間切れ、置き換え、セッション終了）と、どの capture も強制しなくなった通知は、強制した値のままなら元に戻します。その間にゲームが切った通知はゲームが設定したままにします。ゲームが有効に書き戻した通知はこちらの設定と区別できないため、同じく元に戻します。プレイワールドが片付けられるときは、コンポーネントごと無くなるので何も戻しません。

**デモ版では提供されません。** `EnableForcedDestructionNotify` はデモ版に含まれず、コマンドは存在しません（`CommandNotFound`）。`RuntimeChaosDestructionForcedNotifyControl` はデモ版にも DefaultDenied で登録され、「このエディションでは使えない」の印が付きます（[デモ版が提供しない Capability](#デモ版が提供しない-capability)）。ini に書いても効果はなく、起動時に警告が出ます。読み取り専用の 7 コマンドは提供されます。

**有効にする。** `Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に Capability を追加します。

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeChaosDestructionForcedNotifyControl
```

その後、エディタを再起動します。`AllowCapabilityReload=True` なら `UAIP.Core.ReloadCapabilities` で再起動なしに反映できます。行を削除して再度リロードすれば、また外れます。付与していない間、`EnableForcedDestructionNotify` は `RuntimeChaosDestructionForcedNotifyControl` を示して `CapabilityNotAvailable` で失敗し、通知は何も変わりません。Capability を外しても、すでに強制した通知は元に戻りません。その capture が止まるときに戻ります。

**明示的に拒否する。** `+DeniedCapabilities=RuntimeChaosDestructionForcedNotifyControl` は、同じ Capability が許可されていても `EnableForcedDestructionNotify` を `PolicyViolation` で拒否します（拒否が優先）。`+DeniedCapabilities=RuntimeInspect` は、`RuntimeInspect` を必要とする他のすべてのコマンドとともに、Chaos 破壊の **8 つすべて** を `PolicyViolation` で拒否します。

#### Runtime ナビゲーション

ナビゲーションのコマンド（[`UAIP.Runtime.Navigation`](commands.md#uaipruntimenavigation)）は、ワールドのナビゲーションメッシュと経路探索を観測します。8 つのうち 7 つ（`DumpNavigationSystemState`、`FindPath`、`IsLocationReachable`、`DumpNavMeshTiles`、`QueryNavModifiers`、`GetPathFollowingState`、`WaitForNavigationBuild`）は読むだけで、DefaultAllow の `RuntimeInspect` 以外は要りません。残りの `RebuildNavigation` は、実行中のゲームのメッシュの再生成を予約するので、次の 1 つ目の Capability が必要です。既定より多い探索ノード数を求める経路クエリには、2 つ目も必要です。どちらも既定で拒否されます。モジュールにプラグインの依存はないため、🧩 は付きません。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeNavigationBuild` | プレイワールドのナビゲーションメッシュの再生成を、ワールド全体または 1 つの領域について予約する — `RebuildNavigation`。このコマンドでは `RuntimeInspect` の代わりに必要です。ワールド内のすべての AI が移動に使うナビゲーションデータを変え、予約した再生成は対象の範囲を作り終えるまでワーカースレッドで動き続けるため、既定で拒否されます |
| `RuntimeNavigationExtendedSearchExecute` | 8192 を超え 65534 までの探索ノードで経路クエリを実行する — `FindPath` と `IsLocationReachable` の `MaxSearchNodes`。`RuntimeInspect` に加えて必要です。ナビゲーションメッシュ上のすべてのクエリが共有するノードプールは、要求された最大の大きさまで広がり、縮まないこと、また大きな探索はゲームスレッドを長く占有することから、既定で拒否されます。付与されていなくても、8192 ノード以下の要求は通常どおり動きます |

`RuntimeNavigationExtendedSearchExecute` は、この 2 つのコマンドが宣言する `RequiredCapabilities` には含まれません。要求に必要な Capability が、指定された `MaxSearchNodes` で決まるためです。そのため要求の実行時に、パラメータの検証の後、プレイワールドを探す前に判定します。付与なしで 8192 を超える要求は、`RuntimeNavigationExtendedSearchExecute` の名前を示した `CapabilityNotAvailable` で失敗します。65534 を超える要求は、何が付与されていても `InvalidParams` です。`MaxSearchNodes` を省いた場合は拒否されません。フィルタ自身の値が 8192 を超えるときは 8192 に下げ、応答がそのことを示します（`Limitations: SearchNodesClamped`）。`DumpNavigationSystemState` は `SearchLimits` に上限・Capability の名前・呼び出したセッションが持っているかを返すので、クライアントは事前に知ることができます。

**提供しないものと、代わりに使うもの。** ナビゲーションメッシュの同期的な全体ビルドは、終わるまでゲームスレッドを止め、上限がなく、エディタブリッジは 30 秒応答しないエディタを停止と判定します。領域のタイルをいったん削除して入れ直す再生成は、先にタイルを捨てます。どちらも提供しません。代わりに `RebuildNavigation`（ワールド全体、または `Box`）を実行し、続けて `WaitForNavigationBuild` を使ってください。前者は再生成を予約してすぐ応答し、後者はナビゲーションシステムが静止するまで待ちます。

**デモ版では提供されません。** `RebuildNavigation` はデモ版に含まれず、コマンドは存在しません（`CommandNotFound`）。`RuntimeNavigationBuild` はデモ版にも DefaultDenied で登録され、「このエディションでは使えない」の印が付きます（[デモ版が提供しない Capability](#デモ版が提供しない-capability)）。ini に書いても効果はなく、起動時に警告が出ます。読み取り専用の 7 コマンドは提供され、探索ノードの拡張の Capability も提供されます。

**有効にする。** 必要な Capability を `Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に追加します。

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeNavigationBuild
+AllowedCapabilities=RuntimeNavigationExtendedSearchExecute
```

その後、エディタを再起動します。`AllowCapabilityReload=True` なら `UAIP.Core.ReloadCapabilities` で再起動なしに反映できます。行を削除して再度リロードすれば、また外れます。付与していない間、`RebuildNavigation` は `RuntimeNavigationBuild` を示して `CapabilityNotAvailable` で失敗し、何も予約されません。すでに予約した再生成は取り消されません。

**明示的に拒否する。** `+DeniedCapabilities=RuntimeNavigationBuild` は、同じ Capability が許可されていても `RebuildNavigation` を `PolicyViolation` で拒否します（拒否が優先）。`+DeniedCapabilities=RuntimeNavigationExtendedSearchExecute` は、8192 を超える探索ノードの要求を `PolicyViolation` で拒否し、`FindPath` と `IsLocationReachable` のそれ以外の使い方は動いたままです。`+DeniedCapabilities=RuntimeInspect` は、`RuntimeInspect` を必要とする他のすべてのコマンドとともに、読み取り専用のナビゲーション **7 コマンドすべて** を `PolicyViolation` で拒否します。

#### Runtime アニメーション

アニメーションを観測するコマンド（[`UAIP.Runtime.Animation`](commands.md#uaipruntimeanimation)）は読み取るだけで、アニメーションの挙動を変えません。7 つのうち 6 つは DefaultAllow の `RuntimeInspect` だけで使えます: `DumpAnimInstanceState`、`GetAnimStateMachineStates`、`GetAnimBlendWeights`、`GetActiveMontages`、`GetAnimCurveValues`、`GetMotionMatchingState`（最後の 1 つは PoseSearch プラグインが有効なときだけ存在する 🧩 で、デモ版には含まれません）。変数のダンプには、さらに以下の Capability が必要で、これは既定で無効です。このモジュールはプラグインに依存しないため、🧩 は付きません。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeAnimInstanceVariableRead` | プロジェクトが持つ AnimInstance クラスが宣言した変数を値までダンプする — `DumpAnimInstanceVariables`。`RuntimeInspect` に**加えて**必要です。プロジェクトが持つクラスの変数には任意のプロジェクトのデータを持たせられ、その値が AI クライアントへ渡り artifact にも書かれるため、既定で無効です。ほかのコマンドが読むのはアニメーションシステム自身が定義する状態（ステートマシン・ウェイト・モンタージュ・カーブ）だけで、プロジェクトが宣言した変数は読みません |

> ⚠️ **何が出るか。** `DumpAnimInstanceVariables` は、呼び出した時点の値を返します。秘密と判定した変数（メタデータ・秘密らしい名前・型による）は `***` ですが、**名前も型も手がかりにならない文字列やパスは、そのまま artifact に書かれます。** そのため、一部の値を伏せて既定で出す形ではなく、許可制にしています。上限があるのは量であって種類ではありません。コンテナは先頭 32 要素まで、文字列は 1024 文字で切り、構造体は 1 段だけ展開し、参照は参照先のパスだけを書きます（たどることも読み込むこともしません）。サイズの予算を使い切ると、変数や AnimInstance ごと省いてそのことを示します。ダンプされるのは、プロジェクトの Anim Blueprint と C++ クラス、およびプロジェクトの `Plugins/` に入れたプラグインが宣言した変数だけです。エンジン本体・エンジンに同梱されたプラグイン・エンジン側にある親クラスが宣言した変数や、ノードの内部構造は出しません。プロジェクトが AnimInstance の変数に持たせているものを AI クライアントに読まれてよい環境でだけ与えてください。

> ⚠️ **一度作られた artifact は、Capability を外しても残ります。** 成功した呼び出しはどれも、結果の全体を JSON の artifact として保存します。`RuntimeAnimInstanceVariableRead` を外すと新しいダンプは作れなくなりますが、作られたものは消えません。Artifact の自動 GC が消すまで artifact ストアに残り（[設定リファレンス](config.md) の `[UAIP.ArtifactGC]`）、作ったセッションは `UAIP.Core.Artifacts.GetArtifact` で読み直せ、UAIP の作業ディレクトリを読める人なら誰でもファイルを読めます。値を残してはならない場合は、それらのファイルを自分で削除してください。

**有効にする。** `Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に追加します。
```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeAnimInstanceVariableRead
```

そのあとエディタを再起動するか、`AllowCapabilityReload=True` なら `UAIP.Core.ReloadCapabilities` を呼びます（再起動なしで反映されます）。行を消してもう一度読み直せば外れます。与えられていない間、`DumpAnimInstanceVariables` は `RuntimeAnimInstanceVariableRead` の名前を示した `CapabilityNotAvailable` で失敗します。この判定はパラメータやプレイセッションを見るより前に行われ、artifact は作られません。

**明示的に拒否する。** `+DeniedCapabilities=RuntimeAnimInstanceVariableRead` は、同じ Capability が許可されていても、`DumpAnimInstanceVariables` を `PolicyViolation` で拒否します（拒否が優先）。`+DeniedCapabilities=RuntimeInspect` は、アニメーションを観測する **7 コマンドすべて**を `PolicyViolation` で拒否します — `RuntimeInspect` を要求するほかのコマンドも同様です。どちらの拒否でも artifact は作られません。

#### Runtime ネットワークとレプリケーション

ネットワークのコマンド（[`UAIP.Runtime.Network`](commands.md#uaipruntimenetwork)）は、実行中のゲームの NetDriver・コネクション・レプリケーションを観測し、パケットエミュレーションを変更できます。7 つのうち 3 つ（`GetNetDriverState`、`ListNetConnections`、`DumpActorReplication`）は読むだけで、DefaultAllow の `RuntimeInspect` 以外は要りません。コネクションの生のアドレスを読む、レプリケートされるプロパティの値を読む・比べる、パケットエミュレーションを変更する、にはそれぞれ次の Capability のどれかが必要です。3 つとも既定で拒否されます。モジュールにプラグインの依存はないため、🧩 は付きません。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeNetworkConnectionAddressRead` | 各コネクションの生のリモートアドレス（IP アドレスとポート）を書く — `IncludeRemoteAddress: true` を指定した `ListNetConnections`。`RuntimeInspect` に**加えて**必要です。IP アドレスは多くの法域で個人データに当たるため、既定で拒否されます。付与されていなくても `ListNetConnections` は通常どおり動き、アドレスの種類（`AddressKind`: `Loopback`・`Private`・`Public`・`Unknown`）だけを返します |
| `RuntimeNetworkReplicatedPropertyValueRead` | アクターとそのコンポーネントのレプリケートされるプロパティの値を読み、サーバーとクライアントの間で比べる — `DumpReplicatedPropertyValues` と `CompareReplicatedProperties`。`RuntimeInspect` に**加えて**必要です。値は AI クライアントへ渡り artifact にも書かれ、下に書くとおり個人データが入りうるうえ、ランタイムでの秘密の伏せは判定であって保証ではないため（[秘密値の平文での読み取り](#秘密値の平文での読み取り) の **ランタイムのダンプ**）、既定で拒否されます。秘密の値は `***` になり、平文が artifact に書かれることはありません。この Capability を付与しても秘密は平文になりません。比較が返す一致・不一致もその値から導かれるので、この Capability で保護します |
| `RuntimeNetworkEmulationControl` | 実行中のゲームの NetDriver とそのコネクションのパケットエミュレーション設定（遅延・損失・ジッター・重複・順序入れ替え）を変更し、元に戻す — `SetNetworkEmulation` と `ResetNetworkEmulation`。これらのコマンドでは `RuntimeInspect` の代わりに必要です。変更すると、戻すまでコネクションの品質が落ちるため、既定で拒否されます |

`RuntimeNetworkConnectionAddressRead` は、`ListNetConnections` が宣言する `RequiredCapabilities` には含まれません。要求に必要かどうかが `IncludeRemoteAddress` で決まるためです。そのため要求の実行時に、プレイワールドを探す前に判定します。付与なしで `IncludeRemoteAddress: true` を指定した要求は、`RuntimeNetworkConnectionAddressRead` の名前を示した `CapabilityNotAvailable` で失敗します。この Capability はデモ版を含むすべてのビルドで登録されます。

> ⚠️ **値に何が入りうるか。** `DumpReplicatedPropertyValues` が返すレプリケートされる値には、プロジェクトがレプリケートするほかのものと並んで、**`PlayerState` のレプリケートされる `UniqueId`（プレイヤーのプラットフォームアカウント識別子）やプレイヤー名**が入りえます。それを AI クライアントに読まれてよい環境でだけ `RuntimeNetworkReplicatedPropertyValueRead` を与えてください。

> ⚠️ **一度作られた artifact は、Capability を外しても残ります。** これは `RuntimeNetworkConnectionAddressRead` と `RuntimeNetworkReplicatedPropertyValueRead` のどちらにも当てはまります。成功した呼び出しはどれも、結果の全体を JSON の artifact として保存します。Capability を外すと新しい読み取りはできなくなりますが、作られた artifact は消えません。Artifact の自動 GC が消すまで artifact ストアに残り（[設定リファレンス](config.md) の `[UAIP.ArtifactGC]`）、作ったセッションは `UAIP.Core.Artifacts.GetArtifact` で読み直せ、UAIP の作業ディレクトリを読める人なら誰でもファイルを読めます。アドレスや値を残してはならない場合は、それらのファイルを自分で削除してください。

> **完了通知ではアドレスと値を伏せますが、応答と artifact では伏せません。** エディタの完了通知に流す応答のコピー（エディタ自身の通知と、コマンドを記録するコード — 監査記録・ログ — が読むもの）では、`ListNetConnections` の各 `RemoteAddress` と `DumpReplicatedPropertyValues` の各プロパティの `Value` が `"<redacted>"` になります。AI クライアントが受け取る応答と artifact には元の値が残るので、誰が読めるかを決めるのは引き続き上の Capability です。[コマンド — 完了通知と監査記録で伏せるもの](commands.md#完了通知と監査記録で伏せるもの) を参照してください。

> ⚠️ **`RuntimeNetworkEmulationControl` を外す前に、パケットエミュレーションを元に戻してください。** 変更は、戻すか NetDriver が破棄される — PIE セッションの終了時、またはクライアントが別のマップへ移動して再接続したとき — まで残ります。`ResetNetworkEmulation` にも同じ Capability が必要なので、外す前に呼んでください。外した後は UAIP から設定を戻せず、NetDriver が破棄されるまで変更が残ります。また、NetDriver 全体を変更すると、エンジンはその NetDriver が破棄されるまで、戻した後も、プロジェクト設定から設定を読み直さなくなります。

**デモ版と Shipping ビルドでは提供されません。** `DumpReplicatedPropertyValues`・`CompareReplicatedProperties`・`SetNetworkEmulation`・`ResetNetworkEmulation` はデモ版に含まれず、デモ版では `CommandNotFound` を返します。`RuntimeNetworkReplicatedPropertyValueRead` と `RuntimeNetworkEmulationControl` はデモ版にも DefaultDenied で登録され、このエディションでは使えない印が付きます（[デモ版が提供しない Capability](#デモ版が提供しない-capability) を参照）。ini に書いても効果はなく、起動時に警告が出ます。`SetNetworkEmulation`・`ResetNetworkEmulation`・`RuntimeNetworkEmulationControl` は、エンジンのパケットエミュレーションを使えるビルドでだけ登録されるため、Shipping ビルドにはどれもありません。コマンドは `CommandNotFound` を返し、Capability はカタログに現れないので、ini に書いてもやはり効果はありません。読み取り専用の 3 コマンドと `RuntimeNetworkConnectionAddressRead` はデモ版でも提供されます。

**有効にする。** 必要な Capability を `Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に追加します。

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeNetworkConnectionAddressRead
+AllowedCapabilities=RuntimeNetworkReplicatedPropertyValueRead
+AllowedCapabilities=RuntimeNetworkEmulationControl
```

その後、エディタを再起動します。`AllowCapabilityReload=True` なら `UAIP.Core.ReloadCapabilities` で再起動なしに反映できます。行を削除して再度リロードすれば、また外れます。付与していない間、それを必要とするコマンドは、その名前を示した `CapabilityNotAvailable` で失敗し、artifact は作られません。`SetNetworkEmulation` と `ResetNetworkEmulation` は読み取り専用ではないため、安全ポリシーが読み取り専用モードのときも `PolicyViolation` で拒否されます。

**明示的に拒否する。** 3 つのどれかに `+DeniedCapabilities=` を指定すると、同じ Capability が許可されていても、それを必要とするコマンドを `PolicyViolation` で拒否します（拒否が優先）。`RuntimeNetworkConnectionAddressRead` の場合に拒否されるのは `IncludeRemoteAddress: true` の要求だけで、`ListNetConnections` のそれ以外の使い方は動いたままです。`+DeniedCapabilities=RuntimeInspect` は、`RuntimeInspect` を必要とする他のすべてのコマンドとともに、それを必要とする 5 コマンド — `GetNetDriverState`、`ListNetConnections`、`DumpActorReplication`、`DumpReplicatedPropertyValues`、`CompareReplicatedProperties` — を `PolicyViolation` で拒否します。どの拒否でも artifact は作られません。

#### Runtime Subsystem

Subsystem のコマンド（[`UAIP.Runtime.Observation`](commands.md#subsystem2)）は読み取るだけで、Subsystem を変更することも、その関数を呼ぶこともありません。`ListSubsystems` は DefaultAllow の `RuntimeInspect` だけで使え、プロパティの値は読みません。`DumpSubsystemState` は、既定で拒否されている下の Capability も必要とします。このモジュールにはプラグインの要件が無いため、🧩 は付きません。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeSubsystemStateRead` | 1 つの Subsystem の実体（Engine・GameInstance・World・LocalPlayer）のすべてのプロパティの値を出力します。**プロジェクトが独自に定義した Subsystem が宣言するプロパティも含みます** — `DumpSubsystemState`。`RuntimeInspect` に加えて必要です。値はプロジェクトが保持しているもので、AI クライアントへ渡され artifact に書き出されるうえ、ランタイムでの秘密の伏せは判定であって保証ではないため（[秘密値の平文での読み取り](#秘密値の平文での読み取り) の **ランタイムのダンプ**）、既定では拒否されています。秘密の値は `***` になり、平文が artifact に書かれることはありません。この Capability を付与しても秘密は平文になりません |

> ⚠️ **何が出力されるか。** `DumpSubsystemState` は、呼び出した時点の値を返します。秘密と判定した値（メタデータ・秘密らしい名前・型による）は `***` になりますが、判定が見分けられないトークン・キー・アカウント情報などは、Subsystem が持っていればそのまま出ます。制限されるのは量であって種類ではありません: 構造体は 1 段だけ展開され、コンテナは先頭 32 要素、文字列は 1024 文字で切られ、参照は参照先のパスで書かれ（辿ることもロードすることもしません）、デリゲートは生きている束縛の数で書かれ、1 回の要求のプロパティが合計 256 KiB を超えると残りは省かれて印が付きます。エディタ専用のプロパティと、Subsystem の共通の基底クラスが持つプロパティは出力されません。プロジェクトが Subsystem に保持しているものを AI クライアントが読んでよい環境でだけ、この Capability を許可してください。

> ⚠️ **ワーカースレッドが書き換え中の値は、安全に読めません。** Subsystem のプロパティを、読み取る瞬間にワーカースレッドが書き換えているかどうかを、UAIP は判別できません。書き換えられている場合、読み取りは安全ではなく、中途半端な値を返すことがあり、最悪の場合はエディタやゲームがクラッシュします。UAIP にはそれを事前に検出する手段がありません。`RuntimeSubsystemStateRead` を許可するかどうかは、プロジェクトの Subsystem を踏まえて判断してください。ワーカースレッドから書き込まれていると分かっている Subsystem は、それが動いているあいだにダンプしないでください。

> ⚠️ **すでに作られた artifact は、Capability を外しても残ります。** 成功した呼び出しは、結果の全体を JSON artifact として保存します。`RuntimeSubsystemStateRead` を外すと新しいダンプは止まりますが、すでに作られたものは消えません。artifact のガベージコレクション（[設定](config.md) の `[UAIP.ArtifactGC]`）が消すまで artifact ストアに残り、作ったセッションは `UAIP.Core.Artifacts.GetArtifact` で読み戻せ、UAIP の作業ディレクトリを読める人ならファイルを読めます。値を残したくないときは、そのファイルを自分で削除してください。

**許可する。** `Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に Capability を追加します。

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeSubsystemStateRead
```

その後、エディタを再起動するか、`AllowCapabilityReload=True` の環境では `UAIP.Core.ReloadCapabilities` を呼べば、再起動せずに反映されます。行を削除してもう一度リロードすれば外せます。デモ版の既定の設定もこれを許可していないので、デモ版でも同じ行が必要です。許可されていないあいだ、`DumpSubsystemState` は `RuntimeSubsystemStateRead` の名前を示した `CapabilityNotAvailable` で失敗します。この確認はパラメータやプレイセッションを調べるより前に行われ、artifact は作られません。

**明示的に拒否する。** `+DeniedCapabilities=RuntimeSubsystemStateRead` は、同じ Capability が許可されていても、`DumpSubsystemState` を `PolicyViolation` で拒否します（拒否が優先されます）。`+DeniedCapabilities=RuntimeInspect` は、`RuntimeInspect` を必要とする他のすべてのコマンドと一緒に、Subsystem の**両方の**コマンドを `PolicyViolation` で拒否します。どちらの拒否でも artifact は作られません。

#### Runtime ゲームビューポートの UI

ゲームビューポートの UI のコマンドは、AI が実行中のゲームの UI を読み取り、操作できるようにします（[`UAIP.Runtime.Observation`](commands.md#ゲームビューポートの-ui-と-hud4)・[`UAIP.Runtime.Input`](commands.md#ゲームビューポートの-ui-入力3)）。UI の構造を読むだけなら DefaultAllow で、`DumpGameViewportWidgets`・`FindGameViewportWidgets`・`DumpHUDState` は `RuntimeInspect` だけで使えます。以下はすべて既定で無効です。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeUIInputInject` | 実行中のゲームの UI を、その入力経路で操作する — `ClickGameViewportWidget`・`PressGameViewportUIKey`・`TypeGameViewportText`。**`RuntimeInputInject` とは別**です。後者は入力をゲームへ直接注入するもので UI は操作できず、この Capability は `InjectInputKey` などを許可しません。要求を受け付けたときと、実際に送る直前に確かめます |
| `RuntimeUIEditorReservedKeyInject` | エディタ内の PIE で、エディタが自身の PIE 用コマンドに割り当てている UI キー（既定では PIE を停止する Escape）を送る。`RuntimeUIInputInject` に**加えて**必要です。ショートカットの割り当ては、その時点のものを読みます（割り当てを変えていればそれに従い、物理キーボードの修飾キーを押している間は、その修飾キー付きの割り当ても見ます）。割り当てを読めないときは、UI 用のキーをすべて拒否します。Standalone とパッケージ版では制限されません |
| `RuntimeWidgetTextRead` | **すべての**テキスト Widget のテキストと、入力欄の値を、画面に出ているかを問わず読む — `DumpGameViewportWidgetTexts`。切り取られた・透明な・折りたたまれたテキストは画面キャプチャでは読めず、値は AI クライアントへ渡り artifact にも保存されるため、既定で無効です。通常のダンプ（`IncludeText` 付きの `DumpGameViewportWidgets`）が平文にするのは画面に出ているテキストだけで、入力欄は長さの区分しか返しません。CommonUI のアクションの表示テキストを読む `GetActionDisplayNames` もこれを必要とします（[Runtime CommonUI の観測](#runtime-commonui-の観測) を参照） |
| `RuntimeWidgetPasswordTextRead` | `DumpGameViewportWidgetTexts` の応答に、パスワード欄（またはパスワード欄かどうか判定できない欄）の平文を含める。`RuntimeWidgetTextRead` に**加えて**必要です。値は応答にだけ入り（最大 16 件・各 256 文字）、artifact にも完了通知にも監査記録にも書かれません。安全設定 `AllowRuntimePasswordFieldRead` も必要です（下記参照）。運用者が `DeniedCapabilities` で明示的に拒否した Capability では、返りません |

> ⚠️ **UI が処理しなかった入力はゲームに届きえます。** 人の入力と同じく、UI が消費しなかったクリックやキーはゲーム側の入力（移動・攻撃など）になることがあります。応答は入力がゲームまで届いたかを示し、各操作の応答にはこの注意書きが付きます。`Success` は人の入力と同じ経路で送り終えたという意味で、ボタンの処理が動いたことは保証しません。

> ⚠️ **`DumpGameViewportWidgetTexts` の artifact に入るもの。** 表示されていないものを含め、ゲームの UI のすべてのテキストが artifact に書かれます。artifact は既定で 24 時間残り、既定の HTTP 設定では ID を知っていれば誰でも取得できます。Capability を外すと新しいダンプは止まりますが、すでに作られたものは消えません。AI クライアントが UI の持つすべての内容を読んでよい環境でだけ許可してください。パスワード欄（とパスワード欄かどうか判定できない欄）は例外です。そのエントリは `Value: "***"` と `IsMasked: true` になり、artifact のトップレベルの `MaskedFields` と `UnverifiedMaskedFields` に `TypePath` で一覧されます。

**有効にする。** `Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に Capability を追加します:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeUIInputInject
; +AllowedCapabilities=RuntimeUIEditorReservedKeyInject
; +AllowedCapabilities=RuntimeWidgetTextRead
; +AllowedCapabilities=RuntimeWidgetPasswordTextRead
```

その後エディタを再起動します。`AllowCapabilityReload=True` の環境では `UAIP.Core.ReloadCapabilities` を呼べば再起動なしで反映できます。許可されていない間、それを必要とするコマンドは、その名前を示した `CapabilityNotAvailable` で失敗します。これらに `+DeniedCapabilities=` を指定すると、同じ Capability が許可されていても `PolicyViolation` で拒否されます（拒否が優先）。`+DeniedCapabilities=RuntimeInspect` は、上の DefaultAllow の 3 コマンドも拒否します。

**パスワード欄への入力 — `AllowRuntimePasswordFieldWrite`。** `RuntimeUIInputInject` が許可されていても、この安全設定がオンでない限り、`TypeGameViewportText` はパスワード欄と、パスワード欄かどうか判定できない欄への入力を `PolicyViolation` で拒否します。エディタ自身の UI（`FillForm`）を対象にする `AllowPasswordFieldWrite` とは独立です。`[UAIP.SafetyPolicy]` か、起動引数 `-uaip-policy-allow-runtime-password-field-write=True` で設定でき、`QueryCapabilities` は現在の状態を `OperationalConstraints.IsRuntimePasswordFieldWriteAllowed` で返します。打った文字列はログにも応答にも記録にも残りませんが、CLI（`-uaip-request=`、`-uaip-request-file=`）で渡した場合は、そのコマンドラインやファイルに残ります。

**ゲームのパスワード欄を読む — `AllowRuntimePasswordFieldRead`。** `DumpGameViewportWidgetTexts` がパスワード欄の平文を返すのは、セッションが `RuntimeWidgetPasswordTextRead` を持ち、**かつ**この安全設定がオンのときだけです。エディタ自身の UI（`SnapshotUI`）を対象にする `AllowPasswordFieldRead` とは独立しています。`[UAIP.SafetyPolicy]` で設定するか、起動フラグ `-uaip-policy-allow-runtime-password-field-read=True` で指定し、エディタを再起動してください（起動時に読まれます）。`QueryCapabilities` は `OperationalConstraints.IsRuntimePasswordFieldReadAllowed` として報告します。Capability だけの場合、呼び出しは成功し、値は伏せられます。伏せたエントリは `***` のままで、`Result.SecretValuesWithheldReason` は `PasswordTextWithheldBySafetyPolicy`（設定がオフ。Capability の有無によらず）になります。設定がオンで Capability が無い、または拒否されているときは `PasswordTextWithheld` です。`Result.MaskedFieldCount` と `Result.UnverifiedMaskedFieldCount` が、伏せた欄の数を示します。

**HUD の描画統計 — `EnableHUDCanvasStats`。** `DumpHUDState` がゲームビューポートの Canvas の描画統計を添えるのは、`DefaultUAIP.ini` の `[UAIP.RuntimeObservation]` で `EnableHUDCanvasStats=True` にしたときだけです。既定は `False` で、起動引数はなく、起動時に読むので、エディタまたはゲームの再起動後に効きます。何かを許可するものではなく、どのコマンドの権限も変えません。オフの間は、結果が有効にする方法を示します。

#### Runtime ゲーム入力のゲート

入力の注入コマンド（[`UAIP.Runtime.Input`](commands.md#注入ゲート)）は、ゲームがゲーム入力を受け付けていない間は注入を断ります。その判定のために、実際の入力と同じ読み方でゲームビューポートクライアントを読むので、そのプロジェクトの override が実行されます。`DumpInputState` は、それらを実行せずにゲートの判定を報告します。プロジェクトのコードを含めて注入そのものが受ける判定を、何も注入せずに見るには、次の Capability が必要です。

| Capability | 解禁する操作 |
|---|---|
| `RuntimeInputProjectCodeExecute` | ゲームビューポートクライアントのプロジェクトの override を実行して注入ゲートを評価する — `EvaluateInputGateWithProjectCode`。`RuntimeInspect` に加えて必要です。そのコードは UAIP のものではなく、ゲームにできることは何でもできるため、既定で無効です。このコマンドは読み取り専用ではないので、安全設定の読み取り専用モードでは `PolicyViolation`、モーダルダイアログや長い処理がゲームループを止めている間は `NotAllowed` で拒否されます。付与しても注入は許可されません。注入コマンドには引き続き `RuntimeInputInject` が必要です |

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeInputProjectCodeExecute
```

その後エディタを再起動します。`AllowCapabilityReload=True` の環境では `UAIP.Core.ReloadCapabilities` を呼べば再起動なしで反映できます。`+DeniedCapabilities=RuntimeInputProjectCodeExecute` を指定すると、このコマンドは `PolicyViolation` で拒否されます。

**デモ版では提供しません。** `EvaluateInputGateWithProjectCode` はデモ版のバイナリに含まれません（`CommandNotFound`）。`RuntimeInputProjectCodeExecute` はデモ版にも登録され、DefaultDenied で「このエディションには無い」印が付きます（[デモ版が提供しない Capability](#デモ版が提供しない-capability) を参照）。デモ版の `DumpInputState` は、Capability の代わりに `NotInThisEdition` を示し、コマンドへの案内は付けません。`RuntimeInputInject`・`RuntimeUIInputInject`・`RuntimeUIEditorReservedKeyInject` もデモ版に同じ形で登録され、DefaultDenied で「このエディションには無い」印が付きます。デモ版のどのコマンドもこれらを要求しないので、ini に書いても効かず、起動時に警告が出ます。

#### Runtime CommonUI の観測

CommonUI のコマンド（[`UAIP.Runtime.CommonUI`](commands.md#uaipruntimecommonui-)）🧩 は、CommonUI の活性化ウィジェットと入力の状態を観測します。`CommonUI` プラグインが必要で、無効ならコマンドは登録されず、呼ぶとプラグイン名を示した `CommandNotFound` になります。デモ版のバイナリには含まれません。`DumpActivatableStacks` と `GetInputState` は DefaultAllow の `RuntimeInspect` だけで動きます。`GetActionDisplayNames` は、テキストがゲームの表示するものなので、さらに `RuntimeWidgetTextRead` が必要です（[Runtime ゲームビューポートの UI](#runtime-ゲームビューポートの-ui) を参照）。次の Capability は既定で無効です。

| Capability | 解禁する操作 |
|---|---|
| `RuntimeCommonUIProjectCodeExecute` 🧩 | プロジェクトのコードを実行して、活性化ウィジェットが求めるものを読む — `DescribeActivatableWidgetsWithProjectCode`。`RuntimeInspect` に加えて必要です。プロジェクトの活性化ウィジェットが override しうる getter（求める入力設定とフォーカス先）を呼びます。ほかの CommonUI のコマンドはそれらを省き、`ProjectCodeFields` で示します。そのコードは UAIP のものではなく、実行中に画面を変えることも含めてゲームにできることは何でもできるため、既定で無効です。UAIP は呼び出しの前後ごとにワールドとウィジェットを確かめ直し、変わっていれば `ScreenChangedDuringProjectCode` で止めますが、任意のプロジェクトのコードを安全にすることはできません。このコマンドは読み取り専用ではないので、安全設定の読み取り専用モードでは `PolicyViolation`、モーダルダイアログや長い処理がゲームループを止めている間は `NotAllowed` で拒否されます |

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeCommonUIProjectCodeExecute
```

その後エディタを再起動します。`AllowCapabilityReload=True` の環境では `UAIP.Core.ReloadCapabilities` を呼べば再起動なしで反映できます。許可されていない間、このコマンドはその名前を示した `CapabilityNotAvailable` で失敗します。`+DeniedCapabilities=RuntimeCommonUIProjectCodeExecute` を指定するとこのコマンドは `PolicyViolation` で拒否され、`+DeniedCapabilities=RuntimeInspect` は CommonUI の 4 コマンドすべてを拒否します。

デモ版には CommonUI の連携そのものが含まれないので、`RuntimeCommonUIProjectCodeExecute` は登録されません。カタログに現れず、ini に書いても効果はありません（[デモ版が提供しない Capability](#デモ版が提供しない-capability) を参照）。

#### オプショングラフエディタ

以下の Capability はオプションプラグインへの依存があります。プラグインが有効になっていない環境では Capability が登録されません。

| Capability | 必要プラグイン | 有効になる操作 |
|---|---|---|
| `MetaSoundGraphEdit` 🧩 | `Metasound` | MetaSound グラフへのノード追加・削除・接続 |
| `MetaSoundCustomTypeEdit` 🧩 | `Metasound` | このドメインが従来からノードを受け入れてきた 4 つの Namespace（`UE` / `Metasound` / `MetasoundStandardNodes` / `MetasoundEditor`）の外から来たノードクラス — プロジェクトやプラグインのモジュールが独自の Namespace で登録したクラス、**および MetaSound アセット自身がグラフクラスとして登録される際のクラス（参照先のサブグラフやプリセット対象はこれとして現れます）** — に対して、`MetaSoundGraphEdit` に**追加で**必要になります。UE 5.8・5.9 では、一覧の名前空間でも登録元が信頼するエンジンモジュールであることを確かめます。登録元が不明な場合も、エンジンの Input・Reroute・Audio Analyzer を除きこの権限が要ります。UE 5.7 は名前空間だけで判定します。そのクラスを名指しする `AddMetaSoundNode`、および対象ノードがそのクラスである `RemoveMetaSoundNode` / `ConnectMetaSoundPins` / `DisconnectMetaSoundPins` / `SetMetaSoundNodeProperty` をゲートします。⚠️ **サブグラフ・プリセットのノードは構成上必ずこれに該当するため、この Capability を持たないセッションではどちらかを使っているグラフを編集できません。サブグラフの再利用が常態ではない他のゲート対象ドメインより、この影響は大きく出ます。** `CompileMetaSound` はこの Capability を要求せず、各 mutation コマンドが変更後に行う暗黙の再登録も要求しません。したがって、そうしたノードを**含むだけ**のアセットは従来どおりコンパイルできます。必要かどうかはリクエストが名指ししたクラス（またはノードから読み取ったクラス）で決まりコマンドでは決まらないため、ハンドラーの宣言された `RequiredCapabilities` には現れません。このドメインに「危険な型」用の独立した Capability はありません — MetaSound ノードはレジストリエントリが記述する固定の信号処理を評価するだけで、リクエストが持ち込んだコードは実行しないためです。[コマンドリファレンス — UAIP.Editor.MetaSound](commands.md#uaipeditormetasound-) を参照 |
| `DataflowGraphEdit` 🧩 | `Dataflow` | Dataflow グラフへのノード追加・削除・接続、ノードプロパティの取得・設定 |
| `DataflowReferenceEdit` 🧩 | `Dataflow` | Dataflow ノードの、あらゆる種類の参照プロパティ（オブジェクト / クラス / ソフト / ウィーク / レイジー / インターフェース参照、デリゲート、フィールドパス。構造体・コンテナに内包されたものを含む）への書き込み。`DataflowGraphEdit` に**追加で**必要で、構造体・コンテナにはさらに `PropertyStructuredEdit` が必要。ハード参照の参照先は既にロード済みでなければならず（書き込みが副作用でアセットをロードすることはない）、ソフト参照はアセットレジストリに対して検証される。グラフが指すアセットを差し替えられるため独立した権限としている |
| `ClothAssetEdit` 🧩 | `ChaosClothAsset` | Chaos Cloth Asset の作成・変換、legacy Clothing Asset の作成、Skeletal Mesh セクションへのバインド/解除、Weight Map 頂点値の設定、Import ノードへのインポート元メッシュ参照設定（いずれも破壊的操作） |
| `PCGGraphEdit` 🧩 | `PCG` | PCG グラフへのノード追加・削除・接続・移動、グラフ / インスタンスパラメータ編集、コメントボックス・サブグラフノード管理 |
| `PCGCustomNodeEdit` 🧩 | `PCG` | C++ カスタム PCG ノードへのプロパティ書き込み（`SetCustomCppPCGNodeProperty`） |
| `PCGBlueprintNodeEdit` 🧩 | `PCG` | Blueprint カスタム PCG ノードへのプロパティ書き込み（Class CDO / インスタンス 2 モード）（`SetCustomBlueprintPCGNodeProperty`） |
| `PCGGraphAssetCreate` 🧩 | `PCG` | UPCGGraph アセットを新規作成（`CreatePCGGraph`） |
| `PCGGraphExecute` 🧩 | `PCG` | アクターなしの fire-and-forget PCG グラフ実行（`RunPCGInstantGraph`） |
| `PCGVolumeCreate` 🧩 | `PCG` | APCGVolume アクターを World にスポーン（`SpawnPCGGraphInstance`） — ⚠️ `DefaultUAIP.ini` の `AllowedCapabilities` への追記禁止（World ミューテーションリスク） |
| `PCGNodeDataRead` 🧩 | `PCG` | PCG ノードの実行データビューを検査（`GetPCGNodeDataView`） — `PCG_PROFILING_ENABLED=1` 時のみ有効 |
| `PCGToolsetUnsafeNodeEdit` 🧩 | `PCG` + `PCGToolset` | `Toolset.Editor.PCG.AddNode` のノードタイプ Allowlist ガードをバイパス — ⚠️ `DefaultUAIP.ini` の `AllowedCapabilities` への追記禁止（Allowlist 迂回リスク） |
| `PCGSplineCreate` 🧩 | `PCG` | レベルビューポートを人間へ引き渡すスプライン描画の対話を開始 — ネイティブ `DrawPCGSpline` と `Toolset.Editor.PCG.DrawSpline` ブリッジ。`SafetyPolicy.AllowUserInteractionPrompt` も別途必要。この Capability は「何に触れてよいか」を、ポリシーフラグは「対話を開始すること自体が人間のビューポートと入力フォーカスを奪う」ことを表す |
| `ConversationGraphEdit` 🧩 | `CommonConversation` | `UConversationDatabase` アセットの構造的編集 |
| `ConversationCustomTypeEdit` 🧩 | `CommonConversation` | mutation が触れる `UConversationNode` 派生クラスが `/Script/CommonConversationRuntime` の外から来た場合に、`ConversationGraphEdit` に**追加で**必要になります — プロジェクトのモジュール、プラグインのモジュール、または `UConversationTaskNode` / `UConversationRequirementNode` / `UConversationSideEffectNode` / `UConversationChoiceNode`（いずれも標準グラフエディタの「Add Node」メニューが Blueprintable な基底クラスとして提示する）の Blueprint 派生サブクラスが該当します。そのようなクラスが名指しされたときの `AddConversationNode` / `AddConversationSubNode`、対象ノードまたは端点がそのようなクラスであるときの `RemoveConversationNode` / `ConnectConversationNodes` / `DisconnectConversationNodes` / `SetConversationNodeProperty` をゲートします — トップレベルノードの削除は、一緒に削除される全 SubNode についても同じ確認を行います。すべての mutation が行う暗黙のバンク再構築は、データベースが既に保持しているクラスに対してはこの Capability を一切要求しません — 再構築はリクエストが持ち込んだコードを一切実行しないため、プロジェクト製のノードを含むデータベースは付与なしにコンパイルも修復もできます。コマンドではなくリクエストで名指しされた型（または対象が持つ型）から判定されるため、どのハンドラーの宣言 `RequiredCapabilities` にも現れません。このドメインに対になる「危険な型」用の Capability はありません — `UConversationNode` 派生クラスは自身のクラスが実装する挙動を実行するだけで、リクエストが持ち込んだコードは一切実行しないためです。[コマンドリファレンス — UAIP.Editor.Conversation](commands.md#uaipeditorconversation-) を参照 |
| `EQSAssetEdit` 🧩 | `EnvironmentQueryEditor` | EQS クエリへの Generator・Test の追加・削除・プロパティ設定 |
| `EQSCustomTypeEdit` 🧩 | `EnvironmentQueryEditor` | Generator クラス・Test クラス、またはプロパティを宣言しているクラスが `/Script/AIModule` の外から来た場合に、`EQSAssetEdit` に**追加で**必要になります — プロジェクトのモジュール、プラグインのモジュール（`SmartObjects` や `MassEQS` のようなエンジンプラグインを含む）、Blueprint 生成の Test クラスが該当します。3 か所で 1 つの名前を共有しているのは意図的です — プロジェクト製の型がどの面から届くかは、その許可を与える運用者が別々に決めたい事柄ではありません。コマンドではなくリクエストで名指しされた型（または対象が持つ型）から判定されるため、どのハンドラーの宣言 `RequiredCapabilities` にも現れません |
| `EQSDelegatedGeneratorEdit` 🧩 | `EnvironmentQueryEditor` | 項目の生成が自身のコンパイル済みコードではない Generator 種別 — 内部に保持した複数の子 Generator インスタンスを走らせる `UEnvQueryGenerator_Composite` と、サブクラスがエディタで組まれたグラフを持つ `UEnvQueryGenerator_BlueprintBase` — と、そうした Generator が宣言するプロパティに対して、`EQSAssetEdit` に**追加で**必要になります。継承で判定し、クラスの出自とは独立に要求されます — `/Script/AIModule` 自身がこの 2 種を出荷しているため、クラスを信頼できることは何を実行するかについて何も語りません。⚠️ プロジェクト製の Composite 派生 Generator は**両方**に該当するため、これと `EQSCustomTypeEdit` が同時に必要です。片方だけを付与しても拒否され、もう一方が不足として名指しされます。Test 面に対になる「危険な型」用の Capability はありません — このドメインが受け入れる Test はどれも自身のコンパイル済みクラス以外の場所でコードを実行しないためです。[コマンドリファレンス — UAIP.Editor.EQS](commands.md#uaipeditoreqs-) を参照 |
| `WorldConditionsStructureEdit` 🧩 | `WorldConditions` | WorldCondition アセットへの条件追加・削除 |
| `WorldConditionsNodeEdit` 🧩 | `WorldConditions` | WorldCondition の Operator・式の深さ・プロパティの編集 |
| `WorldConditionsCustomTypeEdit` 🧩 | `WorldConditions` | 条件の型 — またはプロパティを宣言している型 — が `/Script/WorldConditions` の外から来た場合に、`WorldConditionsStructureEdit` または `WorldConditionsNodeEdit` に**追加で**必要になります。プロジェクトのモジュール、プラグインのモジュール（`SmartObjects` のようなエンジンプラグインを含む）、Blueprint 生成の型が該当します。2 か所で 1 つの名前を共有しているのは意図的です — プロジェクト製の条件は自分のプロパティを自分で宣言するため、プロパティ面に別の許可を求める理由がありません。そのような型が名指しされたときの `AddWorldCondition` / `ReplaceWorldCondition`、対象条件または書き込み対象のプロパティがそのような型であるときの `RemoveWorldCondition` / `ClearWorldConditionQuery` / `MoveWorldCondition` / `DuplicateWorldCondition` / `SetWorldConditionOperator` / `SetWorldConditionExpressionDepth` / `SetWorldConditionProperty` / `SetMultipleWorldConditionProperties` をゲートします。既にアセットに置かれているプロパティへの書き込みにも必要です — これは移行ではなく新設です。この Capability が存在する前は、プロジェクト製の条件が持つプロパティは宣言型に対する Capability 確認なしに書き込めていました。コマンドではなくリクエストで名指しされた型（または対象が持つ型）から判定されるため、どのハンドラーの宣言 `RequiredCapabilities` にも現れません。このドメインに対になる「危険な型」用の Capability はありません — 条件の `IsTrue()` は常にその条件自身の作者が書いたコンパイル済みコードであり、リクエストが持ち込むものではないためです。[コマンドリファレンス — UAIP.Editor.WorldConditions](commands.md#uaipeditorworldconditions-) を参照 |

#### セマンティック検索

| Capability | 必要プラグイン | 有効になる操作 |
|---|---|---|
| `SemanticSearchEdit` 🧩 | `SemanticSearch`（UE 5.8+） | セマンティックインデックスの再構築・キャンセル — `StartIndexing`、`CancelIndexing` |

#### Niagara 編集

以下の Capability はすべて `Niagara` プラグインが必要です。

| Capability | 有効になる操作 |
|---|---|
| `NiagaraAssetCreate` 🧩 | Niagara System および Parameter Collection アセットの作成 |
| `NiagaraBlueprintCreate` 🧩 | Niagara System・Component から Blueprint ラッパークラスを生成 |
| `NiagaraEmitterEdit` 🧩 | Niagara System へのエミッター追加・削除・設定 |
| `NiagaraStackEdit` 🧩 | Niagara エミッターへのモジュール追加・削除・スタック入力パラメータの設定、レンダラーデータの書き込み（`SetRendererData`。ネイティブ / ブリッジ共通） |
| `NiagaraStackFixApply` 🧩 | Niagara スタック診断 Issue の自動修正 |
| `NiagaraReferenceEdit` 🧩 | [公式 Toolset を名前で実行する入口](commands.md#公式-toolset-を名前で実行する)の同名のツールでも、オブジェクトやデータインターフェースの値を書くときに必要。`AddSetParameterEntry` / `AddSetParametersModule` が、型がデータインターフェースまたはオブジェクト参照であるパラメータへ `DefaultValue` を指定する場合に `NiagaraStackEdit` に加えて必要。値はオブジェクトパスで渡し、`FNiagaraVariant` のデータインターフェース / オブジェクト専用スロットへ保存されるため、参照は正しく保持されます — 他のパラメータ型が使うバイト列へ詰め込まれるわけではありません。書き込み実行時にパラメータの型から決まるため、どちらのコマンドの宣言する `RequiredCapabilities` にも現れません — [Level / アクター / プロパティ編集](#level--アクター--プロパティ編集) の Note を参照。`DefaultValue` を指定しない場合は追加の Capability は不要です。⚠️ 実運用で到達できるのは**データインターフェース**型だけです。`UTexture2D` のような通常のオブジェクト型は、この Capability が参照されるより前に、パラメータ型名の許可リストの段階で拒否されます |

#### World Partition 編集

| Capability | 有効になる操作 |
|---|---|
| `WorldPartitionEdit` | World Partition 設定の変更 — `SetWorldPartitionStreamingEnabled`、`SetRuntimeGridSettings`、`SetActorIsSpatiallyLoaded`、`SetActorRuntimeGrid`、`PinActorInWorldPartition`、`UnpinActorFromWorldPartition` |
| `DataLayerEdit` | Data Layer アセット・インスタンスの作成・削除・変更 — `CreateDataLayerAsset`、`DeleteDataLayerAsset`、`CreateDataLayerInstance`、`DeleteDataLayerInstance`、`SetDataLayerType`、`SetDataLayerInitialRuntimeState`、`SetDataLayerIsLoadedInEditor`、`SetDataLayerVisibility`、`SetParentDataLayerInstance`、`AddActorToDataLayer`、`RemoveActorFromDataLayer` |
| `HLODBuild` | HLOD データのビルドと管理 — `CreateHLODLayer`、`DeleteHLODs`、`SetActorHLODLayer`、`BuildHLODs`、`CancelHLODBuild` |

#### フォリッジ編集

| Capability | 有効になる操作 |
|---|---|
| `FoliageTypeEdit` | フォリッジタイプの登録・設定変更 — `AddFoliageTypeToLevel`、`RemoveFoliageTypeFromLevel`、`SetFoliageTypeSettings` |
| `FoliageInstanceEdit` | フォリッジインスタンスの追加・削除 — `AddFoliageInstances`、`RemoveFoliageInstances`、`ResimulateProceduralFoliage` |
| `FoliageBulkInstanceDelete` | フォリッジタイプの全インスタンスを一括削除 — `DeleteAllFoliageInstances` |

#### ConfigSettings 編集

| Capability | 有効になる操作 |
|---|---|
| `ConfigSettingsEdit` | プロジェクト設定・エディタ設定の変更および raw ini キーの書き込み — `SetSettingsValues`（`DryRun` 呼び出しにも必要）、`SetConfigValue`（ランタイム） |
| `ConfigSettingsSave` | `ISettingsSection::Save()` 経由でのディスク書き出し — `SaveSettings`（`bDisableSave` が設定されている場合は実行不可） |
| `ConfigSettingsRevert` | 設定をクラスデフォルトに戻す — `ResetSettingsToDefaults` |
| `ConfigExecutionSettingsEdit` | コードの実行を始める・待ち受けや外向きの接続を開く・外部プロセスを起動する・外部ライブラリを読み込む・ツール制限のリストを緩める設定の書き込み・保存・リセット。基本の設定の Capability（`ConfigSettingsEdit` / `ConfigSettingsSave` / `ConfigSettingsRevert`、`SetProjectSetting` では `ConfigProjectFileEdit`）に加えて要る。Python・Remote Control・メッセージバス・Live Coding・ターミナル・MCP・Android SDK の設定のようにクラス全体が対象のものはどのプロパティでも要り、汎用のクラスではリストにある危険なプロパティだけが対象（たとえば、パッケージ化・署名・ビルドの引数、外部のプログラムやライブラリの場所、エンジンが生成するクラスの名前、接続先のホストとポート。[設定の書き込み: 何が断られ、何が要るか](commands.md#settings-write-requirements)を参照）。`SetProjectSetting`・`SetSettingsValues`・`SaveSettings`・`ResetSettingsToDefaults` と、Toolset ブリッジの `SetSectionProperties`・`SaveSection`・`ResetSectionToDefaults` に当てはまる。拒否には `Result.Reason: ExecutionReachingSetting` が付く。デモ版には含まれない |
| `ConfigUserGlobalSettingsEdit` | ユーザーごとに保存され、このマシンのすべてのプロジェクトで共有される設定（エディタの個人設定とグローバルなユーザー設定）の書き込み・保存・リセット。基本の設定の Capability に加えて要る。対象は同じ 7 コマンド。拒否には `Result.Reason: UserGlobalConfig`（両方が要るときは `ExecutionReachingSetting+UserGlobalConfig`）と、場所の種類とファイル名を示す `Result.Path` が付く。デモ版には含まれない |

この 2 つの Capability はどちらも DefaultDenied です。付与されていないと、該当する書き込みは `CapabilityNotAvailable` と `MissingCapabilities` で断られます（ポリシーが拒否しているときは `PolicyViolation` と `DeniedCapabilities`）。`GetProjectSetting`・`ListSettingsSections`・`GetSettingsSchema` は、要る Capability を `WriteRequirements` で事前に示します。付与するには、`[UAIP.SafetyPolicy]` に `+AllowedCapabilities=ConfigExecutionSettingsEdit` と `+AllowedCapabilities=ConfigUserGlobalSettingsEdit` を追記します（[DefaultDenied Capability の有効化](#defaultdenied-capability-を有効にする)を参照）。

設定の書き込みには、何を付与しても断られるものもあります。`PolicyViolation` で、`Result.Reason` は `UAIPConfig`（UAIP 自身の ini ファイル）、`OutsideProject`、`NoSettingsObject`、`CustomSaveHandler`、`CustomResetHandler`、`Unverifiable`、`UnexpectedDestination`（`Saved/Config/` のうち実行中のエディタのものではないフォルダ）です。Capability では解けません。[設定の書き込み: 何が断られ、何が要るか](commands.md#settings-write-requirements)を参照してください。

#### 秘密値の平文での読み取り

| Capability | 有効になる操作 |
|---|---|
| `SecretValueRead` | 呼び出しが `IncludeSecretValues: true` を渡したとき、秘密の設定値の平文を `Result.SecretFieldValues` に返す。デモ版にも DefaultDenied で登録され、「このエディションに無い」の印は付かないので、同じように付与できます |

設定を返すコマンドは、秘密の値を `"***"` で伏せ、横に `IsMasked: true` を付けます。平文が返るのは、次の **3 つがすべて**そろったときだけです。

1. 呼び出しが `IncludeSecretValues: true` を渡している。引数は boolean だけで、文字列や数値は `InvalidParams` で断られます。
2. `[UAIP.SafetyPolicy]` の `AllowSecretValueRead=True`（または起動引数 `-uaip-policy-allow-secret-value-read=True`）。起動時に読まれ、`ReloadCapabilities` では再読み込みされないので、エディタを再起動してください。`QueryCapabilities` は `OperationalConstraints.IsSecretValueReadAllowed` として報告します。
3. セッションが `SecretValueRead` を持っている（`+AllowedCapabilities=SecretValueRead`。`ReloadCapabilities` で再起動なしに反映できます）。ロールに結び付いたセッションでは、そのロールがこの Capability を含む必要があります。

`SecretValueRead` はこれらのコマンドの必須 Capability ではないので、持っていない呼び出しも成功し、値は伏せたまま返ります。先に判定されるのは `AllowSecretValueRead` です。

**デモ版**でも、同じ 3 層で同じように平文を読めます。既定では、製品版と同じく `AllowSecretValueRead` も `SecretValueRead` も与えられていないので、両方を設定し、呼び出しが引数を渡すまで値は伏せたままです。

- **平文の行き先。** 平文は `Result.SecretFieldValues` にだけ入り、artifact・監査ログ・完了通知には出ません（そこは `"***"` のままです）。各要素は `Key`（`MaskedFields` と同じパス）と、伏せた欄と同じ名前の欄（`Value`、`OldValue` / `NewValue`、`CurrentValue` / `DefaultValue`、`DefaultValueText` など）を持ちます。返すのは最大 64 要素で、4096 文字を超える値は文字列 `"<truncated>"` に置き換わります。切り捨てた数は `SecretFieldValuesTruncatedCount` と `SecretFieldValuesOmittedCount` で分かり、0 のときは応答に現れません。省いた分は `SecretValuesOffset` で読みます（下の **64 件を超える平文を読む**）。
- **平文を返さないとき。** 理由は `Result.SecretValuesWithheldReason` に入ります。設定が無効なら `SecretValuesWithheldBySafetyPolicy`、設定は有効でセッションに Capability が無ければ `SecretValuesWithheld` です。3 層がそろっていても `AcquireItems` が部分結果でタイムアウトしたときは `SecretValuesWithheldOnTimeout` です（許可が足りないときは、そちらの理由が優先します）。3 層がそろっていても、`GetPinDefaultValue` が定義を解決できなかった Blueprint のピンを読み、セッションに `BlueprintUnverifiedPinValueRead` が無い（または運用者が拒否している）ときは `SecretValuesWithheldUnverified` です。平文を求めて許可が無かったときは、応答に秘密が無くても必ず返ります。許可があって秘密が無いときは `SecretFieldValues` が空の一覧で返るので、「求めて許可された」と「求めていない」を区別できます。
- **解禁されないもの。** `UnverifiedMaskedFields` に載った値（定義がまだ解決できない、または結果の形が想定と違う値）は、この方法でも平文になりません（例外は、`GetPinDefaultValue` が読む Blueprint のピンで、3 層に加えて `BlueprintUnverifiedPinValueRead` があれば平文になること、と、`GetPinValue` が読む Control Rig のピンで、同じく `ControlRigUnverifiedPinValueRead` があれば平文になることです。下の **確かめられなかったものは解禁されません** を参照）。Control Rig の Capability が無いときも、`SecretValuesWithheldReason` は `SecretValuesWithheldUnverified` です。

**`IncludeSecretValues` を受け付けるコマンド**

| コマンド | 解禁される値 |
|---|---|
| `Toolset.ConfigSettings.GetSectionPropertyValues` | 要求したプロパティの値 |
| `UAIP.Editor.Engine.ConfigSettings.GetSettingsValues` | 値 |
| `UAIP.Editor.Engine.ConfigSettings.SetSettingsValues` | `DryRun` の `OldValue` / `NewValue`。`DryRun` なしの呼び出しは秘密の値を返さないので、引数は何もしません |
| `UAIP.Editor.Engine.ConfigSettings.ResetSettingsToDefaults` | `DryRun` の `CurrentValue` / `DefaultValue` と、実行時の元の値の控え（`OldValue`） |
| `UAIP.Editor.Engine.ConfigSettings.GetSettingsSchema` | `DefaultValue` |
| `UAIP.Runtime.Engine.Config.GetConfigValue` | ini の値（`Value`） |
| `UAIP.Runtime.Engine.Config.SetConfigValue` | 応答の変更前の値（`OldValue`） |
| `UAIP.Editor.Property.GetProjectSetting`、`GetAssetProperty`、`GetActorProperty`、`GetBlueprintDefault`、`GetWorldSetting`、`GetDataTableRow` | `Value` |
| `UAIP.Editor.Level.GetActorComponentProperty`、`UAIP.Editor.Blueprint.GetBlueprintComponentProperty` | `Value` |
| `UAIP.Editor.UMG.GetWidgetProperties` | プロパティの値（パスワード欄のテキストを含む） |
| `UAIP.Editor.Blueprint.GetPinDefaultValue` | ピンの既定値（秘密と推定されただけで確定していない値を含む。下の **Blueprint のピンの既定値** を参照） |
| `UAIP.Editor.Mass.DumpMassEntityConfig` | 応答に出したトレイトのプロパティ（応答の件数の上限で切られたトレイトは解禁されません） |
| `UAIP.Editor.ControlRig.GetComponent`、`GetPinValue`、`Toolset.Editor.ControlRig.GetPinValue`、`ListVariables`、`GetVariable` | コンポーネントの平文の `ContentText` と `Content`、ピンと変数の値 |
| `Toolset.Editor.ControlRig.SetPinValue` | 値を返すためではなく、実行を許すためだけに受け付けます。秘密の配列ピン（秘密かどうか確かめられない配列を含む）の要素を指す `Pin` は、3 つの許可がそろわなければ、Toolset を呼ぶ前に native の `SetPinValue` と同じ文言の `PolicyViolation` で断られます。応答と artifact は変わりません（もともと値を返しません）。Toolset の中でエンジンが作る失敗の文言はこの保護の外で、呼び出し元が送った値を引用することがあります |
| `UAIP.Editor.Sequencer.GetSectionProperty`、`UAIP.Editor.Dataflow.GetDataflowNodeProperty`、`UAIP.Editor.AnimBlueprint.GetAnimGraphNodeDetails` | プロパティの値 |
| `UAIP.Editor.Subsonic.GetSubsonicEventCollectionInfo` | パラメータ、アクション・モディファイアのプロパティの値 |
| `UAIP.Editor.SoundSettings.GetSoundMixInfo`、`GetSoundClassInfo`、`GetSoundAttenuationInfo` | プロパティの値 |
| `UAIP.Editor.BehaviorTree.GetBehaviorTreeNodeProperties`、`UAIP.Editor.EnhancedInput.GetInputActionInfo`、`GetMappingContextInfo`、`UAIP.Editor.StateTree.GetStateTreeParameters`、`UAIP.Editor.Niagara.GetStackInputData`（と Toolset 版）、`UAIP.Editor.UMG.GetSlotProperties`、`UAIP.Editor.EQS.GetEQSQueryInfo` | 値 |
| `GetStateNodeProperty`・`GetDataflowGraphInfo`・`ListDataflowVariables`・`GetPCGGraphInfo`・`GetPCGGraphInstanceParams`・`GetPCGGraphSchema`・`GetUAFPinValue`・`GetUAFVariable`・`ListUAFVariables`・`ListViewModelProperties`・`GetWorldConditionInfo`・`GetChooserTableInfo`・`GetChooserTableRow`・`ListChooserTableRows`・`ListChooserColumns`・`GetMetaSoundInfo`（StateTree・Dataflow・PCG・UAF・MVVM・WorldConditions・Chooser・MetaSound の読み取り） | 変数・パラメーター・プロパティの値。Dataflow と PCG の読み取りでは、値の要約を持たない型（struct など）の値は、解禁しても空文字で返ります。Dataflow の値は Toolset 版の `ListVariables` で読んでください |
| `GetAssetTags` | 伏せたタグの値（下の **アセットのタグと `FiBData`**） |
| `UAIP.Editor.MotionMatching.GetPoseSearchChannelClassSchema` | チャンネルクラスの秘密のプロパティの、平文の既定値。`SecretFieldValues` にプロパティ名のキーで入ります。アーティファクトは伏せたままです |
| `UAIP.Editor.DataTable.GetDataTableRowStruct` | 行構造体の秘密のフィールドの、平文の既定値。`SecretFieldValues` にフィールド名のキーで入ります。アーティファクトは伏せたままで、伏せたフィールド名は `MaskedFields` に入り、応答には常に `Result`（`FieldCount` と `MaskedFieldCount`）が付きます |
| `UAIP.Editor.AnimSequence.GetAnimNotifyProperty`・`GetAnimNotifyClassSchema` | 通知インスタンスの秘密のプロパティの平文、または通知クラスの平文の既定値。`SecretFieldValues` にプロパティ名のキーで入ります。アーティファクトは伏せたままです |
| `UAIP.Editor.DataRegistry.GetItems`・`GetAllCachedItems`・`AcquireItems` | 各アイテムの秘密の欄の平文。`SecretFieldValues` にキー `<ItemName>.<フィールドパス>` で入ります（最大 64 件、1 値 4096 文字まで。続きは `NextSecretValuesOffset`）。アーティファクトは伏せたままです。`AcquireItems` は 3 層の判定を、非同期ロードの完了時ではなく呼び出し時に 1 回だけ行います。`AcquireItems` がタイムアウトしたとき（部分結果）は、3 層がそろっていても平文を返さず、理由に `SecretValuesWithheldOnTimeout` を入れます |
| Toolset 版の読み取り（UE 5.8 以降）: StateTree の `GetTasks`・`GetEvaluators`・`GetGlobalTasks`・`GetEnterConditions`・`GetTransitions`、PCG の `GetGraphInstanceParams`・`GetNodeDataView`、Dataflow の `ListVariables`、Niagara の `GetSystemData`・`GetEmitterData`・`GetRendererData`・`GetUserVariables`、Runtime Niagara の `GetUserVariables`・`GetVariable`、DataRegistry の `GetItems` | 値（下の **Toolset 版の読み取り**） |
| ランタイムのダンプ: `DumpSubsystemState`・`DumpAnimInstanceVariables`・`DumpReplicatedPropertyValues`・`DumpStateTreeInstanceData`・`GetMassEntityFragments`・`GetBlackboardValues`・`DescribeBehaviorTreeWithProjectCode`・`DumpAIPerceptionSenseConfigs`・`DumpSaveGame` | 値（下の **ランタイムのダンプ**）。それぞれの DefaultDenied の Capability も要ります |
| `FindGameplayTagReferencers`・`CompareReplicatedProperties`・Toolset 版 PCG の `GetNodeInfo` / `GetGraphStructure` | 値ではなく制限の解除（下の **一致だけが分かる読み取り**） |

`Toolset.ConfigSettings.GetSectionSchema` は対象外です。プロパティの型・説明・範囲・enum の名前を返すだけで、値は返さないためです。下の「伏せるだけで解禁の無いもの」に挙げた読み取りは、秘密の値を伏せたままにし、解禁はできません。

**実行を許すためだけに `IncludeSecretValues` を受け付けるコマンド。** プロパティを書くコマンド（`SetActorProperty`・`SetAssetProperty`・`SetBlueprintDefault`・`SetWorldSetting`・`SetProjectSetting`・`SetDataTableRow`・`SetActorComponentProperty`・`SetBlueprintComponentProperty`・`SetAnimNotifyProperty`・`SetPoseSearchSchemaChannelProperty`・`SetEQSGeneratorProperty`・`SetEQSTestProperty`・`SetSectionProperty`・`SetDataflowNodeProperty`・`SetAnimGraphNodeProperty`・Subsonic の 3 本・`SetSoundCueNodeProperty`・`SetSoundMixSettings`・`SetSoundClassSettings`・`SetSoundAttenuationSettings`）、ControlRig の `SetPinValue`、`AssertActorProperty` / `AssertWorldState` / `WaitForCondition`、`ExportDataTableToCSV` / `DeleteDataTableRow` / `ImportDataTableFromCSV` は `IncludeSecretValues` を受け付けますが、**平文を返すためではありません**。秘密の形や値を明かしうる操作を、実行してよいとするための引数です。

- 秘密の配列・Set・Map の要素を指す操作（`Insert` / `Remove`、添字・キーを指定した `Replace`）と、プロパティのパスに秘密の配列への添字を書くこと（`SecretList[5]`）。読み取りも書き込みも対象です
- アサートで秘密のプロパティを比べること
- 行の構造体が秘密を含む（ファイルパスの列も含む）、または**行の値に、中身が秘密を含むか中身を読めない、動的な型の構造体（`FInstancedStruct` など）の欄がある**データテーブルの書き出し・行の削除・取り込み。`ExportDataTableToCSV` と `ImportDataTableFromCSV` は全行を、`DeleteDataTableRow` は削除する行だけを見ます。そうした値が無い表は影響を受けず、3 つの許可が無ければ、何も書き出さず・削除せず・取り込まず、スナップショットも作らずに断ります（行の値は判定のためだけに読みます）

3 つの許可（引数、Capability `SecretValueRead`、`AllowSecretValueRead=True`）がすべて要ります。欠けていれば、対象を調べる前に `PolicyViolation` で断ります。何も書かず、Undo の記録も作らず、文言は 3 つの許可を案内し、パス・列名・値は含めません（アサートは、読めないプロパティと同じ形で失敗します）。そろっていれば今までどおり実行しますが、書き込みが平文を返すことはありません。

**書き込みは応答で秘密を伏せます。** 書き込みのコマンドの応答と artifact は、秘密の対象の書く前の値・書いた値・値の反響・要素のキーを `***` と `IsMasked: true` で返し、`Changed` は出しません（秘密が変わったかどうかを示してしまうため）。値を返す書き込みは、書く前の値**と**書いた後の値で判定します。どちらかが秘密を含む、または中身を読めない型の値なら応答を伏せるので、秘密の無い値を秘密のある値で上書きした場合も伏せます（`SetBlueprintVariableDefault` も含みます）。書き込み自体は今までどおり成功します。UAIP が組み立てる失敗の文言には値・要素数・範囲を入れず、中身が実行時にしか決まらない型の欄では、秘密が無くても値を引用しません。`SetUAFPinValue`・`AddBlueprintVariable`・`AddViewModelProperty`・`AddUAFVariable` は、送った値（`AddUAFVariable` は追加直後に読み戻した既定値）をそのまま返していましたが、秘密のピンや変数では `***` と `IsMasked: true` を返します。平文は、対応する読み取りのコマンドを 3 つの許可付きで呼んで読みます。Set 系に解禁の口はありません（`SetConfigValue` の既存の `OldValue` の解禁は変わりません）。

**マスクされた値の書き戻しは拒否されます。** 読み取りは秘密を `***` で返します。その `***` をそのまま書き戻すと、本物の値の代わりに 3 文字が保存され、応答は再び値を伏せるので、壊れたことに気づけません。そこで、秘密の書き込み先（または秘密でないと判定できない書き込み先）に、値がちょうど `***` である、または区切られた 1 つの値として `***` を含む書き込みは、何かを保存する前に拒否されます。`InvalidParams` と `Result.Reason: MaskPlaceholderValue`、何も引用しない固定の文が返り、値・Undo の履歴・保存が必要な印は変わりません。これまで「値の形が違う」で失敗していた秘密の数値・真偽値・列挙・構造体も、同じ理由で失敗します。この確認は、値に依らない確認（Capability・対象の解決・編集できるか・秘密の入れ物の要素操作の 3 層）の後に行われ、それらは今までの `ErrorCode` のままです。

- **解禁。** 呼び出しに `AllowMaskPlaceholderValue: true` を付けると、欄がそれを保存できる場合に、その 1 回だけリテラルの `***` を保存します（数値や参照は保存できません。[欄ごとの応答](commands.md#マスクされた値の書き戻し)）。外れるのはこの確認だけで、専用の Capability は要りません。コマンドが元から要る Capability・秘密のほかの確認・型の確認は今までどおりです。読み取りの `IncludeSecretValues` や 3 層とは無関係です。開くのは「保存済みの値が本当に `***`」という 1 つの場合だけで、これは読み戻した値と区別できないため、この手段にしています。
- **失敗した書き込みは何も残しません。** 書き込みが何で失敗しても（この拒否でも、値の取り込みの失敗でも）、値・Undo の履歴・保存が必要な印は呼び出しの前に戻ります。例外は 2 つ文書化しています。`AddBlueprintVariable` が同じ要求で作ったレベル Blueprint は残ります（エンジンに取り除く手段が無いため）。Toolset 経由の書き込み（Niagara・PCG・Control Rig の変数・MVVM・設定のセクション）が Toolset に渡した後で失敗した場合は、2 回の Undo で相殺される 2 件の Undo の記録が残り、ini ファイルに無かった設定のキーは元の値のままファイルに残り、Niagara ではインスタンス化したオブジェクトを持つ欄とタイムアウトの後に遅れて書かれた分は戻りません。対象のコマンドと詳細は[マスクされた値の書き戻し](commands.md#マスクされた値の書き戻し)にあります。
- **理由の語彙。** `Reason: MaskPlaceholderValue`（`InvalidParams` と一緒）が、呼び出し側がこの拒否をほかの `InvalidParams` と見分けるための値です。
- **コンストラクションスクリプトが戻す秘密。** 秘密のプロパティのうち、コンストラクションスクリプトが戻すもの（レベルに置いたアクターで、構築時にリセットされるプロパティ）への書き込みは、値にかかわらず `NotAllowed` と `Reason: SecretTargetResetOnConstruction` で断ります。`SetActorProperty`・`SetWorldSetting`・`SetAssetProperty`（レベルのアクターを指したとき）が対象です。今の値と同じ値でも応答を変えません。変えると値を推測できてしまうためです。コンストラクションスクリプトが戻すほかのプロパティは、今の値と同じ値の書き込みを、何も変えない書き込みとして受け付けますが、秘密のプロパティは受け付けません。書き込みに要る Capability がセッションに無いときは、ほかのプロパティと同じくそちらを先に返し、文はプロパティも値も名指しません。今の値は、上の 3 層の解禁で読めます。[コンストラクションスクリプトで戻る書き込みと子アクターの拒否](commands.md#コンストラクションスクリプトで戻る書き込みと子アクターの拒否)も参照してください。
- **対象外のもの。** UI の入力の注入、コンソール変数と ini の `[ConsoleVariables]` は対象外です。

**伏せるだけで解禁の無いもの。** 秘密を伏せるだけで、平文を読む方法が無いコマンドがあります。`SetPoseSearchSchemaChannelProperty` が書いた値、`SetSoundCueNodeProperty` と `SetAnimNotifyProperty` の値・キーの反響、`SetUAFPinValue`・`AddBlueprintVariable`・`AddViewModelProperty`・`AddUAFVariable` の反響です。SoundCue のノードと PoseSearch のチャンネルのインスタンスには読み取りのコマンドが無いので、その応答で伏せた値は、どの許可でも読み戻せません。`GetPoseSearchChannelClassSchema`・`GetDataTableRowStruct`・`GetAnimNotifyProperty` は以前この一覧にありましたが、今は `IncludeSecretValues` を受け付けます（上の表を参照）。`ListBlueprintPins` と `GetBlueprintGraphInfo` も、秘密のピンの既定値を伏せるだけで、平文を読む方法はありません。平文は `GetPinDefaultValue` で読みます。

**確かめられなかったものは解禁されません。** 定義がまだ解決できない値（ControlRig を引き当てられない、定義するプロパティを引けない、Blueprint のピンを定義する関数や変数が見つからない〔コンパイル前など〕）と、結果の形が想定と違う値（要求していない名前が結果に混ざる、Toolset の結果の要素が想定外の形）は伏せられ、`UnverifiedMaskedFields` に載り、3 つの許可がそろっていても返りません。Blueprint のピンでは一覧に各ピンの `PinId` が入り、`GetPinDefaultValue` はセッションに `BlueprintUnverifiedPinValueRead` もあるときだけ、そのピンを平文で返します。下の **Blueprint のピンの既定値** を参照してください。Control Rig では、`GetPinValue`（と `Toolset.Editor.ControlRig.GetPinValue`）は判定できなかったピン（例: 関数グラフのローカル変数や入力引数を読む変数ノードの値ピン）を、セッションに `ControlRigUnverifiedPinValueRead` もあるときだけ、平文で `SecretFieldValues` に入れて返します。無いときは `SecretFieldValues` を返さず、`SecretValuesWithheldReason` に `SecretValuesWithheldUnverified` を付けます。Control Rig が判定できなかったそのほかの読み取りは、伏せたままです。

**Blueprint のピンの既定値。** ピンでは、秘密でないと示せる値だけを表示します。示せるのは、定義に秘密の印が無い関数・変数のピン、数値・真偽値・列挙（とそれだけで成る構造体）、エンジンの一部のノード（書式テキスト、配列・マップ・セットの生成、Select、整数・名前・文字列・列挙の Switch、リルート〔Knot〕）のピンです。それ以外の文字列・名前・テキスト・オブジェクト / クラス / ソフト参照と、それらを含む構造体は、秘密と推定されます。エンジンのほかのノードや、プロジェクト・プラグインが定義したノードのピンも同じです。秘密と推定された値は `***` と `IsMasked: true` で伏せられ、3 つの許可がそろえば `GetPinDefaultValue` が返します。定義がその時点で解決できないピン（関数や変数が見つからない、コンパイル前の引数など）だけが未確認で、artifact の `UnverifiedMaskedFields` に `PinId` で載り（`ListBlueprintPins` と `GetBlueprintGraphInfo` は `Result.UnverifiedMaskedFieldCount` も返します）、3 つの許可がそろっても返りません。返せるのは `GetPinDefaultValue` だけで、セッションに DefaultDenied の Capability `BlueprintUnverifiedPinValueRead` もあるときに限ります。無い（または拒否している）ときは、応答に `Result.SecretValuesWithheldReason: SecretValuesWithheldUnverified` が付き、`SecretFieldValues` は返りません。`ListBlueprintPins` と `GetBlueprintGraphInfo` には平文を返す経路がありません。`SetPinDefaultValue` は応答の変更前の値と `NewValue` を伏せ、値が拒否されたときの失敗は値を含まない固定の文言で示します。この保護の対象外: 別のノードのリテラルを `Password` ピンへつないだときの元の値、ノードの `Comment` と表示名、ピン名（文字列 Switch のケース）、パス、書式ノードに直接書いた文字列、ControlRig のピン（別の判定）。

**何を秘密とみなすか。** 次のどれか 1 つに当たるプロパティが秘密です。メタデータ `Password` / `Secret` / `PasswordField=true`。名前のパターン（パスワード、API キー、トークンなど）。ファイルパス・ディレクトリパスの型（`FFilePath` / `FDirectoryPath`）。固定の一覧の項目（今は CryptoKeys の設定 `EncryptionKey`、`SigningPrivateExponent`、`SecondaryEncryptionKeys`）。判定は、プロパティが**実行時に持っている値**も見ます。値を入れたときに型が決まる型（`FInstancedStruct`、プロパティバッグ）の欄は、中身に秘密がある、または中身を読めないときに秘密です。値を見る読み取りは、そのときだけ伏せ、秘密の無い欄は今までどおり返します。値を見ない経路（`SetSettingsValues` の `DryRun` の変更一覧、設定のブリッジ、ControlRig と UAF のピンと変数、Blueprint のピンの値の読み書き、`GetStackInputData`、ControlRig の `GetComponent`、Subsonic のイベントと StateTree のパラメータ）は、その種類の欄を中身に関わらず伏せます。Blueprint の変数の既定値（`SetBlueprintVariableDefault`・`AddBlueprintVariable`）は値で判定します。値を返す書き込みは、書く前の値と書いた後の値のどちらかが秘密なら伏せます。`GetSettingsSchema` は、既定値の中に秘密があるプロパティも `IsSecret` として返し、中身が実行時にしか決まらない欄は `HoldsDynamicValue` で示します（`UAIP.Editor.DataRegistry.GetSchema` も返します）。`MyPath.FilePath` のようなパスは、途中のどれか 1 段でも秘密なら値全体が伏せられます。Widget Blueprint のウィジェットでは、`IsPassword` が立っている文字入力ウィジェットの `Text` も秘密です。呼び出した時点のウィジェットの状態で判定します。`SetWidgetProperties` は、書き込みの前か後のどちらかでテキストが秘密なら、前の値を伏せます。伏せる判定と解禁の判定は同じなので、伏せられるものは必ず解禁できます。`SetSettingsValues` と `Toolset.ConfigSettings.SetSectionProperties` で書く `Properties` は、秘密かどうかによらず、監査ログと完了通知で伏せられます。

**パッケージしたゲームでは** プロパティのメタデータ（`Password`、`Secret`、`PasswordField`）が存在しないので、名前のパターン・パスの型・固定の一覧だけで判定します。メタデータだけを頼りにした秘密の設定は、そこでは伏せられません。ランタイムのダンプ・`DumpSaveGame`・Toolset 版の読み取りも同じで、メタデータだけで秘密にしたプロパティは、パッケージ版ではそのまま返るため、専用の Capability を無効のままにしておいてください。

**印。** 伏せた値は `***` です。何を伏せたかは応答の `MaskedFields` が示します。プロパティ名の一覧で、同じ名前が複数ありうる場合は `Events.<Tag>.Actions.0.Properties.ApiToken`、`Triggers[0].Params.ApiToken` のような修飾したキー、または対象を前に付けた名前（Actor とコンポーネント、Mass のエンティティ、StateTree のブロック）です。応答の形が値に印を付けられるときは値に `IsMasked: true` も付きます。`DumpSaveGame`・`GetAssetTags`・Toolset 版の読み取りは値に印を付けられないので、`MaskedFields` だけが印です。定義がまだ解決できない、または結果の形が想定と違う値は `UnverifiedMaskedFields` に載り、解禁されません。キー `MaskedProperties`（Subsonic）・`MaskedPropertyNames`（UMG）・`MaskedGeneratorProperties`（EQS）は、すべての応答で `MaskedFields` になりました。

**64 件を超える平文を読む。** 1 回の呼び出しが返す平文は最大 64 件です。平文を複数返しうるコマンドは、省略可能の整数引数 `SecretValuesOffset`（0 以上、既定 0）を受け付けます。以前から `IncludeSecretValues` を受け付けていたコマンド（`GetSettingsValues`・`DumpMassEntityConfig`・`GetEQSQueryInfo`・`GetAnimGraphNodeDetails` など）も同じです。省いた平文があるとき、応答に `SecretFieldValuesOmittedCount` と `NextSecretValuesOffset` が現れます。次の呼び出しの `SecretValuesOffset` には、省いた件数ではなく `NextSecretValuesOffset` の値を渡してください。応答から `SecretFieldValuesOmittedCount` が無くなれば、その応答に現れた秘密は読み切っています。offset は一意なキーを初めて現れた順に数えます。負の値・整数でない値・`int32` を超える値は `InvalidParams`、総数を超えた offset は空の `SecretFieldValues` で成功し、平文が許可されていないときは offset を無視します。読み取りの対象が呼び出しの間に変わらなければ、ページは値を重複も欠落もさせません。キーはそれを返した応答の中でだけ有効です。4096 文字を超える値は読めず、マーカーのままです。値を 1 つだけ読むコマンド（`GetStateNodeProperty`・`GetUAFPinValue`・`GetUAFVariable`）は offset を受け付けません。

**平文の値の形。** `SecretFieldValues` の値は文字列とは限りません。欄の型のままで、数値は数値、真偽値は真偽値で返ります。`DumpSaveGame` では、伏せなかったときのダンプと同じ JSON なので、そのまま `WriteSaveGame` へ書き戻せます。`Key` は対象で修飾されるので、別の対象の値は混ざりません。パスを持たない `DumpSaveGame` と Toolset 版の読み取りでは、キーは `<名前>#<番号>` です。プロパティ名と、応答の中で同じ名前の `***` が現れる順を示し（固定長配列は同じ名前を繰り返します）、その応答の中でだけ有効です。固定長配列の要素になっている struct は、テキストの形で返り、`WriteSaveGame` では書き戻せません。

**Toolset 版の読み取り（UE 5.8 以降）。** 値を返す Toolset のコマンドは、結果の中の秘密を伏せます。秘密の欄だけが `***` になり（struct の深い位置の欄も同じ）、他の欄と他の要素は読めるので、秘密のノードが 1 つあっても他のノードは読めます。応答には `MaskedFields` が付き、値の隣に `IsMasked` は付きません。結果を文字列で返すコマンドや、名前がデータであるコマンド（Dataflow の `ListVariables`、PCG の `GetNodeDataView`、Niagara の変数）は UAIP が結果を組み直し、属性や変数の名前で判定します。結果全体の形が想定と違うと、`Toolset.<ツール名> failed.` で失敗して何も返しません。一部の要素の形だけが違えば、その要素を伏せて `UnverifiedMaskedFields` に載せます。UE 5.7 には Toolset が無いので、ここでの説明は当てはまりません。native のコマンドは 5.7 と 5.8 で同じ振る舞いです。

**値を返す・書く Toolset コマンドの失敗は固定の文言です。** Toolset 自身の失敗文は、送った値や読んだ値を引用しうるうえ、失敗した時点では UAIP が対象を秘密かどうか判定できません。そのため、値を返す・書くすべての Toolset コマンド（上の読み取りと、**書き込みは応答で秘密を伏せる** の Toolset 版の書き込み）は、Toolset を呼んだ後の失敗を、Toolset が返した `ErrorCode` のまま `Toolset.<ツール名> failed.` で返します。原因は応答にもログにも出ません。値を持たないコマンドは今までどおりの文です。原因を調べるときは、対応する native の `UAIP.*` コマンドで呼び直してください。

**Toolset の伏せが届かないもの。** 次は、名前が秘密らしくても Toolset が返すままで返ります。

- 色・Transform・GUID・オブジェクトの参照（参照はパスだけ）、および Niagara・PCG・WorldConditions が自分で変換する値の型
- Sequencer のコントロールの数値と姿勢、GAS の Attribute の数値（型が秘密を持てない）
- struct をキーに持つ Map: キーはテキストで書かれ、伏せられません

独自のテキスト形式を持つ struct は、内側に秘密を宣言しているときだけ丸ごと伏せます。`FInstancedStructContainer` と `FJsonObjectWrapper` は丸ごと伏せます。Toolset 版の `FindReferencersByTag` は絞りません。秘密らしい名前のプロパティにタグを入れたアセットでも、結果に出ます。

**一致だけが分かる読み取り。** この 4 つのコマンドは秘密の値を返しませんが、答えから「秘密が何かと等しい」ことが分かりえます。3 つの許可がそろわないときは秘密の部分を比べず、答えが秘密に依存しないようにします。

| コマンド | 3 つの許可がそろわないとき | そろうとき |
|---|---|---|
| `CompareReplicatedProperties` | 秘密のプロパティは `NotComparable`（`Reason: SecretValue`）。`Equal` でも `Different` でもなく、値も返さない | 今までどおり |
| `FindGameplayTagReferencers` | 秘密らしい名前のタグ、秘密を含みうるタグ（Blueprint の `FiBData` を含む）、クラスがメモリに無いタグを検索から外す。外した回は一致の有無によらず `Result.SecretTagsExcluded: true` が付くので、見つからなかった場合は外した可能性がある。タグの改名には影響しない | 今までどおり |
| Toolset 版 PCG の `GetNodeInfo`・`GetGraphStructure` | `ParamOverrides` から秘密のキーを取り除く。判定は値ではなくノードの定義で行うので、変換器が伏せられない型も消える。秘密の上書きの有無によらず `SecretOverridesOmitted: true` が毎回付く | キーが `***` で現れ、平文は `SecretFieldValues` で返る |

**アセットのタグと `FiBData`。** `GetAssetTags` はアセットをロードしません。Blueprint の検索用タグ `FiBData`（変数の既定値などを含み、タグの名前からはどの変数の値か分からない）、秘密らしい名前のタグ、クラスがメモリに無いタグを伏せます。タグの一覧は名前と文字列の対なので `IsMasked` は付かず、伏せたタグは `MaskedFields` に並びます。同じアセットでも、クラスが読み込まれているかで読めるかが変わります。`FiBData` はほぼ空の Blueprint でも 4096 文字を超えるので、**3 つの許可がそろっても読めません**。同じ値は、次のコマンドで（それぞれ 3 つの許可で）読んでください。

| `FiBData` が持つ値 | 読むコマンド |
|---|---|
| 変数の既定値 | `GetBlueprintDefault`（`PropertyPath` に変数名） |
| ピンの既定値 | `GetPinDefaultValue` |
| コンポーネントのプロパティ | `GetBlueprintComponentProperty` |

**ランタイムのダンプ。** `DumpSubsystemState`・`DumpAnimInstanceVariables`・`DumpReplicatedPropertyValues`・`DumpStateTreeInstanceData`・`GetMassEntityFragments`・`GetBlackboardValues`・`DescribeBehaviorTreeWithProjectCode`・`DumpAIPerceptionSenseConfigs`・`DumpSaveGame` は、描画の前に値ごとに判定します。秘密と判定した値は `***` と `IsMasked: true`（`DumpSaveGame` は値に印が無い）になり、応答に `MaskedFields` が付きます。**専用の Capability を与えただけでは秘密は読めません**。平文には 3 つの許可が要ります。判定は保証ではなく、次の限界があります。

- 秘密を含む struct は丸ごと `***` です。`DumpSaveGame` だけは例外で、秘密の欄だけを伏せます。`DumpSaveGame` では、`FInstancedStruct` やプロパティバッグの固定長配列は、実体を読めないので秘密でなくても丸ごと `***` で、struct をキーに持つ Map も丸ごと `***` です。
- `GetBlackboardValues` はキーの種別によらずキー単位で判定します。秘密の Struct キーは丸ごと `***` です。`DescribeBehaviorTreeWithProjectCode` も同じです。どちらも、秘密のキーを参照するノードの実行時の説明は、3 つの層がすべて許すまで返さず、`MaskedFields` では `<Actor>/Nodes/<InstanceIndex>.<ExecutionIndex>.RuntimeDescription` という名前になります。
- **Mass:** エンティティごとの Fragment のうち、実行時に型が決まる値（`FInstancedStruct` とそれを含むコンテナ）は、3 つの許可がそろっても常に `***` です。読むのが安全でないためです。共有の Fragment は、実体が秘密のときだけ `***` になります。
- `DumpSaveGame` の `UnresolvedReferenceCount`・`UnresolvedReferences`・`ClearedSoftReferenceCount`・`ClearedSoftReferences` は、秘密の欄の参照を含めません。参照が値の断片を引用しうるためです。
- 平文は `SecretFieldValues` にだけ入り、artifact には入りません。
- 名前の判定は部分一致なので、`TokenCount` や `bSecretRoomFound` のような名前も伏せます。数値や真偽値も文字列の `"***"` になります。`Value` の型に依存する呼び出し側は影響を受け、これまでランタイムのダンプで読めていた値の一部が読めなくなります。
- デモ版でも、`GetAssetTags`・`DumpSubsystemState`・`DumpAnimInstanceVariables`・`GetBlackboardValues`・`DumpAIPerceptionSenseConfigs` の秘密は、製品版と同じ 3 層で解禁できます（`FiBData` は上のとおり読めません）。[秘密値の平文での読み取り](#秘密値の平文での読み取り)を参照してください。


**この仕組みが対象にしない経路。**

- 任意のコードを実行するコマンド（`RunEditorPythonScript`、`UAIP.Editor.Python.*`、`RunNamedEditorCommand`、`ExecuteConsoleCommand`）は、伏せ字では防げません。どれも DefaultDenied の Capability が要り、それを付与した時点で、秘密値の読み取りより強い権限を与えています。
- UI 系の経路（`SnapshotUI` の入力欄の値、`DumpSlateTree` の文字列、画面キャプチャ）は、入力欄がどのプロパティかを特定できません。自作の秘密の設定を守るには、そのプロパティに `meta=(PasswordField=true)` を付けてください。エンジンがパスワード欄として描くので、既存のパスワード欄の扱いで伏せられます（**エディタ操作** の `AllowPasswordFieldRead` と `EditorWidgetPasswordTextRead` を参照）。
- メタデータも、秘密らしい名前も、パスの型も、固定の一覧への登録も無い秘密は、秘密と判定されません。自作の設定には `PasswordField=true` を付けてください。
- `SetConsoleVariable` の結果の artifact には、新旧の値が残ります。コマンドの記録を伏せる規則は、エンジン自身のログや、拡張が自分で書くログと artifact には及びません。MCP ブリッジのログは別途確認してください。

**コマンドの記録に残る書き込み値。** `DescribeCommand` の `SensitiveParams` と `ConditionallySensitiveParams` を確認してください。前者は常に伏せます。後者は秘密か未確認の値が 1 つでもあれば、完了通知と入力の監査 artifact で、一覧のうち一緒に送った値をすべて `<redacted>` にします。完了通知ではさらに結果の各欄を `<redacted>` にし、エラー文を固定の文にします。たとえば `SetConfigValue` はセクションに対応する設定クラスが見つからないと、呼び出し元に `NewValue` を返しても記録では伏せます。秘密のキーでは `IncludeSecretValues` を指定しても、応答の `NewValue` 自体が `***` です。

#### プラグイン管理

プラグインの有効状態やディスクリプタに対する書き込みコマンドです。エンジンおよびマーケットプレイスのプラグインは Capability に関わらず常に読み取り専用です。書き込みコマンドの変更はエディタ再起動後に反映されます。

| Capability | 有効になる操作 |
|---|---|
| `PluginEnablementEdit` 🧩 | プロジェクトプラグインの有効・無効切り替え — ネイティブ `SetPluginEnabled` およびブリッジ `Toolset.Plugin.SetPluginEnabled`。常に `RestartRequired: true` を返します。⚠️ GameFeature プラグインはこの Capability に関わらずブロックされます |
| `PluginDescriptorEdit` 🧩 | プラグインの `.uplugin` ファイルの選択フィールドを上書き — ネイティブ `UpdatePluginDescriptor` およびブリッジ `Toolset.Plugin.UpdatePluginDescriptor`。`DryRun` 呼び出しにも必要です |
| `PluginDependencyEdit` 🧩 | プラグインの `.uplugin` の依存エントリを追加・削除 — ネイティブ `AddPluginDependency`・`RemovePluginDependency` およびそれぞれの Toolset ブリッジ |

#### Sandbox セッション管理

これらの Capability はすべて `FileSandbox` プラグインが必要です。

| Capability | 有効になる操作 |
|---|---|
| `SandboxSessionControl` 🧩 | FileSandbox セッションの開始・終了 — `BeginSandboxSession`、`EndSandboxSession` |
| `SandboxChangeSave` 🧩 | Sandbox 変更のディスクへのフラッシュ — `CommitSandboxChanges` |
| `SandboxChangeRevert` 🧩 | 保留中の Sandbox 変更の破棄 — `RevertSandboxChanges` |

#### Subsonic 編集・試聴

これらの Capability はいずれも UE 5.8 以降と `Subsonic` プラグイン（Experimental）が必要です。

| Capability | 有効になる操作 |
|---|---|
| `SubsonicEventEdit` 🧩 | `USubsonicEventCollection` アセットに対する編集系の event / action / modifier / parameter / property-binding コマンドすべて — 16 コマンド。いずれも 1 つのアセットを 1 トランザクション内で変更するため、`PhysicsAssetEdit` と同じ粒度でまとめられている。3 つのプロパティ setter における参照側の Capability も兼ねるため、参照の書き込みに別途の付与は不要。ただし構造体・コンテナの書き込みにはさらに `PropertyStructuredEdit` が必要 |
| `SubsonicAuditionControl` 🧩 | イベントの試聴と現在の試聴の停止 — `AuditionSubsonicEvent`、`StopSubsonicAudition`。試聴はアセットを変更しないが、オーディオデバイスの副作用を駆動しロード済みアクション型の `Execute()` を実行するため、`SubsonicEventEdit` とは別に切り出されている |

#### Groom 編集

これらの Capability はいずれも `HairStrands` プラグイン（Optional・既定無効）が必要です。プラグインが無効な場合、`UAIP.Editor.GroomAsset` ドメイン全体が利用できません。分割はコマンド数ではなく「失敗すると何を失うか」の観点で行っています — 設定変更はソースのカーブデータに触れず古い値を書き戻せば復元でき、新規アセット生成は既存の何も破壊せず、カーブ/バインディングの作り直しは呼び出し側が取り戻せない形でデータを失いうるためです。

| Capability | 有効になる操作 |
|---|---|
| `GroomAssetEdit` 🧩 | グループ/LOD/補間/レンダリング設定のパッチ、アセット全体設定、LOD スロットの追加・削除、カード/メッシュのソース設定と派生データビルド、非破壊な Dataflow グラフ割り当て — 12 コマンド。影響するのはいずれも保存された設定値であり、呼び出し側が以前の値を書き戻せば復元できる。ソースのカーブデータ自体には一切触れない |
| `GroomAssetCreate` 🧩 | Groom から元を変更せずに新規アセットを作る操作 — 毛根マスク/ストランドテクスチャの生成（`GenerateGroomFollicleMaskTexture`、`GenerateGroomStrandsTextures`）と、RBF 変形を新規 `UGroomAsset` へ焼き込む操作（`BakeGroomRBFDeformation`）— 3 コマンド。既存の何かが失われることは無いが、いずれも重い処理（GPU でのテクスチャ生成、または失敗時にエディタプロセスをクラッシュさせうるエンジン側の RBF ルートデータ生成を伴う焼き込み。詳細は[コマンドリファレンス](commands.md)の `BakeGroomRBFDeformation` の項を参照） |
| `GroomCurveEdit` 🧩 | ガイド/ストランドのカーブ制御点を上書きしうる操作すべて — 直接書き込み（`SetGroomGuideCurves`、`SetGroomStrandCurves`）、Dataflow グラフの実行（`EvaluateGroomDataflow`）、元ファイルからの Groom 再取り込み（`ReimportGroom`）— 4 コマンド。この経路で失われたカーブデータは設定の書き戻しでは復元できない。特に再取り込みの失敗は、アセットの以前の内容が保たれる保証が無い |
| `GroomBindingEdit` 🧩 | 対象の SkeletalMesh または GeometryCache に対する `UGroomBindingAsset` の作成、および既存バインディングの派生データのその場での再ビルド — 3 コマンド（`CreateGroomBinding`、`CreateGeometryCacheGroomBinding`、`RebuildGroomBinding`）。作成は何も破壊しないが、再ビルドの失敗は破壊的である — エンジンが再生成の前にバインディングの既存の派生データを破棄するため |

#### アセット検証

これらの Capability は `DataValidation` プラグインが必要です — エディタビルドでは UAIP がこのプラグインへの対応を自動的にコンパイルへ含めるため（エンジンが既定で有効にしています）、必要なのはプロジェクト側で無効化していないことだけです（[コマンドリファレンス](commands.md)の `UAIP.Editor.Validation` セクション参照）。バリデータの列挙、検証ジョブの追跡、結果の取得は DefaultAllow（`EditorInspect`）で、ここでゲートされるのはバリデータの実行と修正の適用だけです。

| Capability | 有効になる操作 |
|---|---|
| `AssetValidationExecute` 🧩 | プロジェクトが登録したバリデータをアセットに対して実行 — `ValidateAssets`（同期、最大 8 件）と `StartValidationJob`（フォルダまたはリストを段階実行）。検証はプロジェクトが提供する任意の C++ / Blueprint / Python コードを実行し、エンジンはそれらに副作用を禁じていないこと、およびアセットのロードとシェーダーコンパイルを伴うことから、既定では拒否されます。両コマンドは無関係のセッションが Sandbox を開いているだけで止まらないよう read-only を宣言しますが、`ReadOnly` ポリシーは自前で評価し、有効なら拒否します |
| `AssetValidationFixApply` 🧩 | バリデータが提供した修正を 1 件適用 — `ApplyValidationFix`。実アセットを書き換え、fixer 経由でディスクへ保存されうるため、既定では拒否されます。`DisableSave` が有効な間は修正の種類を問わず一律に拒否され、UAIP が書き込まないルート配下のアセットも拒否されます — 検証はエンジンコンテンツを読めますが、修正はそこまで届きません |

#### LiveLink

LiveLink の状態を読むことは DefaultAllow です — `UAIP.Runtime.LiveLink` の観測系コマンドは `RuntimeInspect`、エディタ側の read-only な 2 コマンドは `EditorInspect` を要求します。以下はすべて既定で拒否され、コマンド数ではなく**失敗したときに何を失うか**で分けてあります。無効化した Subject は有効化し直せますが、削除した Source は同じ識別子で作り直せず、適用したプリセットはそもそも元に戻せません。

`UAIP.Runtime.LiveLink` が所有する 5 つには 🧩 が付きません — このモジュールにプラグイン要件は無く、コマンドは常に登録されます。`UAIP.Editor.LiveLink` が所有する 7 つは、`LiveLink` と `Takes` の両プラグインを有効にしてビルドした場合にのみ登録されます。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeLiveLinkClientControl` | クライアントが評価する Subject の構成を変更 — `SetLiveLinkSubjectEnabled`、`AddLiveLinkVirtualSubject`、`RemoveLiveLinkVirtualSubject`。`RuntimeLiveLinkSourceDelete` と分けてあるのは、これらがいずれも同種の呼び出しで元に戻せるため |
| `RuntimeLiveLinkSourceDelete` | クライアントから Source を削除 — `RemoveLiveLinkSource`。独立した名前にしているのは、**削除した Source を同じ Guid で作り直せない**ため。この一群で唯一の不可逆な操作であり、可逆な変更と不可逆な変更を 1 つの付与でまとめて許可しない設計にしてある |
| `RuntimeLiveLinkSyntheticSourceEdit` | 実機なしで LiveLink を動かすための、UAIP 所有の最小 Source の作成・削除 — `CreateLiveLinkSyntheticSource`、`RemoveLiveLinkSyntheticSource`。UAIP 自身が所有するものであっても Source の登録はクライアント構成の変更であるため、既定では拒否されます |
| `RuntimeLiveLinkFrameInject` | このセッションが作成した合成 Source へのフレーム流し込み — `PushLiveLinkSyntheticFrame`。`RuntimeLiveLinkSyntheticSourceEdit` と意図的に分けてあります — Source を作ることとデータを流し込むことは別の権限であり、Source の作成・削除は許さずにテストデータの流し込みだけを許可できるようにするため |
| `LiveLinkSensitiveSourceRead` | Source や探索で見つかった提供元が自由に決められる、ホストアドレスや資格情報を含みうるフィールドの読み取り — `ListLiveLinkSources` の `IncludeSensitiveDetails: true`（`ConnectionString` / `StatusText` / `MachineName`）と、`DiscoverLiveLinkMessageBusProviders` の同フラグ（`MachineName`）。保有していない場合はそのフィールドが省略されるだけで、応答の他の部分は変わりません。**静的な宣言ではなくパラメータ値から決まる**ため、どちらのコマンドの `RequiredCapabilities` にも現れません。両コマンドとも、要求の有無にかかわらず全応答で名前を `SensitiveDetailsRequiredCapability` として返します |
| `LiveLinkNetworkDiscoveryExecute` 🧩 | MessageBus の探索 ping をブロードキャストして応答を読む — `DiscoverLiveLinkMessageBusProviders`。ネットワークにトラフィックを出し、プロセス全体で 1 つしかない探索スロットを最大 30 秒占有するため、既定では拒否されます。`LiveLinkSourceConnect` と分けてあるのは、ネットワーク上に何があるかを見ることは許しつつ、そのいずれかを接続することは許さない、という運用ができるようにするため |
| `LiveLinkSourceConnect` 🧩 | 探索で見つかった提供元を新しい Source としてクライアントへ接続 — `ConnectLiveLinkMessageBusSource`。接続した Source は本物のクライアント構成であり、セッション終了時に**片付けられません** |
| `LiveLinkPresetApply` 🧩 | プリセットでクライアントの構成全体を置き換える — `ApplyLiveLinkPreset` — に加え、`AddLiveLinkPresetToClient` の `RecreateExisting` フラグにも必要。⚠️ **このドメインで最も破壊的な操作**です。既存の Source をすべて取り除いてからプリセットを作り直すため、途中で失敗すると元の構成ではなく一部だけ取り除かれた構成が残ります。エンジンは元の構成を保持していません |
| `LiveLinkPresetAdditiveApply` 🧩 | プリセットの Source と Subject を現在の構成へ追加 — `AddLiveLinkPresetToClient`。構成を増やすだけであるため `LiveLinkPresetApply` より弱い権限で、置き換えは許さず追加だけを許可できます |
| `LiveLinkPresetSave` 🧩 | 現在の構成をプリセットアセットとして書き出す — `SaveLiveLinkPreset`。DefaultAllow の `AssetCreate` で代用**しない**のは意図的です — プリセットはクライアントが保持する全 Source の接続設定を記録するため、その生成は継承で得るものではなく、意図して許可する開示操作として扱います |
| `LiveLinkComponentEdit` 🧩 | 配置済みアクターの LiveLink コントローラーコンポーネントへの Subject 割り当て — `SetLiveLinkComponentSubject`。`ActorComponentEdit` と分けてあるのは、これがコンポーネントの設定だけを変えるため — Subject の割り当てを保守するセッションが、アクターの持つコンポーネント自体を変更できる必要はありません |
| `LiveLinkRecordingControl` 🧩 | LiveLink Subject の Take Recorder 録画の開始・停止・中止 — `StartLiveLinkRecording`、`StopLiveLinkRecording`、`CancelLiveLinkRecording`。開始すると実行中はこのドメインの変更状態を占有し、停止・中止は実際の録画とそれが生成する LevelSequence に作用します。`GetLiveLinkRecordingStatus` は read-only でそうしたリスクが無いため、代わりに `EditorInspect` を使います |

> **停止と中止が作用するのは UAIP が始めた録画だけです。** Take Recorder パネルや他プラグインが始めた録画は `GetLiveLinkRecordingStatus` で観測できますが、どの Capability を持っていてもこれらのコマンドで停止・中止されることはありません。

#### Mass の観測と編集

Mass のコマンドは、実行中の Mass シミュレーションの観測（[`UAIP.Runtime.Mass`](commands.md#uaipruntimemass)）と、その元になるアセットの読み取り・編集（[`UAIP.Editor.Mass`](commands.md#uaipeditormass-)）を行います。シミュレーションの構造の読み取りは DefaultAllow です。実行時の 6 コマンドは `RuntimeInspect`（アーキタイプ、エンティティ数、プロセッサグラフ、エンティティが持つ要素の型）、エディタ側の読み取り 3 コマンドは `EditorInspect` を必要とします。以下はすべて既定で無効で、Mass のコマンドはデモ版に含まれません。

| Capability | 有効になる操作 |
|---|---|
| `RuntimeMassFragmentValueRead` | プレイワールドの 1 体のエンティティの Fragment・Shared Fragment・Const Shared Fragment の値を読む — `GetMassEntityFragments`。`RuntimeInspect` に**加えて**必要です。これらの値はプロジェクトのデータで、AI クライアントに渡され、成果物に書き込まれるため、既定で無効です。シミュレーションの構造は対象外です |
| `MassAssetEdit` | このドメインが編集するアセット（Mass のエンティティ構成とスポナー）への書き込み — `AddMassEntityConfigTrait`・`RemoveMassEntityConfigTrait`・`SetMassEntityConfigTraitProperty`・`ConfigureMassSpawner`。Mass のアセットへの**汎用のプロパティ書き込み**も対象です（最後の注意を参照）。どれもシミュレーションの元になるアセットを書き換えるため、既定で無効です。プレイセッション中の書き込みは断られます |
| `MassCustomTypeEdit` | `MassAssetEdit` に**加えて**、このドメインが同梱しない Trait・スポナー生成器のクラス（プロジェクトのモジュール、ほかのプラグイン、Blueprint 生成クラス）を持ち込むときに必要です。これが無ければ、セッションが置けるクラスは、エンジン自身の Mass モジュールが宣言するものだけです。コマンドの実行中に判定され、どのコマンドの `RequiredCapabilities` にも現れません。追加に要るかどうかは、`ListMassEntityTraits` が `Admission` でクラスごとに示します |
| `MassProjectCodeExecute` | 呼び出しがプロジェクトのコードを走らせることを許す。プロジェクトが宣言する Trait の組み立ての評価（要素の読み取り。`DumpMassEntityConfig`・`ValidateMassEntityConfig`・`ListMassEntityTraits`）、`AddMassEntityConfigTrait` への `InitialProperties` の指定、Trait のプロパティの書き込み（`SetMassEntityConfigTraitProperty`。Trait のクラスを問わない）、そして、エンティティの種類の置き換えでエディタのワールドがそのような Trait に行き着くテンプレートを登録する場合の `ConfigureMassSpawner`。プロジェクトの生成器クラスを足すだけなら要りません。生成器が走るのはプレイ中の生成時だけだからです。エディタの操作を、このプラグインが同梱していないコードの実行に変えるため、既定で無効です。これを持っていても、安全ポリシーが `ReadOnly` の間と、モーダルダイアログや長い処理がゲームループを止めている間は、読み取りはプロジェクトの Trait のコードを走らせません（理由 `ReadOnlyPolicy` と `NotAtSafePoint`。[`UAIP.Editor.Mass`](commands.md#uaipeditormass-) を参照） |

エディタ側の 3 つの Capability は、`MassGameplay` プラグインがコンパイルされているかどうかにかかわらず登録されるので、どちらのビルドでも運用者が許可でき、🧩 は付きません。エディタのコマンド自体は `MassGameplay` プラグインを必要とします（[`UAIP.Editor.Mass`](commands.md#uaipeditormass-) を参照）。`RuntimeMassFragmentValueRead` は実行時のコマンドのもので、プラグインは要りません。

> ⚠️ **`MassProjectCodeExecute` が何にさらすか。** 許可すると、プロジェクト独自の Trait のコードが 2 つの場所で走ります。構成が何を組み立てるかを求めるために 1 回の呼び出しの間だけ作る専用の空のワールドと、スポナーのエンティティの種類を置き換えたときにエンジンがテンプレートを登録するエディタのワールドです。想定外の状態で止まる作りの Trait は、**エディタ全体を落とす**ことがあります。AI クライアントがそうしてよい場所でだけ許可してください。次の点にも注意してください。
>
> - **「プロジェクト独自」は Trait のクラスの単位で判定します。** エンジン同梱の Trait はエンジンの Trait として扱います。調べるコマンドがその Trait を呼んでも、その Trait の処理からプロジェクトのコードには届きません。調査用の呼び出しでは、Trait が参照するクラスやアセットに触る処理をエンジン自身が飛ばすためです。信頼する出自はエンジンの Mass モジュールだけで、ほかのエンジンプラグイン（`UAFMass` など）の Trait はプロジェクトの型と同じ扱いになり、`MassCustomTypeEdit` と `MassProjectCodeExecute` が要ります。
> - **アセットの読み込みはプロジェクトのコードを走らせることがあり、この Capability では止まりません。** まだ読み込まれていない構成アセットをコマンドが読み込むと、そこから参照される StateTree も一緒に読み込まれます。そのとき、エンジンの通常の読み込み処理（読み込み後処理・リンク、エディタではコンパイル）が、プロジェクトが C++ で書いた StateTree のノードに対して走りうるのです。これはアセットの読み込み一般に伴う挙動です。
> - **汎用のコマンドは、それでも Trait のコードを走らせます。** プレイの開始、アクターの削除、保存、Undo / Redo に対してエンジン自身が独自の Trait の処理を走らせることは、この Capability では止められません。Mass ではなく、それらのコマンドが元から持つ性質です。
> - **Trait に入れ子になったプロジェクト独自の構造体は、汎用の書き込みの判定に捕まりません。** 判定は書き込む宣言型の単位で行います。プロジェクトが宣言する構造体（プロジェクトの Trait やエンジン同梱の Trait の中に入れ子になったもの）に届く書き込みは、通常の `PropertyEdit` だけで通り、その構造体の import のフックが走りうります。

> ⚠️ **`GetMassEntityFragments` が返すもの。** 値は、呼び出した時点のものが成果物に書き込まれます。秘密と判定した値は `***` で、実行時に型が決まる Fragment の値は常に `***` です。上限があるのは量であって種類ではありません。1 つの Fragment の値は 16 KiB、1 回の応答は 256 KiB までです。強参照のオブジェクトは読まず、実行時に型が決まる構造体は展開せず、リフレクションされないメンバーは出力しません。AI クライアントが Fragment に入っているものを読んでよい場所でだけ許可してください。引き続き使える構造だけを返すコマンドからも、どのエンティティがありどう構成されているかは推測できます。

> ⚠️ **Mass のアセットへの汎用のプロパティ書き込みに、2 つの Capability が加わりました（動作の変更）。** Mass のエンティティ構成・スポナー・Trait・スポーンデータ生成器、およびそれらの設定を運ぶ構造体のプロパティを汎用のプロパティコマンドで書くには、汎用コマンドがもともと求めるものに加えて、常に `MassAssetEdit` と `MassProjectCodeExecute` が要ります。対象の構造体は、構成・スポナー・Trait・生成器のプロパティからたどれる、Mass 系プラグイン（MassGameplay / MassAI / MassCrowd）の構造体に限ります。Mass のプロジェクト設定（移動のスタイル、群衆のレーンの密度、注視の優先度など）や StateTree のノードにだけ使われる構造体は対象になりません。Trait と別のアセット（データテーブルの行など）の両方で使われる構造体は、どちらで書いても対象になります。`PropertyEdit` だけでそのようなプロパティを書いていた手順は、2 つの Capability を足してください。参照や入れ子のオブジェクトを含む値には、従来どおり `PropertyReferenceEdit` または `PropertyStructuredEdit` が要ることがあります。

**有効にする。**

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeMassFragmentValueRead
+AllowedCapabilities=MassAssetEdit
+AllowedCapabilities=MassCustomTypeEdit
+AllowedCapabilities=MassProjectCodeExecute
```

必要なものだけを許可してください。そのあとエディタを再起動するか、`AllowCapabilityReload=True` なら `UAIP.Core.ReloadCapabilities` を呼びます。与えられていない間、それを必要とするコマンドは Capability の名前を示した `CapabilityNotAvailable` で失敗し（書き込みは `RequiredCapabilities` と `MissingCapabilities` も返します）、何も変更しません。

**明示的に拒否する。** 4 つのどれでも、`+DeniedCapabilities=<Name>` は、同じ Capability が許可されていても、それを必要とするコマンドを `PolicyViolation` で拒否します（拒否が優先）。`+DeniedCapabilities=RuntimeInspect` は実行時の Mass の 6 コマンドすべてを、`+DeniedCapabilities=EditorInspect` はエディタ側の読み取り 3 コマンドを、それらを要求するほかのコマンドとともに拒否します。

### 2.0.0 で改名した Capability

2.0.0 では、102 個の Capability の名前を 1 つの型にそろえて改名します。型は、機能の名前、対象（機能そのものが対象なら省きます）、動詞の順です。Runtime の Capability は `Runtime` で始まります。`RuntimeInspect` と `RuntimeCapture` は Runtime 全体を指すため、機能の名前を持ちません。変わるのは名前だけです。旧名 1 つは新名 1 つに対応し、既定は変わりません。

#### 旧名の扱い

旧名は別名として効き続けます。廃止する期限は決めていません。

- 旧名は `AllowedCapabilities`、`DeniedCapabilities`、ロールの `DeniedCapabilities` で引き続き効きます。
- ある行が Capability を許可し、別の行が拒否している場合は、それぞれをどちらの名前で書いても拒否が勝ちます。
- 旧名で書いた許可は、その名前が新名 1 つに解決できるときだけ効きます（下の表の名前はすべて解決できます）。拒否は、つながる名前のすべてに効きます。
- 応答、拒否文、Capability の一覧に出るのは新名だけです。
- エディタの起動時に有効だった拒否は、これまでどおり再起動するまで残ります。
- 起動フラグ `-uaip-reject-deprecated-aliases` は Capability の別名には効きません。旧名を断ると、旧名で書いた拒否が黙って外れてしまうためです。

#### ログの警告

エディタは起動時に、設定に残っている旧名をログに出します。例を示します。

```
Capability 'PIEControl' in DeniedCapabilities was renamed to 'RuntimePIEControl'. The old name still works; update the ini, together with any '-' line that removes it in another ini layer.
```

- ロールの場合、場所は `RoleDeniedCapabilities of role '<名前>'` と表示されます。
- 同じ一覧に新名も書かれている場合は、警告ではなく通常のログになります。
- どのモジュールも登録していない名前は、`... is not registered in any module; check for typos. It is either misspelled or the module providing it is not loaded.` と報告されます。拒否の行では、今は何も止めていないことと、行を消さないことも併せて出ます。ロールに書いた名前の打ち間違いは検出しません。

`UAIP.Core.ReloadCapabilities` は、許可と拒否が同じ Capability に当たる組も警告します。

#### `DeprecatedCapabilityNames` フィールド

`QueryCapabilities` と `ReloadCapabilities` は、設定に残っている旧名の一覧 `DeprecatedCapabilityNames` を名前順で返します。このフィールドは常に返り、該当がなければ空の配列です。

| フィールド | 意味 |
|---|---|
| `Name` | 設定に書かれたとおりの名前 |
| `StatedIn` | 書かれている場所。`AllowedCapabilities`、`DeniedCapabilities`、`StartupDeniedCapabilities`、`RoleDeniedCapabilities` のいずれか（複数あり） |
| `MigrationTarget` | 代わりに書く新名 |
| `MigrationTargetAlsoStated` | 新名も書かれているかどうか |

移行先の新名が 1 つに決まらない場合、`MigrationTarget` と `MigrationTargetAlsoStated` は省かれます。その行は消さないでください。

- `QueryCapabilities` は、今の権限の判定に使っている内容を返します。許可は最後に読み込んだもの、拒否は起動時と再読込の分を合わせたもの、ロールの拒否は呼び出したセッションの分だけです。`IncludeUnavailable` の指定に関係なく返ります。
- `ReloadCapabilities` は、今回読み込んだ許可と拒否だけを返し、ロールは含みません。新名を持つモジュールが今読み込まれていない旧名は `UnknownCapabilities` に入ります。それ以外の旧名は `UnknownCapabilities` に入りません。

#### ini の更新

- すべての ini の層の行を、同時に書き換えてください。上の層の `-` の行は、同じ綴りの `+` の行しか打ち消しません。片方の層だけを書き換えると行が効いたままになり、UAIP はこの食い違いを検出できません。プラグインに含まれる `DefaultUAIP.ini` には、Capability の `+` の行はありません。
- 1.x に戻す可能性がある間は、両方の名前を書いてください。1.x は新名を知らないため、新名だけで書いた拒否は効きません。DefaultAllow の 9 件（旧名は `AssetMutate`、`EditorExecution`、`EditorLifecycle`、`EditorObservation`、`EditorUIAutomation`、`LiveCoding`、`PIEControl`、`RuntimeExecution`、`SandboxObserve`）は、拒否していても使えるようになります。

#### 旧名と新名の一覧

| 旧名 | 新名 | 既定 |
|---|---|---|
| `AIBehaviorProjectCodeExecution` | `RuntimeAIBehaviorProjectCodeExecute` | DefaultDenied |
| `AIPerceptionConfigDump` | `RuntimeAIPerceptionConfigRead` | DefaultDenied |
| `AnimInstanceVariableDump` | `RuntimeAnimInstanceVariableRead` | DefaultDenied |
| `AssetFolderRefactor` | `AssetFolderEdit` | DefaultDenied |
| `AssetMutate` | `AssetEdit` | DefaultAllow |
| `AssetValidation` | `AssetValidationExecute` | DefaultDenied |
| `AssetValidationFix` | `AssetValidationFixApply` | DefaultDenied |
| `BlackboardValueRead` | `RuntimeBlackboardValueRead` | DefaultDenied |
| `BlueprintReferencedGuidRegenerate` | `BlueprintReferencedGuidEdit` | DefaultDenied |
| `BlueprintUnrestrictedNodePlace` | `BlueprintUnrestrictedNodeEdit` | DefaultDenied |
| `BlueprintUnrestrictedVariableType` | `BlueprintUnrestrictedVariableTypeEdit` | DefaultDenied |
| `ChaosDestructionForceNotify` | `RuntimeChaosDestructionForcedNotifyControl` | DefaultDenied |
| `CommonUIProjectCodeExecution` | `RuntimeCommonUIProjectCodeExecute` | DefaultDenied |
| `ConfigSettingsReset` | `ConfigSettingsRevert` | DefaultDenied |
| `ContentBrowserNavigate` | `ContentBrowserControl` | DefaultDenied |
| `ControlRigDeprecatedClassVariableType` | `ControlRigDeprecatedClassVariableTypeEdit` | DefaultDenied |
| `ControlRigOffMenuVariableType` | `ControlRigOffMenuVariableTypeEdit` | DefaultDenied |
| `EditorActorEdit` | `ActorEdit` | DefaultDenied |
| `EditorDialogCrossSessionAnswer` | `EditorCrossSessionDialogControl` | DefaultDenied |
| `EditorExecCommand` | `EditorNamedCommandExecute` | DefaultDenied |
| `EditorExecution` | `EditorExecute` | DefaultAllow |
| `EditorExecutionUtilityBlueprintExecute` | `EditorUtilityBlueprintExecute` | DefaultDenied |
| `EditorForceCloseFloatingWindows` | `EditorForcedFloatingWindowControl` | DefaultDenied |
| `EditorKeyboardInput` | `EditorKeyboardInputInject` | DefaultDenied |
| `EditorLevelLoad` | `LevelLoad` | DefaultDenied |
| `EditorLifecycle` | `EditorLifecycleControl` | DefaultAllow |
| `EditorObservation` | `EditorWidgetInspect` | DefaultAllow |
| `EditorTabSpawn` | `EditorArbitraryTabControl` | DefaultDenied |
| `EditorUIAutomation` | `EditorUIAutomationControl` | DefaultAllow |
| `EditorUndoRedo` | `EditorUndoHistoryControl` | DefaultDenied |
| `FolderDelete` | `AssetFolderDelete` | DefaultDenied |
| `FoliageBulkDelete` | `FoliageBulkInstanceDelete` | DefaultDenied |
| `GameFeatureDeleteLinks` | `GameFeatureLinkedPluginDelete` | DefaultDenied |
| `GameFeatureDeleteNestedPlugin` | `GameFeatureNestedPluginDelete` | DefaultDenied |
| `GameFeatureDeleteOutsideGameFeatures` | `GameFeatureOutsidePluginDelete` | DefaultDenied |
| `GameFeatureDeleteUnscanned` | `GameFeatureUnscannedPluginDelete` | DefaultDenied |
| `GameplayCueMutation` | `GameplayCueEdit` | DefaultDenied |
| `GauntletExecution` | `RuntimeGauntletExecute` | DefaultDenied |
| `GauntletUnrestrictedArguments` | `RuntimeGauntletUnrestrictedArgumentExecute` | DefaultDenied |
| `GauntletUnsafeProjectPath` | `RuntimeGauntletUnsafeProjectPathExecute` | DefaultDenied |
| `GeometryCollectionFracture` | `GeometryCollectionTopologyEdit` | DefaultDenied |
| `InputProjectCodeExecution` | `RuntimeInputProjectCodeExecute` | DefaultDenied |
| `LiveCoding` | `LiveCodingExecute` | DefaultAllow |
| `LiveLinkClientControl` | `RuntimeLiveLinkClientControl` | DefaultDenied |
| `LiveLinkFrameInjection` | `RuntimeLiveLinkFrameInject` | DefaultDenied |
| `LiveLinkNetworkDiscovery` | `LiveLinkNetworkDiscoveryExecute` | DefaultDenied |
| `LiveLinkPresetAdd` | `LiveLinkPresetAdditiveApply` | DefaultDenied |
| `LiveLinkRecording` | `LiveLinkRecordingControl` | DefaultDenied |
| `LiveLinkSourceDelete` | `RuntimeLiveLinkSourceDelete` | DefaultDenied |
| `LiveLinkSourceInspectSensitive` | `LiveLinkSensitiveSourceRead` | DefaultDenied |
| `LiveLinkSyntheticSource` | `RuntimeLiveLinkSyntheticSourceEdit` | DefaultDenied |
| `LogVerbosityEdit` | `RuntimeLogVerbosityEdit` | DefaultDenied |
| `MassProjectCodeExecution` | `MassProjectCodeExecute` | DefaultDenied |
| `MaterialUnappliedEditorChangesApply` | `MaterialUnappliedEditorChangeApply` | DefaultDenied |
| `MetaHumanCloudRigging` | `MetaHumanCloudRigExecute` | DefaultDenied |
| `MetaHumanTextureSynthesis` | `MetaHumanTextureSynthesisExecute` | DefaultDenied |
| `NiagaraStackAutoFix` | `NiagaraStackFixApply` | DefaultDenied |
| `PCGNodeInspect` | `PCGNodeDataRead` | DefaultDenied |
| `PCGSplineDraw` | `PCGSplineCreate` | DefaultDenied |
| `PCGToolsetUnsafeNodeAdd` | `PCGToolsetUnsafeNodeEdit` | DefaultDenied |
| `PCGVolumeSpawn` | `PCGVolumeCreate` | DefaultDenied |
| `PIEControl` | `RuntimePIEControl` | DefaultAllow |
| `PhysicsBodyEdit` | `PhysicsAssetBodyEdit` | DefaultDenied |
| `PluginEnableToggle` | `PluginEnablementEdit` | DefaultDenied |
| `PoseSearchAssetEdit` | `MotionMatchingAssetEdit` | DefaultDenied |
| `PrimaryAssetRulesOverride` | `PrimaryAssetRuleOverrideEdit` | DefaultDenied |
| `PrimaryAssetTypeAdd` | `PrimaryAssetTypeRegistrationCreate` | DefaultDenied |
| `PrimaryAssetTypeRemove` | `PrimaryAssetTypeRegistrationDelete` | DefaultDenied |
| `ProjectConfigEdit` | `ConfigProjectFileEdit` | DefaultDenied |
| `PythonCommandExecution` | `PythonCommandExecute` | DefaultDenied |
| `PythonExtensionReload` | `PythonExtensionLoad` | DefaultDenied |
| `RedirectorFixup` | `AssetRedirectorEdit` | DefaultDenied |
| `RuntimeActorManipulation` | `RuntimeActorEdit` | DefaultDenied |
| `RuntimeCVarWrite` | `RuntimeCVarEdit` | DefaultDenied |
| `RuntimeExecCommand` | `RuntimeConsoleCommandExecute` | DefaultDenied |
| `RuntimeExecution` | `RuntimeAutomationTestExecute` | DefaultAllow |
| `RuntimeGASManipulation` | `RuntimeGASEdit` | DefaultDenied |
| `RuntimeInputInjection` | `RuntimeInputInject` | DefaultDenied |
| `RuntimeInsightsAnalyze` | `RuntimeInsightsTraceAnalysisRead` | DefaultDenied |
| `RuntimeInsightsAttachTraceFile` | `RuntimeInsightsTraceFileRead` | DefaultDenied |
| `RuntimeNavigationExtendedSearch` | `RuntimeNavigationExtendedSearchExecute` | DefaultDenied |
| `RuntimeNavigationRebuild` | `RuntimeNavigationBuild` | DefaultDenied |
| `RuntimeNetConnectionAddressRead` | `RuntimeNetworkConnectionAddressRead` | DefaultDenied |
| `RuntimeNiagaraMutation` | `RuntimeNiagaraEdit` | DefaultDenied |
| `RuntimeReplicatedPropertyValueRead` | `RuntimeNetworkReplicatedPropertyValueRead` | DefaultDenied |
| `RuntimeSaveGameUnvalidatedWrite` | `RuntimeSaveGameUnvalidatedEdit` | DefaultDenied |
| `RuntimeSaveGameWrite` | `RuntimeSaveGameEdit` | DefaultDenied |
| `RuntimeUIEditorReservedKeyInput` | `RuntimeUIEditorReservedKeyInject` | DefaultDenied |
| `RuntimeUIInputInjection` | `RuntimeUIInputInject` | DefaultDenied |
| `SandboxObserve` | `SandboxInspect` | DefaultAllow |
| `SandboxPersist` | `SandboxChangeSave` | DefaultDenied |
| `SandboxRevert` | `SandboxChangeRevert` | DefaultDenied |
| `ScenarioSensitiveValueToUndeclaredParam` | `ScenarioUndeclaredParamSensitiveValueInject` | DefaultDenied |
| `ScriptExecution` | `PythonScriptExecute` | DefaultDenied |
| `ShaderCompilation` | `ShaderBuild` | DefaultDenied |
| `StateTreeInstanceDataDump` | `RuntimeStateTreeInstanceDataRead` | DefaultDenied |
| `SubsonicEventAudition` | `SubsonicAuditionControl` | DefaultDenied |
| `SubsystemStateDump` | `RuntimeSubsystemStateRead` | DefaultDenied |
| `ViewportAnnotationCapture` | `EditorViewportAnnotationCapture` | DefaultDenied |
| `WorldConditionNodeEdit` | `WorldConditionsNodeEdit` | DefaultDenied |
| `WorldConditionPropertyReferenceEdit` | `WorldConditionsPropertyReferenceEdit` | DefaultDenied |
| `WorldConditionStructureEdit` | `WorldConditionsStructureEdit` | DefaultDenied |

---

## DefaultDenied Capability を有効にする

プロジェクトの `Config/DefaultUAIP.ini` を開き、`[UAIP.SafetyPolicy]` に `+AllowedCapabilities` を追加します（1 行に 1 つ）：

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=BlueprintEdit
+AllowedCapabilities=BlueprintVariableEdit
+AllowedCapabilities=BlueprintGraphEdit
+AllowedCapabilities=ActorEdit
```

ini を編集した後、Editor を再起動するか（`AllowCapabilityReload=True` が設定済みなら）以下を呼び出します：

```
uaip_execute(CommandName="UAIP.Core.ReloadCapabilities")
```

ここには登録済みの Capability であれば何でも書けます。書き込み時に値の形を見て初めて要求されるため、
どのコマンドの `RequiredCapabilities` にも現れない Capability も含みます（`PropertyDefaultsOnlyEdit` と
`PropertyStructuredEdit` の 2 つが該当）。行を削除すれば次の再読み込みで Capability は外れるため、
「追加して・使って・削除する」という流れはどの名前でも同じように機能します。

`DeniedCapabilities` に書かれた Capability は、それを要求するすべてのコマンドが `CapabilityNotAvailable` ではなく `PolicyViolation` で拒否します。ディスパッチの後にハンドラーが自分で行う判定（例: `CancelPendingInteraction`、プロパティ書き込み系コマンド、`AddLiveLinkPresetToClient`、`RunGauntletTest`、SaveGame 系コマンド）も同じです。同じ Capability が `AllowedCapabilities` にも書かれていても拒否が勝ちます。`ReloadCapabilities` で追加した拒否は即座に効きます。一方、エディタ起動時にすでに有効だった拒否は、その行を削除して再読み込みしても有効なままで、解除には再起動が必要です。

`ReloadCapabilities` は 3 つの配列を返します。実際に変化した分の `AddedCapabilities` と
`RemovedCapabilities`、そして ini に書かれていて **Capability として登録されていない**名前を返す
**`UnknownCapabilities`** です。綴りを間違えた名前は 3 番目に現れるため、黙って無視されることはなく、
「すでに ini が求める状態だった」場合と取り違えずに済みます。

---

## SafetyPolicy 設定一覧

Capability ゲートに加え、`FSafetyPolicy` はプロセス全体に適用されるコアスイッチを提供します。すべてデフォルトは `False` です。

```ini
[UAIP.SafetyPolicy]
ReadOnly=False
DisableSave=False
AllowLogDump=False
AllowContextMenuMutation=False
AllowKeyboardInput=False
AllowKeyboardModifierInput=False
AllowPasswordFieldWrite=False
AllowRuntimePasswordFieldWrite=False
AllowPasswordFieldRead=False
AllowRuntimePasswordFieldRead=False
AllowSecretValueRead=False
AllowUndeterminedReferencesInCopies=False
AllowToolsetErrorText=False
AllowSecretValuesInFingerprints=False
AllowInputModeBypass=False
DisablePIEStart=False
AllowCheatCVarWrite=False
AllowExternalTraceAnalysis=False
AllowDisclosingTraceAttachment=False
AllowUserInteractionPrompt=False
AllowProjectNetDriverNetModeQuery=False

; UAIP 以外が採取した .utrace を解析してよいディレクトリ。
; 既定値はなく、AllowExternalTraceAnalysis だけでは何も開きません。
; ExternalTraceDirectory=D:/TraceDrop

; ファイルのパスを受けるコマンドが、既定の場所のほかに使えるディレクトリ。
; 1 行に絶対パスのディレクトリを 1 つ。「コマンドが読み・書き・実行できるディレクトリ」を参照。
; +AdditionalReadDirectories=D:/Shared/Assets
; +AdditionalWriteDirectories=D:/Shared/Exports
; +AdditionalPythonScriptDirectories=D:/Shared/Scripts

; DefaultDenied の Capability を解除：
; +AllowedCapabilities=BlueprintEdit

; DefaultAllow の Capability をセッションから取り除く：
; +DeniedCapabilities=EditorUIAutomationControl

; 特定のコマンドをブロック（完全修飾名）：
; +DeniedCommands=UAIP.Editor.Level.PlaceActorInLevel

; UAIP が入力を確かめられないツールを実行する（「UAIP が入力を確かめられないツール」を参照）：
; +AllowedUncheckedTextToolsetTools=<Toolset>/<Tool>

; 再起動なしで Capability 設定を再読み込み可能にする：
; AllowCapabilityReload=True
```

| キー | デフォルト | 効果 |
|---|---|---|
| `ReadOnly` | `False` | 書き込みコマンドを拒否。エディタライフサイクルの 2 コマンドのみ例外 — 下記参照 |
| `DisableSave` | `False` | ディスク書き込みコマンド（ファイルの削除・移動・リネームを含む）を拒否します。Capability では解除できません。参照: [DisableSave と、ディスクに書くコマンド](#disablesave-と削除移動リネームのコマンド) |
| `AllowLogDump` | `False` | `DumpOutputLog` / `DumpMessageLog` と `GetLogEntries`（`UAIP.Editor.Engine.Log.GetLogEntries` と `Toolset.Editor.Toolset.Logs.GetLogEntries`）を許可。`QueryCapabilities` は `OperationalConstraints.IsLogDumpAllowed` として報告します WebSocket のログを購読してよいか（`SubscribeOutputLog`。断られた要求には `PolicyViolation` の応答が返り、ログは 1 行も届きません）と、`GetLastCrashReport` がログの末尾を返すかも決めます。`+DeniedCommands=...DumpOutputLog` では WebSocket のストリームは**止まりません**。止めるのはこのフラグだけです |
| `AllowContextMenuMutation` | `False` | `InvokeContextMenuAction` を許可 |
| `AllowKeyboardInput` | `False` | `PressKey` を許可（`EditorKeyboardInputInject` Capability も別途必要） |
| `AllowKeyboardModifierInput` | `False` | `PressKey` 内の Ctrl/Alt/Shift 修飾キーを許可 |
| `AllowPasswordFieldWrite` | `False` | `FillForm` でパスワードフィールドへの書き込みを許可 Toolset 版の `InputText` / `FillForm` にも効きます。`False` の間は、パスワード欄かどうか判定できない対象（古い Ref・テキスト欄でない Ref・型の誤った引数）も断ります。Toolset 版の `PressKey` はウィジェットの参照を受け取らないので、このフラグでは判定できません |
| `AllowRuntimePasswordFieldWrite` | `False` | `TypeGameViewportText` による、実行中のゲームの UI のパスワード欄と、パスワード欄かどうか判定できない欄への入力を許可（`RuntimeUIInputInject` も必要）。`AllowPasswordFieldWrite` とは独立。起動引数: `-uaip-policy-allow-runtime-password-field-write=True` |
| `AllowPasswordFieldRead` | `False` | `SnapshotUI` が、エディタの UI のパスワード欄と、パスワード欄かどうか判定できない欄の平文を返せるようにします（`EditorWidgetPasswordTextRead` も必要）。`AllowRuntimePasswordFieldRead` とは独立。起動時に読まれ、再読み込みはできません。CLI フラグ：`-uaip-policy-allow-password-field-read=True` |
| `AllowRuntimePasswordFieldRead` | `False` | `DumpGameViewportWidgetTexts` が、実行中のゲームの UI のパスワード欄と、パスワード欄かどうか判定できない欄の平文を返せるようにします（`RuntimeWidgetTextRead` と `RuntimeWidgetPasswordTextRead` も必要）。`AllowPasswordFieldRead` とは独立。起動時に読まれ、再読み込みはできません。CLI フラグ：`-uaip-policy-allow-runtime-password-field-read=True` |
| `AllowSecretValueRead` | `False` | `IncludeSecretValues` を受け付けるコマンドが、秘密の設定値の平文を返せるようにします（`SecretValueRead` も必要）。起動時に読まれ、再読み込みはできません。CLI フラグ：`-uaip-policy-allow-secret-value-read=True`。[秘密値の平文での読み取り](#秘密値の平文での読み取り) を参照 |
| `AllowUndeterminedReferencesInCopies` | `False` | 型を確かめられないソフト参照を含む複製を認める場合だけ、`DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` で `True` にします。複製元に既にある参照だけが対象です。変更後にエディタを再起動してください。有効なときは起動時に警告を記録します。 |
| `AllowToolsetErrorText` | `False` | 解除できる Toolset の書き込みブリッジが、固定文の代わりにエンジン自身の失敗文を返せるようにします。起動時に読まれ、再読み込みはできません。**ini で設定**（専用の CLI フラグもコンソール変数もありません。表の下の注を参照）。オンにすると、失敗の応答に秘密の新しい値が出ることがあります — [Toolset の失敗文](#toolset-の失敗文) を参照 |
| `AllowSecretValuesInFingerprints` | `False` | Subsonic のアクションの指紋（`ActionFingerprint` / `ActionsFingerprint`）に、秘密のプロパティの値を含めます。ただし `SecretValueRead` も持つセッションでだけです。起動時に読まれ、再読み込みはできません。**ini で設定**（専用の CLI フラグもコンソール変数もありません。表の下の注を参照）。`AllowSecretValueRead` とは独立です。オンにすると、`SecretValueRead` を持つセッションが指紋から秘密の値を割り出せるようになります — [Subsonic の指紋と秘密の値](#subsonic-の指紋と秘密の値) を参照 |
| `AllowInputModeBypass` | `False` | Inject 系コマンドの `BypassInputMode=true` を許可 |
| `DisablePIEStart` | `False` | PIE 起動を拒否 Toolset 版の `Toolset.Editor.Toolset.PIE.StartPIE` にも `StartPIE` と同じ文言で効きます。PIE を始められない状態でも、先にこの拒否が返ります |
| `AllowCheatCVarWrite` | `False` | `SetConsoleVariable` / `ResetConsoleVariable` による `ECVF_Cheat` フラグ付き CVar への書き込みを許可（`RuntimeCVarEdit` も別途必要） |
| `AllowExternalTraceAnalysis` | `False` | UAIP 以外が採取した `.utrace` の `AnalyzeTrace` による読み取りを許可。**単体では何も許可しません** — `ExternalTraceDirectory` の設定も必須 |
| `ExternalTraceDirectory` | 未設定 | UAIP 以外が採取した `.utrace` が置かれていなければならないルートディレクトリ。ini で設定（専用の CLI フラグなし。表の下の注を参照）で、意図的に既定値を持ちません |
| `AdditionalReadDirectories` | 空 | パスでファイルを読むコマンド（MetaHuman の `.dna`、Groom の取り込み元、FBX の読み込み）が、既定の場所のほかに読めるディレクトリ。`+` 付きで 1 行に 1 つ。ini のみで、起動時に読まれる。[コマンドが読み・書き・実行できるディレクトリ](#コマンドが読み書き実行できるディレクトリ)を参照 |
| `AdditionalWriteDirectories` | 空 | パスでファイルを書くコマンド（FBX の書き出し）が、既定の場所のほかに書けるディレクトリ。`AdditionalReadDirectories` とは別。ini のみで、起動時に読まれる |
| `AdditionalPythonScriptDirectories` | 空 | `RunEditorPythonScript` の `ScriptPath` が、既定の場所のほかに実行できるディレクトリ。ほかの 2 つとは別。ini のみで、起動時に読まれる |
| `AllowDisclosingTraceAttachment` | `False` | 採取した `.utrace` のチャネルが**ホスト側パス・画面内容・ネットワークアドレス**を記録しえた場合に、`StopTrace` がそのファイルを artifact として引き渡すことを許可。解析セクションはこれらをサニタイズ / マスク / メタデータ化して返しますが生ファイルは加工しないため、引き渡しは別の判断になります。**ログテキスト**の開示は本キーではなく `AllowLogDump` が担い、未分類チャネルは両方の設定に関わらず拒否されます。`RuntimeInsightsTraceFileRead` Capability も別途必要。エディタではエンジンが log / screenshot チャネルを自分で有効化するため、通常は `AllowLogDump` との併用が必要です |
| `AllowUserInteractionPrompt` | `False` | 保留中の対話（自力では完了せずエディタ内の人間へ処理を委ねるコマンド。例：`DrawPCGSpline`）の開始自体を許可する。無効時はリソースの予約やエディタへの変更が一切行われる前に `PolicyViolation` で拒否されます。対話型コマンド自身の DefaultDenied Capability（例：`PCGSplineCreate`）とは別の軸で、Capability が「何に触れてよいか」を表すのに対し、本フラグは「人間のビューポートと入力フォーカスを奪うこと自体を許可するか」を表します。本フラグとは独立に、人間へプロンプトを提示できるものが現在何も登録されていない場合も開始は拒否されます — [コマンドリファレンス](commands.md) の `UAIP.Editor.PCG` セクション参照 |
| `AllowProjectNetDriverNetModeQuery` | `False` | 実行時コマンドが、プレイワールドの NetMode（と一時停止中かどうか）を通常の方法でエンジンに問い合わせることを許可する。この方法はネットドライバーの override できるサーバー判定に届きます。既定では、UAIP はエンジン自身の override できない状態から NetMode を求めるので、読み取り専用のコマンドの中でプロジェクトのネットドライバーのコードが実行されることはありません。プロジェクトのネットドライバーが「サーバーであること」の意味を変えていない限り、答えは同じです。そのようなドライバーのときだけオンにしてください。オンの間は、読み取り専用の実行時コマンドが、`ReadOnly` の下でもゲームループが止まっている間でもそのプロジェクトのコードを実行し、エディタまたはゲームは読み込み時に警告を 1 回出します。起動引数: `-uaip-policy-allow-project-net-driver-net-mode-query=True`。再起動後に効きます。`QueryCapabilities` の `OperationalConstraints` には出ません |
| `AllowedCapabilities` | 空 | DefaultDenied の Capability を解除（`+` 付きで 1 行に 1 つ） |
| `DeniedCapabilities` | 空 | DefaultAllow の Capability を全セッションから取り除く |
| `DeniedCommands` | 空 | 完全修飾名で指定したコマンドをブロック。改名したコマンドは、旧い名前と新しい名前のどちらを書いても両方をブロックする（[詳細](#改名したコマンドの-deniedcommands-と-starvedtickallowlist)）。ブロックされたコマンドは `ListCommands` の既定応答からは隠れ、`HiddenReasons.DeniedCommand` に計上される。`IncludeUnavailable=true` を指定すると `Available: false`・`UnavailableReason: "DeniedCommand"` として明示的に列挙できる。`DescribeCommand` では常に表示される ここに `DumpOutputLog` を入れても WebSocket のログのストリームは止まりません。`AllowLogDump` を使ってください |
| `AllowCapabilityReload` | `False` | `UAIP.Core.ReloadCapabilities` を有効化（再起動不要で設定反映）。`FabUnisolatedAssetCreate` も許可する場合、導入した商品が権限の設定を書き換えると、次の再読み込みで反映されます。再読み込みの前に差分を確認してください（[公式の Fab ツールでの導入](#公式の-fab-ツールでの導入)） |

**CLI フラグのないキー。** `AllowUndeterminedReferencesInCopies`・`AllowToolsetErrorText`・`AllowSecretValuesInFingerprints`・`AllowedCapabilities`・`DeniedCapabilities`・`DeniedCommands`・`AllowCapabilityReload`・`AllowedArtifactDirectory`・`ExternalTraceDirectory`・`AdditionalReadDirectories`・`AdditionalWriteDirectories`・`AdditionalPythonScriptDirectories` には `-uaip-policy-*` フラグがないので、クライアントが実行中に送る値では変えられません。エディタを起動する人は、Shipping 以外のビルドでエンジン標準の `-ini:` 引数（例: `-ini:UAIP:[UAIP.SafetyPolicy]:+AllowedCapabilities=GameFeatureCreate`）を使えば、どれも設定できます。MCP Bridge は、エージェントが渡す起動引数（`EditorExtraArgs`）の `-ini:UAIP:` を拒否するので、エージェントがこれで自分の権限を広げることはできません（`allow_reload_uaip_ini_override` を `true` にして Bridge を起動した場合を除く。[MCP Bridge → 設定リファレンス](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/configuration.md#ブリッジの起動時にだけ読まれる設定)を参照）。

### コマンドが読み・書き・実行できるディレクトリ

ファイルやディレクトリのパスを受け取るコマンドは、許可されたディレクトリ内でのみ動作します。範囲外のパスは `NotAllowed` で拒否され、エラーメッセージには既定のディレクトリと、許可範囲を広げる設定があればその設定名が記載されます（指定したパス自体は含まれません）。

| 操作種別 | 既定で許可されるディレクトリ | 追加許可の設定 |
|---|---|---|
| ファイルを読む: MetaHuman の `DnaFilePath`、Groom の `SourceFilePath`、`ImportFBXToRig` の `ImportFilePath` | プロジェクトのディレクトリ配下 | `AdditionalReadDirectories` |
| ファイルを書く: `ExportFBXFromRig` の `ExportFilePath` | プロジェクトの `Saved` 配下 | `AdditionalWriteDirectories` |
| スクリプトファイルを実行する: `RunEditorPythonScript` の `ScriptPath` | プロジェクトの `Content` 配下 | `AdditionalPythonScriptDirectories` |

3 つの設定は互いに独立しています。読み取りを許可したディレクトリへ書き込むことはできず、その中の Python スクリプトも実行できません。用途ごとに必要な設定へ記載してください。

**書き方**

- `DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に、絶対パスのディレクトリを 1 行に 1 つ、`+` を付けて書きます。

  ```ini
  [UAIP.SafetyPolicy]
  +AdditionalReadDirectories=D:/Shared/Assets
  +AdditionalWriteDirectories=D:/Shared/Exports
  +AdditionalPythonScriptDirectories=D:/Shared/Scripts
  ```

- 区切りは `/` を 1 つだけ使います。値の末尾に `\` を付けないでください。ini の読み込みが、`\` で終わる行を次の行と連結してしまいます。
- **値の中に `//` を書かないでください。** ini の読み込みは `//` から行末までをコメントとして切り捨てるため、`D:/Data//Private` は `D:/Data` として解釈され、`D:/Data` 全体が許可されてしまいます。UAIP には切り詰められた値しか届かないため、警告も出ません。
- 絶対パスのディレクトリとして不正な値は、起動時に警告をログへ出力して無視されます（他の行は有効のままです）。警告には設定名と何番目の値かが出力され、値自体は出力されません。無視されるのは、ドライブ直下（`D:/`）、ネットワークパス（`\\server\...`）、相対パス、`<ProjectDir>/...` のようなプレースホルダー形式、`\\?\` で始まるパス、空の値、および `..`・`NUL` などの予約デバイス名・ドライブの `D:` 以外のコロン・Windows がファイル名に使えない文字・不可視文字・末尾がドットまたは空白の要素を含む値です。
- ディレクトリが起動時に存在する必要はありません。後から接続したドライブも再起動なしで使えます。ネットワークに割り当てたドライブ文字（`Z:/...`）も指定できます。

**反映方法。** 設定は起動時に読み込まれます。変更後はエディタを再起動してください（`ReloadCapabilities` では反映されません）。`-uaip-policy-*` のフラグはなく、クライアントが送る値では変更できません。

**リンク。** 書き込みと `ScriptPath` の実行では、リンク先の実際のパスも許可されたディレクトリ内にある必要があります。読み取りは指定されたパスのみで判定します。

### Toolset の失敗文

Toolset の書き込みブリッジが失敗すると、エンジン自身の失敗文には、送った値（秘密の設定の新しい値を含む）が引用されていることがあります。そのため UAIP は既定ではその文を渡さず、失敗メッセージは固定文 `Toolset.<Tool> failed.` になります。

`[UAIP.SafetyPolicy]` の `AllowToolsetErrorText=True` でこれを解除できますが、代償は利用者が負います。**失敗の応答に、秘密の新しい値が含まれることがあります。** 引き換えに、書き込みが失敗したことだけでなく、エンジンが断った理由（どのプロパティのどの制約か）が見えます。それが必要でなければオフのままにしてください。

- **対象。** 解除できる Toolset 版の書き込みコマンド — PCG、Niagara、ControlRig の `SetPinValue`、ConfigSettings の `SetSectionProperties` のブリッジ — と `SnapshotUI` だけです。エディタから値を読むブリッジは、キーをオンにしても固定文のままです。その失敗文は、送った値ではなく読んだ値を引用しうるためです。
- **それでも取り除かれるもの。** 呼び出しが送った値は、文中から伏せられます（`***`）。呼び出しが数値を送っていた場合は、数値を文の中から確実に伏せられないため、文は引き続き返りません。
- **設定方法。** `Config/DefaultUAIP.ini` だけです。失敗の応答が明かしてよい範囲を広げるため、`-uaip-policy-*` フラグもコンソール変数もありません。起動時に読まれ、`ReloadCapabilities` では再読み込みされないので、エディタを再起動してください。
- **確認方法。** `QueryCapabilities` が `OperationalConstraints.IsToolsetErrorTextAllowed` として報告します。

### Subsonic の指紋と秘密の値

Subsonic のコマンドの指紋（`ActionFingerprint` / `ActionsFingerprint`。楽観的排他に使います）は、**秘密のプロパティの値を含めずに**計算されます。読み取りの権限しかない人が、値の候補を当てはめて指紋と比べても、秘密の値は当てられません。代償として、秘密の値だけの変更では指紋が変わりません。ほかに影響を受ける点はコマンドリファレンスに載せています。指紋の版は 2 で、これより前に取った指紋は `Conflict` で拒否されます（読み直してください）。

`[UAIP.SafetyPolicy]` の `AllowSecretValuesInFingerprints=True` で、秘密の値を指紋へ戻せます（以前の計算の仕方です）。代償は利用者が負います。**読み取りができるセッションが、指紋から秘密の値を割り出せるようになります。**

- **二重の鍵。** 秘密の値が指紋に入るのは、次の**両方**がそろったセッションだけです。運用者が `AllowSecretValuesInFingerprints=True` を書いてエディタを再起動した、**かつ**セッションが `SecretValueRead` を持っている。どちらかが欠けると、指紋は既定のものです。したがって、秘密を持つアクションの指紋は、両方がそろったセッションで取ったものと、片方しかないセッションで取ったものとで違います。一方で取った指紋を他方のセッションで送ると `Conflict` で拒否されます（読み直してください）。
- **`AllowSecretValueRead` とは独立です。** この設定は、読み取りが平文を返せるようにするものではありません。`AllowSecretValueRead=False` のままこの設定をオンにしても、`SecretValueRead` を持つセッションの指紋には秘密の値が入り、`IncludeSecretValues` 引数も要りません。これをオンにしても平文を返すコマンドは増えませんが、指紋から平文を導けるようになるので、`AllowSecretValueRead` と同じ重さで扱ってください。
- **保存されたものに残るリスク。** 両方がそろったセッションが読み取りの結果を artifact として保存すると、そこには秘密の値に依存する指紋が入ります。artifact は値を `***` のままにしますが、その依存までは消えません。ファイルを読めるセッションは、指紋を使って値の候補を照合できます。
- **起動時の警告。** この設定がオンのとき、ログにその旨と、`SecretValueRead` を持つセッションには指紋から秘密の値を当てられる経路が戻ることが警告として出ます。
- **設定方法。** `Config/DefaultUAIP.ini` だけです。`-uaip-policy-*` フラグもコンソール変数もありません。起動時に読まれ、`ReloadCapabilities` では再読み込みされないので、エディタを再起動してください。
- **確認方法。** `QueryCapabilities` が `OperationalConstraints.IsSecretValueInFingerprintAllowed` として報告します（キーは単数形で、設定の名前は `AllowSecretValuesInFingerprints` です）。
- **影響する場所。** `RemoveSubsonicParameter` が、秘密の値だけが変わったイベントを `AffectedEvents` に載せるかも、これで決まります（両方の鍵がそろえば載ります）。また、`Modifiers` の配列が秘密と宣言されたアクションで、古い Modifier の `Index` を検出する働きも戻ります。

### 改名したコマンドの DeniedCommands と StarvedTickAllowList

改名したコマンドは、旧い名前でも新しい名前でも呼べます（[旧いコマンド名とパラメーターのキー](commands.md#旧いコマンド名とパラメーターのキー)を参照）。`DeniedCommands` には、どちらの名前を書いても両方の呼び方が断られます。既存の行は書き直さなくても効き続けます。効いた行の名前が呼ばれた名前と違うときは、拒否文に ini に書いた名前も出ます。`StarvedTickAllowList` も同じで、どちらの名前で書いても両方が許可されます。

確かめること: CVar の旧い名前（`UAIP.Runtime.World.GetConsoleVariable` または `SearchConsoleVariables`）だけを `DeniedCommands` に書いていた環境では、`UAIP.Runtime.Engine.CVar.GetConsoleVariable` や `SearchConsoleVariables` も断られるようになります。2 つの名前は同じコマンドなので、新しい名前だけを許可したいなら、その行を消してください。

### 判定の順序と、コマンドが宣言するフラグ

各コマンドは自身が必要とする安全フラグを宣言し、UAIP はコマンド実行前にそれらを評価します。呼び出しは次の順序で判定され、最初に満たされなかった条件のエラーが返されます。

1. コマンドが存在し、セッションが有効で、`DeniedCommands` に含まれていないこと。
2. 呼び出しに必要な Capability。すべての呼び出しで必要なものに、引数によって追加されるものを加えます（[コマンドリファレンス](commands.md#引数しだいで変わる要件)の表）。
3. 書き込みコマンドでは `ReadOnly`。
4. コマンドが宣言する安全フラグ（`DisableSave`、`AllowLogDump`、`AllowKeyboardInput` など）と、引数によって追加されるフラグ。拒否時は `PolicyViolation` を返し、メッセージはフラグごとの標準文で、変更すべき ini キーを示します。
5. このコマンドがこの環境で実行可能か（`Available`）。
6. 宣言のあるコマンドで、渡された引数の組み合わせを常に拒否する場合。
7. ダイアログ待ちの間の拒否と、プレイ中の拒否。
8. 引数スキーマの検証（`InvalidParams`）。
9. [引数の中の文字列テーブル参照（`LOCTABLE`）](commands.md#引数の中の文字列テーブル参照loctable)（`NotAllowed`・`TooManyRequests`・`InvalidParams`）。

このため、ポリシーによる禁止に該当する呼び出しは、引数が不正でもプレイ中でも `PolicyViolation` を返します。要件を決める引数自体が不正なとき（例: `SaveAll` が文字列）は `InvalidParams` を返しますが、それはすべての呼び出しに共通する判定を通過した後です。

**非表示になるコマンド。** 既定の設定では、宣言した安全フラグが満たされていないコマンドは `ListCommands` から非表示になり、`HiddenCount` と `HiddenReasons.HandlerUnavailable` に計上されます（満たされていないフラグが `ReadOnly` の場合は `HiddenReasons.ReadOnlyPolicy`）。対象は、`GetLogEntries`、`DumpMessageLog`、`DumpOutputLog`、`DumpRuntimeLog`、`AddTraceBookmark`、`BeginTraceRegion`（`AllowLogDump`）、`PressKey`（`AllowKeyboardInput`）、`DrawPCGSpline`（`AllowUserInteractionPrompt`）、`InvokeContextMenuAction`（`AllowContextMenuMutation`）です。`ReloadCapabilities` は以前から非表示です。`IncludeUnavailable=true` を指定して取得すると、`Available: false` の行として表示されます。名前を指定して呼び出した際に拒否される点は以前と同じです。一部の呼び出しのみに必要なフラグでは非表示になりません。

**キューに入った呼び出し。** キューに入った呼び出しは、投入時に手順 5 までを判定します。手順 6 は実行直前に評価され、その際に Capability とエディタの状態も再確認します。手順 9 もこの時点でだけ評価します。安全フラグは起動時に確定するため再評価しません。

**Toolset ブリッジ。** 旧 Toolset ブリッジコマンド（`Toolset.*`）は、従来の条件・順序・文言のままです。手順 9 はこれらにも適用します。

<a id="disablesave-と削除移動リネームのコマンド"></a>

### DisableSave と、ディスクに書くコマンド

`DisableSave` は、UAIP のコマンドがプロジェクトのファイルをディスクに書くことを止めます。断られたコマンドは `PolicyViolation` を返し、何も変えません。文言は "Disk write operations are disabled by SafetyPolicy. Remove DisableSave=True under [UAIP.SafetyPolicy], or start the editor without -uaip-policy-disable-save; it is read at startup." です。Capability を付与しても解除されません。設定は起動時に読むので、変えたらエディタを起動し直してください。

これは UAIP の名前付きコマンドに対する方針であり、OS の権限の代わりではありません。何も書かれてはいけない場合は、ファイルの権限か、読み取り専用にしたプロジェクトのコピーを使ってください。

**引数によらず断るコマンド。** この種類のコマンドを下の表に挙げます。確認だけの呼び出し（DryRun）も断ります。これらのコマンドでは、この判定を PIE 中かどうかの判定やエディタの状態の確認より先に行います。

| 種類 | コマンド |
|---|---|
| 保存 | `SaveAsset`・`SaveAllPackages`・`SaveSettings`・`ResetSettingsToDefaults`・`SetProjectSetting` |
| 削除・移動・リネーム・フォルダー（実行中にエンジンがファイルを保存したり消したりします） | `DeleteAsset`・`DeleteFolder`・`ForceDeleteFolder`・`RenameAsset`・`MoveAsset`・`MoveFolder`・`FixAssetRedirectors`・`FixUpRedirectorsInFolder`・`DeleteInputAction`・`DeleteMappingContext`・`DeleteDataLayerAsset`・`DeleteHLODs` |
| Gameplay Tag と設定ファイル | `AddGameplayTag`・`RemoveGameplayTag`・`RenameGameplayTag`・`AddRestrictedGameplayTag`・`AddCueTag`・`RemoveCueTag`・`AddPrimaryAssetType`・`RemovePrimaryAssetType` |
| プラグインとサンドボックス | `CreateGameFeaturePlugin`・`DeleteGameFeaturePlugin`・`SetPluginEnabled`・`UpdatePluginDescriptor`・`AddPluginDependency`・`RemovePluginDependency`・`CommitSandboxChanges`（UE 5.8 以降） |
| 作ると同時に保存するもの | `CreateWidgetBlueprint`・`CreatePhysicsAsset`・`ConstructNiagaraBPWrapperFromSystem`・`ConstructNiagaraBPWrapperFromComponent` |
| Groom | `CreateGroomBinding`・`CreateGeometryCacheGroomBinding`・`BakeGroomRBFDeformation`・`GenerateGroomFollicleMaskTexture`・`GenerateGroomStrandsTextures` |
| 任意の処理の実行（読み取りだけでも断ります） | `RunEditorPythonScript`・`ExecuteConsoleCommand`・`RunNamedEditorCommand`・`RunEditorUtilityBlueprint`・`ReloadPythonCommands` と、プロジェクトが Python で定義したすべてのコマンド |
| ChaosCloth | `CreateClothingAsset`・`ConvertClothingAssetCommonToChaosClothAsset`・`CreateLegacyClothingAsset` |
| MetaHuman | `CreateMetaHumanCharacter`・`BuildMetaHuman`・`CommitFaceState`・`CommitPosedStateAsAPose`・`RequestAutoRigging`・`RequestTextureSources`・`SetBodyShape`・`SetBodyConstraints`・`SetSkinTone`・`SetSkinSettings`・`SetEyeColor`・`SetEyeSettings`・`SetMakeupSettings`・`SetHeadModelSettings`・`SetFaceEvaluationSettings` |
| Fab | `StartSignIn`・`InstallFreeListing`・`InstallListing`・`InstallPlugin` |
| その他 | `ApplyValidationFix`・`StartTrace`・`CopySaveGameSlot`・`DeleteSaveGame`・`RestoreSaveGame`・`WriteSaveGame` |

**ブリッジと公式ツールの名前。** 同じ操作は、Toolset ブリッジの名前と公式ツールの名前でも、Toolset を呼ぶ前に断ります。断るツールには、同じ名前の UAIP のコマンドが無いものも含まれます。

- ブリッジの名前には次が含まれます: `Toolset.ConfigSettings.SaveSection`・`SetSectionProperties`・`ResetSectionToDefaults`、`Toolset.Plugin.SetPluginEnabled`・`UpdatePluginDescriptor`・`AddPluginDependency`・`RemovePluginDependency`、`Toolset.Editor.GameFeatures.CreateGameFeaturePlugin`、`Toolset.Editor.ChaosClothAsset.CreateClothingAsset`・`ConvertClothingAssetCommonToChaosClothAsset`、`Toolset.Editor.MetaHuman.Create`・`SetBodyShape`・`SetEyeColor`・`SetSkinTone`、`Toolset.Editor.GameplayTags.AddTag`・`RemoveTag`・`RenameTag`、`Toolset.Editor.GAS.AddCueTag`・`RemoveCueTag`、`Toolset.Editor.Niagara.ConstructNiagaraBPWrapperFromSystem`・`ConstructNiagaraBPWrapperFromComponent`、`Toolset.Editor.Physics.CreateFromMesh`、`Toolset.Editor.UMG.CreateWidgetBlueprint`、`Toolset.Editor.SequencerControlRig.ExportFBXFromRig`
- [公式ツール](commands.md#公式-toolset-を名前で実行する)には、`FabSignIn`・`InstallFabListing`・`AddTag`・`RemoveTag`・`RenameTag`・`AddCueTag`・`RemoveCueTag`・Niagara のラッパー作成の 2 本・`CreateFromMesh`・`CreateWidgetBlueprint` などがあります。設定セクションや MetaHuman の設定の保存、コンソールコマンド・チート・Python の実行、ファイルの書き込みとダウンロード、プラグインや Game Feature の変更、Control Rig の FBX の書き出し、テストの作成を行う公式ツールも断ります

**状況によって断るコマンド。** この種類のコマンドを下の表に挙げます。

| コマンド | 断る場合 | 対処 |
|---|---|---|
| `LoadMap` | Play のセッションが動いていない | エディタでレベルを開くには `OpenLevel` を使います |
| `RestartEditor`・`ShutdownEditor` | `SaveAll: true` を渡した | `SaveAll` を省略します（何も保存されません） |

**名前によって答えが違うことがあります。** たとえば次の操作です。

| 操作 | UAIP のコマンド | ブリッジ | 公式ツール | 理由 |
|---|---|---|---|---|
| PCG のグラフの作成 | 実行する（`CreatePCGGraph`） | 実行する | 断る | どれも保存しません。公式ツールの名前では、より厳しい制限にしているため |

このほか、設定セクションのプロパティの変更はブリッジと公式ツールの名前で、Live Coding の有効化（UE 5.9）は公式ツールの名前で断りますが、対応する UAIP のコマンドには影響しません。

**残したい変更は、先に保存してください。** UAIP の編集は、未保存のままエディタに残ります。人が「すべて保存」を行うとディスクに書かれます。`DisableSave=True` の間は `ShutdownEditor` も `RestartEditor` も保存せず、`ShutdownEditor` は未保存の変更を確認なしに捨てます。設定を変えるためにエディタを起動し直す前に、残したいものを人が保存してください。

UAIP 自身の artifact（スクリーンショットや JSON など）とログは、`DisableSave=True` でも書かれます。

**`DisableSave` が止めない書き込みには、次のものがあります:**

- UI の操作（ボタンを押すなど）と、テストのコマンド `RunAutomationTest`・`RunAutomationSpec`・`RunFunctionalTest`・`RunRuntimeAutomationTest`・`RunGauntletTest` の先で起きる書き込み
- 操作に付随して保存される利用者ごとのエディタの設定と、Live Coding のビルドの出力
- 汎用のプロパティのコマンドで値を変えたときに、設定クラスが自分で行う保存
- エディタの起動時の Python のコマンドの読み込みで行われる書き込み
- 公式ツールの実装の中の、まだ見つかっていない保存。エンジン側の実装のため、すべては確かめきれません

### ReadOnly とエディタライフサイクルコマンド

`ReadOnly` が守る対象は**プロジェクトのデータ**（アセット・レベル・設定ファイル）です。この拒否には例外が 2 つあり、`UAIP.Editor.Workspace.ShutdownEditor` と `UAIP.Editor.Workspace.RestartEditor` は `ReadOnly=True` でも実行できます。`ListCommands` / `DescribeCommand` もこのモードで両コマンドを `Available: true` として報告します（実際に dispatch した結果と一致させるためです）。

例外にしている理由は、この 2 コマンドが `ReadOnly` の守ろうとしているものを一切書き換えないからです。両コマンドが変更するのはエディタプロセス自身の生存期間だけです。そしてこれらを拒否することには、安全性とは無関係の代償があります。`ReadOnly=True` で起動したエディタはポリシーをメモリ上に保持するため、ini を戻しても走行中のプロセスには届きません。ライフサイクルコマンドまで拒否すると、そのエディタを UAIP 経由で終了・再起動する正規の手段が一つも残らなくなります。

この例外が外すのは `ReadOnly` のゲートだけで、それ以外は何も変わりません。

- 両コマンドは引き続き `EditorLifecycleControl` Capability を要求します。したがって `+DeniedCapabilities=EditorLifecycleControl` で全セッションから取り上げることは従来どおり可能です。
- `+DeniedCommands=UAIP.Editor.Workspace.ShutdownEditor` のようにコマンド名で個別にブロックすることも従来どおり有効です。`ReadOnly` の他の挙動はそのままに、この 2 コマンドだけを止めたい場合はこちらを使ってください。
- 省略可能な `SaveAll` を制御するのは `ReadOnly` ではなく `DisableSave` です。`DisableSave=True` であればパッケージのディスク書き込みは従来どおり止まります。

それ以外の変更系コマンドは `ReadOnly` 下で従来どおり拒否されます。例外はハンドラ自身が明示的に宣言する仕組みで、既定は無効です。この 2 コマンド以外に宣言しているコマンドはありません。

---

## UnavailableDetail — HandlerUnavailable の8つの詳細理由

コマンドは、上記の `CapabilityNotAvailable` や `PolicyViolation` では説明できない理由でも利用不可を返すことがあります — エンジンバージョンの不一致、ビルド構成の不足、必要な Runtime インフラの欠如、コンパイルから除外されたオプションプラグイン、あるいはどのエンジンバージョンにも存在したことのない委譲先などです。これらはすべて同じ `ICommandHandler::IsAvailable() == false` 経路と同じ `UnavailableReason: "HandlerUnavailable"` として現れます — この値単体では、ハンドラーが拒否したという事実しか分からず、理由までは分かりません。`UnavailableDetail` はその理由を 8 つの値のいずれかへ絞り込みます。現在利用可能かどうかにかかわらず `uaip_describe_command` から確認できます。`uaip_list_commands` の `HiddenReasons` オブジェクトには**含まれません** — こちらは常に固定 5 種の `UnavailableReason` キー（`DeniedCommand` / `MissingCapability` / `RoleRestricted` / `ReadOnlyPolicy` / `HandlerUnavailable`）のままです。特定の `HandlerUnavailable` エントリの詳細を見るには、そのコマンド名を指定して `uaip_describe_command` を呼ぶか、`uaip_list_commands` に `IncludeUnavailable: true` を付けて呼んでください — 隠れている各行にも同じ per-command の `UnavailableDetail` 文字列が付くようになりました（`UnavailableDetailMessage` は付きません。一覧レスポンスのサイズを抑えるため、こちらは引き続き `describe_command` だけが持つフィールドです）。以下のうち `Unspecified` 以外の 7 値をハンドラーが返す場合、通常はあわせて `UnavailableDetailMessage` 文字列も返ります — ハンドラー自身による自由記述の補足説明で、独自に言い換えず、そのまま利用者へ伝えてください。

| `UnavailableDetail` | 意味 | 解消する方法 |
|---|---|---|
| `Unspecified` | `HandlerUnavailable` 以上の詳細なし — この項目が追加される前から存在するハンドラーの既定値であり、`Available` が再び `true` になったときにも全ハンドラーがこの値を返す | — |
| `EngineVersion` | 現在動作しているものとは異なるエンジンバージョンを必要とする（特定のリリースで導入された、または特定のリリースまでしか存在しない API など） | エンジンバージョンを上げる、または下げる |
| `BuildConfiguration` | このプロセスがビルドされていないビルド構成を必要とする（Developer Tools・Editor ターゲットなど） | 必要な構成でリビルドする |
| `ExecutionEnvironment` | この実行環境が提供していないインフラを必要とする（レンダーハードウェアインターフェース、対話セッション、オプションの Runtime プラグインが登録するモジュラー機能クライアントなど） | 別の実行環境で動かす |
| `OptionalPluginDisabled` | 依存先のオプションプラグインを使えない。汎用コマンド以外では、そのプラグインへの対応が、このバイナリには一切コンパイルされていない — この UAIP バイナリがビルドされた時点のエンジンに、そのプラグインが存在しなかったことを意味する。汎用コマンド（[公式 Toolset を名前で実行する](commands.md#公式-toolset-を名前で実行する)）では、ツールが必要とするプラグインが無効か、導入されていない。`UnavailableDetailMessage` は `Required plugin is disabled: <プラグイン名>.` | 汎用コマンド以外: **「プラグインを有効化して再起動する」はここでは何も解決しません。** エディタビルドでは、そのプラグインを含むエンジンバージョン向けの UAIP ビルドが対処です（ソースビルドの場合は、そのエンジンにプラグインを追加してリビルドする）。パッケージ化ゲームでは、`.uproject` でプラグインを有効化し、再度パッケージ化します。Shipping のゲームには `.uproject` で有効にした統合だけが入ります。テストには Development のパッケージを使うか、UAIP をプロジェクトの `Plugins` フォルダーに置いてそこでプラグインを有効にしてください。UAIP をエンジンにインストールしていて（Fab 配布版など）Shipping 以外のゲームでこの値が出るのは、UAIP をビルドしたエンジンにそのプラグインが無かったためです。UAIP をプロジェクトの `Plugins` フォルダーへ移し、プロジェクトと一緒にコンパイルしてください。プラグインが単に無効なだけで存在はしている場合、この値にはなりません — その場合は代わりに（ヒント付きの）`CommandNotFound`、または Toolset ブリッジなら `ExecutionEnvironment` として現れます。上記の [Capability リファレンス](#capability-リファレンス) と `UAIP.Core.ListIntegrations` を参照。汎用コマンド: メッセージが示すプラグインを有効化して（導入されていなければ導入して）、エディタを再起動する |
| `EngineApiNotExported` | サポート対象のどのエンジンバージョンでもプラグインへエクスポートされないエンジン側 API に依存している | エンジンバージョンの変更やプラグインの切り替えでは解決しない — 別の経路（例: エディタスクリプティング経由で同じ効果に到達する Toolset ブリッジコマンド）を探す |
| `DelegationTargetMissing` | コマンドの委譲先である Toolset の関数を呼び出せない。Toolset ブリッジコマンドでは、サポート対象のどのエンジンバージョンもその関数を宣言しておらず、実装へ到達する手段がそもそも存在しない。汎用コマンド（[公式 Toolset を名前で実行する](commands.md#公式-toolset-を名前で実行する)）では、ツールは定義表にあるが、実行中のエディタに登録されていない。原因は区別しない（例: エンジンの任意コンテンツを入れていない） | ブリッジコマンド: これも解決しない — そのサーフェスを持つプラグイン自体はすでに有効になっている場合がある。同じ操作を行うネイティブコマンドがあれば、それを使う。汎用コマンド: ツールが必要とする任意コンテンツとプラグインが導入・有効化されているかを確かめ、エディタを再起動する |
| `SafetyPolicyDisabled` | 環境にもビルドにも欠けているものは無い — 既定で無効な SafetyPolicy フラグでゲートされており、そのフラグがこのプロセスでオフになっている | `Config/DefaultUAIP.ini` でそのフラグを設定して再起動する（`ErrorMessage` がフラグ名を名指しする）。`AllowCapabilityReload=True` の環境なら `UAIP.Core.ReloadCapabilities` で再起動なしに反映できる |

`EngineVersion` / `BuildConfiguration` / `ExecutionEnvironment` / `OptionalPluginDisabled` は、いずれも人間が変更できるものを指します。`EngineApiNotExported` と、Toolset ブリッジコマンドの `DelegationTargetMissing` はそうではありません — ini フラグ、Capability 付与、エンジンバージョン、プラグインの切り替えのいずれも解決しません。取れる手段は別の経路を探すことだけです。汎用コマンドの `DelegationTargetMissing` は、ツールが必要とするものを導入・有効化すれば解決する場合があります。`SafetyPolicyDisabled` だけは性質が異なり、**唯一 ini の問題である値**です。`Config/DefaultUAIP.ini` への `AllowedCapabilities` / `DeniedCapabilities` と同種の編集で解決する値はこれだけです。**その 1 件を除き、`UnavailableDetail` のどの値も `AllowedCapabilities` / `DeniedCapabilities` の編集では解決しません** — 上記の `CapabilityNotAvailable` や `PolicyViolation` と異なり、`UnavailableDetail` はそれ以外では Capability の話ではありません。

`Available: false` のコマンドを名前で呼び出すと失敗しますが、**返る ErrorCode は detail によって変わります**。環境・ビルドに関する 6 値（`EngineVersion` / `BuildConfiguration` / `ExecutionEnvironment` / `OptionalPluginDisabled` / `EngineApiNotExported` / `DelegationTargetMissing`）は `AbilityUnavailable`（HTTP 501「ここでは実行できない」）で失敗します。`SafetyPolicyDisabled` と `Unspecified` は `PolicyViolation`（HTTP 403）で失敗します — この 2 つだけが「設定を変えれば直る」に当てはまるためです。`ErrorMessage` にはいずれの場合も同じ情報が繰り返されます：`"Command '<name>' is not available (<UnavailableDetail>): <UnavailableDetailMessage>"` — `UnavailableDetail` が `Unspecified` の場合は、従来からの汎用的な文 `"... is not available in the current SafetyPolicy configuration."` になります。

具体例を 3 つ、いずれも [コマンドリファレンス](commands.md#unavailabledetail--handlerunavailable-の8つの詳細理由) から：`UAIP.Runtime.LiveLink.*` の全 14 コマンドは、このプロセスにモジュラー機能として `ILiveLinkClient` が登録されていない場合に `ExecutionEnvironment` を返す。`UAIP.Editor.AnimSequence.SelectAnimNotify`（UE 5.8 以降専用）は UE 5.7 で `EngineVersion` を返す。`UAIP.Core.ReloadCapabilities` は、`AllowCapabilityReload` が既定の `False` のままのとき、設定すべき ini キー名を含む `SafetyPolicyDisabled` を返す。

---

## エラーの診断

| エラーコード | 診断 | 対処 |
|---|---|---|
| `CapabilityNotAvailable` | プロセスに Capability がない | `ErrorMessage` の Capability 名を `AllowedCapabilities` に追加して再起動（または `ReloadCapabilities`） |
| `CapabilityNotAvailable`（`ErrorMessage` に役割名が入る） | セッションの役割がこの Capability を拒否している（Layer 1.5） | 有効化すべき設定はない — 別の役割のセッションから操作するか、運用者にその役割の `DeniedCapabilities` を変更して再起動してもらう |
| `PolicyViolation: ... denied by SafetyPolicy` | SafetyPolicy の ini フラグで拒否されている | `[UAIP.SafetyPolicy]` の対応するフラグを `True` にして再起動 |
| `PolicyViolation: Capability '<name>' is denied by SafetyPolicy`（または `Capability is denied by SafetyPolicy: <name>`） | その Capability が `DeniedCapabilities` に書かれている（拒否はあらゆる付与とロールに優先する） | `[UAIP.SafetyPolicy]` の `DeniedCapabilities` から該当行を削除して再起動。ロールの変更や `AllowedCapabilities` の追記では解除されない |
| `PolicyViolation: Scenario execution is not enabled` | シナリオルートのオプトイン不足 | `config.json` に `"enable_scenario": true` を追加 |
| `PolicyViolation: Command is denied` | コマンドが `DeniedCommands` に入っている | ini から該当エントリを削除して再起動 |
| `PolicyViolation: ... is not available (<UnavailableDetail>): ...` | `UnavailableDetail` で絞り込まれた `HandlerUnavailable` 拒否（上記参照） | 詳細による：`EngineVersion` / `BuildConfiguration` / `ExecutionEnvironment` / `OptionalPluginDisabled` は変更できるものを指す。`EngineApiNotExported` と、ブリッジコマンドの `DelegationTargetMissing` はそうではなく、別の経路を探す。汎用コマンドの `DelegationTargetMissing` は、ツールが必要とする任意コンテンツとプラグインを確かめる |
| 🧩 コマンドで `CommandNotFound` | オプションプラグインが無効、このエンジンバージョンに存在しない、または（状態が `CompiledOut` の場合）ビルド時に有効と判定されなかった・エンジンバージョンが古いためこのバイナリに組み込まれていない | `ErrorMessage` を読む — 統合名・状態・具体的な対処が書かれている。多くの場合はプラグインを有効化してエディタを再起動するだけでよい。このエンジンバージョンにそもそもプラグインが無い場合は、どの設定でも解決しない。`UAIP.Core.ListIntegrations` ですべての統合の状態を一度に確認できる |

---

## その他の ini 設定

このページが全体を扱うのは `[UAIP.SafetyPolicy]` だけです。`[UAIP.SaveGame]` は、関係する Capability とあわせて [Runtime SaveGame スロット](#runtime-savegame-スロット) で説明しています。それ以外の ini セクション（`[UAIP.Session]`、`[UAIP.ArtifactGC]`、`[UAIP.CommandNotification]`、`[UAIP.PythonExtension]`）、`-uaip-*` 系の CLI 起動フラグ、MCP Bridge `config.json` は [設定リファレンス](config.md) を参照してください。
