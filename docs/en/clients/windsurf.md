**[日本語](../../ja/clients/windsurf.md)** | [Back to Connection Methods](../connections.md#mcp-bridge)

# Windsurf

[Windsurf](https://codeium.com/windsurf) is Codeium's AI-first IDE. MCP support is enabled via `mcp_config.json`.

---

## Config file location

| Scope | Path |
|---|---|
| User-wide | `~/.codeium/windsurf/mcp_config.json` |

Windsurf currently only supports a single user-wide config — multiple UE projects share the same MCP server entries.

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

For multiple projects, add an entry per project under `mcpServers` with distinct keys (`uaip-GameA`, `uaip-GameB`, …).

---

## AI usage guides

The usage guides ship inside the plugin, and the bridge serves them through the `uaip_read_guide` tool: the AI reads the index (`Name: "index"`) and then only the guide a task needs. The bridge's own instructions already tell the AI to do this, so there is nothing to copy or paste into `.windsurfrules`. Copies of the guides made for an earlier bridge (`Plugins/UAIPMCPBridge/install/guides/`, `usage.md`, `.cursor/uaip/guides/` and so on) are no longer updated by anything, and `check-guides` no longer exists; delete them, and remove any instruction that points at them.

---

## Verification

1. Restart Windsurf
2. Open the Cascade panel
3. Look for the MCP server status at the top of the panel — it should show `uaip-MyGame ✓`
4. Ask: **"Run a UAIP HealthCheck."**

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Server doesn't appear in Cascade | JSON syntax error or wrong path. Validate JSON, restart Windsurf |
| Server appears in red | Check the Windsurf logs (`~/.codeium/windsurf/logs/`) for the bridge's stderr. Run `<path-to>/uaip-mcp-bridge.exe version` directly: if it does not start, Windows may have blocked it (see [Troubleshooting](../troubleshooting.md#the-bridge-executable-does-not-start-windows-blocked-it)) |
| Tool calls succeed but the AI ignores UAIP context | `.windsurfrules` not in the workspace root, or content not appended. Re-run the `Add-Content` command |
| Editor doesn't launch | Verify `editor_path` in `config.json` (or `UAIP_UE_EDITOR_PATH`, which overrides it) and `UAIP_UPROJECT_PATH` |

See [Troubleshooting](../troubleshooting.md) for the full error code reference.
