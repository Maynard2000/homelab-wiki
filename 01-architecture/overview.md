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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status currently shows `unreachable` (drift: present). The `maynard-Z170N-Gaming-5` node shows zero drift — its defined and detected states match exactly.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, each with an `id` and `url`, parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

Each inference node runs `llama-server` as a systemd service. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

All three GPU nodes use `systemd` for service management. The `agx-orin` Tier-2 model is a multi-part GGUF (`00001-of-00002`), requiring both shards present at `/opt/models/UD-IQ4_XS/`. The Tier-0 model is a single quantized file at `/opt/models/`.

The `lab-runner` on `ai-master` communicates with all tiers over the LAN using FQDNs (`orin-nano.home`, `z170n.home`, `agx-orin.home`) resolved via the local DNS infrastructure. SSH access uses a dedicated key (`SSH_KEY_PATH`) with a configurable `SSH_USER`.

The wiki planner (`_wiki_planner.py`) tracks architecture documentation through RAG queries and file watchers, ensuring that changes to `config.py`, `router_triage.py`, or `profile_infra.yaml` trigger documentation updates for the relevant architecture and service pages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized large language models, designed for use with `llama.cpp`. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, trading minor accuracy for large memory savings. |
| **Tier** | A level in the inference hierarchy; Tier-0 is fastest/lightest, Tier-2 is slowest/most capable. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to improve accuracy. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server from `llama.cpp` that loads a GGUF model and exposes an OpenAI-compatible API. |
| **Drift** | A mismatch between a node's *defined* (intended) state and its *detected* (actual) state in `profile_infra.yaml`. |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool, so total RAM equals available VRAM. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including the `.home` domain suffix. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech services running on `orin-nano`. |
| **Asymmetric** | Describing an architecture where nodes differ in capability, memory, and role rather than being identical clones. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:56 PM EST.*
