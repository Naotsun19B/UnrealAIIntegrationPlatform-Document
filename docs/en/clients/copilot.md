**[日本語](../../ja/clients/copilot.md)** | [Back to Connection Methods](../connections.md#mcp-bridge)

# GitHub Copilot (VS Code)

[GitHub Copilot Chat](https://docs.github.com/en/copilot) in VS Code supports MCP servers from VS Code 1.99+. UAIP integrates as a workspace-local server.

---

## Config file location

| Scope | Path |
|---|---|
| Workspace | `.vscode/mcp.json` (next to `.vscode/settings.json`) |

---

## Configuration

Adapt the snippet `install` printed to Copilot's `servers` shape (add `type: "stdio"`, rename `mcpServers` → `servers`):

```json
{
  "servers": {
    "uaip-MyGame": {
      "type": "stdio",
      "command": "E:/MyProjects/MyGame/Plugins/UAIPMCPBridge/uaip-mcp-bridge.exe",
      "env": {
        "UAIP_UE_EDITOR_PATH": "E:/Epic Games/UE_5.8/Engine/Binaries/Win64/UnrealEditor.exe",
        "UAIP_UPROJECT_PATH":  "E:/MyProjects/MyGame/MyGame.uproject"
      }
    }
  }
}
```

> **Note**: Copilot's schema uses `servers` (not `mcpServers`) and requires the `type: "stdio"` field — different from Claude / Cursor / Windsurf. Don't reuse the JSON from those clients verbatim.

- Replace `uaip-MyGame` with your own server key
- Use absolute paths with forward slashes
- `command` is the bridge executable itself; no Python or other runtime is needed. `install` finds the editor from the project's `EngineAssociation` and writes it to `editor_path` in `config.json`, so `UAIP_UE_EDITOR_PATH` in the snippet is optional (it overrides `config.json`); add it, or set `editor_path`, if `install` said it found no editor (not needed in guest mode)

After saving, VS Code prompts to start the MCP server. Approve it, or run **Command Palette → MCP: Restart Server**.

---

## AI usage guides

The usage guides ship inside the plugin, and the bridge serves them through the `uaip_read_guide` tool: the AI reads the index (`Name: "index"`) and then only the guide a task needs. The bridge's own instructions already tell the AI to do this, so there is nothing to copy or paste into `.github/copilot-instructions.md`. Copies of the guides made for an earlier bridge (`Plugins/UAIPMCPBridge/install/guides/`, `usage.md`, `.cursor/uaip/guides/` and so on) are no longer updated by anything, and `check-guides` no longer exists; delete them, and remove any instruction that points at them.

---

## Verification

1. Reload the VS Code window (Command Palette → "Reload Window")
2. Open the Copilot Chat panel
3. Check the server status: Command Palette → **MCP: List Servers** → `uaip-MyGame` should be `Running`
4. Ask Copilot: **"Run a UAIP HealthCheck."**

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| MCP commands not in Command Palette | VS Code version too old. Update to 1.99+ |
| `MCP: List Servers` shows the server as Failed | Click the server name → **View Logs**. Run `<path-to>/uaip-mcp-bridge.exe version` directly: if it does not start, Windows may have blocked it (see [Troubleshooting](../troubleshooting.md#the-bridge-executable-does-not-start-windows-blocked-it)); otherwise check the `command` path |
| Copilot ignores the UAIP context | `.github/copilot-instructions.md` not loaded. Check **GitHub Copilot Chat: Use Instruction Files** is enabled |
| Tool calls don't get suggested | Phrase requests more concretely: "Use the UAIP HealthCheck tool" rather than "check UAIP" |

See [Troubleshooting](../troubleshooting.md) for the full error code reference.
