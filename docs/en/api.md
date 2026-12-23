**[日本語](../ja/api.md)** | [Back to README](../../README.md)

# API Reference

This is the **machine-oriented reference** for UAIP — request / response shapes, error codes, artifact contracts, scenario primitives, and the per-command JSON schema dump. If you're integrating UAIP from your own tooling (LLM agents, CI scripts, code generators), this is the page to bookmark.

For human-oriented browsing of what commands exist, use [Commands Reference](commands.md).

---

## Table of contents

1. [Transport endpoints](#1-transport-endpoints)
2. [Request format](#2-request-format)
3. [Response format](#3-response-format)
4. [Error codes](#4-error-codes)
5. [Artifact contract](#5-artifact-contract)
6. [Session API](#6-session-api)
7. [Scenario API](#7-scenario-api)
8. [Type mapping (UE → JSON)](#8-type-mapping-ue--json)
9. [Per-command schema dump](#9-per-command-schema-dump)
10. [Client examples](#10-client-examples)
11. [Versioning policy](#11-versioning-policy)

---

## 1. Transport endpoints

Every transport eventually lands on the same `CommandDispatcher`, so capability, policy, and ErrorCode semantics are identical no matter which transport you use.

| Transport | Format | Editor port | Packaged port | Bind layer | Auth |
|---|---|---|---|---|---|
| HTTP (Pro) | REST + JSON | 8765 | 8767 | loopback (`127.0.0.1`) for both FullHTTP and MCPOnly; MCPOnly additionally enforces localhost at the app layer — see [Security → Network surface](security.md#network-surface) | `Authorization: Bearer <token>` |
| WebSocket (Pro) | JSON frames | 8766 | 8768 | `127.0.0.1` (hard-coded) | `Token` in an `Auth` frame, sent first |
| CLI (Pro) | stdin/stdout + CLI flags | n/a | n/a | — | none (in-process) |
| MCP | stdio child of AI client | n/a | n/a | — | none (child process) |

Token files (auto-generated at editor startup):

```
<YourProject>/Saved/UAIP/EditorHttpAuthToken.txt
<YourProject>/Saved/UAIP/EditorWsAuthToken.txt
```

See [Security → Network surface](security.md#network-surface) for the detailed bind / auth layering.

---

## 2. Request format

### 2.1 `CommandRequest` (HTTP `POST /uaip/commands`)

```json
{
  "Command":     "UAIP.Editor.Observation.CaptureActiveWindowImage",
  "Params":      { ... },
  "SessionId":   "my-task-001",
  "TimeoutSeconds": 300
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `Command` | string | yes | Fully-qualified name (e.g. `UAIP.Core.HealthCheck`) |
| `Params` | object | no | Command-specific parameters (default `{}`); validated against the command's `ParameterSchema` |
| `SessionId` | string | no | `[A-Za-z0-9_-]{1,128}`. Omitting creates an anonymous session |
| `TimeoutSeconds` | number | no | Top-level (not inside `Params`). How long the editor waits before giving up on an answer, in seconds: 1–1800 (default 120, see [Connection Methods → Limits](connections.md#limits)). Out of range, the wrong JSON type, or a numeric string (`"300"`) is refused with 400 `InvalidParams` before the command runs; it is never copied into `Params`, so a command handler never sees it. `uaip_execute` (MCP) accepts the same field, sibling to its `CommandName` argument — see §2.4 |

> **`Command` or `CommandName`?** HTTP, WebSocket, and CLI requests (including stdin-stream lines) name the command under `Command`. Only the MCP tool arguments (`uaip_execute`, `uaip_describe_command`) and scenario steps (§7.1) use `CommandName`. A transport request that sends `CommandName` instead is refused with `Missing or non-string 'command' field.`

### 2.2 `CommandRequest` (WebSocket frame)

```json
{
  "Type":      "CommandRequest",
  "RequestId": "req-001",
  "Command":   "UAIP.Core.HealthCheck",
  "Params":    {}
}
```

- Authenticate first: the first frame on the connection must be an `Auth` frame, and commands are accepted after `Welcome` arrives. The connection is then trusted for its lifetime. See [Connection Methods → WebSocket](connections.md#websocket-pro)
- `RequestId` is echoed back in the corresponding `CommandResponse`, so the client can correlate
- Omit `SessionId`, or pass the one from `Welcome`

The `Auth` frame:

```json
{
  "Type":                  "Auth",
  "ClientProtocolVersion": "1.0",
  "Token":                 "<32-char-bearer>"
}
```

`ClientProtocolVersion` is optional; when it is given, its major version must match the server's.

### 2.3 `CommandRequest` (CLI inline)

```
UnrealEditor.exe MyProject.uproject -uaip-request="{\"Command\":\"UAIP.Core.HealthCheck\",\"Params\":{}}"
```

Or, for repeat use:

```
UnrealEditor.exe MyProject.uproject -uaip-request-file=Saved/UAIP/Requests/cmd.json
```

A one-shot CLI command gets an anonymous ID if you omit `SessionId`. The CLI requests editor exit after writing the response.

Request and scenario files are read only from under `Saved/UAIP/Requests/`, and `-uaip-response-file` writes only under `Saved/UAIP/Responses/`. Either a relative path or an absolute path works, as long as it points inside those directories.

### 2.4 `CommandRequest` (MCP)

The MCP Bridge wraps the same `CommandRequest` shape into a tool call. Here the command name is the `CommandName` argument:

```python
uaip_execute(
    CommandName="UAIP.Editor.Observation.CaptureActiveWindowImage",
    Params={"TabId": "/Game/Maps/Main"},
    SessionId="my-task-001",
    TimeoutSeconds=300
)
```

If omitted, the bridge supplies an ordinary name, `MCP-<hex>`. MCP issues an anonymous ID only when the server receives no ID (§6.1).

**Since UAIP 1.2.0**, `TimeoutSeconds` is accepted here too — same field, same rules as §2.1 (1–1800, default 120, top level rather than inside `Params`, refused before the command runs when it is out of range or the wrong type). The refusal is a JSON-RPC invalid-params error rather than HTTP 400. The bridge extends its own wait, and the window during which it suppresses health polling, to match — see [MCP Bridge → Long-running commands](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/usage.md#long-running-commands-and-the-120-s-async-timeout).

### 2.5 Checks on the request text (every transport)

Before inspecting any field, every entry point (HTTP, WebSocket, CLI, MCP, and the scenario endpoints) validates the raw request text the same way. The first violation found is reported.

| Check | Rule | Refused with |
|---|---|---|
| Encoding | The text must be valid UTF-8 (a leading BOM is ignored). Overlong encodings, surrogates, code points above U+10FFFF, and truncated byte sequences are refused rather than replaced | `InvalidParams` (MCP: JSON-RPC `-32602`) |
| Nesting | At most 64 levels of objects and arrays, counting the outermost one as level 1. Brackets inside strings are not counted | `InvalidParams` (MCP: `-32602`) |
| `\u0000` | Strings containing the `\u0000` escape are refused. Commands cannot accept NUL characters over the wire | `InvalidParams` (MCP: `-32602`) |
| Empty or not JSON | Empty text or input that does not parse as a JSON object. A raw NUL byte in the text falls under this rule rather than `\u0000` | `InvalidParams` (MCP: `-32700`, `Parse error`) |

- A CLI request file in UTF-16 (with a BOM) is accepted and read as text; files in other encodings such as ANSI or CP932 are refused.
- The nesting limit of 64 is counted over the entire request text, so when an outer object wraps `Params` (an MCP call, a WebSocket frame, or a scenario step), `Params` itself has that many fewer levels available. In a scenario, the limit also applies to a step's `Params` after `${...}` expansion. A step's `Params` written directly with deep nesting still hits the existing 32-level template resolution limit first (about 16 levels of objects); any preceding steps will already have run by then.
- A step's `Params` must be an object. `null`, an array, or any other value is refused with `InvalidParams`, as is a step `CommandName` that is not a valid command name.
- `SessionId` must be a string matching the format in §2.1. `null`, an object, or an array is refused, including the `SessionId` of a WebSocket `ScenarioRequest`. The HTTP and CLI scenario endpoints do not read `SessionId` from the body.

**`RequestId` (WebSocket).** A JSON string of at most 128 characters without invisible characters (control characters, zero-width characters, and the like). It does not have to be a UUID, so `"req-001"` is accepted. After authentication, a frame whose text cannot be read (see the table above) or whose `RequestId` is itself refused receives a `CommandResponse` with an **empty** `RequestId` and `InvalidParams`, and the connection stays open. Once `RequestId` has passed, a later refusal (for `Command`, `SessionId`, or `Params`, for example) echoes that `RequestId` back as usual. Before authentication, an unreadable frame receives no response and the connection is [detached](connections.md#detached-connections). A refused request arriving while another command is running now returns `InvalidParams` instead of `TooManyRequests`.

**`id` (MCP).** The JSON-RPC `id` must be a string of at most 128 characters without invisible characters, or an integer within ±(2^53−1). Any other `id` (a fraction, a larger number, an object, or `true`) is refused with `-32602` and `id: null`; the MCP bridge refuses it with `-32600` and `id: null` before it reaches the editor. The `id` in a response is always normalized (integers have no decimal point, so `1.0` is returned as `1`).

**`arguments` (MCP).** `arguments` in `tools/call` must be an object; a missing or `null` value is treated as empty. A string, number, array, or boolean is refused with `-32602`. A request body exceeding the single-command size limit is refused with HTTP 413 regardless of its contents (`uaip_run_scenario` has its own, larger limit).

---

## 3. Response format

### 3.1 `CommandResponse` (uniform across transports)

```json
{
  "Success":      true,
  "Result":       { ... },
  "Artifacts":    [ { "ArtifactId": "...", "FilePath": "...", "Type": "Image", "SizeBytes": 123456 } ],
  "ErrorCode":    "Success",
  "ErrorMessage": "",
  "SessionId":    "HTTP-Anonymous-7b8e"
}
```

| Field | Type | Notes |
|---|---|---|
| `Success` | bool | True if `ErrorCode == "Success"` |
| `Result` | object | Command-specific result data (shape defined by each command). Always present; `{}` when the command returned nothing. Elsewhere in these pages this object is often called the response `Data`, and a scenario template reads it as `${StepName.Data...}` — both mean this field. The bridge's own MCP tools (`uaip_get_editor_status`, `uaip_reload_config`) are the exception: they answer with a `Data` field of their own |
| `Artifacts` | array | One entry per produced artifact; see [§5](#5-artifact-contract) |
| `ErrorCode` | string | One of the codes in [§4](#4-error-codes), or `"Success"` |
| `ErrorMessage` | string | Human-readable detail; empty on success |
| `SessionId` | string | The session this request actually resolved to — including a server-assigned anonymous session when the caller omitted `SessionId` on the request. **Omitted from the response when empty**, and not present on every response: it is only filled in once a session has been resolved, so a response that never got that far (e.g. some failure paths) can be missing it too. Use it to name the session on later requests, including [`GET /uaip/artifacts/{artifactId}`](#5-artifact-contract) |

### 3.2 WebSocket envelope

```json
{
  "Event":        "CommandResponse",
  "RequestId":    "req-001",
  "Success":      true,
  "Result":       { ... },
  "Artifacts":    [],
  "ErrorCode":    "Success",
  "ErrorMessage": "",
  "SessionId":    "<the SessionId from Welcome>"
}
```

The fields of [`CommandResponse`](#31-commandresponse-uniform-across-transports) are at the same level as `Event` and `RequestId`, not inside a nested object.

The server may also push unprompted events:

| `Event` | Direction | Purpose |
|---|---|---|
| `AuthChallenge` | server → client | Request authentication on a fresh connection |
| `Welcome` | server → client | Sent after successful auth; carries `SessionId` + `Capabilities` |
| `AuthFailed` | server → client | Authentication failed (`Reason: unauthorized`); the connection is [detached](connections.md#detached-connections) |
| `ConnectionRejected` | server → client | The connection or a frame was refused; for each `Reason`, see [Connection Methods → WebSocket](connections.md#websocket-pro) |
| `CommandProgress` | server → client | Progress of a running command |
| `CommandResponse` | server → client | Reply to a `CommandRequest`, or the refusal of a frame |
| `ScenarioResponse` | server → client | Reply to a `ScenarioRequest` |
| `OutputLogSubscribed` / `OutputLogUnsubscribed` | server → client | The log subscription started / stopped |
| `OutputLogEntry` | server → client | UE log streaming, after a subscription (suppressible with `-uaip-ws-no-output-log`) |
| `OutputLogDropped` | server → client | The number of log lines left out because output was too fast (`Count`) |

**Subscribing to the log stream.** The client sends a frame whose `Type` is `SubscribeOutputLog` (and `UnsubscribeOutputLog` to stop). How a subscription ends up is told by the next frame:

| Outcome | What arrives |
|---|---|
| Subscribed | a frame whose `Event` is `OutputLogSubscribed`, then `OutputLogEntry` frames |
| Refused by the SafetyPolicy (`AllowLogDump=False`, the default) | a `CommandResponse` with an **empty** `RequestId` and `ErrorCode` `PolicyViolation`; no subscription is made and no log line is ever sent. The message names `AllowLogDump` and the launch flag `-uaip-policy-allow-log-dump=True`, and says it is read at startup |
| The server runs without log capture (`-uaip-ws-no-output-log`, or `-uaip-ws-no-auth`, because a connection without authentication must not receive log text) | a `CommandResponse` with an empty `RequestId` and `ErrorCode` `NotAllowed`; the message names the launch flag |

The policy is judged first, then whether the server captures the log. The connection stays usable after a refusal. `UnsubscribeOutputLog` always succeeds, whatever the settings. Only `AllowLogDump` stops the stream: `+DeniedCommands=UAIP.Editor.Observation.DumpOutputLog` does not. ⚠️ A subscription used to be accepted whatever `AllowLogDump` said, and a server started without log capture used to accept it and never deliver a line.

### 3.3 CLI response

When `-uaip-response-file=<path>` is supplied the JSON is written there. Without it, the response is bracketed by stdout markers:

```
__UAIP_RESPONSE_BEGIN__
{ "Success": true, ... }
__UAIP_RESPONSE_END__
```

In stdin-stream mode the same markers appear per request.

When the CLI transport refuses a request before it runs anything, the response is still a normal `CommandResponse` with `Success: false`, and neither the command nor any scenario step is run. The `ErrorCode` tells the kind of failure apart:

| Refusal | ErrorCode |
|---|---|
| The request is wrong: more than one request source, a request / scenario / response file path outside the allowed directories or with a disallowed extension, an unreadable file, a file or input over the size limit, malformed JSON, or an invalid `Command` / `SessionId` / `Params` | `InvalidParams` |
| The ordinary session name supplied to a one-shot CLI command does not exist in the editor | `NotFound` |
| `[UAIP.Roles]` defines roles and `AllowRoleBlindTransports` is not enabled, so this transport is not allowed | `PolicyViolation` |
| The command was dispatched but did not finish within 120 seconds | `Timeout` |
| The scenario module is not available | `InternalError` |

A response file path that is refused is checked before anything runs, and the `InvalidParams` response goes to stdout (nothing is written to the refused path). A response file whose path is allowed but that cannot be written is a different case: it is a failure *after* the command (or scenario) ran, so the command has already taken effect. The response then goes to stdout with `InternalError`.

The process exit code: `0` on success, `1` when the command ran and failed (this includes the 120-second `Timeout`), and `2` when the transport refused the request before running anything, or when the response file could not be written after the command ran (`2` even if the command itself succeeded, because the caller did not receive the result).

---

## 4. Error codes

| ErrorCode | HTTP status | When | How to recover |
|---|---|---|---|
| `Success` | 200 | Command completed | — |
| `CommandNotFound` | 404 | The named command is not registered | Verify with `UAIP.Core.ListCommands`; optional-plugin commands need the plugin loaded |
| `InvalidParams` | 400 | Missing required / wrong type / unknown field (with `AdditionalProperties:false`); a name or ID that matches more than one element (the `Matched*` fields of the response list the candidates); in a scenario, also an unresolvable `${...}` template reference | Re-fetch the schema via `UAIP.Core.DescribeCommand`. For an ambiguous name or ID, call again with one of the candidates the response lists. Template failures are **not** retried by `RetryCount` — see [Scenario Execution](scenario.md#template-resolution-failures) |
| `CapabilityNotAvailable` | 403 | Session lacks a required Capability | `ErrorMessage` names the missing capability; enable it via `Config/DefaultUAIP.ini` and restart or call `UAIP.Core.ReloadCapabilities` |
| `AbilityUnavailable` | 501 | The command's `IsAvailable()` is `false` for an environment- or build-related reason: a required optional module or plugin is not loaded (e.g. Sequencer, LevelSequenceEditor), the process was built without a required configuration, the running engine version doesn't support the command, or the command (native or a Toolset bridge forward) has no implementation path to reach at all, or the official tool behind a generic Toolset command is not registered in the running editor — **or a part of the command that the caller asked for through a parameter cannot be used in this build or environment** (e.g. `RunEditorPythonScript` with `AbortAfterSeconds` on a Python version that cannot be aborted) | `ErrorMessage` names what's missing. Call `UAIP.Core.DescribeCommand` and read `UnavailableDetail` (`ExecutionEnvironment` / `OptionalPluginDisabled` / `BuildConfiguration` / `EngineVersion` / `EngineApiNotExported` / `DelegationTargetMissing`) for the specific remediation — `EngineApiNotExported`, and `DelegationTargetMissing` on a Toolset bridge command, mean no configuration change helps; look for a Toolset bridge or native alternative instead. For `DelegationTargetMissing` on a generic command, check the optional content and plugins the tool needs. When only an optional part was requested, `IsAvailable()` is `true`, so `UnavailableDetail` is no help — read `ErrorMessage` and call again without that part (for `AbortAfterSeconds`, pass `0`) |
| `UnsupportedOperation` | 501 | The requested operation has no implementation on this platform or build configuration at all — this is structural and not version-dependent (e.g. ControlRig's ModularRig editing) | No configuration change fixes this; use a different approach for this domain |
| `PolicyViolation` | 403 | Three distinct causes share this code: (a) blocked by SafetyPolicy or a missing route opt-in, (b) the command's `IsAvailable()` is `false` because a deny-by-default SafetyPolicy flag is off (`UnavailableDetail: SafetyPolicyDisabled`), or (c) `IsAvailable()` is `false` with no more specific detail reported (`UnavailableDetail: Unspecified`) — rare, and usually a race between the availability check and the detail read; retrying is often enough | For (a): read `ErrorMessage` — it distinguishes "denied by SafetyPolicy" from "not enabled in this environment" — and adjust `Config/DefaultUAIP.ini` or the launch flags. For (b): the named flag needs to be turned on in `Config/DefaultUAIP.ini`, then restart the editor or call `UAIP.Core.ReloadCapabilities` if `AllowCapabilityReload` is already set. For (c): call `UAIP.Core.DescribeCommand` and retry; if it persists, treat it the same as `AbilityUnavailable` |
| `PreconditionFailed` | 503 | A precondition the handler needs was not met before it could run (e.g. the editor is not fully available yet, a subsystem is not registered, the four native `UAIP.Runtime.Niagara` commands called while no play world exists (every other Runtime command answers `NotAllowed` for that), or `RunEditorPythonScript` was called with `AbortAfterSeconds` before Python finished initializing or while it was shutting down; a capture command whose target window does not exist yet or has no render target yet, with `Reason` `NoWindow` / `NotRenderable`) | Wait and retry — this is a transient runtime state, not a policy decision like `PolicyViolation`. Scenarios retry it automatically via `RetryCount` |
| `NotFound` | 404 | Asset / actor / object referenced by params doesn't exist — this also covers an element that lives inside a resource that does exist (e.g. a node or pin that is not on the graph) | Verify path / GUID with a `Search*` or `List*` command |
| `NotAllowed` | 409 | Forbidden path (e.g. `/Engine/`), forbidden timing (editor edit during PIE), or the current state otherwise forbids this specific operation (a modal dialog is open, the target is owned elsewhere, or a capture command's target window is minimized, hidden or behind a modal window, with a `Reason` such as `Minimized` / `Hidden` / `BlockedByModal` — see [Capture refusals](commands.md#capture-refusals)), or a command that would load an asset is refused before the load because the asset is, or leads through its parent chain or function calls to, a saved Material Instance, Material Function Instance or Material Function whose chain loops (see [Saved Material loops](commands.md#saved-material-loops)) | Choose a different path, wait for PIE to stop, or otherwise change the state before retrying; for a looping Material asset, fix the loop first. A scenario's `RetryCount` does not retry it |
| `Conflict` | 409 | The caller's assumed state no longer matches the command's current state (e.g. a structural fingerprint changed since it was last read) | Re-read the current state and retry with the refreshed assumption — retrying blindly does not help, since the state, not the timing, is the problem |
| `ExecutionFailed` | 500 | Runtime failure inside the handler | `ErrorMessage` carries detail; inside a scenario use `RetryCount` |
| `Timeout` | 504 | The command deadline, queue lifetime or response wait expired. Step and scenario deadlines can also cause a timeout. | Resend only if still needed and both `ErrorCode: Timeout` and `Result.WorkAfterTimeout: NotStarted` are present. With `Stopped`, edits can remain. With `StillRunning`, work may still be queued or running. In either case, check the target and any artifacts before sending again. Do the same for an old 408, a legacy MCP -32000 or WebSocket `CommandTimeout`, a 504 without a body, an unknown state or a disconnect. A status number alone cannot tell you whether the command ran. `Result.SuggestedCommands` may list commands (full `UAIP.…` names) that read the state; a Capability can still refuse them. Native and Toolset commands may report different values for the same operation. See [Timeouts](commands.md#timeouts--timeout-workaftertimeout-and-parameter-ranges) |
| `TooManyRequests` | 429 | Concurrency limit hit — the single command slot, a scenario already running (1 at a time), a single command while a scenario is running (or vice versa), or the passive-wait pool if enabled — see [Configuration → `[UAIP.Transport]` concurrency](config.md#uaiptransport--passive-wait-concurrency-off-by-default) and [Scenario Execution → Exclusivity with single commands](scenario.md#exclusivity-with-single-commands). Also returned while the editor's first asset scan after start-up is still running: a command that would load an asset from disk cannot yet be checked for saved Material loops, so it is refused before the load (see [Saved Material loops](commands.md#saved-material-loops)) | Wait for the in-flight request to finish; the HTTP response includes `Retry-After: 1`. For the asset-scan refusal, wait a while and send the same request again (it can last minutes in a large project); that HTTP 429 carries no `Retry-After`, and a scenario step refused this way is not retried, so run the scenario again after the scan |

| `ModalDialogPending` | 202 (REST); 200 over MCP | A write opened a modal dialog and is **still running**; returned only when `HandleDialogsOpenedByWrites` under `[UAIP.ModalDialog]` is `true` (off by default; see [config](config.md#uaipmodaldialog--closing-a-dialog-nobody-answers-off-by-default)). This is an early report, not the outcome. `Success` is `false` (MCP sets `isError`), but the command did not fail. Judge by `ErrorCode`, not by the status | Do not resend the command. Read `Result.Dialog` and `Result.CanAnswer`; answer with `AcceptDialog` / `CancelDialog` (they also need the `EditorUIAutomationExecute` grant; pass `ExpectedDialogId` and the response's `SessionId`), then read the final result with `GetActiveDialog` — see [Modal dialogs opened by a write](commands.md#modal-dialogs-opened-by-a-write) |
| `InternalError` | 500 | Process-fault level (handler threw, dispatcher invariant broken). On the CLI transport it is also returned when the response file cannot be written or the scenario module is not available; other CLI refusals use `InvalidParams`, `NotFound`, `PolicyViolation`, or `Timeout` (see [CLI response](#33-cli-response)) | `RestartEditor`; if it persists, capture `Saved/Crashes/` and file an issue |

HTTP status codes are advisory — always rely on `ErrorCode` for branching. WebSocket and CLI don't carry HTTP statuses.
`NotAllowed` and `Conflict` both map to 409, so the HTTP status alone cannot tell them apart — this is one more reason
to branch on `ErrorCode`, not the status. `PreconditionFailed`'s 503 does not mean the server itself is down; no
`Retry-After` header is attached, since there is no way to promise when the precondition will clear.

**When a command is both capability-gated and `IsAvailable() == false`.** Capability is evaluated before `IsAvailable()`, so the response is `CapabilityNotAvailable`, not `AbilityUnavailable` or `PolicyViolation` — the caller never even reaches the second check. `ErrorMessage` still notes that a second, independent reason exists, but only by naming the `UnavailableDetail` value (e.g. `"... also unavailable: ExecutionEnvironment"`); it no longer repeats the full `UnavailableDetailMessage` free-text elaboration. A caller who is later granted the capability and wants the full explanation calls `UAIP.Core.DescribeCommand` at that point.

### Command replies across transports

Success, failure and timeout share the same fields, including `Success` (boolean), `ErrorCode` and `ErrorMessage` (strings), `Result` (object), `Artifacts` (array), and `SessionId` when resolved.

HTTP command timeouts now use 504 instead of 408. Direct MCP returns HTTP 200 with the original JSON-RPC `id`. Parse `result.content[0].text` as JSON. For every command, `result.isError` is false on success and true on failure. Rate limits still use JSON-RPC errors. With the Rust bridge, check the outer `isError`, parse the outer `content[0].text` to get the original `result`, then parse its `content[0].text` to get the command response. The bridge does not resend on timeout. WebSocket sends `Event: CommandResponse` with the original `RequestId` in place of `CommandTimeout`. The wait is still 12 seconds.

If the response deadline wins, the reply carries `ErrorCode: Timeout` and `Result.WorkAfterTimeout: StillRunning`. The deadline ends the wait without cancelling the command. No second reply follows a timeout, completion or interim dialog response.

For both commands and scenarios, `exec.py` exits with code 4 for a legacy HTTP 408 regardless of the body, or a 504 with `ErrorCode: Timeout`. A 504 without a body is a general error.

---

## 5. Artifact contract

### 5.1 `Artifact` object

```json
{
  "ArtifactId":   "8D1403DB4896B4742E423CBD9F535F19",
  "FilePath":     "MCP-Anonymous-7b8e/Screenshots/CaptureActiveWindowImage-8D14....png",
  "Type":         "Image",
  "ContentType":  "image/png",
  "SizeBytes":    524288,
  "CreatedAt":    "2026-06-17T05:34:12Z"
}
```

| Field | Type | Notes |
|---|---|---|
| `ArtifactId` | string | 32-char hex; primary key for fetch |
| `FilePath` | string | Server-internal **relative** path under `Saved/UAIP/`. Don't reconstruct it on the client side — use `ArtifactId` |
| `Type` | enum | `Image` / `Json` / `Log` / `Report` / `Bundle` |
| `ContentType` | string | MIME type for fetch |
| `SizeBytes` | int | Useful for streaming budget decisions |
| `CreatedAt` | string | ISO 8601, UTC |

### 5.2 Fetching artifact bytes

```http
GET /uaip/artifacts/{artifactId}
Authorization: Bearer <token>
```

| Query parameter | Type | Required | Notes |
|---|---|---|---|
| `SessionId` | string | Optional during the migration window | Scopes the lookup to that session's artifacts. **Omitting it is accepted today**, but an omitted call can only resolve artifacts this editor process itself produced during its current run — it cannot reach artifacts rediscovered from a previous session (see [Artifacts](artifacts.md)). A *successful* response to an omitted call carries a `Deprecation` response header (RFC 9745) and a `Link; rel="deprecation"` header pointing at migration guidance; a call that names `SessionId` explicitly gets neither header. **`SessionId` becomes mandatory on this route in 2.0.0**: a request without it is then refused with 400 and `ErrorCode: InvalidParams`. Start the editor with `-uaip-require-artifact-session-id` (a command-line switch that takes no value; provided for the 1.x releases only and removed in 2.0.0) to get that refusal now. See [Changelog](changelog.md#uaip-plugin-120--2026-09-29) for how to migrate before then. |

Response: the raw bytes, with `Content-Type` from the artifact's metadata. 404 with `ErrorCode: NotFound` if the artifact has been GC'd (session ended or TTL expired), or if it does not exist or is not visible to the caller.

For sessions, listing is available:

```http
GET /uaip/sessions/{sessionId}/artifacts
Authorization: Bearer <token>
```

The listing is refused with 404, `ErrorCode: NotFound` and the message `Session not found.` when the session does not exist, when the caller's role cannot be resolved, when the session is not bound to a role, or when it is bound to a different role than the caller's. All of these answer identically, so the response does not reveal whether a session exists.

### 5.3 Inline embedding (MCP bridge only)

The MCP bridge can base64-inline small artifacts into the response:

```json
{
  "Success": true,
  "Artifacts": [ { "ArtifactId": "...", "Type": "Json", ... } ],
  "_inlined_artifacts": [
    {
      "artifact_id":   "...",
      "content_type":  "application/json",
      "data_base64":   "eyJTdGF0dXMiOiJIZWFsdGh5In0="
    }
  ]
}
```

See [Artifacts → Inline-vs-fetch decision](artifacts.md#inline-vs-fetch-decision) for the inline policy. HTTP / WebSocket / CLI never inline — they always require the fetch round-trip.

---

## 6. Session API

### 6.1 Create / use a session

For HTTP commands and MCP, supply an ordinary name such as `build-review` on the first request to create a session. Use the same name on later requests. Choose an ordinary name from the start if you plan to retrieve artifacts later.

Explicit creation (HTTP, optional):

```http
POST /uaip/sessions
Authorization: Bearer <token>
Content-Type: application/json

{ "Hint": "my-task" }
```

Response:

```json
{ "SessionId": "my-task-1718601234" }
```

#### Reusing anonymous IDs

UAIP reserves `anonymous-` and issues IDs starting with `HTTP-Anonymous-`, `MCP-Anonymous-`, `CLI-Anonymous-` or `WS-Anonymous-`. Prefix checks ignore case. To reuse an ID, **copy it exactly, in the process that issued it, before the session starts ending**. Restarting the process invalidates it.

For example, if you omit `SessionId` on an HTTP command and get a response indicating a dialog is open, pass the returned `SessionId` unchanged when querying the result after the dialog closes. HTTP commands, MCP commands and scenarios, one-shot CLI commands and CLI streams accept live IDs from any issuer. Authentication, roles, capabilities and safety settings still apply. Commands that disallow anonymous sessions reject anonymous IDs issued by HTTP, MCP and CLI. WS IDs are exempt from that restriction.

- **WebSocket** commands and scenarios use the current connection's `Welcome` ID. Omit `SessionId` or supply that exact ID. An ordinary name or a live ID from another connection causes a connection mismatch. If the connection's ID expires, reconnect and use the new `Welcome`. Disconnecting alone leaves the session alive. For example, after disconnecting you can query a job over HTTP in the same process using the original ID and the job identifier.
- **CLI streams** pin the ID of the first line that passes format and session checks (A, default `mcp-stream-<PID>`), even if a capability check then fails. Later lines can supply a different ID (B). The stream checks B, but A determines execution, anonymous access, responses and artifacts. The stream never ends B. If only B expires, omit the ID on the next line. Restart the stream if A expires or you want to switch sessions.
- **One-shot CLI requests and streams** leave a borrowed anonymous session and its artifacts intact. They clean up ordinary names and IDs they issue themselves as before. They still request process exit.
- **Scenario** steps inherit the parent ID. No further steps run after the session ends. HTTP and one-shot CLI scenarios ignore `SessionId` in the body and issue a parent ID.

Reserved names and unissued or expired anonymous IDs return `InvalidParams` (JSON-RPC `-32602` at MCP intake). If an accepted MCP command loses its session while queued, the tool response has `result.isError=true` and includes `InvalidParams` and recovery instructions in `content`. To start fresh, omit the ID or use an entry point that creates ordinary sessions. If issuance itself fails with an internal error, check the server and retry.

After a restart you cannot run `GetArtifact` under the old anonymous ID. If the artifact still exists and meets the usual retrieval conditions, you can use `GET /uaip/artifacts/{artifactId}`.

### 6.2 Query a session

```http
GET /uaip/sessions/{sessionId}
Authorization: Bearer <token>
```

Returns the session's Capabilities, OperationalConstraints (SafetyPolicy snapshot), and artifact count.

### 6.3 End a session

```
uaip_execute(CommandName="UAIP.Core.EndSession", Params={"SessionId":"my-task"})
```

Or HTTP:

```http
DELETE /uaip/sessions/{sessionId}
Authorization: Bearer <token>
```

Ending a session releases observed-widget caches and marks artifacts for GC. A `sessionId` that does not exist answers 404 with `ErrorCode: NotFound`.

### 6.4 Capability discovery

```
uaip_execute(CommandName="UAIP.Core.QueryCapabilities")
```

Response `Data`:

```json
{
  "Capabilities": ["EditorInspect", "RuntimeCapture", "RuntimePIEControl", "..."],
  "RegisteredCapabilityCount": 163,
  "UngrantedCapabilityCount": 41,
  "DeprecatedCapabilityNames": [],
  "OperationalConstraints": { "...": "see below" }
}
```

`DeprecatedCapabilityNames` lists the old capability names that the settings still use, and is empty when there are none; see [Safety → Renamed capabilities in 2.0.0](safety.md#renamed-capabilities-in-200).

The `RegisteredCapabilities` catalog — every capability the loaded modules declare, held or not — is **not** in that response. It runs to well over a hundred entries, so it is opt-in, the same way `uaip_list_commands` hides unavailable commands by default. The two counts always come back, so a caller that never opts in still learns the catalog exists and how much of it this session cannot use.

To receive it:

```
uaip_execute(CommandName="UAIP.Core.QueryCapabilities",
             Params={"IncludeUnavailable": true})
```

Response `Data` (the same fields, plus the catalog):

```json
{
  "Capabilities": ["EditorInspect", "RuntimeCapture", "RuntimePIEControl", "..."],
  "RegisteredCapabilityCount": 163,
  "UngrantedCapabilityCount": 41,
  "DeprecatedCapabilityNames": [],
  "RegisteredCapabilities": [
    { "Name": "EditorInspect",         "DefaultPolicy": "Allowed", "IsGranted": true  },
    { "Name": "PropertyReferenceEdit", "DefaultPolicy": "Denied",  "IsGranted": false },
    { "Name": "PropertyStructuredEdit","DefaultPolicy": "Denied",  "IsGranted": false }
  ],
  "OperationalConstraints": {
    "IsReadOnly":                              false,
    "IsSaveDisabled":                          false,
    "IsLogDumpAllowed":                        false,
    "IsContextMenuMutationAllowed":            false,
    "IsPIEStartDisabled":                      false,
    "HasDeniedCommands":                       false,
    "IsKeyboardInputAllowed":                  false,
    "IsKeyboardModifierInputAllowed":          false,
    "IsPasswordFieldWriteAllowed":             false,
    "IsRuntimePasswordFieldWriteAllowed":      false,
    "IsPasswordFieldReadAllowed":              false,
    "IsRuntimePasswordFieldReadAllowed":       false,
    "IsSecretValueReadAllowed":                false,
    "IsToolsetErrorTextAllowed":               false,
    "IsSecretValueInFingerprintAllowed":       false
  }
}
```

`Capabilities` and `RegisteredCapabilities` answer different questions. `Capabilities` is the **effective set** — what this session can use right now. `RegisteredCapabilities` is the **catalog** — every capability the loaded modules declare, held or not, so a name can appear there with `IsGranted: false` and be absent from `Capabilities`. The three entries above are an excerpt; `RegisteredCapabilityCount` is the real length, and it does not change with `IncludeUnavailable`.

There is no separate list of the deny-by-default capabilities, because it is derivable: **the ones an operator would have to enable are the catalog entries whose `DefaultPolicy` is `Denied`.** See [Safety → Finding out which capabilities exist](safety.md#finding-out-which-capabilities-exist).

Use `OperationalConstraints` as a forward-looking gate: if `IsReadOnly:true`, don't attempt mutating commands.

### 6.5 Command availability fields

`UAIP.Core.DescribeCommand` reports whether one specific command can be called right now (`Available: true`/`false`). When it cannot, the response also carries `UnavailableReason` and `UnavailableDetail` — two separate fields answering two separate questions.

```json
{
  "Name": "UAIP.Editor.Sequencer.KeyControlsAtFrames",
  "Available": false,
  "UnavailableReason": "HandlerUnavailable",
  "UnavailableDetail": "EngineVersion",
  "UnavailableDetailMessage": "KeyControlsAtFrames is not available in UE 5.7."
}
```

`UnavailableReason` answers **why the command was excluded from discovery at all** — the same five values `UAIP.Core.ListCommands`'s `HiddenReasons` object already counts by (see [Commands Reference](commands.md#uaipcore)):

| `UnavailableReason` | Meaning |
|---|---|
| `DeniedCommand` | Listed in `SafetyPolicy::DeniedCommands` |
| `MissingCapability` | At least one required capability is absent from the process-wide capability set |
| `RoleRestricted` | The session's role denies at least one required capability the process otherwise holds |
| `ReadOnlyPolicy` | `SafetyPolicy::bReadOnly` is set and the command mutates state |
| `HandlerUnavailable` | The handler itself reports `IsAvailable() == false` |

**When more than one reason applies.** `UnavailableReason` names only the first reason that applies, in the order of the table above. `AdditionalUnavailableReasons` lists every further reason that also applies — an empty array when there is none, present rather than omitted so that "nothing else blocks this command" is stated instead of inferred from a missing key. `DescribeCommand` returns it whenever `Available` is `false`, and `UAIP.Core.ListCommands` returns it on each unavailable row when called with `IncludeUnavailable: true`. It matters when the first reason looks fixable: a command reported as `MissingCapability`, with `HandlerUnavailable` in `AdditionalUnavailableReasons`, stays unavailable after the capability is granted.

`ListCommands` makes the same distinction in aggregate. `HiddenReasons` attributes each hidden command to exactly one reason — its `UnavailableReason` — so its five values sum to `HiddenCount`. `HiddenAdditionalReasons`, with the same five keys and likewise present on every response, counts the hidden commands for which a reason applied *in addition to* that one. A command can be counted under several of its keys or under none, so its values do not sum to `HiddenCount` and are not a breakdown of it; they tell "granting the capabilities in `HiddenCapabilities` would reveal these commands" apart from "they would still be unavailable afterwards".

`UnavailableDetail` answers a narrower, second question that only `HandlerUnavailable` has an interesting answer to: **which kind of "the handler is unavailable" is this?** The other four reasons are already fully explained by their own name, so `UnavailableDetail` reports `Unspecified` unless `HandlerUnavailable` is among the reasons that apply — whether in `UnavailableReason` or in `AdditionalUnavailableReasons` — and also for a `HandlerUnavailable` handler that has not opted into reporting a more specific detail:

| `UnavailableDetail` | Meaning | What resolves it |
|---|---|---|
| `Unspecified` | No handler-reported detail beyond `HandlerUnavailable` itself | — |
| `EngineVersion` | Requires an engine version other than the one currently running (an API introduced, or removed, at a specific release) | Raising or lowering the engine version |
| `BuildConfiguration` | Requires a build configuration this process was not built with (e.g. Developer Tools, an Editor target) | Rebuilding with the required configuration |
| `ExecutionEnvironment` | Requires infrastructure this execution environment does not provide (e.g. a render hardware interface, an interactive session) | Running under a different execution environment |
| `EngineApiNotExported` | Depends on an engine-side API that is never exported to a plugin in any supported engine version | **Nothing engine-side** — usually a Toolset bridge alternative; check both before concluding there is no working path |
| `DelegationTargetMissing` | The function the command forwards to on a Toolset is not there to call. **Toolset bridge command:** the Toolset it forwards to declares no function under this command's name, in any supported engine version — there is nothing for the forwarded call to reach. **Generic command** ([Official Toolsets by name](commands.md#official-toolsets-by-name)): the tool is in the definition table but is not registered in the running editor; the cause is not distinguished (for example, optional engine content that is not installed) | Bridge command: **nothing engine-side** — look for the native command of the same name; if that is unavailable too, there is no working path for this operation in this plugin. Generic command: check that the optional content and plugins the tool needs are installed and enabled, then restart the editor |
| `OptionalPluginDisabled` | An optional plugin the command depends on cannot be used. **Any command other than a generic one:** this binary has **no compiled-in support for the plugin at all** — it was absent from the engine this UAIP build was compiled against. **Generic command** ([Official Toolsets by name](commands.md#official-toolsets-by-name)): the plugin the tool requires is disabled or not installed; `UnavailableDetailMessage` is `Required plugin is disabled: <PluginName>.` | Any other command: **do not tell the user to enable the plugin and restart — that fixes nothing here.** On an editor build, the fix is a UAIP build for an engine version that includes the plugin (for a source build: add the plugin to that engine and rebuild). On a packaged game, enable the plugin in the project's `.uproject` and package again. A Shipping game includes only the integrations the `.uproject` enables: use a Development package to test, or place UAIP in the project's `Plugins` folder and enable the plugin there. If UAIP is installed in the engine (for example from Fab) and the game is not Shipping, the integration is missing because the engine that UAIP was built against did not have the plugin; move UAIP into the project's `Plugins` folder so it is compiled with the project. A plugin that is merely *disabled*, not absent, never produces this value — that shows up as `CommandNotFound` (with a remedy) or, for a Toolset bridge, `ExecutionEnvironment` instead; see [`UAIP.Core.ListIntegrations`](commands.md#uaipcore). Generic command: enable the plugin named in the message (install it first if it is not installed), then restart the editor |
| `SafetyPolicyDisabled` | Gated behind a deny-by-default SafetyPolicy flag that is off in this process. Unlike every other value above, nothing about the environment or build is actually missing | Setting the named flag in `Config/DefaultUAIP.ini` and restarting the editor (or calling `UAIP.Core.ReloadCapabilities` if `AllowCapabilityReload` is already on) |

`OptionalPluginDisabled` and `EngineApiNotExported` sound similar but point in opposite directions: `OptionalPluginDisabled` means the problem is on the plugin side and the fix in the table above applies (a build with support for the plugin, or, on a generic command, enabling the plugin), while `EngineApiNotExported` means no plugin state helps because the engine itself never hands the API out. On a Toolset bridge command, `DelegationTargetMissing` differs from `EngineApiNotExported` in what is actually missing: `EngineApiNotExported` means the *engine itself* never exports the API a command needs to any plugin, while `DelegationTargetMissing` means the *Toolset* a specific bridge command forwards to never declared a matching function in the first place, so the command was never wired to anything real. Both mean no ini flag or capability grant fixes it; the difference only matters when deciding where to look for a working alternative — and, occasionally, both the bridge command and its native counterpart carry one of these two values at once, meaning there is no working path in this plugin at all (see [Commands — UAIP.Editor.Niagara](commands.md#uaipeditorniagara-) for a worked example).

`SafetyPolicyDisabled` is the one value in this table whose `ErrorCode` differs from the rest — see the `PolicyViolation` row in [§4 Error codes](#4-error-codes). Every other value here maps to `AbilityUnavailable`, since every other cause is environment- or build-related and no ini flag touches it.

When `UnavailableDetail` is anything other than `Unspecified`, the response usually also carries `UnavailableDetailMessage` — the handler's own free-text elaboration (`"KeyControlsAtFrames is not available in UE 5.7."` above). The field is omitted, not sent empty, when the handler has nothing further to add.

**`UAIP.Core.ListCommands` now carries `UnavailableDetail` too, but only per command and only when asked for.** Calling it with `IncludeUnavailable: true` returns every currently-hidden command's row with the same `UnavailableDetail` string `DescribeCommand` would report for that command (including `"Unspecified"`, which is written out rather than omitted). The default response — `IncludeUnavailable` omitted or `false` — never carries this field, because unavailable rows are excluded from that response entirely (see [Commands Reference](commands.md#uaipcore)); the field only appears once a caller has opted into seeing hidden rows at all. Two things did **not** change: `ListCommands` never carries `UnavailableDetailMessage` — the free-text elaboration is still a `DescribeCommand`-only field, to keep list responses bounded — and `HiddenReasons` still stays at the same five keys `UnavailableReason` uses; there is still no aggregated per-detail breakdown across every hidden command. A caller that wants the message text for one specific command still calls `DescribeCommand` on that command's name.

---

## 7. Scenario API

Scenarios run an ordered list of commands as one request. See [Scenario Execution](scenario.md) for the conceptual guide.

### 7.1 `ScenarioRequest`

```json
{
  "ScenarioName": "MyScenario",
  "SessionId":    "scenario-001",
  "Variables":    { "TargetHp": 100 },
  "Steps": [
    {
      "StepName":       "Load",
      "CommandName":    "UAIP.Runtime.PIE.LoadMap",
      "Params":         { "MapPath": "/Game/Maps/Foo" },
      "AbortOnFailure": true,
      "RetryCount":     0,
      "TimeoutSeconds": 60
    }
  ]
}
```

| Step field | Type | Default | Notes |
|---|---|---|---|
| `StepName` | string | — | `[A-Za-z0-9_]{1,64}`, unique per scenario |
| `CommandName` | string | — | Same as `uaip_execute` |
| `Params` | object | `{}` | After template resolution |
| `AbortOnFailure` | bool | `true` | Evaluated on **this** step when it fails: `true` skips every later step, `false` lets the scenario continue. It does not control whether this step is reached after an *earlier* step failed — see [Scenario Execution](scenario.md#failure-handling-and-cleanup) |
| `RetryCount` | int | `0` | Retry on `ExecutionFailed` / `PreconditionFailed` only — never on `CapabilityNotAvailable` / `PolicyViolation`. Waiting for a play world to start works this way only in the four native `UAIP.Runtime.Niagara` commands; the other Runtime commands answer `NotAllowed` and are not retried |
| `TimeoutSeconds` | int | `60` | Per-step wall-clock cap |

### 7.2 Template expressions

| Expression | Resolves to |
|---|---|
| `${StepName.Success}` | bool |
| `${StepName.ErrorCode}` | string |
| `${StepName.Data.<pointer>}` | Any JSON value at that pointer in the step's `Data`. Pointer bodies starting with `/` are read as a strict RFC 6901 pointer; anything else is lenient, where `.` and `/` both separate segments. See [Scenario Execution](scenario.md#json-pointer-notation) for the full notation, escapes, and constraints |
| `${StepName.Data}` | The whole `Data` object |
| `${StepName.Artifacts[<index>]}` | Artifact id string |
| `${StepName.Artifacts.<ArtifactId>}` | Artifact id string |
| `${Variables.<key>}` | Value from the request's `Variables` map |

**Type preservation**: if a string field is exactly one `${...}` expression, the resolved JSON value replaces it verbatim. Mixed strings stringify and concatenate. Objects and arrays can only be spliced as a whole field — embedding one inside a larger string fails the step.

**Single-pass invariant**: a template result is never re-evaluated. A `${...}` stored inside `Variables` is passed as a literal string to downstream steps.

**Resolution failures**: a malformed `${...}` reference fails the step with `ErrorCode: InvalidParams`, which is not retried by `RetryCount`. See [Scenario Execution → Template size limits](scenario.md#template-size-limits) for the byte limits enforced during resolution.

### 7.3 `ScenarioResponse`

```json
{
  "ScenarioId":         "fc2a1c2e-...-7e9c",
  "ScenarioName":       "MyScenario",
  "Status":             "Completed",
  "StartedAt":          "2026-06-17T05:34:10Z",
  "CompletedAt":        "2026-06-17T05:34:18Z",
  "AllStepsSucceeded":  true,
  "StepResults": [
    {
      "StepName":     "Load",
      "Success":      true,
      "ErrorCode":    "Success",
      "ErrorMessage": "",
      "ArtifactIds":  ["8D14..."]
    }
  ],
  "ArtifactIds": ["8D14...", "F521..."],
  "SessionId":   "scenario-001"
}
```

A step result carries only the five fields shown. A step's result data is not returned; later steps read it through `${StepName.Data...}` templates while the scenario runs.

`SessionId` carries the same meaning as on `CommandResponse` (§3.1) — the session the scenario actually resolved to, including a server-assigned anonymous session when the request omitted `SessionId`. It is omitted from the response when empty.

| `Status` | Meaning |
|---|---|
| `Completed` | Every step succeeded |
| `Failed` | At least one step returned `Success:false` |
| `TimedOut` | The scenario-wide 1800-second wall-clock cap fired before the run finished |

A `TimedOut` response additionally carries `AllStepsSucceeded: false` and two top-level fields not shown in the example above — `ErrorCode: "Timeout"` and a fixed `ErrorMessage` — present only in this case. The HTTP status stays **200**, the same as every other scenario response; this is the one case in this document where the advisory-HTTP-status rule (§4) matters most, since a caller that only checks for a non-2xx status never sees it. `StepResults` may be empty even when steps did run — the runner has no safe way to hand the watchdog its in-progress step results — so an empty array is not proof nothing executed.

### 7.4 Hard limits

| Limit | Value |
|---|---|
| Max steps | 100 |
| Per-scenario wall-clock cap | 1800 s |
| Concurrent scenarios | 1 (`TooManyRequests` otherwise) |
| Single commands while a scenario runs | Refused with `TooManyRequests`, across HTTP / MCP / WS, except admitted passive waits — see [Scenario Execution → Exclusivity with single commands](scenario.md#exclusivity-with-single-commands) |
| Per-step `Params` string | 8 KiB |
| Total `Params` payload | 256 KiB |
| Total `ScenarioRequest` size | 1 MiB |

---

## 8. Type mapping (UE → JSON)

When generating clients or LLM prompts, you need to know how UE C++ types appear in the JSON wire format.

| UE C++ type | JSON | Example |
|---|---|---|
| `bool` | bool | `true` |
| `int32` / `int64` | number (integer) | `42` |
| `float` / `double` | number | `3.14` |
| `FString` / `FName` / `FText` | string | `"PlayerCharacter"` |
| `FGuid` | string (32-char hex, no braces / hyphens) | `"8D1403DB4896B4742E423CBD9F535F19"` |
| `FVector` | object `{X,Y,Z}` | `{"X":0,"Y":0,"Z":100}` |
| `FRotator` | object `{Pitch,Yaw,Roll}` | `{"Pitch":0,"Yaw":90,"Roll":0}` |
| `FTransform` | object `{Location,Rotation,Scale}` | nested |
| `FLinearColor` | object `{R,G,B,A}` (0.0–1.0) | `{"R":1,"G":0,"B":0,"A":1}` |
| `FColor` | object `{R,G,B,A}` (0–255 int) | `{"R":255,"G":0,"B":0,"A":255}` |
| `TArray<T>` | array of `T` | `[1,2,3]` |
| `TMap<FString,T>` | object | `{"k":v}` |
| `UObject*` reference | string (asset path or actor identifier) | `"/Game/Blueprints/BP_Foo"` |
| `TSubclassOf<T>` | string (class path) | `"/Script/Engine.StaticMeshActor"` |
| `enum class` | string (enum value name) | `"Default"` |
| `FInstancedStruct` | object `{StructType, Value:{...}}` | `{"StructType":"/Script/Foo.FBar","Value":{...}}` |

NaN / Inf are rejected for `Number` fields — the dispatcher returns `InvalidParams`.

---

## 9. Per-command schema dump

For programmatic use — tooling, code generation, LLM-side validation — fetch the full schema for every command as a single JSON.

### 9.1 Two sources

| Source | Use when | Caveat |
|---|---|---|
| `UAIP.Core.DescribeCommand` at runtime | One command at a time, reflects the running editor exactly | Requires a live editor |
| Generate a `commands-schema.json` yourself with `docs/scripts/generate_command_schema.py` (in this documentation repository) | Build-time tools, offline codegen; includes project-specific commands registered via `ICommandProvider`. The file is a snapshot of the editor you ran it against | Requires running editor + HTTP transport, and the configuration must not refuse `UAIP.Core.ListCommands` / `UAIP.Core.DescribeCommand`. The file is not part of the release packages: generate it for the UAIP version and engine you use |

### 9.2 Generating locally

```powershell
$Token = Get-Content "<YourProject>/Saved/UAIP/EditorHttpAuthToken.txt"
$env:UAIP_HTTP_TOKEN = $Token

python docs/scripts/generate_command_schema.py `
    --host http://127.0.0.1:8765 `
    --out  commands-schema.json
```

Add `--no-auth` if launched with `-uaip-http-no-auth`. Add `--split-by-provider` for one JSON per provider under `by-provider/`.

Runtime scales with the number of registered commands — up to ~1760 with every optional plugin enabled, fewer without.

### 9.3 Output shape

```json
{
  "generatedAt":     "2026-06-17T05:34:12Z",
  "uaipVersion":     "1.0.0",
  "engineVersion":   "5.8.0",
  "commandCount":    735,
  "commands": [
    {
      "Name":                 "UAIP.Editor.Blueprint.AddBlueprintVariable",
      "ProviderName":         "UAIP.Editor.Blueprint",
      "Description":          "Add a member variable to a Blueprint (type, default, tooltip).",
      "RequiredCapabilities": ["BlueprintEdit", "BlueprintVariableEdit"],
      "IsReadOnly":           false,
      "Available":            true,
      "Stability":            "Stable",
      "DeprecationMessage":   null,
      "MigrationTarget":      null,
      "ParameterSchema": {
        "Type":                 "Object",
        "AdditionalProperties": false,
        "Properties": {
          "BlueprintPath":   { "Type": "String",  "Description": "Path of the Blueprint asset (e.g. /Game/Blueprints/BP_Foo)" },
          "VariableName":    { "Type": "String",  "Description": "Variable name; must be a valid identifier" },
          "PinCategory":     { "Type": "String",  "Description": "Pin category (bool / int / real / object / struct / …)" },
          "PinSubCategory":  { "Type": "String",  "Description": "Sub-category (e.g. double for real)" },
          "DefaultValue":    { "Type": "String",  "Description": "ImportText-format default value" }
        },
        "Required": ["BlueprintPath", "VariableName", "PinCategory"]
      }
    }
  ]
}
```

### 9.4 Three representative schemas

#### Simple, no params

```json
{
  "Name": "UAIP.Core.HealthCheck",
  "RequiredCapabilities": [],
  "IsReadOnly": true,
  "ParameterSchema": {
    "Type": "Object", "AdditionalProperties": false,
    "Properties": {}, "Required": []
  }
}
```

#### Nested objects

```json
{
  "Name": "UAIP.Editor.Level.SetActorTransform",
  "RequiredCapabilities": ["ActorEdit"],
  "IsReadOnly": false,
  "ParameterSchema": {
    "Type": "Object", "AdditionalProperties": false,
    "Properties": {
      "ActorIdentifier": { "Type": "String" },
      "Location": { "Type": "Object", "Properties": {
        "X": {"Type":"Number"}, "Y": {"Type":"Number"}, "Z": {"Type":"Number"}
      } },
      "Rotation": { "Type": "Object", "Properties": {
        "Pitch": {"Type":"Number"}, "Yaw": {"Type":"Number"}, "Roll": {"Type":"Number"}
      } },
      "Scale":    { "Type": "Object", "Properties": {
        "X": {"Type":"Number"}, "Y": {"Type":"Number"}, "Z": {"Type":"Number"}
      } }
    },
    "Required": ["ActorIdentifier"]
  }
}
```

#### Array + enum-string

```json
{
  "Name": "UAIP.Editor.Assets.SearchAssets",
  "RequiredCapabilities": ["EditorInspect"],
  "IsReadOnly": true,
  "ParameterSchema": {
    "Type": "Object", "AdditionalProperties": false,
    "Properties": {
      "Path":       { "Type": "String", "Description": "Content path prefix (e.g. /Game/Characters)" },
      "ClassNames": { "Type": "Array",  "Description": "Asset class names; one of Blueprint / Material / DataAsset / ..." },
      "Recursive":  { "Type": "Boolean" }
    },
    "Required": ["Path"]
  }
}
```

---

## 10. Client examples

### 10.1 HTTP — curl

```bash
TOKEN=$(cat /path/to/Saved/UAIP/EditorHttpAuthToken.txt)

curl -s -X POST http://127.0.0.1:8765/uaip/commands \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Command": "UAIP.Core.HealthCheck",
    "Params": {},
    "SessionId": "smoke-test"
  }' | jq .
```

Fetch an artifact, naming the `SessionId` that produced it:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://127.0.0.1:8765/uaip/artifacts/8D1403DB4896B4742E423CBD9F535F19?SessionId=smoke-test" \
  -o capture.png
```

> `SessionId` is optional today — omitting it resolves against this editor process's own artifacts only, and logs a warning. It is the only way to reach an artifact rediscovered from a *previous* editor session (see [Artifacts](artifacts.md)), and **it becomes mandatory on this route in 2.0.0** — always pass it, as shown above.

### 10.2 HTTP — Python

```python
import requests

class UAIPClient:
    def __init__(self, host="http://127.0.0.1:8765", token=None):
        self.host = host
        self.session = requests.Session()
        if token:
            self.session.headers["Authorization"] = f"Bearer {token}"
        self.session.headers["Content-Type"] = "application/json"

    def execute(self, command, params=None, session_id=None):
        body = {"Command": command, "Params": params or {}}
        if session_id:
            body["SessionId"] = session_id
        r = self.session.post(f"{self.host}/uaip/commands", json=body, timeout=120)
        r.raise_for_status()
        data = r.json()
        if not data["Success"]:
            raise RuntimeError(f'{data["ErrorCode"]}: {data["ErrorMessage"]}')
        return data

    def fetch_artifact(self, artifact_id, session_id=None):
        # SessionId is optional today (an omitted one resolves against this editor
        # process's own artifacts only), but it becomes mandatory in 2.0.0 and is
        # the only way to reach an artifact rediscovered from a
        # previous editor session — always pass the SessionId that produced it.
        params = {"SessionId": session_id} if session_id else None
        r = self.session.get(f"{self.host}/uaip/artifacts/{artifact_id}", params=params, timeout=60)
        r.raise_for_status()
        return r.content

client = UAIPClient(token=open("...EditorHttpAuthToken.txt").read().strip())
print(client.execute("UAIP.Core.HealthCheck")["Result"])
```

### 10.3 WebSocket — JavaScript

```javascript
import WebSocket from "ws";
import { readFileSync } from "fs";

const token = readFileSync(".../EditorWsAuthToken.txt", "utf-8").trim();
const ws = new WebSocket("ws://127.0.0.1:8766/");

const pending = new Map();
let nextId = 1;

ws.on("open", () => {
  ws.send(JSON.stringify({
    Type: "Auth",
    ClientProtocolVersion: "1.0",
    Token: token
  }));
});

ws.on("message", (raw) => {
  const msg = JSON.parse(raw);
  if (msg.Event === "Welcome") {
    execute("UAIP.Core.HealthCheck", {}).then((response) => console.log(response));
  } else if (msg.Event === "AuthFailed" ||
             (msg.Event === "ConnectionRejected" && msg.Reason !== "MissingTypeField")) {
    console.error(msg.Event, msg.Reason);
    ws.close();  // the server cannot close the socket
  } else if (msg.Event === "CommandResponse") {
    const cb = pending.get(msg.RequestId);
    if (cb) { pending.delete(msg.RequestId); cb(msg); }
    else    { console.error(msg.ErrorCode, msg.ErrorMessage); }
  }
});

function execute(command, params) {
  return new Promise((resolve) => {
    const id = `req-${nextId++}`;
    pending.set(id, resolve);
    ws.send(JSON.stringify({
      Type: "CommandRequest",
      RequestId: id,
      Command: command,
      Params: params
    }));
  });
}
```

### 10.4 CLI — PowerShell one-shot

Run it from the project root.

```powershell
New-Item -ItemType Directory -Force Saved/UAIP/Requests, Saved/UAIP/Responses | Out-Null
@'
{
  "Command": "UAIP.Editor.Execution.RunAutomationTest",
  "Params":  { "TestName": "MyGame.Smoke.MainMenu" }
}
'@ | Set-Content Saved/UAIP/Requests/cmd.json

# UnrealEditor.exe is a GUI application: `&` would return without waiting, so use Start-Process -Wait.
Start-Process -Wait -FilePath "C:/Program Files/Epic Games/UE_5.8/Engine/Binaries/Win64/UnrealEditor.exe" -ArgumentList @(
    "`"$pwd/MyGame.uproject`"",
    "-uaip-request-file=Saved/UAIP/Requests/cmd.json",
    "-uaip-response-file=Saved/UAIP/Responses/result.json"
)

$result = Get-Content Saved/UAIP/Responses/result.json | ConvertFrom-Json
if (-not $result.Success) {
    Write-Error "$($result.ErrorCode): $($result.ErrorMessage)"
    exit 1
}
```

### 10.5 CLI — stdin-stream wrapper (Python)

```python
import subprocess, json, threading

proc = subprocess.Popen(
    ["UnrealEditor.exe", "MyGame.uproject", "-uaip-stdin-stream"],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE,
    text=True, bufsize=1
)

def read_responses():
    buffer, capturing = [], False
    for line in proc.stdout:
        if "__UAIP_STREAM_READY__" in line:
            print("editor ready")
        elif "__UAIP_RESPONSE_BEGIN__" in line:
            capturing, buffer = True, []
        elif "__UAIP_RESPONSE_END__" in line:
            capturing = False
            yield json.loads("".join(buffer))
        elif capturing:
            buffer.append(line)

threading.Thread(target=lambda: list(read_responses()), daemon=True).start()

proc.stdin.write(json.dumps({"Command":"UAIP.Core.HealthCheck","Params":{}}) + "\n")
proc.stdin.flush()
```

---

## 11. Versioning policy

UAIP follows **semantic versioning** at the command level:

- **Major (1.x → 2.x)**: breaking changes allowed — renamed commands, changed parameter shapes, capability renames
- **Minor (1.0 → 1.1)**: additive only — new commands, new optional parameters, new fields in `Data`. Existing fields stay
- **Patch (1.0.0 → 1.0.1)**: bug fixes only, no schema change

### Stability tiers per command

| `Stability` | Contract |
|---|---|
| `Stable` | Schema is fixed across minor versions. Renames / removals only on major bumps |
| `Experimental` | Schema may change in any release. Treat the schema dump as a snapshot, not a contract |
| `Deprecated` | Keeps working and is not removed as a rule. The only exception is a MAJOR bump after Epic removes the engine API it relies on. `DeprecationMessage` + `MigrationTarget` are populated |

The same contract applies to what a `Stable` command returns, with one exception: a change that masks a value or refuses a call for safety can ship in a minor version when the response marks it, the same version still offers a way to get the result (a capability, an ini setting, the three-layer reveal of a secret value, a step by hand outside the editor that the changelog ⚠️ spells out, or another command or parameter), and the changelog carries ⚠️. See the [safety tightening exception](changelog.md#safety-tightening-exception).

### Capability renames

When a `RequiredCapabilities` entry is renamed, the old name remains a deny-default alias for one minor version cycle (e.g. renamed in 1.2, old alias still recognized in 1.2 and 1.3, removed in 2.0).

### Reading the version

```
uaip_execute(CommandName="UAIP.Core.GetSystemInfo")
```

Returns `UAIPVersion`, `EngineVersion`, `BuildConfig`, plus the `commandCount` reflected by the running editor.

---

## See also

- [Commands Reference](commands.md) — one-line-per-command browsable index
- [Safety & Capabilities](safety.md) — Capability and SafetyPolicy reference
- [Architecture](architecture.md) — internal dispatch path
- [Connection Methods](connections.md) — transport-by-transport setup
- [Scenario Execution](scenario.md) — scenario route conceptual guide
- [Artifacts](artifacts.md) — artifact lifecycle and inline policy
