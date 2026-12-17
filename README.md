![UE Version](https://img.shields.io/badge/Unreal%20Engine-5.7%20%2F%205.8%20%2F%205.9-0e1128?logo=unrealengine&logoColor=white)
[![License: Fab Standard License (Fab EULA)](https://img.shields.io/badge/License-Fab%20Standard%20License%20%28Fab%20EULA%29-blue)](https://www.fab.com/eula)
[![X (formerly Twitter) Follow](https://img.shields.io/twitter/follow/Naotsun_UE?style=social)](https://twitter.com/Naotsun_UE)

**[日本語](docs/ja/overview.md)**

> [!TIP]
> **Want to see what's coming next?** Unreleased changes in progress toward the next Fab release are listed in the **[Unreleased section of the Changelog](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-Document/blob/next/docs/en/changelog.md#unreleased)** (`next` branch).

<p align="center">
  <img src="images/hero-banner.png" alt="Unreal AI Integration Platform" width="100%">
</p>

![UAIP highlights](images/highlights.gif)

<p align="center">
  <a href="https://youtu.be/o-33jgYLF0A">
    <img src="https://markdown-videos-api.jorgenkh.no/youtube/o-33jgYLF0A" alt="Watch the launch trailer on YouTube" width="100%">
  </a>
</p>

# UnrealAIIntegrationPlatform

<!--ts-->
   * [Description](#Description)
   * [Requirement](#Requirement)
   * [Installation](#Installation)
   * [Setup](#Setup)
   * [Documentation](#Documentation)
   * [License](#License)
   * [Author](#Author)
   * [Changelog](#Changelog)
<!--te-->

## Description

**UnrealAIIntegrationPlatform (UAIP)** is an Unreal Engine plugin that lets AI agents **drive, observe, execute, and verify** the UE Editor and Runtime over a structured API.

AI tools such as Claude Code, Codex CLI, Cursor, Windsurf, and GitHub Copilot can connect via the **Model Context Protocol (MCP)** and issue semantic commands — no coordinate clicks, no brittle UI scripting.

Key capabilities:
- **Editor control** — open/save assets, edit Blueprints, manipulate actors, run Automation Tests, drive the Sequencer, and much more through 1,300+ UAIP commands (plus 420+ [Toolset](docs/en/glossary.md#toolset--toolset-bridge) bridges to the official UE 5.8 Toolset, 1,700+ total). On UE 5.9, 159 of the `Toolset.*` commands are not available; see [the list](docs/en/ue59-unavailable-bridges.md)
- **Visual & structural observation** — capture screenshots of any editor tab or viewport, dump JSON state of the world, Slate widget tree, editor state, and so on, returned as [Artifacts](docs/en/glossary.md#artifact)
- **Runtime / [PIE](docs/en/glossary.md#pie-play-in-editor) control** — start/stop PIE, spawn actors, inject input, run Gauntlet tests, assert actor properties
- **Runtime observation & diagnosis** — while the game runs, see what AI characters perceive, which Behavior Tree and StateTree nodes they run, navigation paths, animation state, network replication, Mass entities, Chaos destruction, live subsystems and the game viewport's UI, and set up or restore SaveGame slots so a test starts from a known save
- **[Scenario](docs/en/glossary.md#scenario) execution** — submit an ordered list of commands as one request with abort-on-failure, retry, and per-step timeouts
- **Multi-transport** — reachable over [MCP](docs/en/glossary.md#mcp-model-context-protocol), HTTP, WebSocket, or CLI from within the same process
- **Safety & capability policy** — per-[session](docs/en/glossary.md#session) [Capability](docs/en/glossary.md#capability) gates and process-wide [SafetyPolicy](docs/en/glossary.md#safetypolicy) switches

https://github.com/user-attachments/assets/1e4f4ab9-8cf1-4a0a-ba69-bee81b322a31

### Architecture

```mermaid
flowchart LR
    AI["AI Client<br/>Claude Code / Codex / Cursor / Windsurf / Copilot"]
    Bridge["MCP Bridge<br/>(thin_proxy.py)"]
    Editor["UE Editor<br/>UAIP Plugin"]
    Artifacts[("Artifacts<br/>PNG / JSON / Log / Report")]

    AI <-->|MCP| Bridge
    Bridge <-->|HTTP /mcp| Editor
    Editor -->|writes| Artifacts
    Artifacts -.->|/uaip/artifacts/*| Bridge
```

The MCP Bridge translates AI client tool calls into HTTP requests against the editor. Capture / dump commands write their results as artifacts that the bridge can stream back to the AI client by id. For HTTP API, WebSocket, and CLI alternatives, see [Connection Methods](docs/en/connections.md).

## Requirement

Target version : UE 5.7 / 5.8 / 5.9  
Target platform : Windows  
Python : 3.10 or newer (required for the MCP Bridge)

## Installation

UAIP ships in two forms: a free **Demo** build and the **Pro** version on Fab.

### Demo (free, from GitHub Releases)

A feature-limited binary build that already covers MCP connection, observation, PIE control, scenario execution, UI automation, and assertions — enough to integrate an AI agent into your review and testing workflow. The full command list and limitations are documented in the [Demo Version Guide](docs/en/demo.md).

1. Download `UAIP-Demo-UE<version>-Win64.zip` from this repository's [Releases](../../releases)
2. Extract the zip into your UE project as `Plugins/UnrealAIIntegrationPlatform/`
3. Open the project and confirm **UnrealAIIntegrationPlatform** is enabled under **Edit > Plugins**

### Pro — available now on Fab

The full version (every transport, full Editor / Runtime editing, no watermark) is **[available on Fab](https://www.fab.com/listings/0eedf909-00ac-4d95-b109-8fda51800fff)**, distributed as a Fab Code Plugin (source included). Install from Fab and place the plugin under the same `Plugins/UnrealAIIntegrationPlatform/` path.

## Setup

The MCP Bridge is a thin Python proxy that connects your AI client to the UE Editor. It is distributed **separately from the plugin** as `UAIP-MCPBridge-<version>.zip` in [its own repository](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge) (UE-version-agnostic).

1. Download [MCP Bridge (Python) 1.3.1](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases/tag/MCPBridge-v1.3.1) (`UAIP-MCPBridge-1.3.1.zip`) and extract it **outside** the project's or engine's `Plugins` folder (for example into `Downloads`). To update later, extract the new zip outside again and run its installer; running the installer already deployed in `Plugins` is only a repair (1.3.0 and later)
2. Run the installer from the extracted folder — `install/install.ps1` (Windows; or `install/install.cmd` if PowerShell execution policy is restricted) — and answer the interactive prompts for your `.uproject` or engine path. The installer deploys the bridge to `<UAIP-parent>/UAIPMCPBridge/` (sibling to the UAIP plugin), creates a Python venv, and prints an MCP client registration snippet
3. Paste the printed snippet into your AI client's MCP config file
4. Ask the AI: **"Run a UAIP HealthCheck"** to verify

For a 5-minute walkthrough see [Quickstart](docs/en/quickstart.md); for per-client setup and everything else about the bridge see [its documentation](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/README.md). Full installer details are in `install/SETUP.md` inside the bridge zip.

> **Want to try the next bridge early?** A release candidate of the new MCP Bridge — a single executable, no Python — is available in [the same repository](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge#readme). It works with UAIP 1.3.0 and later, and you can install it next to the Python bridge and switch back at any time. The official version starts with UAIP 2.0.0; until then, the Python bridge described above is the recommended one.

## Documentation

| Document | Description |
|---|---|
| [Quickstart](docs/en/quickstart.md) | 5-minute path from install to first command |
| [Connection Methods](docs/en/connections.md) | All transports: an overview of the MCP Bridge + HTTP / WebSocket / CLI (Pro) |
| [MCP Bridge](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/README.md) | Installation, usage, configuration and changelog of the bridge (its own repository) |
| &nbsp;&nbsp;↳ [Claude Code](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/claude-code.md) / [Codex CLI](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/codex.md) / [Claude Desktop](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/claude-desktop.md) / [Cursor](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/cursor.md) / [Windsurf](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/windsurf.md) / [Copilot](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/en/python/clients/copilot.md) | Per-client config JSON and verification |
| [Claude Code Plugin](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-AgentPlugins/blob/main/docs/en/claude-code-plugin.md) | MCP-free alternative for Claude Code: `/uaip:*` skills that talk the HTTP API directly |
| [Result View](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-AgentPlugins/blob/main/docs/en/uaip-result-view.md) | Claude Code Mod that draws UAIP MCP tool calls in the transcript as readable summaries |
| [Use Cases](docs/en/use-cases.md) | Who uses UAIP for what — testing, review, audits, pair programming |
| [Examples / Cookbook](docs/en/cookbook.md) | Recipes — PIE smoke, AI review, asset audit, BP edit, UI automation |
| [Commands Reference](docs/en/commands.md) | All 1,700+ commands organized by domain |
| [API Reference](docs/en/api.md) | Full per-command schemas as JSON — for tooling, codegen, validation |
| [Scenario Execution](docs/en/scenario.md) | Multi-step ordered command batches |
| [Artifacts](docs/en/artifacts.md) | Screenshots, JSON dumps, logs — how to read them |
| [Safety & Capabilities](docs/en/safety.md) | SafetyPolicy and Capability configuration reference |
| [Configuration](docs/en/config.md) | ini sections (Session / ArtifactGC / CommandNotification), CLI launch flags |
| [Security](docs/en/security.md) | Threat model, auth, recommended hardening profiles |
| [Architecture](docs/en/architecture.md) | Layers, dispatch sequence, capability decision flow |
| [Demo Version Guide](docs/en/demo.md) | Demo command list, limitations, and installation |
| [FAQ](docs/en/faq.md) | Common questions on demo/Pro, capabilities, workflows, CI |
| [Troubleshooting](docs/en/troubleshooting.md) | Error code reference and common failure modes |
| [Glossary](docs/en/glossary.md) | Definitions of Capability, Artifact, Scenario, Toolset, etc. |
| [Changes coming in 2.0.0](docs/en/upcoming-2.0.md) | What changes for existing calls and settings in 2.0.0, and how to prepare |
| [Roadmap](docs/en/roadmap.md) | Planned features and future direction |
| [Changelog](docs/en/changelog.md) | Versioning policy and per-release change history |

## License

The demo binary available in this repository's [Releases](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-Document/releases?q=Demo) (under `Demo-v<X.Y.Z>` tags) is provided under the terms of `EULA.txt` included in the release archive.  
The full product distributed on Fab is provided under the [Fab Standard License (Fab EULA)](https://www.fab.com/eula).  
The **MCP Bridge** (`UAIP-MCPBridge-<version>.zip`, distributed via the [Releases](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases) of its own repository under `MCPBridge-v<X.Y.Z>` tags) is provided under the [MIT License](https://opensource.org/licenses/MIT) — the full license text ships inside the archive as `LICENSE`.  
Unless explicitly stated otherwise, all documentation content in this repository is © 2026 Naotsun. All rights reserved.

## Author

[Naotsun](https://twitter.com/Naotsun_UE)

## Changelog

**Current version**: 1.3.1 (released 2026-12-17) — Pro is now [available on Fab](https://www.fab.com/listings/0eedf909-00ac-4d95-b109-8fda51800fff). See [Changelog](docs/en/changelog.md) for the full history and versioning policy.
