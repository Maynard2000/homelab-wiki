# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids VRAM contention and lets each node specialize.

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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). The `maynard-Z170N-Gaming-5` node is defined with role `tier-1-fast-tactician` and `bare-metal-inference`, running `llama-server` on port 8080 with model `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, each with an `id` and `url`, allowing dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Service Map

| Host | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N-Gaming-5` | llama-server (Tier-1) | 8080 | — |

All inference services are managed via **systemd** units. The `profile_infra.yaml` tracks each service's `state` (enabled/disabled) and compares **defined** intent against **detected** reality to surface drift.

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected model's context limit is respected.
5. The RAG pipeline on `agx-orin:8002` retrieves relevant documents from Qdrant (`agx-orin:6333`) and injects them into the prompt.
6. The final request is dispatched to the appropriate `llama-server` endpoint.

### Node Status & Drift

Per `profile_infra.yaml`, `agx-orin` currently shows **drift: present** — its defined state is `active` but detected state is `unreachable`. The `inventory.json` confirms `agx-orin` is `offline` (last seen 2026-12-11). Both `orin-nano` and `maynard-Z170N-Gaming-5` show **drift: none** with active status. The IaC repo at `~/homelab-iac` uses `inventory.json` as the source of truth for node addresses and hardware specs, referenced via `${INVENTORY.*}` variable interpolation in `profile_infra.yaml`.

### Playbooks & Automation

The `_wiki_planner.py` tool defines watch-based automation: changes to `config.py`, `router_triage.py`, or `profile_infra.yaml` trigger re-evaluation of architecture documentation and RAG pipeline sync. The `sync_rag` process ensures the Qdrant vector store stays current with homelab knowledge.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU used to hold model weights and activations during inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into a prompt to ground the model's response. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **GGUF** | A file format for quantized large language models, commonly used with llama.cpp-based inference servers. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:10 AM EST.*
