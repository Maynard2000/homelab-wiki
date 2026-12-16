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

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

Infrastructure intent is codified in `profile_infra.yaml`, which declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with services `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). The profile tracks whether detected state matches defined intent — currently `agx-orin` shows drift (defined: active, detected: unreachable).

## Deployment & Wiring

### Service Ports

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | — |

All GPU nodes run `systemd` services. The `profile_infra.yaml` declares service state as `enabled` for each unit, ensuring they start on boot.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 suffices.
3. `router_triage.py` classifies complexity and selects the target tier.
4. The request is forwarded to the appropriate `llama-server` endpoint (port 8080 on the target node, or 8085 for the Tier-0 router).
5. If context retrieval is needed, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects relevant chunks into the prompt.
6. `history_budget.py` trims conversation history to fit the target model's context window.

### Infrastructure as Code

The `homelab-iac` repository contains `inventory.json` (machine-observed node state) and `profile_infra.yaml` (operator-defined intent). The wiki planner (`_wiki_planner.py`) watches key files — `config.py`, `profile_infra.yaml`, `profile_user.yaml` — and triggers documentation updates when they change, keeping wiki pages in sync with live infrastructure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient CPU/GPU inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground responses. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast/lightweight triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning with the largest model. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request — it does not run inference itself. |
| **Drift** | Mismatch between defined intent (what the operator wants) and detected state (what the machine actually reports). |
| **Unified memory** | On Jetson devices, CPU and GPU share the same RAM pool, so total memory (e.g., 30 GB) is available for model weights. |
| **Quantization** | Reducing model precision (e.g., Q4_K_M, IQ4_XS) to fit larger models into limited memory, trading minor accuracy for size. |
| **llama-server** | The HTTP server from llama.cpp that exposes an OpenAI-compatible API for a loaded GGUF model. |
| **IaC**

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:39 PM EST.*
