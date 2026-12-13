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

Each tier runs a `llama-server` instance (from llama.cpp) serving a GGUF-quantized model on port **8080**. The model identifiers are defined in `config.py`:

| Node | Model Identifier | Port |
|------|------------------|------|
| `orin-nano` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | 8080 |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | 8080 |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | 8080 |

All three are managed as **systemd units** (`llama-server.service`) and are detected as running in `profile_infra.yaml`.

### Control Plane URLs

The `lab-runner` resolves tier endpoints via environment variables in `config.py`:

| Variable | Target | Default URL |
|----------|--------|-------------|
| `ROUTER_URL` | Tier-0 router | `http://192.168.1.116:8085/v1` |
| `Z170N_LLM_URL` | Tier-1 inference | `http://192.168.1.103:8080/v1` |
| `ORIN_LLM_URL` | Tier-2 inference | `http://192.168.1.128:8080/v1` |
| `RAG_URL` | RAG pipeline | `http://192.168.1.128:8002` |

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` objects, allowing dynamic node addition without code changes.

### Supporting Services

| Service | Host | Port | Unit |
|---------|------|------|------|
| Qdrant (vector DB) | `agx-orin` | 6333 | `qdrant.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| STT (speech-to-text) | `orin-nano` | 8001 | — |
| TTS (text-to-speech) | `orin-nano` | 8880 | — |
| Mapper | `orin-nano` | 8003 | — |
| Vision (future) | `agx-orin` | 8082 | on-demand |

### Roles in `profile_infra.yaml`

Each node carries **defined**, **detected**, and **future** role lists. Currently defined and detected roles are in sync (zero drift):

- **`agx-orin`**: `tier-2-deep-strategist`, `edge-ai-worker` (future: `vision-inference`, `ml-offload`)
- **`maynard-Z170N-Gaming-5`**: `tier-1-fast-tactician`, `bare-metal-inference` (future: `code-scout`)
- **`orin-nano`**: Tier-0 triage and routing (inferred from router URL on port 8085)

## Deployment & Wiring

### Ports & Network Map

All inference traffic flows over the `192.168.1.0/24` LAN. Key ports:

| Port | Service | Node(s) |
|------|---------|---------|
| 8080 | llama-server | all 3 tiers |
| 8085 | Router (Tier-0) | `orin-nano` |
| 8002 | raphael-rag | `agx-orin` |
| 6333 | Qdrant | `agx-orin` |
| 8001 | STT | `orin-nano` |
| 8880 | TTS | `orin-nano` |
| 8003 | Mapper | `orin-nano` |

### Systemd Units

Each inference node runs `llama-server.service` under **systemd**. The `profile_infra.yaml` declares these as `state: enabled`, and detection confirms they are `running`. The AGX Orin additionally runs `qdrant.service` and `raphael-rag.service`, both enabled and confirmed running.

### Infrastructure-as-Code

The `homelab-iac` repository maintains `profile_infra.yaml` as the authoritative intent document. It references `inventory.json` for node metadata (IP, hardware specs, OS, Docker status). The `lab-runner`'s `_wiki_planner.py` watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers wiki regeneration when they change, keeping documentation in sync with infrastructure state.

### Request Flow

1. A prompt arrives at the **router** on `orin-nano:8085`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and dispatches to Tier-1 (`maynard:8080`) or Tier-2 (`agx-orin:8080`).
4. `history_budget.py` manages context window sizing so each tier's limited VRAM isn't overwhelmed by conversation history.
5. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`:6333`) and injects retrieved context into the prompt.

## Learning Corner: Acronyms (TLAs)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:47 PM EST.*
