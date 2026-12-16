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
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's **defined roles**, **detected state**, and **future plans**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with future plans for `vision-inference` and `ml-offload`. The `drift` field flags discrepancies between defined intent and detected reality — currently `agx-orin` shows `drift: present` because it is unreachable despite being defined as active.

## Deployment & Wiring

Each inference node runs `llama-server` as a systemd service. The service topology:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | llama-server | 8085 | (router) |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` (`192.168.1.42`) | qdrant | 6333 | qdrant.service |

Additional services on `orin-nano` include STT (speech-to-text) on port 8001, TTS (text-to-speech) on port 8880, and the mapper service on port 8003. A vision endpoint is planned on `agx-orin` port 8082.

The `profile_infra.yaml` file serves as the single source of truth for service definitions, port assignments, and systemd unit names. All nodes use `systemd` as their init system. The `inventory.json` file provides machine-observed hardware specs (RAM, GPU, architecture) refreshed by discovery, while `profile_infra.yaml` encodes operator-authored intent.

**Request flow**: A prompt arrives at `lab-runner` on `ai-master`. The capability gate evaluates complexity. Simple queries route to Tier-0 (`orin-nano:8085`). Coding tasks escalate to Tier-1 (`z170n.home:8080`). Deep reasoning or multi-step planning goes to Tier-2 (`agx-orin:8080`). The RAG pipeline on `agx-orin:8002` can augment any tier with retrieved context from Qdrant.

**Current state**: `maynard-Z170N-Gaming-5` is confirmed running `qwen2.5-coder-7b` on port 8080 with no drift. `agx-orin` is currently offline (last seen 2026-12-11) with `Qwen4-35B-A3B-UD-IQ4_XS` loaded on port 8080 when active. `orin-nano` is online and serving as the Tier-0 triage node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt to ground the model's answer. |
| **TTLA / TLA** | Three-Letter Acronym — shorthand abbreviations like RAG, STT, TTS. |
| **STT** | Speech-to-Text — converting audio input into written text (port 8001 on `orin-nano`). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (port 8880 on `orin-nano`). |
| **llama-server** | The inference server binary (from llama.cpp) that loads a GGUF model file and exposes an OpenAI-compatible API. |
| **GGUF** | The file format used by llama.cpp to store quantized model weights in a single (or sh

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:22 PM EST.*
