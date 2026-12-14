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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The infrastructure profile (`profile_infra.yaml`) declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status currently shows `unreachable` (drift: present). The `maynard-Z170N-Gaming-5` node is fully active with no drift, running `qwen2.5-coder-7b` on port 8080.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

Each inference tier runs `llama-server` as a **systemd service** (`llama-server.service`). The service ports and units per node:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` (`192.168.1.42`) | qdrant | 6333 | `qdrant.service` |
| `orin-nano` (`192.168.1.41`) | router | 8085 | (via config) |
| `orin-nano` (`192.168.1.41`) | STT | 8001 | (via config) |
| `orin-nano` (`192.168.1.41`) | TTS | 8880 | (via config) |
| `orin-nano` (`192.168.1.41`) | mapper | 8003 | (via config) |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | `llama-server.service` |

The `lab-runner` on `ai-master` connects to all tiers via HTTP. SSH access uses `SSH_USER` (defaults to current user) and a configured key path. The wiki planner (`_wiki_planner.py`) watches `config.py`, `router_triage.py`, and `profile_infra.yaml` for changes, triggering documentation updates when architecture-relevant files are modified.

**Drift detection** is built into the profile system: `profile_infra.yaml` compares `defined` (operator intent) against `detected` (machine-observed reality). When `agx-orin` shows `drift: present`, it means the node is unreachable or its running state diverges from the declared configuration. The `future` field tracks planned additions (e.g., `vision-inference` and `ml-offload` on `agx-orin`) that are excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4-bit precision, reducing memory usage at some quality cost. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast/cheap triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning with the largest model. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **Capability gate** | Logic that evaluates whether a prompt exceeds Tier-0's ability and needs escalation. |
| **Router triage** | Classification logic that dispatches prompts to the correct inference backend. |
| **History budget** | A mechanism that allocates context window tokens across tiers to avoid overflow. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground model responses. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:04 PM EST.*
