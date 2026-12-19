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
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference URL |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference URL |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `get_extra_llm_nodes()` function in `config.py` supports dynamic node discovery via the `EXTRA_LLM_NODES` JSON environment variable, allowing additional inference backends to be registered at runtime without config file edits.

Infrastructure intent is codified in `profile_infra.yaml`, which declares each node's **defined roles**, **services**, and **drift status**. The IaC repo (`~/homelab-iac`) uses `inventory.json` as the authoritative node registry, refreshed by discovery probes.

## Deployment & Wiring

### Service Ports

Each GPU node runs `llama-server` as a systemd unit. The RAG stack on `agx-orin` adds Qdrant and the `raphael-rag` API.

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8080 | `llama-server.service` |
| `orin-nano` | Router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity. Simple queries stay on Tier-0 (`orin-nano:8085`).
3. `router_triage.py` classifies the prompt — coding tasks escalate to Tier-1 (`z170n.home:8080`), deep reasoning to Tier-2 (`agx-orin.home:8080`).
4. `history_budget.py` trims conversation context to fit the target tier's window.
5. If retrieval is needed, `lab-runner` queries `RAG_URL` (`agx-orin:8002`), which hits Qdrant (`agx-orin:6333`) for vector similarity search.

### Drift & Status

Per `profile_infra.yaml`, `agx-orin` currently shows **drift: present** — its defined state is `active` but detected state is `unreachable` (last seen offline 2026-12-11). Both `orin-nano` and `maynard-Z170N` report **drift: none** with active status. The Tier-2 model on `agx-orin` is a two-part GGUF (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`), loaded on port 8080.

### Playbooks & IaC

The `homelab-iac` repo maintains `profile_infra.yaml` with state semantics: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations). Future roles for `agx-orin` include `vision-inference` and `ml-offload`. Future roles for `maynard-Z170N` include `code-scout`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary bottleneck for LLM inference size. |
| **GGUF** | A binary file format for llama.cpp models. Quantized weights stored on disk. |
| **llama-server** | The HTTP server from llama.cpp that loads a GGUF model and exposes an OpenAI-compatible API. |
| **Qdrant** | An open-source vector database used for RAG similarity search. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before inference to ground responses. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture ordered by model size and hardware capability. Tier-0 is smallest/fastest; Tier-2 is largest/deepest. |
| **Asymmetric

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:22 AM EST.*
