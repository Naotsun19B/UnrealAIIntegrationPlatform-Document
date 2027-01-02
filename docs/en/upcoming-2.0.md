**[日本語](../ja/upcoming-2.0.md)** | [Back to README](../../README.md)

# Changes coming in 2.0.0

> **Status: advance notice.** Nothing on this page changes a call in 1.x.
> Last updated: 2027-01-02 (see "Update history" at the end)

## About this page

This page tells you, while you are on 1.x, what changes in 2.0.0 for the calls and settings you already use. Each item says what it is **Now** in 1.3.0, what it is in **2.0.0**, and what to do to **Migrate**.

- **This is not the complete list.** Some changes have no fixed version or shape yet, and they are added here as they are decided. The 2.0.0 changelog is the final list.
- If the 1.3.0 changelog and this page disagree, this page is newer.
- Changes already implemented for 2.0.0 also appear in the [`next` changelog](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-Document/blob/next/docs/en/changelog.md). That one shows the form as implemented; this page shows the form as planned.
- No 1.x minor release is planned. A new key, parameter, command or setting described here arrives in 2.0.0 unless the item says otherwise.
- **⚠️ Breaking** marks a change to a call that works in 1.3.0 (including the commands added in 1.3.0): whether it succeeds, its `ErrorCode`, or the keys it returns. It is also used for removing a command and for retiring a capability you may have granted. The 1.3.0 changelog marked its notices against 1.2.0, so the same item can carry a different mark there. An item without the mark can still need a rewrite, such as a rename, a deprecation or a removed switch. Each item's Migrate line says whether the old form keeps being accepted.
- The only commands removed in 2.0.0 are the legacy `Experimental` `Toolset.*` bridges. Before any other `Experimental` command is removed, it is listed here first (see the [Deprecation policy](changelog.md#deprecation-policy-rarely-removed)).
- When 2.0.0 is released, a separate migration guide is published and this page is kept as a record.

## Prepare now

Everything here already works in 1.3.0.

- Call the `UAIP.*` commands instead of the `Toolset.*` commands. They do not depend on the engine version.
- After a write to an asset that has a compile step, call the compile command (for example `CompileBlueprint`) yourself instead of relying on the write to compile. After a command that creates an asset, call `SaveAsset` yourself.
- When a refusal for an open modal dialog comes back, read `RejectReason: ModalActive`. Do not rely on `ErrorCode`, which changes.
- Read `IsMasked` and `MaskedFields` in the responses that already return them. Read `Result.Reason` in the responses that already return it. Responses that do not return them yet gain them in 2.0.0.
- Pass `SessionId` to `GET /uaip/artifacts/:id`, and read `ActiveAssetPath` instead of `ActiveTabId` in the artifact of `OpenAsset` and `NormalizeEditorLayout`. To try the 2.0.0 behavior, start the editor with `-uaip-require-artifact-session-id` and `-uaip-active-tab-id-as-layout-id`. Both switches are removed in 2.0.0.
- For HTTP commands whose results you need later, supply an ordinary `SessionId` such as `build-review` from the start.
- If you use the `Toolset.*` commands listed under "a tool whose input UAIP cannot check is refused by default", move to the `UAIP.*` commands in that table. Apart from those marked added in 2.0.0, they work in 1.3.0 and do not need the new setting.

## Toolset entry point

### ⚠️ Breaking: legacy `Toolset.*` bridge names are being retired
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** The 421 `Toolset.*` commands call the tools of the official Toolsets. They are `Experimental` and work as documented.
- **2.0.0:** The removal applies to the 421 legacy bridges. The `Toolset.` prefix stays. During migration both naming schemes coexist. After removal the old names have no aliases and return `CommandNotFound` without a hint. The replacement requires UE 5.8 or 5.9 Pro. The documentation and 2.0.0 changelog will map each old command to its replacement. Removal of these Experimental commands follows the [deprecation policy](changelog.md#deprecation-policy-rarely-removed).
- **Migrate:** Use the corresponding `UAIP.*` command where there is one. Otherwise move to the entry point below when you move to 2.0.0.

### A tool that is not in the definition table is refused by default
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** There is no generic entry point yet, so this applies only from 2.0.0.
- **2.0.0:** Unlisted tools are refused with `PolicyViolation` and `Reason: ToolNotInDefinitionTable`. `AllowUnlistedToolsetTools=True` applies only to built-ins. External tools require an individual grant and host attestation of the connection. The stock MCP client alone cannot provide it. If the source changes or cannot be verified, access remains revoked until restart.
- **Migrate:** Review each tool and add `+AllowedUnlistedToolsetTools=<Toolset>/<Tool>[:Read|Write|Execute]` to `[UAIP.SafetyPolicy]`, then restart. Omitting the tier selects Execute. A tool that UAIP has not examined, and every tool from an external MCP server, your project or another plugin, also needs an `AllowedUncheckedTextToolsetTools` line (see "a tool whose input UAIP cannot check is refused by default").

### Toolset access is granted in three capabilities (added in 2.0.0)
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** The capabilities of the `UAIP.*` commands apply to the `Toolset.*` commands.
- **2.0.0:** `ToolsetRead` and `ToolsetEdit` are allowed by default, and `ToolsetExecute`, for tools that run code, is `DefaultDenied` and has to be granted. A tool that does what a `UAIP.*` command does needs the same capabilities as that command.
- **Migrate:** If you call tools that run code, grant `ToolsetExecute` when you move to 2.0.0. Some of them also need an `AllowedUncheckedTextToolsetTools` line (see "a tool whose input UAIP cannot check is refused by default").


### Discover and call each official tool by name
- **Now:** A tool of an official Toolset is called as its own `Toolset.*` command.
- **2.0.0:** Use `UAIP.Core.ListCommands` and `UAIP.Core.DescribeCommand` for `Toolset.<Toolset>.<Tool>`. Use the qualified name from `Candidates` on collision. The naming rule, `Params.Arguments`, UAIP options, `Result.Toolset`, `Result.Tool`, `Result.Result`, refusal codes and `Reason` are Stable. Upstream names, parameters and return types can vary by engine version.
- **Migrate:** Preserve upstream nesting and send `{"Arguments":{}}` in `Params` for a tool with no inputs. Check the requirements before calling. Live Coding also needs `ToolsetExecute` and an `AllowedUncheckedTextToolsetTools` line. Some other tools need such a line too (see the next item). On 5.8, `read_graph_dsl` cannot run during PIE. The seven new 5.9 Blueprint DSL tools remain unlisted.

### ⚠️ Breaking: a tool whose input UAIP cannot check is refused by default
- **Now:** The `Toolset.*` commands in the table below (the second name in a row) run with the capabilities they require. The other tools in the table have no command in 1.3.0.
- **2.0.0:** Some tools take in text from outside their parameters that UAIP cannot check before they run. Such a tool is refused by default with `PolicyViolation` and `Result.Reason: ToolTextIntakeUnchecked`, and the message shows the line to add. `Toolset.Editor.PCG.DrawSpline` is the exception: the call succeeds and returns an `InteractionId`, and that interaction then becomes `Failed`, with the line to add in its `Reason`. This covers the official tools in the table below, tools UAIP has not examined (such as official tools added by an engine update), and every tool from an external MCP server, your project or another plugin. A new setting in `[UAIP.SafetyPolicy]`, `AllowedUncheckedTextToolsetTools`, allows one tool per line. It is read only at startup, has no entry that allows every tool, and does not stand in for any other condition: capabilities, the tier (including `AllowedUnlistedToolsetTools`), safety flags and Play restrictions still apply.
- **Migrate:** For each tool you use, move to the native command in the table, which does not need this setting (its own requirements apply), or add the line below to `Config/DefaultUAIP.ini` when you move to 2.0.0 and restart the editor. The value is the first name in the table without the leading `Toolset.`, with its last `.` replaced by `/`. A tool of this kind that you allow with `AllowedUnlistedToolsetTools` needs this line as well. UE 5.7 is not affected: it has no official tools.

```ini
[UAIP.SafetyPolicy]
+AllowedUncheckedTextToolsetTools=LiveCodingToolset.LiveCodingToolset/CompileLiveCoding
```

The table lists the official tools that can be used without `AllowedUnlistedToolsetTools` and need this line: 13 on UE 5.8 and 27 on UE 5.9. The first name in a row is the call name added in 2.0.0; a second name is the 1.3.0 command for the same tool.

| Call name | UE | Native alternative |
|---|---|---|
| `Toolset.FabToolset.FabToolset.InstallFabListing` | 5.8, 5.9 | `UAIP.Editor.Fab.InstallPlugin` (added in 2.0.0; covers part of it) |
| `Toolset.LiveCodingToolset.LiveCodingToolset.CompileLiveCoding`<br>`Toolset.Editor.LiveCoding.CompileLiveCoding` | 5.8, 5.9 | `UAIP.Editor.Workspace.CompileLiveCoding` |
| `Toolset.PCGToolset.PCGSpatialToolset.RunPCGInstantGraph`<br>`Toolset.Editor.PCG.RunPCGInstantGraph` | 5.8, 5.9 | `UAIP.Editor.PCG.RunPCGInstantGraph` (covers part of it) |
| `Toolset.PCGToolset.PCGToolset.DrawSpline`<br>`Toolset.Editor.PCG.DrawSpline` | 5.8, 5.9 | `UAIP.Editor.PCG.DrawPCGSpline` |
| `Toolset.PCGToolset.PCGToolset.ExecuteGraphInstance`<br>`Toolset.Editor.PCG.ExecuteGraphInstance` | 5.8, 5.9 | `UAIP.Editor.PCG.ExecutePCGGraph` (covers part of it) |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.Click`<br>`Toolset.Editor.SlateInspector.ClickWidget` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.ClickWidget` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.FillForm`<br>`Toolset.Editor.SlateInspector.FillForm` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.FillForm` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.Hover`<br>`Toolset.Editor.SlateInspector.HoverWidget` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.HoverWidget` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.PressKey`<br>`Toolset.Editor.SlateInspector.PressKey` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.PressKey` (covers part of it) |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.SelectOption`<br>`Toolset.Editor.SlateInspector.SetComboSelection` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.SetComboSelection` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.Type`<br>`Toolset.Editor.SlateInspector.InputText` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.InputText` (covers part of it) |
| `Toolset.SemanticSearchToolset.SemanticSearchToolset.FindSimilar`<br>`Toolset.Editor.SemanticSearch.FindSimilar` | 5.8 | `UAIP.Editor.SemanticSearch.FindSimilar` (covers part of it) |
| `Toolset.SemanticSearchToolset.SemanticSearchToolset.Search`<br>`Toolset.Editor.SemanticSearch.Search` | 5.8 | `UAIP.Editor.SemanticSearch.Search` (covers part of it) |
| `Toolset.CheatsToolset.CheatsToolset.CallCheat` | 5.9 | `UAIP.Editor.Execution.RunNamedEditorCommand` (covers part of it) |
| `Toolset.ModularTestToolset.ModularTestToolset.CreateTest` | 5.9 | None |
| `Toolset.ModularTestToolset.ModularTestToolset.CreateTestSuite` | 5.9 | None |
| `Toolset.ModularTestToolset.ModularTestToolset.RefreshTests` | 5.9 | None |
| `Toolset.NiagaraToolsets.NiagaraToolset_System.SetRendererData`<br>`Toolset.Editor.Niagara.SetRendererData` | 5.9 | `UAIP.Editor.Niagara.SetRendererData` |
| `Toolset.NiagaraToolsets.NiagaraToolset_System.SetStackInputData`<br>`Toolset.Editor.Niagara.SetStackInputData` | 5.9 | `UAIP.Editor.Niagara.SetStackInputData` |
| `Toolset.PCGEditor.PCGEditorSubsystem.ExecuteGraphInstance` | 5.9 | None |
| `Toolset.PCGToolset.PCGToolset.AddNode`<br>`Toolset.Editor.PCG.AddNode` | 5.9 | `UAIP.Editor.PCG.AddPCGNode` (covers part of it) |
| `Toolset.PCGToolset.PCGToolset.GetNodeDataView`<br>`Toolset.Editor.PCG.GetNodeDataView` | 5.9 | `UAIP.Editor.PCG.GetPCGNodeDataView` (covers part of it) |
| `Toolset.PCGToolset.PCGToolset.SetGraphParams`<br>`Toolset.Editor.PCG.SetGraphParams` | 5.9 | `UAIP.Editor.PCG.SetPCGGraphParams` (covers part of it) |
| `Toolset.PCGToolset.PCGToolset.UpdateNode`<br>`Toolset.Editor.PCG.UpdateNode` | 5.9 | `UAIP.Editor.PCG.SetPCGNodeProperty` (covers part of it) |
| `Toolset.PluginToolset.PluginToolset.CreatePlugin` | 5.9 | None |
| `Toolset.UnrealConsoleRuntime.UnrealConsoleHostToolset.ExecConsoleCommand` | 5.9 | `UAIP.Editor.Execution.RunNamedEditorCommand` (covers part of it) |
| `Toolset.UnrealConsoleRuntime.UnrealConsoleHostToolset.RunCommandlet` | 5.9 | None |
| `Toolset.UnrealConsoleRuntime.UnrealConsoleHostToolset.RunPython` | 5.9 | `UAIP.Editor.Execution.RunEditorPythonScript` (covers part of it) |
| `Toolset.editor_toolset.toolsets.python_scripting.PythonScriptingTools.execute_python` | 5.9 | `UAIP.Editor.Execution.RunEditorPythonScript` (covers part of it) |

### You write `refPath` yourself
- **Now:** The bridges for Niagara, PCG, Control Rig and the Sequencer Control Rig wrap an object argument for you.
- **2.0.0:** The wrapping is gone. You write `{"refPath": ...}` in `Arguments` yourself.
- **Migrate:** Pass object arguments as `{"refPath": ...}` in your calls to the new entry point.

## Commands added in 1.3.0

### ⚠️ Breaking: the 125 commands added in 1.3.0 change their names, keys, error codes and response shapes
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** They work as the 1.3.0 documentation describes.
- **2.0.0:** They are aligned with the same shared rules as the older commands, together with the changes in the sections below. The change for each command is listed in the 2.0.0 changelog.
- **Migrate:** Treat their names, keys and response shapes as provisional. Do not build long-lived tooling on an exact response shape before you have read the 2.0.0 list.

### ⚠️ Breaking: `PasswordState` is replaced by `IsMasked` and `MaskedFields`
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** `DumpGameViewportWidgets` returns `Text.PasswordState` in its artifact, and a refusal of `TypeGameViewportText` returns `Data.PasswordState`.
- **2.0.0:** Both commands report a masked field with `IsMasked` and `MaskedFields`, and `PasswordState` is removed.
- **Migrate:** Read `IsMasked` and `MaskedFields` where a response already carries them.

### ⚠️ Breaking: an element's `UnavailableReason` becomes `Reason`
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** `DumpStateTreeInstanceData` returns `UnavailableReason` in each element of `Blocks[]`, and `GetInputState` and `GetActionDisplayNames` of CommonUI return it in each element of `Players[]`, holding a vocabulary of their own.
- **2.0.0:** Each element carries `Reason` instead.
- **Migrate:** Read `Reason` of the element when you move to 2.0.0.


### ⚠️ Breaking: `DumpGameViewportWidgetTexts` no longer returns a password field's text just because two permissions are on
- **Now:** With the capability `RuntimeWidgetPasswordTextRead` granted and `AllowRuntimePasswordFieldRead` turned on, the response carries the text of a password field.
- **2.0.0:** The command takes a new parameter, `false` by default, that has to be set to receive that text. A call that relied on the two permissions alone gets a masked value.
- **Migrate:** If you read password fields on purpose, pass the new parameter when you move to 2.0.0.

## Command names and parameter keys

### Command names and parameter keys follow shared rules, and the old names keep being accepted
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** Names differ between domains. For example, a limit on the number of results is `MaxEntries`, `Limit` or `MaxCount`, a paging start is `StartIndex`, and a main asset is given as `<Type>Path`.
- **2.0.0:** Each kind of target has one verb and the keys have shared names: `MaxResults`, `Offset` / `NextOffset`, `AssetPath`, and a boolean key without the `b` prefix. A call with an old command name gets a `DeprecationWarning`, and a call with an old parameter key gets `DeprecatedParams` in its successful response. When the old names stop being accepted is not decided yet; it is announced with the list of renames.
- **Migrate:** You do not have to change anything to keep calls working. To find the calls to update, watch for `DeprecationWarning` and `DeprecatedParams`. In 1.3.0, `RequestBehaviorTreeAutoArrange` is already deprecated in favor of `ArrangeBehaviorTreeGraph`.

### ⚠️ Breaking: a name in `DeniedCommands` blocks both the old and the new name of a renamed command
- **Now:** `DeniedCommands` blocks the names written in it and no others. The Deprecated `UAIP.Runtime.World.GetConsoleVariable` and `UAIP.Runtime.World.SearchConsoleVariables` are separate commands from `UAIP.Runtime.Engine.CVar.GetConsoleVariable` and `UAIP.Runtime.Engine.CVar.SearchConsoleVariables`, so blocking one name leaves the other callable.
- **2.0.0:** An old name that is kept as an alias is the same command as the new name. Blocking either name blocks both, and this includes the two CVar commands above: if only the old name was blocked, the new name is refused too, and if only the new name was blocked, the old name is refused too. The refusal text also shows the name written in the setting.
- **Migrate:** If you meant to block the command, nothing to do. If you blocked one name and relied on the other staying callable, that is no longer possible; call the command through the name that is not blocked only after removing both from `DeniedCommands`. Writing both names in `DeniedCommands` works in 1.3.0 and in 2.0.0.

### The graph parameter is `GraphName`, `GraphGuid` or `GraphPath`
- **Now:** The graph is given as `TargetGraph` (Animation Blueprint), `EntryName` (UAF), `SolveEventName` (Control Rig) or `GraphIndex` (Conversation).
- **2.0.0:** Each is replaced by one of `GraphName`, `GraphGuid` and `GraphPath` (`GraphPath` is added in 2.0.0). The current names are kept as aliases.
- **Migrate:** For example, use `GraphName`, which Blueprint commands already accept.

### The node parameter is `NodeId`
- **Now:** Nodes are given as `NodeGuid`, `NodeName`, `NodePath`, `OptionId` and similar keys, depending on the domain.
- **2.0.0:** The parameter is `NodeId`. The current names are kept as aliases. The keys in responses change too (see "Graph editing").
- **Migrate:** For example, where a response already carries `NodeId` (such as the Animation Blueprint read commands), read it.

### The ends of a link are `Output*` and `Input*`
- **Now:** The ends of a link are given as `Source*` and `Target*` (for example `SourceOutputIndex`, `TargetInputIndex`, `SourceNodeGuid`, `TargetNodeGuid`).
- **2.0.0:** They are `OutputNodeId` with the output pin's key and `InputNodeId` with the input pin's key. The current names are kept as aliases. For example, this affects the Blueprint, Animation Blueprint, Material and Conversation commands.
- **Migrate:** None needed to keep calls working.

### ⚠️ Breaking: the position of a node in Dataflow is `NodeX` and `NodeY`
- **Now:** The Dataflow command that adds a node takes the position as a nested `Position` with `X` and `Y`.
- **2.0.0:** The position is given as `NodeX` and `NodeY`, as for the other graph commands.
- **Migrate:** Whether the nested `Position` keeps being accepted is not decided; this item will say so when it is.

### Property keys become `PropertyPath`
- **Now:** The key is `PropertyName`, `SubPropertyName` or `VarName`, depending on the command. For example, the StateTree commands and `SetBlueprintVariableDefault` differ between reading and writing.
- **2.0.0:** The key is `PropertyPath`. The old keys are kept as aliases.
- **Migrate:** None needed to keep calls working.

### Element keys become `ElementKey`
- **Now:** The generic element commands take `ElementKeyJson`.
- **2.0.0:** The key is `ElementKey`. `ElementKeyJson` is kept as an alias.
- **Migrate:** None needed to keep calls working.

### Time and duration keys end in `Seconds`
- **Now:** A time is given as `TimeoutSec`, `WaitTimeoutSeconds` (`WaitForWidget`) or `MaxWaitSeconds` (`LoadPrimaryAsset`), and `WaitSeconds` takes `Seconds`.
- **2.0.0:** A timeout is `TimeoutSeconds` and a duration is `DurationSeconds`. The old keys are kept as aliases.
- **Migrate:** None needed to keep calls working.

### The id of a job in a parameter is `JobId`
- **Now:** A command takes the id of a job under a name of its own: `AuditId`, `BuildId`, `InteractionId`, `AnalysisId`, `HLODBuildJobId` or `BuildJobId`, `AttemptId`, `CaptureId` or `RecordingId`.
- **2.0.0:** The parameter is `JobId`. The old keys are kept as aliases. The keys in responses change too (see "Response shape and keys"). The Deprecated commands of one family (see "Waiting, jobs and scenarios") keep their 1.x keys.
- **Migrate:** None needed to keep calls working.

### ⚠️ Breaking: commands enforce the declared parameter constraints
- **Now:** Some commands accept required nulls or strings outside the listed choices. Python commands check arguments separately. The schema for `ActorLabels` in `SelectActors` and `FocusOnActors` uses `items`.
- **2.0.0:** Required nulls, invalid choices, fractional integers and out-of-range array elements can now return `InvalidParams` before execution. Declared optional nulls are omitted. The element key becomes `Items`. Invalid constraints, explicit null types and schemas deeper than 16 steps prevent registration. Changed validation conditions after registration cause `InternalError`.
- **Migrate:** Inspect `UAIP.Core.DescribeCommand`, supply required values and omit unused optional keys. The validator matches choices without regard to case and passes your original spelling to the command. Use the listed spelling if the command distinguishes case. Two groups of commands give a required `null` a meaning today. For `SourceContext` and `DestinationContext` of `Toolset.MVVM.CreateViewBinding`, send `{"refPath": ""}` instead; 1.3.0 accepts it with the same meaning. For `InputValue` of `SetChooserColumnInput` and `ResultValue` of `SetChooserTableResult` and `SetChooserFallbackResult`, send `{}` from 2.0.0 to write the defaults of the named type. Update schema readers to accept both `items` and `Items` during migration. Extension authors should remove explicit null types and register again after changing constraints.

### ⚠️ Breaking: the `Script` of `RunEditorPythonScript` is always the text of a script
- **Now:** `RunEditorPythonScript` runs the text in `Script`. When that text holds `.py`, it can be read as the path of a file and run as a file, and a Python command defined in your project that is given a value such as `a.py b` can fail for the same reason.
- **2.0.0:** `Script` is always run as the text of a script and is never read as a file. A file is given in `ScriptPath`. A path in `ScriptPath` may hold `.py` only once, as a lowercase ending. Where `ScriptPath` may point, and how a relative `ScriptPath` is read, are in "ErrorCode and refusals" and "Capabilities and ini settings".
- **Migrate:** If you pass the path of a `.py` file in `Script`, pass it in `ScriptPath` instead. A project Python command is not affected by the value you give it.

## Response shape and keys

### ⚠️ Breaking: response keys that do not follow the shared spelling are replaced
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** Spellings differ. A boolean key has a `b` prefix, and some concepts use several spellings. `ReloadPythonCommands` returns `refresh_count`, `new_count_skipped` and `removed_count_skipped`, and some Sequencer Animation Mixer responses use a lowercase `result`.
- **2.0.0:** Each key is replaced at once, with no period in which both spellings are returned. For example, `bIsWorldPartitionEnabled` becomes `IsWorldPartitionEnabled`. The list of replacements is released with 2.0.0.
- **Migrate:** Update code that reads these responses when you move to 2.0.0.

### ⚠️ Breaking: keys that hold a reason are replaced by `Reason`
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** A refusal gives its reason under keys such as `FailureReason`, `BlockedReason`, `RefusalReason`, `RejectReason`, `RejectionReason`, `PreconditionReason` or `Cause`, and a successful response gives it under keys such as `SkipReason` or `NotAddableReason`.
- **2.0.0:** These keys are removed, with no period in which both are returned. A refusal gives it in `Result.Reason`, and a successful response gives it in the `Reason` of the element it explains.
- **Migrate:** Read `Result.Reason` in the responses that already return it.

### ⚠️ Breaking: a write's success flag is replaced by what was observed
- **Now:** A successful write returns constant marks such as `Success: true`, `Removed`, `Updated`, `Deleted`, `Added`, `Compiled`, `Moved` and `Renamed`. For example, this includes `Removed` in the Behavior Tree, EQS and StateTree commands and `Updated` in the StateTree `Set*` commands.
- **2.0.0:** The response carries `Changed` and other values observed from what the write did.
- **Migrate:** Do not treat these marks as proof that something changed; read `Changed` once it is returned.

### ⚠️ Breaking: "none" is `null`, and a value that cannot be determined is left out
- **Now:** Responses do not write "none" and "cannot determine" in one consistent way. For example, `ActiveTabId` in the editor state is an empty string when there is no active tab. A Chooser cell that cannot be read has `Value: null` (`GetChooserTableRow`), and `GetComponent` of Control Rig returns `Content: null` when it cannot turn the content into JSON. Some responses write `Unknown` for a value they cannot determine.
- **2.0.0:** The two are written differently. For "none", a single value is `null`, a list is an empty array and a count is `0`; an empty string no longer means "none". When a read cannot determine a value, it leaves the key out, returns `IsDegraded: true` and names the key in `Limitations[].Fields`; `null` and `Unknown` no longer stand for "cannot determine". When a command cannot determine the whole result, it fails instead of returning an empty success. The keys in "counts that say nothing are no longer returned" below are an exception: they are left out when they carry no information.
- **Migrate:** Read `null`, an empty array and `0` as "none". Read a key that is named in `Limitations[].Fields` as "cannot determine", not as "none".

### ⚠️ Breaking: the `Warnings` of Insights change shape
- **Now:** The Insights commands, such as `StartTrace`, return `Warnings` as an array of `{Code, Message}`.
- **2.0.0:** The shape is replaced.
- **Migrate:** Read the shape in the 2.0.0 changelog when you move.

### ⚠️ Breaking: counts that say nothing are no longer returned
- **Now:** A response that was not cut off still returns `TotalCount`, `ReturnedCount` and a `NextOffset` of `null`, and a response with nothing failed returns an empty `Failed` or `FailedCount` (for example `SaveAsset`, `FixAssetRedirectors`). Many responses return `IsDegraded: false` and an empty `Limitations`.
- **2.0.0:** These keys are returned only when they carry information.
- **Migrate:** Treat a missing key as the empty or false value.

### ⚠️ Breaking: the meaning of two keys changes
- **Now:** The truncation mark is `true` when the list is exactly at the limit (`ListWidgetClasses` at 500 items) or on the last page when `Offset` is above 0 (`ListDataTableRows`). `SetSettingsValues` counts a key written with the same value in `ChangedCount`.
- **2.0.0:** The truncation mark is `false` on the last page, so `ListDataTableRows` no longer returns `true` there. The exact rule for a list that is exactly at the limit, and the exact rule for `ChangedCount`, will be added here when they are decided.
- **Migrate:** Do not rely on the old counts.

### ⚠️ Breaking: the id of a job in a response is `JobId`
- **Now:** A response gives the id as `AuditId`, `BuildId`, `InteractionId`, `AnalysisId`, `HLODBuildJobId` or `BuildJobId`, `AttemptId`, `CaptureId` or `RecordingId`.
- **2.0.0:** The key is `JobId`, with no period in which both are returned. The Deprecated commands of one family (see "Waiting, jobs and scenarios") keep their 1.x keys.
- **Migrate:** Read `JobId` when you move to 2.0.0.

### ⚠️ Breaking: elapsed time is `ElapsedSeconds`
- **Now:** Five keys: `elapsedSeconds`, `ElapsedMs`, `ElapsedSec`, `WaitedSeconds` and `ExecutionTimeSec`.
- **2.0.0:** One key, `ElapsedSeconds`. A value that is now in milliseconds (`ElapsedMs`) is converted to seconds.
- **Migrate:** Check the unit in code that reads `ElapsedMs`.

### ⚠️ Breaking: `SuggestedCommand` is the array `SuggestedCommands`
- **Now:** `SetAssetProperty` (in a refusal) and `GetAssetProperty` return `SuggestedCommand`.
- **2.0.0:** Both return `SuggestedCommands`, an array.
- **Migrate:** Read the first element of the array.

### ⚠️ Breaking: `Remedy` is removed from the `RestartEditor` refusal and omitted when empty
- **Now:** A refused `RestartEditor` returns `Remedy`. The hints of `CommandNotFound` and `ListIntegrations` (for an integration that needs no action) return an empty `Remedy`.
- **2.0.0:** The `RestartEditor` refusal no longer returns `Remedy`; the text stays in `ErrorMessage`. An empty `Remedy` is omitted. `GetRestartStatus` keeps its `Remedy`.
- **Migrate:** Read `ErrorMessage` for the refusal of `RestartEditor`.

### ⚠️ Breaking: the names in a capability refusal use `MissingCapabilities` and `DeniedCapabilities`
- **Now:** The Game Viewport commands return `MissingCapability` (singular), and the MVVM commands return `ExplicitlyDeniedCapabilities`. This is the case in three Game Viewport commands.
- **2.0.0:** They return `MissingCapabilities` and `DeniedCapabilities`.
- **Migrate:** Read the new keys when you move.

### ⚠️ Breaking: `DumpInputState` returns `RequiredCapabilities` with names only
- **Now:** `DumpInputState` returns `RequiresCapabilities`.
- **2.0.0:** It returns `RequiredCapabilities`, an array of capability names without edition marks.
- **Migrate:** Read `RequiredCapabilities` when you move.

### ⚠️ Breaking: `Available` becomes `IsAvailable` and is always returned
- **Now:** The rows of `ListCommands` and `DescribeCommand` return `Available`.
- **2.0.0:** They return `IsAvailable` in every row, whether the command is available or not.
- **Migrate:** Read `IsAvailable`.

### ⚠️ Breaking: the body of an artifact follows the shared key spelling
- **Now:** The body of an artifact has `b`-prefixed keys and some keys in camelCase (four places, such as `GetAllCachedItems`). A mark of change in a body is spelled differently from `Changed`, and a time is given under one of five names.
- **2.0.0:** The keys follow the same spelling as responses, a change is `Changed`, and each time has one name. For example, `PropertyMutationParams` returns `Changed`.
- **Migrate:** Update code that reads artifact bodies when you move to 2.0.0.

### ⚠️ Breaking: `IsDegraded`, `IsRedacted` and `Degraded` are removed from the StateTree and WorldConditions reads
- **Now:** The StateTree reads that run in a degraded mode during a Play session return `IsDegraded`. `GetWorldConditionInfo` returns `IsRedacted` and `Degraded`.
- **2.0.0:** These keys are removed. The reads give the same response during a Play session as outside it.
- **Migrate:** Stop reading these keys. A secret value is marked with `IsMasked`.

### `ImportDataTableFromCSV` in Merge mode changes only the rows you send
- **Now:** Merge rebuilds every row of the table from text, so rows that were not sent can change too (a value with a line break, a small decimal, a row name with a space). `ImportedRowCount` counts the rows written in `CsvContent`.
- **2.0.0:** Rows that are not sent keep their values, names and order. `ImportedRowCount` of a Merge counts the rows that went into the table, so a row written twice counts once. A row struct with its own import code sees a temporary table that holds only the rows of the request.
- **Migrate:** Do not use `ImportedRowCount` as the number of rows you wrote. If your row struct implements `OnPostDataImport` or `OnDataTableChanged`, check that it does not depend on the other rows.

## ErrorCode and refusals

### ⚠️ Breaking: some existing commands return a different `ErrorCode`, and a few calls that succeed now are refused
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** The same kind of failure returns different `ErrorCode` values in different commands. For example, a missing target is `NotFound` in some commands and `ExecutionFailed` or `InvalidParams` in others.
- **2.0.0:** The same kind of failure returns the same `ErrorCode` everywhere. The commands that return a different one now change, and each change is listed with its commands in the 2.0.0 changelog.
- **Migrate:** If your scenarios or client code branch on `ErrorCode`, check them when you move to 2.0.0.

### ⚠️ Breaking: a read-only graph is refused instead of changed
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** `ConnectBlueprintPins`, `DisconnectBlueprintPins`, `SetPinDefaultValue` and `DeleteGraphNode` change a read-only graph and succeed with a warning.
- **2.0.0:** The four commands refuse by default with `NotAllowed`.
- **Migrate:** Do not rely on editing a read-only graph.

### ⚠️ Breaking: the refusal for an open modal dialog is `NotAllowed` with `Reason: ModalActive`
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** `ClickWidget`, `HoverWidget`, `PressKey`, `InputText`, `FillForm`, `SetCheckboxState` and `SetComboSelection` return `PolicyViolation`, with `RejectReason: ModalActive`. `RestartEditor` returns `PreconditionFailed`. `AcceptDialog` and `CancelDialog` return `ExecutionFailed` when there is no dialog to answer.
- **2.0.0:** The seven commands and `RestartEditor` return `NotAllowed` with `Result.Reason: ModalActive`, and `AcceptDialog` and `CancelDialog` return `NotFound`.
- **Migrate:** Read `RejectReason: ModalActive` now instead of the `ErrorCode`.

### ⚠️ Breaking: a command that stops at its own deadline returns `Timeout`
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** `WaitForShaderCompilation`, `RecompileGlobalShaders`, `CompileLiveCoding` and `FindGameplayTagReferencers` succeed when they run out of time: the first three with `Status: "Timeout"` (or `CompileState: "Timeout"`) in their artifact, and `FindGameplayTagReferencers` with `TimedOut: true` in its artifact. `FillForm` succeeds as well when the overall deadline is reached with fields it has not touched. `WaitForCondition` and `RunFunctionalTest` return `ExecutionFailed` with `Data.TimedOut: true`. For example, `StartPIE`, `LoadMap`, `WaitForWidget`, `CompileNiagaraSystem` and `FillForm` also differ.
- **2.0.0:** They return `Timeout`, with `Success: false`. The four commands that succeeded now fail: `WaitForShaderCompilation`, `CompileLiveCoding`, `FindGameplayTagReferencers` and `FillForm` (the last only when fields remain untouched at the overall deadline; it returns `Timeout` even if some of the fields it did process failed, and the result of each field stays in `FieldResults`). The artifact keeps `Status: "Timeout"` and `CompileState: "Timeout"`. `FindGameplayTagReferencers` returns the referencers it found so far in `Result`, so a call that missed some is not read as a success. The keys `TimedOut`, `Aborted` and `NotExecuted` are replaced by `WorkAfterTimeout` (see "Waiting, jobs and scenarios").
- **2.0.0, `RecompileGlobalShaders`:** It no longer has a deadline of its own, and its `TimeoutSeconds` parameter is removed (passing it, or any unknown parameter, returns `InvalidParams`). It updates every global shader of the active feature levels before it returns, and the editor does not respond until then, so save your work first. A compile that fails after it started returns `ExecutionFailed` with `Reason: ShaderCompilationFailed` (the original global shaders are restored) or `ShaderRestoreIncomplete` (the shaders were already incomplete before the command started, so restoring them does not make them complete). Three refusals happen before it starts and change nothing: `PreconditionFailed` with `Reason: ShaderSourceNotFound`, `ShaderCompilationPaused` or `SafeguardUnavailable`. If other shader compile jobs are still running, it is refused with `TooManyRequests` and `Reason: OperationInProgress`. If the deadline of the request itself passes, the update keeps running. Do not send the command again; once the editor responds again, confirm the result from the `finished` line the command writes to the editor log.
- **Migrate:** Branch on `ErrorCode`, not on these keys, when you move. A script that treated a successful response of the four commands as "finished" has to check `ErrorCode: Timeout` as well. Remove `TimeoutSeconds` from calls to `RecompileGlobalShaders`, call `WaitForShaderCompilation` before it (in a scenario, put a `WaitForShaderCompilation` step before the step), and check `ErrorCode` and `Result.Reason` for a failure: a scenario retries `ExecutionFailed` steps, so a compile that keeps failing freezes the editor on each retry.

### ⚠️ Breaking: the HTTP status of `Timeout` is 504
- **Now:** `Timeout` is HTTP 408, as `api.md` documents.
- **2.0.0:** `Timeout` is HTTP 504.
- **Migrate:** If your scripts read the HTTP status directly, accept 504.

### ⚠️ Breaking: a request refused during shutdown is `NotAllowed` with `Reason: EngineExitRequested`
- **Now:** A request that the queue does not accept while the engine is exiting returns `InternalError`.
- **2.0.0:** It returns `NotAllowed` with `Reason: EngineExitRequested`.
- **Migrate:** Treat it as a refusal, not an internal error.

### ⚠️ Breaking: a request refused by the origin restriction is `PolicyViolation`
- **Now:** An HTTP request refused because of where it comes from returns an `ErrorCode` of `Forbidden`, which is not in the table of `ErrorCode` values.
- **2.0.0:** It returns `PolicyViolation`.
- **Migrate:** Treat `Forbidden` as `PolicyViolation`.

### ⚠️ Breaking: a command still loading is `TooManyRequests` with `Reason: IntegrationLoading`
- **Now:** A command of an integration in the `Pending` or `Loading` state returns `CommandNotFound`.
- **2.0.0:** It returns `TooManyRequests` with `Reason: IntegrationLoading`.
- **Migrate:** Retry on `TooManyRequests` instead of treating the command as missing.

### ⚠️ Breaking: a busy job queue returns `TooManyRequests`
- **Now:** The three capture areas return `NotAllowed` when the queue is full, a restart attempt returns `Conflict`, and Automation succeeds and reports the error in its report.
- **2.0.0:** All return `TooManyRequests`.
- **Migrate:** Retry on `TooManyRequests`.

### ⚠️ Breaking: the Play-In-Editor check runs before argument validation
- **Now:** During a Play session, a write with an invalid argument returns the validation error.
- **2.0.0:** The Play session check runs first, so the same call returns the refusal for the Play session. For example, this affects the World Partition, MVVM, Level, Enhanced Input and Mass writes.
- **Migrate:** If you branch on the `ErrorCode` of a write during a Play session, check it.

### ⚠️ Breaking: a closed safety flag is reported before the other refusals
- **Now:** When a call has more than one problem, some commands check the safety flags (for example `DisableSave`, `AllowLogDump` and `AllowKeyboardInput`) after the arguments, the Play session, an open dialog or the environment. The same call then returns the `ErrorCode` of the other problem.
- **2.0.0:** A call that a closed safety flag refuses returns `PolicyViolation` before any of those. A missing capability is still reported before the flag.
- **Migrate:** On `PolicyViolation`, open the flag that the message names, or stop making the call. If you branch on the `ErrorCode` of a call that a flag refuses, check it.

### ⚠️ Breaking: `DisableSave=True` refuses more commands that write to disk
- **Now:** Commands that write to disk in ways other than saving, deleting, moving or renaming do not check `DisableSave`. For example, the Gameplay Tag and Primary Asset Type commands write settings files, `CommitSandboxChanges` writes the sandbox changes to disk, and some commands save the asset they create.
- **2.0.0:** With `DisableSave=True`, the following commands, and the `Toolset.` commands and official tools that do the same thing, return `PolicyViolation`: `AddGameplayTag`, `RemoveGameplayTag`, `RenameGameplayTag`, `AddRestrictedGameplayTag`, `AddCueTag`, `RemoveCueTag`, `AddPrimaryAssetType`, `RemovePrimaryAssetType`, `CommitSandboxChanges`, `CreateWidgetBlueprint`, `CreatePhysicsAsset`, `ConstructNiagaraBPWrapperFromSystem`, `ConstructNiagaraBPWrapperFromComponent`, `CreateGroomBinding`, `CreateGeometryCacheGroomBinding`, `BakeGroomRBFDeformation`, `GenerateGroomFollicleMaskTexture` and `GenerateGroomStrandsTextures`. With the default `DisableSave=False`, they work as before.
- **Migrate:** If you run with `DisableSave=True` and call these commands, take the calls out, or start the editor without `DisableSave`.

### ⚠️ Breaking: with `DisableSave=True`, commands that run arbitrary code are refused
- **Now:** `RunEditorPythonScript`, `ExecuteConsoleCommand`, `RunNamedEditorCommand`, `RunEditorUtilityBlueprint`, `ReloadPythonCommands` and the commands your project defines in Python do not check `DisableSave`.
- **2.0.0:** With `DisableSave=True`, these commands and their `Toolset.` versions return `PolicyViolation` whatever they would do, including read-only scripts and console commands. Granting a capability does not lift the refusal. With the default `DisableSave=False`, they work as before.
- **Migrate:** Use named query commands to read, or start the editor without `DisableSave`.

### ⚠️ Breaking: some writes to a sequence are refused whatever is granted
- **Now:** `SetSectionRange` can report success without changing the range. `SetSectionProperty` and the generic property commands write structs and containers.
- **2.0.0:** The following are refused, and granting a capability does not change that.
  - `SetSectionRange` refuses an `EndFrame` less than `StartFrame`, and frames too large to convert to ticks, with `InvalidParams`, and a locked section or a read-only sequence with `PreconditionFailed`.
  - Placing a decoration class that cannot be used (abstract, deprecated and so on) into a reference is `InvalidParams`, the same check as `AddDecoration`.
  - A write that needs a Sequencer capability, sent without a session, is `CapabilityNotAvailable`.
  - `Weight` inside the `Params` of an animation section and the `Decorations` of a track or section can no longer be written with property commands. The refusal is `InvalidParams` with `Result.Reason: PropertyHasDedicatedCommands`, and `Result.SuggestedCommands` names the commands to use.
- **Migrate:** When you move to 2.0.0, change the call. Start a session before a write that needs a Sequencer capability. A whole `Params` value written back as it was read contains `Weight`, so leave `Weight` out.

### ⚠️ Breaking: a property command that writes `SectionRange` returns `InvalidParams`
- **Now:** A property command that writes `SectionRange` is refused with `PolicyViolation`.
- **2.0.0:** It is refused with `InvalidParams` and `Result.Reason: PropertyHasDedicatedCommands`, and `Result.SuggestedCommands` names `SetSectionRange` and `SetMixerSectionRange`.
- **Migrate:** Use those commands. If you branch on the `ErrorCode` of this refusal, accept `InvalidParams` when you move to 2.0.0.

### ⚠️ Breaking: a property command that writes a Material Instance setting with its own command returns `InvalidParams`
- **Now:** A generic property command, such as `SetAssetProperty`, that names one of these settings of a Material Instance is refused with `PolicyViolation`: `NaniteOverrideMaterial.bEnableOverride`; `EmissiveBoost`, `bOverrideEmissiveBoost`, `bOverrideDiffuseBoost`, `bOverrideExportResolutionScale` and `bOverrideCastShadowAsMasked` in `LightmassSettings`; `EnumerationObjects`; `SpecularProfileOverride`; `ToonProfileOverride` (UE 5.8 only); and `AtlasData` in `ScalarParameterValues`.
- **2.0.0:** It is refused with `InvalidParams` and `Result.Reason: PropertyHasDedicatedCommands`, and `Result.SuggestedCommands` names `SetMaterialInstanceOverrides`, or `SetMaterialInstanceCurveAtlasParameter` for `AtlasData` (both added in 2.0.0).
- **Migrate:** Use those commands when you move to 2.0.0. If you branch on the `ErrorCode` of this refusal, accept `InvalidParams`.

### ⚠️ Breaking: an unavailable GameFeature operation in a commandlet is `AbilityUnavailable`
- **Now:** `CreateGameFeaturePlugin` and `DeleteGameFeaturePlugin` return `NotAllowed` in a commandlet.
- **2.0.0:** They return `AbilityUnavailable`.
- **Migrate:** Read `AbilityUnavailable`.

### ⚠️ Breaking: a limit outside the allowed range is refused
- **Now:** A command rounds a time limit into its range (for example `CompileNiagaraSystem`, the LiveLink discovery and the lower limit of `WaitForWidget`), or accepts a value that has no effect (the `TimeoutSec` of `RunEditorPythonScript`).
- **2.0.0:** A value outside the allowed range returns `InvalidParams`, and the command does not run. The range is declared in the schema (`Minimum`, `Maximum` and `ExclusiveMinimum`) and is read with `DescribeCommand`. A value that has a special meaning stays inside the range (the `AbortAfterSeconds` of `RunEditorPythonScript`: 0 means "do not abort"). For example, the ranges are `CompileNiagaraSystem` 5 to 110 seconds, `WaitForWidget` 0.05 to 30 seconds for the timeout and 0.05 to 5 seconds for the polling interval, `LoadMap` and `StartPIE` above 0 up to 120 seconds, the shader and Live Coding commands 5 to 300 seconds, and `DiscoverLiveLinkMessageBusProviders` 1 to 30 seconds for `DurationSeconds`.
- **Migrate:** Send a value inside the range that `DescribeCommand` declares.

### `CompileNiagaraSystem` measures its deadline by the clock on the wall
- **Now:** The deadline is the sum of the editor's frame times, so a slow frame makes the call wait longer than the number of seconds you passed.
- **2.0.0:** The deadline is measured by real elapsed time, so it ends at the number of seconds you passed, and a call can end sooner than in 1.x when the editor's frames are slow.
- **Migrate:** Pass a deadline that is long enough for the compile, and do not rely on the extra wait.

### ⚠️ Breaking: a field of an AnimNotify that cannot be edited is `PolicyViolation`
- **Now:** The generic property commands return `NotAllowed` for a field of an AnimNotify that cannot be edited.
- **2.0.0:** They return `PolicyViolation`.
- **Migrate:** Branch on `PolicyViolation`.

### ⚠️ Breaking: a value of the wrong type is `InvalidParams`
- **Now:** `SetPCGNodeProperty` and the StateTree `AddPropertyBinding` return `ExecutionFailed` for a value of the wrong type.
- **2.0.0:** They return `InvalidParams`.
- **Migrate:** Branch on `InvalidParams`.

### ⚠️ Breaking: a partly unavailable operation is `AbilityUnavailable`
- **Now:** An operation that the environment makes impossible returns another code. For example, `SetTransformGizmoSize` returns `InvalidParams` for `AxisSizeMultiplier`, the Niagara `DuplicateEmitter` returns `NotAllowed`, and `GetTransformGizmoSize` reports a reason in `AxisSizeMultiplierUnavailableReason`.
- **2.0.0:** These return `AbilityUnavailable`.
- **Migrate:** Branch on `AbilityUnavailable`.

### ⚠️ Breaking: file commands refuse a bad path with `InvalidParams`, a place that is not allowed with `NotAllowed`, and a missing file with `NotFound`
- **Now:** The commands that take the path of a file or a folder answer in their own ways. For example, `ImportFaceFromDna` and `FitFaceFromBodyWithEyesTeethDna` answer `NotAllowed` for a path that is badly written, a file with the wrong extension or size, and a file that does not exist. `CreateGameFeaturePlugin` and `RunEditorPythonScript` answer `InvalidParams` for a place that is not allowed. `ExportFBXFromRig` writes to any path you name.
- **2.0.0:** The answer follows one rule. A path that is badly written (empty, too long, a character Windows does not allow, a reserved device name, a network path, and so on), or a file with the wrong extension or size, is `InvalidParams`. A place that is not allowed is `NotAllowed`. A file that does not exist in an allowed place is `NotFound`. The message names the argument and the places that are allowed, shown with markers such as `<ProjectDir>/`, and it does not carry the value you passed or an absolute path. `ExportFBXFromRig` is `NotAllowed` outside the places it may write to (see "Capabilities and ini settings").
- **Migrate:** If your code branches on `ErrorCode` for these commands, read the new codes. Which commands change is listed with 2.0.0.

### ⚠️ Breaking: a relative file path is read from a fixed place
- **Now:** A relative path given to the DNA commands of MetaHuman (`ImportFaceFromDna`, `FitFaceFromBodyWithEyesTeethDna`), to `ReimportGroom` or to `RunEditorPythonScript` (`ScriptPath`) is read from the working directory of the editor process, which depends on how the editor was started.
- **2.0.0:** A relative path is read from a fixed place: the project root for `DnaFilePath`, for `SourceFilePath` of the Groom commands and for `ImportFilePath` of `ImportFBXToRig`; the `Saved` folder for `ExportFilePath` of `ExportFBXFromRig`; the `Content` folder for `ScriptPath`. A call that relied on the working directory of the process is answered with `NotFound` or `NotAllowed`. The groom reimport that leaves `SourceFilePath` out and uses the source recorded in the asset is checked in the same way, and a recorded source on a network path (`\\server\...`) is `InvalidParams`.
- **2.0.0 (added):** A path that a response shows with a marker, such as `<ProjectSavedDir>/Imports/hair.abc`, can be passed unchanged to a parameter that takes a file path. The markers are `<ProjectDir>`, `<ProjectContentDir>`, `<ProjectSavedDir>`, `<ProjectIntermediateDir>`, `<ProjectPluginsDir>`, `<EngineDir>`, `<EnginePluginsDir>`, `<UserDir>` and `<HomeDir>` (case and the direction of the slash do not matter); a marker that points outside the allowed places is refused after it is replaced.
- **Migrate:** Pass an absolute path or a path with a marker, or a relative path that is correct from the place above. `ExportFBXFromRig` with a relative path is not refused: it now writes under `Saved`, so check where the file goes.

### ⚠️ Breaking: `AddCueTag` and `RemoveCueTag` answer with specific codes, and `RemoveCueTag` removes only from the source you name
- **Now:** `RemoveCueTag` removes the tag from every tag file that holds it, even when you pass `SourceName`. When the same name is registered only as a redirect (a rename from an old name), it removes the redirect and succeeds. A tag that does not exist is `NotFound` or `ExecutionFailed`. `AddCueTag` answers `ExecutionFailed` (or succeeds) for a tag that already exists, and `ExecutionFailed` for a tag that is badly written or whose source cannot take it.
- **2.0.0:** `RemoveCueTag` with `SourceName` removes the tag only from the tag file of that source, and the change leaves every file unchanged when it is refused. A tag that is not in that source is `NotFound` (also when you name a source in C++ or in a data table). A tag that is also in another tag file is `NotAllowed`, and the response names the other source, so decide which file keeps it and tidy the `.ini` files first. A name that is registered only as a redirect is `NotFound` with the reason that it is a redirect; remove a redirect in the Gameplay Tags page of the project settings. A tag that is also registered in C++ or in a data table is removed from the tag file only, and `TagStillRegistered: true` says that the tag remains. The `Toolset.` versions of the two commands carry no `SourceName`, so `RemoveCueTag` there still removes the tag from every tag file that holds it. `AddCueTag` answers `Conflict` for a tag that already exists, `InvalidParams` for a tag that is badly written or for a source that cannot take it (C++, a data table or a Restricted source), and `NotAllowed` when the nearest Restricted tag above does not allow ordinary children. `RemoveCueTag` answers `AbilityUnavailable` when the GameplayAbilities plugin is disabled. `SourceName` can be written without `.ini`, and the response says the name of the source that was written.
- **Migrate:** If you pass `SourceName` to `RemoveCueTag` and relied on the tag disappearing from other files too, remove it from each file or tidy the files first. Read the new codes if your code branches on them.

### ⚠️ Breaking: request text is checked the same way on every entry
- **Now:** Some entries convert or ignore text that is not valid UTF-8, a string with `\u0000`, very deep nesting and an MCP `arguments` that is not an object; some accept a step `Params` that is not an object.
- **2.0.0:** Every entry refuses these with `InvalidParams` (MCP: `-32602`). Nesting is limited to 64 levels for the whole body. A WebSocket `RequestId` and an MCP `id` are limited to 128 visible characters (MCP `id`: or an integer within ±(2^53−1)). An MCP `SessionId: null` is refused too. A request file for the CLI is refused in CP932, and UTF-16 is accepted only with a BOM.
- **Migrate:** Send UTF-8, keep `Params` and `arguments` as objects, and use short visible request IDs.

### ⚠️ Breaking: `ApplyStackIssueFix` fails when there is no NiagaraSystem at the path
- **Now:** `UAIP.Editor.Niagara.ApplyStackIssueFix` succeeds with `Applied: false` when the asset does not exist or is not a NiagaraSystem, the same way as for a fix that does not apply.
- **2.0.0:** It returns `NotFound` when the asset does not exist or is not a NiagaraSystem. When the NiagaraSystem exists and the fix does not apply, it still succeeds with `Applied: false`.
- **Migrate:** Treat `NotFound` as a wrong asset path or asset type.

### ⚠️ Breaking: `ImportDataTableFromCSV` refuses CSV that it accepts now
- **Now:** Importing into a `CompositeDataTable` succeeds and empties its list of parent tables. Importing into a table whose CSV has no column besides the row name succeeds and deletes every row. A column that names no member, or repeats one, is accepted and its values are lost or end up elsewhere. A table keyed by a row member (`ImportKeyField`) expects one column more than `ExportDataTableToCSV` writes.
- **2.0.0:** The first two return `InvalidParams`. So does a column that names no member, repeats one or names the key member, in Merge mode and in Replace mode of a table keyed by a row member. So does a Merge whose rows would get the same name when imported, or that names an existing row whose name is only spaces or commas. A table keyed by a row member takes exactly the exported columns, and one column more is `ExecutionFailed`. A cell that cannot be read in a column that can contain references or select a type stops the whole import.
- **Migrate:** Import into a parent table instead of the composite table, use `AddDataTableRow` for a table with no CSV column, send only columns that name members, and for a table keyed by a row member send the columns the export writes. Fix the reported row and column before retrying.

### ⚠️ Breaking: `SetMetaSoundNodeProperty` refuses a value that the input does not accept
- **Now:** A value of a kind that the data type of the input does not accept, such as a `String` for a `Float` input, is written and the call succeeds, but the engine does not use it.
- **2.0.0:** The call is refused with `InvalidParams` before anything is written. `Bool`, `Int32` and `Float` inputs accept `Bool`, `Int` and `Float`; a `Time` input accepts only `Float`; a `Trigger` input accepts `Bool` and `Int`; a `String` input accepts only `String`; an enum input accepts all four (`Int` is preferred). `WaveAsset` and array inputs cannot be written with this command, and an `Audio` input receives its value through a connection.
- **Migrate:** Send a kind that the input accepts. Set asset and array inputs in the MetaSound editor, or connect a node output to them.

### ⚠️ Breaking: `SetMetaSoundNodeProperty` refuses the string `***` for every input
- **Now:** A value that holds `***` is refused when the target is secret or cannot be shown not to be. Other targets are written.
- **2.0.0:** A `StringValue` that is `***`, or holds it as a value such as `(Address=***)`, is refused with `Result.Reason: MaskPlaceholderValue`, whatever the data type and name of the input. `AllowMaskPlaceholderValue` stores it only in an input that accepts `String`.
- **Migrate:** Leave the write out to keep the value. If you mean to store the text itself in a string input, set `AllowMaskPlaceholderValue`.

## Identifiers and references

### ⚠️ Breaking: identifiers in a response take the same form and key name as in a parameter
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** `AssetPath` in a response can be an object path (for example in `ListSoundClasses`, `ListPrimaryAssets` and the DataLayer commands), a class is given by its short name, a reference is quoted export text, a GUID has hyphens, and a key that holds the same identifier as a parameter often has another name. `GetOpenAssets` and `GetSelectedAssets` give only an object path.
- **2.0.0:** `AssetPath` is the package path, a class is its full path, a reference is a plain object path, a GUID is 32 hexadecimal digits without hyphens, and a key that holds the same identifier as a parameter has the parameter's name. The replacement is made with no period in which both are returned.
- **Migrate:** Update code that parses identifiers in responses when you move to 2.0.0.

### ⚠️ Breaking: `TabId` means a Slate tab id only
- **Now:** `TabId` matches part of a tab id in `CaptureGraphViewportImage`, `DumpSelectionState`, `ListGraphNodes`, `DragGraphNode` and `ConnectGraphPins`, and is read as an asset path in `FrameGraphAll`, `FrameGraphSelection`, `SetGraphSelection` and `SetGraphZoom`.
- **2.0.0:** `TabId` is an exact Slate tab id. An asset is given as `AssetPath`. `DragGraphNode` and `ConnectGraphPins` keep their 1.x `TabId` (see "Graph editing").
- **Migrate:** Pass the exact tab id.

### ⚠️ Breaking: `ActorIdentifier` holds the object path of an actor
- **Now:** A Runtime response that returns an actor gives its path in `Path` or `SpawnedActorPath`.
- **2.0.0:** Every response that returns an actor carries the object path in `ActorIdentifier`, and those two keys are replaced. For example, `PlaceActorInLevel` and `GetActorTransform` carry it.
- **Migrate:** Read `ActorIdentifier`.

### ⚠️ Breaking: the Foliage read commands read the editor's world
- **Now:** `GetFoliageInstanceCount`, `GetFoliageInstances`, `GetFoliageTypeInfo` and `ListFoliageTypes` read the running world during a Play session.
- **2.0.0:** They read the editor's world.
- **Migrate:** Do not rely on these commands to read the Play session.

### ⚠️ Breaking: `ListPlayWorlds` uses the selector keys
- **Now:** `ListPlayWorlds` and the context of a response return `PIEInstance` and `NetMode`.
- **2.0.0:** They return `TargetPIEInstance` and `TargetNetRole`, the same keys that select a world.
- **Migrate:** Read the new keys.

### ⚠️ Breaking: a widget reference of the wrong type is `NotFound`
- **Now:** A widget reference of the wrong type returns `InvalidParams` with `TypeMismatch`.
- **2.0.0:** It returns `NotFound`.
- **Migrate:** Branch on `NotFound`.

### ⚠️ Breaking: a name that matches more than one target is refused
- **Now:** A name that matches several targets is used anyway: `FocusOnActors` and `SelectActors` act on all of them, and for Niagara, Sequencer Control Rig and `TabId`, the first match is used, even for a write. For example, the labels of `SelectMenuItem` and `FocusEditorTab` use the first match.
- **2.0.0:** The call returns `InvalidParams`, with the candidates.
- **Migrate:** Give a name or an id that matches one target.

### ⚠️ Breaking: anonymous `SessionId` values work only while the session is live in the issuing process
- **Now:** You can create a session by supplying a new `SessionId` on an HTTP command. This can also work with a name that looks like an anonymous ID.
- **2.0.0:** UAIP reserves `anonymous-` and issues IDs starting with `HTTP-Anonymous-`, `MCP-Anonymous-`, `CLI-Anonymous-` or `WS-Anonymous-`. Prefix checks ignore case. You can reuse only an exact match for an ID issued by the same process before the session starts ending. Unissued IDs, IDs of ended sessions and IDs from before a restart return `InvalidParams` (`-32602` at MCP intake). If the session expires while an accepted MCP command is queued, the response has `result.isError=true` and `InvalidParams` in `content`.
- **Migrate:** To start fresh, omit the ID or use an ordinary name such as `build-review` on an HTTP command or through MCP. Copy the ID from the response exactly when querying a pending result. On WebSocket, omit the ID or use your connection's `Welcome` ID. Reconnect if it expires. Disconnecting alone leaves the session alive. A CLI stream keeps the ID of the first line that passes format and session checks. Omit the ID if only the one supplied on a later line expires. Restart the stream if the original ID expires.

## Secret values

### `SetConfigValue` masks the new value of a secret key
- **Now:** `SetConfigValue` masks only `OldValue` for a secret key.
- **2.0.0:** It also returns `***` for `NewValue`, even for a new key. `IsMasked` is `true` and `MaskedFields` lists the masked fields. A successful `DryRun` always lists one masked entry in `WouldChange` for a secret key, even when the values match.
- **Migrate:** Keep the value you sent if you need it. Check `MaskedFields` before reading the response. For a secret key, the entry in `WouldChange` does not tell you whether the value differs.

### ⚠️ Breaking: three older secret-mask keys are removed
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** `SetSettingsValues` returns `MaskedReason` on the change entries, four StateTree commands (`GetStateTasks`, `GetStateEnterConditions`, `GetStateTreeGlobalTasks`, `GetStateTreeEvaluators`) return `MaskedDueToPolicy` (always `false`), and DataRegistry's `GetItems`, `GetAllCachedItems` and `AcquireItems` return `MaskedFieldCount`.
- **2.0.0:** The three keys are removed, with no period in which both are returned. The marks are `IsMasked`, `MaskedFields` and `UnverifiedMaskedFields`. The DataRegistry commands and the change entries of `SetSettingsValues` gain `IsMasked` and `MaskedFields`. The four StateTree commands are different: they no longer mask the class name, so they return neither `MaskedDueToPolicy` nor `IsMasked`. `GetStateNodeProperty` and `GetStateTreeParameters` keep `IsMasked`.
- **Migrate:** Read `IsMasked` and `MaskedFields` where they are returned now, except in the four StateTree commands, where a class name is always readable and `null` means that the node has no class. Ignore `MaskedDueToPolicy`.

### ⚠️ Breaking: the MetaSound, StateTree and WorldConditions reads no longer return `<redacted>`
- **Now:** `GetMetaSoundInfo` returns `"<redacted>"` for a string or object input. The StateTree reads put `"<redacted>"` in place of class names and leave out target state ids during a Play session. `GetWorldConditionInfo` redacts the value of a `FWorldConditionContextDataRef` property.
- **2.0.0:** Values that are not secret are returned, and the string `<redacted>` appears in none of these responses or artifacts. A MetaSound `DefaultValue` is a string, `null` or an array: an asset is its path, an empty or missing reference is `null`, and an array is a JSON array. A secret value, which includes every string, is `"***"` with `IsMasked: true`, and `IncludeSecretValues` returns the plain value under the usual three permissions. A StateTree read returns the same response during a Play session as outside it, and a class name is a string, or `null` for a node with no class. A context data reference is text such as `(Name="Actor",Index=255)`. The `<redacted>` that hides values in logs and audit records does not change.
- **Migrate:** Remove comparisons with `<redacted>`. Test `IsMasked` for a hidden value, and accept `null` and arrays.

### ⚠️ Breaking: a value in a name-to-value map gets its own `IsMasked`
- **Now:** `DumpMassEntityConfig` returns `Properties` in `OwnTraits[]` as a map, and puts `IsMasked: true` and `MaskedFields` beside it when something is masked. `GetWidgetProperties` (`Properties`), `SetWidgetProperties` (`PreviousValues`) and `GetSlotProperties` return only `MaskedFields`.
- **2.0.0:** The map has a shape that lets each value carry `IsMasked`. The input of a write, `InitialProperties` and the `Properties` of `SetWidgetProperties`, takes the same shape, so what you read can be passed to a write.
- **Migrate:** Read `MaskedFields` in the UMG responses now.

### ⚠️ Breaking: Conversation and PCG nodes reject `***` for secret properties
- **Now:** The 1.x documentation excludes Conversation and PCG node properties from the rules for writing back masked values.
- **2.0.0:** `SetConversationNodeProperty` (including text properties), `SetPCGNodeProperty`, `SetCustomCppPCGNodeProperty` and `SetCustomBlueprintPCGNodeProperty` reject `***` for a secret property before type conversion, even for numbers and Booleans. They return `InvalidParams` with `Result.Reason: MaskPlaceholderValue`.
- **Migrate:** Omit the field to keep its value, or send the actual value to change it. Set `AllowMaskPlaceholderValue: true` only to store the literal `***` in a string. Type constraints still apply.

## Edit transactions, compile and save

### ⚠️ Breaking: a write reports whether it was undone in one shared way
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** A write that fails after changing something reports it under different names: `GraphIntegrityState` (`ApplyBlueprintGraphEdit`), `TableIntegrityState` (Chooser), and `Status: RolledBack`, `RollbackFailed`, `RolledBackWithLeftovers`, `RemainingComponents` and `MissingAfterRollback` (`RemoveDynamicsChain`), `bFinalizeRolledBack` (Motion Matching), or only in the message. `RemoveDynamicsChain` answers `Success` when it put everything back.
- **2.0.0:** A failed write carries `Result.IntegrityState` (`Intact`, `RestoredByRollback` or `ChangesRemain`) and `Result.Remaining`. The other names are removed. `RemoveDynamicsChain` fails when it put everything back.
- **Migrate:** Read `Result.IntegrityState` once you move to 2.0.0, and do not treat `Status: RolledBack` as a success.

### ⚠️ Breaking: a write no longer compiles the asset
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** Many writes compile the asset they changed, by default (turned off with `SkipCompile` / `bSkipCompile`) or always. `ApplyBlueprintGraphEdit` and `SetPinDefaultValue` undo the write when the compile reports new errors. `CompileMaterial`, `CompileWidgetBlueprint`, `CompileMetaSound` and `CompileNiagaraSystem` report a failed compile in the artifact and still succeed, and `CompileControlRig` and `CompileSoundCue` always report success.
- **2.0.0:** A write only edits the asset, and every write to an asset that has a compile step carries `Result.RequiresFollowupCompile`. Only the compile commands compile. A compile command that finds errors returns `ExecutionFailed` with `Result.CompileErrors`. What happens to `SkipCompile` is announced with 2.0.0.
- **Migrate:** Call the compile command, such as `CompileBlueprint`, yourself after a write, and check its result.

### A compile that UAIP runs no longer saves the asset
- **Now:** When "Save on Compile" is enabled in the editor preferences, a compile that a UAIP command runs can save the asset, as a compile by a person does.
- **2.0.0:** A compile that UAIP runs, for example by `CompileBlueprint`, leaves the asset unsaved even when "Save on Compile" is enabled. This applies with default settings too. Compiles by a person still follow that setting. Saves made inside `ApplyValidationFix` or official tools can still happen.
- **Migrate:** If you relied on "Save on Compile", call `SaveAsset` or `SaveAllPackages` after editing.

### ⚠️ Breaking: a command that creates an asset no longer saves it
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** `CreateWidgetBlueprint`, `CreatePhysicsAsset`, the Groom import, binding and texture commands, and `CreateLegacyClothingAsset` (which also saves the Skeletal Mesh it changes) save what they create or change.
- **2.0.0:** Only a request that asks for a save saves. A created asset stays unsaved with its package marked as modified, and a response lists what was saved in `Result.SavedPackages` and the files it wrote in `Result.WrittenFiles`.
- **Migrate:** Call `SaveAsset` yourself after creating an asset.

## Graph editing

### ⚠️ Breaking: a graph parameter that is left out means the default graph of the asset
- **Now:** What a call without a graph parameter does differs by command. For example, some Blueprint commands look through every graph and others use the event graph, and `AddAnimGraphNode` of Animation Blueprint takes no graph parameter and always uses the first AnimGraph.
- **2.0.0:** In a domain with more than one graph, a command treats a missing graph parameter as the default graph of that domain, and its description says which graph that is. `AddAnimGraphNode` and the other commands without a graph parameter gain one (added in 2.0.0). The default graph of each domain is decided with the 2.0.0 list.
- **Migrate:** Give the graph explicitly (for example `GraphName`) on every call that accepts it.

### ⚠️ Breaking: responses name a node `NodeId`
- **Now:** A response gives a node under a key of its own, such as `NodeGuid`, `NodeName`, `NodePath`, `OptionId`, `TestId`, `StateId`, `TaskId`, `ModuleId`, `EmitterId` or `StateNodeId`. For example, this affects Dataflow, Conversation, `GetBehaviorTreeSubtree`, UAF, Control Rig, PCG, EQS, StateTree and Niagara. The Animation Blueprint read commands already return the same node as `NodeId`.
- **2.0.0:** The key is `NodeId`. A node that has a role in the response is `ParentNodeId`, `HostNodeId`, `OutputNodeId` or `InputNodeId`. The keys of parameters change too (see "Command names and parameter keys").
- **Migrate:** Read `NodeId` where a response already carries it.

### ⚠️ Breaking: a graph read returns its connections as `Links`
- **Now:** The list of connections has a name of its own: `Edges` (PCG, MetaSound), `Connections` (Dataflow, and inside the nodes of SoundCue) or `Transitions` (the state machines of Animation Blueprint). The ends are `From*` and `To*` (MetaSound), `FromStateId` and `ToStateId` (the state machines of Animation Blueprint), or `OutputPinIndex`, `InputNodeId` and `InputPinIndex` with no output node (SoundCue). Animation Blueprint gives only `LinkedTo` on each pin.
- **2.0.0:** A read that returns a whole graph with pins has `Nodes` and `Links`, and each link appears once. A link is written with the keys of the connect commands (`OutputNodeId`, `InputNodeId` and the pin keys), so what you read can be passed to a connect or disconnect call. `LinkedTo` on a pin uses the same keys.
- **Migrate:** Read `Links` when you move. PCG and Dataflow already use the connect commands' keys for the ends; only the name of the list changes.

### ⚠️ Breaking: the position and the class of a node in a read use shared keys
- **Now:** The position is a nested `Position` with `X` and `Y` in `GetDataflowGraphInfo`, `ListGraphNodes` and `DumpSelectionState`. MetaSound, UAF, Control Rig (`ListNodes`) and Conversation return no position. The class of a node has seven spellings: `NodeClass`, `ExpressionClass`, `SettingsClassPath`, `TypeName`, `ClassName`, `GeneratorClass` and `StructPath`.
- **2.0.0:** Each element of `Nodes` carries `NodeId`, the full path of the node's class and, in a graph that has coordinates, `NodeX` and `NodeY`. The nested `Position` and the seven class keys are replaced, and the position is added where it is missing. The name of the class key is listed with 2.0.0.
- **Migrate:** Read `NodeX` and `NodeY` when you move to 2.0.0.

### ⚠️ Breaking: a connection that would cut an existing link needs `AllowBreakOthers` (added in 2.0.0)
- **Now:** What happens when you connect to an input pin that already has a link depends on the domain. Dataflow, MetaSound and Conversation refuse such a connection, and other domains (for example Animation Blueprint, Material and SoundCue) leave the decision to the editor's schema, which can replace the old link.
- **2.0.0:** Such a connection is made only with `AllowBreakOthers: true`. Without it, the call returns `Conflict` and lists the links it would have cut in `Result.ExistingLinks`. A write that cut links (a replacement, a disconnect or a node deletion) lists them in `Result.RemovedLinks`.
- **Migrate:** To keep the old result, cut the existing link yourself with the disconnect command of the domain (for example `DisconnectBlueprintPins`) before you connect.

### ⚠️ Breaking: a connection that needs a type conversion needs `AllowConversion` (added in 2.0.0)
- **Now:** The single `ConnectBlueprintPins` accepts a type promotion while a batch in `ApplyBlueprintGraphEdit` refuses it. Animation Blueprint and Material refuse only what the schema calls impossible and leave the rest to the engine, and Conversation accepts a connection that needs a conversion node.
- **2.0.0:** A connection that needs a conversion is made only with `AllowConversion: true`. Without it, the call returns `InvalidParams` and the refusal names the conversion that is needed (the kind of node to insert, or the type to promote). A conversion that was made is reported in `Result`, with the `NodeId` of the inserted node and the pin whose type changed. `ApplyBlueprintGraphEdit` takes the parameter too.
- **Migrate:** Pass the type the pin expects, or insert the conversion node yourself.

### ⚠️ Breaking: `ApplyBlueprintGraphEdit` writes the ends of a connection like the single connect commands
- **Now:** Each end is a nested `From` or `To` object that holds a node (`NodeId` or `NodeRef`) and a pin (`PinName` or `PinId`).
- **2.0.0:** The ends use the same keys as the other connect commands: `OutputNodeId` and `InputNodeId` with the pin keys.
- **Migrate:** Nothing to do before 2.0.0. Whether the nested form keeps being accepted is not decided; this item will say so when it is.

### ⚠️ Breaking: connecting an existing link and cutting a link that does not exist succeed
- **Now:** Dataflow refuses to connect a link that already exists when the input pin has a link. `DisconnectBlueprintPins` returns `ExecutionFailed` for a link that does not exist, and Conversation returns `NotFound`.
- **2.0.0:** Both succeed with `Changed: false`. A disconnect whose node or pin does not exist is `NotFound`.
- **Migrate:** Do not branch on these failures.

### ⚠️ Breaking: the direction of a pin is no longer inferred
- **Now:** Animation Blueprint looks for an output pin of the given name first and takes an input pin if there is none, and the single Blueprint connect takes `Source*` and `Target*` and lets the schema work out which end is the output.
- **2.0.0:** The direction is given by the key (`Output*` or `Input*`) and is never inferred from the name. A call that relied on the guess no longer works.
- **Migrate:** Give each pin under the key of its direction.

### ⚠️ Breaking: deleting a node that cannot be deleted is `NotAllowed`
- **Now:** Deleting an entry, root or output node returns `Conflict` in Blueprint (`DeleteGraphNode`), Material, SoundCue and the batch edit, and `NotFound` for the root of a Behavior Tree. Some domains have no check.
- **2.0.0:** The call returns `NotAllowed`.
- **Migrate:** Branch on `NotAllowed`.

### ⚠️ Breaking: the links removed by a write are in `Result.RemovedLinks`
- **Now:** A deletion reports the links it broke under `BrokenConnections` (Blueprint), `RemovedEdges` (MetaSound and SoundCue) or `BrokenLinks` (the batch edit). Other domains report nothing.
- **2.0.0:** The three keys are replaced by `Result.RemovedLinks`, with the same elements as `Links`.
- **Migrate:** Read `Result.RemovedLinks` when you move.

### ⚠️ Breaking: a default value written to a connected input pin is `NotAllowed`
- **Now:** Blueprint returns `ExecutionFailed`, `SetAnimGraphNodeProperty` of Animation Blueprint skips the write without a message, and UAF, Control Rig, MetaSound and Niagara do not check.
- **2.0.0:** The call returns `NotAllowed`.
- **Migrate:** Branch on `NotAllowed`.

### ⚠️ Breaking: a pin is an object, not one string
- **Now:** `ListUAFPins` and the Control Rig `ListPins` return each pin as one string of the form `Name (Direction, CPPType)`. The `PinType` of Animation Blueprint holds only the category, and PCG returns its pins as an array of label strings with no type.
- **2.0.0:** A pin is an object with separate keys for its name, its identifier (an id, an index or a path, depending on the domain), its direction and its type. The one-string form is removed, and the pins of Animation Blueprint and PCG gain the missing keys (added in 2.0.0).
- **Migrate:** Do not build code on parsing that string.

### ⚠️ Breaking: a read of a tree gives `ParentNodeId` and `ChildIndex` on every node
- **Now:** `GetBehaviorTreeNodeList` returns `ParentNodeGuid` and `Depth`, with no order among siblings. `GetBehaviorTreeSubtree`, EQS and Niagara return only a nested form, and StateTree returns `ParentStateId` and a nested form whose order is the position in the array.
- **2.0.0:** A read of a tree returns a flat list in which each node carries `ParentNodeId` (null for the root) and `ChildIndex`, its order among its siblings. A read that returns a nested form carries the same two keys on each node. The parent keys of today are replaced.
- **Migrate:** Read `ParentNodeId` when you move.

### ⚠️ Breaking: the graph commands of the generic UI take the `NodeId` of the domain
- **Now:** `SetGraphSelection` and the other generic graph commands use the `NodeGuid` of the editor graph. For Material (the GUID of the expression) and Dataflow (the domain's GUID) this is a different value from the domain's own id, and `SetGraphSelection` ignores an id that matches nothing without saying so. UAF, Control Rig and PCG identify nodes by name, so their nodes cannot be passed at all.
- **2.0.0:** These commands take and return the `NodeId` of the domain.
- **Migrate:** Pass the `NodeId` that the read command of the domain returns when you move to 2.0.0.

### `AddState` adds at the end when `AfterStateId` is left out
- **Now:** `AddState` of StateTree adds the state first when `AfterStateId` is left out.
- **2.0.0:** It adds the state last among its siblings. The call still succeeds and the keys do not change; only the resulting order does.
- **Migrate:** Pass `AfterStateId` to keep the position you want.

### `RemovePCGGraphParams` also deletes the nodes that read the removed parameters
- **Now:** The Get Parameter nodes that read a removed parameter stay in the graph.
- **2.0.0:** They are deleted from the graph together with the parameter, and the generated PCG components that use the graph are regenerated.
- **Migrate:** If you add a parameter with the same name again, add its Get Parameter nodes and connections again too.

### `DragGraphNode` and `ConnectGraphPins` are Deprecated
- **Now:** `DragGraphNode` moves a graph node by a pixel offset and `ConnectGraphPins` connects two pins on a graph editor tab. From 1.3.1 they need `EditorUIAutomationExecute` (DefaultDenied) as well as `EditorUIAutomation`; granting it allows arbitrary code to run.
- **2.0.0:** Deprecated in 2.0.0; the name keeps being accepted. Use the move and connect commands of each domain instead. Their parameters and response stay as they are in 1.x; the shared graph keys on this page (such as `NodeId`, `Output*` and `Input*`) and the new meaning of `TabId` do not apply to them. They become Deprecated in the release in which every domain has its own move and connect commands; until then they are not marked Deprecated. Once they are, the `DeprecationWarning` of a successful call names the command to use for each domain, and there is no single `MigrationTarget`.
- **Migrate:** Calls written for 1.x keep working. Connect with the command of the domain (for example `ConnectBlueprintPins`). Move a node with `SetNodePosition` for Control Rig or `RepositionPCGNode` for PCG; the commands that move a node in the other domains are added in 2.0.0.

## Property read and write

### ⚠️ Breaking: a read returns `Value` as a JSON value
- **Now:** `GetActorProperty`, `GetWorldSetting`, `GetAssetProperty`, `GetBlueprintDefault`, `GetProjectSetting` and `GetDataTableRow` return `Value` as a string: the engine's text, or JSON inside a string. A value that has a reference inside falls back to text. The property reads of the domains have forms of their own.
- **2.0.0:** `Value` is the JSON value itself, in the shape given for its type below. JSON inside a string and the engine's text are no longer used.
- **Migrate:** If your code parses `Value` as text, plan to read JSON when you move.

### ⚠️ Breaking: a write takes `Value` as JSON, and engine text is refused
- **Now:** `SetActorProperty`, `SetWorldSetting`, `SetAssetProperty`, `SetBlueprintDefault`, `SetProjectSetting` and `SetDataTableRow` take the value as engine text in `Value` or as JSON in `ValueJson`, and the type decides which one is accepted. The property commands of the domains take the value in nine different ways, for example as a text `PropertyValue`, a JSON `PropertyValue`, `Value` or `DefaultValue`.
- **2.0.0:** The value is one JSON value in `Value`. A write with engine text such as `(X=1,Y=2)` where a struct is expected, or with a JSON value of the wrong type, returns `InvalidParams`; nothing is converted (a string given for a number is not read as a number).
- **Migrate:** Write references, structs and containers in `ValueJson` where the command takes it (fifteen commands; the Subsonic commands already take a JSON `Value`). Whether `ValueJson` keeps being accepted in 2.0.0 is not decided; this item will say so when it is.

### ⚠️ Breaking: a type has one form for reading and writing
- **Now:** A read and a write of the same type differ. A map is read as `{"A":1}` and written as `[{Key,Value}]`; a `TOptional` and a delegate are read as text; a Boolean is read as `"True"` and a float as `"9.5"`; an enum value that is not declared is read as `"(INVALID)"`, and bit flags as one string joined with `|`; an `FGuid`, an `FGameplayTag` and the 17 struct types of the catalog are text only; writing an `FText` back drops its key; and the path of an Instanced object that you read makes a copy when you write it back. `FDateTime` and `FInstancedStruct` can be read but not written.
- **2.0.0:** One table of forms applies to reads and writes. A Boolean is a JSON Boolean, an integer or a float is a JSON number (a 64-bit integer beyond 2^53 is a decimal string), an enum is its short name, a struct is an object of its members (a write may give only some of them and the others keep their value), a container is an array and a write replaces the whole value, a map is `[{"Key": …, "Value": …}]`, a `TOptional` is `{"IsSet": …, "Value": …}`, a delegate is `{"ObjectPath": …, "FunctionName": …}`, an `FInstancedStruct` is `{"StructType": …, "Value": {…}}`, an `FText` is a string or `{"Namespace", "Key", "SourceString"}`, an `FGuid` is 32 digits, an `FGameplayTag` is its name, an `FDateTime` is an ISO 8601 string, and a reference is a plain object path (see "Identifiers and references"). A value you read can be written back to the same path and succeeds with `Changed: false`, with four exceptions that are refused: a masked secret value (`"***"`), a float that is not finite, an enum value that the enum does not declare, and a struct containing a member that has a dedicated command or that cannot be edited (leave that member out and the rest can be written). `FDateTime` and `FInstancedStruct` become writable (added in 2.0.0).
- **Migrate:** Update code that builds or parses property values when you move to 2.0.0.

### ⚠️ Breaking: an empty reference is `null`
- **Now:** A read returns `"None"` for an empty reference, and a write accepts `null`, `""` and `"None"`.
- **2.0.0:** A read returns `null`. A write of `""` or `"None"` to a type that can be empty returns `InvalidParams` and points to `null`.
- **Migrate:** Clear a reference with `ValueJson: null` now.

### ⚠️ Breaking: `WriteInputForm` is removed
- **Now:** The write requirements of the generic commands report `WriteInputForm` (`TextOrJson`, `JsonOnly` or `None`), which says which field the value has to be given in.
- **2.0.0:** The key is removed, because the value is always JSON.
- **Migrate:** Do not branch on it.

### ⚠️ Breaking: writing the parts of a sequence with property commands needs the Sequencer capabilities
- **Now:** `SetSectionProperty` asks for `SequencerPropertyEdit`. The generic property commands, such as `SetAssetProperty`, write under their own capability (`PropertyEdit` for `SetAssetProperty`).
- **2.0.0:** The objects a sequence is made of also need the Sequencer capabilities. This applies to `SetSectionProperty`, to the commands that write through the shared property path (`SetAssetProperty`, `SetBlueprintDefault` and others), and to placing such an object into a reference or instanced-subobject property. All these capabilities are `DefaultDenied`, and a call without them returns `CapabilityNotAvailable`.
  - `SetSectionProperty` needs `SequencerStructureEdit` in addition to `SequencerPropertyEdit`.
  - Sections need `SequencerPropertyEdit` and `SequencerStructureEdit`; tracks, folders, layers, the MovieScene and its clock, conditions, easing functions and decorations need `SequencerStructureEdit`; time warp and play rate curves, channel overrides and their registry need `SequencerStructureEdit` and `SequencerKeyframeEdit`; key proxies need `SequencerKeyframeEdit`; custom bindings need `SequencerBindingEdit`.
  - Classes outside the trusted modules also need `SequencerCustomTypeEdit`, including engine plugins that are not listed (Niagara, Control Rig and Live Link, for example) and the engine's key proxies.
  - The capabilities follow the class, so this also applies outside Level Sequences, such as in Template Sequences and ActorSequence components.
  - The settings that select a function (`DirectorBlueprintConditionData`, `DynamicBinding` of a Director Blueprint binding, `Event` of an event repeater section) also need `SequencerFunctionBindingEdit` (added in 2.0.0, `DefaultDenied`).
- **Migrate:** When you move to 2.0.0, add the capabilities that the refusal names to `AllowedCapabilities`.

### ⚠️ Breaking: several properties are written as an array
- **Now:** The argument of a call that writes several properties is an object keyed by name. Its own key is `Properties` in four commands, `Params` in four, `Parameters` in two and `InitialProperties` in one, and the responses have eight shapes. For example, this affects `SetWidgetProperties` and `SetSlotProperties`.
- **2.0.0:** The argument is `Properties`, an array of `{PropertyPath, Value, Operation?, ElementIndex?, ElementKey?}`, and a response lists `Properties` in the same order as the argument.
- **Migrate:** Update the calls when you move to 2.0.0.

### ⚠️ Breaking: a name that is not known refuses the whole batch
- **Now:** `SetSlotProperties` skips an unknown name without saying so, Niagara's `SetRendererData` only logs it, `SetSettingsValues` lists it in `SkippedKeys`, `SetMultipleWorldConditionProperties` lists it in `SkippedEdits`, and PCG puts it in a text under `Warnings`.
- **2.0.0:** If any element is refused, nothing is written. `Result.Refused` lists every refused element as `{PropertyPath, ErrorCode, Reason}`, and the response's `ErrorCode` is that of the first refused element in the order of the argument. A successful write lists `Changed`, `PreviousValue` and `NewValue` for each element.
- **Migrate:** Do not send a name that does not exist, and stop reading `SkippedKeys` and `SkippedEdits`.

### ⚠️ Breaking: the values in a Runtime dump have the same forms, and a cut value is marked
- **Now:** The Runtime dumps have forms of their own. For example, an empty reference is `"None"`; a container is `{Value, TotalCount, Truncated}` with the first 32 elements; a map is a list of `[key, value]`; a string is cut at 1024 characters without a mark; and the SaveGame export and the Chooser cell commands (`ListChooserTableRows`, `GetChooserTableRow`, `SetChooserTableCell`) use the `FJsonObjectConverter` form, with keys that start in lower case and `_structType`.
- **2.0.0:** The values follow the table of forms above. A list read may cut a value by depth, count or length, and a cut value carries the truncation mark instead of being cut silently.
- **Migrate:** Update code that reads these dumps when you move to 2.0.0.

### ⚠️ Breaking: `AssertActorProperty`, `AssertWorldState` and `WaitForCondition` take a property path and a typed value
- **Now:** The commands take `PropertyName` and `ExpectedValue`, and compare the value as text.
- **2.0.0:** The property is a `PropertyPath` and the value is a typed JSON value.
- **Migrate:** Update the calls when you move to 2.0.0. The rename of `PropertyName` is listed under "Command names and parameter keys".

### ⚠️ Breaking: the keys and the path of a binding are shared
- **Now:** The families spell a binding in their own way: StateTree uses `SourceNodeId` with `SourceProperty` and `TargetNodeId` with `TargetProperty` (one level), UMG uses `WidgetName` with `PropertyPath`, MVVM uses `Source` and `Destination` objects, Subsonic uses `ParameterName` or `EventTag` with `Index` and `PropertyName`, and Chooser uses `InputValue` with `Binding`, `ContextIndex` and `PropertyBindingChain`. None of them shares the path parsing or accepts an index.
- **2.0.0:** The source and the target property are `SourcePropertyPath` and `TargetPropertyPath`, with the same path grammar as property paths. A family that has only a target property uses `PropertyPath`. The other keys of a source or a target carry the prefix `Source` or `Target` (not `Destination`).
- **Migrate:** Update the calls when you move to 2.0.0.

### ⚠️ Breaking: adding and removing a binding mean the same in every family
- **Now:** Adding a binding to a target that already has one replaces it without saying so in StateTree, UMG, Subsonic and Chooser, and MVVM accepts a duplicate. Removing a binding that does not exist returns `Removed: true` in StateTree, `ExecutionFailed` in UMG, and `NotFound` in MVVM and Subsonic.
- **2.0.0:** In a family where a target holds one binding, adding to a target that already has one returns `Conflict` and lists the existing binding in `Result.ExistingBindings`, unless `AllowReplace: true` is given. Adding a binding that already exists, and removing one that does not exist, succeed with `Changed: false`. `NotFound` is returned only when the node, widget or view model that would hold the binding does not exist. A write that replaced or removed bindings lists them in `Result.RemovedBindings`.
- **Migrate:** Pass `AllowReplace: true` where you replace on purpose, and do not branch on the failure for a binding that does not exist.

### ⚠️ Breaking: an `FInstancedStruct` cell is `{"StructType": …, "Value": …}`
- **Now:** A Chooser cell that holds an `FInstancedStruct` is an object `{"_structType": "<struct path>", <fields>...}`.
- **2.0.0:** It is `{"StructType": "<struct path>", "Value": {…}}`, the form of the table above.
- **Migrate:** Update code that reads or writes these cells when you move. Whether the `_structType` form keeps being accepted is not decided; this item will say so when it is.

### ⚠️ Breaking: a type put into a reference needs the capability of its domain
- **Now:** Of the classes written into a reference with `SetAssetProperty` and the same-shaped commands, only those of `UAIP.Editor.Material` are checked for the domain's own capability (`MaterialCustomTypeEdit` / `MaterialCustomNodeEdit`, on top of `PropertyReferenceEdit`).
- **2.0.0:** The other domains ask for the capability of their own types too. While the integration that judges a type is not available, putting that type into a reference is refused, with `Result.Reason` saying why. Checks cover nested structs, soft references, pin and variable defaults and CSV values. Referring to components outside `/Script/Engine` and `/Script/LiveLinkComponents`, including Niagara, UMG and Paper2D, needs `ComponentCustomTypeEdit`. UAF types that can hold soft paths or dynamically selected structs need `UAFReferenceEdit`. In `SetUAFPinValue`, an empty string resets all fields of a single struct pin containing references. UAIP checks the expanded initial value before saving it and returning it in the response artifact. A reference to a redirector that leads to no asset is refused, hard references included. When you invoke `AddSetParameterEntry`, `AddSetParametersModule`, `AddUserVariables`, `SetStackInputData`, `SetRendererData`, `SetSystemData`, or `SetEmitterData` through `Toolset.*`, UAIP applies the same type checks as the corresponding Niagara command before calling the tool.
- **Migrate:** When you move to 2.0.0, grant the capability that the refusal names. If the refusal is about an unavailable integration, check it with `UAIP.Core.ListIntegrations`. Load a type that a domain needs to check before writing a soft reference to it, even when you hold the capability. Replace a reference to a redirector that leads nowhere with the real asset.

### ⚠️ Breaking: pin and variable defaults can change form
- **Now:** For example, `SetPinDefaultValue` accepts a pin default as text. `AddBlueprintVariable` does not accept a reference default.
- **2.0.0:** Blueprint, Control Rig and UAF struct pins and Control Rig and UAF variable defaults can store full paths. An unresolved hard reference in a struct can become empty. Blueprint refuses struct pin values containing a nonempty `FInstancedStruct`, a nonempty PropertyBag or a set `TOptional` because compilation loses their contents.
- **Migrate:** Read the stored value back before comparing it. Leave those fields empty on Blueprint pins. For a direct reference on `AddBlueprintVariable` or `SetBlueprintVariableDefault`, pass a full object path or `None` and load hard reference targets first.

### ⚠️ Breaking: a write to an object is refused while the integration that judges its type is not available
- **Now:** This refusal is new in 2.0.0.
- **2.0.0:** A generic property write, such as `SetAssetProperty`, to an object of a type that an integration judges (for example, material expressions and Control Rig) is refused before anything changes while that integration is not available, with `Result.Reason` saying why.
- **Migrate:** When you move to 2.0.0, check the integration with `UAIP.Core.ListIntegrations` and follow what it reports.

### ⚠️ Breaking: a write that copies an object needs the capabilities of the types it brings along
- **Now:** This refusal is new in 2.0.0.
- **2.0.0:** A write that copies an existing object asks for the capabilities that the types inside the copy, and the types they refer to, require. It is refused without them, and also while the integration that judges one of those types is not available. By default it also refuses a soft reference whose type cannot be determined.
- **Migrate:** When you move to 2.0.0, grant the capability that the refusal names, or create a new object from a class and write only the values you need. Only for undetermined soft references already in the source, the operator can set `AllowUndeterminedReferencesInCopies=True` (added in 2.0.0) under `[UAIP.SafetyPolicy]` in `DefaultUAIP.ini` and restart the editor.

### ⚠️ Breaking: a write that binds a delegate needs the capability of the bound object's type
- **Now:** This refusal is new in 2.0.0.
- **2.0.0:** A write that binds a delegate asks for the capability that the type of the bound object requires. It is refused without it, and also while the integration that judges that type is not available.
- **Migrate:** When you move to 2.0.0, grant the capability that the refusal names. If the refusal is about an unavailable integration, check it with `UAIP.Core.ListIntegrations`.

### ⚠️ Breaking: `SetAnimNotifyProperty` copies the object given to an `Instanced` property
- **Now:** A path in `Value` given to a property that is itself an `Instanced` object reference can put the object itself into the notify, so that it is shared with its original owner. A class path is refused.
- **2.0.0:** An object path is copied into the notify, a class path creates a new object, and `None` or an empty string clears the property. A path to a class default object or an archetype, which includes a non-`None` `DefaultValueText` of such a property, returns `InvalidParams`.
- **Migrate:** When you move to 2.0.0, pass the class path where you write back such a `DefaultValueText`, and do not rely on the property pointing at the object you named.

### ⚠️ Breaking: a property write that passes some Material Instance settings inside a struct or an array is refused
- **Now:** A generic property command, such as `SetAssetProperty`, that passes a `NaniteOverrideMaterial`, `LightmassSettings` or `ScalarParameterValues` value containing one of the settings listed in the Material Instance item under "ErrorCode and refusals" succeeds.
- **2.0.0:** It is refused with `InvalidParams` and `Result.Reason: PropertyHasDedicatedCommands`. A struct given as a string counts as containing every member. A JSON object with only other members, such as `DiffuseBoost` of `LightmassSettings`, is still accepted.
- **Migrate:** When you move to 2.0.0, use `SetMaterialInstanceOverrides` (added in 2.0.0), or leave those members out and pass the struct as a JSON object. A `ScalarParameterValues` value read back with `AtlasData` in it is refused too: leave `AtlasData` out, or select the curve with `SetMaterialInstanceCurveAtlasParameter` (added in 2.0.0).

### ⚠️ Breaking: replacing `ScalarParameterValues` of a Material Instance is refused when a selected curve would be lost
- **Now:** A write that replaces the array succeeds even when a curve selected for a curve atlas parameter is dropped or moves to another parameter, for example when elements are reordered, removed from the middle or added at the front.
- **2.0.0:** It is refused with `InvalidParams` and `Result.Reason: CurveSelectionWouldBeLost`, and `Result.SuggestedCommands` names `SetMaterialInstanceCurveAtlasParameter` (added in 2.0.0).
- **Migrate:** When you move to 2.0.0, keep the position and `ParameterInfo` of each element and leave `AtlasData` out, or select the curve with `SetMaterialInstanceCurveAtlasParameter`.

## Waiting, jobs and scenarios

### ⚠️ Breaking: `TimedOut`, `Aborted` and `NotExecuted` are replaced by `WorkAfterTimeout`
- **Now:** A command that stops at its deadline says so under keys of its own. `WaitForCondition` and `RunFunctionalTest` return `Data.TimedOut: true` (added in 1.3.0), `RunEditorPythonScript` returns `Data.Aborted: true` when it aborts, and a command whose wait in the queue ran out returns `NotExecuted: true`. Some commands say it only in the message, for example `AcquireItems`.
- **2.0.0:** The three keys are removed. A deadline is read from `ErrorCode: Timeout` and `Result.WorkAfterTimeout`, which is `NotStarted` (nothing was started), `Stopped` (the work was stopped, or the command only waited) or `StillRunning` (the editor goes on). When it is `StillRunning` and a command can check the result later, `Result.SuggestedCommands` names it. Values observed before the deadline may be in `Result`. `WaitForPendingInteraction` is Deprecated and keeps its 1.x response; `UAIP.Core.WaitForJob` (added in 2.0.0) returns `WorkAfterTimeout` (see "The commands that ask about, cancel or wait for the jobs of one family are Deprecated").
- **Migrate:** Branch on `ErrorCode`, then read `WorkAfterTimeout`. See also "ErrorCode and refusals".

### ⚠️ Breaking: the keys that mark a deadline, and the elapsed-time keys of these commands, are replaced
- **Now:** `RunFunctionalTest` writes `"TimedOut"` as the `Result` of a report that ran out of time. The artifacts of `WaitForCondition` and `FindGameplayTagReferencers` carry `TimedOut`, and the artifact of `WaitForWidget` carries `TerminationReason: "TimedOut"`. `RunEditorPythonScript` returns `Aborted` and `NotExecuted: false`, and a command whose wait in the queue ran out returns `NotExecuted: true`. The `ElapsedSeconds` of `FillForm` and `WaitForWidget` is a string, and other commands of this kind use `ElapsedMs`, `ElapsedSec`, `ExecutionTimeSec` or `WaitedSeconds` (for example `WaitSeconds`, `CompileLiveCoding`, the shader waits and `RunGauntletTest`).
- **2.0.0:** The `Result` of the `RunFunctionalTest` report is `"Timeout"`. The `TimedOut` keys, `TerminationReason: "TimedOut"`, `Aborted` and `NotExecuted` are removed (the `TerminationReason: "Matched"` of a match stays). A command whose wait in the queue ran out returns `WorkAfterTimeout: NotStarted`. Every elapsed time is `ElapsedSeconds`, a number of seconds that can have a fraction. The time of a single test inside the report of `RunAutomationTest`, `RunAutomationSpec` and `RunRuntimeAutomationTest` does not change.
- **Migrate:** Read `ErrorCode: Timeout` and `WorkAfterTimeout` instead of these keys, and read `ElapsedSeconds` as a number.

### ⚠️ Breaking: the `Result` of a deadline of a Toolset command and of `LoadPrimaryAsset` is an object
- **Now:** When a `Toolset.*` command or `LoadPrimaryAsset` runs out of time, `Result` is `null`.
- **2.0.0:** `Result` is an object that carries `WorkAfterTimeout`. A deadline of a `Toolset.*` command is always `StillRunning`, and carries no `SuggestedCommands`.
- **Migrate:** Do not treat a `null` `Result` as the sign of a deadline.

### ⚠️ Breaking: a scenario no longer retries a step that ran out of time
- **Now:** A step that ran out of time and returned `ExecutionFailed` (for example `LoadMap`, `CompileNiagaraSystem`, creating a GameFeature plugin and `WaitForCondition`) is retried when the step has a retry set.
- **2.0.0:** These steps return `Timeout`, and a scenario does not retry a `Timeout`, whatever `WorkAfterTimeout` says. The step fails and the scenario stops. A step that succeeded before and now returns `Timeout` (for example `WaitForShaderCompilation`) fails the step in the same way. The reason is that a step that started something would run twice, and a retry would wait beyond the deadline the step declared.
- **Migrate:** Give the step a longer deadline, or put a command that checks the state (the one named in `Result.SuggestedCommands`) in a later step.

### ⚠️ Breaking: a wait for a response that runs out is reported in the same form on every route
- **Now:** The form depends on the route. HTTP returns 408 with `ErrorCode: ExecutionFailed`, MCP returns an HTTP 200 with a JSON-RPC error -32000 (the number of "rate limit exceeded"), and WebSocket sends `{"Event":"CommandTimeout","RequestId": …}` and drops the completion that arrives later.
- **2.0.0:** If the response deadline wins, the reply carries `ErrorCode: Timeout` and `Result.WorkAfterTimeout: StillRunning`. The deadline ends the wait without cancelling the command. No second reply follows a timeout, completion or interim dialog response. HTTP command timeouts now use 504 instead of 408. Direct MCP returns HTTP 200 with the original JSON-RPC `id`. Parse `result.content[0].text` as JSON. For every command, `result.isError` is false on success and true on failure. Rate limits still use JSON-RPC errors. With the Rust bridge, check the outer `isError`, parse the outer `content[0].text` to get the original `result`, then parse its `content[0].text` to get the command response. The bridge does not resend on timeout. WebSocket sends `Event: CommandResponse` with the original `RequestId` in place of `CommandTimeout`. The wait is still 12 seconds.
- **Migrate:** Resend only if still needed and both `ErrorCode: Timeout` and `Result.WorkAfterTimeout: NotStarted` are present. With `Stopped`, edits can remain. With `StillRunning`, work may still be queued or running. In either case, check the target and any artifacts before sending again. Do the same for an old 408, a legacy MCP -32000 or WebSocket `CommandTimeout`, a 504 without a body, an unknown state or a disconnect. A status number alone cannot tell you whether the command ran. For both commands and scenarios, `exec.py` exits with code 4 for a legacy HTTP 408 regardless of the body, or a 504 with `ErrorCode: Timeout`. A 504 without a body is a general error.

### The id of a job is a GUID
- **Now:** LiveLink gives the `RecordingId` of a recording as a sequence number, and the ids of audit, PoseSearch, validation and interaction jobs have hyphens.
- **2.0.0:** A job id is a GUID of 32 hexadecimal digits without hyphens, the same form as other identifiers (see "Identifiers and references"). The Deprecated commands of one family (see below) accept an id in this form in their 1.x parameters.
- **Migrate:** Treat a job id as an opaque string.

### ⚠️ Breaking: the state of a job is one of five values
- **Now:** Each family has its own states. For example, audit has `Preparing`, PoseSearch has `Succeeded`, validation has `Preparing`, `Enumerating`, `Normalizing`, `Validating`, `Finalizing` and `Aborted`, an interaction has `AwaitingUser` and `Cause`, trace analysis has `Extracting`, HLOD reports `BuildStatus`, a restart has `Scheduled`, `CloseRetrying`, `Declined` and `ExitStarted`, a capture has `Recording` and `Stopped`, and LiveLink reports `IsRecording`.
- **2.0.0:** `State` is `Pending`, `Running`, `Completed`, `Failed` or `Cancelled`; the last three are final. A stage of a family goes in `Phase`, and `Failed` and `Cancelled` carry `Reason`. A receipt and a status response always carry `JobId`, `JobKind` (the name of the family), `State` and `StopRequired`. The Deprecated commands of one family (see below) keep their 1.x states.
- **Migrate:** Update code that reads a job's state when you move to 2.0.0.

### The commands that ask about, cancel or wait for the jobs of one family are Deprecated
- **Now:** Each family has its own commands to ask about a job, to cancel it and, for an interaction, to wait for it: `GetAssetAuditStatus`, `GetPoseSearchDatabaseIndexBuildStatus`, `GetValidationJobStatus`, `CancelValidationJob`, `GetPendingInteractionStatus`, `CancelPendingInteraction`, `WaitForPendingInteraction`, `GetTraceAnalysisStatus`, `GetHLODBuildStatus`, `CancelHLODBuild`, `GetRestartStatus` and `CancelLiveLinkRecording`. There is no command that lists the jobs of every family. Some of these commands also return the result of the job (PoseSearch, an interaction and a restart) or how far it has got (audit, validation and trace analysis).
- **2.0.0:** Deprecated in 2.0.0; the name keeps being accepted. Use `UAIP.Core.GetJobStatus`, `UAIP.Core.CancelJob`, `UAIP.Core.ListJobs` and `UAIP.Core.WaitForJob` (added in 2.0.0) instead. Their parameters and response stay as they are in 1.x; the shared job keys and states on this page do not apply to them, but their id parameters also accept the `JobId` that a 2.0.0 start command returns. They become Deprecated in the release in which the shared commands and, for PoseSearch, an interaction and a restart, a command that returns the result of the family (added in 2.0.0; its name will be added here) exist; until then they are not marked Deprecated. The `MigrationTarget` is `UAIP.Core.GetJobStatus`, `UAIP.Core.CancelJob` or `UAIP.Core.WaitForJob`, and for the three families whose status command returned the result, the `DeprecationWarning` also names the command that returns it. `UAIP.Core.WaitForJob` takes `JobId` and `TimeoutSeconds`, waits until the job has ended and returns the same response as `UAIP.Core.GetJobStatus`; when it runs out it returns `Timeout` with `WorkAfterTimeout: StillRunning` and does not cancel the job. The shared status response carries `ProcessedCount` and `TotalCount` only for a family that counts its work. `GetLiveLinkRecordingStatus` is not Deprecated: it also reports a recording that was not started through UAIP.
- **Migrate:** Calls written for 1.x keep working. When you move, ask about, cancel and wait for a job with the shared commands, and read the result with the command of the family.

### ⚠️ Breaking: a job that replaces another reports `ReplacedJobId`
- **Now:** `StartValidationJob` returns `ReplacedPreviousJob: true` when it replaces a job, and the replaced job ends as `Aborted`.
- **2.0.0:** The receipt carries `ReplacedJobId`, and the replaced job is `Cancelled` with `Reason: Replaced`.
- **Migrate:** Read `ReplacedJobId` when you move.

### ⚠️ Breaking: cancelling or stopping a job that has ended succeeds
- **Now:** For example, `CancelHLODBuild` returns `ExecutionFailed` and the LiveLink recording commands return `NotAllowed` for a job that has ended.
- **2.0.0:** `UAIP.Core.CancelJob` (added in 2.0.0) and the stop commands of a family succeed and return the actual `State`. A cancel that was accepted while the work has not stopped yet succeeds and returns `Running`. `CancelHLODBuild` and `CancelLiveLinkRecording` are Deprecated and keep their 1.x behavior (see the item above).
- **Migrate:** Do not branch on these failures.

### ⚠️ Breaking: a step reference in a scenario follows the keys of the step's result
- **Now:** A step is referred to as `${StepName.Data.<pointer>}` or `${StepName.Data}`.
- **2.0.0:** A reference is `${<StepName>.<path>}`, and the path follows the keys of the step's result (for example `Success`, `ErrorCode` and `Result.<…>`). `${Variables.<key>}` stays. A reference that cannot be resolved fails the step with `InvalidParams` and is not retried.
- **Migrate:** Whether `${StepName.Data…}` keeps being accepted is not decided; this item will say so when it is.

### ⚠️ Breaking: a scenario returns the same envelope as a single command
- **Now:** The response has `Status` (`Completed`, `Failed` or `TimedOut`) and `AllStepsSucceeded`, and a failure of the whole scenario shows as a step named `__error__` or `__session_ended__`.
- **2.0.0:** The response has the top-level `Success`, `ErrorCode` and `Result.StepResults`, in the order the steps were tried. `Status` and `AllStepsSucceeded` are removed, and so are the steps `__error__` and `__session_ended__`. `Success` is true only when every step succeeded. `Result.TotalStepCount` gives the number of steps requested, and `Result.StoppedAtStep` the step it stopped at. The `ErrorCode` is `ExecutionFailed` with `Reason: StepFailed`, `Timeout` with `Reason: StepTimeout` or `ScenarioTimeout`, `InvalidParams` for a request that is not valid, `TooManyRequests` when another run holds the slot, `PolicyViolation` when the entrance is not enabled, or `NotAllowed` with `Reason: SessionEnded`. Each step's result also carries `AttemptCount`, `ElapsedSeconds` and `Result`.
- **Migrate:** Read `Success` and `ErrorCode` instead of `Status` and `AllStepsSucceeded` when you move.

### ⚠️ Breaking: a scenario returns its artifacts as `Artifacts`, not `ArtifactIds`
- **Now:** Each step's result and the top level carry `ArtifactIds`, an array of artifact id strings.
- **2.0.0:** They carry `Artifacts`, with the same elements as the `Artifacts` of a single command (`ArtifactId`, `FilePath`, `Type` and `SizeBytes`), and `ArtifactIds` is removed, with no period in which both are returned. A step reference `${<StepName>.Artifacts[<n>]}` keeps its form.
- **Migrate:** Read `ArtifactId` from the elements of `Artifacts` when you move to 2.0.0.

### A scenario that is refused is reported in the same form at every entrance
- **Now:** A request that is not valid returns a JSON-RPC error -32602 through MCP, without an `ErrorCode`, and a request that is refused when it is submitted returns HTTP 200 over HTTP. How the session id is read also differs by entrance.
- **2.0.0:** Every entrance (HTTP, MCP, WebSocket and the command line) takes the same request and returns the envelope of the previous item, with `InvalidParams` for a request that is not valid. How the HTTP status and the other details are decided will be added here when they are decided.
- **Migrate:** Read `ErrorCode` from the envelope rather than from the form of the transport.

## Capabilities and ini settings

### ⚠️ Breaking: `ToolsetEditDuringPlaySession` is removed and one `[UAIP.SafetyPolicy]` setting replaces it
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** The capability `ToolsetEditDuringPlaySession` lets the `Toolset.*` commands change the editor during a Play or Simulate session. Without it they are refused.
- **2.0.0:** A setting is added to `[UAIP.SafetyPolicy]`. When it is turned on, both the `UAIP.*` commands and the tools of the official Toolsets can change the editor during a Play or Simulate session; commands that would break during a session stay refused. The setting is added and `ToolsetEditDuringPlaySession` is removed in 2.0.0, with no period in which both exist. The key and the line format are not decided yet.
- **Migrate:** If your configuration grants `ToolsetEditDuringPlaySession`, replace it with the new setting when you move to 2.0.0. If you do not, changes during a Play session are refused.

### Capability names follow one pattern
- **Now:** The names follow no single pattern. Some Runtime capabilities do not say `Runtime`, some names are only a noun, and the wording and the singular or plural vary.
- **2.0.0:** The names follow one pattern: the feature, then the object (left out when the feature itself is the object), then the verb. The capabilities of the Runtime domain start with `Runtime`; `RuntimeInspect` and `RuntimeCapture` cover the runtime as a whole, so they carry no feature name. 102 capabilities are renamed (see the table below); each old name maps to exactly one new name, and no default policy changes.
  - The old names keep being accepted in `AllowedCapabilities`, in `DeniedCapabilities` and in a role's `DeniedCapabilities`. No date has been set for removing them.
  - If one line allows a capability and another denies it, the deny wins, whichever name each line uses. A grant written with an old name takes effect only when the name leads to exactly one new name, as every name in the table does.
  - Responses, refusal messages and lists show only the new names.
  - The editor warns about old names at startup, and `ReloadCapabilities` warns about an allow and a deny that resolve to the same capability. `QueryCapabilities` and `ReloadCapabilities` list the old names that your settings still use in `DeprecatedCapabilityNames`, with `Name`, `StatedIn`, `MigrationTarget` and `MigrationTargetAlsoStated`.
  - `-uaip-reject-deprecated-aliases` does not apply to capability aliases.
- **Migrate:** None needed to keep an ini file working. When you rename the lines, rename them in every ini layer at once: a `-` line cancels only a `+` line with the same spelling, and UAIP cannot detect the mismatch. If you may go back to 1.x, write both names, because 1.x does not know the new ones; for the nine DefaultAllow capabilities, a deny written only with the new name does nothing there. Do not compare the names you read from a response with old names written into your code.

Old and new names:

| Old name | New name | Default |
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

### ⚠️ Breaking: the omission reason `BlackboardValueReadRequired` becomes `RuntimeBlackboardValueReadRequired`
- **Now:** `DumpBehaviorTreeState`, among others, returns `BlackboardValueReadRequired` in `DescriptionOmittedReason` / `VerdictUnknownReason` as the reason a Behavior Tree node's description or verdict is left out because of a Blackboard value.
- **2.0.0:** It returns `RuntimeBlackboardValueReadRequired` instead. The old value is no longer returned; values have no aliases.
- **Migrate:** When you move to 2.0.0, change scripts and code that branch on this value to compare with the new one.

### C++ extensions that declare or check capabilities
- **Now:** The `CapabilityNames` constants and your code use the 1.x names.
- **2.0.0:**
  - The constants of the renamed capabilities have new identifiers as well as new values (for example `RuntimePIEControl`), so code that uses the old identifiers no longer builds.
  - `LogVerbosityEdit` of `UAIPEditorEngineManagement` is removed (use `UAIP::Runtime::EngineManagement::CapabilityNames::RuntimeLogVerbosityEdit` and add a dependency on `UAIPRuntimeEngineManagement`). The `CVarInspect` constant of `UAIPRuntimeWorld`, `ConversationCrossGraphLink`, and `FCapabilityRegistry::RegisterDeprecated` and `IsDeprecated` are removed. `EditorWindowStateControl` moves from `UAIP::Editor::Workspace` to `UAIP::Editor::Shared` (add a dependency on `UAIPEditorShared`).
  - `FSafetyPolicy::IsCapabilityAllowed` and `FRoleGate::IsDenied` can be called only on the game thread.
  - `FCapabilityRegistry::RegisterWithAliases(Name, DefaultPolicy, Aliases[, OwnerId])` and `FRoleGate::GetDeniedCapabilities()` are added.
  - An old name that an extension declares or requires as a string is treated as the new name, with a warning.
  - A capability of your own whose name equals a new name becomes the same capability. If you register an old name with `Register` as a capability of its own, a grant applies only to the name written, a deny applies to both, and an error is logged.
- **Migrate:** Rebuild against 2.0.0 and replace the old constants. Register your capabilities together with their default policy, check your own names against the table, and do not compare names in responses with old names.

### Some limits move between flags and capabilities
- **Now:** Some limits are opened by a flag in `[UAIP.SafetyPolicy]`, and some by a capability.
- **2.0.0:** A limit that depends on who is calling becomes a `DefaultDenied` capability, and a limit that depends on the mode of the environment stays a flag that opens it. Which limits move, and how, will be added here when it is decided; the list is in the 2.0.0 changelog.
- **Migrate:** Nothing to do before 2.0.0.

### ⚠️ Breaking: `QueryCapabilities` reports `NotInThisEdition` as `UnavailableDetail`
- **Now:** With `IncludeUnavailable: true`, the elements of `RegisteredCapabilities` for a capability that the edition does not ship carry `UnavailableReason: "NotInThisEdition"`.
- **2.0.0:** They carry `UnavailableDetail: "NotInThisEdition"` instead, with no period in which both are returned.
- **Migrate:** Read `UnavailableDetail` when you move.

### Three `[UAIP.SafetyPolicy]` settings widen the places that file commands may read, write and run scripts from (added in 2.0.0)
- **Now:** The face DNA commands of MetaHuman read a `.dna` file that lives inside the project directory. `ExportFBXFromRig` writes to any path you name, and needs `SequencerFBXExport`. No setting widens a place.
- **2.0.0:** The places are fixed by default and three settings widen them. `AdditionalReadDirectories` widens where files are read from (the DNA commands and the Groom reimport; the default is the project). `AdditionalWriteDirectories` widens where `ExportFBXFromRig` may write (the default is the `Saved` folder). `AdditionalPythonScriptDirectories` widens where `ScriptPath` may run a script from (the default is the `Content` folder). A place opened for reading does not allow writing or running a script, and the reverse is also true. In a response, a place that you opened is shown as `<path>` (a place that has a marker, such as one under the home folder, keeps its marker), so keep using the path you passed. The `AnalyzeTrace` setting `ExternalTraceDirectory` and `AllowExternalTraceAnalysis` stay as they are.
- **2.0.0 (how to write a value):** Write a folder with one `/` as the separator, as in `+AdditionalReadDirectories=D:/Shared/Assets`. Do not end the value with `\` and do not write `//`. The ini reader drops everything after `//` as a comment without any warning, so `D:/Data//Private` opens all of `D:/Data`. A value that is not a full folder path (a drive root such as `D:/`, a network path, a relative path, a path with a marker, an empty value, or a value with `..` or a character Windows does not allow) is ignored when the editor starts, with a warning in the log that names the setting and the position of the value but does not repeat it.
- **2.0.0 (when it takes effect):** The settings are read when the editor starts. Restart the editor after you change them; `ReloadCapabilities` does not apply them.
- **Migrate:** If you pass a file that lives outside the project, or write an FBX file outside `Saved`, add the folder to the matching setting. For a script, use `AdditionalPythonScriptDirectories` and `ScriptPath`.

### ⚠️ Breaking: some `UAIP.*` commands ask for one more capability
- **Now:** `FocusOnActors` requires `EditorViewportControl`. `SetBodyMassScale` and `SetBodyPhysicsMode` require `PhysicsBodyEdit`. `AddViewModelProperty` requires `ViewModelBindingEdit`.
- **2.0.0:** `FocusOnActors` also requires `EditorInspect` on UE 5.8 and earlier. `SetBodyMassScale` and `SetBodyPhysicsMode` also require `PhysicsAssetEdit`. `AddViewModelProperty` also requires `BlueprintVariableEdit` and `BlueprintGraphEdit`.
- **Migrate:** Grant the added capability to the sessions that call these commands. `EditorInspect` is allowed by default, so it matters only if you deny it.

### ⚠️ Breaking: running editor Automation Tests also needs `EditorAutomationTestExecute`
- **Now:** `UAIP.Editor.Execution.RunAutomationTest` and `UAIP.Editor.Execution.RunAutomationSpec` require only `EditorExecution` (DefaultAllow).
- **2.0.0:** Both commands require `EditorAutomationTestExecute` (`DefaultDenied`, added in 2.0.0) in addition to `EditorExecute` (the 2.0.0 name of `EditorExecution`). Requests without both capabilities are refused before matching tests are listed. Listing and status commands (`DiscoverAutomationTests`, `ListAutomationTests` and `GetAutomationTestStatus`) and the Runtime automation test commands do not change.
- **Migrate:** If your sessions run editor Automation Tests, add `+AllowedCapabilities=EditorAutomationTestExecute` under `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini` when you move to 2.0.0 (and restart the editor or reload capabilities).

## Artifacts

### ⚠️ Breaking: `GET /uaip/artifacts/:id` without `SessionId` is refused
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** A request without `SessionId` is still answered, with a `Deprecation` header.
- **2.0.0:** A request without `SessionId` is refused with HTTP 400 and `ErrorCode: InvalidParams`, not 404.
- **Migrate:** Pass `SessionId` to the command that makes an artifact and to the fetch. The MCP Bridge sends it whenever it holds a session. To try 2.0.0, start the editor with `-uaip-require-artifact-session-id`.

### ⚠️ Breaking: `ActiveTabId` in the artifact of `OpenAsset` and `NormalizeEditorLayout` is a layout identifier
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** `ActiveTabId` holds the asset path, with `ActiveAssetPath` and `DeprecatedFields` beside it.
- **2.0.0:** `ActiveTabId` holds the Slate layout identifier of the focused tab, as in `DumpEditorState`, and `DeprecatedFields` is empty. `ActiveAssetPath` stays.
- **Migrate:** Read `ActiveAssetPath` instead of `ActiveTabId`. To try 2.0.0, start the editor with `-uaip-active-tab-id-as-layout-id`.

### The two trial switches are removed
- Announced in [1.3.0](changelog.md#uaip-plugin-130--2026-11-26).
- **Now:** `-uaip-require-artifact-session-id` and `-uaip-active-tab-id-as-layout-id` are command-line switches that take no value and have no ini setting. They are provided for the 1.x releases only.
- **2.0.0:** Both are removed. The behaviors of the two items above are the only behaviors.
- **Migrate:** Remove them from your launch command lines when you move to 2.0.0.

### ⚠️ Breaking: `Type` of an artifact is `Image`, `Json`, `Text` or `Binary`
- **Now:** `Type` is `Image`, `Json`, `Log`, `Report`, `Bundle` or `Trace`, and the folder of an artifact is named after its use, for example `Dumps`, `Screenshots`, `Logs`, `Reports` and `Traces`.
- **2.0.0:** `Type` says how the content is read, and the folder has the same name as `Type`. Logs are `Text`, reports and the manifest of a bundle are `Json`, a trace is `Binary`, and a CSV is `Text` with the Content-Type `text/csv`. The Content-Type of a fetch is decided from the extension. For example, this affects `ExportDataTableToCSV`, `ImportDataTableFromCSV`, `RunAutomationTest`, `RunGauntletTest` and `AnalyzeTrace`.
- **Migrate:** Do not branch on `Log`, `Report`, `Bundle` or `Trace`; read the extension or the content.

### The file name of an artifact is `<CommandName>-<ArtifactId>.<extension>`
- **Now:** The name is not built in one way, and in some artifacts the command's name is not the registered name.
- **2.0.0:** The name is the registered name of the command that asked for the save, `ArtifactId` and the extension. `FilePath` is still not a path to access the artifact.
- **Migrate:** Fetch an artifact by `ArtifactId`, not by its file name.

### ⚠️ Breaking: the manifest of a bundle is `Json` and the members carry `Role`
- **Now:** A command that returns a bundle returns a manifest that is not typed `Json`. For example: `CheckpointCapture`, `LoadMap`, `StartPIE`, and the DataTable, Enhanced Input and Execution commands.
- **2.0.0:** The manifest is the last element of `Artifacts[]` with `Type: Json`. Each artifact that belongs to a bundle carries `Role` in its element of `Artifacts[]`: `Pre`, `Post`, `Report`, `Log`, `Audit`, `Result`, `Snapshot`, `Payload`, or `Manifest` for the manifest itself (`Role` is added in 2.0.0).
- **Migrate:** Find the manifest by `Role: Manifest` once it is returned.

### ⚠️ Breaking: the artifact list of HTTP uses PascalCase keys
- **Now:** The list that `GET /uaip/sessions/{sessionId}/artifacts` returns uses `artifacts`, `artifactId`, `type`, `commandName`, `sessionId` and `description`, and `GetArtifact` returns the size as `TotalBytes`. The list has no size and no creation time.
- **2.0.0:** The keys are `Artifacts`, `ArtifactId`, `Type`, `CommandName`, `SessionId` and `Description`, and the size is `SizeBytes` on every route. The creation time `CreatedAt` is added.
- **Migrate:** Update the code that reads the list when you move.

### Keys that point to an artifact by path become `ArtifactId`
- **Now:** The keys have six spellings. For example: `ArtifactPath` (`ExportDataTableToCSV`), `PreDeleteArtifactPath`, `PreImportSnapshotPath`, `CaptureArtifactPath` and `WorldStateArtifactPath`.
- **2.0.0:** An artifact is pointed to by `ArtifactId` (or `<What>ArtifactId` when one response holds several), never by a path or a file name, and a command that takes an earlier artifact takes its `ArtifactId`.
- **Migrate:** Read the new keys when you move.

### ⚠️ Breaking: `SchemaVersion` is removed from artifact bodies
- **Now:** Many artifact bodies carry `SchemaVersion`, as 1, 2 or 3, as the string `"1.0"` or as the number `1.0`. For example: `GetAvailableRigVMUnitStructs`.
- **2.0.0:** The key is removed.
- **Migrate:** Do not branch on the value of `SchemaVersion`.

### ⚠️ Breaking: a body that was cut says so in the shared way
- **Now:** The marks differ: Validation puts `Truncation` with `Reason: "ArtifactBytes"` in its body (cut at 8 MiB), Mass writes `ArtifactTruncated` and `ArtifactTruncationIndex` (cut at 1 MiB), DataRegistry writes `Truncated` and `TotalCount`, and `DeleteAsset` writes `ReferencersTruncated`.
- **2.0.0:** The body and `Result` both carry the shared truncation marks, with `Reason: ByteLimit`. No mark is specific to an artifact.
- **Migrate:** Update code that reads these marks when you move to 2.0.0.

### Times in a body are ISO 8601 in UTC
- **Now:** Times in a body are written as `%Y%m%d_%H%M%S` (for example in the audit logs of `RestartEditor`, `SaveAllPackages`, `ShutdownEditor` and `ExecuteConsoleCommand`), and the artifacts of Runtime have no milliseconds.
- **2.0.0:** A time is an ISO 8601 string in UTC, with milliseconds and a trailing `Z`.
- **Migrate:** Update code that parses these times when you move.

## How unavailable commands are shown

### ⚠️ Breaking: `ListCommands` leaves out the commands that a closed safety flag refuses
- **Now:** With the default settings, `ListCommands` lists four commands that always return `PolicyViolation`, because `AllowLogDump` is off: `GetLogEntries`, `DumpMessageLog`, `DumpOutputLog` and `DumpRuntimeLog`. In the same way, `PressKey`, `InvokeContextMenuAction`, `DrawPCGSpline`, `AddTraceBookmark` and `BeginTraceRegion` are listed once their capability is granted, even while the flag that they also need is off.
- **2.0.0:** `ListCommands` leaves them out while the flag is closed and counts them in `HiddenCount`. Calling one by name is refused as before.
- **Migrate:** To see them, call `ListCommands` with `IncludeUnavailable: true`. To use one, open the flag that it needs.

### ⚠️ Breaking: when both the plugin and the version are missing, the version is reported first
- **Now:** `UnavailableDetail` is `OptionalPluginDisabled` when a command lacks both the plugin and the engine version it needs. For example, this affects the Niagara and Sequencer Animation Mixer commands.
- **2.0.0:** It is `EngineVersion`. The `ErrorCode` stays `AbilityUnavailable`.
- **Migrate:** Branch on `AbilityUnavailable`, and read `UnavailableDetail` for the reason.

### The schema of a command does not change with the engine version or the plugins
- **Now:** Some commands declare a different schema, with other parameters or enum values, depending on the engine version or on the plugins that are present. For example: `SetPhysicsSolverSettings` and `SetViewModelSource`.
- **2.0.0:** The schema is the same everywhere. A parameter or a value that is not usable in the environment is described in the description and refused when it is used, with `AbilityUnavailable` and `Result.Reason`, and the refusal names the parameter and the value.
- **Migrate:** Read the description of a parameter in `DescribeCommand` for the conditions under which it works.

### ⚠️ Breaking: `UnavailableDetailMessage` becomes `Remedy`
- **Now:** `DescribeCommand` returns the guidance text in `UnavailableDetailMessage`.
- **2.0.0:** The key is `Remedy`, with no period in which both are returned. It is returned only when the main reason is `HandlerUnavailable`, and a row of `ListCommands` has none.
- **Migrate:** Read `Remedy` when you move.

### ⚠️ Breaking: `UnavailableDetail` is returned only with `HandlerUnavailable`, and `Unspecified` is gone
- **Now:** `ListCommands` rows and `DescribeCommand` carry `UnavailableDetail` for every command that is not available, and it takes one of eight values, including `Unspecified`.
- **2.0.0:** A row or a description whose reasons do not include `HandlerUnavailable` carries no `UnavailableDetail`, and the value `Unspecified` is no longer returned, so there are seven values.
- **Migrate:** Treat a missing `UnavailableDetail` as "the reason is not `HandlerUnavailable`".

## Masking environment information

### The markers that replace file paths in responses are unified
- **Now:** The markers differ by response. For example, the crash report, the Python traceback and the Widget Blueprint compile each use their own.
- **2.0.0:** One set of markers replaces the file paths in every response. The set is listed with 2.0.0.
- **Migrate:** Do not match on the text of a marker.

## MCP Bridge and the Claude Code plugin

### ⚠️ Breaking: `Data` is removed from the six responses that the bridge makes itself
- Announced in [MCP Bridge 1.3.0](changelog.md#mcp-bridge-130--released-2026-11-26).
- **Now:** The six responses that the bridge returns itself carry `Result`, and the same value stays in `Data`. They are the `ShutdownEditor` no-op, the launch and attach of `RestartEditor` without a session, the two responses that forward a shutdown, and the two responses that recover an unresponsive editor, all through `uaip_execute`.
- **2.0.0:** `Data` is removed, in the next major version of the bridge, released together with UAIP 2.0.0.
- **Migrate:** Read `Result`.

### ⚠️ Breaking: the keys of `_inlined_artifacts` are PascalCase
- **Now:** Each element has `artifact_id`, `content_type` and `data_base64`.
- **2.0.0:** The keys are in PascalCase (for example `artifact_id` becomes `ArtifactId`). The bridge is released together with UAIP 2.0.0 (see the item above).
- **Migrate:** Update the code that reads inlined artifacts when you move.

### A declined `RestartEditor` through the bridge carries its remedy in `ErrorMessage`
- **Now:** When the editor declines a `RestartEditor` that goes through `uaip_execute`, the bridge answers with the editor's reason and copies the `Remedy` into the result.
- **2.0.0:** The bridge does not copy `Remedy`; the guidance is in `ErrorMessage`.
- **Migrate:** Read `ErrorMessage`.

### A script that reads HTTP 408 for `Timeout` needs a change
- **Now:** The HTTP status of `Timeout` is 408.
- **2.0.0:** It is 504 (see "ErrorCode and refusals").
- **Migrate:** If your own script decides `Timeout` from the HTTP status, decide it from `ErrorCode` instead.

### ⚠️ Breaking: the bridge becomes one executable, and the way you register it changes
- **Now:** The bridge is a Python program (`thin_proxy.py` with a `.venv`). The installer prints a registration snippet that starts it with the venv's Python and `thin_proxy.py` in `args`.
- **2.0.0:** The bridge is a single executable, `uaip-mcp-bridge.exe`, and Python is no longer needed. You register the executable itself as `command`, with no `args`. `install` and `repair` of the executable replace the shell installers.
- **Migrate:** After moving to 2.0.0, run `uaip-mcp-bridge.exe install` and register the snippet it prints in your AI client again. The old registration stops working because the Python files are removed. `install` reads `EngineAssociation` from your `.uproject`, looks for that engine's `UnrealEditor.exe` in the registry and the default install folder, and writes the path to `editor_path` in `config.json` only when it is still empty. If it finds no engine, `install` still succeeds and tells you to set `editor_path` (or `UAIP_UE_EDITOR_PATH`) yourself.
- **Try it now:** A release candidate works with UAIP 1.3.0 and later. Install it into a separate folder so that the Python bridge stays; the steps and limits are in the [bridge's repository](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge#readme). UAIP 2.0.0 refuses release candidates, so install the official version when you move.

### ⚠️ Breaking: a refused `uaip_reload_config` because of the launch arguments returns `PolicyViolation`
- **Now:** When `uaip_reload_config` refuses extra launch arguments (`EditorExtraArgs`) that lift UAIP's own restrictions or make it read its settings from another file (flags starting with `-uaip-`, `-ini:UAIP:` and the like), or a `UProjectPath` that carries one of these, it returns `InvalidParams`. Refusals such as those of arguments that make the engine run something, or of a `UProjectPath` that could be read that way, already return `PolicyViolation`, but without `Result.DeclineReason`.
- **2.0.0:** It returns `PolicyViolation`, and `Result.DeclineReason` names the kind of refusal. The value of the argument and the path are never shown. The refusal of a `UProjectPath` with a `-` or `/` right after whitespace, however, has no `Result.DeclineReason`. Empty elements, elements with control characters, `-unattended`, `-nopause`, and a `UProjectPath` with a control character or a double quote still return `InvalidParams`, as they do now. A reload that contains a change that `allow_reload_*` does not allow also returns `PolicyViolation`, as it does now. An argument that would be split by `cmd` metacharacters when the editor is started through a `.bat` or `.cmd` file does not show up in the reload answer: the reload does not refuse it for that reason, and the tool call that starts the editor refuses it with `PolicyViolation` and `Result.DeclineReason: CmdMetacharacter` (1.3.x also refuses such an argument when it starts the editor, but answers with an error text that has no `ErrorCode`).
- **Migrate:** If your client branches on the `ErrorCode` of a refused reload, accept `PolicyViolation` for the launch-argument and `UProjectPath` refusals.

### ⚠️ Breaking: a refused `uaip_reload_config` because of an unusable configuration returns `ConfigValidationError`
- **Now:** When `uaip_reload_config` cannot use the configuration it reads from `config.json` and the environment variables, it keeps the configuration in effect and returns `InvalidParams`. Examples are broken JSON, an invalid encoding, a file over 1 MiB, content that is not an object, a bool key with a value other than `true` / `false`, and a required value (`editor_path` / `uproject_path`) that is set nowhere.
- **2.0.0:** The same cases return `ConfigValidationError`. The configuration in effect is unchanged. Refusals because of the value of an argument of the call (`UProjectPath`, `EditorExtraArgs`) do not get this code.
- **Migrate:** If your client detects a configuration mistake by `InvalidParams`, accept `ConfigValidationError` when you move to 2.0.0.

### A reload while the editor is starting is refused
- **Now:** A `uaip_reload_config` call that arrives while the bridge is launching or restarting the editor is not refused for that reason (it can still get `PreconditionFailed` because other work is running; see the next item).
- **2.0.0:** The bridge refuses it, changing nothing, and records nothing in `LastReloadError`. While the launch or restart is in progress, the answer is `TooManyRequests` with `Result.DeclineReason: EditorLaunchInProgress`; try again after it finishes. When the wait for the launch has run out and the editor is still not verified, the answer is `NotAllowed` with `Result.DeclineReason: EditorLaunchUnverified`; wait for the editor to answer, or close it, then try again.
- **Migrate:** If your client calls `uaip_reload_config` right after a tool call that starts the editor, retry on `TooManyRequests`.

### ⚠️ Breaking: a `uaip_reload_config` that was refused with `PreconditionFailed` returns `NotAllowed` or `TooManyRequests`
- **Now:** `uaip_reload_config` returns `PreconditionFailed`, changing nothing, in these cases: an editor that the bridge did not launch is running (whether it answers or not), something the bridge is not connected to answers on the port, the editor is in the middle of a restart and its successor is not confirmed yet, the editor process was reported as replaced and is not verified yet, or other work (a command, or an editor launch or switch) is running. The refusal because the bridge's own files changed after it started is `PolicyViolation` (`PreconditionFailed` when `allow_reload_bridge_code` is `true`).
- **2.0.0:** The code is one of two. In 2.0.0, the bridge's own files above are its executable.
  - `NotAllowed`: an editor that the bridge did not launch is running, something the bridge is not connected to answers on the port, the replaced editor process is not verified yet, or the bridge executable was replaced after the bridge started.
  - `TooManyRequests`: the editor is in the middle of a restart and its successor is not confirmed yet, or other work is running (while the editor is starting or restarting, the answer carries the `Result.DeclineReason` of the item above).

  The texts of the refusals about the state of the editor do not change. The texts for running work and for a replaced executable change slightly. The answer when the editor itself refuses to exit does not change.
- **Migrate:** If your client branches on `PreconditionFailed` from a reload, change it. For `TooManyRequests`, wait and try again (during a restart, first send one command that reaches the restarted editor). For `NotAllowed`, do what the refusal text says (close the editor, send one command so that it gets verified, or reconnect the AI client), then try again.

### The usage guides are no longer deployed; the AI reads them through `uaip_read_guide`
- **Now:** The installer and `check-guides` copy the usage guides into `~/.claude/` (or another place) for the AI client to load.
- **2.0.0:** The guides ship inside the plugin and the bridge serves them through the `uaip_read_guide` tool. `check-guides`, `install.ps1`, `install.sh` and `install.cmd` are gone, and nothing deploys guides.
- **Migrate:** Remove the lines of your AI client's instructions that load the old copies (for example `@uaip/guides/index.md` in `~/.claude/CLAUDE.md`) and delete the copies. Tell the AI to call `uaip_read_guide` with `Name: "index"` first.

### `allow_reload_bridge_code` is ignored, and the bridge is downloaded from a different place
- **Now:** `allow_reload_bridge_code` lets the bridge reload its own Python code. The Python bridge is a zip in the [Releases of the bridge's own repository](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases), under the tags `MCPBridge-v<X.Y.Z>` (until December 2026, in the Releases of the documentation repository).
- **2.0.0:** The setting is accepted and ignored (the ignore is shown at start and in `Result.IgnoredSettings` of `uaip_get_editor_status`). A replaced executable is reported by `uaip_reload_config` and `uaip_get_editor_status`, and takes effect after you restart the AI client. The bridge is distributed as a release archive with a sha256 and a GitHub attestation. Windows may block the unsigned executable (Mark of the Web, Smart App Control); see [Troubleshooting](troubleshooting.md). It is in the [same repository](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases); release candidates are there now, and the official version is released together with UAIP 2.0.0.
- **Migrate:** Remove `allow_reload_bridge_code` from your `config.json` (or let `install` / `repair` remove it), and take the 2.0.0 bridge from that repository.

## Changed since the 1.3.0 notice

The 1.3.0 changelog gave notices that this page now states differently. Each item says what the 1.3.0 changelog said and what is true now. The changelog entries carry a note that points here. The 1.3.0 notices are under [UAIP Plugin 1.3.0](changelog.md#uaip-plugin-130--2026-11-26).

### The keys that give the reason a command is unavailable do not stay as they are
- **1.3.0 said:** `UnavailableReason`, `UnavailableDetail` and `AdditionalUnavailableReasons` stay, together with `SecretValuesWithheldReason`.
- **Now:** The names stay, but what they carry changes in 2.0.0. A row or description whose reasons do not include `HandlerUnavailable` carries no `UnavailableDetail`, and `Unspecified` is not returned; `UnavailableDetailMessage` becomes `Remedy`, which only the main reason `HandlerUnavailable` carries; an element of `QueryCapabilities` for a capability that the edition does not ship carries `UnavailableDetail: "NotInThisEdition"` instead of `UnavailableReason`; and a response that uses `UnavailableReason` for something other than availability, such as `DumpStateTreeInstanceData` and CommonUI `GetInputState`, gives it in `Reason`. See "How unavailable commands are shown", "Capabilities and ini settings" and "Commands added in 1.3.0".

### What 1.3.0 said might come earlier in a 1.x release comes in 2.0.0
- **1.3.0 said:** Where a response does not carry `Reason` or the new secret-mask keys yet, it gains them no later than 2.0.0, and `Result.IntegrityState`, `Result.RequiresFollowupCompile`, `Result.SavedPackages` and `Result.WrittenFiles` may already appear in a 1.x release.
- **Now:** All of these first appear in 2.0.0. No 1.x minor release is planned, and a patch release does not change the public API.

### The setting for changes during a Play session and the removal of the capability are in the same version
- **1.3.0 said:** A later release adds a `[UAIP.SafetyPolicy]` setting for changes during a Play session, and `ToolsetEditDuringPlaySession` is removed in 2.0.0.
- **Now:** The setting is added in 2.0.0 and `ToolsetEditDuringPlaySession` is removed in the same version, with no period in which both exist. See "Capabilities and ini settings".

### Only what broke the safety rules and the response contract was fixed in 1.3.0
- **1.3.0 said:** What was wrong with secret values, password fields and the report of artifacts that could not be saved was fixed in that release.
- **Now:** Only what broke the safety rules and the response contract was fixed. The other differences are fixed in 2.0.0, together with those of the older commands. See "Commands added in 1.3.0" and "Secret values".

### The Deprecated `UAIP.Core.ListPlugins` is not announced for removal
- **1.3.0 said:** `UAIP.Core.ListPlugins` is deprecated and will be removed in a future release.
- **Now:** The command stays in 2.0.0 in its 1.x form, and its `DeprecationWarning` only names `UAIP.Runtime.Engine.Plugin.ListPlugins` as the replacement. No removal is announced. See the [Deprecation policy](changelog.md#deprecation-policy-rarely-removed).

### The StateTree node listings lose `IsMasked` together with `MaskedDueToPolicy`
- **1.3.0 said:** `MaskedDueToPolicy` is removed from the StateTree responses, and you read `IsMasked` in its place.
- **Now:** `GetStateTasks`, `GetStateEnterConditions`, `GetStateTreeGlobalTasks` and `GetStateTreeEvaluators` return neither key in 2.0.0, because they no longer mask anything. See "Secret values".

### A tool in the definition table does not always run with the existing permissions
- **1.3.0 said:** Among the official tools that no `UAIP.*` command matches, reading and writing tools can be used by default.
- **Now:** A tool whose input UAIP cannot check before it runs is refused until `[UAIP.SafetyPolicy]` allows it by name. See "Toolset entry point".

## Update history

- 2026-11-27: This page was created.
- 2026-11-27: The basis of the ⚠️ mark in the [Versioning Policy](changelog.md#versioning-policy) of the changelog was changed. From the release after 1.3.0, it is the calls that succeeded in 1.3.0.
- 2026-11-27: The [Deprecation policy](changelog.md#deprecation-policy-rarely-removed) of the changelog was rewritten. It now has two exceptions: removing a command when Epic removes an engine API, and removing an `Experimental` command that was announced beforehand.
- 2026-11-27: How `DragGraphNode`, `ConnectGraphPins` and the job commands of one family stay in 2.0.0 was decided: they keep their 1.x form and become Deprecated when the commands that replace them exist. `UAIP.Core.WaitForJob` and the change from `ArtifactIds` to `Artifacts` in a scenario were added.
- 2026-12-11: The `Now` line of `DragGraphNode` and `ConnectGraphPins` says that, from 1.3.1, they also need `EditorUIAutomationExecute`.
- 2026-12-13: The item that `CapabilityNotAvailable` becomes HTTP 403 was removed. It was fixed in 1.3.1, so nothing changes in 2.0.0.
- 2026-12-14: The deadline of a command was added in more detail: the commands that fail instead of succeeding when they run out of time, the ranges that are refused, the replaced keys, a `Result` that is an object, the scenario retry, and the wall clock of `CompileNiagaraSystem`.
- 2026-12-14: Added the change of the MCP Bridge to a single executable, the end of guide deployment, and the change of where the bridge is downloaded.
- 2026-12-14: Added the `PolicyViolation` code for refused launch arguments, the refusal of a reload while the editor is starting, and what `install` now does about `editor_path`.
- 2026-12-17: Added parameter validation and the change to the element key in actor label schemas.
- 2026-12-17: Clarified how to read command timeouts over HTTP, MCP and WebSocket and when to resend.
- 2026-12-17: Added where the release candidate of the new MCP Bridge can be tried with UAIP 1.3.x, and the address of the bridge's repository. The documentation and the releases of the Python bridge moved there as well.
- 2026-12-19: Added how file paths are checked: the fixed place for a relative path, the new settings that widen the places, the codes of a refused path, `Script` and `ScriptPath` of `RunEditorPythonScript`, and `AddCueTag` and `RemoveCueTag`.
- 2026-12-20: Added that a closed safety flag is reported before the other refusals, and that `ListCommands` leaves out the commands that a closed safety flag refuses.
- 2026-12-20: Added what to send instead of `null` in the MVVM and Chooser commands to the item on parameter constraints.
- 2026-12-20: Added how request text is checked in the same way on every entry.
- 2026-12-20: Clarified which bridge names will retire, how to discover their replacements and how to grant access to unlisted tools.
- 2026-12-21: Added when you can reuse an anonymous `SessionId` and how to recover if it expires.
- 2026-12-21: Added that blocking either name of a renamed command in `DeniedCommands` blocks both, including the two CVar commands of `UAIP.Runtime.World`, and that the removal of `UAIP.Core.ListPlugins` is no longer announced.
- 2026-12-21: Changed the `RecompileGlobalShaders` entry in the item on timeouts: it no longer has a deadline parameter, updates synchronously, restores the original shaders on failure, and is refused while other shader compile jobs are running.
- 2026-12-22: Added the capabilities that some `UAIP.*` commands additionally require.
- 2026-12-22: Added that `ApplyStackIssueFix` returns `NotFound` when the asset does not exist or is not a NiagaraSystem.
- 2026-12-22: Added the 102 renamed capabilities and how their old names behave, corrected the name pattern, and added what C++ extensions need to change. Added the renamed omission reason `BlackboardValueReadRequired`.
- 2026-12-22: Added the capability asked for a type that is put into a reference.
- 2026-12-22: Added the refusal of writes to an object whose type cannot be judged because an integration is not available, and the capabilities asked for by writes that copy an object or bind a delegate.
- 2026-12-23: Added the Sequencer capabilities needed to write the parts of a sequence with property commands, the sequence writes that are refused whatever is granted, and the new `ErrorCode` for a property write to `SectionRange`.
- 2026-12-23: Added the values that cannot be written back as they were read.
- 2026-12-23: Added what changes in the MetaSound, StateTree and WorldConditions reads (no more `<redacted>`, new value shapes, removed keys) and in the writes of `SetMetaSoundNodeProperty`, and that the four StateTree node listings lose `IsMasked`.
- 2026-12-23: Corrected the item on "none": it now separates "none" (`null`, an empty array or `0`) from a value that cannot be determined (the key is left out).
- 2026-12-24: Added the commands that `DisableSave=True` newly refuses, and that a compile that UAIP runs no longer saves the asset.
- 2026-12-25: Added the `NotAllowed` and `TooManyRequests` codes returned by a `uaip_reload_config` that was refused with `PreconditionFailed`. Corrected the current `ErrorCode` in the item on refused launch arguments, and when the refusal for `cmd` metacharacters is returned, and added the `UProjectPath` refusals to that item. Added the `ConfigValidationError` code returned by a `uaip_reload_config` that was refused because of an unusable configuration.
- 2026-12-25: Added that `RemovePCGGraphParams` also deletes the nodes that read the removed parameters.
- 2026-12-25: Added the changes to generic property writes to Material Instance settings that get their own commands: the new `ErrorCode`, the refusal of struct and array values that contain them, and the refusal of replacements that would lose a selected curve.
- 2026-12-26: Added that `SetAnimNotifyProperty` copies the object given to an `Instanced` property.
- 2026-12-27: Added the response changes for `SetConfigValue` on secret keys.
- 2026-12-27: Added that a tool whose input UAIP cannot check is refused by default, with the `AllowedUncheckedTextToolsetTools` setting that allows it, and corrected the 1.3.0 notice about which official tools can be used by default.
- 2026-12-28: Added the CSV that `ImportDataTableFromCSV` will refuse, and the change to its Merge mode and `ImportedRowCount`.
- 2026-12-29: Added the rules for writing masked values back to Conversation and PCG node properties.
- 2026-12-29: Added type checks for nested values, CSV, references and copies, and how to migrate pin and variable defaults.
- 2027-01-01: Added that references to a redirector that leads nowhere are refused, and what an empty string does in `SetUAFPinValue`.
- 2027-01-02: Added that `RunAutomationTest` and `RunAutomationSpec` also require the `DefaultDenied` capability `EditorAutomationTestExecute`.
