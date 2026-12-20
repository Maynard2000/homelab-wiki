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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`. Environment-specific overrides live in a `.env` file loaded at startup via `python-dotenv`. Key configuration variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). The `maynard-Z170N-Gaming-5` node is defined with role `tier-1-fast-tactician` and `bare-metal-inference`, running `llama-server` on port 8080 with model `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable allows adding additional inference backends at runtime via a JSON array of `{id, url}` objects — useful for scaling without config changes.

## Deployment & Wiring

Each inference tier runs `llama-server` as a **systemd service**, ensuring automatic restart and boot-time activation:

| Node | Service | Port | Unit File |
|------|---------|------|-----------|
| `orin-nano` (`192.168.1.41`) | llama-server (Tier-0) | 8085 | llama-server.service |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | llama-server (Tier-1) | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | llama-server (Tier-2) | 8080 | llama-server.service |

Supporting services on `agx-orin`:

| Service | Port | Unit File |
|---------|------|-----------|
| Qdrant (vector DB) | 6333 | qdrant.service |
| raphael-rag | 8002 | raphael-rag.service |

Additional services on `orin-nano` include speech-to-text (port 8001), text-to-speech (port 8880), and a mapper service (port 8003).

The control plane on `ai-master` communicates with all tiers over the LAN using FQDNs (`orin-nano.home`, `z170n.home`, `agx-orin.home`). SSH access uses a dedicated key (`SSH_KEY_PATH`) with user `ubuntu`. The wiki planner (`_wiki_planner.py`) watches `config.py`, `profile_infra.yaml`, and `inventory.json` for changes, triggering RAG re-indexing when architecture definitions shift.

**Drift detection**: `profile_infra.yaml` tracks three states per node — `defined` (operator intent), `detected` (observed reality), and `future` (planned work). Currently `agx-orin` shows drift: defined as active but detected as unreachable (last seen 2026-12-11). The `maynard-Z170N-Gaming-5` node shows no drift — defined and detected states match.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **Q4_K_M / UD-IQ4_XS** | Quantization schemes that compress model weights to reduce memory usage at some quality cost. |
| **Control plane** | The orchestration layer that routes requests, gates capabilities, and manages context budgets. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast/cheap triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store before generating a response. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Drift** | Mismatch between defined intent and detected reality in infrastructure state tracking. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including the `.home` domain suffix. |
| **Unified memory** | Architecture (Jetson) where CPU and GPU share the same

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:23 PM EST.*
