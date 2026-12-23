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

> **Using Claude Code and don't want to set up an MCP server?** The [Claude Code Plugin](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-AgentPlugins/blob/main/docs/en/claude-code-plugin.md) is a separate, MCP-free way to reach UAIP from Claude Code: it talks to the HTTP API below directly, through a small number of pre-approved scripts. It's an alternative to the MCP Bridge section that follows, not something you run alongside it for the same editor session.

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

The MCP Bridge is the recommended transport for AI client integration. It is a single Windows executable (`uaip-mcp-bridge.exe`) that sits between the AI client and the UE Editor, translating MCP tool calls into UAIP HTTP requests internally. The AI client ↔ Bridge link is MCP over stdio; the Bridge ↔ UE Editor link is loopback HTTP. No Python or other runtime is needed. The bridge also starts the editor when one is needed.

If you only want the shortest path to a working setup, see [Quickstart](quickstart.md).

**The bridge and its documentation have their own repository**, [UnrealAIIntegrationPlatform-MCPBridge](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge). Per Fab packaging rules, the bridge is not bundled with the plugin; download the zip from the [Releases](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases) of that repository. A single zip works for every supported UE version.

| Topic | Where to read |
|---|---|
| Prerequisites, download and verification, `install` / `repair`, migrating from the 1.x bridge, the MCP server key, registration | [Installation](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/installation.md) |
| Per-client configuration and verification | [Claude Code](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/clients/claude-code.md) / [Codex CLI](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/clients/codex.md) / [Claude Desktop](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/clients/claude-desktop.md) / [Cursor](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/clients/cursor.md) / [Windsurf](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/clients/windsurf.md) / [Copilot](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/clients/copilot.md) |
| Tools, scenario execution, guest mode, editor status, long-running commands, progress notifications, reloading | [Usage](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/usage.md) |
| Every key of `config.json` | [Configuration](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/configuration.md) |
| Startup, installation and connection problems | [Troubleshooting](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/troubleshooting.md) |
| Which bridge works with which UAIP version | [Compatibility](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/compatibility.md) |

> **Since UAIP 1.2.0**: the bridge verifies the editor's identity — via [instance proof](security.md#instance-proof) — before attaching a role token's credential to a request, on the first request of a new connection and again after any reconnect, restart, or config reload. This needs no setup of its own, but it does mean `uproject_path` (already unconditionally required in `config.json`, see [Configuration](config.md#mcp-bridge-configjson)) is also what the bridge reads the per-launch secret file under; a role configured with `role_token` / `role_name` genuinely needs it correct, not just present.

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

Send it in an `Auth` frame, which must be the first frame on the connection:

```json
{
  "Type": "Auth",
  "ClientProtocolVersion": "1.0",
  "Token": "<token>"
}
```

`ClientProtocolVersion` is optional; when it is given, its major version must match the server's. The server answers with `Welcome`, and the connection stays authenticated until it closes. Commands are sent only after that:

```json
{
  "Type": "CommandRequest",
  "RequestId": "req-001",
  "Command": "UAIP.Core.HealthCheck",
  "Params": {}
}
```

Omit `SessionId`, or pass the one from `Welcome`. No other value is accepted on the connection.

If the token is missing or wrong, or the major version does not match, the server answers with `AuthFailed` (`Reason: unauthorized`) and [detaches the connection](#detached-connections). Any other first frame is not answered at all, and the connection is detached.

To disable authentication (development / CI only):

```
-uaip-ws-no-auth
```

The `Auth` frame is still required as the first frame; only its `Token` is no longer checked.

### Handshake & message flow

```mermaid
sequenceDiagram
    autonumber
    participant C as WS client
    participant S as Editor WS server

    C->>S: WebSocket upgrade (ws://127.0.0.1:8766/)
    S-->>C: AuthChallenge
    C->>S: First frame { Type: "Auth", Token }
    alt auth ok
        S-->>C: Welcome { SessionId, Capabilities }
        loop while connected
            C->>S: CommandRequest / ScenarioRequest
            S-->>C: CommandProgress (while a command runs)
            S-->>C: CommandResponse / ScenarioResponse
            S-->>C: OutputLogEntry (after SubscribeOutputLog)
        end
    else auth failed
        S-->>C: AuthFailed { Reason: "unauthorized" }
        Note over C,S: The server detaches the connection
        C->>S: Close the socket
    end
```

**Inbound (client → server):**

| `Type` | Purpose |
|---|---|
| `Auth` | Authenticate — must be the first frame |
| `CommandRequest` | Execute a command |
| `ScenarioRequest` | Execute a scenario |
| `SubscribeOutputLog` | Start receiving `OutputLogEntry` |
| `UnsubscribeOutputLog` | Stop receiving `OutputLogEntry` |

**Outbound (server → client):**

| `Event` | Purpose |
|---|---|
| `AuthChallenge` | Authentication required |
| `Welcome` | Authenticated — includes `SessionId` and `Capabilities` |
| `AuthFailed` | Authentication failed (`Reason: unauthorized`) — the connection is detached |
| `ConnectionRejected` | See the `Reason` values below |
| `CommandProgress` | Progress of the running command |
| `CommandResponse` | Command result, or the refusal of a frame |
| `ScenarioResponse` | Scenario result |
| `OutputLogSubscribed` / `OutputLogUnsubscribed` | The log subscription was started / stopped |
| `OutputLogEntry` | Streamed log line (real-time) |
| `OutputLogDropped` | Number of log lines skipped (`Count`) because they arrived too fast |

`Reason` of `ConnectionRejected`:

| `Reason` | Meaning | Connection |
|---|---|---|
| `TooManyConnections` | Four connections are already in use | Never accepted; close the socket |
| `HandshakeTimeout` | No successful `Auth` within 5 seconds | Detached |
| `MissingTypeField` | A frame sent after authentication has no `Type` | Stays usable |

### Output log streaming

After a client sends `{"Type": "SubscribeOutputLog"}`, the server pushes UE log output to it as `OutputLogEntry` events in real time. The subscription is refused unless `AllowLogDump` is `True` (default: `False`); see [API → WebSocket envelope](api.md#32-websocket-envelope) for how a refusal is reported. Lines below `Display` and a few log categories such as `LogHttp` are not sent. To turn log capture off altogether:

```
-uaip-ws-no-output-log
```

### Detached connections

The server cannot close a WebSocket by itself. Where it gives up on a connection, it **detaches** it: frames sent on the connection are ignored from then on, and nothing more is sent, but the socket stays open until the client closes it. A connection is detached when authentication fails or does not finish in time, and when a frame exceeds a size limit below.

**Close the socket yourself** when you receive `AuthFailed`, or `ConnectionRejected` with `TooManyConnections` or `HandshakeTimeout`, or when a connection stops answering. Sockets left open, including detached and rejected ones, count towards the limit of 16 open sockets. While 16 are open, the server refuses new connections during the WebSocket handshake, so the client sees a failed connection and no `ConnectionRejected`. Closing any of them lets new connections in again. If the client that holds them cannot close them, end that client or restart the editor.

### Limits

| Item | Limit |
|---|---|
| Max message before authentication | 4 KiB — a larger frame [detaches the connection](#detached-connections) without being parsed (an `Auth` frame is about a hundred bytes) |
| Max receive message (`CommandRequest`) | 64 KiB — a larger frame detaches the connection |
| Max scenario payload (`ScenarioRequest`) | 1 MiB — a larger frame detaches the connection |
| Max concurrent connections | 4 in use — a fifth receives `ConnectionRejected` (`TooManyConnections`). Detached connections are not counted |
| Max open sockets | 16, including detached and rejected ones — further connections fail during the handshake |
| Handshake timeout | 5 s — the client receives `ConnectionRejected` (`HandshakeTimeout`) and the connection is detached |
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
