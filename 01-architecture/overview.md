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

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference API |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference API |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without code changes.

Infrastructure intent is codified in `profile_infra.yaml`, which declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its current drift is `present` (status: unreachable as of last snapshot). The `maynard-Z170N-Gaming-5` node shows `drift: none` — its detected state matches defined intent exactly.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the three tiers:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | llama-server.service |
| `agx-orin` | llama-server | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |

### Systemd Units

On `agx-orin`, three services are declared `enabled` in `profile_infra.yaml`: `qdrant.service`, `raphael-rag.service`, and `llama-server.service`. The loaded model on `agx-orin:8080` is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a split GGUF requiring both shards). On `maynard-Z170N-Gaming-5`, `llama-server.service` runs on port 8080 with model `qwen2.5-coder-7b`.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 suffices.
3. If escalation is needed, `router_triage.py` selects Tier-1 or Tier-2 based on task classification.
4. `history_budget.py` trims context to fit the target model's window.
5. The request is dispatched to the appropriate `llama-server` endpoint via HTTP.
6. RAG context is fetched from `raphael-rag` (port 8002) and prepended when relevant.

### Infrastructure as Code

The `profile_infra.yaml` file serves as the single source of truth for node intent. It references `inventory.json` for live hardware specs and tracks three state dimensions per node: **defined** (operator intent), **detected** (observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected states. The `lab-runner` tooling (`_wiki_planner.py`) watches key files — `config.py`, `profile_infra.yaml`, `profile_user.yaml` — and triggers re-planning when changes are detected.

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T, x86_64 | 15 GB | none |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX, aarch64 | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N` (`192.168.1.40`) | i7-6700K, x86_64 | 15.1 GB | GTX 1080 Ti |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin, aarch64 | 30 GB | Orin (

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:26 AM EST.*
