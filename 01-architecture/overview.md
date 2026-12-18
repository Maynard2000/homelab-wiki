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
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `qdrant` (port 6333), and `raphael-rag` (port 8002). The `inventory.json` file provides machine-discovered hardware specs (RAM, GPU, OS, Docker availability) refreshed by periodic discovery.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference endpoints, allowing dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | systemd |
| `orin-nano` | STT (speech-to-text) | 8001 | systemd |
| `orin-nano` | TTS (text-to-speech) | 8880 | systemd |
| `orin-nano` | mapper | 8003 | systemd |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | systemd |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant vector DB | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |

All inference backends expose an OpenAI-compatible `/v1/chat/completions` API, allowing `lab-runner` to treat them interchangeably via the `router_triage.py` dispatcher.

### Systemd & Drift Detection

Each node's services are managed as **systemd units** (Ubuntu 22.04/26.04). The `profile_infra.yaml` tracks three states per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work, excluded from drift calculations.

When `defined` ≠ `detected`, drift is flagged. For example, `agx-orin` currently shows `drift: present` because its status is `unreachable` (last seen offline on 2026-12-11), while its defined state is `active`.

### Playbooks & IaC

The `homelab-iac` repository contains `profile_infra.yaml` and `inventory.json` as the source of truth. The `lab-runner` tools (including `_wiki_planner.py`) reference these files to plan wiki generation, sync RAG context, and validate service state. The wiki planner watches `config.py`, `profile_infra.yaml`, and `inventory.json` for changes, triggering regeneration of architecture documentation pages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, reducing VRAM usage at some quality cost. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to improve accuracy. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **Triage** | Quickly classifying a request to decide which tier (model) should handle it. |
| **Drift** | A mismatch between what the operator *defined* (intended state) and what the machine *detected* (actual state). |
| **IaC** | Infrastructure as Code — declaring server configs in version-controlled files rather than manual setup. |
| **Control Plane** | The orchestration layer (`lab-runner`) that routes requests, gates capabilities, and manages context budgets. |
| **Unified Memory** | On Jetson devices, CPU and GPU share the same physical RAM pool (e.g., 30 GB on AGX Orin). |
| **Systemd** | The init system and service manager on most Linux distributions

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:43 AM EST.*
