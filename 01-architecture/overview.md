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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables and their defaults:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |
| `MAPPER_URL` | `http://orin-nano.home:8003` | Wiki mapper service |

The config also supports `EXTRA_LLM_NODES` — a JSON-encoded list of additional inference backends, each requiring an `id` and `url` key. This allows dynamic scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's **defined roles**, **detected state**, and **future plans**. For example, `agx-orin` is defined as `tier-2-deep-strategist` and `edge-ai-worker`, with future roles for `vision-inference` and `ml-offload`. The profile also records **drift** — currently `agx-orin` shows drift because it is defined as `active` but detected as `unreachable`.

## Deployment & Wiring

Each inference tier runs a `llama-server` systemd unit on port **8080** (or **8085** for the Tier-0 router). The full service map across the three GPU nodes:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | llama-server.service |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | llama-server.service |
| `agx-orin` | llama-server | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |

All three GPU nodes use **systemd** for service management. The `maynard-Z170N-Gaming-5` runs bare-metal (no Docker), while both Jetson nodes have Docker available but run inference natively. The `ai-master` control plane also uses systemd and has Docker enabled.

The `profile_infra.yaml` confirms that `maynard-Z170N-Gaming-5` has **no drift** — its defined state matches detected reality, with `qwen2.5-coder-7b` loaded on port 8080. The `agx-orin` has `Qwen4-35B-A3B-UD-IQ4_XS` loaded on port 8080 but is currently offline (last seen 2026-12-11).

SSH access uses the `SSH_USER` environment variable (defaults to the current user or `ubuntu`) with key-based authentication via `SSH_KEY_PATH`. The IaC repo lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where the model fetches relevant documents from a vector store before generating a response, improving factual accuracy. |
| **TTLA / TLA** | Triple/Two Letter Acronym — shorthand abbreviations like RAG or VRAM. |
| **IaC** | Infrastructure as Code — declaring server configs in version-controlled files (YAML/JSON) rather than manual setup. |
| **Drift** | The difference between what a system is *defined* to look like and what it *actually* looks like when probed. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages startup, restart, and logging of daemons. |
| **GGUF** | A file format for quantized (compressed) large language models used by the llama.cpp inference engine. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **STT** | Speech-to-Text — converting audio input into transcribed text. |
| **TTS** | Text-to-Speech — converting text output into spoken audio. |
| **Unified Memory** | A shared memory pool used by NVIDIA Jetson devices where CPU and GPU access the same RAM, unlike discrete GPUs with separate VRAM. |
| **Control Plane**

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:21 AM EST.*
