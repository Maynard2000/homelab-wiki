# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson [AGX Orin](/glossary#agx-orin) (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs alongside **detected** (machine-observed) state. Drift between defined and detected is tracked per-node. For example, `agx-orin` is defined as `tier-2-deep-strategist` and `edge-ai-worker`, and the detected state confirms both roles are active with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` loaded on port 8080.

The `inventory.json` file provides the authoritative node registry — hostname, IP, hardware specs, OS, Docker availability, and online/offline status — refreshed by periodic discovery.

## Deployment & Wiring

Each inference tier runs a `llama-server` process managed by **systemd**. The service units and ports are:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` (`192.168.1.42`) | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | llama-server | 8080 | `llama-server.service` |
| `orin-nano` (`192.168.1.41`) | router | 8085 | (router service) |

All three inference services expose an OpenAI-compatible `/v1/chat/completions` API. The `lab-runner` on `ai-master` connects to each via the URLs defined in `config.py`. The Tier-0 router on `orin-nano` (port 8085) acts as the initial entry point — requests flow through `router_triage.py` which decides whether to handle locally or escalate to Tier-1 or Tier-2.

Additional services on `orin-nano` include speech-to-text (port 8001), text-to-speech (port 8880), and a mapper service (port 8003). The `agx-orin` also has a future vision model planned on port 8082 (currently on-demand).

Infrastructure-as-code is managed through Ansible playbooks in `~/homelab-iac`. The `profile_infra.yaml` serves as the single source of truth for node intent, while discovery scripts reconcile detected state against defined state. The `lab-runner` tools directory contains the wiki planner (`_wiki_planner.py`) which tracks architecture documentation subjects and their associated source files, ensuring wiki pages stay synchronized with live configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **llama-server** | The HTTP server from llama.cpp that loads a GGUF model and exposes an OpenAI-compatible API. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt context. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **systemd** | The init system and service manager on most Linux distributions; manages daemon lifecycle. |
| **IaC** | Infrastructure-as-Code — declaring server configuration in version-controlled files rather than manual setup. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state on a node. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of inference capability: Tier-0 is fast/cheap triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning. |
| **Control plane** | The orchestration layer (`lab-runner`) that routes requests, gates capabilities, and manages context budgets. |
| **Capability gate** | Logic that decides whether a prompt is simple

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:02 PM EST.*
