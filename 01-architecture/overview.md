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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `inventory.json` is the machine-observed truth — refreshed by discovery — and feeds into `profile_infra.yaml` via `${INVENTORY.*}` variable interpolation.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows hot-adding nodes without code changes.

## Deployment & Wiring

### Service Ports

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | — |

All GPU nodes use **systemd** for service management. The `profile_infra.yaml` tracks each service's `state` (enabled/running) and detects drift between defined intent and observed reality.

### Drift Detection

`profile_infra.yaml` maintains a three-state model per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Currently, `agx-orin` shows **drift: present** — its status is `unreachable` (last seen 2026-12-11), while its defined state is `active`. `maynard-Z170N` and `orin-nano` show **drift: none**, with detected roles matching defined roles.

### Model Loading

Each `llama-server` instance loads a single GGUF model at startup:

- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (multi-part GGUF)
- `maynard-Z170N` → `qwen2.5-coder-7b`
- `orin-nano` → `Qwen2.5-3B-Instruct-Q4_K_M.gguf`

The `lab-runner` on `ai-master` does not run inference itself. It acts as the orchestrator, calling the appropriate tier's `/v1/chat/completions` endpoint based on capability gating and router triage decisions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU. The limiting factor for model size. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — 4-bit compression methods that shrink model size at some quality cost. |
| **Tier** | A capability level in the architecture. Tier-0 is fastest/simplest; Tier-2 is deepest/slowest. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **Capability gating** | Logic that checks whether a prompt exceeds Tier-0's ability and needs escalation. |
| **Router triage** | Classification of incoming prompts to select the correct inference backend. |
| **History budget** | Allocation of context window tokens across conversation turns and tiers. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response. |
| **Qdrant** | An open-source vector database used to store and search embeddings for

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:49 PM EST.*
