**[日本語](../ja/config.md)** | [Back to README](../../README.md)

# Configuration Reference

This page enumerates every configuration knob exposed by UAIP outside of the SafetyPolicy / Capability layer.
SafetyPolicy and Capability settings have their own reference — see [Safety & Capabilities](safety.md).

---

## Configuration sources

UAIP reads its configuration from four locations, merged in this priority order (later sources override earlier ones):

| Priority | Source | Scope | Reload |
|---|---|---|---|
| 1 | `Plugins/UnrealAIIntegrationPlatform/Config/DefaultUAIP.ini` | Plugin defaults shipped with the build | Editor restart |
| 2 | `<Project>/Config/DefaultUAIP.ini` | Per-project overrides committed to source control | Editor restart |
| 3 | `<Project>/Saved/UAIP/UAIPOverride.ini` | **Packaged builds only** — user-editable override created on first launch | Editor restart |
| 4 | CLI launch flags (`-uaip-*`) | Per-process, transient | Re-launch the editor |

In a non-Shipping build, the engine's own `-ini:UAIP:[<Section>]:<Key>=<Value>` launch argument overrides any key of the ini sources above for that process, including the keys that have no dedicated CLI flag. It is a choice for whoever launches the editor: the MCP Bridge refuses `-ini:UAIP:` in the launch arguments an agent supplies (`EditorExtraArgs`), so an agent cannot use it to change the settings (unless the bridge was started with `allow_reload_uaip_ini_override` set to `true`).

`UAIP.Core.ReloadCapabilities` can reload `AllowedCapabilities` and `DeniedCapabilities` at runtime without restarting (see [Safety & Capabilities](safety.md#enabling-defaultdenied-capabilities)). All other keys require an editor restart, except `[UAIP.SaveGame]`, which is read each time a command runs (see [`[UAIP.SaveGame]`](#uaipsavegame--save-game-slot-commands)), `[UAIP.Build]`, which is a build setting that needs a rebuild and reads only the project's `Config/DefaultUAIP.ini` (see [`[UAIP.Build]`](#uaipbuild--compiling-the-test-only-types)), and `[UAIP.TestSupport]`, which is read when each UAIP automation test starts, so a change takes effect from the next test once the ini has been reloaded (see [`[UAIP.TestSupport]`](#uaiptestsupport--cleaning-up-temporary-blueprints-left-by-tests)).

> The MCP Bridge (`Plugins/UAIPMCPBridge/` after install) has its own configuration layer (`config.json` + environment variables). The bridge is distributed separately from the plugin — see [MCP Bridge config.json](#mcp-bridge-configjson) below.

---

## ini sections (other than SafetyPolicy)

All sections live in `Config/DefaultUAIP.ini` under their `[UAIP.*]` headers. Every key is opt-in — commented-out keys use the built-in default shown below.

### `[UAIP.CommandNotification]` — Editor toast notifications

Displays a Slate toast notification each time a command runs. Intended for development and live-demo sessions only. **Disable in CI / automation** because the toast can be captured by screenshots / recordings.

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `Enabled` | bool | `False` | — | Master switch for toast notifications |
| `DurationSeconds` | float | `4.0` | `[1.0, 30.0]` | How long each toast stays on screen. Failure toasts add +2.0 seconds |
| `MaxConcurrentNotifications` | int32 | `5` | `[1, 20]` | Hard cap on simultaneously visible toasts |
| `ThrottleWindowSeconds` | float | `2.0` | `[0.1, 60.0]` | Identical-command coalescing window |

No dedicated CLI flags. A non-Shipping build can still override these keys with the engine's `-ini:` argument (see [Configuration sources](#configuration-sources)).

### `[UAIP.CommandPump]` — Running commands while a modal dialog is up (off by default)

While the editor shows a modal dialog, UAIP normally cannot answer at all. Commands run inside a ticker callback, and the dialog stops the game thread with that ticker on it. From the AI's side this is indistinguishable from a frozen editor.

Turning this on moves execution away from the moment a command is accepted, to the end of the frame. Commands that only **read** state can then be answered while the dialog is up. Commands that change the editor are not failed; they wait their turn and run once the dialog closes.

> **Off by default.** Enabling it changes when every command runs, so treat it as something to adopt deliberately. It disables itself for commandlet runs, where the end-of-frame delegate may never fire.

| Key | Type | Default | Description |
|---|---|---|---|
| `StarvedTickAllowList` | string | `UAIP.Core.HealthCheck,UAIP.Core.QueryCapabilities` | Comma-separated fully-qualified names of the commands that may run while a modal dialog is up. Read whether or not the command pump is on. With the pump off (the default), a command that changes state and is not listed is **refused at once** with `NotAllowed` and has to be sent again after the dialog closes (this does not apply to a dialog that a write opened while `HandleDialogsOpenedByWrites` is `false`, its default: requests from other sessions wait until that dialog closes), while a read-only command runs whether or not it is listed; with the pump on, anything not listed is **not rejected — it stays queued** until the dialog closes |

The default list is deliberately two commands: a modal dialog means the editor is halfway through someone else's operation. `ListCommands` and `DescribeCommand` are read-only, but they ask every registered handler for its availability and schema, which would run code from every domain module in exactly that situation. They are left out for that reason. This applies with the command pump on; with the pump off, the list holds back only commands that change state, so read-only commands such as these two run during a modal dialog anyway.

Matching CLI flag: `-uaip-command-pump-starved-tick-allow-list=...`

To let the AI answer a dialog that a write opened (see [Modal dialogs opened by a write](commands.md#modal-dialogs-opened-by-a-write)), list `UAIP.Editor.UIAutomation.AcceptDialog`, `UAIP.Editor.UIAutomation.CancelDialog` or both, for example `StarvedTickAllowList=UAIP.Core.HealthCheck,UAIP.Core.QueryCapabilities,UAIP.Editor.UIAutomation.AcceptDialog,UAIP.Editor.UIAutomation.CancelDialog`. Keep the default entries, restart the editor, and check the startup log line. This is meant for `[UAIP.ModalDialog] HandleDialogsOpenedByWrites` set to `true`. With its default `false`, the write that opened the dialog gets no early response, so its own caller is not told about the dialog; a person answers it, or another session that holds `EditorCrossSessionDialogControl` (see [Safety & Capabilities](safety.md#answering-a-modal-dialog-from-another-session)). Requests from other sessions are then not refused as described above but wait until the dialog closes. Three cautions:

- **Do not put `ShutdownEditor` or `RestartEditor` on the list.** The editor would accept the request but not exit until the dialog closes, and the bridge could no longer recover from it.
- **`CancelDialog` alone cannot allow cancelling only.** The list is per command, and `ButtonLabel` lets it press any button, `Continue` included.
- `GetActiveDialog` and `HealthCheck` are always allowed while a dialog is open and need no entry. With [`[UAIP.ModalDialog]`](#uaipmodaldialog--closing-a-dialog-nobody-answers-off-by-default) `HandleDialogsOpenedByWrites` set to `true`, without `AcceptDialog` or `CancelDialog` on the list, the Material Apply and `Undo` / `Redo` confirmations are treated as canceled instead of being shown. With it `false` (the default), the list does not change that: the Material Apply confirmation is always canceled without being shown, and the `Undo` / `Redo` confirmation is always shown.

Answering also needs a grant: `AcceptDialog` and `CancelDialog` require `EditorUIAutomationExecute` (DefaultDenied) as well as `EditorUIAutomationControl`, so add `+AllowedCapabilities=EditorUIAutomationExecute` under `[UAIP.SafetyPolicy]` too. Granting it allows arbitrary code to run and reaches every session that no role excludes (see [Safety & Capabilities](safety.md#editor-operations)). Without it the answering commands stay on the list but cannot answer, and the editor logs a warning at startup that names them. To leave dialogs to a person instead, remove the two commands from this list. If you update to 1.3.1 with the two commands on the list and want to keep answering, add the grant line after replacing the plugin and before you first start the editor: a dialog that opens while the grant is missing cannot be answered, and neither editing the ini nor `ReloadCapabilities` helps once it is open.

To close a menu that was opened from inside a modal dialog, add `UAIP.Editor.UIAutomation.DismissMenus` to this list (for example `StarvedTickAllowList=UAIP.Core.HealthCheck,UAIP.Core.QueryCapabilities,UAIP.Editor.UIAutomation.DismissMenus`; the default entries must be kept in the value because the key replaces the default) and restart the editor; the command pump does not need to be on. Without it, `DismissMenus` is refused while the dialog is up (or, with the pump on, waits in the queue until the dialog is closed). Only this one UI command is meant to be added: it changes the state of Slate's menu stack and nothing else.

The effective list is resolved at startup and written to the Output Log as a single line (`Starved tick allowlist: ...`). If an ini edit does not appear to take effect, or an entry was dropped for being malformed, **the startup log is where to look**. Note that the `uaip.Command.StarvedTickAllowList` console variable is not the list in effect — the ini and the command line do not write back to it, and a value set on it is ignored (see the table below).

#### Console variables

| CVar | Default | Changeable at runtime | Description |
|---|---|---|---|
| `uaip.Command.PumpedExecution` | `0` | Yes | Master switch; `1` enables it |
| `uaip.Command.MaxQueuedCommands` | `32` | Yes | How many commands may be waiting at once. Anything over is answered with `TooManyRequests` — it never ran, so resending is safe. The per-session limit is derived from this value |
| `uaip.Command.MaxCommandsPerDrain` | `8` | Yes | Most commands to run in a single frame |
| `uaip.Command.StarvedTickAllowList` | as above | **No** | Not a way to set the list at all; set it from an ini file or the command line |

⚠️ The `uaip.Command.StarvedTickAllowList` console variable no longer sets the list, from any source (the console, a device profile, a cvars ini, an ini override). The list comes only from the built-in default, `[UAIP.CommandPump] StarvedTickAllowList` and `-uaip-command-pump-starved-tick-allow-list=`. If the variable was set before the list was resolved at startup, the log gets one Warning that points to the right places; a value set later gets no Warning but has no effect either. Reading the variable returns whatever was set, which is not the list in effect. A bridge started with `allow_reload_uaip_ini_override` set to `true` can still change the list through `-ini:UAIP:`, because that setting already lets a reload write UAIP's own ini.

The list is not settable from the console because the console is reachable through the very interface this list exists to constrain. A boundary that can be widened from inside is not a boundary.

### `[UAIP.EditorLayout]` — Keeping the saved layout in an editor that does not draw (off by default)

In an editor older than UE 5.8 that does not draw (started with `-NullRHI` or similar, without `-RenderOffScreen`), `OpenAsset` and `FocusEditorTab` close the panels that an asset editor's saved layout puts in a floating window, so that the editor can open (see [Floating window refusals](commands.md#floating-window-refusals)). Such a panel is then lost from the saved layout of that kind of asset editor. The saved layout is a file of the user, shared by every project and every engine version, so an editor run for CI can change the layout a person uses in an editor that draws. This setting keeps it.

| Key | Type | Default | Description |
|---|---|---|---|
| `SuppressLayoutSaveWhenHeadless` | bool | `False` | When `True`, the editor does not save its layout while it runs older than UE 5.8 without drawing. `OpenAsset` and `FocusEditorTab` then refuse with `NotAllowed` and `Reason: Headless` instead of closing such panels, so an asset whose saved layout puts a panel in a floating window cannot be opened. It has no effect in UE 5.8 or later, in an editor that draws, or with `-RenderOffScreen` |

- The value is read once at startup, so changing it needs an editor restart. No command changes it. A value that cannot be read as `True` or `False` (a misspelling, for example) is treated as `False`, and the startup log shows a warning.
- When it is `True` in an affected editor, the startup log has one line saying that the layout is not saved. Use it to check that the setting took effect.
- The engine can turn the layout save back on by itself (when an exit is canceled, for example). UAIP turns it off again at the start of each command that checks for floating windows and when a `RestartEditor` is canceled. Right after the engine turned it back on by another route, a save can happen before the next such command.
- No dedicated command line flag, but a non-Shipping build can override it with the engine's `-ini:` argument, for example `-ini:UAIP:[UAIP.EditorLayout]:SuppressLayoutSaveWhenHeadless=True`.

```ini
[UAIP.EditorLayout]
SuppressLayoutSaveWhenHeadless=True
```

### `[UAIP.ModalDialog]` — Closing a dialog nobody answers (off by default)

When a modal dialog stays open and nobody answers it, the command that opened it stays stopped. This setting makes the editor close the window of such a dialog by itself after a time. It is for unattended environments. `HandleDialogsOpenedByWrites` in the same section decides how the callers are answered while a dialog that a write opened is open.

| Key | Type | Default | Description |
|---|---|---|---|
| `HandleDialogsOpenedByWrites` | boolean | `false` | What happens while a write command waits on a modal dialog it opened (a confirmation, a save prompt and the like). **`false` keeps the 1.2.0 behavior:** on every route (HTTP, MCP, WebSocket, CLI, scenarios) the dialog is shown and the caller waits for the final result. Requests from other sessions wait until the dialog closes and then run, except `HealthCheck`, `GetActiveDialog`, `ShutdownEditor` and the commands that answer the dialog, which are answered while it is open. The confirmation that the Material Editor's Apply raises during a Material write, which 1.2.0 never showed, is canceled without being shown, on every route: the write still succeeds, and `Result.EditorSync` reports `Applied: false` with `ApplyDeferredReason: ApplyCanceled`. The confirmation that follows `Undo` / `Redo` is shown and stays open until it is answered, as in 1.2.0. **`true` turns on the handling added in 1.3.0:** HTTP and MCP reply at once with `ModalDialogPending` instead of waiting for the final result, which is read afterwards with `GetActiveDialog`; a route that cannot answer the dialog cancels it; and requests from other sessions are refused while it is open (see [Modal dialogs opened by a write](commands.md#modal-dialogs-opened-by-a-write)). **`true` assumes that the AI answers these dialogs with commands** (`AcceptDialog` / `CancelDialog`): with neither of them on the list below, `CanAnswer` stays `false`, so the Material Apply and `Undo` / `Redo` confirmations are canceled without being shown and any other dialog waits for a person. Answering a dialog from outside the editor also needs the answering commands in [`[UAIP.CommandPump]`](#uaipcommandpump--running-commands-while-a-modal-dialog-is-up-off-by-default) `StarvedTickAllowList`, whichever value is set. Read once at startup, so restart the editor after changing it |
| `UnansweredTimeoutSeconds` | number | not set (off) | Seconds a modal dialog may go without input before the editor closes its window. Accepted values are **5 to 3600**. A value outside that range is logged as a warning and the timeout stays off. **To leave it off, do not write the key**: `UnansweredTimeoutSeconds=0` is also outside the range and only produces the warning. Read once at startup, so restart the editor after changing it |

- `UnansweredTimeoutSeconds` is independent of `HandleDialogsOpenedByWrites`: it is read from the same section and applies to both values.
- **The editor's response timeout while a write waits (`HandleDialogsOpenedByWrites` `false`).** On HTTP and MCP, the editor's own timeout of the request (120 seconds, or the call's `TimeoutSeconds`) is stopped while the write waits on its dialog, and so is the timeout of each request from another session that waits behind that dialog. When the dialog closes, the timeout starts again at its full length, not with the time that was left. A dialog opened while a progress bar is showing is not tracked this way: the timeout keeps running, and the request can end in `Timeout` while the dialog is still open and the write is still running.
- **When nobody answers dialogs.** With `HandleDialogsOpenedByWrites` `false`, the caller hears nothing until the dialog closes, and a wait outside the editor is not stopped: the MCP bridge gives up after its `command_timeout_seconds` (180 seconds by default, or the call's `TimeoutSeconds`; see [MCP Bridge `config.json`](#mcp-bridge-configjson)) although the write keeps waiting in the editor. In an environment where nobody answers dialogs, either turn on `HandleDialogsOpenedByWrites` and let the AI answer them with commands, or set `UnansweredTimeoutSeconds` shorter than that wait, so that the final result of the write still reaches the caller.
- The time is counted from the later of the moment the dialog opened and the last input. A mouse or key input, and an input injected by UAIP (a click, for example), restart the count. A read command of the AI does not. A person who is only reading the dialog, without touching it, is therefore also cut off.
- It applies to a dialog opened while a command was running and to one opened by `ClickWidget`, whatever the route and whatever `CanAnswer` says.
- The editor closes the window itself and presses no button. **What happens next is decided by the kind of dialog, so the write may be cancelled or may go on**; code tied to a button does not run. `DialogAutoClosed` is added to the result of the write; read it in `PendingCommand.Response.Result` of `GetActiveDialog`. A dialog opened by `ClickWidget` has no response to carry it, so it is only logged and `DialogOpen` becomes `false`.
- A window with no close button is left open, and `Dialog.AutoCloseFailed` appears in `GetActiveDialog` and in the log. Only one attempt is made per window.
- A dialog that is not tied to a command (opened outside a command, or in the middle of asynchronous work) is not covered.

### `[UAIP.UIAutomation]` — Guarding the write commands (off by default)

The click, hover and key commands of `UAIP.Editor.UIAutomation` are refused while a drag is in progress, and when the target is outside the open modal window or menu. `InputText`, `FillForm`, `SetCheckboxState` and `SetComboSelection` do not go through that check unless you turn it on here.

| Key | Type | Default | Description |
|---|---|---|---|
| `GuardWriteCommands` | bool | `False` | When `True`, those four commands are checked once, when the request is accepted, in the same way as the click: they are refused with `PolicyViolation` (and `Result.GuardDiagnostics`) while a drag is in progress or when the target is outside the open modal window or menu. `FillForm` is all or nothing: if the target of any field is refused, nothing is written, and `Result.RejectedFieldName` holds the `WidgetRef` of the first refused field. `SetComboSelection` is checked once, not again for the click on the item |

The value is read once at startup, so changing it needs an editor restart. Only `DefaultUAIP.ini` is read, and a value that is not a boolean is ignored with the default kept. No dedicated command line flag, but a non-Shipping build can override it with the engine's `-ini:` argument, for example `-ini:UAIP:[UAIP.UIAutomation]:GuardWriteCommands=True`. See [UAIP.Editor.UIAutomation](commands.md#uaipeditoruiautomation).


### `[UAIP.Jobs]` — Per-frame budget for job-style commands

`UAIP.Editor.Assets.StartAssetAudit` returns as soon as the job is registered and advances its scan between editor frames instead of holding the game thread until the whole audit is done. This key sets how much of each frame that scan may take.

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `AuditStepBudgetMs` | float | `10.0` | `[1.0, 100.0]` | Milliseconds of each frame the audit job may spend scanning. A larger value finishes audits sooner and makes the editor heavier while one runs; a smaller value does the opposite. A value outside the range, or one that cannot be read as a number, is ignored with a startup warning and the default is kept |

The value is read once when the module starts, so an edit takes effect the next time the editor starts.

It is a target rather than a guarantee. A step that cannot be cut in half will overrun it — the initial asset-list query that `Preparing` issues, and the disk-size lookup for a single asset, are both indivisible.

No dedicated CLI flags. A non-Shipping build can still override these keys with the engine's `-ini:` argument (see [Configuration sources](#configuration-sources)).

### `[UAIP.Session]` — Session persistence

Controls whether session metadata (id, command log, key-value context) is persisted to disk so sessions survive editor restarts. A session's capability set is never part of this — it isn't stored on the session at all; it's computed on demand from the process-wide capability set and, if applicable, the session's bound role (see [Safety & Capabilities → Roles](safety.md#roles-layer-15)). A role binding also does not survive a restart: a restored session comes back unbound and must be re-bound by the next request carrying a valid role credential, so a stale session can never resurrect a role it once had.

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `Enabled` | bool | `True` | — | Master switch for session persistence |
| `SubDirectory` | string | `Sessions` | — | Subdirectory under the artifact root where session files live |
| `MaxCommandLogEntries` | int32 | `100` | `[1, 10000]` | Maximum command-log entries retained per session file |
| `SessionLifetimeHours` | float | `24.0` | `[1.0, 8760.0]` | Idle hours before a session is considered expired |
| `MaxAllowedLifetimeHours` | float | `168.0` | `[1.0, 87600.0]` | Hard upper bound on total session lifetime even with renewals |
| `MaxScanFiles` | int32 | `1000` | `[1, 100000]` | Max files scanned on startup when rehydrating persisted sessions |

CLI equivalents: `-uaip-session-enabled=True` / `-uaip-session-sub-directory=...` / `-uaip-session-max-command-log-entries=N` / `-uaip-session-lifetime-hours=N` / `-uaip-session-max-allowed-lifetime-hours=N` / `-uaip-session-max-scan-files=N`.

### `[UAIP.Roles]` — Role-based capability downgrade

Intentionally not detailed here — a role gates capabilities (Layer 1.5), which is a safety concern, so the full reference (ini format, how a session gets bound to a role, opt-in flags for transports that can't carry a role) lives in [Safety & Capabilities → Roles](safety.md#roles-layer-15) alongside the rest of the authorization layers. In short: `+Role=(Name="...", DeniedCapabilities=(...))` lines define roles, and `AllowRoleBlindTransports` (set in the ini, no dedicated CLI flag, default `False`) opts WS / CLI / FullHTTP back in once at least one role is defined.

### `[UAIP.ArtifactGC]` — Artifact garbage collection

Periodic cleanup of old artifact files under the artifact root. Keeps `Saved/UAIP/` from growing unbounded over long-running sessions.

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `Enabled` | bool | `True` | — | Master switch for periodic GC |
| `MaxAgeHours` | int32 | `24` | `[1, 8760]` | Artifacts older than this are eligible for collection |
| `MaxSessionCount` | int32 | `50` | `[1, 100000]` | When session count exceeds this, the oldest sessions are purged first |
| `CleanupIntervalSeconds` | float | `3600.0` | `[60.0, 86400.0]` | Interval between GC passes |

CLI equivalents: `-uaip-gc-enabled=True` / `-uaip-gc-max-age-hours=N` / `-uaip-gc-max-session-count=N` / `-uaip-gc-cleanup-interval-seconds=N`.

### `[UAIP.PythonExtension]` — Python command extension (🧩 `PythonScriptPlugin`)

Controls where the scanner looks for `@uaip_command`-decorated Python files. The provider is only registered when `PythonScriptPlugin` is enabled — the editor scans this directory automatically at startup **only if the `PythonExtensionLoad` capability (DefaultDenied) is already granted**; otherwise no Python commands are registered until `UAIP.Editor.PythonExtension.ReloadPythonCommands` is called. See [Safety & Capabilities → Script execution](safety.md#script-execution).

| Key | Type | Default | Description |
|---|---|---|---|
| `CommandsDir` | string | `<Project>/Scripts/UAIPCommands` | Directory scanned for Python command definition files. Relative paths are resolved against the project root |

The key is read from `Config/DefaultUAIP.ini` first. Only if it is absent there is `Config/DefaultGame.ini` read as a migration fallback, and a value found only there is used but logs a warning asking you to move it to `DefaultUAIP.ini`. If both files set the key and the values differ, `DefaultUAIP.ini` wins and a warning is logged. The effective directory and the file it came from are written to the Output Log at startup, so check the log if the scanner is not looking where you expect.

No dedicated CLI flags. A non-Shipping build can still override these keys with the engine's `-ini:` argument (see [Configuration sources](#configuration-sources)).

### `[UAIP.Python]` — Default abort deadline for `RunEditorPythonScript`

`RunEditorPythonScript` can interrupt a script that runs too long by raising an exception inside it (`AbortAfterSeconds`, see [Commands](commands.md)). This section sets the value used when a call **omits** that parameter (or passes `null`).

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `DefaultAbortAfterSeconds` | int32 | `0` | `[0, 1800]` | Seconds after which a script that omits `AbortAfterSeconds` is interrupted. `0` disables the abort, which is the behavior before this key existed. A caller can override it per call, including with an explicit `0` to run without an abort |

The value is read **once when the module starts**, so an edit takes effect the next time the editor starts. The effective value is written to the Output Log at startup. A value outside the range, or one that cannot be read as an integer, is ignored with a startup warning and the key keeps its default of `0`.

**No dedicated CLI flag.** It is a default that each call may override with its own argument. A non-Shipping build can override the default with the engine's `-ini:` argument, for example `-ini:UAIP:[UAIP.Python]:DefaultAbortAfterSeconds=60`.

**A build that cannot abort.** The abort works only with the Python version the plugin supports (3.11). If the embedded Python is a different version and this key is set to `1` or more, the editor logs a startup warning, and **every call that omits `AbortAfterSeconds` is refused with `AbilityUnavailable`** without running the script. Clear the key, or pass `AbortAfterSeconds: 0` explicitly, to run without an abort. When Python itself is unavailable, the existing `CapabilityNotAvailable` answer comes first and this warning is not logged.

### `[UAIP.EditorRestart]` — Closing deadline for `RestartEditor`

After `RestartEditor` accepts a request (see [Commands](commands.md)), the editor has a limited time to start closing. This section sets that time.

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `CloseDeadlineSeconds` | float | `60.0` | `[10.0, 600.0]` | Seconds the editor may take to close after a request has been accepted. If it has not closed by then, the attempt is declined (`Declined`, reason `CloseTimedOut`) and the editor keeps running |

- A value outside the range, or one that cannot be read as a number, is ignored with a Warning in the Output Log, and the default of `60.0` stays.
- In an editor started normally and operated by a person, the attempt is **not** declined while a modal dialog is open; the deadline is judged again once the dialog closes. The restart itself does not show a save prompt, so this only matters when something else opens a dialog while the editor is waiting to close.
- Raise it if you often restart right after a heavy save or shader compilation and the attempt is declined before the editor finishes closing.
- The value is read when the editor starts, so an edit takes effect the next time it starts.

```ini
[UAIP.EditorRestart]
CloseDeadlineSeconds=120.0
```

**No dedicated CLI flag.** A non-Shipping build can override it with the engine's `-ini:` argument, for example `-ini:UAIP:[UAIP.EditorRestart]:CloseDeadlineSeconds=120.0`.

### `[UAIP.SaveGame]` — Save game slot commands

Two settings for the save game slot commands ([`UAIP.Runtime.SaveGame`](commands.md#uaipruntimesavegame)). Which capabilities these commands need, and what each protects, is on [Safety & Capabilities](safety.md#runtime-savegame-slots).

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `bAllowWritesDuringPIE` | bool | `False` | — | Whether the commands that change a slot may run while the editor is in PIE. Outside PIE, and in `-game` or a packaged build, the setting has no effect |
| `MaxSaveFileBytes` | int | `67108864` (64 MiB) | `[1048576, 1073741824]` (1 MiB to 1 GiB) | The largest save file, in bytes, that a command reads or stores |

- A `MaxSaveFileBytes` outside the range, or one that cannot be read as a number, is ignored and the default of 64 MiB stays.
- **Applied per command.** Both keys are read from the already loaded configuration each time a command runs, so no editor restart is needed. Edit the ini, then call `UAIP.Core.ReloadCapabilities` to re-read it (it reloads the ini files from disk), or restart the editor.
- Neither key has a dedicated CLI flag. A non-Shipping build can override either with the engine's `-ini:` argument, for example `-ini:UAIP:[UAIP.SaveGame]:bAllowWritesDuringPIE=True`.

```ini
[UAIP.SaveGame]
bAllowWritesDuringPIE=False
MaxSaveFileBytes=67108864
```

### `[UAIP.Fab]` — Installing free Fab assets

Settings for [`InstallFreeListing`](commands.md#uaipeditorfab) and, [below](#log-settings-for-the-official-fab-tools), for the official Fab tools and for sign-in. UAIP commands cannot change them.

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `+AcceptedAgreements` | string (one line each) | none | — | Accepts a license agreement in advance, as `"<agreement URL>\|<last updated date, YYYY-MM-DD>"`. Free assets under it are imported without showing the agreement date dialog or Windows Hello |
| `AgreementConsentDays` | int | `90` | `[0, 3650]` | Days an agreement stays allowed after a person selects one of the "Always allow" choices. `0` means no end date. Does not affect `AcceptedAgreements` |
| `+AdditionalDownloadHosts` | string (one line each) | none | — | Adds a host from which Fab files may be downloaded. Hosts below `epicgames.com` and `epicgamescdn.com` are allowed without it |

- **Keep the quotes in `AcceptedAgreements`.** Without them the engine drops everything after `//` as a comment, and the line is ignored with a Warning.
- Read the agreement before adding it: whoever writes the line agrees to that text. In a shared ini it applies to the whole team, and any agent connected to the editor can then import free assets under it without asking.
- Supported agreements are `https://www.fab.com/eula` and `https://www.unrealengine.com/eula/content`. Other addresses, malformed or future dates, and different dates for one agreement are ignored with a Warning. Unlisted agreements still prompt as usual.
- Lowering `AgreementConsentDays` also shortens agreements already allowed. Raising it does not extend them.
- `AdditionalDownloadHosts` takes complete lowercase host names. Subdomains are not included, and wildcards, ports, paths and IP addresses are ignored with a Warning. Add a host when an install fails with `downloadUrl refused, host <name>` and you trust it.
- The values are read when the editor starts. There is no dedicated CLI flag; a non-Shipping build can override them with the engine's `-ini:` argument.

```ini
[UAIP.Fab]
+AcceptedAgreements="https://www.fab.com/eula|2024-10-01"
AgreementConsentDays=30
+AdditionalDownloadHosts=cdn.example.com
```

#### Log settings for the official Fab tools

The engine's Fab tools write to the editor log themselves, and UAIP cannot filter those lines. UAIP therefore refuses the [official Fab tools](commands.md#official-fab-tools) that can log sensitive text (`PolicyViolation`) until you turn on the matching key. `AllowSignInCodeLogging` also applies to [`UAIP.Editor.Fab.StartSignIn`](commands.md#uaipeditorfab).

| Key | Type | Default | Tools and commands it allows | What can remain in the log |
|---|---|---|---|---|
| `AllowToolsetRequestLogging` | bool | `False` | `SearchFabListings`, `SearchFabSellers`, `GetFabListingDetails`, `SearchFabMyLibrary` | Search words and listing identifiers |
| `AllowToolsetSignedUrlLogging` | bool | `False` | `InstallFabListing` | When a download fails, a signed download URL that stays valid for a few minutes. Listing identifiers too |
| `AllowSignInCodeLogging` | bool | `False` | `FabSignIn`, `UAIP.Editor.Fab.StartSignIn` | The sign-in verification code |

- `AllowSignInCodeLogging` does not prevent the code from being logged when you sign in from the Fab tab. Restoring a saved sign-in does not need it.
- Commands that read the log, which an agent can run, can return these lines. Decide whether that is acceptable.
- An unrecognized value counts as `False`. Restart the editor after a change.
- Installing also needs capabilities that are denied by default: see [Installing with the official Fab tool](safety.md#installing-with-the-official-fab-tool).

```ini
[UAIP.Fab]
AllowToolsetRequestLogging=True
AllowToolsetSignedUrlLogging=True
AllowSignInCodeLogging=True
```

### `[UAIP.RuntimeObservation]` — window size message log and HUD draw statistics

`RecordWindowMessages` controls a short log of the window size messages the operating system sends (`WM_SIZE`, `WM_WINDOWPOSCHANGED`, `WM_NCCALCSIZE`). It only records and never consumes a message, keeps the last 64 messages of each regular Slate window (the main window, floating tabs and asset editors in their own windows, modal dialogs; up to 8 windows) and the last 64 of all other windows together, such as notification toasts and menus, and is shown in the `WindowMessageRecording` field of `DumpEditorState` (see [Capture refusals](commands.md#capture-refusals)). It exists to find out why a window kept drawing at an old size after it was restored from the minimized state. It grants nothing and changes no command's permission. With `False` the handler is not registered at all and `RecordingStatus` reads `Disabled`.

`DumpHUDState` ([`UAIP.Runtime.Observation`](commands.md#uaipruntimeobservation)) adds the canvas draw-batch statistics of the game viewport only when `EnableHUDCanvasStats` is on. It grants nothing and changes no command's permission; while it is off, the result explains how to turn it on. See also [Safety & Capabilities](safety.md#runtime-game-viewport-ui).

| Key | Type | Default | Description |
|---|---|---|---|
| `RecordWindowMessages` | bool | `True` | Whether the window size message log is kept |
| `EnableHUDCanvasStats` | bool | `False` | Whether the HUD canvas statistics are recorded and added to the `DumpHUDState` result |

- Both values are read once at startup, so an edit takes effect after the editor or game is restarted.
- There is no launch flag.

```ini
[UAIP.RuntimeObservation]
RecordWindowMessages=False
EnableHUDCanvasStats=True
```

No dedicated command line flag, but a non-Shipping build can override it with the engine's `-ini:` argument, for example `-ini:UAIP:[UAIP.RuntimeObservation]:RecordWindowMessages=False`.

### `[UAIP.Sequencer]` — Keeping a Sequencer Control Rig bound across a recompile

When a Control Rig Blueprint in the legacy (Blueprint) format is recompiled, the engine replaces every instance of the rig with a new one. The new instance of a rig used by a Sequencer Control Rig track does not get the binding to the mesh it drives, so closing that sequence afterwards crashes the editor. This happens however the recompile was started: from a UAIP command that edits the rig (for example `AddVariable` or `CompileControlRig`) or from the editor's own Compile button. With `CarryControlRigBindingOnRecompile` on, UAIP hands the binding of the replaced rig to its replacement. It touches only rigs owned by a Control Rig track that have no binding of their own. Rigs in the runtime-asset format are not replaced on recompile and are not affected. It grants nothing and changes no command's permission.

| Key | Type | Default | Description |
|---|---|---|---|
| `CarryControlRigBindingOnRecompile` | bool | `True` | Whether the binding of a Sequencer track's Control Rig is handed to the instance that replaces it on recompile |

- The value is read once at startup, so an edit takes effect after the editor is restarted.
- Set it to `False` only to leave the replacement exactly as the engine leaves it, for example once an engine version fixes this itself.

```ini
[UAIP.Sequencer]
CarryControlRigBindingOnRecompile=False
```

No dedicated command line flag, but a non-Shipping build can override it with the engine's `-ini:` argument, for example `-ini:UAIP:[UAIP.Sequencer]:CarryControlRigBindingOnRecompile=False`.

### `[UAIP.Build]` — Compiling the test-only types

UAIP's automation tests use reflection types that exist only for testing. They are compiled into the plugin by default, so the tests that depend on them register and run on your machine. They stay out of the editor's type pickers, menus and class lists, and out of UAIP's type-listing commands, unless a test that uses them is running. This section lets you leave them out of the build.

| Key | Type | Default | Description |
|---|---|---|---|
| `bCompileTestFixtures` | bool | `True` | Whether the test-only types are compiled into the build. `False` leaves them out; the tests that depend on them are then not registered, and every other test runs as before |

This is a **build setting**: changing it takes a **rebuild**, not just an editor restart. The build log prints one line saying whether the types are included and where the value came from (the built-in default or the project file).

- **Only `<Project>/Config/DefaultUAIP.ini` is read.** The plugin's own `DefaultUAIP.ini` and `DefaultEngine.ini` are not. If the line is not there, add it under `[UAIP.Build]`, adding the section too if needed. A file carried over from an older version has neither the section nor the comment line.
- **It works only when the plugin sits in the project's `Plugins/` folder and is built from source.** A precompiled plugin (for example one installed under the engine) cannot leave the types out and ignores the setting.
- A value that cannot be read as `True` or `False` (for example `Flase`) stops the build with an error that names the file, section, key and value. If no build runs (a precompiled plugin), the editor warns at startup and keeps the build as it is.

If the setting and the build disagree when the editor starts, a warning is logged. It names the value in the file, what the binary was built with, and what to do. For a precompiled plugin it says the setting has no effect and to build from source from the project's `Plugins/` folder. Otherwise it says to rebuild the project; if you created the file outside the editor just now, the build may not have noticed it, so it also names the build's stamp file to touch (or the target makefile under `Intermediate/Build` to delete) so the build re-evaluates the setting.

```ini
[UAIP.Build]
bCompileTestFixtures=False
```

No CLI equivalent.

### `[UAIP.TestSupport]` — Cleaning up temporary Blueprints left by tests

UAIP's automation tests create temporary Blueprints (in the transient package or under `/Temp`). When one is left in memory, it is recompiled each time a Play In Editor session starts, and a broken one fails a later test. This section controls what UAIP does with the ones its own tests leave behind.

| Key | Type | Default | Description |
|---|---|---|---|
| `BlueprintLeftoverCleanup` | `Off` / `Observe` / `Collect` | `Collect` | `Collect`: after each UAIP test, lets the leftover temporary Blueprints go and collects garbage. `Observe`: only counts them and logs their names; nothing is changed. `Off`: does nothing |
| `TraceLeftoverReferenceChains` | bool | `False` | When `True`, logs what still references a temporary Blueprint that could not be collected (up to 5 per test). Slow; for diagnosis only. Whether the Undo history still references a temporary Blueprint is also judged only when this is `True`; by default such Blueprints that could not be collected are counted as undetermined |

- **`Collect` acts only in an editor started just to run tests**: started with `-unattended`, with the tests given on the command line (`-ExecCmds="Automation RunTests ..."`, or `RunTest` / `RunFilter` / `RunAll`, or `-TestExit=`), and with no `-uaip-` argument. Any other editor, such as one a person or the MCP bridge started, acts as `Observe` even when the value is `Collect`.
- **When it is read:** at the start of each UAIP test. A change takes effect from the next test once the ini has been reloaded (for example by `UAIP.Core.ReloadCapabilities`, which works only while `[UAIP.SafetyPolicy] AllowCapabilityReload=True`). Editing the file alone does not change a running editor. There is no dedicated command line flag, but a non-Shipping build can override either key with the engine's `-ini:` argument (see the end of this section).
- **When the summary is printed:** the summary of what was left behind is printed when all tests have finished. When the tests are run by a UAIP command (for example `UAIP.Editor.Execution.RunAutomationTest`), which does not go through the automation framework's "all tests finished" event, it is printed once for all of them when the editor shuts down instead.
- **Invalid values:** an empty value counts as not set and uses the default `Collect`. A value other than `Off`, `Observe` or `Collect` also uses `Collect`, and a warning is logged once per distinct value.

```ini
[UAIP.TestSupport]
BlueprintLeftoverCleanup=Observe
TraceLeftoverReferenceChains=False
```

No dedicated command line flag, but a non-Shipping build can override it with the engine's `-ini:` argument, for example `-ini:UAIP:[UAIP.TestSupport]:BlueprintLeftoverCleanup=Observe`.

### `[UAIP.Transport]` — Auto-starting the MCP transport on a normal launch

Lets a normally-launched editor (Epic Games Launcher, double-clicking the `.uproject`, an IDE's Debug run — anything that does not already pass `-uaip-mcp-enable` / `-uaip-http-enable`) start listening for MCP connections on its own, so a bridge configured for guest mode has something to attach to later. See [MCP Bridge → Guest-mode connections](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/usage.md#guest-mode-connections) for the end-to-end flow.

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `AutoStartMCP` | bool | `False` | — | Master switch. When `True`, the editor starts the transport in **MCPOnly mode** on `OnPostEngineInit`. There is no ini key to auto-start FullHTTP this way |
| `AutoStartPort` | int32 | `0` | `[0, 65535]` | First port to try. `0` means the transport's compiled-in default port (`8765`) |
| `AutoStartPortScanCount` | int32 | `8` | `[1, 64]` | How many consecutive ports, starting at `AutoStartPort`, to try before giving up |

CLI equivalents (a one-shot opt-in without editing the ini): `-uaip-auto-start-mcp=True` / `-uaip-auto-start-port=N` / `-uaip-auto-start-port-scan-count=N`.

A value outside the documented range is **not clamped** — it is rejected with a startup warning and the key keeps its default (same "warn and leave unchanged" behavior as every other ranged ini key UAIP reads). If `-uaip-mcp-enable` or `-uaip-http-enable` is present on the command line, this section is not read at all — an explicit flag always wins over auto-start.

The demo build ignores this section and starts MCPOnly automatically on a normal editor launch. It does not start the transport in a Commandlet or on a DedicatedServer.

> **Security note**: `Config/DefaultUAIP.ini` is committed to source control and the editor has no per-user override layer. Enabling `AutoStartMCP=True` there means every developer who opens the project gets a listening MCP endpoint on every normal launch, with no per-developer opt-out — see [Security → Operational security notes](security.md#operational-security-notes).

#### Endpoint descriptor file

Whenever the HTTP transport actually starts — whether from `AutoStartMCP`, `-uaip-mcp-enable`, or `-uaip-http-enable` — it writes `<Project>/Saved/UAIP/EditorEndpoint.json`:

```json
{
  "Port": 8765,
  "Mode": "MCPOnly",
  "ProjectFilePath": "F:/MyProjects/MyGame/MyGame.uproject"
}
```

- Written atomically (temp file + rename) once the listener is genuinely bound; removed on a clean shutdown
- Capped at 1024 bytes on read — anything larger is ignored rather than parsed
- **Not an input to any permission decision.** It only tells a would-be guest connection which port to try; it carries no role name, no auth token, and no process id. A reader still has to pass the normal `HealthCheck`-based project-identity check before treating the port as the right editor
- If the editor exits abnormally, a stale descriptor can be left behind. A reader that finds one probes the port before trusting it, and falls back to the configured port when nothing is listening there

#### HTTP access and request body limits

For FullHTTP and MCPOnly on Win64, **use a trusted host and connect from that host whenever possible**. UE's built-in HTTP server finishes reading the body before UAIP checks authentication, the source address, Origin, execution slots and body size. These checks cannot limit memory use during reception. Local processes and browsers responding to external content can bypass a proxy. If you cannot trust that traffic, isolate the environment before connecting directly.

**Check on every launch**

1. If the listening scope is uncertain, block direct external access to UE before startup, including the first launch and automatic starts. Keep the block in place while you check the actual port after port discovery and the bound address in the Windows list of listening sockets.
2. Check which UE services share that port and which routes they register. Trace the address from the default `localhost` through `DefaultBindAddress` in `[HTTPServer.Listeners]` to `BindAddress` in the first `ListenerOverrides` entry matching the port. `any` means all interfaces. On UE 5.9, `SetListenerBindAddress` can take precedence for a new listener.
3. Verify from another machine that it cannot connect directly to UE. Settings alone or removing UAIP routes cannot establish whether the shared listener is reachable. Keep external access blocked until you can verify the scope.

**POST body limits**

When a request reaches a size check, UAIP compares the byte count of the entire body. A body exactly at the limit passes that check. Authentication and other input checks still apply.

| Mode and route | Check order |
|---|---|
| FullHTTP `/uaip/commands` | Compare the first `Content-Length` value if present, then the actual body length, each against 64 KiB (65,536 bytes) |
| FullHTTP `/uaip/scenarios` | Compare the first `Content-Length` value if present, then the actual body length, each against 1 MiB (1,048,576 bytes) |
| MCPOnly `/mcp` | Check actual length against 1 MiB → read JSON → check actual length against 64 KiB unless this is a `tools/call` for `uaip_run_scenario` → validate `id` and other fields |

When UAIP rejects a body for size, it returns HTTP 413 (`InvalidParams`) without executing the request. This response gives no bound on memory used to receive it. For example, reduce an 80 KiB body for `/uaip/commands` to 64 KiB or less, counting the entire JSON payload including arguments. On `/mcp`, if reading JSON fails for a body over 64 KiB and at most 1 MiB, UAIP returns a JSON-RPC error with `id` set to `null` before the 64 KiB check.

**Requirements for external FullHTTP access**

Keep direct external access to UE blocked and continue to control local traffic. You must supply a proxy that meets all the requirements below. UAIP does not provide the proxy or enforce these conditions automatically. **If any requirement cannot be met, keep the service private.**

1. Encrypt external traffic and authenticate users at the proxy. Allow only the necessary path and method pairs on FullHTTP with Bearer authentication enabled. Keep services with authentication disabled, MCPOnly, `/mcp` and other services sharing the port private.
2. Limit both the declared length and the bytes read on every path and method. Cap each request body at 1 MiB on both receipt and forwarding. Send no part of the body to UE until the proxy has checked the whole body and established a single unambiguous length to forward. Reject oversized bodies, conflicting lengths and uncertain message boundaries. Set separate limits for headers, concurrent connections, time spent connected and total memory.
3. Before sending credentials or user payloads, have the proxy itself verify the response to `GET /uaip/instance-proof` using the target project's trusted verification secret and a fresh challenge each time. Follow [Instance proof](security.md#instance-proof) to check `Proof`, the algorithm and version, the actual connected port, `Mode=FullHTTP` and `AuthRequired=true`. Forward only on that same verified connection.
4. On a mismatch, inability to verify, restart, connection error, reconnect or HTTP 401, clear the verification result and outgoing credentials. Stop forwarding. Check which project is running and how authentication is configured, then verify the connection again before resuming. After changes to UE, the port, configuration or body limits, suspend forwarding until you check the connection requirements (including the listening scope) and per-route body limits against this guide and the proxy settings.

A proxy rejection or a disconnect by UE may yield no UAIP response. Check the reason and lengths without logging secrets, credentials or bodies. Do not retry through a direct connection or automatically replay a request whose outcome is unknown.

### `[UAIP.Transport]` — Passive-wait concurrency (off by default)

The HTTP / MCP transports admit only **one in-flight command at a time**, process-wide. A command that just waits for something to happen — a human finishing an interaction, a shader compile, a widget appearing — holds that single slot for as long as it waits, so every other session is blocked behind it for the duration. This section lets you carve passive waits out of that single slot so they no longer block other sessions.

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `AllowConcurrentPassiveWaits` | bool | `False` | — | When `True`, commands that declare themselves as passive waits no longer consume the ordinary single command slot. Applies to **HTTP and MCP only** — WebSocket is not covered (see below) |
| `MaxConcurrentPassiveWaits` | int32 | `16` | `[1, 64]` | Overall cap on passive waits admitted concurrently once the flag above is `True`. Meaningless while it is `False` |

- A per-session cap is **not configurable separately** — it is derived as `max(1, MaxConcurrentPassiveWaits / 4)` (`4` with the default total). This is deliberate: letting the per-session cap be set independently would let one session claim the entire overall pool.
- **A value outside `[1, 64]` is not clamped — it is ignored**, with a startup warning, and the key keeps its previous/default value. This is the same "warn and leave unchanged" behavior documented for `[UAIP.Transport].AutoStartPort` above; `MaxConcurrentPassiveWaits=100` becomes `16`, not `64`.
- CLI equivalents: `-uaip-allow-concurrent-passive-waits` / `-uaip-max-concurrent-passive-waits=N`.
- **No console variable is exposed for either key**, unlike most other transport settings — an AI session that can reach the console (`ExecuteConsoleCommand`) must not be able to widen the constraint that limits it. Both keys are ini/CLI only, and are read once at startup; changing them requires an editor restart.
- The commands that currently declare themselves as passive waits: `UAIP.Core.WaitForPendingInteraction`, `UAIP.Editor.Workspace.WaitForShaderCompilation`, `UAIP.Runtime.Assertion.WaitForCondition`, `UAIP.Runtime.Assertion.WaitSeconds`, `UAIP.Editor.UIAutomation.WaitForWidget`, `UAIP.Editor.Observation.ObserveWidget`. Which commands qualify is a property of the command itself, not of this ini section — it is not a configurable allowlist.
- Exceeding either cap (overall or per-session) is refused with `TooManyRequests`, the same as exceeding the ordinary single command slot. The response does not reveal which cap was hit.
- A passive wait that is admitted into this pool holds its slot until it actually finishes — the HTTP/MCP 120-second response timeout does **not** release it. This is intentional: releasing on response timeout would let a caller re-submit past the wait's own ceiling (up to 600 s for `WaitForPendingInteraction`) and route around the cap. A wait that never finishes on its own therefore keeps its slot until the editor restarts.
- This setting does not change how many state-changing (non-passive) commands can run concurrently — that stays at 1. It does not apply while a scenario is running either way: while a scenario executes, single commands are blocked regardless of this setting, *except* passive waits, which are still admitted when this flag is on (see [Scenario Execution → Exclusivity with single commands](scenario.md#exclusivity-with-single-commands)).
- The effective configuration is written to the Output Log once at startup, in the same style as the `[UAIP.CommandPump]` allowlist line: `Transport concurrency: MaxConcurrentCommands=1, ConcurrentPassiveWaits=enabled(total=16, per-session=4)` (or `disabled` when the flag is off). If an ini edit does not seem to take effect — wrong section name, forgot to restart, value out of range and silently dropped, or `MaxConcurrentPassiveWaits` set without also setting `AllowConcurrentPassiveWaits`  — this log line is the place to check.

> **Why not WebSocket?** A WS connection can only track one in-flight request at a time internally; admitting several passive waits on the same connection would make one wait's completion incorrectly release another wait's slot. WS already has an independent way to work around a long wait, though: a client can open another connection (up to 4 concurrent connections per editor) instead of waiting on the same one.

> `[UAIP.SafetyPolicy]` is intentionally not listed here — see [Safety & Capabilities](safety.md) for the full SafetyPolicy reference, including `AllowedCapabilities`, `DeniedCapabilities`, `DeniedCommands`, and `AllowCapabilityReload`.

### `AllowedArtifactDirectory` override

Although declared under `[UAIP.SafetyPolicy]` (the sandbox boundary is a safety concern), this key is referenced by every artifact-producing command:

```ini
[UAIP.SafetyPolicy]
AllowedArtifactDirectory=Saved/MyCustomUAIPStorage
```

- Default: `<Project>/Saved/UAIP/`
- Set in the ini (no dedicated CLI flag; a non-Shipping build can still override it with the engine's `-ini:` argument — the sandbox root is fixed at process start)
- The path is resolved relative to the project root if not absolute

### `AllowedPIELaunchArguments` / `AllowedPIEURLOptions` — PIE child launch allow lists

Also under `[UAIP.SafetyPolicy]`. When PIE starts a child process, the settings that go onto its command line (launch parameters, URL options) are checked against two allow lists; anything outside them needs a DefaultDenied capability. These keys widen the lists, one entry per line:

```ini
[UAIP.SafetyPolicy]
; A flag name: "-" then letters, digits, "_" or "."; a trailing "=" means it takes a value (-ResX=)
+AllowedPIELaunchArguments=-MyFlag
; A URL option key: letters, digits or "_"
+AllowedPIEURLOptions=MyOption
```

- Built in, with no ini line: the flags `-log`, `-windowed`, `-fullscreen`, `-ResX=`, `-ResY=`, `-WinX=`, `-WinY=`, `-ForceRes`, `-nosound`, and the URL option `Listen`. Names are compared without regard to case
- Read once at editor startup. `UAIP.Core.ReloadCapabilities` does not pick up a change; there is no CLI flag
- A line that is malformed, or that names a switch which reads another file or an argument that makes the engine run commands or load code, is dropped with a Warning at startup. Each line is judged on its own
- `Config/DefaultUAIP.ini` is usually under version control: a line left in it applies to every session on every machine that reads the file. Add it for the run that needs it and remove it afterwards
- What each setting must look like and the capabilities that lift the check (`RuntimePIELaunchArgumentExecute`, `RuntimePIEUnattributedLaunchArgumentExecute`): see [Safety & Capabilities → Runtime PIE launch arguments](safety.md#runtime-pie-launch-arguments)

---

## CLI launch flags

CLI flags are read from the editor process command line (`UnrealEditor.exe MyProject.uproject <flags>`). They override ini-derived values for the lifetime of the process.

The on/off switches in the tables below (`-uaip-http-enable`, `-uaip-ws-no-auth`, `-uaip-ws-no-output-log` and the others written without `=`) are read **without a value**. A switch written with a value, such as `-uaip-http-enable=True` or `-uaip-http-no-auth=True`, is ignored with a warning in the log that shows the form without a value: the server does not start and authentication stays on. The exception is the two switches whose presence only restricts what agents can do — `-uaip-ws-no-output-log` and `-uaip-require-artifact-session-id`: `=True` applies them, and `=False` or another value is ignored with a warning. If a switch is given both with and without a value, the form without a value decides and the other form is warned about. The `=True` / `=False` flags, such as the [SafetyPolicy CLI flags](#safetypolicy-cli-flags), follow the opposite rule described there.

### Transport opt-ins

Every transport is disabled by default and must be opted in at launch.

| Flag | Description |
|---|---|
| `-uaip-http-enable` | Enable HTTP API mode (FullHTTP). Binds loopback (`127.0.0.1:<port>`) and exposes `/uaip/*` + `/mcp`. Requires Bearer token unless `-uaip-http-no-auth` is set — see [Security → Network surface](security.md#network-surface) |
| `-uaip-mcp-enable` | Enable MCP-only mode. Implies `-uaip-http-enable` but only exposes `/mcp` and `/uaip/artifacts/*`. Enforces 5-stage localhost check (PeerAddress / Host / Origin). No auth required |
| `-uaip-ws-enable` | Enable WebSocket transport. Binds `127.0.0.1:<port>` (hard-coded). Requires Bearer token in the first frame unless `-uaip-ws-no-auth` is set |
| `-uaip-enable-scenario` | Enable the `uaip_run_scenario` route. Without this, scenario submissions return `PolicyViolation: Scenario execution is not enabled` |

If both `-uaip-http-enable` and `-uaip-mcp-enable` are set, **MCP mode takes precedence** (HTTP API mode is not started).

### Port overrides

| Flag | Default | Description |
|---|---|---|
| `-uaip-http-port=N` | `8765` | TCP port for HTTP / MCP transport |
| `-uaip-ws-port=N` | `8766` | TCP port for WebSocket transport |

### Auth bypass (CI / sandbox only)

| Flag | Description |
|---|---|
| `-uaip-http-no-auth` | Disable Bearer token validation on HTTP API. Use **only** in isolated CI environments — see [Security](security.md) |
| `-uaip-ws-no-auth` | Disable Bearer token validation on WebSocket. Same caveat. When set, the OutputLog forwarding channel is also disabled |

### WebSocket logging

| Flag | Description |
|---|---|
| `-uaip-ws-log-verbose` | Lower the OutputLog forwarding threshold from `Display` to `Verbose` |
| `-uaip-ws-no-output-log` | Skip OutputLog forwarding entirely (also disables forwarding when `-uaip-ws-no-auth` is set) |

### CLI transport (one-shot execution)

The CLI transport runs a single command (or scenario) from the editor command line, writes the JSON response, and exits. Useful for shell scripts and CI hooks.

| Flag | Description |
|---|---|
| `-uaip-request=<json>` | Inline request JSON, `{"Command": "...", "Params": {...}}` (escape quotes per your shell). The key is `Command`, not the MCP argument name `CommandName` |
| `-uaip-request-file=<path>` | Read the request JSON from a file under `Saved/UAIP/Requests/` (a relative or absolute path) |
| `-uaip-scenario=<json>` | Inline `uaip_run_scenario` payload |
| `-uaip-scenario-file=<path>` | Read the scenario JSON from a file under `Saved/UAIP/Requests/` (a relative or absolute path) |
| `-uaip-response-file=<path>` | Where to write the response, under `Saved/UAIP/Responses/` (a relative or absolute path). Defaults to stdout when omitted |
| `-uaip-stdin` | Read the request JSON from standard input |

Examples:

```bash
# Run HealthCheck once and write the JSON response to Saved/UAIP/Responses/result.json
UnrealEditor-Cmd.exe MyProject.uproject \
  -uaip-request='{"Command":"UAIP.Core.HealthCheck","Params":{}}' \
  -uaip-response-file=Saved/UAIP/Responses/result.json

# Run a saved scenario
UnrealEditor-Cmd.exe MyProject.uproject \
  -uaip-scenario-file=Saved/UAIP/Requests/pie-smoke.json \
  -uaip-response-file=Saved/UAIP/Responses/pie-smoke.result.json
```

A one-shot runs after the editor has started up and the asset registry's first scan has finished, so it takes longer than before and the response can come after a wait. For unattended runs use `UnrealEditor-Cmd.exe` with `-unattended`. The wait for the scan, the time limit and the other behaviour are described in [When a one-shot runs](connections.md#when-a-one-shot-runs). The 120-second stall limit and the 10-second progress interval of the wait have no ini key or flag.

### SafetyPolicy CLI flags

Every `[UAIP.SafetyPolicy]` bool flag has a matching `-uaip-policy-*` CLI flag, which overrides the ini value (the ini keys themselves are documented in [Safety & Capabilities](safety.md#safetypolicy-settings)):

| ini key | CLI flag |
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

**Every flag takes a value.** Write `-uaip-policy-read-only=True` to turn a setting on, or `=False` to turn off one the ini turns on. The value may be `True` / `False`, `Yes` / `No`, `On` / `Off` or `1` / `0`, in any case. A value that is none of these is ignored with a warning in the log. A flag written without a value, such as `-uaip-policy-allow-log-dump`, is **ignored with a warning** in the log that shows the `=True` form, and the ini value stays. The exception is the three flags whose `True` only restricts what agents can do — `-uaip-policy-read-only`, `-uaip-policy-disable-save` and `-uaip-policy-disable-pie-start`: written without a value, they apply as `=True`. If a flag is given both with and without a value, the form with the value decides and the other form is warned about. A flag written as `/flag=True`, or as `--flag` without a value, is not recognized and is ignored without a warning.

`AllowCapabilityReload`, `AllowToolsetErrorText`, `AllowedCapabilities`, `DeniedCapabilities`, `DeniedCommands`, `AllowedArtifactDirectory`, `ExternalTraceDirectory`, `AdditionalReadDirectories`, `AdditionalWriteDirectories`, and `AdditionalPythonScriptDirectories` are **set in the ini and have no dedicated CLI flag** — they control capability escalation and sandbox boundaries, so nothing a client sends at run time can change them. The engine's own `-ini:UAIP:[UAIP.SafetyPolicy]:<Key>=<Value>` argument (non-Shipping builds) still overrides them for whoever launches the editor, for example `-ini:UAIP:[UAIP.SafetyPolicy]:+AllowedCapabilities=GameFeatureCreate`. The MCP Bridge refuses `-ini:UAIP:` in the launch arguments an agent supplies (`EditorExtraArgs`), so an agent cannot use it to widen its own permissions, unless the bridge was started with `allow_reload_uaip_ini_override` set to `true` (see [Settings read only when the bridge starts](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/configuration.md#settings-read-only-when-the-bridge-starts)).

---

## Runtime override mechanism (packaged builds)

In packaged builds (`!WITH_EDITOR`), UAIP automatically creates and reads `<Project>/Saved/UAIP/UAIPOverride.ini` on first launch:

```ini
; UAIP Runtime Configuration Override
; Settings placed here override the defaults packaged in Config/DefaultUAIP.ini.
; Call UAIP.Core.ReloadCapabilities to apply AllowedCapabilities changes without restarting.
;
; Example:
;   [UAIP.SafetyPolicy]
;   +AllowedCapabilities=RuntimeConsoleCommandExecute
```

- The file is created from a commented template if absent
- Any keys present here are merged on top of the pak'd `DefaultUAIP.ini` defaults
- Edit it freely to adjust runtime behavior without rebuilding the game
- `AllowedCapabilities` and `DeniedCapabilities` changes can be applied with `UAIP.Core.ReloadCapabilities` (no relaunch needed); other keys still require relaunch

This file does not exist in editor builds — use `Config/DefaultUAIP.ini` directly there.

---

## MCP Bridge `config.json`

The MCP Bridge has its own JSON configuration file, `config.json`, in the folder it is deployed to (typically `<Project>/Plugins/UAIPMCPBridge/`). It is read by the bridge, not by the editor, so it is documented with the bridge:

| Topic | Where to read |
|---|---|
| Every key, its default, and its environment variable | [`config.json`](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/configuration.md#configjson) |
| Keys that a reload cannot change | [Settings read only when the bridge starts](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/configuration.md#settings-read-only-when-the-bridge-starts) |
| `uaip_reload_config` | [Reloading config at runtime](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/configuration.md#reloading-config-at-runtime-uaip_reload_config) |
| What a reload refuses | [What a reload does not change by default](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/configuration.md#what-a-reload-does-not-change-by-default) |

---

## Where to look when something is misconfigured

| Symptom | First config to inspect |
|---|---|
| `PolicyViolation: Scenario execution is not enabled` | `-uaip-enable-scenario` flag (or `enable_scenario: true` in the bridge `config.json`) |
| HTTP / MCP / WS server did not start | Matching `-uaip-<transport>-enable` flag is missing |
| Artifacts accumulate on disk | `[UAIP.ArtifactGC]` — `Enabled` / `MaxAgeHours` / `MaxSessionCount` |
| Sessions vanish after restart | `[UAIP.Session].Enabled=True` and `MaxScanFiles` large enough |
| `"Could not process image"` API error | `inline_artifacts.image` in the bridge `config.json` is `true` — set to `false` |
| Editor toast spam during recording | `[UAIP.CommandNotification].Enabled=False` |
| Bearer token rejected | Check the token value matches the one written to `Saved/UAIP/Auth/http_token.txt` (HTTP) or `ws_token.txt` (WS). See [Security](security.md) |
| `CapabilityNotAvailable: <name>` | Add `+AllowedCapabilities=<name>` under `[UAIP.SafetyPolicy]` and call `UAIP.Core.ReloadCapabilities` (or restart) |
| A wait command still blocks other sessions after setting `AllowConcurrentPassiveWaits=True` | Check the `Transport concurrency: ...` startup log line — the flag needs a restart to take effect, and only applies to HTTP / MCP, not WebSocket |

For everything else, see [Troubleshooting](troubleshooting.md).
