**[English](../en/ue59-unavailable-bridges.md)** | [概要に戻る](overview.md) | [コマンドリファレンス](commands.md)

# UE 5.9 で使えない Toolset ブリッジコマンド

UE 5.9 では、`Toolset.*` のブリッジコマンドのうち **159 件**が使えません。どれも UE 5.8 では使えるもので、UE 5.7 の扱いは変わりません。このうち **87 件**は、同じ操作をする `UAIP.*` のコマンドがあります。残りの **72 件**には無く、UE 5.9 ではその操作を UAIP から行えません。

理由はエンジン側にあります。UE 5.9 が、各ブリッジの委譲先の公式のツールを無くしたか、別の名前のツール群へ移しました。UAIP はブリッジの委譲先を付け替えません。`Toolset.*` のコマンドは UAIP 2.0.0 ですべて削除し、`UAIP.*` のコマンドへ移します。[2.0 の予告 → Toolset の入口](upcoming-2.0.md#toolset-の入口) を参照してください。

UE 5.9 でのほかの違いは [コマンドリファレンス → UE 5.9 での違い](commands.md#ue-59-での違い) を参照してください。

## UE 5.9 での返り方

- **既定のコマンドの一覧には並びません。** `IncludeUnavailable: true` を付けて一覧を取ると、理由（このエンジンバージョンでは使えない。UE 5.8 なら使える）と、あれば代わりに使う `UAIP.*` のコマンド名が付いて並びます。
- **呼び出すと** `AbilityUnavailable` で、一覧と同じ文で失敗します。そのセッションが持たない Capability も要るコマンドでは、先に `CapabilityNotAvailable` が返ります。
- 「代わりに使う `UAIP.*` のコマンド」は、同じ操作をするネイティブのコマンドがあることを示します。引数や結果の形はブリッジと同じとは限らないので、`uaip_describe_command` で確かめてください。

## 提供元ごとの件数

| 提供元（`Toolset.` の次） | 使えない件数 | `UAIP.*` の代わりあり | 代わりなし | UE 5.9 での理由 |
|---|---:|---:|---:|---|
| `Editor.AIModule` | 7 | 3 | 4 | エンジンが Python の `BehaviorTreeTools` を無くし、名前も形も違う C++ のツール群へ移しました。 |
| `Editor.AnimationAssistant` | 41 | 38 | 3 | エンジンが `SequencerTools` と `SequencerOutlinerTools` を無くしました。 |
| `Editor.GAS` | 1 | 1 | 0 | ツール群は残りましたが、`FindCueNotifyAssets` のツールが無くなりました。 |
| `Editor.SemanticSearch` | 2 | 2 | 0 | エンジンが `SemanticSearchToolset` を無くしました。 |
| `Editor.SequencerAnimMixer` | 20 | 18 | 2 | ツール群は残りましたが、ツールが 1 つに減りました。 |
| `Editor.SequencerControlRig` | 63 | 3 | 60 | エンジンが `SequencerControlRigTools` を無くしました。 |
| `Editor.StateTree` | 8 | 5 | 3 | エンジンが別のパスの `state_tree_toolset` へ移しました。 |
| `Editor.Toolset.EngineManagement` | 1 | 1 | 0 | ツール群は残りましたが、`SearchCVars` のツールが無くなりました。 |
| `Editor.Toolset.Logs` | 4 | 4 | 0 | エンジンが `LogsToolset` を無くしました。 |
| `Editor.Toolset.World` | 1 | 1 | 0 | ツール群は残りましたが、`SearchCVars` のツールが無くなりました。 |
| `Editor.UMG` | 11 | 11 | 0 | エンジンが `UMGToolSet` を無くしました。 |
| **合計** | **159** | **87** | **72** | |

## `UAIP.*` の代わりがあるもの（87 件）

| ブリッジコマンド | 代わりに使う `UAIP.*` のコマンド |
|---|---|
| `Toolset.Editor.AIModule.GetChildren` | `UAIP.Editor.BehaviorTree.GetBehaviorTreeSubtree` |
| `Toolset.Editor.AIModule.GetRootDecorators` | `UAIP.Editor.BehaviorTree.GetBehaviorTreeNodeList` |
| `Toolset.Editor.AIModule.ListNodes` | `UAIP.Editor.BehaviorTree.GetBehaviorTreeNodeList` |
| `Toolset.Editor.AnimationAssistant.AddMarkedFrame` | `UAIP.Editor.Sequencer.AddMarkedFrame` |
| `Toolset.Editor.AnimationAssistant.CloseSequence` | `UAIP.Editor.Assets.CloseAsset` |
| `Toolset.Editor.AnimationAssistant.CreateLevelSequence` | `UAIP.Editor.Assets.CreateAsset` |
| `Toolset.Editor.AnimationAssistant.DeleteAllMarkedFrames` | `UAIP.Editor.Sequencer.DeleteAllMarkedFrames` |
| `Toolset.Editor.AnimationAssistant.DeleteMarkedFrame` | `UAIP.Editor.Sequencer.DeleteMarkedFrame` |
| `Toolset.Editor.AnimationAssistant.FindMarkedFrameByLabel` | `UAIP.Editor.Sequencer.FindMarkedFrameByLabel` |
| `Toolset.Editor.AnimationAssistant.ForceEvaluate` | `UAIP.Editor.Sequencer.ForceEvaluate` |
| `Toolset.Editor.AnimationAssistant.GetCurrentSequence` | `UAIP.Editor.Sequencer.GetCurrentSequence` |
| `Toolset.Editor.AnimationAssistant.GetDisplayRate` | `UAIP.Editor.Sequencer.GetDisplayRate` |
| `Toolset.Editor.AnimationAssistant.GetFocusedSequence` | `UAIP.Editor.Sequencer.GetFocusedSequence` |
| `Toolset.Editor.AnimationAssistant.GetLoopMode` | `UAIP.Editor.Sequencer.GetLoopMode` |
| `Toolset.Editor.AnimationAssistant.GetMarkedFrames` | `UAIP.Editor.Sequencer.GetMarkedFrames` |
| `Toolset.Editor.AnimationAssistant.GetPlaybackRange` | `UAIP.Editor.Sequencer.GetPlaybackRange` |
| `Toolset.Editor.AnimationAssistant.GetPlaybackSpeed` | `UAIP.Editor.Sequencer.GetPlaybackSpeed` |
| `Toolset.Editor.AnimationAssistant.GetPlayheadFrame` | `UAIP.Editor.Sequencer.GetPlayheadFrame` |
| `Toolset.Editor.AnimationAssistant.GetSelectionRange` | `UAIP.Editor.Sequencer.GetSelectionRange` |
| `Toolset.Editor.AnimationAssistant.GetTickResolution` | `UAIP.Editor.Sequencer.GetTickResolution` |
| `Toolset.Editor.AnimationAssistant.GetTrackFilterNames` | `UAIP.Editor.Sequencer.GetTrackFilterNames` |
| `Toolset.Editor.AnimationAssistant.GetViewRange` | `UAIP.Editor.Sequencer.GetViewRange` |
| `Toolset.Editor.AnimationAssistant.GetWorkRange` | `UAIP.Editor.Sequencer.GetWorkRange` |
| `Toolset.Editor.AnimationAssistant.IsCameraLockActive` | `UAIP.Editor.Sequencer.IsCameraLockActive` |
| `Toolset.Editor.AnimationAssistant.IsPlaying` | `UAIP.Editor.Sequencer.IsPlaying` |
| `Toolset.Editor.AnimationAssistant.IsSequenceLocked` | `UAIP.Editor.Sequencer.IsLocked` |
| `Toolset.Editor.AnimationAssistant.IsTrackFilterActive` | `UAIP.Editor.Sequencer.IsTrackFilterActive` |
| `Toolset.Editor.AnimationAssistant.OpenSequence` | `UAIP.Editor.Assets.OpenAsset` |
| `Toolset.Editor.AnimationAssistant.Pause` | `UAIP.Editor.Sequencer.Pause` |
| `Toolset.Editor.AnimationAssistant.Play` | `UAIP.Editor.Sequencer.Play` |
| `Toolset.Editor.AnimationAssistant.SetCameraLock` | `UAIP.Editor.Sequencer.SetCameraLock` |
| `Toolset.Editor.AnimationAssistant.SetDisplayRate` | `UAIP.Editor.Sequencer.SetDisplayRate` |
| `Toolset.Editor.AnimationAssistant.SetLoopMode` | `UAIP.Editor.Sequencer.SetLoopMode` |
| `Toolset.Editor.AnimationAssistant.SetPlaybackRange` | `UAIP.Editor.Sequencer.SetPlaybackRange` |
| `Toolset.Editor.AnimationAssistant.SetPlaybackSpeed` | `UAIP.Editor.Sequencer.SetPlaybackSpeed` |
| `Toolset.Editor.AnimationAssistant.SetPlayheadFrame` | `UAIP.Editor.Sequencer.SetPlayheadFrame` |
| `Toolset.Editor.AnimationAssistant.SetSelectionRange` | `UAIP.Editor.Sequencer.SetSelectionRange` |
| `Toolset.Editor.AnimationAssistant.SetSequenceLocked` | `UAIP.Editor.Sequencer.SetLocked` |
| `Toolset.Editor.AnimationAssistant.SetTrackFilterActive` | `UAIP.Editor.Sequencer.SetTrackFilterActive` |
| `Toolset.Editor.AnimationAssistant.SetViewRange` | `UAIP.Editor.Sequencer.SetViewRange` |
| `Toolset.Editor.AnimationAssistant.SetWorkRange` | `UAIP.Editor.Sequencer.SetWorkRange` |
| `Toolset.Editor.GAS.FindCueNotifyAssets` | `UAIP.Editor.GAS.FindCueNotifyAssets` |
| `Toolset.Editor.SemanticSearch.FindSimilar` | `UAIP.Editor.SemanticSearch.FindSimilar` |
| `Toolset.Editor.SemanticSearch.Search` | `UAIP.Editor.SemanticSearch.Search` |
| `Toolset.Editor.SequencerAnimMixer.AddAnimationToMixer` | `UAIP.Editor.Sequencer.AddMixerSection` |
| `Toolset.Editor.SequencerAnimMixer.AddDecoration` | `UAIP.Editor.Sequencer.AddDecoration` |
| `Toolset.Editor.SequencerAnimMixer.AddMixerLayer` | `UAIP.Editor.Sequencer.AddMixerLayer` |
| `Toolset.Editor.SequencerAnimMixer.ChangeTransitionType` | `UAIP.Editor.Sequencer.ChangeTransitionType` |
| `Toolset.Editor.SequencerAnimMixer.FindDecoration` | `UAIP.Editor.Sequencer.FindDecoration` |
| `Toolset.Editor.SequencerAnimMixer.GetCompatibleDecorations` | `UAIP.Editor.Sequencer.GetCompatibleDecorations` |
| `Toolset.Editor.SequencerAnimMixer.GetDecorations` | `UAIP.Editor.Sequencer.GetDecorations` |
| `Toolset.Editor.SequencerAnimMixer.GetLayerName` | `UAIP.Editor.Sequencer.GetLayerName` |
| `Toolset.Editor.SequencerAnimMixer.GetLayerSections` | `UAIP.Editor.Sequencer.GetLayerSections` |
| `Toolset.Editor.SequencerAnimMixer.GetMixerLayerCount` | `UAIP.Editor.Sequencer.GetMixerLayerCount` |
| `Toolset.Editor.SequencerAnimMixer.GetMixerLayers` | `UAIP.Editor.Sequencer.GetMixerLayers` |
| `Toolset.Editor.SequencerAnimMixer.GetTransitionBetween` | `UAIP.Editor.Sequencer.GetTransitionBetween` |
| `Toolset.Editor.SequencerAnimMixer.GetTransitionName` | `UAIP.Editor.Sequencer.GetTransitionName` |
| `Toolset.Editor.SequencerAnimMixer.GetTransitionsForSection` | `UAIP.Editor.Sequencer.GetTransitionsForSection` |
| `Toolset.Editor.SequencerAnimMixer.InsertMixerLayer` | `UAIP.Editor.Sequencer.InsertMixerLayer` |
| `Toolset.Editor.SequencerAnimMixer.IsLayerEmpty` | `UAIP.Editor.Sequencer.IsLayerEmpty` |
| `Toolset.Editor.SequencerAnimMixer.RemoveDecoration` | `UAIP.Editor.Sequencer.RemoveDecoration` |
| `Toolset.Editor.SequencerAnimMixer.SetLayerName` | `UAIP.Editor.Sequencer.SetLayerName` |
| `Toolset.Editor.SequencerControlRig.GetActorTransformAtFrame` | `UAIP.Editor.Sequencer.GetActorTransformAtFrame` |
| `Toolset.Editor.SequencerControlRig.GetAnimModeGizmoScale` | `UAIP.Editor.Sequencer.GetAnimModeGizmoScale` |
| `Toolset.Editor.SequencerControlRig.SetAnimModeGizmoScale` | `UAIP.Editor.Sequencer.SetAnimModeGizmoScale` |
| `Toolset.Editor.StateTree.GetChildren` | `UAIP.Editor.StateTree.GetStateChildren` |
| `Toolset.Editor.StateTree.GetEvaluators` | `UAIP.Editor.StateTree.GetStateTreeEvaluators` |
| `Toolset.Editor.StateTree.GetGlobalTasks` | `UAIP.Editor.StateTree.GetStateTreeGlobalTasks` |
| `Toolset.Editor.StateTree.GetRootStates` | `UAIP.Editor.StateTree.GetRootStates` |
| `Toolset.Editor.StateTree.GetTasks` | `UAIP.Editor.StateTree.GetStateTasks` |
| `Toolset.Editor.Toolset.EngineManagement.SearchCVars` | `UAIP.Runtime.Engine.CVar.SearchConsoleVariables` |
| `Toolset.Editor.Toolset.Logs.GetLogCategories` | `UAIP.Editor.Observation.GetLogCategories` |
| `Toolset.Editor.Toolset.Logs.GetLogEntries` | `UAIP.Editor.Engine.Log.GetLogEntries` |
| `Toolset.Editor.Toolset.Logs.GetVerbosity` | `UAIP.Runtime.Engine.Log.GetLogVerbosity` |
| `Toolset.Editor.Toolset.Logs.SetVerbosity` | `UAIP.Runtime.Engine.Log.SetLogVerbosity` |
| `Toolset.Editor.Toolset.World.SearchCVars` | `UAIP.Runtime.Engine.CVar.SearchConsoleVariables` |
| `Toolset.Editor.UMG.AddWidget` | `UAIP.Editor.UMG.AddWidget` |
| `Toolset.Editor.UMG.CompileWidgetBlueprint` | `UAIP.Editor.UMG.CompileWidgetBlueprint` |
| `Toolset.Editor.UMG.CreateWidgetBlueprint` | `UAIP.Editor.UMG.CreateWidgetBlueprint` |
| `Toolset.Editor.UMG.GetNamedSlots` | `UAIP.Editor.UMG.GetNamedSlots` |
| `Toolset.Editor.UMG.GetWidgets` | `UAIP.Editor.UMG.GetWidgets` |
| `Toolset.Editor.UMG.ListWidgetBlueprints` | `UAIP.Editor.Assets.SearchAssets` |
| `Toolset.Editor.UMG.ListWidgetClasses` | `UAIP.Editor.UMG.ListWidgetClasses` |
| `Toolset.Editor.UMG.MoveWidget` | `UAIP.Editor.UMG.MoveWidget` |
| `Toolset.Editor.UMG.RemoveWidget` | `UAIP.Editor.UMG.RemoveWidget` |
| `Toolset.Editor.UMG.RenameWidget` | `UAIP.Editor.UMG.RenameWidget` |
| `Toolset.Editor.UMG.SetNamedSlotContent` | `UAIP.Editor.UMG.SetNamedSlotContent` |

## 代わりが無いもの（72 件）

多く（72 件中 60 件）は、Sequencer 上の Control Rig の操作です。

| ブリッジコマンド |
|---|
| `Toolset.Editor.AIModule.GetBlackboard` |
| `Toolset.Editor.AIModule.GetNodeDepth` |
| `Toolset.Editor.AIModule.GetNodeDepths` |
| `Toolset.Editor.AIModule.GetSubtree` |
| `Toolset.Editor.AnimationAssistant.EmptySelection` |
| `Toolset.Editor.AnimationAssistant.GetOutlinerTree` |
| `Toolset.Editor.AnimationAssistant.RefreshSequence` |
| `Toolset.Editor.SequencerAnimMixer.GetLayerIndex` |
| `Toolset.Editor.SequencerAnimMixer.GetTransitionInfo` |
| `Toolset.Editor.SequencerControlRig.AddControlRigLayerFromSelection` |
| `Toolset.Editor.SequencerControlRig.BakeControlRigSpace` |
| `Toolset.Editor.SequencerControlRig.BlendValuesOnSelected` |
| `Toolset.Editor.SequencerControlRig.ClearControlSelection` |
| `Toolset.Editor.SequencerControlRig.CollapseAnimLayers` |
| `Toolset.Editor.SequencerControlRig.DeleteControlRigAnimLayer` |
| `Toolset.Editor.SequencerControlRig.DeleteControlRigSpace` |
| `Toolset.Editor.SequencerControlRig.DuplicateControlRigAnimLayer` |
| `Toolset.Editor.SequencerControlRig.ExportFBXFromRig` |
| `Toolset.Editor.SequencerControlRig.FrameControlSelection` |
| `Toolset.Editor.SequencerControlRig.GetAnimModeHideManips` |
| `Toolset.Editor.SequencerControlRig.GetAnimModeHierarchy` |
| `Toolset.Editor.SequencerControlRig.GetAnimModeLocalSpaces` |
| `Toolset.Editor.SequencerControlRig.GetAnimModeNulls` |
| `Toolset.Editor.SequencerControlRig.GetAnimModeOnlyRigSel` |
| `Toolset.Editor.SequencerControlRig.GetBoolValue` |
| `Toolset.Editor.SequencerControlRig.GetControlRigAnimLayers` |
| `Toolset.Editor.SequencerControlRig.GetControlRigTransformInSequencer` |
| `Toolset.Editor.SequencerControlRig.GetEulerTransformValue` |
| `Toolset.Editor.SequencerControlRig.GetFloatValue` |
| `Toolset.Editor.SequencerControlRig.GetIntValue` |
| `Toolset.Editor.SequencerControlRig.GetPositionValue` |
| `Toolset.Editor.SequencerControlRig.GetPriorityOrder` |
| `Toolset.Editor.SequencerControlRig.GetRotatorValue` |
| `Toolset.Editor.SequencerControlRig.GetScaleValue` |
| `Toolset.Editor.SequencerControlRig.GetSelectedControls` |
| `Toolset.Editor.SequencerControlRig.GetSequencerControlRigs` |
| `Toolset.Editor.SequencerControlRig.GetSequencerControlsInfo` |
| `Toolset.Editor.SequencerControlRig.GetVector2DValue` |
| `Toolset.Editor.SequencerControlRig.GetWorldTransform` |
| `Toolset.Editor.SequencerControlRig.ImportFBXToRig` |
| `Toolset.Editor.SequencerControlRig.IsFKControlRig` |
| `Toolset.Editor.SequencerControlRig.IsLayeredControlRig` |
| `Toolset.Editor.SequencerControlRig.MergeControlRigAnimLayers` |
| `Toolset.Editor.SequencerControlRig.MirrorSelectedControls` |
| `Toolset.Editor.SequencerControlRig.MoveControlRigSpace` |
| `Toolset.Editor.SequencerControlRig.ReorderControlRigAnimLayers` |
| `Toolset.Editor.SequencerControlRig.SelectControl` |
| `Toolset.Editor.SequencerControlRig.SelectMirroredControls` |
| `Toolset.Editor.SequencerControlRig.SetAnimModeHideManips` |
| `Toolset.Editor.SequencerControlRig.SetAnimModeHierarchy` |
| `Toolset.Editor.SequencerControlRig.SetAnimModeLocalSpaces` |
| `Toolset.Editor.SequencerControlRig.SetAnimModeNulls` |
| `Toolset.Editor.SequencerControlRig.SetAnimModeOnlyRigSel` |
| `Toolset.Editor.SequencerControlRig.SetBoolValue` |
| `Toolset.Editor.SequencerControlRig.SetControlRigSpace` |
| `Toolset.Editor.SequencerControlRig.SetControlRigTransformInSequencer` |
| `Toolset.Editor.SequencerControlRig.SetEulerTransformValue` |
| `Toolset.Editor.SequencerControlRig.SetFloatValue` |
| `Toolset.Editor.SequencerControlRig.SetIntValue` |
| `Toolset.Editor.SequencerControlRig.SetLayeredMode` |
| `Toolset.Editor.SequencerControlRig.SetPositionValue` |
| `Toolset.Editor.SequencerControlRig.SetPriorityOrder` |
| `Toolset.Editor.SequencerControlRig.SetRotatorValue` |
| `Toolset.Editor.SequencerControlRig.SetScaleValue` |
| `Toolset.Editor.SequencerControlRig.SetVector2DValue` |
| `Toolset.Editor.SequencerControlRig.SetWorldTransform` |
| `Toolset.Editor.SequencerControlRig.SnapControlRig` |
| `Toolset.Editor.SequencerControlRig.TweenControlRig` |
| `Toolset.Editor.SequencerControlRig.ZeroControlRigTransforms` |
| `Toolset.Editor.StateTree.GetEditorData` |
| `Toolset.Editor.StateTree.GetEnterConditions` |
| `Toolset.Editor.StateTree.GetTransitions` |
