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

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `inventory.json` is the machine-observed source of truth, refreshed by discovery probes.

Additional services on `orin-nano` include STT (port 8001), TTS (port 8880), and the network mapper (port 8003). The `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference endpoints, allowing horizontal scaling without code changes.

## Deployment & Wiring

Each inference node runs `llama-server` as a **systemd service** (`llama-server.service`). The service loads a GGUF model and exposes an OpenAI-compatible `/v1/chat/completions` endpoint on port 8080.

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | (router service) |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

The `lab-runner` on `ai-master` connects to all three tiers via HTTP. SSH access uses a dedicated key (`SSH_KEY_PATH`) and the `SSH_USER` variable (defaults to the current user or `ubuntu`). The IaC repo (`~/homelab-iac`) tracks drift between defined intent and detected reality — currently `agx-orin` shows drift (defined: active, detected: unreachable), while `maynard-Z170N` and `orin-nano` report no drift.

The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers RAG-backed documentation updates when changes are detected, keeping this wiki in sync with the live infrastructure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **llama-server** | The HTTP server from llama.cpp that serves GGUF models via an OpenAI-compatible API. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to improve accuracy. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **systemd** | The init system and service manager on most Linux distributions; manages background services. |
| **IaC** | Infrastructure as Code — declaring desired system state in version-controlled files rather than manual setup. |
| **Drift** | The difference between defined (intended) state and detected (actual) state in IaC. |
| **Control plane** | The orchestration layer that routes requests, gates capabilities, and manages context budgets. |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool (e.g., 30 GB on AGX Orin). |
| **Triage** | Quickly classifying a request to decide which tier/model should handle it. |
| **Quantization** | Reducing model precision (e.g., to Q4_K_M or IQ4_XS) to fit larger models in limited memory. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:42 PM EST.*
