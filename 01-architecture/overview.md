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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | Qwen4-35B-A3B GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | Qwen2.5-3B GGUF | Tier-0 model path |
| `ROUTER_URL` | `orin-nano.home:8085` | Router endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080` | Tier-2 inference |
| `Z170N_LLM_URL` | `z170n.home` | Tier-1 inference |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `inventory.json` provides machine-observed reality — hardware specs, IP addresses, OS versions, and online/offline status — refreshed by discovery probes.

Additional services on `orin-nano` include speech-to-text (port 8001), text-to-speech (port 8880), and the network mapper (port 8003). A vision model endpoint is planned as a future service on `agx-orin` (port 8082).

## Deployment & Wiring

Each inference tier runs `llama-server` as a **systemd** service:

| Node | Service | Port | Unit File |
|------|---------|------|-----------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `orin-nano` | router | 8085 | (router service) |

All three GPU nodes use **systemd** for init. The `ai-master` control plane also runs under systemd. Docker is enabled on `ai-master`, `orin-nano`, and `agx-orin`, but `maynard-Z170N` runs bare-metal inference without Docker.

The `lab-runner` codebase is organized around a wiki planner (`_wiki_planner.py`) that defines documentation subjects with associated RAG queries and file watches. Key source files include `capability_gate.py`, `router_triage.py`, `history_budget.py`, `runner.py`, and `web.py` — all under the `lab-runner` directory on `ai-master`.

Infrastructure-as-code state is tracked in `profile_infra.yaml` with three semantics: **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations). Drift is flagged when detected state diverges from defined state — for example, `agx-orin` currently shows `drift: present` because its status is `unreachable` despite being defined as `active`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary bottleneck for LLM inference size. |
| **GGUF** | A file format for quantized large language models used by llama.cpp and llama-server. |
| **Qdrant** | An open-source vector database used for storing and retrieving embeddings in the RAG pipeline. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context before inference. |
| **IaC** | Infrastructure as Code — declaring server configuration in version-controlled files (like YAML) rather than manual setup. |
| **Drift** | The divergence between *defined* state (what you declared) and *detected* state (what the machine actually reports). |
| **Tier-0 / Tier-1 / Tier-2** | The three escalation levels: Tier-0 handles fast triage with a small model, Tier-1 handles coding tasks with a mid-range model, Tier-2 handles deep reasoning with the largest model. |
| **Control Plane** | The orchestration layer (`lab-runner` on `ai-master`) that routes requests, gates capabilities, and manages context budgets across tiers. |
| **Unified Memory** | Architecture where CPU and GPU share the same physical RAM pool (as on Jetson devices), unlike discrete GPUs with dedicated VRAM. |
| **Systemd** | The init system and service manager on most modern Linux distributions; used here to manage inference servers and supporting services. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:20 AM EST.*
