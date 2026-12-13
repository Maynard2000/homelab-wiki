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

Each tier runs a `llama-server` instance (from llama.cpp) exposing an OpenAI-compatible `/v1` API on port **8080**. The model loaded per node is pinned in `config.py` and confirmed in `profile_infra.yaml`:

| Node | Model File | Port |
|------|-----------|------|
| `orin-nano` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | 8080 |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | 8080 |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | 8080 |

All three are managed as **systemd units** (`llama-server.service`) and reported as `state: running` with zero drift between defined and detected state.

### Control Plane URLs

The `config.py` file centralises all endpoint URLs via environment variables with sensible defaults:

| Variable | Default Target |
|----------|---------------|
| `ROUTER_URL` | `orin-nano:8085/v1` |
| `Z170N_LLM_URL` | `maynard:103:8080/v1` |
| `ORIN_LLM_URL` | `agx-orin:8080/v1` |
| `RAG_URL` | `agx-orin:8002` |

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` objects, parsed by `get_extra_llm_nodes()`, allowing dynamic tier expansion without code changes.

### Supporting Services

Beyond inference, the architecture includes:

- **Speech-to-text** (`STT_URL`): `orin-nano:8001/v1/audio/transcriptions`
- **Text-to-speech** (`TTS_URL`): `orin-nano:8880/v1/audio/speech`
- **Vision endpoint** (`VISION_URL`): `agx-orin:8082/v1/chat/completions` (future: on-demand vision model)
- **Mapper** (`MAPPER_URL`): `orin-nano:8003` — network/service discovery
- **Wiki host**: co-located on `orin-nano`

### Roles & Future Plans

`profile_infra.yaml` tracks three role states per node:

| Node | Defined Roles | Future Roles |
|------|--------------|--------------|
| `agx-orin` | tier-2-deep-strategist, edge-ai-worker | vision-inference, ml-offload |
| `maynard` | tier-1-fast-tactician, bare-metal-inference | code-scout |
| `orin-nano` | tier-0 (triage/router) | — |

Future roles are excluded from drift calculations, keeping the defined-vs-detected comparison clean.

## Deployment & Wiring

### Ports at a Glance

| Host | Service | Port |
|------|---------|------|
| `orin-nano` (`192.168.1.116`) | llama-server (Tier-0) | 8080 |
| `orin-nano` | Router API | 8085 |
| `orin-nano` | STT | 8001 |
| `orin-nano` | TTS | 8880 |
| `orin-nano` | Mapper | 8003 |
| `maynard` (`192.168.1.103`) | llama-server (Tier-1) | 8080 |
| `agx-orin` (`192.168.1.128`) | llama-server (Tier-2) | 8080 |
| `agx-orin` | raphael-rag | 8002 |
| `agx-orin` | Qdrant | 6333 |
| `agx-orin` | Vision (future) | 8082 |

### Systemd & Init

All three inference nodes run **systemd** as their init system. Each `llama-server` instance is a dedicated unit (`llama-server.service`), enabled at boot. The `raphael-rag.service` and `qdrant.service` on `agx-orin` are similarly enabled. The `ai-master` control plane also uses systemd and runs Docker.

### Infrastructure as Code

The `profile_infra.yaml` file (schema v1.0) is the authoritative intent document. It references `inventory.json` for IP addresses and hardware specs via `${INVENTORY.*}` variable interpolation. The IaC repo lives at `~/homelab-iac`. State semantics follow a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift).

Currently all three tiers report `drift: none` — defined and detected states are in sync.

### Request Flow

1. A prompt arrives at the **router** (`orin-nano:8085`).
2. `capability_gate.py` assesses whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and forwards to Tier-1 (`maynard:8080`) or Tier-2 (`agx-orin:8080`).
4. `history_budget.py` trims context to fit the target tier's window.
5. For knowledge-grounded responses, `raphael-rag` (`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:47 AM EST.*
