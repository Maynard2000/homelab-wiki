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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined with role `tier-1-fast-tactician` and `bare-metal-inference`, running `llama-server` on port 8080 with model `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

Each inference tier runs `llama-server` as a **systemd service** (`llama-server.service`). The service ports and units per node:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | (router service) |
| `orin-nano` | STT | 8001 | (speech-to-text) |
| `orin-nano` | TTS | 8880 | (text-to-speech) |
| `orin-nano` | mapper | 8003 | (network mapper) |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

All three GPU nodes use **systemd** as their init system. The `ai-master` control plane also runs systemd. The `profile_infra.yaml` tracks **drift** between defined and detected states — currently `agx-orin` shows drift (`defined: active`, `detected: unreachable`), meaning it is offline or unreachable from the control plane.

The `inventory.json` file serves as the single source of truth for node metadata (hostname, IP, hardware specs, OS, Docker availability). The IaC repo at `~/homelab-iac` references this inventory and uses `profile_infra.yaml` to declare desired state. The `_wiki_planner.py` tool watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers RAG queries to keep documentation in sync with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized language models, used by `llama.cpp` and `llama-server`. |
| **IaC** | Infrastructure as Code — declaring desired server state in version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground LLM answers. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node or service. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of inference capability: Tier-0 is fast/lightweight triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning with the largest model. |
| **Control plane** | The orchestration layer (`lab-runner` on `ai-master`) that routes requests, gates capabilities, and manages context budgets across tiers. |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool (e.g., 30 GB on AGX Orin), unlike discrete-GPU desktops. |
| **Systemd** | The init system and service manager on most Linux distributions; used here to run and monitor `llama-server` and related services. |
| **`llama-server

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:57 AM EST.*
