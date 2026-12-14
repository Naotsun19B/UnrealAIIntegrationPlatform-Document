**[日本語](../../ja/clients/cursor.md)** | [Back to Connection Methods](../connections.md#mcp-bridge)

# Cursor

[Cursor](https://cursor.sh/) is an AI-first IDE based on VS Code. MCP support is enabled via `mcp.json`.

---

## Config file location

| Scope | Path |
|---|---|
| User-wide | `~/.cursor/mcp.json` |
| Project | `.cursor/mcp.json` (next to the `.uproject`) |

Project-scope is recommended so multiple UE projects don't collide.

---

## Configuration

Paste the snippet `install` printed:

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

- Replace `uaip-MyGame` with your own server key
- Use **absolute paths with forward slashes** in JSON
- `command` is the bridge executable itself; no Python or other runtime is needed. `install` finds the editor from the project's `EngineAssociation` and writes it to `editor_path` in `config.json`, so `UAIP_UE_EDITOR_PATH` in the snippet is optional (it overrides `config.json`); add it, or set `editor_path`, if `install` said it found no editor (not needed in guest mode)

After saving, **Cursor → Settings → Cursor Settings → Features → MCP** should list `uaip-MyGame`. Click the refresh icon or restart Cursor if it doesn't appear.

---

## AI usage guides

The usage guides ship inside the plugin, and the bridge serves them through the `uaip_read_guide` tool: the AI reads the index (`Name: "index"`) and then only the guide a task needs. The bridge's own instructions already tell the AI to do this, so there is nothing to copy or paste into a rule. Copies of the guides made for an earlier bridge (`Plugins/UAIPMCPBridge/install/guides/`, `usage.md`, `.cursor/uaip/guides/` and so on) are no longer updated by anything, and `check-guides` no longer exists; delete them, and remove any instruction that points at them.

---

## Verification

1. Restart Cursor (or click the refresh icon next to the server)
2. Open the Cursor chat panel
3. Ask: **"Run a UAIP HealthCheck."**
4. The chat shows tool-use indicators when Cursor calls UAIP

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Server doesn't appear in Settings → MCP | JSON syntax error or wrong path. Validate JSON, restart Cursor |
| Server appears but "Failed to start" | Click the server name to see stderr. Run `<path-to>/uaip-mcp-bridge.exe version` directly: if it does not start, Windows may have blocked it (see [Troubleshooting](../troubleshooting.md#the-bridge-executable-does-not-start-windows-blocked-it)); otherwise check the `command` path |
| Tool calls succeed but the AI ignores the guides | `.cursor/rules/uaip.mdc` is missing, lacks the `.mdc` extension, or lacks `alwaysApply: true`. Fix it and restart |
| Editor doesn't launch on first call | Verify `editor_path` in `config.json` (or `UAIP_UE_EDITOR_PATH`, which overrides it) and `UAIP_UPROJECT_PATH` in the `env` block |

See [Troubleshooting](../troubleshooting.md) for the full error code reference.
