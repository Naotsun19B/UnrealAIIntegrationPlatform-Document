**[日本語](../ja/architecture.md)** | [Back to README](../../README.md)

# Architecture

This page describes how UAIP is organized internally. If you only want to use UAIP, [Quickstart](quickstart.md) and [Commands Reference](commands.md) are enough. This page is for tools programmers, plugin extenders, and reviewers who need to understand the moving parts.

---

## 1. Layered overview

```mermaid
flowchart TB
    subgraph Clients["External clients"]
        direction LR
        AI["AI clients<br/>Claude Code / Codex / Cursor / …"]
        Tool["Custom tools / CI"]
    end

    subgraph Transports["Transport layer"]
        direction LR
        MCP["MCP Bridge<br/>(uaip-mcp-bridge.exe)"]
        HTTP["HTTP<br/>:8765 / :8767"]
        WS["WebSocket<br/>:8766 / :8768"]
        CLI["CLI<br/>-uaip-request / stdin-stream"]
    end

    subgraph Core["Core layer (UAIPCore)"]
        direction LR
        Auth["Auth + Session"]
        Dispatcher["CommandDispatcher"]
        Policy["FSafetyPolicy +<br/>FCapabilitySet"]
        Registry["CommandRegistry"]
        Artifacts["ArtifactManager"]
    end

    subgraph Domains["Domain layer"]
        direction LR
        EditorDom["UAIPEditor*<br/>Workspace / Observation /<br/>Assets / Blueprint / …"]
        RuntimeDom["UAIPRuntime*<br/>PIE / Observation /<br/>Input / GAS / …"]
        Scenario["UAIPScenario"]
    end

    subgraph UE["Unreal Engine"]
        direction LR
        EngineEd["UnrealEd / Slate /<br/>AssetTools / Sequencer / …"]
        EngineRt["UWorld / GameInstance /<br/>Subsystem / Input / …"]
    end

    AI --> MCP
    Tool --> HTTP
    Tool --> WS
    Tool --> CLI
    MCP --> HTTP

    HTTP --> Auth
    WS --> Auth
    CLI --> Auth

    Auth --> Dispatcher
    Dispatcher --> Policy
    Policy --> Registry
    Registry --> EditorDom
    Registry --> RuntimeDom
    Registry --> Scenario
    Scenario -.->|"re-dispatch<br/>per step"| Dispatcher

    EditorDom --> EngineEd
    RuntimeDom --> EngineRt
    EditorDom -.->|writes| Artifacts
    RuntimeDom -.->|writes| Artifacts
```

The hard rule: **dependencies only flow downward**. The Transport layer doesn't import Domain handlers; Domain handlers don't import Transport. Core sits in the middle.

---

## 2. Module map

| Layer | Modules | Role |
|---|---|---|
| **Core** | `UAIPCore` | Session, capability, policy, command registry, artifact manager. Loaded in every configuration |
| **Shared** | `UAIPEditorShared`, `UAIPRuntimeShared`, `UAIPExecutionShared`, `UAIPArtifacts`, `UAIPWatchdogSupport` | Cross-domain utilities — no commands directly |
| **Transports** | `UAIPTransportHTTP`, `UAIPTransportWS`, `UAIPTransportCLI` | Per-transport listeners; MCP is external to the editor (a standalone bridge executable) |
| **Editor domain** | `UAIPEditor*` (Workspace, Observation, Execution, UIAutomation, Assets, Level, Property, Blueprint, UMG, Material, GameplayTags, GameFeatures, Niagara, Physics, Dataflow, Skeleton, DataTable, AnimBlueprint, SoundCue, BehaviorTree, MetaSound, EQS, Sequencer, StateTree, Curve, PCG, WorldConditions, Conversation, ControlRig, EnhancedInput, GAS, Foliage, WorldPartition, MVVM, Sound, ChaosClothAsset, DataRegistry, EngineManagement, Sandbox, Debugger, PythonExtension) | Editor-side semantic commands. Loaded in `EditorNoCommandlet` phase |
| **Runtime domain** | `UAIPRuntimePIE`, `UAIPRuntimeObservation`, `UAIPRuntimeExecution`, `UAIPRuntimeAssertion`, `UAIPRuntimeWorld`, `UAIPRuntimeGAS`, `UAIPRuntimeInput`, `UAIPRuntimeNiagara`, `UAIPRuntimeEngineManagement` | Runtime / PIE-side commands. Some opt-in to packaged builds for Gauntlet |
| **Scenario** | `UAIPScenario` | Scenario route — independent of `uaip_execute` but reuses `CommandDispatcher` |

For the full registered count, see [Commands Reference](commands.md).

---

## 3. Dependency direction

```mermaid
flowchart LR
    A[Transport] -.->|"submits CommandRequest"| B[Core]
    B -->|"dispatches"| C[Domain handler]
    C -->|"uses"| D[UE Engine APIs]
    C -.->|"writes"| E[ArtifactManager]
    E -.->|"id / path"| B
    B -.->|"CommandResponse"| A
```

- Transport never calls Domain directly.
- Domain never imports another Domain (e.g., `UAIPEditorBlueprint` does not depend on `UAIPEditorMaterial`).
- Cross-domain sharing goes through `UAIPEditorShared` / `UAIPRuntimeShared`.
- `UAIPScenario` is a route alongside `uaip_execute`; it submits steps back through `CommandDispatcher` rather than reaching domains directly.

Circular dependencies are forbidden. UE's `.Build.cs` system enforces this — adding a cycle won't compile.

---

## 4. Command dispatch sequence

```mermaid
sequenceDiagram
    autonumber
    participant Cli as AI client
    participant Br as MCP Bridge<br/>(or HTTP/WS/CLI)
    participant Tr as Transport
    participant Au as Auth + Session
    participant Di as CommandDispatcher
    participant Po as Capability + SafetyPolicy
    participant Re as Registry
    participant Hd as Domain handler
    participant Ar as ArtifactManager

    Cli->>Br: uaip_execute(...)
    Br->>Tr: POST /uaip/commands
    Tr->>Au: validate token, ensure SessionId
    Au-->>Tr: ok (Session loaded)
    Tr->>Di: DispatchAsync(request)
    Di->>Po: IsCommandAllowed(name, session)
    alt denied
        Po-->>Di: CapabilityNotAvailable / PolicyViolation
        Di-->>Tr: error response
        Tr-->>Cli: ErrorCode + ErrorMessage
    else allowed
        Di->>Re: ResolveHandler(name)
        Re-->>Di: handler
        Di->>Hd: Execute(params)
        Hd->>Ar: WriteArtifact(...)
        Ar-->>Hd: ArtifactId
        Hd-->>Di: CommandResponse(Data, Artifacts)
        Di-->>Tr: CommandResponse
        Tr-->>Cli: Success + Data + Artifacts
    end
```

Everything runs on the **game thread by default**. Handlers that need long-running work mark themselves async and post completion back to the game thread before invoking the callback.

---

## 5. Authorization decision flow

```mermaid
flowchart TB
    Start([CommandRequest received])
    A{Command in<br/>SafetyPolicy.DeniedCommands?}
    B{Required Capability<br/>in session?}
    C{Required Capability<br/>in DeniedCapabilities?}
    D{Required SafetyPolicy<br/>flag enabled?}
    E([Execute])
    F1([PolicyViolation:<br/>command blocked])
    F2([CapabilityNotAvailable])
    F3([PolicyViolation:<br/>capability denied])
    F4([PolicyViolation:<br/>policy flag off])

    Start --> A
    A -- yes --> F1
    A -- no --> B
    B -- no --> F2
    B -- yes --> C
    C -- yes --> F3
    C -- no --> D
    D -- no --> F4
    D -- yes --> E
```

Two distinct gates (Capability vs SafetyPolicy) and three result codes (`CapabilityNotAvailable`, `PolicyViolation`, `Success`). The `ErrorMessage` always names the specific capability or flag so the AI / user can fix it without guessing. See [Safety & Capabilities](safety.md).

---

## 6. Session lifecycle

```mermaid
stateDiagram-v2
    [*] --> Spawning: client sends first request<br/>with new SessionId
    Spawning --> Active: Session record created
    Active --> Active: subsequent commands<br/>share session state
    Active --> GC: EndSession or TTL expiry
    GC --> [*]: artifacts marked for cleanup
```

A session is the unit that owns:
- A command log (persisted; subject to `MaxCommandLogEntries`)
- A key-value context map shared between the commands run within it
- The name of the role it is bound to, once a role-bearing request has resolved one (unset otherwise — see [Safety & Capabilities → Roles](safety.md#roles-layer-15))
- An artifact subfolder, namespaced by its `SessionId` (`Saved/UAIP/<SessionId>/`)

A session does **not** cache a capability set of its own. The effective set used by dispatch and discovery is computed on demand — the process-wide set (Layer 1), narrowed by the session's bound role if any (Layer 1.5) — so a `ReloadCapabilities` call or a fresh role binding is reflected immediately without invalidating anything on the session. Likewise, rate limiting for routes such as scenario submission is a process-wide gate (one scenario running at a time across the whole editor), not a per-session counter.

Anonymous sessions (no `SessionId` passed) get an auto-generated ID — `MCP-Anonymous-<guid>` over the MCP transport — fine for one-off calls, but per-task sessions make artifacts easier to find. A command that hands back an identifier to be polled later refuses an anonymous session outright, because a fresh one is created per call and the identifier could never be looked up again: the asset audit job commands and the trace analysis ones both require an explicit `SessionId`.

---

## 7. Artifact lifecycle

A command that produces output (capture, dump, log, report) writes one or more **artifacts** to `Saved/UAIP/<SessionId>/` and returns artifact IDs in the response. Clients fetch the content by ID, which gives every transport the same handling. A command response also carries each artifact's `FilePath`, a path inside the editor's save directory, but it is informational: resolve artifacts by ID rather than reading that path, since a remote client cannot reach it. Scenario step results carry IDs only.

A successful response carries its result in `Result`, in an artifact, or in both; artifacts are the auxiliary way to carry a result too large for the response body. A failed response can also carry an artifact that holds the reason or evidence. When a command could not save an artifact it does not require, the response stays successful and `Result.ArtifactsNotSaved` (an array of `Reason`) says why.

See [Artifacts](artifacts.md) for the on-disk layout, inline-vs-fetch behavior, and per-type policies.

---

## 8. Editor lifecycle (managed by the bridge)

```mermaid
sequenceDiagram
    participant Cli as AI client
    participant Br as MCP Bridge
    participant Ed as UE Editor

    Cli->>Br: first uaip_execute(...) (stdio)
    alt editor not running
        Br->>Ed: spawn editor as child process
        Br->>Br: wait for the loopback HTTP endpoint
    end
    Br->>Ed: forward request via HTTP /mcp (127.0.0.1)
    Ed-->>Br: HTTP response
    Br-->>Cli: response (stdio)

    Note over Br,Ed: bridge keeps editor alive between calls

    alt editor crashes / hangs
        Br->>Br: detect (crashmarker / dropped conn / 30s no response)
        Br->>Ed: relaunch (up to 3× per 60s)
    end
```

The AI client ↔ Bridge link is MCP over stdio; the Bridge ↔ UE Editor link is **loopback HTTP**.

The bridge owns the editor process lifecycle so clients don't need to. AI clients **must not** call `taskkill` / `Stop-Process` — that takes down editors of other projects too. Use `UAIP.Workspace.RestartEditor` instead. See [Troubleshooting → MCP appears stuck](troubleshooting.md#mcp-appears-stuck--should-i-kill-the-editor).

---

## 9. Extension points

UAIP exposes extension hooks so projects can publish their own commands to AI agents without forking the plugin. The main building blocks for adding custom commands are:

- **`ICommandProvider`** — the provider (command group) interface. Register a provider with `CommandRegistry` at module startup to expose commands under your own namespace. Provider implementations also declare each command's name, required capabilities, `IsReadOnly` flag, and other metadata.
- **`ICommandHandler`** — the per-command implementation. Your business logic goes in `Execute(Params)` and returns a `CommandResponse`. Handlers are dispatched through the provider you registered.

With these two, custom commands appear to AI clients exactly like built-in ones: same `uaip_execute` invocation, same schema discovery, same capability check, same artifact contract. Whenever you want to make a project-specific asset or in-house tool accessible to AI, implementing these two interfaces is the standard starting point.

**Keeping sensitive values out of records.** A handler can name the values UAIP must not pass to its records — the completion notification, audit records and logs — while the caller still receives them: `GetSensitiveParamKeys()` returns top-level parameter names, and `GetSensitiveResponseDataPaths()` returns positions in the response `Data` as dot paths in which `[]` stands for every element of an array (`Token`, `Items[].Secret`). Both must return a fixed list. See [Sensitive values and where they are masked](commands.md#sensitive-values-and-where-they-are-masked) for the syntax and the rules.

**Writing values in an extension.** Declare every write value in `GetConditionallySensitiveParamPaths()` as a fixed path through the parameter schema, including nested fields such as `Modifiers[].Params`. Use `GetSensitiveParamKeys()` for top-level parameters that must always be hidden. A handler with a top-level boolean `AllowMaskPlaceholderValue` and neither declaration gets a warning at registration. UAIP masks all recorded parameters, the result and the error message. An invalid conditional path has the same effect. Returning a path outside the declaration for a particular call causes that call to be refused.

To keep verified values in records, use `FWriteSecrecyVerdict` from `UAIPRuntimeShared`. Call `Add()` for each judgement, call `MarkAllSentValuesJudged()` only after checking every value sent, then call `ApplyTo()` on the response. At least one judgement is required and all must be `NotSecret`. Never quote values or messages that can contain them in your own logs or artifacts. UAIP cannot detect every missing declaration, especially when the handler omits `AllowMaskPlaceholderValue` or declares only unrelated parameters.

> ⚠️ **Breaking change — `GetSensitiveResponseDataKeys()` was renamed `GetSensitiveResponseDataPaths()`** (see the [Changelog](changelog.md)). Rename your override and keep the values: a top-level field name is a valid path as it is. **A function still named `GetSensitiveResponseDataKeys()` that is not marked `override` can compile without an error and is then never called, so nothing it declared is masked any more.** Mark every override with `override` so that the compiler reports the old name.

**Declaring required safety flags.** `ICommandHandler` provides two virtual functions for this. By default, a command requires no safety flags and its requirements do not vary with arguments, so handlers that override neither continue to work unchanged. However, UAIP does not evaluate a safety flag for a command unless the command declares it.

- `GetRequiredSafetyFlags()` returns the flags every call to the command needs (`ESafetyPolicyFlag`, using the same names as the ini keys such as `DisableSave` or `AllowLogDump`). UAIP evaluates them before calling `IsAvailable()` and `Execute()`, so do not check the same flag again in `Execute()`. The default is an empty array.
- `GetRequirementsResolver()` returns an `ICommandRequirementsResolver` for commands whose requirements depend on their arguments. The default is `nullptr`.

`IsAvailable()` still exists and is evaluated after the declared flags.

**Requirements that depend on the arguments.** An `ICommandRequirementsResolver` provides `GetConditionalRequirements()`, which lists the capabilities and flags the resolver may add, and `Resolve(Params, DeclaredRequirements)`, which returns the requirements for a single call. The fixed declaration represents the minimum any call requires, so a resolver only adds to it. Follow these rules:

- Decide from the arguments alone. Do not read settings, assets, or editor state. The resolver may run while the editor is busy, so keep it lightweight.
- Declare everything the resolver may do. Add only capabilities and flags listed in `GetConditionalRequirements()`, and use only registered capability names. Returning a refusal requires `bMayRefuse`. Relaxing a read-only or play-session restriction requires `bMayRelaxReadOnly` or `bMayRelaxPlaySession`.
- A command declared read-only must never resolve to a write or an always-refused call.
- Inspect only the arguments that determine requirements; leave all other validation to the schema and the handler. A malformed deciding argument causes the call to return `InvalidParams`.
- Do not log argument values.

`DescribeCommand` reports the declaration as lower bounds, as described in [Commands Reference](commands.md#requirements-that-depend-on-the-arguments).

Capabilities of your own:

- Register each one with `FCapabilityRegistry` together with its default policy, not only by listing it on commands.
- To rename one, register the new name with `RegisterWithAliases(Name, DefaultPolicy, Aliases[, OwnerId])`. The former names keep working in operators' settings.
- 2.0.0 renames the built-in capabilities and their C++ constants. See the developer notes in the [changelog](changelog.md#uaip-plugin-200--unreleased) and the [table of names](safety.md#renamed-capabilities-in-200).

Other hooks:

- **Python `@uaip_command`** — register a Python function as a UAIP command (requires `PythonScriptPlugin` + `PythonExtensionLoad` capability)

Project-specific extensions go in **separate plugins or modules**, not in the UAIP source tree. This keeps `git pull` clean when UAIP is updated.

---

## 10. Where to read next

| If you want to… | Read |
|---|---|
| Author a new command | [Commands Reference](commands.md) (for naming) + the source of an existing handler in the relevant `UAIPEditor*` module |
| Understand auth in depth | [Safety & Capabilities](safety.md), [Security](security.md) |
| Understand scenario internals | [Scenario Execution](scenario.md) |
| Understand artifact storage / fetch | [Artifacts](artifacts.md) |
| Look up a term | [Glossary](glossary.md) |
