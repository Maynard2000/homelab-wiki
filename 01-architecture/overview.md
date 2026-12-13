# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** designed to deliver AI capabilities across heterogeneous hardware — from NVIDIA Jetson modules to a discrete-GPU desktop. The core design principle is **VRAM isolation**: each tier runs a model sized to its hardware's memory envelope, and a **control plane** (the `lab-runner`) routes requests to the appropriate tier based on task complexity.

| Tier | Role | Model | Hardware |
|------|------|-------|----------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.116`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.103`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.128`) |

The architecture is **asymmetric** because no single node can serve all workloads. The Jetson AGX Orin (30 GB unified memory) handles the largest model, the GTX 1080 Ti desktop handles mid-range coding tasks, and the Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

The control plane — `lab-runner` — sits logically on `ai-master` (`192.168.1.102`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333, also on `agx-orin`).

## Configuration & Components

### Inference Backends

Each tier runs a `llama-server` instance exposing an OpenAI-compatible `/v1` endpoint on port 8080. The model loaded on each node is pinned in `config.py` and confirmed by `profile_infra.yaml`:

| Node | Model File | Port |
|------|-----------|------|
| `orin-nano` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | 8080 |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | 8080 |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | 8080 |

The Tier-2 model uses **UD-IQ4_XS quantization** split across two GGUF shards (`00001-of-00002`), a format that compresses a 35B-parameter MoE model into the AGX Orin's 30 GB unified memory budget.

### Control Plane URLs

`config.py` defines the routing topology via environment variables with sensible defaults:

| Variable | Default Target | Purpose |
|----------|---------------|---------|
| `ROUTER_URL` | `orin-nano:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `maynard:103:8080/v1` | Tier-1 coding endpoint |
| `ORIN_LLM_URL` | `agx-orin:8080/v1` | Tier-2 deep reasoning |
| `RAG_URL` | `agx-orin:8002` | RAG retrieval API |

Additional service endpoints on `orin-nano` include speech-to-text (port 8001), text-to-speech (port 8880), and a mapper service (port 8003). The `agx-orin` also exposes a vision endpoint on port 8082 (planned/future).

### Supporting Services

- **Qdrant** (`agx-orin`, port 6333): vector database for RAG embeddings.
- **raphael-rag** (`agx-orin`, port 8002): retrieval-augmented generation pipeline that queries Qdrant and injects context into prompts.
- **Mapper** (`orin-nano`, port 8003): infrastructure mapping service.

### Infrastructure-as-Code

`profile_infra.yaml` declares each node's roles, services, and expected state using a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

All three inference nodes currently show `drift: none`, meaning defined state matches detected state.

## Deployment & Wiring

### Ports & Network Map

| Host | Service | Port |
|------|---------|------|
| `orin-nano` (`192.168.1.116`) | llama-server (Tier-0) | 8080 |
| `orin-nano` | Router triage | 8085 |
| `orin-nano` | STT | 8001 |
| `orin-nano` | TTS | 8880 |
| `orin-nano` | Mapper | 8003 |
| `maynard` (`192.168.1.103`) | llama-server (Tier-1) | 8080 |
| `agx-orin` (`192.168.1.128`) | llama-server (Tier-2) | 8080 |
| `agx-orin` | raphael-rag | 8002 |
| `agx-orin` | Qdrant | 6333 |

### Systemd Units

Each inference node runs `llama-server.service` as a systemd unit (state: `enabled`). On `agx-orin`, Qdrant and raphael-rag also run as dedicated systemd services (`qdrant.service`, `raphael-rag.service`). All nodes use `systemd` as their init system.

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space before dispatch.
5. The request hits the target `llama-server` via its `/v1/chat/completions` endpoint.
6. RAG context is optionally injected via `raphael-rag` before inference.

### Playbooks & Automation

The `lab-runner` toolset includes `_wiki_planner.py`, which defines wiki subjects with associated RAG queries and file watches. Infrastructure changes are tracked through `inventory.json` (auto-discovered node metadata) and `profile_infra.yaml` (operator intent). The `curate_wiki.py` tool regenerates documentation from these sources.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU. In Jetson devices, CPU and GPU share unified memory. |
| **MoE** | Mixture of Experts — a model architecture where only a subset of parameters activates per token, enabling large models with smaller active compute. |
| **GGUF** | A model file format

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:22 AM EST.*
