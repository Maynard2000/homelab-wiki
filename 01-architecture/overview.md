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
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-shard) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |
| `MAPPER_URL` | `http://orin-nano.home:8003` | Network mapper service |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/…` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/…` | Text-to-speech |

The `get_extra_llm_nodes()` function in `config.py` supports dynamic node discovery via the `EXTRA_LLM_NODES` JSON environment variable, allowing additional inference backends to be registered at runtime without config file edits.

### Infrastructure Profile (`profile_infra.yaml`)

The `homelab-iac` repository maintains a declarative profile (`profile_infra.yaml`) that tracks each node's **defined** roles, **detected** state, and **future** plans. This enables drift detection — for example, `agx-orin` currently shows `drift: present` because its defined status is `active` but detected status is `unreachable` (last seen offline 2026-12-11).

Each node entry declares:

- **Roles**: e.g., `tier-2-deep-strategist`, `edge-ai-worker` for `agx-orin`; `tier-1-fast-tactician`, `bare-metal-inference` for `maynard-Z170N-Gaming-5`.
- **Services**: name, port, systemd unit, and desired state.
- **Loaded models**: what's actually resident in memory at runtime.

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant vector DB | 6333 | `qdrant.service` |
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N-Gaming-5` | llama-server (Tier-1) | 8080 | `llama-server.service` |

All inference nodes run **systemd** services. The `maynard-Z170N-Gaming-5` runs bare-metal (no Docker), while `agx-orin` and `orin-nano` have Docker available but inference services run as native systemd units.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window tokens for the chosen tier.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`:6333`) and injects retrieved context.

### Playbooks & IaC

The `homelab-iac` repository drives configuration through Ansible playbooks referenced in `profile_infra.yaml`. The `inventory.json` file serves as the single source of truth for node addresses, hardware specs,

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:49 PM EST.*
