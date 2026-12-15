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
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

Infrastructure intent is codified in `profile_infra.yaml`, which declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with future plans for `vision-inference` and `ml-offload`. The `maynard-Z170N-Gaming-5` node is defined as `tier-1-fast-tactician` with `bare-metal-inference` (no Docker), and its detected state confirms `qwen2.5-coder-7b` running on port 8080.

The `inventory.json` file serves as the machine-observed truth: hostname, IP, hardware specs, OS, Docker availability, and last-seen timestamps for every node.

## Deployment & Wiring

Each inference tier runs `llama-server` as a **systemd service**:

| Node | Service | Port | Unit File |
|------|---------|------|-----------|
| `orin-nano` | llama-server (Tier-0) | 8085 | llama-server.service |
| `maynard-Z170N-Gaming-5` | llama-server (Tier-1) | 8080 | llama-server.service |
| `agx-orin` | llama-server (Tier-2) | 8080 | llama-server.service |

Supporting services on `agx-orin`:

| Service | Port | Unit File |
|---------|------|-----------|
| Qdrant (vector DB) | 6333 | qdrant.service |
| raphael-rag | 8002 | raphael-rag.service |

Additional services on `orin-nano` include speech-to-text (port 8001), text-to-speech (port 8880), and the mapper service (port 8003).

The `profile_infra.yaml` tracks **drift** between defined intent and detected reality. Currently `agx-orin` shows drift: it is defined as `active` but detected as `unreachable` (last seen 2026-12-11). The `maynard-Z170N-Gaming-5` node shows no drift — defined and detected states match.

All nodes use **systemd** as their init system (except Alpine-based nodes `infra-pi-01` and `appliance` which use `openrc`). The `lab-runner` on `ai-master` communicates with inference backends over the LAN via HTTP on the ports listed above, using the FQDNs registered in `inventory.json` (e.g., `orin-nano.home`, `z170n.home`, `agx-orin.home`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp and llama-server. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, reducing VRAM usage at some quality cost. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is the fastest/lightest model for triage; Tier-2 is the largest/deepest model for complex reasoning. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Drift** | A mismatch between the *defined* (intended) state in IaC and the *detected* (actual) state on the machine. |
| **IaC** | Infrastructure as Code — declaring desired system state in version-controlled files (YAML/JSON). |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool, so total RAM equals available VRAM. |
| **systemd** | The default init system and

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:43 AM EST.*
