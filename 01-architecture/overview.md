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
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its drift is currently `present` (status: unreachable, last seen 2026-12-11). `maynard-Z170N-Gaming-5` shows drift `none` — defined and detected states match.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference backends (each with `id` and `url`), parsed by `get_extra_llm_nodes()` in `config.py`. This allows hot-adding nodes without code changes.

## Deployment & Wiring

### Service Ports

Each GPU node runs `llama-server` as a systemd unit. The port map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | `llama-server.service` |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

Note that Tier-1 and Tier-2 both listen on port 8080 — they are differentiated by host address, not port. The Tier-0 router on `orin-nano` uses 8085 to avoid collision with local services.

### Systemd & IaC

All three GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml` under each node's `services.defined` block. The `state_semantics` in that file distinguish three layers:

- **defined**: operator-authored intent (authoritative).
- **detected**: machine-observed reality (read-only, refreshed by discovery).
- **future**: planned work, excluded from drift calculations.

Drift is computed by comparing `defined` vs. `detected`. Currently `agx-orin` shows drift (`defined: active`, `detected: unreachable`), meaning the node is offline but its services are expected to be running.

### Playbooks & Discovery

The `homelab-iac` repo (at `~/homelab-iac`) uses `inventory.json` as the single source of truth for node metadata (IP, MAC, hardware specs, OS, Docker availability). The `profile_infra.yaml` references inventory values via `${INVENTORY.<hostname>.<field>}` interpolation, keeping hardware specs DRY. The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers RAG queries to keep documentation in sync with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip, used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized (compressed) language models, used by llama.cpp. |
| **llama-server** | The HTTP server from llama.cpp that loads a GGUF model and exposes an OpenAI-compatible API. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings for RAG. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response, to ground answers in real data. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture: Tier-0 is the smallest/fastest model for triage; Tier-2 is the largest/deepest model for complex reasoning. |
| **Drift** | The difference between what is *defined* (intended) and what is *detected* (actual) on a node. |
| **IaC** | Infrastructure as Code — managing server configuration through

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:19 AM EST.*
