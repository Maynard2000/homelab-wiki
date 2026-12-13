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

Each tier runs a `llama-server` instance exposing an OpenAI-compatible `/v1` endpoint on port **8080**. The model loaded on each node is defined in `config.py` and confirmed by `profile_infra.yaml` detected state:

| Node | Model Identifier | Port |
|------|------------------|------|
| `orin-nano` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | 8080 |
| `maynard-Z170N-Gaming-5` | qwen2.5-coder-7b | 8080 |
| `agx-orin` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | 8080 |

The Tier-2 model uses a **UD-IQ4_XS** quantization split across two GGUF shards (`00001-of-00002`), loaded from `/opt/models/` on `agx-orin`.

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

Beyond inference, `orin-nano` hosts several ancillary services:

- **STT** (speech-to-text) on port **8001**
- **TTS** (text-to-speech) on port **8880**
- **Mapper** (network/service discovery) on port **8003**

`agx-orin` additionally exposes a **vision endpoint** on port **8082** (planned/on-demand per `profile_infra.yaml`).

### Roles in `profile_infra.yaml`

Each node declares defined, detected, and future roles. Current assignments:

| Node | Defined Roles | Future Roles |
|------|---------------|--------------|
| `agx-orin` | tier-2-deep-strategist, edge-ai-worker | vision-inference, ml-offload |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician, bare-metal-inference | code-scout |
| `orin-nano` | (Tier-0 triage/router) | — |

Drift status is **none** across all three nodes — defined intent matches detected reality.

## Deployment & Wiring

### Ports & Services

All inference services run as **systemd units** (`llama-server.service`) on their respective nodes. The full port map:

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | 8080 | llama-server (Tier-0) |
| `orin-nano` | 8085 | Router endpoint |
| `orin-nano` | 8001 | STT |
| `orin-nano` | 8880 | TTS |
| `orin-nano` | 8003 | Mapper |
| `maynard-Z170N-Gaming-5` | 8080 | llama-server (Tier-1) |
| `agx-orin` | 8080 | llama-server (Tier-2) |
| `agx-orin` | 6333 | Qdrant vector DB |
| `agx-orin` | 8002 | raphael-rag |
| `agx-orin` | 8082 | Vision (future) |

### Request Flow

1. A prompt arrives at the `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` trims context to fit the target tier's window.
5. The request is dispatched to the appropriate `llama-server` `/v1/chat/completions` endpoint.
6. For knowledge-grounded queries, `raphael-rag` on `agx-orin:8002` retrieves context from Qdrant (`agx-orin:6333`) before inference.

### Infrastructure as Code

The `homelab-iac` repo maintains `profile_infra.yaml` as the authoritative intent document. The `lab-runner` reads `inventory.json` for live node discovery (IPs, hardware specs, status). The `_wiki_planner.py` tool uses RAG queries against these files to auto-generate and curate wiki pages, watching for drift between defined and detected states.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A binary file format for storing quantized language models,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:01 AM EST.*
