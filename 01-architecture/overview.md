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

Each tier runs a `llama-server` instance exposing an OpenAI-compatible API on port **8080**. Model paths and identifiers are defined in `config.py`:

| Node | Model Identifier | Port |
|------|------------------|------|
| `orin-nano` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | 8080 |
| `maynard-Z170N-Gaming-5` | qwen2.5-coder-7b | 8080 |
| `agx-orin` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | 8080 |

The Tier-2 model on `agx-orin` is a multi-part quantized GGUF (`00001-of-00002`), reflecting the 35B parameter count compressed into the AGX Orin's 30 GB unified memory budget.

### Control Plane URLs

The `lab-runner` resolves backends via environment variables in `config.py`:

| Variable | Target |
|----------|--------|
| `ROUTER_URL` | `orin-nano:8085/v1` |
| `Z170N_LLM_URL` | `maynard:8080/v1` |
| `ORIN_LLM_URL` | `agx-orin:8080/v1` |
| `RAG_URL` | `agx-orin:8002` |

### Supporting Services

Beyond inference, the architecture includes:

- **Speech-to-text** (`STT_URL`): `orin-nano:8001` — audio transcription endpoint.
- **Text-to-speech** (`TTS_URL`): `orin-nano:8880` — speech synthesis endpoint.
- **Vision** (`VISION_URL`): `agx-orin:8082` — vision model endpoint (planned/on-demand per `profile_infra.yaml`).
- **Mapper** (`MAPPER_URL`): `orin-nano:8003` — infrastructure mapping service.
- **Wiki** (`WIKI_HOST`): hosted on `orin-nano`.

### Infrastructure-as-Code Roles

`profile_infra.yaml` declares each node's role with three states — **defined** (operator intent), **detected** (observed reality), and **future** (planned work):

| Node | Defined Role | Future Role |
|------|-------------|-------------|
| `agx-orin` | tier-2-deep-strategist, edge-ai-worker | vision-inference, ml-offload |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician, bare-metal-inference | code-scout |
| `orin-nano` | tier-0-triage, control-plane | — |

Drift is tracked: currently all three nodes report `drift: none`, meaning defined and detected states are in sync.

## Deployment & Wiring

### Ports & Services

All inference nodes run `llama-server` as a **systemd** unit (`llama-server.service`, state: enabled). The full port map:

| Service | Host | Port |
|---------|------|------|
| llama-server (Tier-0) | `orin-nano` | 8080 |
| Router | `orin-nano` | 8085 |
| STT | `orin-nano` | 8001 |
| TTS | `orin-nano` | 8880 |
| Mapper | `orin-nano` | 8003 |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 |
| llama-server (Tier-2) | `agx-orin` | 8080 |
| raphael-rag | `agx-orin` | 8002 |
| Qdrant | `agx-orin` | 6333 |
| Vision (future) | `agx-orin` | 8082 |

### Systemd Units

From `profile_infra.yaml`, the following systemd units are defined and enabled on `agx-orin`:

- `qdrant.service` — vector database (port 6333)
- `raphael-rag.service` — RAG retrieval API (port 8002)
- `llama-server.service` — inference backend (port 8080)

All three are detected as **running**, confirming no drift between declared and observed state.

### Network Topology

The `ai-master` node (`192.168.1.102`) acts as the control plane host with no GPU — it runs the `lab-runner` Python application which reaches out to all three inference tiers over the LAN. The `config.py` defaults assume all nodes are on the `192.168.1.0/24` subnet. SSH access uses a configurable `SSH_USER` and key path, with `SSH_KEY_PATH` for remote management.

### Playbook Integration

The `_wiki_planner.py` tooling references `profile_infra.yaml`, `inventory.json`, and `config.py` as canonical sources. The wiki planner uses RAG queries against these files to generate and curate documentation, ensuring wiki content stays grounded in actual infrastructure state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:21 AM EST.*
