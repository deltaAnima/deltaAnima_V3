[Overview](../README.md) | [Edge gateway](edge-gateway.md) | [Orchestrator](orchestrator.md) | [Fuli memory](fuli-memory.md) | [Unity client](unity-client.md) | **Game MCP server**

# LorAI MCP

> **Based on [hongyue0721/lorAI-mcp](https://github.com/hongyue0721/lorAI-mcp)** by [hongyue0721](https://github.com/hongyue0721), released under the MIT License. The game mod, the MCP server and the tools are the original author's work. The deltaAnima fork adds HTTP transports so that an agent on another machine can use the server. See [Changes in the fork](#changes-in-the-fork).

**Stack:** Python 3.11+, FastMCP, C# (.NET Framework 4.7.2), BaseMod

An MCP server and in-game mod that let AI agents play *Library of Ruina*. Agents can read the game state, fight battles, choose emotion cards and navigate the interface.

## Architecture

The [orchestrator](orchestrator.md)'s background agent uses this server as a set of asynchronous tools. The server also works on its own with any MCP client.

The highlighted nodes are the component described here. Dashed nodes are external services.

```mermaid
flowchart LR
    UNITY["Unity client<br/>deltaanima-unity"]
    EDGE["Edge gateway<br/>deltaanima-edgeserver"]
    ORCH["Orchestrator + Layer 2 agent<br/>deltaanima-v3_main"]
    FULI["Memory and emotion<br/>deltaanima-fuli_mcp"]
    LOR["Game MCP server<br/>lorAI-mcp"]
    GAME["Library of Ruina<br/>LorAIHost mod"]
    STT["STT server"]
    TTS["TTS server"]
    LLM["LLM server<br/>OpenAI-compatible"]
    BOT["Discord bot"]
    MODELS["Embedding, rerank,<br/>compaction, VAD models"]

    UNITY <-->|"WebSocket: JSON + PCM16"| EDGE
    EDGE -->|"HTTP POST audio"| STT
    EDGE <-->|"WebSocket: JSON"| ORCH
    EDGE <-->|"WebSocket: JSON + PCM16"| TTS
    BOT -->|"HTTP / SSE"| ORCH
    ORCH -->|"/v1/chat/completions"| LLM
    ORCH -->|"/character/*, /v1/*, /mcp"| FULI
    ORCH -.->|"async MCP tools"| LOR
    LOR -->|"HTTP :17127"| GAME
    FULI --> MODELS

    classDef external stroke-dasharray:5 5
    classDef current fill:#f59e0b,stroke:#92400e,stroke-width:3px,color:#111
    class STT,TTS,LLM,BOT,MODELS external
    class LOR,GAME current
```

It has two parts:

| Part | Language | Role |
|---|---|---|
| `LorAIHost/` | C# (.NET Framework 4.7.2) | Mod that runs in the game and serves state and actions over HTTP on `localhost:17127` |
| `lor_mcp/` | Python | MCP server that turns the mod's HTTP API into tools |

## Design highlights

- **One source of truth for legal actions.** The mod decides which actions are possible in the current game state. State responses, `GET /actions/available` and the check before each action all use the same rules.
- **Structured errors.** Unknown actions return 400 and currently invalid ones return 409 with a reason code. The MCP server passes both on, so an agent can correct itself.
- **Safe access to the game.** State reads and actions are queued and run on the game's main thread.
- **Two levels of tools.** Guided tools cover whole steps, such as playing a round. The generic `act` tool reaches every action of the mod.
- **Testable without the game.** The availability rules have no game dependencies and are covered by an offline test project.

### Changes in the fork

- Added `--transport`, `--host` and `--port`. The default is still stdio.
- Raised the minimum versions to FastMCP 4.2 and Python 3.11.

## Configuration

### Command line

`lor-mcp`:

| Option | Default | Description |
|---|---|---|
| `--transport` | `stdio` | `stdio`, `streamable-http` or `sse` |
| `--host` | `127.0.0.1` | Bind address for HTTP transports |
| `--port` | `17128` | Port for HTTP transports |

With `streamable-http`, the endpoint path is `/mcp`. The deltaAnima stack uses this transport on port `17129`.

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `LOR_API_BASE_URL` | `http://localhost:17127` | Address of the in-game mod |
| `LOR_PROXY_FALLBACK_URL` | `http://localhost:17128` | Fallback proxy, used when the mod does not answer |
| `LOR_MCP_TOOL_PROFILE` | `guided` | `guided` loads all tools. Any other value loads only the base tools |
| `LOR_GAME_DATA_DIR` | a Steam library path | Game data directory for the fallback proxy |

### Ports

| Port | Used by |
|---|---|
| `17127` | In-game mod |
| `17128` | Fallback proxy, and the default for `lor-mcp` HTTP transports. Choose another port for one of them if you run both |
| `17129` | `lor-mcp` when used with the deltaAnima orchestrator |

The fallback proxy (`python -m lor_mcp.proxy_server`) reads JSON files written by the `RuntimeStateExport` and `StaticDataExport` mods. Neither is part of the fork.

## MCP tools

**Base tools**

| Tool | Purpose |
|---|---|
| `health_check` | Check the connection to the game |
| `get_available_actions` | List the actions that are legal right now |
| `get_state_layer` | Read one state layer: `navigation`, `progression`, `floors`, `inventory`, `availablestages` or `battle` |
| `get_static_data_list` | List the exported data files |
| `get_game_data_item`, `get_game_data_items` | Look up cards, books, enemies, passives and more |
| `act` | Run any action of the mod |
| `get_action_status` | Check deferred actions |

**Guided tools**

| Tool | Purpose |
|---|---|
| `get_game_state` | Read the full game state |
| `get_battle_units` | Read all units in the battle |
| `get_emotion_candidates` | List the emotion cards on offer |
| `get_stage_info` | Read the state of one stage |
| `start_game`, `navigate` | Leave the title screen, open a screen |
| `start_battle` | Prepare and start a stage |
| `play_round` | Play one round automatically |
| `select_emotion_card` | Choose an emotion card by index |
| `battle_loop` | Play a whole battle automatically |
| `skip_story`, `click_battle_result`, `close_battle_scene` | Continue after a story scene or battle |
| `list_methods`, `call_method`, `kill_all_enemy` | Debugging and cheats |

### Use with the deltaAnima orchestrator

The orchestrator allows its agent only these tools from this server: `health_check`, `get_state_layer`, `get_battle_units`, `get_emotion_candidates`, `get_game_data_items`, `play_round` and `select_emotion_card`. Only its configured owners can use them.

It also uses `start_next_wave`, which is not part of `lorAI-mcp`. The orchestrator project provides this tool, and it is registered on the server separately.

## Mod HTTP API

Base URL: `http://localhost:17127`

| Endpoint | Purpose |
|---|---|
| `GET /health` | Mod status |
| `GET /state`, `GET /state/{layer}` | Game state |
| `GET /actions/available` | Actions that are currently legal, with reason codes for the others |
| `GET /static`, `GET /static/{name}` | Exported static data |
| `GET /action-status` | Deferred actions |
| `POST /action` | Run an action |

The static data comes from the separate `StaticDataExport` mod. The [upstream repository](https://github.com/hongyue0721/lorAI-mcp) has more detailed documentation in Chinese.

## Code organization

```text
lor_mcp/
  server.py          Entry point, command line, base tools
  tools.py           Guided tools
  setup.py           Client registration
  proxy_server.py    File-based fallback proxy
  config.py          Environment variables
LorAIHost/           In-game C# mod
LorAIHost.Tests/     Offline tests for the action rules
docs/                Original documentation (Chinese)
```

## Testing

The rules that decide which actions are legal have no game dependencies. An offline test project checks them without starting the game.

## Security and limitations

- **No authentication.** The HTTP transports accept every client. The tools include cheats and `call_method`, which can call arbitrary game methods. Keep the default bind address `127.0.0.1` and use a secured tunnel for remote access.
- **The game must be running** with the mod loaded. Otherwise the tools return an error.

## License and credits

`lorAI-mcp` is released under the MIT License, Copyright (c) 2026 hongyue0721. Original project: [hongyue0721/lorAI-mcp](https://github.com/hongyue0721/lorAI-mcp).

This is an unofficial fan project and is not affiliated with the developer of *Library of Ruina*.

## Related documents

| Document | Covers |
|---|---|
| [Project overview](../README.md) | Demos, latency, system architecture |
| [Edge gateway](edge-gateway.md) | WebSocket routing and speech-to-text |
| [Orchestrator](orchestrator.md) | Turn pipeline, prompts, tools, background agent |
| [Fuli memory](fuli-memory.md) | Long-term memory, emotion engine, MCP server |
| [Unity client](unity-client.md) | Real-time avatar client |
