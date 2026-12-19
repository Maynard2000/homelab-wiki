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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`. This file loads environment variables from a `.env` file and exposes them as Python constants. Key configuration groups:

### Inference Endpoints

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-...gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference URL |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference URL |

### Auxiliary Services

| Service | Host | Port |
|---------|------|------|
| RAG (`raphael-rag`) | `agx-orin` | 8002 |
| Qdrant vector DB | `agx-orin` | 6333 |
| STT (speech-to-text) | `orin-nano` | 8001 |
| TTS (text-to-speech) | `orin-nano` | 8880 |
| Mapper | `orin-nano` | 8003 |
| Vision | `agx-orin` | 8082 |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of LLM backends via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without config file edits.

### Infrastructure Profile (`profile_infra.yaml`)

The IaC profile declares each node's **defined roles**, **detected state**, and **future plans**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with future plans for `vision-inference` and `ml-offload`. The profile tracks **drift** — currently `agx-orin` shows drift (defined as active, detected as unreachable), while `maynard-Z170N-Gaming-5` and `orin-nano` show no drift.

## Deployment & Wiring

### Ports & systemd Units

Each inference node runs `llama-server` as a systemd service. The declared units and ports from `profile_infra.yaml`:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | (detected running) |
| `orin-nano` | router | 8085 | (inferred from `ROUTER_URL`) |

All services on `agx-orin` are declared `state: enabled` in the profile, meaning they start on boot via systemd. The `maynard-Z170N-Gaming-5` node runs bare-metal (Docker is `false` in inventory), while `agx-orin` and `orin-nano` both have Docker enabled.

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is forwarded to the appropriate `llama-server` endpoint (port 8080 on the target node, or 8085 for Tier-0 routing).
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects retrieved context.

### Playbooks & IaC

The `lab-runner/tools/_wiki_planner.py` defines wiki subjects with associated RAG queries and file watches. Infrastructure changes are tracked through `profile_infra.yaml` with `inventory.json` as the source of truth. The state semantics distinguish between **defined** (operator-authored intent), **detected** (machine-

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:12 AM EST.*
