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

Each tier runs a `llama-server` instance serving a GGUF-quantized model via an OpenAI-compatible API on port **8080**:

| Node | Model File | Port |
|------|-----------|------|
| `orin-nano` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | 8080 |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | 8080 |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | 8080 |

Model paths and host addresses are defined in `config.py` via environment variables (`ORIN_NANO_MODEL`, `Z170N_MODEL`, `ORIN_MODEL`) with `.env` overrides. The router URLs are constructed from host IPs:

- **Tier-0 router**: `http://192.168.1.116:8085/v1` (env `ROUTER_URL`)
- **Tier-1 LLM**: `http://192.168.1.103:8080/v1` (env `Z170N_LLM_URL`)
- **Tier-2 LLM**: `http://192.168.1.128:8080/v1` (env `ORIN_LLM_URL`)

An additional **vision endpoint** runs on `agx-orin` port 8082 (`VISION_URL`), and a **mapper** service on `orin-nano` port 8003 (`MAPPER_URL`) provides spatial/graph data.

### Control Plane Modules

The `lab-runner` package contains the orchestration logic:

| Module | Purpose |
|--------|---------|
| `router_triage.py` | Prompt classification & tier dispatch |
| `capability_gate.py` | Escalation decision logic |
| `history_budget.py` | Context window budgeting |
| `runner.py` | Main execution loop |
| `web.py` | Web interface / API surface |
| `live_util_probe.py` | Live GPU/CPU utilization probing |

The `config.py` also supports **extra LLM nodes** via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic scaling beyond the three fixed tiers.

### Supporting Services

| Service | Host | Port | Unit |
|---------|------|------|------|
| Qdrant (vector DB) | `agx-orin` | 6333 | `qdrant.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| STT (speech-to-text) | `orin-nano` | 8001 | — |
| TTS (text-to-speech) | `orin-nano` | 8880 | — |
| Mapper | `orin-nano` | 8003 | — |
| Vision endpoint | `agx-orin` | 8082 | — |

All services on `agx-orin` are defined in `profile_infra.yaml` with `state: enabled` and confirmed `running` in the detected state.

## Deployment & Wiring

### Ports & Network Map

All inference traffic flows over the `192.168.1.0/24` LAN. Key port assignments:

| Port | Service | Node |
|------|---------|------|
| 8080 | llama-server (all tiers) | all 3 |
| 8085 | Router triage API | `orin-nano` |
| 8002 | raphael-rag | `agx-orin` |
| 6333 | Qdrant | `agx-orin` |
| 8001 | STT | `orin-nano` |
| 8880 | TTS | `orin-nano` |
| 8082 | Vision | `agx-orin` |
| 8083 | Mapper | `orin-nano` |

### Systemd Units

Each inference node runs `llama-server` as a systemd service (`llama-server.service`). On `agx-orin`, three services are enabled: `qdrant.service`, `raphael-rag.service`, and `llama-server.service`. All nodes use **systemd** as init (confirmed in `inventory.json`), except the Alpine-based edge nodes (`appliance`, `worker-01`) which use OpenRC.

### Infrastructure as Code

The `homelab-iac` repository maintains declarative state in `profile_infra.yaml`. Each node entry defines:

- **`roles.defined`**: operator-authored intent (e.g., `tier-2-deep-strategist`, `bare-metal-inference`).
- **`roles.detected`**: machine-observed reality, refreshed by discovery.
- **`roles.future`**: planned work excluded from drift calculations.
- **`status.drift`**: currently `none` across all three AI nodes, meaning defined and detected states are in sync.

The `inventory.json` is the source of truth for hardware specs (RAM, GPU, arch, OS), consumed by `profile_infra.yaml` via `${INVENTORY.*}` variable interpolation.

### Request Flow

1. A request arrives at the control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:48 PM EST.*
