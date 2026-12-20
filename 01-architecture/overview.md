# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids VRAM contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage & routing | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. It uses a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

For example, `agx-orin` is defined as `tier-2-deep-strategist` and `edge-ai-worker`, with future plans for `vision-inference` and `ml-offload`. Its current drift status is `present` — the node is defined as active but detected as unreachable.

## Deployment & Wiring

### Ports & Services

Each GPU node runs `llama-server` as a systemd unit. The service map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | llama-server |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | LLM (Tier-1) | 8080 | llama-server |
| `agx-orin` | LLM (Tier-2) | 8080 | llama-server |
| `agx-orin` | RAG | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |

All three inference backends are managed via `systemd` and set to `enabled` state. The `agx-orin` node additionally runs Qdrant as a persistent vector database backing the RAG pipeline.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space across the selected tier(s).
5. The RAG pipeline on `agx-orin:8002` may inject retrieved context before dispatch.
6. The request is sent to the appropriate `llama-server` endpoint.

### Node Registration & Drift

`profile_infra.yaml` tracks whether each node is `registered: true` or `false`. Currently `maynard-Z170N-Gaming-5` and `orin-nano` are registered with zero drift. `agx-orin` is unregistered and shows drift (`defined: active`, `detected: unreachable`), meaning it needs to be brought back online or its definition updated.

The `inventory.json` file serves as the single source of truth for hardware specs, IP addresses, and node status. It is updated with UTC timestamps and feeds into `profile_infra.yaml` via variable interpolation (`${INVENTORY.agx-orin.ip}`).

### Playbooks & Automation

The `lab-runner` tooling includes a wiki planner (`_wiki_planner.py`) that maps subjects to RAG queries and watches specific files for changes. Key watched files include `config.py`, `profile_infra.yaml`, `router_triage.py`, and `README.md`. When these change, the planner triggers re-indexing or wiki regeneration to keep documentation in sync with infrastructure state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The hard ceiling for model size on discrete GPUs. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt before the LLM generates a response. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server component of llama.cpp that serves GGUF-format models via an OpenAI-compatible API. |
| **GGUF** | The model file format used by llama.cpp; a single-file container for quantized model weights. |
| **Tier-0 / Tier-1 / Tier-2** | The three levels of the asymmetric architecture. Tier-0 is the smallest/fastest model for triage; Tier-2 is the largest/de

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:27 PM EST.*
