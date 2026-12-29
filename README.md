# deltaAnima

**A self-hosted AI companion you can talk to and interrupt. She remembers you, has moods of her own, and can play a video game while she chats.**

Five components in Rust, Python, C++ and C# form one real-time voice pipeline, from the microphone to an expressive 3D avatar. All models run on our own GPUs, with no cloud AI APIs.

Most AI characters start every conversation from zero, and their personality is a paragraph in a prompt. We wanted one that remembers people and whose mood carries over from one message to the next. That is as much a systems problem as a model problem.

## Demo

<!--
  Before publishing: replace MAIN_DEMO_ID, VOICE_CLIP_ID, GAME_CLIP_ID and AGENT_CLIP_ID with YouTube video IDs.
  Each ID appears twice: once in the thumbnail URL and once in the link.
-->

[![Full demo video](https://img.youtube.com/vi/MAIN_DEMO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=MAIN_DEMO_ID)

| Voice chat and barge-in | Playing Library of Ruina | Background task and follow-up |
|:---:|:---:|:---:|
| [![Voice chat clip](https://img.youtube.com/vi/VOICE_CLIP_ID/hqdefault.jpg)](https://www.youtube.com/watch?v=VOICE_CLIP_ID) | [![Gameplay clip](https://img.youtube.com/vi/GAME_CLIP_ID/hqdefault.jpg)](https://www.youtube.com/watch?v=GAME_CLIP_ID) | [![Background task clip](https://img.youtube.com/vi/AGENT_CLIP_ID/hqdefault.jpg)](https://www.youtube.com/watch?v=AGENT_CLIP_ID) |

**Earlier demo** (previous version):

https://github.com/user-attachments/assets/58ccae23-5b89-4013-8cbe-ad9e223b61b3

## One turn in six steps

1. **Listen:** the edge gateway buffers your voice and has it transcribed.
2. **Remember:** Fuli finds relevant memories of past conversations.
3. **Feel:** the emotion engine moves her mood, depending on her personality.
4. **Think:** the language model answers in character, with those memories and that mood.
5. **Speak:** the reply is sent to the avatar and streamed back as speech.
6. **Save:** the exchange becomes a new memory, after the reply is already on its way.

## End-to-end voice latency

<!--
  Where to read each value:
    STT, TTS first audio, End to end   Unity telemetry HUD (key T): STT, TTS, E2E
    Memory and mood                    orchestrator log, gather time per turn
    LLM first token                    Control Tower (/ui), persona TTFT p50 / p95
    LLM full reply                     orchestrator log, LLM latency per turn
    Playback start                     Unity: first chunk buffered to first audible sample
  The HUD's "LLM" value covers memory, prompt, full reply and network together.
  If tts_streaming_chunks is on, replace "LLM full reply" with the time to the first sentence.
-->

| Stage | Measured | p50 | p95 |
|---|---|---:|---:|
| Speech-to-text | End of speech → transcript | _TBD_ | _TBD_ |
| Memory and mood (Fuli) | Recall and mood update | _TBD_ | _TBD_ |
| LLM first token | Request → first token | _TBD_ | _TBD_ |
| LLM full reply | Request → last token | _TBD_ | _TBD_ |
| TTS first audio | Reply received → first audio chunk | _TBD_ | _TBD_ |
| Playback start (Unity) | First chunk → first audible sample | _TBD_ | _TBD_ |
| **End to end** | **End of speech → first audible sample** | **_TBD_** | **_TBD_** |

_Test setup: TBD turns, TBD models, TBD hardware._ "LLM full reply" includes the first token. By default, speech synthesis starts when the reply is complete. Sentence-by-sentence synthesis is available as an option.

**Baseline:** the previous version took about 1.6 s in a single measured voice turn: 273 ms for speech-to-text, ~814 ms for memory, emotion, reply and save, and ~509 ms to the first audio. The current version sends the reply before it saves the turn.

## System architecture

Dashed nodes are external services.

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
    class STT,TTS,LLM,BOT,MODELS external
```

## Infrastructure

The system runs on a small homelab cluster: three VMware ESXi hosts that pass their GPUs through to dedicated virtual machines.

| Machine | Workload |
|---|---|
| RTX 5090 | Persona LLM and background agent |
| RTX 3090 #1 | Conversation compaction, fact extraction, user dossiers |
| RTX 3090 #2 | Speech-to-text, text-to-speech, emotion estimation |
| RTX 3050 | Embedding and reranking, on the same machine as Fuli |
| No GPU needed | Edge gateway, orchestrator |

- **Segmented network.** The edge gateway is the entry point for voice clients and sits in its own DMZ behind a FortiGate firewall. The other services run on internal networks.
- **Placement follows the data.** The hosts are linked at 1 Gbps, so embedding, vector search and reranking share one machine. A memory search does not cross the network between its steps.
- **Scheduling follows the GPUs.** Work that loads the busy 3090 goes through one priority queue. LLM calls run outside it, because the 5090 handles parallel requests well.
- **Plain containers, no Kubernetes.** Model servers have fixed roles, so elastic scaling would add overhead without benefit.

## Engineering highlights

- **Slow work never blocks the conversation.** The persona hands long tasks to a background agent with MCP tools (Layer 2) and keeps talking. The result comes back later as a spoken follow-up.
- **Prompts built for the KV cache.** Stable content comes first and history is append-only. Time, mood and recalled memories go only into the last message, so the LLM server can reuse its prefix cache from turn to turn.
- **Hybrid memory search.** BM25 with Korean morphological analysis and FAISS run in parallel, then rank fusion and a reranker merge the results. If the embedder or reranker fails, search still answers with what is left.
- **A mood of her own.** The C++20 engine deltaEGO moves her mood through valence, arousal and dominance space. Big Five personality traits set how strongly she reacts and how fast she calms down. The mood shapes her words, her boundaries and her face, and each conversation has its own.
- **Barge-in without stale audio.** Speech flows through a lock-free ring buffer straight to Unity's audio thread. Interrupting closes a gate and flushes the buffer in an order that keeps late chunks from playing.
- **Speech synthesis faster than real time.** Moving the TTS node from Windows with WSL2 to native Ubuntu cut its real-time factor on an RTX 3090 from above 1.0 to about 0.4.
- **One small Rust hub for all voice traffic.** The Rust 2024 gateway routes JSON and PCM with a static table, gives each peer its own outbound queue and transcribes speech off the read loop.
- **She can play the game herself.** In the optional autoplay mode, she fights *Library of Ruina* battles over MCP, checks every move against the real game state, comments on the action and pauses when you talk to her.
- **Safety in code, not only in prompts.** Deterministic input rules, credential masking on streamed text and permission checks before every tool call do not depend on the model behaving well.

## Deep dives

| Document | What it covers | Stack |
|---|---|---|
| [Edge gateway](docs/edge-gateway.md) | Message routing, audio buffering and speech-to-text | Rust 2024, tokio, WebSocket |
| [Orchestrator](docs/orchestrator.md) | Turn pipeline, prompt design, background agent and safety | Python, FastAPI, Redis, MCP |
| [Fuli memory](docs/fuli-memory.md) | Hybrid search, conversation compaction and the mood engine | Python, C++20, SQLite FTS5, FAISS, Redis |
| [Unity client](docs/unity-client.md) | Streaming audio, barge-in, facial expressions and telemetry | Unity 6, C#, URP |
| [Game MCP server](docs/lor-mcp.md) | Game state, actions and tools for *Library of Ruina* | Python, FastMCP, C# |

## About this repository

This is an architecture showcase, not a one-click install. deltaAnima is a self-hosted system built for the multi-GPU cluster described above. This repository contains documentation only. Addresses and IDs are placeholders.

## Credits

### Team

| Contributor | Role | Links |
|---|---|---|
| **Justin (JunHyeok Choi)** | Project lead & lead systems engineer: overall architecture, edge gateway, orchestrator, Fuli, deltaEGO emotion engine, Unity client, *Library of Ruina* MCP integration | — |
| **Jay** | Infrastructure & network design (VMware ESXi, FortiGate), TTS model training & server ([Qwen3-TTS](https://github.com/jayng9663/Qwen3-TTS)) | [GitHub](https://github.com/jayng9663) · [Website](https://jay.ng/) |
| **Trong Long Tran** | Speech-to-text server & pipeline ([Agarlia-ears](https://github.com/Longisrealll/Agarlia-ears)) | [GitHub](https://github.com/Longisrealll) |
| **Snowing** | 3D avatar modeling | [X (@Sangja_3d)](https://x.com/Sangja_3d) |
| **HyoRim (임효림)** | 2D character concept art | [LinkedIn](https://www.linkedin.com/in/%ED%9A%A8%EB%A6%BC-%EC%9E%84-51442a398/) |

### Models & external services

- **Persona LLM:** `stien95/Qwen4-35B-A3B-Uncensored-NVFP4` (served via SGLang)
- **Compaction & auxiliary LLM:** `Gemma4-12b` (Gemma 4 12B)
- **Retrieval & emotion models:** EmbeddingGemma 2, Qwen3-Reranker, OpenDecider
- **Speech-to-text:** [Longisrealll/Agarlia-ears](https://github.com/Longisrealll/Agarlia-ears) (custom STT server)
- **Text-to-speech:** [jayng9663/Qwen3-TTS](https://github.com/jayng9663/Qwen3-TTS) (custom Qwen3-TTS server)

### Third-party work

- **Game integration:** Based on [hongyue0721/lorAI-mcp](https://github.com/hongyue0721/lorAI-mcp) by hongyue0721 (MIT License). The mod, MCP server, and tools are the original author's work; the deltaAnima fork adds HTTP transports.
- **Unity packages:** [lilToon](https://github.com/lilxyzw/lilToon) (MIT License) for avatar shading; [NativeWebSocket](https://github.com/endel/NativeWebSocket) (Apache-2.0) for WebSocket networking.
- **Core open-source stack:** SGLang, llama.cpp, FAISS, Kiwi (Korean morphological analyzer), FastMCP, FastAPI, tokio, and tokio-tungstenite.
- **Emotion lexicon:** Uses the NRC Valence, Arousal, and Dominance (VAD) Lexicon. The dataset is not redistributed here.
- **Game IP:** *Library of Ruina* is the property of Project Moon. This is an unofficial fan project and is not affiliated with Project Moon.
