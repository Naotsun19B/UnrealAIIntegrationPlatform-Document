**[日本語](../../ja/clients/claude-code.md)** | [Back to Connection Methods](../connections.md#mcp-bridge)

# Claude Code

[Claude Code](https://claude.com/claude-code) is Anthropic's CLI / IDE-extension. It has the most mature MCP support of the listed clients and reads project-local `.mcp.json` files automatically.

---

## Prerequisites

You have already completed [Connection Methods → MCP Bridge Steps 1–2](../connections.md#step-1--download-and-extract-the-bridge-zip). The bridge is deployed at `<UAIP-parent>/UAIPMCPBridge/` (sibling to the UAIP plugin), and `config.json` is at:

```
Plugins/UAIPMCPBridge/config.json
```

---

## Option A — Per-project (recommended)

Paste the snippet `install` printed into `.mcp.json` next to your `.uproject`. The shape:

```json
{
  "mcpServers": {
    "uaip-MyGame": {
      "command": "E:/MyProjects/MyGame/Plugins/UAIPMCPBridge/uaip-mcp-bridge.exe",
      "env": {
        "UAIP_UE_EDITOR_PATH": "E:/Epic Games/UE_5.8/Engine/Binaries/Win64/UnrealEditor.exe",
        "UAIP_UPROJECT_PATH":  "E:/MyProjects/MyGame/MyGame.uproject"
      }
    }
  }
}
```

- Replace `uaip-MyGame` with your own server key (see [Connection Methods → MCP Bridge Step 3](../connections.md#step-3--pick-an-mcp-server-key))
- Use **absolute paths with forward slashes** (Windows accepts forward slashes in JSON)
- The `command` is the bridge executable itself; no Python or other runtime is needed. `install` finds the editor from the project's `EngineAssociation` and writes it to `editor_path` in `config.json`, so `UAIP_UE_EDITOR_PATH` in the snippet is optional (it overrides `config.json`); add it, or set `editor_path`, if `install` said it found no editor (not needed in guest mode)

Claude Code picks this up the next time you start it from the project directory.

---

## Option B — Global (one server reused across projects)

Edit `~/.claude.json` and add the same `mcpServers` block at the top level. Use this only if your `UAIP_UE_EDITOR_PATH` and `UAIP_UPROJECT_PATH` don't change between projects — usually not the case.

---

## The AI usage guides

The usage guides (scenarios, capabilities, artifacts, graph editing, safety) ship inside the plugin, and the bridge serves them through the `uaip_read_guide` tool. Nothing is copied to `~/.claude/`. Claude reads the index with `uaip_read_guide` (`Name: "index"`) and then only the guide a task needs; the bridge's own instructions already tell it to.

### Upgrading from copies of the guides in `~/.claude/`

Copies in `~/.claude/uaip/guides/` (or the older `~/.claude/rules/uaip/`) are no longer updated by anything, and `check-guides` no longer exists. `install` / `repair` do not delete them (you may have edited them). Remove the `@uaip/guides/index.md` (or `@rules/uaip/...`) line from `~/.claude/CLAUDE.md`, delete the copies if you do not need them, and start a new session. Files under `~/.claude/rules/` are loaded into every session, so leaving old copies there still triggers the instruction-size warning.

---

## Verification

1. Open a new Claude Code session in your project directory
2. Confirm the server shows up: `claude mcp list` should include `uaip-MyGame: ✔ connected`
3. Ask Claude: **"Run a UAIP HealthCheck."**
4. The first call launches the editor (30–60 s); subsequent calls are fast

Expected response shape:

```json
{
  "Success": true,
  "Result": {
    "Status": "OK",
    "UAIPVersion": "1.3.1",
    "EngineVersion": "5.8.0"
  }
}
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Startup warns that instruction files exceed the size limit, naming files under `.claude\rules\uaip\` | Old copies of the guides are still there. See [Upgrading from copies of the guides in `~/.claude/`](#upgrading-from-copies-of-the-guides-in-claude) |
| `claude mcp list` shows the server as failed | Run `<path-to>/uaip-mcp-bridge.exe version` directly. If it does not start, Windows may have blocked it (see [Troubleshooting](../troubleshooting.md#the-bridge-executable-does-not-start-windows-blocked-it)); otherwise check the `command` path |
| `HealthCheck` works once, then later calls hang | The editor crashed and the bridge is reconnecting. Wait 60 s or check `Saved/Crashes/` |
| "Couldn't reach MCP" after editor restart | Check `Data.Lock` from `uaip_get_editor_status()` (see [Connection Methods → Lock diagnostics](../connections.md#lock-diagnostics)). The OS releases `mcp_proxy.lock` the instant the holding process ends, however it exited, so a leftover lock file is not the cause. A launch refused because another bridge is genuinely still holding the lock is expected — disconnect or stop that session rather than deleting the file |

See [Troubleshooting](../troubleshooting.md) for the full error code reference.
