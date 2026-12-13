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

Each tier runs `llama-server` as a systemd-managed service on port **8080**, serving a GGUF-quantized model via an OpenAI-compatible `/v1` API:

| Node | Model File | Port |
|------|-----------|------|
| `orin-nano` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | 8080 |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | 8080 |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | 8080 |

Model paths are defined in `config.py` via environment variables (`ORIN_NANO_MODEL`, `Z170N_MODEL`, `ORIN_MODEL`), allowing runtime overrides through `.env` without code changes.

### Control Plane URLs

The `lab-runner` resolves backends through these key endpoints:

| Variable | Target | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `orin-nano:8085/v1` | Tier-0 triage router |
| `Z170N_LLM_URL` | `maynard:103:8080/v1` | Tier-1 coding |
| `ORIN_LLM_URL` | `agx-orin:8080/v1` | Tier-2 deep reasoning |
| `RAG_URL` | `agx-orin:8002` | RAG retrieval |

### Supporting Services

Beyond inference, the architecture exposes additional services on the Jetson nodes:

- **Speech-to-Text** (`STT_URL`): `orin-nano:8001` — audio transcription endpoint.
- **Text-to-Speech** (`TTS_URL`): `orin-nano:8880` — speech synthesis endpoint.
- **Mapper** (`MAPPER_URL`): `orin-nano:8003` — infrastructure mapping service.
- **Vision** (`VISION_URL`): `agx-orin:8082` — vision model endpoint (planned/on-demand per `profile_infra.yaml`).

### Infrastructure-as-Code

`profile_infra.yaml` declares each node's **defined** roles, services, and expected state. The `lab-runner` compares defined intent against **detected** reality (via probes like `live_util_probe.py`) to surface drift. For example, `agx-orin` is defined with three services (`qdrant`, `raphael-rag`, `llama-server`) and detected state confirms all three are running with zero drift.

## Deployment & Wiring

### Ports & Network Map

| Hostname (IP) | Key Ports | Services |
|----------------|-----------|----------|
| `ai-master` (`192.168.1.102`) | — | Control plane (lab-runner) |
| `orin-nano` (`192.168.1.116`) | 8080, 8085, 8001, 8880, 8003 | LLM, router, STT, TTS, mapper |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | 8080 | LLM (Tier-1) |
| `agx-orin` (`192.168.1.128`) | 8080, 8002, 6333 | LLM, RAG, Qdrant |

All inference endpoints use HTTP on port 8080. The router on `orin-nano` listens on 8085 to avoid colliding with its own llama-server instance.

### Systemd Units

Each inference node runs `llama-server.service` as a systemd unit (all nodes use `systemd` init per inventory). The `profile_infra.yaml` declares these units with `state: enabled`, ensuring they start on boot. The `agx-orin` additionally runs `qdrant.service` and `raphael-rag.service`, both enabled and detected as running.

### Playbooks & Automation

The `lab-runner` uses `inventory.json` as the authoritative node registry (last updated `2026-12-11`). The `_wiki_planner.py` tool defines wiki subjects with associated RAG queries and file watches — for example, the "3-Tier Asymmetric Inference Architecture" subject watches `profile_user.yaml`, `README.md`, and `config.py` for changes, triggering wiki regeneration when infrastructure intent shifts.

The `get_extra_llm_nodes()` function in `config.py` supports dynamic node discovery via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing new inference backends to be added without modifying core routing logic.

### SSH & Remote Access

The control plane reaches nodes via SSH using `SSH_USER` (defaults to current user or `ubuntu`) and a configured key path. This enables the lab-runner to probe node health, restart services, and pull telemetry without manual intervention.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU. The limiting factor for model size on discrete-GPU nodes. |
| **GGUF** | A binary file format for llama.cpp models. Stores quantized weights in a single (or split) file loadable by `llama-server`. |
| **Q4_K_M / IQ4_XS** | Quantization schemes. Q4_K_M uses 4-bit

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:27 PM EST.*
