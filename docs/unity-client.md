[Overview](../README.md) | [Edge gateway](edge-gateway.md) | [Orchestrator](orchestrator.md) | [Fuli memory](fuli-memory.md) | **Unity client** | [Game MCP server](lor-mcp.md)

# deltaAnima Unity Client

A real-time 3D avatar client for an AI persona, built with Unity 6 and the Universal Render Pipeline (URP).

**Stack:** Unity 6 (`6000.6.3f1`), C#, URP, lilToon, NativeWebSocket

You can talk or type to the avatar. It answers with streamed speech, lip-sync and facial expressions driven by the persona's mood. All traffic goes through one WebSocket connection to the edge gateway.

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
    class UNITY current
```

### Inside the client

```mermaid
flowchart LR
    MIC["Microphone"] --> CAP["MicCaptureStreamer<br/>16 kHz PCM16"]
    CAP --> WS["ReminhWsClient"]
    WS <--> EDGE["Edge gateway"]
    WS -->|"JSON, main thread"| SES["ReminhSession<br/>turn logic"]
    WS -->|"PCM, receive thread"| PLAY["PcmStreamPlayer<br/>ring buffer"]
    SES --> BUS["AvatarStateBus"]
    PLAY -->|"loudness"| BUS
    BUS --> AV["Avatar controller"]
    BUS --> UI["Chat, subtitles, telemetry HUD"]
```

## Design highlights

**Audio**

- **Streaming playback off the main thread.** Speech goes from the network thread through a lock-free ring buffer to the audio callback. A slow frame does not interrupt it.
- **Clean chunk boundaries.** The resampler keeps its state between chunks, and short fades hide starts and interruptions.
- **Immediate barge-in.** Speaking or typing over the avatar closes the audio gate, clears the buffer and discards the pending reply. The order of these steps prevents a late chunk from playing.
- **Ordered uplink.** `audio_start`, microphone chunks and `audio_end` share one outbound queue, so they always arrive in order.

**Avatar**

- **Mood-driven face.** Expressions follow the valence, arousal and dominance values in each reply, combined with emotion label presets.
- **Procedural motion.** Lip-sync from playback loudness, blinking, breathing, head sway and look-at run without animation clips.
- **Replaceable model.** Avatars subscribe to a state bus and know nothing about networking. Blend shape names and tuning live in a `ReminhFaceProfile` asset.

**Interface**

- **Two modes.** Companion mode shows the full chat interface. Broadcast mode shows only subtitles and an optional status dot, for screen capture.
- **Capture backgrounds.** Two studio gradients and two chroma key colors are included. Post-processing is switched off for chroma key so that the color stays exact.
- **Telemetry HUD.** Shows STT, LLM, TTS and end-to-end latency per turn, measured on the client.
- **Pushed follow-ups.** Results of background tasks arrive without disturbing the active turn. Their speech waits for the current audio to finish.

**Development**

- **Offline mock driver.** Synthetic server messages use the same path as real ones, so turns, audio and lip-sync can be tested without a backend.

## Controls

| Key | Action |
|---|---|
| `V` or right `Ctrl` (hold) | Push to talk |
| `Enter` | Send the typed message |
| `H` | Switch between Companion and Broadcast mode |
| `T` | Show or hide the telemetry HUD |
| `F1` | Show or hide the debug window |

`V`, right `Ctrl`, `H` and `T` are ignored while a text field has focus. The microphone button works in two ways: hold it to talk, or tap once to start and again to send.

## Configuration

Defaults come from the `ReminhClientConfig` asset. The project uses no environment variables.

| Field | Default | Description |
|---|---|---|
| `endpointUrl` | `ws://<EDGE_HOST>:4524` | Edge gateway URL. It must match the gateway's `EDGE_BIND_ADDR` |
| `autoConnect` | `true` | Connect when the scene starts |
| `userName` | set per user | Required. The orchestrator rejects messages without it |
| `discordUserId` | set per user | Shares memory with that user's Discord DMs. The ID must be listed in the orchestrator's `unity.linked_user_ids`, or messages are rejected. Leave it empty for no link |
| `userId` | empty | Stable user ID. Empty: a generated ID is stored in PlayerPrefs |
| `scopeId` | set per user | Optional conversation scope. Empty: the orchestrator uses `default`. Not used for linked users |
| `reconnectMinDelay`, `reconnectMaxDelay` | `1`, `10` | Reconnect delay range in seconds |
| `connectTimeout`, `registerTimeout` | `5`, `5` | Connection limits in seconds |
| `keepAliveSeconds` | `10` | WebSocket keep-alive interval. `0` disables it |
| `defaultTtsSampleRate` | `24000` | Used when `tts_start` has no `sample_rate` |
| `thinkingTimeout` | `60` | Seconds to wait for a reply |
| `micDeviceName` | empty | Empty: the system default microphone |
| `micChunkMs` | `100` | Length of each uplink chunk |
| `micMinUtteranceMs` | `250` | Shorter recordings are discarded |
| `micMaxUtteranceSeconds` | `55` | Recording stops and is sent at this length. Keep it below the gateway's `STT_MAX_SECONDS` |
| `sendInterruptToServer` | `false` | Also sends `interrupt`, which the edge gateway does not route |
| `logTextFrames` | `false` | Log JSON messages |

The in-app settings panel can override the user name, scope, endpoint, microphone, volume and display options. These overrides are stored in PlayerPrefs and take priority over the asset.

## Protocol

The client registers with the edge gateway as `client`. JSON messages have the form `{"type": ..., "payload": {...}}`.

| Direction | Type | Purpose |
|---|---|---|
| out | `register` | First message after connecting |
| out | `user_input` | Typed text with `request_id`, `user_name`, `discord_user_id` and `image_base64` |
| out | `audio_start`, `audio_end` | Mark an utterance and carry the user's identity |
| out | binary | Microphone audio: PCM16 little-endian, mono, 16 kHz |
| in | `registered` | Registration confirmed |
| in | `stt_result` | Transcript of the user's speech |
| in | `inference_result` | Reply text, mood and status. `followup_of` marks a pushed follow-up |
| in | `tts_start`, `tts_done` | Mark a speech stream |
| in | binary | Speech audio: PCM16 little-endian, mono |
| in | `error` | An error, such as a failed transcription |

The client also understands `turn_start`, `turn_end`, `interrupt`, `subtitle_delta`, `state`, `vad`, `mcp_tool`, `tool_event`, `pipeline_event` and `metrics`. The current edge gateway has no routes for them, so only the mock driver uses this path today.

### Adding another avatar

1. Derive a component from `AvatarControllerBase` and override the events you need.
2. Read `Bus.AudioRms` for lip-sync.
3. Add the component to the scene. It registers itself with the `AvatarStateBusHost`.

`LoggingAvatarController` is a minimal example.

## Editor tooling

These commands rebuild parts of the open scene and can be run repeatedly:

| Command | Purpose |
|---|---|
| **Reminh > Setup Avatar** | Places the avatar and assigns materials and its controller |
| **Reminh > Build UI** | Rebuilds the interface |
| **Reminh > Setup Visuals** | Sets up lights, post-processing, background and camera |

## Code organization

```text
Assets/Scripts/Runtime/
  Audio/       Microphone capture, audio gate, streaming player
  Avatar/      Face, lip-sync and procedural motion
  Core/        Session logic, state bus, telemetry
  Network/     WebSocket client, protocol, config
  UI/          Chat, subtitles, settings, HUD, modes
  Visual/      Camera and backgrounds
  Debug/       Debug window, mock driver, sample avatar controller
Assets/Scripts/Editor/     Scene setup commands
Assets/Settings/Reminh/    Client config, face profile, visual profile
Assets/Scenes/             SampleScene
```

## Testing

The project has no automated tests. An offline mock driver in the debug window plays synthetic turns, follow-ups, interruptions, audio and expressions through the same path as real server messages, so the client can be checked without a backend.

## Limitations

- **Barge-in is local.** The backend still completes and stores an interrupted turn.
- **Link a Discord ID for consistent memory.** Typed messages do not carry `platform` and `platform_user_id`, but voice messages do. Without a linked `discordUserId`, the orchestrator stores typed and voice turns under different users.
- **Replies are shared.** The gateway sends replies to every connected client, so run one client per gateway.
- **No history on startup.** The orchestrator offers `GET /unity/history`, but the client does not call it yet.
- **The connection is not encrypted by default.** Use it on a trusted network.

## Credits and third-party content

- 3D avatar modeling: [Snowing](https://x.com/Sangja_3d) (`@Sangja_3d`)
- 2D character concept art: [HyoRim (임효림)](https://www.linkedin.com/in/%ED%9A%A8%EB%A6%BC-%EC%9E%84-51442a398/)
- [lilToon](https://github.com/lilxyzw/lilToon) (MIT): avatar shader
- [NativeWebSocket](https://github.com/endel/NativeWebSocket) (Apache-2.0)

## Related documents

| Document | Covers |
|---|---|
| [Project overview](../README.md) | Demos, latency, system architecture |
| [Edge gateway](edge-gateway.md) | WebSocket routing and speech-to-text |
| [Orchestrator](orchestrator.md) | Turn pipeline, prompts, tools, background agent |
| [Fuli memory](fuli-memory.md) | Long-term memory, emotion engine, MCP server |
| [Game MCP server](lor-mcp.md) | Library of Ruina MCP server and in-game mod |
