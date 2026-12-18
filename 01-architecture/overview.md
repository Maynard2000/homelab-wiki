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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status currently shows `unreachable` (drift: present). The `maynard-Z170N-Gaming-5` node is fully aligned — defined and detected roles match, with `qwen2.5-coder-7b` confirmed loaded on port 8080.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without config file edits.

## Deployment & Wiring

Each inference tier runs `llama-server` as a **systemd service** (`llama-server.service`). The service topology:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `orin-nano` | router | 8085 | (via config) |
| `orin-nano` | STT | 8001 | (via config) |
| `orin-nano` | TTS | 8880 | (via config) |
| `orin-nano` | mapper | 8003 | (via config) |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

All three GPU nodes run **Ubuntu** (22.04.5 LTS for Jetsons, 26.04.1 LTS for x86_64) with **systemd** as init. The `ai-master` control plane also uses Ubuntu 26.04.1 with systemd and Docker enabled.

The `lab-runner` wiki planner (`_wiki_planner.py`) tracks which source files to watch for each documentation page — for this architecture page, it monitors `profile_infra.yaml`, `config.py`, `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, and `runner.py`. Changes to these files trigger RAG-indexed wiki updates.

**Current drift note**: `agx-orin` (Tier-2) is reported **offline** in `inventory.json` (last seen 2026-12-11) and `unreachable` in `profile_infra.yaml`. The Tier-2 deep strategist is currently unavailable; requests requiring escalation to that tier will fail until the node is restored.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. Models must fit entirely in VRAM to run at full speed. |
| **GGUF** | A file format for storing large language models optimized for CPU/GPU inference with `llama.cpp`. |
| **llama-server** | The HTTP server built into `llama.cpp` that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **RAG** | Retrieval-Augmented Generation — a technique where the model fetches relevant documents from a vector store before answering, improving accuracy. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Triage** | Quickly classifying a request to decide which tier (and model) should handle it — cheap and fast at Tier-0. |
| **Drift** | A mismatch between the *defined* (intended) state in IaC and the *detected* (actual) state on the machine. |
| **IaC** | Infrastructure as Code — declaring desired system state in version-controlled files (YAML/JSON) rather than manual setup. |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool, so "VRAM" is the total system memory minus OS overhead. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — voice input and output services running on `orin-nano`. |
| **Control plane** | The orchestration layer (`

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:41 PM EST.*
