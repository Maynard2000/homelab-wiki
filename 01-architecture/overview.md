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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`. This file loads environment variables from a `.env` file and exposes them as module-level constants. Key configuration entries:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coding model |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 deep model |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of LLM backends via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which defines each node's **roles**, **services**, and **drift status**. The file uses a three-state semantics model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

For example, `agx-orin` has `drift: present` because its defined status is `active` but detected status is `unreachable` — the node was last seen offline on 2026-12-11.

## Deployment & Wiring

Each inference tier runs a `llama-server` systemd unit. The service map across the three GPU nodes:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | `llama-server.service` |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

All three GPU nodes use **systemd** for service management. The `maynard-Z170N-Gaming-5` runs bare-metal (no Docker), while both Jetson nodes have Docker available but run inference natively.

The `ai-master` control plane connects to all tiers via their `.home` FQDNs. The `lab-runner` wiki planner (`_wiki_planner.py`) tracks architecture documentation through RAG queries and file watchers, ensuring wiki pages stay synchronized with infrastructure changes.

**Drift detection** is built into the profile system. When `profile_infra.yaml` detects a mismatch between defined and detected states (e.g., a service not running, a node unreachable), it flags `drift: present` for operator review. The `agx-orin` currently shows drift because it is offline — its Tier-2 model (`Qwen4-35B-A3B-UD-IQ4_XS`) is unavailable until the node comes back online.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp and llama-server. |
| **Q4_K_M** | A quantization scheme (4-bit K-quant, medium) that compresses model weights to reduce memory usage. |
| **UD-IQ4_XS** | An importance-weighted quantization variant (Ultra-Dense, IQ4 Extra-Small) for aggressive compression. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into the prompt context. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Triage** | Quickly classifying an incoming request to decide which tier (or model) should handle it. |
| **Control plane** | The orchestration layer (`lab-runner`) that routes, gates, and manages requests across inference tiers. |
| **Drift** | A mismatch between declared infrastructure intent (`defined`) and observed reality (`detected`). |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including the `.home` domain suffix. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — auxiliary AI services running on `orin-nano`. |
| **Unified memory** | A shared memory pool used by both CPU and GPU (as on Jetson devices), unlike discrete VRAM

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:28 PM EST.*
