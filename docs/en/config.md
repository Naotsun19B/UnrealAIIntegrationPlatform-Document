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

To let the AI answer a dialog that a write opened (see [Modal dialogs opened by a write](commands.md#modal-dialogs-opened-by-a-write)), list `UAIP.Editor.UIAutomation.AcceptDialog`, `UAIP.Editor.UIAutomation.CancelDialog` or both, for example `StarvedTickAllowList=UAIP.Core.HealthCheck,UAIP.Core.QueryCapabilities,UAIP.Editor.UIAutomation.AcceptDialog,UAIP.Editor.UIAutomation.CancelDialog`. Keep the default entries, restart the editor, and check the startup log line. This is meant for `[UAIP.ModalDialog] HandleDialogsOpenedByWrites` set to `true`. With its default `false`, the write that opened the dialog gets no early response, so its own caller is not told about the dialog; a person answers it, or another session that holds `EditorDialogCrossSessionAnswer` (see [Safety & Capabilities](safety.md#answering-a-modal-dialog-from-another-session)). Requests from other sessions are then not refused as described above but wait until the dialog closes. Three cautions:

- **Do not put `ShutdownEditor` or `RestartEditor` on the list.** The editor would accept the request but not exit until the dialog closes, and the bridge could no longer recover from it.
- **`CancelDialog` alone cannot allow cancelling only.** The list is per command, and `ButtonLabel` lets it press any button, `Continue` included.
- `GetActiveDialog` and `HealthCheck` are always allowed while a dialog is open and need no entry. With [`[UAIP.ModalDialog]`](#uaipmodaldialog--closing-a-dialog-nobody-answers-off-by-default) `HandleDialogsOpenedByWrites` set to `true`, without `AcceptDialog` or `CancelDialog` on the list, the Material Apply and `Undo` / `Redo` confirmations are treated as canceled instead of being shown. With it `false` (the default), the list does not change that: the Material Apply confirmation is always canceled without being shown, and the `Undo` / `Redo` confirmation is always shown.

Answering also needs a grant: `AcceptDialog` and `CancelDialog` require `EditorUIAutomationExecute` (DefaultDenied) as well as `EditorUIAutomation`, so add `+AllowedCapabilities=EditorUIAutomationExecute` under `[UAIP.SafetyPolicy]` too. Granting it allows arbitrary code to run and reaches every session that no role excludes (see [Safety & Capabilities](safety.md#editor-operations)). Without it the answering commands stay on the list but cannot answer, and the editor logs a warning at startup that names them. To leave dialogs to a person instead, remove the two commands from this list. If you update to 1.3.1 with the two commands on the list and want to keep answering, add the grant line after replacing the plugin and before you first start the editor: a dialog that opens while the grant is missing cannot be answered, and neither editing the ini nor `ReloadCapabilities` helps once it is open.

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

Controls where the scanner looks for `@uaip_command`-decorated Python files. The provider is only registered when `PythonScriptPlugin` is enabled — the editor scans this directory automatically at startup **only if the `PythonExtensionReload` capability (DefaultDenied) is already granted**; otherwise no Python commands are registered until `UAIP.Editor.PythonExtension.ReloadPythonCommands` is called. See [Safety & Capabilities → Script execution](safety.md#script-execution).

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

Lets a normally-launched editor (Epic Games Launcher, double-clicking the `.uproject`, an IDE's Debug run — anything that does not already pass `-uaip-mcp-enable` / `-uaip-http-enable`) start listening for MCP connections on its own, so a bridge configured for guest mode has something to attach to later. See [Connection Methods → Guest-mode connections](connections.md#guest-mode-connections) for the end-to-end flow.

| Key | Type | Default | Range | Description |
|---|---|---|---|---|
| `AutoStartMCP` | bool | `False` | — | Master switch. When `True`, the editor starts the transport in **MCPOnly mode** on `OnPostEngineInit`. There is no ini key to auto-start FullHTTP this way |
| `AutoStartPort` | int32 | `0` | `[0, 65535]` | First port to try. `0` means the transport's compiled-in default port (`8765`) |
| `AutoStartPortScanCount` | int32 | `8` | `[1, 64]` | How many consecutive ports, starting at `AutoStartPort`, to try before giving up |

CLI equivalents (a one-shot opt-in without editing the ini): `-uaip-auto-start-mcp=True` / `-uaip-auto-start-port=N` / `-uaip-auto-start-port-scan-count=N`.

A value outside the documented range is **not clamped** — it is rejected with a startup warning and the key keeps its default (same "warn and leave unchanged" behavior as every other ranged ini key UAIP reads). If `-uaip-mcp-enable` or `-uaip-http-enable` is present on the command line, this section is not read at all — an explicit flag always wins over auto-start.

This section is ignored in the demo build; the demo already starts MCPOnly unconditionally regardless of any ini setting here.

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

`AllowCapabilityReload`, `AllowToolsetErrorText`, `AllowedCapabilities`, `DeniedCapabilities`, `DeniedCommands`, `AllowedArtifactDirectory`, and `ExternalTraceDirectory` are **set in the ini and have no dedicated CLI flag** — they control capability escalation and sandbox boundaries, so nothing a client sends at run time can change them. The engine's own `-ini:UAIP:[UAIP.SafetyPolicy]:<Key>=<Value>` argument (non-Shipping builds) still overrides them for whoever launches the editor, for example `-ini:UAIP:[UAIP.SafetyPolicy]:+AllowedCapabilities=GameFeatureCreate`. The MCP Bridge refuses `-ini:UAIP:` in the launch arguments an agent supplies (`EditorExtraArgs`), so an agent cannot use it to widen its own permissions, unless the bridge was started with `allow_reload_uaip_ini_override` set to `true` (see [Settings read only when the bridge starts](#settings-read-only-when-the-bridge-starts)).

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
;   +AllowedCapabilities=RuntimeExecCommand
```

- The file is created from a commented template if absent
- Any keys present here are merged on top of the pak'd `DefaultUAIP.ini` defaults
- Edit it freely to adjust runtime behavior without rebuilding the game
- `AllowedCapabilities` and `DeniedCapabilities` changes can be applied with `UAIP.Core.ReloadCapabilities` (no relaunch needed); other keys still require relaunch

This file does not exist in editor builds — use `Config/DefaultUAIP.ini` directly there.

---

## MCP Bridge `config.json`

When connecting via the MCP Bridge (deployed at `<UAIP-parent>/UAIPMCPBridge/` — typically `<Project>/Plugins/UAIPMCPBridge/`), an additional JSON config layer applies. It is read by the bridge executable (`uaip-mcp-bridge.exe`), not by the editor. The bridge is distributed as a zip on the bridge's own release page; see [Connection Methods → MCP Bridge](connections.md#mcp-bridge).

| Key | Type | Default | Description |
|---|---|---|---|
| `editor_path` | string | `""` | Absolute path to `UnrealEditor.exe`. Falls back to env override `UAIP_UE_EDITOR_PATH` (env takes precedence). `install` / `repair` fill it, only while it is missing, `null` or empty, with the editor found through the `.uproject`'s `EngineAssociation` (see [How `install` finds the editor](connections.md#how-install-finds-the-editor)); a value you set is never changed. **Not required when `attach_only` is `true`** — a guest-mode bridge never launches an editor, so it has nothing to point this at |
| `uproject_path` | string | `""` | Absolute path to the `.uproject` file. Falls back to env override `UAIP_UPROJECT_PATH` (env takes precedence). **Always required**, in every mode — used for project-identity verification, auth-token resolution, crash-marker paths, endpoint-descriptor resolution, and reading the per-launch secret at `Saved/UAIP/InstanceSecrets/` that [instance proof](security.md#instance-proof) verification reads under this path |
| `attach_only` | bool | `false` | Guest mode. When `true`, the bridge never launches an editor of its own — it only attaches to one it finds already listening, resolving the port from the [endpoint descriptor](config.md#endpoint-descriptor-file) with a fallback to `http_port`. It also never launches a replacement when the attached editor's connection drops, whether from a health-check failure or a config reload. See [Connection Methods → Guest-mode connections](connections.md#guest-mode-connections). Env override: `UAIP_ATTACH_ONLY` (`1` / `true` / `yes`) |
| `launch_attended` | bool | `false` | When `true`, the bridge launches the editor without `-unattended`, so dialogs can appear. A reload can change it only when `allow_reload_launch_command` was `true` at start. Env override: `UAIP_LAUNCH_ATTENDED` (`1` / `true` / `yes`) |
| `http_port` | int | `8765` | HTTP port for the editor's MCP endpoint. Must match `-uaip-http-port` when set. Give each project its own port — see [One `http_port` per project](#one-http_port-per-project). Env override: `UAIP_HTTP_PORT` (an invalid value is ignored with a warning and the default is kept; an invalid value in the file is an error) |
| `http_startup_timeout_seconds` | int | `120` | How long the bridge waits for the editor to become ready after launch |
| `command_timeout_seconds` | int | `180` | Per-request HTTP timeout for forwarded commands. **Cannot be set lower than the HTTP transport's own async command timeout (120 s)** — see the invariant note below |
| `unresponsive_timeout_seconds` | int | `30` | How long a port that is listening but not answering health pings is tolerated before the bridge marks the editor `UNRESPONSIVE`. In this state the bridge neither auto-launches nor auto-restarts — see [Connection Methods → Check editor status](connections.md#check-editor-status-uaip_get_editor_status) |
| `health_poll_interval_seconds` | int | `15` | Interval between background health pings while the editor is believed to be running |
| `handshake_timeout_seconds` | int | `10` | Timeout for the `HealthCheck` call used for project-identity verification, and for the `ShutdownEditor` call issued during a config reload |
| `scenario_timeout_seconds` | int | `1800` | Wall-clock cap applied to `uaip_run_scenario` submissions forwarded through the bridge, matching the route's own 30-minute limit |
| `artifact_timeout_seconds` | int | `60` | Timeout for artifact downloads, tracked independently of command execution time |
| `probe_tcp_timeout_seconds` | float | `1.0` | TCP connect timeout used to check whether the editor's port is listening at all |
| `probe_ping_timeout_seconds` | float | `5.0` | HTTP ping timeout used to check whether a listening editor actually responds |
| `process_exit_wait_seconds` | int | `10` | How long the bridge waits for a spawned editor process to exit before giving up |
| `allow_unverified_attach` | bool | `false` | Opt-in to allow attaching to an existing editor whose `HealthCheck` response lacks `ProjectFilePath` (older plugin versions that predate this field). **Denied by default** — a peer that cannot be identity-verified is refused rather than silently attached. Read only when the bridge starts. Where it is `true`, changing `http_port` can connect the bridge to the editor of another project whose path is a UNC path, so fixing the project path (`allow_reload_project_switch`) does not guarantee which project's editor the bridge talks to on its own |
| `log_level` | string | `"INFO"` | Log verbosity of the bridge — `DEBUG` / `INFO` / `WARNING` / `ERROR`. Env override: `UAIP_LOG_LEVEL` (takes precedence) |
| `enable_scenario` | bool | `false` | When `true`, the bridge launches the editor with `-uaip-enable-scenario`. Env override: `UAIP_ENABLE_SCENARIO=1` |
| `role_name` | string | `""` | Only needed when the editor's `[UAIP.Roles]` defines at least one role. Names the role this bridge authenticates as; the bridge reads the matching token lazily from `Saved/UAIP/Roles/<role_name>.token`, only after a request comes back `401` — never on a fixed schedule. Env override: `UAIP_ROLE_NAME` |
| `role_token` | string | `""` | Supplies the role's Bearer token value directly, bypassing `role_token_file` entirely. Use when the token is provisioned some other way (e.g. injected by a secrets manager). Takes precedence over `role_name`'s file lookup when set. Env override: `UAIP_ROLE_TOKEN`. Leaving both `role_name` and `role_token` empty sends every request exactly as it would be sent with no roles configured at all — see [Safety & Capabilities → Roles](safety.md#roles-layer-15) |
| `inline_artifacts.image` | bool | `false` | Inline PNG artifacts as base64 in MCP responses. **Off by default** to avoid `"Could not process image"` API errors when PNGs accumulate across a long session — use the `Read` tool with the artifact path instead |
| `inline_artifacts.json` | bool | `false` | Inline JSON artifacts as base64 in MCP responses. **Off by default** — the AI reads the body on demand via `UAIP.Core.Artifacts.GetArtifact` instead of receiving it unconditionally on every response |
| `inline_artifacts.text` | bool | `false` | Inline text artifacts as base64 in MCP responses. **Off by default**, same rationale as `inline_artifacts.json` above |

Environment variables (`UAIP_UE_EDITOR_PATH`, `UAIP_UPROJECT_PATH`, `UAIP_HTTP_PORT`, `UAIP_LOG_LEVEL`, `UAIP_ENABLE_SCENARIO`, `UAIP_LAUNCH_ATTENDED`, `UAIP_ATTACH_ONLY`, `UAIP_ROLE_NAME`, `UAIP_ROLE_TOKEN`, and the `UAIP_ALLOW_*` and `UAIP_LOG_TO_FILE` ones named in the tables below) override the corresponding JSON values when set. For a bool setting the words `1`, `true` and `yes` turn it on. `UAIP_EDITOR_EXTRA_ARGS` has no `config.json` key (see [Reloading config at runtime](#reloading-config-at-runtime-uaip_reload_config)). There is one more variable that is not a `config.json` key at all, `UAIP_BRIDGE_SKIP_VERSION_CHECK`: see [Settings read only when the bridge starts](#settings-read-only-when-the-bridge-starts). See `config.json.example` (shipped inside the bridge zip; after install, at `<bridge-root>/config.json.example`) for a fully-commented template.

### Boolean keys accept only `true` and `false`

Every key of type bool in `config.json` — the ones in the table above and in [Settings read only when the bridge starts](#settings-read-only-when-the-bridge-starts) — accepts only the JSON values `true` and `false`. Any other value, a quoted `"false"` or `"true"` included, as well as `0`, `1`, `""`, `null`, an array or an object, makes the configuration unusable. The bridge still starts, but it runs fail-closed: it launches no editor, `uaip_get_editor_status` and `uaip_reload_config` still answer (the former carries the reason in `Config.Error`), and every other tool answers `ConfigValidationError` until the file is fixed and `uaip_reload_config` is called. At runtime, `uaip_reload_config` refuses such a file with `InvalidParams` and keeps the configuration in effect. The message names the key, as a dotted path such as `inline_artifacts.json`, and the type of the value, but not the value. Write `true` or `false` without quotes, or remove the key to use its default.

- The file is checked even when an environment variable overrides the key, so removing the variable later cannot uncover a value the bridge refuses.
- The environment variables keep their own spellings (for example `1`, `true` or `yes`); this rule is about `config.json` only.
- `"inline_artifacts": true` (not an object) is not a bool key: it is still only a warning, and the three keys keep their defaults.
- The installer names such keys when it runs and says that the bridge will not work until they are fixed.

### Settings read only when the bridge starts

These keys are read once, when the bridge starts. Editing `config.json` and calling `uaip_reload_config` does not change them (the reload response says the setting takes effect when the bridge is restarted). To change one, edit `config.json` (or set the environment variable) and reconnect the MCP client. The last six lower the bridge's safety posture when `true`; leave them `false` unless you need them.

| Key | Type | Default | Description |
|---|---|---|---|
| `log_to_file` | bool | `false` | Also writes the bridge's diagnostic log to a file, one per bridge process, under `<project>/Saved/UAIP/BridgeLogs/`. The log includes the start and the result of every editor identity check, so you can see afterwards which check ran and how it was decided. `uaip_get_editor_status` shows the file in use as `Result.Config.LogFile` (`null` when nothing is written to a file). If the file cannot be created, the bridge prints one warning to standard error and keeps running on standard error alone. Role tokens, secrets, session ids and URL queries are never written. About the newest 20 files are kept, and each process writes at most 10 MB. `log_level` applies to the file as well. Env override: `UAIP_LOG_TO_FILE` (`1`) |
| `allow_reload_launch_command` | bool | `false` | Lets `uaip_reload_config` change `editor_path`, the extra launch arguments, `enable_scenario` and `launch_attended`. See [What a reload does not change by default](#what-a-reload-does-not-change-by-default). With `true`, an agent can choose any executable and any launch arguments, so fixing the project path (`allow_reload_project_switch`) does not guarantee anything on its own. Env override: `UAIP_ALLOW_RELOAD_LAUNCH_COMMAND` (`1`) |
| `allow_reload_uaip_ini_override` | bool | `false` | Lets the `EditorExtraArgs` of `uaip_reload_config` carry the engine's `-ini:UAIP:` override, which the reload otherwise refuses. Independent of `allow_reload_launch_command`: it does not let a reload change the extra arguments, that still needs `allow_reload_launch_command`. With `true`, the next editor the bridge launches reads the value from that UAIP ini override, including keys of `[UAIP.SafetyPolicy]`, so it loosens safety. A `UProjectPath` that carries `-ini:UAIP:` also needs `allow_reload_project_switch`, because that path differs from the one in effect. Other refusals such as `-uaip-policy-*` do not change. A reload that goes through this way ends its message with a note. See [What a reload does not change by default](#what-a-reload-does-not-change-by-default). Env override: `UAIP_ALLOW_RELOAD_UAIP_INI_OVERRIDE` (`1`) |
| `allow_reload_engine_command_arguments` | bool | `false` | Lets the `EditorExtraArgs` of `uaip_reload_config` carry arguments that make the engine run something in the next editor: console commands (`-ExecCmds=` and similar), commandlets, Python, console variables, an `-ini:` other than `-ini:UAIP:`, plugin loading, and the external command entrances (message bus, Remote Control, named pipe). Without it such an element is refused with `PolicyViolation`, with the element's position and kind and the name of this key (the argument itself is not shown), and nothing changes. It does not let a reload change the extra arguments at all, that still needs `allow_reload_launch_command`; and it does not lift the refusal of arguments that lift UAIP's own restrictions or read ini settings from another file. A reload that goes through this way ends its message with a note. Env override: `UAIP_ALLOW_RELOAD_ENGINE_COMMAND_ARGUMENTS` (`1`). See [What a reload does not change by default](#what-a-reload-does-not-change-by-default) |
| `allow_reload_bridge_code` | bool | `false` | Accepted and ignored: the bridge is a single executable with no source files to re-read. A set value is reported at startup and in `Result.IgnoredSettings` of `uaip_get_editor_status`; `install` / `repair` remove it from `config.json`. Env override: `UAIP_ALLOW_RELOAD_BRIDGE_CODE` (`1`) |
| `allow_reload_project_switch` | bool | `false` | Lets `uaip_reload_config` change `uproject_path`, through the `UProjectPath` argument or through `config.json`. By default the project path keeps the value the bridge started with, and a reload that would change it is refused with `PolicyViolation` and changes nothing; this holds in guest mode (`attach_only`) too. The project decides which `Config/DefaultUAIP.ini` the editor reads, including `[UAIP.SafetyPolicy]`, so with `true` a reload can switch to the permissions of another project, and it loosens safety. Independent of `allow_reload_launch_command`: setting one does not lift the refusals of the other. The same path in another spelling (letter case, separators, `.` / `..`) counts as the same project and keeps the spelling in effect, whatever this key says; if the path in effect is a UNC or a relative path, only an identical string counts as the same. While an editor the bridge launched is still running, a switch is still refused. If the path that is adopted is a UNC path, the processing that follows can access the network share. A reload that switches projects ends its message with a note. Read only when the bridge starts; the installer warns when it is `true`. See [What a reload does not change by default](#what-a-reload-does-not-change-by-default). Env override: `UAIP_ALLOW_RELOAD_PROJECT_SWITCH` (`1`) |
| `allow_unverified_port_owner` | bool | `false` | On Windows, the bridge checks which process owns the editor's port. When it cannot tell (the query to the OS fails every time, or the owner is not visible), it stops by default and does not send the command; if the editor it launched is the one involved, that editor is left running. With `true`, in that case only, it goes on with the project-identity check alone, as on other platforms, which cannot tell apart another editor that opened the same project. It has no effect when the bridge has confirmed that another process owns the port. Env override: `UAIP_ALLOW_UNVERIFIED_PORT_OWNER` (`1`) |

`role_name` is also read only when the bridge starts. The version compatibility check (the bridge's version against the UAIP plugin's) can be turned off for this process by the environment variable `UAIP_BRIDGE_SKIP_VERSION_CHECK` set to `true` or `1`; there is no `config.json` key for it. `0` and `false` leave the check on, and any other value is ignored (the check still runs, and the name is listed in `IgnoredSettings` of `uaip_get_editor_status`). When skipped, the bridge logs a warning at start and `uaip_get_editor_status` returns `VersionCheckSkipped: true`. It is read once at start and a reload does not change it.

`allow_unverified_attach` is also read only when the bridge starts. It does not apply while the bridge checks an editor it launched itself and still holds; it applies to attaching to an editor that is already running and to adopting an editor that restarted itself.

### Using a `.bat` as `editor_path`

`editor_path` may point to a `.bat` / `.cmd` wrapper instead of `UnrealEditor.exe`. Because a batch file passes its arguments through `cmd.exe`, the bridge adds these protections whenever the extension is anything other than `.exe` (no extension included):

- **Arguments are checked.** If an argument (the extra launch arguments or the project path) contains a character that `cmd.exe` would interpret again — `%` `!` `^` `&` `|` `<` `>` `"` `(` `)` or a line break — the editor is not started. The error starts with `Failed to start editor:`, names which argument is the problem (never its value), and says to remove that character or to point `editor_path` at the editor's executable. `uaip_get_editor_status` shows `STOPPED`, and the same refusal repeats until you fix the setting and restart the bridge.
- **Every argument is passed inside double quotes**, because a `.bat` also splits arguments at `,` `;` and `=`. A project path that contains `=` is refused (fix `uproject_path`; a reload can do that). With a `.exe`, the project path is always quoted as well.
- **The contents of the file are fingerprinted.** The bridge records the contents of the `.bat` when it starts, keeps the file open for as long as it runs so that it cannot be rewritten, renamed or deleted, and compares the contents again right before every launch. If they changed, the editor is not started: the error starts with `Failed to start editor:` and says the file changed after the bridge started, so check the file and restart the bridge. If the file cannot be held open (another program has it open for writing), or could not be read when the bridge started, the editor is not started either.

Limits: a project whose path contains parentheses cannot be launched through a `.bat`, and neither can one whose path contains `=`. **While the bridge is running you cannot edit the `.bat` yourself** — disconnect the MCP client first. Files that the `.bat` itself calls are not checked.

### One `http_port` per project

Two projects that use the same `http_port` (the default is `8765`) can start their editors at almost the same time and compete for the port. The bridge that loses detects it: it sends no command to the editor that holds the port, closes the editor it has just launched (an editor it had already been using is never closed), and refuses with an explanation. `uaip_get_editor_status` then reports `PORT_OCCUPIED` with the reason `LAUNCHED_EDITOR_LOST_PORT`. To avoid the clash altogether, give each project's `config.json` its own `http_port` (and start its editor with the matching `-uaip-http-port`), or close the other editor.

### An editor that keeps running after letting go of the port

If an editor the bridge launched stops answering on its port but its process keeps running (it hangs, or only a `.bat` wrapper is left), the bridge remembers it as still running and **does not launch a second editor for the same project until it has exited**. A new editor is needed only when nothing answers on the port; the call is then refused, and `uaip_get_editor_status` recommends: the editor is still running; if it answers on the port the next call connects to it, otherwise close it by hand, and the call after that launches a new one. If an editor of the same project answers on the port, the bridge still connects to it as usual.

- **The record outlives the bridge.** The remembered editor is written to a record file beside the project lock file: `<project>/Saved/UAIP/mcp_proxy.lock.survivors.json`. It stays across an MCP reconnect (also one that changes `editor_path`), a force-killed bridge, another session's bridge, and a `.bat` wrapper that exited while the editor kept running. If the record file cannot be written, the editor is not launched. Where lock files cannot be used at all, the bridge warns and launches as before, and no record is used, so a second editor is not prevented across bridges.
- **Closing the editor is enough.** Once the remembered editor has exited, the next call launches a new one; nothing needs to be deleted. When the bridge sees that every editor in the record has exited, it removes the record file itself.
- **When the OS cannot tell whether it still runs,** the bridge assumes it does and keeps refusing to launch, and it does not remove the record file. The refusal and `uaip_get_editor_status` then name the record file. After you have made sure that editor is gone, **delete that file yourself**; the running bridge launches again from its next call.
- Helper processes the editor starts (such as `zenserver.exe`) are not recorded. Anyone who can write the record file can block launching with a false record (only launching is blocked).

### Timeout invariants

The bridge validates its timeout settings and reacts differently depending on which invariant is broken:

- `health_poll_interval_seconds` < `unresponsive_timeout_seconds` < `command_timeout_seconds`, and `unresponsive_timeout_seconds` < `http_startup_timeout_seconds`. These four values are treated as one profile — violating any single comparison resets **all four** to their defaults (with a warning in the bridge log) rather than starting with an inconsistent profile.
- `handshake_timeout_seconds` < `command_timeout_seconds`, validated independently — a violation resets only `handshake_timeout_seconds`.
- `TransportTimeouts.HTTP` (the editor's own async command timeout, `120` by default) `<` `command_timeout_seconds` — this one is checked against the **actual value reported by the editor's `HealthCheck` response** right after startup/attach, not against a hardcoded constant. A violation only logs a warning; it does not block startup or reset the value, because the editor process is already live by the time this check runs. Setting `command_timeout_seconds` below the editor's real async timeout means the bridge would give up on a command the editor is still allowed to keep running — see [Connection Methods → Long-running commands](connections.md#long-running-commands-and-the-120-s-async-timeout).

There is no separate `inflight_suppression_max_seconds` key — it is derived as `scenario_timeout_seconds + 60` to avoid racing the scenario route's own timeout at the boundary.

### Reloading config at runtime (`uaip_reload_config`)

Use `uaip_reload_config` to apply config changes **without restarting the MCP client**. The tool reads `config.json` in-place and, when launch parameters differ from the current session, shuts down the running editor and schedules a fresh launch on the next tool call.

```
uaip_reload_config()
→ { "EditorRestartScheduled": true/false, "EditorPath": "...", ... }
```

**Optional arguments** (session-only override; not persisted to `config.json`):

| Argument | Effect |
|---|---|
| `EditorPath` | Switch engine version at runtime without editing `config.json` |
| `UProjectPath` | Point at a different `.uproject` for this session. Accepted only when `allow_reload_project_switch` was `true` when the bridge started; otherwise a different path is refused and only the path already in effect is accepted |
| `EditorExtraArgs` | Extra editor command-line arguments as a string array — e.g. `["-stomp2malloc", "-MallocStomp2MinSize=65", "-MallocStomp2MaxSize=80"]` to hunt a memory corruption |

**By default `EditorPath`, `EditorExtraArgs` and a different `UProjectPath` are refused** and the whole reload changes nothing; `EditorPath` and `EditorExtraArgs` work only when the bridge was started with `allow_reload_launch_command` set to `true`, and a different `UProjectPath` only when it was started with `allow_reload_project_switch` set to `true` (the two are independent). See [What a reload does not change by default](#what-a-reload-does-not-change-by-default).

`EditorExtraArgs` behaves differently from the other two:

- It **replaces** the extra arguments, and `[]` removes them. Omitting it keeps the ones in effect. The initial value comes from the `UAIP_EDITOR_EXTRA_ARGS` environment variable (whitespace-separated, double quotes group a value containing spaces); there is no `config.json` key for it.
- It applies **the next time the bridge launches the editor**, never to an editor that is already running, and changing it alone does not shut the editor down (`EditorRestartScheduled` stays `false`). To apply it now, run `UAIP.Editor.Workspace.ShutdownEditor`; the next tool call launches the editor with the new arguments. A guest-mode (`attach_only`) bridge never launches the editor, so the arguments never apply there.
- The arguments stay in effect until replaced — a relaunch after a crash carries them too. Clear them with `EditorExtraArgs=[]` once they are no longer needed. The response's `Result.EditorExtraArgs` and `uaip_get_editor_status`'s `Result.Config.EditorExtraArgs` both show the list in effect.
- One argument per element, without surrounding quotes: `"-abslog=C:\\My Logs\\Editor.log"`.
- Refused with `InvalidParams`, leaving the configuration unchanged: flags starting with `-uaip-` (the bridge manages the port, MCP mode and the scenario route itself; the SafetyPolicy flags `-uaip-policy-*` and the engine's `-ini:UAIP:` override are refused too, so that a client cannot lift its own restrictions — set those keys in `[UAIP.SafetyPolicy]` of the project's `Config/DefaultUAIP.ini` instead; `-ini:UAIP:` alone is accepted when the bridge was started with `allow_reload_uaip_ini_override` set to `true`), `-unattended` (use `launch_attended` instead), `-nopause` (always passed already), empty elements, and elements containing control characters. The same values in `UAIP_EDITOR_EXTRA_ARGS` make the bridge refuse to start, except `-ini:UAIP:`, which that variable accepts because a person writes it, not an agent.

Typical flow after editing `config.json`:

1. Edit `config.json` (e.g. set `enable_scenario: true`)
2. Call `uaip_reload_config()` — the bridge detects the change and schedules an editor restart
3. The next `uaip_execute` call launches the editor with the new parameters

#### When a reload would have to stop an editor

Five settings only take effect in a freshly launched editor: the editor path, the uproject path, the HTTP port, the scenario flag (`enable_scenario`) and `launch_attended`. When one of them changes, the reload has to stop the running editor so that the next tool call can launch one with the new settings. Whether it may do that depends on who launched the editor.

- **An editor this bridge launched** is asked to shut down (`ShutdownEditor`) and the reload succeeds. If that editor refuses (for example under a read-only safety setting), its answer is returned and nothing is changed. The next tool call launches the editor with the new settings.
- **An editor this bridge did not launch** is never stopped by a reload. This is the editor that `RestartEditor` brings up (the editor starts itself, so the bridge only attached to it), the editor an MCP reconnect attached to, and an editor that answers on the configured port while the bridge is not connected to it. The reload is refused, nothing is changed, and the answer names the steps to take: send `UAIP.Editor.Workspace.ShutdownEditor` with `uaip_execute` **only if you know the editor was started or restarted by an AI operation**, then call `uaip_reload_config` again. Otherwise ask whoever owns the editor to close it, or give up the change. Repeating the reload without those steps gives the same answer. Meanwhile the bridge stays usable and other commands still reach the editor. (`Ownership` in `uaip_get_editor_status`: `OWNED` is an editor this bridge launched, `ATTACHED` is one it attached to.)
- **Nothing answers on the port**: the reload succeeds and stops nothing; the next tool call launches the editor with the new settings.
- **The editor is in the middle of a restart or of a replacement check** (for example right after `RestartEditor`, before any command has confirmed the new editor): the reload is refused. Send any command, wait until it reaches the editor, and reload again.

Changing the HTTP port follows the same rule. Earlier versions could leave the old editor running and launch a second one on the new port; a reload now refuses in that case.

A reload is also refused, with nothing changed, while another tool call is still running or while an editor launch or switch is still finishing in the background. Retry once it has finished. While a reload itself is running, every other tool call (`uaip_get_editor_status` and a second `uaip_reload_config` included) is turned away at once without doing anything; send it again when the reload has finished, which normally takes at most a few tens of seconds. If calls keep being turned away well past that time (about a minute and a half), the message changes to say the reload did not finish: reconnect the MCP session. A reload that you cancel on the AI side may still run to the end inside the bridge and apply the configuration; check `uaip_get_editor_status` (`Result.Config`) to see whether it did.

**Guest mode (`attach_only`)** A guest bridge never launches or stops an editor, so the refusal above does not apply, and the response says `EditorRestartScheduled: false`. If the bridge was connected, the reload drops the connection without stopping the editor: the next command is refused once (the refusal says the editor was not stopped and to retry as is), and the one after that attaches to the editor answering on its port. While the connection is dropped, `uaip_get_editor_status` reports a `RecommendedAction` beginning `PROCEED:` if something answers on the port (the next command checks it and connects; nothing is launched), and the usual `CHECK CONFIGURATION:` if nothing does. If it was not connected, the new settings apply to the editor it attaches to next; if an earlier reload dropped the connection and no command has been sent since, that next command is still refused once. Changing only `EditorExtraArgs` in guest mode is answered with a note that the arguments are not used. Earlier versions wrongly answered that the editor would relaunch on the next tool call (`EditorRestartScheduled: true`). Only the "restart or replacement check in progress" and "another call running" refusals apply there.

**Switching `attach_only` in the same reload** If the reload changes only `attach_only` (no setting that needs a new editor), it stops no editor and the next tool call is not refused; the answer says whether the bridge will launch the editor from now on or no longer will (`EditorRestartScheduled: false`). If the same reload also changes a setting that needs a new editor, whether it is refused is decided under the mode in effect before it, and an answer that goes through describes the next tool call under the new mode. Turning guest mode off: the next tool call launches an editor with the new settings (`EditorRestartScheduled: true`); the reload itself stopped nothing, so close an editor that is still answering on the port first. If you do not, the next tool call waits for the port to free up and is then refused with "The config reload did not ask any editor to exit ... Close the editor holding the port, then retry." Turning guest mode on: the bridge no longer launches the editor (`EditorRestartScheduled: false`); the next tool call is refused once (the editor was not stopped; retry as is), and the one after that attaches to the editor answering on the port.

#### What a reload does not change by default

A reload only changes settings the AI cannot use to run something new:

- **The launch command is fixed when the bridge starts.** `editor_path`, the extra launch arguments (`EditorExtraArgs`), `enable_scenario` and `launch_attended` keep the values the bridge started with. Passing one of them to `uaip_reload_config`, or editing it in `config.json` and then reloading, makes the whole reload fail with `PolicyViolation`: nothing changes and no editor is restarted or stopped. Passing the same value again is not refused. If `config.json` was edited, the answer lists the changed items with their new values and tells you that reconnecting the MCP client would launch the editor with those values, so check them first; a reload that goes through still returns the same note as a warning while `config.json` differs. This also means switching the engine version with `uaip_reload_config(EditorPath=...)` no longer works unless `allow_reload_launch_command` is `true`.
- **The bridge's own executable is not swapped.** The bridge keeps running the executable it started from. The bridge records the path and hash of its executable at start. If the executable has been replaced since (for example by `repair`), `uaip_reload_config` and `uaip_get_editor_status` say so; reconnect the MCP client to run the new executable.
- **The project path is fixed when the bridge starts.** `uproject_path` keeps the value the bridge started with. Passing a different `UProjectPath` to `uaip_reload_config`, or editing `uproject_path` in `config.json` and then reloading, makes the whole reload fail with `PolicyViolation`: nothing changes. This holds in guest mode (`attach_only`) too, and whatever the reload does to `attach_only`. The project decides which `Config/DefaultUAIP.ini` the editor reads, so switching it would let an agent borrow the permissions of another project. Passing the same path again is not refused, including another spelling of it (letter case, separators, `.` / `..`); the spelling in effect is kept and no editor is stopped (for a UNC or relative path in effect, only an identical string counts as the same). If `config.json` was edited, the answer lists the changed items and tells you that reconnecting the MCP client would start the bridge with those values, so check them first; a reload that goes through returns the same note as a warning while `config.json` differs. To switch projects, edit `uproject_path` in `config.json` (or `UAIP_UPROJECT_PATH`) and reconnect the MCP client, or start the bridge with `allow_reload_project_switch` set to `true`. With it, a switch goes through when no editor the bridge launched is running, and the answer ends with a note that the next editor reads the new project's `Config/DefaultUAIP.ini`; the auth-token, endpoint-descriptor and role-token files are then read under the new project. `allow_reload_launch_command` does not lift this refusal, and `allow_reload_project_switch` does not lift the one above. Where `allow_reload_launch_command` is `true`, an agent can choose any executable and launch arguments, so fixing the project path does not guarantee anything on its own.
- **Still reloadable:** `http_port`, and everything else that does not change the launch command or the project path. While an editor the bridge launched is still running, a reload that switches the project (possible only with `allow_reload_project_switch`) is refused with nothing changed: close that editor (`ShutdownEditor`, or by hand) and reload again.

- **The `-ini:UAIP:` override is refused in `EditorExtraArgs`.** Even where `allow_reload_launch_command` lets a reload change the extra arguments, an element that targets the UAIP ini through `-ini:` is refused, because it could replace `[UAIP.SafetyPolicy]` for the next editor launch. Set `allow_reload_uaip_ini_override` to `true` before the bridge starts to accept it; `allow_reload_launch_command` is still needed to change the arguments at all. The environment variable `UAIP_EDITOR_EXTRA_ARGS` is not affected, since a person writes it. A `UProjectPath` that carries `-ini:UAIP:` needs `allow_reload_project_switch` as well as `allow_reload_uaip_ini_override`, because the path differs from the one in effect; with only `allow_reload_project_switch` it is still refused with `InvalidParams`.

- **⚠️ Arguments that make the engine run something are refused in `EditorExtraArgs`.** Even where `allow_reload_launch_command` lets a reload change the extra arguments, an element that is new (not already in the arguments in effect) and carries a console command, a commandlet, Python, a console variable, an `-ini:` other than `-ini:UAIP:`, plugin loading, or an external command entrance (message bus, Remote Control, named pipe) is refused with `PolicyViolation` unless the bridge was started with `allow_reload_engine_command_arguments` set to `true`. The answer lists every element that was hit, with its position and kind, and names the setting; the argument is never shown. Nothing is changed and no editor is restarted.
- **⚠️ Reading ini settings from another file is refused for every new element.** A switch whose name ends in `INI=` (for example `DEFENGINEINI=`, `ENGINEINI=`, `-cvarsini=`, or `-Foo=Mini=1`, which also counts when it sits inside another value) is refused with `PolicyViolation`, and neither `allow_reload_engine_command_arguments` nor `allow_reload_launch_command` lifts it. Put those settings in the project's Config instead. Where `allow_reload_launch_command` is `false`, the change of arguments itself is refused with `PolicyViolation` first, as before. A single reload that hits both kinds gets one `PolicyViolation` that lists every element. The `-uaip-...`, `-ini:UAIP:` and file-reading arguments that were already refused keep returning `InvalidParams`.
- **Only new elements are judged.** An element that is already in the arguments in effect (also one a person put there through `UAIP_EDITOR_EXTRA_ARGS`) is passed through as before, counted per occurrence: if the arguments in effect hold it once, passing it twice makes the second one new. The exception is a double quote: when any element holds an odd number of `"`, and the list is not identical to the one in effect, every element is judged, because a quote can change how the engine reads the elements around it.
- **An element you removed does not come back for free.** `EditorExtraArgs` replaces the whole list, so an element dropped by one reload counts as new when a later reload passes it again, and is refused as above. Getting it back needs `allow_reload_engine_command_arguments`.
- **⚠️ A new project path is checked too.** With `allow_reload_project_switch`, a `UProjectPath` that holds a double quote is refused with `InvalidParams`. One that has a `-` or `/` right after any whitespace (full-width spaces included, because the engine reads what follows the whitespace as a flag), or that has a word after the first one ending in `Commandlet`, is refused with `PolicyViolation`; the path is not shown. This is deliberately wide: `D:\My Projects\-Game\X.uproject` is refused as well. A path that is identical to the one in effect is never refused, and a word that only resembles an argument name (`D:\Projects\CommandletSamples\X.uproject`) passes.

To get the old behaviour back, set `allow_reload_launch_command` and/or `allow_reload_project_switch` to `true` in `config.json` (or set the environment variable) **before** the bridge starts. They lower the bridge's safety posture, and they cannot be switched by a reload.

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
