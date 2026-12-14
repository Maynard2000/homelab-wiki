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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

Infrastructure state is declared in `profile_infra.yaml`, which tracks each node's **defined** (operator intent), **detected** (machine-observed), and **future** (planned) roles. Drift is calculated by comparing defined vs. detected states. For example, `agx-orin` currently shows drift: its defined status is `active` but detected status is `unreachable`.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | llama-server |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | LLM (Tier-1) | 8080 | llama-server |
| `agx-orin` | LLM (Tier-2) | 8080 | llama-server |
| `agx-orin` | RAG API | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |

### Systemd & IaC

All GPU nodes use `systemd` as their init system. Services are declared `enabled` in `profile_infra.yaml` and managed via the homelab-iac repository (`~/homelab-iac`). The `inventory.json` file serves as the single source of truth for node metadata (IP, MAC, hardware specs, Docker availability), and `profile_infra.yaml` references it via `${INVENTORY.<hostname>.<field>}` interpolation.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay on Tier-0 (`orin-nano:8085`).
3. `router_triage.py` escalates coding tasks to Tier-1 (`z170n.home:8080`) or deep reasoning to Tier-2 (`agx-orin.home:8080`).
4. `history_budget.py` trims context to fit each tier's window.
5. RAG context is fetched from `agx-orin:8002` when domain knowledge is needed.

### Current Drift

`agx-orin` is currently **offline** (last seen 2026-12-11). Tier-2 inference and the RAG pipeline are unavailable until it reconnects. Tier-0 and Tier-1 remain online and operational.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|------|---------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for quantized LLM weights used by llama.cpp and llama-server. |
| **IaC** | Infrastructure as Code — declaring server state in version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground model output. |
| **Qdrant** | An open-source vector database used here to store and search embeddings for the RAG pipeline. |
| **Drift** | The difference between *defined* state (what you declared) and *detected* state (what the machine actually reports). |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the inference hierarchy — Tier-0 is fastest/smallest (triage), Tier-2 is largest/deepest (strategist). |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Unified memory** | Memory architecture (used by Jetson boards) where CPU and GPU share the same physical RAM pool, unlike discrete GPUs with separate VRAM. |
| **Quantization** | Compressing model weights to lower precision (e.g., Q4_K_M, IQ4_XS) to fit larger models into limited memory. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:39 AM EST.*
