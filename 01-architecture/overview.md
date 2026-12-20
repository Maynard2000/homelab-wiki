# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids VRAM contention and lets each node specialize.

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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `get_extra_llm_nodes()` function allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without config changes.

Infrastructure state is declared in `profile_infra.yaml`, which tracks each node's **defined roles**, **detected services**, and **drift status**. For example, `agx-orin` is defined as `tier-2-deep-strategist` with services `qdrant`, `raphael-rag`, and `llama-server`, but its current detected status is `unreachable` — drift is flagged as `present`. The `maynard-Z170N-Gaming-5` node shows zero drift: defined and detected states match.

## Deployment & Wiring

### Service Ports

Each inference node runs a `llama-server` instance managed by systemd. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

All three inference nodes expose an OpenAI-compatible `/v1/chat/completions` API, allowing `router_triage.py` to dispatch requests uniformly regardless of backend.

### Systemd & IaC

Services are managed via **systemd** units on all three GPU nodes (Ubuntu 22.04/26.04). The `profile_infra.yaml` declares each service's unit name, port, and desired state (`enabled`). The IaC repo (`~/homelab-iac`) uses a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work, excluded from drift calculations.

Drift is computed by comparing defined vs. detected states. When drift is `present` (as on `agx-orin`), remediation playbooks or manual intervention are required.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay at Tier-0.
3. `router_triage.py` classifies and dispatches to the appropriate `llama-server` endpoint.
4. `history_budget.py` trims context to fit the target tier's window.
5. For knowledge-intensive tasks, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved context before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient CPU/GPU inference. |
| **IaC** | Infrastructure as Code — declaring desired system state in version-controlled files rather than manual setup. |
| **Drift** | The difference between declared (defined) infrastructure state and observed (detected) reality. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground model output. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **llama-server** | The HTTP server component of llama.cpp that exposes an OpenAI-compatible inference API. |
| **Unified Memory** | A shared memory pool (used by Jetson devices) where CPU and GPU access the same RAM, eliminating explicit data copies. |
| **Control Plane** | The orchestration layer (`lab-runner`) that routes, gates, and budgets requests without performing inference itself. |
| **Triage** | Quickly classifying a request's complexity to decide which tier should handle it. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:57 AM EST.*
