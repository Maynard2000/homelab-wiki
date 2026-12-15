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
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `get_extra_llm_nodes()` function in `config.py` supports dynamic node discovery via the `EXTRA_LLM_NODES` JSON environment variable, allowing additional inference backends to be registered without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which references `inventory.json` as the source of truth for node addresses, hardware specs, and service definitions. The profile tracks three state dimensions per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected states.

## Deployment & Wiring

### Service Ports

Each tier node runs `llama-server` as a systemd unit. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

### Systemd & State

All three GPU nodes use **systemd** as their init system. The `profile_infra.yaml` declares each service with `state: enabled`, meaning the units are configured to start on boot. The `agx-orin` node currently shows drift — its defined state is `active` but detected state is `unreachable` (last seen 2026-12-11), indicating it is offline.

The `maynard-Z170N-Gaming-5` node runs bare-metal (Docker is `false` in inventory), while `orin-nano` and `agx-orin` both have Docker enabled. The Tier-2 model is a multi-part GGUF (`00001-of-00002`), split across files to fit within the AGX Orin's 30 GB unified memory budget.

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected tier's model isn't overwhelmed.
5. For knowledge-grounded responses, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved chunks into the prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground responses. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **Triage** | Quickly classifying a request to decide which tier (or model) should handle it. |
| **Drift** | The difference between what the operator *defined* (intent) and what the machine *detected* (reality). |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool, unlike discrete-GPU desktops. |
| **Control plane** | The orchestration layer that routes, gates, and budgets requests before they reach inference backends. |
| **Asymmetric** | Each tier runs a different-sized model matched to its hardware,

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:27 PM EST.*
