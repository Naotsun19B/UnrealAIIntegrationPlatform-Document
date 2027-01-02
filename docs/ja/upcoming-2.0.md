**[English](../en/upcoming-2.0.md)** | [概要に戻る](overview.md)

# 2.0.0 で変わること

> **Status: 事前の告知です。** このページに書いてあることで、1.x での呼び出しが変わるものはありません。
> 最終更新: 2027-01-02（末尾の「更新履歴」を参照）

## このページについて

このページは、1.x を使っている間に、すでに使っている呼び出しや設定が 2.0.0 でどう変わるかをお知らせします。各項目に、1.3.0 での**現在**の姿、**2.0.0** での姿、そして**移行**のためにすることを書いています。

- **これは全件の一覧ではありません。** バージョンや仕様がまだ決まっていない変更があり、決まり次第ここに足します。2.0.0 の changelog が最終の一覧です。
- 1.3.0 の changelog とこのページが食い違うときは、このページのほうが新しい内容です。
- 2.0.0 に向けて実装済みの変更は、[`next` の changelog](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-Document/blob/next/docs/ja/changelog.md) にも載ります。そちらは実装した形、このページは予定の形です。
- 1.x の MINOR リリースは予定していません。ここに書いた新しいキー・パラメータ・コマンド・設定は、項目に断りがない限り 2.0.0 で入ります。
- **⚠️ 破壊的変更** は、1.3.0 で動いている呼び出し（1.3.0 で追加したコマンドを含む）の成否・`ErrorCode`・返すキーが変わることを表す印です。コマンドの削除や、付与していたかもしれない Capability の廃止にも使います。1.3.0 の changelog は 1.2.0 を基準に印を付けたので、同じ項目でも印が違うことがあります。印のない項目でも、改名・非推奨・スイッチの削除など、書き換えが要るものがあります。旧い形を受け付け続けるかどうかは、各項目の「移行」に書いています。
- 2.0.0 で削除するコマンドは、`Experimental` の旧 `Toolset.*` ブリッジだけです。ほかの `Experimental` のコマンドを削除するときは、その前にここへ載せます（[Deprecation 方針](changelog.md#deprecation-方針基本削除しない)を参照）。
- 2.0.0 の公開時に移行ガイドを別に公開し、このページは記録として残します。

## 今のうちにできる準備

ここに書いたことは、すべて 1.3.0 で今すぐ使えます。

- `Toolset.*` コマンドではなく `UAIP.*` コマンドを呼んでください。エンジンのバージョンに依存しません。
- コンパイルの手順があるアセットへ書き込んだあとは、書き込みがコンパイルするのを当てにせず、コンパイルのコマンド（例: `CompileBlueprint`）を自分で呼んでください。アセットを作るコマンドのあとは、`SaveAsset` を自分で呼んでください。
- 開いているモーダルダイアログによる拒否が返ってきたときは、`RejectReason: ModalActive` を読んでください。変わる `ErrorCode` には頼らないでください。
- すでに `IsMasked` と `MaskedFields` を返している応答では、それを読んでください。すでに `Result.Reason` を返している応答では、それを読んでください。まだ返していない応答には、2.0.0 で加わります。
- `GET /uaip/artifacts/:id` に `SessionId` を渡し、`OpenAsset` と `NormalizeEditorLayout` の成果物では `ActiveTabId` ではなく `ActiveAssetPath` を読んでください。2.0.0 の動作を試すには、エディタを `-uaip-require-artifact-session-id` と `-uaip-active-tab-id-as-layout-id` で起動します。どちらのスイッチも 2.0.0 で削除します。
- 後で結果を照会する HTTP コマンドでは、最初から `build-review` などの通常名を `SessionId` に指定してください。
- 「UAIP が入力を確かめられないツールは、既定で拒否します」の表にある `Toolset.*` コマンドを使っているなら、同じ表の `UAIP.*` コマンドに移ってください。「2.0.0 で追加」と書いたもの以外は 1.3.0 で使え、新しい設定も要りません。

## Toolset の入口

### ⚠️ 破壊的変更: 旧 `Toolset.*` ブリッジの名前を廃止します
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** 421 件の `Toolset.*` コマンドが、公式 Toolset のツールを呼びます。`Experimental` で、ドキュメントどおりに動きます。
- **2.0.0:** 削除の対象は旧ブリッジ 421 件です。`Toolset.` 接頭辞は残ります。移行中は旧名と新名を併用できます。撤去後は旧名の別名を残さず、案内なしの `CommandNotFound` を返します。新しい入口は UE 5.8・5.9 の Pro で使えます。 旧名と移行先の対応表は公開文書と 2.0.0 の変更履歴に掲載する予定です。Experimental コマンドの削除については [Deprecation 方針](changelog.md#deprecation-方針基本削除しない)を参照してください。
- **移行:** 対応する `UAIP.*` コマンドがあるものはそれを使ってください。ないものは、2.0.0 へ移るときに下の入口へ移してください。

### 定義表にないツールは、既定で拒否されます
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** 汎用の入口はまだないので、これは 2.0.0 からの話です。
- **2.0.0:** 表外のツールは `PolicyViolation` と `Reason: ToolNotInDefinitionTable` を返します。`AllowUnlistedToolsetTools=True` は組み込みだけが対象です。外部ツールには個別許可とホストによる接続元の証明が必要で、標準 MCP クライアント単体では証明できません。登録元が変わるか確認できなくなると再起動まで失効します。
- **移行:** 各ツールを確認し、`[UAIP.SafetyPolicy]` に `+AllowedUnlistedToolsetTools=<Toolset>/<Tool>[:Read|Write|Execute]` を追加して再起動します。段を省くと Execute です。UAIP が調べていないツールと、外部の MCP サーバー・プロジェクト・別のプラグインのすべてのツールには、`AllowedUncheckedTextToolsetTools` の行も必要です（「UAIP が入力を確かめられないツールは、既定で拒否します」を参照）。

### Toolset へのアクセスは 3 つの Capability で付与します（2.0.0 で追加）
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `UAIP.*` コマンドの Capability が、`Toolset.*` コマンドにも適用されます。
- **2.0.0:** `ToolsetRead` と `ToolsetEdit` は既定で許可され、コードを実行するツール向けの `ToolsetExecute` は `DefaultDenied` なので、付与が必要です。`UAIP.*` コマンドと同じことをするツールには、そのコマンドと同じ Capability が要ります。
- **移行:** コードを実行するツールを呼ぶなら、2.0.0 へ移るときに `ToolsetExecute` を付与してください。そのうち一部のツールには、`AllowedUncheckedTextToolsetTools` の行も必要です（「UAIP が入力を確かめられないツールは、既定で拒否します」を参照）。

### 公式ツールを名前で検索して実行します
- **現在:** 公式 Toolset のツールは、それぞれ専用の `Toolset.*` コマンドとして呼びます。
- **2.0.0:** `UAIP.Core.ListCommands` と `UAIP.Core.DescribeCommand` で `Toolset.<Toolset>.<Tool>` を調べます。衝突時は `Candidates` の識別子付きの名前を使います。命名規則、`Params.Arguments`、UAIP の補助引数、`Result.Toolset`、`Result.Tool`、`Result.Result`、拒否コードと `Reason` は Stable です。上流の名前・引数・戻り値の型はエンジンの版で変わります。
- **移行:** 上流の入れ子を保ち、引数なしなら `Params` に `{"Arguments":{}}` を渡します。実行前に要求を確認してください。Live Coding には `ToolsetExecute` と `AllowedUncheckedTextToolsetTools` の行も必要です。ほかにもこの行が要るツールがあります（次の項目を参照）。5.8 の `read_graph_dsl` は PIE 中に使えません。5.9 新設の Blueprint DSL 7 件は表外です。

### ⚠️ 破壊的変更: UAIP が入力を確かめられないツールは、既定で拒否します
- **現在:** 下の表の `Toolset.*` コマンド（同じ行の 2 つ目の名前）は、それぞれが要求する Capability で実行できます。表のほかのツールには、1.3.0 にコマンドがありません。
- **2.0.0:** 引数の外から取り込む文字列を、UAIP が実行前に確かめられないツールがあります。そうしたツールは既定で拒否し、`PolicyViolation` と `Result.Reason: ToolTextIntakeUnchecked` を返して、メッセージに追加する行を示します。`Toolset.Editor.PCG.DrawSpline` だけは例外で、呼び出しは成功して `InteractionId` を返し、その対話がすぐに `Failed` になります。追加する行は対話の `Reason` に示します。対象は、下の表の公式ツール、UAIP が調べていないツール（エンジンの更新で増えた公式ツールなど）、外部の MCP サーバー・プロジェクト・別のプラグインのすべてのツールです。`[UAIP.SafetyPolicy]` に追加する設定 `AllowedUncheckedTextToolsetTools` で、1 行に 1 つずつツールを許します。この設定は起動時にだけ読み、すべてのツールをまとめて許す指定はなく、ほかの条件の代わりにもなりません。Capability、レベル（`AllowedUnlistedToolsetTools` を含む）、安全フラグ、プレイ中の制限はそのまま必要です。
- **移行:** 使っているツールごとに、表の native コマンドに移るか（この設定は要りません。そのコマンドの要件は適用されます）、2.0.0 へ移るときに `Config/DefaultUAIP.ini` に下の行を追加してエディタを再起動します。値は、表の 1 つ目の名前から先頭の `Toolset.` を除き、最後の `.` を `/` に置き換えたものです。`AllowedUnlistedToolsetTools` で許すこの種のツールにも、この行が要ります。UE 5.7 には公式ツールがないので、影響はありません。

```ini
[UAIP.SafetyPolicy]
+AllowedUncheckedTextToolsetTools=LiveCodingToolset.LiveCodingToolset/CompileLiveCoding
```

次の表は、`AllowedUnlistedToolsetTools` なしで使えて、この行が必要な公式ツールです。UE 5.8 で 13 件、UE 5.9 で 27 件です。同じ行の 1 つ目の名前は 2.0.0 で追加する呼び出し名で、2 つ目の名前は同じツールの 1.3.0 のコマンドです。

| 呼び出し名 | UE | 代わりの native |
|---|---|---|
| `Toolset.FabToolset.FabToolset.InstallFabListing` | 5.8、5.9 | `UAIP.Editor.Fab.InstallPlugin`（2.0.0 で追加。一部のみ） |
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

### `refPath` は自分で書きます
- **現在:** Niagara・PCG・Control Rig・Sequencer Control Rig のブリッジが、オブジェクトの引数を代わりに包みます。
- **2.0.0:** 包む処理はなくなります。`Arguments` に `{"refPath": ...}` を自分で書きます。
- **移行:** 新しい入口を呼ぶときは、オブジェクトの引数を `{"refPath": ...}` で渡してください。

## 1.3.0 で追加したコマンド

### ⚠️ 破壊的変更: 1.3.0 で追加した 125 件のコマンドは、名前・キー・エラーコード・応答の形が変わります
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** 1.3.0 のドキュメントに書いたとおりに動きます。
- **2.0.0:** 古いコマンドと同じ共通の規則にそろえます。以下のセクションの変更も含みます。コマンドごとの変更は、2.0.0 の changelog に載せます。
- **移行:** 名前・キー・応答の形は暫定のものとして扱ってください。2.0.0 の一覧を読む前に、応答の正確な形に長く使う道具を組まないでください。

### ⚠️ 破壊的変更: `PasswordState` は `IsMasked` と `MaskedFields` に置き換わります
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `DumpGameViewportWidgets` は成果物に `Text.PasswordState` を返し、`TypeGameViewportText` の拒否は `Data.PasswordState` を返します。
- **2.0.0:** どちらのコマンドも、マスクした欄を `IsMasked` と `MaskedFields` で示し、`PasswordState` は削除します。
- **移行:** すでに応答に `IsMasked` と `MaskedFields` が付いているところでは、それを読んでください。

### ⚠️ 破壊的変更: 要素の `UnavailableReason` は `Reason` になります
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `DumpStateTreeInstanceData` は `Blocks[]` の各要素に、CommonUI の `GetInputState` と `GetActionDisplayNames` は `Players[]` の各要素に、それぞれ独自の語彙を持つ `UnavailableReason` を返します。
- **2.0.0:** 各要素が代わりに `Reason` を持ちます。
- **移行:** 2.0.0 へ移るときに、要素の `Reason` を読んでください。

### ⚠️ 破壊的変更: `DumpGameViewportWidgetTexts` は、2 つの許可がそろっただけではパスワード欄のテキストを返さなくなります
- **現在:** Capability `RuntimeWidgetPasswordTextRead` を付与し、`AllowRuntimePasswordFieldRead` をオンにすると、応答にパスワード欄のテキストが入ります。
- **2.0.0:** コマンドに新しいパラメータ（既定は `false`）を足し、それを指定しないとテキストを受け取れません。2 つの許可だけに頼っていた呼び出しは、マスクされた値を受け取ります。
- **移行:** パスワード欄を意図して読んでいるなら、2.0.0 へ移るときに新しいパラメータを渡してください。

## コマンド名とパラメータのキー

### コマンド名とパラメータのキーは共通の規則にそろえ、旧い名前も受け付け続けます
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** ドメインごとに名前が違います。例: 結果の件数の上限は `MaxEntries`・`Limit`・`MaxCount` のいずれか、ページングの開始は `StartIndex`、主のアセットは `<Type>Path` で渡します。
- **2.0.0:** 対象の種類ごとに動詞を 1 つにし、キーの名前をそろえます。`MaxResults`、`Offset` / `NextOffset`、`AssetPath`、`b` の接頭辞を付けない真偽値のキーです。旧いコマンド名で呼ぶと `DeprecationWarning` が付き、旧いパラメータのキーで呼ぶと成功の応答に `DeprecatedParams` が付きます。旧い名前を受け付けなくなる時期はまだ決まっていません。改名の一覧とともに告知します。
- **移行:** 呼び出しを動かし続けるためにすることはありません。更新すべき呼び出しを見つけるには、`DeprecationWarning` と `DeprecatedParams` を見てください。1.3.0 では、`RequestBehaviorTreeAutoArrange` がすでに `ArrangeBehaviorTreeGraph` への移行を促す非推奨になっています。

### ⚠️ 破壊的変更: `DeniedCommands` に書いた名前は、改名したコマンドの旧い名前と新しい名前の両方を禁止します
- **現在:** `DeniedCommands` は、書いた名前だけを禁止します。非推奨の `UAIP.Runtime.World.GetConsoleVariable` と `UAIP.Runtime.World.SearchConsoleVariables` は、`UAIP.Runtime.Engine.CVar.GetConsoleVariable` と `UAIP.Runtime.Engine.CVar.SearchConsoleVariables` とは別のコマンドなので、片方の名前を禁止してももう片方は呼べます。
- **2.0.0:** 別名として残す旧い名前は、新しい名前と同じコマンドです。どちらの名前を禁止しても両方が禁止されます。上の CVar の 2 件も同じで、旧い名前だけを禁止していた環境では新しい名前も断られ、新しい名前だけを禁止していた環境では旧い名前も断られます。拒否の文には、設定に書いた名前も出ます。
- **移行:** コマンドを禁止するつもりだった場合は、することはありません。片方の名前を禁止して、もう片方が呼べることに頼っていた場合は、それができなくなります。両方の名前を `DeniedCommands` に書いておけば、1.3.0 でも 2.0.0 でも同じように禁止されます。

### グラフのパラメータは `GraphName`・`GraphGuid`・`GraphPath` です
- **現在:** グラフは `TargetGraph`（Animation Blueprint）、`EntryName`（UAF）、`SolveEventName`（Control Rig）、`GraphIndex`（Conversation）で渡します。
- **2.0.0:** それぞれ `GraphName`・`GraphGuid`・`GraphPath` のいずれかに置き換わります（`GraphPath` は 2.0.0 で追加）。今の名前は別名として残します。
- **移行:** 例: Blueprint のコマンドがすでに受け付けている `GraphName` を使ってください。

### ノードのパラメータは `NodeId` です
- **現在:** ノードは、ドメインによって `NodeGuid`・`NodeName`・`NodePath`・`OptionId` などのキーで渡します。
- **2.0.0:** パラメータは `NodeId` です。今の名前は別名として残します。応答のキーも変わります（「グラフ編集」を参照）。
- **移行:** 例: 応答にすでに `NodeId` が付いているところ（Animation Blueprint の読み取りコマンドなど）では、それを読んでください。

### リンクの端は `Output*` と `Input*` です
- **現在:** リンクの端は `Source*` と `Target*`（例: `SourceOutputIndex`・`TargetInputIndex`・`SourceNodeGuid`・`TargetNodeGuid`）で渡します。
- **2.0.0:** 出力ピンのキーを伴う `OutputNodeId` と、入力ピンのキーを伴う `InputNodeId` になります。今の名前は別名として残します。例: Blueprint・Animation Blueprint・Material・Conversation のコマンドが対象です。
- **移行:** 呼び出しを動かし続けるために要ることはありません。

### ⚠️ 破壊的変更: Dataflow のノードの位置は `NodeX` と `NodeY` です
- **現在:** ノードを追加する Dataflow のコマンドは、位置を `X` と `Y` を持つ入れ子の `Position` で受け取ります。
- **2.0.0:** 位置は、ほかのグラフのコマンドと同じく `NodeX` と `NodeY` で渡します。
- **移行:** 入れ子の `Position` を受け付け続けるかどうかはまだ決まっていません。決まったらこの項目に書きます。

### プロパティのキーは `PropertyPath` になります
- **現在:** コマンドによって、キーは `PropertyName`・`SubPropertyName`・`VarName` のいずれかです。例: StateTree のコマンドと `SetBlueprintVariableDefault` は、読み取りと書き込みで違います。
- **2.0.0:** キーは `PropertyPath` です。旧いキーは別名として残します。
- **移行:** 呼び出しを動かし続けるために要ることはありません。

### 要素のキーは `ElementKey` になります
- **現在:** 汎用の要素のコマンドは `ElementKeyJson` を取ります。
- **2.0.0:** キーは `ElementKey` です。`ElementKeyJson` は別名として残します。
- **移行:** 呼び出しを動かし続けるために要ることはありません。

### 時間と長さのキーは `Seconds` で終わります
- **現在:** 時間は `TimeoutSec`・`WaitTimeoutSeconds`（`WaitForWidget`）・`MaxWaitSeconds`（`LoadPrimaryAsset`）で渡し、`WaitSeconds` は `Seconds` を取ります。
- **2.0.0:** タイムアウトは `TimeoutSeconds`、長さは `DurationSeconds` です。旧いキーは別名として残します。
- **移行:** 呼び出しを動かし続けるために要ることはありません。

### パラメータのジョブ ID は `JobId` です
- **現在:** コマンドは、ジョブの ID を独自の名前で受け取ります。`AuditId`・`BuildId`・`InteractionId`・`AnalysisId`・`HLODBuildJobId` または `BuildJobId`・`AttemptId`・`CaptureId` または `RecordingId` です。
- **2.0.0:** パラメータは `JobId` です。旧いキーは別名として残します。応答のキーも変わります（「応答の形とキー」を参照）。1 つのファミリーの非推奨のコマンド（「待機・ジョブ・シナリオ」を参照）は、1.x のキーのままです。
- **移行:** 呼び出しを動かし続けるために要ることはありません。

### ⚠️ 破壊的変更: 宣言された引数の条件を実行前に検査します
- **現在:** 必須欄の null や候補外の文字列を受け付けるコマンドがあります。Python のコマンドは独自に検査します。`SelectActors` と `FocusOnActors` の `ActorLabels` の要素宣言は `items` です。
- **2.0.0:** 必須欄の null、候補外、整数欄の小数、配列要素の範囲違反で、実行前に `InvalidParams` が返るようになります。宣言済みの任意欄の null は省略され、要素のキーは `Items` に変わります。不正な制約、明示的な null 型、深さ 16 を超える宣言は登録できません。登録後の検査条件の変更は `InternalError` になります。
- **移行:** `UAIP.Core.DescribeCommand` で条件を確認し、必須値を渡し、使わない任意キーを省いてください。候補との照合では大文字と小文字を区別せず、入力した表記のままコマンドに渡します。コマンド自体が大文字と小文字を区別する場合は、候補どおりの表記を使ってください。必須欄の `null` に意味があるコマンドが 2 種類あります。`Toolset.MVVM.CreateViewBinding` の `SourceContext` と `DestinationContext` には、代わりに `{"refPath": ""}` を渡してください。1.3.0 でも同じ意味で受け付けます。`SetChooserColumnInput` の `InputValue` と、`SetChooserTableResult`・`SetChooserFallbackResult` の `ResultValue` で、指定した型の既定値を書くときは、2.0.0 から `{}` を渡してください。移行中は宣言を読む側で `items` と `Items` の両方に対応してください。拡張の作者は明示的な null 型を外し、検査条件を変更したら再登録してください。

### ⚠️ 破壊的変更: `RunEditorPythonScript` の `Script` は、常にスクリプトの本文です
- **現在:** `RunEditorPythonScript` は `Script` の本文を実行します。本文に `.py` が含まれると、ファイルのパスとして読まれてファイルとして実行されることがあります。プロジェクトで定義した Python コマンドに `a.py b` のような値を渡すと、同じ理由で失敗することがあります。
- **2.0.0:** `Script` は常にスクリプトの本文として実行し、ファイルとしては読みません。ファイルは `ScriptPath` で渡します。`ScriptPath` のパスに含められる `.py` は、小文字の末尾の 1 つだけです。`ScriptPath` を指せる場所と、相対パスの読み方は、「ErrorCode と拒否」と「Capability と ini の設定」にあります。
- **移行:** `Script` に `.py` ファイルのパスを渡している場合は、`ScriptPath` に渡してください。プロジェクトの Python コマンドは、渡す値の影響を受けなくなります。

## 応答の形とキー

### ⚠️ 破壊的変更: 共通の綴りに従わない応答のキーは置き換わります
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** 綴りがそろっていません。真偽値のキーに `b` の接頭辞が付き、同じ概念に複数の綴りがあります。`ReloadPythonCommands` は `refresh_count`・`new_count_skipped`・`removed_count_skipped` を返し、Sequencer の Animation Mixer の応答の一部は小文字の `result` を使います。
- **2.0.0:** 各キーを一度に置き換え、両方の綴りを返す期間は設けません。例: `bIsWorldPartitionEnabled` は `IsWorldPartitionEnabled` になります。置き換えの一覧は 2.0.0 とともに公開します。
- **移行:** 2.0.0 へ移るときに、これらの応答を読むコードを更新してください。

### ⚠️ 破壊的変更: 理由を持つキーは `Reason` に置き換わります
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** 拒否は理由を `FailureReason`・`BlockedReason`・`RefusalReason`・`RejectReason`・`RejectionReason`・`PreconditionReason`・`Cause` などのキーで返し、成功の応答は `SkipReason`・`NotAddableReason` などのキーで返します。
- **2.0.0:** これらのキーは削除し、両方を返す期間は設けません。拒否は `Result.Reason` で、成功の応答は説明する要素の `Reason` で理由を返します。
- **移行:** すでに `Result.Reason` を返している応答では、それを読んでください。

### ⚠️ 破壊的変更: 書き込みの成功の印は、観測した内容に置き換わります
- **現在:** 書き込みが成功すると、`Success: true`・`Removed`・`Updated`・`Deleted`・`Added`・`Compiled`・`Moved`・`Renamed` のような固定の印を返します。例: Behavior Tree・EQS・StateTree のコマンドの `Removed` や、StateTree の `Set*` コマンドの `Updated` が含まれます。
- **2.0.0:** 応答は、書き込みが実際にしたことから観測した `Changed` などの値を持ちます。
- **移行:** これらの印を、何かが変わった証拠として扱わないでください。`Changed` が返るようになったら、それを読んでください。

### ⚠️ 破壊的変更: 「値がない」は `null` で表し、判定できない値はキーを省きます
- **現在:** 応答の「なし」と「判定できない」の書き方がそろっていません。例: エディタの状態の `ActiveTabId` は、アクティブなタブがないと空文字列です。読み取れない Chooser のセルは `Value: null` になり（`GetChooserTableRow`）、Control Rig の `GetComponent` は内容を JSON にできないと `Content: null` を返します。判定できない値を `Unknown` と書く応答もあります。
- **2.0.0:** 2 つを別の書き方にします。「なし」は、単数の値なら `null`、一覧なら空の配列、件数なら `0` です。空文字列は「なし」を表さなくなります。読み取りで値を判定できないときは、そのキーを省き、`IsDegraded: true` を返して、キーの名前を `Limitations[].Fields` に載せます。`null` や `Unknown` で「判定できない」を表すことはなくなります。結果の全体を判定できないときは、空の成功を返さず、コマンドが失敗します。下の「意味のない件数を返さなくなります」のキーは例外で、情報を持たないときは省きます。
- **移行:** `null`・空の配列・`0` は「なし」として読んでください。`Limitations[].Fields` に名前があるキーは、「なし」ではなく「判定できない」として扱ってください。

### ⚠️ 破壊的変更: Insights の `Warnings` の形が変わります
- **現在:** `StartTrace` などの Insights のコマンドは、`Warnings` を `{Code, Message}` の配列で返します。
- **2.0.0:** 形を置き換えます。
- **移行:** 移るときに、2.0.0 の changelog で形を確かめてください。

### ⚠️ 破壊的変更: 意味のない件数を返さなくなります
- **現在:** 途中で切れていない応答でも、`TotalCount`・`ReturnedCount`・`null` の `NextOffset` を返し、失敗のなかった応答でも、空の `Failed` や `FailedCount` を返します（例: `SaveAsset`・`FixAssetRedirectors`）。多くの応答が `IsDegraded: false` と空の `Limitations` を返します。
- **2.0.0:** これらのキーは、情報を持つときだけ返します。
- **移行:** キーがないことを、空または false の値として扱ってください。

### ⚠️ 破壊的変更: 2 つのキーの意味が変わります
- **現在:** 切り詰めの印は、一覧がちょうど上限のとき（`ListWidgetClasses` の 500 件）や、`Offset` が 0 より大きいときの最後のページ（`ListDataTableRows`）で `true` になります。`SetSettingsValues` は、同じ値で書いたキーを `ChangedCount` に数えます。
- **2.0.0:** 切り詰めの印は、最後のページで `false` になるので、`ListDataTableRows` はそこで `true` を返さなくなります。一覧がちょうど上限のときの正確な規則と、`ChangedCount` の正確な規則は、決まり次第ここに足します。
- **移行:** 旧い件数に頼らないでください。

### ⚠️ 破壊的変更: 応答のジョブ ID は `JobId` です
- **現在:** 応答は ID を `AuditId`・`BuildId`・`InteractionId`・`AnalysisId`・`HLODBuildJobId` または `BuildJobId`・`AttemptId`・`CaptureId` または `RecordingId` で返します。
- **2.0.0:** キーは `JobId` で、両方を返す期間は設けません。1 つのファミリーの非推奨のコマンド（「待機・ジョブ・シナリオ」を参照）は、1.x のキーのままです。
- **移行:** 2.0.0 へ移るときに、`JobId` を読んでください。

### ⚠️ 破壊的変更: 経過時間は `ElapsedSeconds` です
- **現在:** `elapsedSeconds`・`ElapsedMs`・`ElapsedSec`・`WaitedSeconds`・`ExecutionTimeSec` の 5 つのキーがあります。
- **2.0.0:** キーは `ElapsedSeconds` の 1 つです。今はミリ秒の値（`ElapsedMs`）は秒に換算します。
- **移行:** `ElapsedMs` を読むコードでは、単位を確かめてください。

### ⚠️ 破壊的変更: `SuggestedCommand` は配列の `SuggestedCommands` になります
- **現在:** `SetAssetProperty`（拒否のとき）と `GetAssetProperty` は `SuggestedCommand` を返します。
- **2.0.0:** どちらも配列の `SuggestedCommands` を返します。
- **移行:** 配列の先頭の要素を読んでください。

### ⚠️ 破壊的変更: `RestartEditor` の拒否から `Remedy` を外し、空の `Remedy` は省きます
- **現在:** 拒否された `RestartEditor` は `Remedy` を返します。`CommandNotFound` のヒントと `ListIntegrations`（操作が要らない連携の場合）は、空の `Remedy` を返します。
- **2.0.0:** `RestartEditor` の拒否は `Remedy` を返さなくなり、文面は `ErrorMessage` に残ります。空の `Remedy` は省きます。`GetRestartStatus` の `Remedy` は残ります。
- **移行:** `RestartEditor` の拒否は `ErrorMessage` を読んでください。

### ⚠️ 破壊的変更: Capability の拒否の名前は `MissingCapabilities` と `DeniedCapabilities` です
- **現在:** Game Viewport のコマンドは `MissingCapability`（単数）を、MVVM のコマンドは `ExplicitlyDeniedCapabilities` を返します。Game Viewport のコマンドのうち 3 つが該当します。
- **2.0.0:** `MissingCapabilities` と `DeniedCapabilities` を返します。
- **移行:** 移るときに、新しいキーを読んでください。

### ⚠️ 破壊的変更: `DumpInputState` は名前だけの `RequiredCapabilities` を返します
- **現在:** `DumpInputState` は `RequiresCapabilities` を返します。
- **2.0.0:** エディションの印を付けない Capability 名の配列、`RequiredCapabilities` を返します。
- **移行:** 移るときに、`RequiredCapabilities` を読んでください。

### ⚠️ 破壊的変更: `Available` は `IsAvailable` になり、常に返します
- **現在:** `ListCommands` と `DescribeCommand` の行は `Available` を返します。
- **2.0.0:** コマンドが使えるかどうかにかかわらず、すべての行が `IsAvailable` を返します。
- **移行:** `IsAvailable` を読んでください。

### ⚠️ 破壊的変更: 成果物の本体も共通のキーの綴りに従います
- **現在:** 成果物の本体には `b` の接頭辞付きのキーや、キャメルケースのキー（`GetAllCachedItems` など 4 か所）があります。本体の変更の印は `Changed` と綴りが違い、時間は 5 つの名前のいずれかで返ります。
- **2.0.0:** キーは応答と同じ綴りに従い、変更の印は `Changed`、時間はそれぞれ 1 つの名前になります。例: `PropertyMutationParams` は `Changed` を返します。
- **移行:** 2.0.0 へ移るときに、成果物の本体を読むコードを更新してください。

### ⚠️ 破壊的変更: StateTree と WorldConditions の読み取りから `IsDegraded`・`IsRedacted`・`Degraded` を削除します
- **現在:** Play セッション中に縮退モードで動く StateTree の読み取りは `IsDegraded` を返します。`GetWorldConditionInfo` は `IsRedacted` と `Degraded` を返します。
- **2.0.0:** これらのキーを削除します。読み取りは、Play セッション中もその外と同じ応答になります。
- **移行:** これらのキーを読むのをやめてください。秘密の値には `IsMasked` が付きます。

### `ImportDataTableFromCSV` の Merge は送った行だけを変える
- **現在:** Merge は表の全部の行を文字列から作り直すため、送っていない行も変わることがあります（改行を含む値、小さい小数、空白を含む行名）。`ImportedRowCount` は `CsvContent` に書いた行の数です。
- **2.0.0:** 送っていない行は、値・名前・順番を保ちます。Merge の `ImportedRowCount` は表に入った行の数で、2 回書いた行は 1 と数えます。独自の取り込み処理を持つ行の構造体には、要求の行だけを持つ一時的な表が渡ります。
- **移行:** `ImportedRowCount` を、書いた行の数として使わないでください。行の構造体が `OnPostDataImport` や `OnDataTableChanged` を実装している場合は、ほかの行に依存していないことを確かめてください。

## ErrorCode と拒否

### ⚠️ 破壊的変更: 既存のコマンドの一部は別の `ErrorCode` を返し、今は成功する呼び出しの一部は拒否されます
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** 同じ種類の失敗が、コマンドによって別の `ErrorCode` を返します。例: 対象が見つからないとき、あるコマンドは `NotFound`、別のコマンドは `ExecutionFailed` や `InvalidParams` を返します。
- **2.0.0:** 同じ種類の失敗は、どこでも同じ `ErrorCode` を返します。今は別のコードを返しているコマンドが変わり、変更はコマンドとともに 2.0.0 の changelog に載せます。
- **移行:** シナリオやクライアントのコードが `ErrorCode` で分岐しているなら、2.0.0 へ移るときに確かめてください。

### ⚠️ 破壊的変更: 読み取り専用のグラフは、変更せずに拒否します
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `ConnectBlueprintPins`・`DisconnectBlueprintPins`・`SetPinDefaultValue`・`DeleteGraphNode` は、読み取り専用のグラフを変更し、警告付きで成功します。
- **2.0.0:** 4 つのコマンドは、既定で `NotAllowed` を返して拒否します。
- **移行:** 読み取り専用のグラフの編集に頼らないでください。

### ⚠️ 破壊的変更: 開いているモーダルダイアログによる拒否は、`Reason: ModalActive` を伴う `NotAllowed` です
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `ClickWidget`・`HoverWidget`・`PressKey`・`InputText`・`FillForm`・`SetCheckboxState`・`SetComboSelection` は、`RejectReason: ModalActive` を伴う `PolicyViolation` を返します。`RestartEditor` は `PreconditionFailed` を返します。`AcceptDialog` と `CancelDialog` は、答えるダイアログがないとき `ExecutionFailed` を返します。
- **2.0.0:** 7 つのコマンドと `RestartEditor` は、`Result.Reason: ModalActive` を伴う `NotAllowed` を返し、`AcceptDialog` と `CancelDialog` は `NotFound` を返します。
- **移行:** `ErrorCode` ではなく、今は `RejectReason: ModalActive` を読んでください。

### ⚠️ 破壊的変更: 自分の期限で止まるコマンドは `Timeout` を返します
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `WaitForShaderCompilation`・`RecompileGlobalShaders`・`CompileLiveCoding`・`FindGameplayTagReferencers` は、期限に達しても成功します。前の 3 つは成果物に `Status: "Timeout"`（または `CompileState: "Timeout"`）を入れ、`FindGameplayTagReferencers` は成果物に `TimedOut: true` を入れます。`FillForm` も、手を付けていない欄が残ったまま全体の期限に達しても成功します。`WaitForCondition` と `RunFunctionalTest` は、`Data.TimedOut: true` を伴う `ExecutionFailed` を返します。例: `StartPIE`・`LoadMap`・`WaitForWidget`・`CompileNiagaraSystem`・`FillForm` も違います。
- **2.0.0:** これらは `Success: false` の `Timeout` を返します。成功から失敗に変わるのは、`WaitForShaderCompilation`・`CompileLiveCoding`・`FindGameplayTagReferencers`・`FillForm` の 4 つです（`FillForm` は、全体の期限で手を付けていない欄が残るときだけです。処理した欄に失敗があっても `Timeout` を返し、各欄の結果は `FieldResults` に残ります）。成果物の `Status: "Timeout"` と `CompileState: "Timeout"` は残ります。`FindGameplayTagReferencers` は、それまでに見つけた参照元を `Result` に載せるので、見落としがあっても成功と読み違えません。キー `TimedOut`・`Aborted`・`NotExecuted` は `WorkAfterTimeout` に置き換わります（「待機・ジョブ・シナリオ」を参照）。
- **2.0.0 の `RecompileGlobalShaders`:** 自身の期限を持たなくなり、引数 `TimeoutSeconds` は廃止されます（これも知らない引数も `InvalidParams` を返します）。有効な Feature Level の全グローバルシェーダーを更新し終えてから返り、それまでエディタは応答しないので、先に作業を保存してください。始めた後でコンパイルに失敗すると、`ExecutionFailed` と `Reason: ShaderCompilationFailed`（元のグローバルシェーダーに戻した）か `ShaderRestoreIncomplete`（始める前からシェーダーが不完全だったので、戻しても完全にはならない）を返します。始める前の拒否は 3 つで、何も変えません。`PreconditionFailed` と `Reason: ShaderSourceNotFound`・`ShaderCompilationPaused`・`SafeguardUnavailable` のどれかです。ほかのシェーダーのコンパイルのジョブが動いているときは、`TooManyRequests` と `Reason: OperationInProgress` で断ります。要求自身の期限が過ぎても更新は止まらずに続きます。コマンドを送り直さず、エディタが応答するようになってから、コマンドがエディタのログに書く `finished` の行で結果を確かめてください。
- **移行:** 移るときに、これらのキーではなく `ErrorCode` で分岐してください。4 つのコマンドの成功の応答を「終わった」と扱っていたスクリプトは、`ErrorCode: Timeout` も確かめてください。`RecompileGlobalShaders` の呼び出しからは `TimeoutSeconds` を外し、その前に `WaitForShaderCompilation` を呼んでください（シナリオでは、そのステップの前に `WaitForShaderCompilation` のステップを置きます）。失敗は `ErrorCode` と `Result.Reason` で確かめます。シナリオは `ExecutionFailed` のステップを再試行するので、失敗し続けるコンパイルは、再試行のたびにエディタを止めます。

### ⚠️ 破壊的変更: `Timeout` の HTTP ステータスは 504 です
- **現在:** `Timeout` は、`api.md` に書いたとおり HTTP 408 です。
- **2.0.0:** `Timeout` は HTTP 504 です。
- **移行:** スクリプトが HTTP ステータスを直接読んでいるなら、504 を受け付けてください。

### ⚠️ 破壊的変更: 終了中に断られた要求は、`Reason: EngineExitRequested` を伴う `NotAllowed` です
- **現在:** エンジンの終了中に、キューが受け付けない要求は `InternalError` を返します。
- **2.0.0:** `Reason: EngineExitRequested` を伴う `NotAllowed` を返します。
- **移行:** 内部エラーではなく、拒否として扱ってください。

### ⚠️ 破壊的変更: 送信元の制限で断られた要求は `PolicyViolation` です
- **現在:** 送信元を理由に断られた HTTP 要求は、`ErrorCode` の表にない `Forbidden` を返します。
- **2.0.0:** `PolicyViolation` を返します。
- **移行:** `Forbidden` を `PolicyViolation` として扱ってください。

### ⚠️ 破壊的変更: 読み込み中のコマンドは、`Reason: IntegrationLoading` を伴う `TooManyRequests` です
- **現在:** `Pending` または `Loading` の状態にある連携のコマンドは、`CommandNotFound` を返します。
- **2.0.0:** `Reason: IntegrationLoading` を伴う `TooManyRequests` を返します。
- **移行:** コマンドがないものとして扱わず、`TooManyRequests` で再試行してください。

### ⚠️ 破壊的変更: ジョブのキューが混んでいるときは `TooManyRequests` を返します
- **現在:** キャプチャの 3 領域はキューが満杯のとき `NotAllowed` を返し、再起動の試行は `Conflict` を返し、Automation は成功を返してエラーをレポートに載せます。
- **2.0.0:** すべて `TooManyRequests` を返します。
- **移行:** `TooManyRequests` で再試行してください。

### ⚠️ 破壊的変更: Play-In-Editor の確認が、引数の検証より先に走ります
- **現在:** Play セッションの間、不正な引数での書き込みは、検証のエラーを返します。
- **2.0.0:** Play セッションの確認が先に走るので、同じ呼び出しが、Play セッションを理由にした拒否を返します。例: World Partition・MVVM・Level・Enhanced Input・Mass の書き込みが対象です。
- **移行:** Play セッション中の書き込みの `ErrorCode` で分岐しているなら、確かめてください。

### ⚠️ 破壊的変更: 閉じた安全フラグによる拒否を、ほかの拒否より先に返します
- **現在:** 1 つの呼び出しに問題が複数あるとき、コマンドによっては、安全フラグ（例: `DisableSave`・`AllowLogDump`・`AllowKeyboardInput`）を、引数・Play セッション・開いているダイアログ・環境の確認より後に見ます。そのため、同じ呼び出しが、ほかの問題の `ErrorCode` を返します。
- **2.0.0:** 閉じた安全フラグに当たる呼び出しは、それらより先に `PolicyViolation` を返します。Capability の不足は、今までどおりフラグより先に返します。
- **移行:** `PolicyViolation` が返ったら、メッセージが示すフラグを開くか、その呼び出しをやめてください。フラグで断られる呼び出しの `ErrorCode` で分岐しているなら、確かめてください。

### ⚠️ 破壊的変更: `DisableSave=True` で、ディスクに書くコマンドをより多く断ります
- **現在:** 保存・削除・移動・リネーム以外の方法でディスクに書くコマンドは、`DisableSave` を確認しません。たとえば、Gameplay Tag と Primary Asset Type のコマンドは設定ファイルを書き、`CommitSandboxChanges` はサンドボックスの変更をディスクに書き、一部のコマンドは作ったアセットを保存します。
- **2.0.0:** `DisableSave=True` のとき、次のコマンドと、同じことをする `Toolset.` コマンドと公式ツールは `PolicyViolation` を返します: `AddGameplayTag`・`RemoveGameplayTag`・`RenameGameplayTag`・`AddRestrictedGameplayTag`・`AddCueTag`・`RemoveCueTag`・`AddPrimaryAssetType`・`RemovePrimaryAssetType`・`CommitSandboxChanges`・`CreateWidgetBlueprint`・`CreatePhysicsAsset`・`ConstructNiagaraBPWrapperFromSystem`・`ConstructNiagaraBPWrapperFromComponent`・`CreateGroomBinding`・`CreateGeometryCacheGroomBinding`・`BakeGroomRBFDeformation`・`GenerateGroomFollicleMaskTexture`・`GenerateGroomStrandsTextures`。既定の `DisableSave=False` では、今までどおり動きます。
- **移行:** `DisableSave=True` で動かしていてこれらを呼んでいるなら、その呼び出しを外すか、`DisableSave` を外してエディタを起動してください。

### ⚠️ 破壊的変更: `DisableSave=True` では、任意のコードを実行するコマンドを断ります
- **現在:** `RunEditorPythonScript`・`ExecuteConsoleCommand`・`RunNamedEditorCommand`・`RunEditorUtilityBlueprint`・`ReloadPythonCommands` と、プロジェクトが Python で定義したコマンドは、`DisableSave` を確認しません。
- **2.0.0:** `DisableSave=True` のとき、これらのコマンドとその `Toolset.` 版は、処理の中身にかかわらず `PolicyViolation` を返します。読み取りだけのスクリプトやコンソールコマンドも断ります。Capability を付与しても解除されません。既定の `DisableSave=False` では、今までどおり動きます。
- **移行:** 読み取りには名前付きの照会コマンドを使うか、`DisableSave` を外してエディタを起動してください。

### ⚠️ 破壊的変更: 一部のシーケンスへの書き込みは、何を付与しても断ります
- **現在:** `SetSectionRange` は、範囲を変えないまま成功を返すことがあります。`SetSectionProperty` と汎用のプロパティのコマンドは、構造体やコンテナを書けます。
- **2.0.0:** 次の呼び出しは断ります。Capability を付与しても変わりません。
  - `SetSectionRange` は、`StartFrame` より小さい `EndFrame` と、大きすぎて tick に直せないフレームを `InvalidParams` で、ロック中のセクションと読み取り専用のシーケンスを `PreconditionFailed` で断ります。
  - そのままでは使えない Decoration のクラス（抽象・非推奨など）を参照に入れると `InvalidParams` です。`AddDecoration` と同じ確認です。
  - Sequencer の Capability が必要な書き込みをセッションなしで送ると `CapabilityNotAvailable` です。
  - アニメーションのセクションの `Params` の中の `Weight` と、トラックやセクションの `Decorations` は、プロパティのコマンドでは書けなくなります。`InvalidParams` と `Result.Reason: PropertyHasDedicatedCommands` で断り、`Result.SuggestedCommands` に使うコマンドが入ります。
- **移行:** 2.0.0 へ移るときに、呼び出しを直してください。Sequencer の Capability が必要な書き込みの前には、セッションを始めてください。読んだ `Params` をそのまま書き戻すと `Weight` を含むので、`Weight` を除いて書いてください。

### ⚠️ 破壊的変更: プロパティのコマンドで `SectionRange` を書くと `InvalidParams` を返します
- **現在:** プロパティのコマンドで `SectionRange` を書くと、`PolicyViolation` で断ります。
- **2.0.0:** `InvalidParams` と `Result.Reason: PropertyHasDedicatedCommands` で断り、`Result.SuggestedCommands` に `SetSectionRange` と `SetMixerSectionRange` が入ります。
- **移行:** これらのコマンドを使ってください。この拒否の `ErrorCode` で分岐しているなら、2.0.0 へ移るときに `InvalidParams` を受け付けてください。

### ⚠️ 破壊的変更: 専用コマンドを持つ Material Instance の設定をプロパティのコマンドで書くと `InvalidParams` を返します
- **現在:** `SetAssetProperty` などの汎用のプロパティのコマンドで Material Instance の次の設定を指定すると、`PolicyViolation` で断ります。`NaniteOverrideMaterial.bEnableOverride`、`LightmassSettings` の `EmissiveBoost`・`bOverrideEmissiveBoost`・`bOverrideDiffuseBoost`・`bOverrideExportResolutionScale`・`bOverrideCastShadowAsMasked`、`EnumerationObjects`、`SpecularProfileOverride`、`ToonProfileOverride`（UE 5.8 だけ）、`ScalarParameterValues` の `AtlasData` です。
- **2.0.0:** `InvalidParams` と `Result.Reason: PropertyHasDedicatedCommands` で断り、`Result.SuggestedCommands` に `SetMaterialInstanceOverrides`、`AtlasData` では `SetMaterialInstanceCurveAtlasParameter` が入ります（どちらも 2.0.0 で追加）。
- **移行:** 2.0.0 へ移るときに、これらのコマンドを使ってください。この拒否の `ErrorCode` で分岐しているなら、`InvalidParams` を受け付けてください。

### ⚠️ 破壊的変更: コマンドレットで使えない GameFeature の操作は `AbilityUnavailable` です
- **現在:** `CreateGameFeaturePlugin` と `DeleteGameFeaturePlugin` は、コマンドレットで `NotAllowed` を返します。
- **2.0.0:** `AbilityUnavailable` を返します。
- **移行:** `AbilityUnavailable` を読んでください。

### ⚠️ 破壊的変更: 許される範囲の外にある上限は、拒否します
- **現在:** コマンドは、時間の上限を範囲に丸めたり（例: `CompileNiagaraSystem`・LiveLink の検出・`WaitForWidget` の下限）、効かない値を受け付けたり（`RunEditorPythonScript` の `TimeoutSec`）します。
- **2.0.0:** 許される範囲の外の値は `InvalidParams` を返し、コマンドは実行されません。範囲はスキーマ（`Minimum`・`Maximum`・`ExclusiveMinimum`）で宣言し、`DescribeCommand` で読めます。特別な意味を持つ値は範囲の中に残します（`RunEditorPythonScript` の `AbortAfterSeconds` の 0 は「打ち切らない」）。例: 範囲は、`CompileNiagaraSystem` が 5〜110 秒、`WaitForWidget` が期限 0.05〜30 秒とポーリングの間隔 0.05〜5 秒、`LoadMap` と `StartPIE` が 0 より大きく 120 秒まで、シェーダーと Live Coding のコマンドが 5〜300 秒、`DiscoverLiveLinkMessageBusProviders` の `DurationSeconds` が 1〜30 秒です。
- **移行:** `DescribeCommand` が宣言する範囲の中の値を送ってください。

### `CompileNiagaraSystem` は期限を実時間で測ります
- **現在:** 期限はエディタのフレーム時間の合計なので、フレームが詰まると、渡した秒数より長く待ちます。
- **2.0.0:** 期限は実際に経過した時間で測るので、渡した秒数で終わります。エディタのフレームが遅いときは、1.x より早く終わることがあります。
- **移行:** コンパイルに足りる長さの期限を渡してください。余分な待ちに頼らないでください。

### ⚠️ 破壊的変更: 編集できない AnimNotify のフィールドは `PolicyViolation` です
- **現在:** 汎用のプロパティのコマンドは、編集できない AnimNotify のフィールドに `NotAllowed` を返します。
- **2.0.0:** `PolicyViolation` を返します。
- **移行:** `PolicyViolation` で分岐してください。

### ⚠️ 破壊的変更: 型の違う値は `InvalidParams` です
- **現在:** `SetPCGNodeProperty` と StateTree の `AddPropertyBinding` は、型の違う値に `ExecutionFailed` を返します。
- **2.0.0:** `InvalidParams` を返します。
- **移行:** `InvalidParams` で分岐してください。

### ⚠️ 破壊的変更: 一部が使えない操作は `AbilityUnavailable` です
- **現在:** 環境のせいでできない操作が、別のコードを返します。例: `SetTransformGizmoSize` は `AxisSizeMultiplier` に `InvalidParams` を返し、Niagara の `DuplicateEmitter` は `NotAllowed` を返し、`GetTransformGizmoSize` は `AxisSizeMultiplierUnavailableReason` に理由を書きます。
- **2.0.0:** これらは `AbilityUnavailable` を返します。
- **移行:** `AbilityUnavailable` で分岐してください。

### ⚠️ 破壊的変更: ファイルのコマンドは、書き方が正しくないパスを `InvalidParams`、許可されない場所を `NotAllowed`、ファイルが無いことを `NotFound` で断ります
- **現在:** ファイルやフォルダのパスを受けるコマンドは、それぞれの形で答えます。たとえば `ImportFaceFromDna` と `FitFaceFromBodyWithEyesTeethDna` は、書き方が正しくないパス、拡張子や大きさが違うファイル、無いファイルのどれにも `NotAllowed` を返します。`CreateGameFeaturePlugin` と `RunEditorPythonScript` は、許可されない場所に `InvalidParams` を返します。`ExportFBXFromRig` は、渡したどのパスにも書き出します。
- **2.0.0:** 答えは 1 つの規則にそろいます。書き方が正しくないパス（空、長すぎる、Windows が禁じる文字、予約されたデバイス名、ネットワークのパスなど）と、拡張子や大きさが違うファイルは `InvalidParams`、許可されない場所は `NotAllowed`、許可された場所の中にファイルが無いときは `NotFound` です。文は、どの引数かと許可された場所を `<ProjectDir>/` のような印つきの形で示し、渡した値と絶対パスは載せません。`ExportFBXFromRig` は、書き出せる場所の外で `NotAllowed` になります（「Capability と ini の設定」を参照）。
- **移行:** これらのコマンドの `ErrorCode` で分岐しているコードは、新しいコードを読むように直してください。変わるコマンドの一覧は 2.0.0 で示します。

### ⚠️ 破壊的変更: ファイルの相対パスは、決まった場所から読みます
- **現在:** MetaHuman の DNA のコマンド（`ImportFaceFromDna`、`FitFaceFromBodyWithEyesTeethDna`）、`ReimportGroom`、`RunEditorPythonScript` の `ScriptPath` に渡した相対パスは、エディタのプロセスの作業ディレクトリから読みます。これはエディタの起動のしかたで変わります。
- **2.0.0:** 相対パスは決まった場所から読みます。`DnaFilePath`、Groom のコマンドの `SourceFilePath`、`ImportFBXToRig` の `ImportFilePath` はプロジェクトのルート、`ExportFBXFromRig` の `ExportFilePath` は `Saved` フォルダ、`ScriptPath` は `Content` フォルダです。プロセスの作業ディレクトリを当てにしていた呼び出しは、`NotFound` か `NotAllowed` を返します。`SourceFilePath` を省いて、アセットに記録された取り込み元を使う Groom の再取り込みも、同じ検査に通します。記録された取り込み元がネットワークのパス（`\\server\...`）のときは `InvalidParams` です。
- **2.0.0（追加）:** `<ProjectSavedDir>/Imports/hair.abc` のように、応答が印つきで示したパスは、ファイルのパスを受ける引数へそのまま渡せます。印は `<ProjectDir>`、`<ProjectContentDir>`、`<ProjectSavedDir>`、`<ProjectIntermediateDir>`、`<ProjectPluginsDir>`、`<EngineDir>`、`<EnginePluginsDir>`、`<UserDir>`、`<HomeDir>` です（大文字と小文字、`/` と `\` の向きは区別しません）。許可された場所の外を指す印は、置き換えた後に断られます。
- **移行:** 絶対パスか印つきのパスを渡すか、上の場所から正しい相対パスにしてください。`ExportFBXFromRig` に相対パスを渡しても断られず、`Saved` の下へ書き出されるので、書き出し先を見直してください。

### ⚠️ 破壊的変更: `AddCueTag` と `RemoveCueTag` は個別のコードで答え、`RemoveCueTag` は指定したソースからだけ消します
- **現在:** `RemoveCueTag` は、`SourceName` を渡しても、そのタグを持つすべてのタグのファイルから消します。同じ名前が読み替え（古い名前からのリダイレクト）としてだけ登録されているときは、読み替えを消して成功します。無いタグは `NotFound` か `ExecutionFailed` です。`AddCueTag` は、既にあるタグに `ExecutionFailed`（または成功）を返し、書き方が正しくないタグや、受け付けられないソースにも `ExecutionFailed` を返します。
- **2.0.0:** `SourceName` を付けた `RemoveCueTag` は、そのソースのタグのファイルからだけ消します。断るときは、どのファイルも変えません。そのソースに無いタグは `NotFound` です（C++ やデータテーブルのソースを指定したときも同じ）。ほかのタグのファイルにもあるタグは `NotAllowed` で、応答にほかのソースの名前が載るので、残すファイルを決めて `.ini` を整理してください。読み替えとしてだけ登録された名前は、読み替えであることを理由に `NotFound` になります。読み替えは、プロジェクト設定のゲームプレイタグの画面で消してください。C++ やデータテーブルにも登録されているタグは、タグのファイルからだけ消し、`TagStillRegistered: true` でタグが残ることを示します。`Toolset.` で始まる版の 2 つのコマンドには `SourceName` が無いので、そちらの `RemoveCueTag` は今までどおり、タグを持つすべてのタグのファイルから消します。`AddCueTag` は、既にあるタグに `Conflict`、書き方が正しくないタグと、受け付けられないソース（C++・データテーブル・制限つきのソース）に `InvalidParams`、上の階層で最も近い制限つきタグが通常の子を許していないときに `NotAllowed` を返します。`RemoveCueTag` は、GameplayAbilities プラグインが無効のとき `AbilityUnavailable` を返します。`SourceName` は `.ini` を付けずに書けて、応答には実際に書いたソースの名前が載ります。
- **移行:** `RemoveCueTag` に `SourceName` を渡して、ほかのファイルからも消えることを当てにしていた場合は、ファイルごとに消すか、先にファイルを整理してください。コードで分岐している場合は、新しいコードを読むように直してください。

### ⚠️ 破壊的変更: リクエストテキストの検査がどの入口でも同じになります
- **現在:** UTF-8 でないテキスト・`\u0000` を含む文字列・深すぎる入れ子・オブジェクトでない MCP の `arguments` を、変換したり無視したりする入口があり、オブジェクトでない手順の `Params` を受け付ける入口もあります。
- **2.0.0:** どの入口も `InvalidParams`（MCP は `-32602`）で拒否します。入れ子は本文全体で 64 段までです。WebSocket の `RequestId` と MCP の `id` は、128 文字以下の可視の文字列（MCP の `id` は ±(2^53−1) 以内の整数も可）に限ります。MCP の `SessionId: null` も拒否します。CLI の要求ファイルは、CP932 なら拒否し、UTF-16 は BOM つきのときだけ受け付けます。
- **移行:** UTF-8 で送り、`Params` と `arguments` はオブジェクトにし、リクエスト ID は短い可視の文字列にしてください。

### ⚠️ 破壊的変更: `ApplyStackIssueFix` は、パスに NiagaraSystem が無いと失敗します
- **現在:** `UAIP.Editor.Niagara.ApplyStackIssueFix` は、アセットが無いか、NiagaraSystem ではなくても、修正が当たらない場合と同じく成功で `Applied: false` を返します。
- **2.0.0:** アセットが無いか、NiagaraSystem ではないときは `NotFound` を返します。NiagaraSystem があって修正が当たらないときは、従来どおり成功で `Applied: false` を返します。
- **移行:** `NotFound` はアセットのパスか種類の誤りとして扱ってください。

### ⚠️ 破壊的変更: `ImportDataTableFromCSV` は、今は受け付ける CSV の一部を断る
- **現在:** `CompositeDataTable` への取り込みは成功し、束ねた表の一覧が空になります。行名のほかに CSV の列が無い表への取り込みは成功し、全部の行が消えます。どのメンバーも指さない列や、同じメンバーを繰り返す列も受け付け、値は失われるか別の場所に入ります。行のメンバーをキーに使う表（`ImportKeyField`）は、`ExportDataTableToCSV` が書き出すより 1 列多い CSV を求めます。
- **2.0.0:** 前の 2 つは `InvalidParams` です。Merge と、行のメンバーをキーに使う表の Replace では、どのメンバーも指さない列・同じメンバーを繰り返す列・キーのメンバーを指す列も同じです。取り込むと同じ名前になる行を含む Merge と、空白やカンマだけの名前の既存の行を指定する Merge も同じです。行のメンバーをキーに使う表は、書き出した列そのものを受け付け、1 列多いと `ExecutionFailed` です。参照や型を含み得る列に読めないセルがあると、取り込み全体を断ります。
- **移行:** 合成テーブルではなく元の表へ取り込み、CSV の列が無い表には `AddDataTableRow` を使い、メンバーを指す列だけを送り、行のメンバーをキーに使う表には書き出した列のまま送ってください。案内にある行と列を直してから再度取り込んでください。

### ⚠️ 破壊的変更: `SetMetaSoundNodeProperty` は、入力が受け付けない値を拒否します
- **現在:** 入力のデータ型が受け付けない種類の値（`Float` の入力への `String` など）は書き込まれて成功しますが、エンジンはその値を使いません。
- **2.0.0:** 何も書かずに `InvalidParams` で拒否します。`Bool`・`Int32`・`Float` の入力は `Bool`・`Int`・`Float`、`Time` は `Float` だけ、`Trigger` は `Bool` と `Int`、`String` は `String` だけ、列挙型は 4 種類すべて（望ましいのは `Int`）を受け付けます。`WaveAsset` と配列の入力は、このコマンドでは書けません。`Audio` の入力は接続で値を受け取ります。
- **移行:** 入力が受け付ける種類を送ってください。アセットと配列の入力は、MetaSound エディタで設定するか、ノードの出力を接続してください。

### ⚠️ 破壊的変更: `SetMetaSoundNodeProperty` は、すべての入力で文字列 `***` を拒否します
- **現在:** `***` を含む値は、書き込み先が秘密、または秘密でないと判定できないときに拒否します。ほかの書き込み先には書き込みます。
- **2.0.0:** `***` そのもの、または `(Address=***)` のように `***` を値として含む `StringValue` は、入力のデータ型や名前に関わらず `Result.Reason: MaskPlaceholderValue` で拒否します。`AllowMaskPlaceholderValue` で保存できるのは、`String` を受け付ける入力だけです。
- **移行:** 値を変えないなら書き込みを省いてください。文字列の入力にその文字列自体を保存するときは、`AllowMaskPlaceholderValue` を付けてください。

## 識別子と参照

### ⚠️ 破壊的変更: 応答の識別子は、パラメータと同じ形・同じキー名になります
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** 応答の `AssetPath` がオブジェクトパスのことがあり（例: `ListSoundClasses`・`ListPrimaryAssets`・DataLayer のコマンド）、クラスは短い名前で、参照は引用符付きのエクスポートテキストで、GUID はハイフン付きで、パラメータと同じ識別子を持つキーが別の名前であることも多くあります。`GetOpenAssets` と `GetSelectedAssets` はオブジェクトパスだけを返します。
- **2.0.0:** `AssetPath` はパッケージパス、クラスは完全なパス、参照は素のオブジェクトパス、GUID はハイフンなしの 16 進 32 桁、パラメータと同じ識別子を持つキーはパラメータの名前になります。置き換えは、両方を返す期間を設けずに行います。
- **移行:** 2.0.0 へ移るときに、応答の識別子を解析するコードを更新してください。

### ⚠️ 破壊的変更: `TabId` は Slate のタブ ID だけを指します
- **現在:** `TabId` は、`CaptureGraphViewportImage`・`DumpSelectionState`・`ListGraphNodes`・`DragGraphNode`・`ConnectGraphPins` ではタブ ID の一部に一致し、`FrameGraphAll`・`FrameGraphSelection`・`SetGraphSelection`・`SetGraphZoom` ではアセットパスとして読まれます。
- **2.0.0:** `TabId` は Slate のタブ ID そのものです。アセットは `AssetPath` で渡します。`DragGraphNode` と `ConnectGraphPins` は、1.x の `TabId` のままです（「グラフ編集」を参照）。
- **移行:** タブ ID そのものを渡してください。

### ⚠️ 破壊的変更: `ActorIdentifier` はアクターのオブジェクトパスを持ちます
- **現在:** アクターを返す Runtime の応答は、パスを `Path` または `SpawnedActorPath` で返します。
- **2.0.0:** アクターを返すすべての応答が、オブジェクトパスを `ActorIdentifier` で返し、その 2 つのキーは置き換わります。例: `PlaceActorInLevel` と `GetActorTransform` が返します。
- **移行:** `ActorIdentifier` を読んでください。

### ⚠️ 破壊的変更: Foliage の読み取りコマンドは、エディタのワールドを読みます
- **現在:** `GetFoliageInstanceCount`・`GetFoliageInstances`・`GetFoliageTypeInfo`・`ListFoliageTypes` は、Play セッション中は実行中のワールドを読みます。
- **2.0.0:** エディタのワールドを読みます。
- **移行:** これらのコマンドが Play セッションを読むことに頼らないでください。

### ⚠️ 破壊的変更: `ListPlayWorlds` はセレクターのキーを使います
- **現在:** `ListPlayWorlds` と応答のコンテキストは、`PIEInstance` と `NetMode` を返します。
- **2.0.0:** ワールドを選ぶのと同じキー、`TargetPIEInstance` と `TargetNetRole` を返します。
- **移行:** 新しいキーを読んでください。

### ⚠️ 破壊的変更: 型の違うウィジェットの参照は `NotFound` です
- **現在:** 型の違うウィジェットの参照は、`TypeMismatch` を伴う `InvalidParams` を返します。
- **2.0.0:** `NotFound` を返します。
- **移行:** `NotFound` で分岐してください。

### ⚠️ 破壊的変更: 複数の対象に一致する名前は拒否します
- **現在:** 複数の対象に一致する名前も、そのまま使われます。`FocusOnActors` と `SelectActors` は全部に作用し、Niagara・Sequencer Control Rig・`TabId` では、書き込みでも最初の一致が使われます。例: `SelectMenuItem` と `FocusEditorTab` のラベルは、最初の一致を使います。
- **2.0.0:** 呼び出しは、候補を添えた `InvalidParams` を返します。
- **移行:** 対象が 1 つに決まる名前か ID を渡してください。

### ⚠️ 破壊的変更: 匿名の `SessionId` を再利用できるのは発行したプロセスでセッションが続く間だけです
- **現在:** HTTP コマンドでは、新しい `SessionId` を指定してセッションを作れます。匿名 ID と同じ形の名前でも作れる場合があります。
- **2.0.0:** `anonymous-` は予約済みです。`HTTP-Anonymous-`、`MCP-Anonymous-`、`CLI-Anonymous-`、`WS-Anonymous-` は発行専用です。接頭辞の判定は大文字と小文字を区別しません。同じプロセスで発行され、終了処理が始まっていない ID と完全に一致する値だけを再利用できます。未発行・終了済み・再起動前の ID は `InvalidParams`（MCP 受付時は `-32602`）で拒否します。MCP コマンドの受付後、実行待ちの間に失効すると `result.isError=true` となり、`content` に `InvalidParams` が入ります。
- **移行:** 新しく始めるときは ID を省略するか、HTTP コマンドや MCP で `build-review` などの通常名を使ってください。待機した結果の照会には応答の ID をそのまま渡します。WebSocket では ID を省略するか、自接続の `Welcome` の ID を使い、失効したら再接続します。切断だけではセッションは終了しません。CLI ストリームは最初に形式とセッションの検査を通った行の ID に固定されます。後続行の指定だけが失効したら ID を省略し、固定先が失効したらストリームを開始し直してください。

## 秘密の値

### `SetConfigValue` が秘密のキーの新しい値も伏せます
- **現在:** `SetConfigValue` が秘密のキーで伏せるのは `OldValue` だけです。
- **2.0.0:** 新しいキーでも `NewValue` を `***` で返します。`IsMasked` は `true` になり、`MaskedFields` に伏せた欄が並びます。秘密のキーで `DryRun` が成功すると、値が同じでも `WouldChange` に値を伏せた項目が必ず 1 件入ります。
- **移行:** 新しい値が必要なら、送った値を手元で保持してください。応答を読む前に `MaskedFields` を確認してください。秘密のキーでは `WouldChange` の件数から値が変わるかどうかは分かりません。

### ⚠️ 破壊的変更: 旧い秘密マスクのキー 3 種を削除します
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `SetSettingsValues` は変更のエントリに `MaskedReason` を返し、4 つの StateTree コマンド（`GetStateTasks`・`GetStateEnterConditions`・`GetStateTreeGlobalTasks`・`GetStateTreeEvaluators`）は `MaskedDueToPolicy`（常に `false`）を返し、DataRegistry の `GetItems`・`GetAllCachedItems`・`AcquireItems` は `MaskedFieldCount` を返します。
- **2.0.0:** 3 つのキーを削除し、両方を返す期間は設けません。印は `IsMasked`・`MaskedFields`・`UnverifiedMaskedFields` です。DataRegistry のコマンドと `SetSettingsValues` の変更のエントリに、`IsMasked` と `MaskedFields` が加わります。4 つの StateTree コマンドは扱いが違います。クラス名を伏せなくなるので、`MaskedDueToPolicy` も `IsMasked` も返しません。`GetStateNodeProperty` と `GetStateTreeParameters` の `IsMasked` は残ります。
- **移行:** 今返っているところでは `IsMasked` と `MaskedFields` を読んでください。ただし 4 つの StateTree コマンドでは、クラス名はいつでも読めて、`null` はノードにクラスが無いことを表します。`MaskedDueToPolicy` は無視してください。

### ⚠️ 破壊的変更: MetaSound・StateTree・WorldConditions の読み取りは `<redacted>` を返さなくなります
- **現在:** `GetMetaSoundInfo` は、文字列とオブジェクトの入力に `"<redacted>"` を返します。StateTree の読み取りは、Play セッション中はクラス名を `"<redacted>"` に置き換え、遷移先のステートの id を省きます。`GetWorldConditionInfo` は、`FWorldConditionContextDataRef` のプロパティの値を伏せます。
- **2.0.0:** 秘密でない値を返し、これらの応答と成果物に `<redacted>` という文字列は出なくなります。MetaSound の `DefaultValue` は、文字列・`null`・配列のどれかです。アセットはパス、空の参照や失われた参照は `null`、配列は JSON の配列になります。秘密の値（すべての文字列を含みます）は `"***"` と `IsMasked: true` になり、平文は通常の 3 つの許可がそろえば `IncludeSecretValues` で返ります。StateTree の読み取りは、Play セッション中もその外と同じ応答になり、クラス名は文字列か、クラスの無いノードでは `null` です。コンテキストデータの参照は `(Name="Actor",Index=255)` のような文字列です。ログや監査記録で値を隠す `<redacted>` は変わりません。
- **移行:** `<redacted>` との比較をやめてください。伏せた値は `IsMasked` で見分け、`null` と配列を受け付けてください。

### ⚠️ 破壊的変更: 名前と値の対応表の中の値が、それぞれ `IsMasked` を持ちます
- **現在:** `DumpMassEntityConfig` は `OwnTraits[]` の `Properties` を対応表で返し、何かをマスクしたときは、その隣に `IsMasked: true` と `MaskedFields` を置きます。`GetWidgetProperties`（`Properties`）・`SetWidgetProperties`（`PreviousValues`）・`GetSlotProperties` は `MaskedFields` だけを返します。
- **2.0.0:** 対応表は、各値が `IsMasked` を持てる形になります。書き込みの入力である `InitialProperties` と `SetWidgetProperties` の `Properties` も同じ形を取るので、読んだものをそのまま書き込みに渡せます。
- **移行:** UMG の応答では、今は `MaskedFields` を読んでください。

### ⚠️ 破壊的変更: Conversation と PCG のノードで秘密のプロパティへの `***` を拒否します
- **現在:** 1.x の公開文書では、Conversation と PCG のノードのプロパティは、マスクされた値の書き戻しの対象外です。
- **2.0.0:** `SetConversationNodeProperty`（テキストのプロパティを含む）・`SetPCGNodeProperty`・`SetCustomCppPCGNodeProperty`・`SetCustomBlueprintPCGNodeProperty` は、秘密のプロパティに `***` を送ると、数値や真偽値の欄でも型変換の前に拒否します。応答は `InvalidParams` と `Result.Reason: MaskPlaceholderValue` です。
- **移行:** 値を残すにはその欄を省き、変更するには実際の値を送ってください。文字列に `***` そのものを保存するときだけ `AllowMaskPlaceholderValue: true` を指定してください。型の制約は残ります。

## 編集のトランザクション・コンパイル・保存

### ⚠️ 破壊的変更: 書き込みは、元に戻したかどうかを 1 つの共通の方法で報告します
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** 何かを変えたあとで失敗した書き込みは、それを別々の名前で報告します。`GraphIntegrityState`（`ApplyBlueprintGraphEdit`）、`TableIntegrityState`（Chooser）、`Status: RolledBack`・`RollbackFailed`・`RolledBackWithLeftovers`・`RemainingComponents`・`MissingAfterRollback`（`RemoveDynamicsChain`）、`bFinalizeRolledBack`（Motion Matching）、またはメッセージの中だけです。`RemoveDynamicsChain` は、すべてを元に戻したときに `Success` を返します。
- **2.0.0:** 失敗した書き込みは `Result.IntegrityState`（`Intact`・`RestoredByRollback`・`ChangesRemain`）と `Result.Remaining` を持ちます。ほかの名前は削除します。`RemoveDynamicsChain` は、すべてを元に戻したときに失敗します。
- **移行:** 2.0.0 へ移ったら `Result.IntegrityState` を読み、`Status: RolledBack` を成功として扱わないでください。

### ⚠️ 破壊的変更: 書き込みはアセットをコンパイルしなくなります
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** 多くの書き込みは、変更したアセットを、既定で（`SkipCompile` / `bSkipCompile` で切れます）または常にコンパイルします。`ApplyBlueprintGraphEdit` と `SetPinDefaultValue` は、コンパイルが新しいエラーを報告すると、書き込みを元に戻します。`CompileMaterial`・`CompileWidgetBlueprint`・`CompileMetaSound`・`CompileNiagaraSystem` は、コンパイルの失敗を成果物で報告しつつ成功を返し、`CompileControlRig` と `CompileSoundCue` は常に成功を報告します。
- **2.0.0:** 書き込みはアセットを編集するだけで、コンパイルの手順があるアセットへのすべての書き込みが `Result.RequiresFollowupCompile` を持ちます。コンパイルするのはコンパイルのコマンドだけです。エラーを見つけたコンパイルのコマンドは、`Result.CompileErrors` を伴う `ExecutionFailed` を返します。`SkipCompile` をどうするかは、2.0.0 とともに告知します。
- **移行:** 書き込みのあとに、`CompileBlueprint` などのコンパイルのコマンドを自分で呼び、その結果を確かめてください。

### UAIP が行うコンパイルで、アセットが保存されなくなります
- **現在:** エディタの設定で「コンパイル時に保存」を有効にしていると、UAIP のコマンドが行うコンパイルでも、人が行うコンパイルと同じようにアセットが保存されることがあります。
- **2.0.0:** `CompileBlueprint` などで UAIP が行うコンパイルは、「コンパイル時に保存」を有効にしていても、アセットを未保存のまま残します。既定の設定でも変わります。人が行うコンパイルは、今までどおりこの設定に従います。`ApplyValidationFix` や公式ツールの中で行う保存は起きることがあります。
- **移行:** 「コンパイル時に保存」に頼っていた場合は、編集の後に `SaveAsset` か `SaveAllPackages` を呼んでください。

### ⚠️ 破壊的変更: アセットを作るコマンドは、保存しなくなります
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `CreateWidgetBlueprint`・`CreatePhysicsAsset`、Groom のインポート・バインディング・テクスチャのコマンド、`CreateLegacyClothingAsset`（変更する Skeletal Mesh も保存します）は、作ったものや変更したものを保存します。
- **2.0.0:** 保存を求めた要求だけが保存します。作ったアセットは、パッケージを変更済みにした未保存のままで、応答は保存したものを `Result.SavedPackages` に、書き出したファイルを `Result.WrittenFiles` に載せます。
- **移行:** アセットを作ったあとに、`SaveAsset` を自分で呼んでください。

## グラフ編集

### ⚠️ 破壊的変更: グラフのパラメータを省くと、アセットの既定のグラフを指します
- **現在:** グラフのパラメータを省いた呼び出しの動作は、コマンドごとに違います。例えば、Blueprint のコマンドにはすべてのグラフを探すものとイベントグラフを使うものがあり、Animation Blueprint の `AddAnimGraphNode` はグラフのパラメータを持たず、常に最初の AnimGraph を使います。
- **2.0.0:** グラフが複数あるドメインでは、グラフのパラメータを省くと、そのドメインの既定のグラフを指すものとして扱い、コマンドの説明にどのグラフかを書きます。`AddAnimGraphNode` などグラフのパラメータを持たないコマンドには、それが加わります（2.0.0 で追加）。各ドメインの既定のグラフは、2.0.0 の一覧で決めます。
- **移行:** グラフのパラメータを受け付ける呼び出しすべてで、グラフを明示してください（例: `GraphName`）。

### ⚠️ 破壊的変更: 応答はノードを `NodeId` と呼びます
- **現在:** 応答はノードを、`NodeGuid`・`NodeName`・`NodePath`・`OptionId`・`TestId`・`StateId`・`TaskId`・`ModuleId`・`EmitterId`・`StateNodeId` など、それぞれの名前のキーで返します。例えば、Dataflow・Conversation・`GetBehaviorTreeSubtree`・UAF・Control Rig・PCG・EQS・StateTree・Niagara が該当します。Animation Blueprint の読み取りコマンドは、すでに同じノードを `NodeId` で返しています。
- **2.0.0:** キーは `NodeId` です。応答の中で役割を持つノードは、`ParentNodeId`・`HostNodeId`・`OutputNodeId`・`InputNodeId` です。パラメータのキーも変わります（「コマンド名とパラメータのキー」を参照）。
- **移行:** 応答がすでに `NodeId` を持っているところでは、それを読んでください。

### ⚠️ 破壊的変更: グラフの読み取りは、接続を `Links` で返します
- **現在:** 接続の一覧は、それぞれの名前を持ちます。`Edges`（PCG・MetaSound）、`Connections`（Dataflow と、SoundCue のノードの中）、`Transitions`（Animation Blueprint のステートマシン）です。端は、`From*` と `To*`（MetaSound）、`FromStateId` と `ToStateId`（Animation Blueprint のステートマシン）、または出力ノードを持たない `OutputPinIndex`・`InputNodeId`・`InputPinIndex`（SoundCue）です。Animation Blueprint は、各ピンに `LinkedTo` だけを返します。
- **2.0.0:** ピンを含むグラフ全体を返す読み取りは、`Nodes` と `Links` を持ち、各リンクは 1 回だけ現れます。リンクは、接続のコマンドのキー（`OutputNodeId`・`InputNodeId` とピンのキー）で書かれるので、読んだものをそのまま接続や切断の呼び出しに渡せます。ピンの `LinkedTo` も同じキーを使います。
- **移行:** 2.0.0 へ移るときに `Links` を読んでください。PCG と Dataflow は、すでに端に接続のコマンドのキーを使っています。変わるのは一覧の名前だけです。

### ⚠️ 破壊的変更: 読み取りのノードの位置とクラスは、共通のキーを使います
- **現在:** 位置は、`GetDataflowGraphInfo`・`ListGraphNodes`・`DumpSelectionState` では、`X` と `Y` を持つ入れ子の `Position` です。MetaSound・UAF・Control Rig（`ListNodes`）・Conversation は位置を返しません。ノードのクラスには、`NodeClass`・`ExpressionClass`・`SettingsClassPath`・`TypeName`・`ClassName`・`GeneratorClass`・`StructPath` の 7 通りの書き方があります。
- **2.0.0:** `Nodes` の各要素は、`NodeId`、ノードのクラスの完全なパス、座標を持つグラフでは `NodeX` と `NodeY` を持ちます。入れ子の `Position` と 7 つのクラスのキーは置き換わり、位置が無かったところには加わります。クラスのキーの名前は、2.0.0 とともに一覧にします。
- **移行:** 2.0.0 へ移るときに `NodeX` と `NodeY` を読んでください。

### ⚠️ 破壊的変更: 既存のリンクを切ることになる接続には、`AllowBreakOthers` が要ります（2.0.0 で追加）
- **現在:** すでにリンクのある入力ピンへ接続したときの動作は、ドメインによって違います。Dataflow・MetaSound・Conversation はそうした接続を拒否し、ほかのドメイン（例: Animation Blueprint・Material・SoundCue）は、エディタのスキーマに判断を任せ、古いリンクが置き換わることがあります。
- **2.0.0:** そうした接続は、`AllowBreakOthers: true` のときだけ行います。無ければ、呼び出しは `Conflict` を返し、切ることになるリンクを `Result.ExistingLinks` に並べます。リンクを切った書き込み（置き換え・切断・ノードの削除）は、切ったリンクを `Result.RemovedLinks` に並べます。
- **移行:** これまでの結果を保ちたいときは、接続する前に、ドメインの切断のコマンド（例: `DisconnectBlueprintPins`）で既存のリンクを自分で切ってください。

### ⚠️ 破壊的変更: 型の変換が要る接続には、`AllowConversion` が要ります（2.0.0 で追加）
- **現在:** 単独の `ConnectBlueprintPins` は型の昇格を受け付けますが、`ApplyBlueprintGraphEdit` の中のバッチは拒否します。Animation Blueprint と Material は、スキーマが不可能とするものだけを拒否して残りをエンジンに任せ、Conversation は変換ノードが要る接続を受け付けます。
- **2.0.0:** 変換が要る接続は、`AllowConversion: true` のときだけ行います。無ければ、呼び出しは `InvalidParams` を返し、拒否の文は必要な変換（挿入するノードの種類、または昇格させる型）を示します。行った変換は `Result` に載り、挿入したノードの `NodeId` と、型が変わったピンを伴います。`ApplyBlueprintGraphEdit` もこのパラメータを取ります。
- **移行:** ピンが期待する型を渡すか、変換のノードを自分で挿入してください。

### ⚠️ 破壊的変更: `ApplyBlueprintGraphEdit` は、接続の端を単独の接続コマンドと同じように書きます
- **現在:** 各端は、入れ子の `From` または `To` のオブジェクトで、ノード（`NodeId` または `NodeRef`）とピン（`PinName` または `PinId`）を持ちます。
- **2.0.0:** 端は、ほかの接続コマンドと同じキーを使います。`OutputNodeId` と `InputNodeId` とピンのキーです。
- **移行:** 2.0.0 の前にすることはありません。入れ子の形を受け付け続けるかどうかは、まだ決まっていません。決まったらこの項目に書きます。

### ⚠️ 破壊的変更: すでにあるリンクの接続と、無いリンクの切断は成功します
- **現在:** Dataflow は、入力ピンにリンクがあるとき、すでにあるリンクの接続を拒否します。`DisconnectBlueprintPins` は、無いリンクに `ExecutionFailed` を返し、Conversation は `NotFound` を返します。
- **2.0.0:** どちらも `Changed: false` で成功します。ノードやピンが無い切断は `NotFound` です。
- **移行:** これらの失敗で分岐しないでください。

### ⚠️ 破壊的変更: ピンの向きを推測しなくなります
- **現在:** Animation Blueprint は、指定した名前の出力ピンを先に探し、無ければ入力ピンを取ります。Blueprint の単独の接続は `Source*` と `Target*` を取り、どちらが出力かをスキーマが判断します。
- **2.0.0:** 向きはキー（`Output*` または `Input*`）で与え、名前から推測することはありません。推測に頼っていた呼び出しは動かなくなります。
- **移行:** 各ピンを、向きに合ったキーで渡してください。

### ⚠️ 破壊的変更: 削除できないノードの削除は `NotAllowed` です
- **現在:** エントリ・ルート・出力のノードの削除は、Blueprint（`DeleteGraphNode`）・Material・SoundCue・バッチ編集では `Conflict` を返し、Behavior Tree のルートでは `NotFound` を返します。確認の無いドメインもあります。
- **2.0.0:** 呼び出しは `NotAllowed` を返します。
- **移行:** `NotAllowed` で分岐してください。

### ⚠️ 破壊的変更: 書き込みが取り除いたリンクは `Result.RemovedLinks` にあります
- **現在:** 削除は、壊したリンクを `BrokenConnections`（Blueprint）・`RemovedEdges`（MetaSound と SoundCue）・`BrokenLinks`（バッチ編集）で報告します。ほかのドメインは何も報告しません。
- **2.0.0:** 3 つのキーは `Result.RemovedLinks` に置き換わり、要素は `Links` と同じです。
- **移行:** 2.0.0 へ移るときに `Result.RemovedLinks` を読んでください。

### ⚠️ 破壊的変更: 接続済みの入力ピンへの既定値の書き込みは `NotAllowed` です
- **現在:** Blueprint は `ExecutionFailed` を返し、Animation Blueprint の `SetAnimGraphNodeProperty` は何も言わずに書き込みを飛ばし、UAF・Control Rig・MetaSound・Niagara は確認しません。
- **2.0.0:** 呼び出しは `NotAllowed` を返します。
- **移行:** `NotAllowed` で分岐してください。

### ⚠️ 破壊的変更: ピンは 1 つの文字列ではなく、オブジェクトです
- **現在:** `ListUAFPins` と Control Rig の `ListPins` は、各ピンを `Name (Direction, CPPType)` の形の 1 つの文字列で返します。Animation Blueprint の `PinType` はカテゴリだけを持ち、PCG はピンを、型の無いラベルの文字列の配列で返します。
- **2.0.0:** ピンは、名前・識別子（ドメインによって ID・インデックス・パス）・向き・型を、別々のキーで持つオブジェクトです。1 つの文字列の形は削除し、Animation Blueprint と PCG のピンには足りなかったキーが加わります（2.0.0 で追加）。
- **移行:** その文字列の解析に頼ったコードを作らないでください。

### ⚠️ 破壊的変更: ツリーの読み取りは、すべてのノードに `ParentNodeId` と `ChildIndex` を付けます
- **現在:** `GetBehaviorTreeNodeList` は `ParentNodeGuid` と `Depth` を返し、兄弟の順序はありません。`GetBehaviorTreeSubtree`・EQS・Niagara は入れ子の形だけを返し、StateTree は `ParentStateId` と、順序が配列の位置である入れ子の形を返します。
- **2.0.0:** ツリーの読み取りは、各ノードが `ParentNodeId`（ルートは null）と、兄弟の中の順序である `ChildIndex` を持つ平らな一覧を返します。入れ子の形を返す読み取りも、各ノードに同じ 2 つのキーを付けます。今の親のキーは置き換わります。
- **移行:** 2.0.0 へ移るときに `ParentNodeId` を読んでください。

### ⚠️ 破壊的変更: 汎用 UI のグラフコマンドは、ドメインの `NodeId` を取ります
- **現在:** `SetGraphSelection` などの汎用のグラフコマンドは、エディタのグラフの `NodeGuid` を使います。Material（式の GUID）と Dataflow（ドメインの GUID）では、ドメイン自身の ID とは別の値で、`SetGraphSelection` は何にも一致しない ID を何も言わずに無視します。UAF・Control Rig・PCG はノードを名前で識別するので、そのノードはまったく渡せません。
- **2.0.0:** これらのコマンドは、ドメインの `NodeId` を取り、返します。
- **移行:** 2.0.0 へ移るときに、ドメインの読み取りコマンドが返す `NodeId` を渡してください。

### `AddState` は `AfterStateId` を省くと末尾に追加します
- **現在:** StateTree の `AddState` は、`AfterStateId` を省くと、ステートを先頭に追加します。
- **2.0.0:** 兄弟の中で最後にステートを追加します。呼び出しはこれまでどおり成功し、キーも変わりません。変わるのは結果の順序だけです。
- **移行:** 位置を保ちたいときは `AfterStateId` を渡してください。

### `RemovePCGGraphParams` が、消したパラメータを読むノードも消します
- **現在:** 消したパラメータを読む Get Parameter ノードは、グラフに残ります。
- **2.0.0:** パラメータと一緒にグラフから消え、そのグラフを使う生成済みの PCG コンポーネントは生成し直されます。
- **移行:** 同じ名前のパラメータを足し直す場合は、Get Parameter ノードと接続も足し直してください。

### `DragGraphNode` と `ConnectGraphPins` は非推奨です
- **現在:** `DragGraphNode` はグラフのノードをピクセルの差分で動かし、`ConnectGraphPins` はグラフエディタのタブで 2 つのピンを接続します。1.3.1 から、`EditorUIAutomation` に加えて `EditorUIAutomationExecute`（DefaultDenied）も要ります。付与すると任意の処理の実行を許すことになります。
- **2.0.0:** 2.0.0 で非推奨になります。名前は受け付け続けます。代わりに、各ドメインの移動と接続のコマンドを使ってください。パラメータと応答は 1.x のままで、このページの共通のグラフのキー（`NodeId`・`Output*` と `Input*` など）と `TabId` の新しい意味は当てはまりません。非推奨になるのは、すべてのドメインが移動と接続のコマンドを持つ版で、それまでは非推奨の印を付けません。非推奨になった後は、成功した呼び出しの `DeprecationWarning` が、ドメインごとに使うコマンドを示します。`MigrationTarget` は 1 つに決まらないので置きません。
- **移行:** 1.x 向けに書いた呼び出しは動き続けます。ドメインのコマンド（例: `ConnectBlueprintPins`）で接続してください。ノードを動かすには、Control Rig なら `SetNodePosition`、PCG なら `RepositionPCGNode` を使います。ほかのドメインでノードを動かすコマンドは、2.0.0 で追加されます。

## プロパティの読み書き

### ⚠️ 破壊的変更: 読み取りは `Value` を JSON の値で返します
- **現在:** `GetActorProperty`・`GetWorldSetting`・`GetAssetProperty`・`GetBlueprintDefault`・`GetProjectSetting`・`GetDataTableRow` は、`Value` を文字列で返します。エンジンのテキスト、または文字列の中の JSON です。参照を含む値は、テキストに戻ります。各ドメインのプロパティの読み取りには、それぞれの形があります。
- **2.0.0:** `Value` は JSON の値そのもので、形は以下の型ごとの定めに従います。文字列の中の JSON と、エンジンのテキストは使いません。
- **移行:** `Value` をテキストとして解析しているコードは、2.0.0 へ移るときに JSON を読むよう準備してください。

### ⚠️ 破壊的変更: 書き込みは `Value` を JSON で取り、エンジンのテキストは拒否します
- **現在:** `SetActorProperty`・`SetWorldSetting`・`SetAssetProperty`・`SetBlueprintDefault`・`SetProjectSetting`・`SetDataTableRow` は、値を `Value` のエンジンのテキスト、または `ValueJson` の JSON で取り、型によってどちらを受け付けるかが決まります。各ドメインのプロパティのコマンドは、値を 9 通りの方法で取ります。例えば、テキストの `PropertyValue`・JSON の `PropertyValue`・`Value`・`DefaultValue` です。
- **2.0.0:** 値は、`Value` の 1 つの JSON の値です。構造体を期待するところに `(X=1,Y=2)` のようなエンジンのテキストを書いたり、型の違う JSON の値を書いたりすると、`InvalidParams` を返し、何も変換しません（数値に文字列を渡しても、数値として読みません）。
- **移行:** 参照・構造体・コンテナは、コマンドが取るところでは `ValueJson` に書いてください（15 のコマンド。Subsonic のコマンドは、すでに JSON の `Value` を取ります）。`ValueJson` を 2.0.0 でも受け付け続けるかどうかは、まだ決まっていません。決まったらこの項目に書きます。

### ⚠️ 破壊的変更: 型は読み取りと書き込みで 1 つの形を持ちます
- **現在:** 同じ型の読み取りと書き込みが違います。マップは `{"A":1}` として読まれ `[{Key,Value}]` として書かれ、`TOptional` とデリゲートはテキストとして読まれ、真偽値は `"True"`、浮動小数点は `"9.5"` として読まれ、宣言されていない列挙値は `"(INVALID)"`、ビットフラグは `|` で結んだ 1 つの文字列として読まれ、`FGuid`・`FGameplayTag`・カタログの 17 の構造体型はテキストだけで、`FText` を書き戻すとキーが失われ、読んだ Instanced オブジェクトのパスを書き戻すとコピーができます。`FDateTime` と `FInstancedStruct` は読めますが書けません。
- **2.0.0:** 読み取りと書き込みに、形の 1 つの表を使います。真偽値は JSON の真偽値、整数と浮動小数点は JSON の数値（2^53 を超える 64 ビット整数は 10 進の文字列）、列挙は短い名前、構造体はメンバーのオブジェクト（書き込みは一部だけを与えてよく、残りは値を保ちます）、コンテナは配列で書き込みは全体を置き換え、マップは `[{"Key": …, "Value": …}]`、`TOptional` は `{"IsSet": …, "Value": …}`、デリゲートは `{"ObjectPath": …, "FunctionName": …}`、`FInstancedStruct` は `{"StructType": …, "Value": {…}}`、`FText` は文字列または `{"Namespace", "Key", "SourceString"}`、`FGuid` は 32 桁、`FGameplayTag` はその名前、`FDateTime` は ISO 8601 の文字列、参照は素のオブジェクトパスです（「識別子と参照」を参照）。読んだ値は、同じパスへ書き戻すと `Changed: false` で成功します。ただし、次の 4 つは断られます: マスクされた秘密の値（`"***"`）、有限でない浮動小数点の値、列挙に宣言の無い値、専用コマンドがあるか編集できないメンバーを含む構造体（そのメンバーを除けば、残りは書けます）。`FDateTime` と `FInstancedStruct` は書き込めるようになります（2.0.0 で追加）。
- **移行:** 2.0.0 へ移るときに、プロパティの値を組み立てたり解析したりするコードを更新してください。

### ⚠️ 破壊的変更: 空の参照は `null` です
- **現在:** 読み取りは空の参照に `"None"` を返し、書き込みは `null`・`""`・`"None"` を受け付けます。
- **2.0.0:** 読み取りは `null` を返します。空にできる型への `""` または `"None"` の書き込みは、`InvalidParams` を返し、`null` を案内します。
- **移行:** 参照は、今から `ValueJson: null` で空にしてください。

### ⚠️ 破壊的変更: `WriteInputForm` を削除します
- **現在:** 汎用コマンドの書き込みの要件は `WriteInputForm`（`TextOrJson`・`JsonOnly`・`None`）を報告し、値をどのフィールドに渡すかを示します。
- **2.0.0:** 値は常に JSON なので、このキーを削除します。
- **移行:** このキーで分岐しないでください。

### ⚠️ 破壊的変更: シーケンスの中の部品をプロパティのコマンドで書くには、Sequencer の Capability が要ります
- **現在:** `SetSectionProperty` は `SequencerPropertyEdit` を要求します。`SetAssetProperty` などの汎用のプロパティのコマンドは、そのコマンド自身の Capability で書きます（`SetAssetProperty` は `PropertyEdit`）。
- **2.0.0:** シーケンスを構成するオブジェクトには、Sequencer の Capability も要ります。対象は `SetSectionProperty`、共有のプロパティ経路を通って書くコマンド（`SetAssetProperty`・`SetBlueprintDefault` など）、そうしたオブジェクトを参照や instanced subobject プロパティに入れる書き込みです。これらの Capability はすべて `DefaultDenied` で、無い呼び出しは `CapabilityNotAvailable` を返します。
  - `SetSectionProperty` は、`SequencerPropertyEdit` に加えて `SequencerStructureEdit` が必要です。
  - セクションは `SequencerPropertyEdit` と `SequencerStructureEdit`、トラック・フォルダー・レイヤー・MovieScene とその時計・条件・イージング関数・Decoration は `SequencerStructureEdit`、タイムワープや再生速度のカーブ・チャンネルの上書きとその入れ物は `SequencerStructureEdit` と `SequencerKeyframeEdit`、キーの代理は `SequencerKeyframeEdit`、カスタムバインディングは `SequencerBindingEdit` が必要です。
  - 信頼するモジュールの外のクラスには `SequencerCustomTypeEdit` も必要です。一覧に無いエンジンのプラグイン（Niagara・Control Rig・Live Link など）と、エンジンのキーの代理も含みます。
  - 必要な Capability はクラスで決まるので、テンプレートシーケンスや ActorSequence コンポーネントなど、レベルシーケンス以外の中でも同じです。
  - 関数を選ぶ設定（`DirectorBlueprintConditionData`、Director Blueprint のバインディングの `DynamicBinding`、イベントのリピーターのセクションの `Event`）には、`SequencerFunctionBindingEdit`（2.0.0 で追加、`DefaultDenied`）も必要です。
- **移行:** 2.0.0 へ移るときに、拒否が示す Capability を `AllowedCapabilities` に追加してください。

### ⚠️ 破壊的変更: 複数のプロパティは配列で書きます
- **現在:** 複数のプロパティを書く呼び出しの引数は、名前をキーにしたオブジェクトです。そのキー自身は、4 つのコマンドでは `Properties`、4 つでは `Params`、2 つでは `Parameters`、1 つでは `InitialProperties` で、応答には 8 通りの形があります。例えば、`SetWidgetProperties` と `SetSlotProperties` が該当します。
- **2.0.0:** 引数は `Properties` で、`{PropertyPath, Value, Operation?, ElementIndex?, ElementKey?}` の配列です。応答は、引数と同じ順序で `Properties` を並べます。
- **移行:** 2.0.0 へ移るときに、呼び出しを更新してください。

### ⚠️ 破壊的変更: 知らない名前があると、バッチ全体を拒否します
- **現在:** `SetSlotProperties` は知らない名前を何も言わずに飛ばし、Niagara の `SetRendererData` はログに出すだけで、`SetSettingsValues` は `SkippedKeys` に並べ、`SetMultipleWorldConditionProperties` は `SkippedEdits` に並べ、PCG は `Warnings` の下のテキストに入れます。
- **2.0.0:** 1 つでも要素を拒否したら、何も書きません。`Result.Refused` が、拒否したすべての要素を `{PropertyPath, ErrorCode, Reason}` で並べ、応答の `ErrorCode` は、引数の順序で最初に拒否した要素のものです。成功した書き込みは、各要素の `Changed`・`PreviousValue`・`NewValue` を並べます。
- **移行:** 存在しない名前を送らないでください。`SkippedKeys` と `SkippedEdits` を読むのもやめてください。

### ⚠️ 破壊的変更: Runtime のダンプの値は同じ形を持ち、切った値には印が付きます
- **現在:** Runtime のダンプには、それぞれの形があります。例えば、空の参照は `"None"` で、コンテナは最初の 32 要素の `{Value, TotalCount, Truncated}`、マップは `[key, value]` の一覧、文字列は印なしで 1024 文字で切られ、SaveGame のエクスポートと Chooser のセルのコマンド（`ListChooserTableRows`・`GetChooserTableRow`・`SetChooserTableCell`）は、小文字で始まるキーと `_structType` を持つ `FJsonObjectConverter` の形を使います。
- **2.0.0:** 値は、上の形の表に従います。一覧の読み取りは、深さ・個数・長さで値を切ることがあり、切った値は、何も言わずに切られる代わりに、切ったことを示す印を持ちます。
- **移行:** 2.0.0 へ移るときに、これらのダンプを読むコードを更新してください。

### ⚠️ 破壊的変更: `AssertActorProperty`・`AssertWorldState`・`WaitForCondition` は、プロパティのパスと型付きの値を取ります
- **現在:** これらのコマンドは `PropertyName` と `ExpectedValue` を取り、値をテキストとして比べます。
- **2.0.0:** プロパティは `PropertyPath`、値は型付きの JSON の値です。
- **移行:** 2.0.0 へ移るときに、呼び出しを更新してください。`PropertyName` の改名は、「コマンド名とパラメータのキー」に載せています。

### ⚠️ 破壊的変更: バインディングのキーとパスは共通になります
- **現在:** 各ファミリーは、バインディングを独自の書き方で表します。StateTree は `SourceNodeId` と `SourceProperty`、`TargetNodeId` と `TargetProperty`（1 階層）、UMG は `WidgetName` と `PropertyPath`、MVVM は `Source` と `Destination` のオブジェクト、Subsonic は `ParameterName` または `EventTag` と `Index` と `PropertyName`、Chooser は `InputValue` と `Binding`・`ContextIndex`・`PropertyBindingChain` を使います。どれもパスの解析を共有せず、インデックスも受け付けません。
- **2.0.0:** ソースとターゲットのプロパティは、プロパティのパスと同じ文法の `SourcePropertyPath` と `TargetPropertyPath` です。ターゲットのプロパティしか持たないファミリーは `PropertyPath` を使います。ソースやターゲットのほかのキーは、`Source` または `Target` の接頭辞を持ちます（`Destination` ではありません）。
- **移行:** 2.0.0 へ移るときに、呼び出しを更新してください。

### ⚠️ 破壊的変更: バインディングの追加と削除は、どのファミリーでも同じ意味になります
- **現在:** すでにバインディングを持つターゲットへの追加は、StateTree・UMG・Subsonic・Chooser では何も言わずに置き換え、MVVM では重複を受け付けます。存在しないバインディングの削除は、StateTree では `Removed: true`、UMG では `ExecutionFailed`、MVVM と Subsonic では `NotFound` を返します。
- **2.0.0:** ターゲットが 1 つのバインディングを持つファミリーでは、すでにバインディングを持つターゲットへの追加は、`AllowReplace: true` を渡さない限り `Conflict` を返し、既存のバインディングを `Result.ExistingBindings` に並べます。すでにあるバインディングの追加と、存在しないバインディングの削除は、`Changed: false` で成功します。`NotFound` を返すのは、バインディングを持つはずのノード・ウィジェット・ビューモデルが存在しないときだけです。バインディングを置き換えたり削除したりした書き込みは、それらを `Result.RemovedBindings` に並べます。
- **移行:** 意図して置き換えるところでは `AllowReplace: true` を渡してください。存在しないバインディングについての失敗で分岐しないでください。

### ⚠️ 破壊的変更: `FInstancedStruct` のセルは `{"StructType": …, "Value": …}` です
- **現在:** `FInstancedStruct` を持つ Chooser のセルは、`{"_structType": "<struct path>", <fields>...}` のオブジェクトです。
- **2.0.0:** 上の表の形、`{"StructType": "<struct path>", "Value": {…}}` です。
- **移行:** 移るときに、これらのセルを読み書きするコードを更新してください。`_structType` の形を受け付け続けるかどうかは、まだ決まっていません。決まったらこの項目に書きます。

### ⚠️ 破壊的変更: 参照に入れる型にも、その分野の Capability が要ります
- **現在:** `SetAssetProperty` など同型のコマンドで参照へ書き込むクラスのうち、ドメイン自身の Capability（`PropertyReferenceEdit` に加えて `MaterialCustomTypeEdit` / `MaterialCustomNodeEdit`）を確かめるのは、`UAIP.Editor.Material` のものだけです。
- **2.0.0:** ほかの分野も、自分の型の Capability を求めます。型を判定する統合が使えない間は、その型を参照に入れる書き込みを断り、理由を `Result.Reason` で返します。構造体の中の値、ソフト参照、ピンと変数の既定値、CSV の値も確認します。`/Script/Engine` と `/Script/LiveLinkComponents` の外のコンポーネント（Niagara・UMG・Paper2D を含む）を参照に入れるには `ComponentCustomTypeEdit` が要ります。UAF でソフト参照のパスや型を選べる構造体を含み得る型には `UAFReferenceEdit` が要ります。`SetUAFPinValue` で単体の構造体ピンが参照を含む場合、空文字を送ると構造体の初期値を全欄に展開し、型検査後の値を保存して応答の成果物に載せます。先の資産が無いリダイレクタへの参照は、ハード参照でも断ります。 Niagara の `AddSetParameterEntry`・`AddSetParametersModule`・`AddUserVariables`・`SetStackInputData`・`SetRendererData`・`SetSystemData`・`SetEmitterData` を `Toolset.*` から直接呼ぶ場合も、委譲前に個別の UAIP コマンドと同じ型判定を行います。
- **移行:** 2.0.0 へ移るときに、拒否が示す Capability を付与してください。使えない統合が理由の拒否は、`UAIP.Core.ListIntegrations` で状態を確認してください。その分野で判定が必要な型へのソフト参照を書き込むときは、権限があっても先に型を読み込んでください。先の無いリダイレクタへの参照は、実際の資産を指すように直してください。

### ⚠️ 破壊的変更: ピンや変数の既定値が別の形で保存されることがあります
- **現在:** たとえば `SetPinDefaultValue` はピンの既定値を文字列で受け付けます。`AddBlueprintVariable` は参照の既定値を受け付けません。
- **2.0.0:** Blueprint・Control Rig・UAF の構造体のピンや、Control Rig・UAF の変数の既定値は、参照を完全なパスで保存することがあります。構造体の中の解決できないハード参照は空になることがあります。Blueprint の構造体のピンでは、コンパイルで中身が失われるため、中身がある `FInstancedStruct`・PropertyBag と値が入った `TOptional` を含む値を断ります。
- **移行:** 比べる前に、保存した値を読み直してください。Blueprint のピンではこれらの欄を空にしてください。`AddBlueprintVariable` と `SetBlueprintVariableDefault` で直接参照を指定するときは、完全なオブジェクトパスか `None` を使い、ハード参照の対象を先に読み込んでください。

### ⚠️ 破壊的変更: 型を判定する統合が使えない間は、そのオブジェクトへの書き込みを断ります
- **現在:** この拒否は 2.0.0 で加わります。
- **2.0.0:** 統合が判定する型（例: マテリアルの式や Control Rig）のオブジェクトへの、`SetAssetProperty` などの汎用のプロパティ書き込みは、その統合が使えない間、何も変える前に断り、理由を `Result.Reason` で返します。
- **移行:** 2.0.0 へ移るときに、`UAIP.Core.ListIntegrations` で統合の状態を確認し、返る内容に従ってください。

### ⚠️ 破壊的変更: オブジェクトを複製する書き込みには、連れてくる型の Capability が要ります
- **現在:** この拒否は 2.0.0 で加わります。
- **2.0.0:** 既存のオブジェクトを複製する書き込みは、複製に含まれる型と、その参照先の型が求める Capability を要求します。無いと断り、そのいずれかの型を判定する統合が使えない間も断ります。型を確かめられないソフト参照があるときも既定で断ります。
- **移行:** 2.0.0 へ移るときに、拒否が示す Capability を付与するか、クラスを指定して新しくオブジェクトを作り、要る値だけを書いてください。複製元に既にある、型を確かめられないソフト参照に限り、運用者が `DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` に `AllowUndeterminedReferencesInCopies=True`（2.0.0 で追加）を設定し、エディタを再起動して許可できます。

### ⚠️ 破壊的変更: デリゲートを束縛する書き込みには、束縛先の型の Capability が要ります
- **現在:** この拒否は 2.0.0 で加わります。
- **2.0.0:** デリゲートを束縛する書き込みは、束縛先のオブジェクトの型が求める Capability を要求します。無いと断り、その型を判定する統合が使えない間も断ります。
- **移行:** 2.0.0 へ移るときに、拒否が示す Capability を付与してください。使えない統合が理由の拒否は、`UAIP.Core.ListIntegrations` で状態を確認してください。

### ⚠️ 破壊的変更: `SetAnimNotifyProperty` は `Instanced` のプロパティに指定されたオブジェクトを複製します
- **現在:** プロパティ自体が `Instanced` のオブジェクト参照であるものに `Value` でパスを渡すと、そのオブジェクトがそのまま通知に入り、元の持ち主と共有されることがあります。クラスのパスは拒否します。
- **2.0.0:** オブジェクトのパスは通知の中へ複製し、クラスのパスは新しいオブジェクトを作り、`None` と空文字列はプロパティを空にします。クラスの既定のオブジェクトやアーキタイプのパス（このようなプロパティの `None` 以外の `DefaultValueText` を含む）は `InvalidParams` を返します。
- **移行:** 2.0.0 へ移るときに、このような `DefaultValueText` を書き戻している箇所ではクラスのパスを渡し、指定したオブジェクトをプロパティが指すことを前提にしないでください。

### ⚠️ 破壊的変更: 一部の Material Instance の設定を構造体や配列の中に含めて渡すプロパティ書き込みは断ります
- **現在:** `SetAssetProperty` などの汎用のプロパティのコマンドで、「ErrorCode と拒否」の Material Instance の項目に挙げた設定のどれかを含む `NaniteOverrideMaterial`・`LightmassSettings`・`ScalarParameterValues` の値を渡すと成功します。
- **2.0.0:** `InvalidParams` と `Result.Reason: PropertyHasDedicatedCommands` で断ります。文字列で渡した構造体は、全メンバーを含むものとして扱います。`LightmassSettings` の `DiffuseBoost` のように、ほかのメンバーだけを持つ JSON オブジェクトは引き続き受け付けます。
- **移行:** 2.0.0 へ移るときに、`SetMaterialInstanceOverrides`（2.0.0 で追加）を使うか、対象のメンバーを外した構造体を JSON オブジェクトで渡してください。読み取った `AtlasData` を含む `ScalarParameterValues` の値も断るので、`AtlasData` を省くか、`SetMaterialInstanceCurveAtlasParameter`（2.0.0 で追加）でカーブを選んでください。

### ⚠️ 破壊的変更: 選んだカーブが失われる Material Instance の `ScalarParameterValues` の置き換えは断ります
- **現在:** 配列を置き換える書き込みは、カーブアトラスのパラメーターで選んだカーブが消えたり別のパラメーターに移ったりする場合も成功します。要素を並べ替える、途中の要素を抜く、先頭に足す場合などです。
- **2.0.0:** `InvalidParams` と `Result.Reason: CurveSelectionWouldBeLost` で断り、`Result.SuggestedCommands` に `SetMaterialInstanceCurveAtlasParameter`（2.0.0 で追加）が入ります。
- **移行:** 2.0.0 へ移るときに、各要素の位置と `ParameterInfo` を保って `AtlasData` を省くか、`SetMaterialInstanceCurveAtlasParameter` でカーブを選んでください。

## 待機・ジョブ・シナリオ

### ⚠️ 破壊的変更: `TimedOut`・`Aborted`・`NotExecuted` は `WorkAfterTimeout` に置き換わります
- **現在:** 期限で止まるコマンドは、それぞれの名前のキーでそう伝えます。`WaitForCondition` と `RunFunctionalTest` は `Data.TimedOut: true` を返し（1.3.0 で追加）、`RunEditorPythonScript` は中止したときに `Data.Aborted: true` を返し、キューでの待ちが尽きたコマンドは `NotExecuted: true` を返します。メッセージだけで伝えるコマンドもあります。例えば、`AcquireItems` です。
- **2.0.0:** 3 つのキーを削除します。期限は、`ErrorCode: Timeout` と `Result.WorkAfterTimeout` から読みます。値は、`NotStarted`（何も始めなかった）・`Stopped`（作業を止めた、またはコマンドが待っただけ）・`StillRunning`（エディタが続けている）のいずれかです。`StillRunning` で、あとから結果を確かめられるコマンドがあるときは、`Result.SuggestedCommands` がそれを示します。期限の前に観測した値は、`Result` に入ることがあります。`WaitForPendingInteraction` は非推奨で、1.x の応答のままです。`WorkAfterTimeout` は `UAIP.Core.WaitForJob`（2.0.0 で追加）が返します（「1 つのファミリーのジョブを問い合わせ・取り消し・待機するコマンドは非推奨です」を参照）。
- **移行:** `ErrorCode` で分岐してから、`WorkAfterTimeout` を読んでください。「ErrorCode と拒否」も参照してください。

### ⚠️ 破壊的変更: 期限を表すキーと、これらのコマンドの経過時間のキーは置き換わります
- **現在:** `RunFunctionalTest` は、期限が切れたレポートの `Result` に `"TimedOut"` を書きます。`WaitForCondition` と `FindGameplayTagReferencers` の成果物は `TimedOut` を持ち、`WaitForWidget` の成果物は `TerminationReason: "TimedOut"` を持ちます。`RunEditorPythonScript` は `Aborted` と `NotExecuted: false` を返し、キューでの待ちが尽きたコマンドは `NotExecuted: true` を返します。`FillForm` と `WaitForWidget` の `ElapsedSeconds` は文字列で、この種のほかのコマンドは `ElapsedMs`・`ElapsedSec`・`ExecutionTimeSec`・`WaitedSeconds` を使います（例: `WaitSeconds`・`CompileLiveCoding`・シェーダーの待機・`RunGauntletTest`）。
- **2.0.0:** `RunFunctionalTest` のレポートの `Result` は `"Timeout"` です。`TimedOut` のキー、`TerminationReason: "TimedOut"`、`Aborted`、`NotExecuted` は削除します（一致したときの `TerminationReason: "Matched"` は残ります）。キューでの待ちが尽きたコマンドは `WorkAfterTimeout: NotStarted` を返します。経過時間はすべて `ElapsedSeconds` で、小数を持てる秒の数値です。`RunAutomationTest`・`RunAutomationSpec`・`RunRuntimeAutomationTest` のレポートの中の、1 テストの時間は変わりません。
- **移行:** これらのキーの代わりに `ErrorCode: Timeout` と `WorkAfterTimeout` を読み、`ElapsedSeconds` は数値として読んでください。

### ⚠️ 破壊的変更: Toolset のコマンドと `LoadPrimaryAsset` の期限切れの `Result` は object です
- **現在:** `Toolset.*` コマンドや `LoadPrimaryAsset` が期限切れになると、`Result` は `null` です。
- **2.0.0:** `Result` は `WorkAfterTimeout` を持つ object です。`Toolset.*` コマンドの期限切れは常に `StillRunning` で、`SuggestedCommands` は付きません。
- **移行:** `null` の `Result` を、期限切れの印として扱わないでください。

### ⚠️ 破壊的変更: シナリオは、期限切れになったステップを再試行しなくなります
- **現在:** 期限切れになって `ExecutionFailed` を返したステップ（例: `LoadMap`・`CompileNiagaraSystem`・GameFeature プラグインの作成・`WaitForCondition`）は、ステップに再試行が設定されていれば再試行されます。
- **2.0.0:** これらのステップは `Timeout` を返し、シナリオは `WorkAfterTimeout` の値によらず `Timeout` を再試行しません。ステップは失敗し、シナリオは止まります。今まで成功を返していたステップが `Timeout` を返すようになったもの（例: `WaitForShaderCompilation`）も、同じようにステップが失敗します。何かを始めたステップを二重に実行せず、再試行でステップに宣言した期限を超えて待たないためです。
- **移行:** ステップの期限を延ばすか、あとのステップに状態を確かめるコマンド（`Result.SuggestedCommands` が示すもの）を置いてください。

### ⚠️ 破壊的変更: 応答の待ちが尽きたことは、どの経路でも同じ形で報告します
- **現在:** 形は経路によって違います。HTTP は `ErrorCode: ExecutionFailed` の 408 を返し、MCP は HTTP 200 の JSON-RPC エラー -32000（「rate limit exceeded」の番号）を返し、WebSocket は `{"Event":"CommandTimeout","RequestId": …}` を送って、あとから届く完了を捨てます。
- **2.0.0:** 応答待ちの期限が先に来ると `ErrorCode: Timeout` と `Result.WorkAfterTimeout: StillRunning` が返ります。期限が切れてもコマンドは中断されません。期限切れ、完了、ダイアログの中間応答のいずれかを受け取った後、同じ要求に二度目の返信はありません。HTTP のコマンドで `Timeout` が返るときは 408 から 504 に変わります。直結 MCP は HTTP 200 で元の JSON-RPC の `id` を返します。`result.content[0].text` を JSON として読みます。すべてのコマンドで `result.isError` は成功時 false、失敗時 true です。流量制限は引き続き JSON-RPC エラーです。Rust ブリッジでは外側の `isError` を確認し、外側の `content[0].text` を JSON として読むと元の `result` が得られます。さらにその `content[0].text` を JSON として読むとコマンド応答が得られます。ブリッジは期限切れで再送しません。WebSocket は `CommandTimeout` に代わり、元の `RequestId` で `Event: CommandResponse` を送ります。応答待ちは引き続き 12 秒です。
- **移行:** 必要なら再送できるのは `ErrorCode: Timeout` と `Result.WorkAfterTimeout: NotStarted` の両方を確認した場合だけです。`Stopped` でも変更が残ることがあります。`StillRunning` は未着手・実行中のどちらもあり得ます。いずれも再送を控え、対象や成果物を確認してください。旧 408、旧 MCP の -32000、旧 WebSocket の `CommandTimeout`、本文なしの 504、状態不明や切断でも同様です。番号だけでは実行の有無は分かりません。`exec.py` は通常実行とシナリオの両方で、旧 HTTP 408（本文を問わず）または 504 と本文の `ErrorCode: Timeout` の組み合わせを受け取ると、終了コード 4 を返します。本文なしの 504 は一般エラーです。

### ジョブの ID は GUID です
- **現在:** LiveLink は録画の `RecordingId` を連番で返し、audit・PoseSearch・検証・インタラクションのジョブの ID はハイフンを持ちます。
- **2.0.0:** ジョブの ID は、ハイフンなしの 16 進 32 桁の GUID で、ほかの識別子と同じ形です（「識別子と参照」を参照）。1 つのファミリーの非推奨のコマンド（下を参照）は、1.x のパラメータでこの形の ID を受け付けます。
- **移行:** ジョブの ID は、中身を見ない文字列として扱ってください。

### ⚠️ 破壊的変更: ジョブの状態は 5 つの値のどれかです
- **現在:** 各ファミリーが独自の状態を持ちます。例えば、audit には `Preparing`、PoseSearch には `Succeeded`、検証には `Preparing`・`Enumerating`・`Normalizing`・`Validating`・`Finalizing`・`Aborted`、インタラクションには `AwaitingUser` と `Cause`、トレース解析には `Extracting`、HLOD は `BuildStatus` を報告し、再起動には `Scheduled`・`CloseRetrying`・`Declined`・`ExitStarted`、キャプチャには `Recording` と `Stopped` があり、LiveLink は `IsRecording` を報告します。
- **2.0.0:** `State` は `Pending`・`Running`・`Completed`・`Failed`・`Cancelled` で、最後の 3 つは終了の状態です。ファミリーごとの段階は `Phase` に載せ、`Failed` と `Cancelled` は `Reason` を持ちます。受領の応答と状態の応答は、常に `JobId`・`JobKind`（ファミリーの名前）・`State`・`StopRequired` を持ちます。1 つのファミリーの非推奨のコマンド（下を参照）は、1.x の状態のままです。
- **移行:** 2.0.0 へ移るときに、ジョブの状態を読むコードを更新してください。

### 1 つのファミリーのジョブを問い合わせ・取り消し・待機するコマンドは非推奨です
- **現在:** 各ファミリーが、ジョブの問い合わせと取り消しのコマンドを持ち、インタラクションは待機のコマンドも持ちます。`GetAssetAuditStatus`・`GetPoseSearchDatabaseIndexBuildStatus`・`GetValidationJobStatus`・`CancelValidationJob`・`GetPendingInteractionStatus`・`CancelPendingInteraction`・`WaitForPendingInteraction`・`GetTraceAnalysisStatus`・`GetHLODBuildStatus`・`CancelHLODBuild`・`GetRestartStatus`・`CancelLiveLinkRecording` です。すべてのファミリーのジョブを一覧にするコマンドはありません。これらのコマンドの一部は、ジョブの結果（PoseSearch・インタラクション・再起動）や進み具合（audit・検証・トレース解析）も返します。
- **2.0.0:** 2.0.0 で非推奨になります。名前は受け付け続けます。代わりに、`UAIP.Core.GetJobStatus`・`UAIP.Core.CancelJob`・`UAIP.Core.ListJobs`・`UAIP.Core.WaitForJob`（2.0.0 で追加）を使ってください。パラメータと応答は 1.x のままで、このページの共通のジョブのキーと状態は当てはまりません。ただし、ID のパラメータは、2.0.0 の開始のコマンドが返す `JobId` も受け付けます。非推奨になるのは、共通のコマンドと、PoseSearch・インタラクション・再起動ではファミリーの結果を返すコマンド（2.0.0 で追加。名前は決まり次第ここに書きます）がそろう版で、それまでは非推奨の印を付けません。`MigrationTarget` は `UAIP.Core.GetJobStatus`・`UAIP.Core.CancelJob`・`UAIP.Core.WaitForJob` のどれかで、状態のコマンドが結果を返していた 3 つのファミリーでは、`DeprecationWarning` が結果を返すコマンドも示します。`UAIP.Core.WaitForJob` は `JobId` と `TimeoutSeconds` を受け取り、ジョブが終わるまで待って、`UAIP.Core.GetJobStatus` と同じ応答を返します。待ちが尽きたときは `WorkAfterTimeout: StillRunning` を伴う `Timeout` を返し、ジョブは取り消しません。共通の状態の応答は、作業の件数を数えるファミリーでだけ `ProcessedCount` と `TotalCount` を持ちます。`GetLiveLinkRecordingStatus` は非推奨になりません。UAIP を通さずに始めた録画も報告するためです。
- **移行:** 1.x 向けに書いた呼び出しは動き続けます。2.0.0 へ移るときに、ジョブの問い合わせ・取り消し・待機は共通のコマンドで行い、結果はファミリーのコマンドで読んでください。

### ⚠️ 破壊的変更: 別のジョブを置き換えたジョブは `ReplacedJobId` を報告します
- **現在:** `StartValidationJob` は、ジョブを置き換えたときに `ReplacedPreviousJob: true` を返し、置き換えられたジョブは `Aborted` で終わります。
- **2.0.0:** 受領の応答が `ReplacedJobId` を持ち、置き換えられたジョブは `Reason: Replaced` を伴う `Cancelled` になります。
- **移行:** 2.0.0 へ移るときに `ReplacedJobId` を読んでください。

### ⚠️ 破壊的変更: 終わったジョブの取り消しと停止は成功します
- **現在:** 例えば、終わったジョブに対して、`CancelHLODBuild` は `ExecutionFailed` を返し、LiveLink の録画のコマンドは `NotAllowed` を返します。
- **2.0.0:** `UAIP.Core.CancelJob`（2.0.0 で追加）とファミリーの停止のコマンドは成功し、実際の `State` を返します。受け付けた取り消しで、作業がまだ止まっていないときは、成功して `Running` を返します。`CancelHLODBuild` と `CancelLiveLinkRecording` は非推奨で、1.x の振る舞いのままです（前の項目を参照）。
- **移行:** これらの失敗で分岐しないでください。

### ⚠️ 破壊的変更: シナリオのステップの参照は、ステップの結果のキーに従います
- **現在:** ステップは、`${StepName.Data.<pointer>}` または `${StepName.Data}` で参照します。
- **2.0.0:** 参照は `${<StepName>.<path>}` で、パスはステップの結果のキー（例: `Success`・`ErrorCode`・`Result.<…>`）に従います。`${Variables.<key>}` は残ります。解決できない参照は、`InvalidParams` でステップを失敗させ、再試行しません。
- **移行:** `${StepName.Data…}` を受け付け続けるかどうかは、まだ決まっていません。決まったらこの項目に書きます。

### ⚠️ 破壊的変更: シナリオは単独のコマンドと同じエンベロープを返します
- **現在:** 応答は `Status`（`Completed`・`Failed`・`TimedOut`）と `AllStepsSucceeded` を持ち、シナリオ全体の失敗は、`__error__` または `__session_ended__` という名前のステップとして現れます。
- **2.0.0:** 応答は、最上位の `Success`・`ErrorCode` と、試した順序の `Result.StepResults` を持ちます。`Status` と `AllStepsSucceeded` は削除し、`__error__` と `__session_ended__` のステップも削除します。`Success` は、すべてのステップが成功したときだけ true です。`Result.TotalStepCount` は要求したステップの数を、`Result.StoppedAtStep` は止まったステップを示します。`ErrorCode` は、`Reason: StepFailed` を伴う `ExecutionFailed`、`Reason: StepTimeout` または `ScenarioTimeout` を伴う `Timeout`、不正な要求への `InvalidParams`、別の実行が枠を持っているときの `TooManyRequests`、入口が有効でないときの `PolicyViolation`、`Reason: SessionEnded` を伴う `NotAllowed` です。各ステップの結果も、`AttemptCount`・`ElapsedSeconds`・`Result` を持ちます。
- **移行:** 2.0.0 へ移るときに、`Status` と `AllStepsSucceeded` の代わりに `Success` と `ErrorCode` を読んでください。

### ⚠️ 破壊的変更: シナリオは成果物を `ArtifactIds` ではなく `Artifacts` で返します
- **現在:** 各ステップの結果と最上位は、成果物の ID の文字列の配列 `ArtifactIds` を持ちます。
- **2.0.0:** 単独のコマンドの `Artifacts` と同じ要素（`ArtifactId`・`FilePath`・`Type`・`SizeBytes`）の `Artifacts` を持ち、`ArtifactIds` は削除します。両方を返す期間は設けません。ステップの参照 `${<StepName>.Artifacts[<n>]}` の形は変わりません。
- **移行:** 2.0.0 へ移るときに、`Artifacts` の要素の `ArtifactId` を読んでください。

### 拒否されたシナリオは、どの入口でも同じ形で報告します
- **現在:** 不正な要求は、MCP では `ErrorCode` の無い JSON-RPC エラー -32602 を返し、受け付けのときに拒否された要求は、HTTP では HTTP 200 を返します。セッション ID の読み方も、入口によって違います。
- **2.0.0:** すべての入口（HTTP・MCP・WebSocket・コマンドライン）が、同じ要求を受け取り、前の項目のエンベロープを返し、不正な要求には `InvalidParams` を返します。HTTP のステータスなどの詳細の決め方は、決まり次第ここに足します。
- **移行:** `ErrorCode` は、トランスポートの形ではなく、エンベロープから読んでください。

## Capability と ini の設定

### ⚠️ 破壊的変更: `ToolsetEditDuringPlaySession` を削除し、`[UAIP.SafetyPolicy]` の 1 つの設定が代わりになります
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** Capability `ToolsetEditDuringPlaySession` は、Play または Simulate のセッション中に、`Toolset.*` コマンドがエディタを変更することを許します。無ければ拒否されます。
- **2.0.0:** `[UAIP.SafetyPolicy]` に設定を加えます。それを有効にすると、`UAIP.*` コマンドと公式の Toolset のツールの両方が、Play または Simulate のセッション中にエディタを変更できます。セッション中に壊れるコマンドは、拒否のままです。設定の追加と `ToolsetEditDuringPlaySession` の削除は 2.0.0 で行い、両方が存在する期間はありません。キーと行の形式は、まだ決まっていません。
- **移行:** 設定が `ToolsetEditDuringPlaySession` を付与しているなら、2.0.0 へ移るときに新しい設定へ置き換えてください。そうしないと、Play セッション中の変更は拒否されます。

### Capability の名前は 1 つの型に従います
- **現在:** 名前は 1 つの型に従っていません。`Runtime` と書かない Runtime の Capability があり、名詞だけの名前があり、言い回しや単数・複数もまちまちです。
- **2.0.0:** 名前は 1 つの型に従います。型は、機能の名前、対象（機能そのものが対象なら省きます）、動詞の順です。Runtime ドメインの Capability は `Runtime` で始まります。`RuntimeInspect` と `RuntimeCapture` は Runtime 全体を指すため、機能の名前を持ちません。102 個の Capability を改名します（下の表）。旧名 1 つは新名 1 つに対応し、既定は変わりません。
  - 旧名は `AllowedCapabilities`、`DeniedCapabilities`、ロールの `DeniedCapabilities` で引き続き受け付けます。廃止する期限は決めていません。
  - ある行が Capability を許可し、別の行が拒否している場合は、それぞれをどちらの名前で書いても拒否が勝ちます。旧名で書いた許可は、その名前が新名 1 つに解決できるときだけ効きます（表の名前はすべて解決できます）。
  - 応答、拒否文、一覧には、新しい名前だけが出ます。
  - エディタは起動時に旧名を警告し、`ReloadCapabilities` は許可と拒否が同じ Capability に当たる組を警告します。`QueryCapabilities` と `ReloadCapabilities` は、設定に残っている旧名を `DeprecatedCapabilityNames`（`Name`・`StatedIn`・`MigrationTarget`・`MigrationTargetAlsoStated`）で返します。
  - `-uaip-reject-deprecated-aliases` は Capability の別名には効きません。
- **移行:** ini ファイルを動かし続けるために必要なことはありません。行を書き換えるときは、すべての ini の層を同時に書き換えてください。`-` の行は同じ綴りの `+` の行しか打ち消さず、UAIP はこの食い違いを検出できません。1.x に戻す可能性がある場合は、1.x が新しい名前を知らないため、両方の名前を書いてください。DefaultAllow の 9 件は、新しい名前だけで書いた拒否が 1.x では効きません。応答から読んだ名前を、コードに書いた旧い名前と比べないでください。

旧名と新名の一覧:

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

### ⚠️ 破壊的変更: 省略の理由の値 `BlackboardValueReadRequired` は `RuntimeBlackboardValueReadRequired` になります
- **現在:** `DumpBehaviorTreeState` などは、Behavior Tree のノードの説明や判定を Blackboard の値のために省いた理由として、`DescriptionOmittedReason` / `VerdictUnknownReason` に `BlackboardValueReadRequired` を返します。
- **2.0.0:** 代わりに `RuntimeBlackboardValueReadRequired` を返します。旧い値は返しません。値には別名の仕組みがありません。
- **移行:** この値で分岐するスクリプトやコードは、2.0.0 へ移るときに新しい値と比べるように直してください。

### Capability を宣言・判定する C++ の拡張
- **現在:** `CapabilityNames` の定数と拡張のコードは、1.x の名前を使います。
- **2.0.0:**
  - 改名した Capability の定数は、値だけでなく識別子も変わる（例: `RuntimePIEControl`）ため、旧い識別子を使うコードはビルドできません。
  - `UAIPEditorEngineManagement` の `LogVerbosityEdit` は削除します（`UAIP::Runtime::EngineManagement::CapabilityNames::RuntimeLogVerbosityEdit` を使い、`UAIPRuntimeEngineManagement` への依存を追加してください）。`UAIPRuntimeWorld` の `CVarInspect` の定数、`ConversationCrossGraphLink`、`FCapabilityRegistry::RegisterDeprecated` と `IsDeprecated` も削除します。`EditorWindowStateControl` は `UAIP::Editor::Workspace` から `UAIP::Editor::Shared` へ移ります（`UAIPEditorShared` への依存を追加してください）。
  - `FSafetyPolicy::IsCapabilityAllowed` と `FRoleGate::IsDenied` は、ゲームスレッドからのみ呼び出せます。
  - `FCapabilityRegistry::RegisterWithAliases(Name, DefaultPolicy, Aliases[, OwnerId])` と `FRoleGate::GetDeniedCapabilities()` を追加します。
  - 拡張が文字列で宣言・要求する旧名は、警告を出して新名として扱います。
  - 自前の Capability の名前が新名と同じ場合は、同じ Capability になります。旧名を `Register` で独立した Capability として登録した場合、許可は書いた名前だけに、拒否は両方に効き、エラーがログに出ます。
- **移行:** 2.0.0 に対して再ビルドし、旧い定数を置き換えてください。Capability は既定と一緒に登録し、自前の名前を表と照らし、応答の名前を旧名と比べないでください。

### 一部の制限は、フラグと Capability の間で移ります
- **現在:** 制限には、`[UAIP.SafetyPolicy]` のフラグで開くものと、Capability で開くものがあります。
- **2.0.0:** 誰が呼ぶかによる制限は `DefaultDenied` の Capability になり、環境のモードによる制限は、それを開くフラグのままです。どの制限がどう移るかは、決まり次第ここに足します。一覧は 2.0.0 の changelog にあります。
- **移行:** 2.0.0 の前にすることはありません。

### ⚠️ 破壊的変更: `QueryCapabilities` は `NotInThisEdition` を `UnavailableDetail` で報告します
- **現在:** `IncludeUnavailable: true` のとき、エディションが提供しない Capability の `RegisteredCapabilities` の要素は、`UnavailableReason: "NotInThisEdition"` を持ちます。
- **2.0.0:** 代わりに `UnavailableDetail: "NotInThisEdition"` を持ち、両方を返す期間は設けません。
- **移行:** 2.0.0 へ移るときに `UnavailableDetail` を読んでください。

### 3 つの `[UAIP.SafetyPolicy]` の設定で、ファイルのコマンドが読む・書く・スクリプトを実行する場所を広げられます（2.0.0 で追加）
- **現在:** MetaHuman の顔の DNA のコマンドは、プロジェクトのディレクトリの中の `.dna` ファイルを読みます。`ExportFBXFromRig` は、渡したどのパスにも書き出し、`SequencerFBXExport` が要ります。場所を広げる設定はありません。
- **2.0.0:** 場所は既定で決まっていて、3 つの設定で広げます。`AdditionalReadDirectories` は、ファイルを読む場所を広げます（DNA のコマンドと Groom の再取り込み。既定はプロジェクトです）。`AdditionalWriteDirectories` は、`ExportFBXFromRig` が書き出せる場所を広げます（既定は `Saved` フォルダです）。`AdditionalPythonScriptDirectories` は、`ScriptPath` がスクリプトを実行できる場所を広げます（既定は `Content` フォルダです）。読み取りのために開けた場所には、書き込みもスクリプトの実行もできず、逆も同じです。応答では、運用者が開けた場所は `<path>` と表示されます（ホームディレクトリの下のように印のある場所は、印つきのままです）。渡したパスを使い続けてください。`AnalyzeTrace` の `ExternalTraceDirectory` と `AllowExternalTraceAnalysis` は今のままです。
- **2.0.0（値の書き方）:** フォルダは、区切りを `/` 1 つにして、`+AdditionalReadDirectories=D:/Shared/Assets` のように書きます。値の末尾に `\` を付けず、`//` を書かないでください。ini の読み取りは `//` から後ろをコメントとして警告なしで捨てるので、`D:/Data//Private` と書くと `D:/Data` 全体が開きます。フォルダのフルパスでない値（`D:/` のようなドライブの直下、ネットワークのパス、相対パス、印つきの形、空の値、`..` や Windows が禁じる文字を含む値）は、エディタの起動時に、設定の名前と値の位置を示す警告をログに出して無視します。値そのものはログに出ません。
- **2.0.0（反映の時期）:** 設定はエディタの起動時に読みます。変えたらエディタを再起動してください。`ReloadCapabilities` では反映されません。
- **移行:** プロジェクトの外のファイルを渡すときや、`Saved` の外へ FBX を書き出すときは、対応する設定にそのフォルダを足してください。スクリプトは `AdditionalPythonScriptDirectories` と `ScriptPath` を使います。

### ⚠️ 破壊的変更: 一部の `UAIP.*` コマンドは、必要な Capability が増えます
- **現在:** `FocusOnActors` には `EditorViewportControl` が必要です。`SetBodyMassScale` と `SetBodyPhysicsMode` には `PhysicsBodyEdit` が必要です。`AddViewModelProperty` には `ViewModelBindingEdit` が必要です。
- **2.0.0:** `FocusOnActors` は、UE 5.8 以前で `EditorInspect` も必要です。`SetBodyMassScale` と `SetBodyPhysicsMode` は `PhysicsAssetEdit` も必要です。`AddViewModelProperty` は `BlueprintVariableEdit` と `BlueprintGraphEdit` も必要です。
- **移行:** これらを呼ぶセッションに、増える Capability を付与してください。`EditorInspect` は既定で許可されているので、拒否している場合だけ影響します。

### ⚠️ 破壊的変更: エディタの自動テストの実行には `EditorAutomationTestExecute` も必要になります
- **現在:** `UAIP.Editor.Execution.RunAutomationTest` と `UAIP.Editor.Execution.RunAutomationSpec` は、`EditorExecution`（DefaultAllow）だけを要求します。
- **2.0.0:** どちらのコマンドも、`EditorExecute`（`EditorExecution` の 2.0.0 での名前）に加えて、`EditorAutomationTestExecute`（`DefaultDenied`、2.0.0 で追加）を要求します。両方の許可がそろっていない要求は、対象のテストを列挙する前に拒否されます。一覧取得や状態確認のコマンド（`DiscoverAutomationTests`・`ListAutomationTests`・`GetAutomationTestStatus`）と、Runtime の自動テストのコマンドは変わりません。
- **移行:** エディタの自動テストを実行するセッションがある場合は、2.0.0 へ移るときに `Config/DefaultUAIP.ini` の `[UAIP.SafetyPolicy]` へ `+AllowedCapabilities=EditorAutomationTestExecute` を追記してください（設定の反映にはエディタの再起動または Capability の再読み込みが必要です）。

## アーティファクト

### ⚠️ 破壊的変更: `SessionId` の無い `GET /uaip/artifacts/:id` は拒否されます
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `SessionId` の無い要求にも、`Deprecation` ヘッダーを付けて応答します。
- **2.0.0:** `SessionId` の無い要求は、404 ではなく、HTTP 400 と `ErrorCode: InvalidParams` で拒否されます。
- **移行:** 成果物を作るコマンドと取得の両方に `SessionId` を渡してください。MCP Bridge は、セッションを持っているときは常に送ります。2.0.0 の動作を試すには、エディタを `-uaip-require-artifact-session-id` で起動します。

### ⚠️ 破壊的変更: `OpenAsset` と `NormalizeEditorLayout` の成果物の `ActiveTabId` は、レイアウトの識別子です
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `ActiveTabId` はアセットパスを持ち、その隣に `ActiveAssetPath` と `DeprecatedFields` があります。
- **2.0.0:** `ActiveTabId` は、`DumpEditorState` と同じく、フォーカスのあるタブの Slate のレイアウト識別子を持ち、`DeprecatedFields` は空です。`ActiveAssetPath` は残ります。
- **移行:** `ActiveTabId` の代わりに `ActiveAssetPath` を読んでください。2.0.0 の動作を試すには、エディタを `-uaip-active-tab-id-as-layout-id` で起動します。

### 2 つの試用のスイッチは削除します
- [1.3.0 で告知](changelog.md#uaip-plugin-130--2026-11-26)
- **現在:** `-uaip-require-artifact-session-id` と `-uaip-active-tab-id-as-layout-id` は、値を取らず ini の設定も持たないコマンドラインのスイッチです。1.x のリリースだけに用意しています。
- **2.0.0:** どちらも削除します。上の 2 つの項目の動作が、唯一の動作になります。
- **移行:** 2.0.0 へ移るときに、起動のコマンドラインから外してください。

### ⚠️ 破壊的変更: 成果物の `Type` は `Image`・`Json`・`Text`・`Binary` です
- **現在:** `Type` は `Image`・`Json`・`Log`・`Report`・`Bundle`・`Trace` で、成果物のフォルダは、用途にちなんで `Dumps`・`Screenshots`・`Logs`・`Reports`・`Traces` などと名付けられています。
- **2.0.0:** `Type` は中身の読み方を表し、フォルダは `Type` と同じ名前です。ログは `Text`、レポートとバンドルのマニフェストは `Json`、トレースは `Binary`、CSV は Content-Type `text/csv` の `Text` です。取得の Content-Type は拡張子から決めます。例えば、`ExportDataTableToCSV`・`ImportDataTableFromCSV`・`RunAutomationTest`・`RunGauntletTest`・`AnalyzeTrace` が該当します。
- **移行:** `Log`・`Report`・`Bundle`・`Trace` で分岐しないでください。拡張子か中身を読んでください。

### 成果物のファイル名は `<CommandName>-<ArtifactId>.<extension>` です
- **現在:** 名前の作り方は 1 つではなく、成果物によっては、コマンドの名前が登録された名前ではありません。
- **2.0.0:** 名前は、保存を求めたコマンドの登録された名前・`ArtifactId`・拡張子です。`FilePath` は、これまでどおり、成果物にアクセスするためのパスではありません。
- **移行:** 成果物は、ファイル名ではなく `ArtifactId` で取得してください。

### ⚠️ 破壊的変更: バンドルのマニフェストは `Json` で、メンバーは `Role` を持ちます
- **現在:** バンドルを返すコマンドは、`Json` の型を持たないマニフェストを返します。例: `CheckpointCapture`・`LoadMap`・`StartPIE`、DataTable・Enhanced Input・Execution のコマンド。
- **2.0.0:** マニフェストは、`Type: Json` を持つ `Artifacts[]` の最後の要素です。バンドルに属する各成果物は、`Artifacts[]` の要素に `Role` を持ちます。`Pre`・`Post`・`Report`・`Log`・`Audit`・`Result`・`Snapshot`・`Payload`、マニフェスト自身は `Manifest` です（`Role` は 2.0.0 で追加）。
- **移行:** マニフェストが返るようになったら、`Role: Manifest` で見つけてください。

### ⚠️ 破壊的変更: HTTP の成果物の一覧は PascalCase のキーを使います
- **現在:** `GET /uaip/sessions/{sessionId}/artifacts` が返す一覧は、`artifacts`・`artifactId`・`type`・`commandName`・`sessionId`・`description` を使い、`GetArtifact` はサイズを `TotalBytes` で返します。一覧にはサイズも作成時刻もありません。
- **2.0.0:** キーは `Artifacts`・`ArtifactId`・`Type`・`CommandName`・`SessionId`・`Description` で、サイズはすべての経路で `SizeBytes` です。作成時刻 `CreatedAt` が加わります。
- **移行:** 2.0.0 へ移るときに、一覧を読むコードを更新してください。

### パスで成果物を指すキーは `ArtifactId` になります
- **現在:** キーには 6 通りの書き方があります。例: `ArtifactPath`（`ExportDataTableToCSV`）・`PreDeleteArtifactPath`・`PreImportSnapshotPath`・`CaptureArtifactPath`・`WorldStateArtifactPath`。
- **2.0.0:** 成果物は、パスやファイル名ではなく、`ArtifactId`（1 つの応答が複数を持つときは `<What>ArtifactId`）で指します。以前の成果物を取るコマンドは、その `ArtifactId` を取ります。
- **移行:** 2.0.0 へ移るときに、新しいキーを読んでください。

### ⚠️ 破壊的変更: 成果物の本体から `SchemaVersion` を削除します
- **現在:** 多くの成果物の本体は、`SchemaVersion` を 1・2・3、文字列 `"1.0"`、数値 `1.0` のいずれかで持ちます。例: `GetAvailableRigVMUnitStructs`。
- **2.0.0:** このキーを削除します。
- **移行:** `SchemaVersion` の値で分岐しないでください。

### ⚠️ 破壊的変更: 切った本体は、共通の方法でそれを示します
- **現在:** 印はまちまちです。Validation は本体に `Reason: "ArtifactBytes"` の `Truncation` を置き（8 MiB で切る）、Mass は `ArtifactTruncated` と `ArtifactTruncationIndex` を書き（1 MiB で切る）、DataRegistry は `Truncated` と `TotalCount` を書き、`DeleteAsset` は `ReferencersTruncated` を書きます。
- **2.0.0:** 本体と `Result` の両方が、`Reason: ByteLimit` を伴う共通の切り詰めの印を持ちます。成果物に固有の印はありません。
- **移行:** 2.0.0 へ移るときに、これらの印を読むコードを更新してください。

### 本体の時刻は UTC の ISO 8601 です
- **現在:** 本体の時刻は `%Y%m%d_%H%M%S` で書かれ（例えば、`RestartEditor`・`SaveAllPackages`・`ShutdownEditor`・`ExecuteConsoleCommand` の監査ログ）、Runtime の成果物はミリ秒を持ちません。
- **2.0.0:** 時刻は、ミリ秒と末尾の `Z` を持つ、UTC の ISO 8601 の文字列です。
- **移行:** 移るときに、これらの時刻を解析するコードを更新してください。

## 使えないコマンドの見え方

### ⚠️ 破壊的変更: 閉じた安全フラグで断られるコマンドは、`ListCommands` に載りません
- **現在:** 既定の設定の `ListCommands` には、`AllowLogDump` が閉じているために必ず `PolicyViolation` を返す 4 つのコマンド（`GetLogEntries`・`DumpMessageLog`・`DumpOutputLog`・`DumpRuntimeLog`）も載ります。同じように、`PressKey`・`InvokeContextMenuAction`・`DrawPCGSpline`・`AddTraceBookmark`・`BeginTraceRegion` は、Capability を付与すると、あわせて要るフラグが閉じていても載ります。
- **2.0.0:** フラグが閉じている間は `ListCommands` に載せず、`HiddenCount` に数えます。名前を指定した呼び出しは、今までどおり断ります。
- **移行:** 一覧で見るには、`ListCommands` を `IncludeUnavailable: true` で呼んでください。使うには、そのコマンドに要るフラグを開いてください。

### ⚠️ 破壊的変更: プラグインとバージョンの両方が足りないときは、バージョンを先に報告します
- **現在:** コマンドに必要なプラグインとエンジンのバージョンの両方が足りないとき、`UnavailableDetail` は `OptionalPluginDisabled` です。例えば、Niagara と Sequencer Animation Mixer のコマンドが該当します。
- **2.0.0:** `EngineVersion` です。`ErrorCode` は `AbilityUnavailable` のままです。
- **移行:** `AbilityUnavailable` で分岐し、理由は `UnavailableDetail` を読んでください。

### コマンドのスキーマは、エンジンのバージョンやプラグインで変わりません
- **現在:** コマンドによっては、エンジンのバージョンやあるプラグインの有無によって、パラメータや列挙値の違うスキーマを宣言します。例: `SetPhysicsSolverSettings` と `SetViewModelSource`。
- **2.0.0:** スキーマはどこでも同じです。環境で使えないパラメータや値は、説明に書き、使ったときに `AbilityUnavailable` と `Result.Reason` で拒否し、拒否の文はパラメータと値を示します。
- **移行:** 動く条件は、`DescribeCommand` のパラメータの説明を読んでください。

### ⚠️ 破壊的変更: `UnavailableDetailMessage` は `Remedy` になります
- **現在:** `DescribeCommand` は、案内の文を `UnavailableDetailMessage` で返します。
- **2.0.0:** キーは `Remedy` で、両方を返す期間は設けません。主な理由が `HandlerUnavailable` のときだけ返り、`ListCommands` の行は持ちません。
- **移行:** 2.0.0 へ移るときに `Remedy` を読んでください。

### ⚠️ 破壊的変更: `UnavailableDetail` は `HandlerUnavailable` のときだけ返り、`Unspecified` はなくなります
- **現在:** `ListCommands` の行と `DescribeCommand` は、使えないすべてのコマンドに `UnavailableDetail` を持ち、`Unspecified` を含む 8 つの値のどれかを取ります。
- **2.0.0:** 理由に `HandlerUnavailable` を含まない行や説明は `UnavailableDetail` を持たず、値 `Unspecified` も返さなくなるので、値は 7 つです。
- **移行:** `UnavailableDetail` が無いことを、「理由が `HandlerUnavailable` ではない」として扱ってください。

## 環境情報の伏せ方

### 応答のファイルパスを置き換える印は、1 つにそろいます
- **現在:** 印は応答によって違います。例えば、クラッシュレポート・Python のトレースバック・Widget Blueprint のコンパイルは、それぞれ独自の印を使います。
- **2.0.0:** すべての応答で、1 組の印がファイルパスを置き換えます。その組は、2.0.0 とともに一覧にします。
- **移行:** 印の文字列に一致させないでください。

## MCP Bridge と Claude Code プラグイン

### ⚠️ 破壊的変更: ブリッジ自身が作る 6 つの応答から `Data` を削除します
- [MCP Bridge 1.3.0 で告知](changelog.md#mcp-bridge-130--2026-11-26-リリース済み)
- **現在:** ブリッジ自身が返す 6 つの応答は `Result` を持ち、同じ値を `Data` にも残しています。`ShutdownEditor` の no-op、セッション無しの `RestartEditor` の起動と接続、シャットダウンを転送する 2 つの応答、応答の無いエディタを復旧する 2 つの応答で、すべて `uaip_execute` を通ります。
- **2.0.0:** `Data` を削除します。UAIP 2.0.0 と同時にリリースする、ブリッジの次のメジャーバージョンで行います。
- **移行:** `Result` を読んでください。

### ⚠️ 破壊的変更: `_inlined_artifacts` のキーは PascalCase です
- **現在:** 各要素は `artifact_id`・`content_type`・`data_base64` を持ちます。
- **2.0.0:** キーは PascalCase です（例えば、`artifact_id` は `ArtifactId` になります）。ブリッジは UAIP 2.0.0 と同時にリリースします（上の項目を参照）。
- **移行:** 2.0.0 へ移るときに、インライン化された成果物を読むコードを更新してください。

### ブリッジ経由で断られた `RestartEditor` は、案内を `ErrorMessage` で返します
- **現在:** `uaip_execute` を通る `RestartEditor` をエディタが断ると、ブリッジはエディタの理由で応答し、`Remedy` を結果にコピーします。
- **2.0.0:** ブリッジは `Remedy` をコピーしません。案内は `ErrorMessage` にあります。
- **移行:** `ErrorMessage` を読んでください。

### `Timeout` を HTTP 408 で読むスクリプトは、変更が要ります
- **現在:** `Timeout` の HTTP ステータスは 408 です。
- **2.0.0:** 504 です（「ErrorCode と拒否」を参照）。
- **移行:** 自分のスクリプトが `Timeout` を HTTP ステータスで判定しているなら、代わりに `ErrorCode` で判定してください。

### ⚠️ 破壊的変更: Bridge は単一の実行ファイルになり、登録のしかたが変わります
- **現在:** Bridge は Python プログラム（`thin_proxy.py` と `.venv`）です。インストーラは、venv の Python と `thin_proxy.py` を `args` に書いた登録スニペットを表示します。
- **2.0.0:** Bridge は単一の実行ファイル `uaip-mcp-bridge.exe` になり、Python は不要になります。実行ファイル自身を `command` に登録し、`args` は書きません。シェルのインストーラの代わりに、実行ファイルの `install` と `repair` を使います。
- **移行:** 2.0.0 へ移ったら `uaip-mcp-bridge.exe install` を実行し、表示されたスニペットを AI クライアントへ登録し直してください。Python のファイルは削除されるので、古い登録は動かなくなります。`install` は `.uproject` の `EngineAssociation` を読み、レジストリと既定のインストール先からそのエンジンの `UnrealEditor.exe` を探し、`config.json` の `editor_path` がまだ空のときだけパスを書きます。エンジンが見つからなくても `install` は成功し、`editor_path`（または `UAIP_UE_EDITOR_PATH`）を自分で設定するよう案内します。
- **今すぐ試す:** 試験版（リリース候補）を UAIP 1.3.0 以降で使えます。Python 版が残るように、別のフォルダへ入れてください。手順と制限は [Bridge のリポジトリ](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/overview.md) にあります。UAIP 2.0.0 は試験版を断るので、移るときに正式版を入れてください。

### ⚠️ 破壊的変更: 起動引数を理由に拒否された `uaip_reload_config` は `PolicyViolation` を返します
- **現在:** `uaip_reload_config` が、UAIP 自身の制限を外したり、別のファイルから UAIP の設定を読ませたりする追加の起動引数（`EditorExtraArgs`。`-uaip-` で始まるフラグや `-ini:UAIP:` など）か、そうした指定を含む `UProjectPath` を断るときは `InvalidParams` を返します。エンジンに何かを実行させる引数や、そう読まれうる `UProjectPath` などの拒否は、すでに `PolicyViolation` ですが、`Result.DeclineReason` はありません。
- **2.0.0:** `PolicyViolation` を返し、`Result.DeclineReason` に拒否の区分を入れます。引数の値とパスは出しません。ただし、空白の直後に `-` か `/` がある `UProjectPath` の拒否には `Result.DeclineReason` がありません。空の要素、制御文字を含む要素、`-unattended`、`-nopause`、制御文字かダブルクォートを含む `UProjectPath` は、今と同じく `InvalidParams` です。`allow_reload_*` が許さない変更を含む reload は、今と同じく `PolicyViolation` です。`.bat` / `.cmd` 経由でエディタを起動するときに `cmd` のメタ文字で要素が割れる引数は、reload の応答には出ません。reload はこの理由では断らず、エディタを起動するツール呼び出しが `PolicyViolation` と `Result.DeclineReason: CmdMetacharacter` で断ります（1.3.x もこの引数を起動の時点で断りますが、`ErrorCode` の無いエラー文を返します）。
- **移行:** 拒否された reload の `ErrorCode` で分岐しているクライアントは、起動引数と `UProjectPath` の拒否に `PolicyViolation` を受け付けてください。

### ⚠️ 破壊的変更: 使えない設定を理由に拒否された `uaip_reload_config` は `ConfigValidationError` を返します
- **現在:** `uaip_reload_config` は、`config.json` と環境変数から読んだ設定を使えないとき、今の設定を変えずに `InvalidParams` を返します。たとえば、JSON が壊れている、エンコーディングが不正、ファイルが 1 MiB を超える、中身がオブジェクトでない、bool 型のキーに `true` / `false` 以外の値がある、必須の値（`editor_path` / `uproject_path`）がどこにも設定されていない場合です。
- **2.0.0:** 同じ場合に `ConfigValidationError` を返します。今の設定は変わりません。呼び出しの引数（`UProjectPath`・`EditorExtraArgs`）の値を理由にした拒否は、このコードにはなりません。
- **移行:** 設定の誤りを `InvalidParams` で見分けているクライアントは、2.0.0 へ移るときに `ConfigValidationError` を受け付けてください。

### エディタの起動中の reload は断られます
- **現在:** Bridge がエディタを起動中または再起動中に届いた `uaip_reload_config` は、そのことを理由には断られません（ほかの処理が実行中という理由で `PreconditionFailed` になることはあります。次の項目を参照）。
- **2.0.0:** Bridge は何も変えずに断り、`LastReloadError` にも記録しません。起動や再起動が進行中なら `TooManyRequests` と `Result.DeclineReason: EditorLaunchInProgress` で、終わってからやり直します。起動の待ちが時間切れになってもエディタが未検証のままなら `NotAllowed` と `Result.DeclineReason: EditorLaunchUnverified` で、エディタが応答するのを待つか閉じてからやり直します。
- **移行:** エディタを起動するツール呼び出しの直後に `uaip_reload_config` を呼ぶクライアントは、`TooManyRequests` でやり直してください。

### ⚠️ 破壊的変更: `PreconditionFailed` で断られていた `uaip_reload_config` は `NotAllowed` か `TooManyRequests` を返します
- **現在:** `uaip_reload_config` は、次のときに何も変えずに `PreconditionFailed` を返します。Bridge が起動していないエディタが動いている（応答の有無を問いません）、Bridge がつながっていないものがポートで応答している、エディタの再起動の途中で後継をまだ確認できていない、エディタのプロセスが入れ替わったと報告されていて未確認、ほかの処理（コマンド、エディタの起動や切り替え）が実行中。起動後に Bridge 自身のファイルが変わったときの拒否は `PolicyViolation` です（`allow_reload_bridge_code` が `true` の場合は `PreconditionFailed`）。
- **2.0.0:** 次の 2 つに分かれます。上の「Bridge 自身のファイル」にあたるのは、2.0.0 では実行ファイルです。
  - `NotAllowed`: Bridge が起動していないエディタが動いている、Bridge がつながっていないものがポートで応答している、エディタのプロセスが入れ替わって未確認、起動後に Bridge の実行ファイルが差し替えられた
  - `TooManyRequests`: エディタの再起動の途中で後継をまだ確認できていない、ほかの処理が実行中（エディタの起動中や再起動中は、上の項目の `Result.DeclineReason` が付きます）

  エディタの状態を理由にした拒否の文は変わりません。ほかの処理が実行中の場合と、実行ファイルが差し替えられた場合の文は、少し変わります。エディタ自身が終了を断ったときの応答は変わりません。
- **移行:** reload の `PreconditionFailed` で分岐しているクライアントは、書き換えてください。`TooManyRequests` は、待ってからやり直します（再起動の途中なら、先にコマンドを 1 つ、再起動後のエディタに届けます）。`NotAllowed` は、拒否の文が案内する操作（エディタを閉じる、コマンドを 1 つ送って確認させる、AI クライアントを再接続する）をしてからやり直します。

### 利用ガイドは配置されなくなり、AI は `uaip_read_guide` で読みます
- **現在:** インストーラと `check-guides` が、利用ガイドを `~/.claude/`（など）へコピーし、AI クライアントに読み込ませます。
- **2.0.0:** ガイドはプラグインに同梱され、Bridge が `uaip_read_guide` ツールで返します。`check-guides`・`install.ps1`・`install.sh`・`install.cmd` は無くなり、ガイドを配置するものもありません。
- **移行:** AI クライアントの指示から、古いコピーを読み込む行（例えば `~/.claude/CLAUDE.md` の `@uaip/guides/index.md`）を消し、コピーを削除してください。AI には、最初に `uaip_read_guide` を `Name: "index"` で呼ぶよう伝えてください。

### `allow_reload_bridge_code` は無視され、Bridge の入手先が変わります
- **現在:** `allow_reload_bridge_code` で、Bridge が自分の Python コードを再読み込みできます。Python 版の Bridge は、[Bridge 専用のリポジトリの Releases](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases) に `MCPBridge-v<X.Y.Z>` のタグで置いた zip です（2026 年 12 月までは、ドキュメントリポジトリの Releases にありました）。
- **2.0.0:** この設定は受け付けたうえで無視します（無視したことは起動時と、`uaip_get_editor_status` の `Result.IgnoredSettings` に出ます）。実行ファイルを差し替えたことは `uaip_reload_config` と `uaip_get_editor_status` が知らせ、AI クライアントを再起動すると反映されます。Bridge は sha256 と GitHub の attestation を付けたリリースアーカイブで配布します。署名していない実行ファイルは Windows に止められることがあります（Mark of the Web・Smart App Control）。[トラブルシューティング](troubleshooting.md) を参照してください。入手先は [同じリポジトリ](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases) です。今は試験版があり、正式版は UAIP 2.0.0 と同時にリリースします。
- **移行:** `config.json` から `allow_reload_bridge_code` を消し（`install` / `repair` に消させてもかまいません）、2.0.0 の Bridge はそのリポジトリから取ってください。

## 1.3.0 の告知からの変更

1.3.0 の changelog には、このページが今は違う形で述べている告知があります。各項目は、1.3.0 の changelog が何と言っていたかと、今は何が正しいかを書きます。changelog の項目には、ここを指す注記が付いています。1.3.0 の告知は [UAIP Plugin 1.3.0](changelog.md#uaip-plugin-130--2026-11-26) にあります。

### コマンドを使えない理由を示すキーは、今のままではありません
- **1.3.0 の記述:** `UnavailableReason`・`UnavailableDetail`・`AdditionalUnavailableReasons` は、`SecretValuesWithheldReason` とともに残ります。
- **現在:** 名前は残りますが、載せるものが 2.0.0 で変わります。理由に `HandlerUnavailable` を含まない行や説明は `UnavailableDetail` を持たず、`Unspecified` は返さなくなります。`UnavailableDetailMessage` は、主な理由 `HandlerUnavailable` だけが持つ `Remedy` になります。エディションが提供しない Capability の `QueryCapabilities` の要素は、`UnavailableReason` の代わりに `UnavailableDetail: "NotInThisEdition"` を持ちます。`DumpStateTreeInstanceData` や CommonUI の `GetInputState` のように、可用性とは別のことに `UnavailableReason` を使う応答は、それを `Reason` に載せます。「使えないコマンドの見え方」「Capability と ini の設定」「1.3.0 で追加したコマンド」を参照してください。

### 1.x のリリースで早く入るかもしれないと 1.3.0 が書いたことは、2.0.0 で入ります
- **1.3.0 の記述:** `Reason` や新しい秘密のマスクのキーをまだ持たない応答は、遅くとも 2.0.0 でそれらを持つようになり、`Result.IntegrityState`・`Result.RequiresFollowupCompile`・`Result.SavedPackages`・`Result.WrittenFiles` は、すでに 1.x のリリースに現れるかもしれません。
- **現在:** これらはすべて、2.0.0 で初めて現れます。1.x の MINOR リリースは予定しておらず、パッチリリースは公開 API を変えません。

### Play セッション中の変更の設定と、Capability の削除は、同じ版で行います
- **1.3.0 の記述:** のちのリリースが、Play セッション中の変更のための `[UAIP.SafetyPolicy]` の設定を加え、`ToolsetEditDuringPlaySession` は 2.0.0 で削除します。
- **現在:** 設定は 2.0.0 で追加され、`ToolsetEditDuringPlaySession` も同じバージョンで削除します。両方が存在する期間はありません。「Capability と ini の設定」を参照してください。

### 1.3.0 で直したのは、安全の規則と応答の契約に反していたものだけです
- **1.3.0 の記述:** 秘密の値・パスワード欄・保存できなかった成果物の報告の誤りは、そのリリースで直しました。
- **現在:** 直したのは、安全の規則と応答の契約に反していたものだけです。ほかの違いは、既存のコマンドの違いと一緒に 2.0.0 で直します。「1.3.0 で追加したコマンド」と「秘密の値」を参照してください。

### 非推奨の `UAIP.Core.ListPlugins` は、削除を告知しません
- **1.3.0 の告知:** `UAIP.Core.ListPlugins` は非推奨で、将来のリリースで削除される予定です。
- **現在:** このコマンドは 2.0.0 でも 1.x の形のまま残ります。`DeprecationWarning` は、代わりに使う `UAIP.Runtime.Engine.Plugin.ListPlugins` を示すだけになります。削除の告知はしません。[Deprecation 方針](changelog.md#deprecation-方針基本削除しない)を参照してください。

### StateTree のノード一覧は `MaskedDueToPolicy` と一緒に `IsMasked` も無くなります
- **1.3.0 の記述:** StateTree の応答から `MaskedDueToPolicy` を削除するので、代わりに `IsMasked` を読んでください。
- **現在:** `GetStateTasks`・`GetStateEnterConditions`・`GetStateTreeGlobalTasks`・`GetStateTreeEvaluators` は、何も伏せなくなるため、2.0.0 ではどちらのキーも返しません。「秘密の値」を参照してください。

### 定義表に載ったツールでも、これまでの権限だけで動くとは限りません
- **1.3.0 の記述:** 対応する `UAIP.*` コマンドがない公式ツールのうち、読み取りと書き込みのツールは既定で使えます。
- **現在:** UAIP が実行前に入力を確かめられないツールは、`[UAIP.SafetyPolicy]` で名前を指定して許すまで拒否します。「Toolset の入口」を参照してください。

## 更新履歴

- 2026-11-27: このページを作成しました。
- 2026-11-27: changelog の [バージョニング方針](changelog.md#バージョニング方針) にある ⚠️ の印の基準を変えました。1.3.0 の次のリリース以降は、1.3.0 で成功していた呼び出しが基準です。
- 2026-11-27: changelog の [Deprecation 方針](changelog.md#deprecation-方針基本削除しない)を書き直しました。例外が 2 つになりました。Epic 社がエンジン API を削除したときのコマンドの削除と、前もって告知した `Experimental` のコマンドの削除です。
- 2026-11-27: `DragGraphNode`・`ConnectGraphPins` と、1 つのファミリーのジョブのコマンドが 2.0.0 でどう残るかを決めました。1.x の形のままで、置き換えのコマンドがそろったときに非推奨になります。`UAIP.Core.WaitForJob` と、シナリオの `ArtifactIds` から `Artifacts` への変更を足しました。
- 2026-12-11: `DragGraphNode`・`ConnectGraphPins` の「現在」の行に、1.3.1 から `EditorUIAutomationExecute` も要ることを書きました。
- 2026-12-13: `CapabilityNotAvailable` が HTTP 403 になる項目を外しました。1.3.1 で直したので、2.0.0 では何も変わりません。
- 2026-12-14: コマンドの期限切れについて詳しく足しました。期限切れで成功ではなく失敗になるコマンド、断る範囲、置き換わるキー、object になる `Result`、シナリオの再試行、`CompileNiagaraSystem` の実時間です。
- 2026-12-14: MCP Bridge の単一実行ファイル化、ガイド配置の廃止、Bridge の入手先の変更を追加しました。
- 2026-12-14: 起動引数の拒否が返す `PolicyViolation`、エディタの起動中の reload の拒否、`install` による `editor_path` の扱いを追加しました。
- 2026-12-17: 引数の検査とアクターラベルの要素宣言のキー変更を追加しました。
- 2026-12-17: HTTP、MCP、WebSocket でのコマンドの期限切れの読み方と再送の判断を補足しました。
- 2026-12-17: 新しい MCP Bridge の試験版を UAIP 1.3.x で試せることと、Bridge のリポジトリの場所を追加しました。Python 版のドキュメントとリリースも、そのリポジトリへ移しました。
- 2026-12-19: ファイルのパスの検査を追加しました。相対パスの決まった起点、場所を広げる新しい設定、断られたパスのコード、`RunEditorPythonScript` の `Script` と `ScriptPath`、`AddCueTag` と `RemoveCueTag` です。
- 2026-12-20: 閉じた安全フラグによる拒否をほかの拒否より先に返すことと、閉じた安全フラグで断られるコマンドが `ListCommands` に載らなくなることを追加しました。
- 2026-12-20: 引数の条件の項目に、MVVM と Chooser のコマンドで `null` の代わりに渡す値を追加しました。
- 2026-12-20: リクエストテキストの検査がどの入口でも同じになることを追加しました。
- 2026-12-20: 廃止予定の旧ブリッジ名と新しい呼び出し方、表外ツールの解禁方法を明記しました。
- 2026-12-21: 匿名の `SessionId` を再利用できる条件と、失効時の移行方法を追加しました。
- 2026-12-21: 改名したコマンドの旧い名前と新しい名前のどちらを `DeniedCommands` に書いても両方が禁止されること（`UAIP.Runtime.World` の CVar の 2 件を含む）と、`UAIP.Core.ListPlugins` の削除を告知しなくなったことを追加しました。
- 2026-12-21: 期限切れの項目の `RecompileGlobalShaders` を変更しました。期限の引数は無くなり、同期で更新し、失敗したときは元のシェーダーに戻し、ほかのシェーダーのコンパイルのジョブが動いている間は断ります。
- 2026-12-22: 一部の `UAIP.*` コマンドで追加になる Capability を追加しました。
- 2026-12-22: アセットが無いか NiagaraSystem ではないときに `ApplyStackIssueFix` が `NotFound` を返すことを追加しました。
- 2026-12-22: 改名する 102 個の Capability の一覧と旧名の扱いを追加し、名前の型の説明を改め、C++ の拡張で必要な変更を追加しました。省略の理由の値 `BlackboardValueReadRequired` の改名を追加しました。
- 2026-12-22: 参照に入れる型に求める Capability を追加しました。
- 2026-12-22: 統合が使えないために型を判定できないオブジェクトへの書き込みの拒否と、オブジェクトの複製やデリゲートの束縛をする書き込みに求める Capability を追加しました。
- 2026-12-23: シーケンスの中の部品をプロパティのコマンドで書くときに要る Sequencer の Capability、何を付与しても断るシーケンスへの書き込み、`SectionRange` へのプロパティ書き込みの `ErrorCode` の変更を追加しました。
- 2026-12-23: 読んだ値をそのまま書き戻せない場合を追加しました。
- 2026-12-23: MetaSound・StateTree・WorldConditions の読み取りの変更（`<redacted>` の廃止、値の形の変化、削除するキー）と、`SetMetaSoundNodeProperty` の書き込みの変更、StateTree の 4 つのノード一覧から `IsMasked` が無くなることを追加しました。
- 2026-12-23: 「値がない」の項目を直し、「なし」（`null`・空の配列・`0`）と判定できない値（キーを省く）を分けて書きました。
- 2026-12-24: `DisableSave=True` で新しく断るコマンドと、UAIP が行うコンパイルでアセットが保存されなくなることを追加しました。
- 2026-12-25: `PreconditionFailed` で断られていた `uaip_reload_config` が返す `NotAllowed` と `TooManyRequests` を追加しました。起動引数の拒否の項目で、今の `ErrorCode` と、`cmd` のメタ文字の拒否が返る場面の説明を直し、`UProjectPath` の拒否を加えました。使えない設定を理由に拒否された `uaip_reload_config` が返す `ConfigValidationError` を追加しました。
- 2026-12-25: `RemovePCGGraphParams` が、消したパラメータを読むノードも消すようになることを追加しました。
- 2026-12-25: 専用コマンドが加わる Material Instance の設定への汎用のプロパティ書き込みの変更を追加しました。`ErrorCode` の変更、それらを含む構造体と配列の値の拒否、選んだカーブが失われる置き換えの拒否です。
- 2026-12-26: `SetAnimNotifyProperty` が `Instanced` のプロパティに指定されたオブジェクトを複製することを追加しました。
- 2026-12-27: 秘密のキーに対する `SetConfigValue` の応答の変更を追加しました。
- 2026-12-27: UAIP が入力を確かめられないツールを既定で拒否することと、それを許す `AllowedUncheckedTextToolsetTools` の設定を追加しました。既定で使える公式ツールについての 1.3.0 の告知も直しました。
- 2026-12-28: `ImportDataTableFromCSV` が断るようになる CSV と、Merge モード・`ImportedRowCount` の変更を追加。
- 2026-12-29: Conversation と PCG のノードのプロパティにマスクされた値を書き戻す場合の扱いを追加しました。
- 2026-12-29: 構造体の中の値、CSV、参照、複製での型の確認と、ピンや変数の既定値の移行方法を追加しました。
- 2027-01-01: 先の無いリダイレクタへの参照を断ることと、`SetUAFPinValue` に空文字を送ったときの動作を追加しました。
- 2027-01-02: `RunAutomationTest` と `RunAutomationSpec` に、既定拒否の Capability `EditorAutomationTestExecute` も必要になることを追加しました。
