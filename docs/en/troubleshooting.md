**[日本語](../ja/troubleshooting.md)** | [Back to README](../../README.md)

# Troubleshooting

When something fails, the response includes an `ErrorCode` and `ErrorMessage`. This page maps those codes to fixes, and lists the most common environmental issues.

> Symbols used on this page: **🆓** = available in the demo binary / **🧩** = requires an optional plugin (same legend as [Commands Reference](commands.md#symbols)).

---

## Error code reference

| ErrorCode | What it means | Likely fix |
|---|---|---|
| `CommandNotFound` | The fully-qualified command name isn't registered | Verify spelling with `uaip_list_commands(ProviderPrefix="UAIP.Core")`. For an optional-plugin command (marked 🧩), `ErrorMessage` names the integration and what to do — usually enable the plugin and restart the editor; `UAIP.Core.ListIntegrations` shows every integration's state at once |
| `CapabilityNotAvailable` | The session lacks the required capability | Read the missing capability name from `ErrorMessage`, add it to `[UAIP.SafetyPolicy] +AllowedCapabilities=<name>` in `Config/DefaultUAIP.ini`, then restart or call `UAIP.Core.ReloadCapabilities` |
| `PolicyViolation` | Three distinct causes: (a) a SafetyPolicy gate or missing route opt-in rejected the call, (b) the command's `IsAvailable()` is `false` because a deny-by-default SafetyPolicy flag is off (`UnavailableDetail: SafetyPolicyDisabled`), or (c) `IsAvailable()` is `false` with no more specific detail reported (`UnavailableDetail: Unspecified`, rare) | `"is denied by SafetyPolicy"` → an ini flag is off; `"is not enabled"` → a CLI opt-in flag (`-uaip-enable-scenario`, `-uaip-http-enable`, etc.) is missing at launch. For (b), the flag named in `ErrorMessage` needs to be turned on in `Config/DefaultUAIP.ini`, then restart or call `UAIP.Core.ReloadCapabilities`. For (c), call `UAIP.Core.DescribeCommand` and retry |
| `AbilityUnavailable` | The command's `IsAvailable()` is `false` for an environment- or build-related reason: a required optional module or plugin isn't loaded, the process wasn't built with a required configuration, the running engine version doesn't support the command, or there is no implementation path to reach it at all | Call `uaip_describe_command(CommandName="...")` and read `UnavailableDetail` (`ExecutionEnvironment` / `OptionalPluginDisabled` / `BuildConfiguration` / `EngineVersion` / `EngineApiNotExported` / `DelegationTargetMissing`) — the last two mean no configuration change helps; look for a Toolset bridge or native alternative instead. See [API Reference → Command availability fields](api.md#65-command-availability-fields) |
| `InvalidParams` | Wrong / missing parameters, or (in a scenario) a `${...}` template reference that couldn't be resolved | Re-fetch the schema with `{"Command": "UAIP.Core.DescribeCommand", "Params": {"Name": "<command name>"}}` over HTTP / WebSocket / CLI, or `uaip_describe_command(CommandName="<command name>")` over MCP (the argument is `Name` in the first form and `CommandName` in the second). The `ErrorMessage` of a missing or invalid parameter usually already points at `UAIP.Core.DescribeCommand` and its `ParameterSchema`. For template failures, see [Scenario Execution → Template resolution failures](scenario.md#template-resolution-failures) — this is **not** retried by `RetryCount` |
| `NotFound` | Target asset / actor / object doesn't exist | Verify the path or name; `SearchAssets` or `ListLevelActors` to confirm |
| `ExecutionFailed` | Runtime failure inside the command | Read `ErrorMessage` for details. In scenarios, set `RetryCount` on the step |
| `NotAllowed` | Forbidden path (`/Engine/`) or forbidden timing (editor edits during PIE) | Pick a different target path, or wait until PIE has stopped |
| `Timeout` | Wall-clock cap exceeded | Increase `TimeoutSeconds` on the scenario step, or split the scenario |
| `TooManyRequests` | Concurrency limit (1 scenario at a time) | Wait for the previous submission to complete |
| `InternalError` | Process-fault level | Try `UAIP.Workspace.RestartEditor` first; if it persists, capture the crash log under `Saved/Crashes/` and file an issue |

---

## Common situations

### "The editor won't start when I run a command"

The MCP Bridge launches the editor on the first call. If it doesn't come up:

1. Check the bridge config: `Plugins/UAIPMCPBridge/config.json` — `editor_path` and `uproject_path` must be absolute and correct (`install` fills `editor_path` from the project's `EngineAssociation` when it finds the engine; if it printed that it found none, set it yourself). Or, more commonly, the MCP client `env` block (`UAIP_UE_EDITOR_PATH` / `UAIP_UPROJECT_PATH`) which takes precedence.
2. Try launching the editor manually with the same `uproject` to confirm UE itself opens. If it doesn't, that's an engine issue, not UAIP.
3. Run `uaip-mcp-bridge.exe version` from the deploy target. If it does not start, see [The bridge executable does not start](#the-bridge-executable-does-not-start-windows-blocked-it) below.
4. If you see "Editor restart limit exceeded", you hit the 3-restarts-per-60-s guard. Wait 60 s and retry.

### "The first call times out, but subsequent calls work"

Initial editor startup can take 30–90 s (shader recompile, plugin load). The default MCP timeout for the first call is generous, but very heavy projects can still exceed it. Either pre-warm by launching the editor yourself before the first AI call, or retry — the bridge keeps the editor alive after a timeout.

### "My screenshot is a black frame"

Most often:
- The capture target window isn't focused. Run `FocusEditorTab` first for tab-based captures.
- The editor was launched with `-nullrhi` or `-RenderOffscreen`. Capture commands need a real RHI.
- For PIE captures (`CaptureViewportImage`), PIE isn't actually running. Confirm with `DumpEditorState`.

### "I asked for an asset edit and got `PolicyViolation: Capability '...' is denied by SafetyPolicy`"

The capability is listed in `[UAIP.SafetyPolicy] DeniedCapabilities=...`, which has deny-wins precedence over `AllowedCapabilities`. Remove it from `DeniedCapabilities` and restart the editor.

### "Scenarios always reject with `PolicyViolation: Scenario execution is not enabled in this environment`"

The scenario route is **off by default** for safety. Re-launch the editor with `-uaip-enable-scenario`, or — when starting through the MCP Bridge — add `"enable_scenario": true` to `Plugins/UAIPMCPBridge/config.json` and restart the bridge.

### "Capture / dump returns `ExecutionFailed`, no obvious reason"

Check `Saved/UAIP/<session>/Logs/` for the latest log lines from the command — they usually contain the exact UE-side failure. Common causes:

- Demo capture: watermark composition failed (corrupt font cache, blocked `Saved/UAIP/`); the command fails-closed.
- Slate tree dump: the root widget path filter didn't match anything. Try without `RootWidgetPath`.
- World dump during async load: world isn't ready. Wait for `LoadMap` to complete via the scenario flow.

### "I can't tell whether the AI's edit actually changed the file"

UAIP edits do call `MarkPackageDirty` (or the equivalent), but the file on disk only changes when you save. Either:

- Add a final `UAIP.Editor.Workspace.SaveAllPackages` step to the scenario.
- Inspect with `git status` after the operation (if your project is under version control).
- Use `DumpEditorState` — its `OpenAssets` field includes dirty flags.

### "Live Coding rebuild is blocked"

When Live Coding is mid-build and the editor refuses other commands, ask the AI to call `UAIP.Workspace.GetLiveCodingStatus` first; if a build is in progress, wait. Forcing other operations during a Live Coding build leads to undefined behavior. If you need to shut down for a full rebuild, prefer `UAIP.Workspace.ShutdownEditor` over `taskkill` — `taskkill` still terminates every UE editor instance on the host (including other projects), so it remains best avoided for that reason. It no longer leaves `mcp_proxy.lock` behind, though: the bridge notices the editor disappeared from the port and releases the lock on its own (unless it is mid a self-requested restart), and even if the bridge process itself were force-terminated, the OS releases the lock the instant that process ends. There is nothing to clean up by hand.

### "I got `CommandNotFound` for a command listed in the docs"

Most likely:
- The command's optional plugin (see the 🧩 marker in [Commands Reference](commands.md)) is disabled. On an editor build you no longer need to add it to `.uproject` or rebuild — just enable the plugin and restart the editor. `ErrorMessage` names the plugin to enable, and `UAIP.Core.ListIntegrations` reports every optional integration's state (`Loaded` / `PluginDisabled` / `PluginNotInstalled` / …) in one call.
- The plugin genuinely isn't part of this engine version at all (`ErrorMessage` says so) — **do not tell the user to enable it and restart, that fixes nothing**; the fix is a UAIP build for an engine version that includes the plugin (or, for a source build, adding the plugin to that engine and rebuilding).
- You're on the demo and the command requires Pro (no 🆓 marker).
- The Toolset bridge command (e.g., `Toolset.Editor.UMG.GetWidgets`) requires UE 5.8+ and the matching Toolset plugin.

Confirm with `uaip_describe_command(CommandName="...")` — `Available: false` tells you which prerequisite is missing. A command that isn't registered at all (rather than `Available: false`) belongs to an optional integration that hasn't loaded; call `UAIP.Core.ListIntegrations` to see why.

### "On UE 5.7, the editor crashed after I deleted a duplicated Groom, Geometry Collection or Cloth asset"

This is a UE 5.7 engine defect, fixed in UE 5.8. An asset that embeds a Dataflow instance — a Groom, Geometry Collection, Chaos Cloth asset or Dataflow attachment — leaves a property-change listener registered when it is duplicated. Once the duplicate is deleted or unloaded, the next property change anywhere in the editor crashes inside `FDataflowInstance::OnOwnerPostEditChangeProperty`, often in an unrelated editor (recompiling a material, for example).

- Duplicates made through UAIP (`DuplicateAsset`, `CopyAsset`, `BakeGroomRBFDeformation`) are not affected: UAIP removes the listener right after duplicating.
- Duplicates made with the engine's own tools (the Content Browser's Duplicate, and so on) still are. After duplicating such an asset, save it and restart the editor before deleting or unloading the duplicate: an asset loaded fresh in a new editor session does not carry the listener.
- UE 5.8 is not affected.

### "Building my C++ project prints many `does not list plugin ... as a dependency` warnings for UnrealAIIntegrationPlatform"

These warnings are harmless. They look like this:

```
Warning: Plugin 'UnrealAIIntegrationPlatform' does not list plugin 'StateTree' as a dependency, but module 'UAIPRuntimeStateTree' depends on module 'StateTreeModule'.
```

UAIP integrates with many engine plugins optionally. Its source descriptor lists each of them as a disabled, optional dependency, so that UAIP never turns those plugins on in your project; an integration is loaded only when you enable its plugin yourself. When the plugin is packaged for distribution, the engine rewrites the descriptor and drops the "optional" mark from every dependency that is disabled. UnrealBuildTool then reports each module dependency on those plugins.

- The build still succeeds. Which plugins are enabled, and what is loaded or linked, does not change. You do not need to enable the plugins named in the warnings.
- They appear for editor targets (around a hundred lines) and, for a few runtime modules, for game targets. On UE 5.8 the same warnings are printed again on every build, incremental builds included.
- Do not edit UAIP's `.uplugin` to mark those dependencies `"Enabled": true` to silence the warnings: that forces every one of those plugins on in your project.

### "No response at all while the editor is showing a dialog"

Commands run inside the editor's ticker callback, and a modal dialog stops the game thread with that ticker on it. **Nothing is answered for as long as the dialog is up.** The dialog is sometimes behind another window, so from the AI's side this looks like a frozen editor.

Look at the editor and close the dialog; responses resume.

There is a feature that softens this (`[UAIP.CommandPump]`). With it enabled, commands that only read state — `HealthCheck` and the like — are answered while the dialog is up, and commands that change the editor wait their turn instead of failing, running once the dialog closes. **It is off by default**; see the [configuration reference](config.md).

A progress bar (slow task) is different: nothing is answered there even with the feature on. Cutting into an operation that is halfway through would corrupt state, so that case is refused on purpose.

### "MCP appears stuck — should I kill the editor?"

**No, don't `taskkill` the editor**, and don't assume it needs restarting just because a call didn't come back. `taskkill` still terminates every UE editor instance on the host (including other projects), so it remains a bad idea for that reason alone — but it no longer leaves `mcp_proxy.lock` behind. The bridge notices the editor disappeared from the port and releases the lock itself (unless it is mid a self-requested restart), so a stale lock is not something you need to clean up by hand anymore. The right sequence:

1. **Call `uaip_get_editor_status()` first** — it probes the connection without triggering auto-launch and returns `State` + `RecommendedAction`. See [Connection Methods → Check editor status](connections.md#check-editor-status-uaip_get_editor_status).
2. If `State` is `UNRESPONSIVE` (port open, game thread not answering), `RecommendedAction` starts with `WAIT:` — **do not restart or kill anything.** A long-running command (see [Long-running commands and the 120 s async timeout](connections.md#long-running-commands-and-the-120-s-async-timeout)) is most likely still executing. Re-check periodically instead.
3. Only when `RecommendedAction` actually suggests recovering — e.g. `State` is `CRASHED` (`RETRY:`) or `PORT_OCCUPIED` (`CHECK CONFIGURATION:`) — act on it: `uaip_execute(CommandName="UAIP.Editor.Workspace.RestartEditor")` handles a clean restart for you.
4. If MCP itself is unresponsive (not just the editor), restart only the bridge process; the editor can stay running.
5. Only as an absolute last resort, manually `Stop-Process` the specific editor PID after closing the AI client — and only after `uaip_get_editor_status` has ruled out `UNRESPONSIVE`.

### The bridge executable does not start (Windows blocked it)

`uaip-mcp-bridge.exe` is **not code-signed**, so Windows can refuse or warn about it. Symptoms: the AI client reports that the MCP server failed to start, SmartScreen asks for confirmation, or `install` / `repair` stops at its self-check (exit code 5) and prints the same guidance.

| Cause | What to do |
|---|---|
| **Mark of the Web** — a file downloaded in a browser carries a "downloaded from the internet" mark, and extracting the zip passes it on to the executable | First verify the download (see [Verify the download](connections.md#verify-the-download): the sha256 on the release page and `gh attestation verify`). Then open the zip's file properties and choose **Unblock** before extracting, or run `Unblock-File -LiteralPath "<path>\uaip-mcp-bridge.exe"`. The bridge never removes the mark itself |
| **Smart App Control** — on a PC where it is on, an executable that is not signed or not known to Microsoft can be refused outright. It cannot be turned off for one file | Either build the executable yourself from the tagged source (`cargo build --release --locked`; a file you built carries no download mark), or turn Smart App Control off in Windows Security > App & browser control > Smart App Control settings. Turning it off cannot be undone without reinstalling Windows, so decide this yourself. "Evaluation" mode may switch itself on later |
| **sha256 or attestation does not match** | Do not run the file. Download it again from the release page; if it still does not match, report it |

### `install` / `repair` stopped with an exit code

Nothing is changed unless the report says so. The reason is printed above the exit.

| Exit | Meaning | Fix |
|---|---|---|
| 0 | Success (also a `--dry-run` that only showed the plan) | — |
| 1 | Unexpected failure | Read the message; report it if it is not clear |
| 2 | A missing argument or precondition: no `.uproject` (or several), no UAIP plugin found (or several in one layer), no deploy target to `repair`, an unsafe target (a link, overlapping the plugin, `Plugins` or project folder, or not a bridge), or a folder that cannot be written | Pass `--project` / `--dest`. For a link target, remove only the link. For a folder that cannot be written (an engine under `Program Files`), run as administrator or pass a writable `--dest` |
| 3 | No confirmation: the input is not a terminal and `--yes` was not given, or you answered N | Run it in a terminal, or pass `--yes` |
| 4 | A bridge is running from the deploy target, or a process that might be one cannot be inspected (its PID is shown) | Close the AI client (and anything the message names), then run it again |
| 5 | Failed midway: the executable could not be placed or did not start (the old one is restored), or the clean-up stopped partway | Read the list of what was removed and what remains. If the executable did not start, see the section above |

See [Connection Methods → MCP Bridge](connections.md#mcp-bridge) for the options.

---

## Performance & resource usage

### "Artifacts are eating disk space"

`Saved/UAIP/` grows over time. Manual cleanup is fine — artifacts are not referenced after a session ends. For per-session bounded retention, end sessions explicitly with `UAIP.Core.EndSession`.

### "Editor memory usage is climbing across many commands"

Long-lived AI sessions can accumulate widget observation registrations, cached Slate trees, etc. Call `UAIP.Core.EndSession` periodically to GC artifacts and release widget refs. Combine with a fresh `SessionId` per major task.

### "Commands are slow"

Most "slow" cases are real editor cost (shader compile, asset load, PIE startup). Check with `uaip_describe_command` — read-only commands are usually <100 ms; capture commands depend on frame budget; PIE start can take seconds.

---

## Still stuck?

1. Capture the relevant `ErrorCode` + `ErrorMessage`.
2. Look at `Saved/UAIP/<session>/Logs/` for the corresponding command log.
3. Confirm UE version, plugin version (`UAIP.Core.GetSystemInfo`), demo / Pro.
4. File an [issue](../../issues) with the above details. Attach an `Saved/Crashes/` dump if the editor crashed.
