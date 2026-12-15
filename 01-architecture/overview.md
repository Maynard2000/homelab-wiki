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
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

Infrastructure intent is codified in `profile_infra.yaml`, which declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status may show drift (e.g., `unreachable`) when the node is offline. The `inventory.json` file provides machine-observed reality — hostname, IP, hardware specs, OS, and last-seen timestamps — refreshed by automated discovery.

## Deployment & Wiring

Each inference tier runs `llama-server` as a systemd service. The port and unit assignments per node:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | llama-server (router) | 8085 | llama-server.service |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` (`192.168.1.42`) | qdrant | 6333 | qdrant.service |

Additional services on `orin-nano` include STT (speech-to-text) on port 8001, TTS (text-to-speech) on port 8880, and the mapper service on port 8003. A vision endpoint is planned for `agx-orin` on port 8082 (future role: `vision-inference`).

The `profile_infra.yaml` tracks **drift** between defined intent and detected reality. When `agx-orin` shows `drift: present` with `detected: unreachable`, the control plane knows Tier-2 is unavailable and can degrade gracefully — routing requests to Tier-1 or Tier-0 as appropriate. The `maynard-Z170N-Gaming-5` node currently shows `drift: none`, confirming its Tier-1 role is active and serving `qwen2.5-coder-7b` on port 8080.

The `lab-runner` on `ai-master` acts as the sole orchestrator. It does not run inference itself (no GPU) but coordinates the full request lifecycle: capability gate → triage → history budget → dispatch → RAG augmentation → response assembly. All inter-node communication uses HTTP on the local network (`192.168.1.0/24`), with SSH access for management via `SSH_USER` and `SSH_KEY_PATH` configured in `config.py`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random Access Memory — dedicated memory on a GPU used to load model weights and run inference. |
| **TTLA / TLA** | Three-Letter (or longer) Acronym — shorthand terms like VRAM, RAG, STT. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context before inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server component of llama.cpp that serves GGUF-format models via an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for llama.cpp inference — quantized, self-contained, and CPU/GPU hybrid friendly. |
| **Unified Memory** | On Jetson devices, CPU and GPU share the same physical RAM pool (e.g., 30 GB on AGX Orin), unlike discrete GPUs with separate VRAM. |
| **Drift** | In `profile_infra.yaml`, the difference between *defined* intent and *detected* reality — signals misconfiguration or outages. |
| **Control Plane** | The orchestration layer (`lab-runner`) that routes, gates, and manages requests without performing inference

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:50 AM EST.*
