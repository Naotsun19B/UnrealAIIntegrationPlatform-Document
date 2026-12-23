**[日本語](../ja/quickstart.md)** | [Back to README](../../README.md)

# Quickstart — 5 minutes to your first AI command

This page gets you from a fresh checkout to running your first UAIP command from an AI client in about five minutes. For detailed installation options, troubleshooting, and per-client configuration, see the [MCP Bridge documentation](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge#readme).

---

## What you need

- **UE 5.7 / 5.8 / 5.9** project on Windows
- One of: **Claude Code**, **Codex CLI**, **Cursor**, **Windsurf**, or **GitHub Copilot Chat** (any MCP-capable client works)

---

## 1. Install the plugin (30 s)

### Demo (free)

Download the latest `UAIP-Demo-UE<version>-Win64.zip` from [Releases](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-Document/releases) and extract it as:

```
<YourProject>/Plugins/UnrealAIIntegrationPlatform/
```

### Pro

The Pro version is **[available on Fab](https://www.fab.com/listings/0eedf909-00ac-4d95-b109-8fda51800fff)**. Install from Fab and place it under the same path.

---

## 2. Enable the plugin (30 s)

Open your `.uproject` in UE and confirm **UnrealAIIntegrationPlatform** is enabled under **Edit > Plugins**. If you just dropped the folder in, restart the editor once.

For the demo, also copy `Config/DefaultUAIP.ini` from the release zip into your project's `Config/` folder — it sets the SafetyPolicy switches the demo relies on (allowing log dumps, keyboard input, context menu operations and starting PIE) and grants `RuntimeCVarRead` for the console variable commands. Observation, UI automation and PIE control (`EditorWidgetInspect`, `EditorUIAutomationControl`, `RuntimePIEControl`) are DefaultAllow and need no entry. The commands that act on the editor UI (`ClickWidget`, `InputText`, `FillForm`, …) are the exception: they also need `EditorUIAutomationExecute`, which the file does not grant. Add `+AllowedCapabilities=EditorUIAutomationExecute` under `[UAIP.SafetyPolicy]` to use them; it allows arbitrary code to run.

---

## 3. Install the MCP Bridge (1 min)

The bridge is a single Windows executable (`uaip-mcp-bridge.exe`) that connects your AI client to the UE Editor. It also handles starting the editor when it isn't running yet. No Python or other runtime is needed. **The bridge is distributed separately from the plugin** — download the bridge zip from the [Releases of the bridge's own repository](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases) (one zip works for every UE version), check its sha256 and attestation (see [Verify the download](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/installation.md#verify-the-download)), and extract it into a scratch folder (for example `Downloads`). Then run its `install` command:

```powershell
cd <wherever-you-extracted>
.\uaip-mcp-bridge.exe install --project "<YourProject>/<YourProject>.uproject"
```

> **Windows may block the executable.** The executable is not code-signed. A file downloaded in a browser carries a "downloaded from the internet" mark, and Smart App Control can refuse an unsigned executable outright. See [Verify the download](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/installation.md#verify-the-download) and [Troubleshooting](troubleshooting.md#the-bridge-executable-does-not-start-windows-blocked-it).

> **Supported platform**: UAIP targets **Windows (Win64) only**. macOS / Linux support is a future consideration.

`install` copies the executable to `<YourProject>/Plugins/UAIPMCPBridge/` (sibling to the UAIP plugin), writes `config.json`, and prints a copy-pasteable MCP client registration snippet at the end. It shows its plan and asks for confirmation first; add `--dry-run` to only see the plan. To update later, extract the new zip and run its `repair` command (see [Update or repair](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/installation.md#update-or-repair)).

---

## 4. Register the MCP server in your AI client (1 min)

Paste the snippet `install` printed into your AI client's MCP config file. The exact file path differs per client — see [the per-client pages](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/installation.md#step-4--register-the-mcp-server-in-your-ai-client) for the locations. The shape is:

```json
{
  "mcpServers": {
    "uaip": {
      "command": "<YourProject>/Plugins/UAIPMCPBridge/uaip-mcp-bridge.exe",
      "env": {
        "UAIP_UE_EDITOR_PATH": "<absolute path to UnrealEditor.exe>",
        "UAIP_UPROJECT_PATH":  "<absolute path to your.uproject>"
      }
    }
  }
}
```

Restart your AI client so it picks up the new server.

> **Tip**: `install` fills in the project path in the snippet and writes the editor it finds from the project's `EngineAssociation` to `editor_path` in `config.json`. The `UAIP_UE_EDITOR_PATH` line above is then optional (it overrides `config.json`); keep it, or set `editor_path`, if `install` said it found no editor.

---

## 5. Verify it works (30 s)

Open a chat with your AI client and ask:

> "Run a UAIP HealthCheck."

The agent should call `uaip_execute(CommandName="UAIP.Core.HealthCheck")` and report back something like:

```json
{
  "Success": true,
  "Result": {
    "Status": "OK",
    "UAIPVersion": "1.3.1",
    "EngineVersion": "5.8.0",
    "BuildConfig": "Development"
  }
}
```

The editor will launch automatically on this first call — give it 30–60 s the first time.

---

## You're in. What's next?

| Goal | Where to go |
|---|---|
| See what kinds of things UAIP can do | [Examples / Cookbook](cookbook.md) |
| Drive Editor / PIE from AI through real scenarios | [Scenario Execution](scenario.md) |
| Look up a specific command | [Commands Reference](commands.md) |
| Use HTTP / WebSocket / CLI instead of MCP (Pro) | [Connection Methods](connections.md) |
| Understand the safety model before granting edit capabilities | [Safety & Capabilities](safety.md) |
| Something went wrong | [Troubleshooting](troubleshooting.md) |

---

> **Demo vs Pro**: the demo binary supports MCP transport, observation, PIE control, scenario execution, UI automation, and assertions — enough to integrate an AI agent into your review and testing workflow. For editor editing (Blueprint, Level, Assets, …), runtime world editing (Spawn, GAS, Input injection, …), HTTP / WebSocket / CLI transports, and Python script execution, see the [Demo Version Guide](demo.md) and consider the Pro version ([available on Fab](https://www.fab.com/listings/0eedf909-00ac-4d95-b109-8fda51800fff)).
