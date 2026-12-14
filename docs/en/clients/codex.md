**[日本語](../../ja/clients/codex.md)** | [Back to Connection Methods](../connections.md#mcp-bridge)

# OpenAI Codex CLI

[Codex CLI](https://github.com/openai/codex) is OpenAI's official coding CLI. MCP servers are registered through `~/.codex/config.toml` (TOML, not JSON).

---

## Config file location

| Scope | Path |
|---|---|
| User-wide | `~/.codex/config.toml` |

Codex applies the same `mcp_servers` block to every project. If you want different bridges per project, use distinct server keys (e.g. `uaip-GameA`, `uaip-GameB`).

---

## Configuration

Translate the JSON snippet `install` printed into TOML:

```toml
[mcp_servers.uaip-MyGame]
command = "E:/MyProjects/MyGame/Plugins/UAIPMCPBridge/uaip-mcp-bridge.exe"

[mcp_servers.uaip-MyGame.env]
UAIP_UE_EDITOR_PATH = "E:/Epic Games/UE_5.8/Engine/Binaries/Win64/UnrealEditor.exe"
UAIP_UPROJECT_PATH  = "E:/MyProjects/MyGame/MyGame.uproject"
```

> **Note**: Codex uses TOML, with the section header `[mcp_servers.<server-key>]` — different from Claude / Cursor / Windsurf (`"mcpServers"` JSON object) and from GitHub Copilot (`"servers"` JSON object). Don't reuse those clients' snippets verbatim.

- Replace `uaip-MyGame` with your own server key
- Use absolute paths with forward slashes (Windows accepts forward slashes in TOML strings)
- `command` is the bridge executable itself; no Python or other runtime is needed. `install` finds the editor from the project's `EngineAssociation` and writes it to `editor_path` in `config.json`, so `UAIP_UE_EDITOR_PATH` in the snippet is optional (it overrides `config.json`); add it, or set `editor_path`, if `install` said it found no editor (not needed in guest mode)

Restart Codex CLI after saving so it picks up the new server.

---

## AI usage guides

The usage guides ship inside the plugin, and the bridge serves them through the `uaip_read_guide` tool: the AI reads the index (`Name: "index"`) and then only the guide a task needs. The bridge's own instructions already tell the AI to do this, so there is nothing to copy or paste into `AGENTS.md`. Copies of the guides made for an earlier bridge (`Plugins/UAIPMCPBridge/install/guides/`, `usage.md`, `.cursor/uaip/guides/` and so on) are no longer updated by anything, and `check-guides` no longer exists; delete them, and remove any instruction that points at them.

---

## Verification

1. Restart Codex CLI in your project directory
2. Confirm the server is registered — Codex's MCP listing command should show `uaip-MyGame` as connected
3. Ask Codex: **"Run a UAIP HealthCheck."**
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
| Codex shows the server as failed | Run `<path-to>/uaip-mcp-bridge.exe version` directly. If it does not start, Windows may have blocked it (see [Troubleshooting](../troubleshooting.md#the-bridge-executable-does-not-start-windows-blocked-it)); otherwise check the `command` path |
| Codex doesn't surface MCP at all | Confirm your Codex CLI version supports MCP servers (`codex --version`); upgrade if needed |
| TOML parse error on Codex startup | Section headers must be exactly `[mcp_servers.<key>]` and `[mcp_servers.<key>.env]`. Strings need double quotes |
| Editor doesn't launch | Verify `editor_path` in `config.json` (or `UAIP_UE_EDITOR_PATH`, which overrides it) and `UAIP_UPROJECT_PATH` in the `[mcp_servers.<key>.env]` block |
| Codex ignores the UAIP guidance | `AGENTS.md` isn't in the working directory or `~/.codex/`; confirm Codex is reading from where you wrote it |

See [Troubleshooting](../troubleshooting.md) for the full error code reference.
