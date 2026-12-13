# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** designed to deliver AI capabilities across heterogeneous hardware — from Raspberry Pi 4s to NVIDIA Jetson modules and a discrete-GPU desktop. The core design principle is **VRAM isolation**: each tier runs a model sized to its hardware's memory envelope, and a **control plane** (the `lab-runner`) routes requests to the appropriate tier based on task complexity.

| Tier | Role | Model | Hardware |
|------|------|-------|----------|
| Tier-0 | Fast triage | Qwen2.5-3B | `orin-nano` (`192.168.1.116`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N` (`192.168.1.103`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.128`) |

The architecture is **asymmetric** because no single node can serve all workloads. The Jetson AGX Orin (30 GB unified memory) handles the largest model, the GTX 1080 Ti desktop handles mid-range coding tasks, and the Jetson Orin Nano handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

The control plane — `lab-runner` — sits logically on `ai-master` (`192.168.1.102`) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on port 8002): retrieves relevant context from Qdrant vector store.

## Configuration & Components

### Inference Backends

Each tier runs `llama-server` as a systemd service on port **8080**, serving a GGUF model via an OpenAI-compatible API (`/v1/chat/completions`).

| Node | Service Port | Model File |
|------|-------------|------------|
| `orin-nano` (`192.168.1.116`) | 8085 | Qwen2.5-3B-Instruct-Q4_K_M.gguf |
| `maynard-Z170N` (`192.168.1.103`) | 8080 | qwen2.5-coder-7b |
| `agx-orin` (`192.168.1.128`) | 8080 | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) |

Model identifiers are configured in `config.py` via environment variables (`ORIN_NANO_MODEL`, `Z170N_MODEL`, `ORIN_MODEL`) with sensible defaults pointing to absolute paths on each node.

### Supporting Services

| Service | Host | Port | Purpose |
|---------|------|------|---------|
| `qdrant` | `agx-orin` | 6333 | Vector DB for RAG |
| `raphael-rag` | `agx-orin` | 8002 | RAG retrieval API |
| STT (speech-to-text) | `orin-nano` | 8001 | Audio transcription |
| TTS (text-to-speech) | `orin-nano` | 8003 | Speech synthesis |
| `mapper` | `orin-nano` | 8003 | Network/service mapper |
| Vision endpoint | `agx-orin` | 8082 | Image inference (future) |

### Control Plane Config

The `config.py` module loads a `.env` file and exposes URL constants for every backend:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1` (Tier-0 triage model)
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1` (Tier-2 deep model)
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1` (Tier-1 coder)
- `RAG_URL` → `http://192.168.1.128:8002` (retrieval)

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` objects, allowing dynamic node registration without code changes.

### Infrastructure Profile

`profile_infra.yaml` declares **defined** (operator intent) vs. **detected** (machine-observed) state for each node, enabling drift detection. Currently all three AI nodes report `drift: none` — defined and detected states match.

## Deployment & Wiring

### Ports & Network Map

| Hostname + IP | Key Ports | Role |
|---------------|-----------|------|
| `ai-master` (`192.168.1.102`) | — | Control plane host |
| `orin-nano` (`192.168.1.116`) | 8085, 8001, 8003 | Tier-0 + STT/TTS |
| `maynard-Z170N` (`192.168.1.103`) | 8080 | Tier-1 inference |
| `agx-orin` (`192.168.1.128`) | 8080, 6333, 8002 | Tier-2 + RAG |

All nodes run **systemd** (except Alpine-based nodes using openrc). SSH access uses key-based auth (`SSH_KEY_PATH` in config).

### Systemd Units

Each inference node runs `llama-server.service` (enabled, active). The AGX Orin additionally runs `qdrant.service` and `raphael-rag.service`. All units are declared in `profile_infra.yaml` under `services.defined` with explicit unit names and port bindings.

### State Semantics

The profile uses a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

This allows the homelab owner to stage future roles (e.g., `vision-inference`, `ml-offload` on `agx-orin`) without triggering false drift alerts.

### Node Inventory

The `inventory.json` file is the source of truth for hardware specs, refreshed periodically (last snapshot: 2026-12-11). It feeds `profile_infra.yaml` via `${INVENTORY.*}` variable interpolation, ensuring a single source of truth for IPs, RAM, and hardware models.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU. "VRAM isolation" means each model stays within its node's GPU memory budget. |
| **GGUF** | A file format for quantized LLM weights used by llama.cpp / llama-server. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector DB and injecting them into the prompt context. |
| **Qdrant** | An open-source vector database used here to store embeddings for RAG retrieval. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:09 PM EST.*
