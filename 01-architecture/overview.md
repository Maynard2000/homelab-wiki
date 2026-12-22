# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory, with environment overrides loaded from a `.env` file. The key configuration variables are:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

Infrastructure state is declared in `profile_infra.yaml`, which tracks each node's defined roles, services, and drift status. The file uses a three-state semantics model: **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations). All three GPU nodes currently show `drift: none`, meaning detected state matches defined intent.

The `inventory.json` file provides the authoritative node registry with hardware specs, IP addresses, OS details, and online status. The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers documentation updates when changes are detected.

## Deployment & Wiring

Each inference node runs `llama-server` as a systemd service. The port and service assignments are:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | (inventory-defined) |
| `orin-nano` | router | 8085 | (inventory-defined) |

The `orin-nano` node additionally hosts auxiliary services: STT (speech-to-text) on port 8001, TTS (text-to-speech) on port 8880, and the mapper service on port 8003. A vision endpoint is planned on `agx-orin` port 8082 (future state).

The control plane on `ai-master` communicates with all tiers via HTTP. The `ROUTER_URL` points to `orin-nano:8085` for triage dispatch, while `ORIN_LLM_URL` and `Z170N_LLM_URL` provide direct access to Tier-2 and Tier-1 inference respectively. SSH access uses a configurable `SSH_USER` and key path for remote management.

The `profile_infra.yaml` references an `iac_repo` at `~/homelab-iac` with an `inventory_source` at `~/homelab-iac/inventory.json`, indicating that infrastructure-as-code playbooks and Ansible inventories drive deployment. The wiki planner watches for changes to `profile_user.yaml`, `README.md`, and `config.py` to keep documentation synchronized with live state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU. Limited capacity makes it the primary constraint for model size. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp and llama-server. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context before inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **Triage** | Quickly classifying an incoming request to decide which tier or service should handle it. |
| **Drift** | The difference between defined (intended) infrastructure state and detected (actual) state. Zero drift means the system matches its specification. |
| **Control Plane** | The orchestration layer that routes requests, gates capabilities, and manages context budgets — here, `lab-runner` on `ai-master`. |
| **Unified Memory** | A shared memory pool used by NVIDIA Jetson devices where CPU and GPU access the same RAM, unlike discrete GPUs with separate VRAM. |
| **Systemd** | The init system and service manager on most Linux distributions; each inference service runs as a systemd unit for automatic startup and restart. |
| **IaC** | Infrastructure as Code — declaring server configuration in version-controlled files (YAML, JSON) rather than manual setup. |
| **IQ4_XS** | A quantization scheme (importance-matrix 4-bit extra-small) that compresses model weights to reduce memory usage with minimal quality loss. |
| **Q4_K_M** | A 4-bit K-quantization medium variant — a common GGUF quantization balancing size and quality. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:56 AM EST.*
