[Overview](../README.md) | [Edge gateway](edge-gateway.md) | [Orchestrator](orchestrator.md) | **Fuli memory** | [Unity client](unity-client.md) | [Game MCP server](lor-mcp.md)

# Fuli: Memory and Emotion Server

Long-term memory (RAG) and an emotion engine for an AI persona and its background agent, served over HTTP and the Model Context Protocol (MCP).

**Stack:** Python 3.12, asyncio, C++20 (pybind11), SQLite FTS5, FAISS, Redis, MCP

Fuli is a Python 3.12 asyncio server with a C++20 mood engine. One process serves every API on one port. It replaces an earlier C++ server and still offers that server's `/character/*` API. All models run on external servers, so Fuli itself needs no GPU, PyTorch or CUDA.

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
    class FULI current
```

### Inside the server

```mermaid
flowchart TB
    P["Orchestrator"] -->|"/v1/*"| API
    P -->|"/character/*"| F
    A["Agents"] -->|"/mcp"| M

    subgraph S["Fuli: one process"]
        M["MCP wrapper: 4 tools"] --> API["v1 API"]
        F["Legacy facade"]
        API --> SV["Ingest, search, compaction"]
        F --> SV
        API --> E["DeltaEgo emotion engine<br/>C++ via pybind11"]
        F --> E
        SV --> D[("SQLite + FTS5<br/>source of truth")]
        SV --> V[("FAISS on CPU<br/>in memory")]
        D -.->|"rebuilt at startup"| V
    end

    SV --> R[("Redis<br/>conversation window")]
    SV --> X["Embedding and rerank server"]
    SV --> G["Gemma 4: summaries and facts"]
    E --> Y["VAD estimator<br/>OpenDecider or Gemma 4"]
```

## Design highlights

**Retrieval**

- **Hybrid search.** BM25 (SQLite FTS5 with Kiwi morphological analysis for Korean) and dense search (FAISS) run in parallel. Their results are merged with reciprocal rank fusion, then reranked.
- **Two profiles.** `persona_fast` serves live conversation, and `agentic_deep` searches more candidates for agents.
- **Degrades instead of failing.** If the embedder or the reranker is down, `/v1/search` answers with what is left and lists the missing stage in `degraded`.
- **Private scopes stay private.** Memories from a `discord:dm:*` scope are never visible outside that DM. The filter runs before the top-k cut.

**Durability**

- **SQLite is the source of truth.** FAISS is a derived index that is refilled from SQLite at startup.
- **Ingest does not wait for the embedder.** Records and their outbox rows are written in one transaction. A background indexer embeds them and retries after an outage.
- **Crash-safe compaction.** Old conversation blocks become a summary and structured facts. Each step can be interrupted: the work is repeated from stored raw messages, and Redis is trimmed only after the SQLite commit.

**Emotion**

- **The persona's mood, not the user's.** Every `emotion` field describes how the persona feels after hearing a message. The user's emotion is neither estimated nor stored.
- **Fast estimator.** OpenDecider answers four multiple-choice questions per message (valence, arousal, dominance and utterance type), and the answer probabilities become a VAD stimulus. Gemma 4 is available as a manual alternative.
- **Verified port.** The core C++ engine sources are byte-identical to the original server's, which a checksum test enforces. Golden tests compare results with values produced by the original code.

**MCP**

- **Thin wrapper.** The four tools call the v1 API in-process, so they share its routing and validation. Emotion endpoints are deliberately not exposed to agents.

## Mood engine (deltaEGO)

deltaEGO treats the persona's mood as a point in valence, arousal and dominance (VAD) space. Each message is a stimulus that pushes the point. How far it moves depends on her Big Five personality traits.

| Personality trait | Effect |
|---|---|
| Extraversion, openness | Stronger reaction to positive stimuli |
| Neuroticism | Stronger reaction to negative stimuli |
| Conscientiousness | Mood shifts less easily and returns to rest faster |

Her recent emotional history changes the reaction too. Accumulated stress makes her more sensitive to negative stimuli, strong mood swings lower her resistance, and accumulated reward speeds up recovery.

```text
target  = stimulus × sensitivity               valence and arousal only; dominance is unchanged
current = lerp(target, current, resistance)    move toward the stimulus
current = lerp(current, rest, decay)           drift back toward rest
current = clamp(current, -1, 1)
```

The engine then finds the closest emotion word in a VAD lexicon. That search picks an AVX-512, AVX2 or scalar kernel at runtime.

Each conversation scope has its own mood, so an argument in one channel does not sour another. The orchestrator sends the personality weights with every request, so one server can serve different temperaments.

## External services

Fuli loads no models itself. It calls these servers, and a failure of one affects only the features listed:

| Setting | Server | If it is unavailable |
|---|---|---|
| `embed_rerank` | EmbeddingGemma 2 and Qwen3-Reranker (`/embed`, `/rerank`) | v1 search falls back to BM25 or to unreranked results. `/character/context` fails without the embedder |
| `llm` | Gemma 4 on SGLang | Compaction fails and the conversation stays in Redis |
| `emotion.opendecider` | OpenDecider on llama.cpp, used with `backend: opendecider` | `/v1/emotion/infer` returns 503. `/character/context` skips the mood update |
| `emotion.llm_5090` | Gemma 4, used with `backend: gemma` | Same as above |
| `emotion.laya` | Laya, off by default (`null`) | No effect |

## Configuration

### Command line

| Command | Option | Default | Description |
|---|---|---|---|
| `python -m fuli_rag` | `--config PATH` | `config/server.yaml` | Config file |
| `python -m fuli_rag.backup` | `--config PATH` | `config/server.yaml` | Config file that names the database |
| | `--dir PATH` | `backups/` next to the database | Backup directory |
| | `--daily N` | `7` | Daily backups to keep |
| | `--weekly N` | `4` | Weekly backups to keep |
| | `--hook PROGRAM` | `FULI_BACKUP_HOOK` | Program to run after a backup, with the new file as its argument |

### Environment variables

| Variable | Description |
|---|---|
| `LAYA_API_KEY` | Token for Laya, if it is enabled and requires one |
| `FULI_BACKUP_HOOK` | Default for `--hook` |
| `FULI_LIVE` | Set to `1` to include tests that call the real model servers |

### Main settings

Settings live in `config/server.yaml` and are read at startup.

| Key | Shipped value | Description |
|---|---|---|
| `server.port` | `9091` | Port for all APIs |
| `security.allowed_ips` | localhost and the orchestrator's address | IPs or CIDR ranges that may connect. Everyone else gets 403 |
| `security.api_key` | `null` | If set, requests also need `Authorization: Bearer <TOKEN>` |
| `mcp.path` | `/mcp` | MCP endpoint path |
| `mcp.allowed_hosts` | localhost and the server's own address | `Host` values that MCP clients may use. Others get 421 |
| `storage.sqlite_path` | `var/fuli.db` | Long-term memory database |
| `redis.url` | `redis://127.0.0.1:6379/0` | Conversation window store |
| `emotion.backend` | `opendecider` | `opendecider` or `gemma`. Neither falls back to the other |
| `emotion.opendecider.timeout_seconds` | `1.5` | Limit for all four questions together |
| `compaction.soft_watermark` | `48000` | Tokens at which background compaction starts |
| `compaction.hard_watermark` | `52000` | Tokens at which a save waits up to 10 s for the compaction |
| `compaction.orchestrator_scopes` | the scopes moved to `v1` | Scope patterns whose window the orchestrator manages itself |
| `search.model_budget_seconds` | `10` | Limit for all model calls of one search |
| `search.persona_fast` | 20 candidates, 10 reranked | Profile for live conversation |
| `search.agentic_deep` | 60 candidates, 15 reranked | Profile for agents |

## Interfaces

### HTTP API

| Endpoint | Purpose |
|---|---|
| `POST /v1/search` | Search memories |
| `POST /v1/memory/ingest` | Store 1–64 records in one transaction |
| `POST /v1/memory/compact` | Compact a conversation block. Returns 202, or 200 with the result when `wait` is true |
| `GET /v1/memory/segments/{segment_id}` | Compaction status, and the raw messages with `?include_raw=true` |
| `POST /v1/emotion/infer` | Update the persona's mood from one user message |
| `GET /v1/emotion/state/{mood_key}` | Read the current mood |
| `POST /character/context` | Legacy: recall and mood update in one call |
| `POST /character/context_memory` | Legacy: save a turn |
| `POST /character/context_cancel` | Legacy: discard an unsaved turn |
| `GET /health` | Status of the external services. Always 200 for allowed clients |
| `GET /docs`, `GET /openapi.json` | Generated API documentation |

Request body for `POST /v1/search`:

```json
{
  "query": "How did the presentation go?",
  "identity": {"user_key": "unity:example-user", "scope_key": "unity:default"},
  "profile": "persona_fast",
  "top_k": 5
}
```

Things to know when integrating:

- The v1 API rejects unknown fields with 422.
- Call `/v1/emotion/infer` exactly once per user message. Every call moves the mood.
- Do not mix `/character/*` and `/v1/*` for one conversation. Turns would be stored twice and the mood would move twice.
- Send an `idempotency_key` with ingested records so that retries are safe.

### MCP

Streamable HTTP (stateless) at `http://<FULI_HOST>:9091/mcp`:

| Tool | v1 endpoint |
|---|---|
| `memory_search` | `POST /v1/search`, with `agentic_deep` as the default profile |
| `memory_ingest` | `POST /v1/memory/ingest` |
| `memory_compact` | `POST /v1/memory/compact` |
| `memory_get_segment` | `GET /v1/memory/segments/{segment_id}` |

### Memory kinds

| Kind | Content |
|---|---|
| `episodic` | A conversation turn, or the summary of a compacted block |
| `semantic_fact` | A subject–predicate–object fact that can be superseded or retracted |
| `agent_trace` | A summary of a background agent's work |
| `multimodal` | A reference to an image, audio or video, searchable by its text description |

## Operations

Fuli runs as a single systemd service. A daily timer copies the live database without stopping the server, keeps only copies that pass an integrity check, and rotates daily and weekly backups. A hook can send each new backup to another machine.

## Code organization

```text
src/fuli_rag/
  api/ mcp/ facade/        Request handling: v1, MCP tools, legacy API
  services/                Ingest, indexing, search, compaction
  emotion/                 Estimators and the Python side of the mood engine
  stores/ clients/ text/   SQLite, FAISS, Redis; model servers; chunking
  backup.py                Online database backup
cpp/ayin/                  C++ mood engine and pybind11 binding
assets/                    Tokenizer, VAD lexicon, estimator prompts and rubric
config/                    server.yaml
deploy/                    systemd units and Redis Compose file
tests/                     unit, contract, integration, golden
```

## Testing

- Unit, contract and integration tests run with fake model servers. An opt-in mode also calls the real ones.
- A contract test fails when the written API reference no longer matches the HTTP API or the MCP schemas.
- Golden tests compare the emotion engine and the legacy API with values recorded from the original C++ server.
- The code is linted with Ruff and type-checked with mypy.

## Security and limitations

- **Address check on every path.** `security.allowed_ips` applies to all paths, `/health` and `/docs` included. Only the socket address counts, and `X-Forwarded-For` is ignored, so do not put the server behind a reverse proxy.
- **Plain HTTP.** Keep the server on a trusted network.
- **Moods are kept in memory only.** They are reset by a restart and forgotten after 24 idle hours.
- **Window ownership must match the orchestrator.** Add a scope to `compaction.orchestrator_scopes` only after moving it to the orchestrator's `v1_scope_allowlist`.
- **One process per database and Redis prefix.** Two servers would interfere with each other's compactions.

## Third-party data

The emotion words come from the NRC Valence, Arousal, and Dominance (VAD) Lexicon. The data is not distributed here.

## Related documents

| Document | Covers |
|---|---|
| [Project overview](../README.md) | Demos, latency, system architecture |
| [Edge gateway](edge-gateway.md) | WebSocket routing and speech-to-text |
| [Orchestrator](orchestrator.md) | Turn pipeline, prompts, tools, background agent |
| [Unity client](unity-client.md) | Real-time avatar client |
| [Game MCP server](lor-mcp.md) | Library of Ruina MCP server and in-game mod |
