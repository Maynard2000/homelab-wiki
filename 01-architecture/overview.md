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

Each tier runs a `llama-server` instance exposing an OpenAI-compatible API on port **8080**. Model identifiers are defined in `config.py`:

| Node | Env Var | Model Identifier |
|------|---------|-----------------|
| `orin-nano` | `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `maynard-Z170N-Gaming-5` | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `agx-orin` | `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-shard GGUF) |

All three backends are confirmed **running** in `profile_infra.yaml` with zero drift between defined and detected state.

### Control Plane URLs

The `lab-runner` resolves each tier via environment variables:

| Variable | Default Endpoint |
|----------|-----------------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` |
| `RAG_URL` | `http://192.168.1.128:8002` |

The router on `orin-nano` listens on port **8085** (not 8080), separating routing logic from inference. Additional services on `orin-nano` include STT (port 8001), TTS (port 8880), and a mapper service (port 8003).

### Supporting Services

| Service | Host | Port | Unit |
|---------|------|------|------|
| Qdrant vector DB | `agx-orin` | 6333 | `qdrant.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| Vision (future) | `agx-orin` | 8082 | on-demand |

The vision endpoint (`VISION_URL`) is configured but marked **future** in `profile_infra.yaml` — not yet deployed.

### Hardware Specs (from `inventory.json`)

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `agx-orin` | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

## Deployment & Wiring

### Ports & Network Map

All inference traffic flows over the `192.168.1.0/24` LAN. Key port assignments:

- **8080** — `llama-server` on all three inference nodes (Tier-0, Tier-1, Tier-2)
- **8085** — Router triage endpoint on `orin-nano`
- **8002** — RAG API on `agx-orin`
- **6333** — Qdrant on `agx-orin`
- **8001** — STT on `orin-nano`
- **8880** — TTS on `orin-nano`
- **8003** — Mapper on `orin-nano`

### Systemd Units

All inference nodes use **systemd** as their init system. Services are defined as:

- `llama-server.service` — present on `agx-orin`, `maynard-Z170N-Gaming-5`, and `orin-nano`
- `qdrant.service` — `agx-orin` only
- `raphael-rag.service` — `agx-orin` only

All units are set to `enabled` (start on boot) and confirmed `running` in detected state.

### Infrastructure-as-Code

The `profile_infra.yaml` file in `~/homelab-iac` serves as the authoritative intent document. It references `inventory.json` for node addresses and tracks three state dimensions per node:

- **Defined** — operator-authored intent (what should be running)
- **Detected** — machine-observed reality (what is actually running)
- **Future** — planned work excluded from drift calculations

Currently, all three inference nodes report **drift: none**, meaning defined and detected states are in sync.

### Request Flow

1. A prompt arrives at the `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 suffices.
3. `router_triage.py` classifies complexity and selects a tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. For knowledge-augmented prompts, `raphael-rag` queries Qdrant and injects retrieved context before inference.

The `lab-runner` also supports **extra LLM nodes** via the `EXTRA_LLM

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:42 AM EST.*
