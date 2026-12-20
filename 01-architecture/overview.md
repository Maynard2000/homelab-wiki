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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`. This file reads from a `.env` file and provides sensible defaults for every endpoint.

### Model Identifiers

| Tier | Config Key | Model Path / ID |
|------|-----------|-----------------|
| Tier-0 | `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| Tier-2 | `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The Tier-2 model is a multi-part GGUF (two shards), reflecting its size relative to the AGX Orin's 30 GB unified memory pool.

### Service Endpoints

Each tier exposes an OpenAI-compatible API. The `config.py` file maps every URL:

| Service | Host | Port | Config Key |
|---------|------|------|------------|
| Tier-0 router | `orin-nano.home` | 8085 | `ROUTER_URL` |
| Tier-1 LLM | `z170n.home` | 8080 | `Z170N_LLM_URL` |
| Tier-2 LLM | `agx-orin.home` | 8080 | `ORIN_LLM_URL` |
| RAG API | `agx-orin.home` | 8002 | `RAG_URL` |
| Qdrant vector DB | `agx-orin.home` | 6333 | *(internal)* |
| Vision model | `agx-orin.home` | 8082 | `VISION_URL` |
| STT (speech-to-text) | `orin-nano.home` | 8001 | `STT_URL` |
| TTS (text-to-speech) | `orin-nano.home` | 8880 | `TTS_URL` |
| Mapper | `orin-nano.home` | 8003 | `MAPPER_URL` |

The `orin-nano` node doubles as a **multi-service edge node**: it runs the Tier-0 inference model, the router endpoint, speech services, and the network mapper. This is possible because its workloads are lightweight and non-contending.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` declares the **defined state** for each node — its roles, services, and expected models. The `lab-runner` uses this to detect **drift** (mismatches between defined intent and observed reality). For example, `agx-orin` currently shows `drift: present` because its status is `unreachable` while its defined state is `active`.

Each node's roles are declared explicitly:

- `agx-orin`: `tier-2-deep-strategist`, `edge-ai-worker`
- `maynard-Z170N-Gaming-5`: `tier-1-fast-tactician`, `bare-metal-inference`
- `orin-nano`: Tier-0 triage and auxiliary services

Future roles (e.g., `vision-inference`, `ml-offload` on `agx-orin`) are declared under `future:` and excluded from drift calculations.

## Deployment & Wiring

### Ports & systemd Units

All inference backends run as `llama-server` systemd units. The `profile_infra.yaml` declares the unit name and port for each:

| Node | Unit | Port | State |
|------|------|------|-------|
| `agx-orin` | `llama-server.service` | 8080 | enabled |
| `agx-orin` | `raphael-rag.service` | 8002 | enabled |
| `agx-orin` | `qdrant.service` | 6333 | enabled |
| `maynard-Z170N` | `llama-server.service` | 8080 | enabled |

The `orin-nano` node runs additional services (router on 8085, STT on 8001, TTS on 8880, mapper on 8003) alongside its Tier-0 inference workload.

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space across the conversation history.
5. The RAG pipeline (`raphael-rag` on `agx-orin:8002`) retrieves relevant documents from Qdrant before the final inference call.

### SSH & Node Access

The `config.py` uses `SSH_USER` (defaults to the current user or `ubuntu`) and `SSH_KEY_PATH` for remote node management. Hostnames resolve via `.home` FQDNs (e.g., `agx-orin.home`, `orin-nano.home`), backed by Pi-hole DNS at `192.168.1.2`.

### Extensibility

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (a JSON array of `{id, url}` objects), allowing additional inference backends to be registered without modifying core configuration. This supports scaling the architecture with new GPU nodes as they come online.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:29 PM EST.*
