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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its status shows `drift: present` because it is currently unreachable (last seen offline). The `maynard-Z170N-Gaming-5` node shows `drift: none` — its detected state matches its defined intent exactly, running `qwen2.5-coder-7b` on port 8080.

An `inventory.json` file provides machine-observed reality: hostname, IP, OS, hardware specs, GPU presence, Docker availability, and last-seen timestamps. The `profile_infra.yaml` references this inventory via `${INVENTORY.<node>.<field>}` interpolation, keeping a single source of truth for hardware facts.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the three tiers:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | `llama-server.service` |
| `orin-nano` | STT (speech-to-text) | 8001 | — |
| `orin-nano` | TTS (text-to-speech) | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

All services are declared `state: enabled` in `profile_infra.yaml`, meaning they start automatically on boot via systemd.

### Control Plane Wiring

The `lab-runner` on `ai-master` reaches each tier through the URLs defined in `config.py`. The routing flow:

1. A request arrives at `lab-runner` (via `web.py` or `runner.py`).
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` selects Tier-1 or Tier-2 based on task classification.
4. `history_budget.py` allocates context window space so the selected model's context limit is respected.
5. For knowledge-augmented prompts, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects retrieved chunks into the prompt.

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` with a three-state model per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Drift is computed by comparing `defined` vs. `detected`. When a node is unreachable (like `agx-orin` currently), drift is reported as `present` — the system knows the node *should* be active but cannot confirm it is.

The `inventory.json` is updated by a discovery process that probes each node and records hardware specs, OS version, Docker availability, and online/offline status with UTC timestamps.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. Models must fit entirely in VRAM (or unified memory) to run at full speed. |
| **GGUF** | A file format for storing quantized (compressed) large language models, used by the llama.cpp inference engine. |
| **llama-server** | The HTTP server component of llama.cpp that loads a GGUF model and exposes an OpenAI-compatible API. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG retrieval. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt before the LLM generates a response

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:18 AM EST.*
