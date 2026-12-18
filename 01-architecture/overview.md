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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its drift is currently `present` (status: unreachable). `maynard-Z170N-Gaming-5` shows zero drift — defined and detected states match.

### Service Topology

Each inference node runs `llama-server` as a systemd unit. The control plane on `ai-master` communicates with these backends over HTTP. Additional services on `orin-nano` include STT (port 8001), TTS (port 8880), and the mapper (port 8003). The `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference endpoints for horizontal scaling.

## Deployment & Wiring

### Ports & Endpoints

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `orin-nano` | Router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

### Systemd & IaC

All GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml` and managed via Ansible playbooks in `homelab-iac`. The `inventory.json` file serves as the single source of truth for node metadata (hostname, IP, hardware specs, Docker availability, MAC address). The IaC repo references this inventory via `${INVENTORY.<hostname>.<field>}` variable interpolation.

### Drift Detection

The `profile_infra.yaml` tracks three states per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected. Currently `agx-orin` shows drift (defined: active, detected: unreachable), while `maynard-Z170N-Gaming-5` and `orin-nano` show no drift.

### Model Loading

From `profile_infra.yaml` status blocks:

- `agx-orin` loads `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080 (multi-part GGUF).
- `maynard-Z170N-Gaming-5` loads `qwen2.5-coder-7b` on port 8080.
- `orin-nano` runs the router on port 8085 with `Qwen2.5-3B-Instruct-Q4_K_M.gguf`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp and llama-server. |
| **IaC** | Infrastructure as Code — managing server configuration through declarative files (YAML, Ansible) rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground model output. |
| **Qdrant** | An open-source vector database used here to store and query embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server component of llama.cpp that serves GGUF models via an OpenAI-compatible API. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). |
| **Control Plane** | The orchestration layer (`lab-runner`) that routes, gates, and budgets requests across inference tiers. |
| **Capability Gate** | A decision function that evaluates whether a prompt

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:56 PM EST.*
