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
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The config also supports `EXTRA_LLM_NODES` — a JSON-encoded list of additional inference endpoints, each requiring an `id` and `url` key. This allows dynamic scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which references `inventory.json` as its source of truth. The profile uses a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work, excluded from drift calculations.

Drift is computed by comparing `defined` vs. `detected` states. For example, `agx-orin` currently shows `drift: present` because its defined status is `active` but detected status is `unreachable` (last seen offline on 2026-12-11).

## Deployment & Wiring

Each tier node runs `llama-server` as a systemd service. The service topology:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | (detected running) |
| `orin-nano` | router | 8085 | (via `ROUTER_URL`) |

Additional services on `orin-nano` include STT (port 8001), TTS (port 8880), and the mapper (port 8003). The `ai-master` control plane has no GPU and communicates with all tiers over the LAN via HTTP.

**Role assignments** (from `profile_infra.yaml`):

- `agx-orin`: `tier-2-deep-strategist`, `edge-ai-worker`. Future roles: `vision-inference`, `ml-offload`.
- `maynard-Z170N-Gaming-5`: `tier-1-fast-tactician`, `bare-metal-inference`. Future role: `code-scout`.
- `orin-nano`: registered and active, running Tier-0 triage.

The loaded model on `agx-orin` is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a multi-part GGUF quantization). The `maynard-Z170N-Gaming-5` reports `qwen2.5-coder-7b` as its active model with no drift.

All nodes use `systemd` as init (except Alpine-based infra nodes which use `openrc`). SSH access is configured via `SSH_USER` and `SSH_KEY_PATH` in `config.py`, defaulting to the current user.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp and llama-server. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, trading minor accuracy for large memory savings. |
| **llama-server** | The HTTP inference server from llama.cpp that serves GGUF models via an OpenAI-compatible API. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground responses. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Control plane** | The orchestration layer (here, `lab-runner` on `ai-master`) that routes, gates, and budgets requests across tiers. |
| **Capability gate** | A decision module that evaluates whether a prompt can be handled locally or must escalate to a larger model. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) in infrastructure state. |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool, so total RAM equals available VRAM. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech — audio

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:27 PM EST.*
