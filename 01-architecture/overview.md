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
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `z170n.home` | Tier-1 inference URL |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference URL |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval endpoint |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

Infrastructure state is declared in `profile_infra.yaml`, which tracks each node's **defined** roles, **detected** running services, and **future** planned capabilities. Drift is computed by comparing defined intent against detected reality. For example, `agx-orin` currently shows drift: its defined status is `active` but detected status is `unreachable` (last seen offline 2026-12-11).

## Deployment & Wiring

### Service Ports

Each GPU node runs `llama-server` as a systemd unit. The port map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | Router (Tier-0) | 8085 | — |
| `orin-nano` (`192.168.1.41`) | STT | 8001 | — |
| `orin-nano` (`192.168.1.41`) | TTS | 8880 | — |
| `orin-nano` (`192.168.1.41`) | Mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` (`192.168.1.42`) | Qdrant | 6333 | qdrant.service |

### Systemd & Init

All three GPU nodes use **systemd** as their init system. The `profile_infra.yaml` declares service states as `enabled`, meaning they start on boot. The `maynard-Z170N` node runs bare-metal (Docker disabled), while both Jetson nodes have Docker available but run inference natively for maximum GPU access.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity — simple queries stay at Tier-0 (`orin-nano:8085`).
3. `router_triage.py` classifies the task; coding requests escalate to Tier-1 (`z170n.home:8080`), deep reasoning to Tier-2 (`agx-orin.home:8080`).
4. `history_budget.py` trims conversation context to fit the target model's window.
5. RAG context is fetched from `raphael-rag` (`agx-orin:8002`) which queries Qdrant (`agx-orin:6333`).

### Infrastructure as Code

The `homelab-iac` repository contains `inventory.json` (machine-observed node state) and `profile_infra.yaml` (operator-defined intent). Playbooks reference these files to configure services, verify drift, and manage deployments. The wiki planner (`_wiki_planner.py`) watches key config files and triggers RAG queries to keep documentation in sync with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, optimized for CPU/GPU hybrid inference with llama.cpp. |
| **llama-server** | The HTTP server component of llama.cpp that exposes an OpenAI-compatible API for running GGUF models. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings in the RAG pipeline. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt to improve answer accuracy. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture ordered by model size and capability: Tier-0 is fastest/smallest (triage), Tier-2 is largest/most capable (deep reasoning). |
| **Control plane** | The orchestration layer

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:32 PM EST.*
