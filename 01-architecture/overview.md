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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`. This file loads environment variables from a `.env` file and exposes them as Python constants consumed by every module in the runner.

### Key Configuration Variables

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-...gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

Additional service URLs include `VISION_URL` (port 8082 on `agx-orin`), `STT_URL` (speech-to-text, port 8001 on `orin-nano`), `TTS_URL` (text-to-speech, port 8880 on `orin-nano`), and `MAPPER_URL` (port 8003 on `orin-nano`). The `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, each with an `id` and `url`, allowing dynamic scaling without code changes.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` defines each node's **defined roles**, **detected state**, and **future plans**. This three-state model (defined / detected / future) enables drift detection: if a node's detected state diverges from its defined intent, the drift flag is raised.

For example, `agx-orin` is currently showing `drift: present` — its status is `defined: active` but `detected: unreachable` (last seen offline on 2026-12-11). The `maynard-Z170N-Gaming-5` shows `drift: none`, with its detected state matching its defined role as `tier-1-fast-tactician`.

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

## Deployment & Wiring

### Ports & Services

Each inference node runs `llama-server` as a systemd unit. The service topology is:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | llama-server.service |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | llama-server.service |
| `agx-orin` | llama-server | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | qdrant | 6333 | qdrant.service |
| `agx-orin` | vision-model | 8082 | on-demand |

All three inference nodes use systemd for service management. The `agx-orin` additionally runs Qdrant as a persistent vector database service, and `raphael-rag` as the retrieval-augmented generation API layer.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request.
3. `router_triage.py` classifies the prompt and selects the target tier.
4. `history_budget.py` allocates context window space for the chosen tier.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs defined in `config.py`.
6. For knowledge-intensive queries, `raphael-rag` on `agx-orin` queries Qdrant (port 6333) and returns relevant context before inference.

### Drift Monitoring

The `profile_infra.yaml` state semantics enforce a clear separation: **defined** is operator-authored intent (authoritative), **detected** is machine-observed reality (read-only, refreshed by discovery), and **future** is planned work excluded from drift calculations. This allows the homelab to track whether

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:27 AM EST.*
