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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root via `python-dotenv`. Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | Qwen4-35B-A3B GGUF path | Tier-2 model file |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | Qwen2.5-3B GGUF path | Tier-0 model file |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `z170n.home` | Tier-1 inference |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its drift is currently `present` (status `unreachable` vs. defined `active`). The `maynard-Z170N-Gaming-5` node shows zero drift — its detected state matches its defined intent exactly.

Additional services on `orin-nano` include STT (speech-to-text, port 8001), TTS (text-to-speech, port 8880), and the `mapper` service (port 8003). A `VISION_URL` on `agx-orin` port 8082 is defined for future vision-model inference.

## Deployment & Wiring

Each inference tier runs `llama-server` as a **systemd service** (`llama-server.service`), all enabled and bound to port 8080 on their respective nodes. The RAG stack on `agx-orin` comprises two units:

| Service | Port | Unit | Node |
|---------|------|------|------|
| llama-server | 8080 | `llama-server.service` | `agx-orin` |
| raphael-rag | 8002 | `raphael-rag.service` | `agx-orin` |
| qdrant | 6333 | `qdrant.service` | `agx-orin` |

The `lab-runner` on `ai-master` connects outbound to all three tiers. It does not expose an inference port itself — it is purely an orchestrator. The `inventory.json` file (updated `2026-12-13`) serves as the single source of truth for node IPs, hardware specs, and status. The `profile_infra.yaml` references this inventory via `${INVENTORY.<hostname>.<field>}` interpolation, keeping hardware facts DRY.

The wiki planner (`_wiki_planner.py`) watches key files — `config.py`, `router_triage.py`, `profile_infra.yaml`, `profile_user.yaml` — and triggers RAG-backed wiki regeneration when changes are detected. This keeps documentation in sync with infrastructure intent.

**Current drift note:** `agx-orin` is offline (last seen `2026-12-11`), meaning Tier-2 deep-strategist inference and the RAG pipeline are unavailable until the node is restored. Tier-0 and Tier-1 remain online and operational.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response, so the model has up-to-date context. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server built into llama.cpp that serves a GGUF model via an OpenAI-compatible API. |
| **systemd** | The init system and service manager on most Linux distributions; controls which services start at boot. |
| **Drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. |
| **Control plane** | The orchestration layer (here, `lab-runner`) that routes requests but does not run inference itself. |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool, so the GPU can access up to ~30 GB. |
| **Quantization** | Compressing model weights to lower precision (e.g., Q4_K_M, IQ4_XS) to fit larger models in limited memory. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech — audio transcription and synthesis services. |
| **IaC** | Infrastructure as Code — declaring desired system state in version-controlled files (YAML, JSON) rather than manual setup. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:04 AM EST.*
