[Overview](../README.md) | **Edge gateway** | [Orchestrator](orchestrator.md) | [Fuli memory](fuli-memory.md) | [Unity client](unity-client.md) | [Game MCP server](lor-mcp.md)

# deltaAnima Edge Gateway

A small Rust WebSocket hub that connects the avatar client, the orchestrator and the speech servers. The crate is named `delta-edge`.

**Stack:** Rust (2024 edition), tokio, tokio-tungstenite

Each peer opens one WebSocket connection, registers a role, and exchanges messages without knowing where the other peers run. The gateway also buffers microphone audio and calls the speech-to-text (STT) server over HTTP, so the client needs only this one connection.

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
    class EDGE current
```

### A voice turn through the gateway

```mermaid
sequenceDiagram
    participant C as Client (Unity)
    participant E as Edge gateway
    participant S as STT server
    participant O as Orchestrator
    participant T as TTS server

    C->>E: audio_start (identity)
    C->>E: PCM16 binary frames
    C->>E: audio_end (identity)
    E->>S: HTTP POST audio
    S-->>E: transcript
    E-->>C: stt_result
    E->>O: user_input (text + identity)
    O->>E: inference_result
    E-->>C: inference_result
    O->>E: tts_request
    E->>T: tts_request
    T->>E: tts_start, PCM16 frames, tts_done
    E-->>C: tts_start, PCM16 frames, tts_done
```

## Design highlights

- **Static routing table.** Text messages are routed by sender role and message type, binary frames by sender role alone. The whole table is one `match` in `src/routing.rs`.
- **Registration handshake.** The first message must be a valid `register`, sent within 5 seconds, or the connection is dropped.
- **Outbound queue per peer.** Every connection has its own channel and writer task, so routing a message never waits for a peer's socket.
- **STT runs off the read loop.** Each utterance is transcribed in its own task, so a client can keep sending while an earlier utterance is being processed.
- **Identity stays with its utterance.** Identity fields from `audio_start` and `audio_end` are copied into the resulting `user_input`, then cleared. They cannot carry over into the next utterance, and the tests cover this.
- **Tolerant STT adapter.** Three upload formats are supported. The transcript is read from a JSON object, a bare JSON string or plain text.
- **Bounded audio buffer.** An utterance is capped at `STT_MAX_SECONDS`, which protects against a client that never sends `audio_end`.

## Configuration

All settings are environment variables. The built-in port is `8080`, but the deltaAnima stack runs the gateway on `4524`, which is the port that the Unity client and the orchestrator are configured for.

| Variable | Default | Description |
|---|---|---|
| `EDGE_BIND_ADDR` | `0.0.0.0:8080` | Listen address |
| `STT_URL` | unset | Full URL of the STT endpoint. Unset or empty disables HTTP STT |
| `STT_FORMAT` | `multipart` | Upload format: `multipart` (WAV file part), `wav` (raw WAV body) or `pcm` (raw PCM16 body) |
| `STT_FILE_FIELD` | `file` | Multipart field name |
| `STT_TEXT_FIELD` | unset | JSON field that holds the transcript. Unset: tries `text`, `transcript`, then `result` |
| `STT_SAMPLE_RATE` | `16000` | Sample rate of the incoming PCM, in Hz |
| `STT_TIMEOUT_SECS` | `30` | STT request timeout |
| `STT_MAX_SECONDS` | `60` | Longest buffered utterance. Audio beyond it is dropped until the next `audio_end` |
| `RUST_LOG` | `delta_edge=debug,info` | Log filter |

## Protocol

The gateway accepts WebSocket connections on its bind address. The URL path is not checked.

### Roles

`client`, `stt`, `orchestrator`, `tts`

### Registration

The first message on every connection names the peer's role:

```json
{"type": "register", "role": "client"}
```

The gateway confirms it:

```json
{"type": "registered", "role": "client"}
```

### Text messages

Peers send:

```json
{"type": "<message type>", "payload": {}}
```

Receivers get the same message with a `from` field that holds the sender's role. An optional `to` field, set to a role name, overrides the routing table. Leave `to` out when it is not needed: an empty string is not a valid role and causes the message to be dropped.

| From | Type | To |
|---|---|---|
| `client` | `user_input` | `orchestrator` |
| `client` | `audio_input` | `stt` |
| `stt` | `stt_result` | `orchestrator` |
| `orchestrator` | `inference_result` | `client` |
| `orchestrator` | `tts_request` | `tts` |
| `tts` | `tts_start`, `tts_done` | `client` |

With HTTP STT enabled, the gateway handles these itself instead of routing them:

| Type | Direction | Meaning |
|---|---|---|
| `audio_start` | client → gateway | Clears the buffer and begins an utterance |
| `audio_end` | client → gateway | Sends the buffered audio to STT |
| `stt_result` | gateway → client | The transcript, sent only to the client that spoke |
| `user_input` | gateway → orchestrator | The transcript with `source: "stt"` and the identity fields. Not sent when the transcript is empty |
| `error` | gateway → client | The STT request failed |

Identity fields copied from the `audio_start` and `audio_end` payloads are `discord_user_id`, `user_name`, `platform`, `platform_user_id` and `scope_id`. When both messages carry a field, `audio_end` wins.

### Binary messages

| From | To | Content |
|---|---|---|
| `client` | the utterance buffer, or `stt` peers when `STT_URL` is unset | PCM16 little-endian, mono |
| `tts` | `client` | Audio frames, forwarded unchanged |

## Code organization

```text
src/main.rs      Startup, TCP listener, WebSocket handshake
src/hub.rs       Registration, peers, message handling, audio buffering, tests
src/routing.rs   Static routing table
src/stt.rs       HTTP STT client and WAV encoding
```

## Testing

The tests cover routing, registration, audio buffering and identity handling against an in-process STT stub, so they need no external services. CI also checks formatting, treats Clippy warnings as errors and runs a build.

## Security and limitations

- **No authentication or TLS.** Any peer that can reach the port can register any role. Run the gateway on a trusted network only.
- **Replies are broadcast.** A message routed to a role goes to every peer registered with that role, so all connected clients receive every `inference_result` and all TTS audio.
- **Voice from the Unity client needs `STT_URL`.** Without it, binary audio goes to WebSocket `stt` peers, but `audio_start` and `audio_end` have no route and are dropped.
- **No server-side interruption.** There is no route for an `interrupt` message. The Unity client handles barge-in locally.
- **No delivery guarantee.** A message for a role with no connected peer is logged and dropped.

## Related documents

| Document | Covers |
|---|---|
| [Project overview](../README.md) | Demos, latency, system architecture |
| [Orchestrator](orchestrator.md) | Turn pipeline, prompts, tools, background agent |
| [Fuli memory](fuli-memory.md) | Long-term memory, emotion engine, MCP server |
| [Unity client](unity-client.md) | Real-time avatar client |
| [Game MCP server](lor-mcp.md) | Library of Ruina MCP server and in-game mod |
