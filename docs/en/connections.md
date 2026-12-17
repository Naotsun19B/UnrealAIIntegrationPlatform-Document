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

The recommended path for AI client integrations. A Python proxy (`thin_proxy.py`) sits between your AI client and the UE Editor, translating MCP tool calls into UAIP HTTP requests internally. AI client ↔ bridge speaks MCP over stdio; bridge ↔ UE Editor speaks loopback HTTP. The bridge also starts the editor when one is needed.

If you only want the shortest path to a working setup, see [Quickstart](quickstart.md).

**The bridge and its documentation have their own repository**, [UnrealAIIntegrationPlatform-MCPBridge](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge). The bridge is distributed separately from the plugin, and one zip works for every supported UE version. Download: **[MCP Bridge (Python) 1.3.1](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases/tag/MCPBridge-v1.3.1)**.

| Topic | Where to read |
|---|---|
| Prerequisites, installing, updating, the MCP server key, registration | [Installation](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/installation.md) |
| Per-client configuration and verification | [Claude Code](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/claude-code.md) / [Codex CLI](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/codex.md) / [Claude Desktop](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/claude-desktop.md) / [Cursor](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/cursor.md) / [Windsurf](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/windsurf.md) / [Copilot](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/copilot.md) |
| Scenario execution, guest mode, editor status, long-running commands, progress notifications, reloading | [Usage](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/usage.md) |
| Every key of `config.json` | [Configuration](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/configuration.md) |
| Startup, installation and connection problems | [Troubleshooting](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/troubleshooting.md) |
| What changed in each version | [Changelog](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/changelog.md) |

> **Want to try the next bridge early?** A release candidate of the new MCP Bridge — a single executable, no Python — is available in [the same repository](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge#readme). It works with UAIP 1.3.0 and later, and you can install it next to the Python bridge and switch back at any time. The official version starts with UAIP 2.0.0; until then, the Python bridge is the recommended one.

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
| Command timeout | 120 s |
