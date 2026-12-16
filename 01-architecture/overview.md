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

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `inventory.json` provides machine-observed reality — hardware specs, OS, IP, and online status — refreshed by discovery.

An extension mechanism exists via `EXTRA_LLM_NODES`: a JSON-encoded environment variable that lets you register additional inference endpoints at runtime without editing config. Each entry needs an `id` and `url` key.

## Deployment & Wiring

### Service Ports

Each GPU node runs `llama-server` (the llama.cpp HTTP server) on port **8080** by default. The Tier-0 node additionally exposes a router on port **8085**, speech-to-text on **8001**, text-to-speech on **8880**, and the mapper service on **8003**.

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8080 | llama-server.service |
| `orin-nano` | Router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | llama-server.service |
| `agx-orin` | llama-server (Tier-2) | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |

### Systemd Units

All three GPU nodes use **systemd** as their init system. Each inference backend runs as a dedicated systemd service (`llama-server.service`), ensuring models load at boot and restart on failure. The `agx-orin` additionally runs `raphael-rag.service` and `qdrant.service` as enabled units.

### Drift & Status

`profile_infra.yaml` tracks three states per node: **defined** (operator intent), **detected** (observed reality), and **future** (planned). Drift is flagged when defined and detected diverge. Currently `agx-orin` shows drift — it is defined as active but detected as unreachable (last seen offline). `maynard-Z170N` and `orin-nano` show no drift.

### Playbooks & IaC

The `homelab-iac` repository holds `profile_infra.yaml` and `inventory.json`. The `lab-runner` tools (including `_wiki_planner.py`) reference these files to plan wiki updates and service discovery. The wiki planner watches `config.py`, `profile_infra.yaml`, and `README.md` for changes, triggering RAG queries to keep documentation in sync with infrastructure state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground model output. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server built into llama.cpp that serves GGUF models via an OpenAI-compatible API. |
| **Drift** | A mismatch between what is *defined* (intended state) and what is *detected* (actual observed state) on a node. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request, without running inference itself. |
| **Unified memory** | Memory architecture (used by Jetson

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:35 AM EST.*
