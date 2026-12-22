# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson [AGX Orin](/glossary#agx-orin) (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory, with environment overrides loaded from a `.env` file. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs alongside **detected** (machine-observed) state. Drift is tracked as the delta between defined and detected — currently all three GPU nodes report `drift: none`.

Additional services on `orin-nano` include speech-to-text (port 8001), text-to-speech (port 8880), and a mapper service (port 8003). The `ai-master` node also hosts a PXE HTTP service on port 8081 for network boot provisioning.

## Deployment & Wiring

Each inference node runs `llama-server` as a systemd unit. The service topology:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | (inventory-defined) |
| `orin-nano` | router | 8085 | (inventory-defined) |

All three GPU nodes run Ubuntu (22.04.5 LTS for the Jetsons, 26.04.1 LTS for the Z170N) with systemd init. The `ai-master` control plane runs Ubuntu 26.04.1 LTS with Docker available for containerized tooling.

The `lab-runner` wiki planner (`_wiki_planner.py`) tracks file watchers that trigger documentation regeneration when source files change — watching `config.py`, `router_triage.py`, `profile_infra.yaml`, and `profile_user.yaml` among others. This ensures wiki pages stay synchronized with live infrastructure state.

Node discovery and inventory are managed through `inventory.json`, updated via automated probing (`live_util_probe.py`), which reports GPU utilization, CPU load, and service health. The `profile_infra.yaml` references this inventory via `${INVENTORY.*}` variable interpolation, keeping hardware specs and endpoints in a single source of truth.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — dedicated GPU memory. On Jetson boards, CPU and GPU share unified memory. |
| **AGX Orin** | NVIDIA Jetson AGX Orin — a developer kit with 30 GB unified memory and an Ampere-generation GPU, used here as the Tier-2 deep strategist. |
| **Orin NX** | NVIDIA Jetson Orin NX — a smaller form-factor module (~15 GB RAM) used for Tier-0 triage and auxiliary services. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient CPU/GPU inference. |
| **Q4_K_M / UD-IQ4_XS** | Quantization schemes — 4-bit weight compression variants that reduce VRAM usage at minimal quality cost. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt for better context. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server from llama.cpp that exposes an OpenAI-compatible API for running GGUF models. |
| **Control plane** | The orchestration layer (`lab-runner` on `ai-master`) that routes, gates, and budgets requests across tiers. |
| **Drift** | The difference between *defined* intent (in YAML) and *detected* reality (from probing). Zero drift = no config divergence. |
| **PXE** | Preboot Execution Environment — network boot protocol; `ai-master` serves boot images on port 8081. |
| **Capability gating** | A decision step that evaluates whether a prompt is simple enough for Tier-0 or needs escalation to Tier-1/2. |
| **History budget** | Context window management — allocating token limits across conversation history so large models don't overflow. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:02 AM EST.*
