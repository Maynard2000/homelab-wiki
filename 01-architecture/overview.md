# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `MAPPER_URL` | `http://orin-nano.home:8003` | Network mapper service |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of LLM backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's **defined roles**, **detected state**, and **future plans** with drift detection. For example, `agx-orin` is defined as `tier-2-deep-strategist` and `edge-ai-worker`, with future roles for `vision-inference` and `ml-offload`.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | llama-server.service |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | llama-server.service |
| `agx-orin` | llama-server (Tier-2) | 8080 | llama-server.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |

### Systemd & State

All three GPU nodes use **systemd** for service management. The `profile_infra.yaml` declares each service's `state: enabled`, and the `status` block tracks drift between defined and detected reality. Currently:

- **`maynard-Z170N`**: no drift — detected model matches defined (`qwen2.5-coder-7b` on port 8080).
- **`agx-orin`**: drift present — node is **offline** (last seen 2026-12-11), status detected as `unreachable` despite defined state of `active`. The loaded model on recovery is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.
- **`orin-nano`**: registered and online, running Ubuntu 22.04.5 LTS on aarch64 with 15.3 GB RAM.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 suffices.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs in `config.py`.
6. For knowledge-augmented responses, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved context.

The Tier-2 model uses a **split GGUF** format (`00001-of-00002`), indicating the 35B parameter model exceeds a single file's practical size and is loaded as a multi-part tensor set from `/opt/models/UD-IQ4_XS/`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A model file format used by llama.cpp. Quantized weights stored in a single (or split) file. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings for RAG. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents/context

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:00 PM EST.*
