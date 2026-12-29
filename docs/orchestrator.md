[Overview](../README.md) | [Edge gateway](edge-gateway.md) | **Orchestrator** | [Fuli memory](fuli-memory.md) | [Unity client](unity-client.md) | [Game MCP server](lor-mcp.md)

# deltaAnima Orchestrator

The conversation engine behind an AI persona. It turns voice and text from Unity and Discord into replies that remember, react emotionally and can use tools.

**Stack:** Python 3.11+, FastAPI, asyncio, Redis, MCP, any OpenAI-compatible LLM server (developed with SGLang)

The orchestrator is a FastAPI process. For each message it gathers memory and mood from Fuli, builds the prompt, streams the answer from an OpenAI-compatible LLM server, and sends the result to the right frontend. Longer tasks run on a separate background agent (Layer 2), so they never delay a reply.

## Architecture

The highlighted node is the component described here. Dashed nodes are external services.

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
    class ORCH current
```

### One turn

```mermaid
flowchart TB
    IN["Message from the edge or Discord"] --> SEQ["Turn sequencer<br/>one turn per scope and per user"]
    SEQ --> GATE["P2: hard gate"]
    GATE -->|"blocked"| REF["Refusal, nothing stored"]
    GATE --> MEM["P2: gather memory and mood"]
    MEM --> PROMPT["P2: assemble prompt"]
    PROMPT --> LLM["Stream from the LLM<br/>outside the queue"]
    LLM --> DLP["Mask secrets and private addresses"]
    DLP --> OUT["Deliver the reply"]
    OUT --> TTS["P1: tts_request<br/>Unity only"]
    OUT --> SAVE["P3: save the turn"]
    LLM -.->|"ask_agent"| L2["Layer 2 worker<br/>MCP tools"]
    L2 -.->|"result"| FOLLOW["Inbox and follow-up turn"]
```

## Design highlights

**Scheduling**

- **One priority queue for shared GPU work.** Speech dispatch (P1), memory gathering (P2) and saves (P3) run through one worker, because they load the same GPU node. LLM calls run outside the queue with their own concurrency limit.
- **Ordered turns.** Turns are serialized per conversation and per user. A conflicting turn waits outside the queue, so it cannot block the worker.
- **Reply first.** The answer is delivered before its speech request and memory save are queued.

**Prompts and memory**

- **Cache-friendly prompts.** Stable parts come first: persona, then summary, then recent turns. Time, mood and recalled memories go only into the last message, so the LLM server can reuse its prefix cache.
- **Two-tier window.** Recent turns are append-only in Redis. When the window passes a watermark, the oldest block is summarized in the background and swapped in with one atomic script.
- **Switchable memory backend.** `legacy`, `shadow` and `v1` modes allow a gradual move to Fuli's v1 API, scope by scope.

**Background agent (Layer 2)**

- **Never on the reply path.** The persona's `ask_agent` tool returns at once. The task then runs in its own worker with MCP tools.
- **Results come back by themselves.** Unity receives a pushed follow-up. The Discord bot can follow the task over SSE and request one.

**Safety**

- **Deterministic input gate.** Regex rules catch infrastructure probing, prompt extraction and critical-harm requests before anything else runs. Self-harm messages get a fixed response with no model call.
- **Output masking.** Credentials are masked for everyone. Private IPv4 addresses and configured terms are masked for non-owners. Masking also works on streamed text.
- **Tool permissions checked twice.** Forbidden tools are not shown to the model, and permissions are checked again right before each call. Unknown requests get the restricted profile.
- **Mood-based boundaries.** The persona becomes guarded or refuses errands depending on the mood that Fuli reports.

**Operations**

- **Control Tower.** A built-in dashboard at `/ui` shows latency, memory windows and live events. It has no build step, and most of its polling runs only while a browser is connected.
- **Self-healing edge link.** After a dropped connection, the client reconnects with capped exponential backoff.

### Optional features

These ship switched off:

| Feature | Setting | Shipped value |
|---|---|---|
| v1 memory for selected scopes | `memory.backend`, `memory.v1_scope_allowlist` | `shadow`, `[]` |
| Filtered and time-limited long-term recall | `memory.cold_recall.enabled` | `false` |
| Sentence-by-sentence speech | `tts_streaming_chunks` | `false` |
| User dossiers in DM prompts | `sleep.inject_dossier` | `false` |
| Automatic dossier consolidation when idle | `sleep.auto_enabled` | `false` |
| Library of Ruina autoplay | `autoplay.mode` | `"off"` |

## Configuration

### Command line

| Option | Description |
|---|---|
| `--tui` | Run with the terminal dashboard |
| `-v`, `--verbose` | Start the dashboard with debug output. Only valid with `--tui` |

### Environment variables

These can also be set in a `.env` file.

| Variable | Default | Description |
|---|---|---|
| `ORCHESTRATOR_CONFIG` | `config.yaml` | Path of the config file |
| `EDGE_SERVER_URL` | `edge.url` | Overrides the edge gateway URL |
| `ORCH_REDIS_URL` | `memory.redis.url` | Overrides the Redis URL, for example to add a password. It must include a database number |
| `BOUNDARY_OWNER_IDS` | `boundary.owner_ids` | Comma-separated Discord user IDs of the owners |
| `SGLANG_API_KEY` | unset | Bearer key for the Layer 2 and sleep model servers. It is not sent with persona LLM calls |

### Main settings

All settings live in `config.yaml`. The main sections are:

| Section | Purpose | Shipped value |
|---|---|---|
| `server` | Listen address | `0.0.0.0:13552` |
| `pipeline` | Queue workers, parallel LLM calls | `1`, `4` |
| `memory` | Backend, Redis, window watermarks, recall | `shadow` |
| `vl_model` | Persona LLM profiles | `sglang_qwen4` |
| `layer2` | Background agent, tool profiles, access control | enabled |
| `mcp_servers` | MCP servers and the tools allowed from each | `homelab`, `fuli`, `LibraryOfRuina` |
| `sleep` | Dossier consolidation | enabled, manual runs only |
| `boundary`, `hard_gate`, `dlp` | Safety rules and owners | see file |
| `autoplay` | Library of Ruina play | `"off"` |
| `ui` | Control Tower access | enabled |

Persona text and tool descriptions are in `Persona/Config/`, and the agent's are in `Agent/Config/`.

### Addresses and access

| Key | Value |
|---|---|
| `edge.url` | `ws://<EDGE_HOST>:4524` |
| `servers.Fuli_server_ip` | `<FULI_HOST>:9091` |
| `vl_model.profiles.<name>` | `address`, `port` and `alias` of a persona LLM. `vl_model.active` selects the profile |
| `layer2.model`, `sleep.model` | Same fields. A blank `address` switches the feature off |
| `mcp_servers` | `http://<HOST>:<PORT>/mcp` for each server |
| `boundary.owner_ids`, `boundary.unity_owner_id` | Discord user IDs of the owners |
| `layer2.access_control.dev_user_ids` | Discord user IDs that get the full tool profile |
| `unity.linked_user_ids` | Discord user IDs that Unity may continue a conversation as |
| `ui.allowed_cidrs`, `ui.allowed_hosts` | Networks and host names that may open the dashboard |

## Interfaces

### Edge gateway (WebSocket)

The orchestrator connects as a client and registers the role `orchestrator`.

| Direction | Type | Payload |
|---|---|---|
| in | `user_input`, `stt_result` | `text`, `user_name` (required), `request_id`, `discord_user_id`, `platform`, `platform_user_id`, `scope_id`, `image_base64` |
| out | `inference_result` | `request_id`, `status`, `output_text`, `error`, `memory`, and `followup_of` on pushed messages |
| out | `tts_request` | `request_id`, `text`, `speaker`, plus `seq` and `is_final` when `tts_streaming_chunks` is on |

A `discord_user_id` listed in `unity.linked_user_ids` makes Unity continue that user's Discord DM, with the same memory and mood. Any other ID is rejected.

### Identity and scope

Every turn carries two keys. They decide whose memories are used and where the conversation takes place.

| Source | `user_key` (who) | `scope_key` (where) |
|---|---|---|
| Unity | `unity:<id>` | `unity:<scope_id>` |
| Unity, linked to a Discord user | `discord:<user_id>` | `discord:dm:<user_id>` |
| Discord server | `discord:<user_id>` | `discord:<guild_id>:<channel_id>` |
| Discord DM | `discord:<user_id>` | `discord:dm:<user_id>` |

The scope also selects the conversation window and the mood. Memories from a DM are never visible in another scope.

### HTTP

| Endpoint | Purpose | Access |
|---|---|---|
| `POST /discord/chat` | One turn, answered as JSON | none |
| `POST /discord/chat/stream` | One turn as server-sent events | none |
| `POST /discord/l2_followup/stream` | Have the persona report a finished background task | none |
| `GET /l2/jobs/{job_id}/stream` | Progress of a background task | none |
| `GET /unity/history` | Recent DM turns of a linked user | UI gate |
| `POST /boundary` | Switch safety features | owner ID |
| `POST /autoplay` | Switch autoplay | owner ID |
| `POST /sleep/run`, `GET /sleep/status` | Dossier consolidation | owner ID |
| `GET /dossier/{user_id}`, `POST /dossier/{user_id}/rollback` | Read or roll back a dossier | owner ID |
| `POST /character/prompt/reload`, `/character/emotion/reload`, `/tools/reload` | Reload YAML files | none |
| `GET /health` | Status and queue size | none |
| `GET /ui` | Control Tower | UI gate |

"Owner ID" means the caller names an ID from `boundary.owner_ids`. This is a check, not authentication. "UI gate" means the client address and `Host` header must be allowed by the `ui` settings.

Request body for `POST /discord/chat/stream`:

```json
{"user_id": "<DISCORD_USER_ID>", "user_name": "Alex", "message_content": "Hello!", "is_dm": true}
```

Stream events are `stage`, `tool_start`, `tool_end`, `text_delta` and `text_reset`, followed by exactly one `done` or `error`. The follow-up stream can also end with `skipped`. On `text_reset`, discard the text shown so far.

A user can force or disable reasoning by writing `/think` or `/no_think` in a message.

### Outgoing connections

| Service | Interface |
|---|---|
| LLM servers | `GET /v1/models`, `POST /v1/chat/completions` |
| Fuli | `/character/*` or `/v1/*`, depending on the memory backend, and `/mcp` for the agent |
| MCP servers | Streamable HTTP |

### Tools

| Caller | Tools |
|---|---|
| Persona | `deep_think`, `ask_agent`, `game_autoplay` (offered only with `autoplay.mode: "play"`) |
| Layer 2 agent | `remember_fact`, `current_time`, and the allowed MCP tools |

### Library of Ruina integration

The orchestrator reaches the [game MCP server](lor-mcp.md) at port `17129`, path `/mcp`. The background agent can use an allowlisted set of its tools, and the optional autoplay loop calls them directly.

Autoplay acts only when the game waits for input. It plays the round, lets a model choose the emotion card and then reads the game state again to check that the action worked. A message from the owner pauses it. If it gets stuck, it switches itself off and the persona says why.

Starting the next wave needs the `start_next_wave` tool. It belongs to the orchestrator (`game_pc/next_wave.py`) and is registered separately on the game's MCP server. Without it, the persona asks the user to start the wave.

## Code organization

```text
server.py, edge_client.py    FastAPI app, wiring, edge connection
orchestrator.py, core/       Turn pipeline, ordering, safety gates, progress events
prompt/, Persona/            Prompt assembly, persona configuration
llm/, Tools/                 LLM client, streaming, persona tools
memory/                      Fuli clients, conversation window, compaction, recall
layer2/, Agent/              Background worker, inbox, MCP client, agent tools
sleep/                       User dossiers and idle-time consolidation
autoplay/, game_pc/          Library of Ruina play and its game-side helper
control_tower/, tui.py       Web and terminal dashboards
tests/                       Offline test suite
```

## Testing

The default test suite runs offline, with fakes for Fuli and Redis. Golden files pin the external message formats, so an accidental protocol change fails a test. A separate live suite sends requests to the configured LLM server.

## Security and limitations

- **The API has no authentication.** User IDs are taken from the request as given. Keep port 13552 reachable only by the Discord bot and trusted machines.
- **Edge turns are trusted.** A Unity turn without a `discord_user_id` gets the full tool profile and the rights of `boundary.unity_owner_id`.
- **Tools that act on the game are owner-only.** The same applies to every server listed in `hard_gate.sensitive_mcp_servers`.
- **No server-side interruption.** When a user interrupts in Unity, the client stops playback and discards the pending reply locally. The turn still completes and is saved here.
- **Unlinked Unity users have split memory.** The Unity client sends `platform` and `platform_user_id` with voice messages but not with typed ones. Without a linked `discord_user_id`, typed turns are stored under `legacy:<user_name>` and voice turns under `unity:<id>`.
- **One orchestrator per gateway.** The gateway sends every message to all peers registered as `orchestrator`, so a second instance would answer too.
- **`v1` memory needs a matching Fuli version.** Compaction sends `max_summary_tokens`, which older Fuli versions reject.
- **Single persona.** The active character is currently fixed in `server.py`.

## Related documents

| Document | Covers |
|---|---|
| [Project overview](../README.md) | Demos, latency, system architecture |
| [Edge gateway](edge-gateway.md) | WebSocket routing and speech-to-text |
| [Fuli memory](fuli-memory.md) | Long-term memory, emotion engine, MCP server |
| [Unity client](unity-client.md) | Real-time avatar client |
| [Game MCP server](lor-mcp.md) | Library of Ruina MCP server and in-game mod |
