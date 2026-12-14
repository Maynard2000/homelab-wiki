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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Every setting has a sensible default so the system boots even with a minimal environment file.

### Key Configuration Variables

| Variable | Default / Value | Purpose |
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

Additional service URLs are defined for speech-to-text (`STT_URL` on `orin-nano:8001`), text-to-speech (`TTS_URL` on `orin-nano:8880`), vision inference (`VISION_URL` on `agx-orin:8082`), and the network mapper (`MAPPER_URL` on `orin-nano:8003`).

The config also supports **extra LLM nodes** via the `EXTRA_LLM_NODES` environment variable — a JSON array of objects with `id` and `url` keys, parsed by `get_extra_llm_nodes()`. This allows dynamic scaling without code changes.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with services for `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). Its current drift status is `present` — the node is defined as active but detected as unreachable.

`maynard-Z170N-Gaming-5` shows zero drift: its defined and detected states match, running `qwen2.5-coder-7b` on port 8080.

## Deployment & Wiring

### Service Ports

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | llama-server (Tier-0) | 8085 | systemd |
| `orin-nano` | STT / TTS / Mapper | 8001 / 8880 / 8003 | systemd |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | llama-server (Tier-1) | 8080 | systemd |
| `agx-orin` (`192.168.1.42`) | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant vector DB | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Vision model | 8082 | on-demand |

All three GPU nodes use **systemd** for service management. The `llama-server` units expose OpenAI-compatible `/v1/chat/completions` endpoints, allowing `lab-runner` to treat every tier identically via the standard API.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If not, `router_triage.py` classifies complexity and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected model's context limit isn't exceeded.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. For knowledge-augmented responses, `raphael-rag` queries Qdrant and injects retrieved chunks into the prompt.

### Current Drift

Per `profile_infra.yaml`, `agx-orin` is currently **offline** (last seen 2026-12-11) with drift status `present`. This means Tier-2 inference and the RAG pipeline are unavailable until the node comes back online. Tier-0 and Tier-1 remain active with no drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, trading minor accuracy for large memory savings. |
| **Tier** | A level in the architecture hierarchy; higher tiers have more memory and handle harder tasks. |
| **Control plane** | The orchestration layer

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:26 AM EST.*
