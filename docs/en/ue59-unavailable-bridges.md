**[日本語](../ja/ue59-unavailable-bridges.md)** | [Back to README](../../README.md) | [Commands Reference](commands.md)

# Toolset bridge commands unavailable on UE 5.9

On UE 5.9, **159** `Toolset.*` bridge commands cannot be used. Each of them works on UE 5.8; UE 5.7 is unchanged. For **87** of them a `UAIP.*` command covers the same operation; for the other **72** there is none, so on UE 5.9 that operation cannot be done through UAIP.

The reason is on the engine side: UE 5.9 removed the official tool each bridge delegates to, or moved it elsewhere under a different toolset. UAIP does not re-point the bridges to the new location. All `Toolset.*` commands are removed in UAIP 2.0.0 and replaced by `UAIP.*` commands — see [Upcoming changes in 2.0 → Toolset entry point](upcoming-2.0.md#toolset-entry-point).

For the other differences on UE 5.9, see [Commands Reference → UE 5.9 differences](commands.md#ue-59-differences).

## How they behave on UE 5.9

- They are **not in the default command list**. Listing with `IncludeUnavailable: true` shows them with the reason (not available on this engine version, usable on UE 5.8) and, where one exists, the name of the `UAIP.*` command to use instead.
- **Calling one** fails with `AbilityUnavailable` and the same message. When the command also needs a capability the session does not hold, `CapabilityNotAvailable` comes first.
- A "`UAIP.*` command to use instead" means that the operation has a native counterpart. Its parameters and result are not necessarily the same as the bridge's — check them with `uaip_describe_command`.

## Counts by provider

| Provider (after `Toolset.`) | Unavailable | With a `UAIP.*` alternative | Without | Reason on UE 5.9 |
|---|---:|---:|---:|---|
| `Editor.AIModule` | 7 | 3 | 4 | The engine removed the Python `BehaviorTreeTools` and moved the behaviour tree tools to a new C++ toolset with different names and shapes. |
| `Editor.AnimationAssistant` | 41 | 38 | 3 | The engine removed `SequencerTools` and `SequencerOutlinerTools`. |
| `Editor.GAS` | 1 | 1 | 0 | The toolset remains, but its `FindCueNotifyAssets` tool was removed. |
| `Editor.SemanticSearch` | 2 | 2 | 0 | The engine removed `SemanticSearchToolset`. |
| `Editor.SequencerAnimMixer` | 20 | 18 | 2 | The toolset remains, but it now has a single tool. |
| `Editor.SequencerControlRig` | 63 | 3 | 60 | The engine removed `SequencerControlRigTools`. |
| `Editor.StateTree` | 8 | 5 | 3 | The engine moved the State Tree tools to `state_tree_toolset` at a different path. |
| `Editor.Toolset.EngineManagement` | 1 | 1 | 0 | The toolset remains, but its `SearchCVars` tool was removed. |
| `Editor.Toolset.Logs` | 4 | 4 | 0 | The engine removed `LogsToolset`. |
| `Editor.Toolset.World` | 1 | 1 | 0 | The toolset remains, but its `SearchCVars` tool was removed. |
| `Editor.UMG` | 11 | 11 | 0 | The engine removed `UMGToolSet`. |
| **Total** | **159** | **87** | **72** | |

## With a `UAIP.*` alternative (87)

| Bridge command | `UAIP.*` command to use instead |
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

## Without an alternative (72)

Most of these (60 of 72) are Control Rig operations in Sequencer.

| Bridge command |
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
