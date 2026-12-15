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
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with services `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). The `maynard-Z170N-Gaming-5` node is defined as `tier-1-fast-tactician` with a `llama-server` service running `qwen2.5-coder-7b` on port 8080.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Services

Each inference node runs `llama-server` (the llama.cpp HTTP server) on a dedicated port:

| Node | Service | Port | Unit File |
|------|---------|------|-----------|
| `orin-nano` | llama-server (Tier-0) | 8085 | systemd |
| `orin-nano` | STT / TTS | 8001 / 8880 | systemd |
| `orin-nano` | Mapper | 8003 | systemd |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | systemd |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |

All services are managed via **systemd** units. The `profile_infra.yaml` tracks each service's `state` (enabled/disabled) and detects drift between defined intent and observed reality.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request.
3. If not, `router_triage.py` classifies complexity and escalates to Tier-1 or Tier-2.
4. `history_budget.py` allocates context window tokens across the conversation history.
5. For knowledge-augmented responses, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved chunks into the prompt.

### Infrastructure Notes

- `agx-orin` is currently **offline** (last seen 2026-12-11) with drift status `present` — defined as active but detected as unreachable.
- `maynard-Z170N-Gaming-5` has **no drift** — defined and detected states match.
- `orin-nano` runs Ubuntu 22.04.5 with Docker enabled; `maynard-Z170N` runs Ubuntu 26.04.1 without Docker (bare-metal inference).
- The `ai-master` node has no GPU and serves purely as the orchestration/control plane.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, reducing memory usage at some quality cost. |
| **llama-server** | The HTTP API server bundled with llama.cpp that serves GGUF models. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for better accuracy. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **Triage** | Quickly classifying a request to decide which tier/model should handle it. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). |
| **Control plane** | The orchestration layer (here, `lab-runner`) that routes requests but does not

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:38 PM EST.*
