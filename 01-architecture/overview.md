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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `get_extra_llm_nodes()` function reads `EXTRA_LLM_NODES` (a JSON array of `{id, url}` dicts) to support dynamic node addition without config changes.

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's **defined** roles, **detected** state, and **future** plans. Drift is computed by comparing defined vs. detected. For example, `agx-orin` currently shows drift: defined as `active` but detected as `unreachable` (last seen offline 2026-12-11).

## Deployment & Wiring

### Ports & Services

Each GPU node runs `llama-server` as a systemd unit. The control plane and auxiliary services use distinct ports:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | `llama-server.service` |
| `orin-nano` | STT (speech-to-text) | 8001 | — |
| `orin-nano` | TTS (text-to-speech) | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant vector DB | 6333 | `qdrant.service` |

All three inference nodes use systemd for service management. The `profile_infra.yaml` declares each service's unit name and state (`enabled`).

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity — simple queries stay at Tier-0.
3. `router_triage.py` classifies the task and selects the target tier.
4. `history_budget.py` allocates context window tokens for the chosen model.
5. The request is forwarded to the appropriate `llama-server` endpoint.
6. For knowledge-heavy tasks, `raphael-rag` queries Qdrant and injects retrieved context before inference.

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | None |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

The `ai-master` node has no GPU and serves purely as the control plane. The three GPU nodes each run inference within their VRAM envelope — the 3B model on Orin NX, the 7B coder on the 1080 Ti, and the 35B MoE model on the AGX Orin's 30 GB unified memory.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU used to hold model weights during inference. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient CPU/GPU inference. |
| **MoE** | Mixture of Experts — a model architecture where only a subset of parameters activates per token, allowing large total size with lower active compute (e.g., Qwen4-35B-A3B). |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt context. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **llama-server** | The HTTP server from llama.cpp that exposes an OpenAI-compatible API for running

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:49 PM EST.*
