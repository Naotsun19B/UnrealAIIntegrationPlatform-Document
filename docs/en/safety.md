**[日本語](../ja/safety.md)** | [Back to README](../../README.md)

# Safety & Capabilities

UAIP applies per-command authorization in four layers. Understanding the layers helps you diagnose errors quickly and configure the right permissions for your workflow.

---

## Authorization layers

| Layer | Mechanism | Scope | Error on failure |
|---|---|---|---|
| 1 | `FCapabilitySet` — the process-wide capability set computed once at editor startup from SafetyPolicy | Process-wide (shared by every session) | `CapabilityNotAvailable` |
| 1.5 | `FRoleGate` — a deny-only downgrade bound to the session, resolved from an optional role token | Per-session (only narrows what Layer 1 already grants; can never add a capability) | `CapabilityNotAvailable` |
| 2 | `FSafetyPolicy` bool switches / `DeniedCapabilities` | Process-wide, immutable at runtime | `PolicyViolation` |
| 3 | Route-specific opt-in (e.g. scenario route) | Process-wide | `PolicyViolation` |
| 4 | `ICommandHandler::IsAvailable()` — a per-command, per-process self-report of whether the handler can actually run right now, evaluated after Layers 1–3 pass | Per-command (each handler answers for itself; not a session- or process-wide switch) | `AbilityUnavailable` for an environment- or build-related cause, `PolicyViolation` for the one cause that is a SafetyPolicy flag (see below) |

Layer 1 is **not** per-session — it is one capability set that every session shares, fixed at startup (or refreshed process-wide by `ReloadCapabilities`). Layer 1.5 is the only layer that varies per session: when the editor is configured with roles (see [Roles](#roles-layer-15) below) and a session is bound to one, that role's deny list is intersected with Layer 1's set for that session only. A session with no role bound behaves exactly like Layer 1 alone.

There is one exception to "a missing required capability returns `CapabilityNotAvailable`": creating a MetaHuman character (`MetaHumanAssetCreate`) or a Control Rig Blueprint (`ControlRigBlueprintCreate`) through `CreateAsset`. Those two are judged by an interceptor that stops the creation, so they return `PolicyViolation` both when the capability is merely not granted and when it is denied through `DeniedCapabilities` (the latter without advice to grant it, since a grant would not lift a denial). A role that denies `ControlRigBlueprintCreate` is refused with `PolicyViolation` as well, as described below.

Layer 4 is a different kind of check from Layers 1–3, and it's worth keeping that distinction clear: Layers 1–3 all gate on **what this session or process is allowed to do**, and every one of their rejections is fixed by an operator flipping a switch (a capability, a SafetyPolicy flag, a launch flag). Layer 4 gates on **whether the handler can do its job at all right now**, independent of permission — most of the reasons it fails (wrong engine version, a build configuration that excludes the command, missing infrastructure, an API the engine or a Toolset target never exposed) have **no ini flag or capability grant that fixes them**; see [API Reference → `UnavailableDetail`](api.md#65-command-availability-fields) for the full breakdown. The one exception is a handler gated behind a deny-by-default SafetyPolicy flag (`UnavailableDetail: SafetyPolicyDisabled`) — that one *is* fixed the same way a Layer 2 rejection is, by setting the flag in `Config/DefaultUAIP.ini` and restarting, which is why it alone maps to `PolicyViolation` rather than `AbilityUnavailable`.

```mermaid
flowchart TB
    Cmd([CommandRequest])
    L1[Layer 1: Process Capability Set]
    L15[Layer 1.5: Role Gate<br/>deny-only, session-bound]
    L2[Layer 2: SafetyPolicy + DeniedCapabilities + DeniedCommands]
    L3[Layer 3: Route opt-in flags]
    L4[Layer 4: ICommandHandler::IsAvailable&#40;&#41;<br/>per-command self-report]
    Exec([Execute on game thread])

    Cmd --> L1
    L1 -- "missing required capability" --> E1([CapabilityNotAvailable])
    L1 -- ok --> L15
    L15 -- "capability denied by the session's role" --> E15([CapabilityNotAvailable])
    L15 -- ok --> L2
    L2 -- "capability denied / ReadOnly / DisableSave / etc." --> E2([PolicyViolation])
    L2 -- ok --> L3
    L3 -- "route flag not set at launch" --> E3([PolicyViolation])
    L3 -- ok --> L4
    L4 -- "environment/build cause (no ini flag fixes it)" --> E4a([AbilityUnavailable])
    L4 -- "SafetyPolicy flag off (SafetyPolicyDisabled)" --> E4b([PolicyViolation])
    L4 -- ok --> Exec

    style E1 fill:#fdd
    style E15 fill:#fdd
    style E2 fill:#fdd
    style E3 fill:#fdd
    style E4a fill:#fdd
    style E4b fill:#fdd
```

`AllowedCapabilities` and `DeniedCapabilities` interact at Layer 1 / 2 with **deny-wins** semantics:

```mermaid
flowchart LR
    Reg[Module-registered capabilities] --> Allow{"AllowedCapabilities<br/>list"}
    Allow -- "in list" --> Active(Active in the process capability set)
    Allow -- "not in list" --> S1{"DefaultAllow?"}
    S1 -- yes --> Active
    S1 -- no --> X1(Inactive)
    Active --> Deny{"DeniedCapabilities<br/>list?"}
    Deny -- "listed" --> Final([Layer 2 rejects: PolicyViolation])
    Deny -- "not listed" --> OK([Layer 2 passes])
    style Final fill:#fdd
    style OK fill:#dfd
```

---

## Roles (Layer 1.5)

A role narrows the process-wide capability set (Layer 1) for the sessions bound to it. Roles are **deny-only**: a role can only take capabilities away from what the process already grants — it can never add one the process doesn't have. This makes privilege escalation through a role definition structurally impossible, not just discouraged by convention.

Roles are for running several AI agents against the same editor with different levels of trust — for example, an implementer agent that can edit assets and a reviewer agent that should never call a mutating command, even by mistake.

### Defining roles

Add one `+Role=` line per role to `[UAIP.Roles]` in `Config/DefaultUAIP.ini`:

```ini
[UAIP.Roles]
+Role=(Name="reviewer", DeniedCapabilities=("BlueprintEdit","AssetCreate","AssetDelete","ActorEdit"))
+Role=(Name="implementer", DeniedCapabilities=())

; Only needed if you also rely on a transport that cannot carry a role identity — see below.
; AllowRoleBlindTransports=False
```

- `Name` must match `[A-Za-z0-9_-]{1,64}` and be unique within the section. An invalid or duplicate entry is rejected at editor startup (the offending line is skipped and logged as an error) rather than silently accepted.
- `DeniedCapabilities` may be empty (`DeniedCapabilities=()`) for a role that denies nothing.
- Leaving `[UAIP.Roles]` with zero `+Role=` lines keeps the role feature **fully disabled** — every session keeps the unmodified process-wide capability set, exactly as before this feature existed.

### How a session gets bound to a role

A role is never inferred from `SessionId` — that value is a caller-supplied string over MCP and HTTP, so it can't be trusted as an identity. Instead:

- Only **MCP-mode** requests (`-uaip-mcp-enable`) can carry a role, via `Authorization: Bearer <role-token>`.
- The editor generates one token per defined role at startup and writes it to `Saved/UAIP/Roles/<RoleName>.token` (not committed to source control, same handling as the existing HTTP/WS auth tokens).
- The MCP Bridge's `config.json` supplies `role_name` (and reads the matching token from that file automatically) or, alternatively, `role_token` directly when the token is provisioned some other way. Both have environment-variable overrides, `UAIP_ROLE_NAME` and `UAIP_ROLE_TOKEN`. Leaving both empty sends requests exactly as they were before roles existed.
- The first request bearing a given `SessionId` binds that session to the resolved role; every later request for the same `SessionId` is checked against that binding, and a mismatched role is rejected — a session's role never changes mid-connection.

Because roles are configured per MCP client connection (in that client's own bridge config) rather than per request, they compose naturally with one bridge process mapping to one UAIP session — see [Session lifecycle](architecture.md#6-session-lifecycle) in Architecture.

### Transports that can't carry a role

WebSocket, CLI, and the FullHTTP mode of the HTTP transport authenticate with a single shared secret and have no way to identify a role. Once `[UAIP.Roles]` defines at least one role, those transports **refuse to start by default** — starting them would let anyone connecting through one bypass every role restriction silently. Set `AllowRoleBlindTransports=True` to start them anyway; a warning is logged at startup for each affected transport so the bypass stays visible, and commands issued through it run with the unrestricted process-wide capability set.

### How role restrictions surface to a client

- `uaip_list_commands` omits role-denied commands from its default response, the same way it omits any other unavailable command, and counts them under `HiddenReasons.RoleRestricted` (see [Commands Reference → discovery filters](commands.md)).
- `uaip_describe_command` still shows a role-denied command, with `UnavailableReason: "RoleRestricted"`.
- `uaip_query_capabilities` reflects the session's role-narrowed set in its `Capabilities` field, not the full process set — so a capability a role denies never shows up as "available" to a session bound to that role. Its `RegisteredCapabilities` catalog (requested with `IncludeUnavailable: true`) is **not** narrowed: it names every capability the loaded modules declare, with `IsGranted: false` on the ones this session cannot use. That is deliberate — a client has to be able to see that a capability exists in order to ask an operator for it, or to understand why a command it expected is missing. Only names and default policies appear there; a role still denies the operation itself.
- Calling a role-denied command returns the same `CapabilityNotAvailable` error code as a missing process capability, but `ErrorMessage` names both the role and the capability, so the remediation reads differently: a missing process capability is fixed by an operator enabling it, while a role restriction is fixed by not performing that operation under that role — there is nothing to enable.

---

## What this protects against (and what it doesn't)

Both Layer 1.5 (roles) and the token authentication that identifies a role exist to prevent **accidents**, not to hold up against an adversary. There is no way to keep credentials secret from an AI agent running under the same user account on the same machine: a token written to a file can be read, one written to an environment variable can be read from the process environment, and one written to a config file can be read from that file. This is a known, permanent limitation — not a bug to be fixed later.

| Attempted action | Effect |
|---|---|
| Retrying with a different `SessionId` | **Prevented.** The MCP Bridge overwrites every `SessionId` with the one it minted for its own connection, so an MCP client cannot express a different session at all |
| Omitting `SessionId` to fall back to an anonymous session | **Prevented.** The bridge injects its session ID on every forwarded call |
| Connecting through a transport that cannot carry a role identity (WS / CLI / FullHTTP) | **Prevented by default** once at least one role is defined — those transports refuse to start (see [Roles](#roles-layer-15) above). An operator can opt back in with `AllowRoleBlindTransports=True`; doing so makes the bypass visible in the startup log, not undone |
| Pointing an MCP client at a different bridge instance / a different token | **Not prevented technically.** Whether this is possible depends entirely on operating-system file permissions — specifically, whether the AI agent can edit the MCP client's own configuration file. If an agent has broad file-system access, this assumption does not hold automatically |
| Calling `POST /mcp` directly with `curl` or a raw HTTP client | **Not prevented.** Token authentication rejects requests with no token or the wrong one, but an agent that can read the token file can construct a valid request |
| Going around UAIP entirely (a Python script, an Editor Utility Widget, …) | **Not prevented.** Outside UAIP's authorization stack by definition |

What this feature does provide:

1. **An explicit boundary.** Working around it stops being an accident and becomes a deliberate action — one that requires reading a token file, editing a bridge config file, or launching a client another way.
2. **Observability.** Authentication failures, role-binding mismatches, and role-restricted dispatch rejections are all logged as warnings, so bypass attempts (accidental or deliberate) are visible after the fact.

---

## Unreal Engine’s official MCP server

Unreal Engine’s `ModelContextProtocol` plugin runs a separate server from the UAIP MCP Bridge. **UAIP Safety Policy does not apply to requests sent to the official server.** If you do not use it, stop it and check its startup settings, launch arguments and any external process that starts it.

On UE 5.9 the official server starts with the editor by default, with no authentication, and another client on the same machine can reach shell commands through it. UAIP cannot stop it and adds no new DefaultDenied capability for it. What it exposes and how to stop it: [Security Model → UE 5.9 official MCP server](security.md#ue-59-official-mcp-server).

### Startup warnings on Win64

Builds with this integration check the official server in the same process once during startup. This covers games (including `-game`), dedicated servers, commandlets and processes that cannot render (such as `-nullrhi`). Server and Client targets can include the plugin through engine defaults. Whether the server starts automatically, explicitly or under external management, a positive check produces at most one `LogUAIPCore` warning per process, including during automated tests.

**UE 5.9** reports a listener. The official server has no authentication.

```text
Unreal Engine's official MCP server reports that it is listening. This server has no authentication. UAIP Safety Policy does not apply. If unused, stop the server and disable its launch mechanism.
```

**UE 5.8** reports a valid HTTP router even if the listener failed to start. Verify the listener separately.

```text
Unreal Engine's official MCP server has a valid HTTP router. Listening is unverified. UAIP Safety Policy does not apply. If unused, stop the server and disable its launch mechanism.
```

The regular graphical editor keeps its existing notification and fallback log. Suppressing the notification, temporarily losing the UI or using `-RenderOffScreen` alone does not trigger this warning.

**No warning does not guarantee safety.** The check can miss a server that starts later. It also stays silent if the integration is absent or the official plugin is unavailable, disabled or unloaded. Logging settings can hide warnings. Check the build configuration, the official server’s startup log and its current listening state.

### Relinking precompiled Game objects

On UE 5.8 and 5.9, the build stops before linking if the official MCP plugin’s inclusion differs from the precompiled Game build or if UAIP cannot verify `Config/OfficialMcpBuild.json`. The build error identifies the target and reason. Place the UAIP plugin source under your project’s `Plugins` directory and rebuild with the project’s settings. This check does not apply when loading editor DLLs.

## Capability reference

Each command declares the capabilities it requires. A command runs only when the process holds every required capability (Layer 1) and, if the session is bound to a role, that role doesn't deny any of them (Layer 1.5). Capabilities are either **DefaultAllow** (granted automatically) or **DefaultDenied** (must be explicitly enabled in `Config/DefaultUAIP.ini`). 2.0.0 renames 102 capabilities and keeps their old names working; see [Renamed capabilities in 2.0.0](#renamed-capabilities-in-200).

Capabilities marked 🧩 require an optional plugin. On an editor build (source or the Fab-distributed Pro binary alike), the capability is registered whenever the plugin **exists in the engine you're running** — the project's `.uproject` no longer has to declare it, and no rebuild is needed. What still matters is whether the plugin is **enabled**: if it is disabled, the capability is never registered and commands that require it return `CommandNotFound` — enable the plugin and restart the editor to pick it up. If the plugin genuinely is not present in this engine version at all, enabling it isn't possible and `CommandNotFound` says so instead. A `CompiledOut` integration is one whose code was not built into the binary: the build did not find its plugins enabled, or the engine version is older than the integration supports; in the latter case `MissingPlugins` is empty and the `Remedy` names the minimum engine version. In a packaged game the integrations that are built in depend on the build configuration. A Shipping game is unchanged: only the integrations whose plugins the project's `.uproject` enables are built in. A game that is not Shipping (Development, DebugGame, Test) builds in every integration whose plugin exists, so with UAIP installed in the engine (for example from Fab) the integrations work with the plugins your project has enabled. What the package can use is limited to those plugins, because a plugin the project has not enabled is not in the package. With UAIP installed in the engine as prebuilt binaries, an `"Enabled": false` entry for such a plugin in the `.uproject` does not keep its integration out of a non-Shipping build, and the build logs a Warning; to make that entry take effect, place UAIP in the project's `Plugins` folder so it is compiled with the project. The GameplayAbilities and CommonUI integrations are the exception: a non-Shipping game builds them in only as Shipping does, with UAIP in the project's `Plugins` folder and the plugin enabled in the `.uproject`, because those plugins register native gameplay tags at startup even while disabled (CommonUI also looks for its own content) and fail ensures in a game that does not enable them. Prebuilt binaries assume the standard set of plugins of an engine of the same version as the one they were built against. Either way, `UAIP.Core.ListIntegrations` reports every optional integration's state and what to do about it in one call, and a `CommandNotFound` response for a command that belongs to one of them names the integration and its remedy directly.

### Finding out which capabilities exist

`QueryCapabilities` answers two different questions in one response, and it is worth keeping them apart:

| Field | Question it answers |
|---|---|
| `Capabilities` | **What can this session use right now?** The effective set — the process capability set, minus anything `DeniedCapabilities` removes, minus anything the session's bound role denies |
| `RegisteredCapabilityCount` / `UngrantedCapabilityCount` | **How much is there, and how much of it can't this session use?** Always returned, including when both are what you hoped — so "nothing is ungranted" never has to be guessed from a missing field |
| `RegisteredCapabilities` | **What exists at all?** Every capability the loaded modules have declared, whether or not this session holds it. Each entry carries `Name`, `DefaultPolicy` (`Allowed` or `Denied`) and `IsGranted` (plus `UnavailableReason: "NotInThisEdition"` on a capability the running edition does not ship; see [Capabilities the demo build does not ship](#capabilities-the-demo-build-does-not-ship)) — so a name present here with `IsGranted: false` is one to ask an operator to enable, unless it carries `UnavailableReason`: no grant changes that. **Returned only when you pass `IncludeUnavailable: true`** |

The catalog is **opt-in**, for the same reason `uaip_list_commands` hides unavailable commands by default: it runs to well over a hundred entries in a normal editor, and this is the command you are told to call first. Pass `IncludeUnavailable: true` to receive it. What is *not* optional is knowing it is there — the two counts come back on every call, so a session that never opts in still learns how many capabilities it does not hold, and can then ask for the list.

**"What would an operator have to enable?" is answered from `RegisteredCapabilities` alone**: those are the entries whose `DefaultPolicy` is `Denied`, leaving out any that carries `UnavailableReason` (no grant enables it). The response carries no separate list of them, deliberately — it would repeat names already in the catalog without adding anything.

The catalog matters because a DefaultDenied capability is invisible to the effective set by definition. For most of them that is not a problem — they appear in some command's `RequiredCapabilities`, so `uaip_describe_command` names them. `PropertyReferenceEdit` and `PropertyStructuredEdit` are the exception: they are decided from the type of the property being written, long after dispatch, so no command declares them and the catalog is the only place they can be found before one is granted.

Only capability names and their default policies are disclosed. Nothing about the project's contents, and no values, are involved.

### Capabilities the demo build does not ship

The free demo build includes only part of the commands, but it still **registers** the capabilities of the commands it leaves out, with their normal default policy, so the capability catalog has the same shape in both editions. A capability that no command of the demo requires is **marked "not in this edition"**. A marked capability behaves like this:

- `QueryCapabilities` lists it in `RegisteredCapabilities` with `UnavailableReason: "NotInThisEdition"` and `IsGranted: false`, and counts it in `UngrantedCapabilityCount`.
- It is never granted, however it would have been: named in `+AllowedCapabilities`, declared by a command provider, or even DefaultAllow (so `LiveCodingExecute`, which is DefaultAllow, is not granted in the demo). `UAIP.Core.ReloadCapabilities` does not change that.
- If `[UAIP.SafetyPolicy]` names it in `AllowedCapabilities`, the editor logs a warning at startup: `Capability '<Name>' is granted in [UAIP.SafetyPolicy] but is not available in this edition of UAIP. The grant has no effect.` Naming it in `DeniedCapabilities` matches what actually happens, so it draws no such warning.
- Pro builds mark nothing. Their catalog and effective set are unchanged.

The mark does not change a capability's default policy, and **not every capability a demo user cannot use carries it**. A capability the demo does not register at all (`RuntimeCommonUIProjectCodeExecute` is an example) is not in the catalog and has no mark; naming it in the ini has no effect either. A capability that a command of the demo can require (such as `RuntimeCVarRead` or `RuntimeBlackboardValueRead`) is never marked. `EditorWindowStateControl` is registered in the demo and is not marked, because `SetEditorWindowState` is part of the demo.

---

### Toolset

In UAIP 2.0.0 Pro on UE 5.8 and 5.9, each listed tool retains the restrictions of its equivalent native command. Other tools require a tier below. A tier never removes additional requirements, Play restrictions, safety flags or secret protection. Running or loading code and writing arbitrary content to an arbitrary path require an explicitly granted capability.

| Tier | Capability | Default |
|---|---|---|
| Read | `ToolsetRead` | DefaultAllow |
| Write | `ToolsetEdit` | DefaultAllow |
| Execute | `ToolsetExecute` | DefaultDenied |

An unlisted tool is refused with `PolicyViolation` and `Reason: ToolNotInDefinitionTable`. After reviewing a tool, add an individual grant to `Config/DefaultUAIP.ini` and restart. For example, for an external tool verified to be read-only:

```ini
[UAIP.SafetyPolicy]
+AllowedUnlistedToolsetTools=ExampleServer/Read:Read
```

Use `<Toolset>/<Tool>[:Read|Write|Execute]`. Omission means Execute. Duplicates warn and use the strictest tier (Execute, Write, Read). Ambiguous entries warn and are ignored. `AllowUnlistedToolsetTools=True` defaults to off and covers built-ins only at Execute unless an individual tier applies. `QueryCapabilities` reports only this switch in `OperationalConstraints.IsUnlistedToolsetAccessAllowed`. Neither setting overrides listed requirements or a prohibition such as `+DeniedCommands=Toolset.ExampleServer.Read`.

External tool names are case-sensitive. The host must attest the current connection through `FToolsetSourceVerifier`. The stock MCP client alone cannot do this in either version. A changed or unverifiable source revokes the grant until restart, even after re-registration. A denial or revocation returns `PolicyViolation` without the unlisted hint. Verify the source before restarting. To revoke access, remove the grant, check the global switch and restart. Reloading capabilities alone does not change these settings.

Unlisted arguments and results are masked in records. Supported reads expose plaintext only in `SecretFieldValues` when the request, capability and startup policy all permit it. Write echoes stay masked.

#### Tools whose input UAIP cannot check

Some tools take in text from outside their parameters that UAIP cannot check before they run ([Commands — Text taken in from outside the parameters](commands.md#text-taken-in-from-outside-the-parameters)). Such a tool is refused by default. To allow one, add its name to `Config/DefaultUAIP.ini` and restart the editor:

```ini
[UAIP.SafetyPolicy]
+AllowedUncheckedTextToolsetTools=LiveCodingToolset.LiveCodingToolset/CompileLiveCoding
```

- Write one `<Toolset>/<Tool>` per line. There is no entry that allows every tool and no command-line flag. A line in another form, including one that contains `:` or `*`, is ignored with a warning, and a duplicate line also warns.
- The setting is read only at startup. Reloading capabilities does not change it.
- It does not stand in for any other condition. Capabilities, the tier (including `AllowedUnlistedToolsetTools`), safety flags and Play restrictions still apply, and the arguments are still checked.
- It applies only to tools whose input UAIP cannot check. It does not lift the refusal of text that UAIP did check.

The tools refused this way are:

- the official tools in the table below
- tools UAIP has not examined, such as official tools added by an engine update
- every tool from an external MCP server, your project or another plugin

A refused call returns `PolicyViolation` with `Result.Reason: ToolTextIntakeUnchecked`, and the message shows the line to add. The command is left out of the default `ListCommands` response and counted in `HiddenReasons.DeniedCommand`. With `IncludeUnavailable=true` it is listed, and `DescribeCommand` reports `UnavailableReason: "DeniedCommand"` with `Result.Reason: ToolTextIntakeUnchecked` and the message in `UnavailableDetailMessage`. `Toolset.Editor.PCG.DrawSpline` is the exception: the call succeeds and returns an `InteractionId`, and that interaction then becomes `Failed`, with the line to add in its `Reason`.

The following official tools could be used without `AllowedUnlistedToolsetTools` and now need an entry: 13 on UE 5.8 and 27 on UE 5.9. UE 5.7 has no official tools. A second name in a row is the legacy bridge command for the same tool. The value to add is the first name without the leading `Toolset.`, with its last `.` replaced by `/`, as in the example above. The native commands in the last column do not need this setting; their own requirements apply.

| Call name | UE | Native alternative |
|---|---|---|
| `Toolset.FabToolset.FabToolset.InstallFabListing` | 5.8, 5.9 | `UAIP.Editor.Fab.InstallPlugin` (covers part of it) |
| `Toolset.LiveCodingToolset.LiveCodingToolset.CompileLiveCoding`<br>`Toolset.Editor.LiveCoding.CompileLiveCoding` | 5.8, 5.9 | `UAIP.Editor.Workspace.CompileLiveCoding` |
| `Toolset.PCGToolset.PCGSpatialToolset.RunPCGInstantGraph`<br>`Toolset.Editor.PCG.RunPCGInstantGraph` | 5.8, 5.9 | `UAIP.Editor.PCG.RunPCGInstantGraph` (covers part of it) |
| `Toolset.PCGToolset.PCGToolset.DrawSpline`<br>`Toolset.Editor.PCG.DrawSpline` | 5.8, 5.9 | `UAIP.Editor.PCG.DrawPCGSpline` |
| `Toolset.PCGToolset.PCGToolset.ExecuteGraphInstance`<br>`Toolset.Editor.PCG.ExecuteGraphInstance` | 5.8, 5.9 | `UAIP.Editor.PCG.ExecutePCGGraph` (covers part of it) |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.Click`<br>`Toolset.Editor.SlateInspector.ClickWidget` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.ClickWidget` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.FillForm`<br>`Toolset.Editor.SlateInspector.FillForm` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.FillForm` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.Hover`<br>`Toolset.Editor.SlateInspector.HoverWidget` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.HoverWidget` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.PressKey`<br>`Toolset.Editor.SlateInspector.PressKey` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.PressKey` (covers part of it) |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.SelectOption`<br>`Toolset.Editor.SlateInspector.SetComboSelection` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.SetComboSelection` |
| `Toolset.SlateInspectorToolset.SlateInspectorToolset.Type`<br>`Toolset.Editor.SlateInspector.InputText` | 5.8, 5.9 | `UAIP.Editor.UIAutomation.InputText` (covers part of it) |
| `Toolset.SemanticSearchToolset.SemanticSearchToolset.FindSimilar`<br>`Toolset.Editor.SemanticSearch.FindSimilar` | 5.8 | `UAIP.Editor.SemanticSearch.FindSimilar` (covers part of it) |
| `Toolset.SemanticSearchToolset.SemanticSearchToolset.Search`<br>`Toolset.Editor.SemanticSearch.Search` | 5.8 | `UAIP.Editor.SemanticSearch.Search` (covers part of it) |
| `Toolset.CheatsToolset.CheatsToolset.CallCheat` | 5.9 | `UAIP.Editor.Execution.RunNamedEditorCommand` (covers part of it) |
| `Toolset.ModularTestToolset.ModularTestToolset.CreateTest` | 5.9 | None |
| `Toolset.ModularTestToolset.ModularTestToolset.CreateTestSuite` | 5.9 | None |
| `Toolset.ModularTestToolset.ModularTestToolset.RefreshTests` | 5.9 | None |
| `Toolset.NiagaraToolsets.NiagaraToolset_System.SetRendererData`<br>`Toolset.Editor.Niagara.SetRendererData` | 5.9 | `UAIP.Editor.Niagara.SetRendererData` |
| `Toolset.NiagaraToolsets.NiagaraToolset_System.SetStackInputData`<br>`Toolset.Editor.Niagara.SetStackInputData` | 5.9 | `UAIP.Editor.Niagara.SetStackInputData` |
| `Toolset.PCGEditor.PCGEditorSubsystem.ExecuteGraphInstance` | 5.9 | None |
| `Toolset.PCGToolset.PCGToolset.AddNode`<br>`Toolset.Editor.PCG.AddNode` | 5.9 | `UAIP.Editor.PCG.AddPCGNode` (covers part of it) |
| `Toolset.PCGToolset.PCGToolset.GetNodeDataView`<br>`Toolset.Editor.PCG.GetNodeDataView` | 5.9 | `UAIP.Editor.PCG.GetPCGNodeDataView` (covers part of it) |
| `Toolset.PCGToolset.PCGToolset.SetGraphParams`<br>`Toolset.Editor.PCG.SetGraphParams` | 5.9 | `UAIP.Editor.PCG.SetPCGGraphParams` (covers part of it) |
| `Toolset.PCGToolset.PCGToolset.UpdateNode`<br>`Toolset.Editor.PCG.UpdateNode` | 5.9 | `UAIP.Editor.PCG.SetPCGNodeProperty` (covers part of it) |
| `Toolset.PluginToolset.PluginToolset.CreatePlugin` | 5.9 | None |
| `Toolset.UnrealConsoleRuntime.UnrealConsoleHostToolset.ExecConsoleCommand` | 5.9 | `UAIP.Editor.Execution.RunNamedEditorCommand` (covers part of it) |
| `Toolset.UnrealConsoleRuntime.UnrealConsoleHostToolset.RunCommandlet` | 5.9 | None |
| `Toolset.UnrealConsoleRuntime.UnrealConsoleHostToolset.RunPython` | 5.9 | `UAIP.Editor.Execution.RunEditorPythonScript` (covers part of it) |
| `Toolset.editor_toolset.toolsets.python_scripting.PythonScriptingTools.execute_python` | 5.9 | `UAIP.Editor.Execution.RunEditorPythonScript` (covers part of it) |

### Writes that involve a type whose integration is not available

Some types are judged by the UAIP integration that owns their domain: which capability a write needs comes from that integration. While it is not available, a generic property write cannot ask that question, so it is refused and nothing is changed. Examples include the following classes and structs, their derived types and Blueprint classes.

| Domain | Types |
|---|---|
| Animation | Anim Graph nodes |
| Behavior Tree | Nodes, Blackboard key types |
| Material | Expressions |
| Sequencer | Tracks |
| Sound Cue | Nodes |
| EQS | Generators, tests |
| Chooser | Columns, object choosers and parameters |
| Control Rig | Control Rig classes, RigVM units and rig components |
| Conversation | Nodes |
| Enhanced Input | Triggers, modifiers |
| Mass | Traits, spawn data generators |
| Pose Search | Feature channels |
| StateTree | Schemas, tasks, evaluators and conditions, including their Blueprint implementations |
| UAF | Animation units and trait shared data |
| World Conditions | Condition structs |

- **How to get past it.** The refusal carries `Result.Reason`; see [Commands — Refusals for unavailable integrations and dedicated commands](commands.md#refusals-for-unavailable-integrations-and-dedicated-commands) for what each value asks you to do. Usually you call `UAIP.Core.ListIntegrations`, enable the plugin it names and restart the editor. After that, the capabilities of the type apply as usual, so read the property again to see them. No capability or setting makes an unavailable integration's types writable.
- **Some types are still judged without the integration** (EQS, for example). Those writes are not refused for this reason and ask for capabilities as before.
- **Putting an object into a reference** is checked too, whatever type the target has. This also applies to commands of other domains that take a property name and a value. The check includes the type of the referenced object, soft paths and types nested in structs. Clearing a reference is not refused for this reason.
- **Copies.** A write that copies an existing object also checks the types of the objects inside it and of the references copied with them, including leftovers that are no longer used. It asks for their capabilities even when every integration is available. To avoid that, create a new object from a class and write only the values you need.
- **Delegates.** Binding a function to a delegate checks the type of the object it is bound to, again asking for its capability when the integration is available.
- **Rewriting a container** of such references counts every element as put in, including unchanged ones. Change only the elements you mean to change.

### Types in values and copies

A write checks both the types in the new value and the structs it edits, including intermediate structs along a property path. Editing an existing Control Rig, component or Mass value alone does not require that domain's custom type capability. Introducing a reference to one can. Trusted package names must match in full, ignoring case.

- **Soft references.** If a domain must judge the target type and that type is unloaded, load it first even if you have the capability. The asset itself can remain unloaded when its type is known. A path to an ordinary asset that does not exist yet can be stored. A later asset at that path can have a different type. UAIP checks only what it can resolve at write time.
- **Redirectors that lead nowhere.** A reference to an asset redirector whose destination is missing or that loops back to itself is refused, because UAIP cannot tell the target type. This covers hard references as well as soft ones. When you change a member of a Control Rig component, such a redirector already stored in that member is refused too. Point the reference at the real asset instead. A redirector that still leads to an asset is judged by the type of that asset.
- **Copies.** An undetermined soft reference in the source normally blocks a copy. See `AllowUndeterminedReferencesInCopies` below. This exception does not authorize a known type, resolve an unavailable integration or waive the need to load a type that a domain must check.
- **Loading.** UAIP does not load assets solely to identify the type. A command that loads references as part of the write, such as a Blueprint object pin or a hard reference in CSV, can load a target before refusing the write.
- When you invoke `AddSetParameterEntry`, `AddSetParametersModule`, `AddUserVariables`, `SetStackInputData`, `SetRendererData`, `SetSystemData`, or `SetEmitterData` through `Toolset.*`, UAIP applies the same type checks as the corresponding Niagara command before calling the tool.
- **Limits.** These checks do not cover every custom PCG node setting, dedicated commands that name a class directly, other direct calls to official tools or arbitrary script execution. MetaSound's namespace and registering module are supplied by the registrant. They cannot authenticate the source.

### Properties written through dedicated commands

A property, or a member of a struct, can be reserved for commands that validate it. A generic write to it is refused with `InvalidParams` (`Reason: PropertyHasDedicatedCommands`) and `Result.SuggestedCommands` names the commands to use; their own capabilities apply. `WriteRequirements` lists such members in `MembersWithDedicatedCommands`.

A member can also be maintained by the feature that owns the value, with no command that writes it. A generic write that includes it is refused with `InvalidParams` (`Reason: PropertyMaintainedByDomain`) and no `Result.SuggestedCommands`; leave the member out of the value and write the rest. `WriteRequirements` lists it in `MembersWithDedicatedCommands` with `IsMaintainedByDomain: true`.

On a Material Instance, several override settings and the curve selection of a curve atlas parameter are written only through the [Material Instance commands](commands.md#material-instance-overrides-and-curve-atlas-parameters) (added in 2.0.0). An official tool that is not in the definition table, such as the engine's generic object property setter, goes through neither this refusal nor the suggestion. It is refused with `ToolNotInDefinitionTable` by default, and runs only when an operator allows it with `AllowedUnlistedToolsetTools` or `AllowUnlistedToolsetTools=True` ([Toolset](#toolset)); once allowed, it can bypass this restriction.

### DefaultAllow capabilities

These are active in every session without any configuration. They cover read-only observation and common non-destructive operations.

| Capability | What it unlocks |
|---|---|
| `EditorWidgetInspect` | Screenshots (`CaptureActiveWindowImage`, `CaptureEditorTabImage`, `CaptureGraphViewportImage`) and JSON state dumps (`DumpEditorState`, `DumpSlateTree`, `DumpSelectionState`, `DumpOutputLog`, `DumpMessageLog`, etc.) |
| `EditorInspect` | Read-only inspection of editor state — assets, details panel, viewport, graph info. Used by shared infrastructure commands |
| `EditorUIAutomationControl` | UI-driving commands — `ClickWidget`, `SelectMenuItem`, `InputText`, `SetCheckboxState`, `DragGraphNode`, `AcceptDialog`, `CancelDialog`, `InvokeContextMenuAction`, `WaitForWidget`, `FillForm`, `SnapshotUI`, `DismissMenus`, etc. — and their `Toolset.Editor.SlateInspector.*` bridge counterparts, which now require the same capability (earlier releases dispatched the bridge commands without a capability check). From 1.3.1, the 15 commands that act on the UI (listed under `EditorUIAutomationExecute` in [Editor operations](#editor-operations)) also need `EditorUIAutomationExecute`, which is DefaultDenied; the commands that only look need nothing more |
| `EditorWorkspaceControl` | Tab and panel management — open/close tabs, focus graph editors, manage editor layout |
| `EditorLifecycleControl` | Editor lifecycle operations — `SaveAll`, `ShutdownEditor`, `RestartEditor` |
| `EditorExecute` | Run Automation Tests from the editor. `RunEditorUtilityBlueprint` also needs `EditorUtilityBlueprintExecute`, which is DefaultDenied (see [Editor operations](#editor-operations)) |
| `LiveCodingExecute` | Hot-reload and Live Coding compilation trigger |
| `CrashReportRead` | Access to crash report diagnostic information |
| `AssetCreate` | Create new assets in the Content Browser |
| `AssetEdit` | Modify existing asset properties |
| `AssetWindowControl` | Open and close asset editors |
| `RuntimePIEControl` | PIE session control — `StartPIE`, `StopPIE`, `PausePIE`, `ResumePIE`, `LoadMap` |
| `RuntimeInspect` | Read-only inspection of runtime world state — `DumpWorldState`, `DumpActorState`, `DumpComponentState`, `DumpRuntimeLog`, `CapturePerformanceSnapshot`, `SearchLoadedClasses`, and the six AI perception commands `DumpAIPerceptionState`, `GetPerceivedActors`, `GetActorPerceivers`, `DumpAIPerceptionSystemState`, `ExplainSightPerception` and `DumpAIPerceptionSenseConfigs` (the last one also requires `RuntimeAIPerceptionConfigRead`; see [Runtime AI perception](#runtime-ai-perception)), and the fifteen behavior tree, Blackboard and StateTree commands `ListBehaviorTreeAgents`, `GetActiveBehaviorTreeNode`, `DumpBehaviorTreeState`, `GetBlackboardValues`, `DescribeBehaviorTreeWithProjectCode`, `StartBehaviorTreeCapture`, `GetBehaviorTreeEventLog`, `StopBehaviorTreeCapture`, `ListStateTreeComponents`, `GetActiveStateTreeState`, `DumpStateTreeState`, `DumpStateTreeInstanceData`, `StartStateTreeCapture`, `GetStateTreeEventLog` and `StopStateTreeCapture` (`GetBlackboardValues` also requires `RuntimeBlackboardValueRead`, `DescribeBehaviorTreeWithProjectCode` also requires `RuntimeBlackboardValueRead` and `RuntimeAIBehaviorProjectCodeExecute`, and `DumpStateTreeInstanceData` also requires `RuntimeStateTreeInstanceDataRead`; see [Runtime AI behavior trees and Blackboards](#runtime-ai-behavior-trees-and-blackboards) and [Runtime StateTree observation](#runtime-statetree-observation)), and the eight Chaos destruction commands `ListGeometryCollections`, `DumpGeometryCollectionState`, `DumpChaosFieldState`, `StartDestructionCapture`, `GetDestructionEventLog`, `StopDestructionCapture`, `CaptureGeometryCollectionStrain` and `EnableForcedDestructionNotify` (the last one also requires `RuntimeChaosDestructionForcedNotifyControl`, which the demo build does not provide; see [Runtime Chaos destruction](#runtime-chaos-destruction)), and the seven read-only navigation commands `DumpNavigationSystemState`, `FindPath`, `IsLocationReachable`, `DumpNavMeshTiles`, `QueryNavModifiers`, `GetPathFollowingState` and `WaitForNavigationBuild` (`FindPath` and `IsLocationReachable` also require `RuntimeNavigationExtendedSearchExecute` above 8192 search nodes; see [Runtime Navigation](#runtime-navigation)), and the seven animation commands `DumpAnimInstanceState`, `GetAnimStateMachineStates`, `GetAnimBlendWeights`, `GetActiveMontages`, `GetAnimCurveValues`, `DumpAnimInstanceVariables` and `GetMotionMatchingState` (`DumpAnimInstanceVariables` also requires `RuntimeAnimInstanceVariableRead`; see [Runtime Animation](#runtime-animation)), and the five network commands `GetNetDriverState`, `ListNetConnections`, `DumpActorReplication`, `DumpReplicatedPropertyValues` and `CompareReplicatedProperties` (the last two also require `RuntimeNetworkReplicatedPropertyValueRead`, and `ListNetConnections` with `IncludeRemoteAddress` also requires `RuntimeNetworkConnectionAddressRead`; see [Runtime network and replication](#runtime-network-and-replication)), and the two subsystem commands `ListSubsystems` and `DumpSubsystemState` (the latter also requires `RuntimeSubsystemStateRead`; see [Runtime subsystems](#runtime-subsystems)), and the three game viewport UI commands `DumpGameViewportWidgets`, `FindGameViewportWidgets` and `DumpHUDState` (see [Runtime game viewport UI](#runtime-game-viewport-ui)), and the four CommonUI commands `DumpActivatableStacks`, `GetInputState`, `GetActionDisplayNames` and `DescribeActivatableWidgetsWithProjectCode` (`GetActionDisplayNames` also requires `RuntimeWidgetTextRead`, and `DescribeActivatableWidgetsWithProjectCode` also requires `RuntimeCommonUIProjectCodeExecute`; see [Runtime CommonUI observation](#runtime-commonui-observation)), and `EvaluateInputGateWithProjectCode` (also requires `RuntimeInputProjectCodeExecute`; see [Runtime game input gate](#runtime-game-input-gate)) |
| `RuntimeCapture` | Runtime captures — `CaptureViewportImage`, `CheckpointCapture` (the latter also requires `RuntimeInspect`) |
| `RuntimeAutomationTestExecute` | Run functional tests and automation tests in PIE or Standalone |
| `RuntimeGASInspect` 🧩 | Read GAS state during PIE — `GetAttributeValues`, `GetActiveEffects`, `GetGrantedAbilities`, `GetActiveTags`, `FindAttributeSetClasses` (requires `GameplayAbilities` plugin) |
| `RuntimeNiagaraInspect` 🧩 | Read Niagara component state during PIE — `GetUserVariables`, `GetVariable` (requires `Niagara` plugin) |
| `SandboxInspect` 🧩 | Observe the active sandbox — `GetSandboxStatus`, `GetSandboxChanges` (requires `FileSandbox` plugin) |
| `RuntimeInsightsInspect` | Read-only inspection of Unreal Insights tracing — `ListTraceChannels`, `GetTraceStatus`, `ListTraceFiles`. Does not allow starting, stopping or otherwise altering a trace |
| `RuntimeSaveGameInspect` | Read-only inspection of save game slots and snapshots — `ListSaveGameSlots`, `GetSaveGameInfo`, `ListSaveGameSnapshots`. Reports names, sizes, times, header metadata and content hashes; never the values stored in a slot, and never loads a class. See [Runtime SaveGame slots](#runtime-savegame-slots) |
| `ArtifactContentRead` | Read back the stored content of an artifact the session produced — `UAIP.Core.Artifacts.GetArtifact`. Another session's artifacts stay unreachable |
| `PendingInteractionInspect` | Poll and cancel a pending interaction — `GetPendingInteractionStatus`, `WaitForPendingInteraction`, `CancelPendingInteraction`. Read-only lookups only; starting an interaction (e.g. `DrawPCGSpline`) is gated separately by the interactive command's own capability plus `SafetyPolicy.AllowUserInteractionPrompt` |

---

### DefaultDenied capabilities

These must be explicitly enabled by adding `+AllowedCapabilities=<name>` entries to `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini`. They cover destructive or significant editing operations.

#### Blueprint & Anim Blueprint editing

| Capability | What it unlocks |
|---|---|
| `BlueprintEdit` | Compile Blueprint assets and inspect their structure |
| `BlueprintVariableEdit` | Add, remove, and modify Blueprint variables |
| `BlueprintGraphEdit` | Add, delete, and connect nodes in Blueprint graphs; add a function graph that overrides a parent class or interface function; edit a graph declaratively with `ApplyBlueprintGraphEdit` (Experimental). ⚠️ Now also reaches the **level Blueprint of every map open in the editor** — see the note below |
| `BlueprintUnrestrictedNodeEdit` | Required **in addition** to `BlueprintGraphEdit` to place a call to a function that can run code (running a console command, launching a URL or another application, quitting the editor, writing files to a path the caller chooses, any function of an editor-only, development-only or uncooked module — Python included — and any function whose module cannot be determined), to place any function call in an Editor Utility Blueprint, and to write a pin of or connect such a call (`SetPinDefaultValue`, `ConnectBlueprintPins`). `AddGraphNodeByAction` always requires it, whatever the action places, and so does a node definition of `ApplyBlueprintGraphEdit` that places an action by `ActionId`. Decided from the resolved function while the command runs, so it is not in the declared `RequiredCapabilities` of `AddGraphNode`, `ApplyBlueprintGraphEdit`, `SetPinDefaultValue` or `ConnectBlueprintPins`; the refusal names it. See [Commands — Function calls that can run code](commands.md#function-calls-that-can-run-code) |
| `BlueprintReferencedGuidEdit` | Required by `RegenerateGraphNodeGuid` and `RegenerateGraphGuid` to give a new ID to a node or graph that other assets may refer to: a component node; every node and graph of an Anim Blueprint; a node whose class is not defined by the engine's `BlueprintGraph` module (a class from a project or plugin module, including one derived from the engine's Event nodes); and every graph except the ones a collapsed node owns. Event and custom event nodes need no capability: they are renumbered with a warning that the name is not changed until the calling Blueprint is saved. Decided from the target while the command runs, so it is not in the declared `RequiredCapabilities` of either command. Without it the call is refused with `CapabilityNotAvailable` (`PolicyViolation` when it is explicitly denied). When it is held, the references the new ID can break are listed in `Warnings`. See [Commands — Graph readout and GUID repair](commands.md#graph-readout-and-guid-repair-4) |
| `BlueprintUnrestrictedVariableTypeEdit` | Required by `AddBlueprintVariable` when the variable's type is one the engine's variable type rules refuse: a class without `BlueprintType` (or `BlueprintSpawnableComponent`) on itself or an ancestor, a class marked `NotBlueprintType`, a struct without `BlueprintType`, or a struct marked `BlueprintInternalUseOnly`. Denied by default. Without it the call is refused with `CapabilityNotAvailable` and `Result.Reason: DisallowedBlueprintVariableType` (`PolicyViolation` and `DisallowedBlueprintVariableTypeDenied` when the operator has denied it explicitly), and the Blueprint is left unchanged; it used to be refused with `InvalidParams`. Granting it lets the session add a variable of a type the editor's own variable type menu does not offer, and such a variable may not be usable in graphs or may keep the Blueprint from compiling |
| `BlueprintUnverifiedPinValueRead` | Required by `GetPinDefaultValue`, **in addition to** the three layers of the secret value setting (see [Reading secret values in plain text](#reading-secret-values-in-plain-text)), to return the plain value of a pin whose definition could not be resolved — a pin listed in `UnverifiedMaskedFields`. It is asked only for such a pin, and only when the three layers already allow plain values. Without it, or when the operator has denied it, the pin stays masked and `Result.SecretValuesWithheldReason` is `SecretValuesWithheldUnverified`; no `SecretFieldValues` is returned. No other read command is affected. Granting it can disclose a secret, because UAIP could not tell whether the pin was secret |
| `BlueprintComponentEdit` | Add, remove, rename, reparent, duplicate, and edit properties of Blueprint SCS components |
| `AnimBlueprintGraphEdit` | Add, delete, and connect nodes in AnimGraph; compile Anim Blueprints |
| `AnimBlueprintCustomTypeEdit` | Required by `AddAnimGraphNode` when `NodeClass` is not from one of the three modules this domain trusts (`AnimGraph`, `AnimGraphRuntime`, `Engine`) — a project- or plugin-defined `UAnimGraphNode_Base` subclass. There is no separate "dangerous node" capability for this domain: eight node kinds are refused outright regardless of any capability held, see [Commands — UAIP.Editor.AnimBlueprint](commands.md#uaipeditoranimblueprint) |
| `AnimStateMachineEdit` | Add and remove States and Transitions in Anim State Machines |
| `AnimBlueprintReferenceEdit` | Write a property, an implemented interface reference, or an embedded UAF graph reference that is — or contains — an object reference on an Anim Blueprint. `SetAnimGraphNodeProperty` asks for it dynamically, only when the write actually touches a reference; `ImplementAnimLayerInterface` and `AddUAFGraphNodeToAnimBlueprint` declare it statically, since every call writes a reference; `AddLinkedAnimLayerNode` asks for it dynamically, only when `InterfacePath` is set (a self-contained layer node writes no reference) |

> ⚠️ **`BlueprintGraphEdit`, `BlueprintVariableEdit` and `BlueprintEdit` now reach the level Blueprint of a map.** The graph, variable and compile commands accept the path of a map that is open in the editor (or one of its loaded sub-levels) and then work on its level Blueprint — see [Commands — Level Blueprints](commands.md#level-blueprints). A session granted these capabilities can therefore change the logic of the maps that are open, not only Blueprint assets. Editing a level Blueprint has side effects an ordinary Blueprint does not have:
>
> - **Compiling recreates the level script actor.** Every placement compiles unless `SkipCompile` is `true`.
> - **`AddGraphNode`, `AddBlueprintVariable` and `AddFunctionOverride` create the level Blueprint** of a map that has none, which leaves the map with unsaved changes; the response warns about it.
> - **Saving writes the whole map.** `SaveAsset` on a map saves the whole map package. When the map may have had unsaved changes that a UAIP Blueprint edit did not make, the response carries a warning in `Result.Warnings` and the map is saved anyway.
> - **What that warning cannot tell apart.** It tells UAIP Blueprint edits from everything else, so a change made by another UAIP command (an actor moved with `SetActorTransform`, for example) counts as "not made by a Blueprint edit" and triggers the warning. A change a person makes to the same map after a UAIP Blueprint edit and before the save cannot be told apart, so no warning is given for it. On a World Partition map, a change that lives only in the package of an external actor may not be caught, since the warning looks at the map package.
> - **Save before you switch maps.** The level Blueprint lives in the map, so its unsaved changes go with the map.
>
> ⚠️ **What `BlueprintUnrestrictedNodeEdit` does not close.** The capability gates placing a function call that can run code and writing or connecting the pins of one. These routes stay open to a session that holds only the ordinary Blueprint capabilities; weigh them before granting `BlueprintGraphEdit` / `BlueprintVariableEdit` to a session that should not run code:
>
> - A function that can run code and is not on the list the capability judges by.
> - Changing, with `SetBlueprintVariableDefault`, the default of a variable that is already connected to an argument of a node that runs code.
> - Running an existing Editor Utility Blueprint without writing or connecting any of its pins.
> - Calling a Blueprint function or macro a person wrote that wraps something which runs code and takes its arguments as parameters, and filling in those arguments — an ordinary `FunctionCall` of the Blueprint's own function needs no extra capability.
> - Writing a pin of a pure node upstream of an argument of a node that runs code (a string append, for example). Only the function call node itself is checked.
> - A node that can run code without referring to a function, such as an async task node. Placing one needs `AddGraphNodeByAction`, which always requires the capability, but writing the pins of or connecting one that is already there is not checked.
> - The PreConstruct event of a Widget Blueprint (run for the preview in the Designer) and a construction script, both of which the editor runs without `EditorExecute`.

#### Level / Actor / Property editing

| Capability | What it unlocks |
|---|---|
| `ActorEdit` | Spawn, delete, and set transforms of actors in the Level Editor; change the actor selection with `UAIP.Editor.Level.SelectActors` (also needs `EditorInspect`) |
| `LevelLoad` | Open and create levels in the editor viewport |
| `EditorViewportControl` | Control the level editor viewport camera — `FocusOnActors`, `GetCameraTransform`, `SetCameraTransform`. On UE 5.8 and earlier `FocusOnActors` also needs `EditorInspect` |
| `ActorComponentEdit` | Add, remove and re-attach a component on an actor **placed in the level**, and write a property on one — `AddActorComponent`, `DeleteActorComponent`, `ReparentActorComponent`, `SetActorComponentProperty`. Held apart from `ActorEdit` because the two change different things: that one moves and removes whole actors, this one changes what an actor is made of and how it is configured. Reading a component's properties (`GetActorComponentProperty`) and listing components (`ListActorComponents`) need only `EditorInspect`. A write whose value is a reference or a composite needs `PropertyReferenceEdit` / `PropertyStructuredEdit` in addition — call `GetActorComponentProperty` first to find out which |
| `ComponentCustomTypeEdit` | Required **in addition** to the command's own capability whenever a command increases how many instances of a component class exist and that class is not declared by `/Script/Engine` or `/Script/LiveLinkComponents` — i.e. a project's own C++ component, another plugin's (engine plugins such as Niagara included), or a Blueprint-generated component class. Shared by all three such commands: `AddActorComponent` (instance side, with `ActorComponentEdit`) and `AddBlueprintComponent` / `DuplicateBlueprintComponent` (Blueprint / SCS side, with `BlueprintComponentEdit`). One name across all three so that granting it for one route cannot be used to reach the same class through another. ⚠️ **This is a change in behaviour for the two Blueprint commands** — see the note below. Putting such a component or class into a reference, including through a copy, also requires this capability. Deleting, renaming, reparenting or editing the existing component alone does not. |
| `PropertyEdit` | Read and write actor / asset properties via the Details panel (`GetActorProperty`, `SetActorProperty`, `GetAssetProperty`, `SetAssetProperty`, etc.). ⚠️ `SetAssetProperty` no longer writes an object inside a Blueprint that a dedicated command handles — a widget, a widget slot or animation, a component a Blueprint adds, the component structure, a graph or a node, the class defaults — so `PropertyEdit` is no longer a way around `WidgetPropertyEdit`, `BlueprintComponentEdit`, `BlueprintGraphEdit` and the other capabilities of those commands. The refusal names the command to use; see [Commands — UAIP.Editor.Property](commands.md#uaipeditorproperty). Writing a part of a sequence (a section, a track and so on) also needs the Sequencer capabilities — see [Commands — Writing the parts of a sequence](commands.md#writing-the-parts-of-a-sequence) |
| `PropertyReferenceEdit` | Write a property whose value is — or contains, at any depth — an object / class / soft / weak / lazy / interface reference, a delegate or a field path. Clearing a reference needs it too, since attaching and detaching a dependency are the same kind of change |
| `PropertyStructuredEdit` | Write a struct outside the built-in value catalogue, an array, a set, a map, an optional or a fixed-size array — and operate on a single container element rather than replacing the whole value |
| `PropertyDefaultsOnlyEdit` | Write a property the editor shows only on defaults for a target of this kind — one declared `EditDefaultsOnly` being written to an instance, or `EditInstanceOnly` being written to a template. The engine's own details panel edits these: the flag decides where a row appears, not whether it can be typed into, and the graph editors that hold node objects ask for those rows outright. Refusing them flatly would be stricter than the editor being automated, so the refusal is a permission to hold rather than a wall. A property with no edit flag at all, one marked `EditConst`, and a deprecated one are refused whatever is held — no permission opens those. **No permission opens a write that would not stay, either:** on an actor instance in the level, a property that is declared `EditDefaultsOnly` and that Blueprints can write, a Blueprint variable that is not Instance Editable and an Instanced array added in a Blueprint are refused with `NotAllowed` whether or not this capability is held, and so is any property of a child actor that a Blueprint-added child actor component recreates; the construction script or the parent would put the value back. The message names the way out: `SetBlueprintDefault` to change the class default, or make the variable Instance Editable (for a child actor, the console variable `cac.ExperimentalAllowPerInstanceChildActorProperties`). The refusal is decided first, so a session without this capability gets `NotAllowed`, not `CapabilityNotAvailable`. Only `SetActorProperty` and `SetWorldSetting` return it. **The capability is asked for every part of the path:** a struct member (`MyStruct.X`), an array element (`Arr[0]`) and the struct or array in between count, not only the last segment. **A template** (the class default object, the template of a Blueprint component, a child actor component's archetype) **and the structs inside it** follow the opposite rule: `EditInstanceOnly` needs this capability and `EditDefaultsOnly` needs none. A domain's own capability (for example Mass's `MassAssetEdit`) is asked for on the members the path names and on the members inside a whole value written at once. Everything that is missing is listed in one `CapabilityNotAvailable`, and `PolicyViolation` is returned when an operator has explicitly denied one of them. The write-requirement report of `GetActorProperty` and the like is an upper bound for a whole value (it counts the members inside the type); a JSON write that names only some keys asks only for those keys. **These dedicated property commands ask for it:** the [five Chooser commands that write a value](commands.md#chooser-value-checks), the [Control Rig component commands](commands.md#control-rig-content-checks), `SetConversationNodeProperty` (text properties included), `SetAnimNotifyProperty`, `SetPoseSearchSchemaChannelProperty`, `SetBehaviorTreeNodeProperty` (Blackboard keys included), the native Niagara `SetRendererData`, and `SetEQSTestProperty` / `SetEQSGeneratorProperty`, where [nearly every property that takes a constant or a query parameter](commands.md#eqs-data-provider-capabilities) needs it. When the property is secret, the refusal from the Conversation, Anim Notify, Pose Search, Behavior Tree and EQS commands may be a fixed sentence that does not name the capability; the `ErrorCode` is the same |
| `StateTreeNodeReferenceEdit` | Write a StateTree node property whose type graph can reach a reference. Asked for instead of the generic `PropertyReferenceEdit` so that opening references on StateTree nodes does not open them everywhere else |
| `EQSNodePropertyReferenceEdit` | Write an EQS generator or test property whose type graph can reach a reference. Also required to write an `FAIDataProvider` property, which holds a `UAIDataProvider` pointer whether the value names a constant or a binding. Nearly every such property that ships with the engine needs `PropertyDefaultsOnlyEdit` as well ([details](commands.md#eqs-data-provider-capabilities)) |
| `BehaviorTreeNodeReferenceEdit` | Write a Behavior Tree node property whose type graph can reach a reference. The blackboard key selector is written by a path of its own and is not governed by this |
| `WorldConditionsPropertyReferenceEdit` | Write a World Condition property whose type graph can reach a reference |
| `ConfigProjectFileEdit` | Read and write project settings (`GetProjectSetting`, `SetProjectSetting`) |
| `EditorUndoHistoryControl` | Undo and redo editor operations. ⚠️ Combined with the Widget Blueprint commands, it weakens the gate on password fields: turning a password field into a plain one with `SetWidgetProperties` needs the permission to read secret values, but undoing a change of `IsPassword` made earlier in the same editor session — by a person, for example — does not |
| `PropertyDefaultValuePropagationOutsideContentRootsEdit` | Required by `SetBlueprintComponentProperty`, `SetBlueprintDefault` and `SetBlueprintVariableDefault` when the value they write would also reach an instance outside the roots UAIP lets a write reach — see the note below. Denied by default |

> **`PropertyDefaultValuePropagationOutsideContentRootsEdit`.** Writing a Blueprint default or a Blueprint component property delivers the new value to the instances of that Blueprint that still inherit it, as the Details panel does: the actors placed in a level and the Blueprints derived from it. An instance that keeps its own value keeps it, but the editor still touches it, so it counts below as well. The Details panel does not tell the mount points apart, but UAIP lets a write reach only `/Game/` and the roots an operator adds with `AdditionalContentRoots`, and treats every other mount point as read-only for an AI. So when any instance of the Blueprint, one that keeps its own value included, sits in a package outside those roots (a level of a plugin's content folder, for example), the three commands refuse the whole write and change nothing, unless this capability is held. The refusal is `CapabilityNotAvailable` with `Result.MissingCapabilities`, or `PolicyViolation` with `Result.DeniedCapabilities` when an operator has denied the capability explicitly; both carry `Result.PackagesOutsideWritableRoots`, the names of the packages outside the roots. When it is held, the value reaches them as in the Details panel.
>
> - **Decided before the value is checked.** A value of the wrong shape, or a write that would not change anything, is refused for this reason too while such an instance exists.
> - **Not covered:** a level that has not been saved yet (`/Temp/`) and the editor's preview of a Blueprint (the viewport of the Blueprint editor).
> - Not available in the demo build.

> ⚠️ **Breaking change — `ComponentCustomTypeEdit` now applies to `AddBlueprintComponent` and `DuplicateBlueprintComponent` too.** Until now only the class allow-lists of other domains behaved this way; adding or duplicating a component class on a Blueprint went through on `BlueprintComponentEdit` alone whatever the class was. A session that used to add or duplicate a project-defined component with only `BlueprintComponentEdit` granted will now be refused with `CapabilityNotAvailable` naming `ComponentCustomTypeEdit`. Add `+AllowedCapabilities=ComponentCustomTypeEdit` to restore it. The gate was extended to both routes at once because gating only the new instance-side command would have left the Blueprint route as a way around it. Because the requirement is decided from the class while the command runs, it does not appear in any of the three commands' declared `RequiredCapabilities`; `ListActorComponents` reports per class what an add would take (`Admission` / `RequiredCapabilities` / `MissingCapabilities`), and `QueryCapabilities` with `IncludeUnavailable: true` lists the name in its catalog. See [Commands — Components — SCS](commands.md#components--scs-8).

> **Note**: `PropertyReferenceEdit` and `PropertyStructuredEdit` are not confined to `UAIP.Editor.Property`. They gate reference / struct / container writes in **every** domain that writes properties — Blueprint SCS components, the widgets of a Widget Blueprint (`SetWidgetProperties`), Sequencer sections, Sound and SoundCue assets, PCG and Conversation nodes, DataTable rows, World and project settings, and more. Writing a struct that contains a reference needs both, so the structured one alone is never a way around the reference gate.
>
> A module that already governs reference writes through a capability of its own keeps that name for the reference half — `AnimNotifyReferenceEdit` for `SetAnimNotifyProperty`, `DataflowReferenceEdit` for `SetDataflowNodeProperty`, `SubsonicEventEdit` for the Subsonic property setters, `WidgetSlotReferenceEdit` for `SetSlotProperties` (the widget properties `SetWidgetProperties` writes use the shared `PropertyReferenceEdit` instead), `EnhancedInputReferenceEdit` for the Enhanced Input mapping mutators, `StateTreeParameterReferenceEdit` for `SetStateTreeParameter`, `NiagaraReferenceEdit` for a reference-typed parameter default on `AddSetParameterEntry` / `AddSetParametersModule` — while the struct / container half is always `PropertyStructuredEdit`. `SetPoseSearchSchemaChannelProperty` is the exception that grants nothing for references: it refuses a reference-bearing type outright, because writing a channel's sub-channel array directly would sidestep the class allowlist `AddPoseSearchSchemaChannel` enforces.
>
> Because both are decided from the property's type while the write runs, **neither appears in any command's declared `RequiredCapabilities`** and `uaip_describe_command` will not show them. They can still be found without attempting a write: `QueryCapabilities` lists both in its `RegisteredCapabilities` catalog — call it with `IncludeUnavailable: true` — with `DefaultPolicy: "Denied"` and `IsGranted: false` until an operator enables them (see [Finding out which capabilities exist](#finding-out-which-capabilities-exist)). To learn what a **particular** property would need, read it first — its `WriteRequirements` object names what a write would need and which of those the session already holds — or take the name out of the refusal. See [Commands — Writing references, structs and containers](commands.md#writing-references-structs-and-containers).

#### Asset management

| Capability | What it unlocks |
|---|---|
| `AssetDelete` | Permanently delete assets |
| `AssetFolderDelete` | Permanently delete content folders |
| `AssetFolderEdit` | Move and rename assets and folders |
| `AssetRedirectorEdit` | Fix up stale asset redirectors |
| `ShaderBuild` | Control shader compilation and query its status |
| `ContentBrowserControl` | Navigate the Content Browser and select assets — `SelectAssets`, `SetContentBrowserPath` (native and bridge) |
| `PrimaryAssetTypeRegistrationCreate` | Add a `PrimaryAssetType` to `PrimaryAssetTypesToScan` (`AddPrimaryAssetType`, persisted to `DefaultGame.ini`) |
| `PrimaryAssetTypeRegistrationDelete` | Remove a `PrimaryAssetType` from `PrimaryAssetTypesToScan` (`RemovePrimaryAssetType`, persisted) |
| `PrimaryAssetRuleOverrideEdit` | Temporarily override a `PrimaryAssetId`'s rules in memory (`SetPrimaryAssetRules`, not persisted) |
| `PrimaryAssetLoad` | Explicitly load `PrimaryAsset`s into memory (`LoadPrimaryAsset`) |
| `PrimaryAssetUnload` | Explicitly unload `PrimaryAsset`s from memory (`UnloadPrimaryAsset`) |

#### Material editing

| Capability | What it unlocks |
|---|---|
| `MaterialGraphEdit` | Add, delete, and connect nodes in Material graphs; compile materials |
| `MaterialParameterEdit` | Modify Material parameter values and defaults |
| `MaterialCustomNodeEdit` | Required by `AddMaterialNode` when `ExpressionClass` is `UMaterialExpressionCustom`, `UMaterialExpressionCustomOutput`, or a subclass of either (arbitrary HLSL), regardless of which module it comes from. Already registered before this change, but no command required it until now |
| `MaterialCustomTypeEdit` | Required by `AddMaterialNode` when `ExpressionClass` is not one of the engine's built-in modules (`Engine`, `RenderCore`, `MaterialEditor`, `Landscape`) — a project- or plugin-defined `UMaterialExpression` subclass. A class that is both project-defined and custom-HLSL needs this and `MaterialCustomNodeEdit` together |
| `MaterialUnappliedEditorChangeApply` | Lets the Material write commands that apply (`AddMaterialNode`, `DeleteMaterialNode`, `ConnectMaterialPins`, `DisconnectMaterialPins`, `SetMaterialParameterValue`) and `CompileMaterial` apply an open Material Editor's working copy to the asset even when the editor already held changes that had not been applied. Applying copies the whole working copy, so those changes — a person's edits, or an earlier write that stayed in the working copy — are committed along with the command's result. Denied by default. Without it the command still succeeds and leaves its result in the working copy (`EditorSync.ApplyDeferredReason: UnappliedEditorChanges`, `WorkingCopyOnly: true`), and `EditorSync.ApplyRequiredCapability` names this capability. Compile errors still hold the Apply back (`CompileErrors`). `ArrangeMaterialGraph` and `RefreshMaterial` do not apply, so it has no effect on them. See [Commands — Material](commands.md#uaipeditormaterial) |

The [Material Instance commands](commands.md#material-instance-overrides-and-curve-atlas-parameters) use the property capabilities rather than the Material ones: `SetMaterialInstanceOverrides` needs `PropertyEdit`, plus `PropertyReferenceEdit` when the request can change a reference; `SetMaterialInstanceCurveAtlasParameter` always needs both; `GetMaterialInstanceOverrides` and `GetMaterialInstanceCurveAtlasParameter` need `EditorInspect` and also work during PIE. `PropertyEdit` and `PropertyReferenceEdit` are denied by default.

> **Note**: `MaterialCustomNodeEdit`, `MaterialCustomTypeEdit`, `AnimBlueprintCustomTypeEdit` (above, under [Blueprint & Anim Blueprint editing](#blueprint--anim-blueprint-editing)), `MotionMatchingCustomTypeEdit` (below, under [Motion Matching / Pose Search editing](#motion-matching--pose-search-editing)), `SequencerCustomTypeEdit` (below, under [Sequencer editing](#sequencer-editing)), `ControlRigCustomTypeEdit` (below, under [ControlRig editing](#controlrig-editing)), `BehaviorTreeCustomTypeEdit` / `BehaviorTreeExternalBehaviorNodeEdit` / `BlackboardReferenceKeyTypeEdit` (below, under [AI systems](#ai-systems)), `StateTreeCustomTypeEdit` (below, under [StateTree editing](#statetree-editing)), `SoundCueCustomTypeEdit` (below, under [SoundCue editing](#soundcue-editing)), `EnhancedInputCustomTypeEdit` (below, under [Gameplay systems](#gameplay-systems)), and `MetaSoundCustomTypeEdit` / `EQSCustomTypeEdit` / `EQSDelegatedGeneratorEdit` / `WorldConditionsCustomTypeEdit` / `ConversationCustomTypeEdit` (below, under [Optional graph editors](#optional-graph-editors)) are not only checked when a node of the gated type is added — the same capability is re-checked for every operation that touches an existing node of that type: editing, connecting, disconnecting, compiling, reparenting, and deleting it. ⚠️ Deleting and disconnecting such a node used to be ungated entirely before this change. A type that can no longer be added is still not, by itself, a reason an existing node of it can't be deleted or disconnected. See [Commands — Capability-gated custom types](commands.md#capability-gated-custom-types) for the full explanation.

#### DataTable editing

| Capability | What it unlocks |
|---|---|
| `DataTableRowEdit` | Add and modify rows in DataTable assets |
| `DataTableRowDelete` | Delete rows from DataTable assets |
| `DataTableImport` | Import CSV/JSON data into DataTable assets |

#### Physics Asset editing

| Capability | What it unlocks |
|---|---|
| `PhysicsAssetEdit` | Add, delete, and modify shapes and constraints in Physics Assets. Also needed, together with `PhysicsAssetBodyEdit`, by `SetBodyPhysicsMode` and `SetBodyMassScale` |
| `PhysicsAssetBodyEdit` | Add and delete Physics Asset bodies; edit per-body properties (PhysicsMode, MassScale, CollisionProfile, Damping, Offset). `SetBodyPhysicsMode` and `SetBodyMassScale` also need `PhysicsAssetEdit` |

#### Skeleton / SkeletalMesh editing

| Capability | What it unlocks |
|---|---|
| `SkeletonAssetEdit` | Add, remove, and modify sockets, virtual bones, and BlendProfiles in Skeleton assets |
| `SkeletalMeshMaterialEdit` | Assign and replace material slots on Skeletal Meshes |

#### Unified Animation Framework (UAF) editing 🧩

Requires the Engine's own `UAF` plugin; if it is disabled none of the commands below are registered. **Every command gated by these three capabilities is `Stability: Experimental`**, because the UAF plugin is itself an Experimental engine feature and its API may change without notice in a future engine release. `UAFReferenceEdit` and `AnimBlueprintReferenceEdit` (above) are gated separately because they name different things: a UAF pin reference versus an implemented-interface / embedded-graph reference on an Anim Blueprint. `AddUAFGraphNodeToAnimBlueprint` (which embeds a UAF graph into an Anim Blueprint) is gated by the Anim Blueprint capabilities above, not by these three.

| Capability | What it unlocks |
|---|---|
| `UAFGraphEdit` | Graph, variable, and compile editing on a UAF asset (`AddUAFGraphNode` / `RemoveUAFGraphNode` / `ConnectUAFPins` / `DisconnectUAFPins` / `SetUAFPinValue` / `AddUAFVariable` / `RemoveUAFVariable` / `AddUAFEventGraph` / `ArrangeUAFGraph` / `CompileUAFAsset`) |
| `UAFCustomTypeEdit` | Required when a RigVM unit struct or animation trait used by an add / connect / disconnect / remove operation does not come from the framework's own packages — a type contributed by an optional UAF sub-plugin, a project module, or anything else outside that set. `GetAvailableUAFUnitStructs` and `GetAvailableUAFTraits` report which capability each entry would need |
| `UAFReferenceEdit` | Required by `SetUAFPinValue` and `AddUAFVariable` for types that can hold object or class references, soft paths or dynamically selected structs. Variable type restrictions still apply. |

#### Geometry Collection (Chaos Destruction) editing

Read-only inspection (`GetGeometryCollectionInfo`, `GetGeometryCollectionClusterInfo`, `GetGeometryCollectionDestructionSettings`) is DefaultAllow (`EditorInspect`). The read-only `SelectGeometryCollectionBones` command is also gated by `EditorInspect`, but additionally requires the `Fracture` plugin — see [Commands Reference](commands.md). Every write is split across three capabilities by risk profile: creating or merging assets, fracturing/merging/deleting/splitting/validating bones (all destructive geometry operations), and everything else (cluster hierarchy, geometry attributes, damage settings).

| Capability | What it unlocks |
|---|---|
| `GeometryCollectionCreate` | Create a new `UGeometryCollection` from a Static Mesh (`CreateGeometryCollectionFromStaticMesh` 🧩, requires the `GeometryCollectionPlugin`) and merge one collection's geometry into another (`MergeGeometryCollectionAssets`, no plugin dependency) |
| `GeometryCollectionTopologyEdit` 🧩 | Fracture a collection (`FractureGeometryCollectionUniform` / `Voronoi` / `Plane` / `Slice` / `Brick` / `WithMesh` / `WithMeshArray`), merge or delete bones (`MergeGeometryCollectionBones`, `DeleteGeometryCollectionBranch`), merge tiny geometry (`FixGeometryCollectionTinyGeometry`), split disconnected islands (`SplitGeometryCollectionIslands`), and clean up structural inconsistencies (`ValidateGeometryCollection`) — 12 commands, all requiring the `Fracture` plugin |
| `GeometryCollectionEdit` | Edit the bone cluster hierarchy (`ClusterGeometryCollectionBones`, `UnclusterGeometryCollectionBones`, `RenameGeometryCollectionBone`), geometry display/derived-data attributes (visibility, material, normals, convex hulls, exploded view, bone colors), and the damage-model/clustering settings (`SetGeometryCollectionDestructionSettings`) — 11 commands. `AutoClusterGeometryCollection` and the 6 attribute-editing commands (marked 🧩) additionally require the `Fracture` plugin; the remaining 4 have no plugin dependency |

#### Motion Matching / Pose Search editing

| Capability | What it unlocks |
|---|---|
| `MotionMatchingAssetEdit` 🧩 | Add, remove, reorder, and configure channels and compatible skeletons in PoseSearch Schema assets; add and remove animations, set database schema, animation settings, and Normalization Set membership on PoseSearch Database assets; start database index builds (requires `PoseSearch` plugin). Writing a struct or container through `SetPoseSearchSchemaChannelProperty` additionally requires `PropertyStructuredEdit`; a reference-bearing type is refused outright and no capability lifts that |
| `MotionMatchingCustomTypeEdit` 🧩 | Required in addition to `MotionMatchingAssetEdit` when a channel class — or the class declaring a channel property — comes from outside `/Script/PoseSearch`: a project module, a plugin module, or a Blueprint generated class. One name covers both places on purpose: a project's own channel declares its own properties, so requiring a second permission for the property face would not make sense. It gates `AddPoseSearchSchemaChannel` when such a class is named, and `RemovePoseSearchSchemaChannel` / `MovePoseSearchSchemaChannel` / `SetPoseSearchSchemaChannelProperty` / `StartPoseSearchDatabaseIndexBuild` when the channel being acted on, or the class declaring the property being written, is one — removal is judged over the whole nested subtree it takes with it, a move only over the moved channel's own class, and starting an index build over every distinct channel class the target schema holds. Also required to write a property already sitting in a schema — this is a new restriction, not a migrated one: before this capability existed, a project-defined channel's properties were writable without any capability check on the declaring class at all. A Blueprint generated channel class is refused outright whatever is held — it is not the kind of custom type this capability opens. Decided from the type named in the request (or found on the target) rather than from the command, so it does not appear in any handler's declared `RequiredCapabilities`. There is no companion "dangerous type" capability for this domain: a channel class's `Finalize` / `BuildQuery` / `IndexAsset` is its own author's compiled code, never something a request supplies. See [Commands — UAIP.Editor.MotionMatching](commands.md#uaipeditormotionmatching-) |

#### Chooser table editing

Reading a chooser table is DefaultAllow (`EditorInspect`) — the eight read commands in `UAIP.Editor.Chooser` need nothing else. Every write needs `ChooserTableEdit`; the other three are decided per call from what the request actually names, so they appear in no handler's declared `RequiredCapabilities`.

| Capability | What it unlocks |
|---|---|
| `ChooserTableEdit` 🧩 | Every write in `UAIP.Editor.Chooser` — adding, removing and moving rows and columns, writing a cell, replacing a row's result or the table's fallback result, installing a column's input binding, disabling a row, and compiling the table (requires the `Chooser` plugin). Writes are refused while a play session is in progress, and for an asset outside `/Game/` |
| `ChooserCustomTypeEdit` 🧩 | Required in addition to `ChooserTableEdit` when a column type, result type or input binding type comes from outside the modules this domain ships those types from. Judged over the type already in the table as well as the one being written, so removing or moving something that already holds such a type needs it too — and `SetChooserTableCell` asks about the column's own type whether or not the request changes it. `ListChooserColumnTypes` / `ListChooserResultTypes` / `ListChooserInputTypes` report per type, under `Admission`, whether a call naming it would need this |
| `ChooserReferenceEdit` 🧩 | Required in addition to `ChooserTableEdit` when a value is supplied for a type that can hold an object reference — a cell in such a column, a `ResultValue` for such a result type, or an `InputValue` for such a binding type. A type named in `_structType` anywhere inside the value counts too, even if you do not write the reference itself. An empty object (`{}`) does not need it, except as the `ResultValue` of `AddChooserTableRow` ([details](commands.md#chooser-value-checks)) |
| `ChooserFunctionBindingEdit` 🧩 | Required in addition to `ChooserTableEdit` when a property chain resolves to a function the evaluation path would call rather than to plain properties. `CompileChooserTable` needs it when any binding already in the table resolves that way, since compiling puts every one of them through the same resolver. A chain reaching a function through a binding the chooser editor offers no functions for is refused with `NotAllowed` instead, which no capability lifts |

See [Commands — UAIP.Editor.Chooser](commands.md#uaipeditorchooser-).

#### AnimNotify editing

| Capability | What it unlocks |
|---|---|
| `AnimNotifyEdit` | Add / remove notify tracks; add / remove / edit AnimNotify and AnimNotifyState entries on `UAnimSequence` / `UAnimMontage` / `UAnimComposite`; fix up invalid notify guids. Required by every edit command in `UAIP.Editor.AnimSequence` |
| `AnimNotifyReferenceEdit` | Required in addition to `AnimNotifyEdit` when `SetAnimNotifyProperty` writes a property that is — or contains — a reference of any kind (object / class / soft / weak / lazy / interface, delegate, field path). Writing a struct or container additionally requires `PropertyStructuredEdit` |

#### Fab

Grant all capabilities required by an operation. The [Fab availability conditions](commands.md#uaipeditorfab) still apply.

The paragraphs below, up to the table, describe the `UAIP.Editor.Fab` commands. The official tool has [its own rules](#installing-with-the-official-fab-tool).

UAIP requires exactly one `IInstallIdentity` service and registers one by default. Adding a second service blocks installs and status queries. Installs also fail if Windows cannot verify the user or you cancel the prompt, and both fail if the user, project or account no longer matches. The Windows Hello approval of the caller lasts until the editor closes; status queries never prompt. Before resuming, UAIP rechecks the request, user, project, anonymous identity or Fab account, session and permissions. A mismatch invalidates the approval.

Consent to a license agreement is separate from the capability. By default a person confirms every free asset. The person can allow an agreement for longer, and an operator can accept one in the ini; see [Confirming a free asset](commands.md#uaipeditorfab). Agents cannot operate the consent windows or change these settings through UAIP commands. UAIP cannot stop an agent that can edit files directly from editing the ini or the saved agreements.

The isolated import runs with three Windows permissions (registry read, COM, and reading the engine), no network access, and write access to its own work folder only.

If any original grant lapses, UAIP withholds the entire result. Once all grants are restored, repeat `GetInstallStatus`. UAIP can save a status artifact only if the store rechecks identity and permissions on access.

| Capability | What it unlocks |
|---|---|
| `FabCatalogRead` | Search listings and sellers and read listing details. Authenticated variants also require `FabLibraryRead`. |
| `FabLibraryRead` 🧩 | Search owned items and use the account for authenticated catalog requests and installs. |
| `FabSessionControl` 🧩 | Start browser sign-in, which also needs a [setting](#signing-in-to-fab). Also lets the official Fab tools restore a saved sign-in. |
| `FabAssetCreate` | Request installations and query status. Authenticated installs also require `FabLibraryRead`. Status requests recheck identity and all original grants. |
| `FabPluginExecute` 🧩 | Allow code execution associated with plugin installation. Also requires `FabAssetCreate` and `FabLibraryRead`. Every official-tool install requires it. |
| `FabUnisolatedAssetCreate` 🧩 | Install with the official Fab tool, **which is not isolated**. Also requires `ToolsetExecute`, `FabAssetCreate`, `FabLibraryRead`, `FabPluginExecute` and an [`AllowedUncheckedTextToolsetTools`](#tools-whose-input-uaip-cannot-check) entry. |

#### Signing in to Fab

The official [`FabSignIn`](commands.md#official-fab-tools) and [`UAIP.Editor.Fab.StartSignIn`](commands.md#uaipeditorfab) need `FabSessionControl` and the [`AllowSignInCodeLogging`](config.md#log-settings-for-the-official-fab-tools) setting, which is off by default. Without the setting both return `PolicyViolation` and no browser opens.

With it on, the sign-in verification code can remain in the editor log, which agents can read with log commands. If someone who reads the code approves it with their own account before you approve it, the editor can be signed in as a different person. The setting does not prevent this for a sign-in that you start from the Fab tab. Restoring a saved sign-in does not need the setting.

#### Installing with the official Fab tool

[`InstallFabListing`](commands.md#official-fab-tools) writes the seller's files **straight into the open project**. It needs `ToolsetExecute`, `FabAssetCreate`, `FabLibraryRead`, `FabPluginExecute` and `FabUnisolatedAssetCreate`, plus the [`AllowToolsetSignedUrlLogging`](config.md#log-settings-for-the-official-fab-tools) setting and the line `+AllowedUncheckedTextToolsetTools=FabToolset.FabToolset/InstallFabListing` ([Tools whose input UAIP cannot check](#tools-whose-input-uaip-cannot-check)). Allow it only if you accept the following.

- **The whole project folder can be written**, including `Config/` (with the UAIP safety settings), `Source/`, `Plugins/` and the settings of AI agents and IDEs. On UE 5.9 an asset pack alone can reach all of these.
- **An asset pack alone can make code run**, also on UE 5.8, for example through startup scripts under `Content/Python/`.
- **Known limitation: an installed item can rewrite UAIP permissions, and UAIP does not prevent it.** Rewritten capabilities take effect when you call `UAIP.Core.ReloadCapabilities` with `AllowCapabilityReload=True`, when the editor restarts, or in another process you launch from the project (such as a separate-process play session).
- **After an install, check the version control diff** before any of those three and before you restart an AI agent.
- A `glb`, `fbx` or similar item goes into `/Game/Fab/<title>`, where `<title>` is the `title` argument. **Assets already in a folder with that name can be overwritten.**
- Once the editor has the request, starting a play session or turning on `DisableSave` does not stop the import.
- If someone else signs in to Fab during the install, it can proceed with that person's ownership.

UAIP does not purchase items or accept agreements on anyone's behalf, and product titles and descriptions are external text.

#### MetaHuman character editing

These capabilities all require the `MetaHumanCharacter` plugin. They are split by risk profile rather than by command count — creating an asset, reading a file off disk, starting a minutes-long synthesis job, sending data to an external service, and running a build that deletes assets on failure each deserve a separate decision.

| Capability | What it unlocks |
|---|---|
| `MetaHumanAssetCreate` 🧩 | Create new MetaHuman character assets — `CreateMetaHumanCharacter` native and `Toolset.Editor.MetaHuman.Create` bridge. The generic `UAIP.Editor.Assets.CreateAsset` command is also blocked for `UMetaHumanCharacter` (and any subclass) unless this capability is granted, so the DefaultAllow `AssetCreate` capability cannot be used to bypass it |
| `MetaHumanEdit` 🧩 | Every local mutation of an existing character — body constraints and shape, skin, eyes, makeup, head model and face evaluation settings, face sculpting and landmark editing, conforming and fitting, wardrobe slot assignment, preview viewport settings, build prerequisite checks and state polling, and `ReleaseEditSession` — plus the reads that require an edit session and therefore cannot declare themselves read-only. Also gates every `Toolset.Editor.MetaHuman.*` bridge command except `Create` |
| `MetaHumanFileImport` 🧩 | Read a face DNA file from the OS file system — `ImportFaceFromDna`, `FitFaceFromBodyWithEyesTeethDna`. Gated separately from ordinary edits because the imported file is untrusted binary handed to an engine parser |
| `MetaHumanTextureSynthesisExecute` 🧩 | Start high resolution face texture synthesis — `RequestTextureSources`. Runs for minutes and writes its results to disk, so it is not granted along with ordinary parameter edits |
| `MetaHumanCloudRigExecute` 🧩 | Start face rig generation — `RequestAutoRigging`. ⚠️ This is the only command in the module that sends character data to an external service (Epic's cloud rigging service), so it is always an explicit decision |
| `MetaHumanBuild` 🧩 | Run the MetaHuman asset build pipeline — `BuildMetaHuman`. Blocks the game thread for the whole build and deletes the assets it created when the build fails, so it carries both a responsiveness and a destructive aspect |

#### UMG / Widget editing

| Capability | What it unlocks |
|---|---|
| `WidgetTreeEdit` | Add, remove, and reparent widgets in UMG Widget Blueprints |
| `WidgetVariableEdit` | Add and remove widget variables |
| `WidgetAnimationEdit` | Create Widget Animations and add animation tracks |
| `WidgetBindingEdit` | Add and remove property bindings |
| `WidgetPropertyEdit` | Write the properties of a widget in a Widget Blueprint with `SetWidgetProperties` (the Text of a TextBlock, the range of a SpinBox, …). A value that is or contains a reference additionally requires `PropertyReferenceEdit`, and a struct outside the simple value set or a container `PropertyStructuredEdit` — decided from each property's type while the write runs, see the note under [Level / Actor / Property editing](#level--actor--property-editing). Turning a password field into a plain one (`IsPassword` from true to false) also needs `AllowSecretValueRead` and `SecretValueRead`, see [Reading secret values in plain text](#reading-secret-values-in-plain-text). Reading the properties (`GetWidgetProperties`) needs only `EditorInspect` |
| `WidgetSlotReferenceEdit` | Required when `SetSlotProperties` writes a slot property that is — or contains, at any depth — a reference of any kind (object / class / soft / weak / lazy / interface, delegate, field path). Decided from the type of the property being written, so it will not appear in `SetSlotProperties`'s declared `RequiredCapabilities` — see the note under [Level / Actor / Property editing](#level--actor--property-editing). Writing a struct or container additionally requires `PropertyStructuredEdit` |

#### Sequencer editing

| Capability | What it unlocks |
|---|---|
| `SequencerStructureEdit` | Add / remove tracks and sections; set playback range. Also needed to create, open or close a Level Sequence with `UAIP.Editor.Assets.CreateAsset` / `OpenAsset` / `CloseAsset`, and to write the parts of a sequence with property commands ([Commands — Writing the parts of a sequence](commands.md#writing-the-parts-of-a-sequence)) |
| `SequencerKeyframeEdit` | Add, delete, and edit keyframes on Sequencer channels. Also needed to write time warp and play rate curves, channel overrides and key proxies with property commands |
| `SequencerBindingEdit` | Add and remove actor Possessable bindings in Level Sequences. Also needed to write the settings of a custom binding with property commands |
| `SequencerPlaybackControl` | Control Sequencer playback state (Play, Pause, SetPlayheadFrame, SetPlaybackSpeed, SetLoopMode). Also required by the Control Rig selection and view commands `SelectControl`, `SelectMirroredControls`, `ClearControlSelection` and `FrameControlSelection` (the `Toolset.Editor.ControlRig.*` bridges). ⚠️ These four used to run with `EditorInspect` alone; they are now refused in ReadOnly mode, but still work during a Play or Simulate session |
| `SequencerFBXExport` | Export a Control Rig's animation to an FBX file with `ExportFBXFromRig` (the `Toolset.Editor.ControlRig.ExportFBXFromRig` bridge). ⚠️ Granting it allows writing to any path the caller names, the same as allowing a write to an arbitrary path. The command is refused in ReadOnly mode and during a Play or Simulate session, and used to run with `EditorInspect` alone |
| `SequencerPropertyEdit` | Read and write `UMovieSceneSection` properties. Writing also needs `SequencerStructureEdit`, with `SetSectionProperty` and with any other property command |
| `SequencerFunctionBindingEdit` | Write a setting that selects the function a sequence calls: the condition data of a Director Blueprint condition, the binding of a spawnable or replaceable Director Blueprint binding, and the event of an event repeater section. Needed in addition to the capabilities of the object written — see [Commands — Writing the parts of a sequence](commands.md#writing-the-parts-of-a-sequence) |
| `SequencerCustomTypeEdit` | Create, change or remove a custom type in a sequence: a track, section, transition, decoration, condition, easing function and so on whose class is outside the trusted modules (a project or plugin class, a Blueprint generated class, or an engine plugin that is not listed). **Control Rig tracks and sections are custom types**, so the Control Rig commands and tools that write to a sequence are refused by default. It is checked by the dedicated commands and mixer tools against everything a call changes, by the Control Rig toolset tools whatever they target, and by property writes ([Commands — Custom types in the dedicated commands](commands.md#custom-types-in-the-dedicated-commands), [Writing the parts of a sequence](commands.md#writing-the-parts-of-a-sequence)). The capability is needed in addition to `SequencerStructureEdit`, `SequencerKeyframeEdit` and the other capability of the command. ⚠️ **It is a single capability: granting it for Control Rig also allows every other custom type, including your project's own.** `UMovieSceneSubTrack`, `UMovieSceneCinematicShotTrack` and `UMovieSceneEventTrack` cannot be added through `AddTrack` whatever is granted; removing a trusted one needs no capability unless something custom is inside it. There is no companion "dangerous type" capability |

#### ControlRig editing

| Capability | What it unlocks |
|---|---|
| `ControlRigHierarchyEdit` | Add / remove / transform Control elements, bones, and nulls in the ControlRig hierarchy |
| `ControlRigGraphEdit` | Add, delete, and connect nodes in RigVM graphs; compile ControlRigs |
| `ControlRigBlueprintCreate` | Create Control Rig assets (either format; see [Control Rig asset formats](commands.md#control-rig-asset-formats)) via `CreateAsset`. This is judged before the format-versus-project-setting check and before the existing-asset check, so a missing grant is reported first. Now evaluated against the calling session rather than against the process, so a session bound to a role that denies it is refused (`PolicyViolation`) where it used to be allowed. The parent class the request names in `FactoryParams.ParentClass` is a separate question — see `ControlRigCustomTypeEdit` below |
| `ControlRigComponentEdit` | Add, remove, rename, reparent, and rewrite the content of components on hierarchy elements (`FRigBaseComponent` substructs) — the generic component commands under `UAIP.Editor.ControlRig`, and every write in `UAIP.Editor.ControlRig.Dynamics` and `UAIP.Editor.ControlRig.Physics`. One capability covers all of them deliberately: creating a component with initial content reaches the same import path as replacing the content of an existing one, so granting them separately would only offer a way around the other's checks |
| `ControlRigOffMenuVariableTypeEdit` | Lets the native `AddVariable` and `ChangeVariableType` use a variable type the Control Rig editor's variable type menu leaves out but that still makes a working variable — a struct, enum or class that is not a BlueprintType, or that the Control Rig graph schema does not take. Denied by default; without it such a type is refused with `CapabilityNotAvailable` (`PolicyViolation` when explicitly denied). It does not lift the refusal of a type that cannot make a working variable (text, 64-bit integers, interfaces, execute-pin and execution-context structs, skeleton and replaced types, level script classes, out-of-date user-defined structs; for a deprecated class see `ControlRigDeprecatedClassVariableTypeEdit` below), and it is not judged by the Toolset bridge, which never lifts it. On UE 5.7 a class type is `UnsupportedOperation` whatever the session holds. A type of this kind can still be one where Get / Set nodes cannot be placed. See [Commands — Variable types](commands.md#variable-types-names-and-the-checks-before-the-editor-is-reached) |
| `ControlRigDeprecatedClassVariableTypeEdit` | Lets the native `AddVariable` and `ChangeVariableType` use a deprecated class as a variable type, on UE 5.8 and later. Denied by default; without it such a type is refused with `CapabilityNotAvailable` and `Result.Reason: DeprecatedControlRigVariableClass` (`PolicyViolation` and `DeprecatedControlRigVariableClassDenied` when the operator has denied it explicitly); it used to be refused with `InvalidParams`. It is separate from `ControlRigOffMenuVariableTypeEdit` so that allowing one does not allow the other, and it is not judged by the Toolset bridge, which never lifts it. No capability lifts the refusal of a basic type the variable type menu does not offer (text, 64-bit and other sized integers, a bare byte): the engine cannot make a working variable of it, so the native commands refuse it with `InvalidParams` and `Result.Reason: UnsupportedControlRigVariableBasicType`. A user-defined struct that is not up to date, or that a newer version has replaced, is refused with `InvalidParams` and `Result.Reason: StaleControlRigVariableStruct` whatever the session holds; save and compile the struct, then call again. On UE 5.7 this capability has no effect: a deprecated class stays refused with `InvalidParams` and no `Result.Reason`. See [Commands — Variable types](commands.md#variable-types-names-and-the-checks-before-the-editor-is-reached) |
| `ControlRigUnverifiedPinValueRead` | Lets `GetPinValue` return in `SecretFieldValues` the plain value of a pin whose secrecy could not be judged (listed in `UnverifiedMaskedFields`, for example the value pin of a variable node that reads a local variable or an argument of a function graph). Needed in addition to the three layers of the secret value setting (see [Reading secret values in plain text](#reading-secret-values-in-plain-text)). Denied by default. Without it the value stays masked and `SecretValuesWithheldReason` is `SecretValuesWithheldUnverified`. It is asked only for such a pin, and only when the three layers already allow plain values; it is judged the same way by the Toolset bridge `Toolset.Editor.ControlRig.GetPinValue` |
| `ControlRigCustomTypeEdit` | Required whenever a RigVM unit struct or a rig hierarchy component struct comes from outside the seven modules this domain accepts (`/Script/ControlRig`, `/Script/ControlRigDynamics`, `/Script/ControlRigPhysics`, `/Script/ControlRigSpline`, `/Script/ControlRigModules`, `/Script/AnimationCore`, `/Script/Engine`) — a struct a project or a plugin declares. It gates both `AddGraphNode` / `AddComponent` and every later operation on an existing node or component of such a struct. There is no separate "dangerous type" capability for this domain, and control types are not gated at all: structs marked `Deprecated` or `Hidden` are refused regardless of any capability held, see [Commands — UAIP.Editor.ControlRig](commands.md#uaipeditorcontrolrig). It also gates the parent class named in `CreateAsset`'s `FactoryParams.ParentClass`: every parent class the engine ships lives in those seven modules and stays free, while a native `UControlRig` subclass declared by the project or a third-party plugin, and the generated class of a Control Rig Blueprint in the project (`/Game/….CR_Foo_C`), require it. ⚠️ On that one path the refusal arrives as `InvalidParams` rather than `CapabilityNotAvailable`, with the missing capability names in the message — see [Commands — Capability-gated custom types](commands.md#capability-gated-custom-types) |

#### AI systems

| Capability | What it unlocks |
|---|---|
| `BehaviorTreeGraphEdit` | Add and remove Behavior Tree nodes; set node properties |
| `BlackboardEdit` | Add and remove Blackboard keys |
| `BehaviorTreeCustomTypeEdit` | Required in addition to `BehaviorTreeGraphEdit` or `BlackboardEdit` when a type comes from outside what this domain ships. Covers all three places this domain admits a type, each with its own accepted modules: a node class from outside `/Script/AIModule` / `/Script/AITestSuite`, a node property whose declaring class is from outside `/Script/AIModule` / `/Script/Engine`, and a Blackboard key type from outside `/Script/AIModule` — a project module, a plugin module (including engine plugins such as `GameplayBehaviorSmartObjects`), or a Blueprint generated class. It gates the four `Add*` node commands and `AddBlackboardKey` when such a type is named, and `RemoveBehaviorTreeNode` / `SetBehaviorTreeNodeProperty` / `RemoveBlackboardKey` when the target is one. Decided from the type named in the request (or found on the target) rather than from the command, so it does not appear in any handler's declared `RequiredCapabilities` |
| `BehaviorTreeExternalBehaviorNodeEdit` | Required in addition to `BehaviorTreeGraphEdit` for the five node kinds whose body is defined somewhere other than the class itself: `UBTTask_RunBehavior` and `UBTTask_RunBehaviorDynamic`, which execute a whole other Behavior Tree asset, and `UBTTask_BlueprintBase` / `UBTDecorator_BlueprintBase` / `UBTService_BlueprintBase`, whose subclasses carry a graph authored in the editor. Matched by inheritance, and asked for independently of where the class came from — `/Script/AIModule` ships these kinds itself, so trusting the class says nothing about what it will run. ⚠️ A Blueprint-authored node of the project's own is **both**, so it needs this and `BehaviorTreeCustomTypeEdit` together; granting only one leaves it refused with the other named as missing |
| `BlackboardReferenceKeyTypeEdit` | Required in addition to `BlackboardEdit` for the two key kinds whose stored value is a reference the writer gets to choose: `UBlackboardKeyType_Object`, which accepts any object in the project, and `UBlackboardKeyType_Class`, which names a class and has the engine resolve it. Also matched by inheritance, and a separate name from `BehaviorTreeExternalBehaviorNodeEdit` on purpose — one guards a node whose body is elsewhere, the other a key whose value points elsewhere, and sharing one name would have an operator allowing the first also allow the second without being asked. It gates `AddBlackboardKey` and `RemoveBlackboardKey`; **declaring such a key on a Blackboard does not make the Behavior Trees that reference that Blackboard need it**, so an ordinary tree stays editable without it. See [Commands — UAIP.Editor.BehaviorTree](commands.md#uaipeditorbehaviortree) |

#### StateTree editing

| Capability | What it unlocks |
|---|---|
| `StateTreeStructureEdit` | Add / remove States; compile StateTree assets |
| `StateTreeNodeEdit` | Add / remove Tasks and Transitions; edit node properties |
| `StateTreeCustomTypeEdit` | Required in addition to `StateTreeNodeEdit` when a task, evaluator or enter condition field comes from outside `/Script/StateTreeModule`, `/Script/AIModule` or `/Script/GameplayStateTreeModule` — a project module, a plugin module, or a Blueprint generated class — or when a node property is declared by a class or struct from outside those three. It gates `AddStateTask` / `AddGlobalTask` / `AddEvaluator` / `AddStateEnterCondition` and the four `Set*Property` commands when such a field or declaring type is named, and `RemoveStateTask` / `RemoveGlobalTask` / `RemoveEvaluator` / `RemoveStateEnterCondition` when the removed node is one. A property write checks the node's own class and the property's declaring type as two independent questions; either one can name this capability as missing. Decided from the type named in the request (or found on the target) rather than from the command, so it does not appear in any handler's declared `RequiredCapabilities`. Never required to compile an asset that merely contains such a field — only the type a request names or acts on is gated. See [Commands — UAIP.Editor.StateTree](commands.md#uaipeditorstatetree). It also gates the schema class named in `CreateAsset`'s `FactoryParams.SchemaClass`, which used to be accepted without any question about where the class came from. ⚠️ That includes schema classes the engine itself ships: `/Script/MassAIBehavior`, `/Script/GameplayCameras`, `/Script/GameplayInteractionsModule`, `/Script/AvalancheTransition` and `/Script/UAFStateTree` all sit outside the three modules above, so their schemas now require this capability, while `/Script/GameplayStateTreeModule` schemas continue to require nothing. ⚠️ On that one path the refusal arrives as `InvalidParams` rather than `CapabilityNotAvailable`, with the missing capability names in the message — see [Commands — Capability-gated custom types](commands.md#capability-gated-custom-types) |
| `StateTreeParameterReferenceEdit` | Required when `SetStateTreeParameter` writes a root parameter value that is — or contains — a reference of any kind. Decided from the parameter's `PropertyBag` value type at write time, so it will not appear in `SetStateTreeParameter`'s declared `RequiredCapabilities` — see the note under [Level / Actor / Property editing](#level--actor--property-editing). Writing a struct or container additionally requires `PropertyStructuredEdit` |

#### SoundCue editing

| Capability | What it unlocks |
|---|---|
| `SoundCueGraphEdit` | Add, delete, and connect nodes in SoundCue graphs; edit properties; compile SoundCues |
| `SoundCueCustomTypeEdit` | Required in addition to `SoundCueGraphEdit` when the `USoundNode` subclass a mutation touches comes from outside `/Script/Engine` — a project module, a plugin module, or a Blueprint generated class. It gates `AddSoundCueNode` when such a class is named, and `RemoveSoundCueNode` / `ConnectSoundCuePins` / `DisconnectSoundCuePins` / `SetSoundCueNodeProperty` when the node or endpoint acted on is one. `CompileSoundCue` never asks for it: it names no node class of its own, and the classes a cue already holds are judged by a separate, permission-free question a compile always answers the same way, so a cue containing a project's own node stays compilable without it. The graph's root output node owns no `USoundNode` at all and is therefore never judged by either question. Decided from the class named in the request (or found on the target) rather than from the command, so it does not appear in any handler's declared `RequiredCapabilities`. There is no companion "dangerous type" capability for this domain: a `USoundNode` subclass processes audio according to its own class implementation and never runs code the request itself supplies. See [Commands — UAIP.Editor.SoundCue](commands.md#uaipeditorsoundcue) |

#### Sound asset editing

| Capability | What it unlocks |
|---|---|
| `SoundClassEdit` | Set SoundClass asset properties; add and remove child classes (`SetSoundClassSettings`, `AddSoundClassChild`, `RemoveSoundClassChild`) |
| `SoundAttenuationEdit` | Set FSoundAttenuationSettings fields on SoundAttenuation assets (`SetSoundAttenuationSettings`) |
| `SoundMixEdit` | Set SoundMix properties; add, update, and remove SoundClassAdjuster entries (`SetSoundMixSettings`, `SetSoundMixAdjuster`, `RemoveSoundMixAdjuster`) |

#### MVVM editing

| Capability | What it unlocks |
|---|---|
| `ViewModelBindingEdit` | Add / remove / update View Bindings and View Events on WidgetBlueprints; add / remove ViewModel properties (`AddViewBinding`, `RemoveViewBinding`, `UpdateViewBinding`, `SetViewBindingEnabled`, `SetViewBindingConversionFunction`, `SetViewBindingExecutionMode`, `AddViewEvent`, `RemoveViewEvent`, `AddViewModelProperty`, `RemoveViewModelProperty`). Also required, together with `ViewModelSourceEdit`, to write an MVVM view of a WidgetBlueprint, or an extension the view keeps for a widget, through `SetAssetProperty`. `AddViewModelProperty` also needs `BlueprintVariableEdit` and `BlueprintGraphEdit` |
| `ViewModelSourceEdit` | Wire and manage ViewModel connections in WidgetBlueprints (`AddViewModelToWidget`, `RemoveViewModelFromWidget`, `RenameViewModelInWidget`, `ReparentViewModelInWidget`, `SetViewModelSource`). Also required, together with `ViewModelBindingEdit`, to write an MVVM view of a WidgetBlueprint, or an extension the view keeps for a widget, through `SetAssetProperty` |

#### Curve editing

| Capability | What it unlocks |
|---|---|
| `CurveKeyEdit` | Add, delete, and edit keys (value, interpolation, tangents) on UCurveFloat / UCurveVector / UCurveLinearColor |

#### Gameplay systems

| Capability | What it unlocks |
|---|---|
| `GameplayTagEdit` | Add, remove, and rename tags in project tag tables |
| `GameplayTagRestrictedEdit` | Add, remove, or rename a Restricted tag (`AddRestrictedGameplayTag`, and `RemoveGameplayTag` / `RenameGameplayTag` — native and Toolset bridge — whenever the tag acted on, or one of its descendants for a forced removal or a rename that carries children, is Restricted) |
| `GameplayTagExternalSourceEdit` | Required in addition to `GameplayTagEdit` / `GameplayTagRestrictedEdit` when a tag add, remove, or rename would write to an INI source outside the project's own `Config/` directory — an engine plugin, a Fab / third-party plugin, or the project's own game plugin or Game Feature plugin. Gates `AddGameplayTag`, `AddRestrictedGameplayTag`, `RemoveGameplayTag`, `RenameGameplayTag`, and the Toolset `AddTag` / `RemoveTag` / `RenameTag` bridges. A Restricted source reached through a plugin's search path whose write destination does not match where it is actually read from is refused with `NotAllowed` regardless of this capability — the write would land somewhere other than where the source is read from, so no grant lifts that refusal. See [Commands — UAIP.Editor.GameplayTags](commands.md#uaipeditorgameplaytags) |
| `GameFeatureCreate` 🧩 | Create and scaffold GameFeature Plugin definitions (requires `GameFeatures` + `GameFeaturesEditor` plugins). Refused while `DisableSave` is in force |
| `GameFeatureDelete` 🧩 | Delete a content-only GameFeature Plugin from the project's `Plugins/GameFeatures/` folder — `DeleteGameFeaturePlugin` (requires `GameFeatures` + `GameFeaturesEditor` plugins). Refused while `DisableSave` is in force. It is the base permission: a plugin that also holds other plugins or links needs the capabilities below as well |
| `GameFeatureNestedPluginDelete` | Also needed by `DeleteGameFeaturePlugin` when the plugin's folder holds another plugin, or lies inside another plugin. Denied by default. ⚠️ An inner plugin that is not registered with the engine is deleted as ordinary files **even when it has code modules**, because nothing then tells the command it is a plugin; a registered inner plugin that is disabled is taken off the plugin list together with the outer one, and an enabled one stops the deletion (`PreconditionFailed`). Granting it lets the session delete a plugin that lies inside another plugin on its own |
| `GameFeatureLinkedPluginDelete` | Also needed by `DeleteGameFeaturePlugin` when the plugin's folder holds a link (a junction, a symbolic link or any reparse point), or when a link above it takes the plugin's real location outside the real `Plugins` or `Plugins/GameFeatures` folder — for example `Plugins/GameFeatures` itself pointing elsewhere, or when the `Plugins` folder itself is a link out of the project and the plugin's real location is outside the project (a link that leads inside the project needs nothing). Denied by default. ⚠️ A link **inside** the plugin is removed as a link and what it points at stays. A link **above** the plugin is different: the plugin that is deleted is the real one the link leads to, which can be outside the project. Even with this capability the command refuses (`NotAllowed`) when the plugin's own folder is a link, when its real location is or lies above the `GameFeatures` folder, the `Plugins` folder, the project folder, the engine folder, one of their parent folders or the drive root, and when it cannot prove which link put the plugin outside the `Plugins` or `GameFeatures` folder, or outside the project (including a link that is the `Plugins` folder itself) |
| `GameFeatureOutsidePluginDelete` | Also needed by `DeleteGameFeaturePlugin` when the plugin is a content-only plugin under the project's `Plugins/` folder but outside `Plugins/GameFeatures/` — an ordinary plugin the engine does not treat as a GameFeature, including one an older version created directly under `Plugins/`. Denied by default; a missing grant is refused with `CapabilityNotAvailable` (`PolicyViolation` when explicitly denied). The command still refuses with `NotAllowed`, whatever the session holds, a plugin outside `Plugins/`, the `Plugins` folder itself, the `Plugins/GameFeatures` folder itself and the folders above it; a plugin with code modules stays refused too, and no check that the plugin is a GameFeature is made for the plugins this capability opens. ⚠️ Deleting such a plugin takes it off the plugin list and deletes its folder, but the engine keeps its mount point until the editor is restarted, and the plugin manager may decline to take an enabled plugin off its list (reported in `Warnings`) |
| `GameFeatureUnscannedPluginDelete` | Also needed by `DeleteGameFeaturePlugin` when the scan of the plugin's folder before the deletion could not be completed because a folder inside the plugin could not be listed. The command then cannot see a link or another plugin that may be inside, so it asks for `GameFeatureLinkedPluginDelete` and `GameFeatureNestedPluginDelete` as well as this one. Denied by default; a missing grant is refused with `CapabilityNotAvailable` (`PolicyViolation` when explicitly denied). The command still refuses with `NotAllowed`, whatever the session holds, when the plugin's own folder cannot be examined. ⚠️ The deletion can stop partway at the folder that cannot be listed, leaving part of the files on disk after the plugin has been taken off the plugin list |
| `GameplayCueEdit` 🧩 | Add / remove GameplayCue tags, create GameplayCueNotify assets, execute Cues on actors (requires `GameplayAbilities` plugin). `AddCueTag` and `RemoveCueTag`, including the `Toolset.` versions, also need `GameplayTagExternalSourceEdit` when the tag file is outside the project's own `Config/` directory (for example a plugin's tag file). `RemoveCueTag` also needs `GameplayTagRestrictedEdit` for a Restricted tag; `AddCueTag` cannot add to a Restricted tag list at all. Without them the call is refused with `CapabilityNotAvailable`, or `PolicyViolation` when the setting denies the capability explicitly |
| `EnhancedInputEdit` | Edit Input Action / Input Mapping Context assets — add / remove / modify mappings, modifiers, and triggers |
| `EnhancedInputReferenceEdit` | Required in addition to `EnhancedInputEdit` when a Trigger or Modifier property being written is — or contains — a reference of any kind (object / class / soft / weak / lazy / interface, delegate, field path). Decided from the type of the property being written, so it will not appear in the mapping mutators' declared `RequiredCapabilities` — see the note under [Level / Actor / Property editing](#level--actor--property-editing). Writing a struct or container additionally requires `PropertyStructuredEdit` |
| `EnhancedInputCustomTypeEdit` | Required in addition to `EnhancedInputEdit` when a Trigger or Modifier class comes from outside the `/Script/EnhancedInput` module — a project module, a plugin module, or a Blueprint subclass of `UInputTrigger` / `UInputModifier`. It gates `SetInputMappingTrigger` / `SetInputMappingModifier` / `SetInputActionTrigger` / `SetInputActionModifier` when such a class is named, and `RemoveInputMapping` / `DeleteInputAction` / `DeleteMappingContext` when the target holds an instance of one. Decided from the class named in the request (or found in the target) rather than from the command, so it does not appear in any handler's declared `RequiredCapabilities`. There is no separate "dangerous type" capability for this domain, and `UInputTriggerChordBlocker` (the trigger a Chorded Action creates internally) is refused regardless of any capability held. `UInputTriggerChordAction` is accepted like any other Enhanced Input trigger, and writing its `ChordAction` (a reference to an Input Action) requires `EnhancedInputReferenceEdit`, see [Commands — UAIP.Editor.EnhancedInput](commands.md#uaipeditorenhancedinput) |

#### Editor operations

| Capability | What it unlocks |
|---|---|
| `EditorKeyboardInputInject` | Simulate keyboard input to editor UI widgets — `PressKey` native and `Toolset.Editor.SlateInspector.PressKey` bridge (the bridge also now applies `AllowKeyboardInput` / `AllowKeyboardModifierInput` and the blocked-shortcut list; see [Commands Reference](commands.md#uaipeditoruiautomation) for the one place it stays stricter than native). From 1.3.1, `Submit: true` of `Toolset.Editor.SlateInspector.InputText` presses Enter and so needs this capability and `AllowKeyboardInput` too. It is not a lighter substitute for `EditorUIAutomationExecute`: see the note below the table |
| `EditorUIAutomationExecute` | Required **in addition to** `EditorUIAutomationControl` by the 15 commands that act on the editor UI: `ClickWidget`, `SelectMenuItem`, `InputText`, `SetCheckboxState`, `SetComboSelection`, `FillForm`, `DragGraphNode`, `ConnectGraphPins`, `AcceptDialog`, `CancelDialog`, `InvokeContextMenuAction`, and the `Toolset.Editor.SlateInspector` versions of `ClickWidget`, `InputText`, `SetComboSelection` and `FillForm`. DefaultDenied. **Granting it is the same as allowing arbitrary code to run**: a session that can click, type and press buttons in the editor can reach console commands, Python and anything else the editor offers. The commands that only look (`SnapshotUI`, `GetActiveDialog`, `WaitForWidget`, `HoverWidget`, …), `PressKey`, `DismissMenus`, `SelectAnimNotify` and `OpenPasswordTestWindow` do not need it |
| `EditorUtilityBlueprintExecute` | Required **in addition to** `EditorExecute` by `RunEditorUtilityBlueprint`. DefaultDenied. **Granting it is the same as allowing arbitrary code to run**: the graph of an Editor Utility Blueprint can do anything the editor can |
| `EditorNamedCommandExecute` | Execute low-level editor commands via `GUnrealEd->Exec` |
| `RuntimeLogVerbosityEdit` | Change log verbosity levels — `SetLogVerbosity` native and `Toolset.Editor.Toolset.Logs.SetVerbosity` bridge |
| `EditorViewportAnnotationCapture` | Capture annotated viewport images with world-coordinate labels — `CaptureViewportImageAnnotated` |
| `EditorArbitraryTabControl` | Open, close, and enumerate editor tabs by their Slate `FTabId` — `OpenTabById`, `CloseTabById`, `ListSpawnableTabs`. Distinct from the DefaultAllow `EditorWorkspaceControl`, which only reaches asset-editor tabs through `AssetPath`: an arbitrary `TabId` can run a third party's bound delegate — `CanSpawnTab`/`OnSpawnTab` when opening, `OnCanCloseTab`/`OnTabClosed` when closing, and the display-name/tooltip `TAttribute` accessors when listing — including internal tabs never shown in a menu. `ListSpawnableTabs` requires the same capability rather than being DefaultAllow: enumerating carries the same delegate-execution risk, and the only use for the list is deciding what to open or close. Closing is not limited to tabs this session opened — any tab currently open can be closed, including ones a human has open for their own work, and closing bypasses the tab permission list entirely so that cleanup never fails after a permission change |
| `EditorWindowStateControl` | Minimize the editor main window and restore it from the minimized state — `SetEditorWindowState`. `CaptureEditorTabImage` and `CaptureGraphViewportImage` also need it to restore a minimized window (or a minimized window above it) that holds a tab behind another tab, since bringing that tab forward restores the window; without it they refuse with `NotAllowed` and `Reason: Minimized` before touching the tab, and they need no capability to run otherwise. It moves a window the user is looking at, so it is not DefaultAllow. Restoring does not take the keyboard focus from an application the user is working in: Windows keeps the editor behind it. It is registered in the demo build too and is **not** marked as unavailable there, because the command is part of the demo. The demo's `DefaultUAIP.ini` does not grant it; add `+AllowedCapabilities=EditorWindowStateControl` to use the command |
| `EditorWidgetPasswordTextRead` | Include the plain value of a password field (or of a field whose password state cannot be determined) in the response of `SnapshotUI` called with `IncludeFieldValues: true`. It has no effect unless the safety setting `AllowPasswordFieldRead` is also on — see below. The value is in the response only — up to 16 values of 256 characters — and never in the saved snapshot, the log or the completion notification |

> ⚠️ **Before you grant `EditorUIAutomationExecute` or `EditorUtilityBlueprintExecute`.**
>
> - Each line allows arbitrary code to run, so grant it only to an environment where that is acceptable. UAIP's shipped `DefaultUAIP.ini` does not grant either one; it only mentions them in a comment. Add the line under `[UAIP.SafetyPolicy]` before you start the editor, or call `ReloadCapabilities` after adding it.
> - **The grant reaches every session that no role excludes.** `[UAIP.Roles]` lists only what a role loses, so a line in `+AllowedCapabilities` applies to every session whose role does not name the capability in its `DeniedCapabilities`. To keep a role away from UI operation, add `EditorUIAutomationExecute` to that role's `DeniedCapabilities`; do the same with `EditorUtilityBlueprintExecute`.
> - **`EditorKeyboardInputInject` is not a lighter substitute.** `PressKey` can aim at a widget, so Enter or Space on a button runs whatever the button runs. To stop UI operation **and** key input, deny both `EditorUIAutomationExecute` and `EditorKeyboardInputInject`. To stop the commands that only look at the screen, and the three exceptions that need no grant (`DismissMenus`, `SelectAnimNotify`, `OpenPasswordTestWindow`), deny `EditorUIAutomationControl` as well. A denied capability comes back only when you remove the `+DeniedCapabilities` line and restart the editor; `ReloadCapabilities` does not lift a deny.
> - **Denying one capability does not stop every Editor Utility Blueprint.** `RunEditorUtilityBlueprint` is not the only way one runs. `OpenTabById` (`EditorArbitraryTabControl`) can reopen the tab of an Editor Utility Widget, and `ValidateAssets` (`AssetValidationExecute`) runs the validators a project registered, which can be Editor Utility Blueprints. A session that is allowed UI operation, key input, console commands or Python can start one too. Denying `EditorUtilityBlueprintExecute` closes `RunEditorUtilityBlueprint` and nothing else.
> - `AcceptDialog` and `CancelDialog` are among the commands that need `EditorUIAutomationExecute`; see [Modal dialogs opened by a write](commands.md#modal-dialogs-opened-by-a-write).

**Reading a password field in the editor — `AllowPasswordFieldRead` and `EditorWidgetPasswordTextRead`.** `SnapshotUI` called with `IncludeFieldValues: true` returns the plain value of a password field, and of a field whose password state cannot be determined (a multi-line input box is one), only when **both** of these hold: the safety setting `AllowPasswordFieldRead` is on, and the session holds the capability `EditorWidgetPasswordTextRead`. If either is missing, the value is withheld and the response says why (`Result.SecretValuesWithheldReason`): `PasswordTextWithheldBySafetyPolicy` when the setting is off, whatever the capability, or `PasswordTextWithheld` when the setting is on and the capability is missing. The command itself does not fail, because `SnapshotUI` does not require `EditorWidgetPasswordTextRead`.

- Set `AllowPasswordFieldRead=True` under `[UAIP.SafetyPolicy]`, or start the editor with `-uaip-policy-allow-password-field-read=True`. It is read at startup and is not reloaded by `ReloadCapabilities`, so restart the editor. Grant the capability with `+AllowedCapabilities=EditorWidgetPasswordTextRead`.
- It is independent of `AllowRuntimePasswordFieldRead` (the game viewport; see below) and of `AllowPasswordFieldWrite` (writing). `QueryCapabilities` reports the state as `OperationalConstraints.IsPasswordFieldReadAllowed` and `OperationalConstraints.IsRuntimePasswordFieldReadAllowed`.
- The value is returned in the response only (`Result.PasswordFieldValues`), never in the saved snapshot, the log or the completion notification. What the AI client does with a response after receiving it is outside UAIP.
- The `Toolset.Editor.SlateInspector.SnapshotUI` bridge does not unlock the value of an input field, whatever is granted: it hides those lines instead. That hiding is best effort, so use the native `SnapshotUI` for password fields (see [Commands](commands.md#uaipeditoruiautomation)).
- UAIP guards the boundary between the AI client and the editor. Code running inside the editor process — other plugins included — can read every Slate widget, password fields too, and is treated as trusted: a value that such code places where UAIP reads a label (an accessibility text, a hint text or a `Tag` bound to a secret, a label extractor or widget role registered with the Slate inspector toolset) is outside what UAIP protects.

#### Answering a modal dialog from another session

| Capability | What it unlocks |
|---|---|
| `EditorCrossSessionDialogControl` | Running write commands, which is what answering takes, from a session other than the one whose write a modal dialog stopped, while that dialog is open |

By default only the session whose write was stopped (or that sent the `ClickWidget` that opened the dialog) can run write commands while the dialog is open, even if `ClickWidget` and the like are on `StarvedTickAllowList`. A session that holds this capability, and still holds it after its role is applied, may too, **provided it can also run the command that was stopped** (and, for a dialog opened by `ClickWidget`, `ClickWidget` itself), so holding it never lets a session do more than it could do anyway. Without both, the request is refused with `NotAllowed` and no button is pressed.

- A request that names no `SessionId` cannot use it: a REST call without a `SessionId` is a session of its own that cannot be identified, so it cannot answer another session's dialog even when the capability is granted.
- It does not move the result: `BlockedCommand` and the final result of the stopped write are never returned to the session that answered.
- Grant it with `+AllowedCapabilities=EditorCrossSessionDialogControl` under `[UAIP.SafetyPolicy]`. It is DefaultDenied. A dialog nobody can answer is closed by `[UAIP.ModalDialog] UnansweredTimeoutSeconds` instead (see [Configuration](config.md#uaipmodaldialog--closing-a-dialog-nobody-answers-off-by-default)).
- What can answer at all is decided first by `StarvedTickAllowList`; see [Modal dialogs opened by a write](commands.md#modal-dialogs-opened-by-a-write).
- `AcceptDialog` and `CancelDialog` also need `EditorUIAutomationExecute` (DefaultDenied; see [Editor operations](#editor-operations)). Listing them on `StarvedTickAllowList` is not enough without it.

#### Closing floating windows

| Capability | What it unlocks |
|---|---|
| `EditorForcedFloatingWindowControl` | Letting `OpenAsset`, `CloseAsset`, `CloseEditorTab`, `OpenTabById`, `CloseTabById`, `SelectAssets`, `SetContentBrowserPath` and `FocusEditorTab` (with `GraphName`) close a floating window in a way that skips the cleanup its owner would have run, where they refuse by default for safety |

In an editor older than UE 5.8 that does not draw (and was not started with `-RenderOffScreen`), these commands refuse with `NotAllowed` and `Reason: Headless` in two situations, because a floating window left open would terminate the editor at the next layout save (see [Floating window refusals](commands.md#floating-window-refusals)):

- a floating window that does not belong to the command is open;
- for `CloseTabById`, the floating window of the target tab also holds other tabs, a child window, or a tab that contains its own tabs (an asset editor, for example).

A session that holds this capability gets the command carried out instead: the floating windows are closed in a safe way first (the whole window, for `CloseTabById`), and the command goes on. The response lists what was closed in `Result.ClosedFloatingWindows` (each element has `WindowTitle` and `TabIds`), so the caller can tell that the owners' cleanup did not run. If a window cannot be closed, the answer is `InternalError` with `Result.RemainingFloatingWindows`, and the editor should be shut down at once with `ShutdownEditor`.

- Grant it with `+AllowedCapabilities=EditorForcedFloatingWindowControl` under `[UAIP.SafetyPolicy]`. It is DefaultDenied. It is registered in the demo build too, and it is not marked as unavailable there. It has no effect in UE 5.8 or later, in an editor that draws, or with `-RenderOffScreen`, because nothing is refused there.
- No command lists it in its required capabilities: the commands stay callable without it, and they check it for the calling session. A request that names no `SessionId` cannot use it.
- It lifts only the refusals made for safety. It does **not** lift refusals that cannot be avoided by closing something: a tab that has no place in the main window and would open as a floating window (`OpenTabById`, or a Content Browser that opens as one), an `OpenAsset` with no level editor tab to put the editor in, or an operation that leaves a new floating window behind. Those are still refused with `Reason: Headless`.

Two dangers remain even when it is granted, so grant it only for a session that needs it:

1. **A torn-down asset editor can leave a broken registration behind.** An asset editor (or any tab that contains its own tabs) closed this way does not get its own close handling. The editor's asset-editor subsystem can keep a broken toolkit registered, and later operations that touch that editor can be affected.
2. **A modal window of someone else can be destroyed.** Destroying a floating window also destroys the modal windows opened from it. If another owner is running a modal loop in one of them, that owner's code can end in a way it does not expect.

#### Toolset bridges during a Play session

| Capability | What it unlocks |
|---|---|
| `ToolsetEditDuringPlaySession` | Running a Toolset bridge command that changes the editor while a Play or Simulate session is in progress. It also lifts the same refusal of `CreateCueNotifyAsset`, `ExecuteCueOnSelectedActor` and Level Sequence creation with `CreateAsset`. Not part of the demo build (`NotInThisEdition`) |

A Toolset bridge command that writes is refused with `NotAllowed` while a Play or Simulate session runs, before its arguments are checked. The message gives the reason and names the capability. Bridges that only read, and the ones that are meant to work during a session (starting and stopping Play, Slate inspector UI operations, selecting and opening assets, setting a log verbosity, Animation Assistant playback and view commands, Niagara `SetSystem` / `SetVariable`, the Control Rig anim mode settings and selection commands), are not affected. `ToolsetEditDuringPlaySession` is DefaultDenied: grant it with `+AllowedCapabilities=ToolsetEditDuringPlaySession` (`ReloadCapabilities` applies it without a restart). A call that carries no session (a direct HTTP request without `SessionId`) is never unlocked by it. A session that names it in `DeniedCapabilities` is refused without a hint to ask for permission.

#### Script execution

| Capability | What it unlocks |
|---|---|
| `PythonScriptExecute` 🧩 | Run Python scripts in the editor (`RunEditorPythonScript`; requires `PythonScriptPlugin`) |
| `PythonCommandExecute` 🧩 | Execute dynamically registered `@uaip_command` Python commands (requires `PythonScriptPlugin`) |
| `PythonExtensionLoad` 🧩 | Rescan and reload registered Python commands (`ReloadPythonCommands`; requires `PythonScriptPlugin`). Also required for the editor's own startup scan of the project's `Scripts/UAIPCommands/**/*.py` to run — without it, no Python commands are registered at launch; grant it and call `ReloadPythonCommands` (or restart with it already granted) to pick them up |

#### Scenario execution

| Capability | What it unlocks |
|---|---|
| `ScenarioUndeclaredParamSensitiveValueInject` | Lets a scenario pass a sensitive value — a part of an earlier step's response that the command declares as sensitive, such as the `PasswordFieldValues` of `SnapshotUI` — to a parameter that the receiving command has **not** declared as a destination for sensitive values. Without it such a step is refused before it runs: `PolicyViolation` with `Result.Reason: SensitiveValueToUndeclaredParam`. Keys are compared exactly, case included. See [Sensitive values and where they are masked](commands.md#sensitive-values-and-where-they-are-masked) for the declared destinations |

> ⚠️ **Granting this capability fully releases the protection of sensitive values for the scenarios of the session that holds it.** The receiving command may write the value into its response `Result` or `Data`, into its artifacts and into its own log, and a later step may read that response and carry the value on — a chain that UAIP does not check. What UAIP still guarantees is only that the `ErrorMessage` of such a step is replaced by a fixed sentence and that the recorded request stays masked. The statement that a plain password value travels by only one path does not hold for that session. Grant it only where the AI client may see the value, and only to the sessions that need it.

Enable it in `[UAIP.SafetyPolicy]`; where `AllowCapabilityReload=True` it can be applied with `UAIP.Core.ReloadCapabilities`:

```ini
[UAIP.SafetyPolicy]
; +AllowedCapabilities=ScenarioUndeclaredParamSensitiveValueInject
```


#### Runtime — restricted operations

| Capability | What it unlocks |
|---|---|
| `RuntimeCVarRead` | Read engine-wide CVar values — `UAIP.Runtime.Engine.CVar.GetConsoleVariable`, `SearchConsoleVariables` (owned by `UAIPRuntimeEngineManagement`). The old names `UAIP.Runtime.World.GetConsoleVariable` and `SearchConsoleVariables` run these commands and need the same capability |
| `RuntimeCVarEdit` | Set or reset CVar values — `UAIP.Runtime.Engine.CVar.SetConsoleVariable`, `ResetConsoleVariable` (sensitive names and `ECVF_ReadOnly` CVars are rejected; `ECVF_Cheat` CVars additionally require the `AllowCheatCVarWrite` SafetyPolicy switch; owned by `UAIPRuntimeEngineManagement`) |
| `CVarInspect` | Search CVars with sensitive-pattern filtering — `Toolset.Editor.Toolset.EngineManagement.SearchCVars` bridge and its deprecated alias `Toolset.Editor.Toolset.World.SearchCVars`, both under the same capability (owned by `UAIPEditorEngineManagement`) |
| `RuntimeActorEdit` | Spawn, destroy, teleport, and possess actors during PIE |
| `RuntimeConsoleCommandExecute` | Execute console commands at runtime via `UWorld` |
| `RuntimeDataLayerControl` | Change the runtime state of a World Partition Data Layer in a running play world — `UAIP.Runtime.World.SetDataLayerRuntimeState`, and that command alone. Observing that state (`ListDataLayerRuntimeStates`, `GetDataLayerRuntimeState`), waiting for streaming to settle (`WaitForDataLayerStreaming`) and enumerating play worlds (`ListPlayWorlds`) need no capability at all. Held apart from `WorldPartitionEdit` / `DataLayerEdit`, which author Data Layers in the level asset: this one changes only what a running session has loaded, and changes nothing that is saved to disk |
| `RuntimeInputInject` | Inject keyboard / Enhanced Input / legacy input events into PIE (`InjectInputKey`, `InjectEnhancedInputAction`, `AddMappingContext`, `SetInputMode`, `FlushInput`, …)Operating the UI of a running game is a separate capability, `RuntimeUIInputInject` (see [Runtime game viewport UI](#runtime-game-viewport-ui)) |
| `RuntimeNiagaraEdit` 🧩 | Set Niagara user variables / replace Niagara system at runtime (`SetVariable`, `SetSystem`; requires `Niagara` plugin) |
| `RuntimeGASEdit` 🧩 | Change GAS state during PIE — `GrantAbility`, `RemoveAbility`, `ClearGrantedAbilities`, `ApplyEffect`, `RemoveEffect`, `ClearActiveEffects`, `SetAttributeValue`, `ResetAttributesToBase`, `SendGameplayEvent` (requires `GameplayAbilities` plugin). Reading GAS state is `RuntimeGASInspect`, which is DefaultAllow |
| `RuntimeGauntletExecute` | Launch Gauntlet automated test sessions |
| `RuntimeGauntletUnrestrictedArgumentExecute` | In `RunGauntletTest`, allow arguments that change what the test targets or how the child process behaves. ⚠️ This now includes arguments that make the engine run something (a console command, a commandlet, Python, a console variable, an `-ini:` other than `-ini:UAIP:`, a plugin, a message bus, an external command entrance), checked wherever they appear, so a test name or a map path that merely contains a word such as `commandlet` needs it too. A switch whose name ends in `INI=` (for example `DEFENGINEINI=`) is refused whatever is granted. Also allowed: the parenthesized per-test parameter syntax on a test name, dangerous keys, keys that start with the test name, and values such as absolute paths, UNC paths and URLs (also values that start with `-` and a letter). It also allows what its quoting carries unchanged: values with spaces, punctuation such as `, ; = ( )` or non-ASCII text, test names in the extended form (a name with spaces around it, punctuation such as `; = +` or non-ASCII text, a per-test parameter list with spaces or nested parentheses: `Test1, Test2`, `A(p2=foo bar)`, `Ns.Outer+Inner`), and keys that also use `. - : / +` or that start with a digit or `_`. In a test name `,` separates the tests and `( )` encloses the per-test parameters, so `A.Test,B.Test` needs no capability. `& \| < > % ^`, `"`, `\`, `..`, control and bidirectional characters, unpaired surrogates and the length limits stay refused even with it. **The reach of this capability widened: sessions that already hold it can pass all of the above, and the `profile` key lets a Gauntlet profile file run another AutomationTool command and set environment variables.** UAIP does not check the file path (neither whether it exists nor whether it is absolute), and Gauntlet silently ignores a path that does not exist, so grant it only to sessions you trust. A key written with the extended characters is recorded as `TestParamKeys` in the artifact, so do not put a secret in a key |
| `RuntimeGauntletUnsafeProjectPathExecute` | In `RunGauntletTest`, allow a project path (or the project's `Saved` directory, which the report directory is built from) that contains `&`. Without it the call fails with `CapabilityNotAvailable` (`PolicyViolation` when it is in `DeniedCapabilities`). **Granting it makes `cmd.exe` run the text after the `&` as a command of its own**, in addition to the test: grant it only for a project location you trust. When the report directory holds an `&`, the session ID is held to ASCII letters, digits, `-`, `_` and `/` so that a caller cannot add words to that command, and any other character in it is refused with `PolicyViolation`. It does **not** lift the other path rules (a `"` `\|` `<` `>` in the project path, or an engine path with `&` `%` `^`, stays refused), and `RuntimeGauntletUnrestrictedArgumentExecute` does not grant it either |

#### Runtime PIE launch arguments

When PIE starts a child process, the editor builds its command line from settings: Editor Preferences (Additional Launch Parameters, the server launch parameters and game options, the server map override, the preview language and platform, the network emulation profile, Play Credentials), the URL options and the open map. UAIP checks those settings against allow lists and against what the engine would run. This covers every start of a child process, not only `StartPIE`: Standalone play, a dedicated server or an extra client when "Run Under One Process" is off, a launch on a device, and a client added while PIE runs. With the default settings, a setting outside the allow lists is refused or removed. Both capabilities below are DefaultDenied and lift that, one for `StartPIE` and one for everything else.

| Capability | What it unlocks |
|---|---|
| `RuntimePIELaunchArgumentExecute` | In `StartPIE` with `LaunchType` `NewProcess`: settings outside the allow lists, and arguments that make the engine run something (a console command, a commandlet, Python, a console variable, an `-ini:` other than `-ini:UAIP:`, a plugin, a message-bus, Remote Control or named-pipe entrance). Asked of **the session that calls `StartPIE`**, so a role can narrow it. It never unlocks an argument that would lift UAIP's own restrictions (`-uaip-...`, `-ini:UAIP:`, or a switch that reads arguments or ini settings from another file). The grant means that the calling session accepts what the settings hold when it calls: other sessions and people can write the same settings, so a successful response lists the settings that relied on it in `Result.FieldsAllowedByCapability` (names only). It does not apply to a setting that changed after the call (see below) and not to any launch that does not come from `StartPIE` |
| `RuntimePIEUnattributedLaunchArgumentExecute` | The same, for the launches that do not come from `StartPIE` (pressed by a person, by a UI automation command, by a client added during PIE, by a device launch) and for a `StartPIE` setting that changed after the call. Nobody can be shown to have written such a setting, so this capability is asked of **no session**: only the process-wide grant in `[UAIP.SafetyPolicy]` counts. **Granting it applies to every agent that can operate the editor UI, role-restricted ones included, and to people.** A role cannot deny it, and a session whose role removes capabilities will not see it in its capability list although it still applies. `+DeniedCapabilities=RuntimePIEUnattributedLaunchArgumentExecute` is honoured: the launches are then checked against the allow lists only, and the log says it is denied |

Grant either one with `+AllowedCapabilities=` in `[UAIP.SafetyPolicy]`, as for any DefaultDenied capability (see [Enabling DefaultDenied capabilities](#enabling-defaultdenied-capabilities)). While it is not granted it shows up in the `IncludeUnavailable: true` list of `QueryCapabilities`.

**Allow lists.** Two keys in `[UAIP.SafetyPolicy]` of `Config/DefaultUAIP.ini` let a setting through with no capability. They are read once at startup (a capability reload does not change them), have no CLI flag, and are not reported by `QueryCapabilities`:

```ini
[UAIP.SafetyPolicy]
; A flag name: "-" then letters, digits, "_" or "."; a trailing "=" means it takes a value (-ResX=)
+AllowedPIELaunchArguments=-MyFlag
; A URL option key: letters, digits or "_"
+AllowedPIEURLOptions=MyOption
```

- Built in, with no ini line: the flags `-log`, `-windowed`, `-fullscreen`, `-ResX=`, `-ResY=`, `-WinX=`, `-WinY=`, `-ForceRes`, `-nosound`, and the URL option `Listen`. `game` is not built in; add it if you need it. Names are compared without regard to case. A flag that ends in `=` needs a value, one that does not end in `=` takes none.
- A line that is malformed, or that names an argument UAIP never lets through (a reserved argument, or one that makes the engine run something), is ignored with a Warning at startup.
- Such lines widen what every environment that reads the file accepts. Do not leave one in a shared ini by accident.

**What each setting must look like** to pass without a capability:

| Setting | Rule |
|---|---|
| Argument fields (Additional Launch Parameters, server launch parameters) | Each flag is on the flag allow list, with a value of ASCII letters, digits and `. _ + -` only (no path, quote, space, comma, `=`, `:`, `/` or `\`) |
| URL options (the options field, the server game options) | The field is empty or starts with `?`; each key is on the URL option list; each value follows the same character rule |
| The open map and the server map override | `/` first and at least two path segments, as in `/Game/Maps/Name`. Each segment holds letters or digits of any script plus `_` and `-`, so Japanese names pass. A space, a symbol, a name that does not start with `/`, or a last segment that ends in `Commandlet` needs the capability |
| Preview language, preview platform, network emulation profile name | ASCII letters, digits, `_` and `-` only. No allow list |
| Play Credentials | Checked only when the engine passes them to the child. Empty passes; otherwise ASCII letters, digits and `. _ + @ -` (the login field also allows `:`). A password with symbols needs the capability. A value that looks like an argument that lifts UAIP's restrictions (such as `ini=`) never passes |
| All of them | A combined URL that ends in `commandlet` is refused. The server fields are always checked, whatever the net mode |

**`StartPIE`.** With `LaunchType` `NewProcess`, the settings are checked when the call arrives (refusals and their codes are in [Commands — UAIP.Runtime.PIE](commands.md#uaipruntimepie)) and again right before the processes are created. Settings that were checked and have not changed are judged against `RuntimePIELaunchArgumentExecute` of the calling session. A session that has ended by then counts as not granted. A setting that changed after the call is judged against `RuntimePIEUnattributedLaunchArgumentExecute`, as for the launches below. The response lists the settings that went through only because of the grant in `Result.FieldsAllowedByCapability`.

**Launches that do not come from `StartPIE`.** Nobody can say who pressed Play, so these are judged against the allow lists and, if granted, `RuntimePIEUnattributedLaunchArgumentExecute`. The check runs right before the child process is created:

- An argument field or URL options that fail are rebuilt from the parts that pass, and the launch goes on.
- A setting that cannot be rebuilt (the server map override, the network emulation profile name, the open map, the preview language and platform, Play Credentials, the extra arguments carried by the play request itself) ends the launch: the child process is terminated right after it is created. A rebuild whose combined URL still ends in `commandlet` ends it too.
- A client added while PIE is running can only be checked once it exists: it is terminated, not rebuilt, when a setting fails. Settings changed after PIE started are checked at that moment.
- A device launch (Launcher) reads only Additional Launch Parameters, the open map and the preview language, so only these three are checked. Additional Launch Parameters is rebuilt; an element that contains `"` is removed whatever the capability, because it could reach the launch tool's own arguments; if the rebuilt value still fails, that launch runs with it emptied (your preference is not changed). A device launch cannot be terminated: if the open map or the preview language fails, the editor log gets an Error and nothing else happens.
- Each rebuild or termination writes a Warning to the editor log: the name of the setting, whether it was rebuilt or terminated, the allow-list line that would allow it and the capability that would unlock it. Values are never logged. There is no response to send.

This also applies to what a person typed into Editor Preferences: a value outside the allow lists is removed until the operator adds it to the ini lists or grants the capability.

**What this relies on.** The allow lists and the two grants are ini settings. They protect only while nothing an agent can call writes `[UAIP.SafetyPolicy]` or `[UAIP.CommandPump]` of `DefaultUAIP.ini` (for example a settings-writing command followed by an editor restart), and while the agent cannot write that file directly. Treat the ability to write UAIP's own ini as being as strong as granting these capabilities. Launch arguments an agent supplies through the MCP Bridge are covered separately — see [MCP Bridge → Configuration](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/configuration.md#what-a-reload-does-not-change-by-default).

#### Runtime Insights trace capture

Unreal Insights tracing is split into four capabilities because reading the state of tracing, altering it, taking the raw capture file, and analysing a capture are four different decisions.

| Capability | What it unlocks |
|---|---|
| `RuntimeInsightsControl` | Start, stop, pause and resume a trace, mutate its channel set, and write bookmarks and regions into it — `StartTrace`, `StopTrace`, `PauseTrace`, `ResumeTrace`, `SetTraceChannels`, `AddTraceBookmark`, `BeginTraceRegion`, `EndTraceRegion` |
| `RuntimeInsightsTraceFileRead` | Hand the captured `.utrace` file itself over as an artifact (`StopTrace` with `AttachTraceFile: true`). Gated separately from `RuntimeInsightsControl`, and never required to *stop* a trace — a session without it can always stop cleanly, the file is simply skipped |
| `RuntimeInsightsTraceAnalysisRead` | Analyse a captured trace and read the extracted sections — `AnalyzeTrace`, `GetTraceAnalysisStatus`, `GetTraceAnalysisResult`. Only registered in builds where trace analysis is supported |

> ⚠️ **Taking the `.utrace` file discloses more than any channel setting suggests.**
> The full process command line — absolute paths, the user name and every launch option — is written through an always-on internal channel that can neither be listed nor turned off. It is therefore present in **every** trace file regardless of which channels were recorded, and setting `AllowLogDump=False` does **not** prevent it. This is the reason `RuntimeInsightsTraceFileRead` exists as its own DefaultDenied capability.
> The analysis commands are not equivalent: the `Diagnostics` section reports a sanitised command line, so an analysis result and the raw `.utrace` disclose different things.

**Channel disclosure gating.** Trace channels are classified by what they can disclose (log text, host paths, screen content, network data, asset structure, code structure, or nothing beyond timings). `StartTrace` is rejected with `PolicyViolation` when the effective channel set records log text and `AllowLogDump` is false, so Insights cannot be used to route around the flag that gates `DumpOutputLog`.

Attaching the raw file is then decided per disclosure class, on top of the `RuntimeInsightsTraceFileRead` capability:

| What the recorded channels could disclose | What has to be set for the file to be attached |
|---|---|
| Nothing beyond timings, asset structure, code structure | Nothing — the analysis sections report these unredacted anyway, so the file discloses nothing they do not |
| Log text (`log`, `bookmark`, `region`) | `AllowLogDump` — the same flag that decides whether those channels may record at all and whether the matching analysis sections may be extracted |
| Host paths (`file`, `cook`), screen content (`screenshot`), network addresses (`net`) | `AllowDisclosingTraceAttachment` — the analysis sections sanitise, mask or reduce these to metadata, and the raw file does none of that |
| A channel this build does not classify | Refused whatever is set — nothing knows what such a channel records, so no setting can speak for it |

Attaching is refused regardless of those settings for a channel set that was mutated while recording, for a trace recovered as an orphan, and for files larger than 64 MB.

> ⚠️ **In the editor, attaching normally needs both flags.** The engine enables `cpu`, `gpu`, `frame`, `log`, `bookmark`, `screenshot` and `region` at editor startup even without a `-trace` argument, so virtually every trace captured in the editor carries both log text and screen content. UAIP will not turn those channels off for you — channel state is process-global and disabling them would break a measurement someone else set up. Set **both** `AllowLogDump=True` and `AllowDisclosingTraceAttachment=True` if you want the `.utrace` file itself.
>
> `StartTrace` says so up front rather than letting you find out after several hundred megabytes: when the channels that would be recording carry something the policy withholds the raw file for, its `Data.Warnings[]` contains an `AttachDisabledByPolicy` entry naming those channels and the setting that would allow them. `StopTrace` still succeeds in that case — it reports `AttachSkippedReason: "DisclosureChannelPolicy"` instead of returning the file, so a cleanup step never fails and leaves a trace running.

> ⚠️ **The channel set is sampled about once per second.** A channel enabled and disabled again inside that window can be missed, which is precisely why attaching the raw file is gated by its own capability rather than by the observed channel set alone. Treat the polling loop as a safety net, not as a guarantee.

**Scope of the network-destination restriction.** No command in this module can send a trace to a network destination — the connection type is hard-coded to a file inside UAIP's own trace directory, and no parameter exposes it. The `trace.` console prefix is additionally on the `ExecuteConsoleCommand` deny-list, so `Trace.Send` / `Trace.Start` / `Trace.Enable` cannot be reached through that command. That deny-list covers one route, not every route: an editor with `PythonScriptPlugin` enabled can still reach the same console commands through `RunEditorPythonScript`, which is why `PythonScriptExecute` is a capability of its own. Read this as "no command here sends a trace to the network", not as "nothing in the editor can".

**Analysing traces captured outside UAIP.** By default `AnalyzeTrace` only accepts a file name that `ListTraceFiles` reported, which keeps it inside UAIP's own trace directory. To analyse a `.utrace` produced by a packaged build, another machine or a CI run, **both** of these must be set in `[UAIP.SafetyPolicy]`:

```ini
AllowExternalTraceAnalysis=True
ExternalTraceDirectory=D:/TraceDrop
```

Either one alone opens nothing. The path passed as `ExternalTracePath` is then required to resolve inside that directory.

> ⚠️ **Symbolic links and junctions are not resolved.** A link placed inside `ExternalTraceDirectory` that points somewhere else is followed. Point `ExternalTraceDirectory` at a directory kept for UAIP alone — not at a shared drop location, a user profile folder, or the project directory.

> **This is a scope limitation, not a structural guarantee.** `RunEditorPythonScript` still reaches the engine's trace system directly — Python execution is a known path around the capability layer, and it is managed by the capabilities that command requires (`EditorExecute` plus `PythonScriptExecute`, which is DefaultDenied) rather than by anything in this module. `GetTraceStatus` can report a networked destination such as `TracingToServer`; that is observability of something else's trace, not something UAIP can produce.

#### Runtime SaveGame slots

The save game slot commands ([`UAIP.Runtime.SaveGame`](commands.md#uaipruntimesavegame)) are split by what they expose or change. Listing slots and snapshots and reading slot metadata is DefaultAllow (`RuntimeSaveGameInspect`, above). The three capabilities below are denied by default. The module has no plugin requirement, so none of them carries 🧩.

| Capability | What it unlocks |
|---|---|
| `RuntimeSaveGameContentRead` | Read the property values stored in a slot — `DumpSaveGame`, and `WriteSaveGame` with `BaseSlotName` (patching reads and restores the base slot first). Denied by default because a save file can hold personal data and the secret masking at run time is a judgement, not a guarantee (see **Run-time dumps** under [Reading secret values in plain text](#reading-secret-values-in-plain-text)). For `WriteSaveGame` it is decided from the presence of `BaseSlotName`, so it does not appear in that command's `RequiredCapabilities` |
| `RuntimeSaveGameEdit` | Delete, copy, write, snapshot and restore slots, and delete snapshots — `DeleteSaveGame`, `CopySaveGameSlot`, `WriteSaveGame`, `SnapshotSaveGame`, `RestoreSaveGame`, `DeleteSaveGameSnapshot`. Denied by default because each of these either replaces or removes user data, or copies its raw bytes into the UAIP working directory. A deleted slot cannot be recovered |
| `RuntimeSaveGameUnvalidatedEdit` | Skip the header check of the bytes a copy or a restore is about to store — `SkipValidation: true` on `CopySaveGameSlot` and `RestoreSaveGame`. Required **in addition to** `RuntimeSaveGameEdit`. Decided from the parameter value, so it does not appear in either command's `RequiredCapabilities`. Not needed to restore a snapshot's unchanged bytes to the slot they were taken from, which skips the check by itself |

> ⚠️ **`RuntimeSaveGameEdit` alone is enough to take the contents of a save out.** `SnapshotSaveGame` copies the raw bytes of a slot into the `SaveGameSnapshots` folder of the UAIP working directory, and anyone who can read that directory can read them — a save in the engine's format keeps property names and string values readable in those bytes. Withholding `RuntimeSaveGameContentRead` stops `DumpSaveGame` from turning a slot into JSON; it does not stop a session that holds `RuntimeSaveGameEdit` from reaching the same contents through a snapshot file. Grant `RuntimeSaveGameEdit` only where reading the saves would be acceptable too.

> ⚠️ **Secret masking at run time is a judgement, not a guarantee.** `DumpSaveGame` hides a field it judges to be secret (by its metadata, a secret-looking name or its type) as `***` and lists it in `Result.MaskedFields`, but a field that gives no such hint is returned as it is stored. The answer is to keep `RuntimeSaveGameContentRead` denied unless the saves may be read. A `DumpSaveGame` artifact stays in the artifact store until artifact garbage collection removes it (`[UAIP.ArtifactGC]` in [Configuration](config.md)), so it outlives the call that produced it.

> **Snapshots stay until they are deleted.** A snapshot holds the raw bytes of the slot as they were, and it stays in the UAIP working directory until `DeleteSaveGameSnapshot` removes it. There is no limit on the number or the total size of snapshots, and nothing deletes them automatically.

> ⚠️ **`SkipValidation` can leave a slot that stops the game.** With the check skipped, a slot in a game's own format, a damaged one, one of an unsupported version or one whose class is not loaded can be copied or restored to any slot, and the game that later loads it can stop. Only the size limit still applies.

**What the checks cover, and what remains a risk.** A slot UAIP writes is validated up to the SaveGame header — layout, versions and class — so a game that loads it is not stopped by its header. The values in the body are not checked. Two cases skip even the header check: restoring a snapshot's unchanged bytes to the slot it was taken from (that only brings back what was there), and `SkipValidation`. When UAIP itself reads the body of a slot (`DumpSaveGame`, and `WriteSaveGame` with `BaseSlotName`), it refuses, before reading, the known ways in which a property whose type changed in the class stops the engine — see [Commands — Refused before the body is read](commands.md#refused-before-the-body-is-read). It does **not** look inside structs that serialize themselves (such as `InstancedStruct`), and it does not prevent every way a damaged body can stop a load: an out-of-range value inside the body (an extreme element count, for instance) is accepted as the same risk the game takes when it reads the same file, and the file size limit mitigates it. A slot brought in by a copy or a restore can likewise stop the game that reads it when its body is damaged.

**Settings — `[UAIP.SaveGame]`.** Two settings in `Config/DefaultUAIP.ini` control the save game commands:

```ini
[UAIP.SaveGame]
bAllowWritesDuringPIE=False
MaxSaveFileBytes=67108864
```

| Key | Default | Meaning |
|---|---|---|
| `bAllowWritesDuringPIE` | `False` | Whether `DeleteSaveGame`, `CopySaveGameSlot`, `WriteSaveGame` and `RestoreSaveGame` may run while an editor Play In Editor session is running. `False` refuses them with `NotAllowed`, because the running game may read or overwrite the same slots. Set `True` when you accept that the game and these commands share the slots. Has no effect in `-game` and packaged builds, where they are never refused for this reason |
| `MaxSaveFileBytes` | `67108864` (64 MiB) | Largest save file, in bytes, that a command reads. Accepted range `1048576` (1 MiB) to `1073741824` (1 GiB). A larger file is reported as `TooLarge` by `ListSaveGameSlots` and `GetSaveGameInfo`, and refused with `NotAllowed` by the other commands — `SkipValidation` does not lift it. The limit does not apply to replacing or deleting a slot without `ExpectedHash`, because the slot is then not read |

A value outside the range, or one that cannot be read as a number, is ignored with a warning and the default stays. Neither key has a dedicated command line flag; a non-Shipping build can override either with the engine's `-ini:` argument, which the MCP Bridge refuses to forward from an agent. Both are read from the loaded configuration each time a command runs, so a change applies to the next command once the configuration has been reloaded — `UAIP.Core.ReloadCapabilities` re-reads `DefaultUAIP.ini` where `AllowCapabilityReload=True` — or the editor has been restarted.

#### Runtime AI perception

The AI perception commands ([`UAIP.Runtime.AI`](commands.md#uaipruntimeai)) only read: none of them changes what an AI perceives or how it is configured. Five of them need nothing beyond the DefaultAllow `RuntimeInspect`. The sense config dump also needs the capability below, which is denied by default. The module has no plugin requirement, so it carries no 🧩.

| Capability | What it unlocks |
|---|---|
| `RuntimeAIPerceptionConfigRead` | Dump the values of every property of an AI's sense configs, **including the properties a project-defined sense config class declares** (a C++ subclass, or a Blueprint built on the Blueprint sense config) — `DumpAIPerceptionSenseConfigs`, required in addition to `RuntimeInspect`. Denied by default because a sense config the project defines can hold arbitrary project data, and the values are handed to the AI client and written to an artifact. Without it, `DumpAIPerceptionState` still lists those properties by name and type, and still reports the values of every property the engine declares — the sight radius of a project-derived sight config, for example |

> ⚠️ **What comes out.** `DumpAIPerceptionSenseConfigs` returns the values as they are at the moment of the call. A value judged secret (by its metadata, a secret-looking name or its type) is `***`, and a struct that holds one is `***` as a whole; anything the judgement does not recognise is returned as it is. The amount is bounded, not the kind: a struct is expanded one level, a container keeps its first 32 elements, a string is cut at 1024 characters, a reference is written as the path of what it refers to (never followed or loaded), and once one sense config passes 64 KiB, or all of them together pass 256 KiB, the rest is left out and marked. Editor-only properties are never listed. Grant the capability only where the AI client may read whatever the project keeps in its sense configs.

> ⚠️ **An artifact that was already produced stays after the capability is taken away.** Every successful call saves its full result as a JSON artifact. Removing `RuntimeAIPerceptionConfigRead` again stops new dumps; it does not remove the ones already made. They stay in the artifact store until artifact garbage collection removes them (`[UAIP.ArtifactGC]` in [Configuration](config.md)), the session that produced one can read it back with `UAIP.Core.Artifacts.GetArtifact`, and anyone who can read the UAIP working directory can read the file. Delete those files yourself when the values must not remain.

**Enabling it.** Add the capability to `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini`:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeAIPerceptionConfigRead
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`, which applies it without a restart. Deleting the line and reloading again takes it away. While it is not granted, `DumpAIPerceptionSenseConfigs` fails with `CapabilityNotAvailable` naming `RuntimeAIPerceptionConfigRead`; that check comes before the parameters or the play session are looked at, and no artifact is produced.

**Denying it explicitly.** `+DeniedCapabilities=RuntimeAIPerceptionConfigRead` refuses `DumpAIPerceptionSenseConfigs` with `PolicyViolation`, even when the same capability is also allowed (deny wins). `+DeniedCapabilities=RuntimeInspect` refuses **all six** AI perception commands with `PolicyViolation` — along with every other command that requires `RuntimeInspect`. Neither refusal produces an artifact.

#### Runtime AI behavior trees and Blackboards

The behavior tree and Blackboard commands ([`UAIP.Runtime.AI`](commands.md#behavior-tree-and-blackboard-observation)) observe the behavior tree an AI runs. Seven of the eight only read and have no 🧩 plugin requirement. Six need nothing beyond the DefaultAllow `RuntimeInspect`: `ListBehaviorTreeAgents`, `GetActiveBehaviorTreeNode`, `DumpBehaviorTreeState`, `StartBehaviorTreeCapture`, `GetBehaviorTreeEventLog` and `StopBehaviorTreeCapture`. `GetBlackboardValues` also needs `RuntimeBlackboardValueRead`, and `DescribeBehaviorTreeWithProjectCode`, which runs project code, needs `RuntimeBlackboardValueRead` and `RuntimeAIBehaviorProjectCodeExecute`. Both capabilities are denied by default.

| Capability | What it unlocks |
|---|---|
| `RuntimeBlackboardValueRead` | Read the values of a Blackboard — `GetBlackboardValues` and `DescribeBehaviorTreeWithProjectCode`, required in addition to `RuntimeInspect`. It also covers the descriptions of engine nodes that print Blackboard values, and of nodes whose parameters are bound to a Blackboard key. Denied by default because Blackboard values are project data, and they are handed to the AI client and written to an artifact. Without it, `DumpBehaviorTreeState` still returns the Blackboard key definitions (name, type, whether it is set — see below) and the descriptions the default observation may give, and says which it left out and why |
| `RuntimeAIBehaviorProjectCodeExecute` | Run project code to describe a tree — `DescribeBehaviorTreeWithProjectCode`, required in addition to `RuntimeInspect` and `RuntimeBlackboardValueRead`. The command calls the description functions of nodes the project or a Blueprint defined, the verdict functions of engine decorators that reach project code, the description and verdict functions of a behavior tree component class the project derived, and the value functions of Blackboard key types the project defined. Denied by default because that code is not UAIP's and can do anything the game can, including changing the tree while it runs. Unlike the other commands of the domain, that command is not read-only |

> ⚠️ **What comes out of `GetBlackboardValues`.** The values are returned as they are at the moment of the call. A key judged secret is `***` (a Struct key as a whole); a value the judgement does not recognise is returned as it is. The amount is bounded, not the kind: a struct is rendered field by field with a nested struct expanded one level further, a container inside it keeps its first 32 elements, a string is cut at 1024 characters, a reference is written as the path of what it refers to (never followed or loaded), and once one key passes 64 KiB, or all of them together pass 256 KiB, the rest is left out and marked. Grant the capability only where the AI client may read whatever the project keeps in its Blackboards.

> ⚠️ **Secret keys, and the nodes that refer to them.** `GetBlackboardValues` and `DescribeBehaviorTreeWithProjectCode` judge a Blackboard key by its name (a Struct key also by what it holds) and mask the value of a key judged secret. The runtime description of a node that refers to such a key — or whose key references could not be scanned completely — is masked as a whole, because it prints the value of the key. The plain value comes back only under the three layers of [Reading secret values in plain text](#reading-secret-values-in-plain-text) (`IncludeSecretValues`, the capability `SecretValueRead` and `AllowSecretValueRead`), and then only in `Result.SecretFieldValues`, never in the artifact. `DescribeBehaviorTreeWithProjectCode` does not ask a project-defined key whose name is judged secret for its value, so no project code runs for it, until the three layers allow it. What the judgement cannot see: a project node that reads a key by its name without a parameter and prints it, and a project-defined type that holds a secret under a harmless key name.

> ⚠️ **`DescribeBehaviorTreeWithProjectCode` runs project code.** UAIP checks the tree again before every call and stops with `TreeChangedDuringProjectCode` when the tree or the Blackboard changed, and it skips the engine nodes it has not verified, but it cannot make arbitrary project code safe: the code can do what the game's own code can do. Because it is not read-only, the safety policy's read-only mode refuses it with `PolicyViolation`, and, like any command that is not read-only, it is refused with `NotAllowed` while a modal dialog or a long running task holds the game loop; if the operator's starved-tick allow list lets it run then anyway, it reads nothing and reports `NotAtSafePoint`.

> ⚠️ **An artifact that was already produced stays after the capability is taken away.** Every successful call saves its full result as a JSON artifact. Removing `RuntimeBlackboardValueRead` or `RuntimeAIBehaviorProjectCodeExecute` again stops new reads; it does not remove the ones already made. They stay in the artifact store until artifact garbage collection removes them (`[UAIP.ArtifactGC]` in [Configuration](config.md)), the session that produced one can read it back with `UAIP.Core.Artifacts.GetArtifact`, and anyone who can read the UAIP working directory can read the file. Delete those files yourself when the values must not remain.

**What the default-allowed commands still reveal.** Withholding these capabilities keeps the Blackboard values themselves from being read. It does not make the commands that need only `RuntimeInspect` blind to them. The following is accepted as the least information an AI needs to diagnose a decision:

1. **Whether a Blackboard key is set.** For `Vector`, `Rotator`, `Object` and `Class` keys only, `IsSet` is `true`, `false` or `null` (unknown). For `Object` and `Class`, an empty reference and a reference to a destroyed object both read `false`; the difference is not shown.
2. **The verdict of a decorator** (`Passed` or `Failed`). Only for the decorators the plugin has classified as safe to evaluate by default, and only those on the path from the active node to the root and the decorators of the active auxiliary nodes. A verdict combined with the comparison condition stored in the asset (which the Editor commands can read) lets a reader infer a Blackboard value one bit at a time.
3. **The execution path itself** — the active node, the active auxiliary nodes and the transitions of a recording. It reflects the result of the conditions, so together with the structure of the tree it allows inferring Blackboard values. Observing it is what these commands are for, and it cannot be closed.

**Enabling it.** Add the capabilities you need to `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini`:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeBlackboardValueRead
+AllowedCapabilities=RuntimeAIBehaviorProjectCodeExecute
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`, which applies it without a restart. Deleting a line and reloading again takes the capability away. While one is not granted, the command that requires it fails with `CapabilityNotAvailable` naming the missing capability; that check comes before the parameters or the play session are looked at, and no artifact is produced.

**Not provided in the demo build.** `DescribeBehaviorTreeWithProjectCode` is not part of the demo binary, so the command is absent (`CommandNotFound`). `RuntimeAIBehaviorProjectCodeExecute` is registered there, DefaultDenied and marked as not in this edition (see [Capabilities the demo build does not ship](#capabilities-the-demo-build-does-not-ship)): no command of the demo requires it, naming it in the ini has no effect and draws a startup warning, and `QueryCapabilities` lists it with `UnavailableReason: "NotInThisEdition"`. The other seven commands are provided. `RuntimeBlackboardValueRead` is registered in the demo, but the demo's ini grants only `RuntimeCVarRead`, so `GetBlackboardValues` needs the `+AllowedCapabilities=RuntimeBlackboardValueRead` line above in the demo as well.

**Denying them explicitly.** `+DeniedCapabilities=RuntimeBlackboardValueRead` refuses `GetBlackboardValues` and `DescribeBehaviorTreeWithProjectCode` with `PolicyViolation`, even when the same capability is also allowed (deny wins); `+DeniedCapabilities=RuntimeAIBehaviorProjectCodeExecute` refuses `DescribeBehaviorTreeWithProjectCode` alone. `+DeniedCapabilities=RuntimeInspect` refuses **all eight** behavior tree commands with `PolicyViolation` — along with every other command that requires `RuntimeInspect`. None of these refusals produces an artifact.

#### Runtime StateTree observation

The StateTree commands ([`UAIP.Runtime.StateTree`](commands.md#uaipruntimestatetree-)) 🧩 observe the StateTree an AI runs. They require the `StateTree` and `GameplayStateTree` plugins; with either disabled they are not registered and a call returns `CommandNotFound` naming the plugin (`UAIP.Core.ListIntegrations` reports the state), and they are not part of the demo binary. All seven only read. Six need nothing beyond the DefaultAllow `RuntimeInspect`; `DumpStateTreeInstanceData` also needs the capability below, which is denied by default.

| Capability | What it unlocks |
|---|---|
| `RuntimeStateTreeInstanceDataRead` 🧩 | Read the values a StateTree holds — the parameters of the tree, the parameters of each active state and the instance data of each active node — `DumpStateTreeInstanceData`, required in addition to `RuntimeInspect`. Denied by default because these values are project data and are handed to the AI client and written to an artifact. The structure of a tree (states, tasks, transitions, run status) is not gated. The capability is registered only in builds that carry the StateTree commands |

> ⚠️ **What comes out.** `DumpStateTreeInstanceData` returns the values as they are at the moment of the call. A value judged secret is `***` (a struct that holds one as a whole); anything the judgement does not recognise is returned as it is. They are read by reflection, and no function of a node or other project type runs. The amount is bounded, not the kind: a struct is expanded one level, a container keeps its leading elements, a string is cut, a reference is written as a path, and what does not fit the byte budgets is cut or left out and marked. The payload of an event sent to a tree is never recorded or dumped; only its type name is. Grant the capability only where the AI client may read whatever the project keeps in its StateTrees.

> ⚠️ **An artifact that was already produced stays after the capability is taken away** — see the note under [Runtime AI behavior trees and Blackboards](#runtime-ai-behavior-trees-and-blackboards).

The same three observations listed there under *What the default-allowed commands still reveal* apply to StateTree: the active states and the transitions of a recording are the execution path, and they reflect the result of conditions, so together with the structure of the tree they allow inferring the values the capability protects. That is accepted for the same reason.

**Enabling it.**

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeStateTreeInstanceDataRead
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`. Deleting the line and reloading again takes it away. While it is not granted, `DumpStateTreeInstanceData` fails with `CapabilityNotAvailable` naming `RuntimeStateTreeInstanceDataRead`, before the parameters or the play session are looked at, and no artifact is produced.

**Denying it explicitly.** `+DeniedCapabilities=RuntimeStateTreeInstanceDataRead` refuses `DumpStateTreeInstanceData` with `PolicyViolation`, even when the same capability is also allowed (deny wins). `+DeniedCapabilities=RuntimeInspect` refuses **all seven** StateTree commands with `PolicyViolation` — along with every other command that requires `RuntimeInspect`.

#### Runtime Chaos destruction

The Chaos destruction commands ([`UAIP.Runtime.ChaosDestruction`](commands.md#uaipruntimechaosdestruction)) observe a running game. Seven of them only read and need nothing beyond the DefaultAllow `RuntimeInspect`: `ListGeometryCollections`, `DumpGeometryCollectionState`, `DumpChaosFieldState`, `StartDestructionCapture`, `GetDestructionEventLog`, `StopDestructionCapture` and `CaptureGeometryCollectionStrain`. The eighth, `EnableForcedDestructionNotify`, changes the game's own settings and also needs the capability below, which is denied by default. The module has no plugin requirement, so it carries no 🧩.

| Capability | What it unlocks |
|---|---|
| `RuntimeChaosDestructionForcedNotifyControl` | Turn a destruction notification on for the Geometry Collection components a capture tracks — `EnableForcedDestructionNotify`, required in addition to `RuntimeInspect`. Denied by default because it changes the running game and part of the change cannot be undone, as described below |

> ⚠️ **Side effects on the game.** While a notification is forced, the game's own destruction and collision listeners receive its events too, not only the capture. The engine also unregisters and re-registers every Chaos event of the component each time a notification is turned on and when it is restored, so a listener registered through another path can be affected. Grant the capability only where the game tolerates that.

> ⚠️ **Part of it cannot be undone.** Turning a notification on raises the solver's event filters, and the engine has no way to lower them. The solver keeps producing that event data until the play session ends, even after the capture stops and the notification itself has been restored.

**What is restored.** When the capture that forced a notification stops (`StopDestructionCapture`, its duration limit, a replacement or the end of the session), each notification no capture forces any more is put back if it still carries the forced value. A notification the game turned off in the meantime is left as the game set it. One the game wrote back on cannot be told apart from ours and is restored as well. Nothing is restored when the play world is torn down, because the components go with it.

**Not provided in the demo build.** `EnableForcedDestructionNotify` is not part of the demo binary, so the command is absent (`CommandNotFound`). `RuntimeChaosDestructionForcedNotifyControl` is registered there, DefaultDenied and marked as not in this edition (see [Capabilities the demo build does not ship](#capabilities-the-demo-build-does-not-ship)): naming it in the ini has no effect and draws a startup warning. The seven read-only commands are provided.

**Enabling it.** Add the capability to `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini`:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeChaosDestructionForcedNotifyControl
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`, which applies it without a restart. Deleting the line and reloading again takes it away. While it is not granted, `EnableForcedDestructionNotify` fails with `CapabilityNotAvailable` naming `RuntimeChaosDestructionForcedNotifyControl`; no notification is changed. Taking the capability away does not undo a notification that is already forced: it is restored when its capture stops.

**Denying it explicitly.** `+DeniedCapabilities=RuntimeChaosDestructionForcedNotifyControl` refuses `EnableForcedDestructionNotify` with `PolicyViolation`, even when the same capability is also allowed (deny wins). `+DeniedCapabilities=RuntimeInspect` refuses **all eight** Chaos destruction commands with `PolicyViolation` — along with every other command that requires `RuntimeInspect`.

#### Runtime Navigation

The navigation commands ([`UAIP.Runtime.Navigation`](commands.md#uaipruntimenavigation)) observe the navigation mesh and path finding of a world. Seven of them only read and need nothing beyond the DefaultAllow `RuntimeInspect`: `DumpNavigationSystemState`, `FindPath`, `IsLocationReachable`, `DumpNavMeshTiles`, `QueryNavModifiers`, `GetPathFollowingState` and `WaitForNavigationBuild`. The eighth, `RebuildNavigation`, queues a regeneration of the mesh of a running game and needs the first capability below. A path query that asks for more search nodes than the default also needs the second. Both are denied by default. The module has no plugin requirement, so it carries no 🧩.

| Capability | What it unlocks |
|---|---|
| `RuntimeNavigationBuild` | Queue a regeneration of the navigation mesh of a play world, for the whole world or one region — `RebuildNavigation`, required instead of `RuntimeInspect` for that command. Denied by default because it changes the navigation data that every AI in the world moves on, and the regeneration it queues runs on worker threads for as long as the queued area takes to build |
| `RuntimeNavigationExtendedSearchExecute` | Run a path query with more than 8192 search nodes, up to 65534 — `MaxSearchNodes` of `FindPath` and `IsLocationReachable`, required in addition to `RuntimeInspect`. Denied by default because the node pool that every query on a navigation mesh shares grows to the largest size ever asked for and never shrinks, and a larger search keeps the game thread busy for longer. Without it a request for 8192 nodes or fewer works as usual |

`RuntimeNavigationExtendedSearchExecute` is not part of the declared `RequiredCapabilities` of the two commands: which capability a request needs depends on the `MaxSearchNodes` it names, so it is checked when the request runs, after the parameters are validated and before the play world is looked up. A request above 8192 without the capability fails with `CapabilityNotAvailable` naming `RuntimeNavigationExtendedSearchExecute`; a request above 65534 is `InvalidParams` whatever is granted. A `MaxSearchNodes` left out is never refused: a filter whose own count is above 8192 is lowered to 8192 and the response says so (`Limitations: SearchNodesClamped`). `DumpNavigationSystemState` reports the ceilings, the name of the capability and whether the calling session holds it in `SearchLimits`, so a client can tell beforehand.

**What is not offered, and what to use.** A synchronous full build of the navigation mesh holds the game thread until it finishes, with no upper bound, and the editor bridge treats an editor that does not answer for 30 seconds as stopped. Regenerating a region by deleting its tiles and re-adding them discards the tiles first. Neither is offered. Use `RebuildNavigation` (the whole world, or a `Box`) followed by `WaitForNavigationBuild`: the first queues the regeneration and answers at once, the second waits until the navigation system is quiescent.

**Not provided in the demo build.** `RebuildNavigation` is not part of the demo binary, so the command is absent (`CommandNotFound`). `RuntimeNavigationBuild` is registered there, DefaultDenied and marked as not in this edition (see [Capabilities the demo build does not ship](#capabilities-the-demo-build-does-not-ship)): naming it in the ini has no effect and draws a startup warning. The seven read-only commands are provided, and so is the extended search capability.

**Enabling it.** Add the capabilities you need to `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini`:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeNavigationBuild
+AllowedCapabilities=RuntimeNavigationExtendedSearchExecute
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`, which applies it without a restart. Deleting the line and reloading again takes it away. While it is not granted, `RebuildNavigation` fails with `CapabilityNotAvailable` naming `RuntimeNavigationBuild` and nothing is queued; a regeneration that was already queued is not undone.

**Denying them explicitly.** `+DeniedCapabilities=RuntimeNavigationBuild` refuses `RebuildNavigation` with `PolicyViolation`, even when the same capability is also allowed (deny wins). `+DeniedCapabilities=RuntimeNavigationExtendedSearchExecute` refuses a request above 8192 search nodes with `PolicyViolation` and leaves the rest of `FindPath` and `IsLocationReachable` working. `+DeniedCapabilities=RuntimeInspect` refuses **all seven** read-only navigation commands with `PolicyViolation` — along with every other command that requires `RuntimeInspect`.

#### Runtime Animation

The animation commands ([`UAIP.Runtime.Animation`](commands.md#uaipruntimeanimation)) only read: none of them changes what an animation does. Six of them need nothing beyond the DefaultAllow `RuntimeInspect`: `DumpAnimInstanceState`, `GetAnimStateMachineStates`, `GetAnimBlendWeights`, `GetActiveMontages`, `GetAnimCurveValues` and `GetMotionMatchingState` (the last one 🧩 only while the PoseSearch plugin is enabled, and not part of the demo build). The variable dump also needs the capability below, which is denied by default. The module has no plugin requirement, so it carries no 🧩.

| Capability | What it unlocks |
|---|---|
| `RuntimeAnimInstanceVariableRead` | Dump the values of the variables that the project's own anim instance classes declare — `DumpAnimInstanceVariables`, required in addition to `RuntimeInspect`. Denied by default because a variable of a project-owned class can hold arbitrary project data, and the values are handed to the AI client and written to an artifact. The other commands read only the state the animation system itself defines (state machines, weights, montages, curves), never a variable the project declared |

> ⚠️ **What comes out.** `DumpAnimInstanceVariables` returns the values as they are at the moment of the call. A variable judged secret (by its metadata, a secret-looking name or its type) is `***`, but **a string or path whose name and type give no hint is written into the artifact as it is**, which is why the capability is opt-in rather than a default with some values hidden. The amount is bounded, not the kind: a container keeps its first 32 elements, a string is cut at 1024 characters, a struct is expanded one level, a reference is written as the path of what it refers to (never followed or loaded), and once the size budget runs out, variables or whole anim instances are left out and marked. Only variables declared by the project's own Anim Blueprints and C++ classes, and by plugins under the project's `Plugins/` folder, are dumped — never those declared by the engine, by plugins installed in the engine, or by a parent class that lives on the engine side, and never node internals. Grant the capability only where the AI client may read whatever the project keeps in its anim instance variables.

> ⚠️ **An artifact that was already produced stays after the capability is taken away.** Every successful call saves its full result as a JSON artifact. Removing `RuntimeAnimInstanceVariableRead` again stops new dumps; it does not remove the ones already made. They stay in the artifact store until artifact garbage collection removes them (`[UAIP.ArtifactGC]` in [Configuration](config.md)), the session that produced one can read it back with `UAIP.Core.Artifacts.GetArtifact`, and anyone who can read the UAIP working directory can read the file. Delete those files yourself when the values must not remain.

**Enabling it.** Add the capability to `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini`:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeAnimInstanceVariableRead
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`, which applies it without a restart. Deleting the line and reloading again takes it away. While it is not granted, `DumpAnimInstanceVariables` fails with `CapabilityNotAvailable` naming `RuntimeAnimInstanceVariableRead`; that check comes before the parameters or the play session are looked at, and no artifact is produced.

**Denying it explicitly.** `+DeniedCapabilities=RuntimeAnimInstanceVariableRead` refuses `DumpAnimInstanceVariables` with `PolicyViolation`, even when the same capability is also allowed (deny wins). `+DeniedCapabilities=RuntimeInspect` refuses **all seven** animation commands with `PolicyViolation` — along with every other command that requires `RuntimeInspect`. Neither refusal produces an artifact.

#### Runtime network and replication

The network commands ([`UAIP.Runtime.Network`](commands.md#uaipruntimenetwork)) observe the net drivers, connections and replication of a running game, and can change its packet emulation. Three of them only read and need nothing beyond the DefaultAllow `RuntimeInspect`: `GetNetDriverState`, `ListNetConnections` and `DumpActorReplication`. Reading the raw address of a connection, reading and comparing the values of replicated properties, and changing the packet emulation each need one of the capabilities below. All three are denied by default. The module has no plugin requirement, so it carries no 🧩.

| Capability | What it unlocks |
|---|---|
| `RuntimeNetworkConnectionAddressRead` | Write the raw remote address (IP address and port) of each connection — `ListNetConnections` with `IncludeRemoteAddress: true`, required in addition to `RuntimeInspect`. Denied by default because an IP address is personal data in most jurisdictions. Without it `ListNetConnections` works as usual and reports only the kind of address (`AddressKind`: `Loopback`, `Private`, `Public` or `Unknown`) |
| `RuntimeNetworkReplicatedPropertyValueRead` | Read the values of the replicated properties of an actor and its components, and compare them between the server and a client — `DumpReplicatedPropertyValues` and `CompareReplicatedProperties`, required in addition to `RuntimeInspect`. Denied by default because the values are handed to the AI client and written to an artifact, they can include personal data, as described below, and the secret masking at run time is a judgement, not a guarantee (see **Run-time dumps** under [Reading secret values in plain text](#reading-secret-values-in-plain-text)). A secret value is `***` and its plain value is never written to the artifact; granting this capability does not reveal it. The match or mismatch a comparison reports is derived from those values, so it is protected by this capability as well |
| `RuntimeNetworkEmulationControl` | Change and restore the packet emulation settings (latency, loss, jitter, duplication, reordering) of the net drivers of a running game and their connections — `SetNetworkEmulation` and `ResetNetworkEmulation`, required instead of `RuntimeInspect` for those commands. Denied by default because a change degrades the connections until it is undone |

`RuntimeNetworkConnectionAddressRead` is not part of the declared `RequiredCapabilities` of `ListNetConnections`: whether a request needs it depends on `IncludeRemoteAddress`, so it is checked when the request runs, before the play world is looked up. A request with `IncludeRemoteAddress: true` without the capability fails with `CapabilityNotAvailable` naming `RuntimeNetworkConnectionAddressRead`. The capability is registered in every build, the demo build included.

> ⚠️ **What the values can hold.** The replicated values that `DumpReplicatedPropertyValues` returns can include **the replicated `UniqueId` of a `PlayerState` (the platform account identifier of a player) and the names of players**, along with whatever else the project replicates. Grant `RuntimeNetworkReplicatedPropertyValueRead` only where the AI client may read them.

> ⚠️ **An artifact that was already produced stays after the capability is taken away.** This holds for `RuntimeNetworkConnectionAddressRead` and `RuntimeNetworkReplicatedPropertyValueRead` alike. Every successful call saves its full result as a JSON artifact. Removing the capability again stops new reads; it does not remove the artifacts already made. They stay in the artifact store until artifact garbage collection removes them (`[UAIP.ArtifactGC]` in [Configuration](config.md)), the session that produced one can read it back with `UAIP.Core.Artifacts.GetArtifact`, and anyone who can read the UAIP working directory can read the file. Delete those files yourself when the addresses or values must not remain.

> **The completion notification hides the addresses and the values; the response and the artifact do not.** The copy of a response that goes to the editor's completion notification — read by the editor's own notifications and by any code that records commands (audit records, logs) — has `"<redacted>"` in place of every `RemoteAddress` of `ListNetConnections` and every property `Value` of `DumpReplicatedPropertyValues`. The response the AI client receives and the artifact keep them, so the capabilities above remain what decides who can read them. See [Commands — What completion notifications and audit records hide](commands.md#what-completion-notifications-and-audit-records-hide).

> ⚠️ **Restore the packet emulation before taking `RuntimeNetworkEmulationControl` away.** A change stays until it is reset or the net driver is destroyed — when the PIE session ends, or when a client reconnects after travelling to another map. `ResetNetworkEmulation` needs the same capability, so call it before the grant is withdrawn; afterwards UAIP cannot restore the settings, and the change stays until the net driver is destroyed. After a change to a whole net driver the engine also stops reloading its settings from the project configuration until the net driver is destroyed, even after the reset.

**Not provided in the demo build or in Shipping builds.** `DumpReplicatedPropertyValues`, `CompareReplicatedProperties`, `SetNetworkEmulation` and `ResetNetworkEmulation` are not part of the demo binary, so they return `CommandNotFound` there. `RuntimeNetworkReplicatedPropertyValueRead` and `RuntimeNetworkEmulationControl` are registered in the demo, DefaultDenied and marked as not in this edition (see [Capabilities the demo build does not ship](#capabilities-the-demo-build-does-not-ship)): naming them in the ini has no effect and draws a startup warning. `SetNetworkEmulation`, `ResetNetworkEmulation` and `RuntimeNetworkEmulationControl` are registered only in builds that can use the engine's packet emulation, so a Shipping build has none of them: the commands return `CommandNotFound`, and the capability is not in the catalog, so naming it in the ini has no effect there either. The three read-only commands and `RuntimeNetworkConnectionAddressRead` are provided in the demo build.

**Enabling them.** Add the capabilities you need to `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini`:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeNetworkConnectionAddressRead
+AllowedCapabilities=RuntimeNetworkReplicatedPropertyValueRead
+AllowedCapabilities=RuntimeNetworkEmulationControl
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`, which applies it without a restart. Deleting the line and reloading again takes it away. While one is not granted, the command that needs it fails with `CapabilityNotAvailable` naming it, and no artifact is produced. `SetNetworkEmulation` and `ResetNetworkEmulation` are not read-only, so they are also refused with `PolicyViolation` while the safety policy is in read-only mode.

**Denying them explicitly.** `+DeniedCapabilities=` on any of the three refuses the commands that need it with `PolicyViolation`, even when the same capability is also allowed (deny wins); for `RuntimeNetworkConnectionAddressRead` only a request with `IncludeRemoteAddress: true` is refused, and the rest of `ListNetConnections` keeps working. `+DeniedCapabilities=RuntimeInspect` refuses the five commands that require it — `GetNetDriverState`, `ListNetConnections`, `DumpActorReplication`, `DumpReplicatedPropertyValues` and `CompareReplicatedProperties` — with `PolicyViolation`, along with every other command that requires `RuntimeInspect`. No refusal produces an artifact.

#### Runtime subsystems

The subsystem commands ([`UAIP.Runtime.Observation`](commands.md#subsystems-2)) only read: neither changes a subsystem or calls a function of one. `ListSubsystems` needs nothing beyond the DefaultAllow `RuntimeInspect`, and reads no property value. `DumpSubsystemState` also needs the capability below, which is denied by default. The module has no plugin requirement, so it carries no 🧩.

| Capability | What it unlocks |
|---|---|
| `RuntimeSubsystemStateRead` | Dump the value of every property of one subsystem instance (Engine, GameInstance, World or LocalPlayer), **including the properties a project-defined subsystem declares** — `DumpSubsystemState`, required in addition to `RuntimeInspect`. Denied by default because the values are whatever the project stores and are handed to the AI client and written to an artifact, and the secret masking at run time is a judgement, not a guarantee (see **Run-time dumps** under [Reading secret values in plain text](#reading-secret-values-in-plain-text)). A secret value is `***` and its plain value is never written to the artifact; granting this capability does not reveal it |

> ⚠️ **What comes out.** `DumpSubsystemState` returns the values as they are at the moment of the call. A value judged secret (by its metadata, a secret-looking name or its type) is `***`; a token, key or account value that the judgement does not recognise is returned as it is. The amount is bounded, not the kind: a struct is expanded one level, a container keeps its first 32 elements, a string is cut at 1024 characters, a reference is written as the path of what it refers to (never followed or loaded), a delegate is written as the number of its live bindings, and once the properties of one request pass 256 KiB the rest is left out and marked. Editor-only properties and the properties of the common subsystem base class are never listed. Grant the capability only where the AI client may read whatever the project keeps in its subsystems.

> ⚠️ **A value that a worker thread is rewriting cannot be read safely.** UAIP cannot tell whether a subsystem lets a worker thread write to its properties at the moment they are read. If one does, the read is not safe: it can return a torn value or, in the worst case, crash the editor or the game — and UAIP has no way to detect that beforehand. Decide whether to grant `RuntimeSubsystemStateRead` with the subsystems of your project in mind, and do not dump a subsystem you know is written from a worker thread while it is running.

> ⚠️ **An artifact that was already produced stays after the capability is taken away.** Every successful call saves its full result as a JSON artifact. Removing `RuntimeSubsystemStateRead` again stops new dumps; it does not remove the ones already made. They stay in the artifact store until artifact garbage collection removes them (`[UAIP.ArtifactGC]` in [Configuration](config.md)), the session that produced one can read it back with `UAIP.Core.Artifacts.GetArtifact`, and anyone who can read the UAIP working directory can read the file. Delete those files yourself when the values must not remain.

**Enabling it.** Add the capability to `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini`:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeSubsystemStateRead
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`, which applies it without a restart. Deleting the line and reloading again takes it away. The demo build's default configuration does not grant it either, so the same line is needed there. While it is not granted, `DumpSubsystemState` fails with `CapabilityNotAvailable` naming `RuntimeSubsystemStateRead`; that check comes before the parameters or the play session are looked at, and no artifact is produced.

**Denying it explicitly.** `+DeniedCapabilities=RuntimeSubsystemStateRead` refuses `DumpSubsystemState` with `PolicyViolation`, even when the same capability is also allowed (deny wins). `+DeniedCapabilities=RuntimeInspect` refuses **both** subsystem commands with `PolicyViolation` — along with every other command that requires `RuntimeInspect`. Neither refusal produces an artifact.

#### Runtime game viewport UI

The game viewport UI commands let an AI read and operate the UI of a running game ([`UAIP.Runtime.Observation`](commands.md#game-viewport-ui-and-hud-4) and [`UAIP.Runtime.Input`](commands.md#game-viewport-ui-input-3)). Reading the structure of the UI is DefaultAllow: `DumpGameViewportWidgets`, `FindGameViewportWidgets` and `DumpHUDState` need only `RuntimeInspect`. Everything below is denied by default.

| Capability | What it unlocks |
|---|---|
| `RuntimeUIInputInject` | Operate the UI of a running game through its input path — `ClickGameViewportWidget`, `PressGameViewportUIKey`, `TypeGameViewportText`. **Separate from `RuntimeInputInject`**: that one injects input straight into the game and does not let you operate the UI, and this one does not allow `InjectInputKey` and the others. Checked when the request is accepted and again just before the input is sent |
| `RuntimeUIEditorReservedKeyInject` | In PIE inside the editor, send a UI key that the editor binds to its own PIE commands — by default Escape, which stops PIE. Required in addition to `RuntimeUIInputInject`. The shortcut bindings are read as they are at that moment (a rebinding is followed; while a physical modifier key is held, bindings with that modifier are checked too), and if the bindings cannot be read, every UI key is refused. Standalone and packaged builds are not restricted |
| `RuntimeWidgetTextRead` | Read the text of **every** text widget and the value of every editable text, whether it is on screen or not — `DumpGameViewportWidgetTexts`. Denied by default because text that is clipped, transparent or collapsed cannot be seen in a screen capture, and the values are handed to the AI client and saved in an artifact. The ordinary dump (`DumpGameViewportWidgets` with `IncludeText`) gives plain text only for text that is on screen, and only a length class for editable text. Also required by `GetActionDisplayNames` (see [Runtime CommonUI observation](#runtime-commonui-observation)), which reads the texts the CommonUI actions are displayed with |
| `RuntimeWidgetPasswordTextRead` | Include the plain value of a password field (or of a field whose password state cannot be determined) in the response of `DumpGameViewportWidgetTexts`. Required in addition to `RuntimeWidgetTextRead`. The value is in the response only — up to 16 values of 256 characters — and never in the artifact, the completion notification or the audit record. Also requires the safety setting `AllowRuntimePasswordFieldRead` — see below. A capability the operator denied explicitly in `DeniedCapabilities` never returns it |

> ⚠️ **An input the UI did not handle can reach the game.** As with a person's input, a click or key the UI does not consume can become game input (movement, attack). The response says whether the input reached the game, and every operation's response carries the warning. `Success` means the input was delivered by the path a person's input takes; it does not promise that the button's handler ran.

> ⚠️ **What an artifact of `DumpGameViewportWidgetTexts` holds.** All the text of the game's UI, including text that is not visible, is written to an artifact. By default an artifact is kept for 24 hours and, with the default HTTP settings, can be fetched by anyone who knows its ID. Removing the capability stops new dumps; it does not remove the ones already made. Grant it only where the AI client may read everything the UI holds. A password field (and a field whose password state cannot be determined) is the exception: its entry reads `Value: "***"` with `IsMasked: true`, and the top level of the artifact lists such fields by `TypePath` in `MaskedFields` and `UnverifiedMaskedFields`.

**Enabling them.** Add the capabilities to `[UAIP.SafetyPolicy]` in `Config/DefaultUAIP.ini`:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeUIInputInject
; +AllowedCapabilities=RuntimeUIEditorReservedKeyInject
; +AllowedCapabilities=RuntimeWidgetTextRead
; +AllowedCapabilities=RuntimeWidgetPasswordTextRead
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`. While one is not granted, the command that needs it fails with `CapabilityNotAvailable` naming it. `+DeniedCapabilities=` on any of them refuses the command with `PolicyViolation`, even when the same capability is also allowed (deny wins); `+DeniedCapabilities=RuntimeInspect` also refuses the three DefaultAllow commands above.

**Typing into a password field — `AllowRuntimePasswordFieldWrite`.** `TypeGameViewportText` refuses a password field, and a field whose password state cannot be determined, with `PolicyViolation` unless this safety setting is on, even when `RuntimeUIInputInject` is granted. It is independent of `AllowPasswordFieldWrite`, which covers the editor's own UI (`FillForm`). Set it in `[UAIP.SafetyPolicy]` or with the launch flag `-uaip-policy-allow-runtime-password-field-write=True`; `QueryCapabilities` reports the current state as `OperationalConstraints.IsRuntimePasswordFieldWriteAllowed`. The text itself is never logged, returned or recorded, but a text passed through the CLI (`-uaip-request=`, `-uaip-request-file=`) stays in that command line or file.

**Reading a password field of the game — `AllowRuntimePasswordFieldRead`.** `DumpGameViewportWidgetTexts` returns the plain value of a password field only when the session holds `RuntimeWidgetPasswordTextRead` **and** this safety setting is on. It is independent of `AllowPasswordFieldRead`, which covers the editor's own UI (`SnapshotUI`). Set it in `[UAIP.SafetyPolicy]` or with the launch flag `-uaip-policy-allow-runtime-password-field-read=True`, and restart the editor: it is read at startup. `QueryCapabilities` reports it as `OperationalConstraints.IsRuntimePasswordFieldReadAllowed`. With the capability alone the call succeeds and the values are withheld: the masked entries keep `***`, and `Result.SecretValuesWithheldReason` is `PasswordTextWithheldBySafetyPolicy` (the setting is off, whatever the capability). With the setting on and the capability missing or denied, it is `PasswordTextWithheld`. `Result.MaskedFieldCount` and `Result.UnverifiedMaskedFieldCount` say how many fields were masked.

**HUD draw statistics — `EnableHUDCanvasStats`.** `DumpHUDState` adds the canvas draw-batch statistics of the game viewport only when `EnableHUDCanvasStats=True` under `[UAIP.RuntimeObservation]` in `DefaultUAIP.ini`. The default is `False`, there is no launch flag, and the setting is read at startup, so it takes effect after the editor or game is restarted. It grants nothing and changes no command's permission: while it is off the result explains how to turn it on.

#### Runtime game input gate

The input injection commands ([`UAIP.Runtime.Input`](commands.md#the-injection-gate)) refuse to inject while the game is not taking game input. To decide that they read the game viewport client the way real input does, so a project's overrides of it run. `DumpInputState` reports the gate's verdict without running them. Seeing the verdict an injection itself gets, project code included, without injecting anything needs the capability below.

| Capability | What it unlocks |
|---|---|
| `RuntimeInputProjectCodeExecute` | Evaluate the injection gate with the project's overrides of the game viewport client — `EvaluateInputGateWithProjectCode`, required in addition to `RuntimeInspect`. Denied by default because that code is not UAIP's and can do anything the game can. The command is not read-only: the read-only safety mode refuses it with `PolicyViolation`, and it is refused with `NotAllowed` while a modal dialog or a long running task holds the game loop. Granting it does not allow any injection; the injection commands still need `RuntimeInputInject` |

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeInputProjectCodeExecute
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`. `+DeniedCapabilities=RuntimeInputProjectCodeExecute` refuses the command with `PolicyViolation`.

**Not provided in the demo build.** `EvaluateInputGateWithProjectCode` is not part of the demo binary (`CommandNotFound`). `RuntimeInputProjectCodeExecute` is registered there, DefaultDenied and marked as not in this edition (see [Capabilities the demo build does not ship](#capabilities-the-demo-build-does-not-ship)); in the demo, `DumpInputState` names `NotInThisEdition` instead of the capability and does not point to the command. `RuntimeInputInject`, `RuntimeUIInputInject` and `RuntimeUIEditorReservedKeyInject` are registered in the demo in the same way, DefaultDenied and marked as not in this edition: no command of the demo requires them, so naming them in the ini has no effect and draws a startup warning.

#### Runtime CommonUI observation

The CommonUI commands ([`UAIP.Runtime.CommonUI`](commands.md#uaipruntimecommonui-)) 🧩 observe the activatable widgets and the input state of CommonUI. They require the `CommonUI` plugin; with it disabled they are not registered and a call returns `CommandNotFound` naming the plugin, and they are not part of the demo binary. `DumpActivatableStacks` and `GetInputState` need nothing beyond the DefaultAllow `RuntimeInspect`. `GetActionDisplayNames` also needs `RuntimeWidgetTextRead` (see [Runtime game viewport UI](#runtime-game-viewport-ui)), because the texts are what the game shows. The capability below is denied by default.

| Capability | What it unlocks |
|---|---|
| `RuntimeCommonUIProjectCodeExecute` 🧩 | Run project code to read what an activatable widget asks for — `DescribeActivatableWidgetsWithProjectCode`, required in addition to `RuntimeInspect`. The command calls the getters a project's activatable widget may override (the input configuration and the focus target it asks for), which the other CommonUI commands leave out and name in `ProjectCodeFields`. Denied by default because that code is not UAIP's and can do anything the game can, including changing the screen while it runs; UAIP checks the world and the widget again around every call and stops with `ScreenChangedDuringProjectCode` when they changed, but it cannot make arbitrary project code safe. The command is not read-only: the read-only safety mode refuses it with `PolicyViolation`, and it is refused with `NotAllowed` while a modal dialog or a long running task holds the game loop |

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeCommonUIProjectCodeExecute
```

Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`. While it is not granted, the command fails with `CapabilityNotAvailable` naming it. `+DeniedCapabilities=RuntimeCommonUIProjectCodeExecute` refuses the command with `PolicyViolation`; `+DeniedCapabilities=RuntimeInspect` refuses all four CommonUI commands.

The demo build does not contain the CommonUI integration at all, so `RuntimeCommonUIProjectCodeExecute` is not registered there: it is not in the catalog and naming it in the ini has no effect (see [Capabilities the demo build does not ship](#capabilities-the-demo-build-does-not-ship)).

#### Optional graph editors

These capabilities depend on specific optional plugins. If the plugin is not enabled, the capability is never registered.

| Capability | Plugin required | What it unlocks |
|---|---|---|
| `MetaSoundGraphEdit` 🧩 | `Metasound` | Add, delete, and connect nodes in MetaSound graphs |
| `MetaSoundCustomTypeEdit` 🧩 | `Metasound` | Required in addition to `MetaSoundGraphEdit` when a node class comes from outside the four namespaces this domain has always drawn nodes from (`UE`, `Metasound`, `MetasoundStandardNodes`, `MetasoundEditor`) — a class registered by a project or plugin module under its own namespace, **and the graph class every MetaSound asset is itself registered as, which is what a referenced subgraph or a preset target appears as**. On UE 5.8 and 5.9 even a listed namespace needs a trusted engine module. An unknown module requires the capability too, except for the engine’s Input, Reroute and Audio Analyzer nodes. UE 5.7 checks the namespace only. It gates `AddMetaSoundNode` when such a class is named, and `RemoveMetaSoundNode` / `ConnectMetaSoundPins` / `DisconnectMetaSoundPins` / `SetMetaSoundNodeProperty` when the node being worked on is one. ⚠️ **Because a subgraph or preset node is always one of these, a session without this capability cannot edit a graph that uses either — this bites harder here than in the other gated domains, where subgraph reuse is not the norm.** `CompileMetaSound` is never gated by it, and neither is the implicit re-registration every mutating command performs, so an asset that merely *contains* such a node still compiles without it. Decided from the class named in the request (or found on the node) rather than from the command, so it does not appear in any handler's declared `RequiredCapabilities`. There is no separate "dangerous type" capability for this domain: a MetaSound node evaluates the fixed signal operation its registry entry describes and runs nothing the caller supplied. See [Commands — UAIP.Editor.MetaSound](commands.md#uaipeditormetasound-) |
| `DataflowGraphEdit` 🧩 | `Dataflow` | Add, delete, and connect nodes in Dataflow graphs; get/set node properties |
| `DataflowReferenceEdit` 🧩 | `Dataflow` | Write a reference property of any kind — object / class / soft / weak / lazy / interface, delegate, field path — on Dataflow nodes, including one nested inside a struct or container. Required **in addition to** `DataflowGraphEdit`; a struct or container additionally requires `PropertyStructuredEdit`. A hard reference's target must already be loaded (a write never loads an asset as a side effect), while a soft one is validated against the asset registry. Gated separately because it can repoint a graph at a different asset |
| `ClothAssetEdit` 🧩 | `ChaosClothAsset` | Create/convert Chaos Cloth Assets, create legacy Clothing Assets, bind/unbind them to Skeletal Mesh sections, set Weight Map vertex values, and set Import node mesh references (all destructive operations) |
| `PCGGraphEdit` 🧩 | `PCG` | Add, delete, connect, and reposition nodes; edit graph/instance parameters; manage comment boxes and subgraph nodes in PCG graphs |
| `PCGCustomNodeEdit` 🧩 | `PCG` | Write properties on C++ custom PCG nodes (`SetCustomCppPCGNodeProperty`) |
| `PCGBlueprintNodeEdit` 🧩 | `PCG` | Write properties on Blueprint custom PCG nodes — Class CDO and per-Instance modes (`SetCustomBlueprintPCGNodeProperty`) |
| `PCGGraphAssetCreate` 🧩 | `PCG` | Create new UPCGGraph assets (`CreatePCGGraph`) |
| `PCGGraphExecute` 🧩 | `PCG` | Fire-and-forget PCG graph execution without an actor (`RunPCGInstantGraph`) |
| `PCGVolumeCreate` 🧩 | `PCG` | Spawn APCGVolume actors into the world (`SpawnPCGGraphInstance`) — ⚠️ do not add to `AllowedCapabilities` in DefaultUAIP.ini (world mutation risk) |
| `PCGNodeDataRead` 🧩 | `PCG` | Inspect PCG node execution data views (`GetPCGNodeDataView`) — only functional when `PCG_PROFILING_ENABLED=1` |
| `PCGToolsetUnsafeNodeEdit` 🧩 | `PCG` + `PCGToolset` | Bypass the node-type allowlist guard in `Toolset.Editor.PCG.AddNode` — ⚠️ do not add to `AllowedCapabilities` in DefaultUAIP.ini (allowlist bypass risk) |
| `PCGSplineCreate` 🧩 | `PCG` | Start an interactive spline-draw pending interaction that hands the level viewport over to the human — `DrawPCGSpline` native and `Toolset.Editor.PCG.DrawSpline` bridge. Also requires `SafetyPolicy.AllowUserInteractionPrompt`: this capability states *what* may be touched, the policy flag states that starting one at all takes over the human's viewport and input focus |
| `ConversationGraphEdit` 🧩 | `CommonConversation` | Structurally edit `UConversationDatabase` assets |
| `ConversationCustomTypeEdit` 🧩 | `CommonConversation` | Required in addition to `ConversationGraphEdit` when a `UConversationNode` subclass a mutation touches comes from outside `/Script/CommonConversationRuntime` — a project module, a plugin module, or a Blueprint generated subclass of `UConversationTaskNode` / `UConversationRequirementNode` / `UConversationSideEffectNode` / `UConversationChoiceNode`, all four of which the stock graph editor's own "Add Node" menu offers as Blueprintable bases. It gates `AddConversationNode` / `AddConversationSubNode` when such a class is named, and `RemoveConversationNode` / `ConnectConversationNodes` / `DisconnectConversationNodes` / `SetConversationNodeProperty` when the node or endpoint acted on is one — removing a top-level node also judges every SubNode removed along with it. The implicit bank rebuild every mutation performs never asks for it on the classes a database already holds: rebuilding runs no code the request itself supplies, so a database containing a project's own node stays compilable and repairable without a grant. Decided from the class named in the request (or found on the target) rather than from the command, so it does not appear in any handler's declared `RequiredCapabilities`. There is no companion "dangerous type" capability for this domain: a `UConversationNode` subclass runs the behaviour its own class implements and never runs code the request itself supplies. See [Commands — UAIP.Editor.Conversation](commands.md#uaipeditorconversation-) |
| `EQSAssetEdit` 🧩 | `EnvironmentQueryEditor` | Add / remove EQS Generators and Tests; set their properties |
| `EQSCustomTypeEdit` 🧩 | `EnvironmentQueryEditor` | Required in addition to `EQSAssetEdit` when a Generator class, a Test class, or the class declaring a Generator/Test property, comes from outside `/Script/AIModule` — a project module, a plugin module (including an engine plugin such as `SmartObjects` or `MassEQS`), or a Blueprint generated Test class. One name covers all three places on purpose: which place a project's own type is reached through is not something an operator granting this permission would want to decide separately. Decided from the type named in the request (or found on the target) rather than from the command, so it does not appear in any handler's declared `RequiredCapabilities` |
| `EQSDelegatedGeneratorEdit` 🧩 | `EnvironmentQueryEditor` | Required in addition to `EQSAssetEdit` for a Generator kind whose item production is not its own compiled code — `UEnvQueryGenerator_Composite`, which runs a set of nested Generator instances held inside it, and `UEnvQueryGenerator_BlueprintBase`, whose subclasses carry a graph authored in the editor — and for a property such a Generator declares. Matched by inheritance, and asked for independently of where the class came from — `/Script/AIModule` ships both kinds itself, so trusting the class says nothing about what it will run. ⚠️ A project-defined Composite-derived Generator is **both**, so it needs this and `EQSCustomTypeEdit` together; granting only one leaves it refused with the other named as missing. There is no companion "dangerous type" capability for the Test surface: nothing this domain accepts as a Test runs code somewhere other than its own compiled class. See [Commands — UAIP.Editor.EQS](commands.md#uaipeditoreqs-) |
| `WorldConditionsStructureEdit` 🧩 | `WorldConditions` | Add and remove conditions in WorldCondition assets |
| `WorldConditionsNodeEdit` 🧩 | `WorldConditions` | Edit WorldCondition operator, expression depth, and properties |
| `WorldConditionsCustomTypeEdit` 🧩 | `WorldConditions` | Required in addition to `WorldConditionsStructureEdit` or `WorldConditionsNodeEdit` when a condition struct — or the struct declaring a condition property — comes from outside `/Script/WorldConditions`: a project module, a plugin module (including an engine plugin such as `SmartObjects`), or a Blueprint generated struct. One name covers both places on purpose: a project's own condition declares its own properties, so requiring a second permission for the property face would not make sense. It gates `AddWorldCondition` / `ReplaceWorldCondition` when such a struct is named, and `RemoveWorldCondition` / `ClearWorldConditionQuery` / `MoveWorldCondition` / `DuplicateWorldCondition` / `SetWorldConditionOperator` / `SetWorldConditionExpressionDepth` / `SetWorldConditionProperty` / `SetMultipleWorldConditionProperties` when the target condition, or the property being written, is one. Also required to write a property already sitting in an asset — this is a new restriction, not a migrated one: before this capability existed, a project-defined condition's properties were writable without any capability check on the declaring struct at all. Decided from the type named in the request (or found on the target) rather than from the command, so it does not appear in any handler's declared `RequiredCapabilities`. There is no companion "dangerous type" capability for this domain: a condition's `IsTrue()` is its own author's compiled code, never something a request supplies. See [Commands — UAIP.Editor.WorldConditions](commands.md#uaipeditorworldconditions-) |

#### Semantic search

| Capability | Plugin required | What it unlocks |
|---|---|---|
| `SemanticSearchEdit` 🧩 | `SemanticSearch` (UE 5.8+) | Trigger and cancel semantic index rebuilds — `StartIndexing`, `CancelIndexing` |

#### Niagara editing

These capabilities all require the `Niagara` plugin.

| Capability | What it unlocks |
|---|---|
| `NiagaraAssetCreate` 🧩 | Create Niagara System and Parameter Collection assets |
| `NiagaraBlueprintCreate` 🧩 | Generate Blueprint wrapper classes from Niagara Systems and Components |
| `NiagaraEmitterEdit` 🧩 | Add, remove, and configure emitters in Niagara Systems |
| `NiagaraStackEdit` 🧩 | Add / remove modules, set stack input parameters, and write renderer data (`SetRendererData`, native and bridge) on Niagara emitters |
| `NiagaraStackFixApply` 🧩 | Automatically resolve Niagara stack diagnostic issues |
| `NiagaraReferenceEdit` 🧩 | The tools of the same names under [official Toolsets by name](commands.md#official-toolsets-by-name) need it too when they write an object or data interface value. Required in addition to `NiagaraStackEdit` when `AddSetParameterEntry` or `AddSetParametersModule` supplies a `DefaultValue` for a parameter whose type is a data interface or an object reference. The value is given as an object path and is stored in the dedicated data-interface / object slot of `FNiagaraVariant`, so the reference is retained properly — it is not packed into the byte payload the other parameter types use. Decided from the parameter's type while the write runs, so it will not appear in either command's declared `RequiredCapabilities` — see the note under [Level / Actor / Property editing](#level--actor--property-editing). Leaving `DefaultValue` unset needs nothing extra. ⚠️ In practice only **data interface** types are reachable: an ordinary object type such as `UTexture2D` is refused at the parameter type-name stage by the type allowlist, before this capability is ever consulted |

#### World Partition editing

| Capability | What it unlocks |
|---|---|
| `WorldPartitionEdit` | Modify World Partition settings — `SetWorldPartitionStreamingEnabled`, `SetRuntimeGridSettings`, `SetActorIsSpatiallyLoaded`, `SetActorRuntimeGrid`, `PinActorInWorldPartition`, `UnpinActorFromWorldPartition` |
| `DataLayerEdit` | Create, delete, and modify Data Layer assets and instances — `CreateDataLayerAsset`, `DeleteDataLayerAsset`, `CreateDataLayerInstance`, `DeleteDataLayerInstance`, `SetDataLayerType`, `SetDataLayerInitialRuntimeState`, `SetDataLayerIsLoadedInEditor`, `SetDataLayerVisibility`, `SetParentDataLayerInstance`, `AddActorToDataLayer`, `RemoveActorFromDataLayer` |
| `HLODBuild` | Build and manage HLOD data — `CreateHLODLayer`, `DeleteHLODs`, `SetActorHLODLayer`, `BuildHLODs`, `CancelHLODBuild` |

#### Foliage editing

| Capability | What it unlocks |
|---|---|
| `FoliageTypeEdit` | Register and configure foliage types on a level — `AddFoliageTypeToLevel`, `RemoveFoliageTypeFromLevel`, `SetFoliageTypeSettings` |
| `FoliageInstanceEdit` | Add and remove individual foliage instances — `AddFoliageInstances`, `RemoveFoliageInstances`, `ResimulateProceduralFoliage` |
| `FoliageBulkInstanceDelete` | Delete all instances of a foliage type at once — `DeleteAllFoliageInstances` |

#### ConfigSettings editing

| Capability | What it unlocks |
|---|---|
| `ConfigSettingsEdit` | Modify Project Settings / Editor Preferences and write raw ini keys — `SetSettingsValues` (also required for `DryRun` calls), `SetConfigValue` (runtime) |
| `ConfigSettingsSave` | Persist settings to disk via `ISettingsSection::Save()` — `SaveSettings` (blocked when `bDisableSave` is set) |
| `ConfigSettingsRevert` | Revert settings to class defaults — `ResetSettingsToDefaults` |
| `ConfigExecutionSettingsEdit` | Write, save or reset settings that start code execution, open listening or outbound connections, launch external processes or load external libraries, or relax a tool restriction list, on top of the base settings capability (`ConfigSettingsEdit` / `ConfigSettingsSave` / `ConfigSettingsRevert`, or `ConfigProjectFileEdit` for `SetProjectSetting`). Whole classes such as the Python, Remote Control, message bus, Live Coding, terminal, MCP and Android SDK settings need it for every property; in a general-purpose class only the listed dangerous properties do (for example packaging, signing and build arguments, paths of external programs and libraries, the names of the classes the engine creates, and the hosts and ports to connect to; see [Settings writes: what is refused and what they need](commands.md#settings-write-requirements)). Applies to `SetProjectSetting`, `SetSettingsValues`, `SaveSettings`, `ResetSettingsToDefaults` and the Toolset bridges `SetSectionProperties`, `SaveSection` and `ResetSectionToDefaults`. Refusals carry `Result.Reason: ExecutionReachingSetting`. Not in the demo build |
| `ConfigUserGlobalSettingsEdit` | Write, save or reset settings that are stored per user and shared by every project on this machine (the editor preferences and the global user config), on top of the base settings capability. The same seven commands. Refusals carry `Result.Reason: UserGlobalConfig` (`ExecutionReachingSetting+UserGlobalConfig` when both are needed) and a `Result.Path` that names the kind of location and the file name. Not in the demo build |

Both new capabilities are DefaultDenied. Without them, such a write is refused with `CapabilityNotAvailable` and `MissingCapabilities` (or `PolicyViolation` with `DeniedCapabilities` when the policy denies the capability), and `GetProjectSetting`, `ListSettingsSections` and `GetSettingsSchema` report the requirement beforehand in `WriteRequirements`. To grant them, add `+AllowedCapabilities=ConfigExecutionSettingsEdit` and `+AllowedCapabilities=ConfigUserGlobalSettingsEdit` under `[UAIP.SafetyPolicy]` (see [Enabling DefaultDenied capabilities](#enabling-defaultdenied-capabilities)).

Some settings writes are refused whatever is granted, with `PolicyViolation` and a `Result.Reason`: `UAIPConfig` (UAIP's own ini files), `OutsideProject`, `NoSettingsObject`, `CustomSaveHandler`, `CustomResetHandler`, `Unverifiable` and `UnexpectedDestination` (a `Saved/Config/` folder that is not the running editor's). No capability lifts them; see [Settings writes: what is refused and what they need](commands.md#settings-write-requirements).

#### Reading secret values in plain text

| Capability | What it unlocks |
|---|---|
| `SecretValueRead` | Returning the plain value of a secret setting in `Result.SecretFieldValues` when a call passes `IncludeSecretValues: true`. Registered in the demo build too, DefaultDenied and without the "not in this edition" mark, so it is granted there the same way |

Every command that returns a setting hides a secret value as `"***"` and puts `IsMasked: true` next to it. The plain value comes back only when **all three** of the following hold:

1. The call passes `IncludeSecretValues: true`. The argument is boolean only: a string or a number is refused with `InvalidParams`.
2. `AllowSecretValueRead=True` under `[UAIP.SafetyPolicy]` (or the launch flag `-uaip-policy-allow-secret-value-read=True`). It is read at startup and is not reloaded by `ReloadCapabilities`, so restart the editor. `QueryCapabilities` reports it as `OperationalConstraints.IsSecretValueReadAllowed`.
3. The session holds `SecretValueRead` (`+AllowedCapabilities=SecretValueRead`; `ReloadCapabilities` applies it without a restart). A session bound to a role needs a role that includes it.

`SecretValueRead` is not a required capability of these commands, so a call without it still succeeds and returns the values hidden. The setting is judged first.

**The demo build** unlocks plain values the same way, with the same three layers. By default neither `AllowSecretValueRead` nor `SecretValueRead` is given, as in the Pro build, so values stay hidden until you set both and the call passes the argument.

- **Where the plain value goes.** It is returned in `Result.SecretFieldValues` only, never in an artifact, the audit log or the completion notification; those keep `"***"`. Each element has `Key` (the same path as in `MaskedFields`) and a field named after the field that was hidden, for example `Value`, `OldValue` / `NewValue`, `CurrentValue` / `DefaultValue` or `DefaultValueText`. At most 64 elements are returned, and a value longer than 4096 characters is replaced by the string `"<truncated>"`. `SecretFieldValuesTruncatedCount` and `SecretFieldValuesOmittedCount` count what was cut and are absent when they are 0. The values that were left out are read with `SecretValuesOffset` (see **Reading more than 64 plain values** below).
- **When the plain value is not returned.** `Result.SecretValuesWithheldReason` says why: `SecretValuesWithheldBySafetyPolicy` when the setting is off, `SecretValuesWithheld` when the setting is on but the session does not hold the capability, and `SecretValuesWithheldOnTimeout` when the three layers allow it but `AcquireItems` timed out with a partial result (a missing permission takes precedence over this reason), and `SecretValuesWithheldUnverified` when the three layers allow it but `GetPinDefaultValue` read a Blueprint pin whose definition could not be resolved and the session does not hold `BlueprintUnverifiedPinValueRead` (or the operator denied it). It is reported whenever the plain value was asked for and not allowed, even if nothing in the response was secret. When it is allowed and nothing was secret, `SecretFieldValues` is an empty list, so "asked and allowed" can be told from "not asked".
- **Never unlocked.** A value listed in `UnverifiedMaskedFields` — one whose definition cannot be resolved yet, or whose result does not have the expected shape — is not unlocked by this (the exceptions are a Blueprint pin read by `GetPinDefaultValue`, which `BlueprintUnverifiedPinValueRead` unlocks in addition to the three layers, and a Control Rig pin read by `GetPinValue`, which `ControlRigUnverifiedPinValueRead` unlocks the same way; see **What is unverified is never unlocked** below). When the Control Rig capability is missing, `SecretValuesWithheldReason` is `SecretValuesWithheldUnverified` there too.

**Commands that accept `IncludeSecretValues`**

| Command | What is unlocked |
|---|---|
| `Toolset.ConfigSettings.GetSectionPropertyValues` | The values of the requested properties |
| `UAIP.Editor.Engine.ConfigSettings.GetSettingsValues` | The values |
| `UAIP.Editor.Engine.ConfigSettings.SetSettingsValues` | `OldValue` / `NewValue` of a `DryRun`. A call without `DryRun` returns no secret value, so the argument does nothing there |
| `UAIP.Editor.Engine.ConfigSettings.ResetSettingsToDefaults` | `CurrentValue` / `DefaultValue` of a `DryRun`, and the `OldValue` snapshot of a real run |
| `UAIP.Editor.Engine.ConfigSettings.GetSettingsSchema` | `DefaultValue` |
| `UAIP.Runtime.Engine.Config.GetConfigValue` | The ini `Value` |
| `UAIP.Runtime.Engine.Config.SetConfigValue` | `OldValue` of the response |
| `UAIP.Editor.Property.GetProjectSetting`, `GetAssetProperty`, `GetActorProperty`, `GetBlueprintDefault`, `GetWorldSetting`, `GetDataTableRow` | `Value` |
| `UAIP.Editor.Level.GetActorComponentProperty`, `UAIP.Editor.Blueprint.GetBlueprintComponentProperty` | `Value` |
| `UAIP.Editor.UMG.GetWidgetProperties` | The values of the properties, the text of a password field included |
| `UAIP.Editor.Blueprint.GetPinDefaultValue` | The pin's default value, including a value that is presumed secret but not proven so (see **Blueprint pin default values** below) |
| `UAIP.Editor.Mass.DumpMassEntityConfig` | The properties of the traits that are in the response (a trait cut off by the response limit is not unlocked) |
| `UAIP.Editor.ControlRig.GetComponent`, `GetPinValue`, `Toolset.Editor.ControlRig.GetPinValue`, `ListVariables`, `GetVariable` | The component's plain `ContentText` and `Content`, and the pin and variable values |
| `Toolset.Editor.ControlRig.SetPinValue` | Takes it only as a permission to run, not to return a value: a `Pin` that addresses an element of a secret array pin (an array whose secrecy could not be checked counts) is refused with `PolicyViolation` before the Toolset is called unless all three layers allow it, with the same wording as the native `SetPinValue`. The response and artifact are unchanged (it never returned a value). A failure message that the engine builds inside the Toolset is outside this protection and can quote the value the caller sent |
| `UAIP.Editor.Sequencer.GetSectionProperty`, `UAIP.Editor.Dataflow.GetDataflowNodeProperty`, `UAIP.Editor.AnimBlueprint.GetAnimGraphNodeDetails` | The property value |
| `UAIP.Editor.Subsonic.GetSubsonicEventCollectionInfo` | The values of parameters, and of action and modifier properties |
| `UAIP.Editor.SoundSettings.GetSoundMixInfo`, `GetSoundClassInfo`, `GetSoundAttenuationInfo` | The property values |
| `UAIP.Editor.BehaviorTree.GetBehaviorTreeNodeProperties`, `UAIP.Editor.EnhancedInput.GetInputActionInfo`, `GetMappingContextInfo`, `UAIP.Editor.StateTree.GetStateTreeParameters`, `UAIP.Editor.Niagara.GetStackInputData` (and its Toolset bridge version), `UAIP.Editor.UMG.GetSlotProperties`, `UAIP.Editor.EQS.GetEQSQueryInfo` | The values |
| `GetStateNodeProperty`, `GetDataflowGraphInfo`, `ListDataflowVariables`, `GetPCGGraphInfo`, `GetPCGGraphInstanceParams`, `GetPCGGraphSchema`, `GetUAFPinValue`, `GetUAFVariable`, `ListUAFVariables`, `ListViewModelProperties`, `GetWorldConditionInfo`, `GetChooserTableInfo`, `GetChooserTableRow`, `ListChooserTableRows`, `ListChooserColumns`, `GetMetaSoundInfo` (the StateTree, Dataflow, PCG, UAF, MVVM, WorldConditions, Chooser and MetaSound reads) | The values of variables, parameters and properties. For the Dataflow and PCG reads, a value of a type with no value summary (a struct, for example) comes back as an empty string even when it is unlocked; read a Dataflow value with the Toolset `ListVariables` |
| `GetAssetTags` | The tag values that were masked (see **Asset tags and `FiBData`** below) |
| `UAIP.Editor.MotionMatching.GetPoseSearchChannelClassSchema` | The plain default values of the secret properties of a channel class, in `SecretFieldValues` under the property name. The artifact stays masked |
| `UAIP.Editor.DataTable.GetDataTableRowStruct` | The plain default values of the secret fields of a row struct, in `SecretFieldValues` under the field name. The artifact stays masked; the artifact lists the masked field names in `MaskedFields`, and the response always has a `Result` with `FieldCount` and `MaskedFieldCount` |
| `UAIP.Editor.AnimSequence.GetAnimNotifyProperty`, `GetAnimNotifyClassSchema` | The plain value of a secret property of a notify instance, or the plain default of a notify class, in `SecretFieldValues` under the property name. The artifact stays masked |
| `UAIP.Editor.DataRegistry.GetItems`, `GetAllCachedItems`, `AcquireItems` | The plain values of the secret fields of each item, in `SecretFieldValues` under the key `<ItemName>.<field path>` (at most 64 entries and 4096 characters per value; `NextSecretValuesOffset` continues). The artifact stays masked. `AcquireItems` judges the three layers once, when it is called, not when its asynchronous load completes. When `AcquireItems` times out (a partial result), it returns no plain values even under all three layers and reports `SecretValuesWithheldOnTimeout` |
| Toolset reads (UE 5.8 and later): StateTree `GetTasks`, `GetEvaluators`, `GetGlobalTasks`, `GetEnterConditions`, `GetTransitions`; PCG `GetGraphInstanceParams`, `GetNodeDataView`; Dataflow `ListVariables`; Niagara `GetSystemData`, `GetEmitterData`, `GetRendererData`, `GetUserVariables`; Runtime Niagara `GetUserVariables`, `GetVariable`; DataRegistry `GetItems` | The values (see **Toolset reads** below) |
| Run-time dumps: `DumpSubsystemState`, `DumpAnimInstanceVariables`, `DumpReplicatedPropertyValues`, `DumpStateTreeInstanceData`, `GetMassEntityFragments`, `GetBlackboardValues`, `DescribeBehaviorTreeWithProjectCode`, `DumpAIPerceptionSenseConfigs`, `DumpSaveGame` | The values (see **Run-time dumps** below). They also need their own DefaultDenied capability |
| `FindGameplayTagReferencers`, `CompareReplicatedProperties`, and the Toolset PCG `GetNodeInfo` and `GetGraphStructure` | Not a value: the argument lifts a restriction (see **Reads that only reveal a match** below) |

`Toolset.ConfigSettings.GetSectionSchema` is not on the list: it returns property types, descriptions, ranges and enum names, never a value. The reads listed under **Masked but never unlocked** below hide a secret value and cannot unlock it.

**Commands that accept `IncludeSecretValues` only as a permission to run.** The commands that write a property (`SetActorProperty`, `SetAssetProperty`, `SetBlueprintDefault`, `SetWorldSetting`, `SetProjectSetting`, `SetDataTableRow`, `SetActorComponentProperty`, `SetBlueprintComponentProperty`, `SetAnimNotifyProperty`, `SetPoseSearchSchemaChannelProperty`, `SetEQSGeneratorProperty`, `SetEQSTestProperty`, `SetSectionProperty`, `SetDataflowNodeProperty`, `SetAnimGraphNodeProperty`, the three Subsonic setters, `SetSoundCueNodeProperty`, `SetSoundMixSettings`, `SetSoundClassSettings`, `SetSoundAttenuationSettings`), the Control Rig `SetPinValue`, `AssertActorProperty` / `AssertWorldState` / `WaitForCondition`, and `ExportDataTableToCSV` / `DeleteDataTableRow` / `ImportDataTableFromCSV` take `IncludeSecretValues`, but **not to return a plain value**. It is the argument that lets the call run when it would reveal the shape or the value of a secret:

- an element operation (`Insert` / `Remove`, or `Replace` by index or key) on a secret array, set or map, and a property path that indexes a secret array (`SecretList[5]`), in a read as well as a write;
- comparing a secret property in an assertion;
- exporting, deleting a row of, or importing into a DataTable whose row struct holds a secret (a file-path column counts), or **whose row values hold a field of a dynamically typed struct (such as `FInstancedStruct`) whose contents contain a secret or cannot be read**. `ExportDataTableToCSV` and `ImportDataTableFromCSV` look at every row, `DeleteDataTableRow` at the row to delete only; a table without such a value is not affected, and a call without the three layers is refused before anything is exported, deleted, imported or snapshotted (the row values are read only to judge them).

All three layers (the argument, the `SecretValueRead` capability, `AllowSecretValueRead=True`) are needed. If one is missing, the call is refused with `PolicyViolation` before the target is inspected — nothing is written, no undo record is made, and the message names the three permissions but none of the path, column or value (an assertion instead fails the way it does for an unreadable property). With them, the call runs as before, and a write still returns no plain value.

**Writes hide secrets in their response.** A write command's response and artifact show the previous value, the new value, the echoed value and the element key of a secret target as `***` with `IsMasked: true`, and the `Changed` field is not emitted (it would reveal whether a secret changed). A write that returns a value is judged on the value before the write **and** the value after it: if either holds a secret or a value whose type cannot be read, the response is masked — so overwriting a plain value with a secret one is masked as well (this includes `SetBlueprintVariableDefault`). The write itself succeeds as before. The failure messages UAIP builds carry no value, element count or range, and for a field whose contents are only known at run time they do not quote the value even when it holds no secret. `SetUAFPinValue`, `AddBlueprintVariable`, `AddViewModelProperty` and `AddUAFVariable` used to return the value you sent (`AddUAFVariable`: the default read back after the variable was added); for a secret pin or variable they now return `***` with `IsMasked: true`. Read the plain value with the matching read command and all three layers. Set commands have no unlock of their own (`SetConfigValue`'s existing `OldValue` unlock is unchanged).

**Writing a masked value back is refused.** A read returns a secret as `***`; sending that `***` back would store the three characters in place of the real value, and the response would mask it again. A write to a secret target (or one that cannot be shown not to be secret) whose value is, or holds as one separate value, exactly `***` is therefore refused before anything is stored: `InvalidParams` with `Result.Reason: MaskPlaceholderValue` and a fixed sentence that quotes nothing. The value, the Undo history and the "needs saving" mark are unchanged. A secret number, Boolean, enum or struct that used to fail as "the value has the wrong form" fails with the same reason. The check comes after the checks that do not depend on the value (capability, target resolution, editability, the three layers for a secret container element), which keep their own `ErrorCode`.

- **Lifting it.** `AllowMaskPlaceholderValue: true` on the call stores the literal `***` for that one call, where the field can store it (a number or a reference cannot; [what each field answers](commands.md#writing-back-a-masked-value)). It lifts only this check and needs no capability of its own: the capability the command already needs, the other secret checks and the type check apply as before. It is unrelated to `IncludeSecretValues` and to the three layers, which concern reading. This is the way out because the one case it opens, a stored value that really is `***`, cannot be told from a read-back.
- **A failed write leaves nothing.** Whatever made a write fail (this refusal, or a value that could not be imported), the value, the Undo history and the "needs saving" mark return to what they were before the call. Two exceptions are documented: the level Blueprint that `AddBlueprintVariable` created in the same request stays (the engine cannot remove it), and a write through a Toolset (Niagara, PCG, Control Rig variables, MVVM, settings sections) that fails after the Toolset was called leaves two Undo entries that cancel out with two Undo steps; a settings key that was not in the ini file stays there with its original value; for Niagara, a field that holds an instantiated object and a late write after a timeout are not restored. See [Writing back a masked value](commands.md#writing-back-a-masked-value) for the commands and the details.
- **The reason is in the vocabulary.** `Reason: MaskPlaceholderValue` (with `InvalidParams`) is the value a caller reads to tell this refusal from other `InvalidParams`.
- **A secret that the construction script resets.** A write to a secret property that the construction script resets (on an actor placed in the level) is refused with `NotAllowed` and `Reason: SecretTargetResetOnConstruction`, whatever the value is. `SetActorProperty`, `SetWorldSetting` and `SetAssetProperty` (when it points at an actor in the level) do this. The answer does not change for a value equal to the current one, because that would let a caller guess the secret. Other properties that the construction script resets accept a write of the value they already hold as a write that changes nothing; a secret one does not. When the session lacks a capability the write needs, that is reported first, as for any property, with a message that names neither the property nor the value. The current value can be read with the three layers above. See [Writes that a construction script reverts](commands.md#writes-that-a-construction-script-reverts-and-child-actor-refusals).
- **Not covered.** UI input injection, and the console variables and `[ConsoleVariables]` of an ini file.

**Masked but never unlocked.** Some commands mask a secret and have no plain-value route: the value `SetPoseSearchSchemaChannelProperty` writes, the key and value echoes of `SetSoundCueNodeProperty` and `SetAnimNotifyProperty`, and the echoes of `SetUAFPinValue`, `AddBlueprintVariable`, `AddViewModelProperty` and `AddUAFVariable`. A SoundCue node and a PoseSearch channel instance have no read command, so a value masked in such a response cannot be read back with any permission. `GetPoseSearchChannelClassSchema`, `GetDataTableRowStruct` and `GetAnimNotifyProperty` used to be on this list; they now take `IncludeSecretValues` (see the table above). `ListBlueprintPins` and `GetBlueprintGraphInfo` also hide a secret pin default value without a route to the plain one; use `GetPinDefaultValue`.

**What is unverified is never unlocked.** A value whose definition cannot be resolved yet (the Control Rig could not be resolved, the property that defines it could not be found, or the function or variable that defines a Blueprint pin is not found, for example before a compile), or whose result does not have the expected shape (a name the result holds although it was not asked for, an element of a Toolset result in an unexpected shape), is masked, listed in `UnverifiedMaskedFields` and not returned even when all three layers allow it. For Blueprint pins the list holds the `PinId` of each pin, and `GetPinDefaultValue` returns such a pin in plain text when the session also holds `BlueprintUnverifiedPinValueRead`; see **Blueprint pin default values** below. For Control Rig, `GetPinValue` (and `Toolset.Editor.ControlRig.GetPinValue`) returns a pin it could not judge (for example the value pin of a variable node that reads a local variable or an argument of a function graph) in plain text, in `SecretFieldValues`, only when the session also holds `ControlRigUnverifiedPinValueRead`; without it no `SecretFieldValues` is returned and `SecretValuesWithheldReason` is `SecretValuesWithheldUnverified`. Reads of anything else a Control Rig could not judge stay masked.

**Blueprint pin default values.** For a pin, a value is shown only when it can be shown not to be secret. That holds for the pins of a function or variable whose definition carries no secret mark; for numbers, booleans and enums (and structs made only of them); and for the pins of some of the engine's own nodes: format text, array / map / set construction, Select, Switch on an integer, name, string or enum, and reroute (Knot) nodes. Every other string, name, text, object / class / soft reference, and any struct that contains one, is presumed secret. That includes the pins of the engine's other nodes and of nodes defined by a project or plugin. A presumed secret value is masked as `***` with `IsMasked: true`, and `GetPinDefaultValue` returns it when all three layers allow it. Only a pin whose definition cannot be resolved at the moment (the function or variable is not found, or an argument before a compile) is unverified: it is listed by its `PinId` in `UnverifiedMaskedFields` of the artifact (`ListBlueprintPins` and `GetBlueprintGraphInfo` also report `Result.UnverifiedMaskedFieldCount`) and is not returned even with all three layers. Only `GetPinDefaultValue` can return it, and only when the session also holds the DefaultDenied capability `BlueprintUnverifiedPinValueRead`; without it the response carries `Result.SecretValuesWithheldReason: SecretValuesWithheldUnverified` and no `SecretFieldValues`. `ListBlueprintPins` and `GetBlueprintGraphInfo` have no route for a plain value. `SetPinDefaultValue` masks the previous value and `NewValue` in its response, and a refused value is reported with a fixed message that does not contain it. Outside this protection: the value of a literal on another node wired into a `Password` pin, a node's `Comment` and display name, a pin name (the cases of a string Switch), paths, a string typed straight into a format node, and the pins of a Control Rig (judged separately).

**What counts as secret.** A property is secret when any one of the following matches: the metadata `Password`, `Secret` or `PasswordField=true`; a name pattern (password, API key, token and the like); a file or directory path type (`FFilePath` / `FDirectoryPath`); or an entry of a fixed list that currently holds the CryptoKeys settings `EncryptionKey`, `SigningPrivateExponent` and `SecondaryEncryptionKeys`. The judgement also looks at the **value the property holds at run time**: a field of a type whose contents are decided when it is set (`FInstancedStruct`, a property bag) is secret when what it holds contains a secret, or when what it holds cannot be read. A read that looks at the value hides such a field only in that case and returns a harmless one as before. A route that never looks at the value (the `DryRun` change list of `SetSettingsValues`, the settings bridge, the value reads and writes of Control Rig and UAF pins and variables and of Blueprint pins, `GetStackInputData`, the Control Rig `GetComponent`, the parameters of a Subsonic event collection and of a StateTree) hides every field of that kind whatever it holds. The defaults of Blueprint variables (`SetBlueprintVariableDefault`, `AddBlueprintVariable`) are judged on the value. A write that returns a value is judged on the value before the write or the value after it, whichever is secret. `GetSettingsSchema` reports a property as `IsSecret` also when its default value holds a secret, and `HoldsDynamicValue` for a field whose contents are only known at run time (`UAIP.Editor.DataRegistry.GetSchema` reports it too). For a path such as `MyPath.FilePath`, one secret step anywhere in the path hides the whole value. For the widgets of a Widget Blueprint, the `Text` of a text-entry widget whose `IsPassword` is set counts as secret too, judged from the state of the widget at the time of the call; `SetWidgetProperties` hides the previous value when the text was secret before the write or is after it. The same judgement applies to the hiding and to the unlocking, so what is hidden is exactly what can be unlocked. The `Properties` you write with `SetSettingsValues` and `Toolset.ConfigSettings.SetSectionProperties` are masked in the audit log and the completion notification whether they are secret or not.

**In a packaged game** the property metadata (`Password`, `Secret`, `PasswordField`) does not exist, so only the name patterns, the path types and the fixed list decide. A secret setting that relies on metadata alone is not hidden there. The same holds for the run-time dumps, `DumpSaveGame` and the Toolset reads: a property that is marked secret only by its metadata is returned as it is in a packaged game, so keep the dedicated capability denied there.

**Markers.** A masked value is `***`. The response says which values were masked in `MaskedFields`: a list of property names or, where one name could occur more than once, of qualified keys such as `Events.<Tag>.Actions.0.Properties.ApiToken`, `Triggers[0].Params.ApiToken`, or a name with its target in front (the actor and component, the Mass entity, the StateTree block). Where the shape of a response can carry a flag on the value, the value also has `IsMasked: true`; `DumpSaveGame`, `GetAssetTags` and the Toolset reads have no flag on the value, so `MaskedFields` is the only marker there. A value whose definition cannot be resolved yet, or whose result does not have the expected shape, is listed in `UnverifiedMaskedFields` and is never revealed. The keys `MaskedProperties` (Subsonic), `MaskedPropertyNames` (UMG) and `MaskedGeneratorProperties` (EQS) are now `MaskedFields` in every response.

**Reading more than 64 plain values.** A call returns at most 64 plain values. Every command that can return more than one takes the optional integer `SecretValuesOffset` (0 or greater, default 0), including the commands that took `IncludeSecretValues` before (`GetSettingsValues`, `DumpMassEntityConfig`, `GetEQSQueryInfo`, `GetAnimGraphNodeDetails` and others). When some plain values were left out, `SecretFieldValuesOmittedCount` is in the response and so is `NextSecretValuesOffset`; pass that number as `SecretValuesOffset` of the next call (not the omitted count). When `SecretFieldValuesOmittedCount` is no longer in the response, every secret that appeared in it has been read. The offset counts distinct keys in the order they first appear. A negative number, a number that is not an integer and a number beyond `int32` are `InvalidParams`; an offset past the end succeeds with an empty `SecretFieldValues`; the offset is ignored when the plain values are not allowed. While the thing being read does not change between the calls, the pages neither repeat nor skip a value; a key is valid only inside the response that returned it. A value longer than 4096 characters cannot be read and stays the marker. The commands that read exactly one value (`GetStateNodeProperty`, `GetUAFPinValue`, `GetUAFVariable`) do not take the offset.

**What a plain value looks like.** A value in `SecretFieldValues` is not always a string: it has the type of the field, so a number comes back as a number and a Boolean as a Boolean. For `DumpSaveGame` it is the same JSON the dump would have shown for a field that was not masked, so it can be sent back to `WriteSaveGame`. The `Key` is qualified by its target, so the values of different targets do not mix. For `DumpSaveGame` and the Toolset reads, which have no path, the key is `<name>#<n>`: the property name and the position of that `***` among the `***` of the same name in the response (a fixed-size array repeats its name). It is valid only inside that response. A struct that is an element of a fixed-size array comes back in its text form, which `WriteSaveGame` cannot write back.

**Toolset reads (UE 5.8 and later).** A Toolset command that returns values hides the secrets inside its result: only the secret field becomes `***`, also deep inside a struct, and the other fields and elements stay readable, so one secret node does not hide the others. The response carries `MaskedFields` and no `IsMasked` beside the value. A command whose result is text or whose names are the data (Dataflow `ListVariables`, PCG `GetNodeDataView`, the Niagara variables) is rebuilt by UAIP and judged by the name of the attribute or variable. If the whole result has a shape UAIP does not expect, the call fails with `Toolset.<Tool> failed.` and returns nothing; if only one element is odd, that element is masked and listed in `UnverifiedMaskedFields`. UE 5.7 has no Toolset, so none of this applies there; the native commands behave the same on 5.7 and 5.8.

**A failure of a Toolset command that returns or writes a value is a fixed message.** The Toolset's own error text can quote the value that was sent or read, and when a call fails UAIP cannot tell whether the target is secret. So for every Toolset command that returns a value or writes one (the reads above and the Toolset writes under **Writes hide secrets in their response**), a failure after the Toolset was called is `Toolset.<Tool> failed.` with the `ErrorCode` the Toolset reported; the cause is neither in the response nor in the log. A command that carries no value keeps its message. To find the cause, repeat the call with the matching native `UAIP.*` command.

**What the Toolset masking does not reach.** These are returned as the Toolset gives them, even when the name looks secret:

- colours, transforms, GUIDs and object references (a reference is only a path), and the value types that Niagara, PCG and WorldConditions convert themselves;
- the numbers and poses of Sequencer controls and the numbers of GAS attributes, whose types cannot hold a secret;
- a Map whose key is a struct: the key is written as text and is not masked.

A struct with a text form of its own is masked as a whole only when it declares a secret inside it; `FInstancedStructContainer` and `FJsonObjectWrapper` are masked as a whole. The Toolset `FindReferencersByTag` is not narrowed: an asset that carries a tag in a secret-looking property still appears in its result.

**Reads that only reveal a match.** These four commands return no secret value, but their answer could show that a secret equals something. Without all three layers they do not compare the secret part, so the answer does not depend on the secret.

| Command | Without the three layers | With them |
|---|---|---|
| `CompareReplicatedProperties` | A secret property is `NotComparable` with `Reason: SecretValue`: neither `Equal` nor `Different`, and no value | As before |
| `FindGameplayTagReferencers` | Tags with a secret-looking name, tags that may hold a secret (a Blueprint's `FiBData` included) and tags of a class that is not in memory are left out of the search. Whenever one was left out, `Result.SecretTagsExcluded: true` is set whatever the matches, so a miss may be an exclusion. Renaming a tag is not affected | As before |
| Toolset PCG `GetNodeInfo`, `GetGraphStructure` | The secret keys are left out of `ParamOverrides`, decided by the definition of the node and not by the value, so a type the converter cannot mask is left out too. `SecretOverridesOmitted: true` is always set, whether or not a secret override existed | The keys appear as `***` and the plain values are in `SecretFieldValues` |

**Asset tags and `FiBData`.** `GetAssetTags` does not load the asset. It masks the Blueprint search tag `FiBData` (it holds the default values of variables and more, and the tag name does not tell which variable a value belongs to), a tag with a secret-looking name, and a tag of a class that is not in memory. A tag list is plain name and string pairs, so `IsMasked` is not set and the masked tags are listed in `MaskedFields`. The same asset can read differently depending on whether its class is loaded. `FiBData` is longer than 4096 characters even in an almost empty Blueprint, so **it cannot be read even with all three layers**; read the same values with these commands instead (each with the three layers):

| What `FiBData` holds | Read it with |
|---|---|
| The default value of a variable | `GetBlueprintDefault` (name the variable in `PropertyPath`) |
| The default value of a pin | `GetPinDefaultValue` |
| A property of a component | `GetBlueprintComponentProperty` |

**Run-time dumps.** `DumpSubsystemState`, `DumpAnimInstanceVariables`, `DumpReplicatedPropertyValues`, `DumpStateTreeInstanceData`, `GetMassEntityFragments`, `GetBlackboardValues`, `DescribeBehaviorTreeWithProjectCode`, `DumpAIPerceptionSenseConfigs` and `DumpSaveGame` judge each value before they render it. A value judged secret is `***` with `IsMasked: true` (`DumpSaveGame` has no flag on the value), and the response has `MaskedFields`. **Granting the dedicated capability is not enough to read a secret**: the plain value needs the three layers. The judgement is not a guarantee, and it has these limits:

- A struct that holds a secret is `***` as a whole. `DumpSaveGame` is the exception: it masks only the secret field. In `DumpSaveGame`, a fixed-size array of `FInstancedStruct` or of a property bag is `***` as a whole even when it holds no secret, because its content cannot be read, and a Map whose key is a struct is `***` as a whole.
- `GetBlackboardValues` judges per key whatever its type; a Struct key that is secret is `***` as a whole. `DescribeBehaviorTreeWithProjectCode` does the same. Neither returns the runtime description of a node that refers to a secret key until all three layers allow it; `MaskedFields` names it `<Actor>/Nodes/<InstanceIndex>.<ExecutionIndex>.RuntimeDescription`.
- **Mass:** the value of a fragment of an entity whose type is chosen at run time (`FInstancedStruct` and the containers of it) is always `***`, with all three layers too, because reading it is not safe. A shared fragment is `***` only when its content is secret.
- `DumpSaveGame`: `UnresolvedReferenceCount`, `UnresolvedReferences`, `ClearedSoftReferenceCount` and `ClearedSoftReferences` leave out the references that belong to a secret field, because a reference could quote a piece of the value.
- The plain value is in `SecretFieldValues` only, never in the artifact.
- The name check is a partial match, so names such as `TokenCount` or `bSecretRoomFound` are masked too, and a number or Boolean becomes the string `"***"`. A caller that depends on the type of `Value` is affected, and some values you used to read in a run-time dump are masked now.
- In the demo build the secrets of `GetAssetTags`, `DumpSubsystemState`, `DumpAnimInstanceVariables`, `GetBlackboardValues` and `DumpAIPerceptionSenseConfigs` are unlocked with the same three layers as in the Pro build (`FiBData` stays unreadable, as above). See [Reading secret values in plain text](#reading-secret-values-in-plain-text).


**Routes this does not cover.**

- The commands that run arbitrary code (`RunEditorPythonScript`, `UAIP.Editor.Python.*`, `RunNamedEditorCommand`, `ExecuteConsoleCommand`) cannot be stopped by masking. Each needs its own DefaultDenied capability, and granting one already allows more than reading a secret.
- The UI routes (the input-field values of `SnapshotUI`, the strings of `DumpSlateTree`, screen captures) cannot tell which property an input field shows. To protect a secret setting of your own, mark the property with `meta=(PasswordField=true)`: the engine then draws it as a password field and the existing password-field handling hides it (see `AllowPasswordFieldRead` and `EditorWidgetPasswordTextRead` under **Editor operations**).
- A secret that has no metadata, no secret-looking name, no path type and no entry in the fixed list is not recognised. Put `PasswordField=true` on your own settings.
- `SetConsoleVariable` still includes the old and new values in its result artifact. UAIP's masking rules for command records do not cover engine-generated logs or logs and artifacts written by extensions. Check MCP Bridge logging separately.

**Write values in command records.** Check `SensitiveParams` and `ConditionallySensitiveParams` in `DescribeCommand`. UAIP always masks the former. For the latter, a single secret or unverified value replaces all the listed values sent together with `<redacted>` in the completion notification and input audit artifact. In the notification, UAIP also replaces each result field with `<redacted>` and uses a fixed error message. For example, `SetConfigValue` can return `NewValue` to the caller but hide it in records if the section cannot be matched to a settings class. For a secret key the response itself uses `***` for `NewValue`, even with `IncludeSecretValues`.

#### Plugin management

Write commands for plugin state and descriptors. Engine and Marketplace plugins are always read-only regardless of capability. Write commands require an editor restart to take effect.

| Capability | What it unlocks |
|---|---|
| `PluginEnablementEdit` | Enable or disable a project plugin — `SetPluginEnabled` native and `Toolset.Plugin.SetPluginEnabled` bridge. Always returns `RestartRequired: true`. ⚠️ GameFeature plugins are blocked regardless of this capability |
| `PluginDescriptorEdit` | Overwrite selected fields of a plugin's `.uplugin` file — `UpdatePluginDescriptor` native and `Toolset.Plugin.UpdatePluginDescriptor` bridge. Also required for `DryRun` calls |
| `PluginDependencyEdit` | Add or remove dependency entries in a plugin's `.uplugin` — `AddPluginDependency`, `RemovePluginDependency` native and their Toolset bridge counterparts |

#### Sandbox session management

These capabilities all require the `FileSandbox` plugin.

| Capability | What it unlocks |
|---|---|
| `SandboxSessionControl` 🧩 | Open and close FileSandbox sessions — `BeginSandboxSession`, `EndSandboxSession` |
| `SandboxChangeSave` 🧩 | Flush sandbox changes to disk — `CommitSandboxChanges` |
| `SandboxChangeRevert` 🧩 | Discard pending sandbox changes — `RevertSandboxChanges` |

#### Subsonic editing & audition

These capabilities all require UE 5.8+ and the `Subsonic` plugin (Experimental).

| Capability | What it unlocks |
|---|---|
| `SubsonicEventEdit` 🧩 | Every mutating event / action / modifier / parameter / property-binding command on a `USubsonicEventCollection` asset — 16 commands. All of them mutate a single asset within a single transaction, so they are bundled at the same granularity as `PhysicsAssetEdit`. It also serves as the reference capability for the three property setters, so no separate grant is needed to write a reference; writing a struct or container through them additionally requires `PropertyStructuredEdit` |
| `SubsonicAuditionControl` 🧩 | Audition an event and stop the current audition — `AuditionSubsonicEvent`, `StopSubsonicAudition`. Kept separate from `SubsonicEventEdit` because auditioning does not mutate the asset, but drives audio device side effects and executes the `Execute()` of loaded action types |

#### Groom editing

These capabilities all require the `HairStrands` plugin (Optional, disabled by default); the whole `UAIP.Editor.GroomAsset` domain is unavailable when it is disabled. Split by what a failure can destroy, not by command count — settings changes leave the source curve data untouched and can be restored by writing the old values back, new-asset generation destroys nothing at all, and curve/binding rebuilds can permanently lose data the caller cannot get back.

| Capability | What it unlocks |
|---|---|
| `GroomAssetEdit` 🧩 | Group/LOD/interpolation/rendering settings patches, asset-wide settings, LOD slot add/remove, Cards/Meshes source configuration and derived-data builds, and non-destructive Dataflow graph assignment — 12 commands. Every affected value is a saved setting the caller can restore by writing the prior value back; the source curve data itself is never touched |
| `GroomAssetCreate` 🧩 | Create a new asset from a Groom without modifying the source — follicle-mask and strands texture generation (`GenerateGroomFollicleMaskTexture`, `GenerateGroomStrandsTextures`) and RBF deformation baking into a new `UGroomAsset` (`BakeGroomRBFDeformation`) — 3 commands. Nothing existing is ever lost, but the commands are heavy (GPU texture generation, or a bake whose engine-side root-data generation can crash the editor process on failure — see the `BakeGroomRBFDeformation` entry in the [Commands Reference](commands.md)) |
| `GroomCurveEdit` 🧩 | Everything that can overwrite guide/strand curve control points — direct writes (`SetGroomGuideCurves`, `SetGroomStrandCurves`), Dataflow graph evaluation (`EvaluateGroomDataflow`), and reimporting a Groom from its source file (`ReimportGroom`) — 4 commands. Curve data lost this way cannot be recovered by writing settings back; a failed reimport in particular is not guaranteed to leave the asset's prior content intact |
| `GroomBindingEdit` 🧩 | Create a `UGroomBindingAsset` against a target SkeletalMesh or GeometryCache, and rebuild an existing binding's derived data in place — 3 commands (`CreateGroomBinding`, `CreateGeometryCacheGroomBinding`, `RebuildGroomBinding`). Creation destroys nothing; a failed rebuild does, because the engine discards the binding's prior derived data before regenerating it |

#### Asset validation

These capabilities require the `DataValidation` plugin — on an editor build, UAIP compiles support for it in automatically (the engine ships it enabled by default), so the only thing that has to be true is that the project hasn't turned it off; see the `UAIP.Editor.Validation` section of the [Commands Reference](commands.md). Listing the validators, following a validation job and reading its result are DefaultAllow (`EditorInspect`); only running validators and applying their fixes are gated here.

| Capability | What it unlocks |
|---|---|
| `AssetValidationExecute` 🧩 | Run the validators the project registered over assets — `ValidateAssets` (synchronous, up to 8 assets) and `StartValidationJob` (a folder or a list, validated in steps). Denied by default because validation executes project-supplied C++ / Blueprint / Python code that the engine does not forbid from having side effects, and because it loads assets and can trigger shader compilation. Both commands declare themselves read-only so an unrelated session holding a sandbox open cannot block them, but they evaluate the `ReadOnly` policy themselves and refuse while it is in force |
| `AssetValidationFixApply` 🧩 | Apply one fix a validator offered for a message it produced — `ApplyValidationFix`. Denied by default because it rewrites a real asset and the fixer may leave it saved to disk. Refused outright while `DisableSave` is in force, whatever the fix would do, and refused for an asset under a root UAIP will not write to — validation reads from engine content, repair does not reach it |

#### LiveLink

Reading LiveLink state is DefaultAllow — the observation commands in `UAIP.Runtime.LiveLink` require `RuntimeInspect`, and the two read-only editor commands require `EditorInspect`. Everything below is denied by default and split by **what a failure costs**, not by command count: a Subject you disabled can be re-enabled, a Source you removed cannot be recreated under the same identity, and a preset you applied cannot be rolled back at all.

The five names owned by `UAIP.Runtime.LiveLink` carry no 🧩 — that module has no plugin requirement and its commands are always registered. The seven owned by `UAIP.Editor.LiveLink` are only registered when both the `LiveLink` and the `Takes` plugins were enabled at build time.

| Capability | What it unlocks |
|---|---|
| `RuntimeLiveLinkClientControl` | Change which Subjects the client evaluates — `SetLiveLinkSubjectEnabled`, `AddLiveLinkVirtualSubject`, `RemoveLiveLinkVirtualSubject`. Kept apart from `RuntimeLiveLinkSourceDelete` because every one of these is reversible by another call of the same kind |
| `RuntimeLiveLinkSourceDelete` | Remove a Source from the client — `RemoveLiveLinkSource`. Its own name because **a removed Source cannot be recreated under the same Guid**; this is the one irreversible mutation in the group, and a single grant is deliberately not allowed to cover both the reversible and the irreversible ones |
| `RuntimeLiveLinkSyntheticSourceEdit` | Create and remove the minimal, UAIP-owned Sources used to exercise LiveLink without hardware — `CreateLiveLinkSyntheticSource`, `RemoveLiveLinkSyntheticSource`. Denied by default because registering a Source is a change to the client's configuration even when UAIP owns it |
| `RuntimeLiveLinkFrameInject` | Push frames into a synthetic Source this session created — `PushLiveLinkSyntheticFrame`. Deliberately separate from `RuntimeLiveLinkSyntheticSourceEdit`: creating a Source and feeding data into one are different privileges, so a session can be given test data injection without also being allowed to create or remove Sources |
| `LiveLinkSensitiveSourceRead` | Read the fields a Source or a discovered provider controls that can carry host addresses or credentials — `ListLiveLinkSources` with `IncludeSensitiveDetails: true` (`ConnectionString` / `StatusText` / `MachineName`) and `DiscoverLiveLinkMessageBusProviders` with the same flag (`MachineName`). Without it those fields are simply omitted and the rest of the response is unaffected. **Decided from a parameter value rather than declared statically**, so it does not appear in either command's `RequiredCapabilities`; both echo the name under `SensitiveDetailsRequiredCapability` on every response, asked for or not |
| `LiveLinkNetworkDiscoveryExecute` 🧩 | Broadcast a MessageBus discovery ping and read what replies — `DiscoverLiveLinkMessageBusProviders`. Denied by default because it puts traffic on the network and holds the process-wide discovery slot for up to 30 seconds. Kept apart from `LiveLinkSourceConnect` so a session can be allowed to see what is on the network without being allowed to attach any of it |
| `LiveLinkSourceConnect` 🧩 | Attach a discovered provider to the client as a new Source — `ConnectLiveLinkMessageBusSource`. A connected Source is real client configuration and is **not** cleaned up when the session ends |
| `LiveLinkPresetApply` 🧩 | Replace the client's whole configuration from a preset — `ApplyLiveLinkPreset` — and additionally required for `AddLiveLinkPresetToClient`'s `RecreateExisting` flag. ⚠️ **The most destructive operation in this domain**: every existing Source is removed before the preset is rebuilt, and a run that does not finish leaves a partially removed configuration rather than the previous one. The engine keeps nothing to roll back to |
| `LiveLinkPresetAdditiveApply` 🧩 | Add a preset's Sources and Subjects to the current configuration — `AddLiveLinkPresetToClient`. A lesser permission than `LiveLinkPresetApply` because it only extends the configuration, so a session may be allowed to add without being allowed to replace |
| `LiveLinkPresetSave` 🧩 | Write the current configuration out as a preset asset — `SaveLiveLinkPreset`. Deliberately **not** covered by the DefaultAllow `AssetCreate`: a preset records the connection settings of every Source the client holds, so producing one is a disclosure step to permit on purpose rather than to inherit |
| `LiveLinkComponentEdit` 🧩 | Bind a Subject to a LiveLink controller component on a placed actor — `SetLiveLinkComponentSubject`. Kept apart from `ActorComponentEdit` because this only changes a component's settings: a session that maintains Subject assignments need not also be able to change what components an actor has |
| `LiveLinkRecordingControl` 🧩 | Start, stop and cancel a Take Recorder recording of LiveLink Subjects — `StartLiveLinkRecording`, `StopLiveLinkRecording`, `CancelLiveLinkRecording`. Starting one holds the domain's mutation state for as long as it runs, and stopping or cancelling acts on a real recording and the LevelSequence it produces. `GetLiveLinkRecordingStatus` is read-only and uses `EditorInspect` instead, since observing whether a recording is in progress carries none of that risk |

> **Stopping and cancelling only ever act on a recording UAIP started.** A recording begun from the Take Recorder panel or by another plugin is observable through `GetLiveLinkRecordingStatus` but is never stopped or cancelled by these commands, whatever capabilities are held.

#### Mass observation and editing

The Mass commands observe a running Mass simulation ([`UAIP.Runtime.Mass`](commands.md#uaipruntimemass)) and read or edit the assets it is built from ([`UAIP.Editor.Mass`](commands.md#uaipeditormass-)). Reading the structure of a simulation is DefaultAllow: the six runtime commands need `RuntimeInspect` (archetypes, entity counts, the processor graph, the element types an entity carries), and the three reading commands of the editor domain need `EditorInspect`. Everything below is denied by default, and the Mass commands are not part of the demo build.

| Capability | What it unlocks |
|---|---|
| `RuntimeMassFragmentValueRead` | Read the values of the fragments, shared fragments and const shared fragments of one entity in a play world — `GetMassEntityFragments`, required in addition to `RuntimeInspect`. Denied by default because these values are project data and are handed to the AI client and written to an artifact. The structure of the simulation is not gated |
| `MassAssetEdit` | Write to the assets this domain edits — Mass entity configs and spawners: `AddMassEntityConfigTrait`, `RemoveMassEntityConfigTrait`, `SetMassEntityConfigTraitProperty`, `ConfigureMassSpawner`. It also gates **generic property writes** to a Mass asset (see the last note below). Denied by default because every one of them rewrites an asset the simulation is built from. Writes are refused while a play session is in progress |
| `MassCustomTypeEdit` | Required in addition to `MassAssetEdit` to bring in a trait or a spawn data generator class this domain does not ship with: a class from a project module, another plugin or a Blueprint generated class. Without it, the classes a session can place are exactly the ones the engine's own Mass modules declare. It is asked while a command runs and appears in no command's `RequiredCapabilities`; `ListMassEntityTraits` reports per class, under `Admission`, whether adding it needs it |
| `MassProjectCodeExecute` | Allow a call to make project code run: evaluating the build of a trait the project declares (to read its elements, `DumpMassEntityConfig`, `ValidateMassEntityConfig`, `ListMassEntityTraits`), passing `InitialProperties` to `AddMassEntityConfigTrait`, writing any trait property (`SetMassEntityConfigTraitProperty`, whatever the trait class), and `ConfigureMassSpawner` when replacing the entity types makes the editor world register a template that resolves to such a trait. Adding a project's generator class alone does not need it, because a generator runs only while entities are spawned in play. Denied by default because it turns an editor operation into the execution of code this plugin did not ship. Even with it, a read does not run a project trait's code while the safety policy is `ReadOnly` or while a modal dialog or a long running task holds the game loop (reasons `ReadOnlyPolicy` and `NotAtSafePoint`; see [`UAIP.Editor.Mass`](commands.md#uaipeditormass-)) |

The three editor capabilities are registered whether or not the `MassGameplay` plugin was compiled in, so an operator can grant them in either build and they carry no 🧩. The editor commands themselves need the `MassGameplay` plugin (see [`UAIP.Editor.Mass`](commands.md#uaipeditormass-)); `RuntimeMassFragmentValueRead` belongs to the runtime commands, which do not.

> ⚠️ **What `MassProjectCodeExecute` exposes you to.** Granting it lets the project's own trait code run in two places: a private, empty world created for the length of one call to work out what a config builds, and the editor world, where the engine registers templates when a spawner's entity types are replaced. A trait that is written to stop in an unexpected state can bring **the whole editor down**. Grant it only where the AI client may cause that. Also keep in mind:
>
> - **"Project's own" is decided per trait class.** A trait shipped with the engine is judged as an engine trait. When a command inspects one, the trait's code does not reach project code: the engine itself skips the steps that touch the classes and assets it refers to during an inspection call. The engine's Mass modules are the only trusted origin: a trait from another engine plugin (such as `UAFMass`) counts as a project type and needs `MassCustomTypeEdit` and `MassProjectCodeExecute` like any other.
> - **Loading an asset can run project code, and this capability does not stop it.** When a command loads a config asset that is not loaded yet, the StateTrees it refers to are loaded too, and the engine's ordinary loading steps (post-load, link and, in the editor, compile) can run on StateTree nodes the project wrote in C++. That comes with loading assets in general.
> - **Generic commands can still run trait code.** Starting PIE, deleting an actor, saving and Undo / Redo make the engine itself run custom trait code in reaction, and this capability cannot stop that. It is a property of those commands, not of Mass.
> - **A project's own struct nested in a trait is not caught by the generic write gate.** The gate judges the declared type being written. A write that reaches a struct the project declares (nested inside a project trait or an engine-shipped one) passes with the usual `PropertyEdit` alone, and that struct's import hooks may run.

> ⚠️ **What comes out of `GetMassEntityFragments`.** The values are returned as they are at the moment of the call and written to an artifact; a value judged secret is `***`, and the value of a fragment whose type is chosen at run time is always `***`. The amount is bounded, not the kind: 16 KiB for one fragment's value and 256 KiB for one response; strong object references are never read, a struct whose type is chosen at run time is not expanded, and members that are not reflected are not output. Grant the capability only where the AI client may read whatever the project keeps in its fragments. The structure-only commands, which stay available, still let a client infer which entities exist and how they are composed.

> ⚠️ **Generic property writes to Mass assets now need two more capabilities (behavior change).** Writing a property of a Mass entity config, a spawner, a trait, a spawn data generator, or the structs that carry their settings through a generic property command now requires `MassAssetEdit` and `MassProjectCodeExecute`, always, on top of what the generic command already asked for. The structs covered are those the Mass plugins (MassGameplay, MassAI, MassCrowd) declare and that can be reached from the properties of a config, a spawner, a trait or a generator. A struct used only by Mass project settings (movement styles, crowd lane density, look-at priorities and the like) or only by StateTree nodes is not covered; a struct used both by a trait and by another asset (a data table row, for example) is covered whichever way it is written. A procedure that wrote such a property with `PropertyEdit` alone must add the two capabilities. A value that holds a reference or a nested object can need `PropertyReferenceEdit` or `PropertyStructuredEdit` as before.

**Enabling them.**

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=RuntimeMassFragmentValueRead
+AllowedCapabilities=MassAssetEdit
+AllowedCapabilities=MassCustomTypeEdit
+AllowedCapabilities=MassProjectCodeExecute
```

Grant only the ones you need. Then restart the editor, or — where `AllowCapabilityReload=True` — call `UAIP.Core.ReloadCapabilities`. While one is not granted, a command that needs it fails with `CapabilityNotAvailable` naming the capability (a write also lists `RequiredCapabilities` and `MissingCapabilities`) and changes nothing.

**Denying them explicitly.** `+DeniedCapabilities=<Name>` for any of the four refuses the commands that need it with `PolicyViolation`, even when the same capability is also allowed (deny wins). `+DeniedCapabilities=RuntimeInspect` refuses all six runtime Mass commands, and `+DeniedCapabilities=EditorInspect` the three reading commands of the editor domain, along with every other command that requires them.

### Renamed capabilities in 2.0.0

2.0.0 renames 102 capabilities so that their names follow one pattern: the feature, then the object (left out when the feature itself is the object), then the verb. Runtime capabilities start with `Runtime`; `RuntimeInspect` and `RuntimeCapture` cover the runtime as a whole, so they carry no feature name. Only the names change: each old name maps to exactly one new name, and no default policy changes.

#### How the old names behave

The old names keep working as aliases. No date has been set for removing them.

- An old name still works in `AllowedCapabilities`, in `DeniedCapabilities` and in a role's `DeniedCapabilities`.
- If one line allows a capability and another denies it, the deny wins, whichever of the two names each line uses.
- A grant written with an old name takes effect only when the name leads to exactly one new name, as every name in the table below does. A deny applies to every name it is linked to.
- Responses, refusal messages and capability lists show only the new names.
- A deny that was in force when the editor started stays until a restart, as before.
- The `-uaip-reject-deprecated-aliases` launch flag does not apply to capability aliases. Rejecting an old name would silently drop the denies written with it.

#### Warnings in the log

At startup the editor logs each old name that your settings still use, for example:

```
Capability 'PIEControl' in DeniedCapabilities was renamed to 'RuntimePIEControl'. The old name still works; update the ini, together with any '-' line that removes it in another ini layer.
```

- For a role, the place reads `RoleDeniedCapabilities of role '<name>'`.
- If the same list also states the new name, the message is an ordinary log line rather than a warning.
- A name that no module has registered is reported as `... is not registered in any module; check for typos. It is either misspelled or the module providing it is not loaded.` For a deny line, the message also says that the line blocks nothing at the moment, and that you should not delete it. Misspelled names in a role are not detected.

`UAIP.Core.ReloadCapabilities` also warns about an allow and a deny that resolve to the same capability.

#### The `DeprecatedCapabilityNames` field

`QueryCapabilities` and `ReloadCapabilities` return `DeprecatedCapabilityNames`, a list of the old names that the settings still use, sorted by name. It is always present, and empty when there are none.

| Field | Meaning |
|---|---|
| `Name` | The name as it is written in the settings |
| `StatedIn` | Where it is written: any of `AllowedCapabilities`, `DeniedCapabilities`, `StartupDeniedCapabilities`, `RoleDeniedCapabilities` |
| `MigrationTarget` | The new name to write instead |
| `MigrationTargetAlsoStated` | Whether the new name is written as well |

`MigrationTarget` and `MigrationTargetAlsoStated` are left out when there is no single new name to move to. Do not delete such a line.

- `QueryCapabilities` reports what the current authorization check uses: the grants read last, the denies from startup and from reloads combined, and the role denies of the calling session only. It returns the field whether or not you pass `IncludeUnavailable`.
- `ReloadCapabilities` reports only the grants and denies it has just read, not roles. An old name whose new name no loaded module currently owns is listed in `UnknownCapabilities`; other old names are not.

#### Updating your ini

- Rename the lines in every ini layer at the same time. A `-` line in a higher layer cancels only a `+` line with the same spelling, so renaming one layer and not the other leaves the line in effect, and UAIP cannot detect the mismatch. The `DefaultUAIP.ini` inside the plugin has no `+` capability lines.
- If you may go back to 1.x, write both names. 1.x does not know the new names, so a deny written only with a new name does nothing there. For the nine DefaultAllow capabilities (old names `AssetMutate`, `EditorExecution`, `EditorLifecycle`, `EditorObservation`, `EditorUIAutomation`, `LiveCoding`, `PIEControl`, `RuntimeExecution`, `SandboxObserve`), that makes them usable although you denied them.

#### Old and new names

| Old name | New name | Default |
|---|---|---|
| `AIBehaviorProjectCodeExecution` | `RuntimeAIBehaviorProjectCodeExecute` | DefaultDenied |
| `AIPerceptionConfigDump` | `RuntimeAIPerceptionConfigRead` | DefaultDenied |
| `AnimInstanceVariableDump` | `RuntimeAnimInstanceVariableRead` | DefaultDenied |
| `AssetFolderRefactor` | `AssetFolderEdit` | DefaultDenied |
| `AssetMutate` | `AssetEdit` | DefaultAllow |
| `AssetValidation` | `AssetValidationExecute` | DefaultDenied |
| `AssetValidationFix` | `AssetValidationFixApply` | DefaultDenied |
| `BlackboardValueRead` | `RuntimeBlackboardValueRead` | DefaultDenied |
| `BlueprintReferencedGuidRegenerate` | `BlueprintReferencedGuidEdit` | DefaultDenied |
| `BlueprintUnrestrictedNodePlace` | `BlueprintUnrestrictedNodeEdit` | DefaultDenied |
| `BlueprintUnrestrictedVariableType` | `BlueprintUnrestrictedVariableTypeEdit` | DefaultDenied |
| `ChaosDestructionForceNotify` | `RuntimeChaosDestructionForcedNotifyControl` | DefaultDenied |
| `CommonUIProjectCodeExecution` | `RuntimeCommonUIProjectCodeExecute` | DefaultDenied |
| `ConfigSettingsReset` | `ConfigSettingsRevert` | DefaultDenied |
| `ContentBrowserNavigate` | `ContentBrowserControl` | DefaultDenied |
| `ControlRigDeprecatedClassVariableType` | `ControlRigDeprecatedClassVariableTypeEdit` | DefaultDenied |
| `ControlRigOffMenuVariableType` | `ControlRigOffMenuVariableTypeEdit` | DefaultDenied |
| `EditorActorEdit` | `ActorEdit` | DefaultDenied |
| `EditorDialogCrossSessionAnswer` | `EditorCrossSessionDialogControl` | DefaultDenied |
| `EditorExecCommand` | `EditorNamedCommandExecute` | DefaultDenied |
| `EditorExecution` | `EditorExecute` | DefaultAllow |
| `EditorExecutionUtilityBlueprintExecute` | `EditorUtilityBlueprintExecute` | DefaultDenied |
| `EditorForceCloseFloatingWindows` | `EditorForcedFloatingWindowControl` | DefaultDenied |
| `EditorKeyboardInput` | `EditorKeyboardInputInject` | DefaultDenied |
| `EditorLevelLoad` | `LevelLoad` | DefaultDenied |
| `EditorLifecycle` | `EditorLifecycleControl` | DefaultAllow |
| `EditorObservation` | `EditorWidgetInspect` | DefaultAllow |
| `EditorTabSpawn` | `EditorArbitraryTabControl` | DefaultDenied |
| `EditorUIAutomation` | `EditorUIAutomationControl` | DefaultAllow |
| `EditorUndoRedo` | `EditorUndoHistoryControl` | DefaultDenied |
| `FolderDelete` | `AssetFolderDelete` | DefaultDenied |
| `FoliageBulkDelete` | `FoliageBulkInstanceDelete` | DefaultDenied |
| `GameFeatureDeleteLinks` | `GameFeatureLinkedPluginDelete` | DefaultDenied |
| `GameFeatureDeleteNestedPlugin` | `GameFeatureNestedPluginDelete` | DefaultDenied |
| `GameFeatureDeleteOutsideGameFeatures` | `GameFeatureOutsidePluginDelete` | DefaultDenied |
| `GameFeatureDeleteUnscanned` | `GameFeatureUnscannedPluginDelete` | DefaultDenied |
| `GameplayCueMutation` | `GameplayCueEdit` | DefaultDenied |
| `GauntletExecution` | `RuntimeGauntletExecute` | DefaultDenied |
| `GauntletUnrestrictedArguments` | `RuntimeGauntletUnrestrictedArgumentExecute` | DefaultDenied |
| `GauntletUnsafeProjectPath` | `RuntimeGauntletUnsafeProjectPathExecute` | DefaultDenied |
| `GeometryCollectionFracture` | `GeometryCollectionTopologyEdit` | DefaultDenied |
| `InputProjectCodeExecution` | `RuntimeInputProjectCodeExecute` | DefaultDenied |
| `LiveCoding` | `LiveCodingExecute` | DefaultAllow |
| `LiveLinkClientControl` | `RuntimeLiveLinkClientControl` | DefaultDenied |
| `LiveLinkFrameInjection` | `RuntimeLiveLinkFrameInject` | DefaultDenied |
| `LiveLinkNetworkDiscovery` | `LiveLinkNetworkDiscoveryExecute` | DefaultDenied |
| `LiveLinkPresetAdd` | `LiveLinkPresetAdditiveApply` | DefaultDenied |
| `LiveLinkRecording` | `LiveLinkRecordingControl` | DefaultDenied |
| `LiveLinkSourceDelete` | `RuntimeLiveLinkSourceDelete` | DefaultDenied |
| `LiveLinkSourceInspectSensitive` | `LiveLinkSensitiveSourceRead` | DefaultDenied |
| `LiveLinkSyntheticSource` | `RuntimeLiveLinkSyntheticSourceEdit` | DefaultDenied |
| `LogVerbosityEdit` | `RuntimeLogVerbosityEdit` | DefaultDenied |
| `MassProjectCodeExecution` | `MassProjectCodeExecute` | DefaultDenied |
| `MaterialUnappliedEditorChangesApply` | `MaterialUnappliedEditorChangeApply` | DefaultDenied |
| `MetaHumanCloudRigging` | `MetaHumanCloudRigExecute` | DefaultDenied |
| `MetaHumanTextureSynthesis` | `MetaHumanTextureSynthesisExecute` | DefaultDenied |
| `NiagaraStackAutoFix` | `NiagaraStackFixApply` | DefaultDenied |
| `PCGNodeInspect` | `PCGNodeDataRead` | DefaultDenied |
| `PCGSplineDraw` | `PCGSplineCreate` | DefaultDenied |
| `PCGToolsetUnsafeNodeAdd` | `PCGToolsetUnsafeNodeEdit` | DefaultDenied |
| `PCGVolumeSpawn` | `PCGVolumeCreate` | DefaultDenied |
| `PIEControl` | `RuntimePIEControl` | DefaultAllow |
| `PhysicsBodyEdit` | `PhysicsAssetBodyEdit` | DefaultDenied |
| `PluginEnableToggle` | `PluginEnablementEdit` | DefaultDenied |
| `PoseSearchAssetEdit` | `MotionMatchingAssetEdit` | DefaultDenied |
| `PrimaryAssetRulesOverride` | `PrimaryAssetRuleOverrideEdit` | DefaultDenied |
| `PrimaryAssetTypeAdd` | `PrimaryAssetTypeRegistrationCreate` | DefaultDenied |
| `PrimaryAssetTypeRemove` | `PrimaryAssetTypeRegistrationDelete` | DefaultDenied |
| `ProjectConfigEdit` | `ConfigProjectFileEdit` | DefaultDenied |
| `PythonCommandExecution` | `PythonCommandExecute` | DefaultDenied |
| `PythonExtensionReload` | `PythonExtensionLoad` | DefaultDenied |
| `RedirectorFixup` | `AssetRedirectorEdit` | DefaultDenied |
| `RuntimeActorManipulation` | `RuntimeActorEdit` | DefaultDenied |
| `RuntimeCVarWrite` | `RuntimeCVarEdit` | DefaultDenied |
| `RuntimeExecCommand` | `RuntimeConsoleCommandExecute` | DefaultDenied |
| `RuntimeExecution` | `RuntimeAutomationTestExecute` | DefaultAllow |
| `RuntimeGASManipulation` | `RuntimeGASEdit` | DefaultDenied |
| `RuntimeInputInjection` | `RuntimeInputInject` | DefaultDenied |
| `RuntimeInsightsAnalyze` | `RuntimeInsightsTraceAnalysisRead` | DefaultDenied |
| `RuntimeInsightsAttachTraceFile` | `RuntimeInsightsTraceFileRead` | DefaultDenied |
| `RuntimeNavigationExtendedSearch` | `RuntimeNavigationExtendedSearchExecute` | DefaultDenied |
| `RuntimeNavigationRebuild` | `RuntimeNavigationBuild` | DefaultDenied |
| `RuntimeNetConnectionAddressRead` | `RuntimeNetworkConnectionAddressRead` | DefaultDenied |
| `RuntimeNiagaraMutation` | `RuntimeNiagaraEdit` | DefaultDenied |
| `RuntimeReplicatedPropertyValueRead` | `RuntimeNetworkReplicatedPropertyValueRead` | DefaultDenied |
| `RuntimeSaveGameUnvalidatedWrite` | `RuntimeSaveGameUnvalidatedEdit` | DefaultDenied |
| `RuntimeSaveGameWrite` | `RuntimeSaveGameEdit` | DefaultDenied |
| `RuntimeUIEditorReservedKeyInput` | `RuntimeUIEditorReservedKeyInject` | DefaultDenied |
| `RuntimeUIInputInjection` | `RuntimeUIInputInject` | DefaultDenied |
| `SandboxObserve` | `SandboxInspect` | DefaultAllow |
| `SandboxPersist` | `SandboxChangeSave` | DefaultDenied |
| `SandboxRevert` | `SandboxChangeRevert` | DefaultDenied |
| `ScenarioSensitiveValueToUndeclaredParam` | `ScenarioUndeclaredParamSensitiveValueInject` | DefaultDenied |
| `ScriptExecution` | `PythonScriptExecute` | DefaultDenied |
| `ShaderCompilation` | `ShaderBuild` | DefaultDenied |
| `StateTreeInstanceDataDump` | `RuntimeStateTreeInstanceDataRead` | DefaultDenied |
| `SubsonicEventAudition` | `SubsonicAuditionControl` | DefaultDenied |
| `SubsystemStateDump` | `RuntimeSubsystemStateRead` | DefaultDenied |
| `ViewportAnnotationCapture` | `EditorViewportAnnotationCapture` | DefaultDenied |
| `WorldConditionNodeEdit` | `WorldConditionsNodeEdit` | DefaultDenied |
| `WorldConditionPropertyReferenceEdit` | `WorldConditionsPropertyReferenceEdit` | DefaultDenied |
| `WorldConditionStructureEdit` | `WorldConditionsStructureEdit` | DefaultDenied |

---

## Enabling DefaultDenied capabilities

Edit `Config/DefaultUAIP.ini` in your project and add one `+AllowedCapabilities` line per capability:

```ini
[UAIP.SafetyPolicy]
+AllowedCapabilities=BlueprintEdit
+AllowedCapabilities=BlueprintVariableEdit
+AllowedCapabilities=BlueprintGraphEdit
+AllowedCapabilities=ActorEdit
```

After editing, either restart the editor or (if `AllowCapabilityReload=True` is set) call:

```
uaip_execute(CommandName="UAIP.Core.ReloadCapabilities")
```

Any registered capability can be named here, including one that no command declares in its
`RequiredCapabilities` because the write path asks for it only when the value in hand needs it —
`PropertyDefaultsOnlyEdit` and `PropertyStructuredEdit` are the two of those. Deleting a line takes the
capability away again on the next reload, so the add–use–delete cycle works for every name.

A capability named in `DeniedCapabilities` is refused with `PolicyViolation` by every command that requires it, including a check a handler makes on its own after dispatch (for example `CancelPendingInteraction`, the property-write commands, `AddLiveLinkPresetToClient`, `RunGauntletTest`, the SaveGame commands) — not with `CapabilityNotAvailable`, and not even when `AllowedCapabilities` also names it (deny wins). A denial added by `ReloadCapabilities` takes effect immediately; a denial that was already in force when the editor started stays in force even after the line is removed and the configuration reloaded — lifting it takes a restart.

`ReloadCapabilities` reports three arrays: `AddedCapabilities` and `RemovedCapabilities` for what the
reload actually changed, and **`UnknownCapabilities`** for names the ini states that are not registered
capabilities at all. A misspelled name lands in the third array rather than silently doing nothing, which
is what tells a typo apart from a name that was already in the state the ini asks for.

---

## SafetyPolicy settings

In addition to capability gates, `FSafetyPolicy` provides process-wide coarse switches. All default to `False`.

```ini
[UAIP.SafetyPolicy]
ReadOnly=False
DisableSave=False
AllowLogDump=False
AllowContextMenuMutation=False
AllowKeyboardInput=False
AllowKeyboardModifierInput=False
AllowPasswordFieldWrite=False
AllowRuntimePasswordFieldWrite=False
AllowPasswordFieldRead=False
AllowRuntimePasswordFieldRead=False
AllowSecretValueRead=False
AllowUndeterminedReferencesInCopies=False
AllowToolsetErrorText=False
AllowSecretValuesInFingerprints=False
AllowInputModeBypass=False
DisablePIEStart=False
AllowCheatCVarWrite=False
AllowExternalTraceAnalysis=False
AllowDisclosingTraceAttachment=False
AllowUserInteractionPrompt=False
AllowProjectNetDriverNetModeQuery=False

; Directory externally captured .utrace files may be analysed from.
; Has no default; AllowExternalTraceAnalysis alone opens nothing.
; ExternalTraceDirectory=D:/TraceDrop

; Directories outside the defaults that commands taking a file path may use.
; One absolute directory per line. See "Directories a command may read, write or run".
; +AdditionalReadDirectories=D:/Shared/Assets
; +AdditionalWriteDirectories=D:/Shared/Exports
; +AdditionalPythonScriptDirectories=D:/Shared/Scripts

; Lift DefaultDenied capabilities:
; +AllowedCapabilities=BlueprintEdit

; Remove DefaultAllow capabilities from sessions:
; +DeniedCapabilities=EditorUIAutomationControl

; Block specific commands by fully-qualified name:
; +DeniedCommands=UAIP.Editor.Level.PlaceActorInLevel

; Run a tool whose input UAIP cannot check (see "Tools whose input UAIP cannot check"):
; +AllowedUncheckedTextToolsetTools=<Toolset>/<Tool>

; Enable runtime capability reload without editor restart:
; AllowCapabilityReload=True
```

| Key | Default | Effect |
|---|---|---|
| `ReadOnly` | `False` | Reject mutating commands. The two editor lifecycle commands are the one exception — see below |
| `DisableSave` | `False` | Reject disk-writing commands, including those that delete, move or rename files. Capabilities do not lift it. See [DisableSave and the commands that write to disk](#disablesave-and-the-commands-that-delete-move-or-rename) |
| `AllowLogDump` | `False` | Allow `DumpOutputLog` / `DumpMessageLog` and `GetLogEntries` (`UAIP.Editor.Engine.Log.GetLogEntries` and `Toolset.Editor.Toolset.Logs.GetLogEntries`). `QueryCapabilities` reports it as `OperationalConstraints.IsLogDumpAllowed` Also decides whether the WebSocket log stream may be subscribed to (`SubscribeOutputLog`; a refused request gets a `PolicyViolation` response and no log line is ever sent) and whether `GetLastCrashReport` returns the log tail. `+DeniedCommands=...DumpOutputLog` does **not** stop the WebSocket stream; only this flag does |
| `AllowContextMenuMutation` | `False` | Allow `InvokeContextMenuAction` |
| `AllowKeyboardInput` | `False` | Allow `PressKey` (also requires `EditorKeyboardInputInject` capability) |
| `AllowKeyboardModifierInput` | `False` | Allow Ctrl/Alt/Shift modifier keys inside `PressKey` |
| `AllowPasswordFieldWrite` | `False` | Allow `FillForm` to write into password fields Applies to the Toolset `InputText` / `FillForm` as well. While it is `False`, they also refuse a target whose password state cannot be determined (a stale ref, a ref that is not a text field, a wrong-typed argument). The Toolset `PressKey` takes no widget reference, so this flag cannot be checked there |
| `AllowRuntimePasswordFieldWrite` | `False` | Allow `TypeGameViewportText` to type into password fields of a running game's UI, and into fields whose password state cannot be determined (also requires `RuntimeUIInputInject`). Independent of `AllowPasswordFieldWrite`. CLI flag: `-uaip-policy-allow-runtime-password-field-write=True` |
| `AllowPasswordFieldRead` | `False` | Allow `SnapshotUI` to return the plain value of password fields of the editor's UI, and of fields whose password state cannot be determined (also requires `EditorWidgetPasswordTextRead`). Independent of `AllowRuntimePasswordFieldRead`. Read at startup, not reloadable. CLI flag: `-uaip-policy-allow-password-field-read=True` |
| `AllowRuntimePasswordFieldRead` | `False` | Allow `DumpGameViewportWidgetTexts` to return the plain value of password fields of a running game's UI, and of fields whose password state cannot be determined (also requires `RuntimeWidgetTextRead` and `RuntimeWidgetPasswordTextRead`). Independent of `AllowPasswordFieldRead`. Read at startup, not reloadable. CLI flag: `-uaip-policy-allow-runtime-password-field-read=True` |
| `AllowSecretValueRead` | `False` | Allow the commands that accept `IncludeSecretValues` to return a secret setting's plain value (also requires `SecretValueRead`). Read at startup, not reloadable. CLI flag: `-uaip-policy-allow-secret-value-read=True`. See [Reading secret values in plain text](#reading-secret-values-in-plain-text) |
| `AllowUndeterminedReferencesInCopies` | `False` | Set to `True` in `[UAIP.SafetyPolicy]` in `DefaultUAIP.ini` only if you accept copies containing soft references whose types cannot be determined. Applies only to references already in the source. Restart the editor after changing it. Enabling it logs a startup warning. |
| `AllowToolsetErrorText` | `False` | Let the Toolset write bridges that may be released return the engine's own failure text instead of a fixed sentence. Read at startup, not reloadable. **Set in the ini** (no dedicated CLI flag, no console variable; see the note under this table). Turning it on can put a new secret value in a failure response — see [Toolset failure text](#toolset-failure-text) |
| `AllowSecretValuesInFingerprints` | `False` | Put the values of secret properties into the Subsonic action fingerprints (`ActionFingerprint` / `ActionsFingerprint`), but only for a session that also holds `SecretValueRead`. Read at startup, not reloadable. **Set in the ini** (no dedicated CLI flag, no console variable; see the note under this table). Independent of `AllowSecretValueRead`. Turning it on lets a session with `SecretValueRead` work out a secret value from a fingerprint — see [Subsonic fingerprints and secret values](#subsonic-fingerprints-and-secret-values) |
| `AllowInputModeBypass` | `False` | Allow `BypassInputMode=true` in Inject commands |
| `DisablePIEStart` | `False` | Reject PIE startup Applies to the Toolset `Toolset.Editor.Toolset.PIE.StartPIE` too, with the same wording as `StartPIE`; the refusal comes first even when PIE could not start anyway |
| `AllowCheatCVarWrite` | `False` | Allow `SetConsoleVariable` / `ResetConsoleVariable` to write `ECVF_Cheat`-flagged CVars (also requires `RuntimeCVarEdit`) |
| `AllowExternalTraceAnalysis` | `False` | Allow `AnalyzeTrace` to read a `.utrace` captured outside UAIP. **Grants nothing on its own** — `ExternalTraceDirectory` must be set as well |
| `ExternalTraceDirectory` | unset | Root directory an externally captured `.utrace` must live under. Set in the ini (no dedicated CLI flag; see the note under this table), and deliberately has no default |
| `AdditionalReadDirectories` | empty | Extra directories that commands reading a file by path (MetaHuman `.dna`, Groom source, FBX import) may read from. One `+` entry per line. Ini only, read at startup — see [Directories a command may read, write or run](#directories-a-command-may-read-write-or-run) |
| `AdditionalWriteDirectories` | empty | Extra directories that commands writing a file by path (FBX export) may write to. Independent of `AdditionalReadDirectories`. Ini only, read at startup |
| `AdditionalPythonScriptDirectories` | empty | Extra directories that `RunEditorPythonScript` may run a `ScriptPath` from. Independent of the other two. Ini only, read at startup |
| `AllowDisclosingTraceAttachment` | `False` | Allow `StopTrace` to hand a captured `.utrace` over as an artifact when its channels could have recorded **host paths, screen content or network addresses**. The analysis sections sanitise, mask or reduce those to metadata; the raw file does not, which is why handing it over is a separate decision. Disclosure of **log text** is governed by `AllowLogDump` instead, and an unclassified channel is refused whatever both are set to. Also requires the `RuntimeInsightsTraceFileRead` capability. In the editor both this and `AllowLogDump` are normally needed, because the engine enables the log and screenshot channels by itself |
| `AllowUserInteractionPrompt` | `False` | Allow a pending interaction (a command that hands off to a human in the editor instead of finishing on its own, e.g. `DrawPCGSpline`) to start at all. Rejected with `PolicyViolation` before it ever reserves a resource or changes anything in the editor. A separate axis from the interactive command's own DefaultDenied capability (e.g. `PCGSplineCreate`): the capability states *what* may be touched, this flag states that taking over the human's viewport and input focus is allowed in the first place. Independently of this flag, starting one is also refused when nothing registered can currently show the human a prompt — see the `UAIP.Editor.PCG` section of the [Commands Reference](commands.md) |
| `AllowProjectNetDriverNetModeQuery` | `False` | Let the Runtime commands ask the engine for a play world's net mode (and whether it is paused) the ordinary way, which reaches the net driver's overridable server check. By default UAIP works out the net mode from the engine's own, non-overridable state instead, so that a project net driver's code never runs inside a read-only command; the answer is the same unless the project's net driver changes what being a server means. Turn it on only for such a driver. While it is on, read-only Runtime commands run that project code, even under `ReadOnly` and while the game loop is held, and the editor or game logs a warning once when it loads. CLI flag: `-uaip-policy-allow-project-net-driver-net-mode-query=True`. Takes effect after a restart; not reported in `QueryCapabilities`' `OperationalConstraints` |
| `AllowedCapabilities` | empty | DefaultDenied capabilities to grant (one `+` entry per line) |
| `DeniedCapabilities` | empty | Remove DefaultAllow capabilities from all sessions |
| `DeniedCommands` | empty | Block commands by fully-qualified name. Either the old or the new name of a renamed command blocks both ([details](#renamed-commands-in-deniedcommands-and-starvedtickallowlist)). Blocked commands are hidden from the default `ListCommands` response and counted in `HiddenReasons.DeniedCommand`; pass `IncludeUnavailable=true` to list them explicitly (`Available: false`, `UnavailableReason: "DeniedCommand"`), or use `DescribeCommand`, which always shows them Naming `DumpOutputLog` here does not stop the WebSocket log stream; use `AllowLogDump` |
| `AllowCapabilityReload` | `False` | Enable `UAIP.Core.ReloadCapabilities` for hot-reload of capability settings. If you also allow `FabUnisolatedAssetCreate`, an installed item can rewrite the capability settings and the next reload applies them: check the diff before reloading (see [Installing with the official Fab tool](#installing-with-the-official-fab-tool)) |

**Keys without a CLI flag.** `AllowUndeterminedReferencesInCopies`, `AllowToolsetErrorText`, `AllowSecretValuesInFingerprints`, `AllowedCapabilities`, `DeniedCapabilities`, `DeniedCommands`, `AllowCapabilityReload`, `AllowedArtifactDirectory`, `ExternalTraceDirectory`, `AdditionalReadDirectories`, `AdditionalWriteDirectories` and `AdditionalPythonScriptDirectories` have no `-uaip-policy-*` flag, so nothing a client sends at run time can change them. Whoever starts the editor can still set any of them with the engine's own `-ini:` argument in a non-Shipping build, for example `-ini:UAIP:[UAIP.SafetyPolicy]:+AllowedCapabilities=GameFeatureCreate`. The MCP Bridge refuses `-ini:UAIP:` in the launch arguments an agent supplies (`EditorExtraArgs`), so an agent cannot use it to widen its own permissions, unless the bridge was started with `allow_reload_uaip_ini_override` set to `true` (see [MCP Bridge → Configuration](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/configuration.md#settings-read-only-when-the-bridge-starts)).

### Directories a command may read, write or run

Commands that accept a file or directory path operate only within a fixed set of allowed directories. Paths outside them are refused with `NotAllowed`; the error message names the default directory and, where available, the setting that expands it, and never echoes the supplied path.

| Operation | Allowed by default | Setting that adds more |
|---|---|---|
| Reads a file: MetaHuman `DnaFilePath`, Groom `SourceFilePath`, `ImportFBXToRig` `ImportFilePath` | Under the project directory | `AdditionalReadDirectories` |
| Writes a file: `ExportFBXFromRig` `ExportFilePath` | Under the project's `Saved` directory | `AdditionalWriteDirectories` |
| Runs a script file: `RunEditorPythonScript` `ScriptPath` | Under the project's `Content` directory | `AdditionalPythonScriptDirectories` |

The three settings are independent: a directory opened for reading cannot be written to, and scripts in it cannot be run. Add a separate entry to each setting that you need.

**How to write an entry**

- One absolute directory per line, each with a `+` in front, under `[UAIP.SafetyPolicy]` in `DefaultUAIP.ini`:

  ```ini
  [UAIP.SafetyPolicy]
  +AdditionalReadDirectories=D:/Shared/Assets
  +AdditionalWriteDirectories=D:/Shared/Exports
  +AdditionalPythonScriptDirectories=D:/Shared/Scripts
  ```

- Use a single `/` between path segments. Do not end the value with `\`: the ini reader joins a line ending in `\` with the next line.
- **Do not write `//` inside a value.** The ini reader treats everything from `//` to the end of the line as a comment. `D:/Data//Private` is therefore read as `D:/Data`, opening the whole of `D:/Data`. No warning is logged, because only the truncated value reaches UAIP.
- An entry that is not a plain absolute directory is ignored at startup with a warning in the editor log, while the remaining entries stay in force. The warning reports the setting name and entry index, never the value itself. Ignored entries include: a drive root such as `D:/`, a network path (`\\server\...`), a relative path, a placeholder form such as `<ProjectDir>/...`, a path starting with `\\?\`, an empty value, and any value containing `..`, a reserved device name such as `NUL`, a colon other than after the drive letter, a character disallowed in Windows file names, an invisible character, or a segment ending in a dot or space.
- The directory does not have to exist at startup. A drive connected later works without a restart. A mapped network drive letter (`Z:/...`) is accepted.

**When it takes effect.** The settings are read when the editor starts. After changing them, restart the editor; `ReloadCapabilities` does not apply them. They are not available as `-uaip-policy-*` flags, and nothing a client sends can change them.

**Links.** For writes and for `ScriptPath`, the real target of a link must also lie inside an allowed directory. Reads are checked against the path as written.

### Toolset failure text

When a Toolset write bridge fails, the engine's own failure text can quote the values that were sent to it, including the new value of a secret setting. By default UAIP therefore does not pass that text on: the failure message is the fixed sentence `Toolset.<Tool> failed.`

`AllowToolsetErrorText=True` under `[UAIP.SafetyPolicy]` lifts that, and the cost is on you: **a failure response can then contain the new value of a secret.** The trade-off is that you see why the engine refused the write (which property, which constraint) instead of only that it failed. Leave it off unless you need that.

- **What it covers.** Only the Toolset versions of the write commands that may be released — the PCG, Niagara, ControlRig `SetPinValue` and ConfigSettings `SetSectionProperties` bridges — and `SnapshotUI`. A bridge that reads values from the editor keeps the fixed sentence even with the key on, because its failure text can quote a value it read rather than one you sent.
- **What is still removed.** The values the call sent are masked out of the text (`***`). A text is still withheld when the call sent a number, because a number cannot be masked reliably out of a sentence.
- **How to set it.** In `Config/DefaultUAIP.ini` only; there is no `-uaip-policy-*` flag and no console variable, because it widens what a failure response may disclose. It is read at startup and `ReloadCapabilities` does not re-read it, so restart the editor.
- **How to check it.** `QueryCapabilities` reports the setting as `OperationalConstraints.IsToolsetErrorTextAllowed`.

### Subsonic fingerprints and secret values

The fingerprints of the Subsonic commands (`ActionFingerprint` / `ActionsFingerprint`, used for optimistic concurrency) are computed **without the values of secret properties**, so someone who can only read cannot work out a secret by trying candidate values and comparing fingerprints. The cost is that a change to only a secret value does not change the fingerprint; the command reference lists what else is affected, and the fingerprint version is 2 (a fingerprint taken before that is refused with `Conflict`; read again).

`AllowSecretValuesInFingerprints=True` under `[UAIP.SafetyPolicy]` brings the secret values back into the fingerprint (the way it was computed before), and the cost is on you: **a session that can read can then recover a secret value from a fingerprint.**

- **Two keys.** The secret values go into the fingerprint only in a session where **both** hold: the operator set `AllowSecretValuesInFingerprints=True` and restarted the editor, **and** the session holds `SecretValueRead`. With either one missing, the fingerprint is the default one. A fingerprint taken with both is therefore different from one taken with only one of them for an action that holds a secret; sending one in the other kind of session is refused with `Conflict` (read again).
- **Independent of `AllowSecretValueRead`.** This setting is not the one that lets a read return plain values. With `AllowSecretValueRead=False` and this setting on, a session holding `SecretValueRead` still gets the secret values into its fingerprints, and no `IncludeSecretValues` argument is needed. Turning this on does not make any command return a plain value, but it makes a plain value derivable from a fingerprint, so treat it as being as sensitive as `AllowSecretValueRead`.
- **What stays on disk.** A read result that a session with both saved as an artifact holds fingerprints that depend on the secret values. The artifact keeps the values as `***`, but not that dependence: a session that can read the file can use the fingerprints to check candidate values.
- **A warning at startup.** When the setting is on, the log says so and says that a session holding `SecretValueRead` can get the secret values out of a fingerprint.
- **How to set it.** In `Config/DefaultUAIP.ini` only; there is no `-uaip-policy-*` flag and no console variable. It is read at startup and `ReloadCapabilities` does not re-read it, so restart the editor.
- **How to check it.** `QueryCapabilities` reports the setting as `OperationalConstraints.IsSecretValueInFingerprintAllowed` (the key is singular; the setting is `AllowSecretValuesInFingerprints`).
- **Where it matters.** It also decides whether `RemoveSubsonicParameter` lists an event in `AffectedEvents` when only a secret value changed (it is listed when both keys are in place), and it brings back the check for a stale Modifier `Index` in an action whose `Modifiers` array is declared secret.

### Renamed commands in `DeniedCommands` and `StarvedTickAllowList`

A renamed command can be called by its old name and its new name (see [Old command names and parameter keys](commands.md#old-command-names-and-parameter-keys)). In `DeniedCommands`, writing either name blocks both ways of calling it, so an existing entry keeps working and needs no rewrite. When the entry that matched differs from the name that was called, the refusal also shows the name from the ini. `StarvedTickAllowList` works the same way: either name allows both.

One consequence to check: an environment that listed only an old CVar name (`UAIP.Runtime.World.GetConsoleVariable` or `SearchConsoleVariables`) in `DeniedCommands` now also refuses `UAIP.Runtime.Engine.CVar.GetConsoleVariable` or `SearchConsoleVariables`. The two names are the same command, so remove the entry if only the new name should stay allowed.

### The order of checks, and the flags a command declares

Each command declares the safety flags it needs, and UAIP evaluates them before the command runs. Calls are evaluated in the following order, and the first failing check determines the response:

1. The command exists, the session is valid, and the command is not in `DeniedCommands`.
2. The capabilities the call needs: those every call needs, plus those added by its arguments (see the table in [Commands Reference](commands.md#requirements-that-depend-on-the-arguments)).
3. `ReadOnly`, for commands that write.
4. The safety flags the command declares (such as `DisableSave`, `AllowLogDump`, or `AllowKeyboardInput`), plus those added by its arguments. A refusal returns `PolicyViolation` with the standard message for that flag, naming the ini key to adjust.
5. Whether the command can run in this environment (`Available`).
6. Argument combinations the command always refuses, when it declares that it can do so.
7. Refusals while a dialog is waiting or while a play session is running.
8. Argument schema validation (`InvalidParams`).
9. [String table references (`LOCTABLE`) in the parameters](commands.md#string-table-references-loctable-in-parameters) (`NotAllowed`, `TooManyRequests` or `InvalidParams`).

A policy prohibition therefore returns `PolicyViolation` even when the arguments are malformed or the editor is in a play session. If an argument that determines requirements is itself malformed (for example, `SaveAll` given as a string), the call returns `InvalidParams` — but only after the checks that apply to every call have passed.

**Which commands are hidden.** Under default settings, `ListCommands` omits commands whose declared safety flag is not satisfied and counts them in `HiddenCount` under `HiddenReasons.HandlerUnavailable` (`HiddenReasons.ReadOnlyPolicy` when the blocking flag is `ReadOnly`). This covers `GetLogEntries`, `DumpMessageLog`, `DumpOutputLog`, `DumpRuntimeLog`, `AddTraceBookmark`, and `BeginTraceRegion` (`AllowLogDump`); `PressKey` (`AllowKeyboardInput`); `DrawPCGSpline` (`AllowUserInteractionPrompt`); and `InvokeContextMenuAction` (`AllowContextMenuMutation`). `ReloadCapabilities` was already hidden. Passing `IncludeUnavailable=true` returns them with `Available: false`. Calling one by name is refused as before. A flag that only some calls need does not hide the command.

**Queued calls.** A queued call is checked up to step 5 when submitted. Step 6 is evaluated just before execution, at which point capabilities and editor state are checked again. Step 9 is also evaluated only then. Safety flags are fixed at startup and are not re-evaluated.

**Toolset bridges.** Legacy Toolset bridge commands (`Toolset.*`) retain their previous conditions, order, and wording. Step 9 applies to them as well.

<a id="disablesave-and-the-commands-that-delete-move-or-rename"></a>

### DisableSave and the commands that write to disk

`DisableSave` stops UAIP commands from writing the project's files on disk. A refused command returns `PolicyViolation` and changes nothing. The message is "Disk write operations are disabled by SafetyPolicy. Remove DisableSave=True under [UAIP.SafetyPolicy], or start the editor without -uaip-policy-disable-save; it is read at startup." Granting a capability does not lift the refusal. The setting is read at startup, so restart the editor after changing it.

It is a policy for UAIP's named commands, not a replacement for operating system permissions. If nothing at all must be written, use file permissions or a read-only copy of the project.

**Refused whatever the arguments are.** The table below lists commands of this kind. Dry-run calls are refused too. For these commands the check comes before the PIE check and the editor-state checks.

| Group | Commands |
|---|---|
| Saving | `SaveAsset`, `SaveAllPackages`, `SaveSettings`, `ResetSettingsToDefaults`, `SetProjectSetting` |
| Deleting, moving, renaming, folders (the engine saves or removes files while doing these) | `DeleteAsset`, `DeleteFolder`, `ForceDeleteFolder`, `RenameAsset`, `MoveAsset`, `MoveFolder`, `FixAssetRedirectors`, `FixUpRedirectorsInFolder`, `DeleteInputAction`, `DeleteMappingContext`, `DeleteDataLayerAsset`, `DeleteHLODs` |
| Gameplay Tags and settings files | `AddGameplayTag`, `RemoveGameplayTag`, `RenameGameplayTag`, `AddRestrictedGameplayTag`, `AddCueTag`, `RemoveCueTag`, `AddPrimaryAssetType`, `RemovePrimaryAssetType` |
| Plugins and sandbox | `CreateGameFeaturePlugin`, `DeleteGameFeaturePlugin`, `SetPluginEnabled`, `UpdatePluginDescriptor`, `AddPluginDependency`, `RemovePluginDependency`, `CommitSandboxChanges` (UE 5.8 and later) |
| Creating something that is saved at once | `CreateWidgetBlueprint`, `CreatePhysicsAsset`, `ConstructNiagaraBPWrapperFromSystem`, `ConstructNiagaraBPWrapperFromComponent` |
| Groom | `CreateGroomBinding`, `CreateGeometryCacheGroomBinding`, `BakeGroomRBFDeformation`, `GenerateGroomFollicleMaskTexture`, `GenerateGroomStrandsTextures` |
| Running arbitrary processing, even if it would only read | `RunEditorPythonScript`, `ExecuteConsoleCommand`, `RunNamedEditorCommand`, `RunEditorUtilityBlueprint`, `ReloadPythonCommands`, and every command your project defines in Python |
| ChaosCloth | `CreateClothingAsset`, `ConvertClothingAssetCommonToChaosClothAsset`, `CreateLegacyClothingAsset` |
| MetaHuman | `CreateMetaHumanCharacter`, `BuildMetaHuman`, `CommitFaceState`, `CommitPosedStateAsAPose`, `RequestAutoRigging`, `RequestTextureSources`, `SetBodyShape`, `SetBodyConstraints`, `SetSkinTone`, `SetSkinSettings`, `SetEyeColor`, `SetEyeSettings`, `SetMakeupSettings`, `SetHeadModelSettings`, `SetFaceEvaluationSettings` |
| Fab | `StartSignIn`, `InstallFreeListing`, `InstallListing`, `InstallPlugin` |
| Other | `ApplyValidationFix`, `StartTrace`, `CopySaveGameSlot`, `DeleteSaveGame`, `RestoreSaveGame`, `WriteSaveGame` |

**Bridge and official tool names.** The same operations are refused under their Toolset bridge names and official tool names, before the Toolset is called. Tools that have no UAIP command of the same name are among them.

- Bridge names include `Toolset.ConfigSettings.SaveSection`, `SetSectionProperties`, `ResetSectionToDefaults`; `Toolset.Plugin.SetPluginEnabled`, `UpdatePluginDescriptor`, `AddPluginDependency`, `RemovePluginDependency`; `Toolset.Editor.GameFeatures.CreateGameFeaturePlugin`; `Toolset.Editor.ChaosClothAsset.CreateClothingAsset`, `ConvertClothingAssetCommonToChaosClothAsset`; `Toolset.Editor.MetaHuman.Create`, `SetBodyShape`, `SetEyeColor`, `SetSkinTone`; `Toolset.Editor.GameplayTags.AddTag`, `RemoveTag`, `RenameTag`; `Toolset.Editor.GAS.AddCueTag`, `RemoveCueTag`; `Toolset.Editor.Niagara.ConstructNiagaraBPWrapperFromSystem`, `ConstructNiagaraBPWrapperFromComponent`; `Toolset.Editor.Physics.CreateFromMesh`; `Toolset.Editor.UMG.CreateWidgetBlueprint`; `Toolset.Editor.SequencerControlRig.ExportFBXFromRig`
- [Official tools](commands.md#official-toolsets-by-name) include `FabSignIn`, `InstallFabListing`, `AddTag`, `RemoveTag`, `RenameTag`, `AddCueTag`, `RemoveCueTag`, the two Niagara wrapper tools, `CreateFromMesh` and `CreateWidgetBlueprint`. Official tools that save config sections or MetaHuman settings, run console commands, cheats or Python, write or download files, change plugins or game features, export FBX from Control Rig or create tests are refused too

**Refused only in some situations.** The table below lists commands of this kind.

| Command | Refused when | What to do |
|---|---|---|
| `LoadMap` | No play session is running | Use `OpenLevel` to open a level in the editor |
| `RestartEditor`, `ShutdownEditor` | `SaveAll: true` is passed | Omit `SaveAll` (nothing is saved) |

**The answer can depend on the name used.** For example:

| Operation | UAIP command | Bridge | Official tool | Why |
|---|---|---|---|---|
| Creating a PCG graph | Runs (`CreatePCGGraph`) | Runs | Refused | None of them saves. The official tool name is under a stricter restriction |

In addition, setting config section properties is refused under the bridge and official tool names, and enabling Live Coding (UE 5.9) under the official tool name, while the UAIP commands for them are not affected.

**Save what you want to keep first.** UAIP's edits stay in the editor unsaved. A person's "Save All" writes them to disk. Neither `ShutdownEditor` nor `RestartEditor` saves while `DisableSave=True`, and `ShutdownEditor` discards unsaved changes without asking. Before restarting the editor to change the setting, have a person save anything you want to keep.

UAIP's own artifacts (screenshots, JSON and so on) and logs are written even when `DisableSave=True`.

**Writes that `DisableSave` does not stop include the following:**

- Writes that happen further down from UI operations (such as pressing buttons) and from the test commands `RunAutomationTest`, `RunAutomationSpec`, `RunFunctionalTest`, `RunRuntimeAutomationTest` and `RunGauntletTest`
- Per-user editor settings that are saved along the way, and Live Coding build outputs
- Saves that a settings class performs itself when its properties are changed with the generic property commands
- Writes made by the Python command loading at editor startup
- Saves inside official tool implementations that have not been found yet. These are engine code and cannot all be checked

### ReadOnly and the editor lifecycle commands

What `ReadOnly` protects is **project data** — assets, levels, config files. Two commands are exempt from it and stay callable while `ReadOnly=True`: `UAIP.Editor.Workspace.ShutdownEditor` and `UAIP.Editor.Workspace.RestartEditor`. `ListCommands` and `DescribeCommand` report them as `Available: true` in that mode, matching what a dispatch actually does.

They are exempt because neither writes anything `ReadOnly` exists to protect; what they change is the lifetime of the editor process itself. Refusing them costs something that has nothing to do with safety: an editor launched with `ReadOnly=True` holds the policy in memory, so editing the ini back does not reach the running process, and with both lifecycle commands refused there is no supported way left to shut that editor down or restart it through UAIP at all.

The exemption removes the `ReadOnly` gate and nothing else:

- Both commands still require the `EditorLifecycleControl` capability, so `+DeniedCapabilities=EditorLifecycleControl` still takes them away from every session.
- `+DeniedCommands=UAIP.Editor.Workspace.ShutdownEditor` still blocks either of them by name. That is the switch to reach for when you want them gone but want the rest of `ReadOnly` left as it is.
- Their optional `SaveAll` is governed by `DisableSave`, not by `ReadOnly`, so `DisableSave=True` still stops them from writing packages to disk.

Every other mutating command is rejected under `ReadOnly` exactly as before. A handler has to declare the exemption for itself, it defaults to off, and no command other than these two declares it.

---

## UnavailableDetail — the eight reasons behind a HandlerUnavailable refusal

A command can report itself unavailable for reasons `CapabilityNotAvailable` and `PolicyViolation` above don't cover: an engine version mismatch, a build configuration gap, a missing piece of runtime infrastructure, a compiled-out optional plugin, or a forwarding target that never existed on any engine version. All of these surface through the same `ICommandHandler::IsAvailable() == false` path and the same `UnavailableReason: "HandlerUnavailable"` — which by itself only says a handler refused, not why. `UnavailableDetail` narrows that down to one of eight values, visible from `uaip_describe_command` regardless of whether the command is currently available. It is **not** part of `uaip_list_commands`'s `HiddenReasons` object, which stays at the five fixed `UnavailableReason` keys (`DeniedCommand` / `MissingCapability` / `RoleRestricted` / `ReadOnlyPolicy` / `HandlerUnavailable`) — call `uaip_describe_command` by name to see the detail behind a specific `HandlerUnavailable` entry, or pass `IncludeUnavailable: true` to `uaip_list_commands`, whose hidden rows now carry the same per-command `UnavailableDetail` string (never `UnavailableDetailMessage`, which stays a `describe_command`-only field so list responses stay bounded). When a handler reports one of the seven non-`Unspecified` values below, a matching `UnavailableDetailMessage` string is usually present alongside it — the handler's own free-text elaboration; quote it back to the user rather than re-deriving your own wording.

| `UnavailableDetail` | Meaning | What resolves it |
|---|---|---|
| `Unspecified` | No detail beyond `HandlerUnavailable` itself — the default for a handler that predates this field, and also what every handler reports once `Available` is `true` again | — |
| `EngineVersion` | The command needs an engine version other than the one currently running (an API only introduced in, or only surviving up to, a specific release) | Raising or lowering the engine version |
| `BuildConfiguration` | The command needs a build configuration this process was not built with (e.g. Developer Tools, an Editor target) | Rebuilding with the required configuration |
| `ExecutionEnvironment` | The command needs infrastructure this execution environment does not provide (e.g. a render hardware interface, an interactive session, a modular-feature client an optional runtime plugin registers) | Running under a different execution environment |
| `OptionalPluginDisabled` | An optional plugin the command depends on cannot be used. On any command other than a generic one, this binary has no compiled-in support for the plugin at all — it was absent from the engine this UAIP build was compiled against. On a generic command ([Official Toolsets by name](commands.md#official-toolsets-by-name)), the plugin the tool requires is disabled or not installed; `UnavailableDetailMessage` is `Required plugin is disabled: <PluginName>.` | Any other command: **enabling the plugin and restarting fixes nothing here.** On an editor build, the fix is a UAIP build for an engine version that includes the plugin (for a source build: add the plugin to that engine and rebuild). On a packaged game, enable the plugin in the `.uproject` and package again. A Shipping game includes only the integrations the `.uproject` enables: use a Development package to test, or place UAIP in the project's `Plugins` folder and enable the plugin there. If UAIP is installed in the engine (for example from Fab) and the game is not Shipping, the integration is missing because the engine that UAIP was built against did not have the plugin; move UAIP into the project's `Plugins` folder so it is compiled with the project. A plugin that is merely *disabled*, not absent, never produces this value — that shows up as `CommandNotFound` (with a hint) or, for a Toolset bridge, `ExecutionEnvironment` instead — see [Capability reference](#capability-reference) above and `UAIP.Core.ListIntegrations`. Generic command: enable the plugin named in the message (install it first if it is not installed), then restart the editor |
| `EngineApiNotExported` | The command depends on an engine-side API that is never exported to a plugin, on any supported engine version | Nothing an engine-version change or a plugin toggle fixes — look for a different code path (e.g. a Toolset bridge command reaching the same effect through editor scripting) |
| `DelegationTargetMissing` | The function the command forwards to on a Toolset is not there to call. On a Toolset bridge command, no supported engine version declares it, so the call could never reach an implementation. On a generic command ([Official Toolsets by name](commands.md#official-toolsets-by-name)), the tool is in the definition table but is not registered in the running editor; the cause is not distinguished (for example, optional engine content that is not installed) | Bridge command: nothing here either — the plugin owning that surface may already be enabled; use a native command covering the same operation, where one exists. Generic command: check that the optional content and plugins the tool needs are installed and enabled, then restart the editor |
| `SafetyPolicyDisabled` | Nothing about the environment or the build is missing: the command is gated behind a deny-by-default SafetyPolicy flag that is off in this process | Setting that flag in `Config/DefaultUAIP.ini` and restarting — the `ErrorMessage` names the flag. Where `AllowCapabilityReload=True`, `UAIP.Core.ReloadCapabilities` applies the edit without a restart |

`EngineVersion` / `BuildConfiguration` / `ExecutionEnvironment` / `OptionalPluginDisabled` all name something a human can change. `EngineApiNotExported` does not, and neither does `DelegationTargetMissing` on a Toolset bridge command — no ini flag, capability grant, engine version, or plugin toggle changes either of them; the only way forward is a different code path. On a generic command, installing or enabling what the tool needs can resolve `DelegationTargetMissing`. `SafetyPolicyDisabled` is the odd one out: it is the one value that *is* an ini question, and the only one an `AllowedCapabilities` / `DeniedCapabilities`-style edit to `Config/DefaultUAIP.ini` resolves. **With that one exception, no `UnavailableDetail` value is fixed by an `AllowedCapabilities` / `DeniedCapabilities` edit** — unlike `CapabilityNotAvailable` and `PolicyViolation` above, `UnavailableDetail` is otherwise never a capability question.

Calling a command by name while it is `Available: false` fails, and **which error code comes back depends on the detail**. The six values that name something about the environment or the build — `EngineVersion` / `BuildConfiguration` / `ExecutionEnvironment` / `OptionalPluginDisabled` / `EngineApiNotExported` / `DelegationTargetMissing` — fail with `AbilityUnavailable` (HTTP 501, "this cannot be done here"). `SafetyPolicyDisabled` and `Unspecified` fail with `PolicyViolation` (HTTP 403), because those are the two cases where flipping a setting really is the answer. `ErrorMessage` restates the same information either way: `"Command '<name>' is not available (<UnavailableDetail>): <UnavailableDetailMessage>"` — or, when `UnavailableDetail` is `Unspecified`, the older generic sentence `"... is not available in the current SafetyPolicy configuration."`.

Three concrete examples, all from [Commands Reference](commands.md#unavailabledetail--the-eight-reasons-behind-a-handlerunavailable-refusal): all 14 `UAIP.Runtime.LiveLink.*` commands report `ExecutionEnvironment` when no `ILiveLinkClient` is registered as a modular feature in this process; `UAIP.Editor.AnimSequence.SelectAnimNotify` reports `EngineVersion` on UE 5.7 (it is UE 5.8+ only); and `UAIP.Core.ReloadCapabilities` reports `SafetyPolicyDisabled`, naming the ini key to set, while `AllowCapabilityReload` is left at its default `False`.

---

## Diagnosing errors

| ErrorCode | Diagnosis | Action |
|---|---|---|
| `CapabilityNotAvailable` | Process lacks the capability | Read the name from `ErrorMessage`; add it to `AllowedCapabilities` in the ini and restart (or call `ReloadCapabilities`) |
| `CapabilityNotAvailable` with a role name in `ErrorMessage` | The session's role denies this capability (Layer 1.5) | Nothing to enable — perform the operation from a session bound to a different role, or ask the operator to change the role's `DeniedCapabilities` and restart |
| `PolicyViolation: ... denied by SafetyPolicy` | SafetyPolicy ini flag is blocking | Set the corresponding flag to `True` in `[UAIP.SafetyPolicy]` and restart |
| `PolicyViolation: Capability '<name>' is denied by SafetyPolicy` (or `Capability is denied by SafetyPolicy: <name>`) | The capability is listed in `DeniedCapabilities` (deny wins over any grant, and over a role) | Remove the line from `DeniedCapabilities` in `[UAIP.SafetyPolicy]` and restart — a role change or an `AllowedCapabilities` line does not lift it |
| `PolicyViolation: Scenario execution is not enabled` | Scenario route opt-in missing | Add `"enable_scenario": true` to `config.json` |
| `PolicyViolation: Command is denied` | Command is in `DeniedCommands` | Remove it from `DeniedCommands` in the ini |
| `PolicyViolation: ... is not available (<UnavailableDetail>): ...` | A `HandlerUnavailable` refusal narrowed by `UnavailableDetail` (see above) | Depends on the detail: `EngineVersion` / `BuildConfiguration` / `ExecutionEnvironment` / `OptionalPluginDisabled` name something you can change; `EngineApiNotExported` does not, nor does `DelegationTargetMissing` on a Toolset bridge command — look for a different code path. For `DelegationTargetMissing` on a generic command, check the optional content and plugins the tool needs |
| `CommandNotFound` for a 🧩 command | Optional plugin not enabled, absent from this engine version, or (state `CompiledOut`) not built into this binary because the build did not find it enabled or the engine version is too old | Read the `ErrorMessage` — it names the integration, its state and the exact remedy. Usually: enable the plugin and restart the editor. If the plugin isn't in this engine at all, no toggle fixes it. `UAIP.Core.ListIntegrations` shows every integration's state at once |

---

## Other ini sections

`[UAIP.SafetyPolicy]` is the only section covered in full on this page; `[UAIP.SaveGame]` is described with the capabilities it belongs to, under [Runtime SaveGame slots](#runtime-savegame-slots). The other ini sections (`[UAIP.Session]`, `[UAIP.ArtifactGC]`, `[UAIP.CommandNotification]`, `[UAIP.PythonExtension]`), along with every `-uaip-*` CLI launch flag and the MCP Bridge `config.json`, are documented in [Configuration](config.md).
