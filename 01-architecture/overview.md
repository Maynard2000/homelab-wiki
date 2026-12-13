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

Each tier runs a `llama-server` instance as a systemd service, all listening on port **8080** locally:

| Node | Service Unit | Model File | Port |
|------|-------------|------------|------|
| `orin-nano` | `llama-server.service` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | 8080 |
| `maynard-Z170N-Gaming-5` | `llama-server.service` | qwen2.5-coder-7b | 8080 |
| `agx-orin` | `llama-server.service` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | 8080 |

Model paths are defined in `config.py` via environment variables (`ORIN_NANO_MODEL`, `Z170N_MODEL`, `ORIN_MODEL`), allowing overrides without code changes. The Tier-2 model uses a **UD-IQ4_XS quantization** split across two GGUF shards (`00001-of-00002`), a format optimized for large MoE models on constrained memory.

### Control Plane & Routing

The `lab-runner` exposes a router endpoint on `orin-nano` at port **8085** (`ROUTER_URL`). The router URL is the single entry point for clients — it internally decides which tier handles a request. Additional service endpoints on `orin-nano` include:

| Service | Port | Purpose |
|---------|------|---------|
| Router | 8085 | Request triage & dispatch |
| STT | 8001 | Speech-to-text transcription |
| TTS | 8880 | Text-to-speech synthesis |
| Mapper | 8003 | Network topology mapping |

On `agx-orin`, the RAG stack comprises **raphael-rag** (port 8002) and **Qdrant** (port 6333). The vision endpoint is planned at port 8082 on `agx-orin` (future role: `vision-inference`).

### Infrastructure Profile

`profile_infra.yaml` declares each node's **defined** roles, services, and expected state. The `lab-runner` compares defined intent against **detected** reality (via discovery probes) to surface drift. All three inference nodes currently show `drift: none` — defined and detected states are in sync.

## Deployment & Wiring

### Ports & Network Map

| Hostname + IP | Key Ports | Role |
|---------------|-----------|------|
| `ai-master` (`192.168.1.102`) | — | Control plane host |
| `orin-nano` (`192.168.1.116`) | 8080, 8085, 8001, 8880, 8003 | Tier-0 + router |
| `maynard-Z170N` (`192.168.1.103`) | 8080 | Tier-1 inference |
| `agx-orin` (`192.168.1.128`) | 8080, 8002, 6333 | Tier-2 + RAG |

All inference endpoints expose an OpenAI-compatible `/v1/chat/completions` API. The `config.py` module constructs URLs from environment variables (`ORIN_LLM_URL`, `Z170N_LLM_URL`, `ROUTER_URL`), so the control plane can reach any tier over the LAN without hardcoded addresses.

### Systemd & Service Management

Each inference node runs `llama-server.service` under **systemd** (all three nodes use systemd init). The `profile_infra.yaml` declares these services as `state: enabled`, meaning they start on boot. The `agx-orin` also runs `qdrant.service` and `raphael-rag.service`, both enabled and detected as running.

### Playbooks & IaC

The homelab uses an **Infrastructure-as-Code** approach with `homelab-iac` as the canonical repo. `profile_infra.yaml` serves as the single source of truth for node roles and service definitions. The `_wiki_planner.py` tool in `lab-runner/tools/` watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers RAG-powered wiki updates when changes are detected — keeping documentation in sync with infrastructure state.

The `inventory.json` file is the machine-discovered ground truth, refreshed periodically. It records hostname, IP, OS, architecture, RAM, GPU, Docker availability, and last-seen timestamps for all eight nodes in the homelab.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, designed for use with llama.cpp. |
| **MoE** | Mixture of Experts — a model architecture where only a subset of parameters activates per token, reducing compute. |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense, 4-bit, Extra-Small) that compresses model weights aggressively. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG. |
| **IaC** | Infrastructure as Code — managing server configuration through declarative

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:07 PM EST.*
