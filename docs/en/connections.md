**[日本語](../ja/connections.md)** | [Back to README](../../README.md)

# Connection Methods

UAIP supports four transport options. Choose the one that fits your integration scenario.

| Transport | Port (Editor) | Port (Packaged) | Best for |
|---|---|---|---|
| **MCP Bridge** | — | — | AI clients (Claude Code, Cursor, Windsurf, Copilot) |
| **HTTP API** | 8765 | 8767 | Custom integrations, REST clients, CI/CD pipelines |
| **WebSocket** | 8766 | 8768 | Real-time streaming, persistent connections |
| **CLI** | — | — | One-shot automation, shell scripts |

> **Demo limitation**: the demo binary supports the **MCP transport only**. HTTP, WebSocket, and CLI require the Pro version.

> **Using Claude Code and don't want to set up an MCP server?** The [Claude Code Plugin](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-AgentPlugins/blob/main/docs/en/claude-code-plugin.md) is a separate, MCP-free way to reach UAIP from Claude Code: it talks the HTTP API below directly, through a small number of pre-approved scripts. It's an alternative to the MCP Bridge section that follows, not something you run alongside it for the same editor session.

---

## Transport comparison

```mermaid
flowchart LR
    AI["AI client<br/>Claude / Cursor / …"] -->|stdio| MCP[MCP Bridge]
    MCP -->|"HTTP /mcp"| Ed[(UE Editor)]
    Tool[CI / scripts] -->|"HTTP POST"| Ed
    WSC[WebSocket client] -->|"WS frames"| Ed
    Shell[Shell / batch] -->|"-uaip-request / stdin-stream"| Ed
    Ed -->|writes| Artifacts[(Saved/UAIP/&lt;Session&gt;)]

    style MCP fill:#dfe
    style Ed fill:#eef
```

All four transports terminate at the same dispatch core inside the editor (see [Architecture](architecture.md)) so capability + policy semantics are identical regardless of which transport you use.

---

## MCP Bridge

The MCP Bridge is the recommended transport for AI client integration. It is a single Windows executable (`uaip-mcp-bridge.exe`) that sits between the AI client and the UE Editor, translating MCP tool calls into UAIP HTTP requests internally. The AI client ↔ Bridge link is MCP over stdio; the Bridge ↔ UE Editor link is loopback HTTP. No Python or other runtime is needed.

If you only want the shortest path to a working setup, see [Quickstart](quickstart.md).

> The MCP Bridge is distributed **separately from the plugin**, as a zip on the bridge's own release page (the address is announced with the 2.0.0 release). Per Fab packaging rules, it is not bundled with the plugin itself. A single zip works for every supported UE version. The zip holds the executable, `compatibility.json`, `config.json.example`, `LICENSE`, `THIRD-PARTY-LICENSES.html` and `README.txt`.

> **Since UAIP 1.2.0**: the bridge verifies the editor's identity — via [instance proof](security.md#instance-proof) — before attaching a role token's credential to a request, on the first request of a new connection and again after any reconnect, restart, or config reload. This needs no setup of its own, but it does mean `uproject_path` (already unconditionally required in `config.json`, see [Configuration](config.md#mcp-bridge-configjson)) is also what the bridge reads the per-launch secret file under; a role configured with `role_token` / `role_name` genuinely needs it correct, not just present.

### Prerequisites

- The UAIP plugin is placed under your project's `Plugins` folder (or the engine's `Engine/Plugins` folder). `install` finds it by the file `UnrealAIIntegrationPlatform.uplugin`, so the name of the folder that contains it does not matter
- The **UnrealAIIntegrationPlatform** plugin is enabled in the UE project
- One of the supported AI clients (Claude Code, Codex CLI, Claude Desktop, Cursor, Windsurf, GitHub Copilot)

### Step 1 — Download and verify the Bridge zip

Download the bridge zip from the bridge's release page and check it before you extract it.

#### Verify the download

- **sha256**: the release page publishes the sha256 of the zip next to the zip. Compare it with `Get-FileHash <archive>.zip -Algorithm SHA256`.
- **Attestation**: the zip carries a GitHub artifact attestation that ties it to the workflow run that built it. With the GitHub CLI:

  ```powershell
  gh attestation verify <archive>.zip --repo <owner>/<bridge-repository>
  ```

  The repository name is on the release page.
- **Mark of the Web**: a file downloaded in a browser carries a "downloaded from the internet" mark, and extracting the zip passes the mark on to the executable. After you have verified the sha256 and the attestation, open the zip's file properties and choose **Unblock** before extracting, or run `Unblock-File` on the executable.
- **Smart App Control**: the executable is **not code-signed**, so Windows Smart App Control may refuse to start it. Smart App Control cannot be turned off for one file: it is on or off for the whole PC. If it blocks the bridge, either build the executable yourself from the tagged source with `cargo build --release --locked` (a file you built is not marked as downloaded), or turn Smart App Control off in Windows Security > App & browser control > Smart App Control settings. Turning it off cannot be undone without reinstalling Windows, so decide this yourself. `install` and `repair` print this guidance when they see the mark or Smart App Control; they never remove the mark for you. See also [Troubleshooting](troubleshooting.md#the-bridge-executable-does-not-start-windows-blocked-it).

Extract the zip anywhere outside your project's and engine's `Plugins` folders (for example `Downloads`). The extracted folder is only the source of the `install` command, not the final location.

### Step 2 — Run `install`

From the extracted folder:

```powershell
.\uaip-mcp-bridge.exe install --project "F:\MyProjects\MyGame\MyGame.uproject"
```

`install` copies `uaip-mcp-bridge.exe` and `compatibility.json` into the deploy target, creates `config.json` (an existing `config.json` is merged and your values are kept), and prints an MCP client registration snippet. It prints a plan first and asks `y/N` when something would be replaced or removed.

| Option | Meaning |
|---|---|
| `--project <.uproject>` | The project to install for. Without it, `install` walks up from the current directory to the first `.uproject` (it stops if one folder holds several). With neither, it asks you to pass `--project` |
| `--dest <folder>` | The deploy target. The default is `UAIPMCPBridge/` next to the UAIP plugin folder: `<Project>/Plugins/UAIPMCPBridge/` for a UAIP in the project, `Engine/Plugins/Marketplace/UAIPMCPBridge/` for a UAIP in the engine |
| `--dry-run` | Show the plan only. Nothing is changed |
| `--yes` | Skip the confirmation (needed when the input is not a terminal, such as in a script) |

`install` stops and asks for `--dest` when no UAIP plugin is found, or when more than one is found in the same layer. It also stops, without deleting anything, when the target is a link (junction or symbolic link), overlaps the plugin, `Plugins` or project folder, or does not look like a bridge install. If the target cannot be written (an engine under `Program Files`, for example), run it as administrator or pass a writable `--dest`; it never raises its own privileges.

An engine-wide install shares the deploy target and `config.json` across every project. The registration snippet therefore always carries `UAIP_UPROJECT_PATH` in `env` so each registration names its own project.

##### How `install` finds the editor

`install` reads `EngineAssociation` from the `.uproject` and looks for that engine's editor. It does not scan drives.

- A version such as `5.9`: the `InstalledDirectory` under `SOFTWARE\EpicGames\Unreal Engine\<version>` in `HKEY_LOCAL_MACHINE`, then in `HKEY_CURRENT_USER`; if neither exists, `Epic Games\UE_<version>` under Program Files.
- A source build (a `{GUID}`): the entry under `SOFTWARE\Epic Games\Unreal Engine\Builds`.
- A candidate is used only when `Engine\Binaries\Win64\UnrealEditor.exe` exists in it.

When it finds the editor, `install` writes the path to `editor_path` in `config.json` only if the key is missing, `null` or an empty string. A value you set is never changed (`repair` also fills an empty `editor_path`). When it finds nothing, `install` still succeeds and prints that you should set `editor_path` in `config.json`, or the `UAIP_UE_EDITOR_PATH` environment variable, to the full path of `UnrealEditor.exe`. `--dry-run` shows the detection in its plan. The environment variable overrides `config.json`. There is no `-EnginePath` option; edit `config.json` to point at another engine.

What `install` does, in order (a new executable is placed before the old files are cleaned up, so a working bridge remains wherever it fails):

| Step | Action |
|---|---|
| 1 | Refuse, changing nothing, if a bridge is running from the deploy target (it prints the PID and asks you to close the AI client first). A process that cannot be inspected also stops it |
| 2 | Place the new executable (the old one is renamed aside, and restored on failure) |
| 3 | Start the placed executable with `version` as a self-check |
| 4 | Create or merge `config.json`; a broken one (0 bytes, not valid JSON, over 1 MiB) is moved to `config.json.broken.<time>` and recreated. If `editor_path` is missing, `null` or an empty string, it is filled with the editor that [the detection below](#how-install-finds-the-editor) found (a value you already set is never changed) |
| 5 | Remove the files of a 1.x bridge (`thin_proxy.py`, `.venv`, the old installer and so on). Only files known from the 1.x packages are removed, after the plan is shown; other files are left |
| 6 | Print guidance about the old `~/.claude/uaip/guides/` copies (see [Migrating from the 1.x bridge](#migrating-from-the-1x-bridge)) |
| 7 | Print guidance about the Mark of the Web and Smart App Control, if either applies |

#### Update or repair

`repair` runs against an existing deploy target; if there is none it tells you to use `install`. To move to a newer release, extract the new zip and run its executable:

```powershell
.\uaip-mcp-bridge.exe repair --project "F:\MyProjects\MyGame\MyGame.uproject"
```

Close the AI client first: while a bridge is running from the target, `repair` stops and names the process. Run from the deployed executable itself, `repair` skips replacing the executable and only repairs `config.json` and cleans up. `version` shows the executable's version, its build commit, the embedded `compatibility.json`, and any difference from the deployed copy:

```powershell
.\uaip-mcp-bridge.exe version
```

Exit codes of `install`, `repair` and `version`:

| Code | Meaning |
|---|---|
| `0` | Success (including a `--dry-run` that only showed the plan) |
| `1` | Unexpected failure |
| `2` | A missing argument or precondition: no `.uproject`, several, no UAIP plugin, no deploy target to repair, an unsafe target, or a folder that cannot be written |
| `3` | No confirmation: the input is not a terminal and `--yes` was not given, or you answered N |
| `4` | A bridge is running, or a process that might be one cannot be ruled out |
| `5` | Failed midway: the executable could not be placed or did not start (the old one is restored), or the clean-up stopped partway. The report lists what was removed and what remains |

#### Migrating from the 1.x bridge

`install` / `repair` replace a 1.x deployment in place: the 1.x files are removed after the new executable is in place and has started. Then:

1. Update your MCP client registration. The 1.x snippet (a Python in `command` and a script path in `args`) no longer works; use the snippet `install` printed (Step 4). `args` is gone. `UAIP_UE_EDITOR_PATH` in `env` is no longer needed once `editor_path` is in `config.json` (`install` fills it when it can find the engine); if you keep it, it takes precedence.
2. The AI usage guides are no longer deployed. They ship inside the plugin and the bridge serves them through the `uaip_read_guide` tool. Existing copies such as `~/.claude/uaip/guides/` are not deleted (you may have edited them), but nothing updates them any more. If your AI instructions (`CLAUDE.md` or similar) point at those files, change them to say: read a guide with `uaip_read_guide`.
3. `check-guides` is gone, and the shell installers (`install.ps1`, `install.sh`, `install.cmd`) are not shipped.
4. `allow_reload_bridge_code` is accepted and ignored (the bridge now reports it in `uaip_get_editor_status`); `install` / `repair` remove it from `config.json`.

See [Changes coming in 2.0.0](upcoming-2.0.md) for the full list of differences.

### Step 3 — Pick an MCP server key

The server key is how this bridge instance is identified in your AI client's config. `install` prints a default; the value below is for reference if you need to pick a different one.

| Plugin location | Key format | Example |
|---|---|---|
| Project plugin (bridge under `<Project>/Plugins/`) | `uaip-<ProjectName>` | `uaip-MyGame` |
| Engine plugin (bridge under `<Engine>/Engine/Plugins/`) | `uaip-<engine-folder>` | `uaip-UE_5.8` |

Any unique name works — the key only affects how the AI client lists the server.

### Step 4 — Register the MCP server in your AI client

`install` printed a JSON snippet with the executable path and `UAIP_UPROJECT_PATH`. Paste it as-is into your client's config file.

```json
{
  "mcpServers": {
    "<key>": {
      "command": "<bridge-root>/uaip-mcp-bridge.exe",
      "env": {
        "UAIP_UPROJECT_PATH": "<absolute path to your.uproject>"
      }
    }
  }
}
```

> `install` looks for the editor from the project's `EngineAssociation` and writes it to `editor_path` in `config.json` (see [How `install` finds the editor](#how-install-finds-the-editor)). If it printed that it found none, and you do not use [guest mode](#guest-mode-connections) (`attach_only`), set `editor_path` in `config.json`, or add `"UAIP_UE_EDITOR_PATH": "<absolute path to UnrealEditor.exe>"` to `env`.

Pick your client and follow its dedicated page for the file location and per-client conventions:

| Client | Page | Notes |
|---|---|---|
| **Claude Code** (CLI / VS Code extension) | [claude-code.md](clients/claude-code.md) | Best support; `.mcp.json` per project or `~/.claude.json` global |
| **Codex CLI** | [codex.md](clients/codex.md) | OpenAI's official CLI. `~/.codex/config.toml` (TOML) |
| **Claude Desktop** | [claude-desktop.md](clients/claude-desktop.md) | `claude_desktop_config.json` |
| **Cursor** | [cursor.md](clients/cursor.md) | `~/.cursor/mcp.json` or `.cursor/mcp.json` |
| **Windsurf** | [windsurf.md](clients/windsurf.md) | `~/.codeium/windsurf/mcp_config.json` |
| **GitHub Copilot (VS Code)** | [copilot.md](clients/copilot.md) | `.vscode/mcp.json` |

Each per-client page has the exact config, how the AI reads the usage guides (the `uaip_read_guide` tool), and the verification step ("ask the AI to run HealthCheck").

### Enable scenario execution (optional)

`uaip_run_scenario` is disabled by default. To enable, set `enable_scenario` to `true` in `<bridge-root>/config.json`:

```json
{
  "editor_path":                  "",
  "uproject_path":                "",
  "http_startup_timeout_seconds": 120,
  "command_timeout_seconds":      180,
  "log_level":                    "INFO",
  "enable_scenario":              true,
  "inline_artifacts": { "image": false, "json": false, "text": false }
}
```

`editor_path` / `uproject_path` in `config.json` are fallbacks (`install` fills `editor_path` when it finds the engine); per-connection paths supplied through the MCP client's `env` block (`UAIP_UE_EDITOR_PATH` / `UAIP_UPROJECT_PATH`) take precedence. See [Scenario Execution](scenario.md) for what scenarios enable and [Configuration](config.md#mcp-bridge-configjson) for the full key list.

### Guest-mode connections

Guest mode lets a bridge attach to an editor a human already has open — the workflow behind running an AI CLI from the editor's built-in Terminal panel and having it drive that same editor — instead of launching an editor of its own.

**What guest mode changes:**

- The bridge never calls into `launch_editor()` — not on the first tool call, not to recover from a crash, and not as a side effect of `uaip_reload_config`. If no editor answers, the bridge reports the situation instead of starting one.
- `editor_path` becomes optional in `config.json` — see [Configuration → MCP Bridge config.json](config.md#mcp-bridge-configjson).
- Port resolution tries the [endpoint descriptor](config.md#endpoint-descriptor-file) written by the editor first, then falls back to `http_port`.

**Setup:**

1. Enable `[UAIP.Transport].AutoStartMCP=True` in `Config/DefaultUAIP.ini` (see [Configuration](config.md#uaiptransport--auto-starting-the-mcp-transport-on-a-normal-launch)), or launch the editor with an explicit `-uaip-mcp-enable` flag if you would rather not change the shared ini.
2. Launch the editor normally — Epic Games Launcher, double-clicking the `.uproject`, an IDE's Debug run. No special flags are needed once `AutoStartMCP` is on.
3. In the guest bridge's `config.json`, set `attach_only: true` (or `UAIP_ATTACH_ONLY=1` in its environment). `uproject_path` still has to point at the same project; `editor_path` can be left empty.
4. Point the AI client at that bridge as usual. The first `uaip_execute` call resolves the port, verifies project identity through `HealthCheck`, and attaches — no new editor process starts.

> **Recommended**: assign the guest bridge a restricted [role](safety.md#roles-layer-15) rather than leaving `[UAIP.Roles]` undefined. Without a role, a guest connection can execute anything a first-party session could. See [Security → Operational security notes](security.md#operational-security-notes).

If the attached editor stops answering, guest mode never launches a replacement — and neither does an ordinary (non-guest) bridge that happens to be `ATTACHED` to someone else's editor. Both report the situation through `RecommendedAction` (see [Check editor status](#check-editor-status-uaip_get_editor_status) below) instead of silently starting a second editor.

### Check editor status (`uaip_get_editor_status`)

`uaip_get_editor_status` reports the bridge's current view of the editor connection **without triggering auto-launch**. Unlike a regular `uaip_execute` call, it never spawns or attaches to an editor — it only observes.

```
uaip_get_editor_status()
→ {
    "IsConnected":      false,
    "IsPortListening":  true,
    "State":            "UNRESPONSIVE",
    "Ownership":        "ATTACHED",
    "IsAttachOnly":     false,
    "RecommendedAction": "WAIT: the editor port is open but the game thread is not responding. Do not restart or kill the process; a long-running command is likely in progress."
  }
```

| Field | Meaning |
|---|---|
| `IsConnected` | A **real HTTP health ping** issued at call time — not a cached value |
| `IsPortListening` | A **real TCP connect check** issued at call time — not a cached value |
| `State` | A diagnostic label describing the bridge's lifecycle state machine (`STOPPED` / `STARTING` / `RUNNING` / `UNRESPONSIVE` / `PORT_OCCUPIED` / `CRASHED` / `RESTARTING`) |
| `Ownership` | Whether this bridge launched the editor itself (`OWNED`), attached to one it did not launch (`ATTACHED`), or has neither launched nor attached yet (`NONE`) — an observation at call time, not a history. See [Guest-mode connections](#guest-mode-connections) |
| `IsAttachOnly` | Whether this bridge is configured for guest mode (`attach_only` in `config.json`) |
| `RecommendedAction` | The action the caller should actually take |
| `Lock` | A diagnostic snapshot of the on-disk `mcp_proxy.lock` file for this project — see [Lock diagnostics](#lock-diagnostics) below |
| `Config` | A diagnostic snapshot of the `config.json` load that produced the bridge's current configuration — see [Config diagnostics](#config-diagnostics) below |
| `BridgeExecutableReplaced`, `ExecutableNote` | Present only when the bridge's executable was replaced on disk after this process started. The note says the new one takes effect after you restart the AI client |
| `LaunchedEditorExtraArgs`, `LaunchedEditorExtraArgsDiffer` | Present only when the editor now running was launched with extra arguments (shown redacted), and whether they differ from the current `EditorExtraArgs` |
| `IgnoredSettings` | Present only when some settings were read and ignored (for example `allow_reload_bridge_code`, or a `UAIP_BRIDGE_SKIP_VERSION_CHECK` value that is not understood) |
| `VersionCheckSkipped` | `true` only when `UAIP_BRIDGE_SKIP_VERSION_CHECK` turned off the version compatibility check (see [Configuration](config.md#settings-read-only-when-the-bridge-starts)) |

For a guest-mode bridge, or an ordinary bridge that happens to be `ATTACHED` to someone else's editor, `RecommendedAction` never promises an automatic launch. Where an owner-mode bridge would say `RETRY: ... The next tool call launches a fresh one automatically`, these report `CHECK CONFIGURATION: ...` instead once that editor stops answering — because launching a replacement is exactly what they must not do.

The tool probes the transport on **every call**, so both `IsConnected` and `IsPortListening` are fresh measurements, not values read from a background poll that may be stale.

> **Important — parse `RecommendedAction`, not `State`.** `State` is a diagnostic string for humans reading logs; new values may be added to it in future releases without that being a breaking change. `RecommendedAction` is the stable, machine-actionable contract: it always starts with one of `WAIT:` / `PROCEED:` / `RETRY:` / `CHECK CONFIGURATION:` / `CHECK TRANSPORT SETTINGS:` / `WAIT OR CHECK CONFIGURATION:` / `CLOSE THE EDITOR:` / `CHECK OTHER SESSIONS:` / `CHECK BRIDGE LOG:`, and callers should branch on that verb rather than switching over the set of `State` values.

If you see `RecommendedAction` starting with `WAIT:` while `State` is `UNRESPONSIVE`: **do not restart the editor and do not try to kill the process.** The port is open but the game thread is busy — most often because a long-running command (see [Long-running commands and the 120 s async timeout](#long-running-commands-and-the-120-s-async-timeout) below) is still executing. Wait and re-check with `uaip_get_editor_status` instead.

No process id is ever returned by this tool — naming a PID invites terminating it, which is exactly what `UNRESPONSIVE` handling must avoid.

#### Lock diagnostics

`Result.Lock` reports what the bridge currently sees in the `mcp_proxy.lock` file for this project, independent of `State` / `Ownership`:

```json
"Lock": {
  "Present": true,
  "HeldByThisBridge": false,
  "RecordedPort": 8765,
  "RecordedProject": "F:/Projects/MyProject/MyProject.uproject",
  "RecordedAt": "2026-09-02T10:15:00Z",
  "RecordedPortListening": true
}
```

| Field | Meaning |
|---|---|
| `Present` | Whether a lock file exists on disk. **Existence alone does not mean it is currently held** — a bridge that exits (cleanly or forcibly) releases the lock, but the file itself can be left behind, and the next bridge to start simply overwrites it. |
| `HeldByThisBridge` | Whether this bridge process is the one currently holding the lock. |
| `RecordedPort` | The HTTP port recorded in the lock file. Left out, together with the other `Recorded*` fields, when there is no lock file or it could not be parsed (only `Present: false` and `HeldByThisBridge: false` are returned then). |
| `RecordedProject` | The `.uproject` path recorded in the lock file, or `null` if the file does not record one. |
| `RecordedAt` | The timestamp the lock file was written. Display-only — do not use it to judge whether the lock is stale. |
| `RecordedPortListening` | Whether `RecordedPort` currently has something listening on it. `null` when this cannot be determined: either `RecordedPort` does not match this bridge's own configured port (a diagnostic probe can only observe its own port, not an arbitrary other one), or `RecordedPort` itself could not be read from the lock file. |

Read this alongside `RecommendedAction`: when another bridge genuinely holds the lock, `RecommendedAction` points at disconnecting or stopping that session — never at deleting the lock file. A lock file that is `Present` but not `HeldByThisBridge`, with `RecordedPortListening: false`, usually means the file was simply left behind and the next launch will take it over without issue.

Typical uses:

- Before issuing a lifecycle command such as `UAIP.Editor.Workspace.ShutdownEditor` or `UAIP.Editor.Workspace.RestartEditor`, to confirm the editor is actually in a state where that makes sense.
- After a command call returns a `Timeout` error, to check whether the editor is still working on it before deciding whether to retry.

#### Config diagnostics

`Result.Config` reports what the bridge actually read from `config.json` at the load that produced its current configuration — either the load at process startup, or the most recent `uaip_reload_config` call, whichever is more recent:

```json
"Config": {
  "Path": "F:/Projects/MyProject/Plugins/UAIPMCPBridge/config.json",
  "Status": "Loaded",
  "KeyCount": 7,
  "Keys": ["editor_path", "uproject_path", "http_port", "command_timeout_seconds", "log_level", "enable_scenario", "inline_artifacts"],
  "LastReloadError": "",
  "LastReloadApplyFailure": "",
  "LogFile": null,
  "EditorExtraArgs": []
}
```

| Field | Meaning |
|---|---|
| `Path` | The `config.json` path the bridge attempted to read. |
| `Status` | `"Loaded"` when the file existed and was parsed, `"Absent"` when it did not exist at that path (the bridge runs on defaults and environment variables only). `"Invalid"` when the configuration cannot be used: the file exists but cannot be read or is not valid (bad JSON, wrong encoding, over 1 MiB, a bad value). This does not stop the bridge from starting; it runs on defaults and **fail-closed**: every tool except `uaip_get_editor_status` and `uaip_reload_config` answers `ConfigValidationError`, and `Config.Error` (below) carries the reason (see [MCP setup troubleshooting](#mcp-setup-troubleshooting) below). |
| `KeyCount` | How many top-level keys `config.json` actually contained. |
| `Keys` | The **names** of those keys only — never their values. This block is a diagnostic surface, not a way to read secrets like `role_token` back out of the running bridge. |
| `LastReloadError` | Empty when the most recent `uaip_reload_config` call (if any) succeeded, or when none has been made yet. Non-empty when the last reload attempt failed to parse its `config.json` — the message names the file and the reason, and the bridge kept running on the configuration it already had (a failed reload never tears down the current session). See [Reload config without restarting the MCP client](#reload-config-without-restarting-the-mcp-client) above. |
| `LastReloadApplyFailure` | Empty unless a `uaip_reload_config` call failed partway while applying the new configuration (for example a file the bridge is made of was being edited and could not be read again). Then the message names the cause, and the bridge cannot tell whether it runs on the old settings, the new settings or a mix: fix the cause and reconnect the MCP server (`/mcp`). Cleared by the next reload that succeeds. Separate from `LastReloadError`, which means the configuration was not applied at all. A failed apply clears `LastReloadError`, since that reload got past the configuration checks; both are non-empty only when a later reload was refused after the failed apply. |
| `LogFile` | The path of the bridge's diagnostic log file when `log_to_file` is on, otherwise `null` |
| `Error` | Present only when the configuration in effect cannot be used (the fail-closed state above). The message says what is wrong; for a damaged file it says to close the AI client and run `repair`, otherwise to fix `config.json` and call `uaip_reload_config`. `RecommendedAction` leads with the same problem |
| `EditorExtraArgs` | The extra command-line arguments the bridge will add the next time it launches the editor — empty when there are none. Unlike `Keys`, this is a value: it never comes from `config.json`, only from the `UAIP_EDITOR_EXTRA_ARGS` environment variable or a `uaip_reload_config(EditorExtraArgs=[...])` call. They stay in effect until replaced, including for a relaunch after a crash, so check here before assuming the editor runs with its usual command line. See [Configuration → Reloading config at runtime](config.md#reloading-config-at-runtime-uaip_reload_config). |

`RecommendedAction` (above) also gets an extra sentence appended when `Config` has something worth flagging — a `Status` of `"Absent"`, a non-empty `LastReloadError`, or a non-empty `LastReloadApplyFailure` — so a caller that only ever parses `RecommendedAction` still learns about it without having to read `Result.Config` on every call. When both `LastReloadApplyFailure` and `LastReloadError` are non-empty, both notes are appended, the apply failure first: fix `config.json` before reconnecting, because a bridge restarted on a broken `config.json` runs fail-closed and launches no editor.

### Long-running commands and the 120 s async timeout

The HTTP transport enforces its own async command timeout of **120 seconds**, independent of the bridge's `command_timeout_seconds` setting (see [Configuration → Timeout invariants](config.md#timeout-invariants)). Commands that occupy the game thread for longer than that — `UAIP.Editor.MetaHuman.BuildMetaHuman` is the primary example today — can exceed it even though the operation is still legitimately running.

**Since UAIP 1.2.0**, `uaip_execute` accepts an optional `TimeoutSeconds` argument — a JSON number from 1 to 1800, alongside `CommandName` and `Params` (not inside `Params`) — that overrides the 120-second wait for this one call. Omitting it keeps the 120-second default. A value outside that range, or of the wrong type, is refused before the command runs, with a JSON-RPC invalid-params error whose message never contains the words "execution timeout" — so a refusal cannot be mistaken for the case below, where the command may still be running. The bridge extends both its own read timeout and the interval during which it suppresses health polling to match the requested window, so a call that legitimately takes longer than the default is not cut off by the bridge, and a busy editor still answering that call is not mistaken for an unresponsive one partway through it. See [API Reference → Request format](api.md#2-request-format) (§2.4).

When the 120-second window (or the `TimeoutSeconds` window, if named) is exceeded:

1. The call returns `Timeout`, but **the command may still be executing inside the editor**.
2. Do not immediately re-issue the same command — a second concurrent build/edit against the same target is not something the handler is designed to reconcile.
3. Call `uaip_get_editor_status` and follow `RecommendedAction`. While the command is still running, expect `State: "UNRESPONSIVE"` and `RecommendedAction` starting with `WAIT:`.
4. Once the editor becomes responsive again, its artifacts (if the command produces any) may only appear at that point — check for them rather than assuming the `Timeout` response means nothing happened.

### Progress notifications while a call is pending

When the AI client attaches an MCP progress token (`_meta.progressToken`) to a `uaip_execute` call, the bridge sends a `notifications/progress` update roughly every 5 seconds until that call returns. Each update carries only what the bridge can see from outside the editor:

- how many seconds the call has been outstanding, and
- the editor's state, collapsed to `STARTING`, `RUNNING` or `UNRESPONSIVE` — the same three answers that matter while waiting on one call.

Three things follow from that:

- **Nothing from inside the editor is reported.** How far an audit has walked, which report it is on, how far a trace analysis has parsed — none of it reaches the notification. Ask the command that knows: `UAIP.Editor.Assets.GetAssetAuditStatus` for an audit job, `UAIP.Runtime.Insights.Analysis.GetTraceAnalysisStatus` for a trace analysis.
- **`uaip_execute` only, and only when asked.** `uaip_run_scenario` is out of scope — it has its own wall clock and per-step structure that one elapsed-seconds counter would not describe. With no progress token, nothing is sent at all.
- **Whether you ever see the update is the client's decision.** The bridge sends it; rendering it is up to the MCP client, and a client that ignores `notifications/progress` shows nothing while the call is pending. Claude Code is one such client as of this writing: a pending call shows its usual spinner and neither value is displayed. That is not a sign the bridge failed to send.

When the client does not surface it, `uaip_get_editor_status` answers the same question on demand — see [Check editor status](#check-editor-status-uaip_get_editor_status) above.

### Reload config without restarting the MCP client

After editing `config.json`, call `uaip_reload_config` from the AI — the bridge reads the file, shuts down the running editor if launch parameters changed, and restarts it on the next command:

```
uaip_reload_config()
```

To switch engine version or project for the current session only (without editing `config.json`):

```
uaip_reload_config(EditorPath="F:\\Epic Games\\UE_5.9\\Engine\\Binaries\\Win64\\UnrealEditor.exe")
```

See [Configuration → Reloading config at runtime](config.md#reloading-config-at-runtime-uaip_reload_config) for full details.

> **By default, `uaip_reload_config` cannot change the editor path, the extra launch arguments, `enable_scenario` or `launch_attended`, so the `EditorPath` example above is refused unless `allow_reload_launch_command` was `true` when the bridge started. The project path (`uproject_path`, also through `UProjectPath`) is fixed the same way: a reload that would change it is refused with `PolicyViolation` unless `allow_reload_project_switch` was `true` when the bridge started.** Changes to the bridge's own source files are not picked up by a reload either; reconnect the MCP client. See [Configuration → What a reload does not change by default](config.md#what-a-reload-does-not-change-by-default).

Which editor a reload may stop depends on who launched it. The bridge stops only an editor it launched itself (`Ownership` of `OWNED` in `uaip_get_editor_status`). After `RestartEditor`, or after an MCP reconnect that attached to an editor already running, the editor is `ATTACHED`: the bridge did not launch it and cannot reliably stop it, so a reload that changes the editor path, the uproject path, the HTTP port, `enable_scenario` or `launch_attended` is refused with nothing changed, and the answer lists the steps (send `ShutdownEditor` only if an AI operation started the editor, otherwise ask its owner to close it or give up the change). The connection stays usable meanwhile. Settings that do not need a new editor are applied as before. See [Configuration → Reloading config at runtime](config.md#when-a-reload-would-have-to-stop-an-editor).

### MCP setup troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| The executable does not start, or Windows warns about it | The downloaded file carries the Mark of the Web, or Smart App Control blocks the unsigned executable | See [Verify the download](#verify-the-download) and [Troubleshooting](troubleshooting.md#the-bridge-executable-does-not-start-windows-blocked-it) |
| `install` cannot find the UAIP plugin, or finds more than one | Wrong `--project`, the plugin is outside `Plugins`, or several copies exist | Re-run with the correct `--project`, or pass `--dest` (exit code 2). Each exit code is listed in [Step 2](#step-2--run-install) and in [Troubleshooting](troubleshooting.md) |
| Tool not found in AI client | MCP server not connected | Check the key and the `command` path in the snippet; restart the client |
| Timeout after ~120 s on first command | Editor failed to start | Verify `editor_path` in `config.json` (or `UAIP_UE_EDITOR_PATH`, which overrides it) and `UAIP_UPROJECT_PATH` in the MCP `env` block. If `install` printed that it found no editor, set `editor_path` yourself |
| `install` / `repair` stops with exit code 4 | A bridge is running from the deploy target | Close the AI client (and any process the message names), then run it again |
| `PolicyViolation` on a command | Capability not granted, or SafetyPolicy flag off | See [Safety & Capabilities](safety.md) |
| `CommandNotFound` | Wrong command name | `uaip_list_commands(ProviderPrefix="UAIP.Core")` |
| Every tool answers `ConfigValidationError` except `uaip_get_editor_status` and `uaip_reload_config` | `config.json` exists but cannot be used (bad JSON, wrong encoding, over the 1 MiB size limit, an invalid value). The bridge does not fall back to defaults silently: it runs fail-closed, launches no editor and forwards no command | Call `uaip_get_editor_status` and read `Config.Error` (the bridge also prints the path and reason to stderr, which your MCP client's **server log** shows). Fix `config.json` and call `uaip_reload_config`; if the file is damaged, close the AI client and run `repair` |

For broader diagnostics, see [Troubleshooting](troubleshooting.md).

---

## HTTP API (Pro)

The HTTP API exposes a REST interface. It's suited for custom scripts, CI/CD pipelines, and any integration where an AI client isn't involved. The socket binds to loopback (`127.0.0.1`) even in FullHTTP mode — reaching it from another machine requires an operator-applied bind-address override at the engine-config layer, which UAIP does not expose a setting for. See [Security → Network surface](security.md#network-surface) for the detailed model.

### Enable

Launch the editor with `-uaip-http-enable`:

```
UnrealEditor.exe MyProject.uproject -uaip-http-enable
```

To change the port (default: `8765` for editor, `8767` for packaged):

```
UnrealEditor.exe MyProject.uproject -uaip-http-enable -uaip-http-port=9000
```

### Authentication

On startup, UAIP writes a random 32-character Bearer token to:

```
Saved/UAIP/EditorHttpAuthToken.txt
```

Include this token in every request:

```http
Authorization: Bearer <token>
```

For development or CI environments where authentication is not needed:

```
-uaip-http-no-auth
```

**Since UAIP 1.2.0**, a well-behaved client verifies it is actually talking to this project's editor — not a different project's editor that restarted onto the same port, or an unrelated program — *before* it attaches this token to a request, via the new unauthenticated `GET /uaip/instance-proof` route (see the table below). Both the MCP Bridge and the [Claude Code Plugin](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-AgentPlugins/blob/main/docs/en/claude-code-plugin.md) do this automatically; see [Security → Instance proof](security.md#instance-proof) for the full protocol.

### Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/uaip/health` | Health check — returns `{"status":"ok"}` |
| GET | `/uaip/instance-proof?challenge=<64-char lowercase hex>` | Verify this port is this project's editor **before** sending a credential — no authentication required. See [Security → Instance proof](security.md#instance-proof) |
| GET | `/uaip/capabilities` | Available capabilities for the current session |
| POST | `/uaip/sessions` | Create a session — returns `{"SessionId":"..."}` |
| DELETE | `/uaip/sessions/:sessionId` | End a session |
| POST | `/uaip/commands` | Execute a command |
| POST | `/uaip/scenarios` | Execute a scenario (waits for completion) |
| GET | `/uaip/artifacts/:artifactId` | Download an artifact |
| GET | `/uaip/sessions/:sessionId/artifacts` | List artifacts for a session |

### Executing a command

```http
POST /uaip/commands
Content-Type: application/json
Authorization: Bearer <token>

{
  "Command": "UAIP.Core.HealthCheck",
  "Params": {},
  "SessionId": "my-session",
  "TimeoutSeconds": 300
}
```

`TimeoutSeconds` is optional and top-level (not inside `Params`): a JSON number from 1 to 1800 that overrides the 120-second default below for this one request, so a slow command — a long-running Automation Test, for example — does not get cut off while it is still legitimately working. Omit it to keep the 120-second default. A value outside that range, of the wrong type, or a numeric string (`"300"`) is refused with HTTP 400 and `ErrorCode: "InvalidParams"` before the command starts. See [API Reference → Request format](api.md#2-request-format) (§2.1) for the full field table.

Response:

```json
{
  "Success": true,
  "Result": { ... },
  "Artifacts": [...],
  "ErrorCode": "Success",
  "ErrorMessage": ""
}
```

### Limits

| Item | Limit |
|---|---|
| Max request body (single command) | 64 KiB — `POST /uaip/commands`, and every `POST /mcp` request other than a `uaip_run_scenario` call. A larger body is answered 413 |
| Max request body (scenario) | 1 MiB — `POST /uaip/scenarios`, and a `uaip_run_scenario` call on `POST /mcp`. The same cap as the scenario itself and as WebSocket and CLI. A larger body is answered 413 |
| Max artifact response | 100 MiB |
| Max concurrent commands | 1 (default; passive-wait commands can be excluded via ini — HTTP / MCP only, see [Configuration → `[UAIP.Transport]` concurrency](config.md#uaiptransport--passive-wait-concurrency-off-by-default)) |
| Command timeout | 120 s (default; override per request with the optional top-level `TimeoutSeconds` field, 1–1800 s — see [Executing a command](#executing-a-command) above) |

---

## WebSocket (Pro)

The WebSocket transport provides persistent bidirectional connections with real-time log streaming.

### Enable

```
UnrealEditor.exe MyProject.uproject -uaip-ws-enable
```

In a packaged game that is not Shipping, `-uaip-ws-enable` alone starts the server: the WebSocketNetworking plugin does not have to be enabled for the project (UAIP loads the module that is linked into the package, and logs that it did). A Shipping game includes the WebSocket transport only when the project's `.uproject` enables WebSocketNetworking. See [Security](security.md#network-surface).

Custom port (default: `8766` for editor, `8768` for packaged):

```
UnrealEditor.exe MyProject.uproject -uaip-ws-enable -uaip-ws-port=9001
```

### Connection URL

```
ws://127.0.0.1:8766/
```

Connections are restricted to localhost (`127.0.0.1` and `::1`).

### Authentication

On startup, UAIP writes a token to:

```
Saved/UAIP/EditorWsAuthToken.txt
```

Include it in the first request frame:

```json
{
  "Type": "CommandRequest",
  "ClientProtocolVersion": "1.0",
  "Token": "<token>",
  "RequestId": "req-001",
  "SessionId": "my-session",
  "Command": "UAIP.Core.HealthCheck",
  "Params": {}
}
```

To disable authentication (development / CI only):

```
-uaip-ws-no-auth
```

### Handshake & message flow

```mermaid
sequenceDiagram
    autonumber
    participant C as WS client
    participant S as Editor WS server

    C->>S: WebSocket upgrade (ws://127.0.0.1:8766/)
    S-->>C: AuthChallenge
    C->>S: First frame { Type: "CommandRequest", Token, SessionId, ... }
    alt auth ok
        S-->>C: Welcome { SessionId, Capabilities }
        loop while connected
            C->>S: CommandRequest / ScenarioRequest
            S-->>C: CommandResponse / ScenarioResponse
            S-->>C: OutputLogEntry (streamed, async)
        end
    else auth failed
        S-->>C: close 1008
    end
```

**Inbound (client → server):**

| `Type` | Purpose |
|---|---|
| `CommandRequest` | Execute a command |
| `ScenarioRequest` | Execute a scenario |

**Outbound (server → client):**

| `Event` | Purpose |
|---|---|
| `AuthChallenge` | Authentication required |
| `Welcome` | Connection established — includes `SessionId` and `Capabilities` |
| `CommandResponse` | Command result |
| `ScenarioResponse` | Scenario result |
| `OutputLogEntry` | Streamed log line (real-time) |

### Output log streaming

The server pushes `OutputLogEntry` events for all UE log output in real time. To disable:

```
-uaip-ws-no-output-log
```

### Limits

| Item | Limit |
|---|---|
| Max message before authentication | 4 KiB — a larger frame closes the connection without being parsed (an `Auth` frame is about a hundred bytes) |
| Max receive message (`CommandRequest`) | 64 KiB — a larger frame closes the connection |
| Max scenario payload (`ScenarioRequest`) | 1 MiB — a larger frame closes the connection |
| Max concurrent connections | 4 |
| Handshake timeout | 5 s |
| Command timeout | 12 s |

---

## CLI (Pro)

The CLI transport runs commands by launching the editor with specific arguments. It is suited for shell scripts and CI pipelines that need tight one-shot automation without a persistent server.

### One-shot execution

The editor executes the command, writes the result, and exits.

**Inline JSON:**

```
UnrealEditor.exe MyProject.uproject -uaip-request="{\"Command\":\"UAIP.Core.HealthCheck\",\"Params\":{}}"
```

**From a JSON file:**

```
UnrealEditor.exe MyProject.uproject -uaip-request-file="Saved/UAIP/Requests/cmd.json"
```

**Write the response to a file:**

```
UnrealEditor.exe MyProject.uproject -uaip-request-file="..." -uaip-response-file="Saved/UAIP/Responses/result.json"
```

**Scenario from a file:**

```
UnrealEditor.exe MyProject.uproject -uaip-scenario-file="Saved/UAIP/Requests/scenario.json"
```

Request and scenario files are read only from under `Saved/UAIP/Requests/`, and the response file is written only under `Saved/UAIP/Responses/`. Each path may be relative to the project root or absolute, as long as it falls under that directory. The command name goes under the key `Command` (the MCP tool argument `CommandName` is not accepted here).

**Large requests.** The operating system limits the whole command line to 16,383 characters, so a request passed inline with `-uaip-request=` or `-uaip-scenario=` has to fit in that. Pass a large request as a file with `-uaip-request-file=` or `-uaip-scenario-file=` instead. A request is also limited in size on every path (inline, file, stdin, stream): 1 MiB (1,048,576 bytes), counted as UTF-8 bytes, not characters. Non-ASCII text such as Japanese takes 3 bytes per character, so it reaches the limit sooner than the character count suggests.

When the CLI refuses a request before running anything, it returns a failed response and exits with code 2. The `ErrorCode` tells the kind of mistake: `InvalidParams` for a bad request (a path outside the allowed directories, including the response file path, malformed JSON, an unreadable or oversized file, conflicting flags), `NotFound` for a `SessionId` that does not exist, and `PolicyViolation` when the role gate blocks this transport. A refused response file path is rejected before the command or scenario runs, and the response goes to stdout. A one-shot command that does not finish within 120 seconds returns `Timeout` with exit code 1. `InternalError` is kept for server-side faults. One of them happens after the command ran: if the response file path is allowed but the file cannot be written, the response goes to stdout with `InternalError` and the exit code is 2, even if the command succeeded.

### When a one-shot runs

A one-shot call runs after the editor has finished starting up and the asset registry's first scan has finished, so it finds the editor in the state a command sent over HTTP or MCP to an editor that has already started would find it. A command that loads an asset from disk therefore succeeds, instead of being refused with `TooManyRequests` while the scan runs (see [Saved Material loops](commands.md#saved-material-loops)). A mistake in the request itself (malformed JSON, conflicting flags, a refused path, a role that blocks this transport, a `SessionId` that does not exist, a malformed scenario step) is still returned at once, before the editor finishes starting. The role settings are checked at that point; capabilities are checked when the command runs, so a capability added while the call is waiting takes effect.

- **Waiting for the scan.** While the first scan runs, the editor writes its progress to the log every 10 seconds (the number processed, the total, and the seconds waited; `UnrealEditor-Cmd.exe` also shows it in the console), and one line when the wait ends that says whether the scan finished or the wait was given up, and how long it took. If the scan reports no progress at all for 120 seconds, the editor logs a warning and runs the command anyway, so a command that needs the scan can still be refused with `TooManyRequests`. An editor that is only briefly stopped (compiling shaders, for example) is not given up on. Neither number can be changed with a setting or a flag. While the progress keeps moving there is **no overall limit** on the wait; if the scan never finishes but its numbers keep changing, no response is returned. An editor in which the asset registry does not exist logs a warning and runs without waiting.
- **The total time is longer.** The time from launching the editor to getting the response now includes the wait for the scan. Review a timeout that you put around the whole process: it has to cover start-up, the scan and the command, and it is the last stop if the call never returns. A timeout that cuts a process off when its output stops can rely on the progress lines in the log.
- **The time limit of the command.** The limit (120 seconds for a single command, 1800 seconds for a scenario) is counted in real time from the moment the command starts to run, which is stricter than before. A long command that used to pass can now return `Timeout`, with exit code 1.
- **Run unattended with `UnrealEditor-Cmd.exe` and `-unattended`.** Without `-unattended`, a dialog that appears while the editor starts (an offer to restore auto-saved work, for example) stops the start-up, and the command never starts; nothing limits the start-up. The editor also slows down in the background, so the end of the command may be noticed a little late. With `-unattended` no such offer appears, and when the one-shot itself ends the editor (because the command finished, timed out, or the session was lost) it also clears the record of what the editor auto-saved, as a normal exit does. Without `-unattended` it leaves that record in place, so that a person's unsaved edits can still be restored at the next launch. If a person closes the editor window, or another connection asks the editor to exit (`ShutdownEditor`, for example), the record is cleared as in any normal exit. After a one-shot run without `-unattended`, the next run can therefore stop at that offer while starting; add `-unattended` when you run unattended after a run from a GUI editor.
- **A GUI editor shows its window.** When the editor is started with a window (not `UnrealEditor-Cmd.exe`), the window is shown and the editor runs until the command completes. Anything a person does in it in the meantime can mix into the result. When the one-shot ends, the editor closes without asking whether to save: changes a person made and did not save are not saved, and only what was auto-saved can be restored.
- **Other transports keep running.** A transport that the ini starts automatically (MCP, HTTP, WebSocket) runs while the one-shot is in progress, and is cut when the one-shot ends the editor; a connection that asked the editor to exit may not receive its own response. The editor opens its HTTP port as the ini says, so it can collide with an interactive editor that uses the same port. A dialog that another connection left open holds the one-shot's write behind it, as it does for HTTP and MCP; only the one-shot counts that waiting time toward its limit, so it can end with `Timeout`.
- **A restart does not start a new editor.** While a one-shot is in progress, a restart of the editor requested from any connection does not launch a new editor, so that the same one-shot is not run again. If there is no result yet, the one-shot ends with `InternalError` and exit code 2. `RestartEditor` run as the one-shot itself writes the result that says the restart is scheduled and ends before the restart begins; run the next one-shot against a freshly started editor. A restart by `RestartEditor` is always stopped; one by another route can escape it when another plugin replaces how the editor restarts (the editor logs a warning).
- **Writes run as they do over HTTP.** A write in a single command runs in the same order and context as one sent over HTTP or MCP. The one difference is that a write that opens a dialog does not get the early `ModalDialogPending` answer, because a one-shot has only one response. If the dialog stays open and is never closed, the frame does not advance, no limit applies, and neither a response nor an exit code is returned; stop the call with a timeout outside the process.
- **The editor exits before the command completes.** If the editor starts to exit before the command starts or completes (the window was closed, another connection asked for the exit), the one-shot writes `InternalError` (the editor exited before completion; a single command includes the `SessionId`, and a scenario returns it in the scenario's error shape, with only `ErrorCode` and `ErrorMessage`) and exits with code 2. If a result already exists, that result is written and the exit code is 0 or 1 as usual. Run it again without closing the editor.
- **The session ended while waiting.** If the session the one-shot uses (the `SessionId` you passed, or the one it created) is ended by another connection, or created again under the same ID, while it waits for start-up and the scan, the command is not run: `NotFound` is written and the exit code is 2. A session that was created again is treated as another connection's and is neither used nor ended.
- **A one-shot flag together with `-uaip-stdin-stream`.** The two cannot be combined. The one-shot writes `InvalidParams` (`PolicyViolation` when the role settings block this transport) and exits with code 2. Before, it only logged this and wrote no response.

### Stream mode

In stream mode the editor reads JSON requests from stdin and writes responses to stdout. It is intended for shell scripts or CI wrappers that drive the editor as a persistent child process. (The current MCP Bridge talks to the editor over loopback HTTP, so it does not use this mode.)

```mermaid
sequenceDiagram
    autonumber
    participant Br as Bridge / wrapper
    participant Ed as UnrealEditor.exe

    Br->>Ed: spawn (-uaip-stdin-stream)
    Ed-->>Br: stdout: __UAIP_STREAM_READY__
    loop while editor alive
        Br->>Ed: stdin: { "Command": "...", ... }\n
        Ed-->>Br: stdout: __UAIP_RESPONSE_BEGIN__
        Ed-->>Br: stdout: { "Success": true, ... }
        Ed-->>Br: stdout: __UAIP_RESPONSE_END__
    end
    Br->>Ed: stdin EOF (or kill)
    Ed-->>Br: process exit
```

The markers (`__UAIP_*__`) make it possible to mix request/response with normal UE log output on stdout.

Each request is one line. A line longer than 1 MiB (1,048,576 bytes, counted as UTF-8) is rejected with `InvalidParams` (`Request line exceeds maximum size of 1048576 bytes.`). That rejection response carries no `SessionId`, because the line never reached session assignment. The stream keeps running and the next line is read as usual.

```
UnrealEditor.exe MyProject.uproject -uaip-stdin-stream
```

**stdout markers:**

| Marker | Meaning |
|---|---|
| `__UAIP_STREAM_READY__` | Editor is ready to receive requests |
| `__UAIP_RESPONSE_BEGIN__` | Start of a JSON response |
| `__UAIP_RESPONSE_END__` | End of a JSON response |

### CLI flags reference

| Flag | Description |
|---|---|
| `-uaip-request=<json>` | Execute a command from inline JSON |
| `-uaip-stdin` | Read a single request from stdin |
| `-uaip-request-file=<path>` | Read a command from a JSON file |
| `-uaip-response-file=<path>` | Write the response to a file |
| `-uaip-scenario=<json>` | Execute a scenario from inline JSON |
| `-uaip-scenario-file=<path>` | Read a scenario from a JSON file |
| `-uaip-stdin-stream` | Enable persistent stream mode |

### Limits

| Item | Limit |
|---|---|
| Max request size | 1 MiB (1,048,576 bytes, counted as UTF-8) |
| Max command line length (`-uaip-request=` / `-uaip-scenario=`) | 16,383 characters (operating system limit) |
| Command timeout | 120 s, counted from when the command starts to run |
| Wait for the first asset scan | No overall limit while progress keeps moving; 120 s without any progress ends the wait (not configurable) |
