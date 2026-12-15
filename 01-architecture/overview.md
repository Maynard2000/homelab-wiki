# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference URL |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference URL |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **loaded models**, enabling drift detection between intent and reality. For example, `agx-orin` is defined as `tier-2-deep-strategist` with three services (Qdrant, raphael-rag, llama-server), while `maynard-Z170N-Gaming-5` is defined as `tier-1-fast-tactician` with a single llama-server.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference endpoints (`{id, url}`), allowing dynamic scaling without config changes.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `orin-nano` | Router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | — |

All GPU nodes use **systemd** for service management. The `agx-orin` services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The Tier-1 node (`maynard-Z170N-Gaming-5`) runs bare-metal (no Docker), while both Jetsons and `ai-master` have Docker available.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay at Tier-0.
3. `router_triage.py` classifies the prompt and selects the target tier.
4. `history_budget.py` allocates context window space before dispatch.
5. The request hits the appropriate `llama-server` endpoint (port 8080 on Tier-1/Tier-2, port 8085 on Tier-0 router).
6. For knowledge-augmented responses, `raphael-rag` (port 8002) queries Qdrant (port 6333) on `agx-orin`.

### Drift Detection

`profile_infra.yaml` tracks three states per node: **defined** (operator intent), **detected** (observed reality), and **future** (planned work). Drift is flagged when defined and detected diverge — for example, `agx-orin` currently shows `drift: present` because it is unreachable (last seen offline), while its defined state is `active`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where a system fetches relevant documents from a vector store and injects them into the prompt context before generating a response. |
| **Triage** | Quickly classifying a request to decide which tier or handler should process it, without doing the full work. |
| **Control Plane** | The orchestration layer that routes, gates, and manages requests — separate from the inference nodes themselves. |
| **Drift** | A mismatch between the *defined* (intended) state of a system and its *detected* (actual) state, indicating something has changed or broken. |
| **Unified Memory** | A memory architecture (used by Jetson devices) where CPU and GPU share the same physical RAM pool, rather than having separate VRAM. |
| **GGUF** | The file format used by llama.cpp for storing quantized model weights. |
| **Quantization** | Compressing model weights to lower precision (e.g., Q4_K_M, IQ4_XS) to fit larger models into limited memory, at some quality cost. |
| **Systemd** | The init system and service manager on most Linux distributions; manages which services start at boot and restarts them on failure. |
| **IaC** | Infrastructure as Code — declaring system configuration in version-controlled files (like YAML)

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:39 AM EST.*
