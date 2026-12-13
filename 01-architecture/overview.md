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

Each tier runs `llama-server` as a systemd service on port **8080**, serving a GGUF model. The model identifiers are defined in `config.py`:

| Node | Model File / Identifier | Port |
|------|------------------------|------|
| `orin-nano` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | 8080 |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | 8080 |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | 8080 |

All three backends expose an OpenAI-compatible `/v1/chat/completions` endpoint. The `config.py` defaults define per-node URLs:

- `ORIN_NANO_HOST` → `192.168.1.116`
- `ORIN_HOST` → `192.168.1.128`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`

### Control Plane Services

The `lab-runner` on `ai-master` exposes a router at `orin-nano:8085` (`ROUTER_URL`). Additional services on `orin-nano` include:

| Service | Port | Purpose |
|---------|------|---------|
| STT (speech-to-text) | 8001 | Audio transcription |
| TTS (text-to-speech) | 8880 | Audio synthesis |
| Mapper | 8003 | Network/service mapping |

On `agx-orin`, a future **vision model** is planned on port 8082 (`VISION_URL`), currently listed as `on-demand` in `profile_infra.yaml`.

### Infrastructure-as-Code

`profile_infra.yaml` declares each node's roles, services, and expected state. The `defined` vs. `detected` state semantics allow drift detection: operator-authored intent is compared against machine-observed reality. All three inference nodes currently show **zero drift** — defined roles match detected roles exactly.

## Deployment & Wiring

### Ports & Endpoints

| Hostname + IP | Service | Port |
|---------------|---------|------|
| `orin-nano` (`192.168.1.116`) | llama-server, router, STT, TTS, mapper | 8080, 8085, 8001, 8880, 8003 |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | llama-server | 8080 |
| `agx-orin` (`192.168.1.128`) | llama-server, Qdrant, raphael-rag | 8080, 6333, 8002 |
| `ai-master` (`192.168.1.102`) | lab-runner (control plane) | — |

### Systemd Units

Each inference node runs `llama-server.service` (enabled, active). `agx-orin` additionally runs `qdrant.service` and `raphael-rag.service`, both enabled and confirmed running.

### Playbooks & Automation

The `lab-runner` toolchain includes `_wiki_planner.py`, which defines wiki subjects with associated RAG queries and file watches. Key automation files:

- `capability_gate.py` — escalation logic
- `router_triage.py` — prompt classification and dispatch
- `history_budget.py` — context window management
- `web.py` / `runner.py` — web interface and runner orchestration

The `EXTRA_LLM_NODES` environment variable in `config.py` allows dynamic addition of inference nodes via a JSON list of `{id, url}` objects, enabling horizontal scaling without code changes.

### Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `orin-nano` | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.0 GHz | 15.1 GB | GTX 1080 Ti |
| `agx-orin` | Jetson AGX Orin | 30.0 GB | Orin (nvgpu) |
| `ai-master` | i5-8500T @ 2.1 GHz | 15.0 GB | none |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A binary file format for storing quantized large language models, used by `llama.cpp`. |
| **Q4_K_M / UD-IQ4_XS** | Quantization schemes that compress model weights to fewer bits, trading minor accuracy for reduced memory usage. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the inference hierarchy — Tier-0 is the fastest/lightest (triage), Tier-2 is the deepest/most capable (strategist). |
| **Asymmetric** | The design acknowledges that nodes have unequal capabilities; each tier handles what its hardware can efficiently serve. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:46 PM EST.*
