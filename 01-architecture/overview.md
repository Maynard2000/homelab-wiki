# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage & routing | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory. Environment variables (loaded from `.env`) override defaults, making the system portable across environments.

### Model Registry

Each tier's model identifier is set via environment variable:

| Variable | Default Model | Node |
|----------|---------------|------|
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | `orin-nano` |
| `Z170N_MODEL` | qwen2.5-coder-7b | `maynard-Z170N` |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | `agx-orin` |

The Tier-2 model uses a **multi-part GGUF** (`00001-of-00002`), split to fit within the AGX Orin's unified memory budget alongside the RAG and Qdrant services sharing the same node.

### Service Endpoints

`config.py` defines the full service mesh:

| Service | URL Pattern | Purpose |
|---------|-------------|---------|
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 triage router |
| `Z170N_LLM_URL` | `z170n.home:8080/v1` | Tier-1 coding inference |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 deep inference |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval API |
| `VISION_URL` | `agx-orin.home:8082/v1/chat/completions` | Vision model (future) |
| `STT_URL` | `orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `MAPPER_URL` | `orin-nano.home:8003` | Network mapper service |

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, allowing dynamic scaling without code changes.

### Infrastructure Profile

`profile_infra.yaml` declares each node's **defined** state (operator intent) and tracks **detected** state (machine-observed reality). Drift between the two triggers alerts. All three GPU nodes currently report `drift: none` with their expected models loaded and services running.

## Deployment & Wiring

### Ports & systemd Units

Each inference node runs `llama-server` as a systemd service:

| Node | Unit | Port | Status |
|------|------|------|--------|
| `agx-orin` | `llama-server.service` | 8080 | enabled, running |
| `agx-orin` | `qdrant.service` | 6333 | enabled, running |
| `agx-orin` | `raphael-rag.service` | 8002 | enabled, running |
| `maynard-Z170N` | `llama-server.service` | 8080 | enabled, running |
| `orin-nano` | router on port 8085 | 8085 | active |

All nodes use **[systemd](/glossary#systemd)** as their init system. The Jetson nodes run Ubuntu 22.04.5 LTS; the [x86_64](/glossary#x86-64) nodes run Ubuntu 26.04.1 LTS.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it alone.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space proportionally.
5. The RAG pipeline on `agx-orin:8002` injects retrieved context before inference.
6. The selected backend returns the completion through the control plane.

### Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `maynard-Z170N` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

The AGX Orin's 30 GB unified memory is the only node capable of hosting the 35B-parameter model, making it the irreplaceable Tier-2 anchor. The Orin NX and GTX 1080 Ti handle lighter workloads within their respective VRAM envelopes, keeping the AGX Orin free for deep reasoning tasks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU used to load model weights and process tensors. |
| **GGUF** | A binary file format for storing quantized

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:58 PM EST.*
