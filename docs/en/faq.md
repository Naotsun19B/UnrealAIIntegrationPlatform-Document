**[日本語](../ja/faq.md)** | [Back to README](../../README.md)

# FAQ

## General

### What is UAIP for, in one sentence?

It lets AI agents drive, observe, and verify the UE Editor and Runtime over a structured, capability-gated API — instead of brittle coordinate-clicking or scripting against private UI internals.

### Who is the typical user?

- **AI-first developers** who want their Claude Code / Codex CLI / Cursor / Windsurf / Copilot session to actually touch the editor (open assets, edit Blueprints, run PIE, take screenshots).
- **QA / test automation engineers** who want LLM-driven smoke tests, PIE assertions, and capture-based regression evidence without writing every test by hand.
- **Tools programmers** building higher-level workflows on top of a stable command surface instead of reverse-engineering UE editor menus.

### How is this different from Python scripting in UE?

Python is just one automation surface. UAIP exposes **semantic commands** with declared parameter schemas, required capabilities, and uniform artifact output — across MCP, HTTP, WebSocket, and CLI. Python scripting (via `RunEditorPythonScript`) is also available but bypasses the capability/policy layer, so it's only recommended when no registered command covers your need.

### Is the demo limited in time?

No — the demo is feature-limited (no editor editing, no HTTP/WS/CLI, capture watermark), not time-limited. Use it indefinitely.

---

## Demo vs Pro

### Which should I start with?

Start with the **demo**. It covers observation, PIE control, scenarios, UI automation, and assertions — enough to evaluate whether the integration model works for you.

Upgrade to **Pro** when you need: editor editing (Blueprint / Level / Assets / Material / …), runtime world editing (Spawn / GAS / Input injection / …), HTTP / WebSocket / CLI transports, or Python script execution.

See [Demo Version Guide](demo.md) for the full comparison table.

### Can I run both in one project?

No — they share the same plugin path. Replace one with the other; the `DefaultUAIP.ini` capability set is what differs.

### Why does demo capture have a watermark?

To make demo-version screenshots clearly identifiable as such. Captures are commonly shared as review or test evidence, so the origin needs to be obvious. The watermark is not present in the Pro version.

---

## Setup & connection

### Does the bridge keep the editor running between calls?

Yes. The MCP Bridge starts the editor on the first call, keeps the connection alive, and detects crashes / hangs to auto-restart (up to 3 restarts per 60 s, then it bubbles the error to the AI). You don't manage the editor lifecycle manually — see [MCP Bridge Usage](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/usage.md).

### Why doesn't `-uaip-http-enable` work in the demo?

The demo binary is **MCP-only**. The HTTP / WebSocket / CLI flags are silently ignored. This is enforced at module-load time, not by stripping the flag handlers. Pro removes the restriction.

### Can I run UAIP on macOS / Linux?

UAIP v1.0 is **Windows (Win64) only** — the `.uplugin`'s `PlatformAllowList` is locked to `Win64`. macOS / Linux support is on the roadmap as a future consideration but is low priority, with Linux scheduled even later than macOS.

### How do I authenticate?

- **MCP**: no auth (the bridge runs locally).
- **HTTP / WebSocket (Pro)**: a 32-char Bearer token is generated at startup and saved to `Saved/UAIP/EditorHttpAuthToken.txt` / `EditorWsAuthToken.txt`. Pass it in the `Authorization` header (HTTP) or in the first frame (WebSocket). Use `-uaip-http-no-auth` / `-uaip-ws-no-auth` for dev only. Connections are localhost-only by design.

---

## Capabilities & safety

### Why is `AddBlueprintVariable` returning `CapabilityNotAvailable`?

Editing capabilities (`BlueprintEdit`, `BlueprintVariableEdit`, etc.) are **DefaultDenied**. Add them to `Config/DefaultUAIP.ini`:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=BlueprintEdit
+AllowedCapabilities=BlueprintVariableEdit
+AllowedCapabilities=BlueprintGraphEdit
```

Then restart the editor, or — if `AllowCapabilityReload=True` is set — call `UAIP.Core.ReloadCapabilities`.

### What's the difference between Capability and SafetyPolicy?

- **Capability** is per-command, per-session authorisation (e.g., this session can edit Blueprints).
- **SafetyPolicy** is a process-wide gate that can deny entire categories regardless of capability (e.g., read-only mode rejects every write). SafetyPolicy is configured by the operator and cannot be lifted by the AI at runtime.

Full reference: [Safety & Capabilities](safety.md).

### Why is `PressKey` rejected even after I added `EditorKeyboardInputInject`?

`PressKey` also requires the SafetyPolicy switch `AllowKeyboardInput=True` (deny-by-default at process level). Modifier keys (Ctrl/Alt/Shift/Cmd) additionally require `AllowKeyboardModifierInput=True`. The capability gates *which sessions can ask*; SafetyPolicy gates *whether the request is accepted at all*.

### Why is `ClickWidget` (or `InputText`, `FillForm`, `AcceptDialog`, …) refused with `CapabilityNotAvailable`?

The commands that act on the editor UI need `EditorUIAutomationExecute` as well as `EditorUIAutomationControl`, and `EditorUIAutomationExecute` is DefaultDenied. Add this line under `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini` and restart the editor (or call `ReloadCapabilities`):

```ini
+AllowedCapabilities=EditorUIAutomationExecute
```

Granting it allows arbitrary code to run, and it reaches every session that no role excludes; read [Safety & Capabilities](safety.md#editor-operations) first. `RunEditorUtilityBlueprint` is the same kind of case with `EditorUtilityBlueprintExecute`.

### Does UAIP's safety cover the official MCP server of UE 5.9?

No. UAIP's capabilities and Safety Policy apply only to what goes through UAIP. On UE 5.9 the editor starts its own MCP server by default, with no authentication, and UAIP cannot stop it. See [Security Model → UE 5.9 official MCP server](security.md#ue-59-official-mcp-server) for what it exposes and how to turn it off.

### Can I make the editor effectively read-only for the AI?

Yes. Set `ReadOnly=True` in `[UAIP.SafetyPolicy]`. Mutating commands return `PolicyViolation` regardless of capability set. Useful for evaluation / sandbox environments.

The one exception is `ShutdownEditor` / `RestartEditor`, which stay callable under `ReadOnly=True`: they write no project data, and refusing them would leave no way to shut that editor down or restart it through UAIP. See [Safety & Capabilities](safety.md#readonly-and-the-editor-lifecycle-commands) for the detail and for how to block them anyway.

---

## Workflow

### Should I call `uaip_execute` repeatedly or build a scenario?

If you'd call `uaip_execute` two or more times to do one logical thing, switch to `uaip_run_scenario`. Scenarios give you:
- Ordered execution on the game thread (no interleaving)
- Abort-on-failure / retry / per-step timeout as declarative options
- All artifacts bundled in one response
- A wall-clock watchdog per scenario (up to 1800 s)

See [Scenario Execution](scenario.md) for the full spec and [Cookbook](cookbook.md) for templates.

### Where are screenshots / dumps saved?

Under `<YourProject>/Saved/UAIP/<SessionId>/` — split into `Screenshots/`, `Dumps/`, `Logs/`, `Reports/`. The exact path is internal to the server; AI clients receive artifact IDs and read files via the bridge or the editor's HTTP artifact endpoint. See [Artifacts](artifacts.md).

### How do I get the AI to verify a UI state without me looking?

Use a capture command (`CaptureActiveWindowImage`, `CaptureGraphViewportImage`, `CaptureEditorTabImage`) followed by reading the resulting PNG. The AI client's file-read tool can display the image in context. For structural state, prefer `DumpEditorState` / `DumpSlateTree` — JSON is cheaper than pixel inspection.

### Do I need to write `UAIP.` prefixes when calling commands?

Yes, command names are fully-qualified. `HealthCheck` returns `CommandNotFound`; you need `UAIP.Core.HealthCheck`. Use `uaip_list_commands(ProviderPrefix="UAIP.Core")` if you're unsure of the full name.

---

## CI / production usage

### Can I run UAIP in CI?

Technically yes, via the CLI transport (Pro). See [Cookbook recipe 7](cookbook.md#7-run-automation-tests-from-ci-pro). Practically: editor startup is slow (30–90 s in CI), the demo doesn't support CLI, and richer CI primitives (cook, package, validation) are still on the roadmap.

### Can multiple AI agents share one editor?

Yes, multiple sessions can connect to the same editor, but by default only one command runs at a time — the limit is enforced by the **transport** (a single in-flight command slot), not by the dispatcher itself. While one session's command is still in flight, every other session's command is refused outright with `TooManyRequests` (there is no queueing), and the caller is expected to retry. Concurrent scenario submissions are rejected the same way; only one scenario can run at a time.

The single-slot limit hurts most when a command just *waits* rather than changes anything — a session watching for a human to finish an interaction, or waiting on a shader compile, can hold that slot for minutes and block every other session for the whole time. Set `[UAIP.Transport].AllowConcurrentPassiveWaits=True` in `Config/DefaultUAIP.ini` (HTTP / MCP only) to let those specific wait commands run without holding the slot — see [Configuration → `[UAIP.Transport]` concurrency](config.md#uaiptransport--passive-wait-concurrency-off-by-default). State-changing commands still run one at a time regardless of this setting; that part is unaffected because parallel edits to the same editor would be non-deterministic to unwind.

If you need genuinely parallel editing work (not just parallel waiting), use separate editors / projects instead — this setting does not enable that.

### Does UAIP affect packaged builds?

The demo and Pro plugins both load only in editor configurations by default. The runtime modules (`UAIPRuntime*`) can be opted into packaged builds for Gauntlet / runtime observation, but the editor modules (`UAIPEditor*`) are not packaged.

---

## Reporting bugs / contributing

### Where do I report issues?

Open an [issue](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-Document/issues) on this repository with:
- UE version (5.7 / 5.8 / 5.9 + minor)
- Demo or Pro
- Command + parameters that failed
- `ErrorCode` and `ErrorMessage` from the response
- Editor crash log if applicable (`Saved/Crashes/`)

### How do I propose a new command?

File an issue describing the use case. Roadmap candidates are tracked in the [Roadmap](roadmap.md).

### Are pull requests accepted?

Yes. The author reviews PRs and may modify them for code style or implementation details before merging. Opening an Issue beforehand to align on direction is encouraged.
