**[English](../en/architecture.md)** | [概要に戻る](overview.md)

# アーキテクチャ

このページでは UAIP の内部構造を解説します。UAIP を使うだけであれば [クイックスタート](quickstart.md) と [コマンドリファレンス](commands.md) で十分です。本ページは、ツールプログラマー・プラグインを拡張する人・レビュアー向けの内容になっています。

---

## 1. レイヤー構成

```mermaid
flowchart TB
    subgraph Clients["外部クライアント"]
        direction LR
        AI["AI クライアント<br/>Claude Code / Codex / Cursor / …"]
        Tool["カスタムツール / CI"]
    end

    subgraph Transports["Transport レイヤー"]
        direction LR
        MCP["MCP Bridge<br/>(uaip-mcp-bridge.exe)"]
        HTTP["HTTP<br/>:8765 / :8767"]
        WS["WebSocket<br/>:8766 / :8768"]
        CLI["CLI<br/>-uaip-request / stdin-stream"]
    end

    subgraph Core["Core レイヤー (UAIPCore)"]
        direction LR
        Auth["Auth + Session"]
        Dispatcher["CommandDispatcher"]
        Policy["FSafetyPolicy +<br/>FCapabilitySet"]
        Registry["CommandRegistry"]
        Artifacts["ArtifactManager"]
    end

    subgraph Domains["Domain レイヤー"]
        direction LR
        EditorDom["UAIPEditor*<br/>Workspace / Observation /<br/>Assets / Blueprint / …"]
        RuntimeDom["UAIPRuntime*<br/>PIE / Observation /<br/>Input / GAS / …"]
        Scenario["UAIPScenario"]
    end

    subgraph UE["Unreal Engine"]
        direction LR
        EngineEd["UnrealEd / Slate /<br/>AssetTools / Sequencer / …"]
        EngineRt["UWorld / GameInstance /<br/>Subsystem / Input / …"]
    end

    AI --> MCP
    Tool --> HTTP
    Tool --> WS
    Tool --> CLI
    MCP --> HTTP

    HTTP --> Auth
    WS --> Auth
    CLI --> Auth

    Auth --> Dispatcher
    Dispatcher --> Policy
    Policy --> Registry
    Registry --> EditorDom
    Registry --> RuntimeDom
    Registry --> Scenario
    Scenario -.->|"step ごとに<br/>再ディスパッチ"| Dispatcher

    EditorDom --> EngineEd
    RuntimeDom --> EngineRt
    EditorDom -.->|書き込み| Artifacts
    RuntimeDom -.->|書き込み| Artifacts
```

大原則として、**依存方向は下位レイヤーへの一方向のみ** です。Transport レイヤーは Domain ハンドラをインポートしませんし、Domain ハンドラも Transport をインポートしません。Core が両者の中間に立っています。

---

## 2. モジュールマップ

| レイヤー | モジュール | 役割 |
|---|---|---|
| **Core** | `UAIPCore` | セッション・Capability・Policy・コマンドレジストリ・Artifact マネージャ。全構成でロード |
| **Shared** | `UAIPEditorShared`, `UAIPRuntimeShared`, `UAIPExecutionShared`, `UAIPArtifacts`, `UAIPWatchdogSupport` | ドメイン横断のユーティリティ — コマンドは直接持たない |
| **Transports** | `UAIPTransportHTTP`, `UAIPTransportWS`, `UAIPTransportCLI` | 各 transport リスナー（MCP はエディタ外部の 単体の Bridge 実行ファイル） |
| **Editor ドメイン** | `UAIPEditor*`（Workspace, Observation, Execution, UIAutomation, Assets, Level, Property, Blueprint, UMG, Material, GameplayTags, GameFeatures, Niagara, Physics, Dataflow, Skeleton, DataTable, AnimBlueprint, SoundCue, BehaviorTree, MetaSound, EQS, Sequencer, StateTree, Curve, PCG, WorldConditions, Conversation, ControlRig, EnhancedInput, GAS, Foliage, WorldPartition, MVVM, Sound, ChaosClothAsset, DataRegistry, EngineManagement, Sandbox, Debugger, PythonExtension） | エディタ側意味的コマンド。`EditorNoCommandlet` フェーズでロード |
| **Runtime ドメイン** | `UAIPRuntimePIE`, `UAIPRuntimeObservation`, `UAIPRuntimeExecution`, `UAIPRuntimeAssertion`, `UAIPRuntimeWorld`, `UAIPRuntimeGAS`, `UAIPRuntimeInput`, `UAIPRuntimeNiagara`, `UAIPRuntimeEngineManagement` | Runtime / PIE 側コマンド。一部は Gauntlet 用にパッケージビルドへ opt-in 可能 |
| **Scenario** | `UAIPScenario` | シナリオルート — `uaip_execute` と独立だが `CommandDispatcher` を再利用 |

登録済みコマンドの完全な数は [コマンドリファレンス](commands.md) を参照。

---

## 3. 依存方向

```mermaid
flowchart LR
    A[Transport] -.->|"CommandRequest 送信"| B[Core]
    B -->|"ディスパッチ"| C[Domain handler]
    C -->|"使用"| D[UE Engine API]
    C -.->|"書き込み"| E[ArtifactManager]
    E -.->|"id / path"| B
    B -.->|"CommandResponse"| A
```

- Transport が Domain を直接呼ぶことはありません
- Domain どうしも互いをインポートしません（例：`UAIPEditorBlueprint` は `UAIPEditorMaterial` に依存しません）
- ドメイン横断で必要な処理は `UAIPEditorShared` / `UAIPRuntimeShared` を経由します
- `UAIPScenario` は `uaip_execute` と並列のルートです。各ステップは Domain を直接叩かず、いったん `CommandDispatcher` を経由して再ディスパッチされます

循環依存は禁止されています。UE の `.Build.cs` システムが強制するため、循環を作ろうとするとそもそもコンパイルが通りません。

---

## 4. コマンドディスパッチシーケンス

```mermaid
sequenceDiagram
    autonumber
    participant Cli as AI クライアント
    participant Br as MCP Bridge<br/>(or HTTP/WS/CLI)
    participant Tr as Transport
    participant Au as Auth + Session
    participant Di as CommandDispatcher
    participant Po as Capability + SafetyPolicy
    participant Re as Registry
    participant Hd as Domain handler
    participant Ar as ArtifactManager

    Cli->>Br: uaip_execute(...)
    Br->>Tr: POST /uaip/commands
    Tr->>Au: トークン検証、SessionId 確認
    Au-->>Tr: ok（Session ロード済み）
    Tr->>Di: DispatchAsync(request)
    Di->>Po: IsCommandAllowed(name, session)
    alt 拒否
        Po-->>Di: CapabilityNotAvailable / PolicyViolation
        Di-->>Tr: エラーレスポンス
        Tr-->>Cli: ErrorCode + ErrorMessage
    else 許可
        Di->>Re: ResolveHandler(name)
        Re-->>Di: handler
        Di->>Hd: Execute(params)
        Hd->>Ar: WriteArtifact(...)
        Ar-->>Hd: ArtifactId
        Hd-->>Di: CommandResponse(Data, Artifacts)
        Di-->>Tr: CommandResponse
        Tr-->>Cli: Success + Data + Artifacts
    end
```

**デフォルトではすべてゲームスレッド上で実行されます**。長時間の処理が必要なハンドラは自身を非同期としてマークし、完了時にゲームスレッドへポストバックしてからコールバックを呼ぶ仕組みになっています。

---

## 5. 認可決定フロー

```mermaid
flowchart TB
    Start([CommandRequest 受信])
    A{コマンドが<br/>SafetyPolicy.DeniedCommands に含まれる?}
    B{セッションに必要 Capability が<br/>含まれる?}
    C{必要 Capability が<br/>DeniedCapabilities に含まれる?}
    D{必要 SafetyPolicy<br/>フラグが有効?}
    E([実行])
    F1([PolicyViolation:<br/>コマンドブロック])
    F2([CapabilityNotAvailable])
    F3([PolicyViolation:<br/>Capability 拒否])
    F4([PolicyViolation:<br/>ポリシーフラグ OFF])

    Start --> A
    A -- はい --> F1
    A -- いいえ --> B
    B -- いいえ --> F2
    B -- はい --> C
    C -- はい --> F3
    C -- いいえ --> D
    D -- いいえ --> F4
    D -- はい --> E
```

ゲートが 2 種類（Capability と SafetyPolicy）、結果コードが 3 種類（`CapabilityNotAvailable`・`PolicyViolation`・`Success`）あります。`ErrorMessage` には該当する Capability 名やフラグ名が常に含まれているので、AI もユーザーも推測なしに対処できます。詳細は [Safety & Capabilities](safety.md) を参照してください。

---

## 6. セッションライフサイクル

```mermaid
stateDiagram-v2
    [*] --> Spawning: クライアントが新規 SessionId で<br/>最初のリクエスト送信
    Spawning --> Active: Session レコード作成
    Active --> Active: 後続コマンドが<br/>セッション状態を共有
    Active --> GC: EndSession または TTL 切れ
    GC --> [*]: artifact が GC 対象に
```

セッションは次のものを所有する単位です：
- コマンドログ（永続化される。`MaxCommandLogEntries` の上限を受ける）
- セッション内のコマンド間で共有されるキーバリューのコンテキスト
- 役割を運ぶリクエストが解決した後の、束縛済み役割名（未束縛なら空 — 詳細は [Safety & Capabilities → 役割](safety.md#役割layer-15)）
- `SessionId` を単位とする Artifact のサブフォルダ（`Saved/UAIP/<SessionId>/`）

セッションは自身の Capability セットをキャッシュとして持ち**ません**。dispatch と discovery が使う実効セットはその都度計算されます — プロセス全体の集合（Layer 1）を、束縛済みの役割があればその役割で狭めたもの（Layer 1.5）です。そのため `ReloadCapabilities` の呼び出しや新規の役割束縛は、セッション側の何かを無効化する必要なく即座に反映されます。同様に、シナリオ送信などのルートに対するレート制限もプロセス全体のゲートであり（エディタ全体で同時に走れるシナリオは 1 本のみ）、セッションごとのカウンタではありません。

匿名セッション（`SessionId` を指定しない場合）には ID が自動付与されます（MCP トランスポートなら `MCP-Anonymous-<guid>`）。単発の呼び出しには便利ですが、タスクごとにセッションを分けたほうが Artifact を後から探しやすくなります。なお、後から照会するための識別子を返すコマンドは匿名セッションを拒否します。匿名セッションは呼び出しごとに別物が作られるため、返した識別子を二度と照会できなくなるからです（アセット監査のジョブ系コマンドとトレース解析系コマンドは、いずれも `SessionId` の明示指定が必須です）。

---

## 7. Artifact ライフサイクル

出力を生成するコマンド（キャプチャ・ダンプ・ログ・レポート）は、1 つ以上の **Artifact** を `Saved/UAIP/<SessionId>/` に書き出し、レスポンスには Artifact ID を返します。クライアントは ID を介して内容を取得する仕組みで、どのトランスポートからアクセスしても同じ取り扱いに統一できます。コマンドのレスポンスには各 Artifact の `FilePath`（エディタの保存先ディレクトリ内のパス）も含まれますが、これは参考情報です。リモートのクライアントからは届かないため、そのパスを読まずに ID で取得してください。シナリオのステップ結果には ID だけが含まれます。

成功した応答は、結果を `Result` か Artifact の少なくとも一方に持ち、Artifact は本体が大きい結果を運ぶ補助です。失敗した応答にも、理由や証拠の Artifact が付くことがあります。コマンドが保存を必須にしていない Artifact を保存できなかったときは、成功のまま `Result.ArtifactsNotSaved`（`Reason` の配列）で理由が分かります。

ディスクレイアウト・インライン埋め込みとフェッチの判定・型ごとのポリシーといった詳細は [Artifacts](artifacts.md) を参照してください。

---

## 8. エディタライフサイクル（Bridge が管理）

```mermaid
sequenceDiagram
    participant Cli as AI クライアント
    participant Br as MCP Bridge
    participant Ed as UE Editor

    Cli->>Br: 最初の uaip_execute(...)（stdio）
    alt エディタ未起動
        Br->>Ed: エディタを子プロセスとして起動
        Br->>Br: ローカルホスト HTTP の準備完了を待機
    end
    Br->>Ed: HTTP /mcp（127.0.0.1）でリクエスト転送
    Ed-->>Br: HTTP レスポンス
    Br-->>Cli: stdio でレスポンス返却

    Note over Br,Ed: Bridge は呼び出し間でエディタを生存維持

    alt エディタクラッシュ / ハング
        Br->>Br: 検出（crashmarker / 接続断 / 30秒無応答）
        Br->>Ed: 再起動（60秒に最大3回）
    end
```

AI クライアントと Bridge の間は MCP の stdio、Bridge と UE Editor の間は **ローカルホスト HTTP** で通信します。

エディタプロセスのライフサイクルは Bridge 側が管理するため、クライアント側で気にする必要はありません。AI クライアントは **`taskkill` や `Stop-Process` を使ってはいけません** — 他プロジェクトのエディタまで巻き添えで落ちてしまいます。代わりに `UAIP.Workspace.RestartEditor` を使ってください。詳細は [トラブルシューティング → MCP が固まっている](troubleshooting.md#mcp-が固まったように見える--エディタを-kill-するべき) を参照してください。

---

## 9. 拡張ポイント

UAIP は、本体をフォークしなくてもプロジェクト独自のコマンドを追加できるよう、いくつかの拡張フックを公開しています。なかでもカスタムコマンドの追加は次の 2 つの組み合わせが基本です：

- **`ICommandProvider`** — プロバイダ（コマンドグループ）の単位。モジュール起動時にプロバイダを `CommandRegistry` に登録すると、自分の名前空間配下にコマンドを公開できます。提供する名前・必要 Capability・IsReadOnly などのメタ情報もここで宣言します。
- **`ICommandHandler`** — 個々のコマンドの実装単位。`Execute(Params)` 内でビジネスロジックを書き、結果を `CommandResponse` として返します。ハンドラは登録したプロバイダ経由でディスパッチャから呼ばれます。

この組み合わせを使えば、AI 側の呼び出し方法（`uaip_execute`・スキーマ取得・Capability 判定・Artifact 返却など）は標準コマンドとまったく同じ形式で公開できます。プロジェクト独自のアセットや社内ツールを AI から扱えるようにする際は、まずこの 2 つを実装するところから始めるのが定番です。

**機微な値を記録に残さない。** ハンドラは、呼び出し元には返しつつ UAIP の記録（完了通知・監査記録・ログ）には渡さない値を指定できます。`GetSensitiveParamKeys()` はパラメータのトップレベルの名前を、`GetSensitiveResponseDataPaths()` は応答の `Data` の中の位置を、`[]` が「配列の全要素」を表すドット区切りのパスで返します（`Token`、`Items[].Secret`）。どちらも固定の一覧を返してください。書き方と規則は [機微な値と伏せる場所](commands.md#機微な値と伏せる場所) を参照してください。

**拡張で値を書き込むとき。** 書き込む値のすべてについて、パラメータのスキーマをたどる固定のパスを `GetConditionallySensitiveParamPaths()` に宣言してください。`Modifiers[].Params` などの入れ子も含めます。常に伏せるトップレベルの引数には `GetSensitiveParamKeys()` を使います。トップレベルに真偽値の `AllowMaskPlaceholderValue` があってどちらの宣言もない場合は、登録時に警告が出ます。UAIP は記録の引数すべてと、結果とエラー文を伏せます。条件付きのパスの宣言に誤りがあっても同じです。呼び出しごとの判定で宣言にないパスを返すと、その呼び出しは拒否されます。

秘密でないと確認した値を記録に残すには、`UAIPRuntimeShared` の `FWriteSecrecyVerdict` を使います。判定ごとに `Add()` を呼び、送られた値をすべて調べた時点で `MarkAllSentValuesJudged()` を呼び、応答に `ApplyTo()` を適用します。判定が 1 件以上あり、すべて `NotSecret` の場合にだけ値が残ります。拡張自身のログや artifact には、値や値を引用しうる文を出さないでください。`AllowMaskPlaceholderValue` を使わない場合や値と関係ない引数だけを宣言した場合など、UAIP が宣言漏れを検出できないことがあります。

> ⚠️ **破壊的変更 — `GetSensitiveResponseDataKeys()` は `GetSensitiveResponseDataPaths()` に改名されました**（[変更履歴](changelog.md) を参照）。override の関数名を変え、返す値はそのままで構いません（トップレベルの項目名はそのまま正しいパスです）。**`override` を付けずに旧名 `GetSensitiveResponseDataKeys()` のまま残した関数は、エラーにならずにコンパイルされることがあり、その場合は呼ばれなくなって、宣言していたものが伏せられなくなります。** 旧名をコンパイラに報告させるため、すべての override に `override` を付けてください。

**コマンドが必要とする安全フラグの宣言。** `ICommandHandler` には、このための仮想関数が 2 つあります。既定ではフラグを要求せず、引数による要件の変化もありません。どちらも override しないハンドラーはそのまま動作しますが、安全フラグの判定が必要なコマンドは明示的に宣言しないと UAIP 側で評価されません。

- `GetRequiredSafetyFlags()` は、すべての呼び出しで必要なフラグ（`ESafetyPolicyFlag`。`DisableSave` や `AllowLogDump` など ini のキーと同じ名前）を返します。UAIP は `IsAvailable()` と `Execute()` を呼ぶ前に判定するため、同じフラグを `Execute()` 内で再確認しないでください。既定は空の配列です。
- `GetRequirementsResolver()` は、引数に応じて要件が変わるコマンド向けの `ICommandRequirementsResolver` を返します。既定は `nullptr` です。

`IsAvailable()` は引き続き存在し、宣言したフラグの後で評価されます。

**引数に応じて変わる要件。** `ICommandRequirementsResolver` には、追加しうる Capability とフラグを宣言する `GetConditionalRequirements()` と、1 回の呼び出しに対する要件を返す `Resolve(Params, DeclaredRequirements)` があります。固定の宣言が最小要件となるため、Resolver は要件を追加するだけです。実装時は次の規則を守ってください。

- 引数だけで判定してください。設定・アセット・エディタの状態は読まないでください。エディタが高負荷の状況でも呼ばれうるため、軽量に保ってください。
- 行いうる操作はすべて宣言してください。追加できるのは `GetConditionalRequirements()` に載せた Capability とフラグだけで、Capability は登録済みの名前のみを使います。拒否を返す場合は `bMayRefuse` が必要です。読み取り専用やプレイ中の制限を緩めるには、`bMayRelaxReadOnly` や `bMayRelaxPlaySession` が必要です。
- 読み取り専用と宣言したコマンドは、書き込み扱いになる結果や常に拒否する結果を返してはなりません。
- 要件を決める引数だけを確認し、その他の不正はスキーマ検証とハンドラーに任せてください。要件を決める引数が不正な場合は `InvalidParams` になります。
- 引数の値をログに出力しないでください。

`DescribeCommand` は、[コマンドリファレンス](commands.md#引数しだいで変わる要件)のとおり、この宣言を下限として返します。

独自の Capability：

- コマンドに挙げるだけでなく、`FCapabilityRegistry` に既定と一緒に登録してください。
- 改名するときは、新しい名前を `RegisterWithAliases(Name, DefaultPolicy, Aliases[, OwnerId])` で登録します。旧い名前は運用者の設定で引き続き効きます。
- 2.0.0 では組み込みの Capability と、その C++ の定数を改名しました。[更新履歴](changelog.md#uaip-plugin-200--未リリース)の開発者向けの項目と、[名前の一覧](safety.md#200-で改名した-capability)を参照してください。

その他の拡張フック：

- **Python `@uaip_command`** — Python の関数を UAIP のコマンドとして登録できます（`PythonScriptPlugin` と `PythonExtensionLoad` Capability が必要）

プロジェクト固有の拡張は、UAIP のソースツリーに入れず、**別プラグインまたは別モジュール** として作成してください。UAIP をアップデートしたときに `git pull` がきれいに通るようにするためです。

---

## 10. 次に読む

| 目的 | 移動先 |
|---|---|
| 新規コマンドを実装したい | [コマンドリファレンス](commands.md)（命名規則）+ 該当 `UAIPEditor*` モジュールの既存ハンドラソース |
| 認可機構を深く理解したい | [Safety & Capabilities](safety.md)、[セキュリティ](security.md) |
| シナリオ内部を理解したい | [シナリオ実行](scenario.md) |
| Artifact のストレージ / 取得を理解したい | [Artifacts](artifacts.md) |
| 用語を調べたい | [用語集](glossary.md) |
