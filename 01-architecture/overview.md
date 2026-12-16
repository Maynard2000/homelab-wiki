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
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined with role `tier-1-fast-tactician` and `bare-metal-inference`, running `llama-server` on port 8080 with model `qwen2.5-coder-7b`.

The `inventory.json` file provides machine-observed reality — hostname, IP, hardware specs, OS, Docker availability, and last-seen timestamps. The state semantics distinguish three categories: **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations).

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the architecture:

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

### Systemd & Infrastructure

All three GPU nodes use **systemd** as their init system. The `profile_infra.yaml` declares each service's unit name and state (`enabled`). The `agx-orin` node currently shows drift: its defined status is `active` but detected status is `unreachable` (last seen offline on 2026-12-11). The `maynard-Z170N-Gaming-5` node shows no drift — defined and detected states are both `active`.

### Control Plane Wiring

The `lab-runner` on `ai-master` reaches each tier through the URLs defined in `config.py`. The router triage flow is:

1. Incoming request hits `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. `router_triage.py` dispatches to `ROUTER_URL` (Tier-0), `Z170N_LLM_URL` (Tier-1), or `ORIN_LLM_URL` (Tier-2) as needed.
4. `history_budget.py` manages context window sizing per tier.
5. RAG context is fetched from `RAG_URL` (`agx-orin:8002`), backed by Qdrant on port 6333.

The `config.py` also supports an `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects) for adding additional inference backends without code changes.

### IaC & Drift Detection

The `homelab-iac` repository uses `profile_infra.yaml` as the authoritative intent file, sourced from `inventory.json`. The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `profile_user.yaml`) and triggers RAG queries to keep documentation in sync with infrastructure state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip, used to load model weights. Limited and non-expandable on most GPUs. |
| **GGUF** | A file format for storing large language model weights, optimized for use with `llama.cpp` and `llama-server`. |
| **llama-server** | An HTTP server built on `llama.cpp` that serves a GGUF model

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:03 PM EST.*
