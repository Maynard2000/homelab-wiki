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

Each tier runs a `llama-server` instance managed by systemd. The model identifiers and endpoints are declared in `config.py`:

| Node | Port | Model File |
|------|------|------------|
| `orin-nano` | 8085 | Qwen2.5-3B-Instruct-Q4_K_M.gguf |
| `maynard-Z170N-Gaming-5` | 8080 | qwen2.5-coder-7b |
| `agx-orin` | 8080 | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) |

All three expose an OpenAI-compatible `/v1/chat/completions` API. The router URL defaults to `http://192.168.1.116:8085/v1` (Tier-0), with escalation URLs pointing to `Z170N_LLM_URL` (`192.168.1.103:8080/v1`) and `ORIN_LLM_URL` (`192.168.1.128:8080/v1`).

### Control Plane Scripts

The `lab-runner` directory contains the orchestration logic:

- **`runner.py`** — main entry point; accepts prompts and drives the triage loop.
- **`capability_gate.py`** — evaluates whether Tier-0 can handle the request or if escalation is needed.
- **`router_triage.py`** — classifies prompt complexity and selects the target backend.
- **`history_budget.py`** — allocates context window tokens across conversation history to fit each tier's limits.
- **`web.py`** — lightweight web interface for interacting with the pipeline.

### Supporting Services

| Service | Host | Port | Purpose |
|---------|------|------|---------|
| raphael-rag | `agx-orin` | 8002 | RAG retrieval API |
| qdrant | `agx-orin` | 6333 | Vector store |
| mapper | `orin-nano` | 8003 | Wiki/mapping service |
| STT | `orin-nano` | 8001 | Speech-to-text |
| TTS | `orin-nano` | 8880 | Text-to-speech |
| vision | `agx-orin` | 8082 | Vision model (future) |

### Infrastructure Profile

`profile_infra.yaml` declares each node's roles, services, and expected state. All three inference nodes show **zero drift** — defined roles match detected reality. Future roles (e.g., `vision-inference` on `agx-orin`, `code-scout` on `maynard`) are tracked but excluded from drift calculations.

## Deployment & Wiring

### Ports & Network Map

| Hostname | IP | Key Ports |
|----------|----|-----------|
| `ai-master` | `192.168.1.102` | lab-runner control plane |
| `orin-nano` | `192.168.1.116` | 8085 (LLM), 8001 (STT), 8880 (TTS), 8003 (mapper) |
| `maynard-Z170N-Gaming-5` | `192.168.1.103` | 8080 (LLM) |
| `agx-orin` | `192.168.1.128` | 8080 (LLM), 8002 (RAG), 6333 (Qdrant) |

### Systemd Units

Each inference node runs `llama-server.service` as a systemd unit. On `agx-orin`, three units are enabled: `llama-server.service`, `raphael-rag.service`, and `qdrant.service`. All are confirmed running via detected state in `profile_infra.yaml`.

### Environment & Secrets

`config.py` loads a `.env` file from the `lab-runner` base directory. Key environment variables include `LLM_HOST`, `LLM_PORT`, `ORIN_HOST`, `ORIN_NANO_HOST`, and model paths. SSH access uses a key-based auth path (`SSH_KEY_PATH`) with a configurable `SSH_USER`. The `EXTRA_LLM_NODES` variable accepts a JSON array of additional inference endpoints for dynamic scaling.

### Playbook Integration

The `_wiki_planner.py` tool defines wiki subjects that map to specific source files and RAG queries. The architecture overview (`architecture/01-overview.md`) watches `profile_infra.yaml`, `config.py`, and `inventory.json`. The inference services page (`services/llama-inference-servers.md`) watches `router_triage.py`, `config.py`, and `profile_infra.yaml` — ensuring documentation stays synchronized with live configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — dedicated GPU memory. "VRAM isolation" means each node only loads models that fit its GPU memory. |
| **GGUF** | A model file format optimized for `llama.cpp` inference. Quantized variants (Q4_K_M, IQ4_XS) trade precision for smaller memory footprint. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt context before inference. |
| **Qdrant** | An open-source vector database used here to store embeddings for RAG retrieval. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:27 AM EST.*
