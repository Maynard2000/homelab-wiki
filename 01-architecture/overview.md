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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root via `python-dotenv`. Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The config also supports `EXTRA_LLM_NODES` — a JSON-encoded list of additional inference backends, each requiring an `id` and `url` key. This allows hot-adding nodes without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which references `inventory.json` as its source of truth. Each node's roles, services, and hardware specs are defined there with a three-state model: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected states.

## Deployment & Wiring

Each inference tier runs `llama-server` as a systemd unit. The service topology:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | systemd |
| `orin-nano` | STT | 8001 | systemd |
| `orin-nano` | TTS | 8880 | systemd |
| `orin-nano` | mapper | 8003 | systemd |
| `maynard-Z170N` | llama-server | 8080 | systemd |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |

All three GPU nodes use `systemd` for service management. The `agx-orin` node currently shows **drift** — its defined state is `active` but detected state is `unreachable` (last seen offline 2026-12-11). The `maynard-Z170N` node is confirmed active with `qwen2.5-coder-7b` loaded on port 8080. The `orin-nano` runs Ubuntu 22.04.5 on aarch64 with Docker enabled.

The `lab-runner` on `ai-master` communicates with all tiers over the LAN via HTTP. SSH access uses a configurable `SSH_USER` and key path. The PXE boot service (`PXE_HTTP_PORT` 8081) also runs locally on `ai-master` for provisioning new nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **Asymmetric** | Describing a system where components differ in capacity or role by design, not by accident. |
| **Control plane** | The orchestration layer that decides which node handles a request, separate from the inference nodes themselves. |
| **Capability gating** | A check that determines whether a prompt is simple enough for a small model or needs escalation to a larger one. |
| **Router triage** | Classifying incoming prompts by complexity and dispatching them to the appropriate tier. |
| **History budget** | Allocating context window tokens across conversation turns so long chats don't overflow a tier's limits. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt context. |
| **Qdrant** | An open-source vector database used to store and query embeddings for the RAG pipeline. |
| **GGUF** | A file format for quantized language models optimized for `llama.cpp` inference. |
| **llama-server** | The HTTP server from `llama.cpp` that loads a GGUF model and exposes an OpenAI-compatible API. |
| **Unified memory** | Architecture (used by Jetson devices) where CPU and GPU share the same physical RAM pool, unlike discrete GPUs with separate VRAM. |
| **Drift** | The difference between declared intent (defined state) and observed reality (detected state) in infrastructure management. |
| **PXE** | Preboot Execution Environment — network-based booting used to provision new machines without physical media. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech — voice interface services running on `orin-nano`. |
| **`.env` file** | A plain-text file of `KEY=VALUE` pairs loaded at runtime to configure a service without code changes. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:13 AM EST.*
